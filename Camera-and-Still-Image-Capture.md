`createCameraController()` owns the camera stream obtained during `start()`. The application owns the preview element and any object URLs it creates from photos. Camera access requires an appropriate secure context and browser permission.

## Camera acquisition methods

Native camera capture and a live camera stream are separate workflows. `capturePhoto()` requests a file through a native file input. A camera controller acquires a video stream and can keep it active for several captures.

| Approach | Typical use cases |
| --- | --- |
| Native file input capture | One-off attachment or document photo |
| Live camera controller | Custom camera preview, repeated photos and controlled framing |
| Standalone frame capture | Extracting an image from an already available video element |

A live stream is not required for a native file picker. Conversely, exposing a native camera capture hint does not establish support for direct access to camera hardware.

### Function signatures

```typescript
createCameraController(defaults?: CameraDefaults): CameraController;

captureVideoFrame(video: HTMLVideoElement, options?: StillImageOptions): Promise<File>;
```

The controller methods `capture()` and `captureStill()` operate on an active camera session. The standalone `captureVideoFrame()` function operates on an application-owned video element, independent of any camera controller.

## Starting and stopping a camera session

```typescript
import { createCameraController } from "@stuebersystems/graffiti-media-kit";

const camera = createCameraController({
  facingMode: "environment",
  constraints: { width: { ideal: 1280 }, height: { ideal: 720 } }
});

// From a user action, with an application-owned HTMLVideoElement named preview:
preview.srcObject = await camera.start();
await preview.play();

// Stop action:
camera.stop();
preview.srcObject = null;

// On component teardown:
camera.dispose();
```

| Option | Description |
| --- | --- |
| `deviceId` | Require an explicitly selected camera. |
| `facingMode` | Prefer `user` (front) or `environment` (rear). |
| `constraints` | Additional native video track constraints. |
| `startupTimeoutMs` | Bound asynchronous startup (default 60 seconds). |
| `signal` | Cancel this session; pass to `start()` only. |

A device ID is exact, while facing mode is an ideal preference. If `facingMode` is provided as a controller option, it takes precedence over a facing mode in `constraints`. The controller requests video without audio and owns its originally acquired tracks. The application remains responsible for preview playback, clearing `srcObject` and revoking image URLs.

## Configuring a video preview

### Application-owned video element

```html
<video id="camera-preview" autoplay muted playsinline></video>
```

```typescript
const preview = document.querySelector<HTMLVideoElement>("#camera-preview")!;
const camera = createCameraController();

await camera.start({ facingMode: "environment" });
preview.srcObject = camera.stream!;
await preview.play();
```

The `srcObject` property refers to the native stream, not a URL generated from it. Muted inline playback is useful for a camera preview, but the browser can still apply its playback and activation policies. The camera controller's startup promise resolves when the stream is active, not when the video has decoded its first frame.

### Waiting for a decoded frame

Frame capture requires nonzero video dimensions and current frame data. The application's preview should indicate that it is not ready until those conditions are met. Merely assigning a stream to `srcObject` does not guarantee that a frame is available.

```typescript
function canCaptureFrame(video: HTMLVideoElement): boolean {
  return video.readyState >= HTMLMediaElement.HAVE_CURRENT_DATA &&
    video.videoWidth > 0 && video.videoHeight > 0;
}
```

The controller also checks that the preview displays the session's stream. Do not reuse a preview of another camera session when requesting a frame from the current controller.

### Changing cameras

A selected `deviceId` is expressed as an exact constraint. A `facingMode` is an ideal preference. To replace the camera source, stop the current session, clear the preview and start a new one with the new options.

```typescript
camera.stop();
preview.srcObject = null;

preview.srcObject = await camera.start({ deviceId: selectedCameraId });
await preview.play();
```

The selected camera must still be available. The operation may require permission again. Use the same controller for subsequent sessions, but never start a second camera session while it is active.

### Verifying frame delivery

A healthy active camera controller indicates a live, non-muted track, not verified delivery of new video frames. Use `probeVideoFrames(video)` on the application's existing preview to check frame progression without acquiring another stream or changing the element's source or playback state. `probeCamera({ verifyFrames: true })` instead verifies acquisition and first-frame readiness with a temporary video element. See [Runtime Compatibility](Runtime-Compatibility) for the differences and diagnostic result types.

## Capturing a still photo

```typescript
import { createCameraController } from "@stuebersystems/graffiti-media-kit";

const camera = createCameraController({ facingMode: "environment" });
preview.srcObject = await camera.start();
await preview.play();

const photo = await camera.captureStill({
  preview,
  method: "auto",
  mimeType: "image/jpeg",
  quality: 0.9,
  maxWidth: 1920,
  maxHeight: 1080
});

camera.stop();
preview.srcObject = null;
```

