# Tallscreen: Privacy Policy

Last updated: 19 October 2026.

Tallscreen is a browser extension that moves the live chat under the video on
Twitch, YouTube and Kick, for tall and vertical screens.

**Tallscreen does not collect, sell, or share your personal data.** There is
no analytics, no tracking, no advertising, and no third-party data broker.
What follows describes precisely what the extension stores and what leaves
your browser, so that nothing has to be taken on trust.

## What is stored, and where

| What | Where | Why |
| --- | --- | --- |
| Your settings (layout, chat position, site bars, chat modules, language, theme) | Your browser's own **sync storage** | So the extension behaves the way you set it, on every machine where you are signed in to your browser |
| Whether you have already seen the welcome window, and whether you answered the review prompt | Same | So you are not shown them twice |
| A cached copy of your Pro status (paid yes/no, trial start date) | Your browser's **local storage** | So the extension does not have to ask the network on every page |
| The date you installed the extension | Your browser's local storage | To decide when the review prompt may appear, two weeks later |
| Twitch channels checked for a vertical stream: the channel name, yes or no, and the date. At most 200, each forgotten after a week | Your browser's local storage | To show the vertical stream button only on channels that have one, without asking Twitch again on every visit |
| Twitch channels already switched to their vertical stream automatically in the current tab | The tab's own session storage, erased when the tab is closed | So that going back to the desktop site is never undone by a new automatic switch |

All of this lives inside your browser. Tallscreen never uploads it anywhere.
If you use your browser's account sync, your settings travel through your
browser vendor's own sync service, under their privacy policy, exactly like
your bookmarks. Tallscreen has no server of its own.

Deleting the extension deletes all of it.

## What leaves your browser

Two things.

### 1. The licence check, for payment

The Pro version is handled by **ExtensionPay** (extensionpay.com), which in
turn uses Stripe for payment. To know whether your copy is licensed,
Tallscreen asks extensionpay.com about an anonymous key generated on your
machine at install time. Your name, your email and your card details are
handled by ExtensionPay and Stripe on their own pages, never by Tallscreen,
which never sees them.

- ExtensionPay privacy policy: https://extensionpay.com/privacy
- Stripe privacy policy: https://stripe.com/privacy

If you never buy the Pro version and never start the free trial, this exchange
still happens in order to answer "is this copy licensed?", and it carries
nothing but that anonymous key.

### 2. Vertical stream detection, on Twitch only

Some Twitch channels offer a second, vertical (9:16) stream. When you open a
Twitch channel page, Tallscreen asks **Twitch's own servers** whether that
channel currently has one, using the same public, anonymous requests that
Twitch's video player makes: a playback token from `gql.twitch.tv`, then the
list of available video formats from `usher.ttvnw.net`.

These requests carry the **name of the channel you opened** and nothing about
you: no account, no Twitch cookies (they are sent without credentials), no
identifier. They go to Twitch, the site you are already on, and never to
Tallscreen, which has no server. The answer (yes or no) is kept in your
browser as described above.

## What the extension reads on the pages you visit

Tallscreen runs on `twitch.tv`, `youtube.com` and `kick.com` only. It is
declared for those three sites and cannot run anywhere else.

On those pages it reads the **structure** of the page: the size of the video
player, the position of the chat column, and, when the Smart mode for pinned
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

Tallscreen is not directed at children and collects no data from anyone,
including children.

## Changes

If this policy ever changes, the new version will be published at this same
address, with its date. Meaningful changes will also be noted in the
extension's release notes.

## Contact

Questions, or a request about your data: **romskidd@gmail.com**

Bug reports and feature requests are best filed as issues on the project's
GitHub repository, where they stay visible and get answered in public.
