---
title: Frequently asked questions
eyebrow: FAQ
description: >-
  Answers about Hedgehog Bits: how the vault opens, where data is stored, what
  happens if you forget your password, sync, family folders, removing location
  from photos, the decoy vault, backups, new iPhones and privacy.
permalink: /faq/
last_modified_at: 2026-12-08
faq:
  - q: "What is Hedgehog Bits?"
    a: "An iPhone app that keeps notes, photos, videos and files in an encrypted vault on your device. It opens like a set of ten brain games, and the vault opens only when you type your password where the app asks for your name."
  - q: "How do I open the vault?"
    a: "When the app asks \"Who is playing?\", type your vault password and tap Continue. Any other answer opens the games."
  - q: "Where is my data stored?"
    a: "On your iPhone, encrypted. By default it isn't sent anywhere, and it's left out of iCloud and computer backups and Quick Start phone-to-phone transfer. If you turn on sync or Include in iPhone Backups, an encrypted copy also goes to your own iCloud, the folder you chose or your backups. What you put in a family folder goes, encrypted, to the iCloud of the person who made it, for the people in it. It never comes to us."
  - q: "Do I need an account?"
    a: "No. There is no sign-up, no email address and no login. Everything works offline, except sync, which uses your own iCloud or a folder you choose, and family folders, which use iCloud."
  - q: "Can I sync my vault between devices?"
    a: "Yes, with Hedgehog Bits Plus. Sync is optional and off until you turn it on in Settings → Sync. It goes through your own iCloud or a folder you choose in the Files app, such as Google Drive or Dropbox, and only encrypted files leave your iPhone. On another iPhone or iPad, tap Join a Synced Vault… on the first screen and enter your password. [How to sync private files between iPhone and iPad](/blog/2026/11/sync-private-files-between-iphone-and-ipad/) explains it step by step."
  - q: "Can I share photos with my family?"
    a: "Yes, with a family folder. It sits in your vault and in theirs, and everything in it stays encrypted, so not even Apple can look inside. Invite someone by the email address or phone number of their Apple Account: the invite is a QR code or a code that works only for that account. You choose who can add and who can only look, and Start Fresh moves everything to a new folder if you remove someone. Making a family folder comes with Hedgehog Bits Plus; joining one is free. Only invite people you trust, because anyone who can see a photo can save it."
  - q: "Can Hedgehog Bits remove the location from my photos?"
    a: "Yes, for free. Turn on Remove Location & Details when you create the vault, or in Settings → Photos and Videos, and the photos and videos you add lose where and when they were taken and the camera used. For one already in the vault, touch and hold it and choose Remove Location & Details. It works for JPEG, HEIC, PNG and TIFF photos and MOV and MP4 videos, and the app tells you if a file still has its details."
  - q: "Is there a decoy vault?"
    a: "Yes, with Hedgehog Bits Plus. In Settings → Decoy Vault, set a second password. Typing it at \"Who is playing?\" opens a separate, ordinary vault, and nothing in it shows that another one exists."
  - q: "What does Hedgehog Bits Plus add?"
    a: "No limit on items (the free version holds up to 25 notes, photos, videos and files; folders don't count), the decoy vault, optional sync and making family folders. Buy it once, or yearly. Every security feature is free, and nothing you've stored is ever locked away: with or without Plus, you can open, export and back up everything."
  - q: "What happens if I lose my iPhone?"
    a: "If you use sync, your vault is still in your iCloud or your folder: install Hedgehog Bits on the new iPhone, tap Join a Synced Vault… and enter your password. You can also restore from an iPhone backup that included the vault, or from a backup file you exported. Without any of these, the vault is lost with the phone."
  - q: "Can you see my files?"
    a: "No. We run no servers for the app and never receive your data or your password. The encryption key is derived from your password on your device."
  - q: "What if I forget my password?"
    a: "The vault cannot be opened, and neither can any synced or backed-up copy. There is no recovery option and no back door, for you or for us. Choose a password you will remember, such as a few random words."
  - q: "How do I move my vault to a new iPhone?"
    a: "Any of three ways. With sync, install Hedgehog Bits on the new phone, tap Join a Synced Vault… and enter your password. With Include in iPhone Backups on, set up the new phone from that backup. Or, on the old phone, go to Settings → Export Backup to save an encrypted `.hhbits` file, then on the new phone tap Restore from Backup, choose the file and enter your password."
  - q: "Is the backup file safe to store in iCloud Drive or on a USB drive?"
    a: "The backup stays encrypted with your vault's keys and opens only with your password. It does reveal roughly how large the vault is and how many items it holds. Where you keep it is your choice."
  - q: "What encryption does it use?"
    a: "Argon2id (256 MiB, 3 passes) turns your password into a key that unwraps a random 256-bit master key. Each item has its own HKDF-derived key, and content is encrypted with AES-256-GCM in authenticated 1 MiB chunks. Details are on the Security design page."
  - q: "Are the games real?"
    a: "Yes. All ten are complete games with personal bests: Gaps, Tap Rush, Rule Swipe, Pairs, Stop Line, Six Letters, Quick Sums, Echo, In Order and Reflex."
  - q: "Does the disguise make my data secure?"
    a: "The disguise helps the app look ordinary at a glance. Your data is protected by encryption and the strength of your password, not by the disguise."
  - q: "Does the app collect analytics or show ads?"
    a: "No. There are no analytics, no tracking and no advertising. Personal best scores are stored on the device like any casual game."
  - q: "What happens when I switch to another app?"
    a: "The vault locks immediately and the app switcher shows only the hedgehog. Anything in progress, such as an import or save, is cancelled safely."
  - q: "Why do photos still appear in Recently Deleted?"
    a: "When you remove originals from Photos after importing, iOS keeps them in the Recently Deleted album for up to 30 days. Empty that album to remove them fully."
  - q: "Why weren't some originals removed from Photos?"
    a: "If you let Hedgehog Bits see only some of your photos, it can't remove the ones outside that selection, and with photo access off it can't remove any. The app says so and offers to open Settings, where Full Access lets it remove them next time. Photos synced from a computer can't be deleted by any app. Either way, the vault already has its encrypted copies, so you can delete the originals in Photos yourself."
  - q: "Which devices are supported?"
    a: "iPhone with iOS 26 or later."
---

<div class="faq">
{%- for item in page.faq %}
<details>
  <summary>{{ item.q }}</summary>
  <div>{{ item.a | markdownify }}</div>
</details>
{%- endfor %}
</div>

Still have a question? Read the [security design]({{ '/security/' | relative_url }}) or the [blog]({{ '/blog/' | relative_url }}), or [get in touch]({{ '/feedback/' | relative_url }}).
