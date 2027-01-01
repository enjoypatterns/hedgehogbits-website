---
title: "How to lock an app on iPhone, and what it doesn't hide"
description: >-
  Since iOS 18 you can lock any iPhone app behind Face ID, or hide it. How to do it,
  what stops showing elsewhere, and why your passcode can still open it.
tags: [privacy, how-to, iphone]
image:
  path: /assets/blog/locking-apps-before-handing-over-iphone-social.jpg
  width: 1200
  height: 630
  alt: "Illustration of two friends on a sofa, one handing the other a phone to show a photo, with small app tiles floating above it, one closed by a teal door."
---

You hand your phone to a friend to show them a photo, and you'd rather they didn't wander into your messages, your banking app or your notes. Since iOS 18, you don't need a third-party app for this: iPhone can lock any app behind Face ID, and hide the ones you'd rather nobody noticed.

It works well for that moment. It's worth knowing what it was built for, though, because it isn't the same as keeping something secret.

<figure>
  <img src="{{ '/assets/blog/locking-apps-before-handing-over-iphone.webp' | relative_url }}" width="1376" height="768" alt="Illustration of two friends on a sofa. One smiles as she hands the other a phone showing a photo, while small app tiles float above it and one of them is shut behind a teal door. A plant, mugs and a lamp sit in the background.">
</figure>

## The short version

Touch and hold an app, then tap **Require Face ID**. The app then needs your face, fingerprint or passcode to open, and its content stops showing in notification previews and search. Downloaded apps can also be hidden. But anyone who knows your passcode can open a locked app, unless Stolen Device Protection steps in.

## How to lock an app

1. On the Home Screen, touch and hold the app until the menu opens.
2. Tap **Require Face ID** (or **Require Touch ID**, or **Require Passcode**, depending on your iPhone).
3. Tap **Require Face ID** again to lock it.

To open it, tap it and use Face ID, Touch ID or your passcode. It locks again as soon as you quit it. To remove the lock, touch and hold the app and tap **Don't Require Face ID** ([Apple's guide](https://support.apple.com/guide/iphone/lock-or-hide-an-app-iph00f208d05/ios)).{% include post-link.html slug="how-to-use-guided-access-on-iphone" prefix=" If you're only lending the phone for a few minutes, it can be quicker to keep it in one app with " text="Guided Access" suffix="." %}

### What else a lock hides

Apple says information inside a locked app "won't appear in other locations—for example, in CarPlay, notification previews, search, Siri suggestions, or your call history." So a locked Messages app doesn't show the text of a new message on the Lock Screen, even if your other previews are on. For the rest of the Lock Screen, see [iPhone Lock Screen privacy]({{ site.baseurl }}{% post_url 2026-12-01-iphone-lock-screen-privacy %}).

## How to hide an app

In step 3 above, tap **Hide and Require Face ID** instead, then **Hide App**. The app leaves the Home Screen and moves to a **Hidden** folder at the bottom of the App Library, the last page when you swipe left. The folder needs Face ID, Touch ID or your passcode to open.

Only apps you downloaded from the App Store can be hidden. Apps that came with the iPhone can be locked, but not hidden.

### Where hidden apps still show

- **Settings → Apps → Hidden Apps** lists them.
- **Family Sharing:** for a teenager in a family group, a parent can still see in Screen Time that the app was downloaded and how long it's used.{% include post-link.html slug="what-can-family-sharing-see" prefix=" More on " text="what Family Sharing can see" suffix="." %} Children under 13 can't lock or hide apps (the ages vary by country).
- **Your other devices:** locking and hiding apply only to the iPhone where you set them. They don't sync with iCloud, so the same app on your iPad or Mac is unaffected.

## What it doesn't do

### It doesn't stop someone with your passcode

Face ID, Touch ID and the passcode all open a locked app. If a partner, child or thief knows your passcode, they can open your locked apps too. That's the main difference between a locked app and a password-protected one.

[Stolen Device Protection]({{ site.baseurl }}{% post_url 2026-11-30-stolen-device-protection-on-iphone %}) narrows the gap. With it on, a locked app opens only with Face ID or Touch ID when your iPhone is away from familiar places like home and work, with no passcode fallback ([Apple Support](https://support.apple.com/en-us/125690)). At home, the passcode still works, unless you set **Require Security Delay** to **Always**.

### It locks the app, not your files

A lock protects one app on one phone. Anything you've saved from it somewhere else, such as a photo from a chat that's now in Photos, is only as protected as that other place. The same data synced to iCloud can still be seen from your other devices or at iCloud.com. For photos in particular, see [where hidden photos on iPhone actually go]({{ site.baseurl }}{% post_url 2026-11-12-where-hidden-photos-on-iphone-actually-go %}).

### A hidden app isn't invisible

Hiding keeps an app off the Home Screen and out of search, which suits a casual glance. But someone who knows your passcode and where to look can open the Hidden folder or check the list in Settings. If the person you're worried about is close to you, [keeping private files private on a shared phone]({{ site.baseurl }}{% post_url 2026-11-16-private-files-on-a-shared-phone %}) covers what helps.

### It doesn't help you use an app less

If the person you want to keep out is you, your own face still opens the app. That takes a different kind of lock. Our other app, Nousoma (coming soon), is an [app blocker for iPhone](https://nousoma.app/app-blocker/) that asks for a short task before a distracting app opens.

## When you need more than a lock

For photos and documents that must stay private even from someone who knows your passcode, keep them somewhere with its own password. Hedgehog Bits, for example, doesn't open with the device passcode, and your files are encrypted with keys that only your own password unlocks. It looks like a set of brain games, too, which has its own [strengths and limits]({{ site.baseurl }}{% post_url 2026-11-02-what-a-disguise-can-and-cannot-do %}).

## Related

- [Can someone spy on my iPhone? What to check]({{ site.baseurl }}{% post_url 2026-12-03-can-someone-spy-on-my-iphone %})
- [Stolen Device Protection on iPhone: what it does and doesn't]({{ site.baseurl }}{% post_url 2026-11-30-stolen-device-protection-on-iphone %})
- [Keeping private files private on a shared phone]({{ site.baseurl }}{% post_url 2026-11-16-private-files-on-a-shared-phone %})
