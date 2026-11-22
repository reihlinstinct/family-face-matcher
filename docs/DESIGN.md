# Family Face Matcher — Design

Status: draft for review (issue #1)
Date: 2026-11-22

## 1. Purpose

A free, offline, local-only command-line tool that scans a folder tree of
family photos, detects and clusters the faces it finds, and compares each
cluster against a reference set of known people. The output is a review
report (HTML + CSV + JSON) that says, per cluster: "these faces look like
reference identity X" with a confidence band.

Everything the tool produces is a **suggestion for a human to review**.
The tool:

- never labels, renames or modifies a photo;
- never writes XMP/EXIF or any metadata;
- never calls Geni, any genealogy site, or any network endpoint at all;
- never uploads or shares anything.

The user reviews the report and decides what to do with each suggestion.
Any action on Geni stays with the existing user-run upload flow; this tool
has no Geni integration and never will have one without a separate design.

## 2. Why a new tool (relation to wd-face-recognition)

`wd-face-recognition` is the always-on app that lives on the NAS and serves
a web UI on the device. This tool is a one-shot **batch analysis** that runs
on a desktop Linux machine (via Podman/Docker) against an exported or
mounted photo tree, built for one question: *which known person does each
group of faces look like?* Embedding spaces differ between the two
projects, so cross-project reconciliation would mean re-computation, not
shared vectors.

## 3. Engine survey (free, local-run, open source)

| Project | Licence | What it is | Verdict |
| --- | --- | --- | --- |
| [OpenCV Zoo](https://github.com/opencv/opencv_zoo): YuNet detection + SFace recognition | **YuNet model: MIT; SFace model: Apache-2.0** (per-model LICENSE files in the zoo) | Face detection (`cv2.FaceDetectorYN`) and recognition (`cv2.FaceRecognizerSF`) models running in OpenCV's dnn module; SFace reported at 0.994 accuracy on the zoo's evaluation | **Pick** — licences cover the model artifacts themselves, free for any use |
| [InsightFace](https://github.com/deepinsight/insightface) | Code: MIT. Pretrained models: **non-commercial research only** | Python library, state-of-the-art detection (SCRFD) + recognition (ArcFace, `buffalo_l`) | Rejected: it is not established that private family genealogy qualifies as research under the weights terms (review finding P2-1) |
| [DeepFace](https://github.com/serengil/deepface) | MIT (code); each wrapped model has its own weights licence | Wrapper over many models (VGG-Face, Facenet, ArcFace…), TensorFlow/Keras stack | Rejected: heavy TF dependency, lower default accuracy, weights licences no better |
| [facenet-pytorch](https://github.com/timesler/facenet-pytorch) | Code: MIT; **weight artifacts carry no explicit licence** (ported from davidsandberg/facenet; the training datasets carry their own terms) | PyTorch FaceNet | Rejected: unclear weights licensing (review finding P2-2) |
| [CompreFace](https://github.com/exadel-inc/CompreFace) | Apache-2.0 | Multi-container Docker REST service | Rejected: several always-on services for what is a one-shot batch job |
| [immich](https://github.com/immich-app/immich) / [PhotoPrism](https://github.com/photoprism/photoprism) / LibrePhotos | AGPL-3.0 | Full self-hosted photo platforms (immich's ML is itself InsightFace-based) | Rejected: adopting a whole platform just for clustering; AGPL constrains reuse |
| [face_recognition](https://github.com/ageitgey/face_recognition) | MIT | dlib-based library | Rejected: older-generation accuracy, slow on CPU for large libraries |
| [digiKam](https://www.digikam.org/) | GPL | Desktop photo manager with face workflow | Rejected: manual GUI workflow, no automatable match pipeline |

### Pick: OpenCV Zoo — YuNet (detection) + SFace (recognition)

- **Licence (verified per model, 2026-11-22):** the YuNet model carries an
  MIT licence and the SFace model an Apache-2.0 licence, each in its model
  directory in OpenCV Zoo. Unlike InsightFace, these terms cover the model
  artifacts themselves and allow any use, commercial included. SFace is
  reported at 0.994 accuracy on the zoo's own evaluation.
- **Why:** fully permissive licensing with primary-source evidence, which
  resolves the review licensing findings by construction; both models run
  in OpenCV's dnn module, so the only heavy dependency is
  `opencv-python-headless` — CPU-friendly, no TensorFlow/PyTorch; ONNX
  model files are downloaded once by the user at image build / first
  setup and are never redistributed in this repo.
- **No restricted models anywhere:** InsightFace (`buffalo_l`) was the
  first pick and the owner approved its weights for private family use
  (recorded 2026-11-22), but its terms do not clearly establish that
  private family genealogy qualifies as research. Rather than gate a
  restrictive model behind an acknowledged-risk option, the design drops
  InsightFace entirely; the recorded decision is kept here for history
  and is moot. The permissive YuNet + SFace stack is the only engine.
- **Model pinning:** the exact model files, source revision and hashes
  are pinned, and the hash is verified after every download (CI also
  re-verifies the pin file):

  | File | Source (opencv_zoo @ `48b10fa505aeb51fbd127fc60a5c660040e823b7`) | SHA-256 | Size |
  | --- | --- | --- | --- |
  | `face_detection_yunet_2023mar.onnx` | `models/face_detection_yunet/` | `8f2383e4dd3cfbb4553ea8718107fc0423210dc964f9f4280604804ed2552fa4` | 232,589 B |
  | `face_recognition_sface_2021dec.onnx` | `models/face_recognition_sface/` | `0ba9fbfa01b5270c96627c4ef784da859931e02f04419c829e83484087c34e79` | 38,696,353 B |

## 4. Pipeline

```mermaid
flowchart LR
    A[Photo folder tree\nread-only] --> B[scan\nwalk, hash, dedupe]
    B --> C[detect\nYuNet faces + landmarks]
    C --> D[embed\nSFace 128-d vectors]
    D --> E[(local cache\nSQLite + parquet\ncheckpoint every N)]
    E --> F[cluster\nHDBSCAN, cosine]
    G[references/\none folder per identity] --> H[reference centroid]
    F --> I[match\nmedoid vs centroid]
    H --> I
    I --> J[report\nHTML + CSV + JSON\nsuggestions only]
```

Stages:

1. **scan** — walk the input tree (JPEG/PNG; HEIC via an optional extra),
   content-hash each file so re-runs skip known photos. Never writes to the
   input tree.
2. **detect** — YuNet face detection (`cv2.FaceDetectorYN`) with
   landmarks; faces below a configurable pixel size/blur threshold are
   recorded as "too small" and skipped, not guessed.
3. **embed** — SFace 128-dimensional embedding (`cv2.FaceRecognizerSF`)
   per aligned face crop.
4. **cache** — embeddings, face boxes and per-photo status in a local
   SQLite + parquet store under the output directory; checkpoint every
   20 photos so an interrupted run resumes; a run can be killed and
   restarted freely. Each stage has its own fingerprint instead of one
   all-input fingerprint per entry:

   - **detection fingerprint** (covers stored face boxes and per-photo
     status): photo content hash + YuNet model file SHA-256 + detection
     settings (score/NMS thresholds, input size, minimum face size, blur
     threshold) + detection-preprocessing version.
   - **embedding fingerprint** (covers stored embeddings): the photo's
     current detection fingerprint + SFace model file SHA-256 +
     embedding-preprocessing version + embedding-relevant config.

   A changed detection fingerprint invalidates the stored boxes/status
   **and** every embedding for that photo: embeddings are derived from
   the detection output, so whenever detection inputs change (model,
   settings, or preprocessing) the photo is re-detected and then
   explicitly re-embedded before it can match again. A changed embedding
   fingerprint (recognizer model, embedding preprocessing, or embedding
   config) invalidates embeddings only and re-embeds from the existing
   boxes. Never a silent stale match.
5. **cluster** — HDBSCAN over cosine distance; noise faces stay unclustered
   (reported as singletons) rather than forced into a group.
6. **match** — each cluster's medoid is compared to every reference
   identity's centroid. Bands (defaults, tunable in config):
   `cosine >= 0.50` "likely match", `0.35–0.50` "possible",
   `< 0.35` no suggestion, calibrated for SFace's cosine score. These
   bands are **unvalidated starting
   points**. The implementation must expose both thresholds in config and
   ship a validation test: a hand-labelled synthetic fixture set run
   through the matcher, asserting the bands separate matches from
   non-matches as expected, with the measured precision recorded in the
   test output. Defaults are only finalised after the first real run
   (open question 1).
7. **report** — static HTML page per cluster showing face crops and the
   suggested identities side by side, plus CSV and JSON exports. Labels in
   Hebrew and English from a single strings file (RTL correct).

## 5. Reference set format

```
references/
  <person-label-a>/   # one folder per known person
    img1.jpg
    img2.jpg
  <person-label-b>/
    img1.jpg
```

`<person-label>` is whatever the user chooses — a Geni profile ID, initials,
or any opaque tag. The tool never requires or validates real names, and the
repo never contains reference photos or labels from the real family.
3–10 clear, front-facing photos per person give the best centroids.

## 6. Privacy and offline guarantees

- No network: the runtime never imports a socket-using module. This is a
  **planned guarantee, delivered and verifiable only in the
  implementation PR**: a CI test asserting the package performs no
  network calls (import scan + a runtime socket guard that hard-fails if
  anything opens a connection) is an acceptance criterion of the scaffold
  PR (tracked in issue #3), not of this design PR. Model
  weights are fetched only at image build / first setup, never during a
  scan.
- All artifacts (cache, crops, reports) stay under the user-chosen output
  directory on the local disk.
- No telemetry, no analytics, no third-party calls.
- The public repo contains no personal data: tests use synthetic or
  generated face images only — no real photos of anyone, living or
  deceased, in the repo, fixtures or CI.

## 7. Stack and packaging

- Python 3.11+ (oldest still-supported), `pyproject.toml`, `src/` layout,
  type hints, ruff + mypy clean.
- Typer CLI: short `--help`, detailed man page packaged with it.
- Dependencies: `opencv-python-headless` (detection + recognition via
  the dnn module), `pillow`, `numpy`, `scikit-learn`, `hdbscan`, `typer`,
  `rich` (progress). An engine interface isolates the default backend
  (YuNet + SFace) so the backend can be swapped without pipeline changes.
  Model files are pinned by exact name, source revision and SHA-256 (see
  section 3).
- Container image (Dockerfile) so the user runs one `podman run` command
  with two mounted volumes (photos read-only, output read-write) and
  installs nothing on the host.
- CPU by default; optional CUDA extra. Thread count configurable, default
  capped below total cores so the machine stays usable.
- Logs everywhere, with a `--debug` flag (off by default, never logs image
  content); live progress reporting so long scans never look stuck.

## 8. Testing and CI plan

- Unit tests per stage; functional test on a small fixture set of
  synthetic/generated faces only asserting that two known identities
  cluster apart and match their own references; regression test per bug.
- Coverage floor 80%, measured in CI.
- CI: ruff, mypy, pytest with per-test summary in the Actions job summary
  (skips say why), bandit, pip-audit, CodeQL, folder-structure manifest
  enforcement, doc↔code consistency check, container logic test (suite runs
  inside the built image). **None of these exist yet** — they are
  acceptance criteria of the scaffold PR (issue #3), and each lands as
  verifiable CI there.
- PR-scoped fast tests; full suite weekly. Jobs fail fast when a required
  resource is missing.

## 9. Repo standards checklist (from day one)

- [x] Issue per change, atomic PR per issue, labels on issues and PRs
- [ ] CI + status badges in README; README kept current with every change
- [x] SECURITY.md (GitHub private vulnerability reporting), Code of Conduct
- [x] FUNDING.yml (PayPal), dependabot (pip + actions)
- [ ] Folder-structure manifest enforced in CI; nothing loose in the root
- [ ] CHANGELOG + semver releases
- [ ] CodeRabbit on this public repo; review comments absorbed

## 10. Open questions for the owner

1. After the first real run: tune the 0.50 / 0.35 match bands on real
   family photos?
2. Bootstrap the reference set from Geni profile photos? That would be a
   separate, user-approved read run in the existing upload-tool flow — this
   repo itself never talks to Geni.
3. Hebrew-first or English-first report UI? (Both ship; which is default.)

## 11. Milestones

1. **M1 — skeleton:** repo standards, CLI that scans and caches detections.
2. **M2 — clustering:** clusters + HTML report, no matching.
3. **M3 — matching:** reference set + suggestion bands + CSV/JSON export.
4. **M4 — hardening:** thresholds tuned on a real run, docs, v0.1.0 release.
