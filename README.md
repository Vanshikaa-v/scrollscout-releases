# ScrollScout

ScrollScout is a Mac app for researching Instagram Reels. While you scroll Reels in Chrome, it notices each new Reel, keeps a few frames and the audio, and lets you mark the good ones. Afterwards it transcribes them, reads their on-screen text, makes them searchable, and lets you ask questions across everything you saved, with every answer linked to the moment it comes from.

Everything runs on your Mac. Nothing you capture leaves it.

## Download

Get the latest DMG from **[Releases](../../releases/latest)**.

## What you need

- A Mac with Apple Silicon, on macOS 26 or later
- Google Chrome, with Instagram open in a window of its own
- Permission to record the screen and to control Chrome. ScrollScout needs both to record: reading Chrome's address is how it confirms the window is Instagram. Setup asks for them.
- Apple Intelligence switched on, for summaries and questions (capture, transcripts and search work without it)

## Install

1. Open the DMG and drag ScrollScout into Applications.
2. Open it. A short setup on the first screen walks you through Screen Recording and Chrome, and your first recording. You can skip it and bring it back any time from Help → Set Up ScrollScout.

ScrollScout is signed with a Developer ID and notarized by Apple, so it opens like any other Mac app.

## Privacy

The full [privacy policy](PRIVACY.md) covers everything below in more detail.

- Recording, transcripts, on-screen text, search and answers all stay on your Mac. If you turn on iCloud backup, your projects (with anything you clipped to a pad) and Reel ideas are also backed up to your own iCloud (below).
- While you scroll, video comes only from the Chrome window you choose, and only while it shows Instagram. Recording pauses when that tab leaves Instagram. If Chrome stops answering, ScrollScout can't tell that the page changed and keeps recording that window until Chrome answers again, so switch the recorded window's tab only while you're not recording.
- To transcribe a whole Reel, ScrollScout plays it once: by itself after a scroll for the Reels you marked, and when you add a Reel link or press Watch the rest or Play them in full. It waits while you're recording, and Pause or Cancel stops it. The Reel plays out loud in Instagram's own embed player, in a small floating ScrollScout panel at the bottom right of your screen. ScrollScout records that panel's part of the screen, with every other app's windows and sound left out, and with the player's sound. Sound macOS doesn't tie to an app with a window, such as a video playing in Safari, can mix in, and an app that opens a window over the panel during a play can show for about a second.
- In the Reel view (a Reel from a creator's latest posts, opened on their page), the Reel just plays and nothing is recorded. When you ask about a Reel there that isn't read yet, it plays again from the start and ScrollScout records the player's part of its own window the same way, with every other app left out (ScrollScout's own windows over the player, such as the ⌘K palette or Settings, are recorded with it). If you pause or skip it, leave the Reel, or close or minimize the window (⌘Q closes it too), that recording isn't kept.
- Chrome is the fallback. A Reel the player can't play, or every Reel if you turn "Play Reels in Instagram's player" off in Settings → Privacy, plays in your Instagram window instead: ScrollScout opens its link there, records it playing through, then puts the window back. If no Chrome window shows Instagram, it can open one, after asking you the first time. Instagram keeps a new window muted until you unmute a Reel once, so do that first.
- While you scroll, audio comes from all of Chrome. ScrollScout pauses its audio while another Chrome window shows it's playing sound, but it can't hear which background tab is playing. So while you record, we suggest using Chrome only for Instagram.
- Once a day ScrollScout asks GitHub whether there's a newer version. It sends nothing about you or your research, and you can turn it off in Settings → General. When you choose to install an update, it downloads it from GitHub. Nothing else leaves your Mac unless you ask for it: macOS downloads a speech model from Apple when you ask for one, and Claude (for summaries, the Companion, Reels to make next and Drafts) is available on request from vv@c4e.in. If you use it, the text of the Reels involved goes to Anthropic, and so do your questions, the ideas you check and, for Reels to make next, your project's name. Every request ScrollScout makes is listed in Settings → Privacy.
- Live from Meta is off unless you turn it on (Settings → Privacy). It shows the latest public posts of the creators you track, read from Meta's Instagram Graph API with an access token you make in your own Meta developer account. When it's on, about once an hour ScrollScout sends Meta each tracked creator's handle and your token, and does the same when you click Refresh or Show more. Captions, dates, like and comment counts come back, and each post's cover picture is downloaded from Instagram's image servers (without your token). Videos are never downloaded. Your token is kept only in your Mac's Keychain. Meta only shares public Business and Creator accounts.
- Play on a Reel's page, the Reel view and every full play use Instagram's own embedded player, which streams the Reel from Instagram's servers; they see your IP address. You aren't logged in, Instagram's cookies aren't kept, and nothing is downloaded. Each play is listed in Settings → Privacy, where you can turn the player off.
- iCloud backup is optional (Settings → iCloud) and uses the Apple Account you're signed in to on your Mac. With it on, your projects (brands and their notes, the creators you track, pads with everything you clipped to them, and drafts) and your Reel ideas, with the Reel text they were drafted from, are backed up to your own iCloud a minute after you change them, and you can restore them on a new Mac. Reels themselves, their frames, audio and full transcripts stay on your Mac. Turn it off, or delete the backup, in the same place.
- Settings → General has an option for `scrollscout://` links, which is off by default. Leave it off: when it's on, a web page you visit can start a recording, ask the Companion a question or check an idea in Drafts.

## Where your research is kept

Everything ScrollScout saves is in `~/Library/Application Support/ScrollScout` on your Mac:

- `library.sqlite`: transcripts, on-screen text, captions, your notes and Companion chats
- `keyframes/`: still frames of the Reels you scrolled
- `audio/` and `journal/`: the recorded audio
- `diagnostics/`: crash reports, which stay on your Mac unless you export one
- `live-from-meta.json` and `live-from-meta/`: the posts and cover pictures Live from Meta brought in, if you turned it on

These are plain files on your disk, protected by your Mac login (and FileVault, if it's on), like most apps' data. To remove something, delete the session or Reel in the Library. To remove everything, quit ScrollScout completely (⌥⌘Q) and delete that folder.

## Quitting

⌘Q closes ScrollScout's windows and keeps it in the menu bar, where a scroll you're recording, your shortcuts, full plays, the daily update check and Live from Meta (if it's on) keep going. A Reel being read in the Reel view stops, and that recording isn't kept. Quit ScrollScout Completely (⌥⌘Q, or in the menu bar) ends it.

## Updates

ScrollScout checks for a new version once a day (you can turn this off in Settings → General) and tells you when one is here. ScrollScout → Check for Updates… checks right away.

Updates install from the app when you choose to: Install Update downloads the new version from GitHub, replaces ScrollScout and reopens it. Nothing is downloaded or installed until you choose it. Every update is signed, and ScrollScout checks the signatures before it installs one.

If Check for Updates… only offers to open this page, your copy is from before this changed: download the latest DMG from Releases and drag it into Applications once. Updates after that install from the app.
