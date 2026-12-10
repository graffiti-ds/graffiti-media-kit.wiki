Use `createAudioRecorder()` for native audio-only sessions. The recorder can acquire its own microphone or borrow a caller-owned audio-only stream containing exactly one live audio track. It never transcodes recorded audio. See [configuration](Configured-Controllers) and [lifecycle](Session-Lifecycle-and-Resource-Ownership) for session settings and ownership.

## Creating an audio recorder

```typescript
createAudioRecorder(defaults?: AudioRecorderDefaults): AudioRecorder;

selectAudioMimeType(candidates?: readonly string[]): string | undefined;

audioFileExtension(mimeType: string): string;
```

The factory creates an inactive controller. It does not request microphone access or construct a native recorder until a session is started.

### Acquiring a microphone

```typescript
import { createAudioRecorder } from "@stuebersystems/graffiti-media-kit";

const recorder = createAudioRecorder({
  constraints: {
    echoCancellation: true,
    noiseSuppression: true
  }
});

// Record action
await recorder.start();
```

The controller acquires an audio-only stream and owns its original tracks. An explicit device ID takes precedence over a device identifier in the constraint dictionary. The native browser selects the actual microphone settings.

### Borrowing an existing stream

```typescript
await recorder.start({ stream: applicationStream });
```

The stream must contain exactly one live audio track and no video tracks. The recorder does not stop a borrowed track when recording ends. A supplied stream takes the place of microphone acquisition; acquisition preferences do not reconfigure that stream.

See [Media Devices](Media-Devices) for acquiring and sharing streams, and [Session Lifecycle and Resource Ownership](Session-Lifecycle-and-Resource-Ownership) for cleanup rules.

## Selecting recording formats

```typescript
import { createAudioRecorder } from "@stuebersystems/graffiti-media-kit";

const recorder = createAudioRecorder({
  mimeTypes: ["audio/webm;codecs=opus", "audio/mp4"],
  formatPolicy: "preferred",
  audioBitsPerSecond: 128_000,
  maxDurationMs: 60_000,
  maxBytes: 10 * 1024 * 1024
});

// Record action
await recorder.start();

// Stop action (later)
const recording = await recorder.stop();
console.log(recording.mimeType, recording.size, recording.audioBitsPerSecond);
recorder.dispose();
```

Without an explicit MIME list, the library tries its built-in ordered candidates and then the browser default. A nonempty explicit list is required by default (the browser must accept one of those candidates). Set `formatPolicy: 'preferred'` to permit an additional attempt using the browser default. An empty list explicitly requests the browser default. `formatPolicy: 'required'` must be accompanied by a nonempty list.

`MediaRecorder.isTypeSupported()` is a preliminary hint, not a guarantee of successful encoding. The recorder filters unsupported candidates when the probe is available, then retries synchronous `NotSupportedError` failures in construction or `start()`, before recording begins. It reuses the same stream and does not retry permission, device or asynchronous runtime errors. Once recording begins it does not switch formats or combine recordings. A successful native start is not a guarantee that later recording will succeed.

`selectAudioMimeType()` remains available for passive format selection; it does not start recording or negotiate actual encoder availability.

### Default format preferences

The exported `AUDIO_MIME_TYPES` array contains the following candidates, in preference order:

```typescript
[
  "audio/webm;codecs=opus",
  "audio/ogg;codecs=opus",
  "audio/mp4;codecs=mp4a.40.2",
  "audio/mp4",
  "audio/webm",
  "audio/ogg",
  "audio/wav"
]
```

The array is readonly and frozen. These are preferences, not a list of formats guaranteed to be supported on every browser.

### Required versus preferred formats

| Configuration | Effective policy |
| --- | --- |
| Omit `mimeTypes` and `formatPolicy` | Try built-in candidates, then the native default |
| Supply a nonempty `mimeTypes` list | Require one of the listed formats unless policy is `preferred` |
| Supply `formatPolicy: "preferred"` | Allow the native default after the supplied or built-in candidates |
| Supply an empty `mimeTypes` list | Request the native default |
| Supply `formatPolicy: "required"` without a nonempty list | Invalid configuration |

```typescript
const mp4Recorder = createAudioRecorder({
  mimeTypes: ["audio/mp4"],
  formatPolicy: "required"
});
```

A required format policy prevents an unrequested fallback. It does not perform conversion and does not guarantee that the reported type string will be byte-for-byte identical to the preference. The browser can report codec details differently. Applications requiring a specific container or codec should verify the actual emitted data.

### Passive probing

