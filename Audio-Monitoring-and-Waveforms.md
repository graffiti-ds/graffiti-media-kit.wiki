The library provides live microphone peak and RMS measurements, decibels relative to full scale (dBFS), and optional waveform envelopes. It does not render visualizations, play microphone audio or perform speech recognition.

## Measuring audio signals

### Peak amplitude

Peak amplitude is the largest absolute sample value in a measurement window, limited to full scale. It describes the highest observed signal amplitude, not the average level of the window.

### Root mean square amplitude

RMS is the square root of the mean of the squared sample values. Unlike peak amplitude, it takes all samples in the window into account. MediaKit limits the reported RMS to one. The input is expected to contain finite normalized time-domain samples.

### Decibels relative to full scale

The decibel value is derived from RMS using `20 × log10(RMS)`. A full-scale RMS value of one corresponds to 0 dBFS. An RMS of 0.5 corresponds to approximately -6.02 dBFS. Silence produces negative infinity. This is not a calibrated sound pressure level (dB SPL).

```typescript
import { measureAudioLevel } from "@stuebersystems/graffiti-media-kit";

const level = measureAudioLevel(new Float32Array([0.5, -0.5]));

console.log(level.peak);
// 0.5

console.log(level.rms);
// 0.5

console.log(level.decibels);
// approximately -6.0206
```

The pure measurement helper does not require a microphone or Web Audio context. It expects valid PCM data and does not sanitize non-finite samples. Applications handling arbitrary numeric input should validate it first.

### Waveform envelopes

A waveform envelope is a sequence of peak amplitudes across successive buckets. It preserves prominent peaks while reducing the number of displayed values. It is not a frequency spectrum and cannot reconstruct the original audio signal.

```typescript
import { measureAudioWaveform } from "@stuebersystems/graffiti-media-kit";

const waveform = measureAudioWaveform(
  new Float32Array([0.2, -0.5, 1, -0.25]),
  2
);

console.log(waveform);
// [0.5, 1]
```

The waveform helper ignores non-finite values and clamps valid absolute amplitudes to one. Unlike the scalar measurement function, it explicitly skips non-finite samples. Buckets are ordered in time, not by amplitude.

### Function signatures

```typescript
createAudioLevelMonitor(defaults?: AudioLevelDefaults): AudioLevelMonitor;

measureAudioLevel(samples: Float32Array): AudioLevel;

measureAudioWaveform(samples: Float32Array, sampleCount?: number): AudioWaveform;

createAudioWaveform(blob: Blob, options?: AudioWaveformOptions): Promise<AudioWaveform>;
```

## Creating a level monitor

### Standalone monitoring

```typescript
const monitor = createAudioLevelMonitor({ intervalMs: 100 });
await monitor.start({ deviceId: selectedMicrophone });

// When the user stops monitoring:
await monitor.stop();
```

Without a supplied stream, the monitor acquires and owns its microphone. It also creates its own audio context and analysis nodes. Audio is not connected to the speakers.

### Analysis window and sampling interval

`fftSize` determines the number of time-domain samples retrieved from the analyser. The value must be a power of two between 32 and 32768, and defaults to 1024. The duration represented by that window depends on the native audio context's sample rate.

The measurement interval defaults to 100 milliseconds and is clamped to at least 50 milliseconds. The interval controls how frequently measurements are published, not the sampling rate of the microphone. Browser scheduling can delay notifications.

Setting `waveformSampleCount` adds a compact amplitude envelope to each measurement. Omit it when the application only needs a meter, avoiding unnecessary waveform allocations.

## Live waveform

```typescript
import { createAudioLevelMonitor } from "@stuebersystems/graffiti-media-kit";

const monitor = createAudioLevelMonitor({
  fftSize: 1024,
  intervalMs: 100,
  waveformSampleCount: 64
});

const unsubscribe = monitor.subscribe(event => {
  if (event.type === "level") {
    console.log(event.level.rms, event.level.waveform);
  }
});

// Borrow the recorder's microphone if one is already active:
await monitor.start({ stream: recorder.stream! });
// During component teardown:
unsubscribe();
await monitor.dispose();
```

