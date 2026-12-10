Graffiti.MediaKit provides framework-independent building blocks for media workflows. The consuming application remains responsible for presentation, application state, accessibility, localization, attachment validation and editor transactions. The examples describe application-owned integration patterns, not additional components or adapters shipped by MediaKit.

## Application responsibilities

A media library should not determine which files an application accepts or how they are presented. Keep native acquisition separate from file validation, draft attachment state, upload progress and editor transactions. Existing file selection and upload pipelines can accept standard `File` objects from MediaKit without changing their application-level rules.

The `accept` option overrides the media kind hint. It does not intersect source-specific restrictions with an application's allowed file types. Perform this intersection and validate actual files in the application, including server-side validation for uploaded data.

## Integrating native browser operations

### User interaction and asynchronous results

A native file picker should be opened directly from a click or equivalent user activation. A long asynchronous preparation step before opening it can lose that activation. Prepare configuration and validate application state synchronously where possible, then start native acquisition.

Media sessions can involve asynchronous permission requests. The originating component may be destroyed or disabled before startup resolves. Use session-specific cancellation and recheck application state before applying results. Cancellation prevents obsolete results from changing the current view, but some operating system dialogs and native operations cannot be interrupted directly.

### Choosing attachment actions

Prefer one Add attachments action for message editors and uploaders when the platform should choose the source. `getFileSelectionActions("native")` returns the recommended action list; call `selectAttachments()` from its click handler. Use `getFileSelectionActions("separate")` to present distinct file, media and camera actions when the application needs them. Both strategies use native pickers, so the exact sources remain platform-dependent. See [File and Media Acquisition](File-and-Media-Acquisition).

### Application-managed validation

Use one attachment pipeline for files returned from native selection, paste, drop, camera capture and audio recording. The acquisition method should not determine whether an otherwise identical file is accepted. An application can retain source metadata for user feedback without changing the native `File` object.

| Source | Application value |
| --- | --- |
| Native picker | One or more files |
| Native photo capture | A single file or no selection |
| Clipboard or drop | A synchronous file snapshot |
| Live camera | Captured image file |
| Audio recorder | Recording file and related metadata |
| Speech recognizer | Text, not a media attachment |

### Accessible controls

Provide keyboard-operable controls for every acquisition workflow that relies on a pointer or a gesture. An attachment drop target should have an ordinary file selection alternative. A recording action should expose its current state, permit cancellation and communicate permission failures. Dictation status should distinguish listening, pending initialization, finalization and completion without announcing every high-frequency intermediate measurement.

## File uploader

Keep the application’s native input, source menus, accepted types, count and size restrictions, drop-zone styling and upload lifecycle. Adapt the low-level picker functions where appropriate. Route picker results and transfer files through the same existing file selection and validation path.

```typescript
import { bindFileInput, getDroppedFiles, hasTransferFiles } from "@stuebersystems/graffiti-media-kit";

// input, dropZone, addFiles and enabled are supplied by the component.
const listeners = new AbortController();
const unbind = bindFileInput(input, files => {
  if (enabled()) addFiles(files);
});

dropZone.addEventListener("dragover", event => {
  if (event.dataTransfer && hasTransferFiles(event.dataTransfer)) {
    event.preventDefault();
    event.dataTransfer.dropEffect = enabled() ? "copy" : "none";
  }
}, { signal: listeners.signal });

dropZone.addEventListener("drop", event => {
  const files = getDroppedFiles(event);
  if (!files.length && !hasTransferFiles(event.dataTransfer)) return;
  event.preventDefault();
  if (enabled() && files.length) addFiles(files);
}, { signal: listeners.signal });

// On component destruction:
unbind();
listeners.abort();
```

The code is an application-owned adapter rather than an uploader implementation. Ensure that disabled/read-only state is checked before consuming files, and keep normal keyboard file selection available.

## Message editor

Route clipboard files and dropped files into the same validated draft-attachment pipeline as native selection. The application can distinguish `clipboard` and `drop` sources in its own attachment metadata, provided these values are part of its declared source types.

```typescript
import { getClipboardFiles, selectAttachments } from "@stuebersystems/graffiti-media-kit";

// These are adapter-level handlers, not existing Graffiti public methods.
function handleMessagePaste(event: ClipboardEvent): void {
  if (!attachmentsEnabled()) return;
  const files = getClipboardFiles(event);
  if (!files.length) return;
  event.preventDefault();
  validateAndAddAttachments(files, "clipboard");
}

async function handleAddFiles(signal: AbortSignal): Promise<void> {
  const files = await selectAttachments({ multiple: true, signal });
  if (!signal.aborted && attachmentsEnabled() && files.length) {
    validateAndAddAttachments(files, "files");
  }
}
```

For drag and drop, follow the uploader example, scoped to the editor's intended drop area. Do not intercept ordinary text paste or drop. Preserve current attachment limits, rejected-file reporting, action IDs, and safeguards against results arriving after an editor is disabled or replaced.

