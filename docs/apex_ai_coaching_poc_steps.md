# Apex AIコーチング PoC開発ステップ（詳細版）

[apex_ai_coaching_phase1_phase2.md](./apex_ai_coaching_phase1_phase2.md) の「29. 最初のPoC開発順序」（STEP1〜10）を、
実装してすぐ目視確認できる単位まで細分化したもの。

分割の目安：

```text
1〜2時間で実装 → すぐ目視確認できるサイズ
```

---

## STEP 0：環境構築（新規追加）

```text
0-1 Python環境 + OpenCV / FFmpeg / PaddleOCRのインストール確認
0-2 サンプル動画を1本用意し、ffprobeでwidth/height/fps/durationが取れることを確認
```

---

## STEP 1：フレーム取得

```text
1-1 OpenCVで動画を開き、総フレーム数とfpsを取得するだけのスクリプト
1-2 5fps間引きロジックを実装し、間引き後のフレーム数をログ確認
1-3 間引いたフレームを画像として保存し、目視で正しく間引けているか確認
```

---

## STEP 2：Ammo ROI切り出し

```text
2-1 1フレームで手動またはツールでAmmoの座標を決める
2-2 比率ベースのROI設定（config/hud_1080p.yaml）を定義
2-3 crop_roiを実装し、切り出し画像を保存して目視確認
```

---

## STEP 3：Ammo OCR

```text
3-1 PaddleOCR単体の動作確認（適当な画像でOCRが動くか）
3-2 前処理（grayscale / threshold / resize）を実装、処理後画像を保存して確認
3-3 1枚のROI画像に対してOCR実行、数値が取れるか確認
3-4 動画全体にループ実行し、timestamp + ammoのリストを生成
3-5 Confidence値も一緒に保持する
```

---

## STEP 4：Shield認識

```text
4-1 Shield ROIの座標決定
4-2 HSV変換 + 色抽出を1フレームで試す
4-3 ゲージ終端検出ロジックを実装、1フレームでshield_ratioが取れるか確認
4-4 動画全体にループ実行
```

---

## STEP 5：統合・保存

```text
5-1 FrameStateデータクラス定義
5-2 Ammo + ShieldをマージしてFrameState列を生成
5-3 JSONL（states.jsonl）出力
```

---

## STEP 6：精度検証

```text
6-1 検証用に100件程度サンプリング
6-2 目視で正解ラベル付け
6-3 Accuracy計算スクリプト（Ammo 95%以上 / Shield 98%以上を確認）
```

---

## STEP 7〜10：イベント判定（FIRE / DAMAGE / SHIELD_BREAK / RELOAD）

それぞれ2段階に分けて、いきなり完璧な判定ロジックを書かない。

```text
a. シンプルなルールでまず動かす
   （平滑化なし、閾値も仮置き）
↓
   誤検出を目視確認
↓
b. Temporal Smoothing / 閾値チューニング / State Machine化
```

これをFIRE・DAMAGE・SHIELD_BREAK・RELOADそれぞれに適用する。

---

## 最後：CLI統合

```text
analyze.pyでSTEP1〜10を通しで実行できるようにする
```
