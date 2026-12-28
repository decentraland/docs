---
description: >-
  Which computers and phones your players use, the minimum phone specs, where
  to get the mobile app, and what to plan for.
---

# Player Devices

Players visit the same scene from computers and from phones. You publish once, and your scene is available in the desktop client and in the mobile app for iOS and Android. Plan for both from the start, so your scene looks great and plays well with a keyboard and with touch controls.

![Decentraland mobile app in Genesis City](../../.gitbook/assets/mobile-app-screenshot.webp)

{% embed url="https://www.youtube.com/watch?v=FBr2gye3qh8" %}

## Get the mobile app

* [Download for iOS (App Store)](https://apps.apple.com/app/decentraland/id6478403840?utm_source=docs&utm_medium=internal&utm_content=ios)
* [Download for Android (Google Play)](https://play.google.com/store/apps/details?id=org.decentraland.godotexplorer&pcampaignid=web_share&utm_source=docs&utm_medium=internal&utm_content=android)

## Phone requirements

The following specs apply to the Decentraland mobile app. For computers, see [Decentraland 101](../../../player/faqs/decentraland-101.md).

{% hint style="info" %}
Mobile hardware targets below are accurate as of April 2026 and may shift as the app evolves.
{% endhint %}

### Android

| | Minimum Required | Recommended Settings |
| ------ | -------------------------------- | ---------------------------- |
| OS | Android 12 | Android 13 or newer |
| Device | Samsung Galaxy A53 or equivalent | Samsung Galaxy A54 or better |
| RAM | 4 GB | 6 GB or more |

### iOS

| | Minimum Required | Recommended Settings |
| ------ | ------------------------ | -------------------- |
| OS | iOS 18 | iOS 18 or newer |
| Device | iPhone 13 / SE (3rd Gen) | iPhone 14 or newer |

## What to plan for

Most scenes work on a phone without changes. These are the things to look at while you build:

* **Your UI**: keep it clear of the touch controls and big enough to tap. See [Fit every screen](../develop/safe-area.md).
* **Your controls**: only three buttons show on a phone by default. See [Clicks, taps and buttons](../../sdk7/interactivity/button-events/click-events.md#on-phones).
* **Your content**: phones have less memory, so a heavy scene may run poorly or run out of memory. See [Mobile limits](../../sdk7/optimizing/scene-limitations.md#mobile-limits).
* **Features**: a few aren't available yet in the mobile app. See [Feature support](missing-features.md).

To do something different on each device, [detect it from code](../develop/detect-platform.md). To test on your own phone, see [Preview on a phone](../../sdk7/getting-started/preview-scene.md#preview-on-a-phone). Before you publish, go through the [phone checklist](../../scene-editor/publish/publish-scene.md#check-your-scene-on-a-phone).

## Example scenes

These open-source scenes were built by Decentraland teams to work well on phones. Use them as a reference for structure, input handling, and performance patterns.

* [Dead Surge](../../tutorials/examples/published-games/dead-surge.md): multiplayer zombie shooter.
* [Cozy Farm](../../tutorials/examples/published-games/cozy-farm.md): farming simulator.
* [Kick Off](../../tutorials/examples/published-games/kick-off.md): World Cup prediction game.
* [Raft Game](../../tutorials/examples/published-games/raft-game.md): single-player survival game.
* [Venetian Hunt](../../tutorials/examples/published-games/venetian-hunt.md): multiplayer prop hunt.
* [Tower of Madness](../../tutorials/examples/published-games/tower-of-madness.md): multiplayer parkour.
