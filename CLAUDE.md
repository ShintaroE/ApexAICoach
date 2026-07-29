# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project status

This repository currently contains **design docs only** — no source code, no package manifest, no build/test
tooling exists yet. There are no build, lint, or test commands to run. When implementation starts, this file
should be updated with the actual commands (the design docs specify Python + OpenCV/FFmpeg/PaddleOCR/PyTorch
as the intended stack — see `docs/apex_ai_coaching_phase1_phase2.md` section 28).

## What this project is

Apex Legends（FPSゲーム）のプレイ動画を解析し、プレイヤーの行動をAIコーチングにつなげるサービス。
Design docs live in `docs/`:

- [`docs/apex_ai_coaching_phase1_phase2.md`](docs/apex_ai_coaching_phase1_phase2.md) — 全体方針とPhase1(動画→データ)/Phase2(データ→イベント)の詳細設計
- [`docs/apex_ai_coaching_poc_steps.md`](docs/apex_ai_coaching_poc_steps.md) — 上記のSTEP1〜10を目視確認可能な単位まで細分化したPoC開発順序（STEP0の環境構築から開始）

Read both before starting implementation work; the poc_steps doc is the actionable checklist, the
phase1_phase2 doc has the rationale and design decisions behind each step.

## Overall architecture (planned)

The system is deliberately layered instead of using one end-to-end "understand the whole video" model.
Each layer is independently debuggable and swappable:

```
動画 (video)
  → Apex専用の状態抽出 (state extraction, per-frame)
  → 時系列データ (FrameState time series)
  → イベント化 (event detection: FIRE, RELOAD, DAMAGE, SHIELD_BREAK, HEAL...)
  → 評価 (play evaluation)
  → LLMによる説明・コーチング (LLM-generated coaching text)
```

Roadmap phases (see doc section 1): Phase 1 動画→データ, Phase 2 データ→イベント, Phase 3 イベント→評価,
Phase 4 プロとの比較, Phase 5 サービス化. Current work is confined to Phase 1/2 PoC.

### Key design principles to preserve when implementing

- **Existing models over custom models**: use OSS/pretrained models (FFmpeg/OpenCV, PaddleOCR, ResNet/
  EfficientNet/MobileNet, RT-DETR, ByteTrack) rather than training from scratch. The project's own value-add
  is the Apex-specific state extraction, event definitions, evaluation rules, and pro-comparison data — not
  the models themselves.
- **Fixed HUD assumptions for the PoC**: 1920x1080, 16:9, 60fps, Japanese UI, no streamer overlay. This lets
  ROI (Region of Interest) coordinates be hardcoded initially.
- **ROIs are stored as ratios** (`x/width`, `y/height`), not absolute pixel coordinates, so the same config
  scales to 1440p/4K later.
- **Sparse frame sampling**: analyze ~5fps, not every frame (60fps × 20min = 72,000 frames is wasteful).
  Later, sampling rate should increase dynamically during combat.
- **Confidence is tracked alongside every extracted value** (e.g. `{"value": 28, "confidence": 0.96}`) so
  low-confidence frames can be excluded from event detection (`confidence < 0.7` → don't use for events).
- **Temporal smoothing / never judge from a single frame**: OCR and vision noise is expected (e.g. a single
  misread ammo value). Event detectors must look at a window of frames (e.g. `states[i-5:i+5]`), use
  median/moving-average filtering, and apply domain constraints (e.g. ammo value can't exceed the equipped
  weapon's magazine capacity).
- **Events use start/end + confidence + metadata**, not single timestamps, and are derived from state
  transitions via small state machines (e.g. IDLE ↔ FIRING keyed off ammo decreasing/stabilizing; IDLE ↔
  HEALING keyed off a dedicated healing-UI ROI classifier since shield-regen alone can't distinguish
  Battery/Cell/Shield Swap).
- **No DB for the PoC** — state and event output is JSONL (`states.jsonl`, `events.jsonl`).

### Planned project layout (doc section 27, not yet created)

```
apex-ai/
├─ videos/            sample input videos
├─ config/            hud_1080p.yaml — ROI definitions etc.
├─ src/
│   ├─ video/         reader.py, frame_sampler.py
│   ├─ vision/        roi.py, ammo.py, health.py, weapon.py, healing.py
│   ├─ states/        models.py (FrameState), smoother.py
│   ├─ events/        fire.py, reload.py, damage.py, heal.py
│   └─ main.py
├─ output/            states.jsonl, events.jsonl
└─ tests/
```

Target PoC CLI: `python analyze.py apex.mp4` producing a timestamped event log (FIRE_START, TAKE_DAMAGE,
SHIELD_BREAK, FIRE_END, RELOAD, ...).
