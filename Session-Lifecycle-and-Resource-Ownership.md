Graffiti.MediaKit controllers manage native browser resources, not UI components. Create a controller, subscribe to its events when needed, start a session, and dispose the controller when its owning component is destroyed. No camera, microphone or speech service is activated by importing the package or creating a controller.

## Session states

`idle` is ready for another session, `starting` covers asynchronous startup, `active` indicates a started session, and `stopping` covers native recording or recognition finalization. Only audio recording uses `paused`. `disposed` is terminal. A second `start()` while another session is running rejects with `invalid-state`.

Calling `stop()` during initial startup cancels the session: the pending `start()` rejects with `cancelled`. For the recorder and recognizer the pending `stop()` also rejects with `cancelled`, because no completed result is available. Camera and audio monitoring stop without a result. Normal user cancellation does not emit a technical error event. Speech recognition with opt-in restarts also uses `starting` between native sessions. Stopping during a restart delay or subsequent startup completes the logical session successfully with confirmed text; cancellation discards it. See [speech recognition](Speech-Recognition) for details.

Recording and recognition finalization are asynchronous. Repeated `stop()` during finalization returns the same promise. Successful completion is accessible through the `result` property and through the `recording` or `end` event, including automatic completion. On failure, a session returns to `idle`; stale events from terminated sessions are ignored. Recording and speech controllers also expose the latest accepted session’s `completion` promise. Callers must still handle rejected promises for explicitly invoked operations. An error event reports session-level failures; validation errors raised before a session begins and invalid lifecycle calls reject or throw directly.

## Lifecycle events and subscriptions

The common `MediaSessionEvent` union contains state transitions and normalized asynchronous errors. Individual controllers extend this contract with capability-specific events.

```typescript
type MediaSessionState = "idle" | "starting" | "active" | "paused" | "stopping" | "disposed";

type MediaSessionEvent =
  | { type: "state"; state: MediaSessionState }
  | { type: "error"; error: MediaError };

type MediaSubscription<T> = (listener: (event: T) => void) => () => void;
```

### Subscribing to state changes

```typescript
const unsubscribe = camera.subscribe(event => {
  if (event.type === "state") {
    console.log(event.state);
  } else if (event.type === "error") {
    console.log(event.error.code);
  }
});

// Component teardown
unsubscribe();
```

Subscribing does not start a session, and unsubscribing does not stop it. Read the current `state` when connecting a new user interface, rather than expecting the subscription to replay the current value automatically.

### Synchronous event delivery

Listeners are invoked synchronously when controller events are delivered. A listener can request cancellation, stop or disposal during a notification. Controllers protect against obsolete native events affecting a newer session. Applications should also avoid assuming that the state is unchanged after invoking their own callbacks.

The library isolates exceptions thrown by event listeners and reports them through the environment's error-reporting mechanism. A failing application listener does not itself become a media-session failure. Nested event delivery is queued so that earlier notifications can finish before later notifications are delivered.

### State-driven controls

| State | Typical application behavior |
| --- | --- |
| `idle` | Enable a new Start action |
| `starting` | Show initialization feedback and allow cancellation |
| `active` | Show the active operation and appropriate Stop action |
| `paused` | Offer Resume or Stop for an audio recorder |
| `stopping` | Show finalization feedback and prevent another start |
| `disposed` | Permanently disconnect the controller from the interface |

The states are common across controllers; not every controller uses every state. For instance, an audio monitor can have an interrupted native context while the logical session remains active.

## Operational health

All four session controllers (`CameraController`, `AudioRecorder`, `AudioLevelMonitor` and `SpeechRecognizer`) implement the shared `MediaHealthObservable` contract. Lifecycle state describes the session's progress; health describes observed operation. An active session may be interrupted or degraded, and diagnostic failure information can remain after cleanup.

```typescript
type MediaHealth = "unknown" | "healthy" | "degraded" | "interrupted" | "failed";

interface MediaHealthSnapshot {
  readonly status: MediaHealth;
  readonly reason?: MediaHealthReason;
}

interface MediaHealthObservable {
  readonly health: MediaHealthSnapshot;
  subscribeHealth(listener: (health: MediaHealthSnapshot) => void): () => void;
}
```

| Status | Meaning |
| --- | --- |
| `unknown` | No current positive or negative operational evidence; for example, before startup or between recognition engines. |
| `healthy` | The controller's available operational evidence is positive. |
| `degraded` | Processing or encoded data delivery is not currently confirmed. |
| `interrupted` | A relevant track or audio context is temporarily interrupted. |
| `failed` | A session failure or a resource release failure was observed. |

`MediaHealthReason` is one of `track-muted`, `context-suspended`, `context-interrupted`, `processing-waiting`, `native-restart`, `session-failed` or `resource-release-failed`. Reasons describe observations, not inferred operating system causes.

```typescript
// camera is an existing CameraController.
console.log(camera.health);
const unsubscribeHealth = camera.subscribeHealth(health => {
  console.log(health.status, health.reason);
});
// During component teardown:
unsubscribeHealth();
```

