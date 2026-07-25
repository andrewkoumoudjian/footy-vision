# Football Video Analytics Platform

## Product and Technical Implementation Specification

**Status:** Initial implementation specification
**Primary deployment:** Browser-first, local inference
**Secondary deployment:** Tauri desktop application
**Optional Apple-native acceleration:** Burn Metal and MLX Swift
**Initial input:** Local MP4 file
**Future inputs:** WebRTC, HLS, RTMP gateway, Veo Live and Veo partner API

---

# 1. Executive decision

Build the platform around a shared, portable Rust match-state engine.

The product will have three principal layers:

1. **Video perception**

   * Player detection
   * Ball detection
   * Pitch-line and landmark detection
   * Optional player appearance embeddings

2. **Match-state reconstruction**

   * Multi-object tracking
   * Camera calibration
   * Pitch-coordinate projection
   * Team assignment
   * Possession estimation
   * Event and phase reconstruction

3. **Football analytics**

   * Physical and positional metrics
   * Tactical structure
   * Trajectory prediction
   * Counterfactual analysis
   * Search, clips and reports

The browser version should use:

* WebCodecs for decoding.
* ONNX Runtime Web for compatibility with imported ONNX models.
* Burn for proprietary Rust-native models.
* `wgpu` and WebGPU for GPU compute and rendering.
* Rust/WASM for tracking, geometry, game-state construction and analytics.
* TypeScript for browser APIs, media orchestration and application UI.

The desktop version should use:

* Tauri 2 as the preferred packaging layer.
* The same frontend and Rust crates as the browser.
* Native `wgpu` targeting Metal on macOS.
* Burn’s native Metal backend where supported.
* An optional MLX Swift execution provider for models that benchmark materially faster than Burn Metal.

Burn currently provides interchangeable backends including WGPU/WebGPU and CPU execution, supports browser deployment, and can import compatible ONNX graphs into native Burn code. Burn’s current GPU stack also includes native Metal support.

ONNX Runtime Web should remain a first-class compatibility runtime because it offers an established WebGPU execution provider and GPU-buffer I/O binding. That makes it the safer initial path for pretrained detectors whose operator graphs are not yet supported efficiently by Burn’s ONNX importer.

---

# 2. Product goals

## 2.1 Primary goal

Convert an ordinary football video into a reliable, time-indexed representation of:

* Players
* Officials
* Ball
* Teams
* Pitch coordinates
* Movement
* Possession
* Events
* Team shape
* Tactical interactions

## 2.2 Supported match formats

The architecture must support:

* 5-a-side
* 6-a-side
* 7-a-side
* 8-a-side
* 9-a-side
* 11-a-side
* Custom training games
* Arbitrary rectangular field dimensions
* Full-field and partial-field camera views
* Fixed cameras
* Panoramic cameras
* Moving and auto-following cameras

The platform must never infer field dimensions solely from the number of players.

A 7-a-side match may be played on fields with significantly different markings and dimensions. Therefore, match format, pitch geometry and competition rules must be separate configuration objects.

## 2.3 Initial product scope

The first release will accept an MP4 file and produce:

* Video playback
* Player and ball detections
* Stable tracks
* Pitch calibration
* Two-dimensional tactical minimap
* Player trajectories
* Heatmaps
* Speed and distance estimates
* Team width and depth
* Basic possession estimation
* Exportable match-state data

## 2.4 Explicit initial non-goals

The first release will not attempt to provide:

* Automatic coaching recommendations
* Guaranteed player identification
* Medical or injury conclusions
* Fully automated event accuracy without review
* Live processing
* Direct dependence on a private or undocumented Veo API
* Cloud-only video processing

Reliable reconstruction must precede tactical recommendation.

---

# 3. Platform strategy

## 3.1 Browser-first deployment

The browser should be the primary platform because it offers:

* Zero-install access
* Local file access with user permission
* Local inference and privacy
* WebGPU acceleration
* Cross-platform delivery
* Straightforward deployment of new models
* A common product across macOS, Windows and Linux

On Apple devices, WebGPU is implemented through the browser’s native graphics stack and is designed to map efficiently to modern APIs such as Metal. It should be treated as the default Apple-browser acceleration path, but not assumed to equal native Metal performance without benchmarks. Apple describes WebGPU as a cross-platform API designed for modern hardware, while native Metal exposes additional platform-specific control and profiling.

## 3.2 Tauri desktop deployment

Tauri 2 is the preferred desktop shell.

The application will reuse:

* The browser frontend
* The Rust domain crates
* The analytics engine
* The model manifests
* The project format
* The visualization components

Tauri uses the operating system’s web renderer and allows application logic and system integration to reside in Rust. On macOS it uses WebKit through `WKWebView`. Tauri can also host platform-specific Swift integration through plugins or native commands.

The desktop application must support two execution modes:

### Web-compatible mode

* Video decoded in the webview
* WebGPU inference
* Rust/WASM analytics
* Same behaviour as the browser

### Native-performance mode

* Native file decoder
* Native Rust process
* Burn WGPU or Burn Metal
* Optional MLX Swift provider
* Native filesystem and background processing
* Analysis may continue while the UI is minimized

Large frame buffers must not be repeatedly serialized through Tauri IPC. In native-performance mode, decoding, inference and state reconstruction must remain in the Rust/native process. Only compact analytics snapshots and progress events should cross into the webview.

## 3.3 SwiftUI desktop alternative

A fully native SwiftUI application is possible, but should not be the first desktop implementation.

A SwiftUI version would require:

* A second UI implementation
* Swift bindings for the Rust core
* Separate video and rendering integration
* Separate testing and release processes
* Additional synchronization between browser and native features

Use SwiftUI only if native macOS workflows eventually require capabilities that Tauri cannot deliver satisfactorily.

A native SwiftUI shell could link:

* The Rust core as a static library through a C ABI.
* MLX through `mlx-swift`.
* Metal rendering and compute.
* AVFoundation for decoding.
* A shared binary project format.

MLX has native C, C++ and Swift APIs and is optimized for Apple Silicon using its native GPU and unified-memory architecture. The MLX Swift package builds Metal shaders through Xcode and uses the Metal backend by default on macOS.

## 3.4 MLX and Metal in the browser

A normal webpage cannot directly invoke MLX or arbitrary native Metal APIs.

MLX is an Apple-native framework rather than a browser WebAssembly runtime. There is no supported official MLX browser backend; the public MLX discussion around browser WebGPU remains a feature request rather than an established deployment target.

Therefore:

* **Browser:** Burn WebGPU and ONNX Runtime Web WebGPU.
* **Native macOS:** Burn Metal first, MLX Swift selectively.
* **No local bridge from a website to MLX** unless a separately installed native companion application is introduced.

A companion bridge would add installation, security and versioning complexity and would undermine the zero-install browser experience. It should not be part of the initial design.

---

# 4. Swift WebAssembly assessment

Swift has official WebAssembly SDK support beginning with Swift 6.2, and JavaScriptKit provides interoperability with browser APIs. Swift/WASM is now credible for sharing substantial Swift application logic with the web.

However, Swift/WASM does not provide native Apple SwiftUI inside a webpage.

The available options are:

## 4.1 SwiftWasm and JavaScriptKit

Possible uses:

* Browser application logic written in Swift
* Shared domain types between a SwiftUI application and web application
* Calling browser APIs through JavaScriptKit
* Reusing existing Swift packages

Disadvantages for this project:

