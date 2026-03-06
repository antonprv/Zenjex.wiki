# Reflex Internals

## Table of Contents

- [High-level overview](#high-level-overview)
- [Container hierarchy](#container-hierarchy)
- [ContainerBuilder](#containerbuilder)
- [Resolvers and lifetimes](#resolvers-and-lifetimes)
- [Object activation](#object-activation)
- [Reflection cache](#reflection-cache)
- [Attribute injection pipeline](#attribute-injection-pipeline)
- [Unity bootstrap — UnityInjector](#unity-bootstrap--unityinjector)
- [ContainerScope and SceneScope](#containerscope-and-scenescope)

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

## Container hierarchy

Reflex uses a **parent-child container tree**. There are two levels in a typical setup:

- **RootContainer** — built once from `ReflexSettings.RootScopes` before any scene loads. It holds bindings that should survive across all scenes: global services, configs, factories.
- **SceneContainer** — created as a child scope of `RootContainer` each time a scene with a `ContainerScope` loads. It inherits all resolvers from its parent and can add or override bindings locally. It is disposed when the scene unloads.

```
RootContainer
    └── SceneContainer (Scene A)
    └── SceneContainer (Scene B, additive)
```

When resolving a type, a container looks in its own `ResolversByContract` dictionary. Parent resolvers are copied into the child at build time (`ContainerBuilder.Build()` copies `Parent.ResolversByContract` into the child's dictionary), so resolution is always a single dictionary lookup with no upward traversal at runtime.

---

## ContainerBuilder

`ContainerBuilder` is the only way to produce a `Container`. It collects `Binding` objects — each pairing an `IResolver` with a set of contracts (types) — and then calls `Build()` to materialise the container.

Key behaviours in `Build()`:

1. Parent resolvers are shallow-copied into the new container's dictionary first, so child bindings can shadow them.
2. Each resolver's `DeclaringContainer` is set to the new container. This is what makes singleton instances stay scoped to the container that declared them, not the container that requested them.
3. Bindings marked `Resolution.Eager` are resolved immediately after build. All others are lazy by default.

---

## Resolvers and lifetimes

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

---

## Object activation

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

---

## Reflection cache

Two caches eliminate repeated reflection scans:

**`TypeConstructionInfoCache`** — stores `TypeConstructionInfo` per type, keyed by `TypeHandle.Value`. Each entry holds the compiled `ObjectActivator` delegate and a `MemberParamInfo[]` array describing constructor parameter types and default values. Built lazily on first `Construct()` call per type.

**`TypeInfoCache`** — stores `TypeAttributeInfo` per type: the lists of fields, properties, and methods that carry `[Inject]`. Built lazily on first `AttributeInjector.Inject()` call. Uses pooled `List<T>` instances during generation to avoid allocations in the scanning pass.

Both caches use a `Dictionary` and never invalidate — Unity does not hot-reload types at runtime.

---

## Attribute injection pipeline

After construction, `AttributeInjector.Inject(instance, container)` runs a second pass for `[Inject]`-marked members.

If the type implements `IAttributeInjectionContract`, it dispatches directly to a source-generated `ReflexInject(container)` method — a zero-reflection fast path, opt-in via `[SourceGeneratorInjectable]`. Otherwise it reads from `TypeInfoCache` and calls the appropriate injector:

- `FieldInjector` — sets fields via `FieldInfo.SetValue`
- `PropertyInjector` — sets properties via `PropertyInfo.SetValue`
- `MethodInjector` — calls the method with resolved arguments

---

## Unity bootstrap — UnityInjector

`UnityInjector` is the entry point that ties Reflex to the Unity player loop. It registers via `[RuntimeInitializeOnLoadMethod(AfterAssembliesLoaded)]`, which fires before any scene loads.

Startup sequence:
1. Static state is reset (important when **Reload Domain** is disabled in Editor settings).
2. `OnSceneLoaded`, `SceneManager.sceneUnloaded`, and `Application.quitting` are subscribed.
3. On first scene load: `RootContainer` is built from all `RootScopes` listed in `ReflexSettings`, then a `SceneContainer` is created as a child scope of it.
4. On scene unload: the corresponding `SceneContainer` is disposed and removed from `ContainersPerScene`.
5. On application quit: `RootContainer` is disposed and all static state is reset.

`ContainersPerScene` is a `Dictionary<Scene, Container>` used to look up the correct container during injection. Having two `ContainerScope` components in the same scene throws `SceneHasMultipleSceneScopesException`.

---

## ContainerScope and SceneScope

`ContainerScope` is a `MonoBehaviour` with execution order `-1,000,000,000` — the lowest possible value, guaranteed to run before everything else. Its `Awake()` calls `UnityInjector.OnSceneLoaded.Invoke(scene, this)`, which triggers container creation and scene injection before any other `Awake()` in the scene runs.

`ContainerScope.InstallBindings(builder)` collects all `IInstaller` components on itself and its children via `GetComponentsInChildren<IInstaller>()` and calls `InstallBindings` on each. This is how your `GameInstaller` (or any number of installers) gets invoked automatically.

---

← [Home](Home) | [Zenjex Internals](Zenjex-Internals) →