Snapshots are immutable. Subscriptions report subsequent changes only, and identical status/reason combinations are not repeated. Read `health` for the current snapshot. Dispose the controller or unsubscribe when the view is destroyed. Health is not a guarantee of audible sound, camera frame delivery, transcript quality or successful finalization; use operation-specific results and runtime probes as additional evidence.

## Startup and finalization deadlines

All four controllers accept `startupTimeoutMs` in their factory defaults or start options. The default is 60,000 milliseconds. This covers the complete asynchronous startup, including permission requests, Web Audio resume, and speech recognition language availability checks. Audio recording and speech recognition also accept `stopTimeoutMs`, defaulting to 10,000 milliseconds. Both options must be positive finite values within the native timer range (at most 2,147,483,647 milliseconds).

```typescript
const recorder = createAudioRecorder();
await recorder.start({ startupTimeoutMs: 30_000, stopTimeoutMs: 5_000 });
const recording = await recorder.stop();
recorder.dispose();
```

A deadline normally rejects with `MediaError` and code `timeout` (a confirmed foreground audio processing stall uses `processing-stalled`), detaches listeners, clears timers and releases owned tracks. The browser's own permission prompt or language lookup may remain pending: these native APIs do not expose a cancellation operation. If permission is granted later, the late acquired stream is released instead of being assigned to a newer session. Deadlines are subject to browser timer throttling and do not provide real-time guarantees.

## Session cancellation

All controllers accept an optional `AbortSignal` in `start()`. The signal remains linked until the session terminates. Aborting cancels the session (including startup or finalization) without emitting a technical error event; recording and speech completion reject with `cancelled`. A pre-aborted signal rejects before activating hardware. Borrowed streams are not stopped. The listener is detached during cleanup. See [controller configuration](Configured-Controllers) for default precedence, per-session authorization and completion semantics.

## Successful completion and failure

### Startup promises

A startup promise confirms that an operation has initialized successfully. For an audio recorder it does not represent the final recording. For a speech recognizer it does not represent the completed transcript.

A controller can accept a session, create a completion promise and then fail during native startup. Handle the startup promise and any captured completion promise rather than treating a state event as the only source of error information.

### Session-specific completion

```typescript
await recorder.start();
const completion = recorder.completion!;

// Stop action at a later point in the session
const stopped = recorder.stop();
console.log(stopped === completion);
// true
```

The controller's completion promise belongs to the accepted session. Concurrent calls to stop a running or finalizing result-producing session observe that same promise. Successful completion is not inferred merely from a native inactive state; final result processing must finish as well.

### Cancellation versus failure

Expected cancellation differs from a technical failure. A cancelled audio recording or speech session discards its pending result and rejects its completion promise. A native device failure or timeout may emit an error event and reject the associated promises. Native picker cancellation has a separate contract and returns an empty selection instead.

```typescript
import { isMediaCancellation } from "@stuebersystems/graffiti-media-kit";

try {
  await recorder.stop();
} catch (error) {
  if (!isMediaCancellation(error)) {
    console.error(error);
  }
}
```

The cancellation helper recognizes the library's typed cancellation error. It does not treat every native exception with the name `AbortError` as intentional application cancellation.

## Media stream ownership

Camera controllers own the tracks they acquire. Audio recorders and level monitors own their internally acquired tracks, but **borrow** streams supplied in their start options. They never stop borrowed tracks. The recorder requires an audio-only stream containing exactly one live audio track. The monitor requires exactly one live audio track and ignores video tracks. The camera requires exactly one live video track. A missing or ended track yields `device-unavailable`; multiple relevant tracks yield `invalid-options`.

Do not change the relevant track membership during a session. Stop and restart with the new stream or selected device instead. If the track is removed, replaced, ended, or additional relevant tracks are added, the library detects the invalidated session through native `ended` events and a bounded polling interval (100 milliseconds, subject to browser scheduling). This also detects direct calls to `MediaStreamTrack.stop()`, which do not emit `ended`.

Camera and monitoring sessions return to idle with `device-unavailable`. Recording attempts to finalize with reason `stream-ended`; if the browser reports an error, fails to finalize or produces no data, completion fails instead. A recording only succeeds when it contains nonempty data. This does not guarantee that the browser's output is decodable or contains audible speech.

Only tracks originally acquired by a controller are stopped by its cleanup. Tracks later added by application code remain the application's responsibility. Preview elements and object URLs are also the application's responsibility. Stop or dispose a level monitor when no longer needed, even if its stream belongs to a recorder.

## Suspended and interrupted audio contexts

The monitor calls `AudioContext.resume()` before awaiting microphone permission, preserving the original user activation where the browser permits it. A blocked or stalled startup cannot remain pending indefinitely. If a browser interrupts an active audio context, the monitor stops emitting samples and clears its `level` value until the context is running again. The session itself remains active during a temporary interruption. The monitor automatically attempts recovery on eligible trusted document clicks and non-repeated key presses; synthetic events do not activate recovery. Listen for `context-state` events or inspect `contextState` to update a UI. An unexpected closed context ends the session.

