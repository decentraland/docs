---
description: >-
  Hide avatars or nametags, disable passports, or force a camera mode for
  players inside a region of your scene.
---

# Modifier Areas

Modifier areas are invisible regions that change how players experience part of your scene. There are two types:

- **Avatar Modifier Area**: Changes how avatars behave or appear for players inside the region, for example hiding avatars or disabling passport popups.
- **Camera Modifier Area**: Forces the player's camera into first person or third person while they are inside the region.

Both types revert to normal behavior when the player walks out.

## In the Scene Editor

### Adding a modifier area

You can add a modifier area in two ways:

**From the asset catalog:** Open the asset catalog and search for **Avatar Modifier Area** or **Camera Modifier Area** under the **Utils** category. Drag it into the scene. The item appears as a translucent placeholder cube that is only visible in the editor, not in the running scene.

![The Avatar Modifier Area and Camera Modifier Area smart items in the asset catalog.](../../../images/editor/modifier-area-items.webp)

**From the components menu:** Select any existing entity, click **+ Add Component** at the top of the properties panel, and choose **Avatar Modifier Area** or **Camera Modifier Area** from the list. See [Add components](../../../scene-editor/build/components.md#add-components) for more details.

![The Add Component button at the top of the properties panel, with its menu open and components listed under 3D Content and Interaction.](../../../images/editor/add-component.webp)

### Sizing the area

The size of a modifier area is controlled by the entity's **Transform scale**. If you scale the entity to 4 x 3 x 4, the modifier region becomes a 4 x 3 x 4 meter box centered on the entity's position. Use the scale gizmo or type exact values in the Transform component to set the size you need.

{% hint style="warning" %}
**Note:** There is no separate "Area" field in the editor panel. The editor keeps the internal area property in sync with the entity's scale automatically, so resizing the entity is all you need to do.
{% endhint %}

### Avatar Modifier Area

The Avatar Modifier Area panel has two settings:

![The Avatar Modifier Area component, with Hide Avatars selected under Modifiers and an Add Player ID button under Exclude Player IDs.](../../../images/editor/avatar-modifier-area-component.webp)

#### Modifiers

A multi-select dropdown with the following options:

- **Hide Avatars**: Avatars inside the area become invisible. Players inside cannot see each other, but players outside the area still see them normally.
- **Disable Passports**: Clicking on a player's avatar inside the area no longer opens their profile popup.

You can select one or both modifiers on the same area. To hide only the nametags, use [code](#hide-nametags). When you add the component, **Hide Avatars** is selected by default. Click the **x** on a modifier to remove it.

#### Exclude Player IDs

A list of wallet addresses that are not affected by the modifiers. Players whose address is in this list behave normally even while inside the area.

Click **Add Player ID** to add an entry, then paste the wallet address. To remove one, click the three-dot menu next to it and select **Remove Player ID**.

This is useful for events where you want to hide audience avatars on a stage but keep the performers visible.

{% hint style="warning" %}
**Note:** Make sure wallet addresses are lowercase. The modifier area uses exact string matching.
{% endhint %}

#### Use cases

- **Privacy zones**: Hide avatars in a backstage or changing area.
- **Clean stages**: Hide audience avatars on a stage so only performers (listed in Exclude Player IDs) are visible.
- **Game arenas**: Disable passports in a combat area so players don't accidentally open profiles during gameplay.

### Camera Modifier Area

The Camera Modifier Area panel has one setting:

![The Camera Modifier Area component, with Camera Mode set to First Person.](../../../images/editor/camera-modifier-area-component.webp)

#### Camera Mode

A dropdown with two options:

- **First Person**: Forces the player into first-person view while inside the area.
- **Third Person**: Forces the player into third-person view while inside the area.

The default is **First Person**. When a player leaves the area, their previous camera mode is restored.

{% hint style="info" %}
**Tip:** Cinematic camera mode is not available here. To control the camera beyond first/third person switching, use a [Virtual Camera](../../3d-essentials/camera.md#using-virtual-cameras) with code.
{% endhint %}

#### Use cases

- **Narrow corridors or puzzle rooms**: Force first person for precise clicking on small objects.
- **Scenic overlooks**: Force third person so players can see their avatar against the backdrop.
- **Tutorial zones**: Ensure all players use the same camera mode during a guided experience.

## In code

Avatars behave and look consistently throughout Decentraland as they walk across scenes. However, you can add an `AvatarModifierArea` to a region of your scene to affect how player avatars behave when they enter that area.

### Placing Avatar Modifier Areas

Add an entity with an `AvatarModifierArea` component and position this entity by using a `Transform` component.

```ts
const entity = engine.addEntity()

AvatarModifierArea.create(entity, {
	area: Vector3.create(4, 3, 4),
	modifiers: [AvatarModifierType.AMT_HIDE_AVATARS],
	excludeIds: []
})

Transform.create(entity, {
	position: Vector3.create(8, 0, 8),
})
```

When creating an `AvatarModifierArea` component, you must provide the following:

* `area`: Size of the modifier area
* `modifiers`: An array listing the modifiers to implement in the area. This property uses values from the `AvatarModifierType` enum.

The supported modifiers are:

* `AvatarModifierType.AMT_HIDE_AVATARS`
* `AvatarModifierType.AMT_DISABLE_PASSPORTS`
* `AvatarModifierType.AMT_HIDE_NAMETAGS`

All the effects of an `AvatarModifierArea` only take place within the region of their area. Players return to normal when they walk out of the area.

An `AvatarModifierArea` affects only players that are inside the area. Entering the area doesn't affect how other players outside the area are perceived.

The effects of an `AvatarModifierArea` are calculated locally for each player. You can have an `AvatarModifierArea` that is only present in the scene for some players and not for others. For example, you could make a "marco polo" game, where only one player in the scene has a modifier area that hides all of the other players. All the other players that don't have this modifier area in their local version of the scene are able to see each other normally.

If the area hides avatars, then the players that don't have the area in their local version of the scene will see all avatars normally, even those that experience themselves as hidden. Players that do have the area will experience themselves and all other avatars as affected by the area when they enter it.

{% hint style="warning" %}
**📔 Note**: Avatar modifier areas are affected by the _position_ and _rotation_ of the Transform component of their host entity, but they're not affected by the _scale_: set the size with the `area` property. The Scene Editor keeps both in sync for you.
{% endhint %}

{% hint style="warning" %}
**📔 Note**: The `AvatarModifierArea`component must be imported via

> `import { AvatarModifierArea } from "@dcl/sdk/ecs"`

See [Imports](../../getting-started/coding-scenes.md#imports) for how to handle these easily.
{% endhint %}

### Hide avatars

When a player walks into an `AvatarModifierArea` that has the `AvatarModifierType.AMT_HIDE_AVATARS` modifier, the player's avatar stops being rendered. This applies both for the player in 3rd person view, and for when other players walk into the area.

```ts
const entity = engine.addEntity()

AvatarModifierArea.create(entity, {
	area: Vector3.create(4, 3, 4),
	modifiers: [AvatarModifierType.AMT_HIDE_AVATARS],
	excludeIds: []
})

Transform.create(entity, {
	position: Vector3.create(8, 0, 8),
})
```

This allows you to replace the default Decentraland avatar with a custom character, like an [NPC avatar](npc-avatars.md) placed at the player's position. To let the player control it, listen to [button events](../button-events/system-based-events.md) and play the matching animations. Other players see it only if you sync its position yourself. To keep the player's own avatar and only change what it wears, see [Scene Wearables](scene-wearables.md) instead.

### Disable Passport Popup

When a player walks into an `AvatarModifierArea` that has the `AvatarModifierType.AMT_DISABLE_PASSPORTS` modifier, clicking on them no longer opens up the passport UI that shows the player bio, inventory, etc.

```ts
const entity = engine.addEntity()

AvatarModifierArea.create(entity, {
	area: Vector3.create(4, 3, 4),
	modifiers: [AvatarModifierType.AMT_DISABLE_PASSPORTS],
	excludeIds: []
})

Transform.create(entity, {
	position: Vector3.create(8, 0, 8),
})
```

This is especially useful in games where accidentally opening this UI could interrupt the flow of a game, for example in a multiplayer shooter game.

### Hide nametags

When a player walks into an `AvatarModifierArea` that has the `AvatarModifierType.AMT_HIDE_NAMETAGS` modifier, the player's nametag is hidden while the avatar itself remains visible.

```ts
const entity = engine.addEntity()

AvatarModifierArea.create(entity, {
	area: Vector3.create(4, 3, 4),
	modifiers: [AvatarModifierType.AMT_HIDE_NAMETAGS],
	excludeIds: []
})

Transform.create(entity, {
	position: Vector3.create(8, 0, 8),
})
```

This is useful for stages, presentations, or scripted scenes where you want to suppress player nametags without hiding the avatars themselves. For example, you might want a clean visual experience during a performance, where avatars are visible but the floating names don't distract viewers.

`AMT_HIDE_NAMETAGS` also hides any custom plates added with the [`AvatarNametag`](avatar-nametags.md) component.

{% hint style="info" %}
**💡 Tip**: `AMT_HIDE_AVATARS` already hides nametags along with the avatar, so you don't need to add `AMT_HIDE_NAMETAGS` when using `AMT_HIDE_AVATARS`. Use `AMT_HIDE_NAMETAGS` only when you want to hide nametags while keeping avatars visible.
{% endhint %}

You can combine `AMT_HIDE_NAMETAGS` with other modifiers like `AMT_DISABLE_PASSPORTS` on the same area:

```ts
const entity = engine.addEntity()

AvatarModifierArea.create(entity, {
	area: Vector3.create(4, 3, 4),
	modifiers: [AvatarModifierType.AMT_HIDE_NAMETAGS, AvatarModifierType.AMT_DISABLE_PASSPORTS],
	excludeIds: []
})

Transform.create(entity, {
	position: Vector3.create(8, 0, 8),
})
```

{% hint style="info" %}
**💡 Tip**: The nametag is only hidden while the player's head or torso is inside the area. If the area is too short and the player double-jumps above it, the nametag will briefly reappear. Make the area tall enough to cover the expected range of movement.
{% endhint %}

### Exclude Avatars

You can exclude a list of players from being affected by a modifier area by adding their player Ids to an array in the `excludeIds` property of the modifier area.

This example hides all avatars in an area, except those of players with specific IDs. You could use this for example on a live event, to only show the event hosts on the stage, and hide any other players that jump onto the stage.

```ts
const entity = engine.addEntity()

AvatarModifierArea.create(entity, {
	area: Vector3.create(4, 3, 4),
	modifiers: [AvatarModifierType.AMT_HIDE_AVATARS],
	excludeIds: ['0xx1...', '0xx2...'],
})

Transform.create(entity, {
	position: Vector3.create(8, 0, 8),
})
```

{% hint style="warning" %}
**📔 Note**: Make sure the player IDs are all written with lower-case letters. Use `.toLowerCase()` if necessary.
{% endhint %}

Modifier areas run locally on each player's instance. The list of excluded IDs can be different for each player. In the example below, each player excludes their own ID from a modifier that hides avatars, so that they each view their own avatar and no others.

```ts
import { getPlayer } from '@dcl/sdk/src/players'

export function main() {
	let userData = getPlayer()
	if (!userData) return

	const entity = engine.addEntity()

	AvatarModifierArea.create(entity, {
		area: Vector3.create(16, 5, 16),
		modifiers: [AvatarModifierType.AMT_HIDE_AVATARS],
		excludeIds: [userData.userId],
	})

	Transform.create(entity, {
		position: Vector3.create(8, 0, 8),
	})
}
```

{% hint style="danger" %}
**❗Warning**\
If the list of excluded IDs is going to be periodically changed (for example based on players entering or leaving an area), make sure that the list is kept in order. Perform a `.sort()` on the array, so that the list remains in the same order each time it's passed. This way, only the changes to the list are computed. Otherwise, this can have a significant impact on the scene's performance.

```ts
AvatarModifierArea.create(entity, {
	area: Vector3.create(16, 5, 16),
	modifiers: [AvatarModifierType.AMT_HIDE_AVATARS],
	excludeIds: myAvatarList.sort(),
})
```
{% endhint %}

### Camera mode areas

To force first or third person in a region from code, use the `CameraModeArea` component. See [1st and 3rd person camera modes](../../3d-essentials/camera.md#1st-and-3rd-person-camera-modes).

### Overlapping areas and runtime changes

Each avatar carries one on/off flag per effect, not a count of the areas they're standing in. Every area writes that same flag, and the last write wins. Two consequences catch people out:

* **Leaving one area re-shows the avatar, even while they're still inside another.** Walking out of a small area that hides avatars makes the avatar visible again, although a scene-wide hiding area still covers that spot.
* **An area whose `excludeIds` lists a player writes "visible" for them on entry**, for each effect that area itself lists. That overrides a hide-everyone area they're also standing in.

Prefer one area at a time per avatar. If areas do overlap, make them agree on every effect.

**Removing a modifier in place doesn't undo it.** When you change an area's fields, the client re-applies the modifiers that are listed now. Nothing restores an effect whose modifier you took off the list, so emptying `modifiers`, or swapping `AMT_HIDE_AVATARS` for `AMT_HIDE_NAMETAGS`, leaves avatars hidden. Adding a modifier in place does work.

To switch an area to a different set of modifiers, delete the entity and create the replacement in the same frame:

```ts
import { AvatarModifierArea, AvatarModifierType, engine, Entity, Transform } from '@dcl/sdk/ecs'
import { Vector3 } from '@dcl/sdk/math'

// Replace the area instead of editing its modifiers in place
function setModifiers(oldArea: Entity, modifiers: AvatarModifierType[]): Entity {
	engine.removeEntity(oldArea) // this also re-shows every avatar inside it

	const area = engine.addEntity()
	Transform.create(area, { position: Vector3.create(8, 1, 8) })
	AvatarModifierArea.create(area, {
		area: Vector3.create(16, 5, 16),
		modifiers,
		excludeIds: [],
	})
	return area
}
```

### Debug modifier areas

It can be tough to know exactly what parts of the scene your modifier areas cover based on the code. Visual feedback helps a lot to confirm that they're well placed.

To verify the positions of a `AvatarModifierArea` or a `CameraModeArea`, give the entity holding it a `MeshRenderer` component with a `box` shape, and set the scale to the same size as the `area` of the modifier area.

{% hint style="warning" %}
**📔 Note**: Modifier areas aren't affected by the `scale` property of the transform, their size is based on their `area` property.
{% endhint %}

```ts
const entity = engine.addEntity()
const areaSize = Vector3.create(8, 3, 8)

AvatarModifierArea.create(entity, {
	area: areaSize,
	modifiers: [AvatarModifierType.AMT_HIDE_AVATARS],
  	excludeIds: []
})

Transform.create(entity, {
	position: Vector3.create(8, 0, 8),
	scale: areaSize,
})

MeshRenderer.setBox(entity)
Material.setPbrMaterial(entity, {
	albedoColor: Color4.create(0.5, 0.5, 0.5, 0.5),
})
```

To activate the effects of the modifier area, the player's head or torso must enter the area. It won't take effect if only the player's feet are in the area. Make sure the player can't easily evade the area by jumping.

{% hint style="warning" %}
**📔 Note**: The full area should fit inside the limits of your scene.
{% endhint %}

{% hint style="info" %}
**💡 Tip**: For working examples, see the [`9,99-modifier-areas`](https://github.com/decentraland/sdk7-test-scenes/tree/main/scenes/9,99-modifier-areas) test scene, which combines `AvatarModifierArea` with runtime-mutated `excludeIds`, and [`10,99-avatar-modifier-hide-nametags`](https://github.com/decentraland/sdk7-test-scenes/tree/main/scenes/10,99-avatar-modifier-hide-nametags), which isolates the `AMT_HIDE_NAMETAGS` modifier.
{% endhint %}

## Combining modifier areas

You can place both types of modifier area on the same entity, and an avatar modifier area and a camera modifier area that overlap don't affect each other. If two avatar modifier areas overlap, the last one to act on an avatar wins. See [Overlapping areas and runtime changes](#overlapping-areas-and-runtime-changes).

{% hint style="warning" %}
**Note:** Limit the number of modifier areas in your scene to just a couple. Using too many can have a significant impact on performance.
{% endhint %}
