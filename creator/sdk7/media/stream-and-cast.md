---
description: Show your scene's live stream and DCL Cast presentations on a screen, and control presenters, slides and the stream key from code with @dcl/sdk/cast.
---

# Live Stream and Cast in Code

The `@dcl/sdk/cast` module follows your scene's live stream and [DCL Cast](../../scene-editor/live-ops/live-streaming.md#dcl-cast-easy) session from your code. It shows the stream on a screen that keeps the picture's shape, tells you what is live, and lets admins control presenters, slides and the stream key.

It needs `@dcl/sdk` 7.35.1 or later.

{% hint style="info" %}
**Tip:** For a no-code setup, use the **Video Screen** and **Admin Tools** smart items instead. See [Live Streaming](../../scene-editor/live-ops/live-streaming.md).

![The Video Screen and Admin Tools smart items in the asset catalog.](../../images/editor/admin/streaming-items.webp)
{% endhint %}

## Show the stream on a screen

This is the shortest working version: a screen that shows whatever is streaming to your scene.

```ts
import { engine, Material, MeshRenderer, Transform } from '@dcl/sdk/ecs'
import { openCast } from '@dcl/sdk/cast'

export function main() {
  // A 16:9 screen with a video texture
  const screen = engine.addEntity()
  Transform.create(screen, { position: { x: 8, y: 3, z: 8 }, scale: { x: 8, y: 4.5, z: 1 } })
  MeshRenderer.setPlane(screen)
  Material.setBasicMaterial(screen, {
    texture: Material.Texture.Video({ videoPlayerEntity: screen })
  })

  // Follow the stream as a viewer and show it on the screen
  const cast = openCast('viewer')
  cast.show(screen)
}
```

What happens:

