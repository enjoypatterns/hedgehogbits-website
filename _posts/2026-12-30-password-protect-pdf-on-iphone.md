---
title: "How to password protect a PDF on iPhone"
description: >-
  You can password protect a PDF on iPhone without buying an app. The steps in Preview,
  what the password hides and doesn't, and how to send a locked file.
tags: [privacy, how-to, documents, iphone]
image:
  path: /assets/blog/sending-a-locked-pdf-and-its-key-separately-social.jpg
  width: 1200
  height: 630
  alt: "Illustration of a postal worker carrying a sealed teal envelope and a friend carrying a key, walking to the same house along separate paths."
---

A letting agent wants your payslips, or a solicitor asks for a scan of your passport. Email is the easy way to send them, but the file can then sit in two inboxes for years, open to anyone who gets into either one.

You can password protect a PDF on your iPhone before you send it, using Apple's own Preview app. It arrived with iOS 26, so many guides still describe an older route through the Files app.

<figure>
  <img src="{{ '/assets/blog/sending-a-locked-pdf-and-its-key-separately.webp' | relative_url }}" width="1344" height="756" alt="Illustration of two people walking to the same house along separate paths. On the left, a postal worker carries a sealed teal envelope. On the right, a friend in a cream jumper holds out a small key.">
</figure>

## The short version

Open the PDF in **Preview**, tap the arrow next to its name, tap **Lock** and enter a password twice. The contents are encrypted from then on, wherever the file goes, but its name stays readable. Preview can't reset a forgotten password, so duplicate the file first if you want to keep an unlocked copy.

## How to password protect a PDF in Preview

These steps are for iOS 26 and iOS 27 ([Apple's guide](https://support.apple.com/en-gb/guide/iphone/iphe85f2ea31/ios)).

1. Open **Preview** and find the PDF. **Browse** shows the same places as the Files app.
2. To keep an unlocked copy, tap the arrow next to the file's name, then **Duplicate**, and save the copy.
3. Tap the arrow again, then tap **Lock**.
4. Type the password under **Password** and again under **Verify**. **Require Password** should turn on by itself. If it doesn't, turn it on.
5. Tap the tick.

The password goes on the file you have open, not on a new copy, which is why step 2 comes first.

On older versions, look in the **Files** app: open the PDF, tap the menu at the top, then **Lock PDF**. [Guiding Tech's steps](https://www.guidingtech.com/how-to-password-protect-pdf-on-iphone-ipad/) are for iOS 16, and only work on files saved on the iPhone, not in iCloud Drive.

## What the password protects

We locked a test PDF in Apple's iPhone simulator, on iOS 26 and iOS 27, and then looked inside the file. The pages were encrypted with 128-bit AES, and so were the title and author details stored inside it. In the file list, a padlock replaced the picture of the first page.

The encryption is part of the file, so it still applies after you email it, save it to a cloud drive or copy it to a computer. The other person doesn't need an iPhone, only a PDF app that can open password-protected files.

### Use a longer password than you think you need

After a few wrong passcodes, your iPhone makes people wait before trying again. A PDF can't do that. Someone who has the file can run as many guesses as they like on their own computer, so a date of birth or a pet's name won't last long. Five random words are a far better bet. Our [password checker]({{ '/tools/password-checker/' | relative_url }}) shows roughly how long yours would hold out.

## What it doesn't hide

- **The file's name.** "Sam Taylor payslip March.pdf" says plenty before anyone opens it. In Preview, **Rename** is in the same menu as Lock.
- **Your other copies.** The original may still be in your email, your downloads or your photo library. Files you delete stay in the Files app's **Recently Deleted** for 30 days ([Apple Support](https://support.apple.com/en-gb/104953)).
- **What happens after it's opened.** Anyone with the password can take a screenshot, or pass on the file and the password together.

## How to send a locked PDF

Send the file and the password by different routes. If you email the PDF, give the password over the phone or in a text. With both in the same email thread, anyone who gets into that inbox has everything they need.

## Can you remove the password?

Not in Preview on iPhone. Once you've opened a locked PDF with its password, **Lock** and **Export** are missing from the menu, on both iOS 26 and iOS 27. Some guides suggest saving a copy from the **Print** screen instead. When we tried it, the copy came out locked too.

That leaves the duplicate you made before locking, or another PDF app you trust. Be wary of websites that offer to take a password off: you'd be uploading the document and handing over its password.

## If you have a folder full of PDFs

Locking files one at a time suits something you're about to send. For the documents you keep, it means a password to remember for each file and a list of names anyone can read. Apple's Notes won't help either, because [a note with a PDF in it can't be locked]({{ site.baseurl }}{% post_url 2026-12-13-how-to-lock-notes-on-iphone %}).

Hedgehog Bits keeps [PDFs, scans and photos]({{ '/features/' | relative_url }}) in one vault under one password, with their names encrypted too. Its scanner turns paper into a PDF without saving anything to your photo library. [Storing ID, medical and tax documents]({{ site.baseurl }}{% post_url 2026-11-18-storing-id-medical-and-tax-documents-on-iphone %}) covers which files to move and what to do with the originals.

## Related

- [Storing ID, medical and tax documents on iPhone]({{ site.baseurl }}{% post_url 2026-11-18-storing-id-medical-and-tax-documents-on-iphone %})
- [How to lock notes on iPhone, and what a locked note hides]({{ site.baseurl }}{% post_url 2026-12-13-how-to-lock-notes-on-iphone %})
- [Is iCloud encrypted? What Apple can and can't see]({{ site.baseurl }}{% post_url 2026-12-06-is-icloud-encrypted %})
- [Are deleted photos really gone on iPhone?]({{ site.baseurl }}{% post_url 2026-12-11-are-deleted-photos-really-gone %})
