<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Architecture</h1>
<p>This page covers the internal design of both <strong>Reflex</strong> and the <strong>Zenjex extension layer</strong> built on top of it. It is intended for contributors, curious readers, and anyone evaluating the framework for integration into a large project.</p>
<hr>
<h2>Table of contents</h2>
<ul>
<li><a href="https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#high-level-overview">High-level overview</a></li>
<li><a href="https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#reflex-internals">Reflex internals</a>
<ul>
<li><a href="https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#container-hierarchy">Container hierarchy</a></li>
<li><a href="https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#containerbuilder">ContainerBuilder</a></li>
<li><a href="https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#resolvers-and-lifetimes">Resolvers and lifetimes</a></li>
<li><a href="https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#object-activation">Object activation</a></li>
<li><a href="https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#reflection-cache">Reflection cache</a></li>
<li><a href="https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#attribute-injection-pipeline">Attribute injection pipeline</a></li>
<li><a href="https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#unity-bootstrap--unityinjector">Unity bootstrap — UnityInjector</a></li>
<li><a href="https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#containerscope-and-scenescope">ContainerScope and SceneScope</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#zenjex-internals">Zenjex internals</a>
<ul>
<li><a href="https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#projectrootinstaller">ProjectRootInstaller</a></li>
<li><a href="https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#rootcontext">RootContext</a></li>
<li><a href="https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#bindingbuilder-and-containerbindingbuilder">BindingBuilder and ContainerBindingBuilder</a></li>
<li><a href="https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#zenjexinjector">ZenjexInjector</a></li>
<li><a href="https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#zenjexrunner">ZenjexRunner</a></li>
<li><a href="https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#zenjexbehaviour">ZenjexBehaviour</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#execution-timeline">Execution timeline</a></li>
<li><a href="https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#injection-pass-summary">Injection pass summary</a></li>
</ul>
<hr>
<h2>High-level overview</h2>
<pre><code>┌──────────────────────────────────────────────────────────┐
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
</code></pre>
<p>Reflex owns the container lifecycle. Zenjex owns the injection orchestration and exposes a Zenject-compatible API on top. Neither layer has knowledge of the other's internals — Zenjex accesses Reflex only through <code>Container</code>, <code>ContainerBuilder</code>, and <code>IInstaller</code>.</p>
<hr>
<h2>Reflex internals</h2>
<h3>Container hierarchy</h3>
<p>Reflex uses a <strong>parent-child container tree</strong>. There are two levels in a typical setup:</p>
<ul>
<li><strong>RootContainer</strong> — built once from <code>ReflexSettings.RootScopes</code> before any scene loads. It holds bindings that should survive across all scenes: global services, configs, factories.</li>
<li><strong>SceneContainer</strong> — created as a child scope of <code>RootContainer</code> each time a scene with a <code>ContainerScope</code> loads. It inherits all resolvers from its parent and can add or override bindings locally. It is disposed when the scene unloads.</li>
</ul>
<pre><code>RootContainer
    └── SceneContainer (Scene A)
    └── SceneContainer (Scene B, additive)
