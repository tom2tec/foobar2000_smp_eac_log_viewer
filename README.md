EAC + DR Log Viewer for foobar2000

A Windows-only Spider Monkey Panel (SMP) script for foobar2000. It locates EAC (Exact Audio Copy) and Dynamic Range (DR) log files in the folder containing the current audio track and displays every matching log in a scrollable DUI-themed panel.

Current script version: 1.2.6
License: MIT
Platform: Windows
Script: smp_eac_log_viewer.js

Features:

Automatic log discovery in the folder containing the currently displayed audio track
EAC and DR log support using album-specific, artist-and-album, and common generic filenames
Multiple-log display showing all matching candidate files found in the folder
Monospace text formatting that preserves the alignment of EAC log columns
Status highlighting showing recognized EAC success text and DR text in green and EAC error conclusions in red
EAC summary headers repeating recognized success or error conclusions near the top of each log section
Mouse-wheel scrolling for long logs
Automatic refresh when playback changes, playlist focus changes, or foobar2000 reports a metadata change for the currently displayed track

Log file discovery:
The script checks the folder containing the current audio file for these filenames in this order:
Album title: <album>.log
Artist and album: <artist> - <album>.log
EAC.log
eac.log
DR.log
dr.log
Album_DR.txt
foo_dr.txt
album_dr.txt

Album and artist values are obtained through foobar2000 title formatting. Characters that are invalid in Windows filenames are replaced with underscores.

The script displays every matching candidate it finds. It does not stop after the first match. It reads logs from the audio file's own folder, not from a separately configured log directory. It does not search subfolders.

Requirements: Windows 10/11, foobar2000 & a Spider Monkey Panel

The script uses Spider Monkey Panel and foobar2000 APIs together with Windows file-system access through Scripting.FileSystemObject. It is not a browser-based JavaScript application and will not run as a standalone script in Node.js or a web browser.

Installation:

Download smp_eac_log_viewer.js from this repository.
Save it in a permanent folder accessible to foobar2000. For example, create a scripts folder in your foobar2000 profile or Documents folder.
In foobar2000, use a DUI layout and add a Spider Monkey Panel UI element.
Open the panel properties and set Script File to the full path of smp_eac_log_viewer.js. Alternatively, use Edit Panel Script to load or paste the script if that option is available in your SMP version.
Select or play a track whose containing folder has one or more supported log files.
While foobar2000 is playing, the panel uses the currently playing track. Otherwise, it uses the focused track.
The panel refreshes when a new track starts or the focused item changes.
If foobar2000 reports a metadata change for the displayed track, the panel reloads that track's logs. Changes reported for other tracks do not trigger this refresh.
Use the mouse wheel over the panel to scroll through the displayed log text.
If no supported log is found, the panel reports that no EAC/DR log was found.

What the script does and does not do

This is a log viewer. It reads and displays existing log files. It does not perform audio ripping, calculate Dynamic Range, or independently verify audio data.

The green and red indicators are based on specific text recognized in the log. They are a convenient visual summary, not independent verification or a replacement for the original EAC/DR report. The original log remains the detailed record.

The script refreshes in response to foobar2000 playback, focus, and applicable metadata-change callbacks. It does not monitor log files for changes made independently on disk. If an existing log is edited outside foobar2000, the panel will not automatically detect that file change.

Troubleshooting

No log found: Confirm that the log is in the same folder as the audio file and that its filename matches one of the supported patterns.

Unexpected album or artist filename: Check the values returned by foobar2000 title formatting and ensure the log filename uses the corresponding sanitized values.

Panel does not load: Confirm that Spider Monkey Panel is installed, that the panel is in a DUI layout, and that its Script File property points to the correct script.

NAS/network folders: The script checks the audio file's folder using Windows file-system access. Confirm that the network location is reachable from the Windows account running foobar2000.

Development

The implementation is a single Spider Monkey Panel JavaScript file. It relies on the foobar2000/SMP runtime and Windows file-system APIs. There is no standalone command-line interface or automated test suite included in this repository.

Version 1.2.6 adds targeted metadata-change refresh behavior. The on_metadb_changed(handle_list) callback checks whether the changed item matches the path of the track currently displayed. If it does, the script calls refresh(true). The force argument bypasses the normal same-path early return so the log display is reloaded. Changes to unrelated tracks are ignored.

Development checks performed for version 1.2.6 included JavaScript syntax validation and simulated checks of initial loading, refresh after a matching metadata change, and ignoring unrelated metadata changes. Live testing inside foobar2000 with Spider Monkey Panel remains necessary.

When changing the script, test it in foobar2000 against representative EAC and DR logs, including successful and error-containing EAC logs, missing logs, multiple matching logs, metadata changes to the displayed and unrelated tracks, and files stored on a reachable network share.

This script is dedicated to my cat.

License

This project is licensed under the MIT License. See LICENSE.
