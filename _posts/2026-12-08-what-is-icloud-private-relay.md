---
title: "iCloud Private Relay: what it hides and what it doesn't"
description: >-
  iCloud Private Relay hides your Safari browsing from your network and your
  address from websites. What it covers, what it doesn't, and the settings to check.
tags: [privacy, how-to, iphone]
image:
  path: /assets/blog/icloud-private-relay-two-envelopes-social.jpg
  width: 1200
  height: 630
  alt: "Illustration of one hand passing a sealed envelope to another across a wooden counter, with a smaller envelope tucked inside it."
---

If you pay for iCloud storage, you can use **iCloud Private Relay** in most countries. You may only have met it as a switch in Settings, or as a message that it isn't working on a particular Wi-Fi network.

It's often described as Apple's VPN. It isn't quite, and the difference decides what it can do for you.

<figure>
  <img src="{{ '/assets/blog/icloud-private-relay-two-envelopes.webp' | relative_url }}" width="1376" height="768" alt="Illustration of a hand in a teal sleeve passing a sand-coloured envelope to a hand in a cream sleeve across a wooden counter. A smaller envelope is tucked inside, and a phone, a pen and a plant sit on the counter.">
</figure>

## The short version

Private Relay sends your Safari browsing through two separate relays, so your Wi-Fi or mobile provider can't see which websites you visit, and the websites can't see your internet address. It covers Safari and a few other things, not everything on your phone. It doesn't make you anonymous, and some networks and websites block it.

## How it works

Think of a letter in two envelopes. The first courier knows where it came from but can't read the inner address. The second reads the inner address but never learns who sent it.

As [Apple explains](https://support.apple.com/en-us/102602), the first relay is run by Apple. It sees your internet address (your *IP address*), but the name of the website you want is encrypted. The second relay is run by a separate company. It reads the website's name, gives you a temporary address and connects you. So "no single party — not even Apple — can see both who you are and what sites you're visiting."

## What it hides

- **From your network:** whoever runs the Wi-Fi, and your mobile provider, can no longer see which websites you visit in Safari.
- **From websites:** they see a relay's address instead of yours. Apple says that address maps to your region, and may be shared with other Private Relay users in the same area ([Apple Developer](https://developer.apple.com/support/prepare-your-network-for-icloud-private-relay)).

Apple lists what it covers: browsing in Safari, apps' unencrypted web traffic, and your phone's *DNS lookups* (the step where it turns a website's name into an address).

## What it doesn't do

### It doesn't cover everything on your phone

Other browsers and most apps aren't relayed. Their name lookups are protected, but their connections go out as usual, so your network can still see which servers they talk to. A VPN can cover the whole phone; see [what a VPN does and doesn't do]({{ site.baseurl }}{% post_url 2026-11-26-what-a-vpn-does-and-does-not-do %}).

### It doesn't make you anonymous

If you sign in to a website, it knows it's you, whatever address it sees. Cookies and other tracking work as before, so Safari's own settings still matter: see [which browser is most private]({{ site.baseurl }}{% post_url 2026-11-28-which-browser-is-most-private %}).

### It doesn't hide your country

By default, websites still see roughly where you are, so they can show local content. You can't choose to appear in another country, as you can with many VPNs. And any app or website you've allowed to use Location Services can still ask your iPhone exactly where you are.

### It isn't available everywhere

Apple says Private Relay "isn't available in all countries or regions". If you travel somewhere it isn't, it turns itself off, and back on when you return.

## The settings to check

Go to **Settings**, tap your name, then **iCloud → Private Relay** ([Apple's guide](https://support.apple.com/guide/iphone/protect-web-browsing-with-icloud-private-relay-iph499d287c2/ios)). It's set separately on each of your devices.

- **IP Address Location:** **Maintain General Location** lets websites show local content. **Use Country and Time Zone** makes your location less specific.
- **Turn Off Until Tomorrow** pauses it, and it comes back on within 24 hours.
- **For one Wi-Fi network:** in **Settings → Wi-Fi**, tap the info button next to the network and turn off **Limit IP Address Tracking**. That turns Private Relay off for that network on all your devices signed in to the same Apple Account. Mobile data has the same switch in **Settings**, in the mobile data options for your SIM.
- **For one website:** in Safari, open the page menu and tap **Show IP Address**. It's temporary, and your network can then see that site too ([Apple Support](https://support.apple.com/kb/HT213548)).

### When a network or website blocks it

Some networks need to see or filter traffic, such as at work, at school or with parental controls. They can block Private Relay, and your iPhone tells you so you can turn it off for that network or use another one. Some websites also rely on your address, so they may ask for extra steps to sign in, or a puzzle to prove you're human. That's when **Show IP Address** helps.

## Hide My Email

iCloud+ also includes **Hide My Email**. When a website asks for your email address in Safari, tap **Hide My Email** above the keyboard to create a random address that forwards to your real one ([Apple's guide](https://support.apple.com/guide/iphone/use-hide-my-email-iphbb888fde2/ios)). If that address starts getting spam, you can delete it without changing your own.{% include post-link.html slug="what-is-hide-my-email" prefix=" For where it works and what it doesn't hide, see " text="what Hide My Email is" suffix="." %}{% include post-link.html slug="can-emails-track-you" prefix=" To stop emails tracking when you open them, see " text="Mail Privacy Protection on iPhone" suffix="." %}

## Related

- [VPNs: what they do and what they don't]({{ site.baseurl }}{% post_url 2026-11-26-what-a-vpn-does-and-does-not-do %})
- [Is iCloud encrypted? What Apple can and can't see]({{ site.baseurl }}{% post_url 2026-12-06-is-icloud-encrypted %})
- [Incognito mode: what it does and what it doesn't]({{ site.baseurl }}{% post_url 2026-11-10-what-incognito-mode-does-and-does-not-do %})
