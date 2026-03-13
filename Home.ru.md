# Zenjex - Архитектура

> **Language / Язык:** [English](Home) | [Русский](Home.ru)

Этот раздел вики описывает внутреннее устройство **Reflex** и надстройки **Zenjex**, построенной поверх него. Документ рассчитан на контрибьюторов, любопытных читателей и тех, кто хочет разобраться во фреймворке перед тем, как встраивать его в большой проект.

## Страницы

- [Reflex: внутреннее устройство](Reflex-Internals.ru) - иерархия контейнеров, резолверы и лайфтаймы, активация объектов через expression tree, кэш рефлексии, пайплайн инъекции по атрибутам, bootstrap в Unity
- [Zenjex: внутреннее устройство](Zenjex-Internals.ru) - ProjectRootInstaller, RootContext, fluent API биндингов (BindingBuilder), ZenjexInjector, проходы инъекции ZenjexRunner, ZenjexBehaviour, SceneInstaller, ZenjexSceneContext, IInitializable, хронология выполнения
