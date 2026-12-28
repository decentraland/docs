---
description: Understand how an item's components work
---

# Components

Select an item by clicking on it on the canvas or on the entity tree. You'll then see its components displayed on the properties panel, on the right of the screen. Different items have different components that each display specific settings.

![The properties panel of a Fountain item, with the Add Component button, tags, a Transform component and a GLTF component.](../../images/editor/components-in-editor.webp)

Most non-interactive items have the following components:

- **Transform**: Sets the position, rotation, and scale of the item. If the item is a child of another item on the [Entity Tree](../get-started/about-editor.md#the-entity-tree), these values are relative to those of the parent's.
- **GLTF**: What 3D model to load. It includes the local path to the file for this 3D model. It also includes some properties for configuring [colliders](../../sdk7/3d-essentials/colliders.md#colliders-on-3d-models) on the model.

The items in your scene are all **Entities**. Everything in a scene is an Entity, they are the basic building blocks of scenes. Items are Entities that have at least a position and a visible shape.

## Add components

To add Components to any Entity, click **+ Add Component** at the top of the properties panel and select the Component from the list. See [Make any item smart](../interactivity/make-any-item-smart.md)

![The Add Component button at the top of the properties panel, with its menu open and components listed under 3D Content and Interaction.](../../images/editor/add-component.webp)

You can delete any Component from an Entity by clicking the three dots icon on its right, and selecting **Delete Component**.

The same menu has **Reset values**, which returns the component to the values it had when it was added. With several entities selected, it resets all of them as a single undo step. The entity keeps its parent, and the ids that other items use to reference it. **Particle System**, **Actions**, **Triggers** and **States** don't offer it: triggers on other items point at actions and states by name, so emptying those lists would break them.

## Create an entity from scratch

To create a fresh new Entity, right click on the root **Scene** Entity in the Entity tree, or on any other Entity, and select **Add Child**

![The right-click menu of the Scene entity, with the option Add child.](../../images/editor/new-entity.webp)

This creates an empty Entity with just a **Transform** Component. The new entity is a child of the parent entity you clicked on. You can then add any other Components you want to it to shape it into anything you desire.

## Available components

The following Components can be added to any Entity via the Scene Editor UI:

- **Mesh Renderer**: Gives the Entity a visible shape based on a primitive shape (cube, plane, cylinder, or sphere).
- **Mesh Collider**: Gives the Entity an invisible collider geometry. This can block the player from walking through the item, and/or can make it clickable. See [collider](../../sdk7/3d-essentials/colliders.md).
- **Material**: Defines the color, texture, and other properties of an Entity that has a **Mesh Renderer** Component. See [materials](../../sdk7/3d-essentials/materials.md).

  {% hint style="warning" %} **📔 Note**: The item Must have a **Mesh Renderer** Component. It doesn't affect items with a **GLTF** visible shape. {% endhint %}

- **Visibility**: Defines if an Entity is invisible.
- **Light Source**: Adds a light to the Entity.

- **Swap Material**: Swaps the material of an Entity that has a **GLTF** component. If the 3D model has multiple meshes, you can swap the material of each mesh individually.

- **Audio Source**: Plays a sound from a sound file at the location of the Entity. See [Sounds](../../sdk7/3d-essentials/sounds.md).
- **Text Shape**: Displays text in the 3D space. See [Text](../../sdk7/3d-essentials/text.md).
- **Pointer Events**: Marks an Entity as clickable, displaying a hover-hint.

{% hint style="warning" %}
**📔 Note**: The **Pointer Events** Component only provides feedback. To perform actions when an Entity is interacted with, see [Make any item smart](../interactivity/make-any-item-smart.md)
{% endhint %}

- **Multiplayer**: Shares any changes that happen to the Entity so that all players in the scene see it too. It can be configured to only share changes on certain components. See [Serverless Multiplayer](../../sdk7/networking/serverless-multiplayer.md#mark-an-entity-as-synced) for more details.
- **Animator**: Controls the playback of animations on an Entity with a **GLTF** 3D model. See [3D model animations](../../sdk7/3d-essentials/3d-model-animations.md).
- **Tween**: Makes the Entity gradually move, rotate, or scale over a period of time. See [Move entities](../../sdk7/3d-essentials/move-entities.md).
- **Billboard**: Makes the Entity always rotate to face the player. See [Face the user](../../sdk7/3d-essentials/entity-positioning.md#face-the-player).
- **Avatar Attach**: Attaches the Entity to the player's avatar, so it follows them around. See [Attach an entity to an avatar](../../sdk7/3d-essentials/entity-positioning.md#attach-an-entity-to-an-avatar).
- **Video Player**: Plays a video inside the scene, that can be displayed on the Entity via its **Material**. See [Video playing](../../sdk7/media/video-playing.md).
- **NFT Shape**: Displays the image of an NFT inside a frame. See [Display an NFT](../../sdk7/media/display-a-certified-nft.md).
- **Particle System**: Emits particles from the Entity's location, for effects like smoke, fire or sparkles. See [Particle systems](../../sdk7/3d-essentials/particle-system.md).
- **Virtual Camera**: Defines a custom camera angle that the scene can switch the player's view to. See [Camera](../../sdk7/3d-essentials/camera.md).
- **Avatar Modifier Area**: Changes how avatars behave or appear for players inside a region centered on this entity. The entity's scale sets the size of the region. See [Modifier Areas](../../sdk7/interactivity/avatars/modifier-areas.md).
- **Camera Modifier Area**: Forces the player's camera into first or third person inside a region centered on this entity. The entity's scale sets the size of the region. See [Modifier Areas](../../sdk7/interactivity/avatars/modifier-areas.md).
- **Script**: Attaches a custom code module to the Entity, with parameters you can configure from the UI. See [Script component](../code/script-component.md).
- **Avatar Shape (NPC)**: Shows an avatar on the Entity, such as an NPC, and lets you dress it with wearables. See [NPCs and Player Avatars](../../sdk7/interactivity/avatars/npc-avatars.md).

The **Player** entity has its own menu, with **Avatar Shape**, **Locomotion Settings** and **Input Modifier**, which change each visitor's avatar while they are in your scene. See [Dress the player](../../sdk7/interactivity/avatars/scene-wearables.md#in-the-scene-editor) and [Locomotion](../../sdk7/interactivity/avatars/locomotion.md#in-the-scene-editor).

{% hint style="warning" %}
**📔 Note**: Other components exist on the SDK that are currently only usable via code. You can also create your own [Custom components](../../sdk7/architecture/custom-components.md) via code, these won't have a UI representation, but can be added and edited via code.

See [Combine with code](../code/overview.md) for how to edit the code of your scene.

Also note that an Entity can only hold **one** of each Component. It's not possible to assign a second instance of a Component that already exists in the entity. For example, you can't add two **Actions** components to a same Entity.
{% endhint %}

## Settings worth knowing

Most component fields map one to one onto the SDK page linked above. A few are easy to miss, or behave in a way that isn't obvious from the field name.

### Pick a colour

Click a colour field to open the colour panel beside it. Drag in the square to set the saturation and brightness, use the slider under it to set the hue, or type a hex value: 3, 6 or 8 digits. Press **Esc** or click outside to close the panel. In fields like **Material** colours, pick **Custom** in the field's dropdown first.

When several selected entities have different colours, the field shows `--`, and opening the panel changes nothing until you pick a colour.

### Settings of each component

The settings that need an explanation are on the page of each topic:

- **GLTF** collision layers: [Colliders](../../sdk7/3d-essentials/colliders.md#collisions-of-a-3d-model)
- **Audio Source**: [Sounds](../../sdk7/3d-essentials/sounds.md#in-the-scene-editor)
- **Video Player**: [Video](../../sdk7/media/video-playing.md#video-player-settings)
- **Text Shape**: [3D text](../../sdk7/3d-essentials/text.md#in-the-scene-editor)
- **Material**: [Materials](../../sdk7/3d-essentials/materials.md#in-the-scene-editor)
- **Particle System**: [Particles](../../sdk7/3d-essentials/particle-system.md#in-the-scene-editor)
- **Tween**: [Move entities](../../sdk7/3d-essentials/move-entities.md#in-the-scene-editor)

{% hint style="info" %}
**💡 Tip**: Some component properties can only be set from code. Editing an entity in the inspector no longer discards them, so you can set a value in your scene's code, then keep using the editor on that entity without losing it.
{% endhint %}

## Smart items

[Smart items](../interactivity/smart-items.md) can also include special components that Control the Entity's interactivity. These are typically:

- **Actions**: Lists all the possible actions the item can carry out.
- **Triggers**: Determines when the actions from the Actions component are carried out.
- **States**: Keeps track of the item's current state. The state can be used for conditional logic, to only trigger certain actions if the item is on certain state.
- **Counter**: Keeps track of a counter. The counter can be used for conditional logic, to only trigger certain actions if the counter's value is equal/greater/lower than a given value.

See [Smart items advanced](../interactivity/smart-items-advanced.md) for more details.

## About entities and components

Everything in a scene is an Entity. All the items and smart items in the scene are Entities.

All the traits of an Entity are determined by its components. They define what the Entity is, where it is, how it sounds, and how it behaves. For example, a **Transform** component stores the Entity's coordinates, rotation and scale. A **MeshRenderer** component gives the Entity a visible shape (like a cube or a sphere), and a **Material** component gives the Entity a color or texture.

The values on components can change over time. In the Scene Editor you configure the initial values for these components. But once your scene is running, the player's actions or the passage of time can change those values.

For example, a moving platform Smart Item has an initial position that you set via its **Transform** component, but after the actions of this item make it move, its **Transform** will hold different values.

See [Entities and components](../../sdk7/architecture/entities-components.md) for an in-depth look at this concept and how they're used by Decentraland scenes.
