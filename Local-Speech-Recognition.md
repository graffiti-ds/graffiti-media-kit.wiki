Speech recognition can use an on-device recognition engine or the browser's default recognition service. Graffiti.MediaKit makes this choice explicit, so the application can communicate privacy implications and obtain authorization before using a potentially remote service.

## Understanding recognition processing

### Local processing versus browser-default processing

Local processing requires the native recognition engine to operate on the device. Browser-default processing allows the browser to choose how recognition is implemented. The browser may use a remote service, an on-device engine or a platform-dependent combination. MediaKit does not select a remote provider or transmit speech data through its own network service.

| Question | Appropriate check |
| --- | --- |
| Is a speech recognition constructor exposed? | `speechRecognition` capability |
| Is a local processing flag exposed? | `localSpeech` capability |
| Can the browser report language resources? | `speechLanguageAvailability` capability |
| Can the browser install local resources? | `speechLanguageInstall` capability |
| Is a requested language and quality available? | `getSpeechLanguageAvailability()` |
| Did the recognition session actually start? | Await `recognizer.start()` |

These checks represent distinct levels of support. The presence of an API is not the same as the availability of a language model, and a reported available model is not a guarantee of successful microphone access.

### Function signatures

```typescript
getSpeechLanguageAvailability(
  options: SpeechLanguageOptions
): Promise<SpeechLanguageAvailability>;

installSpeechLanguages(options: SpeechLanguageOptions): Promise<boolean>;
```

## Language identifiers

Recognition languages are BCP 47 tags such as `en-GB`, `de-DE` or `fr-FR`. A tag can contain a language, a region and other subtags. The library canonicalizes tags using `Intl.getCanonicalLocales()` before passing them to the native speech API.

```typescript
const recognizer = createSpeechRecognizer({ language: "en-us" });
```

The canonical form of this tag is `en-US`. A syntactically valid language identifier does not establish that the browser offers a recognition model for it.

### Using browser preferences

An application can initialize its language selector from `navigator.language` when running in a browser. It should allow the user to select a different recognition language independently of the application's interface language.

```typescript
const language = globalThis.navigator?.language || "en-US";
const recognizer = createSpeechRecognizer({ language });
```

This is an application-level default; the factory itself does not automatically select a browser language. Explicit language lists passed to the availability and installation helpers must contain at least one valid tag. Duplicate canonical tags are removed.

### Recognition language versus interface locale

A user may display the application in German but dictate in English. Localized labels, error messages, number formatting and editor direction belong to the application. The selected speech language controls the native recognition request, not the presentation of surrounding controls.

## Processing policies

| Policy | Behavior |
| --- | --- |
| `local-only` | Requires on-device processing. This is the default. |
| `local-preferred` | Prefers local processing. Browser-default fallback requires `allowRemote: true` for the current start. |
| `browser-default` | Explicitly lets the browser choose the recognition service, which may be remote. |

The default `local-only` policy requires the native `processLocally` property and fails when the browser cannot require local processing. `local-preferred` can choose browser-default processing only if `allowRemote: true` was provided explicitly for this particular `start()`. `browser-default` allows the browser to choose its recognition service, which may be remote. No automatic language pack installation occurs. The library pins the selected local or browser-default mode across native restarts; it never upgrades local processing to browser-default during a session, even with earlier fallback authorization.

```typescript
import { createSpeechRecognizer } from "@stuebersystems/graffiti-media-kit";

const recognizer = createSpeechRecognizer({
  language: "de-DE",
  policy: "local-preferred"
});

// Start without authorizing any remote fallback.
await recognizer.start();

// After stopping the first session, and only with explicit user authorization:
// await recognizer.start({ allowRemote: true });
```

The read-only `processing` property reports `local`, `browser-default` or `undefined`. Browser-default is neither proof of remote processing nor a guarantee that audio stays local. Remote authorization is session-specific and never stored as a controller default.

## Selecting a processing policy

### Requiring local processing

```typescript
const local = createSpeechRecognizer({
  language: "de-DE",
  policy: "local-only"
});
```

This is the default policy. If the required native local-processing option cannot be enforced, the session fails rather than falling back to an unspecified service.

### Preferring local processing with explicit authorization

```typescript
const preferred = createSpeechRecognizer({
  language: "de-DE",
  policy: "local-preferred"
});

// From a user interaction that explicitly permits browser-default processing:
await preferred.start({ allowRemote: true });
```