```typescript
import { selectAudioMimeType } from "@stuebersystems/graffiti-media-kit";

const mimeType = selectAudioMimeType([
  "audio/webm;codecs=opus",
  "audio/mp4"
]);
```

An undefined result means no candidate was selected by the probe. It does not mean all recording is impossible. The probe may be unavailable, no candidate may be reported as supported or the input list may be empty. It is not a hardware test. Actual negotiation during recording startup can still attempt native construction when probing is inconclusive.

### Filename extensions

```typescript
import { audioFileExtension } from "@stuebersystems/graffiti-media-kit";

console.log(audioFileExtension("audio/webm;codecs=opus"));
// webm

console.log(audioFileExtension("audio/mp4"));
// m4a

console.log(audioFileExtension("application/octet-stream"));
// bin
```

The helper strips MIME parameters, ignores letter case and returns an extension without a leading dot. Common aliases are supported. It does not inspect a file or identify its encoded contents.

## Recording options and controls

| Option | Description |
| --- | --- |
| `deviceId`, `constraints` | Microphone selection and native audio constraints. |
| `stream` | Borrow an audio-only stream containing exactly one live audio track. Session-only. |
| `mimeTypes`, `formatPolicy` | Ordered format candidates and required/preferred policy. |
| `audioBitsPerSecond` | Requested encoder bitrate. |
| `maxDurationMs`, `maxBytes` | Optional active recording duration and byte limits. |
| `timesliceMs` | Native chunk request interval, default 250 ms, clamped to 1–1,000 ms. |
| `progressIntervalMs` | Progress notification interval, default 100 ms. |
| `fileName` | Optional output filename. |
| `startupTimeoutMs`, `stopTimeoutMs`, `signal` | Shared deadlines and session cancellation. |

```typescript
recorder.subscribe(event => {
  if (event.type === "progress") {
    console.log(event.elapsedMs, event.bytes);
  }
  if (event.type === "recording") {
    console.log(event.recording.file);
  }
});

// From separate UI actions during an active recording:
recorder.pause();
recorder.resume();
```

`elapsedMs` measures active recording time and excludes pauses. `stop()` waits for the final native data and stop events; `cancel()` discards the recording. Capture the `completion` promise to handle automatic completion independently of UI actions. See [Session Lifecycle and Resource Ownership](Session-Lifecycle-and-Resource-Ownership).

## Recording results

The frozen `AudioRecording` result contains `blob`, `file`, `durationMs` (active recording time excluding pauses), `mimeType`, `size` (bytes), `reason` and optional `audioBitsPerSecond` (the bitrate reported by the native recorder, not a measured average). The MIME type reflects the browser's emitted data, with recorder metadata as a fallback. Automatically generated extensions follow the actual MIME type. An application-supplied filename is preserved. The browser may report codec details differently from the requested preference; validate output metadata if exact formats are required by a backend.

Duration and size limits are not precise hardware or memory guarantees. Native data chunks can arrive late, especially when the browser is suspended; the library rejects oversized final recordings rather than truncating them. Empty recordings reject with `empty-recording`. For automatic completion, await the session's `completion` promise.

