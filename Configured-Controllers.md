Create a controller once for each independent media operation. Factories accept optional defaults, and every `start()` can override these defaults. Creating controllers is safe in server-side rendering environments: factories never request devices, permissions or language packs.

## Creating a controller

```typescript
createCameraController(defaults?: CameraDefaults): CameraController;

createAudioRecorder(defaults?: AudioRecorderDefaults): AudioRecorder;

createAudioLevelMonitor(defaults?: AudioLevelDefaults): AudioLevelMonitor;

createSpeechRecognizer(defaults?: SpeechRecognitionDefaults): SpeechRecognizer;
```

A configured controller is a reusable object that manages one session at a time. Unlike a stateless formatting helper, it owns lifecycle state, subscriptions and possibly native resources while a session is running.

### Standalone functions versus controllers

| Approach | Typical use cases |
| --- | --- |
| Standalone functions | Native file selection, device enumeration, frame capture and PCM measurements |
| Configured controllers | Repeated camera, recording, monitoring or recognition sessions with shared settings |

Use a controller when a media operation has startup, active operation and cleanup phases. A standalone mathematical function does not require a controller. Factories do not create a browser service immediately.

## Shared configuration

The controller defaults define reusable preferences, such as the camera orientation, encoder preferences or recognition language. Common session options control startup and, where applicable, finalization deadlines.

| Common option | Description |
| --- | --- |
| `startupTimeoutMs` | Bound asynchronous startup |
| `stopTimeoutMs` | Bound asynchronous result finalization (recorder and speech recognizer) |
| `signal` | Cancel a particular session; not a persistent default |

### Default configuration

Factories can be called without arguments:

```typescript
const camera = createCameraController();
const recorder = createAudioRecorder();
const monitor = createAudioLevelMonitor();
const recognizer = createSpeechRecognizer();
```

The speech recognizer still needs a language when started. Camera and audio controllers can use their ordinary native acquisition defaults. No permission prompts occur as a result of these factory calls.

## Defaults and overrides

```typescript
import { createAudioRecorder } from "@stuebersystems/graffiti-media-kit";

const recorder = createAudioRecorder({
  maxDurationMs: 60_000,
  maxBytes: 10 * 1024 * 1024,
  audioBitsPerSecond: 128_000,
  progressIntervalMs: 200
});

// From a Record button handler:
await recorder.start({ deviceId: selectedMicrophone, maxDurationMs: 120_000 });
const recording = await recorder.stop();

// Next session uses the original 60-second default.
await recorder.start();
recorder.cancel();
recorder.dispose();
```

Defined session options take precedence over factory defaults, which take precedence over built-in behavior. Omitted values (and `undefined` values from JavaScript) inherit defaults. Native constraint dictionaries and MIME preference arrays are replaced as whole values, not deep-merged. They are copied at factory creation and again at session startup, so later caller mutations do not alter an existing controller or an accepted session. Native resources are never cloned. Session options do not change factory defaults. To remove an inherited limit entirely, create another controller without that default.

| Controller | Factory defaults type | Session options type |
| --- | --- | --- |
| Camera | `CameraDefaults` | `CameraOptions` |
| Audio recorder | `AudioRecorderDefaults` | `AudioRecorderOptions` |
| Audio level monitor | `AudioLevelDefaults` | `AudioLevelOptions` |
| Speech recognizer | `SpeechRecognitionDefaults` | `SpeechRecognitionOptions` (partial at `start`) |

`MediaSessionOptions` defines shared startup and cancellation options. `MediaFinalizationOptions` adds `stopTimeoutMs` for result-producing sessions. `MediaCapabilities` is an explicit readonly snapshot of API availability, not permissions or device availability. Audio levels, recordings and speech results also expose readonly snapshot properties.

## Configuration precedence

Defined session options take precedence over the stored defaults. The underlying controller uses its built-in default when neither level supplies a value.

For example, a recorder configured with `progressIntervalMs: 200` can use `progressIntervalMs: 100` in one session and return to 200 milliseconds for the next.

### Replacing constraint dictionaries

```typescript
const defaults: CameraDefaults = {
  constraints: { width: { ideal: 1280 }, frameRate: { ideal: 30 } }
};
const camera = createCameraController(defaults);

await camera.start({ constraints: { height: { ideal: 720 } } });
```

The per-session constraint object replaces the original object. It does not retain the default width or frame rate. To combine both, construct the desired dictionary explicitly in the application.

### Undefined overrides

An undefined override preserves a stored default. It is not a mechanism for deleting a configured option.

