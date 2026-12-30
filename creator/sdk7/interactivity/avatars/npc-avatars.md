---
description: >-
  Add NPCs that players can talk to, dress them with wearables, and move and
  animate them, in the Scene Editor or in code.
---

# NPCs

NPCs (non-player characters) are avatars that aren't players. Use them as guides, shopkeepers, enemies or a crowd. You can place and dress them in the Scene Editor, and control them from code.

To change how the player's own avatar looks, see [Scene Wearables](scene-wearables.md). To change how it moves, see [Locomotion Settings and Restrictions](locomotion.md).

## In the Scene Editor

### Add an NPC players can talk to

The quickest way to add a character is the **NPC** smart item:

![The NPC smart item in the asset catalog.](../../../images/editor/npc-item.webp)

1. In the **Asset Packs** tab, find **NPC** in the **Social** category, or search for `npc`.
2. Drag it into your scene.
3. Run the scene and click the NPC. A conversation opens at the bottom of the screen.

The NPC comes dressed in a base outfit and with a sample conversation. Change what it says in its `dialogs.json` file, see [NPC](../../../scene-editor/interactivity/smart-items.md#npc). Change how it looks in its **Avatar Shape** component, see [Dress an avatar](#dress-an-avatar).

To show an avatar without the conversation, for example a crowd or a shopkeeper that only waves, add the component on its own instead: select an entity, click **+ Add Component** at the top of the properties panel, and choose **Avatar Shape (NPC)**. The new NPC starts in the base outfit for its body.

### Dress an avatar

The **Avatar Shape** panel shows a live preview of the avatar at the top, and the fields under it:

![The Avatar Shape component of an NPC, with a preview of the avatar, its name tag, body shape and skin colour.](../../../images/editor/npc-avatar-shape.webp)

* **Name Tag**: the name shown over the avatar. Explorers add `#` and the last four characters of the avatar's ID after it, shown in grey beside the field. Leave it empty for no name tag.
* **Body Shape**: **A** or **B**. Changing it swaps the base outfit for the one of the new body.
* **Skin Colour**. See [Pick a colour](../../../scene-editor/build/components.md#pick-a-colour). Hair and eye colours are set on their wearable rows, see [Choose wearables](#choose-wearables).
* **Wearables**: one row per slot, grouped under **Head**, **Body** and **Accessories**.
* **Show only wearables**: hides the skin, hair and face, so only the wearables show. Use it for costumes, mascots and robots.
* **Animation**: its **Plays** row sets what the avatar plays when the scene starts. See [Play an animation](#play-an-animation).

#### Choose wearables

Click a slot's row to open its picker beside the panel. The picker lists:

* **In this scene**: the wearables in your scene's files that fit the slot. See [Wearables from your scene files](scene-wearables.md#wearables-from-your-scene-files).
* **Base**: the base avatar wearables, starting with **None** to leave the slot empty.
* **Catalog**: wearables from the Marketplace, once you type a search term.

Click a wearable to put it on. The picker stays open so you can compare a few. Press **Esc** or click outside to close it.

You can also paste a wearable's URN or the path of a `.glb` file into the search field. The picker tells you which slot it really takes, for example **Goes to Hat**, and choosing it adds a row for that slot.

To fill a slot that has no row yet, such as a hat or earrings, click the **+** next to its group and pick the slot. Eyes, eyebrows and mouth always have a row and can't be removed: their picker's **Default** tile brings back the base item. The hair, eyebrows and facial hair rows show a swatch for the hair colour, and the eyes row one for the eye colour: click it to change the colour.

You can also drag a wearable from the **Local Assets** tab onto the wearables section to put it on.

{% hint style="warning" %}
**📔 Note**: A wearable or emote that isn't from the base avatars, such as one from the catalog, shows an orange warning icon. Make sure you have the creator's permission to use it in your scene if it isn't your creation.
{% endhint %}

Items that the avatar doesn't show, for example because a later item takes the same slot, are listed under **Not worn**, where you can remove them.

#### Play an animation

The **Plays** row, under **Animation**, picks what the avatar plays when the scene starts. Its picker lists:

* **In this scene**: animation files in your scene, named `<name>_emote.glb`.
* **Built-in**: animations that ship with Decentraland, such as `wave` or `clap`.
* **Catalog**: published emotes from the Marketplace, once you type a search term.

Click **Play again** next to the row to replay the animation. To play animations from code instead, see [Animations](#animations).

## In code

{% hint style="info" %}
**💡 Tip**: For an NPC that players can click to talk to, with a conversation tree, use the [NPC smart item](../../../scene-editor/interactivity/smart-items.md#npc).
{% endhint %}

### Create an avatar

The following snippet creates an avatar with random wearables and body shape, and name "NPC".

```ts
const myAvatar = engine.addEntity()
AvatarShape.create(myAvatar)

Transform.create(myAvatar, {
	position: Vector3.create(4, 0.25, 5),
})
```

When passing data to generate an `AvatarShape`, the following fields are required:

* `id`: (required) Internal identifier for the Avatar. The last 4 characters of the `id` show after the NPC's name, in faded text, like a player's wallet suffix. An `id` shorter than 4 characters shows `0000`. Give each NPC an `id` whose ending reads well next to its name, for example `'guide-0001'`.
* `wearables`: (required) Array with the wearables that the avatar currently has on. Each item is a wearable URN, or the path to a `.glb` file in your scene, see [Scene Wearables](scene-wearables.md#wearables-from-your-scene-files). If wearables conflict (like two of them are hats), the last one in the list replaces the other. Set it to `[]` for none.
* `emotes`: (required) Array with list of URNs for NFT emotes that the avatar is capable of playing. Set it to `[]` for none.

The following optional fields are also available:

* `name`: Name to display over the Avatar's head. Default: "NPC". Set it to an empty string to show no name at all, which is useful when you only want an [Avatar Nametag](avatar-nametags.md) plate above the NPC.
* `bodyShape`: String to define which body shape to use. Valid options are 'urn:decentraland:off-chain:base-avatars:BaseMale' and 'urn:decentraland:off-chain:base-avatars:BaseFemale'.
* `eyeColor`: _Color3_ for the eye color (any color is valid)
* `skinColor`: _Color3_ for the skin color (any color is valid)
* `hairColor`: _Color3_ for the hair color (any color is valid)
* `talking`: If _true_, it displays a green set of bars next to the name, like when players use voice chat in-world.
* <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>💡 Tip</strong>: See <a href="../../3d-essentials/color-types.md">color types</a> for more details on how to set colors.</p></div>

{% hint style="warning" %}
**📔 Note**: The `AvatarShape`component must be imported via

> `import { AvatarShape } from "@dcl/sdk/ecs"`

See [Imports](../../getting-started/coding-scenes.md#imports) for how to handle these easily.
{% endhint %}

{% hint style="warning" %}
**📔 Note**: The URN fields must follow the same format used for [NFTShapes](../../media/display-a-certified-nft.md): `urn:decentraland:<CHAIN>:<CONTRACT_STANDARD>:<CONTRACT_ADDRESS>:<TOKEN_ID>`
{% endhint %}

### Move an NPC

To move an NPC, change the `position` of its `Transform`. The avatar doesn't jump to the new position: it walks there from where it is, at about 4 meters per second, and moves faster when the target is 1.5 meters away or more. While it moves, it turns to face the direction it's walking in. The `rotation` you set in the `Transform` is only applied once it arrives.

```ts
// The NPC walks from its current position to the new one
Transform.getMutable(myAvatar).position = Vector3.create(10, 0.25, 5)
```

To control the movement yourself, use a [Tween](../../3d-essentials/move-entities.md). A Tween on the position replaces this automatic walk, and a Tween on the rotation stops the NPC from turning to face where it walks. An entity can only have one Tween at a time, so you can't tween both the position and the rotation of the same entity at once.

### Animations

Avatars play default idle animations while still.

To play animations on the avatar, set the `expressionTriggerId` string to the name of the animation you want to play.

```ts
const myAvatar = engine.addEntity()
AvatarShape.create(myAvatar, {
	id: 'dancer-0001',
	emotes: [],
	wearables: [],
	expressionTriggerId: 'robot',
})

Transform.create(myAvatar, {
	position: Vector3.create(4, 0.25, 5),
})
```

The `expressionTriggerId` field supports all [default animations](avatar-animations.md#default-animations), as well as custom animations [from a scene file](avatar-animations.md#custom-animations), and even URNs from emotes that are published to the marketplace.

To use a custom animation, give the path to the `_emote.glb` file from your project's root folder, for example `'assets/animations/Cheer_emote.glb'`. As with [`triggerSceneEmote()`](avatar-animations.md#custom-animations), a wrong path plays nothing.

{% hint style="warning" %}
**📔 Note**: `AvatarShape` has no `mask` field, so an `expressionTriggerId` animation always plays on the whole body. [Animating only the upper body](avatar-animations.md#animate-only-the-upper-body) is available on the player's own avatar, not on NPCs.
{% endhint %}

#### Moving an NPC while it plays an emote

Writing the avatar's `Transform.position`, or running a [Tween](../../3d-essentials/move-entities.md) on it, cancels the emote that is playing. The avatar drops back to its walk cycle, because Decentraland works out which locomotion animation to blend from how far the avatar moved since the last frame.

To move an NPC during an emote, if the movement is over a small area you may want to bake the movement into the animation itself, as root or hips motion inside the `_emote.glb` file.

#### Looping Animations

Animations on an `AvatarShape` play once, if you want the avatar to keep looping an animation, you should create a system that tells it to play the animation again every couple of seconds.

The one exception is the looping default emotes, `sittingChair1`, `sittingChair2`, `sittingGround1` and `sittingGround2`, which hold their pose on an `AvatarShape` with no need to replay them. A custom animation from a file never loops on an `AvatarShape`, even if the clip itself is marked as looping, so a sustained custom pose needs the replay pattern below.

Use the `expressionTriggerTimestamp` to replay a same emote. The value of this field is a [lamport timestamp](https://en.wikipedia.org/wiki/Lamport_timestamp), meaning that it's not a time value, but rather an index that is raised by 1 for each repetition of the emote.

So the first time you play an emote, you set `expressionTriggerTimestamp` to _0_. To play the emote again, you must update this value to 1. That's how the engine knows that this is a new instruction, and not an instruction it already acted upon.

The following snippet creates a system that runs a same emote every 2 seconds:

```ts
const myAvatar = engine.addEntity()
AvatarShape.create(myAvatar, {
	id: 'fan-0001',
	emotes: [],
	wearables: [],
	expressionTriggerId: 'clap',
    expressionTriggerTimestamp: 0
})

Transform.create(myAvatar, {
	position: Vector3.create(4, 0.25, 5),
})

let clapTimer = 0
let emoteDuration = 2  // 2 seconds

// system
engine.addSystem((dt: number) => {
    clapTimer += dt
      
    if (clapTimer >= emoteDuration) {
        // Trigger the clap emote
        AvatarShape.getMutable(myAvatar).expressionTriggerTimestamp += 1
        
        clapTimer = 0 // Reset timer
    }
})
```

{% hint style="info" %}
**💡 Tip**: You must know the duration of the emote, and make that the duration of the system. If you create an emote that fixes the avatar still in a same pose, it's recommendable to make the duration of the emote longer than the system. That way, you can make sure that there are no artifacts when finishing and resetting the animation.
{% endhint %}

### Add a label above the name

Use the `AvatarNametag` component to show a plate with custom text above the NPC's name, for example a role like "Shopkeeper" or "Boss". Attach it to the same entity that has the `AvatarShape`:

```ts
AvatarNametag.create(myAvatar, { label: 'Shopkeeper' })
```

If the `AvatarShape` has an empty `name`, only the plate is shown, with no empty nametag box under it. This is handy for labeling an NPC with a title alone.

{% hint style="info" %}
**💡 Tip**: For a color-coded plate with no text, set `label` to a string of spaces and pick a `backgroundColor`. Spaces are preserved, so more spaces make a wider plate.

```ts
AvatarNametag.create(myAvatar, {
	label: '      ',
	backgroundColor: Color3.Red(),
})
```
{% endhint %}

See [Avatar Nametags](avatar-nametags.md) for the full list of fields, including colors.

### Copy wearables from player

The following snippet changes the wearables and other characteristics of an NPC avatar to match those that the player currently has on. This could be used in a scene as a manequin, to show off a particular wearable or emote combined with the player's current outfit.

```ts
import { getPlayer } from '@dcl/sdk/src/players'


export function swapAvatar(avatar: Entity) {

  let userData = getPlayer()
  console.log(userData)

  if (!userData || !userData.wearables) return

  const mutableAvatar = AvatarShape.getMutable(avatar)

  mutableAvatar.wearables = userData.wearables
  mutableAvatar.bodyShape = userData.avatar?.bodyShapeUrn
  mutableAvatar.eyeColor = userData.avatar?.eyesColor
  mutableAvatar.skinColor = userData.avatar?.skinColor
  mutableAvatar.hairColor = userData.avatar?.hairColor
  
}
```

This copies the player's profile outfit. If your scene [dresses the player](scene-wearables.md), the copy doesn't include the scene's outfit.

### Display only wearables

Use the `showOnlyWearables` field to display only the listed wearables of an avatar. The rest of the avatar's body will be invisible.

```ts
const myAvatar = engine.addEntity()
AvatarShape.create(myAvatar, {
	id: 'mannequin-0001',
	emotes: [],
	wearables: [
    'urn:decentraland:matic:collections-v2:0x90e5cb2d673699be8f28d339c818a0b60144c494:0'
  ],
	showOnlyWearables: true,
})

Transform.create(myAvatar, {
	position: Vector3.create(4, 0.25, 5),
})
```

This is useful for displaying wearables, for example in a store.

{% hint style="info" %}
**💡 Tip**: If a wearable is rather small, try setting the `scale` of the `Transform` to a larger value.
{% endhint %}

### Attach an entity to an NPC

You can use the `AvatarAttach` feature to fix an entity to one of the bones of an NPC avatar, for example so that the NPC is holding an object on their hand. The entity will move together with the avatar when it animates.

To use this feature, use the `id` property on the `AvatarShape` to assign an arbitrary id to this avatar, and then reference that id on the `AvatarAttach`. The id can be any string you want.

```ts
// Create NPC, with an ID
const myAvatar = engine.addEntity()
Transform.create(myAvatar, {
  position: Vector3.create(8, 0.25, 8),
})
AvatarShape.create(myAvatar, {
  id: "my-avatar-id", 
  wearables: [],
  emotes: []
})

// Create object to attach to NPC
const attachedEntity = engine.addEntity()
Transform.create(attachedEntity, {
    position: Vector3.create(4, 2, 4),
    scale: Vector3.create(0.15,0.15,0.15)
})
MeshRenderer.setBox(attachedEntity)
Material.setBasicMaterial(attachedEntity, { diffuseColor: Color4.Blue() })
AvatarAttach.create(attachedEntity, {
    avatarId: "my-avatar-id",
    anchorPointId: AvatarAnchorPointType.AAPT_LEFT_HAND
})
```

Learn more about the `AvatarAttach` component [here](../../3d-essentials/entity-positioning.md#attach-an-entity-to-an-avatar).

### Change the player's own avatar

An `AvatarShape` written on a player's entity, like `engine.PlayerEntity`, doesn't create an NPC. It changes the look of that player's real avatar while they're in your scene, which keeps walking, jumping and playing emotes as usual. Use it to dress players in a costume or a uniform. See [Scene Wearables](scene-wearables.md).

## Related pages

* [Smart items](../../../scene-editor/interactivity/smart-items.md#npc): the NPC smart item and its conversation file.
* [Avatar Animations](avatar-animations.md): the default animations, and how to make your own.
* [Avatar Nametags](avatar-nametags.md): show a role or title above a name.
