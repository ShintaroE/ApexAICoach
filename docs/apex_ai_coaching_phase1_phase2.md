# Apex AIコーチングサービス 開発メモ

## 1. 目的

Apex Legendsのプレイ動画を解析し、プレイヤーの行動を時系列データ化した上で、

- 射撃
- 被弾
- アーマーブレイク
- リロード
- 回復
- 武器切替
- 味方との位置関係
- 遮蔽の使い方

などをイベントとして抽出し、最終的にプレイ評価やAIコーチングにつなげる。

全体の流れは以下。

```text
Phase 1  動画 → データ
              ↓
Phase 2  データ → プレイイベント
              ↓
Phase 3  イベント → 評価
              ↓
Phase 4  プロとの比較
              ↓
Phase 5  サービス化
```

最初から「動画を理解する巨大AI」を作るのではなく、

```text
動画
↓
Apex専用の状態抽出
↓
時系列データ
↓
イベント化
↓
評価
↓
LLMによる説明
```

という構成を目指す。

---

# 2. 基本方針

## 既存モデルを利用する

基本的には既存のOSS・学習済みモデルを利用し、必要な部分だけApex向けにFine-tuningする。

例：

```text
動画処理
→ FFmpeg / OpenCV

OCR
→ PaddleOCR

画像分類
→ ResNet / EfficientNet / MobileNet

物体検出
→ RT-DETR系 / torchvision系など

追跡
→ ByteTrack

AIフレームワーク
→ PyTorch

コーチング文生成
→ 既存LLM
```

独自性はモデルそのものよりも、

- Apex専用の状態抽出
- イベント定義
- 評価ルール
- プロとの比較データ
- プレイヤー改善履歴

に持たせる。

---

# 3. Phase 1：動画 → データ

## 3.1 Phase 1の目標

プレイ動画を、以下のような時系列データへ変換する。

```text
apex.mp4
   ↓

timestamp | HP | Shield | Ammo | Weapon

00:00     |100 |100     |28    |R301
00:01     |100 |100     |25    |R301
00:02     |100 | 72     |18    |R301
00:03     |100 | 21     | 5    |R301
00:04     |100 | 21     |28    |R301
```

最初は以下だけでもよい。

- Ammo
- Shield
- HP

武器、味方、ミニマップなどは後から追加する。

---

## 3.2 入力動画の仕様を固定する

PoCでは対応範囲を限定する。

例：

```text
解像度：1920x1080
アスペクト比：16:9
FPS：60fps
言語：日本語
HUD倍率：固定
配信者オーバーレイ：なし
```

HUD座標を固定することで解析が簡単になる。

```text
左上
→ Minimap

左下
→ Player / Teammate HP・Shield

右上
→ Squad数 / Kill Feed

右下
→ Weapon / Ammo
```

---

## 3.3 FFmpeg / ffprobeで動画情報を取得する

利用技術：

- FFmpeg
- ffprobe

取得したい情報：

- width
- height
- fps
- duration

例：

```bash
ffprobe -v error \
  -show_entries stream=width,height,r_frame_rate,duration \
  -of json apex.mp4
```

FFmpegは今後、

- デコード
- フレーム抽出
- リサイズ
- Crop
- FPS変換
- 音声分離

にも利用する。

---

## 3.4 OpenCVで動画を読む

```python
import cv2

cap = cv2.VideoCapture("apex.mp4")

fps = cap.get(cv2.CAP_PROP_FPS)

frame_index = 0

while True:
    ok, frame = cap.read()

    if not ok:
        break

    timestamp = frame_index / fps

    # 解析処理

    frame_index += 1

cap.release()
```

---

## 3.5 全フレームを解析しない

60fps動画を20分解析すると、

```text
20 × 60 × 60
= 72,000 frames
```

ある。

最初は5fps程度で十分。

```text
60fps
↓
5fps

20分動画
72,000 frames
↓
6,000 frames
```

例：

```python
analysis_fps = 5

interval = round(fps / analysis_fps)

if frame_index % interval == 0:
    analyze(frame)
```

将来的には、

```text
通常区間
→ 1〜5fps

戦闘区間
→ 10〜30fps
```

のように動的に変える。

---

# 4. ROIによるHUD分割

ROI = Region Of Interest

画面全体をAIに入れるのではなく、必要なHUD領域だけ切り出す。

```text
Frame

├─ Ammo ROI
├─ Weapon ROI
├─ HP ROI
├─ Shield ROI
├─ Teammate ROI
├─ Heal UI ROI
└─ Minimap ROI
```

例：

