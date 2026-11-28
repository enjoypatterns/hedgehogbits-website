---
title: Before you hand in your iPhone for repair
description: >-
  A short privacy checklist for iPhone repairs: backups, passcodes, Find My, and how
  to make sure a vault survives the visit, or is not on the phone at all.
last_modified_at: 2026-11-24
tags: [how-to, iphone, privacy]
image:
  path: /assets/blog/prepare-iphone-for-repair-social.jpg
  width: 1200
  height: 630
  alt: "Illustration of a customer handing a phone to a repair technician at a counter of tools, while tucking a small sealed teal package into their own bag."
---

A repair means someone else handles your phone, and sometimes asks for your passcode. A few minutes of preparation protects both your data and your privacy.

<figure>
  <img src="{{ '/assets/blog/prepare-iphone-for-repair.webp' | relative_url }}" width="1376" height="768" alt="Illustration of a customer handing a phone to a repair technician at a counter of tools, while tucking a small sealed teal package into their own bag.">
</figure>

## 1. Make a backup

Repairs sometimes end with a replacement device or an erased phone. Back up your iPhone to iCloud or a computer before you go. Apple's guide to [preparing for a service appointment](https://support.apple.com/109519) lists the current steps.

## 2. Export your vault separately

By default, Hedgehog Bits is deliberately **not** included in iCloud or computer backups, so a normal backup won't save it. If you've turned on **Settings → Include in iPhone Backups** or you use sync, you already have a copy, but an exported file costs nothing and doesn't depend on either.

1. Open the vault and choose **Settings → Export Backup…**
2. Save the `.hhbits` file to a Mac, a USB drive or another place off the phone.

If the phone comes back erased or replaced, install Hedgehog Bits and choose **Restore from Backup…**, or **Join a Synced Vault…** if you use sync.

## 3. Decide whether the vault should be on the phone at all

If you would rather the vault wasn't on the device while it is out of your hands:

1. Check that the backup from step 2 is saved.
2. Use **Settings → Erase Vault** in the app.
3. Restore from the backup when the phone is back.

This is the most reliable option. Nothing is there to be found.

## 4. Think before sharing your passcode

Technicians sometimes ask for your device passcode to test the phone. Your passcode opens your Photos library, messages, email and most apps.

It does **not** open Hedgehog Bits. The vault uses its own password and its own encryption, so the device passcode is not enough to read it.

## 5. Follow Apple's Find My guidance

Apple may need Find My turned off before a repair, or may offer a repair mode that keeps it on. The steps depend on your iOS version, so check [Apple's article](https://support.apple.com/109519) at the time. Turn Find My back on when you get the phone back.

{% include post-link.html slug="stolen-device-protection-on-iphone" prefix="If you use " text="Stolen Device Protection" suffix=", you'll need to turn it off before you can turn off Find My. Do it at home, where there's no hour's wait." %}

## 6. When it comes back

- Check that your apps and data are as you left them.
- Restore your vault if you erased it.
- Change your device passcode if you shared it.

## Related

{% include post-link.html slug="does-deleting-a-vault-app-delete-your-files" text="Does deleting a vault app delete your files?" prefix="- " suffix="" %}
{% include post-link.html slug="selling-or-trading-in-your-iphone" text="Selling or trading in your iPhone" prefix="- " suffix="" %}
