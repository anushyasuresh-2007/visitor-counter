# Katomaran Visitor Counter Challenge — Results

## Overview

This document summarizes the verified direct-run (`run.py`), evaluator scorecard (`eval.py`), and integrity audit results for the Visitor Counter pipeline using `config.json` and the original ONNX models (`yolov8n-face.onnx` and `w600k_mbf.onnx`).

No official hackathon score or ground-truth accuracy is claimed; `eval.py` performs label-free output completeness/consistency checks and resource telemetry only.

---

## Direct-Run Comparison (`run.py` on `record_20250620_183903.mp4`)

All three runs on `record_20250620_183903.mp4` processed all **1502 frames** and identified the exact same **6 unique visitors** with **6 entry** and **6 exit** events.

| Metric | Baseline (`output`) | Optimized (`output_optimized`) | Final (`output_final`) | Baseline → Final |
|---|---:|---:|---:|---:|
| Frames read / processed | 1502 / 1502 | 1502 / 1502 | 1502 / 1502 | Unchanged |
| Unique visitors | 6 | 6 | 6 | Unchanged |
| Wall time (`wall_s`) | 465.03 s | 351.27 s | 285.91 s | **-179.12 s (-38.5%)** |
| Throughput (`fps`) | 3.23 | 4.28 | 5.25 | **+2.02 FPS (+62.5%)** |
| p50 latency (`latency_ms_p50`) | 2165.8 ms | 376.0 ms | 275.2 ms | **-1890.6 ms (-87.3%)** |
| p95 latency (`latency_ms_p95`) | 7077.0 ms | 3217.5 ms | 2897.8 ms | **-4179.2 ms (-59.0%)** |
| Max latency (`latency_ms_max`) | 11230.4 ms | 6435.6 ms | 3941.0 ms | **-7289.4 ms (-64.9%)** |

---

## Run Details

### 1. Baseline Run (`output`)
- **Frames:** 1502
- **Unique visitors:** 6
- **Wall time:** 465.03 seconds
- **FPS:** 3.23
- **p50 latency:** 2165.8 ms
- **p95 latency:** 7077.0 ms
- **Maximum latency:** 11230.4 ms

### 2. Optimized Run (`output_optimized`)
Low-risk optimizations applied without altering detection, recognition, tracking, or threshold settings:
- Reduced `PREFETCH_FRAMES` from `8` to `2` in `vcount/pipeline.py` (preserving non-dropping frame ordering and latency semantics while eliminating excessive queue-wait latency).
- Added a safe early return in `Store.flush()` in `vcount/store.py` when there are no pending crops, no pending JSONL lines, and no active SQLite transaction.

Results:
- **Frames:** 1502
- **Unique visitors:** 6
- **Wall time:** 351.27 seconds
- **FPS:** 4.28
- **p50 latency:** 376.0 ms
- **p95 latency:** 3217.5 ms
- **Maximum latency:** 6435.6 ms

### 3. Final Run (`output_final`)
Bug fix applied in `vcount/pipeline.py`:
- Retained a reference to the latest frame (`self._last_frame`) in `Pipeline` and called `self.store.save_frame(self._last_frame, ev)` inside `Pipeline.finish()` so end-of-stream exit events also write their full-frame PNG snapshot (`6_exit_58.88.png`).

Results:
- **Frames:** 1502
- **Unique visitors:** 6
- **Wall time:** 285.91 seconds
- **FPS:** 5.25
- **p50 latency:** 275.2 ms
- **p95 latency:** 2897.8 ms
- **Maximum latency:** 3941.0 ms

---

## Final Audit (`output_final`)

All read-only integrity checks passed:
- `events.jsonl`: 12 valid JSON lines (6 `entry`, 6 `exit`), all required fields present (`face_id`, `event`, `video_time_s`, `bbox`, `crop`).
- `events.log`: 6 visitor registrations, 6 `entry` events, and 6 `exit` events.
- `visitors.db`: `PRAGMA integrity_check` returned `ok`; 6 `faces` rows and 12 `events` rows (1 `entry` and 1 `exit` per visitor).
- **Entry & exit crops:** All 12 JPEG crops exist and decode cleanly.
- **Full-frame PNGs:** All 12 expected PNG snapshots (including `6_exit_58.88.png`) exist and decode cleanly.
- `metrics.json`: All required fields present and consistent with terminal output (`1502 frames at 5.25 fps`).
- **Cross-run consistency:** Identical 6 visitors and 12 event records across `output`, `output_optimized`, and `output_final`.

---

## Additional Video Tests (`run.py`)

Three additional recordings were processed sequentially with `run.py` and `config.json`:

| Video | Output Folder | Frames | FPS | Wall Time | Unique Visitors | Latency (p50 / p95 / max) |
|---|---|---:|---:|---:|---:|---|
| `record_20250620_184049.mp4` | `output_test_184049` | 1502 | 4.08 | 368.10 s | 2 | 373.0 / 3418.6 / 6662.2 ms |
| `record_20250620_184302.mp4` | `output_test_184302` | 1502 | 3.58 | 419.92 s | 1 | 379.5 / 3547.4 / 6703.2 ms |
| `record_20250620_184403.mp4` | `output_test_184403` | 1502 | 5.44 | 276.29 s | 2 | 383.8 / 2517.4 / 4836.3 ms |

All seven read-only integrity checks (`events.jsonl`, `events.log`, `visitors.db` `PRAGMA integrity_check`, JPEG crops, full-frame PNGs, `metrics.json`, and cross-artifact consistency) passed for each of the three additional videos (`output_test_184049`, `output_test_184302`, `output_test_184403`).

---

## Evaluator Scorecard (`eval.py` on `record_20250620_183903.mp4` → `scorecard_out`)

Direct `run.py` metrics measure in-process pipeline execution (`metrics.json`), whereas `eval.py` launches `run.py` as a separate subprocess, samples external CPU/RSS via `psutil`, and runs label-free output validation (`scorecard.json`):

- **Output check:** `PASS` (`12` events, `6` visitors, `6` `faces` rows, `problems: []`)
- **Speed:** `3.58 fps` (`0.14x` real time vs `25.03 fps` source), end-to-end `wall_s_end_to_end`: `421.2 s` (`first tenth`: `3.51 fps`, `last tenth`: `3.97 fps`)
- **Latency:** p50 = `380.3 ms`, p95 = `4211.8 ms`, max = `6931.6 ms`
- **CPU:** `1293.9` CPU-seconds, `3.07` avg cores (`38.4%` of `8` logical cores)
- **Memory (RSS):** peak `331 MB`, growth `-37.4 MB` (`-7.61 MB/min`)

---

## Verification Notes

- `python -m compileall -q run.py eval.py vcount` exited with code `0` after the code changes.
- `pytest` collected `0` items (`no tests ran`); no unit test suite is present in the repository.

---

## Reproduction

```bash
python run.py --source data/record_20250620_183903.mp4 --config config.json --out output_final
```
