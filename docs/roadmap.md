# Roadmap

> Copied from Magpie's source repo, which is private. References to files
> and functions are left as plain names rather than links, because the code
> they point at is not in this repo.

Things Magpie could do and doesn't, written down so they stop being
remembered badly. Nothing here is a promise, and nothing here is scheduled —
it is a list of problems worth solving, sorted by how much solving them would
change the program.

Every entry leads with **the problem**, because a feature that cannot name the
failure it fixes does not belong in Magpie any more than it belongs in the
README. Anything that turns out not to be worth doing moves to
[Parked](#parked) with the reason, so it does not get re-argued from scratch
in six months.

## How to read an entry

| Field | Means |
| --- | --- |
| **The problem** | What someone has to do today instead, and why that is bad |
| **What to build** | The shape of the answer, not the implementation |
| **Where it lands** | The modules that would change |
| **Size** | Rough: an evening, a weekend, a week |

Tick a box when it ships. Move the entry into the README when it does, and
delete it from here — this file holds what Magpie *isn't*.

## The list

| | |
| --- | --- |
| | **The big two** |
| 1 | ["Send it to…" — flows for the places files go](#1-send-it-to--flows-for-the-places-files-go) |
| 2 | [Trim and crop — the content Magpie cannot touch](#2-trim-and-crop--the-content-magpie-cannot-touch) |
| | **Worth doing next** |
| 3 | [Hardware acceleration beyond NVIDIA](#3-hardware-acceleration-beyond-nvidia) |
| 4 | [A results ledger](#4-a-results-ledger) |
| 5 | [A CLI, and Explorer's right-click menu](#5-a-cli-and-explorers-right-click-menu) |
| 6 | [AV1 on the Shrink tab](#6-av1-on-the-shrink-tab) |
| | **Small wins** |
| 7 | [Thumbnails in the queues](#7-thumbnails-in-the-queues) |
| 8 | [Subtitle burn-in](#8-subtitle-burn-in) |
| 9 | [The queue survives a restart](#9-the-queue-survives-a-restart) |
| 10 | [Clipboard watcher on Download](#10-clipboard-watcher-on-download) |
| 11 | [Dedupe by content, not by URL](#11-dedupe-by-content-not-by-url) |
| 12 | [A Magpie extension for Chrome and Edge](#12-a-magpie-extension-for-chrome-and-edge) |
| 13 | [A Reddit post, saved whole: media, text and comments](#13-a-reddit-post-saved-whole-media-text-and-comments) |
| | **Needs thinking first** |
| 14 | [Silent updates for a copy installed for all users](#14-silent-updates-for-a-copy-installed-for-all-users) |
| 15 | [Quiet Music Chapters, absorbed into Magpie](#15-quiet-music-chapters-absorbed-into-magpie) |
| | [**Watching**](#watching) — other projects worth reading for ideas |
| | [**Parked**](#parked) — considered, and not obviously worth it |

---

## The big two

The ones that change what Magpie is, rather than what it has.

### 1. "Send it to…" — flows for the places files go

- [ ] **The problem.** The tabs are verbs because that is what people arrive
  with. But the verb most people actually arrive with is *"I need to post
  this somewhere"*, and Magpie makes them translate that into a codec, a
  size cap, a resolution and an aspect ratio by hand — four lookups on four
  websites before they can touch a dropdown. Nobody thinks *"H.264 at 1080p
  in 9.8 MB"*. They think *"Discord"*.

  **What to build.** Not a tab any more — the *Flow*
  page already runs steps and saves them under a name, and Magpie's own
  flows would sit in that list beside yours. What is left is the table
  behind them, and the built-in profiles each step would name:

  | Target | What it means |
  | --- | --- |
  | Discord | ≤10 MB, or 25 / 500 MB with Nitro; H.264 MP4 |
  | Instagram Reels / TikTok | 9:16, ≤90s, H.264 |
  | X | ≤512 MB, ≤140s, ≤1080p |
  | Email | ≤20 MB, and playable on anything |
  | Premiere | the H.264-or-ProRes logic the README already explains at length |

  So the work is the numbers and keeping them right, plus built-in profiles
  for Shrink and Resize to hang them on — `ProfileSet` already takes a
  `builtin=` tuple and a module-level dict, which is how Convert's own four
  work. The aspect-ratio targets still want
  [Trim and crop](#2-trim-and-crop--the-content-magpie-cannot-touch).

  **Where it lands.** A flows table in `flows.py`, built-in profiles beside
  the ones in `codecs.py`.

  **Size.** A weekend to get the targets right, and forever to keep them
  right — which is the real cost, and the reason to write them down in one
  table rather than spread through a panel.

### 2. Trim and crop — the content Magpie cannot touch

- [ ] **The problem.** All four tabs change a file's format, its dimensions or
  its weight. None of them change what is *in* it. "I need thirty seconds of
  this" and "make this vertical" are two of the most common things anyone
  wants from a video, and both send you to another program — which is exactly
  the three-programs-and-six-tabs problem Magpie exists to end.

  **What to build.** A **Trim** tab: in and out points, and a crop or an
  aspect-ratio target. Two honest modes, chosen and explained rather than
  guessed:

  | Mode | What it costs |
  | --- | --- |
  | **Copy** (`-c copy`) | Instant and lossless, but the cut snaps to the nearest keyframe — so it lands near where you asked, not on it |
  | **Exact** | Re-encodes, so the cut is frame-accurate and the file is a generation down |

  This wants the same treatment *About two-pass*
  gets: say which one ran and why, rather than picking silently.

  **The Download-side payoff is larger than the editing one.** yt-dlp's
  `--download-sections "*1:30-2:00"` fetches only that range, so a trim set
  before the download saves the bandwidth and the disk as well as the
  scrubbing. That makes trim a control on the Download tab too, not only a
  tab of its own.

  **Where it lands.** New tab in `app.py`, `-ss`/`-to`/`-vf crop` in the
  job builders, `--download-sections` in `download_args`.

  **Size.** A week, mostly because setting in and out points without a
  preview is miserable — see
  [Thumbnails and preview](#7-thumbnails-in-the-queues).

---

## Worth doing next

High value, and each one contained enough to finish in a sitting or two.

### 3. Hardware acceleration beyond NVIDIA

- [ ] **The problem.** `codecs.py` offers NVENC and
  nothing else, so hardware encoding is for people with an NVIDIA card and
  software-only for everyone else. That excludes every Intel laptop — QSV has
  been on essentially every chip since 2015 — and every AMD card.

  **What to build.** Offer only what this machine can actually do — the same
  move `about_report` already makes for the tools it found.

  **Two things this entry used to say have been measured and were wrong**,
  so they are written down in [Benchmarks](benchmarks.md) rather than left
  here to be believed:

  - *"Probe `ffmpeg -encoders`."* That lists what the **build** carries, not
    what the machine can run — a full build offers QSV and AMF everywhere and
    fails at run time for most people, which is this entry's own complaint
    about NVENC, three times over. The probe has to be a five-frame trial
    encode to `null`, which separates them cleanly and costs about half a
    second each.
  - *"`-hwaccel auto` on the decode side by default."* Measured on a 4K
    H.264 source it was **5.7× slower** decoding, **33% slower** into
    `libx264`, and a wash into ProRes. Hardware decode puts frames in GPU
    memory and a software encoder needs them back, and that readback costs
    more than the decode saves. Not a default, and not the free win this
    entry claimed. It belongs with a *hardware* encoder, where the frames
    never leave the card — which makes it part of the QSV/AMF work rather
    than a cheap thing to do first.

  What survives is the original complaint: hardware encoding is NVIDIA-only,
  which excludes every Intel laptop — QSV has been on essentially every chip
  since 2015 — and every AMD card.

  **Where it lands.** `codecs.py`, `external.py` for the probe, About box.
  The probe wants a background thread and a cached answer, not the startup
  path.

  **Size.** A weekend to add and test QSV/AMF tiers, now that the evening
  that was supposed to come first turned out not to exist.

### 4. A results ledger

- [ ] **The problem.** The Activity pane — Output, in the Classic layout — is
  the only record of what happened, and it dies with the window. There is no memory across sessions of what ran,
  what came out, where it went, or whether it worked. *"Where did that file
  go"* and *"did the third one of those forty fail"* both currently mean
  scrolling a log, if the log is even still there.

  **What to build.** One row per finished item — what it was, what came out,
  how big, how long, pass or fail. Double-click opens the file, right-click
  opens its folder, re-runs it, or sends its output to another tab.

  It costs almost nothing to collect:
  `_worker` already gathers the `produced` paths
  for every job and throws them away once clash detection has read them.

  **Where it lands.** `runner.py` reports it, a new pane or dialog in
  `app.py`, JSON beside the profiles.

  **Size.** A weekend.

### 5. A CLI, and Explorer's right-click menu

- [ ] **The problem.** `entry.py` handles `--check` and
  `--backend` and nothing else, so Magpie cannot be scripted, scheduled, or
  pointed at a folder — which is a strange thing to be true of a program
  descended from three `.bat` files you dragged files onto.

  **What to build.**

  ```
  Magpie.exe shrink --mb 10 clip.mp4
  Magpie.exe convert --profile "Mezzanine (ProRes 422 HQ)" *.mov
  ```

  The vocabulary is already written: profiles are named and saved as JSON, so
  the CLI's arguments are the names people have already chosen.

  The real prize is what it unlocks — **Explorer's context menu**. Right-click
  any video, *Magpie → Shrink to 10 MB*. That is the whole app, minus the
  window, at the exact point where people meet their files.
  `installer/Magpie.iss` is where it would be
  registered, and the portable copy should be able to register and unregister
  itself from Tools.

  **Where it lands.** `entry.py`, `Magpie.iss`, a Tools menu entry.

  **Size.** A weekend for the CLI. The shell integration is a day and a lot
  of care about uninstalling cleanly.

### 6. AV1 on the Shrink tab

- [ ] **The problem.** Shrink's whole job is *fit inside N MB and look as good
  as possible*, and it does it with H.264 — a codec from 2003. SVT-AV1 at the
  same bitrate looks meaningfully better, often on the order of 30%. This is
  the one tab where the codec choice directly serves the tab's stated
  purpose, and it is the tab with the least codec choice.

  **What to build.** SVT-AV1 as an option on Shrink, with the honest warning
  attached: it is slower, and it will not play everywhere H.264 plays. Which
  makes it a choice rather than a default — and makes it wrong for the
  Discord target in
  [Send it to…](#1-send-it-to--flows-for-the-places-files-go), which needs
  universal playback more than it needs the last 30%.

  **Where it lands.** `codecs.py`, the shrink job builder.

  **Size.** An evening.

---

## Small wins

### 7. Thumbnails in the queues

- [ ] **The problem.** It is a media tool whose queues are lists of filenames.
  Working out which of forty rows is the wrong one means reading forty names.

  **What to build.** A small thumbnail column. Pillow is already bundled and
  ffmpeg can pull a frame, so nothing new has to be fetched. A larger preview
  on hover or click.

  This is also what makes [Trim](#2-trim-and-crop--the-content-magpie-cannot-touch)
  bearable, so the two are worth doing in that order.

### 8. Subtitle burn-in

- [ ] **The problem.** Magpie downloads subtitles and then cannot burn them
  in. Soft subtitles vanish on Instagram, on TikTok, and on import to
  Premiere — which are three of the places the files are going.

  **What to build.** `-vf subtitles=` on the Convert tab, taking either an
  embedded track or a sidecar `.srt`/`.vtt`.

### 9. The queue survives a restart

- [ ] **The problem.** Convert rows each carry the settings that were showing
  when they went in — that is the whole point of the queue, and it is real
  work to assemble. A crash, an update, or a mis-clicked close throws all of
  it away.

  **What to build.** Write the queue to `profiles/` with everything else, and
  offer it back on the next launch rather than restoring it silently.

### 10. Clipboard watcher on Download

- [ ] **The problem.** Copy a link, switch to Magpie, click Paste. The middle
  step is the program asking to be told something it could have noticed.

  **What to build.** An opt-in *Watch the clipboard* tick: a copied URL
  appends itself to the box. Off by default — a program that reads your
  clipboard unasked is not a good neighbour.

  **The smaller answer shipped first.** Magpie now looks once, when it
  comes to the front with the link box empty, and *offers* a copied link
  rather than taking it. Build the watcher only if that turns out not to
  be enough. [yoinks](#watching) has the same idea on its own list.

### 11. Dedupe by content, not by URL

- [ ] **The problem.** `Skip already downloaded` keys on the URL, so two links
  to the same asset both land and you get it twice under two names.

  **What to build.** Hash what arrives, and say so when a new file matches
  one already in the destination. Say, not delete.

### 12. A Magpie extension for Chrome and Edge

- [ ] **The problem.** Since Chrome 127, App-Bound Encryption means no
  program but the browser can read Chrome's or Edge's cookies, so **Read
  from a browser** only works for Firefox. Today's way round it is an
  export: Get cookies.txt LOCALLY saves a site's cookies to Downloads and
  Magpie picks the file up as it comes to the front
  (*Exported cookies are picked up*).
  It works - IMDb's images need it - but it is a click in the browser
  every time a session goes stale, and a sign-in passing through Downloads.

  **What to build.** A Magpie extension that Magpie asks for one site's
  cookies when a download needs them, over Chrome's **native messaging** -
  only that extension can talk to Magpie, and no port is opened. Started
  from Get cookies.txt LOCALLY, which is MIT-licensed: its cookie reading
  is the part worth keeping, with its notice kept. Then:
  - the native host: `Magpie.exe --native-host`, registered under
    `HKCU\Software\Google\Chrome\NativeMessagingHosts` and Edge's
    equivalent, by the installer and by a portable copy for itself, and
    taken out on uninstall;
  - the extension's ID pinned with a `key` in its manifest, so an unpacked
    copy and the store's are the same extension to the host;
  - site access asked for per site (`optional_host_permissions`), never
    every site at once;
  - **The Magpie extension** as a fourth source in the cookie assistant,
    with a check that it is connected, and a download that fails for want
    of a sign-in asking it before giving up;
  - a **Send this site to Magpie** button in the extension, for doing it
    by hand.

  **Publishing.** The Chrome Web Store developer account is paid for. An
  extension asking for `cookies`, site access and `nativeMessaging` gets an
  in-depth review - days to weeks - and needs a privacy policy URL (a page
  in the releases repo: cookies go to Magpie on the same computer and
  nowhere else) and a line justifying each permission. The same package
  goes to Edge Add-ons, free. Firefox needs none of it: its cookies can be
  read already.

  **Where it lands.** A new `extension/` folder, `entry.py` for the host,
  `gui/cookies.py`, `installer/Magpie.iss`.

  **Size.** Two days for the extension and Magpie's side; the store's
  review on top, so Magpie's side ships in the release after it is
  approved.

### 13. A Reddit post, saved whole: media, text and comments

- [ ] **The problem.** A Reddit link goes to gallery-dl, which saves the
  post's images and videos and nothing else. With **Save metadata JSON**
  ticked, the post's title and body text come along too, but only as a raw
  `.json` beside each file. The comments, which are often why the post is
  worth keeping, are not saved at all, and nothing ties the pieces together
  into something you can open and read. Posts get deleted and threads get
  locked, and today saving one means a web tool for the text and Magpie for
  the media, with two folders that don't know about each other.

  **What to build.** A **Save the post and its comments** choice for Reddit
  rows, beside the Galleries card's media choice. It writes one folder per
  post:
  - **the media**, as gallery-dl saves it now: images, galleries, GIFs, and
    v.redd.it videos with their sound joined in by ffmpeg (check that this
    happens with Magpie's gallery-dl setup, since v.redd.it keeps picture
    and sound apart);
  - **the post**: title, author, subreddit, score, date, flair, body text,
    and the link it points to if it is a link post;
  - **the comments**, nested under their parents, each with author, score
    and date, and `[deleted]` / `[removed]` ones left out or kept as a
    placeholder, whichever you choose;
  - **a page to read it on**, in the format you pick:
    - **HTML** (`index.html`, the default): opens offline, shows the images
      and videos from the folder's own copies, and folds comment threads;
    - **Markdown** (`post.md`): the same, for notes apps and Obsidian;
    - **plain text** (`post.txt`): replies shown by indenting;
    - **PDF**: the HTML page printed by Edge, which every copy of Windows
      11 has (`msedge --headless --print-to-pdf`), so nothing new to bundle;
    - **JSON** (`post.json`): Reddit's own data, nested `replies` and all,
      for anyone who wants to process it.

  Options, under More options with the rest of the set-once settings:
  - **how many comments**: none, the top N, or all, with a depth limit for
    long reply chains;
  - **sorted by** Reddit's own orders (best, top, new, controversial, old,
    Q&A);
  - **media linked in comments** (imgur and i.redd.it links people reply
    with), off by default; gallery-dl's Reddit `comments` setting already
    finds these.

  **How it works.** Adding `.json` to a post's link returns the post and its
  comment tree, and that is the whole of the reading. Big threads hide some
  replies behind "load more comments" placeholders, each one another request
  to `api/morechildren`. Magpie fetches them up to the comment limit, spaced
  by the Galleries card's **Seconds between requests**, because Reddit caps
  requests made without its official API. The Reddit sign-in Magpie already
  takes from cookies (`cookies.py`) makes private and NSFW subreddits work,
  and also raises that cap.

  Keep it to one post per link. Saving a thread you're reading is the
  normal use; bulk-saving a subreddit's text is where Reddit's terms object,
  and gallery-dl already covers a subreddit's media.

  **Where it came from.** Reddinbox's free
  [Reddit thread downloader](https://reddinbox.com/free-tools/download-reddit-thread)
  saves a thread's text and comments (up to 500, nested, with author, score
  and date) as Markdown, TXT, PDF or JSON. It saves no media, gives no
  choice of depth or sort, allows 5 threads a day without an account, runs
  on their server, and its terms forbid automated use. So Magpie can't call
  it; this entry is its formats done locally, with the media and the
  options it doesn't have.

  **Where it lands.** A new `magpie/reddit_archive.py` (fetch, expand,
  write each format), `jobs/download.py` (run it after gallery-dl, in the
  same folder), `routing.py`, the Galleries card in `gui/ui/download.slint`
  and `gui/download.py`, and `settings.py`.

  **Size.** A weekend: the fetching is small, and the HTML page, with its
  folding and local media, is most of it. PDF and the other formats are an
  evening on top.

---

## Needs thinking first

### 14. Silent updates for a copy installed for all users

- [ ] **The problem.** A copy installed for all users lives under Program
  Files, where only an administrator can write, so every update is a
  Windows permission prompt. Install Updates Automatically cannot keep its
  promise there: since 2026.11.18 such a copy downloads the installer
  ahead and waits for someone to click Install and answer the prompt. A
  PC where Magpie is installed for everyone is exactly the one where
  nobody wants to be asked, and where a forgotten copy falls furthest
  behind.

  **What to build.** What Chrome and Edge do: something that already runs
  with the rights to install, set up once by the installer when the
  administrator is there to say yes. The shape, to be argued with:

  - The all-users installer registers a scheduled task running as the
    system account, under a `\TommyDoesEverything\` task folder, and the
    uninstaller removes it. Just-me installs never get one; they already
    update silently.
  - The task runs the updater from the program folder, where nobody but an
    administrator can write. It reads the manifest itself, downloads the
    installer into a folder only administrators can write to, checks its
    SHA-256 against the manifest, and runs it silently.
  - It takes nothing from the person using Magpie: no path, no file, no
    version that is not the manifest's newest. A task running as the
    system account that does what a user's file tells it is a way for
    anyone on the PC to become an administrator.
  - It installs only when no copy is open in any session (the installer
    already waits on the `TommyDoesEverything.Magpie` mutex), so it runs at
    logon and daily, and tries again later rather than closing anyone's
    window.
  - Whether it happens is the machine's choice, not one person's: a box in
    the all-users installer, kept in the machine-wide part of the
    registry. On such a copy the tick in Versions shows that choice
    rather than changing it.

  **What has to be settled first.**

  - **Signing.** Today the only proof an update is genuine is the hash in
    a manifest fetched from GitHub. With a person answering a prompt there
    is a human in the loop; silently, as the system account, a stolen
    GitHub account would run its code on every such PC. A signed
    installer, checked before it runs, may have to come first.
  - **One updater for every TommyDoesEverything app, or one each.** Every
    app installed for all users has the same problem. A shared updater is
    a convention for them all, so it is decided with the other apps, not
    here alone.
  - **What runs it.** `Magpie.exe` in an updater mode reuses the
    download and hash code already tested, but unpacks a full copy of
    Python as the system account to fetch one file. A small separate
    updater is less code running with those rights.

  **Where it lands.** `installer/Magpie.iss` (the task, the box, removing
  both), `updates.py` (the updater mode), `gui/updates.py` (the tick on an
  all-users copy).

  **Size.** A weekend to build, after the decisions above. Testing it
  properly needs a clean machine or Windows Sandbox for the all-users
  install, update and uninstall.

### 15. Quiet Music Chapters, absorbed into Magpie

- [ ] **The problem.** Quiet Music Chapters
  (`F:\Coding Projects\QuietMusic-Chapters`) is a second app with its own
  installer, its own updater and its own releases repo, built for one
  person. It turns a Quiet Music delivery (an `.htm` tracklist plus
  hour-long mp3s) into chaptered, split and combined files, with no
  re-encoding. Keeping it as a separate program means everything Magpie
  learns about packaging and updating has to be done twice.

  **Decided 2026-11-18.** Quiet Music Chapters gets one last release of its
  own, with its remaining fixes and the Inno Setup installer from its
  roadmap, so it can keep being used on its own. After that, Magpie works
  towards doing everything it does, and it lives on inside Magpie. It does
  not come in as a plugin. The plugin system in [Parked](#parked) and wave
  5 of the parity plan is for sites and protocols, and building one for a
  single tool costs the API without the payoff.

  **What to build**, in this order:

  1. **The engine, as a command.** Port the engine (about 685 lines of JS:
     MP3 frames, ID3 chapters, CUE, m3u8, zip) to Python beside `jobs/`,
     as `magpie chapters <delivery>`. Do this after wave 3 part A, so it
     shares the command-line design. It is the headless mode Quiet Music
     Chapters' own roadmap waits for before it retires its `.ps1`. Dropping
     a delivery onto Magpie is recognised and routed to it, so it needs no
     tab of its own.
  2. **The window, with Trim.** Refine's green Start / red End waveform
     editors are the in and out points [Trim and
     crop](#2-trim-and-crop--the-content-magpie-cannot-touch) needs. Build
     that editor once in Slint for Trim, then Refine is the same editor
     used once per track. The other steps (Output, Order, Save) are lists
     and ticks Magpie already draws.
  3. **The handover.** When Magpie can do everything Quiet Music Chapters
     can, its updater makes one last update that installs Magpie and moves
     its saved projects across, and its releases repo freezes. Plan this
     with the QuietMusic-Chapters session, since it is a change to that
     app's updater.

  **Not taken:** opening the existing HTML page in a WebView2 window from
  Magpie. It would be quick, since the page already talks to its host
  through a `platform` object, but it brings back the UI technology the
  toolkit trial rejected, and it is only worth it as a
  bridge, which the final release makes unnecessary.

  **Where it lands.** A new engine module beside `jobs/`, a `chapters`
  command, the drop routing, and later a page in `gui/` that shares Trim's
  editor.

  **Size.** A weekend for the engine and the command. The window arrives
  with Trim's week, plus a few evenings for the steps around it.

---

## Parked

Considered, and not obviously worth it. Recorded so the same argument does
not get had twice.

| Idea | Why it is parked |
| --- | --- |
| **Watch folders** | Real value, but it wants Magpie running all the time, and Magpie is a thing you open. Revisit once [the CLI](#5-a-cli-and-explorers-right-click-menu) exists — a scheduled task calling the CLI is the same feature without the daemon. |
| **Before/after compare** | Lovely, and a lot of window for a question that a thumbnail and a file size mostly answer. |
| **Resuming an interrupted encode** | ffmpeg has no honest way to resume a partial encode. Segment-and-concat is a different program. |
| **Cross-platform (macOS / Linux)** | Everything in `meta.py`, `gui/native.py` and `gui/dragdrop.py` is Windows to the bone, and the registry theme read and Inno installer are load-bearing. Slint itself would come along; the rest is a rewrite of the bottom half. |
| **Plugin system** | Nothing is asking for one. The custom-arguments escape hatches already cover the cases a plugin would. |
| **Keyboard accelerators** | Deliberately absent — see *The menus*. Worth revisiting *only* for shortcuts that cannot fire while someone is typing in the link box. |

---

## Watching

Other projects close enough to Magpie that their ideas are worth reading.
Each one is checked now and then, from the commit it was last read to, and
anything worth having becomes an entry above — or a line in
[Parked](#parked), so it is not read twice.

| Project | What it is | Read to | Taken from it |
| --- | --- | --- | --- |
| [pablostanley/yoinks](https://github.com/pablostanley/yoinks) | A terminal downloader over yt-dlp: paste a link, pick a resolution, done | `6f03720` (2026-07-16) | [10](#10-clipboard-watcher-on-download) — and, shipped in 2.27, the capped presets, failure reasons, Stop's tidy-up, speed and time left, Recent links, the copied-link offer and Pick Quality |

Read and not taken from yoinks: its terminal interface, mouse handling and
themes (Magpie is a Tk window with its own), fetching yt-dlp on first run
(Magpie already does, with update channels), its planned `--best` / `--mp3`
/ `-o` flags (that is [the CLI](#5-a-cli-and-explorers-right-click-menu)),
and its table of site names (`routing.py` already routes by host).

---

## When something ships

1. Move the entry out of this file and into the README, where it is described
   as a thing Magpie does rather than a thing it might.
2. Put a line for it in the next release's notes - the version is the date
   it ships, and `tools/release.py` works that out.
3. Add a `tools/selftest.py` check if it folded in behaviour that could go
   missing again.
4. Put the new file in the two lists that index it, if it added one: the
   module table and the layout tree in the README.
5. `python tools/publish_docs.py ../magpie-releases`, so the public copy of
   this page says the same thing as this one. `--check` answers whether it
   already does.