| Method | Behavior |
| --- | --- |
| `auto` (default) | Prefer the native `ImageCapture.takePhoto()` API; fall back to a decoded preview frame if the API is unavailable or explicitly reports `NotSupportedError`. |
| `native` | Require native still exposure; a preview is not necessary. |
| `frame` | Capture the currently decoded frame of the supplied video preview. |

A frame fallback requires a live preview of the same controller stream. The library does not silently fall back after permission, disconnection, cancellation or timeout errors. If native capture is exposed but fails for a different device-specific reason, the application may explicitly retry using `frame`. Native capture can produce a higher-resolution photo than a video frame, but this depends on the device. `getMediaCapabilities().nativeStillCapture` describes API exposure only; it is unrelated to HTML's native camera picker hint.

Existing `camera.capture(preview, options)` and `captureVideoFrame(preview, options)` retain their frame-capture behavior. `captureVideoFrame()` never owns the input video or its stream.

## Image dimensions and encoding

`maxWidth` and `maxHeight` are optional positive integer pixel limits. The library fits the image inside those limits, preserving the aspect ratio apart from integer rounding and never enlarging the source. `quality` is an optional number from 0 to 1; PNG encoders may ignore it. `mimeType` supports JPEG, PNG and WebP; an unsupported canvas format may fall back to PNG. Canvas-based capture defaults to JPEG when no output format is supplied. The resulting `File` uses the actual encoded MIME type and an appropriate default extension. A custom `fileName` is preserved.

Native photos are returned unchanged if no format, quality or dimensions are requested. Otherwise the native blob is decoded using `createImageBitmap()` and re-encoded through a temporary canvas. If bitmap decoding is unavailable, `auto` may use a supplied preview instead, while `native` rejects. Native capture may contain device metadata; canvas re-encoding changes the original image and can remove metadata. Do not assume it guarantees removal of every sensitive detail.

Capture stages (native exposure, bitmap decoding, canvas encoding) each have a configurable `timeoutMs`, defaulting to 60 seconds per stage. Stopping or disposing the camera cancels the caller's pending capture. Underlying native requests may not be cancellable, but late images are discarded and decoded bitmaps are closed. Temporary canvas memory is released. Only one capture operation may be awaited at a time per controller session; a timeout may leave native work pending in the browser.