* Rust/WASM and Swift/WASM would create two large WebAssembly modules.
* Browser media and ONNX Runtime Web APIs remain JavaScript-centric.
* Cross-module memory sharing is less mature than Rust-to-JavaScript bindings.
* Swift/WASM does not improve access to WebGPU, Metal or MLX.
* Build times, bundle size and debugging become more complex.

## 4.2 ElementaryUI

ElementaryUI is an active SwiftUI-inspired browser interface framework for Swift/WASM. It is the most credible Swift-first browser UI experiment to evaluate. Recent Swift/WASM development updates show active work on ElementaryUI, JavaScriptKit interoperation and browser performance.

It should be considered only for a contained frontend prototype.

## 4.3 Tokamak

Tokamak demonstrated SwiftUI-style browser interfaces, but it should not be selected as the production foundation. Its browser support has historically covered only part of SwiftUI, and its maintenance status has been uncertain.

## 4.4 WasmKit

WasmKit is an embeddable WebAssembly runtime implemented in Swift. It is useful for a native Swift application that needs to execute guest WebAssembly modules.

It is not:

* A browser UI framework
* A browser GPU API
* A replacement for JavaScriptKit
* A method for running SwiftUI in a webpage

WasmKit could eventually let a native SwiftUI macOS application execute the same portable Rust/WASM analytics plugins used by the browser. It is not required for the initial platform.

## 4.5 Frontend decision

Use:

* **TypeScript plus React, Svelte or SolidJS for the production web UI.**
* **Rust/WASM for the analytics engine.**
* **Swift only for optional macOS-native integrations.**
* **ElementaryUI as a research spike, not a production dependency.**

This is the lowest-risk path for WebCodecs, ONNX Runtime Web, WebRTC and GPU integration.

---

# 5. Deployment matrix

| Capability                 | Browser | Tauri portable | Tauri native macOS | SwiftUI macOS |
| -------------------------- | ------: | -------------: | -----------------: | ------------: |
| Local MP4                  |     Yes |            Yes |                Yes |           Yes |
| WebCodecs decoding         |     Yes |            Yes |           Optional |            No |
| Native decoding            |      No |       Optional |                Yes |  AVFoundation |
| Rust/WASM engine           |     Yes |            Yes |           Optional |      Optional |
| Native Rust engine         |      No |            Yes |                Yes |           Yes |
| ONNX Runtime Web           |     Yes |            Yes |           Optional |            No |
| Burn WebGPU                |     Yes |            Yes |           Optional |            No |
| Native WGPU/Metal          |      No |       Optional |                Yes |           Yes |
| Burn Metal                 |      No |             No |                Yes |      Possible |
| MLX Swift                  |      No |             No |           Optional |           Yes |
| WebRTC input               |     Yes |            Yes |                Yes |           Yes |
| Native background analysis | Limited |            Yes |                Yes |           Yes |
| Shared web frontend        |     Yes |            Yes |                Yes |            No |

The production order is:

1. Browser PWA
2. Tauri wrapper using the same web execution path
3. Tauri native-performance mode
4. Optional MLX provider
5. SwiftUI application only after demonstrated product need

---

# 6. Core domain model

## 6.1 Pitch specification

The pitch must be represented as data, not as hard-coded 11-a-side constants.

```rust
pub struct PitchSpec {
    pub id: PitchSpecId,
    pub name: String,

    pub length_m: f32,
    pub width_m: f32,

    pub goal_width_m: f32,
    pub goal_depth_m: Option<f32>,

    pub center_circle_radius_m: Option<f32>,
    pub penalty_mark_distance_m: Option<f32>,
    pub corner_arc_radius_m: Option<f32>,

    pub left_penalty_area: Option<RectSpec>,
    pub right_penalty_area: Option<RectSpec>,
    pub left_goal_area: Option<RectSpec>,
    pub right_goal_area: Option<RectSpec>,

    pub markings: Vec<PitchMarking>,
    pub zones: Vec<NamedZone>,
}
```

`PitchMarking` must support:

* Touchlines
* Goal lines
* Halfway line
* Center circle
* Penalty areas
* Goal areas
* Penalty marks
* Corner arcs
* Small-sided penalty areas
* Dashed retreat lines
* Custom training-grid lines
* Unknown or non-regulation markings

## 6.2 Match format

```rust
pub struct MatchFormat {
    pub players_per_team: u8,
    pub expected_goalkeepers_per_team: u8,
    pub offside_enabled: bool,
    pub periods: Vec<PeriodSpec>,
    pub rolling_substitutions: bool,
    pub field_profile: PitchSpecId,
}
```

Built-in presets should include:

* `SmallSided5`
* `SmallSided7`
* `SmallSided8`
* `SmallSided9`
* `Full11`
* `Custom`

Users must be able to override every preset dimension.

## 6.3 Coordinate systems

Every position must be available in four coordinate systems:

1. **Image coordinates**

   * Pixels in the source frame.

2. **Normalized image coordinates**

   * `[0,1] × [0,1]`.

3. **Metric pitch coordinates**

   * Metres relative to the selected pitch.

4. **Canonical tactical coordinates**

   * `[0,1] × [0,1]`, transformed so the analyzed team attacks in a consistent direction.

```rust
pub struct PositionEstimate {
    pub image_px: Vec2,
    pub image_normalized: Vec2,
    pub pitch_m: Option<Vec2>,
    pub pitch_normalized: Option<Vec2>,
    pub covariance: Mat2,
    pub confidence: f32,
}
```

Analytics must use metric coordinates when real dimensions are known and normalized coordinates when comparing matches played on differently sized fields.

## 6.4 Field-size-independent analytics

Metrics must not assume:

* Four defenders
* Three midfielders
* Eleven total players
* Standard penalty-box dimensions
* A specific number of pitch zones
* A fixed offside rule
* Full-pitch visibility

Examples:

* Team width as both metres and percentage of pitch width.
* Team depth as both metres and percentage of pitch length.
* Pressure radius configurable by match format.
* Heatmap bins generated relative to pitch dimensions.
* Defensive lines discovered through clustering rather than fixed player roles.
* Numerical superiority expressed relative to visible and active players.
* Space-control models conditioned on available player count.
* Possession confidence reduced when the ball or relevant players are hidden.

---

# 7. Canonical match-state schema

```rust
pub struct MatchState {
    pub schema_version: u32,
    pub timestamp_us: u64,
    pub period: MatchPeriod,

    pub source_frame: FrameReference,
    pub pitch: PitchSpecId,
    pub camera: CameraState,

    pub players: Vec<PlayerState>,
    pub officials: Vec<OfficialState>,
    pub ball: BallState,

    pub possession: PossessionEstimate,
    pub phase: PhaseEstimate,

    pub quality: StateQuality,
}
```

```rust
pub struct PlayerState {
    pub track_id: TrackId,
    pub team: TeamDistribution,
    pub identity: IdentityDistribution,
    pub role: RoleDistribution,

    pub bbox: BoundingBox,
    pub position: PositionEstimate,

    pub velocity_mps: Option<Vec2>,
    pub acceleration_mps2: Option<Vec2>,

    pub visibility: f32,
    pub tracking_confidence: f32,
}
```

The state schema must be:

* Versioned
* Serializable
* Backward compatible
* Independent of UI framework
* Independent of inference backend
* Independent of match format

Every analysis output must record:

* Model identifier
* Model version
* Model checksum
* Runtime provider
* Pitch specification
* Application version
* Analysis configuration
* Manual corrections

