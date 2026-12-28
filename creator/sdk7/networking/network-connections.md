---
description: How to communicate your scene with external servers and APIs.
---

# Network Connections

Your scene can leverage external services that expose APIs, you can use this to obtain updated price data, weather data or any other kind of information exposed by an API.

You can also set up your own external server to aid your scene and serve to synchronize data between your players. This can either be done with a server that exposes a REST API, or with a server that uses WebSockets.

## Call a REST API

Your scene's code can send calls to a REST API to fetch data.

Since the server might take time to send its response, you must execute this command as an [asynchronous function](../programming-patterns/async-functions.md), using `executeTask()`.

```ts
executeTask(async () => {
	try {
		let response = await fetch(callUrl)
		let json = await response.json()
		console.log(json)
	} catch {
		console.log('failed to reach URL')
	}
})
```

The fetch command can also include a second optional argument that bundles headers, HTTP method and HTTP body into a single object.

* **url**: Address to send the request
* **init**: A `RequestInit` object that may contain:
  * **method** : HTTP method to use (GET, POST, DELETE, etc)
  * **body**: Contents of the request body. It must be sent as a stringified JSON object.
  * **headers**: Additional headers to include in the request.
  * **redirect**: Redirect strategy ('follow' | 'error' | 'manual')
  * **timeout**: How long to wait for a response before the request fails. By default 30000 milliseconds (30 seconds).

```ts
executeTask(async () => {
	try {
		let response = await fetch(callUrl, {
			headers: { 'Content-Type': 'application/json' },
			method: 'POST',
			body: JSON.stringify(myBody),
		})
		let json = await response.json()
		console.log(json)
	} catch {
		console.log('failed to reach URL')
	}
})
```

The fetch command returns a `response` object with the following data:

* `headers`: A `ReadOnlyHeaders` object. Call the `get()` method to obtain a specific header, or the `has()` method to check if a header is present.
* `ok`: Boolean
* `redirected`: Boolean
* `status`: Status code number
* `statusText`: Text for the status code
* `type`: Will have one of the following values: _basic_, _cors_, _default_, _error_, _opaque_, _opaqueredirect_
* `url`: URL that was sent
* `json()`: Obtain the body in JSON format.
* `text()`: Obtain the body as text.

{% hint style="warning" %}
**📔 Note**: `json()` and `text()` are mutually exclusive. If you obtain the body of the response in one of the two formats, you can no longer obtain the other from the `response` object.
{% endhint %}

