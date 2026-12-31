---
title: "Is the iPhone Passwords app safe? What your passcode opens"
description: >-
  Is the iPhone Passwords app safe? Even Apple can't read what's in it, but anyone who
  knows your passcode may be able to. How to check who else can get in.
tags: [privacy, how-to, iphone]
image:
  path: /assets/blog/child-watching-a-parent-type-a-phone-passcode-social.jpg
  width: 1200
  height: 630
  alt: "Illustration of a parent on a sofa typing on a phone while a child leans over the back of the sofa to watch."
---

Your bank, your email and a shop you used once in 2019 can all end up in the same app. Since iOS 18 that app is called Passwords, and it opens with a glance at your phone.

So is the iPhone Passwords app safe enough for all of that? Apple's side of it is strong. The part to think about is who else knows your passcode.

<figure>
  <img src="{{ '/assets/blog/child-watching-a-parent-type-a-phone-passcode.webp' | relative_url }}" width="1344" height="756" alt="Illustration of a parent on a sofa typing on a phone while a child leans over the back of the sofa to watch. On the side table is a small teal box with a key in its lock.">
</figure>

## The short version

For most people, yes. Your passwords are encrypted so that Apple can't read them, and the app warns you about weak or leaked ones. But it has no password of its own: someone holding your iPhone who knows your passcode can usually open it. Setting **Stolen Device Protection** to **Always** stops the passcode working there.

## Can Apple see your passwords?

No. Apple says what's stored in Passwords "is encrypted on your device and cannot be viewed by Apple" ([Apple](https://www.apple.com/uk/legal/privacy/data/en/passwords/)). When they sync to your iPad or Mac through iCloud Keychain, they're end-to-end encrypted, which isn't true of everything in iCloud. See [is iCloud encrypted?]({{ site.baseurl }}{% post_url 2026-12-06-is-icloud-encrypted %}) for the rest.

Someone who learns your Apple Account password doesn't get your saved ones with it. A new device has to be approved from one you already use, or with an old device's passcode ([Apple Support](https://support.apple.com/en-gb/109016)).

### What about the check for leaked passwords?

Passwords can warn you when one of yours turns up in a data leak. To do that it sends Apple "information calculated from your passwords", never the passwords themselves, and Apple says it doesn't store it. You can turn this off in **Settings → Apps → Passwords**, under **Detect Compromised Passwords**. For most people it's worth leaving on.

## Who can open it on your iPhone?

Anyone your iPhone accepts:

- **Someone who knows your passcode.** If Face ID doesn't recognise them, the passcode will do. That could be a partner, a child who types it in to play games, or a thief who watched you enter it.
- **Someone whose face or fingerprint is set up on it.** Look in **Settings → Face ID & Passcode** (or **Touch ID & Passcode**) for an alternate appearance or a fingerprint you don't recognise.
- **Someone using your Apple Account on their own device.** If you share an account and both sync Passwords & Keychain, you have the same passwords. [Private files on a shared phone]({{ site.baseurl }}{% post_url 2026-11-16-private-files-on-a-shared-phone %}) explains why separate accounts are better.

## How to stop your passcode opening it

[Stolen Device Protection]({{ site.baseurl }}{% post_url 2026-11-30-stolen-device-protection-on-iphone %}) makes saved passwords open only with Face ID or Touch ID. By default it does this only when you're away from familiar places, so it won't stop someone at home ([Apple Support](https://support.apple.com/en-gb/120340)). To use it everywhere:

1. Go to **Settings → Face ID & Passcode** and enter your passcode.
2. Tap **Stolen Device Protection** and turn it on, if it isn't already.
3. Under **Require Security Delay**, choose **Always**.

It has a cost. If Face ID stops recognising you, there's no passcode to fall back on, and changing your passcode or Apple Account password will involve an hour's wait wherever you are.

## What people in a shared group can do

You can share chosen passwords with a group, such as the family's streaming accounts. Everyone in it can change or delete what's there, and someone who joins later sees everything already shared.

A person who leaves loses access to what others shared, but they may remember or have copied it. Change any password that matters.

## Has the Passwords app had security problems?

One worth knowing about. When it launched with iOS 18, it fetched icons and opened password reset pages over an unencrypted connection. Researchers at Mysk showed that an attacker on the same Wi-Fi could have used this to send you to a fake page ([9to5Mac](https://9to5mac.com/2025/03/18/apples-passwords-app-was-vulnerable-to-phishing-attacks-for-nearly-three-months-after-launch/)).

Apple fixed it in iOS 18.2 in December 2024, and added it to its [security notes](https://support.apple.com/en-gb/121837) the following March. If your iPhone is up to date, you have the fix.

## When a different app makes sense

A password manager with its own master password suits you better if people around you know your passcode, or if you also use an Android phone. Apple's covers its own devices and Windows PCs.

Whichever you use, open its security check now and then. In Passwords, tap **Security** to see which ones are weak, reused or leaked, and start with your email, since that's where the reset links go. Our [password checker]({{ '/tools/password-checker/' | relative_url }}) can test one you're thinking of using.

Some things aren't really passwords: recovery codes, a scan of your passport, a private note. Hedgehog Bits won't fill in your logins, but it keeps [notes and files]({{ '/features/' | relative_url }}) encrypted under a password that isn't your passcode.

## Related

- [Stolen Device Protection on iPhone: what it does and doesn't]({{ site.baseurl }}{% post_url 2026-11-30-stolen-device-protection-on-iphone %})
- [What is a passkey? How passkeys work on iPhone]({{ site.baseurl }}{% post_url 2026-12-19-what-is-a-passkey %})
- [How to lock an app on iPhone, and what it doesn't hide]({{ site.baseurl }}{% post_url 2026-12-07-how-to-lock-an-app-on-iphone %})
