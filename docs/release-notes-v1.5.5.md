# Turnover v1.5.5 Release Notes

A way to report a problem, with what is needed to fix it.

## Report a Problem

- **Help > Report a Problem...** saves a report as a `.zip` and opens a new issue on Turnover's GitHub page with the
  version and Mac filled in. Drag the `.zip` into the issue and post it. Turnover sends nothing by itself.
- The report holds what you write, the versions of Turnover, macOS and Final Cut Pro, counts that describe the open
  FCPXML (clips, titles, markers, frame rates), the selected tool and its settings, and a log of what Turnover did.
  The log holds no folder paths, and the open file's name is taken out of error messages.
- **You choose what else goes in:** file and clip names, the open FCPXML (or another one), the last run's report and
  result (and, for Data Burn-In, the settings in use), and macOS's crash and hang reports for Turnover. Attached files
  have their folder paths hidden and bookmarks removed unless you untick **Hide folder paths**. GitHub issues are
  public: attach a project only if anyone may see it.
- **Show Report** shows exactly what will be saved.
- **When Turnover stops responding** for more than 2 seconds, it notes for how long and what it was doing. If it does
  not quit normally (a force quit or crash), the next launch says so and offers to report it. These records stay on
  your Mac until you choose **Clear History**.

---

This release updates Turnover Standalone. Timeline Index+ and Turnover Helper are unchanged.
