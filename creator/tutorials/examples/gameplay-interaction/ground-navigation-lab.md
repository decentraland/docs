---
id: ground-navigation-lab
name: Ground Navigation Lab
description: Compare SDK7 NPC routes on stacked floors and changing layouts, then copy a navcat or
  patched Detour starter into your scene.
tags: [ npc, movement, collision, performance ]
source: https://github.com/decentraland/sdk7-test-scenes/tree/main/scenes/95,-11-ground-navigation
license:
  status: identified
  name: MIT
  url: https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/LICENSE
highlights:
  - title: Compare the same two-floor route with both engines
    description: Open the prepared mesh for the selected backend and run the same SDK7 example against each one.
    context: The lab uses a shared fixture and follower. Its startup and timings depend on the target client.
    tags: [ npc, movement, performance ]
    references:
      - label: Two-floor backend wiring
        url: https://github.com/decentraland/sdk7-test-scenes/blob/451e0f341ebd8111fb82c481f37703775a862ecd/scenes/95,-11-ground-navigation/src/navmesh/examples/live-comparison.ts#L8-L19
  - title: Share a generated layout between GLBs and the navigation bake
    description: Place collider templates with the same transforms used by the scene, then rebuild when a wall or ramp is removed.
    context: The example extracts triangles offline from known models. SDK raycasts check the loaded colliders in the live test.
    tags: [ npc, collision ]
    references:
      - label: Generated layout and collision templates
        url: https://github.com/decentraland/sdk7-test-scenes/blob/451e0f341ebd8111fb82c481f37703775a862ecd/scenes/95,-11-ground-navigation/src/procedural/glb-round-layout.ts#L19-L63
      - label: SDK model placement and collider checks
        url: https://github.com/decentraland/sdk7-test-scenes/blob/451e0f341ebd8111fb82c481f37703775a862ecd/scenes/95,-11-ground-navigation/src/procedural/glb-round-scene.ts
---

# Ground Navigation Lab

Give an NPC a route around walls, up a ramp or to a goal on another floor. Ground Navigation Lab lets you compare two SDK7 navigation engines on the same level, then take the starter and recipe that fit your own scene.

- [Play the shared test build in Zone](https://decentraland.zone/jump/?dclenv=zone&realm=sdk7testscenes.dcl.eth&position=95,-11)
- [Browse the navigation cookbook by gameplay problem](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/README.md#find-your-recipe)
- [Choose an engine and copy a starter](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/README.md#choose-and-copy-a-navigation-kit)

<!-- example-context:start -->
## Project information

**Maintained by:** Decentraland

[View source](https://github.com/decentraland/sdk7-test-scenes/tree/main/scenes/95,-11-ground-navigation)

**License:** [MIT](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/LICENSE). Check upstream terms before reuse; code and assets may have different terms.
<!-- example-context:end -->

## Try it in Explorer

1. Open **Traversal tests → Two floors · navcat live**. Watch the yellow NPC reach the upper deck. The isolated platform should report **unreachable**. Both outcomes are part of the pass check.
2. Switch to **Two floors · Detour live** and repeat. Both engines use the same test and follower. The panel reports a batch of 64 route queries.
3. If your game places buildings between rounds, open **Procedural GLB buildings**. The ground NPC initially detours around a wall. Select **Remove wall and replan** to open the shortcut. Then select **Remove ramp and replan** to cut off the upper deck from the ground while preserving routes on the deck itself.

## Choose a recipe for your scene

| What your NPC needs to do | Start here |
| --- | --- |
| Walk around static walls and reach the right floor | Copy the **navcat** starter for an all-JavaScript runtime. Run the two-floor check, then [bake your level's GLB colliders](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/README.md#use-your-own-glb-level). |
| Use a Recast/Detour pipeline or a Detour-specific query | Try the **patched Detour** starter and verify WebAssembly startup on your target Explorer. [Engine selection and trade-offs](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/README.md#choose-an-engine) |
| Walk through a generated or changing level | Compare a full round bake, prepared rooms joined by explicit transitions, and local updates. Use the same layout for Explorer entities and collision geometry supplied to the bake. [Procedural floor and GLB recipes](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/docs/procedural.md) |
| Coordinate a route with another NPC | Try **Helper door delivery**. The HTN planner chooses a delivery method and the movement controller executes it. If the helper becomes unavailable, the planner can choose the ramp. [HTN and navigation walkthrough](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/docs/htn-delivery.md) |

Use the [performance and evidence guide](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/docs/performance.md) to compare route queries, bake work and update latency. The recorded Node measurements use fixed lab fixtures. Measure your own geometry, agent count and target client before choosing. The copied kits include live SDK7 runtimes for navcat and patched Detour. Godot and landmass are covered by standalone comparisons and recorded scene replays.

## Add it with an AI agent

Share this page and the [scene cookbook](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/README.md) with your agent. Describe what the NPC should do and how the level can change. For example:

> Give my guard a route from the ground floor to the upper deck. Use Ground Navigation Lab to pick a starter. Use my level's collider geometry and verify one reachable upper-floor target and one deliberately disconnected target.

The starter provides route queries and an example follower. Your scene chooses goals, connects movement to gameplay and decides when a route needs to be updated. Check the [third-party notices](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/third-party-notices.txt) alongside the scene license when you copy a kit.

<!-- example-highlights:start -->
## Explore the code

These links point to a specific source snapshot so the explanations remain useful as upstream development continues. They are learning references, not a security assessment.

### Compare the same two-floor route with both engines

Open the prepared mesh for the selected backend and run the same SDK7 example against each one.

**Project context:** The lab uses a shared fixture and follower. Its startup and timings depend on the target client.

**Source references:**

- [Two-floor backend wiring](https://github.com/decentraland/sdk7-test-scenes/blob/451e0f341ebd8111fb82c481f37703775a862ecd/scenes/95,-11-ground-navigation/src/navmesh/examples/live-comparison.ts#L8-L19)

### Share a generated layout between GLBs and the navigation bake

Place collider templates with the same transforms used by the scene, then rebuild when a wall or ramp is removed.

**Project context:** The example extracts triangles offline from known models. SDK raycasts check the loaded colliders in the live test.

**Source references:**

- [Generated layout and collision templates](https://github.com/decentraland/sdk7-test-scenes/blob/451e0f341ebd8111fb82c481f37703775a862ecd/scenes/95,-11-ground-navigation/src/procedural/glb-round-layout.ts#L19-L63)
- [SDK model placement and collider checks](https://github.com/decentraland/sdk7-test-scenes/blob/451e0f341ebd8111fb82c481f37703775a862ecd/scenes/95,-11-ground-navigation/src/procedural/glb-round-scene.ts)

<!-- example-highlights:end -->