```python
ROIS = {
    "ammo": (1650, 850, 1900, 1050),
    "player_status": (0, 850, 700, 1080),
    "minimap": (0, 0, 350, 350),
}
```

Crop：

```python
def crop_roi(frame, roi):
    x1, y1, x2, y2 = roi
    return frame[y1:y2, x1:x2]
```

---

## 4.1 ROIは座標比率で持つ

将来的に、

```text
1920x1080
2560x1440
3840x2160
```

へ対応することを考える。

絶対座標ではなく、

```text
x / width
y / height
```

で保持する。

例：

```python
ROIS = {
    "ammo": (
        0.86,
        0.78,
        0.99,
        0.98,
    )
}
```

---

# 5. Ammo認識

最初に作る認識処理としてAmmoがおすすめ。

理由：

- 数字なので正解が分かりやすい
- FIREイベントにつながる
- RELOADイベントにつながる

処理：

```text
Ammo ROI
↓
Grayscale
↓
Threshold
↓
Resize
↓
OCR
↓
28
```

---

## 5.1 PaddleOCRを利用する

候補：

- PaddleOCR
- EasyOCR
- Tesseract

PoCではPaddleOCRを候補とする。

画像前処理例：

```python
import cv2

gray = cv2.cvtColor(ammo_roi, cv2.COLOR_BGR2GRAY)

_, binary = cv2.threshold(
    gray,
    180,
    255,
    cv2.THRESH_BINARY,
)

binary = cv2.resize(
    binary,
    None,
    fx=3,
    fy=3,
)
```

---

## 5.2 将来的には数字専用分類モデル

Apexの弾数は、

```text
0〜999程度
固定フォント
固定位置
```

なので、汎用OCRより専用モデルの方が精度が出る可能性がある。

例：

```text
[2] [8]
 ↓   ↓

Digit Classifier

↓   ↓

2   8
```

候補：

- PyTorch
- ResNet
- MobileNet
- 小型CNN

ただし最初はOCRでよい。

---

# 6. HP / Shield認識

HPやShieldは文字ではなくゲージ。

```text
████████░░
```

なのでOCRではなくOpenCVで解析する。

基本処理：

```text
Shield ROI
↓
HSV変換
↓
色抽出
↓
ゲージ長を測定
↓
Shield Ratio
```

出力例：

```python
shield_ratio = 0.74
```

---

## 6.1 単純な色面積よりゲージ終端を見る

例えば、

```text
ゲージ開始位置
↓
横方向へ探索
↓
塗られている終端を取得
```

という処理にする。

これにより、

```text
Shield = 74%
```

のようなデータを取得する。

---

# 7. Weapon認識

初期段階では武器認識は必須ではない。

実装する場合は、

```text
Weapon ROI
↓
Template Matching

または

画像分類モデル
```

を使う。

最初は使う武器5種類程度から始めてもよい。

Template Matching例：

```python
result = cv2.matchTemplate(
    weapon_roi,
    r301_template,
    cv2.TM_CCOEFF_NORMED,
)
```

精度が必要になったら、

- ResNet18
- MobileNet
- EfficientNet

などへ移行する。

---

# 8. FrameStateを定義する

Phase 1では各時刻の状態をFrameStateとして保存する。

例：

```python
from dataclasses import dataclass

@dataclass
class FrameState:
    timestamp: float

    hp: float | None
    shield: float | None

    ammo: int | None
    weapon: str | None

    teammate1_hp: float | None
    teammate2_hp: float | None
```

出力：

```json
{
  "timestamp": 31.4,
  "hp": 1.0,
  "shield": 0.72,
  "ammo": 18,
  "weapon": "R301",
  "teammate1_hp": 0.81,
  "teammate2_hp": 1.0
}
```

---

# 9. 保存形式

PoCではDBは不要。

JSONLで保存する。

```json
{"timestamp":31.2,"hp":1.0,"shield":1.0,"ammo":28}
{"timestamp":31.4,"hp":1.0,"shield":0.72,"ammo":18}
{"timestamp":31.6,"hp":1.0,"shield":0.31,"ammo":7}
```

ファイル：

```text
states.jsonl
```

---

# 10. Confidenceを保持する

画像認識には誤検出がある。

そのため、

```json
{
  "ammo": {
    "value": 28,
    "confidence": 0.96
  }
}
```

のようにConfidenceを保持する。

例：

```text
confidence < 0.7
↓
イベント解析には利用しない
```

といった制御が可能になる。

---

# 11. Temporal Smoothing

動画解析では必ずノイズが発生する。

例：

```text
28
28
28
82   ← OCRミス
27
26
```

これをそのまま使うと、

```text
28 → 82
↓
RELOAD
```