---

# 8. System architecture

```text
MP4 / WebRTC / HLS / Veo
          │
          ▼
     VideoSource
          │
          ▼
    DecodeScheduler
          │
          ▼
     DecodedFrame
          │
    ┌─────┴───────────────┐
    ▼                     ▼
GPU preprocessing      Video display
    │
    ▼
Perception models
    │
    ├── player detector
    ├── ball detector
    ├── pitch segmentation
    ├── pitch landmarks
    └── appearance embeddings
    │
    ▼
Rust observation schema
    │
    ▼
Tracking and calibration
    │
    ▼
Canonical MatchState
    │
    ├── metric analytics
    ├── possession engine
    ├── event engine
    ├── tactical graph
    └── search index
    │
    ▼
Minimap / timeline / clips / reports
```

---

# 9. Repository structure

```text
football-analytics/
├── apps/
│   ├── web/
│   ├── desktop-tauri/
│   ├── macos-mlx-host/
│   └── benchmark-runner/
│
├── crates/
│   ├── domain/
│   ├── pitch-model/
│   ├── video-types/
│   ├── model-api/
│   ├── inference-burn/
│   ├── tracking/
│   ├── calibration/
│   ├── game-state/
│   ├── possession/
│   ├── event-engine/
│   ├── tactical-graph/
│   ├── analytics/
│   ├── rendering-wgpu/
│   ├── storage/
│   └── wasm-bindings/
│
├── packages/
│   ├── media-web/
│   ├── ort-web-provider/
│   ├── webgpu-preprocessing/
│   ├── ui-components/
│   └── project-schema/
│
├── services/
│   ├── live-gateway/
│   ├── signaling/
│   └── optional-cloud-worker/
│
├── models/
│   ├── player-detector/
│   ├── ball-detector/
│   ├── pitch-markings/
│   ├── team-embedding/
│   └── tactical-model/
│
├── training/
│   ├── burn/
│   ├── dataset-tools/
│   ├── export/
│   └── evaluation/
│
├── specs/
│   ├── product/
│   ├── architecture/
│   ├── models/
│   ├── analytics/
│   └── acceptance/
│
└── test-data/
    ├── synthetic/
    ├── golden-clips/
    └── annotations/
```

---

# 10. Specification-driven development process

Every feature begins with five artifacts:

1. **Feature specification**
2. **Interface/schema definition**
3. **Acceptance criteria**
4. **Golden test data**
5. **Benchmark or quality report**

No feature is considered complete because it “looks correct” on one video.

## 10.1 Required architectural decisions

Create the following ADRs before production implementation:

* `ADR-001-browser-first-platform.md`
* `ADR-002-rust-canonical-core.md`
* `ADR-003-burn-and-ort-runtime-strategy.md`
* `ADR-004-versioned-match-state-schema.md`
* `ADR-005-configurable-pitch-model.md`
* `ADR-006-browser-media-decoding.md`
* `ADR-007-tauri-native-execution.md`
* `ADR-008-live-stream-gateway.md`
* `ADR-009-model-and-dataset-licensing.md`
* `ADR-010-local-first-data-policy.md`

## 10.2 Model completion rule

No model may be integrated without:

* Model card
* Task definition
* Input and output schema
* Training data description
* Dataset rights
* Code and weight licence
* Evaluation set
* Accuracy metrics
* Runtime benchmarks
* Known failure modes
* Calibration of confidence scores
* Fallback behaviour

## 10.3 Analytics completion rule

No football metric may be released without:

* Football definition
* Mathematical definition
* Supported pitch formats
* Required input confidence
* Unit tests
* Synthetic scenario tests
* Human-review examples
* A visible confidence or quality indicator

---

# 11. Core interfaces

## 11.1 Video source

```rust
#[async_trait]
pub trait VideoSource {
    async fn metadata(&self) -> Result<VideoMetadata>;
    async fn seek(&mut self, timestamp_us: u64) -> Result<()>;
    async fn next_frame(&mut self) -> Result<Option<DecodedFrame>>;
    fn source_kind(&self) -> VideoSourceKind;
}
```

```rust
pub enum VideoSourceKind {
    LocalMp4,
    LocalFile,
    WebRtc,
    Hls,
    VeoRecording,
    VeoLiveGateway,
}
```

## 11.2 Inference provider

```rust
#[async_trait]
pub trait InferenceProvider {
    fn capabilities(&self) -> ProviderCapabilities;
    async fn load(&mut self, model: &ModelManifest) -> Result<ModelHandle>;
    async fn infer(
        &self,
        model: &ModelHandle,
        input: TensorView<'_>,
    ) -> Result<ModelOutput>;
}
```

Implementations:

* `BurnWebGpuProvider`
* `BurnNativeWgpuProvider`
* `BurnMetalProvider`
* `OrtWebGpuProvider`
* `BurnCpuProvider`
* `MlxNativeProvider`

## 11.3 Detector

```rust
pub trait ObjectDetector {
    fn detect(
        &self,
        frame: &FrameTensor,
        context: &DetectionContext,
    ) -> Result<Vec<Detection>>;
}
```

The ball detector must be a separate interface or model instance from the global player detector.

## 11.4 Tracker

```rust
pub trait MultiObjectTracker {
    fn update(
        &mut self,
        timestamp_us: u64,
        observations: &[Detection],
        camera_motion: Option<&CameraMotion>,
    ) -> TrackingResult;
}
```

## 11.5 Calibrator

```rust
pub trait PitchCalibrator {
    fn calibrate(
        &mut self,
        frame: &FrameTensor,
        markings: &PitchMarkingObservations,
        pitch: &PitchSpec,
    ) -> CalibrationEstimate;
}
```

## 11.6 Analytics plugin

```rust
pub trait AnalyticsModule {
    fn id(&self) -> AnalyticsModuleId;
    fn required_inputs(&self) -> RequiredInputs;
    fn update(&mut self, state: &MatchState) -> Vec<AnalyticsOutput>;
}
```

This lets metrics be added without changing the core match-state engine.

---

# 12. Runtime and model strategy

## 12.1 Burn responsibilities

Burn is the preferred implementation framework for models owned by the platform:

* Pitch-marking segmentation
* Pitch landmark heatmaps
* Team appearance embeddings
* Possession models
* Temporal event models
* Graph and trajectory models
* Space-control approximations
* Counterfactual tactical models

Burn should be used for both training and deployment where its operator support and performance are satisfactory.

## 12.2 ONNX Runtime responsibilities

ONNX Runtime Web is the compatibility layer for:

* Pretrained YOLOX models
* RT-DETR experiments
* RF-DETR experiments
* Existing pitch segmentation models
* Models containing unsupported Burn operators
* Rapid comparison of third-party architectures

The browser pipeline should use WebGPU I/O binding where possible to reduce GPU-to-CPU copies. Only compact detections, embeddings or keypoints should be returned to the Rust match-state engine.

## 12.3 Provider selection

Each model manifest defines an ordered provider list:

```toml
id = "player-detector-yolox-nano"
version = "0.1.0"
task = "object-detection"
input_shape = [1, 3, 640, 640]
precision = "fp16"

providers = [
  "burn-webgpu",
  "ort-webgpu",
  "burn-cpu"
]
```

At startup, the runtime will:

1. Detect browser and GPU capabilities.
2. Load the preferred provider.
3. Run a short warm-up.
4. Validate output against a known tensor.
5. Fall back if initialization or accuracy validation fails.
6. Store the chosen provider in the project metadata.

## 12.4 Avoiding runtime fragmentation

Do not run the same frame through Burn and ONNX Runtime unnecessarily.

Recommended initial division:

* ONNX Runtime Web: player and ball detector.
* Burn WebGPU: pitch model and future proprietary models.
* Rust CPU/WASM: tracking, geometry and analytics.
* Burn tactical model: runs on compact structured state, so transfer cost is small.

As Burn’s importer and model support mature, the detector can be migrated to Burn if benchmarks justify consolidation.

---

# 13. MP4 ingestion specification

## 13.1 Browser ingestion

The first implementation will accept a local MP4 through:

* File picker
* Drag and drop
* File System Access API where supported

The original video remains local unless the user explicitly chooses a cloud feature.

## 13.2 Demux and decode

Use:

* Mediabunny for browser-side MP4 demuxing and media metadata.
* WebCodecs for hardware-assisted frame decoding.
* A controlled frame scheduler.
* OPFS for local project assets and derived clips where supported.

Mediabunny is a browser-oriented media toolkit supporting container parsing and WebCodecs workflows. Its predecessor `mp4-muxer` is deprecated in favour of Mediabunny.

Fallback order:

1. WebCodecs-supported browser path
2. Tauri/native decoder
3. Server transcoding after explicit consent
4. FFmpeg-WASM only for exceptional compatibility cases

FFmpeg-WASM should not decode every frame in the standard browser path because it duplicates capabilities that WebCodecs can perform through the browser’s media stack.

## 13.3 Frame scheduler

The scheduler must support:

* Full-rate playback
* Independent inference rate
* Detector frame skipping
* Ball-specific frame sampling
* Calibration sampling
* Backpressure
* Cancellation
* Resume after interruption
* Random seek
* Reprocessing a selected interval

Suggested initial frequencies:

* Player detection: 5–10 FPS
* Ball detection: 10–15 FPS
* Tracking updates: source frame rate or 15–25 FPS
* Calibration: on camera cuts, large camera movement or periodic confidence decay
* Team embedding: on high-quality track crops, not every frame

These are initial operating ranges, not fixed assumptions.

---

# 14. Browser worker architecture

Use dedicated workers:

## Worker A: media

Responsibilities:

* Demuxing
* Decoding
* Timestamp control
* Frame sampling
* Backpressure
* Frame lifecycle management

## Worker B: inference

Responsibilities:

* GPU preprocessing
* ONNX Runtime Web sessions
* Burn WebGPU sessions
* Detection post-processing
* Pitch masks and heatmaps
* Appearance embeddings

## Worker C: match engine

Responsibilities:

* Tracking
* Calibration
* Projection
* Team assignment
* Possession
* Event reconstruction
* Analytics

This is the principal Rust/WASM worker.

## Worker D: export and indexing

Responsibilities:

* Search index generation
* Clip manifests
* Project serialization
* Report data preparation

The UI thread should only:

* Render controls
* Display video
* Render overlays
* Manage interactions
* Request analytics data

---

# 15. First implementation slice

## 15.1 Objective

Create a trustworthy offline reconstruction pipeline.

```text
Upload MP4
    ↓
Detect players and ball
    ↓
Track them
    ↓
Calibrate the pitch
    ↓
Display a two-dimensional minimap
    ↓
Generate heatmaps, width, depth, speed and possession
```

## 15.2 Epic A: project and MP4 handling

### Requirements

**ING-001**
The user can create a project from a local MP4.

**ING-002**
The application displays duration, dimensions, frame rate and codec.

**ING-003**
The user can select or create a pitch profile.

**ING-004**
The user can select match format independently from pitch dimensions.

**ING-005**
Analysis can be paused, cancelled and resumed.

**ING-006**
The application records the source file fingerprint without copying the file unless required.

### Acceptance criteria

* A 90-minute supported MP4 can be opened without uploading it.
* Seeking does not corrupt frame timestamps.
* Closing and reopening the project preserves completed analytics.
* A missing source file is reported without losing derived data.

## 15.3 Epic B: player and official detection

### Initial models

Evaluate:

* YOLOX Nano
* YOLOX Tiny
* RT-DETR R18
* RF-DETR Nano or comparable compact variant

YOLOX provides a permissively licensed and widely studied detector implementation. RT-DETR provides a transformer-based real-time detection baseline. Both should be benchmarked on actual Veo-style footage rather than selected from generic benchmarks.

### Classes

* Home outfield player
* Away outfield player
* Unknown player
* Goalkeeper
* Referee
* Assistant referee
* Ball

The detector may initially emit generic `person_on_pitch`; team and role classification may occur later.

### Acceptance gates

Initial internal targets:

* Visible-player recall of at least 90% on the annotated validation set.
* False detections outside the pitch rejected through geometry.
* Stable output on 7-a-side and 11-a-side footage.
* No hard-coded expectation of 22 players.
* Quality report segmented by player size, lighting and occlusion.

## 15.4 Epic C: ball detection

The ball requires its own model and tracker.

### Pipeline

1. Global low-resolution ball candidate model.
2. High-resolution crops based on:

   * Previous ball position
   * Candidate clusters
   * Player-foot regions
   * Pitch-only masks
3. Motion-constrained temporal selection.
4. Possession-conditioned confidence.
5. Lost-ball state rather than forced detection.

### Acceptance gates

* Ball recall measured only on frames where the ball is visibly resolvable.
* The engine must represent `Occluded`, `OutsideFrame`, `Ambiguous` and `Visible`.
* False high-confidence ball tracks must be detected through impossible motion and pitch constraints.
* Manual correction must be possible.

## 15.5 Epic D: tracking

Begin with a ByteTrack-style tracker using:

* Kalman motion state
* IoU association
* Confidence-tiered matching
* Camera-motion compensation
* Track birth and death rules
* Short occlusion recovery
* Interpolation
* Optional appearance embeddings

ByteTrack is the main algorithmic baseline. Existing Rust projects including `mot-rs`, Trackforge and EdgeFirst Tracker should be evaluated for reusable association, Kalman and lifecycle components.

### Decision rule

Reuse a Rust tracker directly only when it:

* Compiles for WASM
* Exposes deterministic state
* Supports custom camera compensation
* Has compatible licensing
* Avoids native-only dependencies
* Meets performance and tracking-quality gates

Otherwise, implement a platform-owned tracker using those projects as references.

### Acceptance gates

* Stable track IDs across short occlusions.
* No assumption about team size.
* Track confidence and uncertainty exposed.
* Reprocessing the same observations produces deterministic output.
* HOTA, IDF1 and track fragmentation reported on annotated clips.

## 15.6 Epic E: pitch calibration

### Perception model

Produce:

* Pitch mask
* Semantic line mask
* Landmark heatmaps
* Landmark confidence

### Geometry engine

Rust will perform:

* Line extraction
* Landmark matching
* RANSAC
* Homography estimation
* Camera-motion smoothing
* Pitch-boundary validation
* Uncertainty calculation
* Reinitialization after cuts

TVCalib and PnLCalib are the primary implementation references. TVCalib combines field segmentation and camera calibration, while PnLCalib demonstrates calibration using pitch points, lines and optimization. Their geometry and tests should be ported or reimplemented in Rust where licensing permits.

### Small-sided field support

Calibration must not depend on a fixed list of full-size pitch intersections.

