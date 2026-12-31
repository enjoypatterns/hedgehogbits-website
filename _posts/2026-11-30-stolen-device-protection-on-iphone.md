---
title: "Stolen Device Protection on iPhone: what it does and doesn't"
description: >-
  Stolen Device Protection makes it much harder for a thief who knows your iPhone
  passcode to take over your Apple Account. What it locks, what it doesn't, how.
tags: [privacy, how-to, iphone]
image:
  path: /assets/blog/stolen-device-protection-iphone-social.jpg
  width: 1200
  height: 630
  alt: "Illustration of a phone in an open teal case on a café table, its clasp shaped like a smiling face, beside a sand-coloured hourglass."
---

Most people think of a stolen phone as a lost phone: annoying, expensive, but locked. The bigger risk is a thief who has also seen you type your passcode, perhaps over your shoulder. Without extra protection, the passcode alone is enough to see the passwords saved on the phone, change your Apple Account password and lock you out of your own account.

Stolen Device Protection is Apple's answer to that. It's worth turning on, as long as you know where it stops.

<figure>
  <img src="{{ '/assets/blog/stolen-device-protection-iphone.webp' | relative_url }}" width="1376" height="768" alt="Illustration of a phone standing in an open teal case on a café table. The case's clasp is shaped like a smiling face, and a sand-coloured hourglass stands beside it, half run through.">
</figure>

## The short version

When your iPhone is away from places it knows, Stolen Device Protection asks for **your face or fingerprint** instead of the passcode for sensitive actions. For the most serious changes it adds **a one-hour wait**. A thief with your passcode can still unlock the phone and look through it.

## What it does

Apple's [guide to Stolen Device Protection](https://support.apple.com/en-us/120340) sets out two kinds of protection. Both apply when the phone is away from *familiar locations*: places like your home and work, which your iPhone learns from where you usually use it.

### Face ID or Touch ID, with no passcode fallback

Some actions need Face ID or Touch ID, and the passcode won't do instead. They include:

- using passwords and passkeys saved in Apple's Passwords app (*iCloud Keychain*);
- using payment cards saved in Safari;
- erasing the iPhone from its own Settings;
- turning off Lost Mode;
- opening an app you've locked;
- setting up a new device from this one, or moving an eSIM.

Apple Pay is an exception: you can still pay with the passcode.{% include post-link.html slug="is-the-iphone-passwords-app-safe" prefix=" For more on the Passwords app, see " text="who can open your saved passwords" suffix="." %}

{% include post-link.html slug="what-is-a-passkey" prefix="New to passkeys? See " text="what a passkey is and how it works on iPhone" suffix="." %}

### A security delay for the biggest changes

Some changes need Face ID or Touch ID, then **an hour's wait**, then Face ID or Touch ID again. That hour gives you time to mark the phone as lost with Find My. They include:

- changing your Apple Account password, or signing out of it;
- changing your account's security settings, such as trusted devices or a Recovery Key;
- changing the passcode, or adding or removing a face or fingerprint;
- resetting all settings;
- turning off Stolen Device Protection itself.

Find My can't be turned off at all while Stolen Device Protection is on.

## What it doesn't do

### It doesn't hide what's on the phone

Anyone with your passcode can still unlock the phone and open Photos, Messages, Mail and any app you haven't locked. {% include post-link.html slug="how-to-lock-an-app-on-iphone" prefix="See " text="how to lock an app on iPhone" suffix=" for what a lock covers. " %}For things that must stay private, use a vault with its own password. Hedgehog Bits, for example, doesn't open with the device passcode, so a thief who knows the passcode still can't open the vault.

### It doesn't help at home, by default

At familiar locations, the passcode works as it always has. That matters if the person you're worried about lives with you or knows your passcode: see [keeping private files private on a shared phone]({{ site.baseurl }}{% post_url 2026-11-16-private-files-on-a-shared-phone %}). You can choose **Always** under **Require Security Delay** to make the rules apply everywhere, at the cost of the same checks and waits at home, including the hour's wait to turn it off.

### It can't be switched on once the phone is gone

Apple says it must be turned on **before** the phone is lost or stolen.

## How to turn it on

You need iOS 17.3 or later, two-factor authentication on your Apple Account, a passcode, Face ID or Touch ID, Find My and **Significant Locations** (in **Settings → Privacy & Security → Location Services → System Services**).

1. Open **Settings → Face ID & Passcode** (or **Touch ID & Passcode**) and enter your passcode.
2. Scroll down to **Stolen Device Protection** and turn it on.

It may already be on: some iPhones turn it on by default.

## Things to know before you rely on it

- **There's no passcode fallback.** If Face ID or Touch ID doesn't recognise you, the protected actions wait until you're back somewhere familiar, and not even then if you chose **Always**.
- **Turn it off before you sell or give away the phone**, as Apple advises. Do it at home to avoid the delay. See [selling or trading in your iPhone]({{ site.baseurl }}{% post_url 2026-11-22-selling-or-trading-in-your-iphone %}).
- **Repairs may need Find My off**, which means turning this off first. Do it at home, before you go. Our [repair checklist]({{ site.baseurl }}{% post_url 2026-11-20-before-you-hand-in-your-iphone-for-repair %}) covers the rest.
- **Your passcode still matters.** It still unlocks the phone, so use at least six digits, avoid anything guessable like a birthday, and shield the screen when you type it in public. Our [password checker]({{ '/tools/password-checker/' | relative_url }}) explains why six digits is usually enough on an iPhone.

## Related

- [Travelling with private files on your iPhone]({{ site.baseurl }}{% post_url 2026-11-24-travelling-with-private-files %})
- [Before you hand in your iPhone for repair]({{ site.baseurl }}{% post_url 2026-11-20-before-you-hand-in-your-iphone-for-repair %})
- [Keeping private files private on a shared phone]({{ site.baseurl }}{% post_url 2026-11-16-private-files-on-a-shared-phone %})
