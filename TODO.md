# TODO: jmediasoup roadmap

Goal: a Java client for [mediasoup](https://mediasoup.org) with the features of [pymediasoup](https://github.com/Huddle01/pymediasoup), using [mediasoup-client](https://github.com/versatica/mediasoup-client) as the reference where pymediasoup falls short. "Parity" means the same public API, but working where pymediasoup only has stubs because of aiortc.

> **Living document.** Change it when the implementation shows that something here is wrong. The history of the done tasks is in git; this file keeps what is left, the decisions and the findings that the code still relies on. IDs such as `8.2.13` are those of the original plan, kept because the code and `CLAUDE.md` cite them.

## Status

| Phase | Content | Status |
|---|---|---|
| 0 | Project, webrtc-java spike, server image, decisions, CI | Done, except `0.4.9` |
| 1 | Errors, events, models and JSON | Done |
| 2 | ORTC and RTP capabilities, h264-profile-level-id | Done |
| 3 | sdp-transform port, `RemoteSdp` and media sections | Done |
| 4 | `Device`, transports, producers and consumers with `FakeHandler` | Done |
| 5, 6 | `WebRtcJavaHandler`: receiving and sending | Done |
| 7 | MVP: integration tests, loopback E2E, publication | Done, `0.1.0` |
| 8 | Pause and resume, `replaceTrack`, `trackended`, RTP probator | Done, `0.1.0` |
| 9 | Data channels | Done, `0.2.0` |
| 10 | Stats, `restartIce`, `updateIceServers`, TURN | Done, `0.1.0` |
| 11 | Codec options, simulcast, SVC, live layer control | Done, `0.3.0` and `0.4.0` (SVC); `11.4.6` pending |
| 12 | Media utilities (optional) | Not started |
| 13 | Documentation, multiplatform CI, `1.0.0` | Partly done |
| 14 | Beyond pymediasoup (optional) | Partly done |

Releases: `0.1.0` (MVP, with Phases 8 and 10), `0.2.0` (Phase 9), `0.3.0` (Phase 11 without SVC), `0.4.0` (SVC), `0.4.1` (native leak fix, `13.2.5`), `0.5.0` (webrtc-java 1.0.2), `0.5.1` (jackson-annotations 2.23). Each is a GitHub release whose tag publishes to Maven Central.

## Pending

Towards `1.0.0`:

- [ ] `0.4.9` Validate the UDP networking of the server image on macOS and Windows, with a port range and `announcedAddress`. Not possible on the GitHub runners (`13.2.3`); it needs a machine of each with Docker.
- [ ] `11.4.6` Report to webrtc-java that, on Linux and Windows, an `x-google-*` parameter in the remote description drops the scalability mode (`11.4.5`). Once a version fixes it, remove the change of the VP9 codec in `MediasoupServer` and the `L1T1` check of `WebRtcJavaSendTest.aSingleEncodingKeepsItsScalabilityMode`.
- [ ] `13.2.4` Test a recent mediasoup version besides the 3.19.14 of the image, building the official demo or with another image.
- [ ] `13.2.6` Consider Gradle variants by OS and CPU so that the natives are picked by themselves (`0.5.7`).
- [ ] `13.2.8` Link the Javadoc of the webrtc-java version of the catalog again. javadoc.io had not indexed 1.0.1 and 1.0.2 at the upgrade, so the `javadoc` task links the 1.0.0 Javadoc, whose API is the same for the types the public API uses.
- [ ] `13.3.2` Publish `1.0.0`. From then on, strict SemVer.

Optional:

- [ ] `12.1` Media utilities, as those pymediasoup takes from `aiortc.contrib.media`: `MediaBlackhole`, a `MediaRecorder` (WAV, and video in a format to decide) and a `MediaPlayer` (audio and video from a file). Video needs a heavy dependency such as FFmpeg, so they probably go in a separate artifact, published in a minor version. Neither mediasoup-client nor libmediasoupclient has them, and webrtc-java already gives the capture of the camera, microphone and screen.
- [ ] `14.1.5` `Transport.getDataChannelMaxMessageSize`. webrtc-java does not expose the SCTP transport, so the handler gives `null`.
- [ ] `14.1.6` The `onRtpSender` and `onRtpReceiver` callbacks of `ProducerOptions` and `ConsumerOptions`: decide how they run with the transport queue.
- [ ] `14.1.7` Compare with mediasoup-client from time to time to spot new features.

Maintenance:

- The GPG primary key and its signing subkey (`7.4.9`) expire on 2028-11-06: extend both and publish the key again before then, and replace the RSA-2048 primary key with a stronger one before 2030.

## Decisions

Follow them, and ask before departing from one.

**Project**

- Coordinates `io.github.hectorespert:jmediasoup`, root package `io.github.hectorespert.jmediasoup`, a single subproject and artifact, `jmediasoup`. License Apache-2.0; the ported code is MIT (pymediasoup, sdp-transform) and ISC (mediasoup-client, h264-profile-level-id), with their notices in `NOTICE`, and `LICENSE` and `NOTICE` go in every jar.
- Java 21 as the minimum, for pattern matching in `switch`, `SequencedMap` and virtual threads.
- WebRTC stack: `dev.onvoid.webrtc:webrtc-java` (`0.3`). Server: mediasoup v3; the tests run the demo image of `0.4`.
- Versions: SemVer, computed from git by axion-release: an `X.Y.Z` tag, without prefix, gives `X.Y.Z`, any other commit the next minor version with `-SNAPSHOT`, and a tag that is not SemVer fails the build. A minor version per closed phase, patches for fixes, `1.0.0` with Phase 13; in `0.x` a minor version can break the API. Releases are only published from CI, when a GitHub release is published (not a pre-release).

**API**

- Asynchronous API with `CompletableFuture`; whoever prefers blocking calls `.join()` on a virtual thread.
- Two transport types, `SendTransport` and `RecvTransport`, extending a sealed `Transport`, so that `produce` only exists on the send one and `consume` on the receive one. The signaling handlers are required arguments: `createSendTransport(options, connect, produce)`, with an overload that adds `produceData`, and `createRecvTransport(options, connect)`.
- `ConnectHandler`, `ProduceHandler` and `ProduceDataHandler` return a `CompletionStage` (with a request record for the last two). If one throws, returns `null` or fails, the operation fails with `MediasoupClientException` and the original cause. jmediasoup sets no timeout.
- The other events are typed listeners: `onXxx(Consumer<T>)` or `onXxx(Runnable)`, returning an idempotent `Subscription`. Once `close()` returns the listener receives nothing else; a listener added during a delivery starts with the next event; an exception in a listener is logged at ERROR and the others are still notified. The events that `close()` causes are delivered afterwards, on the transport executor.
- Exceptions: a checked base, `MediasoupClientException`, with `UnsupportedException` and `InvalidStateException`. In a future it arrives as the cause. An invalid argument throws `IllegalArgumentException`, a missing required one `NullPointerException`; the generic errors of the originals throw the base, and a codec that cannot be sent, `UnsupportedException`.
- The public API uses the webrtc-java types (`MediaStreamTrack`, `RTCRtpSender`, `RTCStatsReport`...), as pymediasoup uses the aiortc ones. Only the data channel has its own abstraction, `handler.DataChannel`. Sender and receiver are `@Nullable`, `null` with `FakeHandler`. This leaves Android out.
- The handler contract is the one of mediasoup-client 3.26, in the `handler` package: a `HandlerFactory` gives the native capabilities by direction and creates handlers, which report to the transport through a `HandlerListener`. `WebRtcJavaHandler.createFactory(peerConnectionFactory)` uses a factory of the application, which stays the application's; `createFactory()` creates its own with `HeadlessAudioDeviceModule` and closes it with the handler factory.
- Capabilities follow mediasoup-client 3.26: separate extended capabilities for sending and receiving, `preferLocalCodecsOrder` as an overload of `load`, and `canSend`/`canReceive` on the send and receive capabilities.
- `appData` is an immutable `Map<String, Object>` that allows `null` values, without a setter.
- The library never releases a track, whatever `stopTracks` says (`8.2.13`).

**Models and JSON**

- Models are validated, immutable `record`s in `rtp`, `sctp` and `transport`. What is optional is `null`, without the pydantic defaults; absent lists and maps are empty. The constructor validates the required fields, ranges and formats; rules across fields go in ORTC, except contradictions within one record (reliability of `SctpStreamParameters`). Records with four or more optional fields that the user builds have a hand-written builder.
- The producer and consumer options live in the root package; those that are not serialized use `boolean` flags with the defaults of the original in the builder. `IceServer` is our own record, because ICE servers often arrive as JSON and `RTCIceServer` is mutable.
- Closed text types are enums with their JSON value. An unknown value fails on read.
- Codec `parameters` are a `Map<String, Object>` that keeps the order and the JSON type of each value; ORTC compares them with `internal.ParameterValues`, so `100`, `100L` and `"100"` are equal. `RtpCodec` is a sealed interface over `RtpCodecCapability` and `RtpCodecParameters`.
- No JSON at runtime: the records carry Jackson annotations and the user converts with their own `ObjectMapper`, from Jackson 2 or 3.

**Internals**

- Each transport runs all the user code (listeners and handlers) on its own `SerialExecutor`, over shared virtual threads: never on a native thread or the caller's, never two at once, and it can block without stopping the factory. Blocking a native callback stops the whole `PeerConnectionFactory` (`0.3`), so the webrtc-java callbacks complete their futures on a virtual thread. Operations go through an `OperationQueue`, like the `AwaitQueue` of mediasoup-client, which rejects the pending ones with `InvalidStateException` on close; handler events do not wait for it. `ReentrantLock` instead of `synchronized`, so as not to pin virtual threads on Java 21.
- ORTC and SDP follow mediasoup-client where it differs from pymediasoup, as it has the current algorithm; the API is still the one of pymediasoup. Plan B is excluded.
- Our own ports of sdp-transform 3.0.0 (`internal.sdptransform`) and h264-profile-level-id 2.3.3 (`internal.h264`): there is no usable Java alternative. The parsed SDP is a tree of mutable maps and lists, like the sdp-transform object.
- JPMS from the start: `module-info.java` exports only the public packages, all `@NullMarked` (JSpecify); internal packages go under `internal` and are not exported. The unit tests run inside the module (whitebox) with `org.gradlex.java-module-testing`; the integration tests run on the classpath, as most applications use the library, and because Testcontainers is not modular.
- Dependencies: webrtc-java, `jackson-annotations` and JSpecify as `api`; SLF4J 2 as `implementation`; `jackson-databind` only in tests. The user declares the webrtc-java natives (`0.5.7`).
- `FakeHandler` is a port of the one of mediasoup-client and lives only in the tests, as in pymediasoup.

## Reference notes

### `0.3` webrtc-java spike

Run with webrtc-java 0.20.0 on Linux x86_64, without a display or an audio server; the SDPs it produced are in `src/test/resources/sdp/webrtc-java-0.20.0/`.

- `HeadlessAudioDeviceModule` is required: `new PeerConnectionFactory()` fails without an audio system.
- Signaling, ICE, connection, data channel and stats callbacks arrive on a single thread per factory, the sinks on another one. **Blocking in a callback stops the whole factory**, synchronous getters included.
- `MediaStreamTrack` can be subclassed without natives, so tests fake it; `AudioTrack`, `VideoTrack`, `RTCRtpSender`, `RTCRtpReceiver`, `RTCRtpTransceiver`, `RTCDataChannel` and `RTCPeerConnection` cannot be built without them.
- `MediaStreamTrack` has no `stop()`. Stopping a transceiver and renegotiating ends the remote track; the local one stays `LIVE`, also after `source.dispose()`.
- The native capabilities do not depend on the tracks: an offer with transceivers without a track gives the same ones.
- A reliable `negotiated` data channel returns `getMaxRetransmits() == 0`, not `-1`.
- Natives exist for Linux (x86_64, aarch64, aarch32, glibc only, with the X11, `libgbm` and `libdrm` libraries), macOS (x86_64, aarch64) and Windows (x86_64, aarch64).

### `0.4` mediasoup server image

`docker.io/mmahdisonic/mediasoup-demo@sha256:2e60f70cf77ed9ac8b3ef2adfcdb9df6666412c6c543831d5d97bdc37609c8c2`: the official demo with mediasoup 3.19.14 (ISC). Its `src/` matches `versatica/mediasoup-demo@e6bbe34` but for an added `isValidPort`, and the worker has the SHA-256 of the official release. There is no official image; the other community images had no sources or documentation, or old versions (`mirotalk/sfu`, AGPL-3.0, is the alternative if a recent version is needed). The public demo `v3demo.mediasoup.org` is not an option: it rejects other origins.

- Signaling is protoo over WebSocket; the REST API only creates `PlainTransport`s, used by the ffmpeg broadcaster. The first WebSocket connection creates the room. Both require `Origin: http://localhost:4443`. `createWebRtcTransport` takes the direction in `appData.direction` (`producer` or `consumer`).
- `0.4.8`: on Linux it runs on the host network. The WebRTC transports use a `WebRtcServer` with a fixed port per worker, which `MEDIASOUP_MIN_PORT` and `MEDIASOUP_MAX_PORT` do not affect, so `MediasoupServer` rewrites the config to run one worker on `24444` and the plain transports on `20000`–`20999`, out of the ephemeral range of Linux.
- `0.4.9`: macOS and Windows are not validated (see Pending).
- Risks: a personal account publishes it and could delete it, and it validates only mediasoup 3.19.14 (`13.2.4`).

### `0.5.7` Natives

The user declares the natives of each platform, with the classifier, as the README explains for Gradle and Maven. On the module path the natives are an automatic module that nothing requires, so they need `--add-modules webrtc.<os>.<arch>`. The build picks the classifier of the tests from `os.name` and `os.arch`.

### `8.2.13` Stopping tracks

The library never releases a track: the application created it with its `PeerConnectionFactory`, may use it elsewhere, and releases it. `stopTracks` stays in the options for parity, documented as having no effect. A second `dispose()`, or any method after it, throws `NullPointerException`, and `dispose()` on a track that a sender still holds throws `java.lang.Error` ("Native object was not deleted"). The remote tracks of the consumers are not released either: their receivers own them.

### `11.4.5` Scalability mode on Linux and Windows

There the default encoder factory of webrtc-java drops the scalability mode of the encodings to `L1T1` when the answer has an `x-google-*` parameter for the codec, and `setParameters` does not undo it; on macOS, whose encoder factory is another one, the mode is kept. So `MediasoupServer` removes `x-google-start-bitrate` from the VP9 codec of the demo router; the other codecs keep it, as without it simulcast takes 15 s to send its highest stream. Still true with webrtc-java 1.0.2.

### `13.2` Multiplatform CI

- `13.2.2`: the `build` workflow runs the unit tests, which load the natives, on Linux, macOS and Windows, on x86_64 and aarch64. `linux-aarch32` has no runner and is untested.
- `13.2.3`: the integration tests only run on Linux x86_64: the demo image is amd64 only, the macOS runners have no Docker and the Windows ones only Windows containers.
- `13.2.5`: webrtc-java gives a new wrapper, with its own native reference, on each `getSender()`, `getReceiver()` and `getTransceivers()`, which only `dispose()` releases. The handler keeps those of each transceiver and disposes them when sending or receiving stops or the handler closes, so the `rtpSender`, `rtpReceiver` and track of a closed producer or consumer cannot be used. `WebRtcJavaLeakTest` checks it in every build; with `-PleakTestIterations=500` it reports the resident memory on Linux.

### `7.4.9` Release and CI setup

- `release.yml` runs when a GitHub release is published (not a pre-release), checks that axion computes the version of the tag, runs the whole build, integration tests included, and uploads to the Central Portal with nmcp, which publishes automatically once the portal validates it.
- The `maven-central` environment, limited to tags `*.*.*`, holds `MAVEN_GPG_PRIVATE_KEY` (only the signing subkey `760AEDF52AD0B0F3`, RSA-4096, with its own passphrase), `MAVEN_GPG_KEY_ID` (`2AD0B0F3`), `MAVEN_GPG_PASSPHRASE`, and `OSSRH_USERNAME` and `OSSRH_PASSWORD` (the portal token). The key is on keyserver.ubuntu.com.
- The assistant's token cannot write workflows, so changes to `.github/workflows/` are made or merged from the web UI, Dependabot's Actions PRs included.
- Dependabot checks the catalog, the Gradle plugins and the Actions monthly, with a 14-day cooldown. Its wrapper updates leave `gradlew.bat` with CRLF in the index, which `git add --renormalize gradlew.bat` fixes.

## Parity

Every public method, property and event of the pymediasoup classes (`Device`, `Transport`, `Producer`, `Consumer`, `DataProducer`, `DataConsumer`, the handler), and every function of `ortc.py` and `handlers/sdp`, is ported, except:

- `DataConsumer.binaryType`: dropped, as `DataChannelMessage` gives bytes, a buffer or text and says whether it is binary.
- `addLegacySimulcast` and the VP9 branch of the aiortc `send`: not needed, since libwebrtc encodes simulcast and SVC from `sendEncodings`, as in mediasoup-client's `Chrome111`.
- Plan B (`planBReceive`, `planBStopReceiving`): excluded.

From mediasoup-client, besides: `Device.load` with `preferLocalCodecsOrder`, `recvRtpCapabilities` and `sendRtpCapabilities`; `Transport.iceGatheringState` with the `icegatheringstatechange` and `icecandidateerror` events; consumers created, closed, paused and resumed in batches; `ProducerOptions.streamId` and `ConsumerOptions.streamId`; `ProducerCodecOptions.opusNack`; simulcast with `rid` and `L1Tn`, SVC with a native `scalabilityMode`, and `muxMediaSectionSimulcast`. Missing: `getDataChannelMaxMessageSize` (`14.1.5`) and `onRtpSender`/`onRtpReceiver` (`14.1.6`).

| pymediasoup dependency | Equivalent |
|---|---|
| `aiortc` | webrtc-java |
| `pydantic` | Validated `record`s with Jackson annotations |
| `pyee` | Typed listeners |
| `sdp-transform` | Internal port |
| `h264-profile-level-id` | Internal port |
