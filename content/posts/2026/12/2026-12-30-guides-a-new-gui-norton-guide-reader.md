---
title: "Guides - A new GUI Norton Guide reader"
date: "2026-12-30 16:30:03+0000"
category: Coding
tags: [Coding, GUI, Guides, Linux, "Norton Guide", Rust, Windows, macOS]
cover: "/attachments/2026/12/30/guides-social-banner.webp"
---

As of the time of writing it's 28 years since I created my first GUI [Norton
Guide](/tag/norton-guide/) reader. It was written in Delphi, developed for
[Windows](/tag/windows/), and was called *Windows Expert Guide* (or WEG for
short). The source for the last release of that initial version [is
preserved on GitHub](https://github.com/davep/weg1013). I'd written it as a
way to get to know Delphi and, while it wasn't terrible, I felt it could be
better.

Eventually I rewrote WEG from scratch, [resulting in
v2](https://github.com/davep/weg). Since then, while I've written [more
Norton Guide tools](https://www.davep.org/norton-guides/), I've never
written another GUI reader.

Until now.

![Guides](/attachments/2026/12/30/Guides.webp#centre)

[Guides](https://github.com/davep/guides) aims to be a cross-platform
GUI-based Norton Guide reader that has most of the features that WEG used to
have. Primarily it's developed for and on [macOS](/tag/macos/), but it
should work fine on GNU/Linux and [Windows](/tag/windows/) too. I say
*"should"* because I don't have easy access to systems running either of
those environments. I do, however, care that it does run there.

The application is written based on
[`norton-guide`](https://crates.io/crates/norton-guide), the Rust library [I
recently started working on](/2026/11/12/now-for-some-rust.html). Guides
itself is also developed using Rust, with the GUI built using
[`egui`](https://crates.io/crates/egui).

Some of the key features include:

- Reading of files created with either Norton Guides or Expert Help
- A guide directory
- Entry-wide, guide-wide and all-known-guides-wide search (with optional
  regular expression support)
- A bookmark system
- A tabbed interface
- Support for dark and light mode
- Support for a "classic" colour scheme for the guide entries
- Support for copying an entry's text to the clipboard or saving it to a
  file
- Support for copying an entry's source to the clipboard or saving it to a
  file
- Keyboard-friendly where possible

Likely a few things I've forgotten about, too.

As mentioned in the list above, Guides has both a dark mode view:

![Dark mode](/attachments/2026/12/30/dark-mode.webp#centre)

And a light mode view:

![Light mode](/attachments/2026/12/30/light-mode.webp#centre)

And in either mode you can switch the entry view to the classic Norton Guide
reader colours:

![Classic NG view](/attachments/2026/12/30/classic.webp#centre)

If none of these views are to your taste, there are lots of options for
tailoring the look and feel of Guides.

![The settings for Guides](/attachments/2026/12/30/settings.webp#centre)

[v0.1.0 is now
available](https://github.com/davep/guides/releases/tag/v0.1.0), with builds
for many environments. See [the README for installation
instructions](https://github.com/davep/guides/blob/main/README.md#installation),
and if you have problems or feedback for your platform [come and let me
know](https://github.com/davep/guides/discussions).

[//]: # (2026-12-30-guides-a-new-gui-norton-guide-reader.md ends here)