```typescript
const recorder = createAudioRecorder({ maxBytes: 10_000_000 });
await recorder.start({ maxBytes: undefined });
```

The session retains the ten-million-byte limit. To start sessions with no such default, create an appropriately configured separate controller.

### Configuration snapshots

The library copies native constraint dictionaries deeply and copies MIME preference arrays into independent arrays. A mutation to the original defaults after factory construction cannot modify the stored configuration.

```typescript
const formats = ["audio/webm", "audio/mp4"];
const recorder = createAudioRecorder({ mimeTypes: formats });
formats.push("audio/wav");
```

The stored preferences remain the original two entries. There is no public controller method for editing its persistent defaults. Create a new controller when those defaults need to change, and dispose the old controller at an appropriate point in its lifecycle.

Native `MediaStream` and `AbortSignal` objects retain their identity rather than being cloned. They have session-specific lifetime and ownership implications.

## Session-only options

Pass `signal` to `start()`, not to a factory. Borrowed audio streams (`stream`) and speech fallback authorization (`allowRemote`) are likewise session-specific. Factories reject these values with `invalid-options`, including calls made from JavaScript. Reusing the same controller cannot accidentally reuse a previously authorized fallback or an obsolete signal or stream.

```typescript
const cancellation = new AbortController();
await recorder.start({ signal: cancellation.signal });
// Abort during startup, recording, or finalization to discard this session.
cancellation.abort();
```

A signal that is already aborted rejects `start()` without activating hardware. Aborting a live session cancels it rather than gracefully stopping it. For camera and level monitoring, owned resources are released. For recording and speech recognition, the session's completion promise rejects with `cancelled`; partial results are discarded. Borrowed streams remain application-owned. The listener is removed when the session ends. Aborting the old signal does not affect a subsequent session.

## Speech language and privacy

```typescript
import { createSpeechRecognizer } from "@stuebersystems/graffiti-media-kit";

const recognizer = createSpeechRecognizer({ language: "de-DE", policy: "local-preferred" });
// Local recognition only unless this session explicitly authorizes remote fallback.
await recognizer.start();
// In a separate session, once idle and after explicit user authorization:
// await recognizer.start({ allowRemote: true });
```

A valid BCP 47 language must be present in defaults or session options; otherwise startup rejects with `invalid-options` in a supported browser environment. The default processing policy is still `local-only`. Optional bounded restarts retain the selected processing mode for the entire logical session. Setting `browser-default` explicitly, including as a factory default, permits the browser to choose a remote service. `local-preferred` alone never permits fallback to remote processing; authorize fallback separately for each session.

## Awaiting automatic completion

Audio recorders and speech recognizers expose `completion`, a promise for the latest accepted session. Capture it before starting another session. Before the first accepted session, after disposal, or after clearing results by calling `cancel()` while idle, it is `undefined`.

```typescript
const recorder = createAudioRecorder({ maxDurationMs: 10_000 });
await recorder.start();
const completion = recorder.completion;
if (completion) {
  const recording = await completion;
  console.log(recording.reason, recording.file);
}
```

The promise resolves after successful finalization (including automatic native completion) or rejects with a typed error. `stop()` during a running or stopping session returns the same promise for that session. Each accepted start replaces the property with a new promise; previously captured promises remain valid. A validation failure before a session is accepted does not replace the previous promise. Handle both startup and completion failures. Completion promises do not require consumers to subscribe to events, and the library prevents unobserved internal rejections from becoming unhandled promise rejections.

## Shared operational health

Configured controllers retain their public `health` property and `subscribeHealth()` method across session starts. Health is not a factory default or a session option; it describes the controller's current operational observations. Use it separately from `state` and do not persist a health snapshot as a capability decision for future sessions. See [Session Lifecycle and Resource Ownership](Session-Lifecycle-and-Resource-Ownership).

## Timing options

Startup and stop deadlines are documented in the [lifecycle guide](Session-Lifecycle-and-Resource-Ownership). The recorder's `progressIntervalMs` defaults to 100 milliseconds; it controls progress notifications, not the recording's maximum duration. Duration limits are checked independently at least as frequently as the configured progress interval or the default duration check cadence, subject to browser scheduling. `timesliceMs` controls native data chunk requests (default 250 milliseconds, clamped to 1–1,000 milliseconds). Audio monitoring uses a 1,024-sample FFT size by default and emits samples at a default interval of 100 milliseconds, with a minimum interval of 50 milliseconds. Timer options must be positive finite values within the native timer range where used as timer delays. Speech recognition accepts `maxDurationMs`, `maxRestarts` (default 0, maximum 100) and `restartDelayMs` (default 250, minimum 100 ms). A duration budget starts when the first native session becomes active and includes restart delays and subsequent startup. See [speech recognition](Speech-Recognition) for termination semantics. All timing is best-effort, not a real-time guarantee.

