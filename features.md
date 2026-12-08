---
title: Features
eyebrow: Features
description: >-
  What Hedgehog Bits can do: an encrypted iPhone vault for notes, photos, videos and files, with folders, search, a document scanner, a decoy vault, flip-to-lock, removing location from photos, family folders, optional sync and encrypted backups.
lead: >-
  A focused set of tools for keeping private things private. Everything below works
  on your iPhone without an account, and everything except sync and family folders works offline.
permalink: /features/
last_modified_at: 2026-12-08
---

## Opening the vault

Hedgehog Bits opens with a line-art hedgehog and one question: **"Who is playing?"**

- Type your vault password and the vault opens.
- Type anything else and the app says hello by that name ("Hi, Sam.") and offers ten games.
- The name you type is kept in memory only and never saved, because it might be a mistyped password.
- A wrong answer takes about as long as a right one, and the app never says "wrong password".

## What you can keep

| Item | Details |
|---|---|
| **Notes** | Write and edit notes inside the vault. Each save is encrypted before it reaches storage. |
| **Photos** | Import from your photo library. After the whole batch is encrypted and saved, the app can offer to remove the originals from Photos. If some can't be removed, for example because the app may only see the photos you selected, it tells you why. |
| **Videos and audio** | Play them inside the vault. They are decrypted piece by piece as they play, so a full plain copy is never written to disk. |
| **Camera** | Take photos and videos that go straight into the vault without being saved to your photo library. |
| **Scanned documents** | Scan passports, cards and contracts with the iPhone's document scanner. The pages become one PDF, built in memory and never put in your photo library. |
| **Documents** | Import PDFs, text files and other documents from the Files app and view them in the app. |
| **Folders** | Create folders, move items between them, and drag a tile onto a folder to move it in. |

## Remove location and details

Photos and videos usually record where and when they were taken, and with which camera.

- Turn on **Remove Location & Details** when you create the vault, or later in **Settings → Photos and Videos**, and the photos and videos you add lose those details, including ones you take with the in-app camera. A photo you export later doesn't give them away.
- Already in the vault? Touch and hold a photo or video and choose **Remove Location & Details**.
- Photos keep their full size, and Portrait depth and HDR are kept whenever they can be. It works for JPEG, HEIC, PNG and TIFF photos and MOV and MP4 videos. Other kinds of files are kept as they are, and the app tells you if one still has its details.
- It's free, with or without Plus.

## Finding and organising

- **Search.** Find anything by name, across the whole vault or inside the folder you're in. Capitals and accents don't matter, and each result shows where it lives. Search runs on the encrypted vault's index in memory: nothing goes to Spotlight and no search history is kept.
- **Icons or list.** Show a folder as a grid of thumbnails or as a list with sizes and dates.
- **Sort.** By name, date added, size or kind. Choose the same option again to reverse the order. Folders always come first.
- **Select several items** to move, export or delete them in one go. Choose Select from the ••• menu, or long-press any item.
- **Rename** anything from its long-press menu, or tap the title of an open photo, video, file, note or folder.

<ol class="feature-shots">
  <li><figure>
    <picture>
      <source srcset="{{ '/assets/features/10-search-dark.webp' | relative_url }}" media="(prefers-color-scheme: dark)">
      <img src="{{ '/assets/features/10-search-light.webp' | relative_url }}" width="600" height="1304" loading="lazy" alt="Vault search for “pa” showing Packing list in Travel and Passport scan in Documents">
    </picture>
    <figcaption><strong>Search</strong> <span>Results show which folder each item is in.</span></figcaption>
  </figure></li>
  <li><figure>
    <picture>
      <source srcset="{{ '/assets/features/11-list-dark.webp' | relative_url }}" media="(prefers-color-scheme: dark)">
      <img src="{{ '/assets/features/11-list-light.webp' | relative_url }}" width="600" height="1304" loading="lazy" alt="The vault in list view, sorted by name, with folders first">
    </picture>
    <figcaption><strong>List view</strong> <span>Sorted by name, with sizes and dates.</span></figcaption>
  </figure></li>
  <li><figure>
    <picture>
      <source srcset="{{ '/assets/features/12-select-dark.webp' | relative_url }}" media="(prefers-color-scheme: dark)">
      <img src="{{ '/assets/features/12-select-light.webp' | relative_url }}" width="600" height="1304" loading="lazy" alt="Selecting two items, with Move, Export and Delete at the bottom">
    </picture>
    <figcaption><strong>Select</strong> <span>Move, export or delete several items at once.</span></figcaption>
  </figure></li>
