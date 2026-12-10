Graffiti.MediaKit uses native browser APIs. It does not ship a media engine, a codec library, a speech model or a global polyfill. The availability of a JavaScript API, permission to use it and successful operation with particular hardware are separate concerns.

## Runtime environments

The package provides native ESM and TypeScript declarations. Its supported Node.js engine ranges are `^22.22.3`, `^24.15.0` and `>=26.0.0`. Imports, controller factories and disposal without an active session are safe in Node.js and SSR environments. File-transfer snapshots can handle absent data and mathematical helpers such as `measureAudioLevel()` and `measureAudioWaveform()` do not require a browser.

File pickers, hardware acquisition, recording, native audio decoding and speech recognition require the corresponding browser APIs. Initiate hardware access from an explicit user interaction.

## Native API requirements

### Baseline and optional features

The following table summarizes the native APIs used by each feature. Support varies by runtime.

| Feature | Native API |
| --- | --- |
| File selection | HTML file input and File API |
| Clipboard and drop files | Native ClipboardEvent and DragEvent transfer data |
| Camera and microphone | MediaDevices and MediaStream |
| Native still capture | ImageCapture |
| Frame capture | HTMLVideoElement and canvas encoding |
| Audio recording | MediaRecorder |
| Live level monitoring | AudioContext and AnalyserNode |
| Recorded waveform | OfflineAudioContext and native audio decoding |
| Speech recognition | SpeechRecognition or supported prefixed constructor |
| Local speech language resources | Experimental recognition availability and installation methods |

Individual operations check their requirements when they are invoked. The package does not fail to import merely because a particular media capability is unavailable.

### Progressive enhancement

Use capability inspection to decide which optional actions to offer. For example, a file attachment button can remain available even if a camera controller is unsupported. A recorded audio attachment can remain usable if offline waveform generation is unavailable. Local speech recognition should not be replaced by potentially remote recognition without explicit authorization.

Feature detection is not a substitute for error handling. A browser may expose the correct API while permission is denied, the requested device has been disconnected or the requested encoder cannot start.

### Secure contexts

Camera and microphone access and local speech operations require the appropriate secure browser context. HTTPS is normally used for deployed applications; browsers generally treat localhost as potentially trustworthy. Embedded applications can be affected by additional permissions policies or frame restrictions. Do not infer access solely from the URL or from a successful JavaScript import.

## Capability detection

### Basic usage

```typescript
import { getMediaCapabilities } from "@stuebersystems/graffiti-media-kit";

const capabilities = getMediaCapabilities();
console.log(capabilities.mediaRecorder, capabilities.audioMimeTypes);
console.log(capabilities.speechRecognition, capabilities.localSpeech);
```

The result is a readonly snapshot. It does not open a picker, query language availability, download resources or request hardware permission.

A true capability flag is not a guarantee of permission, a usable device, actual recording format, decoder availability or language model support. Check the real operation and provide understandable application feedback. See [Media Devices](Media-Devices) for per-device and per-track constraints.

### Function signature

```typescript
getMediaCapabilities(): MediaCapabilities;
```

### Capability reference

The `MediaCapabilities` interface describes the native APIs and API members exposed by the current environment. Use the snapshot to adapt the available actions in your user interface.

| Property or method | Description |
| --- | --- |
| `readonly browser: boolean` | Whether the current environment provides a browser window and document. |
| `readonly secureContext: boolean` | Whether the browser reports the current document as a secure context. Secure contexts are generally required for camera acquisition, microphone access and other sensitive browser capabilities. |
| `readonly fileInput: boolean` | Whether the browser supports the native HTML file input type. |
| `readonly captureHint: boolean` | Whether HTML file inputs expose the capture attribute through their DOM interface. This indicates support for a camera capture hint, not whether the operating system will actually offer a camera as an acquisition source. |
| `readonly enumerateDevices: boolean` | Whether the native media device enumeration method is available. |
| `readonly getUserMedia: boolean` | Whether the native API for acquiring camera and microphone streams is available. Does not indicate whether compatible devices are connected or access is permitted. |
| `readonly deviceChange: boolean` | Whether MediaDevices exposes the native devicechange event handler property. Actual event delivery depends on browser implementation and permission policies. |
| `readonly mediaRecorder: boolean` | Whether the native MediaRecorder API is available for recording media streams. |
| `readonly audioLevel: boolean` | Whether the native Web Audio context is available for live audio analysis. |
| `readonly nativeStillCapture: boolean` | Whether the browser exposes the native ImageCapture still photography API. Successful still image capture also depends on the selected camera track and underlying hardware capabilities. |
| `readonly audioWaveform: boolean` | Whether the native offline audio context is available for decoding audio files. Individual audio formats may still be unsupported by the browser's decoder. |
| `readonly speechRecognition: boolean` | Whether the standard or vendor-prefixed native speech recognition API is available. |
| `readonly localSpeech: boolean` | Whether the native speech recognition prototype exposes the local processing property. Does not guarantee that on-device recognition can be enabled or that the required language resources are available. |
| `readonly speechLanguageAvailability: boolean` | Whether the experimental native speech language availability query is exposed. |
| `readonly speechLanguageInstall: boolean` | Whether the experimental native language resource installation method is exposed. |
| `readonly nativeCameraPicker: "unknown"` | Availability of a native camera picker. Always unknown because browsers do not reliably expose the acquisition sources that will be presented by the operating system when opening a native file picker. |
| `readonly nativePhotoLibrary: "unknown"` | Availability of a native photo library picker. Always unknown because access to the operating system's photo library cannot be reliably determined through browser capability inspection. |
| `readonly audioMimeTypes: readonly string[]` | Audio recording MIME types reported as supported by the browser. Formats are selected from the library's default MIME type candidates, preserving their preference order. An empty array indicates that none of these candidates were reported as supported or that format probing is unavailable. A positive format support result does not guarantee successful recorder initialization. |

