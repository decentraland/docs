---
description: Using smart items in your scene to add interactivity.
---

# Smart Items - Advanced

Most smart items show their settings in a [Script panel](smart-items.md#configure-an-item). To customize them further, or to give behavior to any other item, click **+ Add Component** at the top of the properties panel and add the **Actions**, **Triggers** and **States** components.

Some items, like lights, the Video Screen or the NFT, have a settings panel with the most common options, and an **Advanced** divider with all of their components below it.

{% embed url="https://www.youtube.com/watch?v=m_xWCSDDxpQ" %}

For example, this Point Light has its basic fields under **Light Settings**. Scroll down past the **Advanced** divider to find all the available settings.

![The properties of a Point Light: Transform and Light Settings at the top, an Advanced divider, and the Placeholder, Script, Actions and Light Source components below it.](../../images/editor/advanced-settings-smart-item.webp)

{% hint style="info" %}
**📔 Note**: On the items that have this divider, most of the basic settings are also available in the components lower down. The changes done in the basic settings are reflected in the components lower down and vice versa, except for some cases where the basic settings are an abstraction of multiple settings lower down. In those cases, changing the advanced settings to values that are not supported by the basic module will result in the basic field being marked as undefined.
{% endhint %}

## Advanced configuration

Properties are grouped into [**components**](../../sdk7/architecture/entities-components.md). Different smart items may have different components, depending on their functionality.

The behavior of most items is controlled by:

- [**Actions**](smart-items-advanced.md#actions): The Actions component defines things that the item can do. For example play a sound, play an animation, move up, or become invisible.
- [**Triggers**](smart-items-advanced.md#triggers): The Triggers component assigns what events make those actions happen. For example when the player clicks on the item, when the player walks into an area, or when the scene first loads.

For example, you could give a door an **Actions** component with "Open" and "Close" actions, and a **Triggers** component with an **On Click** trigger that activates the "Open" action when the player clicks the door.

The triggers of a smart item can activate actions on any smart item in the scene, not just on that same smart item. For example, a button smart item can have a **Triggers** component that activates the "move up" action defined on the **Actions** component of a floating platform.

Triggers can also happen conditionally. For example, a door can have two **On Click** triggers in its Triggers component: one opens the door if it was closed, the other closes it if it was open. For more details see [States and conditional logic](states-and-conditions.md).

## Interactions between items

To make items interact with each other:

- One item needs to have at least one action. Many smart items come with their own, and you can define more in an [Actions](smart-items-advanced.md#actions) component.
- The other item needs to call that action, from a field in its **Script** panel or from a [Triggers](smart-items-advanced.md#triggers) component.

For example, to make a button open a door:

1. Add a button and a door smart item to your scene, then select the button.
2. In its **Script** panel, find the **On Click** field.
3. Select the door on the first dropdown.
4. On the second dropdown, select the **Open or Close** action.

![A red button and a door on the canvas, and the button's Script panel, where On Click is set to Wooden Door and Open or Close.](../../images/editor/button-to-door.webp)

{% hint style="info" %}
**💡 Tip**: On an item with a **Triggers** component, click the **+** sign next to **Assigned Actions** to add an action to a trigger event. You can also create a separate trigger event for the door's action. Both trigger events are called every time the item is clicked.

<img src="../../images/editor/button-to-door2.webp" alt="A Triggers component with two On Click trigger events: one plays the button's animation and sound, the other opens the door." data-size="original">
{% endhint %}

Any item can trigger any action from any other item, as long as the action is defined. See [Triggers](smart-items-advanced.md#triggers) for more ways in which an action can be triggered.

You can use [states and conditional logic](states-and-conditions.md) to only trigger an action if a condition is met. The condition can even check the state of a third smart item. For example, a button only opens the door if the a custom "power generator" smart item has its state set to "On".

## Actions

The **Actions** component lists actions that the item can carry out. Each smart item includes a set of pre-defined actions. You can customize existing actions or add new ones. The following types of actions are available:

- **Play Animation**: Plays an animation in the 3D model of the item. See [About playing animations](smart-items-advanced.md#about-playing-animations)
- **Stop Animation**: Stops all animations being played by the 3D model of the item.
- **Play Sound**: Plays a sound from a file, at the location of the item. See [About playing sounds](smart-items-advanced.md#about-playing-sounds)
- **Stop Sound**: Stops all sounds playing from the item.
- **Start Tween**: Makes a gradual change in position, rotation or scale over a given period. See [Moving, rotating or scaling](smart-items-advanced.md#moving-rotating-or-scaling).
- **Set Visibility**: Makes the item visible or invisible.
- **Attach To Player**: Sets the item as a child of the player's avatar. For example to carry it on their hand or above their head.
- **Detach From Player**: Detaches the item from the player's avatar.
- **Open Link**: Opens a link to an external website on a browser tab. Players are asked if they trust the domain before it opens.

{% hint style="info" %}
**📔 Note**: This action can only happen as a result of clicking on an item. It can't be triggered by walking into a trigger area.
{% endhint %}

- **Move Player**: Change the position of the player to a set of local coordinates inside the scene. It's only possible to move the player inside the same scene.
- **Teleport Player**: Teleport a player to another location in Decentraland. Use the **Teleport Mode** dropdown to either send them **To coordinates** of another scene in Genesis City, or **To World**, indicating a World's name. Players will appear in the spawn-point of the destination scene.
- **Play Emote**: Make the player's avatar perform one of the default avatar animations (eg: wave, or clap).
- **Play Custom Emote**: Make the player's avatar perform a custom animation, from a file uploaded to the scene.
- **Show Text**: Display text on the screen's UI, to be hidden after a few seconds. Ideal hints, dialog lines, notifications, etc.
- **Hide Text**: Hides any UI text that might be currently displayed.
- **Start Delay**: Delays another action of the same item by as many seconds as you need.
- **Stop Delay**: Cancels any delayed actions on the item.
- **Start Loop**: Replays an action from the same item recurrently at a given interval.
- **Stop Loop**: Cancels any looped actions on the item.
- **Play Video**: Play a video as a material on a primitive shape.
- **Stop Video**: Stop any videos currently played.
- **Play Audio Stream**: Play an audio stream.
- **Stop Audio Stream**: Stop any audio streams currently playing.
- **Clone**: Duplicates an item in the designated position.
- **Spawn Entity**: Creates a new copy of an item in the scene, at a position relative to the item performing the action. The item to spawn doesn't need to be placed in the scene. See [About spawning entities](smart-items-advanced.md#about-spawning-entities).
- **Remove**: Deletes an item from the scene.
- **Show Image**: Displays an image on the UI, potentially for a limited time. It can also include caption.
- **Hide Image**: Hides any image currently displayed in the UI via the Show Image action.
- **Damage**: Reduces the health on any healthbar that is near. The _Layer_ property can determine if it only acts on healthbars on the player, or on other items.
- **Move player here**: Changes the player's position to that of this item.
- **Place on Player**: Changes the item's position to that of the player.
- **Rotate as Player**: Changes the item's rotation to that of the player.
- **Place on Camera**: Changes the item's position to that of the camera.
- **Rotate as Camera**: Changes the item's rotation to that of the camera.
- **Set Position**: Changes the item's position to a specific one. It can be absolute or relative to its current position.
- **Set Rotation**: Changes the item's rotation to a specific one. It can be absolute or relative to its current rotation.
- **Set Scale**: Changes the item's scale to a specific one. It can be absolute or relative to its current scale.
- **Follow Player**: Starts moving and turning in direction to the player's position. It ignores any obstacles on the way. You can set the speed and make it only move on certain axis. Min Distance determines how close it will come to the player.
- **Stop Following Player**: Stops the Follow Player action.
- **Random Action**: One of the actions listed here will be played at random with equal probability each time the random action is called. You can list any of the actions that belong to the item.
- **Batch Actions**: All of the actions listed here will be played simultaneously each time the batch action is called. You can list any of the actions that belong to the item.
- **Heal Player**: Restore health to the player's health bar.
- **Player Face Item**: Makes the player's avatar turn to face the item.
- **Freeze Player**: Prevents the player from moving, jumping or performing emotes.
- **Unfreeze Player**: Restores the player's ability to move after a Freeze Player action.
- **Lights On**: Turns on the item's **Light Source** component.
- **Lights Off**: Turns off the item's **Light Source** component.
- **Lights Modify**: Changes properties of the item's **Light Source** component, like its color or intensity.
- **Select Camera**: Switches the player's view to a **Virtual Camera**, either on this item or on another entity.
- **Change Text**: Changes the text of an item with a **Text Shape** component. It can also change the font size and color.
- **Stop Tween**: Stops any tween movement currently in progress on the item.
- **Slide Texture**: Continuously slides the texture on the item's material in a given direction, for effects like flowing water or conveyor belts.
- **Change Collisions**: Enables or disables the item's colliders, both for physics and for pointer events.
- **Change Skybox**: Changes the scene's skybox to a fixed time of day, expressed in seconds since midnight.
- **Reset Skybox**: Restores the scene's skybox to its default settings.
- **Log to Console**: Prints a message to the console, useful for debugging while developing the scene.
- **Delete**: Removes the item and all of its children from the scene.

See [states and conditional logic](states-and-conditions.md) to learn about other actions related to logic conditions, like **Set State** and the counter actions.

The **Actions** component defines possible actions, but these don't do anything in the scene unless they are triggered. Actions are activated by a [trigger](smart-items-advanced.md#triggers), either from the same smart item, or from a different one.

To add a new action to an item, click the **Add New Action** button at the bottom of the Action component. Then give the action a name, select a type, and complete any additional fields specific to the type of action.

![The Add New Action button](../../images/editor/new-action.webp)

### Triggers

The **Triggers** component defines trigger events, these activate actions when a certain event happens. The following types of trigger events exist:

- **On Click**: When the player clicks on the item. See [About click triggers](smart-items-advanced.md#about-click-triggers)
- **On Input Action**: When the player presses an input button while pointing at the item.
- **On Global Click**: When the player clicks the pointer anywhere, without needing to point at the item.
- **On Global Primary**: When the player presses the Primary (E) button anywhere.
- **On Global Secondary**: When the player presses the Secondary (F) button anywhere.
- **Player Enters Area**: When the player enters an area. See [Trigger Area](../../sdk7/3d-essentials/trigger-areas.md)
- **Player Leaves Area**: When the player leaves an area. See [Trigger Area](../../sdk7/3d-essentials/trigger-areas.md)
- **On Spawn**: When the scene starts, or the item is spawned in the scene. See [Trigger on spawn](smart-items-advanced.md#trigger-on-spawn)
- **On Delay**: When a **Start Delay** action on the item finishes its countdown.
- **On Loop**: On every iteration of a **Start Loop** action on the item.
- **On Clone**: When the item is cloned via a **Clone** action, the new copy fires this trigger.
- **On Click Image**: When the player clicks on an image displayed by a **Show Image** action.
- **On Damage**: When the item receives damage from a **Damage** action.
- **On Heal Player**: When the player is healed by a **Heal Player** action.
- **On Tick**: On every tick of the scene, once per frame. Use with caution, as the actions triggered by it run very frequently.

See [states and conditional logic](states-and-conditions.md) to learn about other triggers related to logic conditions, like **On State Change**, **On Counter Change** and **On Tween End**.

To add a new trigger, click the **Add New Trigger Event** at the bottom of the Trigger component. Then select the type of trigger, the entity you want to activate and an action from that entity.

![The Add New Trigger Event button](../../images/editor/new-trigger.webp)

{% hint style="info" %}
**📔 Note**: An action needs to be defined in the [Actions](smart-items-advanced.md#actions) component of the entity before you can trigger it. Triggers can only affect entities that have an Actions component.
{% endhint %}

## About Playing Animations

Use an action of type **Play Animation** to run an animation on the 3D model of the smart item. The animation needs to already exist as part of the 3D model file. The **Select Animation** dropdown displays a list of all of the available animations in the 3D model.

The **Play Mode** field lets you select if an animation should play just once, or if it should keep looping.

![A Play Animation action, with the animation Open selected and Play Mode set to Play Once.](../../images/editor/play-animation.webp)

Once the action is created, you can activate it via the [Triggers](smart-items-advanced.md#triggers) component of that same item or of any other item.

Use the **Stop Animation** action to stop all animations by the item, both looping and non-looping.

{% hint style="info" %}
**💡 Tip**: To easily check the contents of a 3D model, to see what animations it includes and what they look like, a good tool is the [Babylon Sandbox](https://sandbox.babylonjs.com/). Just drag the 3D model file into the window. A dropdown with a list of its animations should appear on the bottom.
{% endhint %}

To learn more about animations and how you can create your own as part of a 3D model, see [Animations](../../3d-modeling/animations.md).

## About Playing sounds

Use an action of type **Play Sound** to play a sound file. You can play any sound file as long as it's imported into the scene project. The sound is heard positionally, from the location of the item, meaning they sound louder if the player is closer.

{% hint style="info" %}
**💡 Tip**: Instead of typing in the path to the sound file, you can drag it into the **Path** field from the file navigation menu on the bottom of the Scene Editor.
{% endhint %}

Use the **Play Mode** field to chose if playing the sound once, or looping it continuously.

![A Play Sound action, with the path of a sound file, the play mode, the volume and a Global checkbox.](../../images/editor/play-sound.webp)

Once the action is created, you can activate it via the [Triggers](smart-items-advanced.md#triggers) component of that same item or of any other item.

Use the **Stop Sound** action to stop all sounds by the item, both looping and non-looping. This also stops sounds from the **AudioSource** component.

To make an item play a looping sound always, for example for ambience or music, it's easier to use the **AudioSource** component, instead of using Actions and Triggers. This component only requires that you provide a path to a file, and check the boxes **Start Playing** and **Loop**.

![The AudioSource component, with the path set to sound.mp3 and the Start Playing and Loop boxes checked.](../../images/editor/audiosource.webp)

{% hint style="info" %}
**📔 Note**: A smart item can only play one sound at a time. Calling a second sound will interrupt any other sounds currently sounding. This also applies to sounds of the **AudioSource** component. If you need two sounds to sound together, consider adding an invisible entity in the same location to hold a **Play Sound** action.
{% endhint %}

See [sounds](../../sdk7/3d-essentials/sounds.md) for more about playing sounds in Decentraland.

## Moving, rotating, or scaling

Use a **Start Tween** action to change the **position**, **scale**, or **rotation**, of the item over a period of time. All **Start Tween** actions start from the original state of the item, and change to an ending state over a period of time.

Tweens in position can be relative or absolute. An absolute tween in position moves the item to a fixed position in relation to the scene. The item will move from wherever it is to that position. If it's already there, it won't appear to move. A relative tween in position moves the item a certain distance from where it is now, for example a tween to a relative position of `1, 0, 0` moves the item 1 meter forward, in the direction it's currently facing. If you run the tween action a second time, the item will move another meter forward.

Tweens in rotation can also be relative or absolute. A relative rotation is added to the item's current rotation. An absolute tween in rotation will make the item face a specific direction, relative to the scene.

Use the **Duration** field to set how long the whole movement should take, in seconds. Note that the slider goes up to 100 seconds, but you can also write a larger number manually if you need to.

![A Start Tween action that moves the item 3 meters up, relative to its position, with a linear curve in 2 seconds.](../../images/editor/tweens.webp)

Once the action is created, you can activate it via the [Triggers](smart-items-advanced.md#triggers) component of that same item or of any other item.

Tweens can follow different **Curve Types** that affect the rate of change over time. A **linear** curve (default), means that the speed of the change is constant from start to finish. There are plenty of options to chose, that draw differently shaped curves depending on if the beginning and/or end start slow, and how much. An **easeinexpo** curve starts slow and ends fast, increasing speed exponentially, on the contrary an **easeoutexpo** curve starts fast and ends slow.

![](../../images/editor/easing-functions.webp)

{% hint style="info" %}
**💡 Tip**: Experiment with different movement curves. The differences are often subtle, but we subconsciously interpret information from how things move, like weight, friction, or even personality.
{% endhint %}

Use **On Tween End** trigger events in the **Triggers** component to activate an action after a tween has finished. Use [states and conditional logic](states-and-conditions.md) to describe a looping path for a floating platform, so that it constantly moves between two locations.

When an item performs a tween, this affects everything about the item. For example, if it changes scale, it changes the scale of its visible 3D model and also invisible collider geometry, the size of text, etc. If the item has any children (nested in the entity tree on the left), these child entities are also affected by the tween.

{% hint style="info" %}
**📔 Note**: Each entity can only perform one tween at a time. For example, you can´t make an item move sideways and also rotate at the same time. As a workaround, you can use parented entities. For example, you can have an invisible parent entity that moves sideways, with a visible child that rotates.
{% endhint %}

## About spawning entities

Use a **Spawn Entity** action to create a new copy of an item in the scene while it's running. Unlike the **Clone** action, the item you spawn doesn't need to be placed in the scene first.

### Make an item spawnable

Before an item can be spawned, it must be available in your project's files. To add an item without placing it in the scene:

1. In the **Assets** panel, find the item in the catalog or in your **Custom Items**.
2. Right-click the item and select **Add to filesystem**.

This copies the item into your project so it can be spawned later. It doesn't add anything visible to the scene. The item then appears in the **Source** dropdown of any **Spawn Entity** action.

### Configure the action

A **Spawn Entity** action has two fields:

- **Source**: The item to spawn. Pick from the items added to your project's files.
- **Position**: The X, Y, and Z coordinates where the new copy appears, relative to the item performing the action.

If the item you spawn is itself a smart item, each spawned copy keeps its own actions and triggers working independently.

{% hint style="info" %}
**💡 Tip**: To spawn items from code instead, see [Composites](../../sdk7/architecture/composites.md). Items added to your project's files are stored as composites, the same format used by the SDK's spawn function.
{% endhint %}

## About click triggers

To trigger an action by clicking on an item, create an **On Click** trigger. The action will be activated every time that the player clicks on the entity.

![An On Click trigger event that opens Old Wooden Door.](../../images/editor/on_click.webp)

See [Make any item smart](make-any-item-smart.md#interactivity) for more details.

{% hint style="info" %}
**📔 Note**: When using custom 3D models, the model must have an invisible collider geometry for it to be clickable. See [colliders](../../sdk7/3d-essentials/colliders.md#pointer-blocking).

As an alternative, you can configure the **GLTF** component of the item, so that its **Visible Layer** of collision is set to **Pointer**.

Another alternative is to add a **Click Area** smart item, to draw a cube that overlaps the item you want to click. The Click Area smart item is an [invisible item](smart-items-advanced.md#invisible-items).

![The Click Area smart item, a turquoise cube with a lightning icon.](../../images/editor/click-area.webp)
{% endhint %}

## Trigger on spawn

Triggers of type **On Spawn** activate an action when the scene is loaded. Instead of waiting for the player to interact with an item, the action runs right away.

For example, use this to make a platform move continually. Use an **On Spawn** trigger to activate a tween action. Then use **On State Change** triggers to keep it moving between two or more positions.

![An On Spawn trigger event that opens Old Wooden Door.](../../images/editor/on_spawn.webp)

## Multiplayer

Items that keep a state, such as doors and levers, are shared between players by default. Others, such as push buttons, signs and effects, change only for the player who uses them. See [Smart Items - Basic](smart-items.md#multiplayer) for which items are shared.

To share an item that isn't, add a **Multiplayer** component to it. To stop sharing one, remove that component. Items that share from their own script, like the **Health Bar** and the **Admin Tools**, don't have it and are always shared. You can also share only certain components of the item.

In the item's **Multiplayer** component, check the boxes for the components you want to share.

For example, a door shares its `Animator` so all see the opening animations, its `AudioSource` so all hear its sound, and its `State` so all keep track of if it's currently open or closed. The door doesn't share its `Visibility` component, because the door is usually always visible. If you include actions to trigger its visibility on and off, you might want to have this component ticked too, so that changes are synced between all players.

## Invisible items

Some items are not meant to be seen by the player, but are visible while editing your scene to make them easier to manage. This is the case for items like **Ambience**, **Trigger Area**, **Click Area**, etc.

These items have a **Visibility** component set to invisible. This component doesn't affect the visibility of the items on the Scene Editor, but any item set to invisible isn't seen by players when running a preview.

## See also

- [Smart items - Basics](smart-items.md)
- [States and conditions](states-and-conditions.md)
- [Making any item smart](make-any-item-smart.md)
- [Combine with code](../code/overview.md)
