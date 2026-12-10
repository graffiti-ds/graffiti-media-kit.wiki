The media device APIs expose the browser's native camera, microphone and audio-output information. Enumeration and inspection do not request new device permission. Applications can use the returned information to populate device selectors without taking ownership of hardware.

## Media streams and tracks

A `MediaStream` is a collection of native media tracks. Each `MediaStreamTrack` represents an audio or video source. A track can be live or ended, and its settings describe the configuration selected by the browser.

### Device information versus an active track

| Object | Purpose |
| --- | --- |
| `MediaDeviceInfo` | Describes an enumerated input or output device |
| `MediaStream` | Groups acquired audio or video tracks |
| `MediaStreamTrack` | Represents an individual source with its own lifetime |
| `MediaTrackConstraints` | Describes requested track properties |
| `MediaTrackSettings` | Describes the actual selected properties |
| `MediaTrackCapabilities` | Describes the supported ranges and choices for a track |

Device enumeration does not create a track. A track obtained by acquisition is not interchangeable with its device identifier. Stopping a track releases that track's use of the source; another track can continue using the same physical device.

### Function signatures

```typescript
enumerateMediaDevices(kind?: MediaDeviceKind): Promise<MediaDeviceInfo[]>;

observeMediaDevices(listener: () => void): () => void;

deviceConstraints(deviceId?: string, constraints?: MediaTrackConstraints): MediaTrackConstraints;

requestMediaStream(
  constraints: MediaStreamConstraints,
  signal?: AbortSignal
): Promise<MediaStream>;

releaseMediaStream(stream: MediaStream): void;

getSupportedMediaConstraints(): MediaTrackSupportedConstraints;

getMediaTrackInfo(track: MediaStreamTrack): MediaTrackInfo;
```

## Enumerating devices

```typescript
import { enumerateMediaDevices } from "@stuebersystems/graffiti-media-kit";

const devices = await enumerateMediaDevices();
const microphones = await enumerateMediaDevices("audioinput");
const cameras = await enumerateMediaDevices("videoinput");
```

The optional kind is a native `MediaDeviceKind`: `audioinput`, `videoinput` or `audiooutput`. Results are native `MediaDeviceInfo` objects. The browser may hide labels or omit devices before permission has been granted. IDs can change and should not be treated as permanent identifiers.

## Selecting a device and observing changes

```typescript
import { deviceConstraints, observeMediaDevices } from "@stuebersystems/graffiti-media-kit";

const constraints = deviceConstraints("selected-microphone", { echoCancellation: true });
// { echoCancellation: true, deviceId: { exact: 'selected-microphone' } }

const unsubscribe = observeMediaDevices(() => {
  // Refresh application-owned device selectors.
});
// On component teardown:
unsubscribe();
```

An explicit device ID becomes an exact native constraint and takes precedence over a device ID in the supplied constraint dictionary. Other constraints are preserved. Device-change notifications depend on the browser and are not guaranteed. Controllers also observe their acquired or borrowed tracks independently of device enumeration.

## Native constraints

### Requirements and preferences

Native constraint dictionaries distinguish strict requirements from preferred values. An `exact` constraint requires a particular value. An `ideal` constraint expresses a preference that the browser can attempt to satisfy.

```typescript
const videoConstraints: MediaTrackConstraints = {
  width: { ideal: 1280 },
  height: { ideal: 720 },
  frameRate: { ideal: 30 }
};
```

A device may provide a different resolution or frame rate. Read the resulting track settings instead of assuming that preferences have been satisfied.

```typescript
const selected = deviceConstraints("camera-id", videoConstraints);
// Includes deviceId: { exact: "camera-id" }
```

Passing no explicit device identifier preserves any device constraint already present in the supplied dictionary. Passing an identifier overrides that property while retaining other supplied constraints. `deviceConstraints()` does not acquire a device or validate its availability.

### Audio constraints

```typescript
const audio: MediaTrackConstraints = {
  echoCancellation: true,
  noiseSuppression: true,
  autoGainControl: true,
  channelCount: { ideal: 1 }
};
```

Such options depend on browser and hardware support. An application should not treat an unsupported optional constraint as evidence that the hardware is unusable. For audio recording and monitoring, supply this dictionary as the controller's `constraints` option. Controller defaults and session-specific constraint dictionaries are copied before use.

### Device selector state

An application can populate its selectors from the available devices, then pass the selected `deviceId` when starting a session. A stored identifier might no longer be present after a device is unplugged, a browser privacy setting changes or the application's origin changes. Reconcile selection against current enumeration results.

```typescript
async function getCameraChoices() {
  const cameras = await enumerateMediaDevices("videoinput");
  return cameras.map((camera, index) => ({
    value: camera.deviceId,
    label: camera.label || `Camera ${index + 1}`
  }));
}
```

A generated fallback label is for display only. It does not identify a stable physical device. Device-change listeners should trigger a refresh rather than assume that a particular device was added or removed.

## Acquiring a stream directly

```typescript
import { requestMediaStream, releaseMediaStream } from "@stuebersystems/graffiti-media-kit";

const abort = new AbortController();
const stream = await requestMediaStream({ audio: true, video: false }, abort.signal);
try {
  // Use the caller-owned stream.
} finally {
  releaseMediaStream(stream);
}
```