Instead:

* Every marking belongs to a configurable semantic geometry.
* The solver uses whichever valid lines and landmarks are visible.
* Missing penalty areas or goal areas are acceptable.
* User-provided field dimensions constrain the solution.
* Manual anchor points can initialize or correct calibration.
* A fixed-camera calibration can be saved and reused.

### Acceptance gates

* Support full-size and small-sided pitch profiles.
* Calibration confidence visible on every analyzed interval.
* Median metric projection error evaluated against manually labelled field points.
* Automatic rejection when the geometry is underdetermined.
* Manual four-point calibration available as a fallback.

## 15.7 Epic F: minimap and rendering

Use `wgpu` for:

* Minimap rendering
* Player markers
* Trajectories
* Heatmaps
* Pitch-control textures
* Selection overlays
* Counterfactual editing later

The same renderer should target:

* Browser WebGPU
* Native Metal through `wgpu`
* Other native GPU backends

`wgpu` provides a shared Rust abstraction across WebGPU and native APIs, including Metal on Apple platforms. Burn’s GPU backend is built around the same general cross-platform GPU strategy.

## 15.8 Epic G: first analytics

Implement:

* Player distance
* Instantaneous and smoothed speed
* Team centroid
* Team width
* Team depth
* Player heatmaps
* Team heatmaps
* Ball trajectory
* Possession estimate
* Possession percentage
* Data-quality timeline

Every output must include confidence and coverage.

For example, possession percentages should distinguish:

* Confident possession
* Contested possession
* Dead ball
* Unknown because the ball is hidden

---

# 16. Second implementation slice

## 16.1 Team identification

Begin with track-level classification:

1. Extract high-quality torso crops.
2. Remove likely grass and background.
3. Compute colour and compact visual embeddings.
4. Cluster across the match.
5. Assign home, away, goalkeeper and official clusters.
6. Smooth assignments over each track.
7. Allow manual corrections that propagate through the track.

Roboflow Sports contains reusable sports-analysis examples, datasets and utilities for football detection, calibration, tracking and related tasks. It should be used as a development reference and source of permissively reusable utilities where compatible.

## 16.2 Possession chains

Create a possession state machine based on:

* Ball-player distance
* Ball acceleration
* Ball trajectory changes
* Player motion
* Team assignment
* Contested-ball zones
* Dead-ball intervals
* Visibility confidence

A possession chain contains:

```rust
pub struct PossessionChain {
    pub team: TeamId,
    pub start_us: u64,
    pub end_us: u64,
    pub start_reason: PossessionStartReason,
    pub end_reason: PossessionEndReason,
    pub actions: Vec<ActionEvent>,
    pub confidence: f32,
}
```

## 16.3 Pass and carry events

Detect:

* Pass attempt
* Completed pass
* Interception
* Clearance
* Carry
* Ball recovery
* Shot candidate
* Cross candidate
* Out-of-play event

Initial events should be generated through explainable state rules, followed by a compact temporal Burn model trained to correct edge cases.

## 16.4 Defensive-line tracking

Do not assume a fixed number of defenders.

Use:

* Longitudinal pitch position
* Team possession state
* Player clustering
* Temporal stability
* Role probabilities

Outputs:

* First pressure line
* Midfield line
* Last defensive line
* Team block depth
* Horizontal compactness
* Vertical compactness
* Distance between units

## 16.5 Pressure maps

Pressure should account for:

* Distance to ball carrier
* Relative speed
* Approach direction
* Defending player orientation when available
* Available passing options
* Field size
* Match format
* Numerical density

For small-sided football, pressure thresholds must scale by both metric distance and player density.

## 16.6 Transition detection

Detect:

* Attacking transition
* Defensive transition
* Counterattack
* Counter-press
* Settled possession
* Direct attack
* Restart

Transitions require temporal windows and should not be derived from a single frame.

## 16.7 Searchable clips

The event index must support searches such as:

* Every recovery in the middle third
* Every transition lasting under eight seconds
* Every pass breaking the last defensive line
* Every possession ending in the final third
* Every period where team width fell below a threshold
* Every touch by a selected anonymous track

Search results reference the original video interval rather than duplicating video by default.

---

# 17. Third implementation slice

## 17.1 Tactical graph

At each sampled timestamp, construct a graph containing:

* One node per active player
* One ball node
* Optional goal nodes
* Optional tactical-zone nodes

Node features:

* Normalized pitch position
* Metric position
* Velocity
* Acceleration
* Team
* Role probability
* Possession probability
* Distance to ball
* Distance to relevant goals
* Visibility
* Tracking uncertainty

Edge features:

* Relative position
* Relative velocity
* Distance
* Angle
* Same-team indicator
* Passing-lane obstruction
* Marking relationship
* Pressure relationship
* Voronoi adjacency
* Line-of-sight confidence

The graph size must be dynamic. A 7-a-side graph may contain 15 active nodes including the ball; an 11-a-side graph may contain 23. Padding and masks may be used for batched model execution, but the domain representation must remain variable-sized.

## 17.2 Trajectory prediction

Predict multiple possible future trajectories rather than one deterministic path.

Initial target horizon:

* 0.5 seconds
* 1 second
* 2 seconds
* 4 seconds

Outputs:

* Player displacement distributions
* Ball trajectory candidates
* Uncertainty
* Interaction-aware trajectories

## 17.3 Likely receiver

Given the current state and possible ball trajectory:

* Predict receiving player distribution.
* Include no-receiver, interception and out-of-play outcomes.
* Condition on team, pressure and passing-lane geometry.

## 17.4 Progression probability

Predict:

* Probability of controlled progression
* Expected territorial gain
* Probability of final-third entry
* Probability of entering a dangerous zone
* Possession-retention probability

The model must be normalized for pitch dimensions so small-sided and full-size matches remain comparable where appropriate.

## 17.5 Space-creation measurement

Space creation should combine:

* Change in controlled area
* Movement of defenders
* Passing-lane changes
* Teammate access to valuable zones
* Occupancy and numerical-superiority changes

The platform should report both:

* Space created by the moving player
* Space made available to specific teammates

## 17.6 Counterfactual repositioning

The analyst can:

1. Pause at a match state.
2. Drag one or more players.
3. Change intended velocity or orientation.
4. Recompute graph features.
5. Run the tactical model.
6. Compare outcomes with the observed state.

The interface reports:

* Original outcome distribution
* Counterfactual outcome distribution
* Difference
* Model uncertainty
* Whether the edited state is outside the training distribution

Google DeepMind’s TacticAI is the conceptual reference for graph-based football representations, symmetry-aware learning, similar-situation retrieval and counterfactual player repositioning. The original system focused on Liverpool corner kicks and used player nodes, relationships and pitch symmetries. Google announced a collaboration with Palmeiras and the CBF in June 2026, but no public production model weights or implementation have been released for direct reuse.

The platform should therefore reproduce the architectural ideas, not depend on unavailable TacticAI components.

---

# 18. Fourth implementation slice

## 18.1 Jersey identity

Fuse:

* Jersey number recognition
* Appearance embeddings
* Track history
* Team roster
* Position and role
* Substitution events
* Manual confirmation

SoccerNet ReID and jersey-number tasks should be used as benchmark and training references.

Player identity must remain probabilistic:

```rust
pub struct IdentityDistribution {
    pub candidates: Vec<IdentityCandidate>,
    pub unknown_probability: f32,
}
```

