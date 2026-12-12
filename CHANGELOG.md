# Changelog

## 1.0.0

First release.

- Popup listing the links on screen; `Enter` opens one, `y` copies it.
- Lists URLs a TUI wrapped itself: a line that stops one column short of the
  pane and a continuation line that starts with an indent (Claude Code does
  both) are joined into one URL.
- The browser starts in its own session, so closing the popup never kills
  the opener before the browser starts.
