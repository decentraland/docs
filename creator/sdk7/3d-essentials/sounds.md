---
description: Learn how to add sounds to your scene.
---

# Sounds

Sound is a great way to provide feedback to player actions and events, background sounds can also give your scene more context and improve the player's immersion into it.

{% hint style="warning" %}
**📔 Note**: Keep in mind that sounds are only heard by players who are standing within the parcels that make up the scene where the sound was generated, even if they would otherwise be in hearing range. Players can also chose to turn off all sounds on their settings.
{% endhint %}

You can use _.ogg_ or _.mp3_ files. We recommend _.ogg_, as it generally sounds better than _.mp3_ at the same file size, so you can often use smaller files. Export with the Vorbis codec, not Opus.

_.wav_ files are also supported but not generally recommended as they are significantly heavier. The exception is a short sound that must loop seamlessly: in some clients, _.ogg_ and _.mp3_ loops can have a tiny gap, and _.wav_ loops don't.

## In the Scene Editor

The easiest way to play a sound is to add an **Audio Source** component visually on the [Scene Editor in Creator Hub](../../scene-editor/get-started/about-editor.md) and set it to **Start Playing** and **Loop**. See [Add Components](../../scene-editor/build/components.md#add-components).

![The AudioSource component, with the path set to sound.mp3, the Start Playing and Loop boxes checked, Global unchecked, and sliders for Volume and Pitch.](../../images/editor/AudioSource-component.webp)

You can also trigger the playing of a sound in a no-code way via **Actions**, see [Make any item smart](../../scene-editor/interactivity/make-any-item-smart.md).

**Pitch** multiplies the playback speed and shifts the pitch with it. `1` plays the original sound, `2` plays it twice as fast (one octave up), `0.5` half as fast (one octave down). It must be greater than 0, and defaults to `1`.

## Play sounds

To play a sound via code, use the `AudioSource.playSound` function.

```ts
// Create entity
const sourceEntity = engine.addEntity()
Transform.create(sourceEntity, { position: Vector3.create(8, 1, 8) })

// Play sound
AudioSource.playSound(sourceEntity, 'assets/sounds/sound-effect.ogg')
```

{% hint style="warning" %}
**📔 Note**: Every entity with an `AudioSource` also needs a `Transform`, including global sounds. Without one, nothing plays and no error is logged, which makes this a hard problem to spot. Items placed in the Scene Editor always have a `Transform`, so this only affects entities you create in code.
{% endhint %}

The sound file must be inside the project folder. In the example above, the audio file is located in an `assets/sounds` folder, which is located at root level of the scene project folder.

{% hint style="warning" %}
**📔 Note**: The `AudioSource` component must be imported via

> `import { AudioSource } from "@dcl/sdk/ecs"`

See [Imports](../getting-started/coding-scenes.md#imports) for how to handle these easily.
{% endhint %}

The `AudioSource.playSound()` function takes the following arguments:

* `entity`: On what entity to apply the sound. The sound will be heard from this entity's position, meaning it gets louder as the player approaches it.
* `src`: The location of the sound file within your project.

{% hint style="info" %}
**💡 Tip**: For more clarity, we recommend keeping your sound files separate in a `assets/sounds` folder inside your scene.
{% endhint %}

* `resetCursor`: _(optional)_ If true (the default), the sound starts from the beginning. If false, it starts from the `currentTime` value your scene last wrote to the `AudioSource` (0 unless your code set it), not from where the sound actually stopped. See [Pause and resume a sound](#pause-and-resume-a-sound).

`playSound()` creates the `AudioSource` component if the entity doesn't have one yet. If it already has one, `playSound()` keeps its other values, like `volume`, `pitch`, `loop` and `global`, so you can set those once and then call `playSound()` every time you want to play the sound. It always returns `true`. To play the same sound repeatedly, see [Play the same sound again](#play-the-same-sound-again).

Another way to play sounds is to manually create an `AudioSource` component on an entity. Use this approach to have more control over the sound, for example to make it loop or set the volume.

```ts
// Create entity
const sourceEntity = engine.addEntity()
Transform.create(sourceEntity, { position: Vector3.create(8, 1, 8) })

// Create AudioSource component
AudioSource.create(sourceEntity, {
	audioClipUrl: 'sounds/sound-effect.ogg',
	loop: true,
	playing: true,
})
```

The following properties can be set:

* `audioClipUrl`: The location of the sound file within your project.
* `playing`: If true, the sound starts playing. You can create a sound with `playing` set to false, and then set it to true at a later time.
* `volume`: _(optional)_ The volume of the sound file. 1 by default, which is full volume.
* `pitch`: _(optional)_ Modify the pitch of a sound. 1 is the default, make it lower for a deeper sound and higher for a higher pitch sound.

{% hint style="info" %}
**💡 Tip**: To prevent a sound effect from becoming too repetitive during a game, it's useful to randomize some slight variations to the sound's pitch every time it plays.
{% endhint %}

* `currentTime`: _(optional)_ 0 by default. Set this value to avoid starting from the beginning of the sound file. It only sets where playback starts: the explorer never writes the live playback position back into it, and audio events don't report it either. To sync something to a sound, start your own timer when the sound starts playing. A `VideoPlayer`, on the other hand, reports its position in the `currentOffset` field of its [video events](../media/video-playing.md#video-events).

Each entity can only have a single `AudioSource` component, that can only play a single clip at a time. This limitation can be easily overcome by modifying the audio source at the time of playing a new sound, or by including multiple invisible child entities, each with their own sound.

{% hint style="warning" %}
**📔 Note**: Sounds are played on each player's local instance. Other nearby players won't hear the same sounds unless their local scene explicitly plays them too.
{% endhint %}

### Play the same sound again

Calling `playSound()` again with the same file plays the sound from the start once the previous play has ended or was stopped. While that same file is still playing, a new call restarts it only if it changes `currentTime`, because the explorer treats a changed `currentTime` as a seek. `playSound()` sets `currentTime` to 0, so:

* If the sound started from the beginning, calling `playSound()` again doesn't restart it. Neither does calling `stopSound()` and then `playSound()` in the same frame, since both changes reach the explorer together.
* If the sound started from another position, for example through the `resume()` function in [Pause and resume a sound](#pause-and-resume-a-sound), calling `playSound()` again restarts it from the beginning.

Passing a different file always switches to the new sound.

To play a sound again before it ends, for example on rapid clicks, footsteps or coin pickups, give each overlapping copy its own entity. Create a few entities with their own `AudioSource`, and play the sound on one that is idle (`AudioSource.get(entity).playing` is _false_ once a sound ends by itself).

### Pre Loading a Sound

If an entity uses a sound, but is not played immediately at scene runtime, it might take some time to download. It can be available at scene runtime by using the `AssetLoad` component. 

```ts
import { AssetLoad } from "@dcl/sdk/ecs"

AssetLoad.create(engine.RootEntity, {
  assets: [
    "assets/scene/bundle1/explosionSound.ogg",
  ],
})
```
For more information, check the [Pre Load Resources](../optimizing/pre-load-resources.md) documentation.

## Stopping sounds

To stop an entity from playing its sound, use the `AudioSource.stopSound()` function. You only need to specify the entity, since each entity has a single `AudioSource` component, and each `AudioSource` component plays a single file at a time.

```ts
AudioSource.stopSound(sourceEntity)
```

`stopSound()` returns `false` if the entity has no `AudioSource` component.

Another way to stop a sound is to set the `playing` property to false.

```ts
// Create entity
const sourceEntity = engine.addEntity()

// Create AudioSource component
AudioSource.create(sourceEntity, {
	audioClipUrl: 'sounds/explosion.ogg',
	playing: true,
})

// Define a simple function
function stopSound(entity: Entity) {
	// fetch mutable version of audio source component
	const audioSource = AudioSource.getMutable(entity)

	// modify its playing value
	audioSource.playing = false
}

// call function
stopSound(sourceEntity)
```

## Pause and resume a sound

The explorer never writes the playback position back to the `AudioSource`, so `stopSound(entity, false)` followed by `playSound(entity, src, false)` doesn't resume where the sound stopped. To resume, track the position yourself and set `currentTime` to it before playing again.

```ts
import { engine, AudioSource, audioEventsSystem, MediaState } from '@dcl/sdk/ecs'

const MUSIC = 'assets/sounds/music.ogg'
let position = 0 // seconds played so far
let paused = false

engine.addSystem((dt) => {
	const audio = AudioSource.getOrNull(sourceEntity)
	if (!audio) return

	if (audio.playing) {
		// Count only while the explorer reports the clip as playing, not while it downloads
		const state = audioEventsSystem.getAudioState(sourceEntity)?.state
		if (state === MediaState.MS_PLAYING) position += dt * (audio.pitch ?? 1)
	} else if (!paused) {
		// The sound ended by itself: the next resume starts from the beginning
		position = 0
	}
})

function play() {
	// Start from the top: clear any earlier pause
	paused = false
	position = 0
	AudioSource.playSound(sourceEntity, MUSIC)
}

function pause() {
	paused = true
	AudioSource.stopSound(sourceEntity, false)
}

function resume() {
	paused = false
	// Seek to the tracked position, then play without resetting it
	AudioSource.getMutable(sourceEntity).currentTime = position
	AudioSource.playSound(sourceEntity, MUSIC, false)
}
```

The sound resumes at the tracked position, give or take a frame. The counter only runs once the explorer reports `MS_PLAYING` (see [Detect when a sound finishes](#detect-when-a-sound-finishes)), so the time the clip spends downloading isn't counted. Resetting `position` when the sound ends by itself keeps a later resume from seeking to the end of the clip, where it would stop at once. Start the track from the top with `play()` rather than calling `playSound()` directly, so an earlier pause doesn't stop that reset. For a looping sound, wrap `position` by the length of the clip.

## Detect when a sound finishes

When a non-looping sound finishes playing on its own, the engine sets the `playing` property of the `AudioSource` component back to _false_. Your scene's code can read this value to know when the sound ended, for example to chain another sound or action right after it.

```ts
let wasPlaying = false

engine.addSystem(() => {
	const audio = AudioSource.get(sourceEntity)
	const isPlaying = audio.playing ?? false

	if (wasPlaying && !isPlaying) {
		console.log('sound finished playing')
		// react here: play another sound, advance a sequence, etc.
	}

	wasPlaying = isPlaying
})
```

{% hint style="warning" %}
**📔 Note**: When polling the component every frame, always read it with `AudioSource.get()` (read-only). Using `AudioSource.getMutable()` would mark the component as changed on every frame, causing unnecessary synchronization work.

The `playing` property is only flipped by the engine when the sound ends by itself. If the scene stops the sound explicitly (via `AudioSource.stopSound()` or by setting `playing` to _false_), that change comes from your own code, and looping sounds play until stopped, so they never flip the property on their own.
{% endhint %}

Alternatively, use `audioEventsSystem.registerAudioEventsEntity` to define a function that runs every time the playback state of the entity's audio changes, just like [video events](../media/video-playing.md#video-events) for videos. The function receives an event with a `state` field, using the `MediaState` enum.

```ts
import { engine, AudioSource, audioEventsSystem, MediaState } from '@dcl/sdk/ecs'

// ... Create sourceEntity with an AudioSource component ...

audioEventsSystem.registerAudioEventsEntity(sourceEntity, (audioEvent) => {
	switch (audioEvent.state) {
		case MediaState.MS_LOADING:
			console.log('audio event - sound is LOADING')
			break
		case MediaState.MS_READY:
			console.log('audio event - sound is READY (loaded, or finished playing)')
			break
		case MediaState.MS_PLAYING:
			console.log('audio event - sound started PLAYING')
			break
		case MediaState.MS_ERROR:
			console.log('audio event - sound ERROR (e.g. the file failed to load)')
			break
	}
})
```

A transition from `MS_PLAYING` to `MS_READY` means the sound stopped playing. The full `MediaState` enum also includes `MS_NONE`, `MS_LOADING`, `MS_PAUSED`, `MS_BUFFERING`, `MS_SEEKING` and `MS_ERROR`, and each event carries a `timestamp` of when the state change occurred. You can also query the latest reported state at any time with `audioEventsSystem.getAudioState(entity)`, unregister the callback with `audioEventsSystem.removeAudioEventsEntity(entity)`, or check whether an entity is registered with `audioEventsSystem.hasAudioEventsEntity(entity)`. The same system also works for entities with an [`AudioStream`](../media/audio-streaming.md) component.

{% hint style="warning" %}
**📔 Note**: These features are only supported in the Desktop client.
{% endhint %}

## Looping

To keep a sound playing in a continuous loop, set the `loop` field of the `AudioSource` component to _true_ before you start playing it.

```ts
// Create entity
const sourceEntity = engine.addEntity()

// Create AudioSource component
AudioSource.create(sourceEntity, {
	audioClipUrl: 'sounds/sound-effect.ogg',
	playing: true,
	loop: true,
})
```

Looping sounds is especially useful for adding background music or other background sounds.

## Set volume

You can set the `volume` property of the `AudioSource` component to change the volume of a sound.

The volume is expressed as a number from _0_ to _1_.

```ts
// Create entity
const sourceEntity = engine.addEntity()

// Create AudioSource component
AudioSource.create(sourceEntity, {
	audioClipUrl: 'sounds/sound-effect.ogg',
	playing: true,
	volume: 0.5,
})
```

{% hint style="warning" %}
**📔 Note**: Of course, the volume of a sound is also affected by the distance of the player from the audio source. As the player walks away, the volume will be lower.
{% endhint %}

## Global sounds

By default, all sounds from an `AudioSource` are positional. This means they appear to generate from the position of the `Transform` component, and will sound louder as the player walks closer. But you can also configure a sound to be global, so that the volume is constant, no matter where the player is standing. This is ideal for using on background music, notification sounds, and other non-positional sound.

{% hint style="warning" %}
**📔 Note**: Global Sounds are a feature that's only supported in the DCL 2.0 desktop client.
{% endhint %}

To make a sound global, set the `global` property to _true_.

```ts
AudioSource.create(sourceEntity, {
	audioClipUrl: 'sounds/music.ogg',
	playing: true,
	global: true,
})
```

A global sound still needs a `Transform` on its entity, even though its position no longer affects what the player hears. Any position will do.

## Play a segment of a sound

To play a segment of a longer sound file, use the `playSoundSegment()` in the SDK Utils library. See [SDK7 Utils](https://github.com/decentraland/sdk7-utils).

You can also achieve this by explicitly set the `currentTime` property on an `AudioSource` component, and then stopping it after waiting for a period of time.

## Audio streaming

See [Audio streaming](../media/audio-streaming.md) to learn how you can play a live audio stream from an external source.

## Audio analysis

See [Audio analysis](../media/audio-analysis.md) to learn how to read real-time amplitude and frequency data from an `AudioSource` and drive reactive visuals from it, like cubes that pulse with the bass or equalizer-style bar visualizers.
