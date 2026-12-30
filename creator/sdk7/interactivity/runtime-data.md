---
description: Obtain data from the context where your scene is running and the scene itself.
---

# Runtime Data

## Get Decentraland Time

Decentraland follows a day/night cycle that takes 2 hours to be completed, so there are 12 full cycles every day. Players can also change the settings to experience a specific fixed time of day, for example to always see Decentraland with a 10pm night sky. For this reason, Decentraland time may vary from one player to another.

Use `getWorldTime()` to fetch the time of day that the player is experiencing inside Decentraland.

```ts
import { getWorldTime } from '~system/Runtime'

executeTask(async () => {
  let time = await getWorldTime({})
  console.log(time.seconds)
})
```

{% hint style="info" %}
**💡 Tip**: The `getWorldTime()` function is asynchronous. See [Asynchronous functions](../programming-patterns/async-functions.md) if you're not familiar with those.
{% endhint %}

`getWorldTime()` returns an object with a `seconds` property. This property indicates how many seconds have passed (in Decentraland time) since the start of the day, assuming the full cycle lasts 24 hours. Divide the seconds value by 60 to obtain minutes, and by 60 again to obtain the hours since the start of the day. For example, if the `seconds` value is _36000_, it corresponds to _10 AM_.

In Decentraland time, the sun always rises at 6:15 and sets at 19:50.

You could use this information to change the scene accordingly, for example to play bird sounds when there's daylight and crickets when it's dark, or to turn the emissive materials on street lamps when it's dark.

```ts
import { getWorldTime } from '~system/Runtime'

executeTask(async () => {
  let time = await getWorldTime({})
  console.log(time.seconds)
  if (time.seconds < 6.25 * 60 * 60 || time.seconds > 19.85 * 60 * 60) {
    // night time
    console.log('playing cricket sounds')
  } else {
    // day time
    console.log('playing bird sounds')
  }
})
```

## Get realm data

Players in decentraland exist in several separate _realms_. Players in different realms can't see each other, interact or chat with each other, even if they're standing on the same parcels. Dividing players like this allows Decentraland to handle an unlimited amount of players without running into any limitations. It also pairs players who are in close regions, to ensure that ping times between players that interact are acceptable.

If your scene sends data to a [3rd party server](../networking/third-party-servers.md) to sync changes between players in real time, then it's often important that changes are only synced between players that are on the same realm. You should handle all changes that belong to one realm as separate from those on a different realm. Otherwise, players will see things change in a spooky way, without anyone making the change.

```ts
import { getRealm } from '~system/Runtime'

executeTask(async () => {
  const { realmInfo } = await getRealm({})
  if (!realmInfo) return
  console.log(`You are in the realm: `, realmInfo.realmName)
})
```

{% hint style="info" %}
**💡 Tip**: The `getRealm()` function is asynchronous. See [Asynchronous functions](../programming-patterns/async-functions.md) if you're not familiar with those.
{% endhint %}

Decentraland handles its communications between players (including player positions, chat, messageBus messages and smart item state changes) through a decentralized network of communication servers, each of these servers is called a **Realm**. Each one of these servers can support multiple separate **rooms** (also called **islands**), each grouping a different set of players that are near each other on the Decentraland map.

The `getRealm()` function returns the following information:

* `baseUrl`: _(string)_ The domain of the realm server
* `realmName`: _(string)_ The name of the realm server
* `networkId`: _(number)_ The Ethereum network
* `commsAdapter`: _(string)_ Comms adapter, removing all query parameters (credentials)
* `isPreview`: _(boolean)_ True if the scene is running as a local preview, instead of published in Decentraland.
* `isConnectedSceneRoom`: _(boolean)_ True if the user is connected to the scene room.

{% hint style="warning" %}
**📔 Note**: The `layer` property is deprecated, and should be avoided.
{% endhint %}

As players move through the map, they may switch rooms to be grouped with those players who are now closest to them. Rooms also shift their borders dynamically to fit a manageable group of people, so even if a player stands still, as players enter and leave the world, the player could find themselves on another room. Players in a same `room` are communicated, and will share messages across the MessageBus even if they;re too far to see each other. Players in a same server but in different rooms are not currently communicating, but they might get communicated as they move around the map and change rooms.

To react to changes regarding the player's realm or room, use the `onChange` function on the `RealmInfo` component, which the engine adds to the `engine.RootEntity`. This component holds the same fields returned by `getRealm()`.

```ts
import { engine, RealmInfo } from '@dcl/sdk/ecs'

export function main() {
	RealmInfo.onChange(engine.RootEntity, (realmInfo) => {
		if (!realmInfo) return
		console.log('Realm changed: ', realmInfo.realmName)
	})
}
```

{% hint style="warning" %}
**📔 Note**: When the scene first loads, there might not yet be a room assigned for the player. The explorer will eventually assign a room to the player, but this can sometimes occur a couple of seconds after the scene is loaded.
{% endhint %}

## Get player platform

To adapt your scene to phones, computers or the web, use `isMobile()`, `isDesktop()` and `isWeb()`. See [Detect the platform from code](../../build-for-mobile/develop/detect-platform.md).

