# Zenjex Internals

## Table of Contents

- [ProjectRootInstaller](#projectrootinstaller)
- [RootContext](#rootcontext)
- [BindingBuilder and ContainerBindingBuilder](#bindingbuilder-and-containerbindingbuilder)
- [ZenjexInjector](#zenjexinjector)
- [ZenjexRunner](#zenjexrunner)
- [ZenjexBehaviour](#zenjexbehaviour)
- [Execution timeline](#execution-timeline)
- [Injection pass summary](#injection-pass-summary)

---

## ProjectRootInstaller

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

---

## RootContext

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

---

## BindingBuilder and ContainerBindingBuilder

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

---

## ZenjexInjector

`ZenjexInjector` is the core injection engine. It mirrors what Reflex's `AttributeInjector` does, but for `[Zenjex]`-marked members instead of `[Inject]`-marked ones, and it resolves from `RootContext` rather than from a scene container.

Its own reflection cache (`Dictionary<Type, TypeZenjexInfo>`) stores three arrays per type: `FieldInfo[]`, `PropertyInfo[]`, `MethodInfo[]`. The cache is built lazily and walks the full inheritance chain (`t = t.BaseType`) to pick up members defined in base classes — important for `ZenjexBehaviour` subclasses.

`HasZenjexMembers(Type)` is a cheap pre-check used by `ZenjexRunner` to skip `MonoBehaviour` types that carry no `[Zenjex]` members without building a full `TypeZenjexInfo` for them.

---

## ZenjexRunner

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

---

## ZenjexBehaviour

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

---

← [Reflex Internals](Reflex-Internals) | [Home](Home)
