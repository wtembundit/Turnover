# Turnover v1.5.3 Release Notes

Timeline Index+ now selects the clip in Final Cut Pro's timeline when you click its row, lists each clip once,
and keeps its highlight steady.

## Timeline Index+

- **Clicking a row selects the clip in the timeline.** Until now a click only moved the playhead. Now Final Cut Pro
  also selects that clip, so you can act on it at once (and stepping down the list with the arrow keys walks the
  selection through the timeline). It works for ordinary clips, connected clips, titles, captions, and for **clips
  inside a storyline**.
- **A one-time permission.** Selecting is done by a small helper inside Turnover, called **Turnover Helper**. It has
  no window and no Dock icon, starts only when the panel needs it, and quits by itself when idle. The first time,
  macOS needs your permission: the panel shows an **Allow Selecting...** button; turn on **Turnover Helper** in the
  Accessibility list that opens (on macOS 27 this page is named *Device Control and Data Access*). The panel notices
  as soon as you switch it on. Until then Locate works as before and just moves the playhead. See the
  [Timeline Index+ Guide](https://github.com/wtembundit/Turnover/blob/main/docs/timeline-index-extension.md).
- **Storylines.** Final Cut Pro does not let other apps see what is inside a storyline, so these clips are reached with
  Final Cut's own Select Above/Below commands, which needs the **Inspector** to be showing. A gap inside a storyline is
  selected too. If the exact clip cannot be confirmed (the Inspector is hidden, say), the whole storyline is selected
  instead, and the status line says so.
- **Each clip is listed once.** A clip with other clips connected to it (a sound effect on a shot, for example) was
  listed twice: once under its own name and once under the name of its media file, which could not be found in the
  timeline. The list now matches Final Cut's own Index; on the test project it went from 280 rows to 246, the same
  count Final Cut shows.
- **A steadier highlight.** Clicking a row among several that start on the same frame no longer sends the highlight to
  another of them, and stepping quickly with the arrow keys no longer snaps back to a row you already left. A thin
  **line** now shows where the playhead is, above the rows that start at the playhead, like the built-in Index; the
  highlighted row stays the clip you selected.
- A long status message no longer makes the panel wider.

This release changes Timeline Index+ and adds Turnover Helper inside the app. The Turnover tools are unchanged; the
guides now cover every tool and its settings, and there is a Data Burn-In manual.

*Re-issued the same day: the first build of v1.5.3 selected the whole storyline instead of a gap inside it. Only the
first few minutes of downloads had that build.*
