`createSpeechRecognizer()` converts speech into text through the browser's native Web Speech API. It does not record an audio file, provide an editor, upload audio itself, or use an external transcription library. Use an audio recorder if the application needs a voice message instead of text.

## Recognition versus audio recording

Audio recording produces an encoded audio file, while speech recognition produces text. A speech recognizer is not a recorder and does not provide an audio file or accept arbitrary recorded audio for transcription. The native recognition engine determines how microphone input is collected and processed.

| Use case | API |
| --- | --- |
| Attach a voice message | `createAudioRecorder()` |
| Dictate text into an editor | `createSpeechRecognizer()` |
| Recognize a brief spoken command | `createSpeechRecognizer()` with suitable language and quality |
| Display signal amplitude | `createAudioLevelMonitor()` |

### Function signature

```typescript
createSpeechRecognizer(defaults?: SpeechRecognitionDefaults): SpeechRecognizer;
```

The factory accepts reusable defaults, including language and processing policy. A language is required when the session is started, but can be supplied either through factory defaults or session overrides.

## Starting a session

Create a recognizer once per independent dictation UI. Supply a BCP 47 language tag in the factory defaults or the session options. Call `start()` from a user interaction; the browser may need permission or user activation. Importing the library and creating the controller are safe in Node.js and server-side rendering environments.

```typescript
import { createSpeechRecognizer } from "@stuebersystems/graffiti-media-kit";

const recognizer = createSpeechRecognizer({ language: "de-DE" });

// From a user-initiated Dictate action:
await recognizer.start();
const completion = recognizer.completion!;

// From a Stop action:
const result = await recognizer.stop();
console.log(result.finalTranscript);
```

Handle errors from both `start()` and `completion` when using automatic session completion. `stop()` requests a final native result and waits for termination; `cancel()` aborts and discards results. Call `dispose()` when the owning component is destroyed. A cancelled logical session's completion rejects with `cancelled` rather than returning text.

## Language and processing

Provide a valid BCP 47 language tag in the factory defaults or session options. The language is canonicalized, for example `en-us` becomes `en-US`. The default processing policy is `local-only`, the default quality is `dictation`, and continuous recognition and interim results are enabled by default.

See [Local Speech Recognition](Local-Speech-Recognition) for the processing policies, recognition quality, language checks and explicit installation. A successful availability check does not guarantee that recognition will start.

## Recognition options

### Continuous recognition

Continuous recognition is enabled by default. It allows the native engine to produce multiple recognition results during a session. It does not guarantee that the browser will keep listening indefinitely. A browser can terminate a continuous recognition session on its own.

```typescript
const recognizer = createSpeechRecognizer({
  language: "en-GB",
  continuous: false,
  interimResults: false
});
```

Use noncontinuous recognition for brief interactions when a single native recognition session is sufficient. Automatic restarts require continuous recognition.

### Provisional recognition results

Interim results are enabled by default. They provide low-latency feedback but can be revised or removed by the recognition engine. When interim results are disabled, the application should not expect the same provisional updates.

```typescript
const dictation = createSpeechRecognizer({
  language: "de-DE",
  interimResults: true
});
```

The language selection applies to recognition, not to the application's display locale. The library does not translate the recognized text.

## Recognition result types

### Result snapshot

Snapshot of the current logical speech recognition result.

Contains finalized and provisional transcripts alongside the individual recognition segments. Finalized results may include text accumulated across native recognition restarts, while interim results represent the current provisional recognition output.

| Property or method | Description |
| --- | --- |
| `readonly finalTranscript: string` | Combined text of all finalized recognition segments. |
| `readonly interimTranscript: string` | Combined provisional text that may change as recognition progresses. |
| `readonly segments: readonly SpeechSegment[]` | Ordered collection of finalized and provisional recognition segments. |

### Recognition segments

Represents the primary recognition alternative of an individual native result.

Finalized segments represent completed recognition results and can be committed to application content. Provisional segments should be treated as temporary because the recognition engine may replace or remove them in subsequent result events.

| Property or method | Description |
| --- | --- |
| `readonly text: string` | Recognized text, preserving the whitespace and punctuation supplied by the browser. |
| `readonly final: boolean` | Whether the recognition engine has finalized this segment. |
| `readonly confidence: number` | Confidence score reported by the native recognition engine. Typically ranges from zero to one. The value is preserved without normalization because its reliability and interpretation depend on the recognition engine. |

