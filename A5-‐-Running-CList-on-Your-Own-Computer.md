## Two Separate Choices

Where CList *runs from* and where your *account data lives* are two independent choices. Mixing
them up is the most common source of confusion, so here's the short version before the how-to.

- **Where CList runs from** — the hosted site ([clist.mooc.ca](https://clist.mooc.ca)), a
  self-contained app on your own computer, or raw files you saved and open directly in your
  browser. This only affects how you start CList.
- **Where your account data lives** — a real Account Server (`kvstore.mooc.ca` by default), or
  **Local** storage that never leaves the browser you're using. This is the same choice everywhere
  you run CList from, via **Change Account Server** in the login pane.

## The Default Experience

The first time most people use CList, they open [clist.mooc.ca](https://clist.mooc.ca) and
register. That's the default: hosted site, real Account Server. Nothing else to think about.

If you'd rather nothing leave your computer at all, open the login pane and click
**Change Account Server**, then choose **Local**. Your account, feeds, and settings then live
only in this browser's storage — no Account Server involved. The trade-off: Collab, shared
annotations, following, and peer-to-peer chat all need a real server to reach you, so those
aren't available in Local mode, and you can't use the same Local account from another device or
browser.

Both of these work the same way whether you're on the hosted site or running CList on your own
computer, below.

## Running CList on Your Own Computer

See **About CList** → [Download & instructions](https://clist.mooc.ca/desktop.html) for the full
walkthrough. There are two ways to do it:

**A self-contained app.** Download a prebuilt app for your platform from the
[Releases page](https://github.com/Downes/CList/releases/latest) (or build one yourself from
source) and double-click it. It starts a small local server on your own machine and opens CList
in your browser automatically — the local server is there so things like logging in and
connecting services such as Mastodon work the same way they do on the hosted site. See
[how desktop mode works](https://clist.mooc.ca/desktop-how-it-works.html) for why.

**Just the files.** Download the [repository as a ZIP](https://github.com/Downes/CList/archive/refs/heads/main.zip),
unzip it, and open `index.html` directly in your browser — no install, no local server, nothing
to run. This is the simplest option if you just want CList available offline.

Either way, once CList opens you get the same **Change Account Server** choice described above —
a real Account Server, or Local-only storage.

## Technical Notes

For anyone curious about the plumbing, or contributing to CList:

- Auth tokens are stored as a real browser cookie when talking to a real Account Server over
  `http(s)`, and in `localStorage` when running in Local mode or when CList is opened via
  `file://` (where `document.cookie` doesn't work at all). Cookies are preferred for real servers
  because they're harder for an XSS bug to exfiltrate than `localStorage`.
- Logging into a real Account Server from the plain-files (`file://`) option is currently blocked
  by the Account Server's CORS policy, which doesn't yet allow-list the `file://` origin. The
  self-contained app doesn't have this problem — its local server proxies those requests, which is
  one of the two things it's actually for (see "how desktop mode works" above). Opening this up
  for the plain-files option is a possible future change, pending a look at the security
  trade-offs of allow-listing `file://` origins.
