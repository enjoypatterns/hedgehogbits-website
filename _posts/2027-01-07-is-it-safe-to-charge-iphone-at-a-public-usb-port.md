---
title: "Is it safe to charge your iPhone at a public USB port?"
description: >-
  Charging your iPhone at a public USB port is usually safe, and an up-to-date iPhone asks
  before sharing files. The setting to check, and why hire cars differ.
tags: [privacy, how-to, iphone, travel]
image:
  path: /assets/blog/charging-phone-from-power-bank-at-airport-social.jpg
  width: 1200
  height: 630
  alt: "Illustration of a traveller in an airport lounge charging a phone from a small power bank, beside a public charging post with a cable left hanging from it."
---

Your iPhone is on 4%, your flight leaves in two hours, and there's a USB socket in the armrest. Then you remember reading that hackers can get into your phone through a public USB port.

The FBI is among those who've warned about it, so it's a fair thing to wonder.

<figure>
  <img src="{{ '/assets/blog/charging-phone-from-power-bank-at-airport.webp' | relative_url }}" width="1344" height="756" alt="Illustration of a traveller in an airport lounge charging a phone from a small teal power bank. Beside the seat is a public charging post with a stray cable hanging from its USB port, and a plane waits outside the window.">
</figure>

## The short version

It's usually safe. An attack through a charging point, often called *juice jacking*, has been shown by researchers, but there are no documented cases of one being used on the public. An up-to-date iPhone also asks for your permission and passcode before it shares files with a computer. If you'd rather not think about it, use your own plug in a mains socket.

## What is juice jacking?

A USB cable can carry data as well as power. In theory, someone could hide a small computer behind a charging socket and have it copy files from any phone that's plugged in.

In 2023 the FBI's Denver office told people to avoid free charging stations in airports, hotels and shopping centres. It also said no specific case had prompted the advice ([CNBC](https://www.cnbc.com/2023/04/10/fbi-says-you-shouldnt-use-public-phone-charging-stations.html)). Two years later, Ars Technica reported "[no documented cases](https://arstechnica.com/security/2025/04/ios-and-android-juice-jacking-defenses-have-been-trivial-to-bypass-for-years/) of such attacks in the wild".

It can be done, though. In 2025, researchers at Graz University of Technology [built a cheap charger](https://www.usenix.org/conference/usenixsecurity25/presentation/draschbacher) that posed as a keyboard and approved the phone's own permission message, on both Android and iOS. Apple changed that message in iOS 18.4 so that it needs your passcode, and the researchers told Ars Technica that the fix works. If your iPhone is behind on updates, that's the first thing to fix.

## What your iPhone does when you plug it in

**While it's locked,** it charges from a power adapter as usual, but Apple says it "won't communicate" with a new accessory or computer until you unlock it ([Apple Support](https://support.apple.com/en-gb/111806)).

**If there's a computer at the other end,** you'll see **Trust This Computer?** A computer you trust can reach your "photos, videos, contacts and other content" ([Apple Support](https://support.apple.com/en-gb/109054)). A charger has no reason to ask. Tap **Don't Trust** and unplug it.

## The setting to check

On a USB-C iPhone with iOS 26 or later, you can make it ask before anything new connects:

1. Go to **Settings → Privacy & Security**.
2. Under **Security**, tap **Wired Accessories**.
3. Choose **Ask for New Accessories** or **Always Ask**.

The default is **Automatically Allow When Unlocked**, so an accessory can connect without asking if you're scrolling while you charge. Once you've changed it, tap **Don't Allow** if a public socket asks to connect. Your iPhone [will still charge](https://www.macworld.com/article/2945482/ios-26-juice-jacking-wired-accessories-always-ask.html).

iPhones with a Lightning port don't have those two choices, so keep the phone locked while it's plugged in. On a work phone, [your employer may control the setting]({{ site.baseurl }}{% post_url 2027-01-05-can-my-employer-see-my-iphone %}).

## Safer ways to charge than a public USB port

- **Your own plug and cable, in a mains socket.** The socket supplies power and nothing else.
- **A power bank.** Charge that from the public port, then charge your phone from it.
- **A wireless pad.** Nothing plugs into your phone, so there's no USB connection.
- **A data blocker.** This small adapter goes on your cable and lets only power through. The Graz researchers warn that it can slow down charging.

If a USB port is all there is, use your own cable rather than one that's been left there. Cables can be tampered with too.

## Hire cars are different

The USB port in a car is often meant to exchange data, so it can play your music and show your contacts. The US Federal Trade Commission warns that a hire car might keep your personal information "[long after you've returned the car](https://consumer.ftc.gov/articles/renting-car)", including places you've put into the satnav, call logs, contacts and even text messages.

Its advice is to charge from the cigarette lighter socket with an adapter instead. If you do connect your phone, share only what the car needs, and delete your phone from the car's list of paired devices before you hand back the keys.

## Keep hold of the phone

Someone walking off with your iPhone while it charges across the room is a much simpler crime than any of this. Sit next to it, and turn on [Stolen Device Protection]({{ site.baseurl }}{% post_url 2026-11-30-stolen-device-protection-on-iphone %}) before you travel.

## Related

- [Travelling with private files on your iPhone]({{ site.baseurl }}{% post_url 2026-11-24-travelling-with-private-files %})
- [VPNs: what they do and what they don't]({{ site.baseurl }}{% post_url 2026-11-26-what-a-vpn-does-and-does-not-do %})
- [Can someone spy on my iPhone? What to check]({{ site.baseurl }}{% post_url 2026-12-03-can-someone-spy-on-my-iphone %})
