# Turnover v1.5.4 Release Notes

Updates for **Final Cut Pro 13**, a new way to get a project into Turnover without exporting it, and accuracy fixes in
Timeline Index+, Data Burn-In, Conform Prep and the VFX tools.

## Read a project from a library (Final Cut Pro 13 or later)

- **No export step.** Choose **Or read a project from a library...**, pick the library and then the project, and every
  Turnover tool can work on it. The FCPXML is written by Final Cut Pro 13's own command line tool, from a temporary
  copy of the library's databases, so your library is not changed. Your own custom metadata fields are included.
- **Reading takes a while** (about 15 seconds or more, longer for a large library). It starts as soon as you choose the
  library, and another project from the same library is then quick.
- A library that Final Cut Pro still has to update is reported as such. A project that has never been opened may need
  opening once in Final Cut Pro first.
- With an earlier Final Cut Pro, drop or choose an exported FCPXML as before.

## Timeline Index+

- **Selecting clips on Final Cut Pro 13.** Clips inside a storyline are selected again (the new version had moved what
  Turnover Helper reads to confirm the selection), **multicam clips** can be selected, and so can **disconnected
  clips**. Disconnected clips and clips inside a storyline need the **Inspector** to be showing.
- **Clips that share a name** (takes of one multicam clip, say) are told apart by their length.
- **Disconnected clips** are tagged **Unconnected** and have their own **Unconnected Clips** filter in the Type menu.
- **More of the timeline is listed:** clips, titles and sounds connected to a gap, still images placed straight on a
  storyline and whatever is connected to them. Stills show their file extension.
- **Multicam clips** are listed under the same name as in Final Cut Pro's timeline.
- **Source In/Out** are the part of the media each clip actually plays, following retimes, and CSV timecodes are exact
  (no more impossible frame numbers).

## Data Burn-In

- Fixed wrong source timecode for a clip connected to a retimed clip, and at the first or last frame of some retimes.
- Fixed a clip's own picture disappearing when a disabled clip was connected to it.
- Connected clips now show for their whole length: past the end of the clip they hang on, before it, on a gap, and
  inside connected storylines. Stills and videos connected to a clip are no longer skipped.
- Multicam clips that use one angle for both picture and sound now show their source.
- A clip that begins at the start of its own time now shows its own source timecode, not one taken from the clip it is
  connected to.
- File names containing `&` are burned in correctly, and the Customizer's preview no longer cuts long names short.

## Conform Prep

- Multicam clips that use one angle for both picture and sound are now flattened.
- Titles inside clips land on exact frames, connected clips keep their timing, and connected storylines stay
  storylines. Final Cut Pro 13 imports the results for our test projects without warnings.

## VFX Pull EDL, VFX Shot List and VFX Timeline

- Connected clips are read as Final Cut Pro shows them: on a gap, running past the clip they hang on, starting before
  it, or inside a connected storyline. Retimed or sound-only connected clips no longer change or hide the source of
  the clip they hang on.
- VFX Timeline places a delivery correctly for a title that is part of a storyline.

---

Checked with Final Cut Pro 13. This release updates Turnover Standalone, Timeline Index+ and Turnover Helper.