### Segment confidence

Each native result contributes its primary alternative. Confidence is supplied by the recognition engine and is not a calibrated universal probability. Use it as optional contextual feedback, not as the sole authorization condition for executing a sensitive application command.

### Transcript composition

The finalized and provisional text strings are assembled by concatenating their corresponding segments in order. The library does not insert punctuation, spacing or separators. Applications should preserve the browser's text unless they have an explicit language-aware editing policy.

## Complete snapshots and incremental finalized text

A `result` event provides three values:

| Property | Meaning |
| --- | --- |
| `result` | Immutable logical-session snapshot of all confirmed text and the latest provisional text |
| `finalizedSegments` | Readonly array containing only segments newly finalized by this update |
| `finalizedTranscript` | Concatenated text of those newly finalized segments |

Native result lists repeat confirmed results and may replace or remove provisional ones. MediaKit tracks the finalized prefix for each native recognizer so previous final segments are not delivered twice as deltas. A new native recognizer starts its own result index but continues the logical session's confirmed transcript. Repeated words spoken again are not deduplicated by text. Finalized deltas may be empty (for example during an interim-only update). Whitespace and punctuation are preserved exactly as supplied by the browser; the library does not insert spaces between native sessions or infer language-specific formatting.

```typescript
recognizer.subscribe(event => {
  if (event.type === "result") {
    showInterimText(event.result.interimTranscript);
    if (event.finalizedSegments.length) {
      appendFinalText(event.finalizedTranscript);
    }
  }
  if (event.type === "terminated") {
    showInterimText("");
  }
});
```

The example callbacks belong to the application. Do not append the entire `finalTranscript` on each update: it includes previous results. If you display a transcript preview instead of inserting into an editor, replace the preview with the complete snapshot instead. Only final text should be committed to a document. On technical failure the recognizer retains confirmed text; cancellation clears the controller's results but cannot undo previously inserted editor text. An editor can stage deltas and commit them after successful completion, or use its own undo/redo and transaction model. Cursor position, whitespace at insertion boundaries, and applying changes are application responsibilities.

## Processing recognition results

### Replacing a preview

Suppose a native recognizer first reports provisional text, then finalizes it and adds another provisional segment. The following values illustrate how a complete snapshot differs from a delta. Actual words, spacing and segmentation depend on the recognition engine.

| Update | Final transcript | Interim transcript | Finalized delta |
| --- | --- | --- | --- |
| 1 | Empty | `Hello` | Empty |
| 2 | `Hello ` | `wor` | `Hello ` |
| 3 | `Hello world` | Empty | `world` |

To display a live preview, replace the previous preview with the current snapshot. To commit text incrementally, append only the newly finalized delta. Appending the entire final transcript on every event would duplicate previous segments.

### Committing only on completion

```typescript
await recognizer.start();
const completion = recognizer.completion!;

// When the session ends successfully:
const result = await completion;
console.log(result.finalTranscript);
```

This approach avoids modifying the destination document while recognition is still running. If the user cancels or the operation fails, the application can leave the document unchanged. The recognition controller cannot roll back earlier edits made by the application.

### Incremental insertion

An editor can also commit each finalized delta to its own transaction system. The application must decide how to preserve selection, maintain the insertion position, handle concurrent user edits and group changes for undo. Keep interim text outside the committed document.

```typescript
const unsubscribe = recognizer.subscribe(event => {
  if (event.type === "result") {
    if (event.finalizedTranscript) {
      insertAtCurrentSelection(event.finalizedTranscript);
    }
    updatePreview(event.result.interimTranscript);
  } else if (event.type === "terminated") {
    updatePreview("");
  }
});
```

Here `insertAtCurrentSelection()` and `updatePreview()` are application-provided functions. Do not perform both incremental insertion and full transcript insertion after completion unless that is explicitly intended.

## Activity events

