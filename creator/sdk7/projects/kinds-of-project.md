---
description: >-
  Choose where your scene lives: on LAND in Genesis City, in your own World, or
  with the player wherever they go. Learn how to get permission to publish.
---

# LAND or World

You don't need to own anything to build a scene. To let others visit it, you need permission to publish to parcels of LAND or to a World.

![](../../images/content-types.webp)

| | LAND | World |
| --- | --- | --- |
| **Where it is** | At fixed coordinates in Genesis City, the shared map | Its own separate space, reached with a link |
| **How players find it** | By link, by search, or by walking in from a neighboring scene | By link, or by search in Places |
| **What you need** | LAND that you own, rent, or have permission to use | A Decentraland NAME or an ENS domain |
| **Size** | The parcels you have, up to 100x100 | Up to 100x100 parcels, at no extra cost |
| **Storage** | 15 MB per parcel, 300 MB at most | A budget that depends on what you own. See [World storage budget](../../scene-editor/publish/manage-lands-and-worlds.md#world-storage-budget) |
| **Who can enter** | Anyone | Anyone, or only the players you allow |

If you only want to try things out, start with a World: it's the cheapest way to publish, and you can move the scene to LAND later.

## LAND

Genesis City is Decentraland's shared space: the large public map made up of LAND parcels.

Scenes that are published to Parcels can be found at specific coordinates inside Decentraland's open world.

These scenes are linked to LAND or Estate tokens. Each parcel takes up 16x16 meters. Multiple adjacent parcels can be used up by a single scene, these can be arranged into any shape, as long as the borders touch.

LAND tokens can be bought in the [Marketplace](https://decentraland.org/marketplace/lands). There's a limited supply of them, covering the map of Genesis City.

Scenes published to LAND are easier to discover, as players may run into them while visiting nearby content or exploring.

Scenes published to LAND can use up to 15 MB of space per each parcel in the scene. The more parcels, the more room available. This is to prevent overloading the player's CPU, since players may be experiencing many nearby scenes at the same time. See [size limitations](../optimizing/scene-limitations.md).

### How to get LAND

There are three ways to get permission to publish to LAND:

- **Rent LAND**: Purchase the right to deploy and keep your content on certain parcels for a fixed period of time. See [Rentals](https://docs.decentraland.org/player/marketplace/rentals/).
- **Buy land**: Buy land parcels, and publish your content for as long as you wish. See [marketplace](https://docs.decentraland.org/player/marketplace/marketplace/).
- **Get permissions from an owner**: Several land owners and districts manage large extensions of land and are willing to freely host content from others if it fits their theme and the kind of environment they want to create. Connect with them in the [Decentraland Discord server](https://dcl.gg/discord).

### How LAND permissions work

LAND tokens can manage permissions that allow the following different kinds of roles to deploy to a particular parcel or estate.

- **LAND owner**: The person that owns the token in their Ethereum wallet. This user can always deploy, assign other roles, or transfer the token (unless the land is currently rented by someone else).
- **LAND operator**: The operator is only able to deploy, as long as they hold this role. The operator's address is referenced by the token, without needing to own anything. The owner can assign and revoke operator permissions to any number of addresses. See [Give permissions](https://docs.decentraland.org/player/marketplace/land-manager/#give-permissions).

When renting a land, the tenant who pays for the rent gets to chose a single address that will hold a **LAND Operator** role for the duration of the rent (this can be their own address, or someone else's). While the rent is active, none of the original holders of roles can interfere with the content on that LAND or transfer the token.

## Decentraland Worlds

Decentraland Worlds are your own personal 3D space in the Decentraland ecosystem, separate from Genesis City's public map of LAND parcels.

A World can be kept private or shared with anyone with just a link. Able to host up to 100 concurrent users, you can use your World to:

- Host events
- Build new experiences
- Share a portfolio of scenes
- Test scenes before deploying them to Genesis City LAND

Scenes published to a World can be up to 100x100 parcels, like any other scene. The same [size limitations](../optimizing/scene-limitations.md) per parcel apply as in scenes published to LAND parcels, but you can add more parcels to your scene without any cost.

If it's a Multi-Scene WORLD, different Collaborators (addresses) can have publishing rights to specific parcels of the WORLD, defined by the World Owner (the address that claimed the World NAME). Also, access to a World can be **Public** or **Private**. More information in [Manage LANDs and Worlds](../../scene-editor/publish/manage-lands-and-worlds.md#manage-a-world).

### How to get a World

There are two ways to get a Decentraland World:

- **Get a Decentraland NAME (recommended).**  
  You can get your own Decentraland World by getting a [Decentraland NAME](https://builder.decentraland.org/names), which are NAME NFTs within the DCL ecosystem. A NAME costs 100 MANA and immediately gives you a World with that name. You can [buy a new NAME](https://decentraland.org/shop/items?category=names) as long as it's not claimed yet, or buy an existing one from a previous owner in the [Marketplace](https://decentraland.org/marketplace/names).

- **Buy an ENS domain.**  
  You can also get a World by buying an [ENS domain](https://ens.domains/), a decentralized name that can be used across both Web2 & 3. Worlds granted from ENS domains have a fixed maximum scene file size of 36 MB per World, regardless of your other Decentraland holdings. It's a good first step if you already own a domain.

Once you have a NAME or ENS domain, you can publish scenes to that World from the [Creator Hub](../../scene-editor/publish/publish-scene.md) or the [command line](../publishing/publishing.md#publishing-to-worlds).  
You can also let others publish to your Decentraland World. See [Manage LANDs and Worlds](../../scene-editor/publish/manage-lands-and-worlds.md#manage-a-world) to add collaborators or make a World private, and [Multi-Scene Worlds](../../scene-editor/publish/publish-scene.md#multi-scene-worlds) to publish several scenes in one World.

### World storage

The size limit of the scenes in your Worlds depends on the NAMEs, LAND and MANA you own, and is fixed for ENS domains. See [World storage budget](../../scene-editor/publish/manage-lands-and-worlds.md#world-storage-budget) for how it's calculated, and how to check what you have left.

### Differences from LAND scenes

Worlds offer several advantages over LAND scenes:

- No need to own LAND - add as many parcels as you want to your scene at no cost (up to 100x100)
- Access via link - players can visit your World directly via URL
- More storage capacity - especially for Decentraland NAME holders
- Access control - you can allow only certain players to access your World

## Global Scenes

Global scenes can transform the already existing landscape of Decentraland, adding layers of interactivity and gameplay. These are scenes that are not constrained to only run on certain parcels of LAND or certain Worlds. Players carry them with them wherever they go.

<!-- #### Portable Experiences

A portable experience is linked to a NAME token. NAME tokens can be bought in the [Marketplace](https://decentraland.org/marketplace/names/claim). You can claim any name you want as long as it's not claimed yet.

{% hint style="warning" %}
**📔 Note**: If a NAME token is assigned to a World, it can't also be used for a Portable Experience. Prior content will be overwritten.
{% endhint %}

Portable experiences can be activated as part of the interactive code of a scene (either in LAND or a World).

Players are prompted asking if they want to run this portable experience, and if they do they'll carry it with them wherever they go for the rest of their session. [Learn more](portable-experiences.md). -->

### Smart Wearables

Smart wearables are linked to Wearable tokens. These are sold as NFTs and purchased in the [Marketplace](https://decentraland.org/marketplace/browse?section=wearables&vendor=decentraland&page=1&sortBy=newest&status=on_sale).

Smart Wearables are activated whenever the player puts on the associated wearable item. They are turned off if the player takes off the item, or they can also turn off the global scene manually via the UI. Also, the scene that the player is standing in is able to suspend any Smart Wearables that are active in the scene.

- Learn everything about [Creating wearables](../../wearables-and-emotes/wearables/creating-wearables.md).
- Learn about [smart wearables](smart-wearables.md)

## Next steps

- [Publish your scene](../../scene-editor/publish/publish-scene.md) from the Creator Hub, or [from the command line](../publishing/publishing.md).
- [World configuration](scene-metadata.md#world-configuration): configure skybox, communication settings, and more.
- [Manage LANDs and Worlds](../../scene-editor/publish/manage-lands-and-worlds.md): manage collaborators, access and storage.
- [World FAQs](../../scene-editor/faq/README.md): common questions about Worlds.
