---
title: "VPNs: what they do and what they don't"
description: >-
  A VPN hides the websites you visit from your Wi-Fi or internet provider, and
  your location from websites. It doesn't make you anonymous. Here's what it does.
tags: [privacy, how-to, iphone]
image:
  path: /assets/blog/vpn-on-public-wifi-cafe-social.jpg
  width: 1200
  height: 630
  alt: "Illustration of a person in a café using a VPN on their phone, their connection protected by a locked tunnel out to the internet"
---

VPN apps are advertised everywhere, often with big promises: total privacy, complete anonymity, protection from hackers. A VPN is a useful tool, but it does one specific job. Knowing what that job is makes it much easier to decide whether you need one.

Here is how it works, in plain words.

<figure>
  <img src="{{ '/assets/blog/vpn-on-public-wifi-cafe.webp' | relative_url }}" width="1376" height="768" alt="Illustration of a person in a café using a VPN on their phone. A teal ribbon with a padlock carries their connection out of the window to the city, past the barista and other customers.">
</figure>

## The short version

A VPN changes **who can see where you go online**. It doesn't change **what the websites themselves can see**, and it hands the view your internet provider had to the VPN company.

## How it works

Everything you do online passes through whoever provides your connection: your home internet provider, your mobile network, or the café's Wi-Fi. Think of it as sending letters.

**Without a VPN**, every envelope you post shows who it's for. As long as the website uses a secure connection (almost all do now), the postal service can't read the letter inside. But it can see the address on every envelope, so it knows which websites you visit and when.

**With a VPN**, you put all your envelopes inside one big envelope addressed to the VPN company. The postal service only sees letters going to the VPN company. The VPN company opens the big envelope and posts each letter on for you. When the replies come back, it bundles them up and sends them back to you the same way.

<figure>
{% include diagrams/vpn.html %}
  <figcaption>Who can see what, with and without a VPN.</figcaption>
</figure>

## What a VPN does

- **Hides which websites you visit from the network you're on:** your home internet provider, your mobile network, or whoever runs the Wi-Fi in a hotel, café, airport or office. They can still see that you're using a VPN, roughly how much you send and receive, and when.
- **Hides your address and location from websites.** Every connection to the internet has an address (an *IP address*), which usually reveals roughly which town you're in and which provider you use. Websites see the VPN's address instead, which can be in another city or another country.
- **Protects the odd unsecured connection on public Wi-Fi.** Most websites and apps already encrypt what you send, so the risk is smaller than it used to be. A VPN covers the occasional app or website that doesn't.{% include post-link.html slug="is-it-safe-to-charge-iphone-at-a-public-usb-port" prefix=" It makes no difference to the charging socket: for that, see " text="is it safe to use a public USB port?" suffix="" %}
- **Can get you past some network blocks.** If a school, workplace or hotel network blocks certain websites, a VPN often gets around it. Check the rules first: going around a block at work or school can break their policies.

## What a VPN doesn't do

### It doesn't make you anonymous

If you sign in to Google, Facebook, Amazon or any other account, that website knows exactly who you are, VPN or not. Websites can also recognise you from the small notes they leave on your device (often called *cookies*) and from details about your phone or browser. A VPN changes your address; it doesn't change you.

### Websites still see what you do on them

A VPN hides your connection on the way to a website. Once you arrive, the website can still see which pages you look at, what you search for and what you buy, just as it normally would. Ads and tracking work much the same way too.

### Your location can still be shared

If you've let an app or website use your location, your phone tells it where you are using GPS and other signals, and a VPN doesn't stop that. The same goes for anything you share yourself, like a delivery address or a photo with its location saved inside it. Our free [photo metadata remover]({{ '/tools/photo-metadata-remover/' | relative_url }}) shows what a photo gives away and removes it.

### The VPN company can see what your provider used to see

This is the most important thing to understand. A VPN doesn't remove the problem of someone seeing which websites you visit; it moves it. Instead of your internet provider, **the VPN company** is now in a position to see it.