{% hint style="warning" %}
**📔 Note**: Don't count on many `fetch` calls running at the same time. The mobile app sends at most two at once for each scene, and the others wait for their turn. You don't need to change how you write your code, but a slow request can delay the next ones. Code that runs on a [Multiplayer Server](authoritative-servers.md#external-fetch) has a different limit, and there the extra calls fail.
{% endhint %}

## Signed requests

You can employ an extra security measure to certify that a request is originating from a player session inside Decentraland. You can send your requests with an additional signature, that is signed using an ephemeral key that the Decentraland session generates for each player based on the player's address. The server receiving the request can then verify that the signed message indeed matches an address that is currently active in-world.

These kinds of security measures are especially valuable when there may be an incentive for a player to abuse the system, to farm tokens or points in a game.

To send a signed request, all you need to do is use the `signedFetch()` function, in exactly the same way as you would use the `fetch()` function.

```ts
import { signedFetch } from '~system/SignedFetch'

executeTask(async () => {
	try {
		let response = await signedFetch({
			url: callUrl,
			init: {
				headers: { 'Content-Type': 'application/json' },
				method: 'POST',
				body: JSON.stringify(myBody),
			},
		})

		if (!response.ok) {
			throw new Error('Invalid response')
		}

		let json = JSON.parse(response.body)

		console.log('Response received: ', json)
	} catch {
		console.log('failed to reach URL')
	}
})
```

The request includes an additional series of headers, containing a signed message and a set of metadata to interpret that. The signed message consists of all the contents of the request encrypted using the player's ephemeral key.

The `signedFetch()` differs from the `fetch()` function in that the response is a promise of a full http message, expressed as a `FlatFetchResponse` object. This includes the following properties:

* `body`
* `headers`
* `ok`
* `status`
* `statusText`

The **body** is always a string, which you can parse like in the example above.

### Validating a signed request

To make make use of signed requests, the server receiving these should to validate that the signatures match the rest of the request, and that the timestamp that's encoded within the signed message is current.

You can find a simple example of a server performing this task in the following example scene:

[Validate player authenticity](https://github.com/decentraland-scenes/validate-player-authenticity)

### What your backend should check besides the signature

A valid signature proves which player signed the request. It doesn't prove which scene sent it. Any scene or smart wearable the player visits can call `getHeaders()` from `~system/SignedFetch` with your server's URL, with no prompt, and send those headers to your server. Check the signed metadata as well:

* **Scene id**: accept only the scene id of your current deployment. The scene id changes every time you publish, so look it up from the content server, and accept the previous one for a short time so players who haven't reloaded still get in. On a World, also check the realm: `realm.serverName` is the World's name. Don't pin realms for a Genesis City scene, since players reach it through several realms.
* **Signer**: requests sent from players' clients carry the signer `decentraland-kernel-scene`, for every scene and smart wearable. Checking it only rules out requests that don't come from a scene running on a player's client.
* **Body**: the signature covers the body only through `metadata.hashPayload`, the SHA-256 hex hash of the body. When `hashPayload` is present and not empty, compare it with the hash of the body you received and refuse a mismatch. The mobile client sends no `hashPayload`, so don't require it. For calls that change state, add a single-use value (a nonce) to the body, or make the call safe to repeat.
* **Time**: refuse expired timestamps, and also timestamps more than a few seconds in the future. Remember the signatures you have already accepted, so the same request can't be sent twice.
* **Guests**: the mobile client always sends `isGuest: false`, so don't rely on it to tell guests apart.

When your scene builds the headers itself with `getHeaders()` for a POST request, pass the same `init` (method and body) that you send. Without it, the headers are signed for a GET request with no body.

```ts
import { getHeaders } from '~system/SignedFetch'

executeTask(async () => {
	const body = JSON.stringify({ action: 'claim' })
	// Sign for the same method and body that you send
	const { headers } = await getHeaders({
		url: 'https://example.com/api/claim',
		init: { method: 'POST', body, headers: {} },
	})
	await fetch('https://example.com/api/claim', {
		method: 'POST',
		headers: { ...headers, 'Content-Type': 'application/json' },
		body,
	})
})
```

Before you enforce these checks, run them in log-only mode for at least one real publish, on desktop and mobile, and log what they would refuse. If a secret or setting your backend needs is missing, refuse every request instead of treating everyone as verified.

## Request timeout

If an HTTP request takes too long to be responded, it fails so that other requests can be sent. For `fetch()`, the default timeout threshold is of 30 seconds, but you can assign a different value on each request by configuring the `timeout` property. The value of `timeout` is expressed in milliseconds.

```ts
fetch('https://some-url.com', { timeout: 1000 })
```

## Use WebSockets

You can also send and obtain data from a WebSocket server, as long as this server uses a secured connection with _wss_.

```ts
var socket = new WebSocket('url')

socket.onmessage = function (event) {
	console.log('WebSocket message received:', event)
}
```

The basic syntax to use WebSockets is the same as in a browser. See the documentation from [Mozilla Web API](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket) for details on how to catch and send messages over WebSockets.

{% hint style="warning" %}
**📔 Note**: The desktop client supports only part of the browser's WebSocket:

* Handle events with `onopen`, `onmessage`, `onerror` and `onclose`. There is no `addEventListener()`.
* The second argument of `new WebSocket(url, protocols)` is ignored.
* The `onclose` event doesn't include a `code` or a `reason`. If your scene needs to know why the server closed the connection, make the server send a message before it closes.
{% endhint %}

{% hint style="info" %}
**💡 Tip**: One library that simplifies the use of websocket connections and has been proven to work very well with Decentraland is [Colyseus](https://colyseus.io/). Several other websocket libraries aren't compatible with the Decentraland SDK.

It builds a layer of abstraction on top of the websocket connections that makes reacting to changes and storing a consistent game state remotely in the server super easy. You can see it in action in these examples:

* [Cube Jumper](https://github.com/decentraland-scenes/cube-jumper-colyesus-sdk7)
* [Space Traitor](https://github.com/decentraland-scenes/Space-Traitor)
* [AI NPC](https://github.com/decentraland-scenes/inworld-ai-sdk7)
{% endhint %}

## Debugging network requests

You can debug network requests by opening Debug Panel.

To open the Debug Panel, you can click the ![](../../images/debug-icon.webp) icon on the top-right corner. Then select the **Web Requests** tab and click **Open Chrome Devtools**.

This will open a new Chrome window with the Network tab open.

See [Debug in preview](../debugging/debug-in-preview.md#web-requests) for more details.
