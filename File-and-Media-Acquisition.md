Graffiti.MediaKit provides several ways to acquire standard browser `File` objects. All methods preserve the files exposed by the browser. The application decides which files are valid and what to do with them.

## Choosing an acquisition method

| Source | API | Result |
| --- | --- | --- |
| Unified attachment picker | `selectAttachments(options)` | `Promise<File[]>` |
| Native file picker | `selectFiles(options)` | `Promise<File[]>` |
| Native media picker | `selectMedia(options)` | `Promise<File[]>` |
| Native camera hint | `capturePhoto(options)` | `Promise<File \| null>` |
| Existing HTML file input | `configureFileInput`, `bindFileInput` | `File[]` in callback |
| Clipboard paste | `getClipboardFiles(event)` | `File[]` |
| Drag and drop | `getDroppedFiles(event)` | `File[]` |
| Other native data transfer | `getTransferFiles(data)` | `File[]` |
| Drag acceptance hint | `hasTransferFiles(data)` | `boolean` |

## Selection strategies

Use `getFileSelectionActions()` to choose which acquisition actions your application presents. The default `native` strategy returns an immutable list containing `attachments`. The `separate` strategy returns `files`, `media` and `camera` in that order. This is a presentation policy, not capability detection; inspect `getMediaCapabilities().fileInput` separately.

```typescript
import { getFileSelectionActions, selectAttachments } from "@stuebersystems/graffiti-media-kit";

const actions = getFileSelectionActions(); // ["attachments"]

// Invoke directly from an Add attachments button.
const files = await selectAttachments({ multiple: true });
```

`selectAttachments()` forwards only `accept`, `multiple` and `signal` to a native file input. Without an explicit filter, all file types are eligible and no capture hint is applied. The OS may offer files, photos or a camera. Neither strategy guarantees a dedicated photo-library interface or a particular native menu. Cancellation resolves to an empty array. Use `selectMedia()` or `capturePhoto()` when the application intentionally requests a narrower source.

## Native file objects

### Files and blobs

A `Blob` represents binary data with a size and media type. A `File` extends `Blob` with a filename and a last-modified timestamp. MediaKit returns native `File` objects rather than a custom file descriptor. This allows the same file to be passed to a preview, an attachment collection, a `FormData` object or a browser upload API.

```typescript
function describeFile(file: File) {
  return {
    name: file.name,
    size: file.size,
    type: file.type,
    lastModified: file.lastModified
  };
}
```

The size is expressed in bytes. The browser may report an empty MIME type when the format cannot be determined. The filename and media type are metadata, not trusted evidence about the contents.

### File collections and snapshots

A native file input exposes a `FileList`, and transfer events expose a `DataTransfer` object. These collections belong to the browser. The acquisition functions return a JavaScript array that can be retained after the original interaction has ended. The individual files retain their native identity; the library does not copy their binary contents or transform their encoding.

An empty array is a normal result. For example, a user can cancel a selection or paste text without attaching a file. An empty `File` with a size of zero is different from an empty collection; the library leaves that validation decision to the application.

### Function signatures

```typescript
type FileSelectionStrategy = "native" | "separate";
type FileSelectionAction = "attachments" | "files" | "media" | "camera";

getFileSelectionActions(strategy?: FileSelectionStrategy): readonly FileSelectionAction[];

selectAttachments(options?: FileSelectionOptions): Promise<File[]>;

selectFiles(options?: FileSelectionOptions): Promise<File[]>;

selectMedia(options?: MediaSelectionOptions): Promise<File[]>;

capturePhoto(
  options?: Omit<FileSelectionOptions, "multiple"> & { facing?: "user" | "environment" }
): Promise<File | null>;

configureFileInput(input: HTMLInputElement, options?: MediaSelectionOptions): void;

bindFileInput(input: HTMLInputElement, onFiles: (files: File[]) => void): () => void;

getTransferFiles(data: DataTransfer | null | undefined): File[];

hasTransferFiles(data: DataTransfer | null | undefined): boolean;

getClipboardFiles(event: ClipboardEvent): File[];

getDroppedFiles(event: DragEvent): File[];
```