The recognizer forwards `audio-start`, `audio-end`, `sound-start`, `sound-end`, `speech-start`, `speech-end` and `no-match` when emitted by the current native recognizer. Use them for optional UI feedback. They describe browser recognition activity, not calibrated microphone levels, and are not guaranteed to arrive in a particular order or at all. `no-match` is not a technical failure; the distinct native `no-speech` error still rejects the session. Reset activity indicators when recognition enters `starting`, `idle` or `disposed`, since browsers may not emit matching end notifications.

## Bounded recognition restarts and duration

A browser may end continuous recognition on its own. Automatic restarts are disabled by default. Opt in for longer dictation using `maxRestarts` with continuous recognition enabled:

```typescript
const dictation = createSpeechRecognizer({
  language: "de-DE",
  continuous: true,
  interimResults: true,
  maxDurationMs: 120_000,
  maxRestarts: 3,
  restartDelayMs: 250
});
await dictation.start();
const complete = dictation.completion!;
// The same completion promise covers every native session in this dictation.
```

| Option | Default | Behavior |
| --- | --- | --- |
| `maxDurationMs` | Not limited by the library | Positive finite milliseconds, within the timer range |
| `maxRestarts` | 0 | Integer 0–100; requires continuous recognition when nonzero |
| `restartDelayMs` | 250 ms | At least 100 ms, within the timer range |
| `startupTimeoutMs` | 60,000 ms | Initial startup (including local availability check) and each replacement's startup |
| `stopTimeoutMs` | 10,000 ms | Native finalization deadline |

A successful native `end` can schedule a replacement recognizer after the configured delay. During this interval and its startup, the logical state is `starting`; `restart` reports the scheduled attempt number and delay. The same completion promise and authorization remain in force. Old native listeners are detached; stale events cannot change results. Interim text is removed and a result update with an empty delta is emitted if needed. No errors, including `no-speech`, network failures or permission denial, are automatically retried. Browsers can refuse automatic restart without a new gesture or permission; failures are reported, not bypassed. Native speech lost between sessions cannot be recovered, and uninterrupted listening is not guaranteed.

The duration budget starts at the first successful native start and includes all restart delays and replacement startup time. Reaching it requests graceful stop if active (so final text can still arrive), or ends the logical session without starting further recognition. Finalization can take up to `stopTimeoutMs` after that request. Timer throttling and native behavior mean these are best-effort deadlines, not hard microphone or wall-clock guarantees.

`stop()` during initial startup cancels the pending session. During a restart delay or replacement startup, it completes successfully with already confirmed text and prevents further native activation. `cancel()`, an external `AbortSignal`, and `dispose()` cancel the entire logical session, including pending restarts, and discard results.

## Termination and completion

After a session ends, `recognizer.termination` provides an immutable snapshot with `reason`, `result`, `restarts` (the number of automatic restarts scheduled, including an interrupted delay) and optional `error`. The `terminated` event reports the same snapshot. The existing `end` event is still emitted only on successful logical completion and now includes `reason`. Technical errors emit `error`; cancellation does not. A synchronous listener that starts another session or disposes the controller may supersede subsequent terminal notifications; capture the `completion` promise to observe the accepted session independently of future starts.

| Reason | Meaning | Completion |
| --- | --- | --- |
| `stopped` | Application requested graceful stop | Resolves |
| `native-ended` | Native recognition ended with no restart requested | Resolves |
| `duration-limit` | Configured logical duration was reached | Resolves |
| `restart-limit` | Native recognition ended after all allowed restarts | Resolves |
| `cancelled` | User, signal, disposal, or native cancellation | Rejects |
| `error` | Native, startup or finalization failure | Rejects |

The termination property is cleared by the next accepted start, idle `cancel()` or `dispose()`. Invalid start options before accepting a session leave the previous result and termination intact. On disposal the terminal event may be observed by existing listeners, but the controller clears its retained result and termination after disposal.

## Recognition health

The recognizer implements the shared health contract. An active native recognition session reports `healthy` based on lifecycle evidence, not the accuracy or presence of recognized text. Between native sessions during automatic restart it can report `unknown` with reason `native-restart`. Session failures can report `failed`. Read `recognizer.health` and subscribe with `recognizer.subscribeHealth()` independently of transcript and activity events. Health observation does not change the selected processing policy. See [Session Lifecycle and Resource Ownership](Session-Lifecycle-and-Resource-Ownership).