The waveform is a readonly, frozen array of peak amplitudes between 0 and 1, aggregated over equal time buckets from the same buffer used for level measurements. Values are an unsigned envelope, not signed PCM samples or a frequency spectrum. No waveform arrays are allocated by the monitor unless `waveformSampleCount` is configured. Each measurement is independent; the library does not retain historical samples. The count must be between 1 and 4096, and the result can be shorter when there are fewer input samples. Empty PCM input returns an empty array. `measureAudioWaveform(samples, sampleCount)` also works independently of browser APIs for existing PCM buffers.

The monitor does not take ownership of borrowed streams. Suspended or interrupted contexts emit no new measurements; automatic recovery is attempted on eligible trusted interactions; call `resume()` from a user gesture for an explicit retry.

## Processing availability and automatic recovery

MediaKit prefers a silent Web Audio context without an output device when the browser supports it, falling back to a conventional context if that constructor option is rejected. The monitoring graph remains muted in either case. A functioning operating system audio backend may still be necessary.

Startup requires both a running context and evidence that `AudioContext.currentTime` advances. The `stallTimeoutMs` option defaults to 3000 milliseconds; runtime sampling allows at least three measurement intervals before declaring a stall. A silent microphone is a valid measurement, not a processing failure.

When processing cannot be confirmed, the monitor clears `level` and stops publishing stale measurements. Its health can become `degraded` (`processing-waiting`) or `interrupted` (for example `context-suspended` or `track-muted`). A confirmed foreground processing stall terminates the session with `MediaError.code === "processing-stalled"`. Hidden documents and long scheduling gaps reset the runtime stall observation baseline rather than implying failure.

The monitor automatically attempts activation on subsequent eligible trusted interactions while suspended or interrupted. Applications can also expose an explicit Resume action. Neither approach guarantees repair of a missing or defective native audio backend. Use `probeAudioRuntime()` to verify Web Audio processing independently of microphone acquisition. See [Runtime Compatibility](Runtime-Compatibility) and [Session Lifecycle and Resource Ownership](Session-Lifecycle-and-Resource-Ownership).

## Displaying live levels

### Linear meters and decibel meters

For a linear meter, the peak or RMS value can be used directly as a normalized proportion. A decibel meter usually selects a finite display range, for example -60 to 0 dBFS. Silence must be handled explicitly because negative infinity is a valid measurement.

```typescript
function meterPosition(decibels: number): number {
  if (!Number.isFinite(decibels)) return 0;
  return Math.max(0, Math.min(1, (decibels + 60) / 60));
}
```

This is an application-selected display mapping, not a MediaKit normalization rule. Visual smoothing, peak hold, clipping indicators and accessibility announcements also belong to the user interface.

### Live windows versus recording history

Each published waveform describes the current sample window. The monitor does not collect a growing recording timeline. To show a scrolling history, retain a bounded set of recent measurements in the application. To show a complete voice message after recording, use offline waveform generation from the encoded file.

### Context state and interruption

A level monitor may be active while its native audio context is suspended or interrupted. During that period the controller clears the current level and does not publish new samples. Display an appropriate inactive meter state rather than leaving the previous reading visible. Allow automatic recovery or resume explicitly from a user action when required.

```typescript
monitor.subscribe(event => {
  if (event.type === "context-state") {
    console.log(event.state);
  }
});

// Resume action
await monitor.resume();
```

Resuming does not acquire a new microphone stream. An unexpectedly closed audio context terminates the current session. See [Session Lifecycle and Resource Ownership](Session-Lifecycle-and-Resource-Ownership) for startup and cleanup behavior.

## Recorded waveform

```typescript
import { createAudioWaveform } from "@stuebersystems/graffiti-media-kit";

const controller = new AbortController();
const waveform = await createAudioWaveform(recording.blob, {
  sampleCount: 128,
  maxBytes: 16 * 1024 * 1024,
  maxDurationMs: 300_000,
  signal: controller.signal
});
```

`createAudioWaveform()` decodes a complete file locally using `OfflineAudioContext` at 16 kHz, then aggregates peaks across all decoded channels. The result is intended for compact voice-message previews, not sample-accurate audio editing. It does not open a microphone or require audio playback. Format decoding support is independent of MediaRecorder support. `getMediaCapabilities().audioWaveform` indicates the API is exposed, not that any specific recording can be decoded.