The four picker functions initiate asynchronous acquisition. The transfer functions are synchronous because the browser may restrict access to transfer data after the event handler returns.

## Selection options

| Option | Default | Description |
| --- | --- | --- |
| `accept` | No explicit filter | MIME types, extensions or media categories separated by commas |
| `multiple` | `false` | Allow multiple files when the native picker supports it |
| `signal` | None | Cancel a temporary picker operation |
| `kind` | `image-and-video` for `selectMedia()` | Derive the media filter when `accept` is omitted |
| `capture` | None | Prefer a particular camera orientation for native media capture |

`capturePhoto()` accepts `facing` instead of `capture` and returns a single `File` or `null`.

### Accepted file types

```typescript
const documents = await selectFiles({
  accept: "application/pdf,.docx,.xlsx",
  multiple: true
});
```

An explicit `accept` value replaces the filter derived from `kind`. For example, a media selection with `kind: "image"` and `accept: "image/png"` supplies the PNG filter, not an intersection of two independent constraints. With an explicit empty `accept` string, the library supplies no filter.

### Media categories

| Category | Derived filter |
| --- | --- |
| `image` | `image/*` |
| `video` | `video/*` |
| `image-and-video` | `image/*,video/*` |

```typescript
const videos = await selectMedia({ kind: "video", multiple: true });
```

These categories describe the preferred files. They do not select a particular operating system application or promise access to a photo library.

### Camera capture hints

```typescript
const photo = await capturePhoto({ facing: "user" });
```

`user` prefers the front-facing camera and `environment` prefers the outward-facing camera. Capture preferences disable multiple selection. They do not imply that a live media stream exists. A native camera picker may still return a file already stored on the device.

## Native file selection

Call the picker directly from a click or another user activation. Do not await unrelated work first. The browser and operating system decide whether a file picker, media library, or camera is shown.

```typescript
import { selectFiles, selectMedia, capturePhoto } from "@stuebersystems/graffiti-media-kit";

// Inside separate button handlers:
const files = await selectFiles({ accept: ".pdf,image/*", multiple: true });
const images = await selectMedia({ kind: "image", multiple: true });
const photo = await capturePhoto({ facing: "environment" });
```

Cancellation returns an empty array, or `null` for `capturePhoto`. Technical failures reject with a `MediaError`. Pass an `AbortSignal` to abandon a pending selection during component teardown. Aborting does not guarantee dismissal of a native operating system dialog; late results are ignored.

For an input already owned by an application, `configureFileInput` sets native picker hints and `bindFileInput` returns an unsubscribe function. The application retains the input. The binder resets the input after each change, allowing the same file to be selected again.

`accept` is a picker hint, not content validation. The browser may still return a file that does not match the hint. `multiple` configures the native input; a camera hint uses single selection. Neither option applies to clipboard or drag-and-drop events.

## Working with an existing input

A temporary picker is convenient for toolbar actions. An existing HTML input is preferable when the application needs a visible native control, a label or form-level accessibility semantics.

```typescript
import {
  configureFileInput,
  bindFileInput
} from "@stuebersystems/graffiti-media-kit";

const input = document.createElement("input");
configureFileInput(input, {
  accept: "image/*,.pdf",
  multiple: true
});

const unsubscribe = bindFileInput(input, files => {
  console.log(files.map(file => file.name));
});

document.body.append(input);

// Component teardown
unsubscribe();
input.remove();
```

### Configuration versus binding

Configuration changes the native input's `type`, `accept`, `multiple` and capture attribute. It does not open the picker or attach an event handler. Binding listens for selection changes, snapshots the files and resets the input so that selecting the same file again can trigger another change. Empty and disabled selections are ignored. Neither helper takes ownership of the input element.

### Cancellation and user activation

A temporary picker opens synchronously during the original call. An already-aborted signal resolves the operation without creating a native input. If a browser explicitly reports that user activation is missing, the operation rejects with `invalid-state`. When the User Activation API is unavailable, the browser's own restrictions determine whether the picker opens.