## Recognition sessions and native restarts

### Logical versus native sessions

A logical session is the complete operation initiated by one accepted `start()` call. It can contain one or more native recognizer instances. Restart configuration is a bound on the number of additional native instances, not the number of result events or spoken utterances.

For example, `maxRestarts: 2` permits the initial native recognition and up to two replacements after normal native endings. If the last replacement ends normally before another termination condition is reached, the logical session completes with `restart-limit`.

### Stopping during a restart

The controller's `starting` state can describe initial startup or a pending replacement. Stopping during initial startup cancels the logical session. Stopping during a replacement delay or startup completes successfully with already confirmed text. Cancelling during either stage discards all results and prevents further replacement instances.

The distinction allows a user to stop a long dictation while the browser is between native sessions without losing confirmed text.

### Preserving the processing policy

Once a native processing mode has been selected for a logical session, replacements retain that mode. A native error or restart failure cannot silently switch local recognition to browser-default recognition. A new accepted start is required to reconsider processing policy or language.

## Controller and option reference

### SpeechRecognizer

Reusable, framework-independent speech-to-text controller.

The controller coordinates one logical recognition session at a time. Applications subscribe to recognition results and lifecycle events to implement dictation, transcription previews or other speech-driven interactions.

The controller does not record audio files, insert text into editors or interpret recognized text as application commands.

| Property or method | Description |
| --- | --- |
| `readonly state: MediaSessionState` | Current lifecycle state of the recognition controller. |
| `readonly health: MediaHealthSnapshot` | Latest immutable operational health observation. |
| `subscribeHealth(listener: (health: MediaHealthSnapshot) => void): () => void` | Subscribes to subsequent health changes; returns an unsubscribe function. |
| `readonly processing: "local" \| "browser-default" \| undefined` | Processing mode selected for the current logical recognition session. "local" indicates that on-device processing has been requested and enabled through the native API. "browser-default" indicates that processing decisions are delegated to the browser and may involve a remote service. Undefined before processing mode selection or when no session exists. |
| `readonly result: SpeechResult` | Current recognition result. During recognition, the result may contain finalized and provisional text. After normal completion or failure, only finalized text is retained. Explicit cancellation clears it. |
| `readonly termination: SpeechTermination \| undefined` | Terminal snapshot of the most recently terminated session, if available. |
| `readonly completion: Promise<SpeechResult> \| undefined` | Completion promise associated with the latest accepted logical recognition session. Resolves with the finalized recognition result or rejects when the session fails or is cancelled. Automatic native restarts do not replace this promise. Previously captured completion promises remain valid across subsequent logical sessions. |
| `subscribe: MediaSubscription<SpeechRecognitionEvent>` | Subscribes to lifecycle, recognition, activity, restart and termination events. |
| `start(options?: Partial<SpeechRecognitionOptions>): Promise<void>` | Starts a logical speech recognition session. Combines controller defaults with session-specific overrides, validates the requested processing policy and initializes the native recognition engine. The browser may request microphone permission during initialization. The returned promise normally resolves when the first native start event is received. Session completion is exposed separately through the completion property. |
| `stop(): Promise<SpeechResult>` | Requests normal termination of the current recognition session. Active native recognition is stopped gracefully, allowing the engine to deliver additional finalized results before ending. Pending automatic restarts are cancelled. Stopping before the first native start cancels initialization. Repeated stop requests during finalization return the existing completion promise. If a successful result is retained in the idle state, that result is returned. |
| `cancel(): void` | Cancels recognition without committing additional recognition results. An active session is terminated, native resources are released and its completion promise is rejected. All accumulated recognition text is discarded. Calling this method while idle also clears retained results and termination information. |
| `dispose(): void` | Permanently disposes of the recognition controller. Cancels any current session, clears retained recognition results and completion references, and removes event subscriptions. A disposed controller cannot start another session. |

### SpeechRecognitionOptions

Configures an individual speech recognition session.

Recognition settings can be supplied as persistent controller defaults or overridden when starting a session. Cancellation signals and remote fallback authorization are session-specific and must not be retained as controller defaults.