The `allowRemote` flag belongs to the individual session. It is not a persistent default and does not force the browser to use a remote service. It permits the library to choose browser-default processing when local processing cannot be selected under the policy.

### Explicit browser-default processing

```typescript
const browserDefault = createSpeechRecognizer({
  language: "en-GB",
  policy: "browser-default"
});
```

This policy itself explicitly authorizes the browser's default processing behavior. An additional `allowRemote` value is not needed to select this policy. Communicate the possible use of a remote service before starting recognition. The `processing` property reports the selected mode rather than the engine's exact service implementation.

### Handling an unknown availability status

A local recognition constructor can expose the local-processing property without exposing the experimental availability function. In that case availability is `unknown`. A local attempt can still be made when the controller can enforce `processLocally`. Do not equate an unknown status with an available model, and handle any failure when the native recognition actually starts.

## Recognition quality

`SpeechRecognitionQuality` specifies the intended recognition workload. The quality setting is an experimental browser API preference, not a MediaKit recognition engine or a guarantee of accuracy.

| Quality | Intended use |
| --- | --- |
| `command` | Short commands or brief utterances. |
| `dictation` | Text entry, such as a message or document. This is the default. |
| `conversation` | Longer conversational speech. |

Use the same language and quality for availability, installation and startup. A browser may expose only command models for a language, while dictation and conversation are unavailable. Native implementations may ignore an experimental quality preference.

## Checking local language availability

```typescript
import { getSpeechLanguageAvailability } from "@stuebersystems/graffiti-media-kit";

const options = { languages: ["de-DE"], quality: "command" } as const;
const availability = await getSpeechLanguageAvailability(options);
```

Language tags are canonicalized using `Intl.getCanonicalLocales()`. At least one valid BCP 47 tag is required. The check requests local processing and does not install resources or activate the microphone.

| Status | Meaning |
| --- | --- |
| `available` | The browser reports the requested local resources as available. |
| `downloadable` | The browser reports that resources can be downloaded. |
| `downloading` | A download is in progress. |
| `unavailable` | The requested local configuration is not available. |
| `unknown` | The native availability method is missing or returns an unrecognized status. |

A native query failure rejects with a typed `MediaError` instead of returning `unknown`. Inspect its stable `code` and optional `operation` (for example `speech-language-query` or `speech-language-install`) rather than parsing native error messages. A supported local-processing flag does not imply that a specific language or quality is installed.

To compare all three qualities for one language:

```typescript
import type { SpeechRecognitionQuality } from "@stuebersystems/graffiti-media-kit";

const qualities: SpeechRecognitionQuality[] = ["command", "dictation", "conversation"];
for (const quality of qualities) {
  const status = await getSpeechLanguageAvailability({ languages: ["de-DE"], quality });
  console.log(quality, status);
}
```

Invoke experimental language checks from an explicit application action rather than during passive initialization. Native calls can fail or remain pending. The standalone availability and installation functions do not impose a deadline; the recognizer's startup deadline covers its own availability check.

## Installing local language resources

```typescript
import { installSpeechLanguages } from "@stuebersystems/graffiti-media-kit";

// From an Install button handler, after checking that the pack is downloadable.
const installed = await installSpeechLanguages(options);
if (installed) {
  const status = await getSpeechLanguageAvailability(options);
  console.log(status);
}
```

The function returns the native boolean result, or rejects if installation is unsupported or fails. It never runs automatically as part of recognition startup. The browser manages the download; a visible dialog or progress percentage is not guaranteed. The API does not expose an abort signal for the native installation.

After installation, recheck availability. Do not equate `downloadable` or even a successful installation response with a guaranteed successful recognition session.

## Language resource workflow

### Checking a selected configuration

The language and quality should be treated as a pair. A command model for `de-DE` is not evidence that a dictation model for that language is present. The following is an illustrative status table, not a browser compatibility promise:

| Language | Command | Dictation | Conversation |
| --- | --- | --- | --- |
| `de-DE` | Downloadable | Unavailable | Unavailable |

In this situation the application can offer installation for command recognition, while explaining that local dictation is not currently offered for that configuration. A different browser or platform can produce completely different results.

### Managing pending installation

Language installation is an explicit user action. The browser manages its own download and may not expose detailed progress. While a request is pending, disable duplicate installation requests in the application. A `downloading` status does not mean the requested resources are ready.

