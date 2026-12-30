---
description: >-
  Let players buy a Wearable or Emote with Credits without leaving your scene,
  and reward them once the purchase goes through.
---

# Sell Wearables and Emotes in Your Scene

Your scene can open the Explorer's purchase confirmation for a Wearable or Emote, so players can buy it with Credits without leaving your experience. Your scene only passes the item's urn (its unique identifier). The Explorer looks up the price, shows the confirmation, and handles the payment. Your scene never sees a price, a balance or a transaction.

Use it for a shop counter, a vending machine, or a reward stand that sells the items from your own collections.

{% hint style="warning" %}
**📔 Note**: Not every Decentraland client supports in-scene purchases yet. Where they aren't available, nothing opens and the call answers `REJECTED_FEATURE_DISABLED`. In a local preview of your scene, the desktop client also answers `REJECTED_FEATURE_DISABLED`, so test it in the published scene.

The mobile app doesn't have this call at all: `openExplorerUi()` throws an error and `openExplorerUiAndWait()` rejects. Catch the error, or your "Buy" button does nothing for mobile players.

Always keep another way to get the item, such as a link to it in the [Marketplace](https://decentraland.org/marketplace). The examples below open that link when the confirmation can't open.
{% endhint %}

## Open the purchase confirmation

Call `openExplorerUi` with `EU_ITEM_PURCHASE` and the urn of the item, from inside a click handler:

```ts
// Open the purchase confirmation for one item when the player clicks a cube
import { openExplorerUi, openExternalUrl, OpenExplorerUiResult } from '~system/RestrictedActions'
import { engine, ExplorerUi, InputAction, MeshCollider, MeshRenderer, pointerEventsSystem, Transform } from '@dcl/sdk/ecs'
import { Vector3 } from '@dcl/sdk/math'

const ITEM_URN = 'urn:decentraland:matic:collections-v2:0x1234567890abcdef1234567890abcdef12345678:0'
// The same item in the Marketplace, for players whose client can't open the confirmation
const ITEM_LINK = 'https://decentraland.org/marketplace/contracts/0x1234567890abcdef1234567890abcdef12345678/items/0'

const shop = engine.addEntity()
Transform.create(shop, { position: Vector3.create(8, 1, 8) })
MeshRenderer.setBox(shop)
MeshCollider.setBox(shop)

pointerEventsSystem.onPointerDown(
  { entity: shop, opts: { button: InputAction.IA_POINTER, hoverText: 'Buy' } },
  async () => {
    try {
      const { openResult } = await openExplorerUi({
        ui: ExplorerUi.EU_ITEM_PURCHASE,
        itemPurchase: { urn: ITEM_URN }
      })
      // Already open, for example after a double click: nothing else to do
      if (openResult === OpenExplorerUiResult.OPENED || openResult === OpenExplorerUiResult.WAS_ALREADY_OPEN) return
    } catch (error) {
      // The mobile app doesn't have openExplorerUi, so the call throws
      console.log('Purchase confirmation not available:', error)
    }
    void openExternalUrl({ url: ITEM_LINK })
  }
)
```

The same rules apply as for every [Explorer panel](../interactivity/event-listeners.md#open-explorer-panels):

* The call must be a direct response to a player action, like a click. Never call it from `main()`, a timer, or after an `await`. See [Only a player action can open a panel](../interactivity/event-listeners.md#only-a-player-action-can-open-a-panel).
* The player must be standing inside your scene's parcels.
* Each confirmation uses up the player action that opened it. If the player closes it, they need to click again to see it again.

{% hint style="danger" %}
**Warning**: Purchases are real. A confirmed purchase spends the player's Credits and mints the item to their account.
{% endhint %}

## Reward the player after a purchase

To learn how the purchase ended, use `openExplorerUiAndWait()` and collect the `ItemPurchase` channel. The promise resolves once the player closes the confirmation:

```ts
// Open the purchase confirmation and react to the result
import { engine, InputAction, MeshCollider, MeshRenderer, pointerEventsSystem, Transform } from '@dcl/sdk/ecs'
import { Vector3 } from '@dcl/sdk/math'
import { ExplorerUi, ItemPurchase, openExplorerUiAndWait, OpenExplorerUiResult } from '@dcl/sdk/explorer-ui'
import { openExternalUrl } from '~system/RestrictedActions'

const ITEM_URN = 'urn:decentraland:matic:collections-v2:0x1234567890abcdef1234567890abcdef12345678:0'
// The same item in the Marketplace, for players whose client can't open the confirmation
const ITEM_LINK = 'https://decentraland.org/marketplace/contracts/0x1234567890abcdef1234567890abcdef12345678/items/0'

const shop = engine.addEntity()
Transform.create(shop, { position: Vector3.create(8, 1, 8) })
MeshRenderer.setBox(shop)
MeshCollider.setBox(shop)

pointerEventsSystem.onPointerDown(
  { entity: shop, opts: { button: InputAction.IA_POINTER, hoverText: 'Buy' } },
  async () => {
    let outcome
    try {
      // Call it first thing in the handler, never after another await
      outcome = await openExplorerUiAndWait(
        { ui: ExplorerUi.EU_ITEM_PURCHASE, itemPurchase: { urn: ITEM_URN } },
        { collect: [ItemPurchase], timeoutMs: 10 * 60 * 1000 }
      )
    } catch (error) {
      // Always happens on the mobile app, which can't open the confirmation
      console.log('Purchase confirmation not available:', error)
      void openExternalUrl({ url: ITEM_LINK })
      return
    }

    if (outcome.$case === 'notOpened') {
      // Already open, for example after a double click: leave that purchase alone
      if (outcome.openResult !== OpenExplorerUiResult.WAS_ALREADY_OPEN) {
        void openExternalUrl({ url: ITEM_LINK })
      }
      return
    }
    if (outcome.$case === 'timedOut') return

    const result = outcome.events.find((e) => e.channel === 'itemPurchase')
    if (result?.event.status?.$case === 'purchased') {
      console.log('Bought! Give the player their reward')
    }
  }
)
```

The Explorer reports the purchase result before it reports the confirmation as closed, so when the outcome is `closed`, `outcome.events` already holds the `itemPurchase` event. For the other outcomes (`notOpened`, `timedOut`) and the `timeoutMs` option, see [Wait until the player closes a panel](../interactivity/event-listeners.md#wait-until-the-player-closes-a-panel).

### Purchase statuses

Each purchase ends with one of three statuses:

* `purchased`: the player confirmed and the item was bought.
* `dismissed`: the player closed the confirmation. A purchase that was still being processed when the confirmation closed also reports `dismissed`, so don't treat it as proof that nothing was bought.
* `failed`: the purchase couldn't be completed. The Explorer doesn't say why, on purpose. A urn that doesn't name an item for sale also reports `failed`, without showing anything to the player.

## What you can sell

* Wearables and Emotes from a published collection. Their urn has the form `urn:decentraland:<matic|amoy>:collections-v2:<contract>:<itemId>`.
* The item must be on primary sale (sold by its creator) and payable with Credits. See [Selling Items](../../wearables-and-emotes/publishing/publishing-collections.md#selling-items).
* Use `matic` urns in production, and `amoy` urns when testing against the `.zone` environment.

## Read the result without the helper

If you call `openExplorerUi` directly, read the `ExplorerItemPurchaseResult` component on `engine.RootEntity`. Each entry has:

* `urn`: the item the purchase was for.
* `status`: `purchased`, `dismissed` or `failed`.
* `requestId`: the `requestId` you passed on the call. Pass 1 or higher to match each result to the call that caused it.
* `timestamp`: the scene tick when the purchase ended.

Like `ExplorerUiEventsResult`, it is a grow-only set: it keeps every past entry. Filter it by `timestamp`, or use `onChange()`. See [Observe when panels open or close](../interactivity/event-listeners.md#observe-when-panels-open-or-close) for how to read it.

{% hint style="info" %}
**💡 Tip**: See the [`79,-5-item-purchase`](https://github.com/decentraland/sdk7-test-scenes/tree/main/scenes/79,-5-item-purchase) test scene for a complete example, with a Wearable, an Emote and an invalid urn.
{% endhint %}

## Related pages

* [How to make money in Decentraland](../../earn/README.md): every way to earn from what you build.
* [Open the in-game shop](../interactivity/event-listeners.md#open-the-in-game-shop): send players to browse the whole Shop instead of buying one item.
* [Scene Blockchain Operations](scene-blockchain-operations.md): build your own transactions, for example to charge in MANA.
