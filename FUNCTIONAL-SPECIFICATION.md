# EAC + DR Log Viewer — Functional Specification

**Project:** foobar2000 Spider Monkey Panel EAC + DR Log Viewer  
**Repository:** https://github.com/tom2tec/foobar2000_smp_eac_log_viewer  
**Current release:** 1.2.6  
**License:** MIT  
**Platform:** Windows

## 1. Project purpose

Provide a lightweight, read-only foobar2000 panel for locating and displaying EAC extraction logs and associated DR logs.

The viewer should make extraction history accessible, help identify the relevant extraction record, and warn when the log's track identity does not agree with the selected audio file.

It is not intended to be a comprehensive log-analysis or music-library management application.

## 2. Operating environment

- foobar2000 with Spider Monkey Panel (SMP).
- Windows filesystem access.
- Default UI (DUI), currently implemented.
- Columns UI (CUI), planned compatibility.
- Local drives and network paths, subject to filesystem accessibility.

The minimum supported foobar2000 and SMP versions remain to be established.

## 3. Existing functionality — Version 1.2.6

- Identifies the currently playing track or, when playback is stopped, the focused track.
- Locates candidate log files in the directory containing the audio file.
- Recognizes album-specific `.log` filenames.
- Recognizes artist-and-album `.log` filenames.
- Recognizes specified generic EAC and DR filenames.
- Collects and displays multiple matching log files.
- Displays the original contents of each readable log.
- Uses monospace text formatting.
- Highlights EAC success messages in green.
- Highlights EAC error messages in red.
- Highlights lines containing `Official DR` in green.
- Displays a simplified extraction-status summary when recognizable.
- Supports mouse-wheel scrolling.
- Refreshes when playback changes tracks.
- Refreshes when the focused track changes.
- Refreshes when metadata changes on the currently displayed track.
- Avoids refreshing for unrelated track metadata changes.

**Current limitations:** Searches only the audio file's directory; does not sort by extraction date; does not compare log identity with audio metadata; uses hardcoded DUI colours and font selection.

## 4. Functional requirements — Planned

### 4.1 Log discovery and location

- FR-001: Continue locating logs associated with the selected audio track.
- FR-002: Allow users to configure a separate log-folder location.
- FR-003: Retain the existing audio-directory search as the default.
- FR-004: Support accessible local and UNC/NAS log-folder paths.
- FR-005: Define whether configured-folder searching supplements or replaces audio-directory searching.
- FR-006: Handle missing folders, unavailable network locations and unreadable logs without crashing.

### 4.2 Extraction-date recognition and sorting

- FR-007: Identify extraction dates and times in supported EAC log formats.
- FR-008: Sort logs by extraction date and time, newest first.
- FR-009: Place logs with missing or unrecognized dates after dated logs.
- FR-010: Display extraction date and time in each log heading.
- FR-011: Display EAC version information when available.
- FR-012: Preserve original log contents and filenames.

### 4.3 Log and audio metadata comparison

- FR-013: Compare the log's artist against audio-file metadata.
- FR-014: Compare album information.
- FR-015: Compare track numbers.
- FR-016: Compare track titles.
- FR-017: Compare track duration when reliable information is available.
- FR-018: Identify and highlight possible identity mismatches.
- FR-019: Distinguish identity warnings from extraction errors.
- FR-020: Treat missing or ambiguous information as inconclusive rather than automatically declaring a mismatch.

A mismatch indicates that a log may not belong to the selected audio file. It does not, by itself, prove that the audio extraction was incorrect.

### 4.4 Extraction-status presentation

- FR-021: Make successful extraction and verification messages easy to identify.
- FR-022: Make reported extraction errors easy to identify.
- FR-023: Distinguish incomplete or unrecognized verification information from confirmed success or failure.
- FR-024: Retain access to the complete original log.

### 4.5 Interface compatibility

- FR-025: Support both Default UI and Columns UI.
- FR-026: Select appropriate fonts for the active interface.
- FR-027: Use appropriate theme colours where practical.

## 5. Behaviour and decision rules

The following rules will guide implementation:

- Newest dated extraction appears first.
- Undated logs remain accessible and appear after dated logs.
- Original log files are never modified.
- Multiple matching logs remain individually identifiable.
- Metadata comparisons should tolerate harmless formatting differences where appropriate.
- Missing metadata must not automatically produce a mismatch warning.
- A historical successful extraction must not be represented as proof of current file integrity.
- Sorting must not change the underlying log contents.