| Property or method | Description |
| --- | --- |
| `language: string` | Language to recognize, expressed as a BCP 47 language tag. For example, "en-US", "de-DE" or "fr-FR". The language identifier is validated and canonicalized before being passed to the native recognition engine. |
| `policy?: SpeechProcessingPolicy` | Processing policy controlling the use of local and potentially remote recognition services. Defaults to "local-only". |
| `allowRemote?: boolean` | Explicitly authorizes remote fallback when using the "local-preferred" processing policy. Must be supplied for each session that permits fallback. This option does not override the "local-only" policy. Selecting "browser-default" directly delegates processing decisions to the browser without requiring this additional authorization flag. |
| `continuous?: boolean` | Whether the native recognizer should continue beyond an individual recognition result. Defaults to true. Continuous recognition does not guarantee that the browser will keep recognition active indefinitely. Automatic restarts can compensate for normal native ends. |
| `interimResults?: boolean` | Whether provisional recognition results should be emitted before finalization. Defaults to true. Interim results may change as recognition progresses and should not be permanently inserted into application content. |
| `quality?: SpeechRecognitionQuality` | Preferred recognition quality for browser implementations supporting this option. Defaults to "dictation". The same quality preference is used when inspecting local language availability and configuring the native recognizer. |
| `maxDurationMs?: number` | Maximum logical recognition duration, in milliseconds. The duration budget begins with the first native start event and includes subsequent native recognition periods and automatic restart delays. Reaching the limit initiates normal session termination, preserving finalized recognition results. Native finalization may continue beyond the configured duration budget. |
| `maxRestarts?: number` | Maximum number of automatic restarts following normal native recognition ends. Defaults to zero, disabling automatic restarts. Must be an integer between zero and 100. Automatic restarts require continuous recognition and are not attempted after native errors. |
| `restartDelayMs?: number` | Delay before starting another native recognition instance, in milliseconds. Defaults to 250 milliseconds and must be at least 100 milliseconds. The delay contributes to the logical session's duration budget. |

### SpeechTermination

Immutable terminal snapshot of a completed, cancelled or failed recognition session.

The snapshot is retained until another session is accepted, the idle controller is cancelled or the controller is disposed.

Successful and failed sessions retain finalized recognition results. Explicit cancellation discards both finalized and provisional text.

| Property or method | Description |
| --- | --- |
| `readonly reason: SpeechTerminationReason` | Reason why the logical recognition session terminated. |
| `readonly result: SpeechResult` | Recognition result retained when the session terminated. |
| `readonly restarts: number` | Number of automatic restarts scheduled during the logical session. Includes scheduled restarts whose delay was interrupted before another native recognition instance could start. |
| `readonly error?: MediaError` | Normalized error associated with a failed or cancelled session. |

```typescript
type SpeechRecognitionDefaults = Partial<Omit<SpeechRecognitionOptions, "signal" | "allowRemote">> & {
  signal?: never;
  allowRemote?: never;
};

type SpeechRecognitionEvent =
  | MediaSessionEvent
  | { type: "result"; result: SpeechResult; finalizedSegments: readonly SpeechSegment[]; finalizedTranscript: string }
  | { type: SpeechActivityEventType }
  | { type: "restart"; attempt: number; delayMs: number }
  | { type: "end"; result: SpeechResult; reason: SpeechTerminationReason }
  | { type: "terminated"; termination: SpeechTermination };

type SpeechActivityEventType =
  | "audio-start"
  | "audio-end"
  | "sound-start"
  | "sound-end"
  | "speech-start"
  | "speech-end"
  | "no-match";

type SpeechTerminationReason =
  | "stopped"
  | "native-ended"
  | "duration-limit"
  | "restart-limit"
  | "cancelled"
  | "error";
```

## Choosing a recognition workflow

| Requirement | Approach |
| --- | --- |
| Live dictation preview | Interim results and complete snapshots |
| Insert text as it is finalized | `finalizedTranscript` or `finalizedSegments` |
| Commit only a successful transcript | Await `completion` or `stop()` |
| Long dictation with bounded continuation | Continuous recognition and `maxRestarts` |
| Brief utterance | Noncontinuous recognition with suitable quality |
| Audio recording rather than text | Audio recorder |

See [Local Speech Recognition](Local-Speech-Recognition) for language selection, privacy policy and explicit on-device language installation.