- `openCast('viewer')` follows the scene's stream. A viewer only reads what the explorer already knows, it sends no requests to a server.
- `cast.show(screen)` gives the entity a `VideoPlayer` with `src` set to `livekit-video://current-stream`, or sets that `src` on the `VideoPlayer` it already has. This is the same stream source described in [Video Playing](video-playing.md#live-streaming).
- The screen keeps the shape of the picture. Its `Transform` scale changes to the largest size with the picture's shape that fits inside the width and height it had when you called `show`. Until the picture's size is known, the screen keeps its size.

`show` doesn't set a material. Give the screen a video texture yourself, as above.

{% hint style="warning" %}
**Note:** In the local preview, the stream isn't available and the screen stays empty. Test in a published scene, in Genesis City or in a World.
{% endhint %}

## Keep the screen's size

Pass `false` as the second argument to leave the screen's scale alone.

```ts
// Show the stream without resizing the screen
cast.show(screen, false)
```

To show the stream on several screens, call `show` once for each screen. The first screen you pass is the one whose video state the module reports.

## React to what is live

`cast.onChange()` runs your function each time something your scene can show changes, for example when a stream starts or a slide changes. It returns a function that stops listening. You can also read the current value at any time with `cast.state`.

```ts
// Log when a stream starts or ends
cast.onChange((state) => {
  if (state.tag !== 'following') return
  if (state.stream.tag === 'live') {
    console.log('live from a', state.stream.source.kind, 'source')
  } else {
    console.log('no stream')
  }
})
```

### The state

`state.tag` tells you where the module is:

- `connecting`: the module is reading the scene's realm.
- `following`: the normal state. All the fields below are available.
- `unavailable`: streaming can't work here. `state.error.code` says why. In the local preview, the code is `preview`.
- `closed`: you called `cast.close()`.

While `state.tag` is `following`, these fields describe what is going on:

- `stream`: `{ tag: 'off' }` when nothing is live, or `{ tag: 'live', source }`. `source.kind` says what kind of stream it is:
  - `presentation`: a slide presentation shared through DCL Cast.
  - `screen`: a shared screen.
  - `cast`: a DCL Cast speaker's camera.
  - `rtmp`: a stream from streaming software like OBS, sent with the stream key.
  - `other`: any other stream.
- `video`: the state of the first screen's video: `loading`, `playing`, `stalled`, `paused` or `error`.
- `show`: the presentation.
  - `{ tag: 'none' }`: no presentation is live.
  - `{ tag: 'detected' }`: a presentation is live, but its slide information hasn't arrived yet.
  - `{ tag: 'showing', slides }`: `slides.slide` is the current slide (starting at `0`), `slides.count` the number of slides, and `slides.video` the state of the slide's video (`idle`, `loading`, `playing`, `paused` or `error`).
- `presenters`: the wallet addresses of the Cast presenters, in lowercase. Only `admin` and `owner` handles read them, and only while a stream is live.
- `key`: the scene's stream key. Only an `owner` handle reads it; for the other roles its `tag` is always `hidden`. See [Manage the stream key](#manage-the-stream-key).
- `me`: the player's wallet address, in lowercase.
- `error`: the last error, if any. See [Errors](#errors).

## Pick a role

The role you pass to `openCast()` decides what your code can read and send:

| Role | Reads | Commands |
| --- | --- | --- |
| `viewer` | the stream and the slide information | none |
| `admin` | also the presenters, while a stream is live | `promote`, `demote`, `slide`, `play`, `pause`, `stop` |
| `owner` | also the stream key | also `generate`, `reset`, `revoke`, `link`, `present` |

The role only limits what your code can send. The server still checks the player's wallet, and refuses a request from a wallet that isn't allowed with the error code `forbidden`. So open an `admin` or `owner` handle only for players who should have those controls, for example the players you know are admins. See [Check admin status via code](../../scene-editor/live-ops/scene-admin.md#check-admin-status-via-code).

## Control a presentation

An `admin` or `owner` handle has a `send()` function. Each command is one object. Slide and video commands (`slide`, `play`, `pause`, `stop`) go straight to the presentation and get no answer: the result shows up as the next slide information in `state.show`, and the only error they can produce is `forbidden`, when the handle's role can't send them. The other commands get an answer from the server, which arrives as the next state, or as `state.error` when it's refused.

```ts
import { engine, InputAction, Material, MeshCollider, MeshRenderer, pointerEventsSystem, Transform } from '@dcl/sdk/ecs'
import { openCast } from '@dcl/sdk/cast'

export function main() {
  const screen = engine.addEntity()
  Transform.create(screen, { position: { x: 8, y: 3, z: 8 }, scale: { x: 8, y: 4.5, z: 1 } })
  MeshRenderer.setPlane(screen)
  // A collider makes the screen clickable
  MeshCollider.setPlane(screen)
  Material.setBasicMaterial(screen, {
    texture: Material.Texture.Video({ videoPlayerEntity: screen })
  })

  const cast = openCast('admin')
  cast.show(screen)

  // Click the screen to show the next slide
  pointerEventsSystem.onPointerDown(
    { entity: screen, opts: { button: InputAction.IA_PRIMARY, hoverText: 'Next slide' } },
    () => cast.send({ do: 'slide', to: 'next' })
  )
}
```

The presentation commands are:

- `{ do: 'slide', to: 'next' }`, `{ do: 'slide', to: 'prev' }` or `{ do: 'slide', to: 3 }`: change the slide. A number goes to that slide, starting at `0`.
- `{ do: 'play', video: 0 }`: play a video embedded in the slide. `video` is the video's index, starting at `0`.
- `{ do: 'pause' }`: pause the slide's video.
- `{ do: 'stop' }`: end the presentation.

These commands only do something while a presentation is live (`state.show.tag` isn't `none`). The presentation also only follows its presenters. To control slides, the player must be in `state.presenters`. The module never adds a player on its own: send `{ do: 'promote', who: state.me }` to make the current player a presenter.

### Manage presenters

- `{ do: 'promote', who: '0x...' }`: make a wallet a presenter.
- `{ do: 'demote', who: '0x...' }`: remove a presenter.

## Manage the stream key

An `owner` handle can also manage the scene's stream key, the same key that the Admin Tools panel shows. See [Stream keys](../../scene-editor/live-ops/live-streaming.md#stream-keys).

- `{ do: 'generate' }`: create a stream key.
- `{ do: 'reset' }`: replace the key with a new one.
- `{ do: 'revoke' }`: cancel the key.
- `{ do: 'link' }`: get the DCL Cast links. Once they arrive, `state.key.key.links?.stream` is the link for speakers and `state.key.key.links?.watch` the link for viewers. `links` is optional, and `state.key.key` only exists while `state.key.tag` is `active`, `expiring` or `replaced`, so check the tag first and use `?.` on `links`.
- `{ do: 'present', file: 'https://...' }`: start a presentation from the URL of a presentation file. It needs a key in `state.key` first, otherwise the error code is `noKey`.

`state.key.tag` is one of these values:

- `hidden`: the handle isn't an `owner` handle, so it never reads the key.
- `unknown`: the key hasn't been read yet.
- `none`: the scene has no key.
- `active`: the key works. `state.key.key` holds the key (`key`), when it ends (`endsAt`, a timestamp in milliseconds), and the streaming server URL (`url`) when the server sends one.
- `expiring`: the key works but ends in less than a day.
- `replaced`: another admin made a new key, shown in `state.key.key`.
- `expired` or `revoked`: the key no longer works.

{% hint style="danger" %}
**Warning:** Anyone with the stream key or the speaker link can stream to your scene. Don't show them to players who aren't admins, and don't log them.
{% endhint %}

## Errors

When the server refuses a request, or a request fails, `state.error` describes it. Slide and video commands only ever produce `forbidden` here:

- `code`: what went wrong (see below).
- `of`: which read or command it was about, for example `key`, `presenters` or `generate`.
- `status`: the HTTP status, or `0` when there was none.
- `message`: the server's message, if any.
- `retry`: `{ tag: 'at', ms }` when trying again can work from that time (a `Date.now()` value), or `{ tag: 'never' }`.

The module tries its own reads again later. It never sends a command again for you: check `retry` and send it again if you want.

| Code | Meaning |
| --- | --- |
| `preview` | The scene runs in the local preview. The state is `unavailable`. |
| `forbidden` | The player's wallet isn't allowed, or the handle's role can't send this command. |
| `busy` | Another command is still waiting for its answer. Only one runs at a time. Slide and video commands never get this code. |
| `noKey` | `present` was sent without a stream key in `state.key`. |
| `timeout` | A command got no answer within 30 seconds. |
| `pending` | The server doesn't find your scene's place yet. The read is tried again. |
| `live` | The server refused the request because it conflicts with the current stream. |
| `unavailable` | A network error, or the service is down or busy. |
| `invalid` | The server answered, but the answer couldn't be read. |
| `rejected` | Any other refusal. |

## Stop following

`cast.close()` stops following the stream. It removes the stream from the screens and gives fitted screens back their original size.

```ts
cast.close()
```

## How often it checks

The module keeps its requests low for each handle:

- It reads the stream once a second and the slide information four times a second. Both come from the explorer.
- It asks the server for the stream key and the presenters at most once a minute.
- It sends one command at a time.

When a read fails, it tries again no sooner than its usual period, then waits longer each time, up to 5 minutes.

## Related pages

- [Live Streaming](../../scene-editor/live-ops/live-streaming.md): set up DCL Cast and stream keys with the Admin Tools.
- [Video Playing](video-playing.md): play videos and streams on a `VideoPlayer`.
- [Scene Admin](../../scene-editor/live-ops/scene-admin.md): manage who can control your scene.
