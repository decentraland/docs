---
description: Using smart items in your scene to add interactivity.
---

# Smart Items - Basic

Some of the items in the catalog of the Scene Editor are **Smart Items**. Players can interact with these, they have configurable properties, and they can trigger actions on other smart items. For example: doors that can be opened and closed, platforms that move up and down, or buttons and levers that can activate other items.

{% embed url="https://www.youtube.com/watch?v=z7HF4GR01hE" %}

You can recognize these items in the asset pack explorer because they have a lightning icon and a different colored background.

![Five smart items in an asset pack, each with a purple background and a lightning icon.](../../images/editor/smart-items.webp)

You'll find most of them in the **Smart Items** pack, grouped by category:

![The Smart Items pack open in the Asset Packs tab, showing the Utils and Buttons categories.](../../images/editor/smart-items-pack.webp)

You can recognize which items in your scene are smart because they have the lightning icon next to them in the entity tree.

![The entity tree, where the smart items Pirate Lever and Treasure Chest have a lightning icon and the regular items have a hexagon icon.](../../images/editor/smart-item-icon.webp)

## Using items

To use a smart item, drag it into the scene like any other item. All items include a default behavior, run a scene preview try it out.

Here are some common items and their default behaviors:

- **Doors**: Doors are opened or closed when clicked. You can change this behavior so they're opened by buttons, trigger areas, etc.
- **Buttons**: When clicked, they play sound and an animation as feedback. Add more actions to their trigger events to activate other smart items.
- **Levers**: When clicked, they switch between two states. Make each position of the lever perform different actions on other smart items.
- **Chests**: They behave like doors, by default are opened or closed when clicking. You can place smaller items inside them.
- **Platforms**: They move between two positions. Use their tween actions to control where they move to, their speed, etc.
- **Trigger area**: An invisible item that can trigger other smart items when the player walks into its area. See [About trigger areas](smart-items.md#trigger-areas).
- **Avatar Modifier Area**: An invisible area that changes how avatars behave or appear inside it, for example hiding avatars or disabling passport popups. See [Modifier Areas](../../sdk7/interactivity/avatars/modifier-areas.md).
- **Camera Modifier Area**: An invisible area that forces the player's camera into first or third person while inside. See [Modifier Areas](../../sdk7/interactivity/avatars/modifier-areas.md).
- **Video Screen**: A screen for showing videos or live streams. See [Playing Videos](smart-items.md#playing-videos).
- **Audio Stream**: Play audio from a live stream. See [Playing Audio Streams](smart-items.md#playing-audio-streams)
- **NFT**: Display an NFT image as a portrait. See [Displaying NFTs](smart-items.md#displaying-nfts)
- **Floor Pressure Button**: A round plate that sinks while a player stands on it and pops back up when they step off. Use its **On Press** and **On Release** hooks to run actions, for example to hold a door open while someone stands on it.
- **Padlock**: A combination lock that players solve by turning its dials. It scrambles again 3 seconds after it's solved, so the next player can solve it too. Set **Scramble Delay** to change the wait, or turn off **Scramble Again** to leave it solved.
- **Water Plane** and **Water Cylinder**: Water surfaces that splash when a player walks or jumps into them. See [Water](#water).
- **Skybox**: Sets the sky, sunlight and fog of the whole scene. See [Skybox](#skybox).
- **NPC**: A character players can click to talk to. See [NPC](#npc).

The **Floor Pressure Button** and the **Padlock** look like this in the catalog:

![The Floor Pressure Button and Padlock smart items in the asset catalog.](../../images/editor/pressure-button-and-padlock.webp)

All smart items can be configured to behave in custom ways. For example how far a platform moves, or what a button activates.

### Smart items that need a newer SDK

Some smart items need a recent version of the SDK in your scene. If your scene's SDK is older, dropping one in shows a **Dependency Update Required** dialog that names the version the item needs. Click **Update SDK** to update it. Updating also brings the scene's other outdated dependencies to their latest versions. When the update is done, add the item to the scene again.

### Update the smart items in your scene

Smart items get fixes and improvements over time. When you open a scene that has older copies, the Creator Hub shows a notice such as **3 smart items in this scene are outdated.** To update them:

1. Click **Update** in the notice. The **Update smart items** window lists the items and how many copies of each you have, and warns you about anything you could lose.
2. Read the warnings, especially the list of files that will be replaced.
3. Click **Update**. To leave it for another moment, click **Update later**.

An update keeps where you placed each copy, its size, the settings you changed, and the actions you set up on other items. Settings you never touched take the new default values. If an update removes a setting or an action you use, the window tells you which one.

{% hint style="danger" %}
**❗Warning**: If you edited the files of a smart item yourself, such as its script, its 3D model or its sounds, the update replaces them and your edits are lost. The window lists those files. Click **Update later** and copy them to another folder first.
{% endhint %}

Many items that used to be shared between players no longer are after the update, and the window doesn't tell you. If your scene relies on everyone seeing the same thing, check those items and [share them again](#share-an-item-with-all-players). See [Multiplayer](#multiplayer) for which items are shared. After you update an **Admin Tools** item, check its settings, because you may need to configure some of them again.

[Run the scene](../get-started/about-editor.md#run-the-scene-in-the-editor) after an update to check that everything works. If something is wrong, press **Ctrl+Z** (**Cmd+Z** on Mac): one undo takes the whole update back, files included.

## Configure an item

Select an item in the Scene Editor to view all of its properties on the right.

Most smart items keep their behavior in a [Script component](../code/script-component.md). Their settings appear in the **Script** panel, one field per parameter, each with a tooltip explaining what it does. You don't need to write any code to use them.

![The Script panel of a door, with fields such as Open Animation, Open Sound and Hover Text, and the tooltip of the Open Sound field open.](../../images/editor/smart-item-script.webp)

Some typical fields you can find in many items are:

- **Hover text**: What text is displayed on the UI as a hint when the player passes their cursor over the item. For example a door might say "Open"
- **Interaction**: With what button is the item activated? On a typical keyboard:
  - **Primary** is **E**
  - **Secondary** is **F**
  - **Pointer** is **Mouse Left Button**
  - **Action3** is key **1**
  - **Action4** is key **2**
  - **Action5** is key **3**
  - **Action6** is key **4**
- **Hooks that react to the item**: parameters where you pick an action to run at a particular moment. Which ones an item has depends on what it does. A button has **On Click**, a lever has **On Activate** and **On Deactivate**, a moving platform has **On Reach Start** and **On Reach End**, a bell has **On Ring**. Leave a hook empty and nothing happens at that moment.

Each item has its own specific settings, that may vary from one item to another.

A few items have a settings panel of their own instead. Lights, for example, set their color and intensity under **Light Settings**.

To go further, click **+ Add Component** at the top of the properties panel and add **Actions**, **Triggers** and **States** to any item. With them you can add custom actions, like teleporting the player, playing avatar animations, or attaching an item to the player's hands. You can also add conditional logic, to only activate something in certain scenarios. See [Smart Items - Advanced](smart-items-advanced.md).

## Call an action on another item

Smart items can trigger actions on other smart items, so that they happen every time the item is activated. Just select the item you want to call, from a list of all items in the scene, then select an action. Different items expose different actions.

![The Script panel of a button, with Wooden Door picked under On Click and the list of its actions open: Open, Close, and Open or Close.](../../images/editor/script-action-dropdown.webp)

For example here's a button that opens or closes a door. Each time the button is pressed, the door will either open or close.

![A red button and a door on the canvas, and the button's Script panel, where On Click is set to Wooden Door and Open or Close.](../../images/editor/button-to-door.webp)

Here's a lever that opens a door when activated, and closes that door when deactivated.

![A lever and a door on the canvas, and the lever's Script panel, where On Activate opens the door and On Deactivate closes it.](../../images/editor/lever-to-door.webp)

You can add as many different actions from different items to be triggered together. Just click **+ Assign Action**.

Remove actions by clicking the three dots next to an action and selecting _Remove action_.

The actions an item exposes keep their familiar names, such as **Open**, **Close**, **Sit Here**, **Turn On**, or **Teleport**, so wiring between items works the same way it always has.

You can also chain actions. For example, if a lever's **On Activate** opens a door, and that door's own hook triggers something else, the lever sets off the whole chain indirectly.

To make an action depend on a condition, use the [Triggers component](smart-items-advanced.md#triggers), which supports [conditional logic](states-and-conditions.md).

## Special smart items

Some smart items have unique characteristics that make them very handy for common scenarios:

### Trigger areas

Use the Trigger Area smart item to trigger an action when the player walks into an area.

![The Trigger Area smart item, an orange cube with a lightning icon.](../../images/editor/trigger.webp)

Drag it in, resize the box or sphere to cover the area you want, then use the **When a player enters…** and **When a player leaves…** buttons in its **Reactions** section to describe what should happen. The [AI Assistant](../../sdk7/getting-started/vibe-coding.md#ai-assistant) writes the script for you. See [Trigger area](../../sdk7/3d-essentials/trigger-areas.md) for the full walkthrough.

![The Script panel of a Trigger Area, with the Activated By and Shape fields, and the When a player enters and When a player leaves buttons under Reactions.](../../images/editor/on_player_enters.webp)

See [Trigger area](../../sdk7/3d-essentials/trigger-areas.md) for more info.

### Invisible walls

A collection of invisible shapes that block players from walking through an area: **Invisible Wall**, **Invisible Sphere**, **Invisible Dome**, **Invisible Cylinder** and **Invisible Ramp**.

![The Invisible Wall, Invisible Sphere, Invisible Dome, Invisible Cylinder and Invisible Ramp smart items in the asset catalog.](../../images/editor/invisible-wall-items.webp)

These invisible walls can be useful when importing a 3D model that doesn't have a collider mesh, or when you want to create a wall that is not visible to the player.

While you edit, each shape shows as a placeholder so you can see, select and place it. Players never see it. In the editor, the placeholder shows while the scene is stopped. When you [run the scene](../get-started/about-editor.md#run-the-scene-in-the-editor), and while it's paused, the shape is invisible but still blocks the player, as it does in your published scene. See [Stopped, running and paused](../get-started/about-editor.md#stopped-running-and-paused).

See [Colliders](../../sdk7/3d-essentials/colliders.md) for more info.

### Click area

An invisible cube that can be clicked by players to trigger actions on any other smart items. This item can be enabled or disabled by any other smart item, when disabled it won't be clickable. You can also set the text that players see when pointing their cursor at it.

![The Click Area smart item, a turquoise cube with a lightning icon.](../../images/editor/click-area.webp)

### Seats

Chairs, benches, and other seats let a player sit down by clicking them.

![Four seats in the asset catalog: Classic Bench, Simple Chair, Large Couch and Tall Stool.](../../images/editor/seat-items.webp)

- A seat only frees up when the player who took it **walks away** from it, more than 1.5 meters.
- On an item with several spots, such as a bench, clicking it seats you on the **nearest free spot**.
- When every spot is taken, the hover text reads **Seat is taken** and clicking does nothing.

### Water

Two items under the **Materials** category give you water the player can splash in:

![The Water Plane and Water Cylinder smart items in the asset catalog.](../../images/editor/water-items.webp)

- **Water Plane**: a flat 16 x 16 m surface. Scale it to cover a pond, a canal, or a sea.
- **Water Cylinder**: a round pool, 8 m wide and 2 m deep.

Both splash when a player walks or jumps into them. You can set:

- **Activated By**: `my player` so only you see your own splashes, or `all players` so every avatar splashes.
- **Depth**: how far below the surface the splash area reaches, in meters. It never reaches past the bottom of a pool.
- **Splash Size**: the size of the splash effect, in meters.
- **Sound**: the name of an audio file inside the item's folder, played on each splash. Leave it empty for silent water.

They also expose **enter** and **exit** events, and a **Splash** action that makes a splash in the middle of the water on demand.

{% hint style="warning" %}
**📔 Note**: Each water layer needs its normal map. A layer without one is no longer animated, and if none are left the splash area shrinks to 1 x 1 m.
{% endhint %}

### Teleports

The **Teleport** item sends the player somewhere else when they interact with it.

![The Teleport smart item in the asset catalog.](../../images/editor/teleport-item.webp)

Set the **x** and **y** parameters to send them to a parcel in Genesis City. To send them to a [World](../../sdk7/projects/kinds-of-project.md#decentraland-worlds) instead, fill in the **world** parameter with the world's name, such as `myname.dcl.eth`, and leave the coordinates empty.

<img src="../../images/editor/teleport-panel.webp" alt="The Script panel of a Teleport item, with World, X, Y and Hover Text fields." width="400">

{% hint style="warning" %}
**📔 Note**: There used to be a separate **World Teleport** item. It has been removed. Use the **Teleport** item with its **world** parameter instead.
{% endhint %}

### Locomotion settings

The **Locomotion Settings** item changes how fast players move and how high they jump while they are inside your scene. Use it to make a scene feel floaty, to slow players down in a museum, or to speed them up across a large map.

![The Locomotion Settings smart item in the asset catalog.](../../images/editor/locomotion-settings-item.webp)

Drag it anywhere into your scene. It applies its values when the scene starts, and its placeholder cube is only visible in the editor, never to players.

Each field is a slider, preset to Decentraland's default value:

| Field                 | Default | Range   |
| --------------------- | ------- | ------- |
| `walkSpeed`           | 1.5 m/s | 0 to 10 |
| `jogSpeed`            | 8 m/s   | 0 to 30 |
| `runSpeed`            | 10 m/s  | 0 to 50 |
| `jumpHeight`          | 1 m     | 0 to 10 |
| `runJumpHeight`       | 1.5 m   | 0 to 10 |
| `doubleJumpHeight`    | 2 m     | 0 to 15 |
| `glidingSpeed`        | 6 m/s   | 0 to 30 |
| `glidingFallingSpeed` | 1 m/s   | 0 to 10 |
| `hardLandingCooldown` | 0.75 s  | 0 to 5  |

Jogging is the speed players move at by default. Walking and running are what they get by holding the control or shift keys.

The item also exposes two actions that other smart items can call:

- `apply`: writes the current field values to the player again, for example after a trigger area or a button.
- `restoreDefaults`: clears your values, so the player goes back to Decentraland's defaults.

See [Locomotion Settings and Restrictions](../../sdk7/interactivity/avatars/locomotion.md) for what each setting does in detail, and for how to change these values from code.

### Skybox

The **Skybox** item sets the sky, the clouds and stars, the sunlight and the fog of your whole scene, while the player is inside it. Use it for a sunset, a starry night, a foggy swamp or a pitch-black cave, without writing code.

![The Skybox smart item in the asset catalog.](../../images/editor/skybox-item.webp)

Drag it anywhere into your scene. By default it applies its settings as soon as the scene starts, and its defaults match the regular sky at midday. The item itself is invisible to players and has no collider.

**Custom Fog** and **Custom Sky Colors** are on by default, and the colors they set don't change with the time of day. So a Skybox left at its defaults keeps the midday sky, clouds, fog and ambient light all day, even at night. To keep the regular day and night cycle, turn off **Custom Sky Colors** and **Custom Fog**, and leave **Ambient Brightness** at 1. Below 1, the item darkens the midday colors, which also stay the same all day. If you keep the custom colors, you can also set a fixed time of day in the [scene settings](../configure/scene-settings.md#skybox-control), so the sun and the sky always match.

Its fields include:

<img src="../../images/editor/skybox-panel.webp" alt="The Script panel of a Skybox item, with Start Enabled, Skybox Texture, brightness sliders, Show Sun and Custom Fog." width="400">

- **Start Enabled**: apply the settings as soon as the scene loads. Turn it off to apply them later from code.
- **Skybox Texture**: an image that replaces the sky. Use a PNG or JPG panorama in equirectangular (latitude-longitude) format, twice as wide as it is tall, for example 2048 x 1024. The image only stays larger than 1024 x 512 in a World, and only if its file name ends in `_skybox`: see [Sky image size](../../sdk7/interactivity/skybox-control.md#sky-image-size). Cube maps and six-image skyboxes are not supported. Choose **None** to keep the regular sky.
- **Sun Intensity**, **Ambient Brightness** and **Star Brightness**: set all three to 0 for a pitch-black scene.
- **Custom Fog**, **Fix Sun Position**, **Custom Sun Color** and **Custom Sky Colors**: checkboxes that unlock the fields below them, such as **Fog Density**, **Sun Height** or the sky colours.

To change the sky while the scene runs, call the methods of the item's script from your scene's code, such as `enable()`, `disable()` and `toggle()`. See [Calling Script methods from Outside](../code/script-component.md#calling-script-methods-from-outside).

You can place more than one Skybox item, for example one for day and one for night, and switch between them from code. The one enabled last is the one in place. Disabling it brings back the previous enabled one.

{% hint style="warning" %}
**📔 Note**: The Skybox item needs version 7.32.0 or newer of the SDK. If your scene uses an older one, the Creator Hub offers to update it. See [Smart items that need a newer SDK](#smart-items-that-need-a-newer-sdk).
{% endhint %}

The sky, sun and fog changes show when you [preview your scene](../../sdk7/getting-started/preview-scene.md). The editor canvas also shows them when you [run the scene](../get-started/about-editor.md#run-the-scene-in-the-editor) and while it's paused. When you stop the scene, the canvas goes back to the default sky, sun and fog. See [Stopped, running and paused](../get-started/about-editor.md#stopped-running-and-paused). Players on the mobile app see the regular sky, sun and fog. To set the same things from code, see [Custom sky, sun and fog](../../sdk7/interactivity/skybox-control.md#custom-sky-sun-and-fog).

### Playing videos

Use the **Video Screen** smart item to play videos in your scene.

![The Video Screen smart item in the asset catalog.](../../images/editor/admin/video-player-item.webp)

Play videos from either:

- **Local files**
- **Stream from a URL**
- **Stream live from [Decentraland Cast](../live-ops/live-streaming.md#dcl-cast-easy)**
- **Stream live from [RTMP Software](../live-ops/live-streaming.md#stream-advanced) (OBS, XSplit, StreamYard, etc.)**

{% hint style="warning" %}
**📔 Note**: Playing videos is demanding on performance, so keep the number of videos playing at the same time low. The engine limits how many videos can play simultaneously based on each player's quality settings (1 on low, 5 on medium, 10 on high), and pauses any videos beyond that limit. See [Play Videos](../../sdk7/media/video-playing.md#play-videos).
{% endhint %}

See [Play Videos](../../sdk7/media/video-playing.md) for more info.

### Playing audio streams

Play an audio stream from a URL, using the **Audio Stream** smart item.

![The Audio Stream smart item in the asset catalog.](../../images/editor/audio-stream-item.webp)

{% hint style="info" %}
**📔 Note**: Not all streaming services allow you to play their audio outside their site. The following are some examples that work in Decentraland:

```ts
GRAFFITI = 'https://n07.radiojar.com/2qm1fc5kb.m4a?1617129761=&rj-tok=AAABeIR7VqwAilDFeUM39SDjmw&rj-ttl=5'
SIGNS = 'https://edge.singsingmusic.net/MC2.mp3'
DELTA = 'https://cdn.instream.audio/:9069/stream?_=171cd6c2b6e'
JAZZ = 'https://live.vegascity.fm/radio/8010/the_flamingos.mp3'
```

{% endhint %}

You can adjust the volume of your stream. Note that the audio from the stream is not positional, it is heard at an even volume through all your scene.

<img src="../../images/editor/audio-stream-component.webp" alt="The Audio Stream component, with a stream URL, a Start Playing checkbox and a Volume slider." width="400">

### Displaying NFTs

To display an NFT on a picture frame, use the **NFT** smart item. You must provide the following fields:

![The NFT smart item in the asset catalog.](../../images/editor/nft-item.webp)

- Network

{% hint style="info" %}
**📔 Note**: Currently **ethereum** is the only supported network.
{% endhint %}

- NFT Collection Contract: The smart contract for the NFT collection.
- Token ID: The token ID of this particular NFT collectible.

<img src="../../images/editor/nft-shape.webp" alt="The NFT Portrait settings, with the network, collection contract, token ID, background color and frame type." width="400"/>

You can obtain this information from [OpenSea](https://opensea.io), by checking the **Details** tab under the NFT image.

<img src="../../images/editor/opensea.webp" alt="OpenSea details" width="400"/>

{% hint style="info" %}
**📔 Note**: You can also obtain this information from the opensea URL. For example, if the NFT's URL is the following:

> `https://opensea.io/assets/ethereum/0x32b7495895264ac9d0b12d32afd435453458b1c6/1956`

You can complete the fields with the following:

- Network: ethereum
- Contract: 0x32b7495895264ac9d0b12d32afd435453458b1c6
- Token: 1956
{% endhint %}

You can also configure a background color, this is particularly useful for NFTs with a transparent background.

You can also chose a **Frame style**, to frame the NFT in a variety of different styles, classic and modern.

See [NFTs](../../sdk7/media/display-a-certified-nft.md) for more details.

### Health bars

![The Health Bar smart item, a green bar with a lightning icon.](../../images/editor/health-bar.webp)

The **Health Bar** smart item tracks the player's health and shows it as a bar floating over the avatar. Drag it anywhere into your scene: when the scene runs, it attaches itself to the player, so you don't need to nest it under anything. The health value is shared with the other players in the scene, so everyone sees the same bar.

Set its **Max Health**, **Start Health**, colors, and whether to show the bar at all in the item's properties.

![The Script panel of a Health Bar, with the Max Health, Start Health, Primary Color, Secondary Color and Show Bar fields, and the Reactions section below.](../../images/editor/health-bar-panel.webp)

Other smart items change the player's health:

- **Spikes** and the **Robot Enemy** damage the player. The **Exploding Barrel** damages everything around it when it explodes.

  ![The Robot Enemy, Spikes and Exploding Barrel smart items in the asset catalog.](../../images/editor/reduce-health.webp)

- **First Aid** and the **Healing Pad** restore it.

  ![The First Aid and Healing Pad smart items](../../images/editor/restore-health.webp)

To decide what happens when the health runs out, use the Health Bar's **Reactions** section. It has a button for each of its events: **When damaged…**, **When healed…** and **When death…**. For example, respawn the player at a **Respawn Pad**, reset a score counter, or show a message. Reactions work like those of the Trigger Area, see [Trigger Area](../../sdk7/3d-essentials/trigger-areas.md). The Health Bar also has **Damage**, **Heal**, **Reset** and **Remove** actions that other items can call. **Remove** takes the Health Bar out of the scene.

![The Respawn Pad smart item in the asset catalog.](../../images/editor/respawn-pad-item.webp)

Some items have health of their own instead of a Health Bar: the **Exploding Barrel**, the **Wooden Fence** and the **Robot Enemy**. Set their **Health** in their properties. When it runs out, the barrel explodes, the fence falls, and the robot is destroyed.

![The Exploding Barrel, Wooden Fence and Robot Enemy smart items in the asset catalog.](../../images/editor/destructible-items.webp)

![A Wooden Wall item in the entity tree with a Wall Health item nested under it.](../../images/editor/wall-with-health.webp)

Weapons like the **Sword** can be picked up by the player. Once picked up, the player presses the primary button to swing it, damaging the enemies and destructible items in front of them.

![The Sword smart item in the asset catalog.](../../images/editor/sword-item.webp)

{% hint style="info" %}
**📔 Note**: These health and combat items are scripts that ship with the item: open the item's `.ts` file from its Script component to read it or change it. See [Using the Script Component](../code/script-component.md). Copies placed in a scene before they became scripts keep working as they are.
{% endhint %}

### NPC

The **NPC** item, in the **Social** category, is a character players can click to talk to. Drag it into your scene, run the scene, and click it: a conversation opens at the bottom of the screen, with a **Next** button or answers to pick.

![The NPC smart item in the asset catalog.](../../images/editor/npc-item.webp)

![The Script panel of an NPC, with the Dialogs File, First Line, Speaker Name, Hover Text, Talk Distance and Turn To Player fields.](../../images/editor/npc-panel.webp)

Change how the NPC looks in its **Avatar Shape** component:

![The Avatar Shape component of an NPC, with a preview of the avatar, its name tag, body shape and skin colour.](../../images/editor/npc-avatar-shape.webp)

The conversation is written in `dialogs.json`, a file that comes with the item, so you can change it without touching code. Each line has a name, the text the NPC says, and what comes after it:

```json
{
  "start": {
    "text": "Hi there! Welcome to my little corner of Decentraland.",
    "animation": "wave",
    "next": "menu"
  },
  "menu": {
    "text": "What would you like to know?",
    "options": [
      { "label": "What can I do here?", "goTo": "tips" },
      { "label": "Nothing, bye!", "goTo": "bye" }
    ]
  },
  "tips": {
    "text": "Look around, click things, and come back if you get lost.",
    "next": "menu"
  },
  "bye": {
    "text": "See you around!",
    "end": true
  }
}
```

* `text`: what the NPC says.
* `next`: the name of the line shown when the player clicks **Next**.
* `options`: answers the player can pick instead. Each has a `label`, and a `goTo` with the name of the line it leads to. An answer without `goTo` ends the conversation.
* `animation`: an animation the NPC plays with this line, either a built-in one like `wave` or `clap`, or an `_emote.glb` file.
* `end`: set it to `true` to end the conversation after this line. A line with no `next` and no `options` ends it too, with a **Close** button.

Its fields are:

* **Dialogs File**: the conversation file. A file name is looked up in the item's folder. To keep the file somewhere else, write its path from the scene's root, starting with `assets/`.
* **First Line**: the name of the line the conversation starts with, `start` by default.
* **Speaker Name**: the name shown above the text. Leave it empty to use the name tag from the NPC's **Avatar Shape**.
* **Hover Text**: the text shown when the player points at the NPC, **Talk** by default.
* **Talk Distance**: how close, in meters, the player must be to start talking, from 1 to 20 (6 by default). Walking more than 2 meters further away closes the conversation.
* **Turn To Player**: turns the NPC to face the player when they start talking. On by default.

Its **Reactions** section has **When clicked…** and **When approaching…**, to make other items react when a player clicks the NPC or comes within its talk distance. Other items can use its **Talk** action to start the conversation, and **End conversation** to close it.

To change how the NPC looks, edit its **Avatar Shape** component. See [NPCs and Player Avatars](../../sdk7/interactivity/avatars/npc-avatars.md).

## Multiplayer

Some smart items are shared between all the players in the scene, and others change only for the player who uses them. Most shared items have a **Multiplayer** component. A few, like the **Health Bar** and the **Admin Tools**, share their data from their own script instead.

| | Items | What other players see |
| --- | --- | --- |
| **Shared** | Doors, chests, levers, the **Toggle Button**, the **Floor Pressure Button**, platforms, seats, video screens, the **Health Bar** and the **Admin Tools** | The same as you |
| **Not shared** | Push buttons, signs, texts, NFTs, click areas, invisible walls, effects like **Confetti** and **Fireworks**, **Game Over** and **You Win** | Nothing changes for them |

If player A opens a door, player B also sees that door open. If player C then walks into the scene while the other players are still there, she will see the door as already open too.

A push button isn't shared, but what it activates can be. If a player clicks a button that opens a door, everyone sees the door open. Only the player who clicked sees the button go down and hears its click.

### Share an item with all players

If you want everyone to see an item that isn't shared, for example fireworks that go off for the whole crowd:

1. Select the item.
2. Click **+ Add Component** in the properties panel and add a **Multiplayer** component.
3. Tick the components to share. See [Smart Items - Advanced](smart-items-advanced.md#multiplayer).

### Design for shared items

If there are no players near the scene, then the scene is restored to its default state. So if all players leave, but then player A comes back, she will find the door closed (if that was the default state of the door).

Make sure you design your scene so that the actions of one player don't sabotage the scene for others that come later. For example, if the scene is a puzzle game, you can use a _delay_ action on a _tools_ smart item to make all the items in the scene reset to their initial state a few seconds after the puzzle is solved.

To make a shared item change only for the player who uses it, remove its **Multiplayer** component. You can't do this with items that share from their script, like the **Health Bar** and the **Admin Tools**.

## Troubleshooting

- _An item in my scene should be clickable, but can't be clicked_.

Make sure that it's not being obstructed by something else. You can't click through other items. Some items have a _collider mesh_ that has a simplified geometry that may be obstructing your item, even though its visible shape doesn't seem to be doing it. Try moving the item to see what happens.

## See also

- [Smart items - Advanced](smart-items-advanced.md)
- [States and conditions](states-and-conditions.md)
- [Making any item smart](make-any-item-smart.md)
- [Combine with code](../code/overview.md)
