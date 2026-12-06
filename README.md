EAC + DR Log Viewer for foobar2000
A Windows-only Spider Monkey Panel (SMP) script for foobar2000. 
It finds EAC and Dynamic Range (DR) log files inside the
selected or playing audio file's folder and displays them in a scrollable,
DUI-themed panel.

Current script version: 1.2.5
License: MIT
Platform: Windows
Script: smp_eac_log_viewer.js
Features:
- Automatic log discovery in the audio file's folder.
- EAC and DR log support, including multiple common filename
  conventions.
- Multiple-log display: every matching candidate found in the
  folder is displayed.
- Readable formatting: monospace text preserves the alignment of
  EAC log columns.
- Status highlighting: recognized successful conclusions are shown
  in green; EAC error conclusions are shown in red.
- Summary headers: a detected EAC result is repeated near the top
  of its log section.
- Mouse-wheel scrolling for long logs.
- Automatic refresh when playback changes, playlist focus changes,
  or foobar2000 reports metadata changes.
  
Log file discovery
The script checks the folder containing the current audio file for these
names, in this order:
1. Album title: <album>.log
2. Artist and album: <artist> - <album>.log
3. EAC.log and eac.log
4. DR.log and dr.log
5. Album_DR.txt, album_dr.txt, and foo_dr.txt
Album and artist values are taken from foobar2000 title formatting.
Characters that are invalid in Windows filenames are replaced with
underscores.

The script displays all matching files it finds; it does not select only
the first match. Files are read from the audio file's own folder, not
from a separately configured log directory.

Requirements:
- Windows.
- foobar2000
- Spider Monkey Panel
The script uses Spider Monkey Panel and foobar2000 APIs, plus Windows
file-system access through Scripting.FileSystemObject. It is not a
browser-based JavaScript application and will not run as a standalone
script in Node.js or a web browser.

Installation:
1. Download [smp_eac_log_viewer.js](smp_eac_log_viewer.js) from this
   repository.
2. Save it in a permanent folder accessible to foobar2000. For example,
   create a scripts folder in your foobar2000 profile or documents
   folder.
3. In foobar2000, use a DUI layout and add a Spider Monkey Panel UI
   element.
4. Open the panel's properties and set Script File to the full path
   of smp_eac_log_viewer.js. Alternatively, open Edit Panel
   Script... and load or paste the script there, if that option is
   available in your SMP version.
5. Select or play a track whose containing folder has one or more
   supported log files.
Keep the script in its chosen location; the panel loads it from that
path.
Use
- The panel uses the currently playing track when foobar2000 is
  playing; otherwise, it uses the focused track.
- It refreshes when a new track starts or the focused item changes.
- Use the mouse wheel over the panel to scroll through the displayed
  log text.
- If no supported log is found, the panel reports that no EAC/DR log
  was found.

What the script does. This is a log viewer. It reads and displays existing log files.

The green/red indicators are based on recognized text in the log. They
are a convenient visual summary, not an independent verification of the
audio data or a replacement for the original EAC/DR report. The original
log remains the detailed record.

Troubleshooting
- No log found: confirm that the log is in the same folder as the
  audio file and that its filename matches one of the supported
  patterns.
- Unexpected album or artist filename: check the values returned
  by foobar2000 title formatting and ensure the log filename uses the
  corresponding sanitized values.
- Panel does not load: confirm that Spider Monkey Panel is
  installed, that the panel is in a DUI layout, and that its Script
  File property points to the correct script.
- NAS/network folders: the script checks the audio file's folder
  and uses Windows file-system access. Confirm that the network
  location is reachable from the Windows account running foobar2000.
  
Development
The implementation is a single Spider Monkey Panel JavaScript file. It
relies on the foobar2000/SMP runtime and Windows file-system APIs. There
is currently no standalone command-line interface or automated test
suite in this repository.

When changing the script, test it in foobar2000 against representative
EAC and DR logs, including successful and error-containing EAC logs,
missing logs, multiple matching logs, and files stored on a reachable
network share.

License
This project is licensed under the MIT License. See LICENSE.