## Markdown editor

When integrating with a Markdown editor based on Tiptap or ProseMirror, extend the editor hooks deliberately if file insertion is enabled, preserving existing transaction and resource validation. Use the existing editor extension/transaction mechanism rather than installing competing handlers on the document. For example, a ProseMirror paste hook can consume a file event only when the application accepts responsibility for it:

```typescript
import { getClipboardFiles } from "@stuebersystems/graffiti-media-kit";

function handleMarkdownPaste(event: ClipboardEvent): boolean {
  if (!canInsertAttachments()) return false;
  const files = getClipboardFiles(event);
  if (!files.length) return false;
  event.preventDefault();
  void insertValidatedMedia(files).catch(reportError);
  return true;
}
```

Wire this adapter into the actual editor hook with its required signature. Preserve the Markdown Editor's own text, HTML and Markdown paste processing for events that are not consumed. Any file upload, media URL resolution, insertion position, undo/redo transaction or stale-editor protection remains the editor/application's responsibility.

## Textarea and dictation

A plain textarea should normally leave clipboard text and drag behavior untouched. Only introduce file acquisition when the application supports attachments. For optional dictation, use `createSpeechRecognizer` and insert finalized text through the application's normal value-change path. Consume only `event.finalizedTranscript` (or `event.finalizedSegments`) from `result` events to avoid inserting the same text repeatedly. Keep interim text separate, retain the default `local-only` policy, and dispose the recognizer when the component is destroyed. If cancellation must undo already committed text, manage that in the editor transaction or stage the transcript until completion. See [speech recognition](Speech-Recognition) for incremental insertion and restart behavior. See the [configuration guide](Configured-Controllers) and [lifecycle guide](Session-Lifecycle-and-Resource-Ownership).

## Integrating voice messages

### Recording and monitoring together

A message editor may offer recording, a live level display and a preview of the completed audio. The recorder owns the acquired microphone; the monitor can borrow that stream. Stop monitoring before disposing of the recorder whenever practical.

```typescript
const recorder = createAudioRecorder({ maxDurationMs: 60_000 });
const monitor = createAudioLevelMonitor({ waveformSampleCount: 48 });

// Record action
await recorder.start();
await monitor.start({ stream: recorder.stream! });

// Stop action
await monitor.stop();
const recording = await recorder.stop();

// Application-owned attachment workflow
addValidatedAttachment(recording.file);
```

The example illustrates separate user actions. It assumes recorder and monitor startup have succeeded; production code must handle startup failures, automatic recording completion and cleanup. Borrowing the stream avoids a second independent microphone acquisition. Browser audio activation requirements may still require an additional gesture.

### Generating a completed preview

```typescript
const waveform = await createAudioWaveform(recording.blob, {
  sampleCount: 96
});
```

Treat waveform generation as an optional presentation enhancement. Failure to decode a recording into an envelope need not invalidate an otherwise accepted attachment. Keep recording, playback and waveform state separate.

## Integrating speech commands

A speech recognizer can produce text for a short command, but the meaning of that text is an application concern. A command dispatcher should define its accepted phrases, resolve ambiguities and verify authorization before executing actions. MediaKit does not provide a shortcut registry or execute spoken instructions.

```typescript
const commands = createSpeechRecognizer({
  language: "en-GB",
  quality: "command",
  continuous: false,
  policy: "local-only"
});
```

A command configuration still depends on the native language model being available. See [Local Speech Recognition](Local-Speech-Recognition).

## Using media controllers in a framework

### Component lifecycle

Create controllers in an application service or component instance, depending on ownership. Connect event subscriptions to the framework's ordinary state update mechanism. On destruction, detach subscriptions and dispose any controller owned by that component. A shared service must not be disposed by an individual consumer while other consumers still require it.

### Rendering state

Use controller state as the source of media lifecycle information and application state as the source of business-level permissions, attachment validation and editor behavior. Avoid creating a second independently mutable copy of lifecycle state that can diverge from the controller. Render `health` separately so that an active but interrupted or degraded session can display appropriate feedback. Subscribe with `subscribeHealth()` and detach that subscription during teardown.

### Localizing errors

Use `MediaError.code` as the key for application-provided localized messages. Use the optional `operation` identifier to distinguish failing native operations without parsing error strings. Native messages are useful for private debugging but may contain implementation-specific details. A consistent user interface should explain the action the user can take, such as granting microphone access, connecting a device or selecting an available recognition language.

## Integration boundaries

The examples use application-supplied callbacks and are not drop-in Graffiti or Angular components. MediaKit remains independent of the consuming framework. Maintain separate UI, application validation and upload layers; the [file acquisition guide](File-and-Media-Acquisition) documents the shared native extraction contract.

## Recommended usage

Use the simplest acquisition function that satisfies the workflow. Introduce a reusable controller only when there is a media session to manage. Keep native objects at the boundary and route results into existing application-level validation and state management. Test ordinary keyboard input and text paste as well as native media interactions.
