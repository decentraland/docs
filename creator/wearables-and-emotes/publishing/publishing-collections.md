---
description: >-
  A description of the publication and approval process for Decentraland
  wearables
---

# Publishing Collections

For detailed instructions on how to submit your collections for approval before publication, see [how to create a collection](../manage-collections/creating-a-collection.md). This document explains how the approval process works when publishing wearables and emotes, what the Builder checks automatically, and what criteria is used by the Curation Committee when reviewing wearables. For detailed information on the Curation Committee, [start here](curation-committee.md).

## **The Publication Process**

A collection goes through up to three reviews before it is published: the Builder's checks before you pay, the automated review after you pay (see [Automatic Review](automatic-review.md)), and, when the automated review leaves something for a person to decide, a curator from the [Curation Committee](curation-committee.md). A collection that passes the automated review, with no errors, is approved automatically, even if it has warnings.

{% hint style="info" %}
[Linked Wearables](../wearables/linked-wearables.md) don't go through the automated review. They go straight to a curator.
{% endhint %}

### 1. Check your items

Open your collection in [**Decentraland Create**](https://decentraland.org/create). The Builder checks the 3D model, the animation and the thumbnail of every item you upload, and shows what it found below the preview of the item.

![](../../images/wearables-and-emotes/publishing-collections/review_upload_findings.webp)

In the collection, an item with errors is marked in red and an item with warnings is marked in yellow. Click the mark to see the **Validation results** of that item.

![](../../images/wearables-and-emotes/publishing-collections/review_items_marked.webp)

![](../../images/wearables-and-emotes/publishing-collections/review_validation_results.webp)

While an item is marked in red, the **Publish Collection** button is disabled. Fix the item, or remove it from the collection. See [Automatic Review](automatic-review.md) for every check and how to fix it.

The automated review checks up to 50 items at a time. A collection with more items goes to a curator instead.

### 2. Publish and pay

1. Click **Publish Collection**. The Builder checks your items again. If it finds warnings, it shows **A few things to review**. You can go back and fix them, or click **Continue anyway**. Warnings don't stop the collection from being approved.

   ![](../../images/wearables-and-emotes/publishing-collections/review_publish_warnings.webp)

2. Confirm the name of the collection and your email, and click **Confirm Details**. The name can't be changed after you pay.

   ![](../../images/wearables-and-emotes/publishing-collections/review_publish_details.webp)

3. Check the list of items and click **Confirm Items**.
4. Pay the [publication fee](#publication-fees) with Credits or MANA and click **Publish & Pay**.

{% hint style="warning" %}
The automated review runs **after** you pay, and it runs more checks than the Builder does before the payment: it renders each item on the avatar, reads every file and reviews the code of smart wearables. It can find errors that you have to fix before the collection moves on. The fee isn't refunded, but you don't pay again to send the fixed items for review.
{% endhint %}

### 3. Automated review

After the payment, the collection is **Under review** and the Builder shows **Reviewing collection**. The automated review takes about 5 minutes. While it runs, the items of the collection are read-only. You can close the message and come back later.

![](../../images/wearables-and-emotes/publishing-collections/review_under_review.webp)

The review ends in one of three ways:

| Result                         | What happens                                                                                                              |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| The review passed              | The collection is approved automatically and changes to **Published**, even if it has warnings. Some collections still go to a curator: see [Curator review](#4-curator-review). |
| The review found errors        | The collection changes to **Needs fixes**, and the items with errors are marked. See [Fixing a collection](#fixing-a-collection). |
| The review couldn't run        | Some items can't be checked automatically. The collection goes to a curator, and you don't need to do anything.           |

While a passing collection is being approved, which usually takes a few minutes, its items stay read-only.

### 4. Curator review

When the automated review passes, with no errors, the collection is approved automatically and changes to **Published**, even if it has warnings. You don't have to wait for a curator.

A collection that passes still goes to a curator instead of being approved automatically when:

* It has a smart wearable. When you change a published collection, only if you changed a smart wearable.
* It has an emote with sound or a social emote.
* An item got a warning that its thumbnail may not show the item, or that an image couldn't be checked for QR codes.
* You published changes after reaching the daily limit of automated reviews.
* The automated review left an item for a person to judge. That item keeps going to a curator until you change it.
* A curator requested fixes on it before. From then on, a curator decides until a curator approves it.
* The limit of automatic approvals for the whole platform in the last 24 hours has been reached.
* The automatic approval fails.
* You sent it with **Request curator review**.

[Linked Wearables](../wearables/linked-wearables.md) always go to a curator.

While it waits for a curator, the collection stays **Under review**.

A curator from the Curation Committee reviews these collections, and the ones that can't be checked automatically. This may take up to 48 hours. The curator weighs the warnings and checks what the automated review can't judge, such as copied content or the use of someone else's intellectual property. See the [Acceptance Criteria](#acceptance-criteria).

* If the curator approves the collection, it changes to **Published**, and you can start minting and selling its items. **Put on sale** and **Send items** become available.

  ![](../../images/wearables-and-emotes/publishing-collections/review_published.webp)

* If the curator requests fixes, the collection changes to **Needs fixes**. The curator selects the reasons and can write you a message.

  ![](../../images/wearables-and-emotes/publishing-collections/review_curator_requested_fixes.webp)

  Click **View feedback** to read the reasons the curator selected and the message they wrote. After you fix the items, click **Request review again**. The collection goes straight back to a curator, and you can tell them what you changed.

  ![](../../images/wearables-and-emotes/publishing-collections/review_curator_fixes_activity.webp)

### Fixing a collection

When the automated review finds errors, the Builder shows **Some items need your attention**, with the findings of each item. Each finding tells you what is wrong, where it is and how to fix it. See [Automatic Review](automatic-review.md) for the details of every check.

![](../../images/wearables-and-emotes/publishing-collections/review_needs_attention.webp)

The collection changes to **Needs fixes**. Click **View feedback** to see the findings again at any time.

![](../../images/wearables-and-emotes/publishing-collections/review_needs_fixes.webp)

Then do one of the following:

* **Fix the items and click Request review again.** Open the item in the editor, where the issues are listed, and use **Replace model** in the menu of the item to upload the corrected file. You can't remove an item from a collection once you have paid for it, so every item with errors has to be fixed. If the automated review requested the fixes, the **Request review again** button appears after you change an item. The automated review runs again, and the collection is approved automatically when it passes. If a curator requested the fixes, see [Curator review](#4-curator-review).

  ![](../../images/wearables-and-emotes/publishing-collections/review_editor_issues.webp)

  ![](../../images/wearables-and-emotes/publishing-collections/review_request_again.webp)

* **Click Request curator review** if you think that the automated review flagged an item by mistake. The collection goes to a curator as it is, and you can add a message for the curator. A curator review takes longer than the automated one: up to 48 hours.

  ![](../../images/wearables-and-emotes/publishing-collections/review_sent_to_curator.webp)

You don't pay the publication fee again.

### Automated reviews per day

You can run up to **5 automated reviews per day**, counting all your collections, including the reviews your collaborators request and the ones that run while a curator reviews your changes. The Builder shows how many you have used. The count resets at 00:00 UTC. When you reach the limit, wait until the next day or send the collection to a curator, without an automated review. Changes to a published collection go to a curator on their own. The Builder tells you how long you have to wait.

![](../../images/wearables-and-emotes/publishing-collections/review_daily_limit.webp)

After the automated review finds errors, it only runs again once you change an item: **Request review again** stays hidden while the files are the same ones that were reviewed.

### Activity and comments

Open the **More actions** menu of your collection and click **Activity** to see everything that happened to it: when you published it, the result of each automated review with its findings, and what the curators did. While the collection is under review or needs fixes, you can also write to the curators there, and they can write to you.

![](../../images/wearables-and-emotes/publishing-collections/review_activity.webp)

When a curator writes to you, the collection shows a notice with a **View comment** button that opens Activity.

![](../../images/wearables-and-emotes/publishing-collections/review_curator_comment.webp)

The comment is at the top of Activity, above the box where you can answer.

![](../../images/wearables-and-emotes/publishing-collections/review_curator_comment_activity.webp)

The Builder still creates a post for each collection in the [Decentraland Forum](https://forum.decentraland.org/). You can open it from the **More actions** menu of the collection.

### Changing a published collection

To change the items of a collection that is already published, edit them and click **Publish changes**. The automated review checks the items you changed, and the changes are approved automatically when it passes, except in the cases listed in [Curator review](#4-curator-review), where a curator approves them. Until then, players and buyers keep seeing the last approved version.

## **Publication Fees**

There is a required fee for publishing items. This fee was originally [voted in place by the Decentraland DAO](https://governance.decentraland.org/proposal/?id=50092c00-c315-11eb-ac84-1705d1ae4a66) to deter users from publishing an excessive number of wearables in an attempt to "spam" the wearables market.

On Sep 02, 2023 [a proposal](https://governance.decentraland.org/proposal/?id=98d74360-3eae-11ee-88e6-1fe6cb69ee51) set the publication fees to 100 USD per item, to be paid in Polygon MANA. On Jul 28, 2026 [a new proposal](https://decentraland.org/governance/proposal/?id=e2a13c58-d66d-412d-802f-83190d063636) lowered the publication fee to **25 USD per item**.

For a limited time, the Decentraland Foundation covers 20 USD, so **you pay only 5 USD per item**.

{% hint style="warning" %}
**📔 Note**: You can move MANA between Ethereum and Polygon using the [Account dApp](https://account.decentraland.org).
{% endhint %}

For example, if you publish a collection with two items and pay in MANA when the price of MANA is 0.25 USD, you will pay 40 MANA (5 USD for each item divided by the price of MANA in USD) regardless of the rarity (or how many NFTs can be minted) of those items.

The full fee, including the part covered by the Decentraland Foundation, is transferred to the Decentraland DAO treasury, where it is used to help fund the growth of the platform through grants and other initiatives voted on by the greater Decentraland community.

{% hint style="warning" %}
**📔 Note**: Currently, due to the time and resources required to review each collection submitted, **the publication fee is non-refundable**. If your collection is rejected, you will not get your payment back. If your collection is not immediately approved, the automated review or the Curation Committee will tell you what to fix, and you can send it for review again without paying a second time, but the final acceptance of your collection cannot be guaranteed.
{% endhint %}

## **Acceptance Criteria**

Following is an overview of the criteria used when determining a collection’s eligibility. Much of this criteria is based on Section 2 of Decentraland’s [Content Policy](https://decentraland.org/content/).

Specifically, wearables may not:

* Involve illegality, such as piracy, criminal activity, terrorism, or child pornography
* Infringe third party intellectual property rights
* Contain cruel or hateful imagery that could harm, harass, promote or condone violence against, or that is primarily intended to incite hatred of, animals, or individuals or groups based on race or ethnic origin, religion, nationality, disability, gender, age, veteran status, or sexual orientation/gender identity
* Contain content that is libelous, false, inaccurate, misleading, or invades another person's privacy
* Breach the Privacy Policy
* Contain any content that promotes or could be construed as primarily intending to evade the limitations described above

Please refer to the full Content Policy [here](https://decentraland.org/content/) for additional details and definitions. Any submissions that violate the above criteria will be rejected.

### What the automated review checks

The technical rules are measured by the Builder and by the automated review, so you know the result before a curator sees your collection:

* The number of triangles, materials and textures, the size of the textures and the size of the file.
* The dimensions of the wearable.
* The armature and the skin weights, including how the wearable deforms when the avatar moves.
* The categories that the wearable hides.
* The thumbnail.
* For emotes, the length, the animations, their names, the area the avatar moves in, the props and the sound.
* QR codes: a texture or thumbnail with a QR code that can be scanned is rejected, because the page it leads to can change after the review.
* For smart wearables, the files of the scene and what its code does.

See [Automatic Review](automatic-review.md) for the full list, and [Creating Wearables](../wearables/creating-wearables.md) and [Creating Emotes](../emotes/creating-emotes.md) for the limits.

### What a curator checks

A curator reviews what a measurement can't decide, and may request fixes for any of the following:

> * Wearables may not mimic or copy other wearables that have already been published.
> * Wearables may not contain duplicate items within a collection. (Each item within a collection must be unique.)
> * Wearables must preserve avatar UV mapping to ensure that user-selected skin tones can be rendered as expected.
> * Wearables with misleading categories may be rejected; for example, a hat that is categorized as a lower body item.
> * In the case of the hands category, the wearable can be a hand accessory (bracelets, watches, rings, etc.) or a full hand replacement. In all cases it must follow the avatar armature with proper skinning.
> * Wearables must follow the armature humanoid structure to ensure a good quality gameplay. In this sense, currently vehicles or pets are not allowed because these are not wearables by definition.
> * The warnings from the automated review, such as clipping, parts that stretch when the avatar moves, or a thumbnail that doesn't show the item.
> * Curators from the curators committee can submit collections but not approve their own. In this case, another curator from the committee needs to review it and approve it or request fixes.

## **Attributing Collaborators** [**#**](https://docs.decentraland.org/creator/wearables/wearables-editor-user-guide/#attributing-collaborators)

If you collaborated with other artists when creating your items, you can add attributions within the Wearables Editor. This can only be done after publishing a collection.

First, navigate to [**Decentraland Create**](https://decentraland.org/create) and select the **Collections** tab. Select the collection containing the items you want to add attributions to, click the **…** icon next to the **Send Items** button, and select **Collaborators**.

To add collaborators, simply enter their Ethereum address, and click **Add**. You can add as many collaborators as you want. To remove a collaborator, simply click **Remove** next to the collaborator’s address.

![](../../images/wearables-and-emotes/publishing-collections/add-collaborators.webp)

## **Selling Items**

After your collection is approved and changes to **Published**, its items can be sold to other users in the metaverse.

Items can be sold in **primary sales** and **secondary sales**.

* **Primary sales** are performed by the Decentraland Store’s smart contract. During a primary sale, the **item is minted automatically**, and it is sold for the price set by you in the Wearable Editor.
* **Secondary sales** are performed by the Decentraland Marketplace’s smart contract. These occur anytime a user sells an item in the Marketplace **after it has been minted** or **purchased in a primary sale**. Items can be sold for any price in a secondary sale.

To view items available to purchase in a primary and secondary sales, head to the [**Decentraland Marketplace!**](https://market.decentraland.org/)

## **Primary Sales**

Primary sales occur when one of your items is purchased for the first time. These sales are only performed by the Decentraland Store’s smart contract.

When a user makes a primary purchase of one of your items, the store **mints the item automatically**, transfers the item to the purchaser, and sends the MANA proceeds to the beneficiary address.

> Remember! You do not need to mint your items in order to sell them in primary sales!

To sell your items via primary sales, begin by navigating to [**Decentraland Create**](https://decentraland.org/create) and follow the next steps:

To enable Primary Sales, go to the **Collections** tab, select the one you want to enable and click the _**Put on sale**_ button on any of the items from the collection. If it's the first time you put an item from this collection on sale, you will be prompted to _**Enable sales**_. After confirmation, you can continue to the next step to set a price for your item.

![](../../images/wearables-and-emotes/uploading-wearables/25_enable_sales.webp)

Now you need to set the price and put each of your items for sale by clicking their **Put up for sale** button and set the price you want it to have. **When this is done, your item will be available to purchase within the Decentraland** [**Marketplace**](https://market.decentraland.org/)**.**

![](../../images/wearables-and-emotes/publishing-collections/put_item_for_sale.webp)

If the collection sales are enabled and the items price set, the Decentraland [Marketplace](https://market.decentraland.org/) will automatically mint one of your items whenever a user makes a primary purchase. This allows you to mint and sell all of your available items until the maximum supply is reached. If you want to save one or more of your items before listing them for sale, you need to manually mint an item to one of your own wallet addresses.

Any purchaser of one of your items is able to resell it at any time and at any price in Decentraland's [Marketplace](https://market.decentraland.org/).

**All Primary Sales in the Decentraland in-world store are subject to a 2.5% fee, which is transferred to the Decentraland DAO.**

If you sell an item through a primary sale, you will receive your MANA on Polygon. The proceeds of any items sold on Polygon will reside on the sidechain. If you want to transfer your MANA from the Polygon sidechain to the main Ethereum chain, you will have to pay a transaction fee. You can do so from the [Accounts](https://account.decentraland.org/) page. For more information on the Polygon sidechain, see [this blog post](https://decentraland.org/blog/announcements/polygon-mana/).

### **Disabling Primary Sales**

To unlist your items, click the **Remove from sale** button from the items you want to remove. This will only apply to primary sales for your items.

## **Secondary Sales**

Items can be sold in secondary sales at any time, and for any price, in the Decentraland Marketplace only after:

* They have been **minted**
* They have been **purchased in a Primary Sale**

In other words, anybody who owns an NFT for a wearable can sell it in the Decentraland Marketplace. There are royalties for wearables sold in secondary sales in Decentraland. Royalties goes to the item beneficiary.

## **Minting Wearables**

Minting is the process of creating the actual non-fungible tokens (NFTs) based on the items you’ve uploaded to the Wearables Editor.

All wearables in Decentraland are minted on the Polygon sidechain. This allows users to mint and transfer items without paying any gas fees (so long as these transactions are conducted solely on the Polygon sidechain).

As with selling items in primary sales, you will not be able to mint any items within a collection until the review process is complete. If your collection is still under review, you will see the tag **"Under review"** appended to your collection, or **"Needs fixes"** if you have to change something. After it has been reviewed and approved, the tag will change to **"Published"**, and you can begin minting your items manually.

### **How To Manually Mint Items**

To mint published items, open the collection containing the items you’d like to mint, and click **Mint Items**.

![](../../images/media/wearable-user-guide-images/minting-items-1.webp)

You will be shown a modal window containing a list of the items available along with the supply available for each. Remember, the supply is the total number of items you can mint. For example, if your supply reads 0/10, then you have used 0 out of your total supply of 10.

![](../../images/media/wearable-user-guide-images/minting-items-2.webp)

When minting, you must set the address that will receive the minted items and you must set the number of items you want to mint to that address. You cannot mint more items than are available in the supply available.

If you enter your own address, then the items that are minted will be transferred to your account.

You can “gift” items to anyone you like by entering their address instead of your own under Address.

Remember, these items are minted and transferred to the address entered for free. The price you set for items is only collected in primary sales.

{% hint style="warning" %}
⚠️ Note: You can currently only mint 50 items per transaction.
{% endhint %}

Are there any fees associated with minting items? No, items are minted on the Matic sidechain, thus removing any fees traditionally associated with minting NFTs on the main Ethereum blockchain.

### **Adding Minters to the Collection**

To add minters, simply enter their Ethereum address, and click **Add**. You can add as many minters as you want. To remove a minter, simply click **Remove** next to the minter’s address.

![](../../images/wearables-and-emotes/publishing-collections/add-minters.webp)

### **Collection Ownership Transfer**

In order to transfer the ownership of a Collection, you will need:

* The wallet address used to create the Collection
* The new wallet address you will transfer it to
* The contract of the collection

{% hint style="warning" %}
⚠️ Note: This applies only to Polygon Wearables.
{% endhint %}

Copy your collection address in [**Decentraland Create**](https://decentraland.org/create).

![](../../images/wearables-and-emotes/publishing-collections/copy-collection-address.webp)

Use this URL - `https://polygonscan.com/address/collection_address#writeContract` and replace `collection_address` with the collection contract.

1. Connect you wallet with the `connect to web3` button

![](../../images/wearables-and-emotes/publishing-collections/connect_wallet.webp)

2. Look for the contract method 23. `transferCreatorship`. Add in the input `_newCreator` the wallet for the new creator and click on `write` to send the transaction.

![](../../images/wearables-and-emotes/publishing-collections/ownership_transfer.webp)