```typescript
const cancellation = new AbortController();

// Click handler
const pending = selectFiles({
  multiple: true,
  signal: cancellation.signal
});

// Component teardown while the picker is pending
cancellation.abort();
const files = await pending;
// []
```

Aborting does not require the platform dialog to close immediately. The temporary input and its event listeners are removed, and any obsolete result is discarded. Unlike a result-producing audio or speech session, file picker cancellation resolves to an empty selection rather than a `cancelled` error.

## Clipboard paste

Read `ClipboardEvent.clipboardData` synchronously while handling the paste event. A clipboard may contain files (including screenshots), text, HTML or a combination. The extractor reads only file data exposed by that event. It does not read the global clipboard, request permission, fetch images from HTML, or call the Async Clipboard API.

```typescript
import { getClipboardFiles } from "@stuebersystems/graffiti-media-kit";

function handlePaste(event: ClipboardEvent): void {
  const files = getClipboardFiles(event);
  if (!files.length) return; // Preserve ordinary text paste.

  event.preventDefault();
  addAttachments(files); // Application-provided validation and attachment handling.
}
```

The helper never calls `preventDefault()` itself. When a clipboard contains both files and text, the application chooses whether to consume the event as an attachment action or preserve native text insertion. The example deliberately consumes the event when files are present.

## Drag and drop

During `dragover`, browser protection may prevent access to the actual files. `hasTransferFiles` checks only advertised transfer types and item kinds, not file contents. A true result is a hint, not proof that the eventual drop will contain readable files.

```typescript
import { getDroppedFiles, hasTransferFiles } from "@stuebersystems/graffiti-media-kit";

function handleDragOver(event: DragEvent): void {
  if (event.dataTransfer && hasTransferFiles(event.dataTransfer)) {
    event.preventDefault();
    event.dataTransfer.dropEffect = "copy";
  }
}

function handleDrop(event: DragEvent): void {
  const files = getDroppedFiles(event);
  if (!files.length && !hasTransferFiles(event.dataTransfer)) return;

  // Suppress default browser handling even if an advertised file cannot be read.
  event.preventDefault();
  if (files.length) addAttachments(files);
}
```

Attach these handlers to the intended drop target, not globally unless the application explicitly wants global drop interception. Keep a keyboard-accessible file picker as an alternative to drag and drop.

## Transfer semantics and ownership

`getTransferFiles` is the shared extraction mechanism for clipboard and drop events. It uses a nonempty native `FileList` as the authoritative list, and otherwise reads `DataTransferItem` objects of kind `file` using `getAsFile()`. String items and null file results are ignored. It never concatenates the two representations, which would otherwise risk duplicate extraction.

Each invocation returns a fresh array containing the native `File` objects in browser-provided order. There is no metadata-based deduplication: distinct files can have identical names, sizes and timestamps. Zero-byte files and files with unknown MIME types are retained for application-level validation. The library does not retain the event or the transfer object and does not read file bytes.

Read the snapshot before an `await`, then use the returned files in asynchronous application code. Null transfer data, text-only data and unreadable transfers yield an empty array. The functions install no event listeners and allocate no object URLs. Remove application-owned listeners on teardown and revoke any preview URLs you create.

Directory traversal, file-system handles, URL fetching, attachment upload, content validation and directory detection are outside the scope of these helpers. A browser may expose directory placeholders or omit directory content; do not assume that every advertised file can be read. Validate actual file contents as appropriate, including on the server if you upload files.

## Browser compatibility and manual verification

Native clipboard and drag-and-drop events are broadly available, but which file representations are exposed depends on browser, OS, source application and user action. Copying an image on a web page may yield only HTML or a URL; copying a screenshot may yield a file. Mobile browsers may offer limited or no external file dragging. The library never synthesizes missing file data.

