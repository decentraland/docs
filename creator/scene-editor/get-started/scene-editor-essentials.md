---
description: How to use the Scene Editor
---

# Scene Editor Essentials

The Scene Editor's UI is divided into a few different sections, with different purposes.

![](../../images/editor/editor-layout.webp)

- **Canvas**: Manipulate items directly and see what your scene looks like.
- **Entity tree**: Contains a list of all items in the scene and their hierarchy.
- **Properties**: Displays details about the currently selected item.
- **Resources**: Shows resources that are available to use.

## Moving around

To find your way around the Scene Editor:

- Use **W** and **S** to move close or far. You can also use the mouse scroll wheel, or **+** and **-** keys
- Use **A** and **D** to move sideways.
- With the default Bevy renderer, the arrow keys work like **W**, **A**, **S** and **D**.
- Use **Q** and **E** to move up and down.
- Click the **Right Mouse Button** and drag to rotate the camera.
- With the Babylon renderer, press **Space bar** to reset the camera back to the default position. With the default Bevy renderer, **Space** moves the camera up. See [Move the free camera](about-editor.md#move-the-free-camera).
- Use **Left Mouse Button** to click and select items, and to drag the gizmos that move them.

## Preview on mobile

The **Play Options** menu next to the **Play** button has a **Show QR Code for Mobile** option. Scan the QR code with a phone on the same Wi-Fi network to open your scene in the [Decentraland mobile app](../../build-for-mobile/mobile-client/overview.md). This is the recommended way to validate UI, controls, and performance for mobile players. See [Preview on mobile](../../build-for-mobile/develop/preview-on-mobile.md) for the full guide.

## Set the Ground

The scene's ground can use various different textures. You can find these in the different themed asset packs in the item menu.

Items of type **Ground** have a paint bucket icon on them. If you drag one of these into your scene, it covers all of your scene's ground with copies of this item.

![](../../images/editor/ground.webp)

You can also add a single copy of the item by holding **Shift** while you drag the ground onto the scene.

![](../../images/editor/ground-entities.webp)

The collection of ground items appear in the [entity tree](scene-editor-essentials.md#the-entity-tree) inside a folder. Each one of them is locked, to prevent accidentally selecting. [Untoggle](scene-editor-essentials.md#lock-or-hide-items) the items to move or edit them.

To make hills, valleys and ponds instead of flat ground, use the experimental [Terrain](../build/terrain.md) tool.

## Add items

Navigate the themed asset pack categories on the menu on the bottom to find different items that you can place on your scene.

![](../../images/editor/asset-packs.webp)

You can also use the search box. Note that when you're inside an asset pack, the search only looks in that asset pack.

To place an item, click and drag it in from the asset pack menu into a location on your scene in the canvas.

![](../../images/editor/drop-item.webp)

{% hint style="info" %}
**💡 Tip**: Your changes are saved automatically whenever you add, move, or edit properties of any of the items in your scene. The title bar shows **Saving...** and then a tick. See [Saving](about-editor.md#saving).
{% endhint %}

To duplicate an item, select it and hit **Ctrl + C** and then **Ctrl + V**. You can also find the item on the [entity tree](scene-editor-essentials.md#the-entity-tree) to right-click and select the option **Duplicate**. The new item will be perfectly overlapping the original.

To delete an item from the scene, select it press the _Delete_ key.

See [Import items](../build/import-items.md) for adding your own custom 3D models from disk.

{% hint style="warning" %}
**📔 Note**: Once you dragged a 3D model into your scene, it's downloaded into your project folder and remains there even if you delete it. These unused models can increase the size of your scene.

To delete them, see [Clean up assets](#clean-up-assets).
{% endhint %}

## Position items

{% embed url="https://www.youtube.com/watch?v=cNl02PFPdcQ" %}

Click an item to select it, then move it with one of the tools on the top menu:

![](../../images/editor/gizmos.webp)

- **Move tool**: Click and drag each arrow to move the item in a single axis at a time. With this tool you can also position things above the ground level.
- **Rotate tool**: Click and drag each of the hoops around the item to rotate the item on one axis at a time.
- **Scale tool**: Click on the center of the gizmo and drag in or out to enlarge. This tool also lets you stretch an item in a single axis to change its proportions, to do this click on one of the axis of the gizmo and drag.

![](../../images/editor/move-items.webp)

To have greater precision while moving, rotating or scaling an item, press and hold the _Shift_ key while making adjustments. This will avoid snapping to the grid.

While you drag a gizmo, the item's **Transform** values in the properties panel follow the drag, so you can read the exact position, rotation or scale as you go. The change is saved, and goes into the undo history, once you release.

Click the **Snap to grid** button (the grid icon) to turn snapping on or off. When it's off, the behavior of **Shift** is inverted: you don't follow the grid by default, you do if you hold **Shift**.

To change the movement granularity and other settings, click the arrow beside the **Snap to grid** button. With the Babylon renderer, click the downward arrow on the right of the tools instead: there, the **Snap** checkbox at the top of the panel turns snapping on or off. The following settings are available:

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

You can drag to select while the scene is stopped, or paused with the free camera. With the [Babylon renderer](about-editor.md#the-babylon-renderer), select items one by one with **Ctrl** + click.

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

## Smart items

Smart items are special items that come with built-in interactive behaviors. See [Smart items](../interactivity/smart-items.md) for more details.

![](../../images/editor/smart-items.webp)

## The entity tree

On the left margin, you'll see a tree structure with all of the entities in the scene. This includes all of the items you add, as well as a few default entities.

{% hint style="info" %}
**💡 Tip**: Everything in a scene is an Entity, they are the basic building blocks of scenes. Items are Entities that have at least a position and a visible shape.
{% endhint %}

Instead of selecting an item by clicking on it from the 3D view of the scene, you can select it from the tree view. Click the right-mouse button on an entity to reveal more options: you can rename, delete, or duplicate, also create a child entity, turn it into a custom item, or add a component to the entity.

![The entity tree with the right-click menu open on the Bird Fountain entity, listing Rename, Add child, Duplicate, Delete, Create Custom Item and Add component.](../../images/editor/entity-tree-context-menu.webp)

### Searching the entity tree

A search box at the top of the entity tree lets you find entities by name. Type part of an entity's name and the tree filters to show only matching entities and their parent hierarchy, so you can see where each match sits in the tree. The search is case-insensitive. Parent entities of matches are automatically expanded so every result is visible.

Press **Escape** or click the clear icon to remove the filter and return to the full tree. If an entity is selected, clearing the search scrolls back to the selected entity so you don't lose your place.

![The entity tree filtered by the search term fount: only the Camera, Scene and Bird Fountain entities remain visible, with the Scene parent expanded to show the match.](../../images/editor/entity-tree-search.webp)

### Entity hierarchy

Entities follow a hierarchy that can have as many levels as you want. Establish a parent-child relationship between two entities by dragging one item onto another on the tree. A child entity inherits the position of the parent, so when the parent moves, it carries any children with it. This can be practical while building a scene, for example you can set glasses and plates as children of a table, and then move the table without needing to readjust anything else. It can also be important when interacting with the scene, for items to move together.

![](../../images/editor/item-hierarchy.webp)

You can also minimize or expand the children of an entity to keep the view simple, this action has no effect on the scene.

### Special entities

The scene includes a couple of special entities that you can see in the entity tree.

- **Scene**: This refers to the root entity, everything you add in the scene is a child of this entity. You can open it to view [scene settings](scene-editor-essentials.md#scene-settings).
- **Player**: The player's avatar. You can add special components to this entity that can change gameplay mechanics. You can also drag other entities to be children of the avatar. If an entity is a child of the avatar, its position will be fixed to the player. Use this for example to add a floating marker over the player's head, that follows the player around.
- **Camera**: The player's camera. You can drag other entities to be children of the camera. If an entity is a child of the camera, its position will be fixed on screen. Use this for example to display a gun in a shooter game, that is always in view even if the player points up or down.

### Lock or hide items

You might find it handy to sometimes lock an item, to prevent accidentally selecting and moving it. This is especially useful for background items, like the ground, or a building. To lock an item, look for it on the entity tree on the left, hover over it, and select the lock icon. You can toggle this behavior on and off via that same icon.

You might also want to hide an item that could obstruct your view while placing others. This is especially useful to hide the roof or a building, while working on the interiors. Hidden items are only hidden in the Scene Editor's canvas window, not to players entering the scene. To hide an item, look for it on the entity tree on the left, hover over it, and select the eye icon. You can toggle this behavior on and off via that same icon.

![](../../images/editor/hide-lock-item.webp)

## Properties panel

Select an item by clicking on it on the canvas or the entity tree. You'll then see its components displayed on the properties panel, on the right of the screen. Different items have different components that each display specific settings.

![](../../images/editor/components-in-editor.webp)

Most non-interactive items have the following components:

- **Transform**: Sets position, rotation, and scale of the item.
- **GLTF**: What 3D model to load.

[Smart items](../interactivity/smart-items.md) can include other components.

To return a component to the values it had when it was added, open its options menu and choose **Reset values**. With several items selected, it resets all of them, and one **Ctrl+Z** (**Cmd+Z** on Mac) undoes it. An item keeps its parent, and the ids that other items use to reference it. **Particle System**, **Actions**, **Triggers** and **States** don't offer it: triggers on other items point at actions and states by name, so emptying those lists would break them.

See [Components](../build/components.md) to learn more.

## Scene limitations

Decentraland scenes run one next to another, so each scene has a suggested number of materials, textures, triangles, etc, proportional to the number of parcels in the scene. See [scene limitations](../../sdk7/optimizing/scene-limitations.md) for more details.

If the content in your scene goes over any of these numbers, the Scene Editor shows a warning on the bottom-left corner. These numbers are performance guidelines, not hard limits: the scene still publishes and nothing is removed from it, but it may run slower for visitors.

![](../../images/editor/triangle-limit1.webp)

You can expand this menu to view details.

![](../../images/editor/triangle-limit2.webp)

{% hint style="info" %}
**💡 Tip**: If you're building a Decentraland World, you can always increase the [scene size](../configure/scene-settings.md#layout) to increase your limits.
{% endhint %}

The content in a Decentraland scene must also avoid spilling onto neighbor parcels. If any part of the models in your scene extend beyond the limits, when you open the scene preview you will see these parts cut off. The Scene Editor will mark the entire model in red, but you should only really worry about the parts of the model that extend beyond the scene limits.

![](../../images/editor/out-of-bounds.webp)

{% hint style="info" %}
**💡 Tip**: If the models you want to display don't fit, you may want to increase the size of your scene. See [scene size](../configure/scene-settings.md#layout) to enlarge your scene.
{% endhint %}

Even if the whole geometry of the 3D model fits in your scene, a model might be marked in red if the model's Bounding Box extends beyond the area. If this is the case, you can ignore the warnings, as the entire model will be displayed correctly. Learn more about [Bounding Boxes](../../3d-modeling/meshes.md#bounding-boxes).

## Clean up assets

Keep your project tidy by removing assets that are no longer used. Open the **Local Assets** tab at the bottom of the screen and click the brush icon.

![](../../images/editor/brush-icon.webp)

A dialog opens listing all assets in your scene and highlights those that nothing in your scene uses.

![](../../images/editor/clean-up-assets.webp)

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

![](../../images/editor/pencil-icon.webp)

Here you can configure multiple properties including title and thumbnail, scene size, scene category and age rating, player spawn locations, and feature toggles.

See [Scene Settings](../configure/scene-settings.md).

## See also

- See [Smart items](../interactivity/smart-items.md) for how to add simple interactivity to your scene.
- See [Combine with code](../code/overview.md) for how to edit the code of your scene.
- See [Publish scene](../publish/publish-scene.md) for how to publish your scene to Decentraland.