Further reading: [ImageCapture.takePhoto](https://developer.mozilla.org/en-US/docs/Web/API/ImageCapture/takePhoto), [HTMLCanvasElement.toBlob](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/toBlob).

## Capturing video frames

### Controller-based capture

```typescript
const image = await camera.capture(preview, {
  mimeType: "image/png",
  maxWidth: 800
});
```

This method requires an active controller and a preview of its current stream. It captures the current decoded frame rather than requesting a separate photographic exposure.

### Standalone capture

```typescript
import { captureVideoFrame } from "@stuebersystems/graffiti-media-kit";

const image = await captureVideoFrame(preview, {
  mimeType: "image/jpeg",
  quality: 0.85,
  fileName: "snapshot.jpg"
});
```

The standalone helper does not require a controller-owned stream. It does not start or stop video playback, wait for the first frame or release the source. When capturing from a video containing cross-origin media, browser canvas security restrictions can also affect encoding.

## Image resizing and output representation

### Aspect ratio

The library fits the source inside the requested limits without enlarging it. For example, a 1920 × 1080 source constrained to a maximum width of 800 pixels is represented at approximately 800 × 450 pixels. If a maximum height of 300 pixels is also supplied, height becomes the limiting dimension, and the width is 533 pixels. Integer rounding can slightly change the exact ratio.

### Encoding options

| Option | Typical use |
| --- | --- |
| `image/png` | Lossless canvas image |
| `image/jpeg` | Photographic content and configurable lossy quality |
| `image/webp` | Alternative browser-supported image encoding |

The format is a request to the browser's encoder. Canvas output can fall back to PNG when a format is unsupported. In that case the returned MIME type describes the actual output. A custom filename is not rewritten automatically.

### Native photos without transformation

```typescript
const original = await camera.captureStill({ method: "native" });
```

If no encoding or dimension transformation is requested, the original native photo bytes are retained. The result uses the native blob's reported type, which can be empty. Recognized native image MIME types receive conventional extensions; unknown types receive the `bin` extension. Supplying a filename alone does not require re-encoding. The native photo is not necessarily the same resolution as the video preview.

## Controller and option reference

### CameraController

Reusable, framework-independent controller for camera acquisition and image capture.

The controller manages one camera session at a time and exposes its lifecycle state and acquired media stream. Applications are responsible for displaying the stream and presenting captured images.

Camera resources remain owned by the controller and are released when the session stops, fails, is cancelled or is permanently disposed of.

| Property or method | Description |
| --- | --- |
| `readonly state: MediaSessionState` | Current lifecycle state of the camera controller. |
| `readonly health: MediaHealthSnapshot` | Latest immutable operational health observation. |
| `subscribeHealth(listener: (health: MediaHealthSnapshot) => void): () => void` | Subscribes to subsequent health changes; returns an unsubscribe function. |
| `readonly stream: MediaStream \| undefined` | Media stream associated with the current camera session. Undefined before successful stream acquisition or after the session has ended. Applications can assign this stream to a video element for a live preview. |
| `subscribe: MediaSubscription<MediaSessionEvent>` | Subscribes to camera lifecycle transitions and session errors. |
| `start(options?: CameraOptions): Promise<MediaStream>` | Starts a camera session using the controller defaults and optional overrides. Camera permission may be requested during initialization. The returned promise resolves when a valid video stream has been acquired and the session is active. |
| `stop(): void` | Stops the current camera session and releases its owned media tracks. Pending acquisition and image capture operations are cancelled. The controller returns to the idle state and can be started again. |
| `capture(video: HTMLVideoElement, options?: StillImageOptions): Promise<File>` | Captures the current decoded frame of a caller-owned video element. The video element must display the media stream belonging to the active camera session. Only one image capture operation may run at a time. |
| `captureStill(options?: StillPhotoOptions): Promise<File>` | Captures a still image directly from the active camera track. Native still photography is preferred when available. Depending on the supplied options, a decoded video preview frame may be used as a fallback. |
| `dispose(): void` | Permanently disposes of the camera controller. Releases owned media resources, cancels pending operations and removes event subscriptions. A disposed controller cannot start another camera session. |

### CameraOptions

Configures an individual camera session.

Applications can select a specific camera by its device identifier, express a preferred camera orientation or provide additional native video track constraints.

| Property or method | Description |
| --- | --- |
| `deviceId?: string` | Identifier of the camera device to acquire. Takes precedence over a device identifier supplied through the constraints option. |
| `facingMode?: "user" \| "environment"` | Preferred camera orientation. The user-facing camera is typically used for selfies and video calls, while the environment-facing camera is typically used for photographing the surroundings. The preference is expressed as an ideal constraint rather than a strict requirement. |
| `constraints?: MediaTrackConstraints` | Additional native video track constraints. Can specify resolution, aspect ratio, frame rate and other browser-supported camera properties. Explicit device and facing mode options take precedence over their corresponding properties in this object. |

### StillImageOptions

Configures image encoding, output dimensions and filenames.

The actual output format depends on the browser's encoding capabilities. Unsupported canvas encoding formats may fall back to PNG.

| Property or method | Description |
| --- | --- |
| `mimeType?: "image/png" \| "image/jpeg" \| "image/webp"` | Requested output image MIME type. Canvas-based encoding defaults to JPEG. Native still images retain their original format when no image transformation is requested. |
| `quality?: number` | Requested image encoding quality, ranging from zero to one. Applies to image formats that support configurable compression quality, such as JPEG and WebP. If omitted, the browser selects its default encoding quality. |
| `fileName?: string` | Filename assigned to the captured image. If omitted, a filename is generated from the actual output MIME type, for example "photo.jpg" or "photo.png". |
| `maxWidth?: number` | Maximum output image width in pixels. Must be a positive integer. The original aspect ratio is preserved, and images smaller than the requested limit are not enlarged. |
| `maxHeight?: number` | Maximum output image height in pixels. Must be a positive integer. When both maximum dimensions are supplied, the image is scaled to fit within both limits. |
| `timeoutMs?: number` | Timeout for an individual asynchronous image processing operation, in milliseconds. Defaults to the library's standard startup timeout. Native photography, image decoding and canvas encoding each apply this timeout independently. |

### StillPhotoOptions

Configures native still photography and optional video frame fallback.

A live video preview is required when frame capture is explicitly requested or when automatic capture falls back to a decoded video frame.

| Property or method | Description |
| --- | --- |
| `method?: StillPhotoMethod` | Preferred image acquisition method. Defaults to "auto". |
| `preview?: HTMLVideoElement` | Caller-owned video element displaying the active camera stream. Required for frame capture and automatic frame fallback. The video element must remain associated with the same media stream throughout the capture operation. |

```typescript
type StillPhotoMethod = "auto" | "native" | "frame";

type CameraDefaults = Omit<CameraOptions, "signal"> & { signal?: never };
```

## Choosing the right capture function

| Requirement | API |
| --- | --- |
| Request a native camera picker file | `capturePhoto()` |
| Prefer a native still photo with optional frame fallback | `camera.captureStill()` with `method: "auto"` |
| Require native photography | `camera.captureStill()` with `method: "native"` |
| Capture the preview from an active session | `camera.capture()` or `captureStill()` with `method: "frame"` |
| Capture an independently managed video element | `captureVideoFrame()` |

Use the default automatic method when both native exposure and a valid preview are available and either result is acceptable. Choose an explicit method when the application depends on a particular capture workflow.
