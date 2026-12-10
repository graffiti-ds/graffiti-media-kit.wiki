# Introduction

**Graffiti.MediaKit** is a lightweight, framework-independent [TypeScript](https://www.typescriptlang.org/) library for native browser media acquisition, audio recording, microphone monitoring and speech recognition.

- Native file, media and camera acquisition, including clipboard and drag-and-drop files.
- Camera and microphone enumeration, device selection, stream acquisition and track inspection.
- Camera previews, native still photography, video frame capture, image resizing and encoding.
- Audio recording with native format negotiation, pause, resume and configurable limits.
- Live microphone levels (peak, RMS and dBFS), waveform envelopes and offline waveform generation.
- Native speech recognition with provisional and finalized results, bounded restarts, explicit processing policies and local language resource management.
- Reusable session controllers with configuration overrides, cancellation, deadlines, health observations and resource cleanup.
- Passive capability and permission inspection, explicit runtime probes and normalized errors.

The library uses standard browser objects such as `File`, `Blob` and `MediaStream`. It has no runtime dependencies or global polyfills, supports passive initialization in server-side rendering environments, and ships tree-shakable ESM and TypeScript declarations.

## Installation

Install the package from [npm](https://www.npmjs.com/package/@stuebersystems/graffiti-media-kit):

```
npm install @stuebersystems/graffiti-media-kit
```

Use named imports in a TypeScript or JavaScript ES module. For a Node.js JavaScript project, use `.mjs` files or set `"type": "module"` in `package.json`. Browser applications can use their existing bundler. No framework integration or global polyfill is required.

The library targets ES2022 and modern browsers. The package manifest declares the supported Node.js versions as:

```
^22.22.3 || ^24.15.0 || >=26.0.0
```

Node.js support applies to importing the package, creating inactive controllers and using environment-independent utilities. Native media operations require a suitable browser environment. Media capture may require a secure context, permission and trusted user interaction. API presence does not guarantee that the operation works. Speech recognition support and local language resources vary by browser and operating system.

## Getting started

Try the [interactive playground](https://graffiti-ds.github.io/graffiti-media-kit/) to explore the library before integrating it.

The following examples introduce the most commonly used acquisition functions and media controllers. Native pickers and media sessions should be started from user interactions. Applications provide their own user interface, permission feedback and storage.

### Selecting files and media

Open a native file picker from a button click:

```typescript
import {
  selectAttachments,
  selectMedia
} from "@stuebersystems/graffiti-media-kit";

// Add attachments action
const files = await selectAttachments({
  accept: "image/*,.pdf",
  multiple: true
});

// Add media action
const images = await selectMedia({
  kind: "image",
  multiple: true
});
```

The default attachment action leaves source selection to the operating system. Separate acquisition actions remain available through `selectFiles()`, `selectMedia()` and `capturePhoto()`. `selectAttachments()`, `selectFiles()` and `selectMedia()` return arrays of native `File` objects; cancellation returns an empty array. `capturePhoto()` returns a single `File` or `null`. File type filters guide native selection but do not validate file contents.

### Capturing a photo

Request a photo through the platform's native file acquisition interface:

```typescript
import { capturePhoto } from "@stuebersystems/graffiti-media-kit";

const photo = await capturePhoto({ facing: "environment" });

if (photo) {
  console.log(photo.name, photo.type, photo.size);
}
```

The browser determines whether a camera, photo library or regular file picker is displayed. For a persistent live camera preview, use a camera controller instead.

### Recording audio

Create a recorder with a maximum active recording duration:

```typescript
import { createAudioRecorder } from "@stuebersystems/graffiti-media-kit";

const recorder = createAudioRecorder({ maxDurationMs: 60_000 });

// Record action
await recorder.start();

// Stop action
const recording = await recorder.stop();
console.log(recording.file, recording.durationMs);

// Component teardown
recorder.dispose();
```

The recorder selects a native recording format and produces a `File` and a `Blob`. The recording can also complete automatically when the duration limit is reached. The `completion` promise allows applications to observe that result independently of a Stop action.

### Monitoring microphone levels

Use a separate monitor to obtain live amplitude measurements:

```typescript
import { createAudioLevelMonitor } from "@stuebersystems/graffiti-media-kit";

const monitor = createAudioLevelMonitor();

const unsubscribe = monitor.subscribe(event => {
  if (event.type === "level") {
    console.log(event.level.peak, event.level.rms);
  }
});

// Monitor action
await monitor.start();

// Component teardown
unsubscribe();
await monitor.dispose();
```

The monitor does not play or record audio. It can also use an audio stream supplied by another owner, such as an active audio recorder.

### Recognizing speech

Create a recognizer for a specific language:

```typescript
import { createSpeechRecognizer } from "@stuebersystems/graffiti-media-kit";

const recognizer = createSpeechRecognizer({
  language: "de-DE",
  policy: "local-only"
});

// Dictate action
await recognizer.start();

// Stop action
const result = await recognizer.stop();
console.log(result.finalTranscript);

// Component teardown
recognizer.dispose();
```

The default processing policy requires on-device recognition. The browser must support this mode and the requested language configuration. MediaKit neither downloads speech language resources automatically nor silently authorizes remote processing.

These examples show distinct user actions rather than operations to execute immediately in sequence. Actual acquisition and recognition results depend on browser support, permissions, devices and installed language resources. Applications should handle failures and dispose their controllers when no longer needed.

## Navigating this documentation

This wiki is organized by functional area, with explanations, API references and practical TypeScript examples.

- [File and Media Acquisition](File-and-Media-Acquisition): Select files and media through native pickers, clipboard events and drag and drop.

- [Media Devices](Media-Devices): Enumerate devices, acquire streams, select hardware and inspect native constraints, settings and capabilities.

- [Camera and Still Image Capture](Camera-and-Still-Image-Capture): Manage camera previews and capture native still images or decoded video frames.

- [Audio Recording](Audio-Recording): Record audio, negotiate recording formats, control recording sessions and handle completed recordings.

- [Audio Monitoring and Waveforms](Audio-Monitoring-and-Waveforms): Measure microphone levels and generate compact waveforms from live or recorded audio.

- [Speech Recognition](Speech-Recognition): Recognize speech, process finalized and provisional results, and manage continuous recognition sessions.

- [Local Speech Recognition](Local-Speech-Recognition): Configure speech languages, processing policies, recognition quality and local language resources.

- [Configured Controllers](Configured-Controllers): Create reusable media controllers, establish shared defaults and override individual session options.

- [Session Lifecycle and Resource Ownership](Session-Lifecycle-and-Resource-Ownership): Understand controller states, cancellation, deadlines, completion events and cleanup.

- [Application Integration](Application-Integration): Integrate media acquisition, recording and dictation into application-owned user interfaces.

- [Runtime Compatibility](Runtime-Compatibility): Understand runtime requirements, native API availability, explicit runtime probes, permissions, error handling and browser verification.

- [Interactive Playground](Interactive-Playground): Explore the media demonstrations, verify native operations and inspect privacy-conscious diagnostics.

## Standards

Graffiti.MediaKit builds on established web platform standards and specifications.

- [HTML Living Standard — File Upload state](https://html.spec.whatwg.org/multipage/input.html#file-upload-state-(type=file))
- [HTML Living Standard — Drag and Drop](https://html.spec.whatwg.org/multipage/dnd.html)
- [HTML Media Capture](https://www.w3.org/TR/html-media-capture/)
- [File API](https://w3c.github.io/FileAPI/)
- [Clipboard API and Events](https://www.w3.org/TR/clipboard-apis/)
- [Media Capture and Streams](https://www.w3.org/TR/mediacapture-streams/)
- [MediaStream Image Capture](https://www.w3.org/TR/image-capture/)
- [MediaStream Recording](https://www.w3.org/TR/mediastream-recording/)
- [Web Audio API](https://www.w3.org/TR/webaudio/)
- [Web Speech API](https://webaudio.github.io/web-speech-api/)
- [BCP 47 — Tags for Identifying Languages](https://www.rfc-editor.org/info/bcp47)
- [Permissions](https://www.w3.org/TR/permissions/)
- [Secure Contexts](https://www.w3.org/TR/secure-contexts/)

## Releases

- [Graffiti.MediaKit on npm](https://www.npmjs.com/package/@stuebersystems/graffiti-media-kit)
- [Changelog](https://github.com/graffiti-ds/graffiti-media-kit/blob/main/CHANGELOG.md)
