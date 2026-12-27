# Magpie — releases

<a href="https://tommydoes.xyz"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/tde-white.png">
  <img src="docs/images/tde-black.png" alt="" height="28" align="left">
</picture></a> **By [Tommy Does Everything](https://tommydoes.xyz).**
<br clear="left">

Magpie is a small Windows app for getting media off the web and into the shape
you need it in. Four pages named after what you actually came to do, and a
fifth that puts them in an order:

![Magpie's Download page, in the light theme](docs/images/download-light.png)

| Page | What it is for |
| --- | --- |
| **Download** | Paste links. Magpie works out where each one should go — yt-dlp for video and audio, gallery-dl for image galleries, instaloader for Instagram archives — and drives all three from one window |
| **Convert** | Turn files you already have into another codec or container, including the ProRes and DNxHR mezzanines an editor wants, and fifteen audio formats |
| **Resize** | Change the dimensions of video or images, or the sample rate of audio |
| **Shrink** | Fit a file inside a size limit — 10 MB for Discord, say — and sound or look as good as possible doing it |
| **Flow** | Do several of those in a row: download these links, resize what comes back, then get it all under ten megabytes. Saved under a name and run again whenever |

The Download page tells you what you're getting before you get it. Every
link in the list says where it is going, and **Choose for each link** looks
at the videos and lists the resolutions they really have, each with its
size, so you can choose by megabytes rather than by guesswork. For Audio
only it lists the audio each link has, by bitrate and format. While a
download runs, each row says how fast it's coming down and how long is
left; if one fails, it says why — *"Video unavailable. This video is
private"* — rather than pointing at the log. **Recent** brings back the last
fifty links, and a link you've just copied is offered when you switch to
Magpie. Right-click any box for Cut, Copy and Paste.

The list is a download list: add links while others are coming down, pause
one and resume it later, even after closing Magpie, and download a finished
one again at another quality. Close the window while downloads run and
Magpie carries on from the notification area, with a small progress window,
and tells you when they're done. Big files can come down over several
connections at once, and FTP links, single files out of a zip on a web
server, and video streams (`.m3u8`, `.mpd`) go in the same list.

![Magpie's download list with downloads under way, in the dark theme](docs/images/downloading-dark.png)

Magpie keeps yt-dlp, the engine behind most downloads, up to date by itself, so a site changing under it is usually fixed by the next day without you doing anything.

Paste a **Reddit** post and you can have just its video or pictures, or the
whole post: its media, its text and its comments in one folder, with a page
to read it on.

**What to get** is Video, Audio only or Images, for any link: Images
takes a video's thumbnail without the video, a gallery's images without its
videos, or an image page's image. They come from places that make it
hard, too: paste the IMDb page a poster opens on and you get the poster
itself, at full size.

For anything behind a sign-in, export the site's cookies with the
[Get cookies.txt LOCALLY](https://github.com/kairi003/Get-cookies.txt-LOCALLY)
browser extension: Magpie notices the file in your Downloads folder when
you switch back to it, offers to use it, and deletes it once it has the
cookies. IMDb needs this too, for its images.

Shrink can write **AV1**, which looks clearly better at the same size,
and Convert can **burn subtitles into the picture**, so they show on
Instagram, TikTok and in editors.

Convert, Resize and Shrink work on files from anywhere, not only on things
Magpie downloaded. Drag them onto the window and they land on the page you
dropped them on; drop a folder on a **Save to** and that is where the
results go.

![Magpie converting three clips, with the Activity pane open](docs/images/running-dark.png)

Each of those three takes **video, images and audio** alike, and works out
which is which from the file itself — so a folder of clips, stills and songs
can go in together and each one is sent to the right engine. Audio is a kind
of file here rather than a checkbox: fifteen formats to write, loudness
targets for broadcast, podcast and streaming delivery, and a tick that takes
the soundtrack out of a video and leaves the picture behind.

A **flow** is how you stop driving the app once per step. Each step is one of
the four pages and one of its saved profiles, so *download at full quality,
resize to 1080p, get under 10 MB* is one thing you set up once. Everything is
checked before it starts — every profile, every tool, the folder it writes to
— because a forty-minute download that fails at the last step is the failure
worth designing against.

This repo carries the published versions and the manifest Magpie reads to keep
itself up to date. Development happens in a separate, private repo.

**[What Magpie doesn't do yet, and why it might](docs/roadmap.md)** — the
list of problems worth solving, with the reasoning kept where it can be
argued with rather than remembered badly.

## Installing

Each [release](../../releases/latest) has two downloads. They are the same
program; the difference is where it lives and where it keeps your settings.

**`Magpie-Setup-<version>.exe`** installs it. It starts by asking who Magpie
is for:

| | Installs to | Updates |
| --- | --- | --- |
| **Just me** | `%LOCALAPPDATA%\Programs\TommyDoesEverything\Magpie` | Quietly, with no administrator |
| **All users** | `C:\Program Files\TommyDoesEverything\Magpie` | Through the installer, with a Windows permission prompt each time |

Your settings go in `%LOCALAPPDATA%\TommyDoesEverything\Magpie` either way, and uninstalling asks
before deleting them. Installed for all users, the tools Magpie downloads —
yt-dlp, ffmpeg, pngquant — are shared by everyone on the PC in
`%PROGRAMDATA%\TommyDoesEverything\Magpie\bin`, so they're fetched once.

**`Magpie.exe`** on its own is the portable copy. Put it anywhere and
double-click it; everything it writes goes into one `Magpie` folder beside
it, so moving the two moves Magpie, settings and all.

Python, the image backends, and everything else Magpie needs are inside the
exe either way.

Windows will say **"Windows protected your PC"** the first time, because the
exe isn't signed by a paid-for certificate. Click **More info → Run anyway**.
This only happens on that first download — when Magpie updates itself, the new
copy doesn't carry the download marker that triggers the warning.

On first run Magpie offers to fetch `yt-dlp.exe`, and offers `ffmpeg` the
first time a download needs it (about 73 MB — it's what joins the best video to
the best audio), then starts that download by itself. Everything else it might want is offered the same way, when
and only when something asks for it: `pngquant` for shrinking images, and a
fuller `ffmpeg` build for one voice codec. Two of the fifteen audio formats
need something extra, and Magpie says so in the panel rather than at the end
of a batch.

## Updating

Magpie updates itself. It looks for a new version at startup and shows a quiet
*"a new version is available"* button when it finds one. Nothing interrupts a
download in progress.

By default nothing installs without you clicking it. If you would rather not
click, tick **Help → Install Updates Automatically** — or the box the versions
window offers when you install one by hand. Magpie then installs new versions
quietly in the background, and the new one runs the next time you open it:
nothing restarts underneath you, and a job in progress is never interrupted.

**Help → Versions and Release Notes…** lists every release, with dates and
what changed — newest first, opening on the newest. Install any of them,
including going back if something new misbehaves. **Help → Check for Updates at Startup** turns the check off
entirely.

A copy installed **for all users** can't replace its own program file —
only an administrator can write to `Program Files` — so it updates by running
the new version's installer. Windows asks for permission; say no and nothing
changes. Say yes and Magpie closes, updates, and opens again by itself.
Automatic installs don't apply to it, since each one needs that prompt
answered.

To try new versions early, choose **Preview** under **Settings → Updates →
Magpie releases**. Stable is the default, and is never offered a preview.

Your settings, cookies, and downloaded files are never touched by an update.
The version being replaced is kept beside the app as `Magpie.prev.exe`; if a
release ever arrives broken, delete `Magpie.exe` and rename that file back.

## Two shapes of release

Releases **1.0.0 to 1.3.0** are a loose `magpie.py` script that needs Python
installed. **2.0.0 onwards** are the packaged `Magpie.exe`, which needs
nothing.

Magpie only offers versions matching the copy you're running — an exe can't
swap itself for a script, or the other way round. Moving between them means
downloading once by hand.

> **Avoid 2.0.0.** It shipped with a size limit left over from the script
> releases, so it refuses every exe update including its own replacement.
> [2.0.1](../../releases/latest) fixes it. If you already have 2.0.0, download
> 2.0.1 by hand — 2.0.0 can't fetch it for you.

## Version numbers

A version is the date it was released: `2026.11.12`, and `2026.11.12.1`
for a second release the same day. Up to 2.27.1 they were numbered
`MAJOR.MINOR.PATCH`; Magpie compares the numbers part by part, so the dated
versions are simply newer and an older copy updates to them as usual.

When an update needs a word of warning first — something you rely on
changing shape — its notes say so at the top.
