---
id: ground-navigation-lab
name: NPC navigation recipes
description: Build ground navigation for SDK7 NPCs with playable recipes for stacked floors, lifts,
  changing geometry, and coordinated movement.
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

# NPC navigation recipes

Make NPCs reach the right floor, reroute when a bridge breaks, wait for a lift, or help each other through a door. **Ground Navigation Lab** gives you playable SDK7 recipes, code you can adapt, and checks to run in your own scene.

- [Start with your AI agent](#add-npc-navigation-with-an-ai-agent)
- [Try the recipes in Explorer on Zone](https://decentraland.zone/jump/?dclenv=zone&realm=sdk7testscenes.dcl.eth&position=95,-11)
- [Browse the Cookbook by gameplay problem](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/README.md#find-your-recipe)

<!-- example-context:start -->
## Project information

**Maintained by:** Decentraland

[View source](https://github.com/decentraland/sdk7-test-scenes/tree/main/scenes/95,-11-ground-navigation)

**License:** [MIT](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/LICENSE). Check upstream terms before reuse; code and assets may have different terms.
<!-- example-context:end -->

## Add NPC navigation with an AI agent

Share this page with your coding agent and describe what your NPC needs to do. Include what can change during play and what the NPC should do when it gets stuck. For example:

> Help my guards patrol two floors in my Decentraland scene. When a security door closes, they should take the stairs or wait on safe ground if the upper floor is cut off. Use the Ground Navigation Lab Cookbook to pick and adapt a recipe. Test that the guards reach the right floor and handle the blocked route safely.

Ask the agent to inspect your colliders and movement code, recommend a recipe, and explain what it will reuse. After integration, run the normal and blocked cases in your target Explorer.

## Find a recipe for your scene

| What you need | Recipe to try |
| --- | --- |
| Keep NPCs out of walls and send them to the intended floor | **Two floors · navcat live** for a first route. Try [Click destination on stacked floors](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/docs/recipes.md#recipe-click-floor) when two targets share the same horizontal position. |
| Rebuild routes after buildings move or walkable geometry changes | [Procedural GLB buildings](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/docs/procedural.md#procedural-glb-buildings) uses one layout for placing models and baking their collision geometry. |
| Keep an NPC from following a stale route over a broken bridge | [Destructible bridge](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/docs/procedural.md#wide-destructible-bridge) checks that the NPC stops before the missing support. |
| Time a transfer between lifts | [Two timed lifts](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/docs/procedural.md#timed-transfer-between-two-lifts) exercises boarding, waiting, and a ramp fallback when the landing is blocked. |
| Have one NPC hold a door for another | [Helper door delivery](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/docs/htn-delivery.md) shows how the planner can choose a ramp when the helper becomes unavailable. |

The [full Cookbook](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/README.md#find-your-recipe) also covers jumps, climbs, narrow passages, and crowds.

## See how an NPC handles a changing level

Open [Ground Navigation Lab in Explorer on Zone](https://decentraland.zone/jump/?dclenv=zone&realm=sdk7testscenes.dcl.eth&position=95,-11), then choose **Traversal tests → Procedural GLB buildings**.

1. **Start with the intact layout.** The yellow NPC detours around a wall. The cyan NPC climbs the ramp to the upper deck.
2. **Remove wall and replan.** The yellow NPC can take the shortcut through the opening.
3. **Remove ramp and replan.** The cyan NPC waits on the ground. The upper deck still supports local routes, but it can no longer be reached from below.

For your own level, use the same layout transforms to place models and feed their collider triangles to the bake. Recheck affected routes when walkable geometry changes. [Adapt the procedural GLB recipe](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/docs/procedural.md#spawn-move-or-remove-glbs-at-runtime)

## Copy a starter

Use **navcat** for a JavaScript-only first integration. Try **patched Detour** if you already use a Recast/Detour pipeline or need one of its specific queries. Both copy kits provide prepared-mesh route queries and a two-floor follower. Use the individual recipes to add gameplay such as lift boarding, coordination, or updates to the mesh.

To compare the runtimes on the same fixture, run **Two floors · navcat live** and **Two floors · Detour live** in Explorer. Both check an upper-floor arrival and an isolated platform. Use the [performance guide](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/docs/performance.md) to measure your own geometry, NPC count, and target client. [Copy a kit and bake your level](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/README.md#choose-and-copy-a-navigation-kit)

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