と誤判定する。

対策：

- Median Filter
- 移動平均
- 前後フレーム整合性
- Weapon Capacityによる制約

例：

```text
R301なのにAmmo=82

→ 無効データ
```

---

# 12. Phase 1 完成条件

最初のPoCでは、

```text
動画
↓
Ammo
Shield
HP
↓
時系列データ
```

が安定して取得できればよい。

例：

```text
timestamp | ammo | shield

0.0       | 28   | 1.00
0.2       | 28   | 1.00
0.4       | 27   | 0.82
0.6       | 24   | 0.51
```

ここまでできればPhase 1成功。

---

# 13. Phase 2：データ → プレイイベント

Phase 1で取得した状態データを、

```text
何が起きたか
```

へ変換する。

例：

```text
31.2 FIRE_START
32.1 TAKE_DAMAGE
32.8 SHIELD_BREAK
33.8 FIRE_END
34.2 RELOAD
36.2 BATTERY_START
41.1 BATTERY_END
```

---

# 14. Eventモデル

例：

```python
from dataclasses import dataclass

@dataclass
class GameEvent:
    event_type: str
    start_time: float
    end_time: float | None

    confidence: float
    metadata: dict
```

---

# 15. 最初に定義するイベント

最初は以下程度で十分。

```text
FIRE_START
FIRE_END

RELOAD

TAKE_DAMAGE
SHIELD_BREAK

HEAL_START
HEAL_END

WEAPON_SWITCH
```

---

# 16. FIRE検出

Ammoが、

```text
28
27
23
19
14
```

と継続的に減少した場合、

```text
FIRE_START
```

と判断する。

単発の変化だけでは判定しない。

例：

```python
if ammo_drop_count >= 2:
    firing = True
```

---

# 17. FIRE_END

Ammoが減少していた状態から、

```text
19
15
10
10
10
10
```

のように一定時間変化しなくなれば、

```text
FIRE_END
```

とする。

例：

```text
最後のAmmo減少から0.5秒以上変化なし
↓
FIRE_END
```

---

# 18. State Machineを使う

FIREイベントは状態機械で管理する。

```text
             Ammo Down
IDLE ----------------------> FIRING

 ^                            |
 |                            |
 +----------------------------+
       Ammo Stable
```

これにより処理が整理しやすくなる。

---

# 19. RELOAD検出

例：

```text
Ammo

3
3
3
28
```

ならReload候補。

ただしWeapon Switchと区別する必要がある。

条件例：

```text
weapon_before == weapon_after

AND

ammo increases significantly
```

例：

```python
if (
    previous.weapon == current.weapon
    and current.ammo > previous.ammo + 5
):
    reload_event = True
```

---

# 20. DAMAGE検出

Shieldが、

```text
100
100
82
55
31
```

と減少した場合、

```text
TAKE_DAMAGE
```

と判断する。

例：

```python
delta = current.shield - previous.shield

if delta < -0.05:
    damage = True
```

---

# 21. SHIELD_BREAK

Shieldが、

```text
0.31
0.12
0.00
```

となった瞬間、

```text
SHIELD_BREAK
```

とする。

条件：

```text
previous.shield > 0
AND
current.shield == 0
```

---

# 22. Heal検出

Shieldが回復しただけでは、

```text
Battery
Cell
Shield Swap
```

の区別ができない。

そこでHealing UI専用ROIを追加する。

```text
Healing ROI
↓
画像分類
↓
NONE
BATTERY
CELL
MEDKIT
SYRINGE
PHOENIX
```

これにより、

```text
HEAL_START
type = BATTERY
```

などを判定する。

---

# 23. Heal State Machine

```text
IDLE

↓

Healing UI Detected

↓

HEALING

↓

Healing UI Disappears

↓

IDLE
```

これにより、

```text
HEAL_START
HEAL_END
```

を取得する。

---

# 24. 単一フレームで判断しない

重要な原則。

例えば、

```text
26
25
8
23
22
```

となった場合、

8はOCRミスの可能性が高い。

そのためイベント検出では、

```python
detect_fire(states[i-5:i+5])
```

のように前後フレームを見る。

---

# 25. Phase 2の出力例

FIRE：

```json
{
  "type": "FIRE",
  "start": 31.2,
  "end": 33.8,
  "metadata": {
    "weapon": "R301",
    "ammo_start": 28,
    "ammo_end": 5
  }
}
```

SHIELD_BREAK：

```json
{
  "type": "SHIELD_BREAK",
  "start": 32.8,
  "metadata": {
    "shield_before": 0.22
  }
}
```

HEAL：

