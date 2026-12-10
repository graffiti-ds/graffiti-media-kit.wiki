Use the [interactive playground](https://graffiti-ds.github.io/graffiti-media-kit/) to explore MediaKit in your browser and verify native media operations with your own devices, permissions and language resources. The demonstrations are not a fixed browser support matrix.

## Using the demonstrations

The playground uses the compiled library and native browser APIs for file acquisition, camera capture, audio recording, monitoring and speech recognition. Start and stop each capability independently. The recorder can share its stream with the level monitor; microphone-consuming demonstrations are coordinated to avoid conflicting use.

Use **Release all resources** to cancel active demonstrations, clear previews and revoke preview object URLs. The page cannot necessarily dismiss native permission prompts or cancel language resource installation.

## File and media acquisition

The file demonstration defaults to **Native (one attachment action)**. Switch to **Separate acquisition actions** to request files, media or camera individually. Native source menus remain platform-dependent.

## Explicit checks and controller health

The Runtime diagnostics section provides **Test audio runtime**, **Test microphone** and **Test camera**, with optional first-frame verification for the camera. The existing camera preview provides **Verify preview frames**. These checks are explicit, not performed during passive initialization. **Cancel runtime check** abandons the current observation; a native permission prompt may remain open. The camera, recording, monitoring and recognition demos display their own health independently of their lifecycle state. A failed monitor does not necessarily mean that recording is unavailable.

## Speech recognition and local language resources

The recognition language initially follows the browser's preferred language, with `en-US` as a fallback. It remains editable. Dictation is the default quality; Command and Conversation can also be selected. Opening the playground does not query native speech language availability. Select **Check availability** to check all three qualities and display the browser's reported availability. Changing the language clears previous results without issuing another query. Changing quality selects the corresponding result without another query. Check availability again to refresh the results, for example after an external download. This keeps initialization passive even in browser environments with incomplete experimental speech implementations.

Installation is enabled only if the selected quality is downloadable and the browser exposes the installation API. The playground shows an installation status and rechecks availability when the request settles. Installation is always explicit; native download progress is not exposed and cleanup cannot reliably cancel an in-progress native installation. Availability checks are bounded to ten seconds and obsolete responses are ignored. Unsupported queries, invalid language tags and failed checks are reported separately from unavailable resources.

The selected quality is passed to the language availability, installation and recognition APIs. Browser implementations may ignore this experimental preference. Local-only processing remains the default. If local dictation is unavailable, try another quality or explicitly select a processing policy that permits remote recognition. No automatic remote fallback or language download is introduced.

## Live diagnostics

The diagnostic panel shows the latest 200 events in reverse chronological order. Each event has a sequence number, relative elapsed milliseconds, source, type and explicitly selected details. Use the source filter to focus on one demonstration. High-frequency level, recording progress and transcript events are omitted to avoid flooding the history. Once the buffer fills, older events are discarded and the omitted count increases.

The **Download JSON report** action saves the complete retained history, not just the visible filtered events, together with the latest capability and permission snapshots. No request is sent by the playground. The report uses schema version 1 (a playground diagnostic format, not a public library API).

The report is built from an explicit allowlist. It includes API flags, known recording formats, permission states, device counts, lifecycle states, activity event names, typed error codes and operation identifiers, controller health status and reason, runtime probe kind and status, termination reasons, restart counts and selected numeric metadata such as recording size and duration. It does not include filenames, file or image contents, audio bytes, waveform samples, transcripts, speech language tags, device labels or identifiers, raw native errors, error messages, stack traces, URLs, user agent strings or absolute timestamps. Raw probe details (including device-specific measurements) are not copied into the report. Unknown strings are replaced with a fixed value rather than copied.

The report still reveals some technical information and interaction timing. Review it before sharing. No diagnostic history is persisted across ordinary page reloads. **Clear history** resets the event history, sequence numbers and relative clock but retains the latest capability and permission snapshots. **Release all resources** stops the demos and clears their preview output; it deliberately retains diagnostic history so cleanup can be inspected. Clear it separately if desired.

## Related documentation

See [Runtime Compatibility](Runtime-Compatibility) for the distinction between capability detection, permission inspection, runtime probes and controller health. For integration patterns, see [Application Integration](Application-Integration).