Additional decisions, including duplicate-log handling and configured-folder search precedence, must be settled before implementing the corresponding features.

## 6. Error handling

The viewer should handle:

- No selected or focused track.
- No matching log files.
- Missing or inaccessible log directories.
- Unreadable or malformed log files.
- Unsupported or unrecognized extraction-date formats.
- Missing or incomplete identity information.
- Unavailable network shares.

Errors should be reported without terminating the panel.

## 7. Acceptance criteria and testing

Each major enhancement must be tested independently before proceeding.

| Feature | Acceptance criterion |
|---|---|
| Date recognition | Correctly identifies dates in representative EAC logs. |
| Date sorting | Displays multiple logs newest first. |
| Missing dates | Places undated logs after dated logs. |
| Configured folder | Finds logs in the user-selected location. |
| Network paths | Handles accessible and unavailable shares gracefully. |
| Identity comparison | Correctly identifies deliberately introduced metadata mismatches. |
| Missing metadata | Does not report unsupported comparisons as confirmed mismatches. |
| Status presentation | Distinguishes recognizable success and error messages. |
| CUI compatibility | Runs and displays correctly in Columns UI. |
| DUI compatibility | Retains existing Default UI functionality. |

Regression testing must confirm that existing playback, focus, scrolling, log discovery and metadata-refresh behaviour continue to work.

## 8. Out-of-scope functionality

The following are deliberately excluded from the viewer's responsibilities:

- Comprehensive parsing of every field in an EAC log.
- Extraction of all track-level CRC and technical configuration data into a database.
- Parsing or calculating Dynamic Range measurements.
- Replacing existing DR tag-reading functionality.
- Modifying audio-file tags.
- Modifying original EAC or DR logs.
- Independently verifying the integrity of current audio files.
- Maintaining a permanent extraction-history database.
- Managing music-library metadata or provenance.
- Direct integration with the Music Library Knowledgebase (MLK).

## 9. Why the viewer should not parse entire logs or DR values

### Preserve the viewer's purpose

The viewer's primary responsibility is to locate and display original extraction records. It should extract only the information needed for sorting, identification and status presentation.

Displaying a complete log is not the same as comprehensively interpreting every field in it.

### Avoid duplicating existing metadata

DR measurements are already stored in the user's audio-file tags. Reading and processing the same values from DR logs would duplicate an existing metadata function.

The original DR logs remain useful as supporting historical evidence, but parsing their measurements is not currently justified.

### Preserve original evidence

EAC logs document historical extraction activity. The original text should remain available and unmodified.

Any information extracted for display should be treated as a derived interpretation, not a replacement for the source record.

### Avoid unnecessary complexity

Comprehensive parsing would require handling differences between EAC versions, log formats, extraction configurations and unusual or incomplete records.

That additional complexity is better handled by a separate parser or application if a genuine need arises.

### Keep responsibilities separate

The viewer should handle log discovery, display, chronological sorting, identity checking and basic status presentation.

A separate EAC parser could eventually provide structured extraction-history data for export, analysis or MLK integration.

**Design principle:** The viewer presents the evidence and identifies relevant discrepancies; separate tools handle comprehensive extraction-data analysis and management.

## 10. Development roadmap

| Stage | Planned work |
|---|---|
| 1 | Extraction-date recognition and chronological sorting |
| 2 | Configurable log-folder location |
| 3 | Log-to-audio metadata identity checking |
| 4 | Improved extraction-status presentation |
| 5 | CUI compatibility and interface refinements |

Each stage should be implemented, tested and documented before proceeding to the next.

## 11. Development and documentation policy

- Released functionality must be confirmed against the published source code.
- Planned functionality must not be described as already implemented.
- Requirements should describe expected behaviour, not dictate specific JavaScript implementation details.
- Original logs and audio tags must remain unchanged.
- The README should describe the current released version.
- This specification should describe the intended functionality and development boundaries.
- Release notes should document the actual changes made in each version.

---

*Document status: Functional specification and development reference. Version 1.2.6 is the implementation baseline; subsequent requirements remain planned until implemented and tested.*