</ol>

## Locking

- The vault locks the moment you leave the app, and the app switcher only ever shows the hedgehog.
- **Put your iPhone face down on a table** and the vault locks straight away. It has to be lying flat and still, so holding it face down to read in bed doesn't lock it. You can turn this off in Settings.
- Tap the lock in the corner to go back to the hedgehog at any time.

## Decoy vault

If someone makes you open the app, you can give them a different password.

- **Settings → Decoy Vault** sets a second password that opens a separate vault. Fill it with ordinary things, more than the free limit of 25 items, so it looks like the vault you use.
- Nothing in the decoy shows that another vault exists. Its settings look exactly like any other vault's, including the option to set up a decoy.
- Every password is checked the same way and takes the same time, whichever vault it opens.
- Only the vault that set up the decoy can change its password or remove it.
- The decoy is part of Hedgehog Bits Plus. A decoy you've set up keeps working even if Plus ends.

A decoy is made to fool a person looking at your phone. Read [what a disguise can and cannot do]({{ site.baseurl }}{% post_url 2026-11-02-what-a-disguise-can-and-cannot-do %}) for its limits.

## Optional, safe sync

Lose your iPhone, not your photos. **Settings → Sync** keeps the vault the same on your iPhone, iPad or a second iPhone. It's part of Hedgehog Bits Plus, and off until you turn it on.

- Sync through **your own iCloud**, in a private area only the app can use, or through **a folder you choose** in the Files app, such as Google Drive, Dropbox, OneDrive or a drive at home.
- Only encrypted files leave your iPhone. The storage company can't see names or contents.
- On another device, tap **Join a Synced Vault…** on the first screen and enter your password.
- A decoy vault stays hidden in the synced copy too.

Read [how to sync private files between iPhone and iPad]({{ site.baseurl }}{% post_url 2026-11-23-sync-private-files-between-iphone-and-ipad %}).

## Family folders

Share a private folder with the people you trust. It sits in your vault and in theirs.

- **Invite someone** by the email address or phone number of their Apple Account. The invite is a QR code to show in person, or a code to send, and it works only for that account.
- **Choose who can add** photos and files and who can only look. Members can rename or delete only what they added; the person who made the folder can change anything.
- **Everything stays encrypted**, so not even Apple can look inside. The folder is kept in the iCloud of the person who made it, and uses their iCloud storage.
- **Short on space?** Turn off **Download Photos and Videos** to keep small previews; a photo or video downloads when you open it.
- **Removed someone?** **Start Fresh** moves everything into a new folder they can never open.
- Making a family folder is part of Hedgehog Bits Plus. **Joining one is free**, and what others add doesn't count toward your 25 free items.

