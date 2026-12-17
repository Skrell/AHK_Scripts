# AM and CA architecture decisions

Reviewed at commit `b41ef3b`, with AM `0.2.0-rc.7` and CA `3.10.0-rc.5`. The review covered source, relevant Git changes, and regression test code. The alternatives are design options. No apps or tests were run.

## 1. Give each pipeline its own sample worker and share GLib control workers

- **Decision.** Each analysis pipeline owns a queue and thread for processing copied audio buffers. AM assigns pipelines round-robin to a separate pool of GLib workers, four by default. Each GLib worker runs one event loop for its assigned pipelines’ GStreamer bus messages and REST control operations.
- **Benefit.** If pipeline A has many buffers waiting for analysis, pipeline B’s buffers still go to B’s own worker. AM can add pipelines without adding a GLib event loop for each one.
- **Risk.** A long callback can delay other pipelines assigned to the same GLib loop. REST can return `504` after five seconds while a command is still queued or running. If a client retries `clearLive`, both clears can run.
- **Alternative.** Give each pipeline its own GLib loop as well as its own sample worker. A long callback on A’s loop would no longer directly delay B’s callbacks. Every pipeline would add another control thread to start, schedule, and shut down. CPU and memory would still be shared.

## 2. Separate measurement calculations from analyzer behavior and share values during buffer processing

- **Decision.** Where an analyzer has a separate backend, the backend calculates measurements and can own state needed for those calculations. The analyzer handles publication, summaries, and fault logic as applicable. `MetricsHub` calls matching subscribers on the publishing thread before the publish call returns.
- **Benefit.** In the adaptive silence path, `NoiseFloorAnalyzer` runs before `CutterFeedAnalyzer`. If it publishes a new threshold, the cutter feed receives and caches it **before its handler runs for that same appsink buffer**. It can update the GStreamer cutter during that callback. The cutter sits upstream of the appsink, so the audio that triggered the callback has already passed through it. The update changes future cutter processing.
- **Risk.** A slow subscriber delays the publishing thread. If delivery moved to another thread or handler order changed, the cutter feed could miss the update on its current turn and leave the previous threshold in use longer.
- **Alternative.** Pass the threshold directly from the noise-floor calculation to the cutter feed while handling the appsink buffer. The dependency would be explicit in the call. The dispatch code would then need to wire each same-buffer dependency as analyzers change.

## 3. Use audio timestamps to decide when analyzers receive buffers and updates

- **Decision.** On applicable `sync=false` pipelines, the sample worker holds copied buffers while the release coordinator tracks their timestamps alongside queued GStreamer analyzer messages and metric updates. Qualifying silence or spectral messages advance the timestamp through which AM can release pending items.
- **Benefit.** A timestamped buffer at `12.0 s` can wait while the coordinator has cleared items only through `11.9 s`. When a queued threshold update and buffer are released together at the same timestamp, the worker delivers the update first. A sample with no usable normalized timestamp can bypass that wait.
- **Risk.** A stalled release boundary can leave buffers waiting. The progress-message fallback requires the optional progress reporter to be enabled and available. End-of-stream handling can flush pending items. Separately, a full sample-worker input queue can drop buffers before they reach the release step.
- **Alternative.** Calculate prerequisite measurements in a fixed order on the sample worker and pass each result directly to the next analyzer. This would remove the wait for the corresponding GStreamer messages. AM would have to move or reproduce the relevant plugin calculations and verify their results and timing.

## 4. Keep current readings, live summaries, and session summaries separate

- **Decision.** For analyzers with session support, live summaries update during monitoring. Session summaries update while a user session is active, and `stopSession` freezes the session result. The current reading is available separately for immediate use.
- **Benefit.** An operator can start a fresh session for a five-minute test and inspect its final summary while AM continues monitoring. Clearing the live summary leaves the frozen session available.
- **Risk.** `startSession` defaults to `reset=false`, so it can resume earlier totals. Session boundaries also depend on the measurement. The Silence analyzer counts buffer duration while the session is active, but it can include a silence interval that began before the session if the interval ends while the session is active.
- **Alternative.** Store timestamped measurements and session boundaries, then calculate summaries for the requested interval on demand. Operators could inspect other intervals after the run. AM would need to retain enough measurements to rebuild each statistic, and long queries could take longer than reading an accumulated summary.

## 5. Send live logs as JSON over UDP and save readable text logs on disk

- **Decision.** AM sends named JSON fields over UDP and writes pipe-separated text to its own log files. CA reads both formats. With optional UDP file logging enabled, CA converts normal incoming AM records to pipe-separated text before saving them.
- **Benefit.** CA reads `friendly_name`, `levelname`, and `message` directly after parsing the JSON. A pipe or line break in the message stays part of that field. CA avoids splitting formatted lines into columns and identifying continuation lines. Individual CA analysis views can still parse measurements inside the message text.
- **Risk.** UDP packets can be lost. AM truncates oversized packets at the byte limit, which can leave invalid JSON. CA can also remove older rows at its table retention limit. A live chart can therefore have gaps even when AM’s disk log contains the records.
- **Alternative.** Save one JSON record per line using the same fields AM sends over UDP. CA could reuse the same field-reading code, and files could preserve the timing and source fields sent to CA. People and scripts that rely on the pipe-separated format would need a formatter or support for both formats.

## 6. Freeze incident context at the trigger and write the bundle separately

