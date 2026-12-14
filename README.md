# EAC + DR Log Viewer for foobar2000

A lightweight, read-only **Spider Monkey Panel (SMP)** script for foobar2000. The viewer locates existing Exact Audio Copy (EAC) and Dynamic Range (DR) log files associated with the current audio track and displays them in a scrollable panel.

| Project | Details |
|---|---|
| Current version | 1.2.6 |
| Script | `smp_eac_log_viewer.js` |
| Platform | Windows |
| Interface | foobar2000 Default User Interface (DUI) |
| License | MIT |

## Features

- Automatically searches for log files in the folder containing the current audio track.
- Recognizes album-specific, artist-and-album, and common generic EAC/DR filenames.
- Displays every matching log file found; it does not stop at the first match.
- Preserves the original log text and its column alignment using a monospace font.
- Highlights recognized EAC success messages and Official DR lines in green.
- Highlights recognized EAC error conclusions in red.
- Adds a brief EAC status summary above each log when a recognizable conclusion is found.
- Supports mouse-wheel scrolling through long logs.
- Refreshes when playback changes, playlist focus changes, or foobar2000 reports a metadata change for the displayed track.

## Log discovery

The script searches the directory containing the current audio file. It checks these candidate names:

1. Album title: `<album>.log`
2. Artist and album: `<artist> - <album>.log`
3. `EAC.log`
4. `eac.log`
5. `DR.log`
6. `dr.log`
7. `Album_DR.txt`
8. `foo_dr.txt`
9. `album_dr.txt`

Album and artist values are obtained through foobar2000 title formatting. Characters that are invalid in Windows filenames are replaced with underscores.

All matching candidate files are displayed. The viewer currently searches only the audio file's own directory: it does not search subfolders or use a separately configured log directory.

## Requirements

- Windows
- foobar2000
- Spider Monkey Panel (SMP)

The script currently supports the foobar2000 **Default User Interface (DUI)**. Columns UI (CUI) compatibility is a planned enhancement, not part of version 1.2.6.

The script uses foobar2000 and SMP APIs together with Windows file-system access through `Scripting.FileSystemObject`. It is not a standalone JavaScript application and will not run directly in Node.js or a web browser.

## Installation

1. Download [`smp_eac_log_viewer.js`](smp_eac_log_viewer.js) from this repository.
2. Save it in a permanent folder accessible to foobar2000. For example, create a `scripts` folder in your foobar2000 profile or Documents folder.
3. In foobar2000, use a DUI layout and add a **Spider Monkey Panel** UI element.
4. Open the panel's properties and set **Script File** to the full path of `smp_eac_log_viewer.js`. If your SMP version provides **Edit Panel Script**, you can use that option to load or paste the script instead.
5. Select or play a track whose containing folder has one or more supported log files.

While foobar2000 is playing, the panel displays logs for the currently playing track. When playback is stopped, it uses the focused track.

Use the mouse wheel over the panel to scroll through the displayed log text.

## What the viewer does — and does not do

This is a **log viewer**, not a ripping or analysis tool. It reads and displays existing log files. It does not:

- Rip or re-rip audio.
- Calculate Dynamic Range.
- Independently verify the audio data currently stored in a file.
- Modify audio tags or original log files.
- Maintain a database of extraction history.

The green and red indicators are based on specific text recognized in the log. They are a convenient visual summary, not independent verification and not a replacement for the complete EAC or DR report. The original log remains the detailed record.

A successful historical extraction report does not prove that the audio file has remained unchanged since it was created.

The viewer refreshes in response to foobar2000 playback, focus, and applicable metadata-change callbacks. It does not monitor files for changes made independently on disk. If a log is edited outside foobar2000, the panel will not automatically detect that change.

## Troubleshooting

**No log found**

Confirm that the log is in the same directory as the audio file and that its filename matches one of the supported patterns.

**Unexpected album or artist filename**

The script derives these values using foobar2000 title formatting. Check the metadata values and ensure the filename uses the corresponding sanitized text.

**Panel does not load**

Confirm that Spider Monkey Panel is installed, that the panel is in a DUI layout, and that its **Script File** property points to the correct script.

**Logs are stored on a NAS or network share**

The script accesses the audio file's directory through Windows file-system APIs. Confirm that the network location is reachable and that the Windows account running foobar2000 has permission to read the files.

## Development

The implementation is a single JavaScript file that runs inside the foobar2000/SMP environment. The repository does not include a standalone command-line interface or an automated test suite.

Version 1.2.6 adds targeted refresh behaviour for metadata changes. The `on_metadb_changed(handle_list)` callback checks whether a changed item matches the path of the track currently displayed. If it does, the script forces a reload of that track's logs. Changes to unrelated tracks are ignored.

Development checks for version 1.2.6 included JavaScript syntax validation and simulated checks of initial loading, refresh after a matching metadata change, and ignoring unrelated metadata changes. Live testing inside foobar2000 with Spider Monkey Panel is still necessary.

When modifying the script, test it in foobar2000 with representative EAC and DR logs. Include successful and error-containing EAC logs, missing logs, multiple matching logs, metadata changes to the displayed and unrelated tracks, and files stored on a reachable network share.

### Planned development

The [Functional Specification](FUNCTIONAL-SPECIFICATION.md) documents the intended scope, requirements, acceptance criteria, and development roadmap.

The next planned enhancement is extraction-date recognition and chronological sorting. Subsequent planned work includes configurable log-folder location, log-to-audio metadata comparison, improved status presentation, and CUI compatibility. These features are not implemented in version 1.2.6.

## License

This project is licensed under the [MIT License](LICENSE).

---

*This script is dedicated to my cat.*
