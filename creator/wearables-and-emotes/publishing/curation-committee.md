---
description: A description and discussion of the Wearables Curation Committee
---

# Curation Committee

The Curation Committee is a group of individuals elected by the DAO who are responsible for reviewing and approving wearables and emotes submitted by the Decentraland community. Before a collection reaches the committee, the Builder runs an [automatic review](automatic-review.md) that measures its technical rules. Each member's address is registered in the Committee contract on Polygon, and any member can approve a collection or request fixes on their own. The committee also includes an automated approver, which approves only the collections that pass the automatic review.

The approval criteria used by the committee when reviewing wearables is outlined in [Publishing Wearables](publishing-collections.md), the criteria for publishing emotes is outlined in [Emotes overview](../emotes/README.md)

The current members of this committee are:

* Fabeeo Breen, 3D Artist and independent wearable creator
* AndreusAs, 3D Artist and independent wearable creator
* Kristian, 3D Artist and wearable creator from Dappcraft

## Why Does Decentraland Need a Curation Committee?

Wearables, emotes and other assets are a critical aspect of the avatar creation and customization experience. With the addition of the Editor, any member of the community can create their own wearables and emotes to share with other users.

However, wearables and emotes in Decentraland still need to be moderated in order to prevent spam, abuse, duplicated content, and copyright infringements (as per Decentraland’s [Content Policy](https://decentraland.org/content), [Terms of Use](https://decentraland.org/terms), and [Code of Ethics](https://decentraland.org/ethics)).

Wearables and emotes within the Decentraland ecosystem must also meet several technical requirements, otherwise they may not render correctly or they may adversely affect other wearables equipped at the same time. The [automatic review](automatic-review.md) measures those requirements on every collection except [Linked Wearables](../wearables/linked-wearables.md). The committee then:

* Reviews the collections that pass the automatic review but aren't approved automatically, such as smart wearables or items the automatic review left for a person to judge (see [Publishing Collections](publishing-collections.md#4-curator-review)). The curator checks what the automatic review can't judge: copies, the use of someone else's intellectual property and the [Content Policy](https://decentraland.org/content), and weighs the warnings.
* Reviews the collections that a creator sends with **Request curator review**, when the creator thinks that the automatic review flagged an item by mistake.
* Reviews the collections that the automatic review can't check, such as [Linked Wearables](../wearables/linked-wearables.md).

A curator who requests fixes selects the reasons and can write a message to the creator. The creator answers in the **Activity** of the collection.
