---
title: "What is Meta Muse? What it can do and the data it collects"
description: >-
  Meta Muse is an AI agent that acts for you across your apps. What it can and can't
  do, what data Meta collects through it, and the settings to change first.
tags: [privacy, how-to, iphone]
image:
  path: /assets/blog/personal-data-boxes-on-shared-shelves-social.jpg
  width: 1200
  height: 630
  alt: "Illustration of two hands placing a teal box holding a letter, a photo and a calendar onto a shelf of identical boxes, with a large building outside the open door."
---

Meta's new app, **Muse**, launched in the US in September 2026 and in the UK on 24 November. It's easy to take it for another chatbot, but it's built to do things for you, such as sending emails, booking travel and shopping, as well as answering questions.

That means handing it more than questions: your inbox, your calendar and your logins. So it helps to know what it can do, what it can't, and what Meta collects along the way.

<figure>
  <img src="{{ '/assets/blog/personal-data-boxes-on-shared-shelves.webp' | relative_url }}" width="1376" height="768" alt="Illustration of two hands placing a teal box onto a shelf among rows of identical boxes, each in its own cubby. The box holds a letter, a photo and a small calendar, and an open door shows a large building outside.">
</figure>

## The short version

Muse is a personal *AI agent*: software that carries out tasks for you, not just answers. It works on its own computer in Meta's cloud and uses the apps you connect, asking before important actions. Meta keeps your Muse conversations and data out of its ad systems, but uses them to train its AI unless you turn that off.

## What Muse can do

Meta describes Muse as an agent that "can open a browser, fill out forms, and negotiate on their behalf" ([Meta](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/)). You chat with it in the Muse app or in WhatsApp. It can:

- **use the apps you connect**, which Meta calls *Connectors*, such as email, calendar and Instagram, to sort your inbox or turn a saved recipe into a shopping list;
- **keep working after you close the app**, and come back when it needs your approval;
- **shop for you**, paying through Stripe or Shop Pay;
- **remember** what you tell it and make suggestions without being asked.

In the UK, it's for anyone aged 18 and over, and free for most uses, with paid plans for more ([Meta](https://about.fb.com/news/2026/11/introducing-muse-in-the-uk-a-personal-ai-agent-you-control/)).

## What it can't do

### Act without asking, for important things

By default, Muse asks before "sending an email or making a purchase". You can change when it asks, and an "Allow always" approval applies to that one site or task ([Muse](https://muse.ai/security-and-privacy)).

### See your passwords and card details

When you connect a service, your login goes into separate secure storage, and Muse uses it "without the AI model seeing your password". The same goes for payment details.

### Read your private messages, unless you connect them

Meta says Muse "does not read your private messages unless you grant Muse access" through a messaging Connector, or through the Mac app.

### Keep your data private from Meta, yet

Every Muse has its own *virtual machine*: a computer in Meta's cloud that holds your files, memories and logins, kept apart from everyone else's. But it's Meta's computer. According to the [Muse Privacy Policy](https://muse.ai/privacy), a "Muse Confidential" option, which Meta is "designing to keep people's information private, even from Meta", is still to come.

### Get everything right

Meta writes that Muse "can and will still make mistakes" ([How We Built Safety Into Muse](https://security.muse.ai)). Muse reads web pages and emails, and some may be written to trick it, an attack called *prompt injection*. Check what it plans before you approve.

## What data Muse collects

The [Muse Privacy Policy](https://muse.ai/privacy) lists what Meta collects, on top of its usual privacy policy:

- **Your interactions:** your messages, Muse's replies, and messages Muse sends to other people for you. These "can include text, voice, photos" and information about you or others.
- **Files and memories:** anything you upload or create, plus your saved preferences, goals and scheduled tasks.
- **Data from Connectors and devices,** such as emails and calendar events.
- **Activity:** the features you use, "websites visited, actions and transactions", and when and how often.

### Ads

Meta says Muse "doesn't share your conversations or the data in your virtual machine with Meta ad systems", whichever accounts you add it to. Beyond ads, if Muse is in the same Accounts Centre as your Facebook or Instagram, Meta may combine your information across them, except where the policy limits it. Add Muse to a different account and, Meta says, your Muse data stays out of those apps.

### Training Meta's AI

This is the setting most people miss. Using your interactions to train Meta's AI "is on when you first use Muse". That includes data from your Connectors, and messages Muse sends to other people. Meta says it removes some personal details, such as names and phone numbers, first.

To turn it off, open Muse's **Settings**, go to **Data controls** and switch off the training toggle. Meta says "changes to this setting also apply to previous interactions".

## Can Muse see your photos, videos and documents?

Only the ones that reach it. Muse sees what you share in a chat, and files in the apps you connect, such as attachments in your email or posts you've saved on Instagram. Anything you share becomes part of your interactions, so it can be used for training unless you turn that off.

The safest place for a passport scan or a private photo is somewhere no agent is connected to. Hedgehog Bits has [its own camera and document scanner]({{ '/features/' | relative_url }}): photos, videos and scans go straight into the [encrypted]({{ site.baseurl }}{% post_url 2026-10-24-how-hedgehog-bits-encrypts-your-files %}) vault, never into your photo library or inbox. Sharing one out of the vault, or taking a screenshot of it, creates an ordinary copy again.

## Settings worth changing first

1. **Training:** turn it off in **Data controls**, as above.
2. **Connectors:** connect only what a task needs, and choose read-only access where you can. Disconnecting stops new data flowing, but what Muse already learnt may stay in its memories.
3. **Memory:** ask Muse what it remembers, and ask it to forget anything you'd rather it didn't keep. Meta says it forgets "to the best of its ability", and that after you delete a message, Muse may still remember what it learnt from it. {% include post-link.html slug="are-deleted-photos-really-gone" prefix="That's like " text="deleting a photo on iPhone" suffix=": the original is only one copy." %}

## Related

{% include post-link.html slug="what-is-instinct-ai" prefix="- " text="What is Instinct AI? What it does, its limits and privacy" %}
- [Which iPhone apps can see your photos and location?]({{ site.baseurl }}{% post_url 2026-11-29-which-iphone-apps-can-see-your-photos %})
{% include post-link.html slug="can-emails-track-you" prefix="- " text="Can emails track you? Mail Privacy Protection on iPhone" %}
{% include post-link.html slug="is-icloud-encrypted" prefix="- " text="Is iCloud encrypted? What Apple can and can't see" %}
