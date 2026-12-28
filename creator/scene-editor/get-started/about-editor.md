---
title: Editing Scenes
description: >-
  The scene Editor is a simple visual tool that lets you create and publish
  Decentraland scenes.
---

# Editing Scenes

The Creator Hub includes a powerful Scene Editor that combines a simple no-code interface with the ability to write code to customize your scenes further.

![Creator Hub](../../images/editor/icon-creator-hub.webp)

See [Creator Hub Installation](editor-installation.md) to get started.

{% embed url="https://www.youtube.com/watch?v=tK5-fyBVnK0" %}

## Create a scene

To create a new scene, open the Creator Hub and click the arrow next to the **Create** button. From the dropdown, select **New Scene**.

![The Create button dropdown, open, with the options New Scene and Import Scene.](../../images/editor/create-dropdown.webp)

You'll then be asked to name your scene, and choose a location to save it. To start from a project with some initial content instead of an empty scene, click **Templates** on the **Scenes** tab and pick one.

See [Manage scenes](manage-scenes.md) for more details.

Once the scene opens, you'll see the entity tree on the left, the canvas in the middle, the properties of the selected item on the right, and the asset packs at the bottom.

![The Scene Editor with a small scene open: the entity tree on the left lists Player, Camera, Scene and a few items, the canvas shows a grass ground with a barbecue and a bird fountain, and the properties panel on the right shows the Transform and GLTF components of the selected Bird Fountain.](../../images/editor/editor-overview.webp)

See [Scene Editor Essentials](scene-editor-essentials.md) for a tour of each section.

## Moving around

To find your way around the Scene Editor:

- Use **W** and **S** to move close or far. You can also use the mouse scroll wheel, or **+** and **-** keys
- Use **A** and **D** to move sideways.
- Use **Q** and **E** to move up and down.
- Use the **Left Mouse Button** to click and select items, and to drag the gizmos that move them. Drag over the canvas to [select several items at once](scene-editor-essentials.md#select-several-items).
- Use the **Right Mouse Button** and drag to rotate the camera.

{% hint style="info" %}
**💡 Tip**: You can also rotate the camera by pressing **Alt** on Windows, or **Option** on Mac while dragging. This is especially handy when using a trackpad instead of a mouse.
{% endhint %}

- With the [Babylon renderer](#the-babylon-renderer), press **Space bar** to reset the camera back to the default position. With the default Bevy renderer, **Space** moves the camera up instead. See [Move the free camera](#move-the-free-camera).

## Add items

Navigate the themed asset pack categories on the menu on the bottom to find different items that you can place on your scene.

![](../../images/editor/asset-packs.webp)

To place an item, click and drag it in from the asset pack menu into a location on your scene in the canvas.

![](../../images/editor/drop-item.webp)

Click an item to select it, then drag the handles of its gizmo to move it. See [Scene editor essentials](scene-editor-essentials.md#position-items) for more details.

{% hint style="info" %}
**💡 Tip**: Some items are **Smart items**, these come with built-in interactive behaviors. See [Smart items](../interactivity/smart-items.md) for more details.
{% endhint %}

![](../../images/editor/smart-items.webp)

Each tab of the asset panel has a search field. In **Asset Packs**, each item shows its name under its thumbnail, and items are grouped under category headers that show how many items they hold, like **GROUND (10)**. Click a header to collapse or expand its category. Pick a category in the filter beside the search field to see only that category, in the open pack or, with no pack open, across every pack. Search results are grouped by category too. A breadcrumb and a back button under the search field show which pack you're in. Select an item to see it in the preview pane on the right, with its description and tags. See [Browse and organize your assets](../build/import-items.md#browse-and-organize-your-assets) for everything the panel can do.

To give the 3D view the full height of the window, collapse the asset panel with the chevron button at the right end of its tab bar. The panel shrinks to just its tabs, and the same button brings it back at the height you had. Clicking any tab while it's collapsed also reopens it.

### Avatar animations

The **Avatar Animations** pack holds animations for the player's avatar rather than items to place: sitting poses, fishing, carrying a box, dancing, and more. They're sorted into the same **Actions**, **Sitting** and **Expressions** groups as the rest.

Hover over a card to see the animation play. Drag one onto the 3D view to copy its file into your scene's local assets. No entity is added, because an animation isn't something that sits in the scene: you play it from code. See [Avatar Animations](../../sdk7/interactivity/avatars/avatar-animations.md).

Cards marked with a **Built-in** badge work differently. Those animations already ship with Decentraland, so every scene can play them with no file to add. You can't drag them in. Instead, right-click a card and choose **Copy name** to get the name to use in your code.

In the **Local Assets** tab, the **Avatar Animations** filter gathers the animation files in your project, along with a read-only **Built-in animations** folder listing the ones that need no file.

## Preview

To test your scene and experience it like a player, click the **Play** button on the top-right corner. This will open a new window with the Decentraland Desktop Explorer, running just your scene. There you can move around the scene and interact with interactive items.

{% hint style="warning" %}
**📔 Note**: If you don't have it installed on your machine, download the **Decentraland Launcher** from [Decentraland.org](https://decentraland.org).
{% endhint %}

![](../../images/editor/preview-button.webp)

Click the arrow next to the **Play** button to open the **Play Options** menu, where you choose whether to preview on the desktop client, in a browser, or on a phone. See [Preview your scene](../../sdk7/getting-started/preview-scene.md) for a full list of all available options.

## Scene renderer

The Scene Editor draws the canvas with **Bevy**, the same renderer the Decentraland Explorer uses, so the editor shows your scene as players will see it. Under Bevy you can also run the scene right in the canvas, walk around it with the avatar, and hear its sound.

To use the older **Babylon** renderer instead:

1. Click the Creator Hub logo in the top-left corner and select **Settings**.
2. Go to the **EDITOR** tab.
3. Under **Scene renderer**, turn off **Use the Bevy renderer**.

Open scenes reload when you change this setting. Turn it back on to return to Bevy. See [The Babylon renderer](#the-babylon-renderer) for what changes.

A scene on an SDK older than 7.24 always opens with Babylon, and a notice tells you why. Click **Update dependencies** in the notice, and the editor switches to Bevy once the update is done.

The Bevy editor also loads [custom items](../interactivity/custom-items.md), shows placeholder markers for broken or missing assets, and provides friendly error messages with fix actions when your scene's SDK dependencies are outdated.

### The toolbar

The toolbar above the canvas holds, from left to right:

* **Undo** and **Redo**.
* The gizmo tools: **Free movement tool**, **Translation tool**, **Rotation tool** and **Scaling tool**. You can pick a tool with nothing selected, and the next item you select gets it.
* **Snap to grid**: click the grid icon to turn snapping on or off, and the arrow beside it to set the increments. See [Position items](scene-editor-essentials.md#position-items).
* The sound button, to mute or unmute the scene. See [Scene sound](#scene-sound).
* In the middle, the buttons that run the scene. See [Run the scene in the editor](#run-the-scene-in-the-editor).
* **Terrain** (the mountain icon), if you turned on the experimental Terrain tool. See [Terrain](../build/terrain.md).
* **Edit scene settings** (the pencil icon). See [Scene settings](#scene-settings).
* **More options** (the **⋮** icon): pick the camera, and open the **Scene info** panel when the scene has one.

Rest the pointer on any button to see its name.

### Run the scene in the editor

Click **Run scene** to test your scene right in the canvas, without opening a separate preview window:

* The camera follows the avatar, and **W**, **A**, **S** and **D** walk it around straight away.
* Your clicks and keys reach the scene, as they would for a player, so you can test interactive items.
* Editing is off: the gizmo tools are disabled until you pause or stop.
* The canvas gets a green outline.

While the scene runs, the buttons change to **Pause scene** and **Stop scene**:

* **Pause scene** freezes the scene, gives you back the editing tools, and turns the outline blue. The camera stays where it is. Click **Resume scene** to continue.
* **Stop scene** resets the scene to its starting state and brings the free camera back.

While the scene is stopped, **Reload scene** resets it to its starting state without running it.

Press **Shift+C** at any time to switch between following the avatar and the free camera. You can also pick **Follow player** or **Free camera** in the **More options** menu.

### Stopped, running and paused

What the canvas shows depends on whether the scene is stopped, running or paused:

* **Stopped**, when you open the scene or after you click **Stop scene**: the editor's view, made for placing items. The sky, sun and fog go back to their defaults, the scene is lit as at noon, whatever sky or lighting it sets, and its UI is hidden. With the free camera, items attached to the camera or to the player, such as a flashlight, are hidden so they don't follow your editing camera. Editor placeholders, such as [trigger areas](../interactivity/trigger-area.md), [invisible walls](../interactivity/smart-items.md#invisible-walls) and [spawn points](../build/spawn-areas.md), show so you can find and select them.
* **Running**: the scene as players see it, with its own lighting and UI, and the sky, sun and fog it sets with the `Skybox`, `Sun` and `EnvironmentFog` components or the [Skybox smart item](../interactivity/smart-items.md#skybox). Placeholders and spawn points are hidden.
* **Paused**: everything stays as it looked while running, including the scene's sky, sun and fog, and the sky's time of day is held where it was. Placeholders and spawn points stay hidden until you stop or reload the scene.

These views only change what the editor shows. Nothing is written to your scene's files.

### Move the free camera

With the free camera:

- Fly with **W**, **A**, **S** and **D** or the arrow keys, and move up and down with **Space**, **E** and **Q**. The avatar is hidden, so these keys never walk it around. It appears when you run the scene or pick **Follow player**.
- Hold the **Right Mouse Button** and drag to look around. Or right-click once: the pointer hides and the camera follows your mouse, even past the edge of the canvas. Right-click again or press **Esc** to get the pointer back.
- Zoom with the mouse wheel or a trackpad.
- The camera can't go below the ground.

As with the Babylon renderer, hold **Shift** while you drag a gizmo to turn snapping off, or on if **Snap to grid** is off. See [Position items](scene-editor-essentials.md#position-items).

### Scene sound

Scenes open muted under the Bevy renderer, so the editor stays quiet while you work. The mute covers every [Audio Source](../../sdk7/3d-essentials/sounds.md), audio stream and video in the scene, and the avatar's footsteps, both while you edit and while the scene runs in the canvas. Click the speaker button, **Turn scene sound on**, to hear the scene. Your choice holds while the scene is open, even if it reloads, and the scene is muted again the next time you open it.

### Saving

Under the Bevy renderer, the editor saves every change as you make it. There is no save button, and **Ctrl+S** (**Cmd+S** on Mac) does nothing. Autosave can't be turned off here: opening a scene that had it off turns it back on.

The title bar shows the save status after the scene's name: **Saving...** while a change is written, then a tick. Rest the pointer on the tick to read **All changes saved**.

### When the Multiplayer Server stops

If your scene uses a [Multiplayer Server](../../sdk7/networking/authoritative-servers.md), that is, it's built with the `@dcl/sdk@auth-server` SDK, the editor runs the server while the scene is open. Scenes on the regular SDK have no server in the editor. If the server stops unexpectedly, the Creator Hub restarts it on its own, which reloads the editor, and tells you with a message. If it stops more than 3 times within a minute, the Creator Hub stops trying and the scene runs without it. Click **Retry** in the message to start it again, which also reloads the editor.

{% hint style="warning" %}
**📔 Note**: The scene metrics tab is not available under Bevy. Run a scene preview in the desktop or mobile client and view the stats from there.
{% endhint %}

### The Babylon renderer

With **Use the Bevy renderer** turned off, the editor works differently:

* You can't run the scene in the canvas, and the scene's sound doesn't play. Use [Preview](#preview) to test it.
* The toolbar has a **Preferences** button (the gear icon) with **Enable autosave** and **Invert camera rotation**. Autosave stays on for scenes you've opened with Bevy, until you turn it off here. While autosave is off, save with the **Save changes** button or **Ctrl+S** (**Cmd+S** on Mac).
* The title bar shows the save status only while autosave is on.
* The camera moves as described in [Moving around](#moving-around).


## Scene settings

Click the **Pencil icon** on the top-right of the screen. This opens a series of scene-level properties to edit, including name, thumbnail, scene size, and more.

![](../../images/editor/pencil-icon.webp)

See [Scene Settings](../configure/scene-settings.md) for more details.

## Publish your scene

Once you're happy with your scene, press the **Publish** button.

![](../../images/editor/publish-options.webp)

See [Publish scene](../publish/publish-scene.md) for more details.

## See also

- See [Scene Editor Essentials](scene-editor-essentials.md) for more details about the Scene Editor's interface.
- See [Smart items](../interactivity/smart-items.md) for how to add simple interactivity to your scene.
- See [Combine with code](../code/overview.md) for how to edit the code of your scene.
- See [Publish scene](../publish/publish-scene.md) for how to publish your scene to Decentraland.