## 18.2 Longitudinal player analysis

Support:

* Multiple matches
* Stable roster identity
* Per-position comparison
* Physical workload trends
* Role and zone preferences
* Involvement in possession
* Defensive behaviour
* Passing and carrying profiles
* Match-format segmentation

Do not compare 7-a-side and 11-a-side raw metrics without format-aware normalization.

## 18.3 Action spotting

Add temporal models for:

* Kick-off
* Throw-in
* Corner
* Free kick
* Goal kick
* Foul candidate
* Shot
* Goal
* Substitution
* Card
* Offside candidate

SoccerNet spotting, team spotting and game-state repositories provide the principal public baselines and evaluation conventions. Several SoccerNet implementations use GPL licensing, so each repository must be legally reviewed before code reuse; otherwise use them as clean-room algorithmic references.

## 18.4 Set-piece retrieval

Index set pieces using:

* Player graph embedding
* Pitch zone
* Team shape
* Delivery location
* Result
* Opponent structure

Provide nearest-neighbour retrieval and outcome filtering before attempting generated tactical recommendations.

## 18.5 Report generation

Generate:

* Match overview
* Data-quality report
* Possession and territory
* Team structure
* Transitions
* Passing and carrying
* Player summaries
* Clips
* Tactical situations
* Model confidence and limitations

Export formats:

* PDF
* HTML
* JSON
* CSV
* Video clip package
* Canonical binary match-state file

---

# 19. Live analytics architecture

Live mode must reuse the offline pipeline through the `VideoSource` abstraction.

## 19.1 Direct WebRTC

For compatible cameras and services:

```text
WebRTC source
    ↓
MediaStreamTrack
    ↓
Frame adapter
    ↓
Decode/inference scheduler
    ↓
Existing perception pipeline
```

The system must support:

* Jitter
* Packet loss
* Variable frame rate
* Resolution changes
* Stream restarts
* Timestamp discontinuities
* Reduced-quality inference mode

## 19.2 Veo Live through RTMP gateway

Veo publicly supports streaming to a custom RTMP destination using an RTMP URL and stream key configured through the Veo Live workflow. A browser cannot directly consume RTMP, so the production path should use a gateway.

Recommended path:

```text
Veo camera
    ↓
Veo Live
    ↓
Custom RTMP destination
    ↓
MediaMTX or SRS
    ↓
WebRTC/WHEP and optional HLS
    ↓
Browser analytics client
```

MediaMTX can ingest and route protocols including RTMP, WebRTC, RTSP and HLS and exposes monitoring and control capabilities. SRS is a strong alternative if more extensive live-stream workflows are required.

Start with MediaMTX because the platform only needs:

* RTMP ingestion
* WebRTC delivery
* Optional HLS fallback
* Authentication
* Stream lifecycle hooks
* Metrics

## 19.3 Veo API

Veo’s public terms acknowledge the existence of a Veo API used by partner applications, but comprehensive public developer documentation was not found. The API integration must therefore be treated as a partner-dependent adapter rather than a guaranteed public interface.

Create:

```rust
pub trait VeoProvider {
    async fn authenticate(&self) -> Result<AuthSession>;
    async fn list_recordings(&self) -> Result<Vec<VeoRecording>>;
    async fn get_recording_source(
        &self,
        recording: VeoRecordingId,
    ) -> Result<MediaSource>;
    async fn get_live_source(
        &self,
        event: VeoEventId,
    ) -> Result<MediaSource>;
}
```

The implementation remains disabled until official partner documentation and credentials are available.

Do not scrape Veo web pages or depend on undocumented private endpoints.

## 19.4 Live operating modes

### Mode A: browser inference

* Stream delivered through WebRTC.
* Inference occurs on the analyst’s machine.
* Lowest server compute cost.
* Performance depends on client hardware.

### Mode B: edge or gateway inference

* Stream analyzed near the field or media gateway.
* Browser receives analytics state and video.
* Better consistency across clients.
* Requires managed compute.

### Mode C: hybrid

* Detection and tracking at the gateway.
* Tactical interaction and visualization in browser.
* Useful when multiple analysts consume the same match.

The architecture should support all three, but browser inference should be implemented first.

## 19.5 Live latency targets

Initial engineering targets:

* Video-to-analytics delay: under 3 seconds.
* Minimap update rate: at least 10 Hz.
* Detection updates: at least 5 Hz.
* UI interaction latency: under 100 ms.
* Stream recovery after temporary disconnect: under 10 seconds.
* Graceful degradation before frame queue growth.

---

# 20. Apple performance strategy

## 20.1 Benchmark providers

Create an identical benchmark suite for:

* Browser Burn WebGPU
* Browser ONNX Runtime Web WebGPU
* Tauri WebGPU
* Native Burn WGPU on Metal
* Native Burn Metal
* MLX Swift
* CPU fallback

Test on:

* Base Apple Silicon laptop
* Mid-tier Apple Silicon Pro device
* Recent high-tier Max device
* Intel Mac only as a fallback category
* At least one Windows integrated GPU
* At least one discrete Windows GPU

## 20.2 Required benchmark metrics

For every model:

* Cold model load time
* Warm inference latency
* P50 latency
* P95 latency
* Frames per second
* Peak resident memory
* GPU memory estimate
* CPU utilization
* Energy impact
* Thermal throttling over 30 minutes
* Output-equivalence error
* Browser tab responsiveness

## 20.3 Decision gates

Retain browser WebGPU as the default Apple path when:

* Throughput is at least 80% of the selected native implementation.
* It satisfies offline processing targets.
* It satisfies live latency targets.
* Peak memory remains acceptable.
* Thermal degradation is not materially worse.

Introduce a native provider when:

* Native performance is at least 25% faster end to end.
* Browser memory limits prevent full-match analysis.
* Background execution is required.
* A model depends on unsupported browser operators.
* MLX produces a meaningful performance or energy advantage.

## 20.4 MLX integration rule

Do not port every model to MLX.

Begin with:

1. Tactical graph model
2. Temporal trajectory model
3. Compact pitch-marking model
4. Detector only if conversion and performance justify it

MLX becomes a deployment provider behind the same `InferenceProvider` contract. The canonical model output must remain identical regardless of runtime.

---

# 21. Data storage

## 21.1 Local browser project

Store:

* Project metadata
* Model manifests
* Field specification
* Analysis configuration
* Chunked match states
* Events
* Manual corrections
* Search index
* Derived thumbnails
* Optional clips

Use:

* IndexedDB for metadata
* OPFS for larger binary chunks
* Cache Storage for model files
* Versioned binary serialization for match state

## 21.2 Chunking

Store match data in time chunks, for example:

* 10-second state chunks
* Separate event index
* Separate track summaries
* Separate model provenance

This allows:

* Partial reanalysis
* Efficient timeline navigation
* Recovery after interruption
* Updating one pipeline stage without rewriting the full project

## 21.3 Project portability

A project export should contain:

```text
project.json
pitch.json
models.json
analysis-config.json
states/
events/
tracks/
corrections/
thumbnails/
report-data/
```

The original MP4 should be optional in the export.

---

# 22. Manual review and correction

A professional platform cannot assume fully automatic perception is always correct.

Provide tools for:

* Correcting team assignment
* Merging tracks
* Splitting tracks
* Correcting ball location
* Assigning player identity
* Adding pitch calibration anchors
* Correcting possession
* Confirming or rejecting events
* Marking camera cuts
* Defining analysis exclusions

