# Zenjex - Architecture

> **Language / Язык:** [English](Home) | [Русский](Home.ru)

This wiki describes the internals of **Reflex** and the **Zenjex extension layer** built on top of it. It is aimed at contributors, curious readers, and anyone looking to understand the framework before integrating it into a larger project.

## Pages

- [Reflex Internals](Reflex-Internals) - container hierarchy, resolvers and lifetimes, expression-tree-based object activation, reflection caching, attribute injection pipeline, Unity bootstrap
- [Zenjex Internals](Zenjex-Internals) - ProjectRootInstaller, RootContext, fluent binding API (BindingBuilder), ZenjexInjector, ZenjexRunner injection passes, ZenjexBehaviour, SceneInstaller, ZenjexSceneContext, IInitializable, execution timeline