```typescript
const options = {
  languages: ["de-DE"],
  quality: "command"
} as const;

const status = await getSpeechLanguageAvailability(options);

if (status === "downloadable") {
  // Invoke this branch only in response to an explicit Install action.
  const installed = await installSpeechLanguages(options);
  if (installed) {
    console.log(await getSpeechLanguageAvailability(options));
  }
}
```

The installation promise returns a boolean. Recheck availability after installation and communicate the actual status. A failed installation should not change the application's privacy policy.

### Handling a superseded selection

If a user changes language or quality while an availability request is pending, its result may no longer correspond to the current selection. Store the requested configuration or a revision number alongside the pending operation and discard obsolete UI updates.

```typescript
let revision = 0;

async function checkLanguage(language: string, quality: SpeechRecognitionQuality) {
  const current = ++revision;
  const status = await getSpeechLanguageAvailability({
    languages: [language],
    quality
  });
  if (current === revision) {
    displayAvailability(status);
  }
}
```

`displayAvailability()` represents an application callback. This example avoids showing obsolete responses; it does not cancel the underlying native query. Standalone language functions have no abort parameter. If an application adds its own UI timeout, a native installation can still be running after that timeout.

## Starting recognition with the selected quality

```typescript
const commands = createSpeechRecognizer({
  language: "de-DE",
  quality: "command",
  policy: "local-only",
  continuous: false
});

// From a user action, after the required local resources are installed.
await commands.start();
const result = await commands.stop();
console.log(result.finalTranscript);
commands.dispose();
```

MediaKit returns text; it does not interpret commands, assign shortcuts or execute application actions. Implement command matching and authorization at the application level. Use `dictation` for text entry when supported.

## Handling missing local support

- Check whether `getMediaCapabilities().localSpeech`, `speechLanguageAvailability` and `speechLanguageInstall` are exposed.
- If a requested quality is unavailable, try another quality or language appropriate to the task. Do not silently downgrade recognition quality or change the processing policy.
- Offer an explicit browser-default option if potentially remote recognition is acceptable to the application and user.
- Handle `language-unavailable`, `unsupported`, `permission-denied`, `timeout`, `service-unavailable` and other native failures independently of the availability status.

See [Speech Recognition](Speech-Recognition) for result processing and logical session behavior and [Runtime Compatibility](Runtime-Compatibility) for feature and permission detection.

## TypeScript integration

### SpeechLanguageOptions

Configures local speech recognition language availability checks and resource installation.

The same configuration can be used to inspect whether the required language resources are available and subsequently request their installation.

| Property or method | Description |
| --- | --- |
| `languages: readonly string[]` | Language tags identifying the requested recognition languages. At least one valid BCP 47 language tag must be supplied, such as "en-US", "de-DE" or "fr-FR". Language tags are canonicalized and duplicate entries are removed before invoking the native browser API. |
| `quality?: SpeechRecognitionQuality` | Preferred recognition quality. Defaults to "dictation". Language resource requirements may depend on the requested quality and the capabilities of the native recognition engine. |

```typescript
type SpeechLanguageAvailability = "available" | "downloadable" | "downloading" | "unavailable" | "unknown";

type SpeechRecognitionQuality = "command" | "dictation" | "conversation";

type SpeechProcessingPolicy = "local-only" | "local-preferred" | "browser-default";
```

### Defining a language configuration

```typescript
import type {
  SpeechLanguageOptions,
  SpeechRecognitionDefaults
} from "@stuebersystems/graffiti-media-kit";

const languageOptions: SpeechLanguageOptions = {
  languages: ["de-DE"],
  quality: "command"
};

const defaults: SpeechRecognitionDefaults = {
  language: "de-DE",
  quality: "command",
  policy: "local-only",
  continuous: false
};
```

The availability helper accepts a list of languages, whereas an individual recognition session selects a single language. Use consistent language and quality settings across the two operations.

## Choosing an appropriate speech configuration

| Requirement | Recommended configuration |
| --- | --- |
| On-device processing is mandatory | `local-only` |
| Local is preferred, but a user may explicitly authorize fallback | `local-preferred` and per-session `allowRemote` |
| Application explicitly accepts browser-managed processing | `browser-default` |
| Short commands | `quality: "command"` when supported |
| Document or message dictation | `quality: "dictation"` when supported |
| Conversational input | `quality: "conversation"` when supported |

These choices are independent of result handling. The library returns recognition text; command matching, editor updates and application permissions remain outside MediaKit.