</code></pre>
<p>When resolving a type, a container looks first in its own <code>ResolversByContract</code> dictionary. Parent resolvers are copied into the child at build time (<code>ContainerBuilder.Build()</code> copies <code>Parent.ResolversByContract</code> into the child's dictionary), so resolution is always a single dictionary lookup with no upward traversal.</p>
<h3>ContainerBuilder</h3>
<p><code>ContainerBuilder</code> is the only way to produce a <code>Container</code>. It collects <code>Binding</code> objects — each pairing an <code>IResolver</code> with a set of contracts (types) — and then calls <code>Build()</code> to materialise the container.</p>
<p>Key behaviours in <code>Build()</code>:</p>
<ol>
<li>Parent resolvers are shallow-copied into the new container's dictionary first, so child bindings can shadow them.</li>
<li>Each resolver's <code>DeclaringContainer</code> is set to the new container. This is what makes singleton instances stay scoped to the container that declared them, not the container that requested them.</li>
<li>Bindings marked <code>Resolution.Eager</code> are resolved immediately after build. All others are lazy by default.</li>
</ol>
<h3>Resolvers and lifetimes</h3>
<p>Every binding produces exactly one <code>IResolver</code>. The resolver is responsible for deciding whether to create a new instance or return a cached one. There are six resolver types:</p>

Resolver | Lifetime | Behaviour
-- | -- | --
SingletonValueResolver | Singleton | Wraps a pre-existing instance, always returns it
SingletonTypeResolver | Singleton | Creates the instance on first resolve, caches it on DeclaringContainer
TransientTypeResolver | Transient | Creates a new instance on every resolve
ScopedTypeResolver | Scoped | Creates one instance per container scope
SingletonFactoryResolver | Singleton | Calls a factory delegate once, caches the result
TransientFactoryResolver | Transient | Calls the factory on every resolve
ScopedFactoryResolver | Scoped | Calls the factory once per scope

</body></html><!--EndFragment-->
</body>
</html># Architecture

This page covers the internal design of both **Reflex** and the **Zenjex extension layer** built on top of it. It is intended for contributors, curious readers, and anyone evaluating the framework for integration into a large project.

---

## Table of contents

- [[High-level overview](https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#high-level-overview)](#high-level-overview)
- [[Reflex internals](https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#reflex-internals)](#reflex-internals)
  - [[Container hierarchy](https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#container-hierarchy)](#container-hierarchy)
  - [[ContainerBuilder](https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#containerbuilder)](#containerbuilder)
  - [[Resolvers and lifetimes](https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#resolvers-and-lifetimes)](#resolvers-and-lifetimes)
  - [[Object activation](https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#object-activation)](#object-activation)
  - [[Reflection cache](https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#reflection-cache)](#reflection-cache)
  - [[Attribute injection pipeline](https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#attribute-injection-pipeline)](#attribute-injection-pipeline)
  - [[Unity bootstrap — UnityInjector](https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#unity-bootstrap--unityinjector)](#unity-bootstrap--unityinjector)
  - [[ContainerScope and SceneScope](https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#containerscope-and-scenescope)](#containerscope-and-scenescope)
- [[Zenjex internals](https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#zenjex-internals)](#zenjex-internals)
  - [[ProjectRootInstaller](https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#projectrootinstaller)](#projectrootinstaller)
  - [[RootContext](https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#rootcontext)](#rootcontext)
  - [[BindingBuilder and ContainerBindingBuilder](https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#bindingbuilder-and-containerbindingbuilder)](#bindingbuilder-and-containerbindingbuilder)
  - [[ZenjexInjector](https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#zenjexinjector)](#zenjexinjector)
  - [[ZenjexRunner](https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#zenjexrunner)](#zenjexrunner)
  - [[ZenjexBehaviour](https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#zenjexbehaviour)](#zenjexbehaviour)
- [[Execution timeline](https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#execution-timeline)](#execution-timeline)
- [[Injection pass summary](https://claude.ai/chat/1564a48e-fbec-4d5f-84ad-bc00d86bafb5#injection-pass-summary)](#injection-pass-summary)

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

When resolving a type, a container looks first in its own `ResolversByContract` dictionary. Parent resolvers are copied into the child at build time (`ContainerBuilder.Build()` copies `Parent.ResolversByContract` into the child's dictionary), so resolution is always a single dictionary lookup with no upward traversal.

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

The `Transient + Eager` combination is explicitly forbidden at the assertion level — it is nonsensical (eager transient would create an instance that immediately becomes unreachable).

### Object activation

When a type resolver needs to construct a new instance, it calls `Container.Construct(type)`, which delegates to `ConstructorInjector` and then `AttributeInjector`.

Constructor selection follows this priority:
1. A constructor marked `[ReflexConstructor]` if one exists
2. The constructor with the most parameters otherwise

The actual instantiation does **not** use `Activator.CreateInstance` or reflection-based `ConstructorInfo.Invoke` on the hot path. Instead, Reflex compiles a typed delegate at registration time using **`System.Linq.Expressions`**:

```csharp
// MonoActivatorFactory (Mono / Editor)
var lambda = Expression.Lambda<ObjectActivator>(
    Expression.Convert(Expression.New(constructor, argumentsExpressions), typeof(object)),
    param);
return lambda.Compile();
```

The compiled delegate is cached in `TypeConstructionInfoCache` keyed by `Type.TypeHandle.Value` (a raw `IntPtr`), making subsequent lookups a single dictionary lookup with no reflection overhead.

On **IL2CPP** (AOT platforms), `Expression.Compile()` is not available. `IL2CPPActivatorFactory` falls back to `FormatterServices.GetUninitializedObject` + `ConstructorInfo.Invoke`, which skips the expression tree entirely but still caches the construction info to avoid repeated reflection scans.

The active factory is chosen at startup by `ActivatorFactoryManager` based on the scripting backend.

### Reflection cache

Two caches eliminate repeated reflection scans:

**`TypeConstructionInfoCache`** — stores `TypeConstructionInfo` per type, keyed by `TypeHandle.Value`. Each entry holds the compiled `ObjectActivator` delegate and a `MemberParamInfo[]` array describing constructor parameter types and default values. Built lazily on first `Construct()` call per type.

**`TypeInfoCache`** — stores `TypeAttributeInfo` per type: the lists of fields, properties, and methods that carry `[Inject]`. Built lazily on first `AttributeInjector.Inject()` call. Uses pooled `List<T>` instances during generation to avoid allocations in the scanning pass.

Both caches use `Dictionary<Type, ...>` (or `IntPtr` key) and never invalidate — Unity does not hot-reload types at runtime.

### Attribute injection pipeline

After construction, `AttributeInjector.Inject(instance, container)` runs a second injection pass for `[Inject]`-marked members.

If the type implements `IAttributeInjectionContract`, it dispatches directly to a source-generated `ReflexInject(container)` method (zero-reflection fast path, opt-in via `[SourceGeneratorInjectable]`). Otherwise it reads from `TypeInfoCache` and calls the appropriate injector:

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

`ContainerScope` is a `MonoBehaviour` with execution order `-1_000_000_000` — the lowest possible value. Its `Awake()` calls `UnityInjector.OnSceneLoaded.Invoke(scene, this)`, which triggers container creation and scene injection before any other `Awake()` in the scene runs.

`ContainerScope.InstallBindings(builder)` collects all `IInstaller` components on itself and its children via `GetComponentsInChildren<IInstaller>()` and calls `InstallBindings` on each. This is how your `GameInstaller` (or any number of installers) gets invoked.

---

## Zenjex internals

### ProjectRootInstaller

`ProjectRootInstaller` is an abstract `MonoBehaviour` that implements `IInstaller` and acts as the mandatory entry point for the Zenjex layer. It has `[DefaultExecutionOrder(-280)]`.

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

The two events (`OnContainerReady`, `OnGameLaunched`) are the injection synchronization points used by `ZenjexRunner`.

### RootContext

`RootContext` is a thin static facade over `ProjectRootInstaller.RootContainer`. It exists so user code never needs to reference `ProjectRootInstaller` directly.

```csharp
public static class RootContext
{
    public static Container Runtime => ProjectRootInstaller.RootContainer;
    public static bool HasInstance => ProjectRootInstaller.RootContainer != null;
    public static T Resolve<T>() { ... }
    public static object Resolve(Type type) { ... }
}
```

`Runtime` exposes the container directly to allow post-initialization binding via `RootContext.Runtime.Bind<T>()...` — an extension method on `Container` added by `ContainerZenjectExtensions`.

### BindingBuilder and ContainerBindingBuilder

Zenjex provides two fluent builder types to keep the API surface familiar to Zenject users.

**`BindingBuilder<T>`** — used during `InstallBindings` on a `ContainerBuilder`. Supports the full lifecycle API:

```
builder.Bind<IMyService>()          // returns BindingBuilder<IMyService>
    .To<MyServiceImpl>()            // sets concrete type
    .BindInterfacesAndSelf()        // expands contracts to all interfaces + concrete
    .AsSingle()                     // commits as Singleton
```

Terminal methods (`AsSingle`, `AsTransient`, `AsScoped`, `AsEagerSingleton`) call the private `Commit()` method, which translates the accumulated state into a `ContainerBuilder.RegisterType()` or `ContainerBuilder.RegisterValue()` call. A committed builder throws on re-commit.

**`ContainerBindingBuilder<T>`** — used for post-initialization binding on a live `Container` via `RootContext.Runtime.Bind<T>()`. It only supports `FromInstance(...).AsSingle()` — you cannot register new types into an already-built container, only inject pre-existing instances.

### ZenjexInjector

`ZenjexInjector` is the core injection engine. It mirrors what Reflex's `AttributeInjector` does, but for `[Zenjex]`-marked members instead of `[Inject]`-marked ones, and it resolves from `RootContext` instead of from a scene container.

Its own reflection cache (`Dictionary<Type, TypeZenjexInfo>`) stores three arrays per type: `FieldInfo[]`, `PropertyInfo[]`, `MethodInfo[]`. The cache is built lazily and walks the full inheritance chain (`t = t.BaseType`) to pick up members defined in base classes, which matters for `ZenjexBehaviour` subclasses.

`HasZenjexMembers(Type)` is a cheap pre-check used by `ZenjexRunner` to skip `MonoBehaviour` types that have no `[Zenjex]` members without building a full `TypeZenjexInfo` first.

### ZenjexRunner

`ZenjexRunner` is the scene-wide injection orchestrator. It is a static class that registers via `[RuntimeInitializeOnLoadMethod(BeforeSceneLoad)]` and hooks into the two `ProjectRootInstaller` events plus `SceneManager.sceneLoaded`.

It maintains:
- `_injected: HashSet<int>` — instance IDs of already-injected objects, preventing double injection
- `_launched: bool` — whether `OnGameLaunched` has fired
- `InjectedRecords: List<InjectedRecord>` — a log of every injection, read by the debugger window

**Three automatic passes:**

**Pass 1 — `OnContainerReady`** (fires synchronously inside `ProjectRootInstaller.Awake()` at order `-280`):
Walks all loaded scenes via `SceneManager.GetSceneAt(i)`, collects all `MonoBehaviour` components including inactive ones, checks `HasZenjexMembers`, and calls `ZenjexInjector.Inject`. Because this fires at order `-280`, every subsequent `Awake()` in the scene will see populated fields.

**Pass 2 — `OnGameLaunched`** (fires after `InstallGameInstanceRoutine()` completes):
Runs the same scene walk again. Catches any objects that were not injectable in Pass 1 because the bindings they depend on were added during `InstallGameInstanceRoutine`. Sets `_launched = true`.

**Pass 3 — `SceneManager.sceneLoaded`** (fires for every additively loaded scene after launch):
Same walk, but for late-arriving scenes. Any `MonoBehaviour` injected in this pass had its `Awake()` run before injection — `ZenjexRunner` emits a `ZNX-LATE` warning. Use `ZenjexBehaviour` to avoid this.

**Double-injection protection**: `ZenjexBehaviour.Awake()` calls `ZenjexRunner.MarkInjected(this)` after injecting itself. The runner skips any instance ID already in `_injected`, so there is no race or double-resolve between the base class and the runner passes.

### ZenjexBehaviour

`ZenjexBehaviour` is an abstract `MonoBehaviour` with `[DefaultExecutionOrder(-100)]`. It provides the strongest injection timing guarantee available: fields are injected in its `Awake()` before any default-order `Awake()` runs, and — unlike the runner passes — it works even for `Instantiate()`-d prefabs, since the execution order guarantee applies to any active `MonoBehaviour`.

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

`OnAwake()` is a `protected virtual` method. The base implementation is empty, but `base.OnAwake()` must be called first if overridden — it is the line that calls `ZenjexRunner.MarkInjected`, and skipping it would allow `ZenjexRunner` Pass 2/3 to re-inject the instance.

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
└─ LateInitRoutine (coroutine, after first frame yields)
      InstallGameInstanceRoutine()   ← optional async initialization
      LaunchGame()
      OnGameLaunched.Invoke()
         └─ ZenjexRunner Pass 2: re-scans scene for any new bindings
```

---

## Injection pass summary

| Pass | Trigger | When `Awake()` has run? | ZNX-LATE warning? |
|---|---|---|---|
| Pass 1 | `OnContainerReady` (inside `ProjectRootInstaller.Awake` at -280) | No — fires before all other `Awake()` | No |
| Pass 2 | `OnGameLaunched` (after coroutine) | Yes — all `Awake()` have run | No |
| Pass 3 | `SceneManager.sceneLoaded` (additive scenes) | Yes | **Yes** |
| `ZenjexBehaviour` | Own `Awake()` at order -100 | No | No |