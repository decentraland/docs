---
description: Add NPCs that players can talk to, dress them with wearables, and change how the player's own avatar looks and moves in your scene, without code.
---

# NPCs and Player Avatars

The Scene Editor lets you place avatars that aren't players, called NPCs (non-player characters), and dress them with wearables from your scene, the base avatars or the Marketplace catalog. The same tools change each visitor's own avatar while they're in your scene: their outfit, how fast they move, and what they're allowed to do.

## Add an NPC players can talk to

The quickest way to add a character is the **NPC** smart item:

1. In the **Asset Packs** tab, find **NPC** in the **Social** category, or search for `npc`.
2. Drag it into your scene.
3. Run the scene and click the NPC. A conversation opens at the bottom of the screen.

The NPC comes dressed in a base outfit and with a sample conversation. Change what it says in its `dialogs.json` file, see [NPC](../interactivity/smart-items.md#npc). Change how it looks in its **Avatar Shape** component, see [Dress an avatar](#dress-an-avatar).

To show an avatar without the conversation, for example a crowd or a shopkeeper that only waves, add the component on its own instead: select an entity, click the **+** at the top of the properties panel, and choose **Avatar Shape (NPC)**. The new NPC starts in the base outfit for its body.

## Dress an avatar

The **Avatar Shape** panel shows a live preview of the avatar at the top, and the fields under it:

* **Name Tag**: the name shown over the avatar. Explorers add `#` and the last four characters of the avatar's ID after it, shown in grey beside the field. Leave it empty for no name tag.
* **Body Shape**: **A** or **B**. Changing it swaps the base outfit for the one of the new body.
* **Skin Colour**. See [Pick a colour](components.md#pick-a-colour). Hair and eye colours are set on their wearable rows, see [Choose wearables](#choose-wearables).
* **Wearables**: one row per slot, grouped under **Head**, **Body** and **Accessories**.
* **Show only wearables**: hides the skin, hair and face, so only the wearables show. Use it for costumes, mascots and robots.
* **Animation**: its **Plays** row sets what the avatar plays when the scene starts. See [Play an animation](#play-an-animation).

### Choose wearables

Click a slot's row to open its picker beside the panel. The picker lists:

* **In this scene**: the wearables in your scene's files that fit the slot. See [Use wearables from your scene's files](#use-wearables-from-your-scenes-files).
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

### Play an animation

The **Plays** row, under **Animation**, picks what the avatar plays when the scene starts. Its picker lists:

* **In this scene**: animation files in your scene, named `<name>_emote.glb`.
* **Built-in**: animations that ship with Decentraland, such as `wave` or `clap`.
* **Catalog**: published emotes from the Marketplace, once you type a search term.

Click **Play again** next to the row to replay the animation. To play animations from code instead, see [NPC Avatars](../../sdk7/interactivity/avatars/npc-avatars.md#animations).

## Use wearables from your scene's files

A `.glb` file in your scene works as a wearable, with nothing to publish to the Marketplace. Its file name sets the slot it takes: `<name>_<category>.glb`, for example `jersey_upper_body.glb` or `crown_tiara.glb`. Eyes, eyebrows and mouth can't come from a scene file. See [Wearables from your scene files](../../sdk7/interactivity/avatars/scene-wearables.md#wearables-from-your-scene-files) for how to name, model and place them.

The editor also finds models rigged to the avatar skeleton whatever their name, and suggests a slot for them. When you pick one of those, the editor puts a copy named `<name>_<slot>.glb` on the avatar, next to the original. The original file, and any code that loads it, stay as they were.

To see all the wearables in your project, open the **Local Assets** tab and pick the **Wearables** filter. Select one to see it on a default avatar in the preview pane.

{% hint style="warning" %}
**📔 Note**: The avatar preview in the panel doesn't show wearables from your scene's files. Check them in a [preview of your scene](../../sdk7/getting-started/preview-scene.md).
{% endhint %}

## Change the player's avatar

Select the **Player** entity in the entity tree and click the **+** at the top of the properties panel. It offers three components, which apply to every visitor while they are inside your scene:

* **Avatar Shape**: changes how each visitor's avatar looks. Only they see the change.
* **Locomotion Settings**: changes how fast the player moves and how high they jump.
* **Input Modifier**: freezes the player, or stops them from walking, running, jumping and more.

### Dress every visitor

The **Avatar Shape** panel on the Player works as on an NPC, except that anything you leave unset keeps each visitor's own look. It has no preview, **Name Tag** or **Animation**, because those don't apply to players.

* **Body Shape** has a **Profile** option, which keeps each visitor's own body.
* An unset colour reads **Profile**. In the colour panel, **Use each visitor's own colour** clears it.
* Leave the wearables list empty to keep each visitor's own wearables. A list replaces all of them, so add a row for every slot you want filled. The panel warns you above 32 items, the most an avatar uses.

See [How the fields apply on a player](../../sdk7/interactivity/avatars/scene-wearables.md#how-the-fields-apply-on-a-player) for exactly what each field does.

### Change how players move

**Locomotion Settings** has fields for walking, jogging and running speed, jump heights, gliding, and the wait after a hard landing. An empty field shows Decentraland's default in grey and keeps it. A negative value counts as 0. See [Locomotion Settings and Restrictions](../../sdk7/interactivity/avatars/locomotion.md) for what each setting does.

**Input Modifier** has a **Freeze the player** checkbox: no key moves the avatar, but the player can still turn the camera. To block only some movements, tick them under **Block**: **Walk**, **Jog**, **Run**, **Jump**, **Double jump**, **Glide** and **Emotes**.

{% hint style="warning" %}
**📔 Note**: If your scene also has a **Locomotion Settings** or **Restrict Actions** smart item, the panel warns you. The smart item sets the same component when the scene starts, and its values replace the ones in the panel.
{% endhint %}

## Related pages

* [Smart items](../interactivity/smart-items.md#npc): the NPC smart item and its conversation file.
* [NPC Avatars](../../sdk7/interactivity/avatars/npc-avatars.md): create and control NPCs from code.
* [Scene Wearables](../../sdk7/interactivity/avatars/scene-wearables.md): dress the player from code, and how scene wearables work.
* [Locomotion Settings and Restrictions](../../sdk7/interactivity/avatars/locomotion.md): change and restrict player movement from code.
* [Entities and Components](components.md): the other components you can add in the editor.
