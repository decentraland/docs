---
description: Sculpt, paint and decorate your scene's ground with the Terrain tool in the Scene Editor.
---

# Terrain

The Terrain tool gives your scene hills, valleys, ponds, paths, grass and trees, without leaving the Scene Editor or writing code. You shape the ground with brushes, and the result is saved as ordinary 3D models that work in every Decentraland client.

{% hint style="warning" %}
**📔 Note**: The Terrain tool is experimental and off by default. Keep a copy of your scene before you try it on work you can't redo, and [preview](../../sdk7/getting-started/preview-scene.md) the scene before you publish.
{% endhint %}

## Turn on the Terrain tool

1. Click the Creator Hub logo in the top-left corner and select **Settings**.
2. Go to the **EXPERIMENTAL** tab.
3. Turn on **Terrain tool**. If a scene is open, it reloads.

![The Terrain tool switch on the EXPERIMENTAL tab, turned on.](../../images/editor/terrain-switch.webp)

The editor's toolbar now has a **Terrain** button, with a mountain icon.

## Make your first terrain

1. Click **Terrain** in the toolbar.
2. Under **Pick a place to start**, choose a landscape: **Flat**, **Rolling hills**, **Valley with pond** or **Island**. The terrain covers all of your scene's parcels.

   ![The Pick a place to start screen, with cards for Flat, Rolling hills, Valley with pond and Island.](../../images/editor/terrain-start.webp)

3. Drag over the ground with the **Sculpt** brush to raise it. Hold **Shift** while you drag to lower it.
4. Press **Esc** when you're done.

If your scene already has ground tiles, the **Replace the current ground tiles** checkbox is on, so the terrain takes their place.

To keep editing later, click **Terrain** again. You can also close the tool with its **X** button, or by selecting another item. While the scene runs in the editor the tool is hidden, and it comes back when you stop the scene.

![The Terrain tool open on a scene with a hill and a pond, with its vertical toolbar and the Sculpt card at the top left, and the brush outlined on the hill.](../../images/editor/terrain-tool.webp)

## The tools

The Terrain tool has its own vertical toolbar:

| Tool | What it does |
| --- | --- |
| **Sculpt** | Raises, lowers, smooths and cuts the ground. |
| **Paint** | Covers the ground with textures. |
| **Scatter** | Spreads models, such as trees and rocks, or grass. |
| **Water** | Fills hollows with water. |
| **Biome** | Paints texture, grass and plants in a single stroke. |
| **Generate** | Creates a whole landscape, or imports one from an image. |

Each tool shows its main options, such as the brush size and strength. Open **More settings** for the rest. Brushes go from 0.5 to 16 meters.

Each stroke, landscape or settings change is one step in the undo history. Press **Ctrl+Z** (**Cmd+Z** on Mac) to take it back.

{% hint style="info" %}
**💡 Tip**: Hold **?** to see all the keyboard shortcuts of the Terrain tool.
{% endhint %}

## Sculpt the ground

Pick a brush in **Sculpt**, or press its number, then drag over the ground:

| Key | Brush | What it does |
| --- | --- | --- |
| 1 | **Raise** | Lifts the ground. Hold **Shift** to lower it. |
| 2 | **Lower** | Pushes the ground down. |
| 3 | **Smooth** | Softens bumps. Hold **Ctrl** to smooth while you use any other brush. |
| 4 | **Flatten** | Levels the ground to one height. **Alt**+click the ground to pick the height, or type it in **More settings**. |
| 5 | **Ramp** | Makes a slope between two points. Click where it starts, then where it ends. |
| 6 | **Stamp** | Presses a shape into the ground. You can use your own PNG or JPEG image as the shape. |
| 7 | **Hole** | Cuts through the ground, so players can go through it. Hold **Shift** to fill it back in. |

The ground is a single surface seen from above, so it can't form caves or overhangs. For a cave entrance, cut a hole and place your own models under or around it. New holes get a dark floor that hides what's below: to see into the cave, turn off **Dark floor under new holes** in **More settings** before you cut the hole.

### Dig below ground level

The ground can't go below 0 meters. To dig ponds or valleys in a flat terrain, raise all of it first: open **Generate**, then **More settings**, and click **Raise base level…**. Leave **Move the scene's items up too** on to keep your items standing on the ground.

## Paint the ground

A new terrain comes with four layers: **Grass**, **Dirt**, **Rock** and **Sand**. Pick one in **Paint** and drag over the ground. Hold **Shift** to paint it away.

- **Add a layer**: choose one of the built-in textures, such as snow, mud or cobblestone, a texture from your scene, or **Your own image…** (PNG, JPEG or WebP). A terrain holds up to 8 layers. Your image repeats every 4 meters, so use one that tiles without visible edges.
- **Auto**: gives the ground back to the layers' own rules, which pick a texture from the slope and the height. The four starting layers have no rules, so on a new terrain **Auto** paints everything it touches with **Grass**.
- **Tint**: colors the ground without changing its texture.
- **From image**: paints a layer from a greyscale image.

{% hint style="warning" %}
**📔 Note**: Colors from **Tint**, and the colors of grass and water, may look different in the game than in the editor. [Preview](../../sdk7/getting-started/preview-scene.md) your scene to check them. The textures of the painted layers are the safest way to color the ground.
{% endhint %}

## Scatter models and grass

Use **Scatter** to cover an area with many copies of a model:

1. Open **Scatter** and choose **Models**.
2. Click **Add** and pick a model, from your scene or from the **Nature** items of the asset packs.
3. Drag over the ground. Hold **Shift**, or pick **Erase**, to remove copies.

