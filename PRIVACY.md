# Tallscreen: Privacy Policy

Last updated: 22 December 2026.

Tallscreen is a browser extension that moves the live chat under the video on
Twitch, YouTube and Kick, for tall and vertical screens.

**If you only use the free features, Tallscreen sends nothing about you to
anyone.** There is no analytics, no tracking, no advertising, and no data
broker. The Pro version is sold through a license server I run myself, and
it is contacted only once you start the free trial, buy Pro, enter a code or
sign in. What follows describes precisely what the extension stores and what
leaves your browser, so that nothing has to be taken on trust.

## What is stored, and where

| What | Where | Why |
| --- | --- | --- |
| Your settings (layout, chat position, site bars, chat modules, language, theme) | Your browser's own **sync storage** | So the extension behaves the way you set it, on every machine where you are signed in to your browser |
| Whether you have already seen the guided tour, and whether you answered the review prompt | Same | So you are not shown them twice |
| Your Pro status (paid yes/no, trial start date) and, once you have started the trial, bought Pro or signed in, a random identifier for this browser | Your browser's **local storage** | So the extension knows whether Pro is on without asking the network on every page. The identifier is what the license server knows this browser by |
| Whether the free trial was already used | Your browser's sync storage | So the trial is offered once |
| The date you installed the extension | Your browser's local storage | To decide when the review prompt may appear, two weeks later |
| Twitch channels checked for a vertical stream: the channel name, yes or no, and the date. At most 200, each forgotten after a week | Your browser's local storage | To show the vertical stream button only on channels that have one, without asking Twitch again on every visit |
| Channels you gave their own settings: the channel name, the web address of its picture and those settings. Only the ones you turn this on for | Your browser's local storage | So those channels keep the layout you chose for them. The picture itself is loaded from the site it belongs to (Twitch, YouTube or Kick) when the popup or the settings page shows it. Remove them any time from the settings page |
| Twitch channels already switched to their vertical stream automatically in the current tab | The tab's own session storage, erased when the tab is closed | So that going back to the desktop site is never undone by a new automatic switch |

All of this lives inside your browser. Your settings are never uploaded
anywhere by Tallscreen. If you use your browser's account sync, they travel
through your browser vendor's own sync service, under their privacy policy,
exactly like your bookmarks. Your license key is never stored in your
browser.

Deleting the extension deletes all of it from your browser. What the license
server keeps, if you used Pro, is described below.

## What leaves your browser

Three things, and the first one only if you use Pro.

### 1. The license server, for Pro

Pro, the free trial and signing in are handled by a server I run myself, at
`license.romskidd.cc`. **If you never start the trial, never buy Pro, never
enter a code and never sign in, your browser never contacts it**: it has no
identifier to send.

What your browser sends to it, and when:

- **A random identifier for this browser**, made the first time you start
  the trial, buy Pro, enter a code or sign in. It is a random number and says
  nothing about you. After that the extension asks the server whether the
  license or the trial of that identifier still stands: once a day at most,
  and every few seconds for up to twenty minutes after you open the payment
  page, while the Pro page stays open, so that Pro turns on as soon as the
  payment is confirmed.
- **The email address you type to sign in**, when you sign in to a license on
  another browser, and the six-digit code you received at that address.
- **A license key or a code**, if you type one on the Pro page.
- **A name for the browser**, if you give it one when you sign in ("Work
  laptop"). The box is optional.

What the server keeps:

- for a license: its key, its date, the reference of the payment at Stripe,
  and **the email address of the purchase**;
- for each browser a license is used on (five at most): its random
  identifier, the name you gave it, and two dates (activated, last seen);
- for a trial: the browser's random identifier and the trial's two dates. A
  trial has no email address;
- to limit abuse: counters that hold a keyed, one-way fingerprint of the IP
  address or of the email address typed, which cannot be turned back into
  either, and which expire within a day.

An email address typed to sign in is not kept as such, unless it is the
address of a purchase. The email address of a purchase is used for your
license and nothing else: it is how you sign in on another browser, and how I
find your license when you write to me. There is no mailing list.

A license has no end date, so its record is kept until you ask me to delete
it. Write to the address below: I can erase the email address and the browser
names of a license; its key keeps working.

**Payment.** Pro is a one-time payment made on a page hosted by **Stripe**,
which opens in a tab. You give Stripe your email address and your card
details; Tallscreen never sees your card, and neither does my server. Stripe
tells my server that a payment went through, for which browser, and with
which email address. Stripe's privacy policy: https://stripe.com/privacy

**Who else handles this data**, each for its own part only:

- **Stripe** takes the payment.
- **Resend** (resend.com) sends the two emails the server writes: your
  license key when you buy or ask for it, and the six-digit sign-in code. It
  sees the address and the content of those emails.
- **Cloudflare** hosts the license server and its database, and so handles
  the requests your browser makes to it, with their IP address.

**In Firefox**, none of this is sent until you agree: Firefox asks you, in
the click that needs it (starting the trial, buying, signing in). If you
refuse, the trial still starts, kept in your browser only.

### 2. Vertical stream detection, on Twitch only

Some Twitch channels offer a second, vertical (9:16) stream. When you open a
Twitch channel page, Tallscreen asks **Twitch's own servers** whether that
channel currently has one, using the same public, anonymous requests that
Twitch's video player makes: a playback token from `gql.twitch.tv`, then the
list of available video formats from `usher.ttvnw.net`.

These requests carry the **name of the channel you opened** and nothing about
you: no account, no Twitch cookies (they are sent without credentials), no
identifier. They go to Twitch, the site you are already on, and never to
me. The answer (yes or no) is kept in your
browser as described above.

### 3. The picture of a channel

The popup and the settings page show the picture of the channel you are on,
and of the channels you gave their own settings. Your browser loads that
picture from the image servers of the site it belongs to (Twitch, YouTube or
Kick), as the site's own page already does. Nothing goes to me.

## What the extension reads on the pages you visit

Tallscreen runs on `twitch.tv`, `youtube.com` and `kick.com` only. It is
declared for those three sites and cannot run anywhere else.

On those pages it reads the **structure** of the page: the size of the video
player, the position of the chat column, the name and picture of the channel,
the viewer count if you asked to keep it in sight, and, when the Smart mode for pinned
messages is turned on, the content of the banners at the top of the chat, in
order to tell a poll from a pinned message from a sponsored promotion.

This reading happens entirely inside your browser, and the result never leaves
it. Tallscreen does not read your private messages, does not read what you
type, and does not record what you watch.

## Permissions, and why each one exists

- **storage**: to remember your settings. Nothing else.
- **activeTab**: so the popup can ask the page you are looking at which site
  it is and whether the layout is currently active. It grants nothing beyond
  the tab you are on, and only while you use the extension.
- **Access to twitch.tv, youtube.com and kick.com**: to place the chat under
  the video. This is the whole purpose of the extension.

Tallscreen asks for no other permission. It has no access to your history,
your bookmarks, your passwords, or any other site.

## Children

Tallscreen is not directed at children. Buying Pro requires being old enough
to make a purchase where you live.

## Changes

If this policy ever changes, the new version will be published at this same
address, with its date. Meaningful changes will also be noted in the
extension's release notes.

## Contact

Questions, or a request about your data: **tallscreen@romskidd.cc**

Bug reports and feature requests are best filed as issues on the project's
GitHub repository, where they stay visible and get answered in public.