## TypeScript integration

### Reusable configuration types

```typescript
type CameraDefaults = Omit<CameraOptions, "signal"> & { signal?: never };

type AudioRecorderDefaults = Omit<AudioRecorderOptions, "signal" | "stream"> & {
  signal?: never;
  stream?: never;
};

type AudioLevelDefaults = Omit<AudioLevelOptions, "signal" | "stream"> & {
  signal?: never;
  stream?: never;
};

type SpeechRecognitionDefaults = Partial<Omit<SpeechRecognitionOptions, "signal" | "allowRemote">> & {
  signal?: never;
  allowRemote?: never;
};
```

The defaults types deliberately exclude resources and authorization decisions that belong to a particular session. TypeScript rejects attempts to supply a signal, borrowed stream or remote-fallback authorization as a persistent default where those properties are forbidden. JavaScript callers receive runtime validation as well.

### Shared session options

### MediaSessionOptions

Common configuration options for individual media sessions.

These options control startup deadlines and cancellation independently of the specific media capability being used.

| Property or method | Description |
| --- | --- |
| `startupTimeoutMs?: number` | Maximum time allowed for session initialization, in milliseconds. Defaults to 60,000 milliseconds (60 seconds). Depending on the controller, initialization may include permission requests, hardware acquisition, native capability inspection and asynchronous browser API initialization. Exceeding the deadline terminates startup with a timeout error. Native operations that cannot be cancelled directly may continue internally, requiring the controller to ignore obsolete results or release resources acquired after termination. |
| `signal?: AbortSignal` | Optional cancellation signal associated with the entire media session. Cancellation remains effective throughout startup, active operation and asynchronous finalization. A signal that has already been aborted prevents the session from starting. Cancellation signals are session-specific and must not be retained as reusable controller defaults. Applications should supply a new signal for each independently cancellable session. |

### MediaFinalizationOptions

Extends common session options for media operations that produce results asynchronously.

Audio recording and speech recognition may require additional processing after a stop request. A finalization deadline prevents missing native completion events from leaving the session's completion promise pending indefinitely.

| Property or method | Description |
| --- | --- |
| `stopTimeoutMs?: number` | Maximum time allowed for asynchronous session finalization, in milliseconds. Defaults to 10,000 milliseconds (10 seconds). The deadline applies after normal termination has been requested, while waiting for remaining native data, recognition results or completion events. Exceeding the deadline terminates the session with a timeout error rather than reporting an incomplete result as a successful completion. |

## Using configured controllers in applications

### Controller per component

A camera preview, a voice-message recorder and a dictation editor have different ownership and lifetime requirements. Create one controller for each independent operation. Register listeners when the component is initialized and dispose the controller when the component is permanently removed.

A view that repeatedly opens and closes a recorder can reuse the same recorder after successful finalization or cancellation. Disposal is permanent. It is not the appropriate operation when the view expects to reuse the controller later.

### Sharing defaults across controllers

```typescript
const audioConstraints: MediaTrackConstraints = {
  echoCancellation: true,
  noiseSuppression: true
};

const recorder = createAudioRecorder({ constraints: audioConstraints });
const monitor = createAudioLevelMonitor({ constraints: audioConstraints });
```

These two controllers share equivalent initial preferences, not a native microphone stream. If both need to use the same acquired source, explicitly pass a compatible borrowed stream to the monitor or acquire a stream in an application-owned service. See [Media Devices](Media-Devices).

### Managing independent completion promises

Capture the result promise before permitting a new session. A previously captured promise remains associated with its accepted session even when the controller's current `completion` property changes.

```typescript
await recorder.start();
const first = recorder.completion!;
await recorder.stop();

await recorder.start();
const second = recorder.completion!;
await recorder.stop();

console.log((await first).file, (await second).file);
```

This example models two separate recordings with separate user-controlled durations. The second session does not overwrite the value resolved by the first promise.

## Recommended usage

Create controllers at the level where the application can guarantee teardown. Put stable preferences in factory defaults and pass temporary resources and user decisions to `start()`. Treat readonly result snapshots as observations, not as mutable application models. Handle both startup and completion failures. See [Session Lifecycle and Resource Ownership](Session-Lifecycle-and-Resource-Ownership) for the corresponding state transitions.