- **Decision.** AM saves fault details and a metric snapshot at the trigger. It tracks the fault timestamp separately from the capture anchor used to select audio. The generated WAV filename encodes the clip duration, capture anchor, and the anchor’s offset into the clip.
- **Benefit.** The metrics still describe the incident if log copying finishes later. CA uses the timing in a monitor-generated WAV filename to place fault markers on the recording.
  - **Historical example — missing WAV during fast file processing**
    - **Requested audio.** With **30 seconds before + 15 seconds after** the anchor, a capture at `1:00` requests `0:30` through `1:15`. When the last audio arrives, the first audio is already **45 seconds old in source time**.
    - **How the WAV went missing.** AM originally kept 45 seconds with those defaults. When many buffers became eligible together, such as at end-of-stream, the worker could append enough later audio to evict the requested window before the analyzer asked for it. AM could still save logs and other evidence.
    - **Longer retention.** PR #125 increased rolling history to **2.25× the requested window**, or **101.25 seconds** with the defaults.
    - **Earlier export.** PR #129 made the worker run deferred analyzer updates as it advances through released buffers. AM can write the WAV when post-roll is available, independently of log copying. The scheduled write path has a three-attempt limit. Bundle finalization and shutdown have separate export paths.
- **Risk.** If no requested audio is available or an artifact write fails, AM can report an incomplete capture and keep the files it wrote. If some audio is available, AM can save a shorter WAV successfully. If the first retained sample is *after* the capture anchor, AM clamps the filename offset to zero, and CA can place the WAV start at the earlier anchor. Git history and the regression tests document the historical failure and fix. The review did not locate an original incident log.
- **Alternative.** At the trigger, copy the available pre-roll into storage dedicated to that bundle and append post-roll as it arrives. Later audio could no longer evict the copied audio. Simultaneous captures would use additional memory or disk space, and audio evicted before the trigger would still be unavailable.

## 7. Use the same analyzers for standalone runs and compare saved results in CA

- **Decision.** Standalone full analysis uses AM’s monitor runtime and writes a JSON result by default. Other standalone commands have their own output rules. With time windows enabled, MFCC and Spectral keep up to 60 recent 30-second windows by default and merge older windows into one historical summary.
- **Benefit.** Full analysis and live monitoring use the same analyzer code. CA can compare saved runs without processing the audio again. Merging older windows limits the number of summaries retained during long runs.
- **Risk.** A merged window loses its individual 30-second detail. CA’s Metric Comparison subtracts matching numeric fields by JSON path and skips arrays, including the window list. It can warn about known differences in input duration or type, but it does not verify that analyzer settings match. A delta can come from different settings even when input durations match.
- **Alternative.** Build a file-only runner that shares the measurement backends and writes each 30-second summary to disk as it completes. CA could inspect older windows at their original resolution with a reader for that output. Files would grow with run duration, and the separate runner would need parity checks for input conditioning, analyzer state, and fault timing.

## 8. Serve REST, SSE, and optional MCP on one HTTP listener

- **Decision.** AM starts the shared listener when REST is enabled. The listener serves REST, publishes SSE events when enabled, and mounts MCP when enabled. MCP tools call selected REST routes.
- **Benefit.** Starting a session through MCP uses the same AM operation as starting it through REST. AM gives each SSE client its own queue. If one connection is slow, events can build up in that client’s queue while other clients continue receiving theirs.
- **Risk.** If an event finds a client’s queue full, AM marks that stream closed and removes it from future delivery. The default limit is 100 pending events. A limit of `0` allows the queue to grow without that cutoff. A reconnect starts with a fresh queue, so a client could see a fault start and miss its end. If MCP token authentication is enabled, AM requires a verifier when it starts the listener. Standard AM startup supplies none, so that configuration fails to start the shared listener.
- **Alternative.** Run MCP as a separate adapter service that calls AM over REST. It could handle its own authentication and restart independently of AM’s listener. It would add a process and endpoint to deploy and monitor, and its operations would still depend on AM’s REST service being reachable.

## 9. Build timing checkpoints and memory measurements into AM and CA

- **Decision.** AM has opt-in timing checkpoints around the audio callback, sample-worker queue, release coordinator, and analyzer handlers. It also measures spectrum-message handling and records how long GLib commands spend waiting and running. A separate AM profiler samples process memory, retained audio, and selected internal counters. CA plots AM’s sample timing and memory logs and has a separate Resource Monitor for its own Electron processes.
- **Benefit.** Developers can see where a slowdown appeared after a change. If **queue wait rises while active worker processing stays flat**, the delay is accumulating before the worker takes the buffer. If time spent in a particular analyzer rises, the timing points to that stage. CA can also show processing time against the **duration of audio in each buffer**, which makes it easier to spot stages that take longer than the audio they handle.
- **Risk.** Collecting and logging diagnostics adds work, and Python allocation tracing can materially slow a run. Counters also need to stay connected to the code they measure. At this revision, AM’s memory profiler looks for `_aligned_worker_runtime`, while the pipeline stores its worker in `_worker_dispatch_runtime`. The profiler’s sample-queue and pending-buffer counters can therefore remain at zero while the worker is active.
- **Alternative.** Rely on repeatable whole-run benchmarks and attach an external CPU or memory profiler when a run slows down. That could measure overall changes with fewer permanent checkpoints in the application. It would take more work to connect a slowdown to AM-specific steps such as queue wait, release delay, or a particular analyzer.