Players can access Decentraland via various platforms, including the official desktop app, and deprecated web and desktop versions, as well as [alternative experimental clients](https://github.com/decentraland/protocol-squad) built for other engines.

To also know which client the player is using, call `getExplorerInformation()`.

```ts
import { getExplorerInformation } from '~system/Runtime';

executeTask(async () => {
  let data = await getExplorerInformation({})
  console.log("PLATFORM: ", data.platform, " AGENT: ", data.agent)
})
```

When using the official Decentraland desktop app, this function should return the following data:

```
{
    agent: unity-explorer,
    platform: desktop
}
```

Players using the official Decentraland desktop app are likely to have a much smoother experience than those on the browser, since the browser imposes performance limitations on how much of the machine's processing power the browser tab can use. They will also be missing many features like camera control, dynamic lights, freezing player movement, UI enhancements, etc.

## Get player language

Use `getPlayerLanguage()` to know which language the player's client is set to. It returns a [BCP 47](https://en.wikipedia.org/wiki/IETF_language_tag) tag, like `'en'`, `'es'` or `'pt-BR'`. Use it to pick which translation of your scene's texts to show.

```ts
import { getPlayerLanguage, onPlayerLanguageChanged } from '@dcl/sdk/platform'

console.log('LANGUAGE: ', getPlayerLanguage())

// React to the player switching language mid-session
onPlayerLanguageChanged.add(({ language }) => {
  console.log('LANGUAGE CHANGED TO: ', language)
})
```

`onPlayerLanguageChanged` fires whenever the player changes the client language while in your scene. Clients that don't report a language never emit it.

{% hint style="warning" %}
**📔 Note**: `getPlayerLanguage()` returns `'en'` until the explorer has reported its language back to the scene, which happens shortly after the scene starts. It also returns `'en'` on clients that don't report a language. Both functions require `@dcl/sdk` version 7.30.0 or newer.
{% endhint %}

### Get the device language

Use `getSystemLanguage()` to know the language of the player's device, as set in its operating system. This can differ from the client language that `getPlayerLanguage()` returns. For example, a player can run the client in English on a phone set to Spanish. The value is also a BCP 47 tag, like `'es-AR'`.

```ts
import { getSystemLanguage } from '@dcl/sdk/platform'

console.log('DEVICE LANGUAGE: ', getSystemLanguage())
```

There is no event for changes to the device language.

{% hint style="warning" %}
**📔 Note**: `getSystemLanguage()` requires `@dcl/sdk` 7.36.0 or later. It returns `'en'` until the explorer has reported back to the scene, and always on clients that don't report the device language. The desktop client doesn't report it, so there it's always `'en'`. Use `getPlayerLanguage()` to pick your scene's translations, and treat the device language as an extra hint.
{% endhint %}

## The EngineInfo Component

The `EngineInfo`component keeps track of data about the scene's lifecycle, which can sometimes be useful to tell when an event is occurring, relative to the scene's initialization.

This component is added to the `engine.RootEntity`.

```ts
engine.addSystem((deltaTime) => {
  const engineInfo = EngineInfo.getOrNull(engine.RootEntity)
  if (!engineInfo) return

  console.log(
    '--------------' +
      '\nframeNumber: ' +
      engineInfo.frameNumber +
      '\ntickNumber: ' +
      engineInfo.tickNumber +
      '\ntotalRuntime: ' +
      engineInfo.totalRuntime +
      '\nsceneHidden: ' +
      engineInfo.sceneHidden +
      '\n--------------'
  )
})
```

You can use `sceneHidden` to hold back things that the player should see from the start, like an animation or a particle effect, until the loading screen is down:

```ts
function startWhenVisible() {
  const engineInfo = EngineInfo.getOrNull(engine.RootEntity)
  if (!engineInfo || engineInfo.sceneHidden) return

  // Start what the player should see here, not your game logic

  // Run only once
  engine.removeSystem(startWhenVisible)
}

engine.addSystem(startWhenVisible)
```

The `EngineInfo` component holds the following data:

* `frameNumber`: Frame counter of the engine.
* `totalRuntime`: Total runtime of this scene, in seconds.
* `tickNumber`: Tick counter of the scene as per [ADR-148](https://adr.decentraland.org/adr/ADR-148).
* `sceneHidden`: `true` while the Explorer's loading screen covers the scene. Opening the map, the backpack or the settings menu doesn't change it.

{% hint style="warning" %}
**📔 Note**: The `EngineInfo` component must be imported via

> `import { EngineInfo } from "@dcl/sdk/ecs"`

See [Imports](../getting-started/coding-scenes.md#imports) for how to handle these easily.
{% endhint %}

### React to the loading screen fading out

The `scene_hidden` field tells you whether the loading screen still covers your scene. While the loading screen is up, `sceneHidden` is `true`. The moment the loading screen fades out and the player gets their first look at the world, it turns `false`.

It turns `true` again whenever the loading screen comes back up. The map, the backpack and the settings menu don't affect it, so it can't tell you when the player has one of those open.

This is the only way for a scene to know when that first reveal happens. Use it to hold back anything that would otherwise play out behind the loading screen, and be missed by the player: intro cinematics, welcome sounds, a tween that only reads well if it's watched, an opening UI, or an analytics event that should only count once the player is really there.

```ts
import { engine, EngineInfo } from '@dcl/sdk/ecs'

function onSceneRevealed() {
  // The player is now looking at the scene, start the intro here
  console.log('The loading screen just faded out')
}

engine.addSystem(function waitForSceneRevealed() {
  const engineInfo = EngineInfo.getOrNull(engine.RootEntity)
  if (!engineInfo || engineInfo.sceneHidden) return

  // Only run once
  engine.removeSystem(waitForSceneRevealed)
  onSceneRevealed()
})
```

{% hint style="warning" %}
**📔 Note**: Your scene keeps running normally while `sceneHidden` is `true`, it's only not being displayed. Don't use this field to pause your scene's logic, use it to time what the player is meant to witness.

`scene_hidden` requires an up-to-date `@dcl/sdk`. On a client that doesn't set the field, it stays at its default value of `false`, so a scene that waits on it still runs. It just won't be in sync with the loading screen fade-out.
{% endhint %}

