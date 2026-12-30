---
description: Import your own 3D models, images, sound, etc to use in your scenes.
---

# Import custom assets

You can import your own 3D models into the Scene Editor. Pick models from a wide selection of free or paid sources on the internet, or to create your own custom models. You can also import other assets like images, sound files, and videos.

{% embed url="https://www.youtube.com/watch?v=UepXpH-k0EI" %}

## Import an asset

To import a 3D model, an image, a sound file, or a video into your scene from your local disk:

1. Drag files from your computer anywhere onto the editor, including the [UI Designer](ui-editor.md). You can also click the **+ Import Assets** button on the top-left of the bottom panel and select from your local drive.

![The Import Assets button and the refresh icon beside it.](../../images/editor/import-assets.webp)

2. Check the model thumbnail and click **Import**. When importing multiple assets, use the arrow buttons to cycle over each asset.

![The Import Assets dialog, with a preview of a cactus model, a field for its name, its size, and the Cancel and Import buttons.](../../images/editor/import-confirmation.webp)

If your scene already has a file with the same name, the Creator Hub asks before it replaces it. See [Import a file that already exists](#import-a-file-that-already-exists).

You can now find your asset in the **Local Assets** tab. Assets are sorted into folders by type: 3D models appear under the _assets/Models_ folder, images under _assets/Images_, sound files under _assets/Audio_, and videos under _assets/Video_.

Items from the built-in free asset packs are stored under _assets/asset-packs/_, and custom items created from the editor under _assets/custom/_. Older scenes may have user imports under _assets/scene/_ instead. All of these paths work in your scene code, just reference whichever folder the asset is in.

- For 3D models, drag the `.glb` or `.gltf` files onto the canvas to add them as items on your scene.
- You can also drag an image, a sound or a video file onto the canvas. The editor creates a ready-made item that already points at your file:
  - A `.png`, `.jpg` or `.jpeg` file becomes an **Image** item.
  - An `.ogg`, `.mp3` or `.wav` file becomes an ambient sound item.
  - An `.mp4` file becomes a **Video Screen** item.

  The new item is named after the file and arrives with the same components and settings as the equivalent item from the asset packs, so you can tweak it from the inspector straight away.
- Any asset can also be dragged onto the fields of an item that is already in the scene. For example you can drag an `.ogg` file onto the _Path_ field of an _Audio Source_ component.
- To import a file and use it in one step, drop it from your computer onto a field that has a file picker, such as the source of a **GLTF** component or the image path of an **Image** fill in the UI Designer. The file is imported and the field is set to it. A file of the wrong type isn't imported, and the field tells you which types it accepts.

{% hint style="info" %}
**💡 Tip**: You can also paste files directly into the project's `assets` folder, from Finder, Explorer or anywhere else. They appear in the **Local Assets** tab on their own, shortly after the copy finishes. If they don't show up, press the **Refresh** button next to the **Import Assets** button.

<img src="../../images/editor/refresh-assets.webp" alt="The refresh icon" data-size="original">
{% endhint %}

### Import a file that already exists

When a file you import has the same name as one in your scene, the import window shows **Filename already exists** under its name. You can:

- **Keep both**: type a different name before you click **Import**.
- **Replace the old one**: click **Import**. The **Replace assets?** window lists the files that will be replaced. Click **Replace** to continue, or **Back** to change the names.

Upper and lower case don't count: `Tree.glb` replaces `tree.glb`.

### Large textures in models

Each side of a model's textures must be a power of two (such as 256, 512 or 1024), and 1024 pixels at most. When you import a model with other sizes, the import window warns you, and the Creator Hub resizes those textures as it imports the model. For example, a 2048 px texture becomes 1024 px, and a 700 px one becomes 512 px. Only the copy in your scene changes, not your original file.

The first time, the Creator Hub asks to download the tools it needs, about 20 MB.

This works for PNG and JPEG textures, inside a `.glb` file or in image files next to a `.gltf` file. Other textures, and images you import on their own, keep their size. To shrink the models that are already in your scene, see [Optimize Models](optimize-models.md).

### Supported formats

#### Audio

The following Audio formats are supported:

- _.ogg_ (recommended)
- _.mp3_
- _.wav_

#### Image

The following image formats are supported:

- _.png_
- _.jpg_
- _.jpeg_

#### Video

The following video formats are supported:

- _.mp4_

#### 3D Models

The following 3D model formats are supported:

- _.glTF_
- _.glb_

Both can include external texture image files, or external binary (_.bin_) files.

You can convert other formats into these formats with various different editors and tools. See [3D modeling](../../3d-modeling/3d-models.md) for recommendations and tips.

Models can use Draco compression. Models that need meshopt compression can't be imported: the import window reads **Meshopt compression is not supported. Export the model without it.** Turn that compression off in the program you export the model from.

All materials in the models need to be either _basic material_ or _PBR_, and all textures need to be in sizes that are powers of two (ex: 256, 512). See [Large textures in models](#large-textures-in-models) and [Scene limitations](../../sdk7/optimizing/scene-limitations.md) for details.

Each imported file, of any type, must occupy less than 50 MB to be usable in a scene. Larger files aren't supported.

**Free libraries for 3D models**

Instead of building your own 3D models, you can also download them from several free or paid libraries, or generate them with AI tools. See [Useful Resources](../../sdk7/getting-started/useful-resources.md) for a list of recommended asset libraries and generative AI tools.

{% hint style="warning" %}
**📔 Note**: Pay attention to the license restrictions that the content you download has.
{% endhint %}

Note that in several of these sites, you can choose what format to download the model in. Always choose _.glTF_ or _.glb_ format if available. If not available, you must convert them to _.glTF_ or _.glb_ before you can use them in a scene. For that, we recommend importing them into Blender and exporting them with one of the available _.glTF_ export add-ons.

### Colliders

You might find that when running a preview the player can walk through your imported 3D models. This is likely because the models are missing a _collider mesh_ to define a collision geometry. See [colliders](../../3d-modeling/colliders.md) for more details and instructions.

{% hint style="info" %}
**💡 Tip**: Instead of editing the model to add a _collider mesh_, a simpler alternative is to add an _Invisible wall_ smart item with approximately the same shape to stand in its place.

![The Invisible Wall smart item in the asset catalog.](../../images/editor/invisible-wall-item.webp)
{% endhint %}

### Animations

If an imported model includes animations, the first animation that's packed into the model will be played in a loop.

Note that you don't have any control over when the animation starts or stops, or which one is played in case of several animations.

If there are multiple players in the scene, they may be seeing the animation out of sync from each other.

To change this behavior, you can include an **Animator** component. See [Make any item smart](../interactivity/make-any-item-smart.md) for no-code tools to make your item interactive.

## Browse and organize your assets

The **Local Assets** tab of the bottom panel shows the files of your whole scene folder. It opens on the `assets` folder, where your models, images and sounds are. Files you don't need to manage by hand, like `node_modules`, are hidden.

![The Local Assets tab, with the folder tree on the left, the search field and type filters above, a breadcrumb reading Scene, assets, Models, avocado, one model card, and the preview pane on the right showing the selected model with its type and size.](../../images/editor/local-assets-preview-pane.webp)
### Find a file

The toolbar above the files helps you find what you need:

- **Folder tree**: show or hide it with the button at the left of the toolbar. Drag its edge to resize it, and double-click the edge to reset its width. You can also expand or collapse every folder at once.
- **Search**: type part of a file name.
- **Type filters**: labelled pills that show only models, images, audio, video, and so on.
- **Breadcrumb**: shows where you are when you're inside a subfolder.
- **Game plan and promo page**: two icons in the header of the folder tree. They open your scene's `design/gdd.md` file in your code editor and its `promote/index.html` page in your browser. If your scene doesn't have them yet, they start the matching [quick action of the AI Assistant](../../sdk7/getting-started/vibe-coding.md#plan-or-promote-your-game).

While you search or filter, every folder stays in the tree. Folders with matches show how many they contain, and folders without matches are dimmed. The number of results appears above the files, with a **Clear** link to reset the search.

Use the slider in the panel header to make the file cards bigger or smaller. Image cards show the image itself, and 3D models get a generated thumbnail.

### Preview a file

Select a file to see it in the preview pane on the right of the panel. Hide or show the pane with the eye button in the panel header. The pane works in all three tabs: **Local Assets**, **Custom Items** and **Asset Packs**.

- **3D models**: an orbit viewer, with buttons to auto-rotate and to show the wireframe, a list of the model's animations, and its triangle, mesh, material and texture counts.
- **Images**: shown to fit the pane or at actual size, with their dimensions.
- **Audio and video**: a player, with the file's duration.
- **Avatar animations**: played on an avatar, with play and pause, a timeline you can scrub, and a loop option.
- **Custom items**: their thumbnail, with how many entities and files they contain.
- **Asset pack items**: their **Description** and **Tags**.

If a file can't be shown, for example a damaged image or an audio format the browser can't decode, the pane reads **Preview unavailable** and explains why.

### Open code and text files

Click a code or text file, such as `src/index.ts`, `scene.json` or a `.md` file, to open it in your code editor. A `.html` file opens in your browser. These files have no preview pane.

### Choose what gets published

Some files in your folder are never uploaded when you publish, like Blender files or files listed in [`.dclignore`](../../sdk7/projects/scene-files.md#the-dclignore-file). In **Local Assets**, the assets that are left out are greyed, and their name reads **(left out of the published scene)** when you hover over them.

To change this, right-click a file or folder and choose **Leave out when publishing** or **Include when publishing**. The Creator Hub updates your `.dclignore` file for you.

If something in your scene uses a file that is left out, players won't see it. The Creator Hub warns you in two places:

- A field that points at the file reads **Left out of the published scene: players won't see this file.**
- When you add the file to your scene, the **This asset won't be published** window opens. Choose **Move to assets folder** or **Include when publishing** to fix it, or **Keep it out** to leave it as it is. If neither button can fix it, for example because the file is inside a folder that's left out, the window asks you to edit `.dclignore` yourself: remove the line that covers the file.

{% hint style="info" %}
**💡 Tip**: A file that's left out doesn't show in a preview either. If a model is missing when you test your scene, check whether it's greyed.
{% endhint %}

### Rename, copy, move and delete files

Right-click a file to open its menu: **Rename**, **Duplicate**, **Delete**, **Copy Path** and **Copy file name**. Right-click a folder in the tree for the same options plus **New folder**.

To work with several files at once, Ctrl-click (Cmd-click on Mac) to add files to the selection, or Shift-click to select a range. The menu then offers **Copy Paths** and **Copy file names**, and every action applies to the whole selection. To move files, drag them onto a folder.

When you rename or move a file, the items in your scene that use it are updated to the new path. A `.gltf` model takes its textures and `.bin` files along when you copy or move it. Deleting a file that your scene uses asks you to confirm first. Deleting a folder deletes every file inside it.

All of these changes go into the undo history, so press Ctrl+Z (Cmd+Z on Mac) to take one back.

{% hint style="info" %}
**💡 Tip**: Double-click a file while the [AI Assistant](../../sdk7/getting-started/vibe-coding.md#point-at-an-asset-in-your-prompt) is open to mention it in your next message.
{% endhint %}

{% hint style="warning" %}
**📔 Note**: The `assets/scene` folder and the **Built-in animations** folder are read only. You can't rename, move, delete or paste files there. The files and folders your scene needs to run, like `assets`, `src`, `scene.json` and `src/index.ts`, can't be renamed, moved or deleted. Renames that only change upper and lower case, like `tree.glb` to `Tree.glb`, aren't allowed either: rename the file to a different name and back instead.
{% endhint %}

### Keyboard shortcuts

Click inside the Local Assets tab first. The shortcuts then act on the files, and stop acting on the 3D view until you click it again.

| Shortcut | Action |
| --- | --- |
| Ctrl/Cmd+A | Select all |
| Esc | Clear the selection |
| Shift+Up / Shift+Down | Extend the selection |
| Delete or Backspace | Delete the selection |
| Ctrl/Cmd+C, Ctrl/Cmd+X, Ctrl/Cmd+V | Copy, cut and paste. A pasted file that clashes with an existing name becomes `name copy.ext`, then `name copy 2.ext`. |
| Ctrl/Cmd+D | Duplicate |
| Up / Down | Move through the folder tree |
| Left / Right | Collapse or expand a folder |