By default, the input is limited to 16 MiB, decoded duration to five minutes, and decoding to 60 seconds. Files containing more than eight decoded channels are rejected. The input byte limit is checked before decoding; duration and channel limits are checked **after** native decoding. A highly compressed file can expand substantially in memory. Do not treat these safeguards as a hard memory cap for untrusted media. Native decoding cannot be forcibly cancelled; cancellation or timeout discards late results and prevents further waveform processing. The offline context is not connected to output, does not render audio and has no `close()` API. The browser reclaims it when decoding and references are finished.

See [decodeAudioData](https://developer.mozilla.org/en-US/docs/Web/API/BaseAudioContext/decodeAudioData) and [OfflineAudioContext](https://developer.mozilla.org/en-US/docs/Web/API/OfflineAudioContext).

## Offline waveform generation

### Choosing a resolution

`sampleCount` is the maximum number of buckets, not the desired audio sample rate. A 100-bucket waveform can represent a ten-second recording or a five-minute recording. The same number of buckets describes different time intervals in each case.

```typescript
const waveform = await createAudioWaveform(recording.blob, {
  sampleCount: 80
});
```

For a complete recording, the application may place the buckets along a timeline using the known recording duration. The waveform itself contains no timing metadata.

### Input and decoder limits

| Limit | Default |
| --- | --- |
| Maximum encoded bytes | 16 MiB |
| Maximum decoded duration | 300,000 ms |
| Maximum decoded channels | 8 |
| Maximum waveform buckets | 4096 |
| Default waveform buckets | 100 |
| Offline decode sample rate | 16,000 Hz |
| Timeout | 60,000 ms |

The decoded audio duration and channel count cannot be verified until the browser has allocated the decoded data. These constraints are therefore acceptance limits, not strict resource-isolation limits.

### Cancellation

```typescript
const cancellation = new AbortController();
const pending = createAudioWaveform(recording.blob, {
  signal: cancellation.signal,
  timeoutMs: 20_000
});

// Component teardown or a superseding recording:
cancellation.abort();
try {
  await pending;
} catch (error) {
  console.log(error);
}
```

The operation rejects on cancellation. A native decoder that is already running may finish internally, but its result will not be processed into a waveform. Do not start an unbounded number of overlapping decode operations.

## Controller and option reference

### AudioLevelMonitor

Reusable, framework-independent controller for microphone level monitoring.

The controller exposes the current session state, the latest available measurement and the native audio context state. Consumers can subscribe to events to update their own visualizations or application state.

Monitoring does not play or record audio. A zero-gain connection keeps the processing graph active without audible microphone output.

| Property or method | Description |
| --- | --- |
| `readonly state: MediaSessionState` | Current lifecycle state of the monitoring session. |
| `readonly health: MediaHealthSnapshot` | Latest immutable operational health observation. |
| `subscribeHealth(listener: (health: MediaHealthSnapshot) => void): () => void` | Subscribes to subsequent health changes; returns an unsubscribe function. |
| `readonly level: AudioLevel \| undefined` | Latest measurement; undefined before sampling, while processing is unconfirmed or the context is not running, or when no session is active. |
| `readonly contextState: AudioContextState \| "interrupted" \| undefined` | Current native AudioContext state. Undefined when no audio context is associated with the controller. Measurements are produced only while the context is running. |
| `subscribe: MediaSubscription<AudioLevelEvent>` | Subscribes to lifecycle, measurement and audio context events. |
| `start(options?: AudioLevelOptions): Promise<void>` | Starts monitoring with session overrides and resolves after initialization and confirmed audio clock progress. |
| `resume(): Promise<void>` | Explicitly retries activation and verifies processing clock progress. Automatic recovery also occurs on eligible trusted interactions. Does not acquire a new stream. |
| `stop(): Promise<void>` | Stops the current monitoring session and releases its owned resources. The controller returns to the idle state and can be started again. Borrowed media tracks remain available to their owner. Rejects if native resource release cannot be confirmed. |
| `dispose(): Promise<void>` | Permanently disposes of the controller, releases owned resources and removes event subscriptions. A disposed controller cannot start another monitoring session. Rejects if native resource release cannot be confirmed. |

### AudioLevelOptions

Configures an individual microphone monitoring session.

The monitor can acquire a microphone using device preferences and media constraints, or analyze an existing stream without taking ownership of its tracks.

| Property or method | Description |
| --- | --- |
| `stream?: MediaStream` | Existing media stream supplied by the caller. The stream must contain exactly one live audio track. Video tracks are ignored. The monitor does not stop borrowed tracks when the session ends. |
| `deviceId?: string` | Preferred microphone device identifier when acquiring a new media stream. |
| `constraints?: MediaTrackConstraints` | Additional audio track constraints applied during microphone acquisition. |
| `intervalMs?: number` | Interval between consecutive measurements, in milliseconds. Defaults to 100 milliseconds. Values below 50 milliseconds are clamped to the minimum supported interval. |
| `stallTimeoutMs?: number` | Maximum foreground processing-clock stall in milliseconds. Defaults to 3000; runtime sampling allows at least three measurement intervals. |
| `fftSize?: number` | Number of time-domain samples collected for each measurement. Must be a power of two between 32 and 32768. Defaults to 1024 samples. Larger values provide a longer observation window at the same sample rate. |
| `waveformSampleCount?: number` | Number of peak buckets included in each waveform measurement. Waveform generation is disabled when this option is omitted, avoiding additional processing and allocations when only numerical audio levels are required. |

### AudioLevel

Immutable snapshot of the measured audio signal.

Peak and RMS amplitudes use a normalized linear scale from zero to one. Decibels express the RMS amplitude relative to digital full scale rather than physical sound pressure.

| Property or method | Description |
| --- | --- |
| `readonly peak: number` | Largest absolute sample amplitude within the measurement window. |
| `readonly rms: number` | Root mean square amplitude, representing the effective signal level. |
| `readonly decibels: number` | RMS amplitude expressed in decibels relative to full scale (dBFS). Zero represents full scale. Negative values represent quieter signals, and negative infinity represents complete silence. |
| `readonly waveform?: AudioWaveform` | Optional waveform representation of the measured sample window. |

### AudioWaveformOptions

Configures offline waveform generation from a complete encoded audio file.

Encoded file size is checked before decoding. Duration and channel limits are checked after native decoding because the decoded audio metadata is not available beforehand.

These limits restrict accepted input and output but do not guarantee an upper bound on memory allocated internally by the browser's audio decoder.

| Property or method | Description |
| --- | --- |
| `sampleCount?: number` | Maximum number of amplitude buckets in the generated waveform. Must be an integer between 1 and 4096. Defaults to 100. |
| `maxBytes?: number` | Maximum accepted size of the encoded audio file, in bytes. Defaults to 16 MiB. Files exceeding this limit are rejected before their contents are read into memory. |
| `maxDurationMs?: number` | Maximum accepted duration of the decoded audio, in milliseconds. Defaults to five minutes. The limit is evaluated after native audio decoding. |
| `timeoutMs?: number` | Timeout for reading, decoding and processing the audio file, in milliseconds. Defaults to the library's standard startup timeout. A timeout rejects the operation but cannot forcibly interrupt native audio decoding. |
| `signal?: AbortSignal` | Optional cancellation signal for the waveform generation operation. Cancellation rejects the returned promise and prevents further processing of late decoding results. Native decoding may continue internally. |

```typescript
type AudioLevelDefaults = Omit<AudioLevelOptions, "signal" | "stream"> & {
  signal?: never;
  stream?: never;
};

type AudioLevelEvent =
  | MediaSessionEvent
  | { type: "level"; level: AudioLevel }
  | { type: "context-state"; state: AudioContextState | "interrupted" };

type AudioWaveform = readonly number[];
```

## Choosing the right measurement function

| Requirement | API |
| --- | --- |
| Continuous microphone peak and RMS values | `createAudioLevelMonitor()` |
| Live amplitude envelope | Monitor with `waveformSampleCount` |
| Measure an existing PCM buffer | `measureAudioLevel()` |
| Reduce existing PCM samples to peaks | `measureAudioWaveform()` |
| Create a timeline preview from a complete encoded file | `createAudioWaveform()` |

These operations are independent of speech recognition. A high RMS value does not establish that the user is speaking, and a quiet recording does not necessarily mean that the speech recognition service is inactive.
