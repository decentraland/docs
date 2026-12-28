---
description: >-
  Find your way around the Scene Editor: add and place items, run your scene,
  and learn what each panel and button does.
---

# Scene Editor Tour

The Creator Hub includes a powerful Scene Editor that combines a simple no-code interface with the ability to write code to customize your scenes further.

![Creator Hub](../../images/editor/icon-creator-hub.webp)

See [Creator Hub Installation](editor-installation.md) to get started.

{% embed url="https://www.youtube.com/watch?v=tK5-fyBVnK0" %}

## Create a scene

To create a new scene, open the Creator Hub and click the arrow next to the **Create** button. From the dropdown, select **New Scene**.

![The Create button dropdown, open, with the options New Scene and Import Scene.](../../images/editor/create-dropdown.webp)

You'll then be asked to name your scene, and choose a location to save it. To start from a project with some initial content instead of an empty scene, click **Templates** on the **Scenes** tab and pick one.

See [Manage scenes](manage-scenes.md) for more details.

## The parts of the editor

Once the scene opens, you'll see the entity tree on the left, the canvas in the middle, the properties of the selected item on the right, and the asset packs at the bottom.

![The Scene Editor with a small scene open: the entity tree on the left, the canvas with a door, a fountain, trees and a table on a grass ground, the properties of the selected Wooden Door on the right, and ground items from an asset pack at the bottom.](../../images/editor/editor-overview.webp)

![The Scene Editor with its four parts marked: Entity tree on the left, Canvas in the middle, Properties on the right and Resources at the bottom.](../../images/editor/editor-layout.webp)

- **Canvas**: Manipulate items directly and see what your scene looks like.
- **Entity tree**: Contains a list of all items in the scene and their hierarchy.
- **Properties**: Displays details about the currently selected item.
- **Resources**: Shows resources that are available to use.

## Moving around

To find your way around the Scene Editor:

- Use **W** and **S** to move close or far. You can also use the mouse scroll wheel, or **+** and **-** keys
- Use **A** and **D** to move sideways.
- Use **Q** and **E** to move up and down.
- Use the **Left Mouse Button** to click and select items, and to drag the gizmos that move them. Drag over the canvas to [select several items at once](#select-several-items).
- Use the **Right Mouse Button** and drag to rotate the camera.

{% hint style="info" %}
**💡 Tip**: You can also rotate the camera by pressing **Alt** on Windows, or **Option** on Mac while dragging. This is especially handy when using a trackpad instead of a mouse.
{% endhint %}

- With the [Babylon renderer](#the-babylon-renderer), press **Space bar** to reset the camera back to the default position. With the default Bevy renderer, **Space** moves the camera up instead. See [Move the free camera](#move-the-free-camera).

### Move the free camera

With the free camera:

- Fly with **W**, **A**, **S** and **D** or the arrow keys, and move up and down with **Space**, **E** and **Q**. The avatar is hidden, so these keys never walk it around. It appears when you run the scene or pick **Follow player**.
- Hold the **Right Mouse Button** and drag to look around. Or right-click once: the pointer hides and the camera follows your mouse, even past the edge of the canvas. Right-click again or press **Esc** to get the pointer back.
- Zoom with the mouse wheel or a trackpad.
- The camera can't go below the ground.

As with the Babylon renderer, hold **Shift** while you drag a gizmo to turn snapping off, or on if **Snap to grid** is off. See [Position items](#position-items).

## Add items

Navigate the themed asset pack categories on the menu on the bottom to find different items that you can place on your scene.

![The Asset Packs tab at the bottom of the editor, with a card for each pack, such as Cyberpunk, Fantasy, Genesis City, Pirates and Smart Items.](../../images/editor/asset-packs.webp)

To place an item, click and drag it in from the asset pack menu into a location on your scene in the canvas.

![A fountain being dragged from the Asset Packs tab and dropped onto the ground of a scene.](../../images/editor/drop-item.webp)

Click an item to select it, then drag the handles of its gizmo to move it. See [Position items](#position-items).

{% hint style="info" %}
**💡 Tip**: Some items are **Smart items**, these come with built-in interactive behaviors. See [Smart items](../interactivity/smart-items.md) for more details.
{% endhint %}

![Five smart items in an asset pack, each with a purple background and a lightning icon.](../../images/editor/smart-items.webp)

Each tab of the asset panel has a search field. In **Asset Packs**, each item shows its name under its thumbnail, and items are grouped under category headers that show how many items they hold, like **GROUND (10)**. Click a header to collapse or expand its category. Pick a category in the filter beside the search field to see only that category, in the open pack or, with no pack open, across every pack. Search results are grouped by category too. A breadcrumb and a back button under the search field show which pack you're in. Select an item to see it in the preview pane on the right, with its description and tags. See [Browse and organize your assets](../build/import-items.md#browse-and-organize-your-assets) for everything the panel can do.

To give the 3D view the full height of the window, collapse the asset panel with the chevron button at the right end of its tab bar. The panel shrinks to just its tabs, and the same button brings it back at the height you had. Clicking any tab while it's collapsed also reopens it.

Note that when you're inside an asset pack, the search only looks in that asset pack.

To duplicate an item, select it and hit **Ctrl + C** and then **Ctrl + V**. You can also find the item on the [entity tree](#the-entity-tree) to right-click and select the option **Duplicate**. The new item will be perfectly overlapping the original.

To delete an item from the scene, select it and press the _Delete_ key.

See [Import items](../build/import-items.md) for adding your own custom 3D models from disk.

{% hint style="warning" %}
**📔 Note**: Once you dragged a 3D model into your scene, it's downloaded into your project folder and remains there even if you delete it. These unused models can increase the size of your scene.

To delete them, see [Clean up assets](#clean-up-assets).
{% endhint %}

{% hint style="info" %}
**💡 Tip**: Your changes are saved automatically whenever you add, move, or edit properties of any of the items in your scene. See [Saving](#saving).
{% endhint %}

### Avatar animations

The **Avatar Animations** pack holds animations for the player's avatar rather than items to place: sitting poses, fishing, carrying a box, dancing, and more. They're sorted into the same **Actions**, **Sitting** and **Expressions** groups as the rest.

Hover over a card to see the animation play. Drag one onto the 3D view to copy its file into your scene's local assets. No entity is added, because an animation isn't something that sits in the scene: you play it from code. See [Avatar Animations](../../sdk7/interactivity/avatars/avatar-animations.md).

Cards marked with a **Built-in** badge work differently. Those animations already ship with Decentraland, so every scene can play them with no file to add. You can't drag them in. Instead, right-click a card and choose **Copy name** to get the name to use in your code.

In the **Local Assets** tab, the **Avatar Animations** filter gathers the animation files in your project, along with a read-only **Built-in animations** folder listing the ones that need no file.

### Set the Ground

The scene's ground can use various different textures. You can find these in the different themed asset packs in the item menu.

Items of type **Ground** have a paint bucket icon on them. If you drag one of these into your scene, it covers all of your scene's ground with copies of this item.

![Ground items in an asset pack, each with a paint bucket icon.](../../images/editor/ground.webp)

You can also add a single copy of the item by holding **Shift** while you drag the ground onto the scene.

![A Ground folder in the entity tree with four tiles inside, each with a lock icon.](../../images/editor/ground-entities.webp)

The collection of ground items appear in the [entity tree](#the-entity-tree) inside a folder. Each one of them is locked, to prevent accidentally selecting. [Untoggle](#lock-or-hide-items) the items to move or edit them.

To make hills, valleys and ponds instead of flat ground, use the experimental [Terrain](../build/terrain.md) tool.

## Position items

{% embed url="https://www.youtube.com/watch?v=cNl02PFPdcQ" %}

Click an item to select it, then move it with one of the tools on the top menu:

![The four gizmo tools of the toolbar: free movement, translation, rotation and scaling.](../../images/editor/gizmos.webp)

- **Move tool**: Click and drag each arrow to move the item in a single axis at a time. With this tool you can also position things above the ground level.
- **Rotate tool**: Click and drag each of the hoops around the item to rotate the item on one axis at a time.
- **Scale tool**: Click on the center of the gizmo and drag in or out to enlarge. This tool also lets you stretch an item in a single axis to change its proportions, to do this click on one of the axis of the gizmo and drag.

![A fountain being moved along one axis by dragging an arrow of the gizmo, while its position changes in the properties panel.](../../images/editor/move-items.webp)

To have greater precision while moving, rotating or scaling an item, press and hold the _Shift_ key while making adjustments. This will avoid snapping to the grid.

While you drag a gizmo, the item's **Transform** values in the properties panel follow the drag, so you can read the exact position, rotation or scale as you go. The change is saved, and goes into the undo history, once you release.

Click the **Snap to grid** button (the grid icon) to turn snapping on or off. When it's off, the behavior of **Shift** is inverted: you don't follow the grid by default, you do if you hold **Shift**.

To change the movement granularity and other settings, click the arrow beside the **Snap to grid** button. With the Babylon renderer, click the downward arrow on the right of the tools instead: there, the **Snap** checkbox at the top of the panel turns snapping on or off. The following settings are available:

![The Snap to grid settings, open in the toolbar, with Position at 0.25, Rotation at 15, Scale at 0.1 and Align to world checked.](../../images/editor/snap-settings.webp)

- **Position**: The size of movement increments in meters when snapping is on.
- **Rotation**: The size of rotation increments in degree when snapping is on.
- **Scale**: The size of scale increments when snapping is on.
- **Align to world**: A single checkbox that refers to the axis used by the gizmos. When checked, the Move and Rotate tool axis always align with the world, and don't change with the object's orientation. When unchecked, they align with the object's orientation.

### Select several items

Drag over the canvas to draw a rectangle. When you release, every item it touches is selected, including items behind others. You can then move, rotate, scale, duplicate or delete all of them in a single action.

| Action | Result |
| --- | --- |
| Drag | Selects the items the rectangle touches |
| **Shift** + drag | Adds them to the selection |
| **Ctrl** + drag (**Cmd** on Mac) | Takes them out of the selection |
| **Esc** while dragging | Cancels |
| **Ctrl** + click (**Cmd** on Mac) | Adds a single item to the selection |

[Locked and hidden items](#lock-or-hide-items) are never selected this way, and neither are items created by your code. Clicking a locked item, like the ground, clears the selection.

You can drag to select while the scene is stopped, or paused with the free camera. With the [Babylon renderer](#the-babylon-renderer), select items one by one with **Ctrl** + click.

### Type an exact amount

When dragging isn't precise enough, type the amount instead:

1. Press a tool key: **M** or **G** to move, **R** to rotate, **X** to scale.
2. Press **X**, **Y** or **Z** to pick an axis. Scale doesn't need one: without an axis it scales every axis by the same factor.
3. Type the number. Use **.** for decimals, and **-** to switch between positive and negative.
4. Press **Enter** to apply, or **Esc** to cancel. **Backspace** erases what you typed.

A chip at the bottom of the canvas shows the entry as you type it, tells you what is still missing, and confirms what was applied.

Some examples:

- **R** **X** **1** **5** **Enter** rotates the selection 15 degrees around X.
- **X** **2** **Enter** makes the selection twice as big.
- **M** **Y** **-** **3** **Enter** moves it 3 meters down.

A few things worth knowing:

- The amount is always relative to where the selection is now, not an absolute coordinate.
- Typed values ignore the snap grid.
- With several items selected, they all move, rotate or scale around their shared center, as a single undo step.
- Pressing **M**, **G** or **R** a second time still turns its gizmo off. **X** doesn't, because while you're typing it means the X axis.

{% hint style="info" %}
**💡 Tip**: The keyboard icon in the bottom-right corner of the canvas opens the full list of shortcuts.
{% endhint %}

## The entity tree

On the left margin, you'll see a tree structure with all of the entities in the scene. This includes all of the items you add, as well as a few default entities.

{% hint style="info" %}
**💡 Tip**: Everything in a scene is an Entity, they are the basic building blocks of scenes. Items are Entities that have at least a position and a visible shape.
{% endhint %}

Instead of selecting an item by clicking on it from the 3D view of the scene, you can select it from the tree view. Click the right-mouse button on an entity to reveal more options: you can rename, delete, or duplicate, also create a child entity, turn it into a custom item, or add a component to the entity.

![The entity tree with the right-click menu open on the Wooden Door entity, listing Rename, Add child, Duplicate, Delete, Create Custom Item and Add component.](../../images/editor/entity-tree-context-menu.webp)

### Searching the entity tree

A search box at the top of the entity tree lets you find entities by name. Type part of an entity's name and the tree filters to show only matching entities and their parent hierarchy, so you can see where each match sits in the tree. The search is case-insensitive. Parent entities of matches are automatically expanded so every result is visible.

Press **Escape** or click the clear icon to remove the filter and return to the full tree. If an entity is selected, clearing the search scrolls back to the selected entity so you don't lose your place.

![The entity tree filtered by the word door: only Scene and Wooden Door remain visible.](../../images/editor/entity-tree-search.webp)

### Entity hierarchy

Entities follow a hierarchy that can have as many levels as you want. Establish a parent-child relationship between two entities by dragging one item onto another on the tree. A child entity inherits the position of the parent, so when the parent moves, it carries any children with it. This can be practical while building a scene, for example you can set glasses and plates as children of a table, and then move the table without needing to readjust anything else. It can also be important when interacting with the scene, for items to move together.

![A Table 2 entity in the entity tree, with cups, a plate and a bottle nested under it, and a knife nested under the plate.](../../images/editor/item-hierarchy.webp)

You can also minimize or expand the children of an entity to keep the view simple, this action has no effect on the scene.

### Special entities

The scene includes a couple of special entities that you can see in the entity tree.

- **Scene**: This refers to the root entity, everything you add in the scene is a child of this entity. You can open it to view [scene settings](#scene-settings).
- **Player**: The player's avatar. You can add special components to this entity that can change gameplay mechanics. You can also drag other entities to be children of the avatar. If an entity is a child of the avatar, its position will be fixed to the player. Use this for example to add a floating marker over the player's head, that follows the player around.
- **Camera**: The player's camera. You can drag other entities to be children of the camera. If an entity is a child of the camera, its position will be fixed on screen. Use this for example to display a gun in a shooter game, that is always in view even if the player points up or down.

### Lock or hide items

You might find it handy to sometimes lock an item, to prevent accidentally selecting and moving it. This is especially useful for background items, like the ground, or a building. To lock an item, look for it on the entity tree on the left, hover over it, and select the lock icon. You can toggle this behavior on and off via that same icon.

You might also want to hide an item that could obstruct your view while placing others. This is especially useful to hide the roof or a building, while working on the interiors. Hidden items are only hidden in the Scene Editor's canvas window, not to players entering the scene. To hide an item, look for it on the entity tree on the left, hover over it, and select the eye icon. You can toggle this behavior on and off via that same icon.

![The Fountain row of the entity tree, with a lock icon and an eye icon on its right.](../../images/editor/hide-lock-item.webp)

## Properties panel

Select an item by clicking on it on the canvas or the entity tree. You'll then see its components displayed on the properties panel, on the right of the screen. Different items have different components that each display specific settings.

![The properties panel of a Fountain item, with the Add Component button, tags, a Transform component and a GLTF component.](../../images/editor/components-in-editor.webp)

Most non-interactive items have the following components:

- **Transform**: Sets position, rotation, and scale of the item.
- **GLTF**: What 3D model to load.

[Smart items](../interactivity/smart-items.md) can include other components.

To return a component to the values it had when it was added, open its options menu and choose **Reset values**. With several items selected, it resets all of them, and one **Ctrl+Z** (**Cmd+Z** on Mac) undoes it. An item keeps its parent, and the ids that other items use to reference it. **Particle System**, **Actions**, **Triggers** and **States** don't offer it: triggers on other items point at actions and states by name, so emptying those lists would break them.

See [Components](../build/components.md) to learn more.

## The toolbar

The toolbar above the canvas holds, from left to right:

![The toolbar above the canvas, with undo, redo, the gizmo tools, snap to grid and sound on the left, the run buttons in the middle, and the scene settings and More options buttons on the right.](../../images/editor/editor-toolbar.webp)

* **Undo** and **Redo**.
* The gizmo tools: **Free movement tool**, **Translation tool**, **Rotation tool** and **Scaling tool**. You can pick a tool with nothing selected, and the next item you select gets it.
* **Snap to grid**: click the grid icon to turn snapping on or off, and the arrow beside it to set the increments. See [Position items](#position-items).
* The sound button, to mute or unmute the scene. See [Scene sound](#scene-sound).
* In the middle, the buttons that run the scene. See [Run the scene in the editor](#run-the-scene-in-the-editor).
* **Terrain** (the mountain icon), if you turned on the experimental Terrain tool. See [Terrain](../build/terrain.md).
* **Edit scene settings** (the pencil icon). See [Scene settings](#scene-settings).
* **More options** (the **⋮** icon): pick the camera, and open the **Scene info** panel when the scene has one.

Rest the pointer on any button to see its name.

## Run the scene in the editor

Click **Run scene** (the play icon in the toolbar) to test your scene right in the canvas, without opening a separate preview window:

![The Run scene and Reload scene buttons of the toolbar.](../../images/editor/run-scene-buttons.webp)

* The camera follows the avatar, and **W**, **A**, **S** and **D** walk it around straight away.
* Your clicks and keys reach the scene, as they would for a player, so you can test interactive items.
* Editing is off: the gizmo tools are disabled until you pause or stop.
* The canvas gets a green outline.

![The Scene Editor running a scene: the avatar stands on the scene's ground, and the canvas has a green outline.](../../images/editor/scene-editor.webp)

While the scene runs, the buttons change to **Pause scene** and **Stop scene**:

* **Pause scene** freezes the scene, gives you back the editing tools, and turns the outline blue. The camera stays where it is. Click **Resume scene** to continue.
* **Stop scene** resets the scene to its starting state and brings the free camera back.

While the scene is stopped, **Reload scene** resets it to its starting state without running it.

Press **Shift+C** at any time to switch between following the avatar and the free camera. You can also pick **Follow player** or **Free camera** in the **More options** menu.

### Stopped, running and paused

What the canvas shows depends on whether the scene is stopped, running or paused:

* **Stopped**, when you open the scene or after you click **Stop scene**: the editor's view, made for placing items. The sky, sun and fog go back to their defaults, the scene is lit as at noon, whatever sky or lighting it sets, and its UI is hidden. With the free camera, items attached to the camera or to the player, such as a flashlight, are hidden so they don't follow your editing camera. Editor placeholders, such as [trigger areas](../../sdk7/3d-essentials/trigger-areas.md), [invisible walls](../interactivity/smart-items.md#invisible-walls) and [spawn points](../build/spawn-areas.md), show so you can find and select them.
* **Running**: the scene as players see it, with its own lighting and UI, and the sky, sun and fog it sets with the `Skybox`, `Sun` and `EnvironmentFog` components or the [Skybox smart item](../interactivity/smart-items.md#skybox). Placeholders and spawn points are hidden.
* **Paused**: everything stays as it looked while running, including the scene's sky, sun and fog, and the sky's time of day is held where it was. Placeholders and spawn points stay hidden until you stop or reload the scene.

These views only change what the editor shows. Nothing is written to your scene's files.

### Scene sound

Scenes open muted under the Bevy renderer, so the editor stays quiet while you work. The mute covers every [Audio Source](../../sdk7/3d-essentials/sounds.md), audio stream and video in the scene, and the avatar's footsteps, both while you edit and while the scene runs in the canvas. Click the speaker button, **Turn scene sound on**, to hear the scene. Your choice holds while the scene is open, even if it reloads, and the scene is muted again the next time you open it.

### When the Multiplayer Server stops

If your scene uses a [Multiplayer Server](../../sdk7/networking/authoritative-servers.md), that is, it's built with the `@dcl/sdk@auth-server` SDK, the editor runs the server while the scene is open. Scenes on the regular SDK have no server in the editor. If the server stops unexpectedly, the Creator Hub restarts it on its own, which reloads the editor, and tells you with a message. If it stops more than 3 times within a minute, the Creator Hub stops trying and the scene runs without it. Click **Retry** in the message to start it again, which also reloads the editor.

{% hint style="warning" %}
**📔 Note**: The scene metrics tab is not available under Bevy. Run a scene preview in the desktop or mobile client and view the stats from there.
{% endhint %}

## Preview

To test your scene and experience it like a player, click the **Play** button on the top-right corner. This will open a new window with the Decentraland Desktop Explorer, running just your scene. There you can move around the scene and interact with interactive items.

{% hint style="warning" %}
**📔 Note**: If you don't have it installed on your machine, download the **Decentraland Launcher** from [Decentraland.org](https://decentraland.org).
{% endhint %}

![The Play button, with an arrow beside it that opens the play options.](../../images/editor/preview-button.webp)

Click the arrow next to the **Play** button to open the **Play Options** menu, where you choose whether to preview on the desktop client, in a browser, or on a phone:

![The Play Options menu, with Desktop Client, Web (Bevy) and Show QR Code for Mobile, and the submenu of Desktop Client open.](../../images/editor/play-options.webp)

See [Preview your scene](../../sdk7/getting-started/preview-scene.md) for a full list of all available options.

To open your scene on a phone, choose **Show QR Code for Mobile** in the same menu and scan the code with a phone on the same Wi-Fi network. See [Preview on a phone](../../sdk7/getting-started/preview-scene.md#preview-on-a-phone).

## Saving

Under the Bevy renderer, the editor saves every change as you make it. There is no save button, and **Ctrl+S** (**Cmd+S** on Mac) does nothing. Autosave can't be turned off here: opening a scene that had it off turns it back on.

The title bar shows the save status after the scene's name: **Saving...** while a change is written, then a tick. Rest the pointer on the tick to read **All changes saved**.

## Scene renderer

The Scene Editor draws the canvas with **Bevy**, the same renderer the Decentraland Explorer uses, so the editor shows your scene as players will see it. Under Bevy you can also run the scene right in the canvas, walk around it with the avatar, and hear its sound.

To use the older **Babylon** renderer instead:

1. Click the Creator Hub logo in the top-left corner and select **Settings**.
2. Go to the **EDITOR** tab.
3. Under **Scene renderer**, turn off **Use the Bevy renderer**.

Open scenes reload when you change this setting. Turn it back on to return to Bevy. See [The Babylon renderer](#the-babylon-renderer) for what changes.

A scene on an SDK older than 7.24 always opens with Babylon, and a notice tells you why. Click **Update dependencies** in the notice, and the editor switches to Bevy once the update is done.

The Bevy editor also loads [custom items](../interactivity/custom-items.md), shows placeholder markers for broken or missing assets, and provides friendly error messages with fix actions when your scene's SDK dependencies are outdated.

### The Babylon renderer

With **Use the Bevy renderer** turned off, the editor works differently:

* You can't run the scene in the canvas, and the scene's sound doesn't play. Use [Preview](#preview) to test it.
* The toolbar has a **Preferences** button (the gear icon) with **Enable autosave** and **Invert camera rotation**. Autosave stays on for scenes you've opened with Bevy, until you turn it off here. While autosave is off, save with the **Save changes** button or **Ctrl+S** (**Cmd+S** on Mac).
* The title bar shows the save status only while autosave is on.
* The camera moves as described in [Moving around](#moving-around).

## Scene limits

Decentraland scenes run one next to another, so each scene has a suggested number of materials, textures, triangles, etc, proportional to the number of parcels in the scene. See [scene limitations](../../sdk7/optimizing/scene-limitations.md) for more details.

If the content in your scene goes over any of these numbers, the scene metrics icon on the bottom-left corner of the canvas turns orange. The icon and its panel only work with the [Babylon renderer](#the-babylon-renderer). These numbers are performance guidelines, not hard limits: the scene still publishes and nothing is removed from it, but it may run slower for visitors. The mobile app has [its own limits](../../sdk7/optimizing/scene-limitations.md#mobile-limits), which do stop a scene from loading.

![The scene metrics icon in orange, with a dot that marks a warning.](../../images/editor/triangle-limit1.webp)

Click the icon to view the details.

![The Scene Optimization panel, with the triangles, entities, bodies, materials and textures of the scene next to the suggested numbers, the textures in orange, and a list of warnings.](../../images/editor/triangle-limit2.webp)

{% hint style="info" %}
**💡 Tip**: If you're building a Decentraland World, you can always increase the [scene size](../configure/scene-settings.md#layout) to increase your limits.
{% endhint %}

The content in a Decentraland scene must also avoid spilling onto neighbor parcels. If any part of the models in your scene extend beyond the limits, when you open the scene preview you will see these parts cut off. With the Babylon renderer, the Scene Editor adds a warning icon to the item in the entity tree, and draws a yellow box around the model. The box surrounds the entire model, but you should only really worry about the parts of the model that extend beyond the scene limits.

![A tree surrounded by a yellow box in the canvas, because it extends beyond the edge of the scene.](../../images/editor/out-of-bounds.webp)

{% hint style="info" %}
**💡 Tip**: If the models you want to display don't fit, you may want to increase the size of your scene. See [scene size](../configure/scene-settings.md#layout) to enlarge your scene.
{% endhint %}

Even if the whole geometry of the 3D model fits in your scene, a model might be marked if the model's Bounding Box extends beyond the area. If this is the case, you can ignore the warnings, as the entire model will be displayed correctly. Learn more about [Bounding Boxes](../../3d-modeling/meshes.md#bounding-boxes).

## Clean up assets

Keep your project tidy by removing assets that are no longer used. Open the **Local Assets** tab at the bottom of the screen and click the brush icon.

![The brush icon](../../images/editor/brush-icon.webp)

A dialog opens listing all assets in your scene and highlights those that nothing in your scene uses.

![The Remove Unused Assets dialog, with a list of files and their sizes, two warnings, and the Scan Again and Remove Selected buttons.](../../images/editor/clean-up-assets.webp)

Select the assets you want to delete using the checkboxes, then click **Remove Selected** to remove them.

Deleting an item from the scene does not remove its files. Imported models, textures, or sounds remain in your project until you clean them up, so review unused assets periodically.

### Assets your code uses

The scan also reads your scene's code: the `.ts`, `.tsx`, `.js` and `.jsx` files in `src/`, and the script files in `assets/`. Any asset whose file name appears in that code counts as used, so it isn't marked as unused. The whole file name must appear, in any upper or lower case: `'assets/ui/' + 'button.png'` in your code counts as a use of `button.png`, but `red-button.png` doesn't count as one.

If you tick a file that is in use, a warning icon shows next to it. Hover over the icon to see whether your scene or your code uses it. If you click **Remove Selected** with a file in use ticked, the dialog asks you to confirm first.

{% hint style="warning" %}
**Note:** The scan can't find a file whose name your code builds while it runs, like `'monster' + i + '.glb'`, or a file name your scene gets from a server. Those files still show as unused, so check the list before removing. After you click **Remove Selected**, the files are deleted from the project folder. If you removed something by mistake, press Ctrl+Z (Cmd+Z on Mac) to bring the files back.
{% endhint %}

## Scene settings

Click the **Pencil icon** on the top-right of the screen. This opens a series of scene-level properties to edit.

![The pencil icon](../../images/editor/pencil-icon.webp)

Here you can configure multiple properties including title and thumbnail, scene category, scene size, feature toggles and the time of day.

To set where players appear, select the **Player** entity instead. See [Spawn areas](../build/spawn-areas.md).

See [Scene Settings](../configure/scene-settings.md).

## Publish your scene

Once you're happy with your scene, press the **Publish** button.

![The Publish dialog, asking where to deploy the scene, with the options Worlds and My Land, and a Publish to a different server link below.](../../images/editor/publish-options.webp)

See [Publish scene](../publish/publish-scene.md) for more details.

## See also

- See [Smart items](../interactivity/smart-items.md) for how to add simple interactivity to your scene.
- See [Combine with code](../code/overview.md) for how to edit the code of your scene.
- See [Publish scene](../publish/publish-scene.md) for how to publish your scene to Decentraland.