Tick several models to mix them in the same stroke. For each model you can set how dense it is, a range of sizes, and how much the copies turn and tilt. If you sculpt the ground later, the copies follow it.

Choose **Grass** instead of **Models** to grow grass over the ground layers you pick.

{% hint style="warning" %}
**📔 Note**: Scattered copies have no collisions, so players walk through them. For a tree or rock that should stop players, place it as a normal item. You can scatter up to 16 different models, and animated models aren't supported.
{% endhint %}

## Add water

1. Sculpt a hollow in the ground. If the ground is flat, see [Dig below ground level](#dig-below-ground-level) first.
2. Open **Water** and pick a style: **Lake**, **Tropical** or **Swamp**.
3. Click inside the hollow. The water fills it up to the point where it would spill over.

A label next to the pointer shows how high the water will reach. If it says **No hollow: water runs off**, deepen the hollow first. You can change the level, style and color of the water, or remove it, in **More settings**.

{% hint style="warning" %}
**📔 Note**: Turn off **Colour by depth** before you publish. The desktop client and the mobile app don't show these colors, so the water can look solid white to players. The setting is in the water's **More settings**, under **Depth colour**. It's off for water you add yourself, but on for the sea of the **Island** landscape.
{% endhint %}

Water has no collisions: players walk into it and stand on the ground below.

## Paint a biome

**Biome** is the fastest way to dress an area. Pick **Forest**, **Meadow**, **Beach**, **Snow** or **Swamp** and drag: each stroke paints the ground texture and scatters matching plants and rocks, with grass where it fits. Hold **Shift** to clear the plants.

The first time you use a biome, its texture and models are added to your scene.

## Generate a landscape

Open **Generate** to replace the shape of the whole terrain. Pick one of the landscapes, or click **Roll new hills** for a random one. You see the result right away: click **Keep it** to use it, or **Cancel** to go back.

### Import a heightmap

A heightmap is a greyscale image where dark areas are low and light areas are high. You can make one in other terrain tools, or from real places.

1. Open **Generate**, then **More settings**, and click **Import heightmap…**.
2. Pick an image. The top of the image is the north of your scene. A 16-bit greyscale PNG gives the smoothest result.
3. Set the height in meters for black and for white.
4. If the image doesn't have the shape of your scene, choose whether to stretch or crop it.
5. Click **Apply**.

**Export 16-bit PNG**, also in **More settings**, saves the current ground as a heightmap, which you can edit in another program and import again.

## Terrain settings

The settings button of the Terrain toolbar holds the options for the whole terrain:

- **Keep the scene's outer edge at ground level**: slopes the ground down at the borders of your scene, so it meets the neighboring parcels.
- **Mesh detail**: **Exact**, **Balanced** or **Light**. See [Keep your terrain light](#keep-your-terrain-light).
- **Grid**: the distance between the points of the ground, 0.25 m (the default) or 0.5 m. The smaller one allows finer shapes, but can take up to four times as many triangles.
- **Remove terrain**: deletes the terrain from your scene.

The **View** button shows slopes in color, or contour lines. These are guides for you: players don't see them.

### If you resize your scene

If you add or remove parcels, the tool tells you that **The scene's parcels changed since the terrain was made.** Click **Fit to the parcels** to update the terrain. New parcels start flat.

{% hint style="danger" %}
**❗Warning**: Don't click **Fit to the parcels** if your scene moved to other coordinates, for example after you published it to LAND. The terrain is saved by parcel coordinates, so the tool doesn't find it in the new place and makes the ground flat. If that happens, press **Ctrl+Z** (**Cmd+Z** on Mac) to get your terrain back.
{% endhint %}

## Keep your terrain light

The Terrain tool has a meter that compares your terrain with your scene's [limits](../../sdk7/optimizing/scene-limitations.md). It turns amber from 80%, and red when you go over. It doesn't stop you from working or publishing, but a heavy scene runs slower for players, especially on phones.

To bring it down:

- Set **Mesh detail** to **Light**, or keep it on **Balanced**, the default. Both merge triangles where the ground is smooth, so flat ground takes very few. **Exact** doesn't merge any.
- Set **Grid** to 0.5 m unless you need small details.
- Scatter fewer copies, and choose simple models. Each copy adds all of its model's triangles.
- Lower the grass budget.

The highest point the ground can reach grows with your scene: 20 meters for one parcel, about 46 meters for four, and about 82 meters for sixteen.

## What is saved in your scene

The terrain is saved in the `assets/terrain` folder of your project: one ground model per parcel, with its collisions, plus models for the grass, water and scattered copies, and their textures. In the [entity tree](../get-started/about-editor.md#the-entity-tree), a locked **Terrain** entity holds them.

These are ordinary models. Published scenes show them without the Terrain tool, and so does anyone who opens your project with the tool turned off.

{% hint style="warning" %}
**📔 Note**: Don't delete or edit the files in `assets/terrain` by hand. The `src` folder inside it holds what the tool needs to keep editing your terrain. Players don't need it, so the Creator Hub adds it to your [`.dclignore`](../../sdk7/projects/scene-files.md#the-dclignore-file) file and it isn't published.
{% endhint %}

## Related pages

- [Set the Ground](../get-started/about-editor.md#set-the-ground): cover the scene with flat ground tiles instead.
- [Import custom assets](import-items.md): use a terrain you modeled in another program.
- [Water](../interactivity/smart-items.md#water): water surfaces that splash when players walk into them.
- [Spawn Areas](spawn-areas.md): choose where players appear on your terrain.
- [Scene limitations](../../sdk7/optimizing/scene-limitations.md): the limits your scene has to fit in.