### Interpreting unknown values

The two native picker fields, `nativeCameraPicker` and `nativePhotoLibrary`, are always `unknown` because the library cannot reliably predict which sources the operating system will offer. The `captureHint` flag indicates the presence of the capture property, not the availability of a particular camera application.

An empty `audioMimeTypes` array means that the capability probe did not identify one of the built-in candidates. It does not establish that native default recording is impossible. The actual recorder startup has its own format negotiation logic.

### Browser-dependent capability snapshots

```typescript
const capabilities = getMediaCapabilities();

if (capabilities.browser && capabilities.getUserMedia) {
  // The application can offer a camera or microphone acquisition action.
}
```

The snapshot is not a live subscription. Obtain a fresh snapshot when needed and handle the result of the actual operation.

## Runtime verification

Capability detection checks API exposure; permission inspection checks access; runtime probes observe actual operations; controller health reports ongoing session observations. For example, a browser can expose `AudioContext` and acquire a microphone even when Web Audio processing cannot advance. A live video track can exist without a decoded preview frame.

### Runtime probe functions

Invoke probes from an explicit user interaction, particularly when hardware acquisition or audio activation is required. Stop conflicting media sessions first.

```typescript
import {
  probeAudioRuntime,
  probeMicrophone,
  probeCamera,
  probeVideoFrames
} from "@stuebersystems/graffiti-media-kit";

// Each function can be bound to a separate user action.
const checkAudio = () => probeAudioRuntime({ timeoutMs: 5000 });
const checkMicrophone = () => probeMicrophone();
const checkCamera = () => probeCamera({ verifyFrames: true });

// Inspect an existing application-owned video preview.
const checkPreview = (video: HTMLVideoElement) => probeVideoFrames(video);
```

| Function | What it verifies | Default deadline |
| --- | --- | --- |
| `probeAudioRuntime(options?)` | A temporary muted Web Audio graph reaches running state and its processing clock advances. No microphone is acquired. | 5000 ms |
| `probeMicrophone(options?)` | Acquisition of one live, non-muted audio track. Does not verify signal amplitude or encoding. | 60000 ms |
| `probeCamera(options?)` | Acquisition of one live, non-muted video track; optionally verifies first-frame readiness. | 60000 ms |
| `probeVideoFrames(video, options?)` | Frame progression on an existing video element, or first-frame readiness when `requireProgress` is false. | 5000 ms |

`AudioRuntimeProbeOptions` and `VideoFrameProbeOptions` accept a `signal` and `timeoutMs`, as does `DeviceRuntimeProbeOptions` for microphone and camera acquisition. The microphone and camera probes also accept `deviceId` (an exact device requirement) and `constraints`. `CameraRuntimeProbeOptions.verifyFrames` defaults to `false`. `VideoFrameProbeOptions.requireProgress` defaults to `true`.

A temporary detached video element may have different playback restrictions from a visible preview. Frame verification uses native frame callbacks when available, playback-quality counters when suitable, or readiness evidence when stronger mechanisms are unavailable. If only readiness can be established during a progression check, the result does not establish continued delivery.

### Function signatures

```typescript
probeAudioRuntime(options?: AudioRuntimeProbeOptions): Promise<MediaRuntimeResult<AudioRuntimeDetails>>;
probeMicrophone(options?: DeviceRuntimeProbeOptions): Promise<MediaRuntimeResult<MicrophoneRuntimeDetails>>;
probeCamera(options?: CameraRuntimeProbeOptions): Promise<MediaRuntimeResult<CameraRuntimeDetails>>;
probeVideoFrames(video: HTMLVideoElement, options?: VideoFrameProbeOptions): Promise<MediaRuntimeResult<VideoFrameDetails>>;
```

