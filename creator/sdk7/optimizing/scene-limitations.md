---
description: >-
  How much content fits in a scene: the guidelines for each parcel, the
  recommended budgets for phones, and the file limits for publishing.
---

# Scene Limits

There are four kinds of limits. They have different consequences if you go over them:

| Limit | What it covers | If you go over it |
| --- | --- | --- |
| [Guidelines per parcel](#guidelines-per-parcel) | Triangles, entities, meshes, materials, textures | You see a warning. The scene still publishes and loads, but may run slower. |
| [Height](#height) | How tall the scene is | Anything above the limit is cut off, on published scenes. |
| [Mobile limits](#mobile-limits) | The same kinds of content and more, with fixed numbers for the whole scene | You see a warning in the mobile preview. The scene still loads, but on a phone it may run poorly or run out of memory. |
| [File limits](#file-limits) | The size and number of files you upload | You can't publish until you're under the limit. |

The numbers for content are recommendations, on computers and on phones: nothing blocks a scene that goes over them. What counts is that your scene runs smoothly. See [Performance Optimization](performance-optimization.md) for how to get there.

## Guidelines per parcel

These guidelines help your scene run well for everyone, also next to other scenes. They grow with the number of parcels: the larger the scene, the more it can hold.

Below is the recommended maximum of each kind of content that your scene renders at the same time:

> _n_ represents the number of parcels that a scene occupies.

* **Triangles:** `n x 10000` Total amount of triangles for all the models in the scene.
* **Entities:** `n x 200` Amount of entities in the scene.
* **Bodies:** `n x 300` Amount of meshes in the scene.
* **Materials:** `log2(n+1) x 20` Amount of materials in the scene. It includes materials imported as part of models.
* **Textures:** `log2(n+1) x 10` Amount of textures in the scene. It includes textures imported as part of models.

> Important: Only entities that are currently being rendered in the scene are counted for these guidelines. If your scene switches between 3D models, what matters is the rendered models at any point in time, not the total sum. Player avatars and any items brought by a player from outside the scene don't count either.

### See your scene's numbers

When working with the [Creator Hub](../../scene-editor/get-started/editor-installation.md), you can see stats about the resources used by 3D models in your scene, together with the guidelines for your scene.

![The scene metrics icon in orange, with a dot that marks a warning.](../../images/editor/triangle-limit1.webp)

Click the icon to view the details. The icon only works with the [Babylon renderer](../../scene-editor/get-started/about-editor.md#the-babylon-renderer).

![The Scene Optimization panel, with the triangles, entities, bodies, materials and textures of the scene next to the suggested numbers, the textures in orange, and a list of warnings.](../../images/editor/triangle-limit2.webp)

{% hint style="info" %}
**💡 Tip**: For all the specific numbers per parcel count, see this [reference table](https://docs.google.com/spreadsheets/d/1BTm0C20PqdQDAN7vOQ6FpnkVncPecJt-EwTSNHzrsmg/edit#gid=0)
{% endhint %}

## Height

The maximum height depends on where you publish:

* **Genesis City:** `log2(n+1) x 20` meters. For example, a scene can be 20 meters tall on 1 parcel, 31 on 2, 46 on 4, 66 on 9, and 81 on 16.
* **Worlds:** `330 meters`, regardless of how many parcels the scene occupies.

{% hint style="warning" %}
**📔 Note**: The height limit doesn't stop you from publishing, but anything above it isn't visible. The local preview always uses 330 meters, so a tall scene can look complete in preview and lose its top once you publish it to Genesis City.
{% endhint %}

Entities placed higher than 200 meters may suffer multiplayer sync issues. Keep any content that players interact with or that is synced between players below that height.

## Mobile limits

Phones have less memory and graphics power than computers, so they have recommended budgets of their own. They're fixed numbers for the whole scene: they don't grow with the number of parcels.

When you preview your scene on a phone, a panel compares it with these numbers:

- Over a **soft limit**, the value turns orange.
- Over a **hard limit**, the value turns red.

The scene still loads in both cases, but over a hard limit it may run poorly, or run out of memory and close the app. Players don't see this panel.

| Metric | Soft Limit | Hard Limit |
| --- | --- | --- |
| Triangles | 1,000,000 | 1,200,000 |
| Entities | 4,800 | 6,000 |
| Meshes (bodies) | 2,400 | 3,000 |
| Geometries | 1,000 | 2,000 |
| Materials | 400 | 500 |
| Textures | 400 | 500 |
| Colliders | 1,200 | 1,500 |
| VFX emitters | 8 | 10 |
| Live particles | 25,000 | 50,000 |
| Light sources | 8 | 16 |
| Shadow lights | 2 | 4 |
| Content size | 120 MB | 150 MB |
| External content | 40 MB | 50 MB |
| Memory (process RSS) | 1,638 MB | 2,048 MB |
| Draw calls | 1,000 | 2,000 |
| Performance (higher is better) | 90% | 85% |

A large scene can be within its guidelines per parcel and still be over a mobile limit. For example, 10,000 triangles per parcel add up to the 1,200,000 hard limit at 120 parcels. To see your scene's numbers on a phone, see [Measure performance on a phone](performance-optimization.md#measure-performance-on-a-phone).

### Lights and particles

The light rows count **authored** scene content, not what the engine ends up running. Each graphic profile activates only a budget of the nearest light sources (0 on Very Low up to 8 on High) and may disable shadows entirely — so a scene that authors 20 lights still pays their scene cost even though at most 8 emit light at once. Author to the limit, don't rely on the runtime budget.

Particles are capped at runtime too: at most 5,000 particles per emitter and 50,000 per scene, and fewer on the lower graphic profiles. Anything authored above those caps is silently clamped, so exceeding them only wastes scene budget.

### Mesh compression

{% hint style="warning" %}
**📱 Draco-compressed meshes on the [mobile client](../../build-for-mobile/mobile-client/overview.md) require asset optimization.** glTF/GLB models that use [Draco](https://google.github.io/draco/) mesh compression load on the Decentraland mobile app only after they've been processed through the asset optimization pipeline. If your Draco-compressed models fail to load on mobile, verify they've been optimized — or export your models **without** Draco compression to avoid the step entirely. Other forms of glTF optimization (quantization, texture compression, mesh decimation) are unaffected.
{% endhint %}

## File limits

These limits are checked when you publish, and going over any of them blocks the publish. The total size and the number of files depend on where you publish:

* **Total file size:** In Genesis City -`15 MB per parcel - 300 MB max`. For Worlds, see [World size](#world-size). Total size of the files uploaded to the content server. Includes 3D models and audio. Doesn't include files that aren't uploaded, such as node.js packages. You can see the full list of files being published and their sizes before you confirm a deployment.
* **File count:** In Genesis City, `200 files per parcel`. In Worlds, `10,000 files` for the whole scene, regardless of its parcels. Total count of the files uploaded. Includes 3D models and audio. Doesn't include files that aren't uploaded, such as node.js packages.
* **Max file size** `50 MB per file` No individual file of any type in the scene can exceed 50 MB. Small scenes are restricted further because the file mustn't exceed their Total File Size limit (For example, a single-parcel scene is limited to 15 MB total).

{% hint style="info" %}
**💡 Tip**: Not all files in your scene project folder count for the file size limit, only those that are uploaded to servers. All of the contents of the _node\_modules_ folder, which are very large, are dependencies that are not uploaded and therefore don't count. The same applies to any files in the `/src` folder, since the source code is not uploaded.

You can list any other files or folders you want to exclude from being uploaded in the `.dclignore` file in your project. Note that `.dclignore` also applies to the local preview, so don't list anything your scene actually loads. See [The dclignore file](../projects/scene-files.md#the-dclignore-file).
{% endhint %}

### World size

For scenes in Worlds, the total file size depends on your [World storage budget](../../scene-editor/publish/manage-lands-and-worlds.md#world-storage-budget) instead of on the number of parcels.

All other guidelines in Worlds are per parcel, including triangles, materials, etc. Since adding more parcels to a world is free, you can add up to 100x100 parcels (10,000 total) to your scene, and have the corresponding guidelines for that parcel count.

## Scene boundaries

When running a preview, any content that is located outside the parcel boundaries is highlighted in red when rendered. If any content is outside these boundaries, that part of your content won't be rendered when players visit your scene.

If the tip of a large object leaves the boundaries, this tip will be sliced off the object.

A single parcel scene measures 16 meters x 16 meters. If the scene has multiple parcels, the dimensions vary depending on the arrangement of the parcels.

It's possible to position entities underground, to either hide them or to have only a portion of them emerge. A scene can't have tunnels that go below the default ground height, players can't travel below the `y = 0` height.

## Texture size constraints

Texture sizes must use width and height numbers (in pixels) that match the following numbers:

```
1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024
```

> This sequence is made up of powers of two: `f(x) = 2 ^ x` . 1024 is the maximum number we allow for a texture size, textures larger than that are scaled down by the asset bundle conversion process. This is a fairly common requirement among other rendering engines, it's there due internal optimizations of the graphics processors.

The width and height don't need to have the same number, but they both need to belong to this sequence.

**The recommended size for textures is 1024x1024**, we have found this to be the optimal size to be transported through domestic networks and to provide reasonable loading/quality experiences.

Examples of other valid sizes:

```
32x32
64x32
512x256
512x512
1024x1024
```

{% hint style="warning" %}
**📔 Note**: Although textures of arbitrary sizes sometimes work, they are also often rendered with bugs and are more unstable. We strongly advise that all your textures match these sizes.
{% endhint %}

## Shader limitations

3D models used in decentraland must use supported shaders and materials. See [3D model materials](../../3d-modeling/materials.md) for a list of supported shaders.

## Lighting

Each player can change the time of day in their own settings. To set the sky, sun and fog that players see in your scene, see [Sky, sun and fog](../interactivity/skybox-control.md).
