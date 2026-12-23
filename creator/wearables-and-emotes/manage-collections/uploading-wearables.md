---
description: Guidelines to Upload Wearables to the Editor
---

# Uploading Wearables

Once you export your wearable, you’ll have to upload it to the builder. This document will cover the process of uploading wearables.

## Uploading Your File

Remember that you need to create a collection before you can upload your file. If you don’t know how to do that, check [Creating a Collection](https://docs.decentraland.org/creator/wearables-and-emotes/manage-collections/creating-a-collection). To upload your wearable, just drag and drop the file on the _**New Item**_ window or browse your computer. It will automatically detect if the file is an emote or wearable. **Remember that each item can be up to 3 MB, or 9 MB for a skin**.

![](<../../images/wearables-and-emotes/uploading-emotes/01_new_item.webp>)

When you upload the file, you will be asked to select a body shape, enter a name and define the rarity and the category. You can also add the thumbnail for the wearable.

{% hint style="info" %}
**The Builder checks every item you upload.** It measures the file against the limits in [Creating Wearables](../wearables/creating-wearables.md#building-3d-models-for-wearables) and shows you what it found. An **error** has to be fixed before the item can be published. A **warning** doesn't stop you: a curator from the [Curation Committee](../publishing/curation-committee.md) decides. For the full list of checks, see [Automatic review](../publishing/automatic-review.md).
{% endhint %}

The name can have up to 32 characters and can't include the ":" character.

### **Body Shape**

To ensure that your wearables can be worn by the intended avatars, you need to upload separate GLB files for each body shape. If you have two separate versions of the wearable, one for male and one for female, you can add one of the representations during the upload process and then add the other later using the editor. If your wearable is meant to be unisex, make sure to upload a single GLB file that is designed to fit both male and female versions.

![](../../images/wearables-and-emotes/uploading-wearables/03_body_shape.webp)

### **Rarity**

Select the Rarity of your item.

![](../../images/wearables-and-emotes/uploading-wearables/04_rarity.webp)

| Rarity    | Number of Items |
| --------- | --------------- |
| Unique    | 1               |
| Mythic    | 10              |
| Exotic    | 50              |
| Legendary | 100             |
| Epic      | 1,000           |
| Rare      | 5,000           |
| Uncommon  | 10,000          |
| Common    | 100,000         |

### **Category**

Wearables are organized into different categories, depending on what part of an avatar they modify. Select the appropriate category for your item.

![](../../images/wearables-and-emotes/uploading-wearables/05_category.webp)

### **Custom Thumbnails**

You can add your own custom thumbnail by clicking on the camera icon and browsing your computer. **The thumbnail must be a square .png file with a transparent background, up to 1024x1024px and 1 MB.**

* A thumbnail that isn't a .png, or that is larger than 1024x1024px or 1 MB, is an error.
* A thumbnail that isn't square, or that doesn't have a transparent background, gets a warning.
* The thumbnail has to show the item that players will get, with the same shape, colors and textures. After you publish, the Builder compares the thumbnail with renders of the item, and a thumbnail that doesn't match gets a warning.
* A thumbnail or a texture with a QR code that can be scanned is an error: the page it leads to can change after the review.

![](<../../images/wearables-and-emotes/uploading-wearables/06_thumbnail.webp>)

{% hint style="warning" %}
⚠️ Having a good render of your wearable is crucial in making it more appealing to potential users in the marketplace. **It's important to avoid adding any graphics other than the wearable itself, such as accessories or effects that aren't part of the item, because this may cause the curation committee to reject it.**

<img src="../../images/wearables-and-emotes/uploading-wearables/07_thumbnail.webp" alt="" data-size="original">
{% endhint %}

### **Spring Bones**

If your wearable contains bones with `springbone` in their name, the Builder will automatically detect them and display a **Spring Bones** configuration panel. From this panel you can adjust physics parameters like stiffness, gravity, and drag for each spring bone chain. A wearable should have no more than 12 spring bones: more than that gets a warning. The values of each parameter must stay inside the ranges that the panel allows. See [Spring Bones](../wearables/spring-bones.md) for details on how to set up spring bones in your model.

### **Properties**

Below the thumbnail you're going to find the properties of your wearable, number of triangles of your model, number of materials and textures.

![](<../../images/wearables-and-emotes/uploading-wearables/08_properties.webp>)

## **Uploading Mouth, Eyes and Eyebrows**

The mouth, eyes and eyebrows category have a different behaviour in the editor because these are just .png files. To upload these just drag and drop the png file as a square, transparent image of 1024x1024 pixels or less (256x256 pixels is usually enough). Mouth is going to be automatically tinted by skin color, same for the eyebrows tinted by the hair color.

{% hint style="warning" %}
If you want the asset to be masked, so a part of the mouth or eyebrows is not affected by the tinting, upload a zip file with both the png and the mask files. Remeber that the mask file should have a suffix "\\\_mask" in order to work.
{% endhint %}

![](<../../images/media/mouth-wearable.webp>)

After that uploading your wearables you will end up with a screen like this, that shows the items in your collection.

![](<../../images/wearables-and-emotes/uploading-wearables/11_list_wearables.webp>)

## **Setting the Price of Your Wearables**

Once you publish your collection and it gets approved, you can then enable the sales on your collection.

![](../../images/wearables-and-emotes/uploading-wearables/25_enable_sales.webp)

You can set the price of your wearable by clicking on _**Put up for sale**_. This can all be edited anytime, so don’t worry if you want to change it later on. Prices are set in MANA. Remember that when you mint wearables, they are minted directly on Matic/Polygon. When a user purchases your item, the transaction will be conducted in Matic/Polygon MANA.

You could also _**Make it Free**_, which means that the price will be set as 0 MANA and the beneficiary address will be null. Know that making it free (primary sale) does not prevent it from being sold at any price as a secondary sale.

Don’t forget to set the beneficiary address, which is the one that will receive the MANA from your sales. You can use any Ethereum address you like. To automatically fill in the address you are logged in with, click _**I’m the Beneficiary.**_

![](<../../images/wearables-and-emotes/uploading-wearables/12_set_price.webp>)

Put the item up for sale and you will be back to the list of wearables in your collection. When you click on the item, you will get its general info. Click on the button _**Preview**_ to see it on the editor.

![](<../../images/wearables-and-emotes/uploading-wearables/13_click_item.webp>)

## The Editor

Once you click on _**Preview**_, you will have the editor open. You can edit all the info of your wearable, as well as add new ones, such as description, tags and overrides. This also where you add other body shape representation to your wearable.

![](<../../images/wearables-and-emotes/uploading-wearables/14_editor.webp>)

## **Description**

This is a brief statement describing your item that will be displayed in the marketplace. It can have up to 64 characters and can't include the ":" character.

## **Overrides**

Overrides determine which Wearable categories or avatar body parts your item will hide. For instance, a hat with attached hair might need to hide the _Hair_ category. A deep-sea diver helmet may require hiding head accessories like earrings, eyewear, tiaras, etc., which wouldn’t be visible. Multiple options can be selected for each override.

* **Hidden base body parts**: This refers to core avatar parts like the _head_ and _hands_. For example, if you’re creating a **Handwear** item such as a robot mechanic hand, you’ll likely need to hide _hands_ to prevent overlap and clipping.
* **Hidden wearable categories**: This includes other Wearable categories. You can hide multiple categories. For more details on each category and how items interact, refer to [**Creating Wearables**](https://docs.decentraland.org/creator/wearables/creating-wearables/).

{% hint style="warning" %}
Note: The overrides you select will be the suggested default settings for your Wearable. However, users can customize which Wearables are hidden or showing from the Backpack.
{% endhint %}

The Builder checks that the overrides match the model:

* **An item can't hide its own category.** That entry does nothing, and the item gets a warning.
* **Only hide the head if the item replaces it.** An item that hides the _head_ has to enclose it, like a helmet or a full mask. A hat or a top-head item that hides the head leaves the avatar headless, and gets an error.
* **Only hide the hands if the item models both hands.** Otherwise the avatar's arms end at the wrist, and the item gets an error.
* **Long garments should hide the lower body.** A dress, coat or jumpsuit made as an upper body that reaches the lower legs should hide the _lower body_ category. Otherwise the pants or skirt that the player wears poke through it, and the item gets a warning.
* **Skins should hide every accessory.** A skin replaces the whole avatar, but a mask, eyewear, earring, tiara, top-head item, hat or helmet that the player also wears is still drawn on top of it. Under **Hidden wearable categories**, select all of those categories. A skin that doesn't hide them gets a warning.

Hiding other categories also changes the triangle budget of the item. See [Tris, materials and texture limitations](../wearables/creating-wearables.md#tris-materials-and-texture-limitations).

## **Tags**

Tags are simply descriptive words that users can use when searching or filtering for items. These are relevant to competitions or events! An item can have up to 20 tags.

## **VRM Export Permission**

When this property is enabled, it will allow owners of your item to include it in VRM Avatar Exports so they can show it off outside of Decentraland.

## **Outline**

The Outline toggle controls whether your wearable is compatible with Decentraland's outline rendering system (used in Medium/High quality settings). By default, this is enabled for all new wearables.

You should disable this option if your wearable:

* Has manually created outlines in the model
* Uses inverted normals
* Shows visual artifacts when the outline effect is applied

Most wearables work fine with the default setting (enabled). Only disable this if you notice outline-related visual issues with your wearable. Once you disable the outline, you will need to save the changes by clicking on _**Save**_.

![](../../images/wearables-and-emotes/uploading-wearables/26_outline.webp)

## **Adding Another Representation**

If your wearable has a different representation for male and female you will need to upload another file. So far, you only have one uploaded. In the example, it was the female version of the Krampus Sweater. To add the other representation, click on the three dots (_…_) at the top right, next to _**Properties**_ and select _**Add male/female**_ representation. In the example below, we needed the male version.

![](../../images/wearables-and-emotes/uploading-wearables/15_add_variation.webp)

Once you click on it, you will get the Add Male/Female representation window, drag and drop the other representation file to upload it. Once uploaded, another window will show up the wearable and if everything is ok, just click on Save.

For upper body and lower body wearables, the Builder compares both representations: they should sit on their bodies in the same way. If one is much higher, lower or bigger than the other, the item gets a warning.

![](../../images/wearables-and-emotes/uploading-wearables/16_add_male_representation_01.webp) ![](../../images/wearables-and-emotes/uploading-wearables/17_add_male_representation_02.webp)

## **Preview**

To preview your wearable, hover your mouse over the wearable icon on the top left and click on the eye symbol.

![](../../images/wearables-and-emotes/uploading-wearables/18_preview_wearables_03.webp)

By clicking on the icon at the lower left you will be able to edit the avatar. This is pretty useful if you have a male and female version of your wearable, so make sure to check how both versions look like in editor, testing different emotes to identify if there are any skinning issues and mixing other wearables to see how it matches with different clothes. When you’re done editing your wearable, click on _**Save**_.

![](<../../images/wearables-and-emotes/uploading-wearables/19_edit_avatar_wearable_03.webp>)

## **Testing in World**

Even after testing the wearable in the editor, it’s important to check how it’s actually going to look like and behave in Decentraland. To test it in world, go to the Collections tab. Select the desired collection and click the button _**See in World**_.

![](<../../images/wearables-and-emotes/uploading-wearables/20_test_in_world_01.webp>)

After clicking the following pop up is going to appear. Selecting _**Empty Parcels**_ will teleport you to a place without too much content, which will load faster. Selecting _**Genesis Plaza**_ will take you to the main plaza.

![](<../../images/wearables-and-emotes/uploading-wearables/23_see_in_world.webp>)

Once you select See in world, a new tab will open on your browser, and you will get this message.

![](../../images/wearables-and-emotes/uploading-emotes/13_emote_preview.webp)

Click on _**TRUST PEER-TESTING.DECENTRALAND.ORG**_ and a pop-up will show up. Simply click on Open Decentraland. To test your wearable, go to the backpack and equip it.

![](../../images/wearables-and-emotes/uploading-wearables/28_wearable_world.webp)

## **Before Publishing**

Make sure to set the price properly, add a nice description and double check if all the information and settings are right. If you’ve filled all the information necessary you will see _**Done**_ as the status of your item.