Someone who can see a photo can save it or show it to others, so only invite people you trust. The [security page]({{ '/security/' | relative_url }}#family-folders) explains how family folders are protected.

## Backup and moving to a new iPhone

By default the vault is left out of iCloud backups, computer backups and Quick Start phone-to-phone transfer. You decide where copies go.

- **Include in iPhone Backups** puts the encrypted vault in your iCloud or computer backups, so setting up a new iPhone from a backup brings it back. For iCloud, iCloud Backup must be on in your iPhone's Settings.
- **Export Backup** saves the whole vault as one `.hhbits` file, still encrypted. Keep it on a Mac, a USB drive or any storage you trust.
- **Restore from Backup** on a new iPhone brings back your folders, files and password exactly as they were.
- Restoring is all-or-nothing. Every item is checked before anything is written, so a damaged file can't leave you with half a vault.

Read more in [Moving your vault to a new iPhone]({{ site.baseurl }}{% post_url 2026-10-28-moving-your-vault-to-a-new-iphone %}).

## Settings

- **Appearance.** Light, dark, or follow the iPhone's setting. The games side has the same choice.
- **Change password.** Only the key that protects your files is re-encrypted, so this is quick even for large vaults.
- **Lock when placed face down.** On by default.
- **Remove Location & Details.** Under Photos and Videos: on or off for the photos and videos you add.
- **Decoy vault.** Set it up, change its password or remove it.
- **Sync.** Off, iCloud or a folder you choose (Plus).
- **Include in iPhone Backups.** Off by default.
- **Storage.** See how much space the vault uses.
- **Erase vault.** Permanently deletes everything on the iPhone, including any decoy, and lets you start over with a new password. You choose whether the synced copy goes too. You type ERASE to confirm.
- **Feedback.** Rate the app, request a feature, or report a bug or a security issue by email.

## The games

The cover is a set of ten complete games with personal bests, styled to look calm and ordinary. While you play, a new best shows your name beside it. The name is never saved, so once you leave the games only the score remains.

| Game | How it plays |
|---|---|
| Gaps | Tap to rise through gaps between walls. Endless. |
| Tap Rush | Tap targets before they fade. Faster taps and combos score more. 30 seconds. |
| Rule Swipe | Swipe right if the card fits the rule, left if not. The rule changes every five cards, and one slip ends the run. |
| Pairs | A memory game with 12 cards, scored by time. |
| Stop Line | Hold to move the marker and let go in the zone. 15 rounds, each faster. |
| Six Letters | Make words from six letter tiles in 60 seconds, checked against the iPhone's offline dictionary. |
| Quick Sums | Pick the right answer from three for 60 seconds. Sums get harder, and a wrong pick costs 3 seconds. |
| Echo | Repeat a growing sequence on four pads. Each pad has its own shape, not just a colour. |
| In Order | Tap 1 to 25 on a shuffled grid. Fastest time wins, and a wrong tap adds a second. |
| Reflex | Tap the moment the panel changes. The average of five rounds, in milliseconds. |

## Free and Plus

<div class="grid plans">
  <div class="card plan">
    <h3>Free</h3>
    <p class="plan-price">Free download</p>
    <ul class="plan-list">
      <li>All ten games</li>
      <li>Up to 25 notes, photos, videos and files (folders don't count)</li>
      <li>Camera, document scanner and imports</li>
      <li>Search, sort, list view and select</li>
      <li>Remove Location &amp; Details</li>
      <li>Join family folders others share with you</li>
      <li>Encrypted backups and restore</li>
      <li>Flip-to-lock and every security feature</li>
    </ul>
  </div>
  <div class="card plan plan-plus">
    <h3>Hedgehog Bits Plus</h3>
    <p class="plan-price">One-time purchase or yearly</p>
    <ul class="plan-list">
      <li>Everything in Free</li>
      <li><strong>No item limit</strong></li>
      <li><strong>Decoy vault</strong>, with its own password</li>
      <li><strong>Optional, safe sync</strong> through your iCloud or a folder you choose</li>
      <li><strong>Family folders</strong> to share with people you trust (joining one is free)</li>
    </ul>
    <p class="muted">Prices are shown in your currency on the App Store.</p>
  </div>
</div>

Nothing you've stored is ever locked away. With or without Plus, everything in your vault stays yours to open, export and back up.

## Requirements

- iPhone with {{ site.app.os_requirement }}
- About as much free storage as the files you want to keep
- No network connection needed, except for sync and family folders

<div class="actions">{% include app-store-button.html %}<a class="button button-secondary" href="{{ '/security/' | relative_url }}">Security design</a></div>
