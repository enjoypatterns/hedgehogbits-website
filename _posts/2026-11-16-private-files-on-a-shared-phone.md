---
title: Keeping private files private on a shared phone
description: >-
  Partners, children and friends often pick up our phones. Practical ways to keep a
  few things private on a shared iPhone, and where a disguised vault helps.
tags: [privacy, iphone, threat model]
image:
  path: /assets/blog/private-files-on-shared-phone-social.jpg
  width: 1200
  height: 630
  alt: "Illustration of a family living room: a child plays a simple shapes game on a phone on the sofa, while a parent drinks tea and a friend chats nearby."
---

Researchers who interviewed vault app users found that most people aren't worried about hackers. They are worried about the people around them: a friend swiping through photos, a child playing a game, a partner who knows the passcode. One participant put it simply: *"Say I'm in public… I don't want my nudes to pop up."* ([Geeng et al., SOUPS 2024](https://www.usenix.org/conference/soups2024/presentation/geeng))

That kind of privacy is about everyday situations, so the answers are mostly practical ones.

<figure>
  <img src="{{ '/assets/blog/private-files-on-shared-phone.webp' | relative_url }}" width="1376" height="768" alt="Illustration of a family living room: a child plays a simple shapes game on a phone on the sofa, while a parent drinks tea and a friend chats nearby.">
</figure>

## Start with what iPhone already offers

- **Lock or hide individual apps.** Recent versions of iOS let you require Face ID for an app, or hide it in a locked folder. Touch and hold the app icon to see the options.{% include post-link.html slug="how-to-lock-an-app-on-iphone" prefix=" See " text="how to lock an app on iPhone" suffix=" for what a lock does and doesn't hide." %}
{% include post-link.html slug="how-to-lock-notes-on-iphone" prefix="- **Lock sensitive notes.** In Notes, a separate Notes password keeps a note closed even to someone who knows your passcode. See " text="how to lock notes on iPhone" suffix="." %}
{% include post-link.html slug="how-to-use-guided-access-on-iphone" prefix="- **Keep a borrower in one app.** " text="Guided Access" suffix=" holds your iPhone in the app you choose until you enter a passcode, which is handy when a child wants a game." %}
- **Keep the Hidden album out of view.** In Photos settings you can choose whether the Hidden album is shown at all.
- **Check what shows up elsewhere.** Photo widgets, Memories and shared albums can surface pictures you didn't expect.
- **Be careful with shared Apple Accounts.** If a family shares one account, iCloud Photos puts the same library on every device.
{% include post-link.html slug="which-iphone-apps-can-see-your-photos" prefix="- **Check which apps can see your photos.** Any app with full photo access can see every picture in your library. See " text="which iPhone apps can see your photos and location" suffix="." %}

These steps help a lot, but they share one weakness: anyone who knows your device passcode can usually get past them.

## Where a separate vault helps

A vault with its own password protects files even from someone who can unlock the phone. Hedgehog Bits adds a few things for shared phones:

- **It looks like a game.** If someone opens it, they see ten playable games. Children can play them without finding anything.
- **It locks as soon as you leave it.** Switch apps or lock the screen and the vault closes. The app switcher shows only the hedgehog.
- **It doesn't announce itself.** A wrong answer just greets the person by name. The app never says "wrong password".

## Things to be careful about

- **Your password is visible while you type it.** The field is a name field, so it shows letters. Type it when nobody is looking.
- **Storage usage can be seen.** *Settings → General → iPhone Storage* shows how much space each app uses.
- **Delete originals.** After moving photos into the vault, remove them from Photos and empty *Recently Deleted*.
{% include post-link.html slug="iphone-lock-screen-privacy" prefix="- **Check the Lock Screen.** Message previews and widgets can be read without unlocking. See " text="iPhone Lock Screen privacy" suffix="." %}

## If you don't feel safe

If someone is monitoring your phone, controlling your accounts or threatening you, a vault app is not enough on its own. Apple's [Personal Safety User Guide](https://support.apple.com/guide/personal-safety/welcome/web) explains how to review who has access to your devices and accounts, including the *Safety Check* feature. Changes to sharing settings can be noticed by the other person, so consider your safety first. Local support organisations can help you plan.

## Related

- [What a disguise can and cannot do]({{ site.baseurl }}{% post_url 2026-11-02-what-a-disguise-can-and-cannot-do %})
- [Hedgehog Bits vs the iPhone Hidden album]({{ '/compare/iphone-hidden-album/' | relative_url }})