Further reading: [MediaRecorder constructor](https://developer.mozilla.org/en-US/docs/Web/API/MediaRecorder/MediaRecorder), [format support](https://developer.mozilla.org/en-US/docs/Web/API/MediaRecorder/isTypeSupported_static), [start and error behavior](https://developer.mozilla.org/en-US/docs/Web/API/MediaRecorder/start).

## Recording time and progress

### Active recording time

The recorder reports elapsed active time, not the age of the controller or the total wall-clock time since the recording was requested. Startup and paused intervals do not count toward the active recording duration.

For example, consider a session that records for five seconds, is paused for ten seconds and then records for another three seconds. Its active recording time is approximately eight seconds. Native scheduling and clock precision can affect exact measured values.

### Progress and native data chunks

The `progress` event provides the elapsed active milliseconds and the number of bytes collected so far. The browser emits encoded data in chunks. `timesliceMs` requests the native data interval; `progressIntervalMs` controls notification frequency. Neither is a precise real-time scheduling guarantee.

```typescript
const unsubscribe = recorder.subscribe(event => {
  if (event.type === "progress") {
    console.log(event.elapsedMs / 1000, event.bytes);
  }
});
```

Do not treat an unchanged byte count as proof of a stalled microphone. A native recorder can buffer data until a later chunk or finalization.

### Recording health

Read `recorder.health` and subscribe with `recorder.subscribeHealth()` to observe recording operation independently of the session state. An active session with a muted track reports `interrupted`. A foreground recording without encoded data for approximately five seconds can report `degraded` with reason `processing-waiting`; the recorder does not stop or discard the recording solely because chunks are delayed. Background scheduling, pause and track muting reset the data observation baseline. New data can restore healthy status.

Recording and live monitoring use different native subsystems. A failure of Web Audio processing does not by itself establish failure of `MediaRecorder`. If a recorder and monitor share a stream, an application can continue recording while reporting that its level meter is unavailable. Successful recording still requires nonempty encoded data on finalization. See [Session Lifecycle and Resource Ownership](Session-Lifecycle-and-Resource-Ownership).

## Recording limits

### Duration limit

A duration limit requests graceful finalization once the allowed active time has been reached. The successful result reports `reason: "duration-limit"`. Pausing does not consume that duration budget. An application can display the same completion result whether recording ended automatically or by a Stop action.

### Byte limit

A maximum byte limit protects against accepting recordings that exceed an application-defined size. The library rejects oversized data instead of silently truncating the container. Native encoders can allocate and emit chunks before the limit is observed, so this is not a hard memory cap.

### Empty recordings

A native session can end without producing nonempty chunks. In that case finalization rejects with `empty-recording`. A nonempty recording does not guarantee that it contains intelligible speech, audible sound or decodable data.

## Recording completion

### Observing automatic completion

```typescript
const recorder = createAudioRecorder({ maxDurationMs: 15_000 });
await recorder.start();
const result = await recorder.completion!;
console.log(result.reason, result.file.name);
```

This example waits for completion independently of the Stop button. If the user stops the session first, the same promise resolves to that completed recording. Capture the promise for the particular session rather than looking up the current controller property after another start.

### Graceful stop versus cancellation

`stop()` requests remaining native recording data and waits for successful finalization. `cancel()` discards data and rejects the accepted session's completion promise. A native stream ending can also initiate finalization; if successful, its result reports `stream-ended`.

| Completion reason | Meaning |
| --- | --- |
| `stopped` | Application requested normal stop |
| `duration-limit` | Configured active duration was reached |
| `stream-ended` | The required audio stream ended or became invalid |

A failed finalization does not produce a successful `AudioRecording`. Subscribe to error events for application feedback, and handle both the start and completion promises.

## Controller and option reference

### AudioRecorder

Reusable, framework-independent audio recording controller.

The controller manages one recording session at a time and exposes its lifecycle, media stream, elapsed recording duration and completed result.

Recording finalization is asynchronous because MediaRecorder delivers its final audio data before emitting the native stop event. Consumers should await stop() or the session's completion promise before accessing the completed recording.

| Property or method | Description |
| --- | --- |
| `readonly state: MediaSessionState` | Current lifecycle state of the recording controller. |
| `readonly health: MediaHealthSnapshot` | Latest immutable operational health observation. |
| `subscribeHealth(listener: (health: MediaHealthSnapshot) => void): () => void` | Subscribes to subsequent health changes; returns an unsubscribe function. |
| `readonly stream: MediaStream \| undefined` | Media stream associated with the current recording session. Undefined before stream acquisition or after the session has ended. The exposed stream can be used for additional processing, such as level monitoring. |
| `readonly elapsedMs: number` | Active recording duration in milliseconds, excluding paused time. After successful completion, the duration of the retained recording is returned. Returns zero when neither a session nor a completed recording exists. |
| `readonly result: AudioRecording \| undefined` | Most recently completed recording. Cleared when a new session is accepted, when the retained recording is cancelled or when the controller is disposed. |
| `readonly completion: Promise<AudioRecording> \| undefined` | Completion promise associated with the latest accepted recording session. Resolves with the finalized recording or rejects if the session fails or is cancelled. Previously captured promises remain valid across subsequent sessions. |
| `subscribe: MediaSubscription<AudioRecorderEvent>` | Subscribes to lifecycle, progress, error and recording completion events. |
| `start(options?: AudioRecorderOptions): Promise<void>` | Starts a new recording session using the controller defaults and optional overrides. Microphone permission may be requested during initialization. The returned promise resolves when the native recorder has been started successfully. |
| `pause(): void` | Pauses an active recording without releasing the media stream. Time spent in the paused state does not contribute to the active recording duration. |
| `resume(): void` | Resumes a paused recording using the existing native recorder and media stream. |
| `stop(): Promise<AudioRecording>` | Stops the current recording and waits for native finalization. Repeated calls during finalization return the same completion promise. If a completed recording is retained in the idle state, that recording is returned. Stopping a session that is still starting cancels its initialization. |
| `cancel(): void` | Cancels the current session without producing a recording. Owned media resources are released and the session's completion promise is rejected. Calling this method while idle also clears any retained recording and completion promise. |
| `dispose(): void` | Permanently disposes of the recording controller. Cancels any current session, releases owned resources, clears retained results and removes event subscriptions. A disposed controller cannot start another session. |

### AudioRecorderOptions

Configures an individual audio recording session.

The recorder can acquire a microphone using device preferences and media constraints, or record an existing audio-only stream without taking ownership of its tracks.

| Property or method | Description |
| --- | --- |
| `stream?: MediaStream` | Existing media stream supplied by the caller. The stream must contain exactly one live audio track and no video tracks. The recorder never stops borrowed media tracks. |
| `deviceId?: string` | Preferred microphone device identifier when acquiring a new media stream. |
| `constraints?: MediaTrackConstraints` | Additional audio track constraints applied during microphone acquisition. |
| `mimeTypes?: readonly string[]` | Ordered recording MIME type preferences. If omitted, the library's default audio format preferences are used. An empty array explicitly requests the browser's default recording format, provided the format policy does not require an explicit MIME type. |
| `formatPolicy?: AudioFormatPolicy` | Determines whether the requested recording formats are mandatory. Explicit, nonempty MIME type lists are required by default. The preferred policy allows the browser's default recording format as a final fallback. |
| `audioBitsPerSecond?: number` | Requested audio encoding bitrate, in bits per second. The browser may select a different bitrate depending on the recording format and available encoder capabilities. |
| `maxDurationMs?: number` | Maximum active recording duration, in milliseconds. Paused time is excluded. Reaching the limit initiates normal recording finalization. The actual recorded duration may slightly exceed the limit due to timer scheduling and native recorder behavior. |
| `maxBytes?: number` | Maximum accepted recording size, in bytes. Exceeding this limit fails the session and discards the accumulated recording. The limit is checked whenever audio chunks arrive and again during finalization. |
| `timesliceMs?: number` | Requested interval between native audio data chunks, in milliseconds. Defaults to 250 milliseconds and is clamped to the range from 1 to 1000 milliseconds. The actual delivery interval is controlled by the browser and is not guaranteed. |
| `progressIntervalMs?: number` | Interval between progress notifications, in milliseconds. Defaults to 100 milliseconds. Duration-limit checks may run more frequently than progress notifications. |
| `fileName?: string` | Filename assigned to the completed recording. If omitted, a filename is generated from the actual recording MIME type, for example "recording.webm". |

### AudioRecording

Immutable result of a successfully completed audio recording.

The result contains the recorded data, a downloadable file and metadata describing the actual recording format, active duration, size and completion reason.

| Property or method | Description |
| --- | --- |
| `readonly blob: Blob` | Complete encoded recording data. |
| `readonly file: File` | Recorded audio represented as a named File suitable for upload or download. |
| `readonly durationMs: number` | Active recording duration in milliseconds, excluding paused time. |
| `readonly mimeType: string` | Actual MIME type reported by the recorded data or native recorder. |
| `readonly size: number` | Total size of the completed recording, in bytes. |
| `readonly audioBitsPerSecond?: number` | Actual audio encoder bitrate, in bits per second, when reported by the browser. |
| `readonly reason: "stopped" \| "duration-limit" \| "stream-ended"` | Reason why the recording completed successfully. - `stopped`: The caller explicitly stopped the recording. - `duration-limit`: The configured maximum duration was reached. - `stream-ended`: The media stream or native recording ended. |

```typescript
type AudioRecorderEvent =
  | MediaSessionEvent
  | { type: "progress"; elapsedMs: number; bytes: number }
  | { type: "recording"; recording: AudioRecording };

type AudioRecorderDefaults = Omit<AudioRecorderOptions, "signal" | "stream"> & {
  signal?: never;
  stream?: never;
};

type AudioFormatPolicy = "required" | "preferred";
```

## Using recorded audio in applications

A recording's `file` can be added to the same attachment collection as a file selected through a picker. The `blob` can be used to create an application-owned playback URL or passed to waveform generation. No upload or persistent storage is performed by the recorder.

```typescript
const recording = await recorder.stop();
const audio = document.createElement("audio");
const url = URL.createObjectURL(recording.blob);
audio.controls = true;
audio.src = url;

// When the playback element is no longer used:
audio.removeAttribute("src");
audio.load();
URL.revokeObjectURL(url);
```

Use the actual recording metadata to choose how to store or upload the data. A file extension is not a substitute for format verification.

See [Audio Monitoring and Waveforms](Audio-Monitoring-and-Waveforms) for live level visualization and recorded audio previews.
