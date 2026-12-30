---
description: >-
  Write TypeScript code for your Decentraland scene with SDK7: entities,
  components, systems, scripts, programming patterns and libraries.
---

# Scene code

Learn how a scene runs, and extend it with TypeScript and the SDK. Scenes follow an Entity-Component-System (ECS) architecture: entities are the things in your scene, components hold their data, and systems change that data over time.

## Combine the Scene Editor and code

Place things visually, then write code that finds them and changes them.

* [Combine editor and code](../scene-editor/code/overview.md): open your scene's code, and pick a code editor.
* [Components in editor](../scene-editor/build/components.md): add components and change their settings without code.
* [Reference editor items](../scene-editor/code/reference-items.md): find items by name or by tag from your code.
* [Script component](../scene-editor/code/script-component.md): attach a script to an item, with settings you can change in the editor.

## Your project

* [Scene files](../sdk7/projects/scene-files.md): what each file in a scene project is for.
* [Command line](../sdk7/getting-started/using-the-cli.md): create, preview and publish scenes from a terminal.

## Learn the basics

* [Coding essentials](../sdk7/getting-started/coding-scenes.md): the tools, the language, and how a scene runs.
* [Entities and components](../sdk7/architecture/entities-components.md): create the things in your scene and give them data.
* [Systems](../sdk7/architecture/systems.md): run code on every frame.
* [Querying components](../sdk7/architecture/querying-components.md): find all the entities that have certain components.

## Go further

* [Custom components](../sdk7/architecture/custom-components.md): define your own data.
* [Subscribe to changes](../sdk7/architecture/subscribe-to-changes.md): run code when a component changes.
* [Composites](../sdk7/architecture/composites.md): spawn groups of entities you built in the editor.
* [Time, realm and language](../sdk7/interactivity/runtime-data.md): read information about where and how the scene is running.
* [Vectors and rotations](../sdk7/3d-essentials/special-types.md): the types for positions, directions and rotations.
* [Color types](../sdk7/3d-essentials/color-types.md): set, blend and fade colors.

## Programming patterns

These patterns help you write cleaner code that's easier to maintain.

* [Async functions](../sdk7/programming-patterns/async-functions.md): wait for something without stopping the scene.
* [Mutable data](../sdk7/programming-patterns/mutable-data.md): when to use the read-only and the mutable version of a component.
* [Game objects](../sdk7/programming-patterns/game-objects.md): organize entities that share a type.
* [Data-oriented code](../sdk7/architecture/data-oriented-programming.md): why scenes are organized this way.

## Libraries

Libraries are reusable packages that solve common problems, so you don't have to write everything yourself.

* [Library catalog](../sdk7/libraries/libraries.md): browse the available libraries.
* [Manage dependencies](../sdk7/libraries/manage-dependencies.md): add libraries to your project.
* [Create a library](../sdk7/libraries/create-libraries.md): build and share your own.

## Look it up

* [API reference](../sdk7/releases/v7-alpha.md): every component and function in the SDK.
* [Release notes](../sdk7/releases/releases.md): what changed in the SDK and the Creator Hub.
* [Version support](../sdk7/releases/version-support-agreement.md): how long each SDK version is supported.
* [Deprecated functions](../sdk7/interactivity/deprecated-functions.md): old functions, and what to use instead.
