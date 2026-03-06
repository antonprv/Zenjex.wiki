<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Architecture</h1>
<p>This page covers the internal design of both <strong>Reflex</strong> and the <strong>Zenjex extension layer</strong> built on top of it. It is intended for contributors, curious readers, and anyone evaluating the framework for integration into a large project.</p>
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
</html>