Direct acquisition returns a caller-owned `MediaStream`. The optional signal cancels pending acquisition and releases a late stream, but does not manage a stream after it has already been returned. `releaseMediaStream()` stops every track in the supplied stream: use it only on a stream whose tracks your application owns. For session-aware cancellation and resource ownership, use a controller instead.

## Explicit device verification

Use `probeMicrophone()` or `probeCamera()` from an explicit user interaction when you need to verify actual acquisition rather than just API exposure or device enumeration. The probes acquire and release temporary streams and return structured runtime observations. Both accept device selection, constraints, a timeout and an `AbortSignal`. Microphone acquisition does not verify audible input, recording or Web Audio processing. Camera acquisition does not prove that preview frames are delivered unless optional first-frame verification is requested. See [Runtime Compatibility](Runtime-Compatibility) for examples, result types and limitations.

## Inspecting capabilities, constraints and settings

Browser support for a constraint does not mean a given camera or microphone supports that constraint. Inspect browser and track information separately.

```typescript
import {
  getSupportedMediaConstraints,
  getMediaTrackInfo,
  enumerateMediaDevices
} from "@stuebersystems/graffiti-media-kit";

const supported = getSupportedMediaConstraints();
const cameras = await enumerateMediaDevices("videoinput");

// Inspect an already acquired track:
const track = camera.stream!.getVideoTracks()[0]!;
const info = getMediaTrackInfo(track);
console.log(info.settings?.width, info.settings?.height, info.capabilities?.width);
```

`getSupportedMediaConstraints()` returns the native browser-supported constraint dictionary. It does not request permissions or activate hardware. It throws a typed `unsupported` error when the API is unavailable.

`getMediaTrackInfo(track)` returns a snapshot containing the native `settings`, `capabilities`, and `constraints` dictionaries, where each field is omitted if the corresponding method is not exposed. The outer snapshot is frozen; native dictionaries are returned as provided by the browser. Settings describe the currently selected configuration; capabilities describe supported values or ranges; constraints describe the requested configuration. They are distinct from device availability or permission. Neither helper changes tracks or assumes ownership. Use native `track.applyConstraints()` when the application explicitly needs to adjust the track, and inspect the new settings afterward. Applications should handle native constraint errors and respect their own stream ownership policy.

Device labels, IDs and group IDs may be sensitive. Avoid exporting them in diagnostic logs by default. Some settings may be unavailable until permission has been granted. Graffiti.MediaKit does not request permission merely to obtain diagnostics.

See [Capabilities, constraints and settings](https://developer.mozilla.org/en-US/docs/Web/API/Media_Capture_and_Streams_API/Constraints).

## Using acquired streams in applications

### Sharing an audio stream

When multiple capabilities need the same audio source, a single caller-owned audio stream can be supplied to a recorder and a level monitor. Both controllers borrow that stream rather than assuming ownership.

```typescript
import {
  requestMediaStream,
  releaseMediaStream,
  createAudioRecorder,
  createAudioLevelMonitor
} from "@stuebersystems/graffiti-media-kit";

const stream = await requestMediaStream({ audio: true, video: false });
const recorder = createAudioRecorder();
const monitor = createAudioLevelMonitor();

try {
  await recorder.start({ stream });
  await monitor.start({ stream });
  // Wait for the user's Stop action before stopping the recorder.
  const recording = await recorder.stop();
  console.log(recording.file);
} finally {
  recorder.dispose();
  await monitor.dispose();
  releaseMediaStream(stream);
}
```

The example assumes start and stop are triggered at the appropriate points in the application's lifecycle. Both controllers require exactly one live audio track. The recorder also rejects video tracks, whereas the monitor ignores them. To share the same stream with both, acquire audio only. A direct stream acquisition may return other track combinations; the application must not supply an incompatible stream.

### Inspecting selected settings

```typescript
const info = getMediaTrackInfo(track);

if (info.settings) {
  console.log(info.settings.deviceId);
  console.log(info.settings.sampleRate);
}
```

Inspect again after a native `applyConstraints()` call. The snapshot is not a subscription, and its outer object is readonly while the native nested dictionaries are not deep-frozen. Avoid logging device identifiers in diagnostics intended for public sharing.

## Track information reference

| Property | Description |
| --- | --- |
| `readonly settings?: MediaTrackSettings` | Actual track settings currently selected by the browser. |
| `readonly capabilities?: MediaTrackCapabilities` | Supported properties, values and ranges exposed by the track. |
| `readonly constraints?: MediaTrackConstraints` | Current configuration requirements and preferences associated with the track. |

The outer object is readonly and frozen. The optional native dictionaries are omitted when the corresponding methods are missing.

## Choosing the right device API

| Operation | API |
| --- | --- |
| Discover devices without initiating acquisition | `enumerateMediaDevices()` |
| React to a native device list change | `observeMediaDevices()` |
| Construct constraints for a selected device | `deviceConstraints()` |
| Inspect recognized browser constraint names | `getSupportedMediaConstraints()` |
| Inspect the configuration of an acquired track | `getMediaTrackInfo()` |
| Acquire an arbitrary application-owned stream | `requestMediaStream()` |
| Release all tracks in an application-owned stream | `releaseMediaStream()` |

Use the controllers when the application needs session-aware startup, cancellation and ownership. Use direct stream acquisition when the application already manages its own stream lifecycle.