Use the [playground](Interactive-Playground)'s **File and media acquisition** section to check file picker cancellation, repeated selection, screenshot paste, plain text paste, multi-file drops, duplicate filenames, inaccessible directory drops and mixed text/file clipboard data. Try both the default Native strategy and Separate acquisition actions. The accept/multiple controls are native picker hints only. Verify these cases in Chromium, Firefox, Safari and on relevant physical devices.

## Handling files in applications

### Common validation path

All acquisition paths should use the same application-level validation. File count, file size, duplicate policy and supported formats belong to the consuming application.

```typescript
function acceptsAttachment(file: File): boolean {
  const maxBytes = 10 * 1024 * 1024;
  return file.size > 0 && file.size <= maxBytes &&
    (file.type.startsWith("image/") || file.type === "application/pdf");
}

const selected = await selectFiles({ multiple: true });
const accepted = selected.filter(acceptsAttachment);
const rejected = selected.filter(file => !acceptsAttachment(file));
```

This example illustrates a metadata-based client-side policy. A server receiving files must independently validate the actual content. Do not rely on `accept`, filenames or MIME metadata as a security boundary.

### Previewing selected media

```typescript
const photo = await capturePhoto();
if (photo) {
  const image = document.createElement("img");
  const url = URL.createObjectURL(photo);
  image.src = url;
  image.alt = "Selected image";
  document.body.append(image);

  // When the preview is no longer needed:
  image.remove();
  URL.revokeObjectURL(url);
}
```

Object URLs belong to the application. Retaining a URL can retain the binary data even when the file is no longer shown. MediaKit does not create preview URLs or upload files.

## TypeScript integration

### File selection options

| Property | Description |
| --- | --- |
| `accept?: string` | Comma-separated list of accepted MIME types, file extensions or media type patterns. For example, "image/*", "application/pdf" or ".jpg,.png". This value guides the native picker but does not validate selected file contents. |
| `multiple?: boolean` | Whether the user may select multiple files. Defaults to false, allowing only a single file to be selected. |
| `signal?: AbortSignal` | Optional cancellation signal for asynchronous file selection operations. This signal is intended for acquisition utilities that manage the selection lifecycle. It is not consumed by configureFileInput() or bindFileInput(). |

### Media selection options

`MediaSelectionOptions` extends `FileSelectionOptions` with these additional preferences.

| Property | Description |
| --- | --- |
| `kind?: "image" \| "video" \| "image-and-video"` | Preferred category of media files. Used to derive the accept attribute when no explicit accept value is supplied. - `image`: Image files only. - `video`: Video files only. - `image-and-video`: Both image and video files. |
| `capture?: "user" \| "environment"` | Preferred camera orientation for native media capture. The user-facing camera is typically used for selfies, while the environment-facing camera is typically used for capturing the surroundings. This option is a platform-dependent hint rather than a guarantee that a camera application will be opened or that the requested camera will be selected. |

## Acquisition method reference

| Requirement | API |
| --- | --- |
| One system-managed attachment action | `selectAttachments()` |
| General native file selection | `selectFiles()` |
| Native photo or video selection | `selectMedia()` |
| Single photo using a native capture hint | `capturePhoto()` |
| Existing application-owned file input | `configureFileInput()` and `bindFileInput()` |
| Detect file-like drag data before a drop | `hasTransferFiles()` |
| Read actual dropped or pasted files | `getDroppedFiles()` or `getClipboardFiles()` |
| Live camera view and application-controlled exposure | `createCameraController()` |

Use a native picker if the application only needs a file. Use a camera controller when it needs to display a live stream or capture several images without reopening the operating system interface. See [Camera and Still Image Capture](Camera-and-Still-Image-Capture) for live camera operation.

## References

- [DataTransfer.files](https://developer.mozilla.org/en-US/docs/Web/API/DataTransfer/files)
- [DataTransfer.types](https://developer.mozilla.org/en-US/docs/Web/API/DataTransfer/types)
- [DataTransferItem.getAsFile()](https://developer.mozilla.org/en-US/docs/Web/API/DataTransferItem/getAsFile)
- [Working with the drag data store](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API/Drag_data_store)
- [File drag and drop](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API/File_drag_and_drop)
