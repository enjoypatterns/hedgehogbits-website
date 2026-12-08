---
title: "Can emails track you? Mail Privacy Protection on iPhone"
description: >-
  Many emails tell the sender when you opened them and roughly where you were. How
  Mail Privacy Protection on iPhone stops that, and what it can't stop.
tags: [privacy, how-to, iphone]
image:
  path: /assets/blog/email-tracking-letterbox-social.jpg
  width: 1200
  height: 630
  alt: "Illustration of a teal letterbox on a cream wall framed by climbing leaves, with envelopes sliding in through its flap."
---

Most people assume that opening an email is private: the sender sent it, and what you do with it is your business. Often it isn't. Newsletters, shops and some individuals can find out whether you opened their message, when, and roughly where you were.

iPhone has a setting that stops most of this. It takes a minute to check, and its limits are worth knowing.

<figure>
  <img src="{{ '/assets/blog/email-tracking-letterbox.webp' | relative_url }}" width="1376" height="768" alt="Illustration of a teal letterbox on a cream wall, framed by a climbing plant. Two envelopes slide in through its open flap.">
</figure>

## The short version

Many emails contain an invisible image that reports back when it loads. Turn on **Protect Mail Activity** in **Settings → Apps → Mail → Privacy Protection**, and senders can't tell whether you opened their email or see your internet address. It doesn't cover links you tap or files you open.

## How an email can track you

Emails can include pictures that load from the sender's server when you open the message. A *tracking pixel* is one of these: a tiny, invisible image that's there only to be loaded. When it loads, the sender's server learns that you opened the email, when, and your internet address (your *IP address*), which gives away roughly where you are.

It's like a letter that rings a bell at the sender's office when you unfold it. Apple describes Mail Privacy Protection as stopping "senders from using invisible pixels to collect information" about you ([Apple Newsroom](https://www.apple.com/newsroom/2021/06/apple-advances-its-privacy-leadership-with-ios-15-ipados-15-macos-monterey-and-watchos-8/)).

## What Mail Privacy Protection hides

According to [Apple's guide](https://support.apple.com/guide/iphone/use-mail-privacy-protection-iphf084865c7/ios), it:

- **hides your IP address**, so senders "can't link it to your other online activity or determine your exact location";
- **hides whether you opened the email**: it "prevents senders from seeing if you've opened the email message they sent you."

It's built into Apple's Mail app, and Apple doesn't list iCloud+ as a requirement, unlike [Private Relay]({{ site.baseurl }}{% post_url 2026-12-08-what-is-icloud-private-relay %}) and Hide My Email.

## How to turn it on

1. Go to **Settings → Apps → Mail** (on older versions, **Settings → Mail**).
2. Tap **Privacy Protection**, then turn on **Protect Mail Activity**.

Apple notes that it needs **Limit IP Address Tracking** on for your Wi-Fi network. To check, go to **Settings → Wi-Fi** and tap the info button next to your network.

## What it doesn't stop

### Links you tap

Apple says Mail Privacy Protection "does not extend to links". A link in an email can carry a code that tells the sender exactly who tapped it, and once you tap it, the website sees you as usual.

Since 2023, Apple's *Link Tracking Protection* removes the extra tracking information that some websites add to links shared in Mail and Messages ([Apple Newsroom](https://www.apple.com/newsroom/2023/06/apple-announces-powerful-new-privacy-and-security-features/)). That helps, but a link can still be unique to you in ways that can't be removed. If you don't want a sender to know you were interested, don't tap.

### Files you open

Attachments such as PDFs aren't covered either. A file can also carry information of its own, such as when and where a photo was taken. Our [photo metadata remover]({{ '/tools/photo-metadata-remover/' | relative_url }}) shows what a photo gives away before you send it.

### Other email apps

The setting applies to Apple's Mail app. If you read your email in another app, such as Gmail or Outlook, check that app's own settings for loading images.{% include post-link.html slug="what-is-meta-muse" prefix=" If you've connected your inbox to an AI agent, see " text="what Meta Muse collects" suffix="." %}

### What you tell them

If you reply, or sign in to the sender's website, they know it's you. Mail Privacy Protection hides the signals, not the conversation.

## Hide My Email

If you'd rather a company didn't have your real address at all, iCloud+ includes **Hide My Email**. Go to **Settings**, tap your name, then **iCloud → Hide My Email → Create New Address**. Mail sent to the new address is forwarded to your inbox. If it starts getting spam, tap the address, then **Deactivate Email Address**, and it stops forwarding ([Apple's guide](https://support.apple.com/guide/iphone/create-and-manage-hide-my-email-addresses-iphcb02e76f7/ios)).{% include post-link.html slug="what-is-hide-my-email" prefix=" More on " text="how Hide My Email works and its limits" suffix="." %}

## Related

- [iCloud Private Relay: what it hides and what it doesn't]({{ site.baseurl }}{% post_url 2026-12-08-what-is-icloud-private-relay %})
- [Safari vs Chrome vs Firefox: which browser is most private?]({{ site.baseurl }}{% post_url 2026-11-28-which-browser-is-most-private %})
- [What your screenshots give away, and how to share safely]({{ site.baseurl }}{% post_url 2026-11-27-what-your-screenshots-give-away %})
