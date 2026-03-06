# Architecture

## Table of Contents

- [High-level overview](#high-level-overview)
- [Reflex internals](#reflex-internals)
  - [Container hierarchy](#container-hierarchy)
  - [ContainerBuilder](#containerbuilder)
  - [Resolvers and lifetimes](#resolvers-and-lifetimes)
  - [Object activation](#object-activation)
  - [Reflection cache](#reflection-cache)
  - [Attribute injection pipeline](#attribute-injection-pipeline)
  - [Unity bootstrap — UnityInjector](#unity-bootstrap--unityinjector)
  - [ContainerScope and SceneScope](#containerscope-and-scenescope)
- [Zenjex internals](#zenjex-internals)
  - [ProjectRootInstaller](#projectrootinstaller)
  - [RootContext](#rootcontext)
  - [BindingBuilder and ContainerBindingBuilder](#bindingbuilder-and-containerbindingbuilder)
  - [ZenjexInjector](#zenjexinjector)
  - [ZenjexRunner](#zenjexrunner)
  - [ZenjexBehaviour](#zenjexbehaviour)
- [Execution timeline](#execution-timeline)
- [Injection pass summary](#injection-pass-summary)

---

## High-level overview

```
┌──────────────────────────────────────────────────────────┐
│                      Unity Runtime                       │
│                                                          │
│  ┌─────────────────────────────────────────────────────┐ │
│  │                  Reflex (core DI)                   │ │
│  │                                                     │ │
│  │   ReflexSettings ──► RootContainer                  │ │
│  │                           │                         │ │
│  │                    SceneContainer (per scene)        │ │
│  │                     inherits from RootContainer      │ │
│  └─────────────────────────────────────────────────────┘ │
│                                                          │
│  ┌─────────────────────────────────────────────────────┐ │
│  │              Zenjex (extension layer)               │ │
│  │                                                     │ │
│  │  ProjectRootInstaller  ──► RootContext (static)     │ │
│  │  BindingBuilder (fluent Zenject-style API)          │ │
│  │  ZenjexRunner  ──► ZenjexInjector  ──► [Zenjex]     │ │
│  │  ZenjexBehaviour (guaranteed pre-Awake injection)   │ │
│  └─────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────┘
```

Reflex owns the container lifecycle. Zenjex owns the injection orchestration and exposes a Zenject-compatible API on top. Neither layer has knowledge of the other's internals — Zenjex accesses Reflex only through `Container`, `ContainerBuilder`, and `IInstaller`.

---

## Reflex internals

### Container hierarchy

Reflex uses a **parent-child container tree**. There are two levels in a typical setup:

- **RootContainer** — built once from `ReflexSettings.RootScopes` before any scene loads. It holds bindings that should survive across all scenes: global services, configs, factories.
- **SceneContainer** — created as a child scope of `RootContainer` each time a scene with a `ContainerScope` loads. It inherits all resolvers from its parent and can add or override bindings locally. It is disposed when the scene unloads.

```
RootContainer
    └── SceneContainer (Scene A)
    └── SceneContainer (Scene B, additive)
```

When resolving a type, a container looks in its own `ResolversByContract` dictionary. Parent resolvers are copied into the child at build time (`ContainerBuilder.Build()` copies `Parent.ResolversByContract` into the child's dictionary), so resolution is always a single dictionary lookup with no upward traversal at runtime.

### ContainerBuilder

`ContainerBuilder` is the only way to produce a `Container`. It collects `Binding` objects — each pairing an `IResolver` with a set of contracts (types) — and then calls `Build()` to materialise the container.

Key behaviours in `Build()`:

1. Parent resolvers are shallow-copied into the new container's dictionary first, so child bindings can shadow them.
2. Each resolver's `DeclaringContainer` is set to the new container. This is what makes singleton instances stay scoped to the container that declared them, not the container that requested them.
3. Bindings marked `Resolution.Eager` are resolved immediately after build. All others are lazy by default.

### Resolvers and lifetimes

Every binding produces exactly one `IResolver`. The resolver is responsible for deciding whether to create a new instance or return a cached one. There are six resolver types:

| Resolver | Lifetime | Behaviour |
|---|---|---|
| `SingletonValueResolver` | Singleton | Wraps a pre-existing instance, always returns it |
| `SingletonTypeResolver` | Singleton | Creates the instance on first resolve, caches it on `DeclaringContainer` |
| `TransientTypeResolver` | Transient | Creates a new instance on every resolve |
| `ScopedTypeResolver` | Scoped | Creates one instance per container scope |
| `SingletonFactoryResolver` | Singleton | Calls a factory delegate once, caches the result |
| `TransientFactoryResolver` | Transient | Calls the factory on every resolve |
| `ScopedFactoryResolver` | Scoped | Calls the factory once per scope |

The `Transient + Eager` combination is explicitly forbidden at the assertion level — it is nonsensical (an eagerly created transient would be constructed and immediately become unreachable).

### Object activation

When a type resolver needs to construct a new instance, it calls `Container.Construct(type)`, which delegates to `ConstructorInjector` and then `AttributeInjector`.

Constructor selection follows this priority:
1. A constructor marked `[ReflexConstructor]` if one exists.
2. The constructor with the most parameters otherwise.

The actual instantiation does **not** use `Activator.CreateInstance` or bare `ConstructorInfo.Invoke` on the hot path. Instead, Reflex compiles a typed delegate at registration time using **`System.Linq.Expressions`**:

```csharp
// MonoActivatorFactory (Mono / Editor)
var lambda = Expression.Lambda<ObjectActivator>(
    Expression.Convert(Expression.New(constructor, argumentsExpressions), typeof(object)),
    param);
return lambda.Compile();
```

The compiled delegate is cached in `TypeConstructionInfoCache` keyed by `Type.TypeHandle.Value` (a raw `IntPtr`), making subsequent lookups a single dictionary lookup with zero reflection overhead.

On **IL2CPP** (AOT platforms), `Expression.Compile()` is not available. `IL2CPPActivatorFactory` falls back to `FormatterServices.GetUninitializedObject` + `ConstructorInfo.Invoke`, which skips the expression tree entirely but still caches the construction info to avoid repeated reflection scans. The active factory is chosen at startup by `ActivatorFactoryManager` based on the scripting backend.

### Reflection cache

Two caches eliminate repeated reflection scans:

**`TypeConstructionInfoCache`** — stores `TypeConstructionInfo` per type, keyed by `TypeHandle.Value`. Each entry holds the compiled `ObjectActivator` delegate and a `MemberParamInfo[]` array describing constructor parameter types and default values. Built lazily on first `Construct()` call per type.

**`TypeInfoCache`** — stores `TypeAttributeInfo` per type: the lists of fields, properties, and methods that carry `[Inject]`. Built lazily on first `AttributeInjector.Inject()` call. Uses pooled `List<T>` instances during generation to avoid allocations in the scanning pass.

Both caches use a `Dictionary` and never invalidate — Unity does not hot-reload types at runtime.

### Attribute injection pipeline

After construction, `AttributeInjector.Inject(instance, container)` runs a second pass for `[Inject]`-marked members.

If the type implements `IAttributeInjectionContract`, it dispatches directly to a source-generated `ReflexInject(container)` method — a zero-reflection fast path, opt-in via `[SourceGeneratorInjectable]`. Otherwise it reads from `TypeInfoCache` and calls the appropriate injector:

- `FieldInjector` — sets fields via `FieldInfo.SetValue`
- `PropertyInjector` — sets properties via `PropertyInfo.SetValue`
- `MethodInjector` — calls the method with resolved arguments

### Unity bootstrap — UnityInjector

`UnityInjector` is the entry point that ties Reflex to the Unity player loop. It registers via `[RuntimeInitializeOnLoadMethod(AfterAssembliesLoaded)]`, which fires before any scene loads.

Startup sequence:
1. Static state is reset (important when **Reload Domain** is disabled in Editor settings).
2. `OnSceneLoaded`, `SceneManager.sceneUnloaded`, and `Application.quitting` are subscribed.
3. On first scene load: `RootContainer` is built from all `RootScopes` listed in `ReflexSettings`, then a `SceneContainer` is created as a child scope of it.
4. On scene unload: the corresponding `SceneContainer` is disposed and removed from `ContainersPerScene`.
5. On application quit: `RootContainer` is disposed and all static state is reset.

`ContainersPerScene` is a `Dictionary<Scene, Container>` used to look up the correct container during injection. Having two `ContainerScope` components in the same scene throws `SceneHasMultipleSceneScopesException`.

### ContainerScope and SceneScope

`ContainerScope` is a `MonoBehaviour` with execution order `-1,000,000,000` — the lowest possible value, guaranteed to run before everything else. Its `Awake()` calls `UnityInjector.OnSceneLoaded.Invoke(scene, this)`, which triggers container creation and scene injection before any other `Awake()` in the scene runs.

`ContainerScope.InstallBindings(builder)` collects all `IInstaller` components on itself and its children via `GetComponentsInChildren<IInstaller>()` and calls `InstallBindings` on each. This is how your `GameInstaller` (or any number of installers) gets invoked automatically.

---

## Zenjex internals

### ProjectRootInstaller

`ProjectRootInstaller` is an abstract `MonoBehaviour` implementing `IInstaller` that acts as the mandatory entry point for the Zenjex layer. It runs at `[DefaultExecutionOrder(-280)]`.

It exposes three abstract methods the user must implement:

```
InstallBindings(ContainerBuilder)   — synchronous, fills the container
InstallGameInstanceRoutine()        — optional coroutine, runs after the container is built
LaunchGame()                        — called after the coroutine completes
```

Internal Awake flow:

```
ProjectRootInstaller.Awake()
  ├─ new ContainerBuilder()
  ├─ InstallBindings(builder)         ← user code
  ├─ RootContainer = builder.Build()
  ├─ OnContainerReady?.Invoke()       ← ZenjexRunner Pass 1 fires here
  └─ StartCoroutine(LateInitRoutine)
       ├─ yield return InstallGameInstanceRoutine()   ← optional async work
       ├─ LaunchGame()                                ← user code
       └─ OnGameLaunched?.Invoke()    ← ZenjexRunner Pass 2 fires here
```

`RootContainer` is stored as a static property on `ProjectRootInstaller`. A guard prevents re-initialization if `Awake()` is somehow called again (e.g. when Reload Domain is off).

The two events (`OnContainerReady`, `OnGameLaunched`) are the synchronization points used by `ZenjexRunner` to orchestrate injection passes.

### RootContext

`RootContext` is a thin static facade over `ProjectRootInstaller.RootContainer`. It exists so user code never needs to reference `ProjectRootInstaller` directly.

```csharp
public static class RootContext
{
    public static Container Runtime => ProjectRootInstaller.RootContainer;
    public static bool HasInstance   => ProjectRootInstaller.RootContainer != null;
    public static T Resolve<T>()     { ... }
    public static object Resolve(Type type) { ... }
}
```

`Runtime` exposes the container directly to allow post-initialization binding via `RootContext.Runtime.Bind<T>()...` — an extension method on `Container` added by `ContainerZenjectExtensions`.

### BindingBuilder and ContainerBindingBuilder

Zenjex provides two fluent builder types to keep the API surface familiar to Zenject users.

**`BindingBuilder<T>`** — used during `InstallBindings` on a `ContainerBuilder`. Supports the full lifecycle API:

```csharp
builder.Bind<IMyService>()       // returns BindingBuilder<IMyService>
    .To<MyServiceImpl>()         // sets concrete type
    .BindInterfacesAndSelf()     // expands contracts to all interfaces + concrete
    .AsSingle();                 // commits as Singleton
```

Terminal methods (`AsSingle`, `AsTransient`, `AsScoped`, `AsEagerSingleton`) call the private `Commit()` method, which translates the accumulated state into a `ContainerBuilder.RegisterType()` or `ContainerBuilder.RegisterValue()` call. A committed builder throws on re-commit to catch accidental double-binding.

**`ContainerBindingBuilder<T>`** — used for post-initialization binding on a live `Container` via `RootContext.Runtime.Bind<T>()`. It only supports `FromInstance(...).AsSingle()` — registering new types into an already-built container is not supported, only injecting pre-existing instances.

### ZenjexInjector

`ZenjexInjector` is the core injection engine. It mirrors what Reflex's `AttributeInjector` does, but for `[Zenjex]`-marked members instead of `[Inject]`-marked ones, and it resolves from `RootContext` rather than from a scene container.

Its own reflection cache (`Dictionary<Type, TypeZenjexInfo>`) stores three arrays per type: `FieldInfo[]`, `PropertyInfo[]`, `MethodInfo[]`. The cache is built lazily and walks the full inheritance chain (`t = t.BaseType`) to pick up members defined in base classes — important for `ZenjexBehaviour` subclasses.

`HasZenjexMembers(Type)` is a cheap pre-check used by `ZenjexRunner` to skip `MonoBehaviour` types that carry no `[Zenjex]` members without building a full `TypeZenjexInfo` for them.

### ZenjexRunner

`ZenjexRunner` is the scene-wide injection orchestrator. It is a static class that registers via `[RuntimeInitializeOnLoadMethod(BeforeSceneLoad)]` and hooks into the two `ProjectRootInstaller` events plus `SceneManager.sceneLoaded`.

It maintains:
- `_injected: HashSet<int>` — instance IDs of already-injected objects, preventing double injection
- `_launched: bool` — whether `OnGameLaunched` has fired
- `InjectedRecords: List<InjectedRecord>` — a log of every injection, read by the debugger window

**Pass 1 — `OnContainerReady`** (fires synchronously inside `ProjectRootInstaller.Awake()` at order `-280`):
Walks all loaded scenes via `SceneManager.GetSceneAt(i)`, collects all `MonoBehaviour` components including inactive ones, checks `HasZenjexMembers`, and calls `ZenjexInjector.Inject`. Because this fires at order `-280`, every subsequent `Awake()` in the scene will already see populated fields.

**Pass 2 — `OnGameLaunched`** (fires after `InstallGameInstanceRoutine()` completes):
Runs the same scene walk again. Catches any objects whose dependencies were added during `InstallGameInstanceRoutine` and were therefore not resolvable in Pass 1. Sets `_launched = true`.

**Pass 3 — `SceneManager.sceneLoaded`** (fires for every additively loaded scene after launch):
Same walk, but for late-arriving scenes. Any `MonoBehaviour` injected in this pass had its `Awake()` run before injection — the runner emits a `ZNX-LATE` warning. Use `ZenjexBehaviour` to avoid this.

**Double-injection protection**: `ZenjexBehaviour.Awake()` calls `ZenjexRunner.MarkInjected(this)` after injecting itself. The runner skips any instance ID already in `_injected`, so there is no race or redundant resolve between the base class and the runner passes.

### ZenjexBehaviour

`ZenjexBehaviour` is an abstract `MonoBehaviour` with `[DefaultExecutionOrder(-100)]`. It provides the strongest injection timing guarantee available: fields are injected in its own `Awake()`, which runs before any default-order `Awake()` and — unlike the runner passes — works even for `Instantiate()`-d prefabs, since the execution order guarantee applies to any active `MonoBehaviour` regardless of how it entered the scene.

The contract for subclasses:

```csharp
public class MyController : ZenjexBehaviour
{
    [Zenjex] private IMyService _service;

    protected override void OnAwake()
    {
        base.OnAwake(); // required — registers this instance as already injected
        // _service is available here
    }
}
```

`OnAwake()` is a `protected virtual` method. The base implementation calls `ZenjexRunner.MarkInjected(this)`. Calling `base.OnAwake()` is mandatory — skipping it would allow `ZenjexRunner` Pass 2/3 to re-inject the instance.

---

## Execution timeline

```
Application start
│
├─ [RuntimeInitializeOnLoadMethod: AfterAssembliesLoaded]
│     UnityInjector.Initialize()
│
├─ [RuntimeInitializeOnLoadMethod: BeforeSceneLoad]
│     ZenjexRunner.Initialize()
│
Scene loads
│
├─ ContainerScope.Awake()  (order: -1,000,000,000)
│     UnityInjector creates SceneContainer as child of RootContainer
│
├─ ProjectRootInstaller.Awake()  (order: -280)
│     InstallBindings(builder)
│     RootContainer = builder.Build()
│     OnContainerReady.Invoke()
│        └─ ZenjexRunner Pass 1: injects all [Zenjex] scene objects
│     StartCoroutine(LateInitRoutine)
│
├─ ZenjexBehaviour.Awake()  (order: -100)  [for each ZenjexBehaviour in scene]
│     ZenjexInjector.Inject(this)
│     ZenjexRunner.MarkInjected(this)
│     OnAwake()
│
├─ MonoBehaviour.Awake()  (order: 0, default)
│     [Zenjex] fields already populated from Pass 1
│
└─ LateInitRoutine (coroutine, runs after yielding)
      InstallGameInstanceRoutine()   ← optional async initialization
      LaunchGame()                   ← game entry point
      OnGameLaunched.Invoke()
         └─ ZenjexRunner Pass 2: re-scans scene for bindings added during async init
```

---

## Injection pass summary

| Pass | Trigger | Fires before `Awake()`? | ZNX-LATE warning? |
|---|---|---|---|
| Pass 1 | `OnContainerReady` (inside `ProjectRootInstaller.Awake` at -280) | Yes | No |
| Pass 2 | `OnGameLaunched` (after coroutine) | No | No |
| Pass 3 | `SceneManager.sceneLoaded` (additive scenes) | No | **Yes** |
| `ZenjexBehaviour` | Own `Awake()` at order -100 | Yes | No |
