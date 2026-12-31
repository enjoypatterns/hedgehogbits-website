---
title: "What is a passkey? How passkeys work on iPhone"
description: >-
  A passkey replaces a password with Face ID and a private key the website never sees.
  How passkeys work on iPhone, why they're safer, and what to watch for.
tags: [privacy, how-to, iphone]
image:
  path: /assets/blog/passkeys-one-key-for-each-door-social.jpg
  width: 1200
  height: 630
  alt: "Illustration of a hand holding up a ring of differently shaped teal, sand and cream keys in front of a row of small doors, each with its own lock."
---

More and more websites and apps now offer to "create a passkey" when you sign in. It sounds like another password to remember, but it's the opposite: there's nothing to remember or type.

A passkey signs you in with Face ID, Touch ID or your passcode, and it's much harder to steal than a password. It isn't magic, though, and it changes what you need to protect.

<figure>
  <img src="{{ '/assets/blog/passkeys-one-key-for-each-door.webp' | relative_url }}" width="1344" height="756" alt="Illustration of a hand holding up a key ring with five keys, each a different shape and colour. Behind it stands a row of small, different doors, each with its own keyhole.">
</figure>

## The short version

A passkey is a sign-in key that your iPhone creates for one website or app and keeps in iCloud Keychain. You unlock it with Face ID, Touch ID or your passcode. The website only ever holds a public half that's useless to a thief, so passkeys can't be leaked in a data breach the way passwords are, and they're much harder to phish.

## How a passkey works

When you create a passkey, your iPhone makes a matching pair of keys for that one account. Apple explains that one is public and "stored on the server", while the other is private and "is what is needed to actually sign in". The website never learns the private key ([Apple Support](https://support.apple.com/en-gb/102195)).

Think of a padlock and its key. You give the website the padlock, which it can show to anyone without harm. When you sign in, your iPhone proves it holds the key that opens it, without ever handing the key over.

## Why passkeys are safer than passwords

- **Nothing worth stealing on the server.** If a website's database leaks, the public key is "not a secret". A leaked password, by contrast, can be tried on your other accounts.
- **Harder to phish.** Your iPhone and browser only use a passkey with the service it was made for ([passkeys.dev](https://passkeys.dev/docs/intro/what-are-passkeys/)), so a fake sign-in page can't trick you into handing it over.
- **Always strong.** Your iPhone generates each one, so there's no weak or reused passkey.

## How to create a passkey on iPhone

You need iCloud Keychain and two-factor authentication turned on. Then:

1. Sign in to a website or app as usual, and open its account or security settings. For a new account, start signing up.
2. When you see the option to save a passkey, tap **Continue**.

If there's no passkey option, the site doesn't support them yet. The steps vary from site to site ([Apple's iPhone guide](https://support.apple.com/en-gb/guide/iphone/iphf538ea8d0/ios)). Your passkeys appear in the **Passwords** app, alongside any password for the same account.

### Signing in

Tap the account name field, choose your account from the suggestion above the keyboard, then use Face ID or Touch ID. Without either, you enter your iPhone passcode.

### On someone else's computer

On a library or friend's computer, choose **Passkey from nearby device** or a similar option. It shows a QR code: scan it with your iPhone camera, and the passkey on your iPhone completes the sign-in.

## What if you lose your iPhone?

Your passkeys sync through iCloud Keychain to your other Apple devices signed in to the same Apple Account. Apple says iCloud Keychain is end-to-end encrypted, with keys "not known to Apple", and that passkeys can be recovered "even if the user loses all their devices". To recover them on a new device, you need your Apple Account password, a code sent to your phone number, and the passcode of one of your old devices. For more on what Apple can see, see [is iCloud encrypted?]({{ site.baseurl }}{% post_url 2026-12-06-is-icloud-encrypted %})

Apple also suggests setting up an *account recovery contact*: someone you trust who can help you back in if you forget your Apple Account password or passcode.

## What to watch for

### Your passcode now protects your accounts

Your passcode can unlock your passkeys. So anyone who knows it and has your iPhone could sign in to your accounts as you. Keep your passcode to yourself, and turn on [Stolen Device Protection]({{ site.baseurl }}{% post_url 2026-11-30-stolen-device-protection-on-iphone %}), which requires Face ID or Touch ID for passwords and passkeys away from familiar places.{% include post-link.html slug="is-the-iphone-passwords-app-safe" prefix=" For who else can get in, see " text="is the iPhone Passwords app safe?" suffix="" %}

### Your old password may still work

Adding a passkey doesn't always remove the password from your account. If it's still there, it can still be guessed or phished, so keep it strong. Our free [password checker]({{ '/tools/password-checker/' | relative_url }}) shows whether it's appeared in a data breach.

### If you've shared a passkey

If you shared a passkey with someone you no longer trust, create a new one in the site's account settings. To remove an old one from your iPhone, open **Passwords → Passkeys**, tap the account, then **Edit → Delete**.

## Related

- [Stolen Device Protection on iPhone: what it does and doesn't]({{ site.baseurl }}{% post_url 2026-11-30-stolen-device-protection-on-iphone %})
- [Is iCloud encrypted? What Apple can and can't see]({{ site.baseurl }}{% post_url 2026-12-06-is-icloud-encrypted %})
- [Can someone spy on my iPhone? What to check]({{ site.baseurl }}{% post_url 2026-12-03-can-someone-spy-on-my-iphone %})