So the VPN company needs to be one you trust. Many promise that they keep no records (a *no-logs* policy), and some have paid independent firms to check this. It's the same kind of checking that's worth doing [before you trust any privacy app]({{ site.baseurl }}{% post_url 2026-11-11-what-to-check-before-trusting-a-vault-app %}). Be most careful with **free VPNs**: running a VPN costs money, and some free ones have been found showing ads, collecting what you do and selling it, or carrying malware.

### It doesn't protect you from scams or viruses

A fake website, a harmful download or a scam message works exactly the same with a VPN on. Some VPN apps include extra features that block known bad websites, but that's an add-on, not what a VPN itself does.

### It doesn't protect what's stored on your phone

A VPN protects your connection while information travels. It does nothing for the photos, files and messages kept on your phone. If someone picks up your unlocked phone, or it's lost or stolen, a VPN doesn't help. A strong [passcode]({{ '/tools/password-checker/' | relative_url }}), and encryption for anything private you store, do that job. If other people use your phone, see [keeping private files private on a shared phone]({{ site.baseurl }}{% post_url 2026-11-16-private-files-on-a-shared-phone %}).

### It isn't the same as incognito mode

A VPN doesn't stop your phone from keeping your browsing history. A private window does that, but it doesn't hide anything from your internet provider. They solve different problems. [Our guide to incognito mode]({{ site.baseurl }}{% post_url 2026-11-10-what-incognito-mode-does-and-does-not-do %}) explains what that one does.

### It doesn't always work everywhere

- **Streaming services** often notice VPNs and block them, and watching another country's catalogue can break their terms.
- **Banks and shopping sites** sometimes ask for extra checks, or block you, when you appear to be in a different place than usual.
- **Some countries** restrict or ban VPNs. If you're travelling, check the rules where you're going. Our guide to [travelling with private files]({{ site.baseurl }}{% post_url 2026-11-24-travelling-with-private-files %}) covers the rest of your phone.
- **If the VPN connection drops**, your phone may carry on without it, unless the app has a setting that stops this (often called a *kill switch*).

## Do you need one?

If something under *What a VPN does* matters to you, a VPN is worth having. If what you want is to stop **Google, Facebook or other websites** from knowing what you do, it's the wrong tool. Sign in less, use private windows, and turn off tracking in your apps and browser instead.

{% include post-link.html slug="which-browser-is-most-private" prefix="Your choice of browser makes a difference here: see " text="which browser is most private" suffix="." %}

## A VPN on iPhone

Most VPN providers have an iPhone app that sets everything up for you. When you first open it, your iPhone asks for permission to add a VPN configuration. After that, you can switch the VPN on and off in the app, or in **Settings → VPN**. You can see and remove VPN configurations in **Settings → General → VPN & Device Management**.

### iCloud Private Relay

If you pay for iCloud storage, you may already have something similar. **iCloud Private Relay** sends your Safari browsing through two separate companies: the first, run by Apple, sees your internet address but not which website you're visiting, and the second, run by a partner company, sees the website but not your address. So no single company, not even Apple, sees both.

It's different from a VPN in a few ways. It covers Safari, plus some other traffic, but not everything every app does. By default, websites still see roughly which area you're in, rather than a different country. And it isn't offered in every country. To check it, go to **Settings**, tap your name, then **iCloud → Private Relay**.{% include post-link.html slug="what-is-icloud-private-relay" prefix=" See " text="what iCloud Private Relay hides and what it doesn't" suffix=" for the details." %}

## A VPN from work

A VPN from your employer or school does a different job: it connects your device to their private network so you can reach their internal systems. While it's on, your traffic can pass through their network, so they may be able to see where you go. Switch it off when you don't need it.{% include post-link.html slug="can-my-employer-see-my-iphone" prefix=" If work manages your phone as well, see " text="what your employer can and can't see" suffix="." %}

## Related

- [Incognito mode: what it does and what it doesn't]({{ site.baseurl }}{% post_url 2026-11-10-what-incognito-mode-does-and-does-not-do %})
- [Travelling with private files on your iPhone]({{ site.baseurl }}{% post_url 2026-11-24-travelling-with-private-files %})
- [What to check before trusting a vault app]({{ site.baseurl }}{% post_url 2026-11-11-what-to-check-before-trusting-a-vault-app %})
- [See and remove the location in your photos]({{ '/tools/photo-metadata-remover/' | relative_url }})
