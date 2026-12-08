---
id: ground-navigation-lab
name: NPC navigation recipes
description: Build ground navigation for SDK7 NPCs with playable recipes for stacked floors, changing
  geometry, and server-owned movement in multiplayer.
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

Make NPCs reach the right floor, reroute when a bridge breaks, or move consistently for everyone in a multiplayer match. **Ground Navigation Lab** gives you playable SDK7 recipes, code you can adapt, and checks to run in your own scene.

- [Start with your AI agent](#add-npc-navigation-with-an-ai-agent)
- [Try the recipes in Explorer on Zone](https://decentraland.zone/jump/?dclenv=zone&realm=sdk7testscenes.dcl.eth&position=95,-11)
- [Run shared NPCs on the Multiplayer Server](#run-shared-npcs-on-the-multiplayer-server)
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

If the NPCs are shared by all players, also say where their movement is owned. For an authoritative scene, tell the agent: “Use the server's collision geometry for these NPCs. Check that clients receive the server's position and that the NPC stops or takes a safe route when blocked.”

Ask the agent to inspect your colliders and movement code, recommend a recipe, and explain what it will reuse. After integration, run the normal and blocked cases in your target Explorer.

If the closest recipe falls short, tell the agent which check fails. Ask it to compare a small extension of that recipe with one [alternative approach](#adapt-a-recipe-or-try-another-approach) using the same level and NPC settings.

## Find a recipe for your scene

| What you need | Recipe to try |
| --- | --- |
| Keep NPCs out of walls and send them to the intended floor | **Two floors · navcat live** for a first route. When two targets share a horizontal position, try **Traversal tests → Creator recipes → SDK7 authoring → Click destination on stacked floors**. [Floor selection recipe](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/docs/recipes.md#recipe-click-floor) |
| Have the server control NPCs and sync their positions to players | [Move an NPC on the Multiplayer Server](#run-shared-npcs-on-the-multiplayer-server) shows server-side routing, collision checks, and recovery when the NPC gets stuck. |
| Rebuild routes after buildings move or walkable geometry changes | [Procedural GLB buildings](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/docs/procedural.md#procedural-glb-buildings) uses one layout for placing models and baking their collision geometry. |
| Reroute NPCs around a broken bridge | [Destructible bridge](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/docs/procedural.md#wide-destructible-bridge) shows an NPC stop before stepping onto missing support, then detour once its new route is ready. When damage narrows the passage further, only the scout fits. |
| Time a transfer between lifts | [Two timed lifts](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/docs/procedural.md#timed-transfer-between-two-lifts) exercises boarding, waiting, and a ramp fallback when the landing is blocked. |
| Jump between platforms | [Run-up and crouch jump and Chained jumps](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/docs/recipes.md#traversal-and-recovery) show what the movement controller checks before committing to a jump, including run-up, clearance, and room to land and brake. Try **Run-up obstructed** and **Landing too short** to see how the NPC refuses an unsafe jump. |
| Crouch under a low beam | [Stand, crouch, stand](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/docs/recipes.md#recipe-crouch) uses an NPC controller that switches to a shorter collision shape and stands once the whole body clears the beam. The recipe uses a bypass if the NPC cannot fit. |
| Have one NPC hold a door for another | [Helper door delivery](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/docs/htn-delivery.md) shows how the planner can choose a ramp when the helper becomes unavailable. |

The jump examples connect walkable surfaces through authored traversal actions. Your NPC's movement controller executes the jump. Free flight, gliding, and swimming are outside the lab's scope.

The [full Cookbook](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/README.md#find-your-recipe) also covers climbs, narrow passages, and crowds. If the closest recipe falls short, [see what to extend or replace](#adapt-a-recipe-or-try-another-approach).

## Run shared NPCs on the Multiplayer Server

Use the **authoritative server recipe** when the server decides where NPCs move and sends their accepted positions to clients. A separate SDK7 preview runs navcat and checks each movement step against the server's current collision geometry. The lab verified eight cases on a local Bevy Multiplayer Server with a separate Bevy client receiving the results.

- **Bake from the same boxes the server uses for collision.** Check narrow doors, low rails, and corners with your actual NPC size. Cell size and bake radius together can close a doorway that the body should fit through. [Bake a box blockout](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/docs/blockout-navigation.md)
- **Recover when a bot stops making progress.** Check that the NPC's full body can clear its next step. If it gets stuck, try a bounded local repair to the same goal. If recovery fails, let HTN pick another goal or stop the NPC safely. The example checks progress every movement tick and shares a repair budget across NPCs. [Run the separate server preview](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/docs/authoritative-navigation.md#run-it)

## See how an NPC handles a changing level

Open [Ground Navigation Lab in Explorer on Zone](https://decentraland.zone/jump/?dclenv=zone&realm=sdk7testscenes.dcl.eth&position=95,-11), then choose **Traversal tests → Procedural GLB buildings**.

1. **Start with the intact layout.** The yellow NPC detours around a wall. The cyan NPC climbs the ramp to the upper deck.
2. **Remove wall and replan.** The yellow NPC can take the shortcut through the opening.
3. **Remove ramp and replan.** The cyan NPC waits on the ground. The upper deck still supports local routes, but it can no longer be reached from below.

**When should you rebake after spawning a GLB?** Update navigation when a model changes walkable support or clearance. For buildings you rearrange between rounds, extract each model's collider triangles once offline with the kit's `glb-surfaces.mjs`. A loaded `GltfContainer` gives scene code no access to Explorer's collider triangles. Use the same layout transforms to place the models and their collision templates, then bake before releasing the NPCs. Use raycasts to check walls and support after the models load. [Adapt the procedural GLB recipe](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/docs/procedural.md#spawn-move-or-remove-glbs-at-runtime)

## Copy a starter

Use **navcat** for a JavaScript-only first integration. Try **patched Detour** if you already use a Recast/Detour pipeline or need one of its specific queries. Both copy kits provide prepared-mesh route queries and a two-floor follower. Use the individual recipes to add gameplay such as lift boarding, coordination, or updates to the mesh.

To compare the runtimes on the same fixture, run **Two floors · navcat live** and **Two floors · Detour live** in Explorer. Both check an upper-floor arrival and an isolated platform. Use the [performance guide](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/docs/performance.md) to measure your own geometry, NPC count, and target client. [Copy a kit and bake your level](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/README.md#choose-and-copy-a-navigation-kit)

## Adapt a recipe or try another approach

- **Add the behavior you need to an existing kit.** Keep navcat or Detour for the route and take the relevant movement code from a recipe. For example, a guard that gets stuck at a new wall can keep its goal while a local grid or visibility search repairs the route. [See the same-goal repair example](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/docs/authoritative-navigation.md#choose-how-to-repair-a-route)
- **Borrow a mechanism.** If the bottleneck is updating one floor after an edit, start with the lab's dirty-tile fixture. For [tile and layer updates](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/docs/future-work.md#which-approach-to-investigate), look at rbfx, recast4j, and DotRecast. For [region stitching and publishing mesh snapshots](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/docs/future-work.md#what-runs-today-and-what-to-port), look at Godot's NavigationServer3D.
- **Compare a different search or geometry model.** Try the Polyanya reference for shorter routes on prepared planar polygons, the DotsNav/LCT probe for local edits with several NPC sizes, or the live room and cell graph recipes for authored transitions. Start with one lab fixture and compare the same inputs and blocked case. [See which approaches run in SDK7 and which need a port](https://github.com/decentraland/sdk7-test-scenes/blob/main/scenes/95,-11-ground-navigation/docs/future-work.md#what-runs-today-and-what-to-port)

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