### Runtime result types

```typescript
type MediaRuntimeStatus =
  | "available" | "unavailable" | "blocked"
  | "interrupted" | "timeout" | "unknown";

interface MediaRuntimeResult<T = undefined> {
  readonly operation: MediaOperation;
  readonly status: MediaRuntimeStatus;
  readonly details?: T;
  readonly error?: MediaError;
}
```

| Status | Meaning |
| --- | --- |
| `available` | The requested operation was verified successfully. |
| `unavailable` | The operation could not be established in the current environment. |
| `blocked` | Permission or browser policy prevented access or execution. |
| `interrupted` | Processing or track delivery was temporarily interrupted. |
| `timeout` | Verification did not complete before its deadline. |
| `unknown` | The available evidence does not establish operational availability. |

| Detail type | Properties |
| --- | --- |
| `AudioRuntimeDetails` | `contextState`, `sampleRate`, `clockAdvancing` |
| `MicrophoneRuntimeDetails` | `trackReadyState`, `muted` |
| `CameraRuntimeDetails` | Track details plus optional `frames: VideoFrameDetails` |
| `VideoFrameDetails` | `frameReceived`, optional `framesAdvancing`, `width`, `height`, `method` (`frame-callback`, `playback-quality`, or `readiness`) |

Operational failures return diagnostic results. Invalid options and explicit cancellation reject with a typed error instead.

Probes own and attempt to release their temporary resources, including late-acquired streams. Audio context cleanup has a separate bounded deadline. An otherwise successful observation is not reported as available if its context cannot be confirmed closed. The existing-preview probe does not take ownership of the video element or its stream.

Results describe an observation, not a permanent capability decision or an identified operating system failure. A successful audio probe does not establish speaker output, microphone availability, recording encoder functionality or speech recognition availability.

### Ongoing controller health

Once a session is started, use the controller's `health` snapshot and `subscribeHealth()` method to observe changes independently of lifecycle events. For example, a recorder can remain active while its track is muted, or a monitor can remain active while its context awaits activation. See [Session Lifecycle and Resource Ownership](Session-Lifecycle-and-Resource-Ownership) for the common health types and subscription contract.

## Permissions

Inspect camera and microphone permission without requesting access.

```typescript
import { getMediaPermission } from "@stuebersystems/graffiti-media-kit";

const camera = await getMediaPermission("camera");
const microphone = await getMediaPermission("microphone");
```

The helper reports the current permission state. A permission can change between inspection and acquisition.

### Function signature

```typescript
getMediaPermission(kind: "camera" | "microphone"): Promise<PermissionState | "unknown">;
```

### Permission states

| State | Meaning |
| --- | --- |
| `granted` | Browser reports the requested permission as granted |
| `prompt` | Access may require a browser prompt |
| `denied` | Browser reports denied access |
| `unknown` | Permission inspection is unavailable or failed |

The permissions helper only supports camera and microphone inspection. It does not query the global clipboard or establish local speech model availability. A permission result can be affected by browser implementation and context.

### Acquiring after inspection

Do not automatically activate a device just to obtain richer diagnostics. For example, an application can offer a microphone button when the necessary APIs exist, then invoke the recorder on the user's explicit action. If permission is denied, report an understandable error and let the user adjust their browser settings.

```typescript
const permission = await getMediaPermission("microphone");
if (permission === "denied") {
  console.log("Microphone permission is denied.");
}
```

An `unknown` state is not a permission denial. It is also not a permission grant. Continue to handle the result of the actual acquisition operation.

## Handling errors

MediaKit uses `MediaError` to report normalized failures. Use its stable `code` for localized application messages and its optional `operation` to identify the failing operation. Do not expose raw native error messages or device metadata in public diagnostics.

### Basic usage

```typescript
import { MediaError, selectFiles } from "@stuebersystems/graffiti-media-kit";

// Invoke from an explicit user action.
async function chooseAttachments(signal: AbortSignal): Promise<File[]> {
  try {
    return await selectFiles({ multiple: true, signal });
  } catch (error) {
    if (error instanceof MediaError) {
      console.error(error.code); // Map this code to localized application text.
    }
    throw error;
  }
}
```

This picker manages its own temporary resources. Both native picker cancellation and application cancellation through an `AbortSignal` resolve to an empty array (or `null` for `capturePhoto()`). Technical failures reject instead. Other operations, such as runtime probes and session startup, reject with a typed cancellation error that can be recognized by `isMediaCancellation()`. Session controllers additionally require explicit lifecycle management.

