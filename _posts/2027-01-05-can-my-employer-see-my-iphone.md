---
title: "Can my employer see my iPhone? What work can and can't see"
description: >-
  Can my employer see my iPhone? Not your texts, calls or Safari history, but they may see
  your list of apps, and some can erase the phone. How to check yours.
tags: [privacy, how-to, iphone]
image:
  path: /assets/blog/manager-counting-closed-office-lockers-social.jpg
  width: 1200
  height: 630
  alt: "Illustration of an office with a wall of closed lockers. A manager with a clipboard counts them while an employee sits on a bench using a phone."
---

A new job often comes with a request about your phone: sign in to a work account on your own iPhone, or carry one of theirs. Before you say yes, or before you text a friend about your boss, it's fair to ask, "Can my employer see my iPhone?"

Apple publishes a list of what a workplace can and can't do, and the answer depends on whose phone it is and how it was set up.

<figure>
  <img src="{{ '/assets/blog/manager-counting-closed-office-lockers.webp' | relative_url }}" width="1344" height="756" alt="Illustration of an office with a wall of closed lockers in teal, sand and cream. A manager with a clipboard walks past counting them, while an employee sits on a bench using a phone.">
</figure>

## The short version

The system employers use to manage iPhones can't show them your messages, call history, personal email or Safari history, even on a phone they own. On many setups they can see a list of your apps, and on some they can erase the phone. Work accounts, office Wi-Fi and work VPNs are separate, and can show them more.

## What can't my employer see?

Employers control iPhones through *device management*, a system built into iOS. Whoever owns the phone, [Apple's list](https://support.apple.com/en-gb/guide/deployment/dep08f54fcf6/web) says it doesn't let them view:

- iMessage or SMS messages;
- phone or FaceTime call logs;
- personal mail, calendars, contacts, notes and reminders;
- Safari history;
- how often you use each app.

Microsoft says much the same about Intune, its own management service, and adds [passwords and photos](https://learn.microsoft.com/en-us/intune/user-help/enrollment/data-visibility) to the things an organisation can't see.

## What can they see and do?

There are three common setups. *User Enrolment* is Apple's lighter version, designed for phones that belong to the employee. *Device Enrolment* gives the employer more control, and can be used on your own phone too.

| | Your phone, User Enrolment | Your phone, Device Enrolment | Company phone, fully managed |
|---|---|---|---|
| See all your apps | No, only work ones | Yes | Yes |
| See your phone number and serial number | No | Yes | Yes |
| Erase the whole phone | No, only work data | Yes | Yes |
| Find its location | No | No | Only in Managed Lost Mode |

*Managed Lost Mode* is for missing phones. Apple says an organisation "can't track the location of the device without locking it and displaying a notification" ([Apple Support](https://support.apple.com/en-gb/102291)). A work app can still ask for your location like any other app, so check [who can see your location]({{ site.baseurl }}{% post_url 2026-12-02-who-can-see-my-location-on-iphone %}).

If you're asked to add your own phone, ask IT which of the two enrolments it is. The sign-in can look the same for both.

## How to check your iPhone

1. Open **Settings** and look at the top of the main page. A company phone that's *supervised*, meaning under the fullest control, says so there.
2. Go to **Settings → General → VPN & Device Management**. If you don't see any profiles, no device management profiles are installed. If there's one, tap it to see what it changes.

Your own phone can't be switched to supervised without you noticing, because it has to be erased first. If you find a profile that isn't from work, see [can someone spy on my iPhone]({{ site.baseurl }}{% post_url 2026-12-03-can-someone-spy-on-my-iphone %}).

## Other ways your employer can see more

- **Work accounts.** Email, chat and files in a work account belong to your employer's system, whichever phone you read them on. Treat them as something your employer can open.
- **Your connection.** Office Wi-Fi and a [VPN from work]({{ site.baseurl }}{% post_url 2026-11-26-what-a-vpn-does-and-does-not-do %}) can show which websites you visit, even though nobody at work can open your Safari history remotely. On a supervised phone, Apple says you might see a message that your organisation "can monitor your internet traffic".
- **The phone itself.** If your employer manages the whole phone, IT can [clear its passcode remotely](https://support.apple.com/en-gb/guide/deployment/dep789n2k1qp/web). Someone holding a company phone could then open it and look through it by hand.

So keep private photos and documents off a company phone. An encrypted vault such as Hedgehog Bits protects what's inside it, but the app would still be on the list of apps your employer sees.

## Can work wipe my personal phone?

If it's under Device Enrolment, yes, as the table shows. It can also happen with no profile at all: if your work email runs on Microsoft Exchange and you added it to the iPhone's own Mail app, a wipe sent to it can erase "all data on the device", photos included. In the Outlook app, the same command clears only Outlook ([Microsoft](https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/exchange-activesync/remote-wipe-on-mobile-phone)). If you're offered the choice, use Outlook, and keep a backup of your own.

## When you leave the job

On your own iPhone, you can remove the work setup yourself in **VPN & Device Management**. The work apps and settings go with it, so first save anything personal you kept in them.

Before you hand back a company phone, move your own photos off it, sign out of your Apple Account and ask IT whether they want it erased.

## Do they have to tell you?

In the UK, as a rule, yes. The Information Commissioner's Office tells employers: "You must inform workers about device monitoring". It also says they should make sure they aren't capturing workers' private use of their own devices ([ICO](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/employment/monitoring-workers/specific-data-protection-considerations-for-different-ways-or-methods-of-monitoring-workers)). Rules vary in other countries. Wherever you are, you can ask for the policy in writing before you enrol.

## Related

- [Can someone spy on my iPhone? What to check]({{ site.baseurl }}{% post_url 2026-12-03-can-someone-spy-on-my-iphone %})
- [Which iPhone apps can see your photos and location?]({{ site.baseurl }}{% post_url 2026-11-29-which-iphone-apps-can-see-your-photos %})
- [Incognito mode: what it does and what it doesn't]({{ site.baseurl }}{% post_url 2026-11-10-what-incognito-mode-does-and-does-not-do %})
