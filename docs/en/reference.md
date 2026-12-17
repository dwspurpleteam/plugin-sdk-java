# Events, media and commands

[Contents](../../README.en.md) · [Русский](../ru/reference.md)

The [manifest](register.md) grants permissions under `backend`. SDK filters narrow the selection. Publish and activate a new version to change permissions

## Events

Use `subscribeEvents(callId, filter, listener)` with `EventFilter.all()` or `EventFilter.of("participant.joined", "participant.left")`. For the latter, list both events in `events.available-event-types`. Chain `.withParticipant(identity)` to select one participant

`CallEvent` exposes `id()`, `type()`, `occurredAt()`, `callId()`, `roomName()`, `participantId()`, `trackId()` and `source()`. In Meet, `callId` is the LiveKit room SID. Use the value from the activation request

## Media

For audio add `"media": {"input": ["AUDIO"]}` to `backend`. Use the LiveKit room name from `event.roomName()` when available. The display name may differ

```java
var audio = client.subscribeMedia(callId, roomName, pluginsdk.MediaFilter.audio(),
    packet -> System.out.println(packet.track().mimeType() + " " + packet.sequenceNumber()));
```

Use `MediaFilter.video()` for video or `all()` for all kinds. Narrow the stream with `withTrack` and `withParticipant`. Read the full packet with `rtp()` or its payload with `payload()`. Use the codec details from `track()` to decode it

## Commands

List the required names in `backend.actions`. Pass the current activation UUID and the recipient's LiveKit identity. Each example stands alone

```java
client.sendEvent(callId, activationId, "subtitle.updated", java.util.List.of(identity), "Hello");
client.muteMicrophone(callId, activationId, identity);
client.removeParticipant(callId, activationId, identity);
client.updateParticipantPermissions(callId, activationId, identity,
    java.util.Map.of("canPublish", false));
```

In order the actions are `subtitle.updated`, `microphone.mute`, `participant.remove` and `participant.permissions.update`. Custom events take a nonempty recipient list and a string payload. Success confirms dispatch to LiveKit. Check client handling separately

Set one or more of `canPublish`, `canSubscribe`, `canPublishData` and `canUpdateMetadata`. Other permissions stay unchanged. Removed participants can rejoin with a valid token

## Troubleshooting

Inspect `ActionException.code()` on command failure. If access is denied, check the selected version's permissions and ensure the call ID, UUID and secret belong to the same activation. Check proxy support for gRPC and HTTP/2 if the connection fails. Use `.plaintext()` only for an internal endpoint without TLS on a trusted network

On `UNAVAILABLE` the client calls `onDisconnected` and retries. Monitor `onConnected`, `onFailed` and `subscription.completion()`. Completion yields `CLOSED` or `REMOTE_COMPLETED`, or fails with an exception. Calling `client.close()` closes all its subscriptions

---

[Quick start](start.md) · [Registration](register.md) · **Reference**