### Error type

```typescript
class MediaError extends Error {
  readonly code: MediaErrorCode;
  readonly operation?: MediaOperation;

  constructor(
    code: MediaErrorCode,
    message: string,
    cause?: unknown,
    operation?: MediaOperation
  );
}

isMediaCancellation(error: unknown): boolean;
```

Import the class explicitly to distinguish it from the native DOM `MediaError`. The old `BrowserMediaError` export remains a deprecated alias of the same constructor; the diagnostic `name` remains `"BrowserMediaError"` for compatibility.

```typescript
new MediaError("invalid-options", "Invalid media configuration", undefined, "file-selection");
```

The `cause` property can retain a native error or other failure value. `operation` is a stable machine-readable label for the operation that produced the error, such as `audio-context-resume`, `audio-monitor-sample`, `camera-probe` or `speech-runtime`. It is independent of the error category and is not an inferred OS-level cause. Code-based handling is preferable to interpreting the native message text, which varies by browser and language.

### Error codes

| Error code | Meaning |
| --- | --- |
| `unsupported` | Required native API or behavior is not available. |
| `insecure-context` | Operation requires an appropriate secure context. |
| `permission-denied` | Browser or user denied access. |
| `device-unavailable` | Device or required live track is missing or unavailable. |
| `format-unsupported` | Requested recording/decoding format is unavailable. |
| `language-unavailable` | Required local language or recognition configuration is unavailable. |
| `invalid-state` | Operation is incompatible with the current lifecycle or native state. |
| `invalid-options` | Configuration or input is invalid. |
| `cancelled` | Session or operation was cancelled. |
| `no-speech` | Native speech engine reported no speech. |
| `network-error` | Native speech engine reported a network failure. |
| `empty-recording` | No usable recording data, or empty audio input to decoding. |
| `limit-exceeded` | Configured recording or decoding limit was exceeded. |
| `timeout` | Bounded operation failed to complete in time. |
| `audio-context-unavailable` | Native audio context creation or activation failed. |
| `processing-stalled` | Media processing failed to make observable progress. |
| `service-unavailable` | A native media service could not be established. |
| `unexpected` | Other native or unexpected failures. |

### Error handling at operation boundaries

A factory can fail when its defaults cannot be copied or include forbidden session-specific values. Native operation errors occur at acquisition, startup, capture, decoding or finalization. Event-driven failures can also occur after a successful start.

Result-producing controllers expose both a startup promise and a completion promise. Observe both: a controller returning to idle does not establish successful completion. See [Session Lifecycle and Resource Ownership](Session-Lifecycle-and-Resource-Ownership) for cancellation, completion and cleanup.

## Server-side rendering

### Passive imports and initialization

```typescript
import {
  getMediaCapabilities,
  createCameraController,
  createAudioRecorder,
  audioFileExtension,
  measureAudioLevel
} from "@stuebersystems/graffiti-media-kit";

const capabilities = getMediaCapabilities();
// In Node.js without a browser window and document: capabilities.browser === false

const camera = createCameraController();
const recorder = createAudioRecorder();

console.log(audioFileExtension("audio/mp4"));
// m4a

console.log(measureAudioLevel(new Float32Array([0.5])).peak);
// 0.5

camera.dispose();
recorder.dispose();
```

Importing the library and creating inactive controllers do not request native browser resources. Mathematical helpers and MIME extension lookup can be used without a browser. File selection, live media acquisition, encoding, native speech recognition and offline native decoding require the relevant runtime features.

### Hydration

Server-side capability information cannot predict the client's browser support. A client application should perform its own capability inspection after hydration and initiate active media operations only in a suitable browser interaction. Do not store a server-side false capability flag as a permanent client-side preference.

### Native modules and declarations

The package exposes a named ESM entry point and TypeScript declarations. TypeScript applications that use native browser types such as `MediaStream` or `ClipboardEvent` should include the DOM library declarations in their compiler configuration. The runtime package does not supply global browser API polyfills. Its Node.js engine range describes supported package environments, not native media hardware support.

## Testing browser support

Do not infer compatibility solely from the browser name or version. Test intended desktop and mobile browsers with the actual permission, codec, language and device configuration. A browser can support a native speech API while local dictation is unavailable. A file input can expose a capture hint while the operating system offers only ordinary file selection.

Use the [Interactive Playground](Interactive-Playground) to exercise these operations with your own device and browser configuration.

## Output and behavior stability

A native API's exact behavior depends on browser implementation, operating system, permissions, attached devices and installed resources. MediaKit stabilizes the application-level contracts for session handling, configuration and returned objects. It does not standardize every native encoder, picker dialog or recognition output. Verify the actual operation rather than promising identical results across runtimes.