Corrections must:

* Be stored separately from model output.
* Remain reversible.
* Record user and timestamp.
* Propagate to downstream analytics.
* Be exportable as future training labels.

---

# 23. Validation strategy

## 23.1 Test layers

### Synthetic geometry tests

Generate:

* Known pitch dimensions
* Known homographies
* Synthetic camera motion
* Known player trajectories
* Partial markings
* Small-sided and full-sized configurations

Use these to test calibration and metrics exactly.

### Golden clips

Maintain annotated clips covering:

* 7-a-side
* 11-a-side
* Daylight
* Artificial lighting
* Rain
* Long shadows
* Fixed camera
* Veo auto-follow
* Heavy occlusion
* Different jersey colours
* Similar jersey colours
* Ball hidden
* Partial pitch views

### Full-match validation

Maintain a smaller set of complete matches for:

* Memory tests
* Performance tests
* Long-term track stability
* Possession totals
* Event counts
* Report generation

## 23.2 Quality dimensions

Report:

* Player detection precision and recall
* Ball detection precision and recall
* Tracking HOTA
* Tracking IDF1
* Track fragmentation
* Calibration reprojection error
* Pitch-coordinate error
* Team-classification accuracy
* Possession agreement
* Event precision and recall
* Speed and distance error
* Confidence calibration

## 23.3 Format-specific reporting

Every quality report must be segmented by:

* Match format
* Pitch size
* Camera type
* Resolution
* Lighting
* Player image height
* Camera motion
* Occlusion level

A single global accuracy number is insufficient.

---

# 24. Privacy and security

## 24.1 Local-first policy

By default:

* The original video remains on the user’s device.
* Models run locally.
* Match states remain local.
* No video is uploaded for analytics.
* Telemetry contains no frames or player images.

## 24.2 Explicit cloud consent

Cloud functionality must disclose:

* What is uploaded
* Why it is uploaded
* Retention period
* Processing region
* Whether data may be used for model improvement
* How deletion works

## 24.3 Live streams

The gateway must support:

* Expiring stream credentials
* Per-event stream identifiers
* TLS
* Access control
* Recording policy
* Audit logs
* Automatic stream cleanup
* Rate limiting

---

# 25. Reference implementation registry

The following projects should be maintained in a formal reference registry. Every entry must contain the pinned commit, licence, reusable components, local modifications and attribution requirements.

## 25.1 Core Rust, GPU and inference

### `burn-rs/burn`

**Decision:** Adopt.

Use for:

* Proprietary model training
* Browser WebGPU inference
* Native WGPU and Metal inference
* ONNX import experiments
* Tactical graph models
* Temporal models

Burn is the primary ML framework.

### `gfx-rs/wgpu`

**Decision:** Adopt.

Use for:

* Shared rendering
* Compute preprocessing
* Browser WebGPU
* Native Metal
* Heatmaps
* Minimap
* Custom GPU kernels

### `microsoft/onnxruntime`

**Decision:** Adopt ONNX Runtime Web.

Use for:

* Imported detection models
* WebGPU inference
* Operator compatibility
* Baseline validation
* GPU I/O binding

### `webonnx/wonnx`

**Decision:** Historical reference only.

WONNX demonstrated pure-Rust ONNX execution through WebGPU, but the repository was archived in May 2025. Do not make it a production dependency. Its operator-lowering and shader-generation design may still be useful for study.

### `huggingface/candle`

**Decision:** Secondary reference and possible CPU/WASM fallback.

Use for:

* Comparing Rust tensor APIs
* Reference browser demos
* Simple CPU model experiments
* Model implementation examples

Do not introduce Candle beside Burn without a specific unsupported use case.

### `kornia/kornia-rs`

**Decision:** Selective reuse.

Evaluate for:

* Image transforms
* Geometry
* Feature extraction
* Low-level computer vision
* Native and WASM-compatible utilities

Only import components verified for the relevant WASM/native targets.

## 25.2 Detection

### `megvii-basedetection/YOLOX`

**Decision:** Primary first detector baseline.

Reuse:

* Model architecture
* Training configuration
* Export path
* Post-processing definitions
* Evaluation scripts where compatible

### `lyuwenyu/RT-DETR`

**Decision:** Accuracy and performance comparison.

Reuse:

* Compact detector variants
* Training and evaluation configuration
* ONNX exports
* Architecture references

### `roboflow/rf-detr`

**Decision:** Experimental candidate.

Benchmark compact variants on Veo-style footage. Verify the current code, weight and commercial licences before use.

### `ultralytics/ultralytics`

**Decision:** Evaluation only unless commercially licensed.

It can accelerate dataset experiments, but its AGPL/commercial licensing structure should not become an accidental dependency in a closed-source product.

## 25.3 Tracking

### `FoundationVision/ByteTrack`

**Decision:** Primary algorithmic reference.

Reuse or port:

* Confidence-tier association
* Track lifecycle
* Evaluation conventions
* Kalman state design

### `mot-rs`

**Decision:** Rust implementation spike.

Evaluate:

* WASM compatibility
* Association code
* Kalman implementation
* Extensibility
* Determinism

### Trackforge

**Decision:** Rust tracker comparison.

Evaluate reusable primitives and benchmark against the platform-owned tracker.

### EdgeFirst Tracker

**Decision:** Embedded and native tracking reference.

Evaluate its tracking abstractions and resource-conscious design.

## 25.4 Football calibration and analysis

### `mm4spa/tvcalib`

**Decision:** Primary calibration reference; reuse compatible MIT components where appropriate.

Use for:

* Pitch segmentation strategy
* Camera-parameter estimation
* Calibration evaluation
* Optimization approach

### `mguti97/PnLCalib`

**Decision:** Primary points-and-lines calibration reference.

Use for:

* Landmark and line heatmaps
* Point-line optimization
* Camera calibration methodology
* Evaluation scenarios

Verify licence terms before verbatim reuse.

### `roboflow/sports`

**Decision:** Reuse permissively licensed utilities and datasets where suitable.

Use for:

* Football dataset discovery
* Detection examples
* Calibration examples
* Jersey and team workflows
* Visualization prototypes

### `mserra0/FootballVision`

**Decision:** Exploratory pipeline reference.

It combines player and ball detection, tracking, homography, team clustering, possession, speed and distance. Reuse only isolated components that pass quality and licensing review; do not adopt its entire architecture as the production core.

### `BlazeWild/MatchVision-AI-Sports-Video-Analytics-Tracking-Pipeline`

**Decision:** Exploratory reference.

Useful for studying the integration of YOLO, ByteTrack and PnLCalib. The repository is small and should not be treated as a maintained production dependency.

### `tryolabs/soccer-video-analytics`

**Decision:** Possession and tracking reference.

Use its football possession flow and Norfair-based demonstrations as comparison material.

## 25.5 SoccerNet

### `SoccerNet/SoccerNet`

**Decision:** Adopt datasets, benchmarks and evaluation conventions as legally permitted.

### `SoccerNet/sn-gamestate`

Use for:

* Game-state reconstruction tasks
* Data structures
* Evaluation design

### `SoccerNet/sn-calibration`

Use for:

* Calibration datasets
* Benchmark conventions
* Camera evaluation

### `SoccerNet/sn-tracking`

Use for:

* Tracking datasets
* MOT evaluation
* Baseline comparison

### `SoccerNet/sn-spotting`

Use for:

