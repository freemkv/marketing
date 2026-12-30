---
title: Changelog
description: What's new in freemkv — the command line, the desktop app, and freemkv-library — newest first.
---

<a href="/docs/changelog/rss.xml" aria-label="Subscribe via RSS" title="Subscribe via RSS" style="display:inline-flex;align-items:center"><svg xmlns="http://www.w3.org/2000/svg" width="22" height="22" viewBox="0 0 24 24" fill="#f26522" aria-hidden="true"><path d="M6.18 15.64a2.18 2.18 0 0 1 2.18 2.18C8.36 19 7.38 20 6.18 20A2.18 2.18 0 0 1 4 17.82a2.18 2.18 0 0 1 2.18-2.18M4 4.44A15.56 15.56 0 0 1 19.56 20h-2.83A12.73 12.73 0 0 0 4 7.27V4.44m0 4.95a10.61 10.61 0 0 1 10.61 10.61h-2.83A7.78 7.78 0 0 0 4 12.22V9.39Z"/></svg></a>

What's new across freemkv — the command line, the desktop app, and the
freemkv-library server (autorip before 1.8.0) — newest first. Every release ships all three together under
one version number.

Release downloads are also available on GitHub:
[freemkv releases](https://github.com/freemkv/freemkv/releases).

## 1.8.15

<small>2026-12-30</small>

### Added

- App: **Show Log File** in the Help menu and in Settings ▸ Advanced opens the folder with the log file selected. If there is no log yet, it offers to turn on Debug for you.

### Changed

- App: ripping an ISO you opened starts sooner. The disc structure read when you opened it is used again, as long as the file has not changed.
- When the key service answers a rip with "not found", the log says whether the service accepted your token.
- App: **Log detail** applies at once, without a restart. A large log is kept as `log.old.txt` when a new one starts, instead of being deleted.
- Windows app: the log file is now in `%LOCALAPPDATA%\freemkv`. An existing log is moved there.

### Fixed

- **The Windows app starts again.** 1.8.14 closed at launch on every Windows PC, installed or portable, without a message. If you have 1.8.14 on Windows, please update.
- **Blu-ray subtitles** could appear late, by a second or more, in some players: they were stored in the file after the video they belong to. New rips are right. To repair a file you already have, without ripping again: `ffmpeg -i old.mkv -map 0 -c copy new.mkv`.
- **E9056 on external drives:** a rip to a slow USB drive no longer fails with "could not be confirmed written to disk" because the drive needs more than a minute to finish writing. It now gets 4.5 minutes.
- **MKV files** now state their full size inside the file. Without it, `mkvmerge` could hang on them.
- **DVD: missing audio and subtitle tracks** (#127): when a disc holds each episode twice, one version per language, both versions now list all the tracks stored with their video.
- Error messages no longer say "Error" twice.
- Windows: freemkv no longer needs the Visual C++ runtime, so it also starts on a clean PC.
- Windows command line: double-clicking `freemkv-x86_64-windows.exe` now keeps its window open and says where to get the app. That file is the command line; the app is in the `-setup.exe` and the `.zip`.
- **LG and ASUS drives** that unlock but do not give their Volume ID stay unlocked. They used to fail with E7024.
- **HD DVD: a movie file stored in several places on the disc** is now decrypted correctly.
- **HD DVD: video after an unreadable spot** is no longer written as garbled picture when the disc shows that its key information changed there. It is left out and counted as damage.
- App: after a rip that found no key, Start no longer asks the key sources again when nothing has changed. Change a key setting, the keydb or the titles, or switch between titles and the whole disc, and it asks again.
- A sector that makes the drive hang while the keys are looked up counts as damage. It could end a title rip.
- **HD DVD: damage between an unencrypted and an encrypted part** no longer ends the rip with E7013.
- Key service: a redirect, a status such as 400 or 405, or a damaged answer is now E7041 ("check the URL") instead of E7040 or E7028. More invisible characters pasted with the URL or token are removed.
- macOS and Windows app: Open Disc, and dropping a file on the window, no longer freeze the window while a drive or network share is slow to answer.
- App: Start no longer freezes the window when the keydb or the image is on a network share that does not answer.
- Stop works while a slow key database is being read, also one on a network share that does not answer.
- Linux Snap: when freemkv may not write to a removable drive, it says which command allows it: `sudo snap connect freemkv:removable-media`.
- Arch Linux: the packages depend on `libgcc` instead of `gcc-libs`.
- Server: with "capture without keys" on, a key service address that is empty or cannot be used is named as the cause, instead of "no key found".
- Server: the page has a Stop button for the disc image being muxed and for those waiting. Stopping leaves no error and no partial file behind.
- Server: Stop ends a drive's scan right away instead of waiting for it to finish.
- Server: a finished disc image whose mux you stop stays stopped until you press Start on its card. It used to start again after 10 seconds.
- Server: moving a large file to a slow drive on macOS or Windows is no longer taken for stalled.

## 1.8.14

<small>2026-12-28</small>

### Added

- App: when a rip cannot reach the key service, the log now says what happened at each step. If it still fails for you, send us the log file: it names the version, the system and the reason, and never the service's address or your token.

### Changed

- App: **Test connection** for the key service now sends a real request with your token and says whether the token was accepted. It used to check only that the address looked right, so it could pass while every rip failed. A service that does not know the test request is shown as reached, with the token not confirmed.
- Key service errors now say what went wrong instead of always E7028: the address cannot be used (E7035), the token cannot be sent (E7036), the host is not found (E7037), no secure connection (E7038), no answer in time (E7039), an error from the service itself (E7040) or an answer that cannot be read (E7041).

### Fixed

- **A key service address or token pasted with a hidden character or line break** made every rip fail with E7028. Such characters are now removed, also from settings you already saved. You do not have to enter them again.
- **"Local keydb, then online" now asks the online service in every case where the keydb has no working key:** also on a disc with read errors, on an HD DVD with a wrong key in the keydb, and when you switch to it while a disc is opening.
- App: after "no key" or "insert the disc", Start asks again as soon as you changed something that matters: the key settings, the keydb, the ticked titles or the output. You no longer have to open the disc again.
- App: opening a disc, file or folder no longer freezes the window on macOS and Windows.
- App: when something cannot be opened or converted, the message says why, not only an error code.
- A damaged spot no longer refuses a disc whose key is held. A disc too damaged to look up a key for is reported as a read error (E6000), not a missing key.
- HD DVD: keys from the keydb and the online service are combined, and a missing one is reported before the rip starts. Less is lost next to a damaged spot.
- Copying a whole disc no longer slows to a crawl on a file that has no key.
- Key database download: larger files work, and an address pasted with a line break or hidden character is cleaned up first.
- Server: a rip started after a scan without keys uses a keydb, key service or token you changed since the scan.
- Server: a finished disc image that is waiting for keys asks again every 15 minutes, or at once when you change the key settings or the keydb. It used to ask every 10 seconds. A damaged keydb no longer marks such an image as failed.
- Server: the log no longer contains the key service's address.
- Server: updating the key database failed when a proxy was set in the server's environment (`HTTP_PROXY`, `HTTPS_PROXY` or `ALL_PROXY`). The update now always connects directly.

## 1.8.13

<small>2026-12-25</small>

### Added

- App: TMDB matching on the disc page. With an API key in Settings, a disc is looked up when it opens, and the page shows the match with its poster or says why there is none. Search TMDB… lets you pick the right entry yourself. Settings has a key test, and a switch to look discs up only on request.
- App: the disc page shows what the files will be called before you rip, with episode names in the title list.
- App: `{year}` in the filename template.

### Changed

- App: a rip no longer replaces your files by surprise.
  - **Overwrite existing files** in Settings is off by default. While it is off, a rip leaves every file and image already in the output folder alone and numbers its own, for example `Heat_t1 (2).mkv` or `Heat (2).iso`. Decrypted folders, and separate track files when the folder already has some, go to a numbered folder.
  - A stopped rip keeps the part it wrote, and that file counts as taken too. To get the plain name again, delete it before you start over.
  - Turn the switch on if a rip should replace files named after the disc itself, such as those of an earlier rip. A name that comes from TMDB, or that you typed, still never replaces a file: if it is taken, the disc's own name is used instead. Separate track files are replaced only if the output folder itself is named after the disc.
  - An ISO copy that was stopped, or that has unreadable sectors, is continued in place with the switch on or off.
  - While an ISO is being replaced, the old one waits beside it as `Heat.replaced.iso` until the rip ends, and comes back if nothing could be read. If there is no room for both, the old one goes first. If the computer crashes in between, that file stays: check the new image, then delete the old one yourself.
  - Ripping titles in several passes no longer overwrites or deletes a finished ISO of the same disc in the output folder.
- App: an edited Name is now used for movie files too, not only for episodes and library folders.
- The overall progress bar on a multi-title rip now shows the estimated time left for the whole batch. In a multi-pass rip it also follows the real wait more closely: reading the disc counts for 94% of the bar and converting to MKV for the rest (#111).
- Opening a movie or disc now starts the title list at the very top instead of scrolling to the middle (#108).

### Fixed

- Widescreen (16:9) DVDs: 1.8.12 often took the wrong subtitles, so they came out misplaced or empty, mostly on discs with one subtitle language. This is fixed. **If you ripped a widescreen DVD with 1.8.12 and its subtitles look wrong or are missing, rip it again.**
- Blu-ray: labels such as "Commentary" no longer land on the wrong track when a disc shares tracks between several versions of a film.
- MKV files state the right number of audio channels when a film opens with a short stereo logo. A 5.1 or 7.1 track was listed as stereo; the sound itself was always complete.
- If a drive loses its connection while a disc is being scanned, you now see a drive error. The disc could show up with titles missing instead.
- Linux: a USB drive that disconnects for a few seconds during a rip is found again. On macOS and Linux, a second drive of the same model is no longer used in its place.
- Pioneer drives in external USB-SATA enclosures: scanning a disc now uses longer transfers wherever the drive's memory has room for them, because the short ones made some enclosures hang and disconnect. Where there is no room, the short ones are still used. A Pioneer drive that an older version was using may need to be switched off and on once after the update.
- App: the start screen notices a drive you connect after launch, or one that was gone for a moment. No restart is needed.
- App: opening a folder you are not allowed to read now shows the system's error instead of "That folder isn't a disc folder". On Linux, a folder on a network share that does not answer no longer freezes the window.
- Linux: the Season, Disc and First episode fields show for every Kind except Movie, as on macOS and Windows.
- Linux: the "freemkv X.Y.Z — ready" startup line is visible again in the log pane (#110).
- Linux: title-tree connector lines line up with the expander arrows on both standard and HiDPI displays (#108).
- Server: Stop now ends a scan started from the dashboard while it is waiting for the key service, instead of saying a minute later that it timed out.
- Server: when the share with your ISOs does not answer as a Library remux starts, the remux is tried again by itself. It used to stop and ask you to start over.
- Server: on some discs, mostly UHD, the data on its way from the drive is encrypted too. If the drive lost its USB connection during a rip of such a disc and came back, the rest of the disc image could be unusable. The server now sets the drive up again first. If it cannot, the first pass stops, and Resume goes on from what was read. In a retry pass it tries only if that pass had still recovered something; otherwise, or if it cannot, the retries end and the rip goes on with what it has. If this happened to one of your rips, make it again.
- Server: correcting a disc to a movie while its rip starts no longer files every episode under the film.

## 1.8.12

<small>2026-12-18</small>

### Added

- Optional **Default output audio** language override in Settings, the `--default-audio-language` CLI flag, and server settings. Defaults to *Disc default* so the disc's own default audio track is preserved unless you choose a language.
- The computer no longer goes to sleep while a disc is ripping, recovering or remuxing (#115). Only idle sleep is blocked, so the display can still turn off.

### Changed

- Translations are managed on [Weblate](https://hosted.weblate.org/engage/freemkv/). The README shows each language's progress and how to help (#109).

### Fixed

- Blu-ray and DVD track handling: Blu-ray discs that open with a short studio-logo intro no longer miss audio or subtitle tracks from the main feature, widescreen (16:9) DVDs with non-standard subtitle tables no longer drop subtitle tracks, and commentary or audio-description tracks no longer take over as the default audio track ahead of the main audio.
- VC-1 Blu-rays ripped to MKV play in sync at their full frame rate (#123).
- Snap: updating the keydb works again after the snap updates itself, without a reinstall (#120).
- External USB drive reliability & Linux drive detection: macOS and Linux now recover cleanly when a USB enclosure resets and reconnects, Linux detects `/dev/sr*` optical drives even without the `sg` kernel module loaded, disconnected drives report clearly as drive/connection errors instead of "disc may be dirty or scratched", and Pioneer unlocks are faster and more compatible with external USB-SATA enclosures.
- Desktop, CLI, and server fixes: ripping a dual-layer DVD to a `.DVD` file no longer overwrites the ISO; stopping a TV server resume on the final episode preserves the staged ISO; confirming titles in Review advances the job; temporary NAS dropouts during Library delivery keep auto-retrying safely; and Linux/Windows desktop UI fixes (language switching, Settings memory leak, Movie-mode validation).
- Security updates for the cookie, url, and serde_json libraries (RUSTSEC-2026-0594, RUSTSEC-2026-0592, RUSTSEC-2026-0649, RUSTSEC-2026-0650, RUSTSEC-2026-0659).

## 1.8.11

<small>2026-11-22</small>

### Added

- `--source-names` names each title's file after its source playlist, such as `disc_00024.mkv` instead of `disc_t1.mkv`. Contributed by @max-powers-87 (#78). (CLI)
- Open a disc folder from the desktop app: File > Open Folder…, or the home screen (#105).

### Changed

- Linux: the disc page puts the title tree first. Kind, Titles, Audio and Subtitles share one row, and the output, Eject and Rip Now share one line below the tree (#98).
- Linux: the start screen lists drives as rows that update as discs come and go (#101, #102).
- Linux: choosers open directly below their field. Pick-one fields use radio buttons; pick-several fields use checkboxes.
- Titles is now Automatic, Longest title, All titles or None, and Kind decides what Automatic picks. The choice is remembered across restarts (#99).
- Lower memory and CPU use when scanning, ripping and muxing.

### Fixed

- Multi-title rips show each title's progress on the top bar and the whole job on the bottom bar (#103).
- Linux: the native File/Edit/View/Help menu is back (#95), tree branch lines line up with the arrows (#97), and the "ready" line shows in the log again (#100).
- macOS: progress bars reset cleanly between titles, and detail labels are no longer clipped.

## 1.8.10

<small>2026-11-17</small>

### Added

- Select audio or subtitles by track number, such as `-a 1,3` or `-s 2`. Language names and codes still work; `freemkv info` shows the corresponding track numbers. (CLI)

### Fixed

- Linux dropdowns expand consistently beneath their fields, and application menus stay in a compact panel.
- Linux title-tree branches align with titles, tracks and chapters, without blank checkbox gaps.
- TV episode suggestions handle separate episode titles that share an intro or ending with Play All. Language alternatives are preserved, and uncertain selections still ask for confirmation. Existing Blue Planet II episode selections remain unchanged.

## 1.8.9

<small>2026-11-11</small>

### Changed

- Titles... lets you pick a movie or tick TV episodes in order; a TV disc whose episodes are not certain waits for you to confirm them instead of guessing. (server)
- TV episodes are named without a TMDB key, and an opt-in setting files rips into Movies and TV folders. (desktop app)
- `freemkv info` shows where the layer count comes from and the DVD layer break; a dual-layer DVD copied to an ISO gets an ImgBurn `.dvd` file.

### Fixed

- Decrypted DVD copies no longer stop on discs whose menus have no key to crack, or that are partly unreadable.
- The channel count of DTS tracks in MKV files is correct.
- A new disc no longer inherits the last disc's title choice, and corrected movies file under the Library folder. (server)

## 1.8.8

<small>2026-11-01</small>

### Fixed

- Video DVDs now read at the drive's full speed instead of its slow default.
- Decrypted DVD ISO and folder backups descramble the menus too, so players open them without libdvdcss.

## 1.8.7

<small>2026-10-31</small>

### Changed

- Decrypted ISO and folder backups now rename the disc's AACS folder to SCAA instead of renaming its key file, and leave every file in it exactly as on the disc. VLC and other players that use libaacs then play the backup as unencrypted. A backup made with 1.8.6 gets the new name when it is resumed or run again.

### Fixed

- Drives are named the same way everywhere: the drive letter (Windows) or device name (Linux) before the model.
- Windows: dropdowns no longer close the moment you open them, and the log and drive list keep what you selected.

## 1.8.6

<small>2026-10-29</small>

### Changed

- App: freemkv now opens on a ready screen listing your drives instead of scanning a disc at launch. To open the disc straight away as before, set **At startup** in Settings, where you can also pick a **Preferred drive**.
- Library: remux jobs queued before the upgrade may wait in **Review**; press **Remux** to run them again. Finished rips are not affected.

### Added

- App: optional TMDB key for TV episode names in disc order. A file that already exists is never replaced.
- App: a film or episodes preset based on what's on the disc.

### Fixed

- Decrypted folder backups now keep the disc's menus and navigation, the same as ISO backups.
- A disc with slightly damaged file-system data still backs up instead of stopping with an error.
- Library: resumed jobs keep the output format you chose.
- MediaTek drives: unlocking no longer retries needlessly while the drive restarts.
- Decrypted ISO backups that take several passes or are resumed no longer mix old and new file names on the disc image. If the key file can't be renamed, you're told that VLC may treat the copy as encrypted.

## 1.8.5

<small>2026-10-20</small>

### Fixed

- Library: a finished rip muxes again. Rips saved with **Keep ISO** off could stop at "reading the saved disc image failed"; those saved rips now finish without the disc.
- USB drives: a drive that hits a read error is left alone to recover instead of being sent more commands until it stops responding, and its tray always unlocks, so **Eject** works without power-cycling the drive.
- Library: ejecting and re-inserting a disc after a drive error or a **Stop** starts it again. A disc that already finished is never ripped twice.
- Library: errors say what went wrong, with an error code, instead of "an unexpected error occurred".
- Security: improve protection when handling ZIP archives.

## 1.8.4

<small>2026-10-15</small>

### Added

- **Presentation language.** When a disc carries the movie in several language versions, pick yours: `--presentation-language de`, Settings ▸ Selection in the app, or the Library's settings.
- Library: **Change match** corrects what an ISO is, remuxes it under the right names and removes the old files it made. Files you changed are never touched.
- Library: TV discs remux into episodes in your TV folder, as a rip does.
- Library: **Reboot library** and **Clear staging** on the System page.

### Changed

- App: audio and subtitle choices are remembered for the next disc (Settings ▸ Selection turns this off), and Settings save without freezing the window.
- Library: TV episodes come from the disc's own episode list; a disc whose episodes can't be told apart waits in Review and says what to do.
- Library: deliveries continue after a restart and retry a failed copy twice before waiting for **Retry**. Title corrections stay with the disc.
- Library: allow 130 s to stop. On macOS re-run `macos/install-library-service.sh` (Reboot needs it); in Docker set `stop_grace_period: 130s`.

### Fixed

- Library: an unmounted network share no longer gets folders created on the local disk.
- Library: a slow NAS keeps receiving deliveries, and the server always stops when asked, even with a share hung.
- Library: the remux queue survives a share that can't be read for a moment.

## 1.8.3

<small>2026-10-09</small>

### Added

- **Pioneer runtime unlocking (beta).** freemkv automatically unlocks supported Pioneer and Pioneer-based drives in RAM, without flashing firmware. The CLI, app, and Library use the same unlock flow and can read the disc Volume ID. Speed and region controls are not yet available for Pioneer drives.

## 1.8.2

<small>2026-10-08</small>

### Changed

- **Faster key lookup.** Discs are keyed from the CPS units they declare instead of reading every stream file: a 46-file UHD over USB goes from about 95 s to under 2 s. The live scan also reads less of the disc.
- App: **Start** reuses the drive, scan and keys from **Open**, about 8 s less per rip.
- Library: MKV rips that don't keep the ISO read only the titles they mux, not the whole disc.

### Fixed

- Library: Stop no longer rescans the disc it stopped, a network share that stops responding no longer hangs startup, and key-service retries no longer reread the disc.
- Windows: a bare drive letter (`E`) opens that drive. Linux: a bare node name (`sg3`, `sr0`) opens it under `/dev`.
- The Library server image reports its real rip-library version (1.8.1's image showed 1.8.0; the code was the same).

## 1.8.1

<small>2026-10-07</small>

### New

- **Connect to Remote Library.** Settings can connect other freemkv Libraries: their drives appear beside yours with machine labels, live progress, controls and logs, and shared muxing, moving and title-review panels. Jobs and output stay on the machine that owns them.
- **ARM builds:** Windows on ARM, 64-bit ARM Linux (`.deb` and AppImage) and 32-bit Raspberry Pi OS (CLI), plus a multi-arch server image.
- **Webhooks** support custom authentication headers, including Jellyfin, with a Test button.

### Changed

- Drive lists show every optical drive. Windows no longer misses drives numbered above `CdRom15` (common with USB drives), Linux lists drives when the `sg` module is not loaded, and macOS no longer stops at eight drives.
- macOS: the app ships as a `.zip` instead of a `.dmg` (allow its first launch under Privacy & Security).
- File moves show a recent transfer speed and a steadier ETA.

### Fixed

- A stopped disc no longer restarts on its own, and the Library stays responsive through storage and connection stalls.
- macOS: one drive no longer appears twice while it is being ripped.
- Renesas drives: more reliable unlocking.

## 1.8.0

<small>2026-10-05</small>

### New

- **freemkv-library replaces autorip.** The ripping server is now part of freemkv, with a Library tab for remuxing and checking your movies. Existing autorip installs keep pulling the same image name and load their settings unchanged.
- **Separate app and CLI builds on every OS.** Windows gets a per-user installer, Linux a split `.deb`, a Flatpak and a confined Snap, and Homebrew a `freemkv` cask and a `freemkv-cli` formula.
- **DVD:** chapter names where the disc has them, the disc's region, stream labels such as commentary, and forced subtitles detected.
- **HD DVD:** AACS-encrypted HD DVDs decrypt with a known key.
- **UHD:** HDR10 mastering data is kept when content light level is absent; HDR10+ and Dolby Vision tracks are labelled correctly.

### Changed

- An ISO is decrypted unless you ask for raw, on every front end, and a stopped multi-pass recovery resumes where it stopped.
- The app's title list shows each title's length and size in their own columns, with its chapters under a collapsed row.
- Ripped files are named from the disc's title.

### Fixed

- TrueHD 7.1 and Atmos tracks are labelled correctly.
- A DVD ripped to a folder is descrambled.
- An encrypted Blu-ray folder rips like its ISO.
- The server no longer loses work when a network share drops: rips and moves wait for it instead of writing to local disk.

### freemkv-library replaces autorip

- The autorip service is now **freemkv-library**, the freemkv web server. This is a rebrand: behaviour and settings are unchanged, so an existing install just pulls the new image.
- The image is `ghcr.io/freemkv/freemkv-library` (`:latest` and `:vX.Y.Z`). The same image is still published as `ghcr.io/freemkv/autorip`, and it still answers to the `autorip` command.
- It reads your existing `/config/settings.json` unchanged, and the `AUTORIP_*` environment variable names are unchanged.
- New web UI.
- New **Library** tab: lists your MKVs and ISOs side by side, shows which freemkv version muxed each MKV, remuxes out-of-date titles from their ISO, and audits the library.
- freemkv-library ships only as a Docker image; there are no native binary downloads or Homebrew formula for it.

## 1.7.7

<small>2026-09-26</small>

### Fixed

- Forced PGS subtitles now disappear when their display period ends, instead of remaining until the next subtitle.
- Preserve PGS clear-event timestamps when remuxing, addressing the reproduced issue in #52. A fresh rip is needed to confirm the fix on affected discs.
- Improve audio frame handling and preserve opening audio and MKV timing metadata.
- Keep the Linux desktop interface responsive while opening and scanning sources.

### Linux packages

- Add a native `.deb` containing the desktop app and CLI for Ubuntu 24.04 and Linux Mint 22.
- Publish direct `.flatpak` downloads on GitHub Releases, independently of Flathub acceptance.
- Add installation instructions and download links for both formats.

## 1.7.6

<small>2026-09-26</small>

**Added**

- **Linux desktop app (BETA).** freemkv now has a native GTK4 + libadwaita
  desktop app on Linux, with the same features as the macOS and Windows apps:
  pick a drive, file or folder, tick titles and tracks, choose a format, press
  Rip. Same core on all three, so a fix lands everywhere at once. A Flatpak
  (`org.freemkv.FreeMKV`) and an AppImage are on the way; Flathub submission
  follows this release.
- **Rip-finished notification** on macOS, Windows and Linux. Click it to open
  the output folder. Turn it off in Settings if you don't want it (default: on).

**Fixed**

- `freemkv info` accepts `--log-level`, and `--log-file` without a path no
  longer eats the next option.
- No more false "MP4 can't hold MPEG-2" warning after switching discs.
- The log pane stays fast during long rips on macOS and Windows.
- On Linux the default output folder is your real Videos folder, even if it
  was moved or has a translated name.
- `info --share` explains why the disc structure could not be captured.

**Autorip**

- Re-inserting a disc after an interrupted rip (crash, power loss, eject) picks up where it left
  off instead of restarting from title 1.
- The UI shows how much staging space the selected titles will need before the rip starts, and
  a resume no longer fails the space check by ignoring what is already staged.
- Key-service failures get their own messages: an outage, a definitive "no key for this disc",
  over quota and unlicensed are told apart, and only the outcomes where retrying can help are
  retried. The tracker link in the AACS-failure message is clickable.


## 1.7.5

<small>2026-09-23</small>

**Fixes**

- **Drives running freemkv firmware 0.9.0 unlock again.** Firmware 0.9.0
  consolidates two separate drive controls — one for the authentication
  handshake, one for in-transit encryption — into a single control, because the
  second one turned out to do nothing on its own. The unlocker now sets the one
  control instead of the two that no longer exist. Without this, a drive on
  0.9.0 firmware would fall back to the slower online-key route. Drives on older
  firmware are unaffected.

**If you flash firmware**

- freemkv-firmware 0.9.0 is a separate release and needs this version of freemkv
  to drive it. It fixes a bug where a drive could come up with in-transit
  encryption disabled at power-on even when it was configured to leave it on,
  and a second one where changing the encryption setting with no disc loaded
  would stop the drive answering further freemkv commands until it was
  power-cycled.


## 1.7.4

<small>2026-09-21</small>

**Fixes**

- **Correct main title on BD-J / Java-menu Blu-rays.** Some discs that drive
  their menu with BD-J (a Java menu) were having the wrong title picked. 1.7.4
  walks the disc's menu, adds a chapter-completeness failsafe, and breaks ties by
  stream richness, so autorip and the CLI pick the real main feature — keeping
  the Dolby Vision layer and all subtitle tracks instead of a lesser sibling.
- **PGS subtitle "Timestamps are unset" muxing error fixed.** Blu-ray (PGS)
  subtitles now carry a proper per-block duration, so muxing no longer fails with
  the "Timestamps are unset" error.
- **Clearer "no key in keydb" messaging.** A missing key now tells you whether
  the disc simply isn't in the database or is listed but still needs a VID to be
  usable, and the lookup now shows the disc hash so a report can be matched up.

**Improved**

- More resilient keydb downloading: a slow-but-progressing download is no longer
  killed by an absolute deadline (rolling-idle timeout).


## 1.7.3

<small>2026-09-19</small>

**Fixes**

- **Correct main title on multi-angle / seamless-branch UHD discs.** Some 4K
  Blu-rays that use multiple angles for the main feature were having the wrong
  title (or no title) picked, because the disc's stream table was read at the
  wrong place for a multi-angle playlist. 1.7.3 locates it correctly, so autorip
  and the CLI pick the real main feature.

**New**

- **`freemkv info … --share` captures a disc's structure for bug reports.** If a
  disc still picks the wrong title, `--share` bundles just the small
  BDMV/VIDEO_TS metadata (playlists, clip info — a few hundred KB, no video/audio
  and no keys) so the problem can be reproduced without sending the whole disc.
  Works on a drive, an ISO, or a folder. See
  https://freemkv.org/docs/troubleshooting/#sharing-a-profile-share


## 1.7.2

<small>2026-09-18</small>

**Fixes**

- **freemkv firmware drives now unlock and decrypt correctly.** Drives running
  freemkv firmware were not having all of their features applied during a rip —
  in particular, sample data sent for key recovery could still be bus-encrypted,
  and some drives fell back to the online/AACS path instead of unlocking
  directly. 1.7.2 applies every firmware feature the way it should, so freemkv
  firmware drives unlock cleanly and hand off clean, decrypted data.

- **More reliable disc size detection.** Hardened how we read a disc's capacity
  so a drive that briefly reports the wrong size no longer produces an empty or
  truncated rip.

**New**

- **Use freemkv firmware with 1.7.2.** This release ships the updated firmware
  modify support, so drives you flash with freemkv firmware work end-to-end with
  the 1.7.2 app.


## 1.7.1

<small>2026-09-14</small>

**Fixes**

- **LibreDrive unlocking restored.** A regression in 1.7.0 stopped some drives
  from unlocking — those that report a specific model name our catalogue lists
  more generically (for example the LG BU40N). 1.7.1 matches them correctly
  again, so LibreDrive-based Blu-ray and UHD ripping works on these drives as it
  did before.


## 1.7.0

<small>2026-09-06</small>

**New — early access (beta)**

- **Renesas drive unlocking.** freemkv can now open selected Renesas / Pioneer
  drives for reading, alongside the existing routes. This is early and
  unvalidated — if you have one of these drives, give it a try and tell us how
  it goes.
- **freemkv firmware.** freemkv can also read drives running freemkv's own
  firmware. The companion tools that flash and modify that firmware —
  `freemkv-flash` and `freemkv-fw`, each with a command line and a desktop app —
  are at [freemkv.org/firmware](https://freemkv.org/firmware/).

**Fixes**

- An MP4/MOV file that uses 64-bit box sizes could be read only part-way
  through; it is now walked in full.
- The right drive profile is now chosen for a drive whose exact model isn't in
  our catalogue but reports a valid product id — previously it could be matched
  to a sibling model, and that model's microcode.

**Security**

- Fixed a low-severity memory-safety issue in the internal sector-prefetch
  buffer pool (advisory GHSA-j8ww-f5fg-9pmh). No shipped feature could trigger
  it.


## 1.6.14

<small>2026-08-31</small>

**Fixes**

- The web dashboard no longer briefly hangs while scanning a large library.


## 1.6.13

<small>2026-08-28</small>

**Drive support**

- `freemkv info disc:// --share` now captures a few additional drive
  responses on Pioneer / Renesas drives. If you have one of these drives and
  would like to help us add support for it, re-run the command and share the
  profile it prints.


## 1.6.12

<small>2026-08-27</small>

**Ripping**

- **macOS:** fixed a case where the disc could unmount partway through a rip —
  seen as `E1000` ("Write failed"), with the disc then re-mounting on its own.
  freemkv now holds an exclusive claim on the drive for the whole rip, so the
  system no longer takes it back mid-read.
- If the disc or drive state changes underneath a rip, freemkv now reacquires
  the drive and restarts the pass instead of failing the read.


## 1.6.11

<small>2026-08-26</small>

**Ripping**

- More reliable main-feature detection on Blu-ray and DVD discs: freemkv now
  follows the disc's own on-disc navigation to find the main feature, instead
  of guessing from title length alone, so it's far less likely to be fooled by
  a decoy title.

**Autorip**

- Fixed a rare case where a disc could get stuck endlessly retrying a failed
  mux step instead of being marked as failed and moving on.


## 1.6.10

<small>2026-08-23</small>

**Ripping**

- Fixed rare Dolby TrueHD / Atmos audio errors on discs that carry a gap in their
  transport stream: the ripped track could make some players report audio glitches
  around the affected moment, or an integrity checker flag the file as corrupt.
  freemkv now resynchronises the audio cleanly across such gaps, so the muxed file
  plays back and verifies without the errors. (The gapped instant is in the source
  and can't be recovered, but the file is no longer flagged corrupt.)

## 1.6.9

<small>2026-08-22</small>

**Autorip**
- **Automatic per-episode TV ripping** — insert a series disc and every episode comes out as its own `Show S01E02 - Title.mkv`, filed into `TV/Show (Year)/Season NN/`, with no operator step. Episodes are matched to TMDB and numbered correctly even when a season is split across several discs.
- **Manual Rename** — file a disc under any exact name you type, with no TMDB match required, so an alternate cut (e.g. a “Super Duper Cut”) no longer collides with an already-ripped title.


## 1.6.8

<small>2026-08-21</small>

**Autorip**
- Webhooks now fire per pipeline stage — **Rip** (the disc is read and the drive is free), **Mux** (the MKV is produced), and **Move** (the file lands in your library) — each independently selectable per hook
- The **Rip** notification now arrives the moment the drive is free, so you can load the next disc while the mux keeps running in the background — instead of only arriving once the mux had finished
- The Ripper tab's "still working in the background" banner now also shows while a file is being moved, not just while muxing


## 1.6.7

<small>2026-08-21</small>

**Autorip**
- Each webhook can now choose whether it fires on rip complete, move complete, or both
- The Move card shows a separate progress bar for every moved file — the movie and its kept ISO each get their own
- A title that is being moved is no longer listed twice in the Move card
- A failed webhook now logs the real reason (e.g. the connection was reset) instead of a generic "uncategorized error"


## 1.6.6

<small>2026-08-20</small>

**Autorip**
- Webhooks can now point at your LAN (e.g. a Home Assistant automation) — the private-address guard no longer blocks them


## 1.6.5

<small>2026-08-20</small>

**Autorip**
- Mobile-friendly dashboard
- Save the intermediate or whole-disc ISO to a dedicated ISO folder
- Rips made without a TMDB key now land in your movie library
- Failed review actions now show an error instead of looking like they worked
- A Stop that times out now says so instead of reporting success
- A resumed box-set disc no longer writes a duplicate copy
- A resumed rip can no longer be muxed short

**Command line & desktop app**
- A re-mux that drops data no longer reports a clean success
- A partly-recovered damaged disc is now reported even without `--multipass`, and the exit code matches
- `-t all` on a disc whose scan failed now errors instead of quietly ripping only the first title
- `--help` now lists every URL scheme the tool accepts; `--language` is documented
- `--language auto` now follows your system language
- Missing error messages no longer print as raw codes like `error.E9056`
- `info mkv://…` now prints its labels in your language
- A crashed rip can no longer report itself as finished
- The CLI and desktop app no longer freeze mid-rip after an earlier hiccup
- A value-taking flag can no longer swallow the URL or flag after it
- Windows: dragging a disc onto the window mid-rip no longer discards the rip
- Windows: File > Exit now honours the "rip still running" check
- The desktop diagnostic log no longer grows without bound

**Languages**
- Chinese (Simplified & Traditional) now display correctly
- `LC_ALL=C` is now honoured over `LC_MESSAGES`
- 22 more messages translated across 29 languages

**Discs & decoding**
- Fixes a Blu-ray whose title end could look cut off
- Fixes swapped DVD subtitle colours
- Audio/subtitle tracks in many languages no longer show as "undefined"
- A split HD-DVD feature can no longer be exported as half the film
- A Blu-ray title with an unreadable clip can no longer be exported short
- A decrypted HD-DVD is no longer refused with a DVD copy-protection error
- Stopping a scan can no longer make a disc look like it holds fewer titles
- A failed read can no longer be papered over and reported complete
- An ISO backup of an intact movie is no longer flagged seriously damaged
- Cancelling a rip now keeps the sectors already recovered
- A corrupt recovery mapfile is now refused instead of silently trusted

**Security**
- `--share` now requires an explicit yes — a bare Enter declines
- A failed settings save no longer leaves a plaintext token on disk
- Disc-supplied text can no longer smuggle control characters into logs

## 1.6.4

<small>2026-08-15</small>

**Autorip**
- A stalled upload can no longer restart the service mid-rip
- The main log no longer grows for the life of the container
- A redirected webhook is no longer reported as delivered

**Command line & desktop app**
- A freshly opened disc now shows the title you want, not the bottom of the list
- Unticking a track under one title no longer leaves it ripping under another
- A damaged-disc recovery can no longer write the wrong film under the right name
- Decrypting an image over its own source file is now refused
- A video-only title's checkbox no longer shows and toggles backwards
- The key-database download no longer hangs forever on a slow mirror
- A fresh install can now rip from a drive or ISO out of the box
- The window no longer freezes while probing the drive at launch

**Discs & decoding**
- Fixes a Blu-ray/UHD title whose sound ran on about half a minute past the picture
- A multi-title-set DVD can no longer be decrypted under the wrong key
- A disc with an all-zero language code no longer aborts track export
- A power-cycle-recoverable drive wedge is no longer written off as permanent data loss
- A rip cancelled seconds in no longer reports a healthy disc as seriously damaged

## 1.6.3

<small>2026-08-10</small>

**Command line & desktop app**
- Install with Homebrew on macOS and Linux (`brew install freemkv/tap/freemkv`)
- Asking for forced subtitles in one language no longer ticks several others
- The log can now be shown and hidden while a rip is running
- Hiding the log no longer leaves a blank band across the window (macOS)
- "Whole disc → ISO image" now works on a disc image
- Preferred-language settings are now pick-lists instead of free text

## 1.6.2

<small>2026-08-08</small>

**Autorip**
- Set preferred audio, subtitle and forced-subtitle languages once instead of per disc

**Command line & desktop app**
- Set preferred track languages once instead of on every disc

**Discs & decoding**
- Fixes a stray moment of sound at the end of an HD-DVD title
- Fixes a click at every chapter break on a DVD

## 1.6.1

<small>2026-08-07</small>

**Command line & desktop app**
- Decrypt an existing disc image with `iso://In.iso iso://Out.iso`
- Read an extracted `VIDEO_TS` or `BDMV` folder anywhere an image works, including drag-and-drop
- Windows: the `.zip` now contains the desktop app, not the console tool

**Discs & decoding**
- Fixes Blu-ray titles built from several clips that ran minutes long with drifting sound
- Fixes a decrypted DVD image that could lose most of its title list
- Fixes NTSC DVD chapter marks and durations that ran about 0.1% short

## 1.6.0

<small>2026-08-03</small>

**Command line & desktop app**
- freemkv for Mac — a native desktop app: open a disc or image, tick titles and tracks, press Rip
- One `freemkv` binary is now both the command line and the desktop app
- Pick audio/subtitle tracks by language (`-a` / `-s`)
- True multi-pass damaged-disc recovery in the desktop app
- Per-track-kind export in the desktop picker (video / audio / subtitle only)
- Ripping now defaults to the main title only — add `-t all` for every title
- Ctrl-C now stops the whole rip, and re-running resumes
- A disc with no key now stops with one clear error instead of repeating it per title
- `stdio://` output is now pure stream data with no text mixed in
- A UTF-8 BOM in `gui-settings.json` no longer wipes your settings
- Key-service outages now report as their own error, not "no key for this disc"

**Languages**
- The desktop app speaks 29 languages, with a live in-app switch

**Discs & decoding**
- Correctly labels forced versus full-dialogue subtitle tracks
- An undecryptable CSS DVD now errors instead of reporting success
- A corrupt `mkv://` input now errors instead of returning an empty result

## 1.5.2

<small>2026-07-22</small>

**Command line**

- The unlock report now labels DVDs as "DVD" instead of "CSS".

**Discs & decoding**

- TrueHD 7.1/Atmos audio is now corrected on AACS-encrypted Blu-ray and UHD discs, instead of falling back to a 5.1 channel count.
- AACS 2.1 menu and extras titles that carry no forensic key now rip using the disc's base key instead of failing.
- Multi-key AACS discs now decrypt each clip with its own key, fixing garbled secondary content.
- CSS DVDs no longer produce garbled output; every read now uses the correct per-title key.
- Scanning a CSS DVD is much faster — about 25 seconds down to about 6.
- A disc that can't be decrypted now stops with an error instead of writing scrambled data or a truncated block out as a broken file.

## 1.5.1

<small>2026-07-20</small>

**Discs & decoding**

- TrueHD audio was being silently dropped entirely (and could send some players into a runaway memory spiral); it is fixed. Titles ripped while this was broken need a re-rip.
- HD DVD AACS keys are now found whatever directory and filename layout the studio used, not just the most common one.
- HD DVD discs with more than one protected title now decrypt all of them instead of just the first.
- A disc with marginal, barely-readable spots no longer "rips clean" while hiding corrupted data; those spots are now retried and either recover or are reported as an honest gap.

## 1.5.0

<small>2026-07-19</small>

**Command line**

- New MP4 output — rip straight to a play-everywhere MP4 with no external transcoder. It's a compatibility export: tracks MP4 can't hold (TrueHD, LPCM, bitmap subtitles) are listed and excluded rather than silently dropped.
- MP4 can now also be used as a source, for a frame-exact round trip into any other format.
- Five new single-part exports: video-only, audio-only, and subtitle-only files, a chapter-markers sidecar, and a full title-structure JSON.

**Discs & decoding**

- Forced subtitles can now be detected from the subtitle content itself, so discs that don't flag them are handled correctly too.
- Corrupt audio frames are now dropped cleanly instead of muxed as glitches, across every audio format, while keeping picture and sound in sync.
- TrueHD: brief bursts of stream damage no longer throw away a whole track or shift the audio that follows.
- Uncommon free-format MP2/MP3 audio is no longer rejected.

## 1.4.5

<small>2026-07-18</small>

**Discs & decoding**

- AACS 2.1 forensic discs now produce a clean stream, instead of visible playback glitches and dropped frames around each forensic segment.
- A decryption key written with an uppercase prefix is no longer silently ignored.

**Security**

- Decryption keys can no longer end up in a log or crash message.

## 1.4.4

<small>2026-07-17</small>

**Discs & decoding**

- Online key lookups were sometimes skipped before ever reaching the key service; they now run reliably.

## 1.4.3

<small>2026-07-17</small>

**Discs & decoding**

- The online key service can now return a full forensic key set as well as a single key.

## 1.4.2

<small>2026-07-15</small>

**Discs & decoding**

- Fixed a bug where content that decrypted fine but didn't parse as clean video could blank out good picture and repeatedly re-query the key server for a key it already had.

## 1.4.1

<small>2026-07-14</small>

**Discs & decoding**

- A single bad packet no longer causes a whole block of good video to be discarded.
- A track is now flagged 3D only when that information is actually present on the disc.

## 1.4.0

<small>2026-07-13</small>

**Discs & decoding**

- Blu-ray 3D (MVC) support — a 3D disc rips to a single MKV that preserves both eyes, with no transcoding or side-by-side conversion. The 2D view is byte-identical to a standard 2D rip.

## 1.3.2

<small>2026-07-10</small>

**Discs & decoding**

- Better recognition of AACS 2.1 forensic-variant discs, ahead of full decryption support.

## 1.3.1

<small>2026-07-10</small>

**Discs & decoding**

- HD-DVD titles now use the disc's own playlist for clip order, duration, name, and chapters instead of guessing from filenames, with the old guess kept as a fallback.

**Project**

- Relicensed to the MIT License from 1.3.1 onward (releases through 1.3.0 remain AGPL-3.0).

## 1.3.0

<small>2026-07-08</small>

**Discs & decoding**

- AACS 2.1 (FMTS) discs are now recognized as their own format and mostly rip, with only the not-yet-supported forensic segments skipped.
- Initial HD-DVD support — HD-DVD is detected as its own format and its video and audio rip through the pipeline. Title composition is still a best guess, so a disc that authors two features under one naming scheme may show as a single title.
- Older program-stream video (H.264, VC-1, HEVC on HD-DVD and older discs) now gets correct per-frame timestamps.
- The main feature is now picked by physical size, so a disc that splits its feature across many small clips is no longer passed over for a shorter composite.
- More reliable track-label detection across differing disc authoring, with a last-resort fallback that reads menu-artwork languages.

**Security**

- Disc metadata (title, labels) is now cleaned before it's printed, so a malicious disc can't inject terminal control sequences.

## 1.2.2

<small>2026-07-04</small>

**Discs & decoding**

- AACS 2.1 Media Key Variant support now matches real variant discs.
- Fixed AACS device-key fallback that had been silently broken.
- Resolving the AACS processing key on UHD discs is roughly 15× faster — about 37 seconds down to about 2.4.

## 1.2.1

<small>2026-07-02</small>

**Discs & decoding**

- DVD DTS audio no longer muxes with timestamps that some strict players rejected.

## 1.2.0

<small>2026-07-01</small>

**Command line**

- Progress now includes a per-range breakdown of damage — chapter, movie-time offset, and at-risk time.
- A rip now reports which unlock mechanisms (firmware, AACS, CSS) actually ran.

**Discs & decoding**

- Damaged-disc recovery now tries a wider set of techniques, re-ranked per disc by what's actually working.
- Added an optional recovery mode for discs with heavily hardened damage.
- A new "fast capture" pass grabs every readable block first, before falling back to slower per-sector recovery.
- A block that genuinely can't be decrypted is now concealed cleanly so the file still plays, instead of writing broken data.
- Recovery can no longer hang forever on a wedged drive.
- Every DVD now rips at full speed — a drive speed-up had been skipped for DVDs.
- DVD DTS/LPCM tracks that weren't the disc's first audio no longer come out silent.
- Real video is no longer dropped at the end of an encrypted fragment.
- Audio no longer corrupts across a stream discontinuity.
- Online key lookups for disc images now send the required data, instead of every request being rejected.
- Discs using an older AACS version now read their keys correctly.
- Fixed a possible crash on a corrupt disc.

## 1.1.0

<small>2026-06-28</small>

**Command line**

- Every user-facing error now shows an error code, with a new Error Codes reference page listing the cause and next steps for each, in all supported languages.
- Windows-reserved filenames on a disc are now safely renamed on extraction instead of aborting.

**Discs & decoding**

- Every decrypted unit is now verified before it's accepted, catching a class of silent bad read.
- Stricter AACS acceptance, so a wrong key can't coincidentally pass and quietly corrupt output.
- DVD rips now start on the actual movie instead of the disc's menu screens.
- Multi-part files in folder extraction no longer have later parts written as empty holes.
- Fixed a rare false frame-split in DTS-HD Master Audio.
- Fixed TrueHD timestamps stepping backward under certain source timing.
- Fixed several container-metadata issues (color info, subtitle wipe, sidecar alignment).

**Security**

- Fixed a misread flag that could defeat a safety check meant to refuse decrypting encrypted-bus content with no bus key.

## 1.0.0

<small>2026-06-24</small>

First stable release.

- A command-line tool that rips optical discs to MKV.
- Decrypts DVDs (CSS — including keyless recovery, with no key database needed), Blu-ray, and UHD (AACS 1.0/2.0).
- Keys are resolved from a local key database and verified against real disc content before use.
- Multipass recovery reads through bad sectors on scratched or damaged discs, and can resume after an interruption.
- MKV output from a fast threaded pipeline, with support for HEVC, H.264, VC-1, MPEG-2, TrueHD, DTS(-HD), and PGS subtitles.
- Can also write a decrypted file tree or a whole-disc ISO image.
- Works across Windows, macOS, and Linux.
