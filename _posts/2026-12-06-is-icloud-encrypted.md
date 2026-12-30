---
title: "Is iCloud encrypted? What Apple can and can't see"
description: >-
  Yes, but Apple holds the keys to much of it unless you turn on Advanced Data
  Protection. What's protected by default, what ADP adds, and what it costs you.
tags: [privacy, icloud, iphone]
image:
  path: /assets/blog/who-holds-the-keys-to-icloud-social.jpg
  width: 1200
  height: 630
  alt: "Illustration of a woman at home locking a small teal box on a bookshelf with a key, a soft cloud in the window behind her."
---

"Is iCloud encrypted?" has a simple answer and a more useful one. The simple answer is yes: everything you store in iCloud is encrypted. The useful answer depends on a different question: **who holds the keys?**

For much of your iCloud data, including photos and backups, Apple does, unless you change one setting.

<figure>
  <img src="{{ '/assets/blog/who-holds-the-keys-to-icloud.webp' | relative_url }}" width="1376" height="768" alt="Illustration of a woman in a bright living room turning a key in a small teal box on a bookshelf. Through the window behind her, a soft cloud drifts in a pale sky, and a phone and a mug sit on a side table.">
</figure>

## The short version

By default, Apple encrypts your iCloud data but keeps the keys for much of it, so it can help you get your data back. Some things, like your passwords and health data, are *end-to-end encrypted*: only your devices hold the keys. **Advanced Data Protection** extends that to most of the rest, including photos, notes and backups, but then Apple can't help you recover them.

## Standard Data Protection: the default

Think of a safe-deposit box. Your things are locked away, but the bank keeps a spare key. If you lose yours, it can still let you in.

That's how iCloud works by default. Apple's [iCloud data security overview](https://support.apple.com/en-us/102651) says your data is encrypted, "the encryption keys are secured in Apple data centers so we can help you with data recovery, and only certain data is end-to-end encrypted."

### What's end-to-end encrypted by default

Even without changing anything, these are end-to-end encrypted: passwords and Keychain, Health, Journal, Home data, payment information, Safari history, Screen Time, Siri information, Wi-Fi passwords and a few more.

**Messages in iCloud** are on that list too, with a catch. If iCloud Backup is on, your backup includes a copy of the Messages key, so your messages are only as protected as the backup. Advanced Data Protection, below, closes that gap.

### What isn't

Under the default, Apple holds the keys to your **iCloud Backup, Photos, iCloud Drive, Notes, Reminders, Voice Memos**, Safari bookmarks, Wallet passes and a few others. They're encrypted, but not end to end.

## Advanced Data Protection: only your devices have the key

**Advanced Data Protection** (*ADP*) is the same box without the bank's spare key. With it on, those categories become end-to-end encrypted too, 25 in all. Your backups, photos and notes can then only be unlocked on your trusted devices.

Some things don't change:

- **iCloud Mail, Contacts and Calendars** stay encrypted with Apple's keys, because they have to work with email and calendar systems that don't support end-to-end encryption.
- **Shared content**, such as Shared Albums, iWork collaboration and anything shared with "anyone with the link", isn't covered.
- **Some metadata**, such as file names and the names and dates of backups, stays encrypted with Apple's keys.

### What it costs you

- **No help from Apple if you get locked out.** As [Apple's guide](https://support.apple.com/en-us/108756) puts it, it "doesn't have the encryption keys needed to help you recover your end-to-end encrypted data." Before you can turn it on, you have to set up a *recovery contact* (someone you trust with an Apple device) or a *recovery key* (a 28-character code you keep safe).{% include post-link.html slug="what-is-a-legacy-contact-on-iphone" prefix=" A recovery contact isn't the same as a " text="Legacy Contact" suffix=", who can ask for your data after you die." %}
- **No iCloud.com by default.** Web access to your data is switched off. If you turn it back on, you approve temporary access from one of your trusted devices.
- **Every device must be up to date.** Each one signed in to your account needs at least iOS 16.2, macOS 13.1 or the equivalent, and you can only sign in on devices that meet that.

### In the UK

Since 2025, Apple has [stopped offering ADP to new users in the UK](https://support.apple.com/en-us/122234), and said existing UK users will need to turn it off to keep using iCloud. It's still available in other countries. Check Apple's page for the current position.

## How to turn it on

1. Update every device signed in to your account, and turn on two-factor authentication if it isn't already on.
2. Go to **Settings**, tap your name, then **iCloud → Advanced Data Protection**.
3. Tap **Turn On Advanced Data Protection**, and follow the steps to set up a recovery contact or recovery key.

### Should you?

If you'd rather nobody else, Apple included, could ever unlock your photos and backups, and you're confident about keeping a recovery key safe, it's worth it. If losing access to your data would be worse than Apple being able to unlock it, the default may suit you better.

Either way, you can protect particular files without changing iCloud at all. Hedgehog Bits, for example, encrypts files with your own password before anything leaves the phone, so even its [optional sync]({{ site.baseurl }}{% post_url 2026-11-23-sync-private-files-between-iphone-and-ipad %}) stores only encrypted data in iCloud, whatever your ADP setting.

## Related

- [Where hidden photos on iPhone actually go]({{ site.baseurl }}{% post_url 2026-11-12-where-hidden-photos-on-iphone-actually-go %})
- [Can someone spy on my iPhone? What to check]({{ site.baseurl }}{% post_url 2026-12-03-can-someone-spy-on-my-iphone %})
- [How Hedgehog Bits encrypts your files]({{ site.baseurl }}{% post_url 2026-10-24-how-hedgehog-bits-encrypts-your-files %})
