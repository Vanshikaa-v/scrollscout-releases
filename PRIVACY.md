# ScrollScout privacy policy

Last updated: 7 November 2026

ScrollScout is a Mac app for researching Instagram Reels. It works on your Mac. We don't run any servers for it, there are no accounts, and we never receive your recordings, your notes or anything else you do in the app. There are no analytics, ads or trackers.

## What ScrollScout records

- **Video, while you scroll:** still frames of the one Chrome window you choose, and only while it shows Instagram. Recording pauses when that window leaves Instagram. If Chrome stops answering, ScrollScout can't tell that the page changed and keeps recording that window until Chrome answers again, so switch the recorded window's tab only while you're not recording.
- **Audio, while you scroll:** the sound from Chrome. macOS gives an app all of Chrome's sound, not one tab's. ScrollScout pauses its audio while another Chrome window shows it's playing sound, but it can't tell which background tab is playing, so a call or video in another tab could still be recorded. We suggest using Chrome only for Instagram while you record.
- **The address and title of Chrome's windows,** read through Chrome's scripting interface, to tell one Reel from the next. Only Instagram addresses are kept. Other windows' addresses and titles are neither saved nor logged.
- **Reels it plays in full.** To transcribe a whole Reel, ScrollScout plays it once: by itself after a scroll for the Reels you marked, and when you add a Reel link or press Watch the rest or Play them in full. Pause or Cancel in ScrollScout stops it. The Reel plays out loud in Instagram's own embed player, in a small floating ScrollScout panel at the bottom right of your screen. ScrollScout records that panel's part of the screen, with every other app's windows and sound left out, and with the player's sound. Sound that macOS doesn't tie to an app with a window can mix in, such as a video playing in Safari, and an app that opens a window over the panel during a play can show in about a second of frames before it's left out. Each play is listed in Settings → Privacy → Network activity.
- **Full plays in Chrome.** A Reel the player can't play, or every Reel if you turn "Play Reels in Instagram's player" off in Settings → Privacy, plays in your Instagram window in Chrome instead. ScrollScout opens the Reel's link in that window, records it playing through once, just like a scroll, then puts the window back on the page it was showing. Chrome loads the page as if you'd typed the link. If no Chrome window shows Instagram, ScrollScout can open one, after asking you the first time.
- **Your marks, notes and research questions,** and your questions to the Companion.

## What ScrollScout makes from it

Transcripts (Apple's on-device speech recognition), on-screen text (Apple's on-device text recognition), summaries and Companion answers (Apple Intelligence on your Mac). These are made on your Mac.

## Where it's kept

Everything is in `~/Library/Application Support/ScrollScout` on your Mac, as plain files protected by your Mac login, and by FileVault if it's on. ScrollScout doesn't add its own encryption. Crash reports from macOS are kept in the same folder and are only shared if you export one and send it yourself.

## What can leave your Mac

Only these:

1. **Updates.** The check is on by default, once a day; turn it off in Settings → General. ScrollScout reads the latest version's details from GitHub. It sends nothing about you or your research. When you choose Install Update, ScrollScout downloads the new version from GitHub, checks its signatures and installs it. Nothing is downloaded or installed without that choice. GitHub sees your IP address, as with any web request. [GitHub's privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) applies.
2. **Claude** (available on request from vv@c4e.in; it needs your own Anthropic API key). If you use Claude for summaries, the Companion, Reels to make next or Drafts, the text of the Reels involved (transcripts, on-screen text, captions) goes to Anthropic, and so do your question to the Companion, the idea you check in Drafts and, for Reels to make next, your project's name. Your notes and your sessions' research questions are never sent. Your key is stored in your Mac's Keychain. [Anthropic's privacy policy](https://www.anthropic.com/legal/privacy) applies.
3. **Speech model.** When you ask for one, macOS downloads a speech recognition model from Apple.
4. **Live from Meta** (off unless you turn it on in Settings → Privacy; it needs an access token from your own Meta developer app). When it's on, about once an hour while ScrollScout is open, and when you click Refresh or Show more, ScrollScout asks Meta's Instagram Graph API for the latest posts of each creator you track. Meta receives the handle looked up and your token, which also tells Meta which Instagram account and Facebook Page it belongs to. When you save a token, ScrollScout also asks Meta whether it's valid and which Instagram account it belongs to. Captions, dates, like and comment counts and links come back and are kept in the folder above. Each post's cover picture is downloaded from Instagram's image servers, without your token, and kept in the same folder; those servers see your IP address, as with any web request. Videos are never downloaded. Your token is stored only in your Mac's Keychain. [Meta's privacy policy](https://www.facebook.com/privacy/policy/) applies.
5. **Instagram's player** (on unless you turn it off in Settings → Privacy). When you press Play on a Reel's page, and when ScrollScout plays a Reel in full, the Reel plays in Instagram's own embedded player, which streams it from Instagram's servers; they see your IP address and which Reel it is. You aren't logged in, Instagram's cookies aren't kept, and ScrollScout downloads nothing; a full play is recorded from the screen, as above. [Meta's privacy policy](https://www.facebook.com/privacy/policy/) applies.

Every request ScrollScout itself makes is listed, before it's sent, in Settings → Privacy → Network activity.

## Permissions it asks for

- **Screen Recording,** to see the Chrome window you choose, and the player panel's part of the screen during a full play.
- **Automation for Chrome,** to read the address and title of Chrome's windows, and to open a link in your Instagram window when you ask for it: a Reel to play in full that the player can't play (Read plays a creator's new Reels this way), Scroll their Reels, or a post from Live from Meta. It never runs anything inside the web page.
- **Speech Recognition,** to transcribe audio on your Mac.

## Your control

- Delete a session in the Library, and everything ScrollScout kept for it is removed. Deleting a single Reel removes its frames, text and audio clip, but the session's full audio recording stays until you delete the session.
- To remove everything, quit ScrollScout and delete the folder above.
- Turn the daily update check off in Settings → General, or remove your Claude key in Settings.
- Turn Live from Meta off, or remove your Meta token, in Settings → Privacy.
- Turn "Play Reels in Instagram's player" off in Settings → Privacy to play full Reels in Chrome instead, and "Open Chrome by itself to finish full plays" off to keep ScrollScout from opening a Chrome window.
- Leave "scrollscout:// links" off in Settings → General. When it's on, a web page you visit can start a recording, ask the Companion a question or check an idea in Drafts.

## Other people's content

The Reels you record belong to their creators. ScrollScout is for your own research. Please respect Instagram's terms and the creators' rights.

## Children

ScrollScout isn't directed at children under 13.

## Changes

If this policy changes, the new version will be posted here with a new date.

## Contact

Questions: [vv@c4e.in](mailto:vv@c4e.in)