```json
{
  "type": "HEAL",
  "start": 36.2,
  "end": 41.1,
  "metadata": {
    "item": "shield_battery"
  }
}
```

---

# 26. Phase 2 完成条件

以下のイベントを動画から復元できればPoCとして十分。

```text
FIRE
DAMAGE
SHIELD_BREAK
RELOAD
HEAL
```

例：

```text
31.2 FIRE_START
32.1 TAKE_DAMAGE
32.8 SHIELD_BREAK
33.8 FIRE_END
34.2 RELOAD
36.2 BATTERY_START
41.1 BATTERY_END
```

---

# 27. プロジェクト構成案

```text
apex-ai/
│
├─ videos/
│   └─ sample01.mp4
│
├─ config/
│   └─ hud_1080p.yaml
│
├─ src/
│
│   ├─ video/
│   │   ├─ reader.py
│   │   └─ frame_sampler.py
│   │
│   ├─ vision/
│   │   ├─ roi.py
│   │   ├─ ammo.py
│   │   ├─ health.py
│   │   ├─ weapon.py
│   │   └─ healing.py
│   │
│   ├─ states/
│   │   ├─ models.py
│   │   └─ smoother.py
│   │
│   ├─ events/
│   │   ├─ fire.py
│   │   ├─ reload.py
│   │   ├─ damage.py
│   │   └─ heal.py
│   │
│   └─ main.py
│
├─ output/
│   ├─ states.jsonl
│   └─ events.jsonl
│
└─ tests/
```

---

# 28. 技術選定

Phase 1・2では以下で十分。

```text
Python
FFmpeg
OpenCV
NumPy
PaddleOCR
PyTorch
torchvision
dataclass / Pydantic
```

DBやWebアプリはまだ不要。

---

# 29. 最初のPoC開発順序

## STEP 1

動画から5fpsでフレーム取得。

```text
apex.mp4
↓
frames
```

---

## STEP 2

Ammo ROIを切り出す。

```text
Frame
↓
Ammo ROI
```

---

## STEP 3

Ammo OCR。

```text
0.0 28
0.2 28
0.4 27
0.6 24
```

---

## STEP 4

Shield認識。

```text
0.0 100%
0.2 100%
0.4 82%
0.6 51%
```

---

## STEP 5

Ammo + Shieldを統合。

```text
timestamp, ammo, shield
```

---

## STEP 6

100件程度を目視検証。

目標例：

```text
Ammo Accuracy
95%以上

Shield Accuracy
98%以上
```

---

## STEP 7

FIRE判定。

```text
Ammo減少
↓
FIRE
```

---

## STEP 8

DAMAGE判定。

```text
Shield減少
↓
DAMAGE
```

---

## STEP 9

SHIELD_BREAK判定。

```text
Shield > 0
↓
Shield = 0

→ SHIELD_BREAK
```

---

## STEP 10

RELOAD判定。

```text
Ammo急増
+
Weapon維持

→ RELOAD
```

---

# 30. 最初のゴール

PoC段階では、

```bash
python analyze.py apex.mp4
```

を実行して、

```text
[00:18.3] FIRE_START
[00:19.2] TAKE_DAMAGE
[00:20.1] SHIELD_BREAK
[00:21.4] FIRE_END
[00:22.0] RELOAD
```

のように出れば成功。

---

# 31. Phase 3以降の方向性

Phase 1・2ができた後、

```text
Phase 3
イベント → 評価
```

へ進む。

例：

```text
SHIELD_BREAK
↓
2秒以上FIRE継続

→ アーマーが割れた後も撃ち合い継続
```

その後、

```text
Phase 4
プロとの比較
```

へ進み、

```text
一般プレイヤー
vs
Predator
vs
Pro
```

で、

- 被弾後の遮蔽移動
- 回復開始時間
- 戦闘継続時間
- 味方との距離

などを比較する。

最終的に、

```text
Phase 5
サービス化
```

として、

```text
動画アップロード
↓
解析
↓
イベント
↓
評価
↓
改善提案
↓
該当シーン再生
```

をWebサービスにする。

---

# 32. 重要な考え方

このサービスでは、

```text
AIが動画を全部理解する
```

ことを最初の目標にしない。

重要なのは、

```text
動画
↓
状態
↓
イベント
↓
評価
```

の各レイヤーを分離すること。

これにより、

- 誤検出箇所が分かる
- デバッグしやすい
- モデル変更が容易
- 評価ロジックを説明できる
- 将来的に独自モデルへ移行しやすい

というメリットがある。

まずは、

> 動画から「撃った」「被弾した」「アーマーが割れた」を正確に復元できるか

を検証するところから始める。