* Event spotting
* Temporal evaluation
* Annotation conventions

### `SoccerNet/sn-teamspotting`

Use for:

* Team-aware action spotting
* Temporal architectures

### `SoccerNet/sn-reid`

Use for:

* Player appearance embeddings
* Re-identification evaluation

### `SoccerNet/sn-jersey`

Use for:

* Jersey-number recognition
* Identity fusion

### `SoccerNet/SoccerNet-v3`

Use for:

* Detection and tracking task evolution
* Dataset formats
* Multi-task comparisons

Several SoccerNet repositories use copyleft licences. Dataset access and code rights must be reviewed separately. GPL implementation code should not be copied into a proprietary core unless the product’s licensing strategy permits it. Otherwise, reproduce the published methods independently.

## 25.6 Media and live streaming

### Mediabunny

**Decision:** Adopt for browser demux and media handling.

### FFmpeg

**Decision:** Native fallback and server transcoding.

Use in:

* Tauri native processing
* Codec normalization
* Clip extraction
* Stream gateway utilities

Do not make FFmpeg-WASM the normal frame-decoding path.

### `bluenviron/mediamtx`

**Decision:** Preferred first live gateway.

Use for:

* RTMP ingestion
* WebRTC delivery
* HLS fallback
* Stream routing
* Metrics
* Authentication integration

### `ossrs/srs`

**Decision:** Alternative live gateway.

Evaluate if production requires:

* More advanced RTMP workflows
* Large-scale relaying
* Additional streaming controls
* Different operational characteristics

### `webrtc-rs/webrtc`

**Decision:** Use only for custom Rust WebRTC services not covered by MediaMTX.

Potential uses:

* Custom signaling
* Server-side media processing
* Data channels
* Edge agents

## 25.7 Application frameworks

### `tauri-apps/tauri`

**Decision:** Adopt for desktop distribution.

Use:

* Native file access
* Background analysis
* Native Rust inference
* Platform-specific MLX plugin
* Shared web frontend

### SwiftWasm and JavaScriptKit

**Decision:** Research and shared-logic option, not the production web foundation.

Use only if substantial Swift domain code must later be shared with a native application.

### ElementaryUI

**Decision:** Optional Swift/WASM UI prototype.

Do not commit the production interface until browser API access, bundle size, debugging and performance are validated.

### Tokamak

**Decision:** Do not adopt as the production web framework.

Use only as historical reference for SwiftUI-style WebAssembly interfaces.

### `swiftwasm/WasmKit`

**Decision:** Optional native Swift host technology.

Potential future use:

* SwiftUI macOS application hosting portable WASM analytics plugins
* Sandboxed third-party analytics modules

Not required for browser delivery.

## 25.8 Apple-native ML

### `ml-explore/mlx`

**Decision:** Optional native inference provider.

Use for models that demonstrate a benchmarked advantage on Apple Silicon.

### `ml-explore/mlx-swift`

**Decision:** Preferred MLX bridge for Tauri or SwiftUI macOS integration.

Use through:

* Tauri Swift plugin
* Native helper process
* C-compatible service boundary
* Fully native SwiftUI application

---

# 26. Implementation milestones

## Milestone 0: architecture and benchmark spikes

Deliver:

* Browser MP4 decoding proof of concept
* Burn WebGPU inference proof of concept
* ONNX Runtime Web WebGPU detector
* Rust/WASM tracking benchmark
* Rust calibration prototype
* `wgpu` minimap
* Tauri wrapper
* Native Burn Metal benchmark
* MLX Swift benchmark
* Veo RTMP-to-WebRTC gateway test
* Licensing registry

Exit condition:

A single 30-second clip runs through decoding, detection, tracking, calibration and minimap rendering in both browser and Tauri.

## Milestone 1: reconstruction MVP

Deliver:

* Project handling
* Player detector
* Ball detector
* Tracker
* Pitch calibration
* Configurable field profiles
* 7-a-side and 11-a-side support
* Minimap
* Heatmaps
* Speed and distance
* Basic possession
* Project export

Exit condition:

The complete pipeline processes full matches without memory failure and satisfies initial reconstruction-quality gates.

## Milestone 2: event and tactical structure

Deliver:

* Team assignment
* Possession chains
* Passes and carries
* Defensive lines
* Pressure maps
* Transition detection
* Searchable clips
* Manual correction tools

Exit condition:

Analysts can review a match and retrieve specific tactical situations without manually scrubbing the entire video.

## Milestone 3: predictive tactical model

Deliver:

* Tactical graph
* Trajectory prediction
* Receiver probability
* Progression model
* Space-creation model
* Counterfactual editor
* Similar-situation retrieval

Exit condition:

Predictions outperform geometry-only baselines on held-out matches and expose calibrated uncertainty.

## Milestone 4: identity, reports and live mode

Deliver:

* Jersey identity
* Player profiles
* Action spotting
* Set-piece retrieval
* Report generation
* Direct WebRTC ingestion
* Veo RTMP integration
* Veo API adapter when partnership access exists
* Multi-user live session

Exit condition:

The live system produces a stable tactical minimap and core analytics within the latency target.

---

# 27. Initial engineering backlog

The first development cycle should implement these tickets in order:

1. Define `PitchSpec`, `MatchFormat` and coordinate contracts.
2. Define versioned `Detection`, `TrackState` and `MatchState` schemas.
3. Build local MP4 demux and WebCodecs frame iterator.
4. Build frame scheduler with backpressure and cancellation.
5. Export YOLOX Nano to static-shape ONNX.
6. Run YOLOX through ONNX Runtime Web WebGPU.
7. Implement detection post-processing in Rust.
8. Implement or integrate a Rust ByteTrack baseline.
9. Implement manual four-point pitch calibration.
10. Render tracks on a normalized minimap.
11. Add automatic pitch-line and landmark inference.
12. Implement homography estimation and temporal smoothing.
13. Add metric coordinates and trajectory smoothing.
14. Add heatmaps, width, depth, speed and distance.
15. Add basic possession state machine.
16. Serialize project data in time chunks.
17. Package the browser build in Tauri.
18. Benchmark browser WebGPU against native WGPU, Burn Metal and MLX.
19. Build MediaMTX RTMP-to-WebRTC proof of concept.
20. Establish the golden-video evaluation suite.

---

# 28. Final architecture recommendation

The recommended production stack is:

```text
UI
    TypeScript + React/Svelte/Solid
    Tauri for desktop packaging

Browser media
    Mediabunny
    WebCodecs
    WebRTC
    Web Workers

Browser ML
    Burn WebGPU
    ONNX Runtime Web WebGPU

Native ML
    Burn WGPU
    Burn Metal
    Optional MLX Swift

Core engine
    Rust
    WASM in browser
    Native Rust in Tauri

GPU rendering
    wgpu
    WebGPU in browser
    Metal on macOS

Live gateway
    MediaMTX
    SRS as alternative
    WebRTC delivery

Football references
    SoccerNet
    TVCalib
    PnLCalib
    Roboflow Sports
    FootballVision
    MatchVision
    Tryolabs soccer-video-analytics
    ByteTrack
```

The most important boundary is:

```text
Replaceable perception models
            ↓
Stable observations
            ↓
Platform-owned Rust match-state engine
            ↓
Stable football analytics and product features
```

Detectors, inference runtimes and UI frameworks will change. The canonical match-state schema, configurable pitch model, calibration logic, tracking state and football analytics engine should remain the durable centre of the platform.
