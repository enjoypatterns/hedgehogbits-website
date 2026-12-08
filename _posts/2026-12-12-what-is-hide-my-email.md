---
title: "What is Hide My Email? How it works on iPhone and its limits"
description: >-
  Hide My Email gives each site a random address that forwards to your real inbox.
  How to use it on iPhone, who gets it, what it hides and what it doesn't.
tags: [privacy, how-to, iphone]
image:
  path: /assets/blog/hide-my-email-post-boxes-forwarding-home-social.jpg
  width: 1200
  height: 630
  alt: "Illustration of a woman opening one of a wall of teal and sand post boxes, as envelopes follow a dotted line along a winding path to a small house."
---

Every shop, newsletter and app wants your email address. Give out the same one everywhere, and it ends up in marketing lists, data breaches and spam you can never quite stop.

Apple's **Hide My Email** gives each of them a different address instead, one that forwards to your real inbox. It works well, but it hides less than the name suggests.

<figure>
  <img src="{{ '/assets/blog/hide-my-email-post-boxes-forwarding-home.webp' | relative_url }}" width="1376" height="768" alt="Illustration of a smiling woman opening one of twelve post boxes with teal and sand doors. A dotted line carries envelopes from the boxes along a winding path to a small house with a lit window.">
</figure>

## The short version

Hide My Email creates random addresses that forward to your personal inbox, so a website or app doesn't learn your real one. It comes with iCloud+, and you can use it in Safari, Mail, Apple Pay and supported apps. It hides your address, not your name, your location or what you do once you sign up.

## How Hide My Email works

Each address is random and unique to you. Mail sent to it is forwarded to your iCloud Mail address or another address on your Apple Account. When you reply, Apple says, "your personal email address remains private": the email appears to come from the random address ([Apple's iCloud guide](https://support.apple.com/en-gb/guide/icloud/what-you-can-do-with-icloud-and-hide-my-email-mme38e1602db/icloud)).

It's like a PO box for each company you deal with. They write to the box, the post reaches you, and they never learn your street.

You can create as many addresses as you need, and give each a label so you remember where you used it. If you use each address for just one company, spam arriving at it tells you who shared or leaked it.

### Who gets it?

Anyone with an iCloud+ subscription, or in a Family Sharing group where someone has one. It needs iOS 15 or later ([Apple](https://support.apple.com/en-gb/guide/icloud/mm9d9012c9e8/icloud)).

Sign in with Apple also offers Hide My Email when you create an account with an app or website, and Apple doesn't list iCloud+ as a requirement there. Those addresses end in @privaterelay.appleid.com or @private.icloud.com, and only that app or website can use them to reach you ([Apple Support](https://support.apple.com/en-gb/105078)).

## How to use Hide My Email on iPhone

- **In Safari:** tap an email field on a website, then tap **Hide My Email** above the keyboard and **Continue**.
- **In apps:** in supported apps, tap the email field and then **Hide My Email** above the keyboard (iOS 16 or later).
- **In Mail:** write a new email, tap the **From** field, tap it again, then tap **Hide My Email**. You can only send to one recipient at a time this way.
- **With Apple Pay:** when an app or website asks for your email on the payment sheet, tap **Contact**, then **Hide My Email** (iOS 17 or later).
- **In Settings:** go to **Settings**, tap your name, then **iCloud → Hide My Email → Create New Address**. Copy the address to use anywhere.

To reply from a hidden address, just reply to the email in Mail. Tap the **From** field to check which address the recipient sees ([Apple's Mail guide](https://support.apple.com/en-gb/guide/iphone/iphf277f837e/ios)).

## Turning an address off

In **Settings → [your name] → iCloud → Hide My Email**, tap an address, then **Deactivate Email Address**. It stops forwarding mail to you ([Apple's iPhone guide](https://support.apple.com/en-gb/guide/iphone/create-and-manage-hide-my-email-addresses-iphcb02e76f7/ios)). You can reactivate it later, or delete it.

Before you deactivate one, check you didn't use it to sign in somewhere. If you did, that account's password reset emails won't reach you either.

## What Hide My Email doesn't hide

### Your name, and what you do there

It hides your address only. If you give a site your name, phone number or delivery address, it has those as usual, and can link them to the hidden address. It still sees what you do once you've signed in, and its privacy policy still decides what it shares.

### Where you are, and what you open

It doesn't hide your internet address (your *IP address*) when you browse; that's [iCloud Private Relay]({{ site.baseurl }}{% post_url 2026-12-08-what-is-icloud-private-relay %}). And emails sent to a hidden address can still contain tracking pixels; [Mail Privacy Protection]({{ site.baseurl }}{% post_url 2026-12-09-can-emails-track-you %}) deals with those.

### Your email from Apple

Apple passes the mail on, so it's not hidden from Apple. Apple says it doesn't read or process the content of these emails, "except to perform standard spam filtering", and deletes them from its relay servers once delivered, "usually within seconds" ([Apple Support](https://support.apple.com/en-gb/105078)).

## Related

- [Can emails track you? Mail Privacy Protection on iPhone]({{ site.baseurl }}{% post_url 2026-12-09-can-emails-track-you %})
- [iCloud Private Relay: what it hides and what it doesn't]({{ site.baseurl }}{% post_url 2026-12-08-what-is-icloud-private-relay %})
- [Is iCloud encrypted? What Apple can and can't see]({{ site.baseurl }}{% post_url 2026-12-06-is-icloud-encrypted %})
