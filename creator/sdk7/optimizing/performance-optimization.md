---
description: Optimize your scene to load fast and run smoothly for all players.
---

# Performance Optimization

There are several aspects you can optimize in your scenes to ensure the best possible experience for players who visit them. This document covers some best practices that can make a big difference in how fast your scene loads and how smoothly it runs for players that are on it or on neighboring scenes.

Keep in mind that many players may be visiting Decentraland using hardware that is not built for gaming, via the browser, or from the [mobile app](../../build-for-mobile/mobile-client/overview.md) on a phone — all of which limit how much processing power is available to your scene. The experience of visiting your scene should be smooth for everyone.

{% embed url="https://www.youtube.com/watch?v=tc1PwYKW1Kc" %}

Check out [Useful Resources](../getting-started/useful-resources.md) for tools that can help, like the Decentraland Scene Optimizer, which extracts, deduplicates, and compresses textures from your scene's 3D models.

{% hint style="info" %}
**📱 Mobile**: Phones are usually the most resource-constrained device. A scene that goes over the [mobile limits](scene-limitations.md#mobile-limits) still loads, but it may run poorly or run out of memory. See [Measure performance on a phone](#measure-performance-on-a-phone).
{% endhint %}

The Decentraland explorer enforces many optimizations at engine level. These optimizations make a big difference, but the challenge of rendering multiple user-generated experiences simultaneously in a browser is a big one. We need your help to make things run smoothly.

## Timing

### Video playing

Playing videos is one of the most expensive things for the engine to handle. If your scene includes videos, make sure that only _ONE_ VideoTexture is in use at a time. You can have dozens of planes sharing the same VideoTexture without significant impact on performance, but as soon as you add a second VideoTexture, its effects on framerate become very noticeable.

You should also avoid having videos playing in regions where they can't be seen. For example, if you have a screen indoors, toggle the video using a trigger area based on when the player walks in and out.

{% hint style="info" %}
**💡 Tip**: A trick several scenes have used is to stream a single video with multiple regions that are mapped differently to different planes. Each video screen uses [UV mapping](../3d-essentials/materials.md#using-textures) to only show a distinct part of the VideoTexture. Thanks to this, it can appear that there are separate videos playing without the cost of multiple VideoTextures.
{% endhint %}

{% hint style="info" %}
**💡 Tip**: When players are standing outside your scene, VideoTextures are not updated on every frame. This helps reduce the impact for surrounding scenes. It's nevertheless ideal only turn on the playing of any videos when players [step inside your scene](../interactivity/event-listeners.md#player-enters-or-leaves-scene) .
{% endhint %}

### Lazy loading

If your scene is large, or has indoor areas that are not always visible, you can choose to not load the entire set of entities from the very start. Instead, load the content by region as the player visits different parts of the scene. This can significantly reduce the load time of the scene, and also the amount of textures and 3D content that the engine needs to handle on every frame.

For example, the main building of a museum could load from the start, but the paintings on each floor only load for each player as they visit each floor.

See [this example scene](https://github.com/decentraland-scenes/lazy-loading) for how that might work.

For the best result in terms of avoiding hiccups, hide entities by switching their shape's `visible` property to false. With this approach, you add them to the engine when creating them, but you simply don't make their models visible.

An alternative is to not add the entities to the engine until needed. This may result in some hiccups when the entities appear for the first time, and they might also take a couple of seconds to become visible. The advantage of this approach is that it's a valid way to get around the [scene limitations](../optimizing/scene-limitations.md). Keep in mind that the scene limitations count is for the content that is being rendered in the scene at any given time, not for the total content that could be rendered. Loading and unloading parts of the scene should allow you to work around those limitations.

{% hint style="warning" %}
**📔 Note**: Entities that are not visible but are added to the engine do count towards the scene limitations.
{% endhint %}

You can also toggle animations on or off for entities that are far or occluded. For example, for an NPC that plays a very subtle idle animation, you could make it only play that animation when the player is at less than 20 meters away. Use a trigger area around the NPC and toggle its animations on or off accordingly.

{% hint style="info" %}
**💡 Tip**: When an entity is far away and small enough, it's culled by the engine. This culling helps at a drawcall level, removing entities from the engine is always better. This culling also doesn't take occlusion by other entities into account, so entities that are not so small but hidden by a wall are still rendered.
{% endhint %}

### Pre-load assets

If a model, sound or video only appears later in your scene, for example when a player opens a door, its download starts at that moment and the player has to wait for it. Use the [`AssetLoad` component](pre-load-resources.md) to download it ahead of time, while the player is busy with something else.

Only pre-load what isn't needed right away. Anything that's in the scene from the start is already being downloaded, and pre-loading too much at startup slows down the rest. See [Pre-load resources](pre-load-resources.md).

### Async blocks

Blocks of [async code](../programming-patterns/async-functions.md) don't block the progress of everything else while they wait: the scene keeps running, and the async block resumes when its awaited response arrives. Note that scenes run on a single thread, so this isn't parallel processing, it just avoids stalling the scene while waiting for external responses.

Any processes that rely on responses from asynchronous services, such as `getPlayerData()` or `getRealm()` should always run in async blocks, as they otherwise block the rest of the scene's loading while waiting for a response. The same applies to any calls to third party servers.

Note that the scene will be considered fully loaded when everything that isn't async is done. Async processes might still be running when the player enters the scene. Avoid situations where an async process results in the loading of an entity that could potentially get the player stuck inside of its geometry.

### Rely on Events

Try to make the scene's logic rely on listening to [events](../interactivity/event-listeners.md) as much as possible, instead of running checks every frame.

The `update()` function in a [system](../architecture/systems.md) runs on every frame, as many times per second as the engine renders frames (often 60 or more). Avoid doing recurring checks if you can instead subscribe to an event.

For example, instead of constantly checking the player's wearables, you can subscribe to the `onProfileChanged` event, and check the player's wearables only when they've changed.

If you must use a system, avoid doing checks or adjustments on every single frame. You can include a timer as part of the update function and only run the check once per every full second, or whatever period makes sense.

## Optimize 3D models

There are several ways in which your 3D models can be optimized to be lighter.

When working with the [Creator Hub](../../scene-editor/get-started/editor-installation.md), you can see stats about the resources used by 3D models in your scene, and if they pass any of the [scene limitations](../optimizing/scene-limitations.md).

![The scene metrics icon in orange, with a dot that marks a warning.](../../images/editor/triangle-limit1.webp)

Click the icon to view the details. The icon only works with the [Babylon renderer](../../scene-editor/get-started/about-editor.md#the-babylon-renderer).

![The Scene Optimization panel, with the triangles, entities, bodies, materials and textures of the scene next to the suggested numbers, the textures in orange, and a list of warnings.](../../images/editor/triangle-limit2.webp)

Here are some tips for improving on these metrics:

- When possible, share textures across 3D models. A good practice is to use a single texture as an atlas map, shared across all models in the scene. It's better to have 1 large shared texture of 1024x1024 pixels instead of several small ones.

  > Note: Avoid using the same image file for both the albedo texture and the normal map or the emissive map of a material. Use separate files, even if identical. Assigning a same image file to different types of texture properties may introduce unwanted visual artifacts when compressed to asset bundles.

- _.glb_ is a compressed format, it will always weigh less than a _.gltf_. On the other hand, with _.gltf_ it's easy to share texture images by exporting textures as a separate file. You can have the best of both worlds by using the [following pipeline](https://github.com/AnalyticalGraphicsInc/gltf-pipeline), that allows you to have _.glb_ models with external texture files.
- Avoid using blended transparencies. Blended transparencies have to bypass quite a few of the rendering optimizations. If possible, favor opaque or alpha tested geometry.
- Avoid skinned meshes. They can drag down the performance significantly.

{% hint style="info" %}
**💡 Tip**: Read more on 3D model best practices in the [3D Modeling section](../../3d-modeling/3d-models.md).
{% endhint %}

### Rescue a heavy model in Blender

When the stats point at one specific model, it's usually quicker to fix the model than to work around it in code. The most useful edits, in Blender or any similar tool:

- **Cut the triangle count** with the Decimate modifier. This is a rescue tool for models you already have. New models are better modeled low-poly from the start.
- **Resize textures** to a power of two, 1024x1024 or smaller, and repack them into the _.glb_.
- **Delete faces the player never sees**, such as the undersides and backs of props. Only duplicate faces for surfaces that players really see from both sides, since the engine always applies [back-face culling](#backface-culling).
- **Merge materials** into one, using a single atlas texture instead of one texture per part.
- **Strip out lights, cameras, and materials from `_collider` meshes.** The engine ignores them, so they are pure weight.

Check the triangle count and material count before and after, then export back over the same file. If a preview is running, it reloads with your changes.

### Reusing the same model many times

Scenes are often full of repeated content: lamp posts along a street, chairs in a room, trees in a park. The best way to build these is the simplest one — **give each copy its own entity, and point them all at the same _.glb_ file.**

```ts
// GOOD: one file, many entities
for (const position of lampPostPositions) {
  const lampPost = engine.addEntity()
  Transform.create(lampPost, { position })
  GltfContainer.create(lampPost, { src: 'assets/scene/lampPost.glb' })
}
```

The engine recognizes that these entities share a source. The file is downloaded once, converted to asset bundle once, and its meshes and textures are held in memory once — the twentieth lamp post costs almost nothing beyond its own position in the world. This also works across scenes: if a neighboring scene uses the same file, it's already in memory. Exporting twenty near-identical _.glb_ files instead means twenty downloads and twenty copies in memory.

What this **doesn't** save is draw calls. Twenty lamp posts are twenty objects to draw, whether they come from twenty entities or from a single _.glb_ that contains twenty lamp posts modeled into it. The only way to reduce that count is to join the meshes in your modeling tool, which is a real trade-off — see [Instancing vs Duplicating vs Merging](../../3d-modeling/meshes.md#instancing-objects-vs-duplicating-objects) for when it's worth it.

A few related tips:

- **Group into clusters rather than one giant model.** If you have a lot of scattered props, a good middle ground is one _.glb_ per group — a block of a street, a room's worth of furniture — instead of either one model per prop or one model for the whole scene. You cut down the number of objects while keeping each cluster small enough for culling to still do something useful.
- **Spawning many copies at once?** Pre-load the model first with the [`AssetLoad` component](pre-load-resources.md). The copies are then created from a model that's already in memory, instead of each one waiting on the same download. Building each copy still takes work, so a large burst can cost you a frame either way — pre-loading removes the wait for the file, not the cost of creating the copies.
- **One very large model is harder on the engine than many small ones.** The engine spreads the work of building your scene across frames to avoid stutters, but it can't split up a single huge model — that lands in one frame. Many smaller pieces load in smoothly; one monolithic piece is more likely to cause a visible hiccup.
- **Repeating a model doesn't introduce new textures or geometry.** Twenty lamp posts built from one model share that model's meshes and textures rather than adding to the set — the twentieth costs nothing in texture memory. Materials are the exception: the engine creates a material instance per rendered object in order to apply your scene's boundary clipping, so the material count follows the number of objects you render, not the number of models you use. Those instances still share the same textures and shader variants, so they cost a little memory rather than frame time. What pushes a scene against the texture [limit](scene-limitations.md) is having many _different_ models, each with its own bespoke set — so consolidating your scene around a smaller library of reused models helps there.

### Backface Culling

For performance optimization, Backface Culling will be set to **On** on **all** model's materials once rendered in the engine, independently of their settings.

If you expect to see the backface or insides of your models, duplicate the faces and invert the normals. In the Decentraland desktop explorer, turning backface culling off in your 3D tool, or setting the glTF `doubleSided` property, has no effect. The [Bevy renderer](../../scene-editor/get-started/about-editor.md#scene-renderer) in the Creator Hub does draw both sides of a `doubleSided` material, so the editor canvas can show faces that players won't see. Don't rely on `doubleSided`: duplicate the faces instead.

#### Troubleshooting

To verify if a scene has material Backface Culling issues, follow these steps:

1. Open up the `debug` panel in the scene.

- If the scene is published, type `/debug` command in the chat.
- If you are on Preview mode in the scene., click the Bug icon (<img src="../../images/debug-icon.webp" alt="debug icon" width="32" style="vertical-align: middle;" />) located in the top-right corner of the screen.

2. The debug panel will appear in the bottom-right corner of the screen.

3. Under **Current Scene**, click the **Backface debugger** button.

![](../../.gitbook/assets/debug-panel-backface-debugging.webp)

4. Toggle **Force Backface Culling**: It shows the materials rendered with Backface Culling On. This is the actual rendering once the Optimization is in production. Toggle On & Off to spot materials that need fixing.

5. Toggle the **Backface debugger** to easily spot materials that have Backface Culling Off. It highlights:

- **Red**: Materials that don't have Backface Culling set to **On**.
- **Green**: Materials with Backface Culling **On**.

<p align="center">
  <img src="../../.gitbook/assets/backface-culling-off.webp"
       style="width:120px; height:120px; object-fit:contain;" />
  <img src="../../.gitbook/assets/backface-culling-on.webp"
       style="width:120px; height:120px; object-fit:contain;" />
  <br/>
  <em>Material with Backface Culling Off (left) vs. Backface Culling On (right)</em>
</p>

### Asset Bundle conversion

Every time you publish a scene, the Decentraland content servers compress every _.gltf_ and _.glb_ model in it to asset bundle format. This format is _significantly_ lighter, making scenes a lot faster to load and smoother to run. The conversion starts immediately after each deployment. It usually takes just a few seconds, though it can take longer for very large scenes or when the servers are busy, as the conversion runs separately for each platform and may be queued behind other scenes. You can [check the conversion status](../../scene-editor/publish/publish-scene.md#check-the-conversion-status) of your scene directly.

The Desktop Explorer runs this same conversion locally when you preview your scene. This makes your preview smoother and lets you check for any issues with the compressed models before publishing. See [Preview with optimized assets](../getting-started/preview-scene.md#preview-with-optimized-assets).

{% hint style="info" %}
**💡 Tip**: When planning an event in Decentraland, publish your final version at least an hour in advance, so that the models are all converted to asset bundles by then and you have time to fix anything unexpected. If you don't want to spoil the surprise before the event, you can deploy a version of your scene that includes all the final 3D models in the project folder, but where these are not visible or where their size is set to 0.
{% endhint %}

{% hint style="warning" %}
**📔 Note**: If you make _any_ change to a 3D model file, even if just a name change, it will be considered a new file, and must be converted to asset bundle format again.
{% endhint %}

## Connectivity

If your scene connects to any 3rd party servers or uses the [messagebus](../networking/serverless-multiplayer.md#send-explicit-messagebus-messages) to send messages between players, there are also some things you might want to keep in mind.

- Your scene should only have one active WebSockets connection at a time.
- HTTP calls are funneled by the engine so that only one is handled at a time. Any additional requests are queued internally and must wait till other requests are completed. This queuing process is handled automatically, you don't need to do anything.
- When using the [messagebus](../networking/serverless-multiplayer.md#send-explicit-messagebus-messages) to send messages between players, be mindful that all messages are sent to all other players in the server island. Avoid situations where an incoming message directly results in sending another message, as the number of messages can quickly grow exponentially when there's a crowd in the scene.

## Scene UI

Scene UIs can become costly to render when they are made up of many individual elements. Keep in mind that each UI element requires a separate drawcall on the engine.

{% hint style="info" %}
**💡 Tip**: Try to merge multiple elements into one single image. For example if you have a menu with multiple text elements, it's ideal to have the text from the tiles and any additional images baked into the background image. That saves the engine from doing one additional drawcall per frame for each text element.
{% endhint %}

Avoid making adjustments to the UI on every frame, those are especially costly and can end up getting queued. For example, if there's a health bar in your UI that should shrink over period of time, players would probably not notice a difference between if it updates at 10 FPS instead of on every frame. The system that updates this bar can use a brief timer that counts 100 milliseconds, and only affect the UI when this timer reaches 0.

Avoid having many hidden UI elements, these also have an effect on performance even if not being rendered. When possible, try to create UI components on demand.

## Landscape terrain in Worlds

Scenes published to a [Decentraland World](../projects/kinds-of-project.md#decentraland-worlds) are surrounded by an auto-generated landscape of grassland, trees, and sea. Rendering this landscape consumes part of the player's rendering budget. If your scene doesn't need it, you can [disable the landscape terrain](../projects/scene-metadata.md#landscape-terrain) in your `scene.json` to free up those resources for your scene's own content.

## Monitor Performance

The best metric to know how well a scene is performing is the FPS (Frames Per Second). In preview, you can see the current scene FPS in the debug panel. You should aim to always have 30 FPS or more.

In the deployed scene, you can toggle the panel that shows these metrics by writing `/showfps` into the chat window.

### Scene Stats panel

When running a scene in preview on the desktop client, you can open a panel that shows live stats about the content in your scene. Click the stats icon in the top-right corner of the screen, next to the console and debug icons.

<img src="../../images/scene-stats-panel.webp" alt="Scene Stats panel" width="400" />

The panel counts the scene's triangles, entities, bodies, and textures against their limits, showing what percentage of each budget is in use. A value turns orange once it reaches 80% of its limit. It also shows plain counts of materials, geometries, colliders, and external videos or audios. Hover over the info icon next to each metric for an explanation of what it counts and why it matters.

The numbers update in real time as content loads and unloads, which makes the panel handy for checking how strategies like [lazy loading](performance-optimization.md#lazy-loading) affect what the engine is actually handling at any given moment. See [scene limitations](scene-limitations.md) for details on each limit. Keep in mind these are guidelines: exceeding one won't block your scene, but it can degrade performance for players. Phones have [budgets of their own](scene-limitations.md#mobile-limits).

### Measure performance on a phone

You can check how your scene performs on a phone without publishing it.

1. Open your scene in **Creator Hub**.
2. Click the arrow next to the **Play** button, choose **Show QR Code for Mobile**, and scan the code with your phone. See [Preview on a phone](../getting-started/preview-scene.md#preview-on-a-phone).
3. On your phone, open the **Scene Limits Preview** from the icon at the top right (a monitor with statistics in red).

![The scene limits panel in the mobile app](../../.gitbook/assets/mobile_scene_limits.webp)

{% hint style="warning" %}
**Keep Performance above 90% on High Graphics**

The **Performance** value is a percentage of the FPS budget set by the active graphic profile. A score of **100%** means the scene is hitting the full FPS target.

Always test on a mid-spec device like the **Samsung Galaxy A54** and aim for a **Performance score above 90% on the High graphic profile**. This ensures a smooth experience for the majority of mobile players. See [Phone requirements](../../build-for-mobile/mobile-client/overview.md#phone-requirements) for reference devices.

You can change the graphic profile from **In-Game Menu → Settings → Graphics → set Dynamic Graphics to Off → switch Profiles**.
{% endhint %}

The panel compares your scene with the [mobile limits](scene-limitations.md#mobile-limits).

### Messages between the scene and the engine

One of the main bottlenecks in a scene’s performance is usually the sending of messages between the scene’s code and the engine.

When you run a scene in preview, note that on the top-right corner it says “Y = Toggle Panel”. Hit Y on the keyboard to open a panel with some useful information that gets updated in real time.

As you interact with things that involve messages between the SDK and the engine, you’ll notice the ‘Processed Messages’ number grows. You should closely watch the ‘Pending on Queue’ number, it should always be 0 or close to 0. This tells you how many of these messages didn't get to be processed, and got pushed to a queue. If the ‘Pending on Queue’ count starts to grow, then you’ve entered the danger zone and should think about doing more optimizations to your scene.

{% hint style="warning" %}
**📔 Note**: Don’t keep the panel open while you’re not using it, since it has a negative impact on performance.
{% endhint %}

Keep in mind that the performance you experience in preview may differ from that in production:

- Surrounding neighboring scenes might have a negative impact
- The compression of the scenes' 3D models into asset bundles can have a positive impact
- Some players visiting your scene may be running on less powerful hardware

It's always a good practice to try deploying your scene first to a [Decentraland World](../projects/kinds-of-project.md#decentraland-worlds) to do some more thorough testing.

Always ask players for feedback. Never take for granted that how you experience the scene is the same for everyone else.

## Help players adjust their settings

Even a well optimized scene can run poorly on low-end hardware, or when the player has their graphics settings set too high for their machine. You can help these players by detecting a low frame rate from your scene's code and showing a UI tip that recommends lowering their graphics settings, with a button that opens the Explorer's settings panel directly via [`openExplorerUi()`](../interactivity/event-listeners.md#open-explorer-panels).

Your scene can measure the Explorer's frame rate with the [`EngineInfo`](../interactivity/runtime-data.md#the-engineinfo-component) component: `frameNumber` counts the frames the Explorer renders, and `totalRuntime` counts seconds. In the example below, if the average is under 20 FPS for a 5 second period, the scene displays a UI prompt. Clicking the prompt's button opens the settings panel. That click is the [player action](../interactivity/event-listeners.md#only-a-player-action-can-open-a-panel) that `openExplorerUi()` requires, so the call must happen directly inside the button's handler.

Don't count how many times your own system runs instead. The Explorer runs the scenes the player isn't standing in at a reduced rate, so a tick counter reads as a low frame rate on any machine. `frameNumber` isn't affected by that, because it counts the Explorer's frames, not your scene's ticks. Even so, treat the result as a rough signal that something is wrong, not a precise measurement.

The example also starts over while the scene is hidden, for example behind the loading screen. It skips the first 5 second window after each loading screen, which can still include assets loading in, and shows the prompt only once per session. It never shows the prompt on the mobile app, which can't open the settings panel from a scene.

```tsx
import { engine, EngineInfo, ExplorerUi } from '@dcl/sdk/ecs'
import { openExplorerUi } from '~system/RestrictedActions'
import { isMobile } from '@dcl/sdk/platform'
import ReactEcs, { Button, Label, ReactEcsRenderer, UiEntity } from '@dcl/sdk/react-ecs'

let showSettingsTip = false
let tipAlreadyShown = false

// Measure the Explorer's average FPS over 5 second windows
let windowStartFrame = -1
let windowStartTime = 0
let firstWindow = true

engine.addSystem(() => {
  const info = EngineInfo.getOrNull(engine.RootEntity)
  if (!info || tipAlreadyShown || isMobile()) return
  // Start over while the scene is hidden, for example behind the loading screen
  if (info.sceneHidden) {
    windowStartFrame = -1
    // Skip the first window after every loading screen, not only the first one
    firstWindow = true
    return
  }
  if (windowStartFrame < 0) {
    windowStartFrame = info.frameNumber
    windowStartTime = info.totalRuntime
    return
  }
  const elapsed = info.totalRuntime - windowStartTime
  if (elapsed > 0 && elapsed < 5) return
  // A window far longer than 5 s (scene paused, clock changed) says nothing: drop it
  const valid = elapsed >= 5 && elapsed < 10
  // Skip the first window: it can include the scene's loading, slow on any machine
  if (valid && !firstWindow && (info.frameNumber - windowStartFrame) / elapsed < 20) {
    showSettingsTip = true
    tipAlreadyShown = true
  }
  if (valid) firstWindow = false
  windowStartFrame = info.frameNumber
  windowStartTime = info.totalRuntime
})

ReactEcsRenderer.setUiRenderer(() => (
  <UiEntity
    uiTransform={{
      display: showSettingsTip ? 'flex' : 'none',
      flexDirection: 'column',
      positionType: 'absolute',
      position: { top: 40, right: 40 },
      // Fixed sizes: text doesn't size its container the same way on every explorer
      width: 320,
      height: 112,
      padding: 10,
    }}
    uiBackground={{ color: { r: 0, g: 0, b: 0, a: 0.8 } }}
  >
    {/* Two lines of text at fontSize 16 */}
    <Label
      value="Running slow? Try lowering your graphics settings."
      fontSize={16}
      uiTransform={{ width: 300, height: 48 }}
    />
    <UiEntity uiTransform={{ flexDirection: 'row', width: 300, height: 36, margin: { top: 8 } }}>
      <Button
        value="Open Settings"
        fontSize={16}
        // Button text stays on one line, with spare width around it
        textWrap="nowrap"
        uiTransform={{ width: 150, height: 36 }}
        onMouseDown={() => {
          // Call it first, before anything else in the handler
          void openExplorerUi({ ui: ExplorerUi.EU_SETTINGS })
          showSettingsTip = false
        }}
      />
      <Button
        value="Dismiss"
        fontSize={16}
        textWrap="nowrap"
        uiTransform={{ width: 100, height: 36, margin: { left: 8 } }}
        onMouseDown={() => {
          showSettingsTip = false
        }}
      />
    </UiEntity>
  </UiEntity>
))
```

{% hint style="info" %}
**💡 Tip**: Only show this kind of prompt once, and let players dismiss it. A recurring popup on a machine that's already struggling only makes the experience worse.
{% endhint %}

## Optimize with AI

An AI agent can handle much of the measuring and fixing described on this page for you. Decentraland provides [AI skills](../getting-started/vibe-coding.md#install-skills-for-any-ai-agent) that teach coding agents (like Claude Code or Cursor) how to optimize scenes, and the desktop client includes an [MCP server](../getting-started/vibe-coding.md#let-the-ai-see-your-scene-in-world) that lets the agent inspect and measure your running scene directly.

With the `optimize-scene` and `unity-explorer-mcp` skills installed and the MCP server connected, an agent can:

- **Check the scene against its content budgets**: it reads the same live stats as the Scene Stats panel and compares them to the [scene limitations](scene-limitations.md), so it can tell you which budget is running tight.
- **Find the assets responsible**: it ranks the 3D models in your scene by how many triangles, materials, and draw calls each one contributes, including what's visible from a specific viewpoint, so it knows exactly which models to optimize first.
- **Measure the real frame rate**: it positions the player at any spot in the scene and samples the FPS a player actually experiences there, including momentary stutters.
- **Verify its own work**: after each change it can re-measure, so its recommendations and fixes are backed by real numbers instead of guesses.

This turns optimization into something you can simply ask for:

> "Check if my scene is within limits, find whatever is dragging the frame rate down near the spawn point, fix it, and show me before and after numbers."

### Let the agent edit models in Blender

The Decentraland tools tell the agent which models are the heaviest, but they don't edit the models themselves. To go further, [install Blender](../getting-started/vibe-coding.md#create-3d-models-with-blender). The agent can run it in the background, or work in your open Blender window through the [Blender MCP server](https://www.blender.org/lab/mcp-server/). This allows the agent to open a heavy model in Blender, reduce its triangle count, merge its materials, or shrink its textures, and export the result back into the scene as a `.glb` file, where it can then re-measure the frame rate in-world.

Keep in mind that automated mesh edits can visibly change how a model looks, so always review the results and keep backups of your original files.
