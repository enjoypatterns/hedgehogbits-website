---
title: "How to share photos privately with family on iPhone"
description: >-
  Share photos privately from your iPhone with a shared album, a Shared Library or an
  encrypted folder: who can get in, who can delete, and what Apple can open.
tags: [privacy, how-to, iphone]
image:
  path: /assets/blog/sharing-a-family-photo-album-with-grandparents-social.jpg
  width: 1200
  height: 630
  alt: "Illustration of two grandparents at a kitchen table looking through a family photo album, with a younger woman standing beside them."
---

You want the grandparents to see the photos from the school play. You don't want a link to them going round the whole family chat, and on to whoever they forward it to.

iPhone has more than one way to share photos privately with family. They differ in who can get in, who can delete things and whether Apple holds a key. Shared Albums also changed a lot in iOS 27, so older guides may describe settings you no longer have.

<figure>
  <img src="{{ '/assets/blog/sharing-a-family-photo-album-with-grandparents.webp' | relative_url }}" width="1344" height="756" alt="Illustration of two grandparents at a kitchen table looking through a family photo album, its teal ribbon untied, while a younger woman stands beside them. Through the window behind, people walk past in the distance.">
</figure>

## The short version

For an event or a few relatives, make a **Shared Album** and choose **People You Choose**, not **Anyone with the Link**. For a household building one collection together, use the **iCloud Shared Photo Library**, where everyone can edit and delete everything. For photos that even Apple shouldn't be able to open, you need *end-to-end encryption*, which means only the people sharing hold the keys. Shared Albums don't have it.

| | Who can get in | Who can delete photos | Does Apple hold a key? |
|---|---|---|---|
| **Shared Album** | People you choose, or anyone with the link | You, anyone you let manage it, and whoever added the photo | Yes |
| **Shared Photo Library** | Up to five people you invite | Everyone in it | Yes, unless everyone uses Advanced Data Protection |
| **Hedgehog Bits family folder** | Apple Accounts you invite | You, and whoever added the photo | No |

## Sending one or two photos

You don't need an album for a single picture. Photos sent over iMessage (the blue bubbles) are encrypted "so that no one but the sender and receiver(s) can access them" ([Apple](https://www.apple.com/uk/legal/privacy/data/en/messages/)). Copies kept in iCloud are a separate matter, covered in [is iCloud encrypted?]({{ site.baseurl }}{% post_url 2026-12-06-is-icloud-encrypted %})

## How to share photos privately in a Shared Album

### On iOS 27

1. In **Photos**, tap **Collections**, then **Shared Albums**, then the **Add** button.
2. Name the album and add your photos.
3. Tap **Sharing Options** and select **People You Choose**.
4. For a one-off event, turn on **Make Album Temporary**. The album is deleted after 30 days.
5. Tap **Done**, then invite people.

These albums need iCloud Photos turned on, keep photos at full size and count towards your iCloud storage. Temporary albums don't need iCloud Photos and don't use your storage.

If you turn on **Access Requests**, anyone who gets hold of the link can ask to join, and you approve or decline each one ([Apple's guide](https://support.apple.com/en-gb/guide/iphone/iph3d2676c9/ios)). Relatives without an iPhone can join on the web.

People you invite can add photos of their own unless you change it. Tap **Manage Shared Album**, then a name, and choose **Can View and Comment** if you only want them to look. **Can Manage Album and Photos** lets someone invite others and delete anyone's photos, so give that one out sparingly ([Apple Support](https://support.apple.com/en-gb/149096)).

### On iOS 26, and for older albums

You invite people by name, email address or phone number. Check one setting on albums you made years ago: open the album, tap the **More** button, then **Shared Album Details**. If **Public Website** is on, the photos are on a web page "that anyone can see" ([Apple Support](https://support.apple.com/en-gb/108314)).

## When to use the Shared Photo Library

A Shared Library is one joint library for up to six people, including you. To set it up, go to **Settings → Apps → Photos** and tap **Shared Library**.

It's a bigger step than an album:

- Photos you add **move out of your own library** into the shared one.
- A photo anyone deletes goes to Recently Deleted, where only the person who added it can remove it for good.
- The camera can add photos by itself when you're near the others, or at home, if you turn that on. Check **Sharing from Camera** in the same settings.
- Anyone who leaves can take a copy of everything, not just what they added. If you delete the library, everyone who has been in it for more than seven days gets a full copy too.

So it suits people you expect to share a home with for years, more than a new flatmate ([Apple Support](https://support.apple.com/en-gb/118229)).

## What Apple can open

With iCloud's default settings, Apple holds the keys to your photos. [Advanced Data Protection]({{ site.baseurl }}{% post_url 2026-12-06-is-icloud-encrypted %}) changes that for your own library, and for a Shared Library if every member has turned it on. Shared Albums don't support it: Apple says their content "is not end-to-end encrypted, even when Advanced Data Protection is enabled" ([Apple Support](https://support.apple.com/en-gb/102651)).

That's fine for a birthday party. For a scan of a passport, or photos of your children you'd rather keep between two people, a [family folder in Hedgehog Bits]({{ '/features/' | relative_url }}#family-folders) is encrypted on your iPhone before it reaches iCloud, and the key travels in the invite, not through iCloud. Everyone in it needs the app. Making a folder needs Hedgehog Bits Plus, and joining one is free.

## Before you share

**Check the location.** A photo can carry the coordinates of where it was taken, and Apple says the people you share it with "may be able to access the location metadata and learn where it was taken" ([Apple's guide](https://support.apple.com/en-gb/guide/personal-safety/ips0d7a5df82/web)). For photos taken at home, [remove the location]({{ site.baseurl }}{% post_url 2026-12-21-remove-location-from-photos-on-iphone %}) first.

**Assume it can be saved.** Anyone who can see a photo can save it or take a screenshot. Removing someone from an album, or deleting it, doesn't touch the copies they've kept.

**Look at who's still in there.** [Safety Check]({{ site.baseurl }}{% post_url 2026-12-17-how-to-use-safety-check-on-iphone %}) lists the people you share albums and libraries with, so you can find the ones you'd forgotten.

## Related

- [How to remove location from a photo on iPhone]({{ site.baseurl }}{% post_url 2026-12-21-remove-location-from-photos-on-iphone %})
- [Where hidden photos on iPhone actually go]({{ site.baseurl }}{% post_url 2026-11-12-where-hidden-photos-on-iphone-actually-go %})
- [Are deleted photos really gone on iPhone?]({{ site.baseurl }}{% post_url 2026-12-11-are-deleted-photos-really-gone %})
