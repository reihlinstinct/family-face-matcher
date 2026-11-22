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
group of faces look like?* Both projects use the same model family
(ArcFace-class embeddings), so clusters/names can be reconciled later if we
choose to.

## 3. Engine survey (free, local-run, open source)

| Project | Licence | What it is | Verdict |
| --- | --- | --- | --- |
| [InsightFace](https://github.com/deepinsight/insightface) | Code: MIT. Pretrained models: **non-commercial research only** | Python library, state-of-the-art detection (SCRFD) + recognition (ArcFace, `buffalo_l`), ONNX Runtime CPU/GPU | **Pick** — best open accuracy, light CPU runtime, actively maintained |
| [DeepFace](https://github.com/serengil/deepface) | MIT (code); each wrapped model has its own weights licence | Wrapper over many models (VGG-Face, Facenet, ArcFace…), TensorFlow/Keras stack | Rejected: heavy TF dependency, lower default accuracy, weights licences no better |
| [facenet-pytorch](https://github.com/timesler/facenet-pytorch) | MIT, including ported weights | PyTorch FaceNet | Kept as the fully-permissive fallback if the InsightFace model licence ever becomes a problem; lower accuracy |
| [CompreFace](https://github.com/exadel-inc/CompreFace) | Apache-2.0 | Multi-container Docker REST service | Rejected: several always-on services for what is a one-shot batch job |
| [immich](https://github.com/immich-app/immich) / [PhotoPrism](https://github.com/photoprism/photoprism) / LibrePhotos | AGPL-3.0 | Full self-hosted photo platforms (immich's ML is itself InsightFace-based) | Rejected: adopting a whole platform just for clustering; AGPL constrains reuse |
| [face_recognition](https://github.com/ageitgey/face_recognition) | MIT | dlib-based library | Rejected: older-generation accuracy, slow on CPU for large libraries |
| [digiKam](https://www.digikam.org/) | GPL | Desktop photo manager with face workflow | Rejected: manual GUI workflow, no automatable match pipeline |

### Pick: InsightFace (`buffalo_l`)

- **Licence:** library code is MIT. The pretrained model weights are
  distributed for **non-commercial research purposes only** — personal,
  non-commercial family genealogy use fits that restriction. The repo never
  redistributes weights: they are downloaded once, by the user, at image
  build or first run, and cached in a local volume.
- **Why:** best-in-class open accuracy for both detection and recognition;
  ONNX Runtime runs well on CPU with no GPU and no TensorFlow/PyTorch
  install; maintained; the same model family already proven in
  `wd-face-recognition` on far weaker hardware.
- **Owner decision (required before the implementation PR):** confirm that
  personal, non-commercial family use of the InsightFace pretrained
  weights is acceptable, or switch to the facenet-pytorch fallback. The
  decision and its date will be recorded in this section.

## 4. Pipeline

```mermaid
flowchart LR
    A[Photo folder tree\nread-only] --> B[scan\nwalk, hash, dedupe]
    B --> C[detect\nSCRFD faces + landmarks]
    C --> D[embed\nArcFace 512-d vectors]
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
2. **detect** — SCRFD face detection with landmarks; faces below a
   configurable pixel size/blur threshold are recorded as "too small" and
   skipped, not guessed.
3. **embed** — ArcFace 512-dimensional embedding per face crop.
4. **cache** — embeddings, face boxes and per-photo status in a local
   SQLite + parquet store under the output directory; checkpoint every
   20 photos so an interrupted run resumes; a run can be killed and
   restarted freely.
5. **cluster** — HDBSCAN over cosine distance; noise faces stay unclustered
   (reported as singletons) rather than forced into a group.
6. **match** — each cluster's medoid is compared to every reference
   identity's centroid. Bands (defaults, tunable in config):
   `cosine >= 0.50` "likely match", `0.35–0.50` "possible",
   `< 0.35` no suggestion. These bands are **unvalidated starting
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
- Dependencies: `insightface`, `onnxruntime`, `opencv-python-headless`,
  `pillow`, `numpy`, `scikit-learn`, `hdbscan`, `typer`, `rich` (progress).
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