```typescript
const monitor = createAudioLevelMonitor();
monitor.subscribe((event) => {
  if (event.type === "context-state") console.log(event.state);
});
// Call start directly from a user gesture.
await monitor.start({ startupTimeoutMs: 30_000 });
// In a separate user-triggered Resume action, if needed:
await monitor.resume();
// During component teardown:
await monitor.dispose();
```

`resume()` can be called during startup or while active. Concurrent activation requests share a bounded pending activation and its deadline. The monitor checks actual running state and processing clock advancement, rather than relying on a resolved native resume promise. Explicit resumption can reject if activation or processing cannot be confirmed. Automatic retries are best-effort and do not extend the startup deadline. An active but interrupted session may be retried or stopped explicitly. A foreground processing stall clears the level and can terminate the monitoring session with `processing-stalled`. Suspension, hidden documents and long scheduling gaps do not by themselves establish a runtime stall. Monitor cleanup disconnects nodes, releases owned tracks and attempts to close its owned audio context; waiting for native close is bounded to 10 seconds. Native close failures cannot be forced to succeed; late failures do not emit stale error events into a subsequent session.

## Speech recognition results and privacy

Live result snapshots contain both `finalTranscript` and `interimTranscript`. Interim text can change or disappear. Completed results returned by `stop()` or an `end` event contain only confirmed final segments, with an empty interim transcript. Technical failures discard interim text but preserve already finalized text in the result snapshot; cancellation discards all text. Treat `no-speech` and `network-error` as distinct native recognition failures. No editor insertion is performed by this library.

The default processing policy remains `local-only`. Local-preferred recognition may fall back to remote processing only when explicitly authorized by the caller. Neither timeout, cancellation nor any recovery behavior silently changes the processing policy. Browser-default recognition may send audio to the browser's chosen speech service. Language pack installation is always explicit.

## Native browser references

- [MediaStreamTrack ended event](https://developer.mozilla.org/en-US/docs/Web/API/MediaStreamTrack/ended_event)
- [AudioContext state](https://developer.mozilla.org/en-US/docs/Web/API/BaseAudioContext/state)
- [AudioContext resume](https://developer.mozilla.org/en-US/docs/Web/API/AudioContext/resume)
- [SpeechRecognition results](https://developer.mozilla.org/en-US/docs/Web/API/SpeechRecognitionEvent/results)

Automated tests simulate browser events and verify lifecycle contracts. Physical-device permission prompts, actual audio interruption, media encoders, native recognition and language packs still require real-device verification.

## Resource lifetime in applications

### Owning and borrowing

| Resource | Owner | Cleanup |
| --- | --- | --- |
| Camera stream acquired by the camera controller | Controller | Stop original owned tracks on termination |
| Microphone stream acquired by a recorder or monitor | Controller | Stop original owned tracks on termination |
| Stream supplied to a recorder or monitor | Application or another controller | Owner releases its tracks |
| Audio context created for monitoring | Monitor | Disconnect nodes and attempt context closure |
| Existing video preview element | Application | Clear `srcObject` and remove the element when appropriate |
| Temporary native file input | Picker helper | Detach listeners and remove the input |
| Application-owned file input | Application | Unbind listener and manage DOM element |
| Object URL created for preview or playback | Application | Revoke when no longer used |

Ownership does not transfer merely because a reference is passed to a controller. A borrowed stream should not be released by its consumer. Conversely, a caller-owned direct stream must be released by the caller when it is no longer needed.

### Component teardown

```typescript
const cancellation = new AbortController();
const recorder = createAudioRecorder();
const unsubscribe = recorder.subscribe(updateRecordingState);

// Record action
await recorder.start({ signal: cancellation.signal });

// Permanent component teardown
cancellation.abort();
unsubscribe();
recorder.dispose();
```

The application owns the cancellation controller and its subscription. Aborting and disposing are compatible cleanup operations. The recorder does not own application-created object URLs or external UI callbacks.

### Native operations that outlive a session

An underlying permission request, native still exposure or audio decoding operation can continue after its enclosing operation has timed out or been cancelled. The library guards the accepted session so obsolete results cannot become the resources or result of a later session. A late-acquired owned stream is stopped. Late decoded bitmaps are closed where appropriate.

These safeguards cannot force a browser permission dialog to close or force a native service to terminate immediately. A bounded promise limits the application's wait for a result, not every internal native resource allocation.

## Timing considerations

JavaScript timers can be delayed by busy main threads, inactive tabs and operating system suspension. A configured deadline is evaluated when the application is able to run its timer callback. Recording durations and recognition restart budgets use elapsed time rather than counting a fixed number of timer ticks. Do not advertise a timer-based client-side limit as a hard real-time enforcement mechanism.

## Verifying application lifecycle behavior

Test normal completion, explicit cancellation, disposal during startup, repeated starts after termination, late native responses, and loss of the underlying device. Test ownership separately by verifying that borrowed tracks remain live when the consumer ends. A fake device can verify state transitions and cleanup, but only real devices can establish actual hardware and permission behavior.
