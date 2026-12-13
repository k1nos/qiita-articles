---
title: ついに実機を導入：SO-101（組み立て済み）を RTX 4070 + LeRobot で模倣学習させるまで
tags:
  - LeRobot
  - SO-101
  - 模倣学習
  - ロボットアーム
  - RTX4070
private: false
updated_at: '2026-12-14T07:30:49+09:00'
id: 722dda02b936772e78da
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---


# 1. はじめに

前回の記事「[実機なしで SO-101 を強化学習する](https://qiita.com/k1nos/items/8fb2436e24f1b30e4c22)」では、Isaac Lab 3.0.0 のシミュレーションで、SO-101 の手先を目標の位置まで動かす課題（Reach）を強化学習させました。

今回は、実機の SO-101 を使います。Hugging Face の LeRobot で、**人が操作した動きを真似させる学習（模倣学習）** を試しました。
手順は「テレオペ → 収録 → 学習 → 評価」の順です。最後に、前回のシミュレーションでの強化学習と比べて、何が違ったかをまとめます。

![リーダー（黒）を手で動かすと、フォロワー（白）が同じように動く（テレオペ）](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/4472357/bdef37fb-4435-49ac-9cb8-69576f4ec5b9.gif)

## この記事でわかること

- 組み立て済みの SO-101 キットを、Ubuntu の PC で動かすまでの手順
- リーダー（黒）でフォロワー（白）を操作して、データを収録する方法
- RTX 4070（12GB）1 枚で学習したときの時間と GPU の使用状況
- 実機で評価したときの成功率と、失敗のパターン
- シミュレーションの強化学習と、実機の模倣学習の違い

# 2. 環境

| 項目 | 内容 |
|---|---|
| OS | Ubuntu 24.04.5 LTS（X11）、カーネル 7.0.0-44（HWE） |
| CPU / RAM | Core i5-12400 / 32GB |
| GPU | GeForce RTX 4070（12GB）、ドライバ 595.99.02 / CUDA 13.2 |
| Python | 3.12.13（uv が管理する Python で作った専用の仮想環境） |
| LeRobot | 0.7.0 |
| PyTorch | 2.15.0+cu132（CUDA 13.2） |
| ffmpeg | 6.1.1（Ubuntu 24.04 の apt 版、6.1.1-3ubuntu5） |
| ロボット | SO-101 オープンソースロボットアームキット Pro 版（組み立て済）。リーダー（黒）＋フォロワー（白） |
| カメラ | キット付属の USB カメラ（32×32mm、手首）＋ ロジクール C920（正面） |

# 3. 購入と準備

## 組み立て済みを選んだ理由

作業時間を短くするためです。アーム本体、ケーブルなどの付属品、外装をそれぞれ調達して組み立ててからだと、模倣学習に取りかかるまでに時間がかかります。

実際には、組み立て済みでも、付属のビスの長さが合わない、手首カメラを留めるナットが入っていない、といった細かいトラブルがありました。それでも、自分で対処する作業を最低限にできたのは良かった点です。

## 購入したもの

| 品名 | 用途 | 価格 |
|---|---|---|
| SO-101 オープンソースロボットアームキット Pro 版（組み立て済）（秋月電子 132018） | リーダー（黒）＋フォロワー（白） | ¥72,800 |
| AC アダプター 12V 2A（M120200-A010JP） | フォロワー（白）用 | ¥1,230 |
| AC アダプター 5V 4A（ATS024T-W050U） | リーダー（黒）用 | ¥1,650 |
| **合計** | | **¥75,680** |

キットには、32×32mm の USB カメラ、Servo Driver Board ×2、USB Type-C ケーブル ×2、DC ジャック付きケーブル ×2、ドライバー、クランプ ×4、マウスマットが入っています。**AC アダプターは付属しない**ので、別に用意します。

## 電源の注意（5V と 12V）

:::note warn
**フォロワー（白）は 12V、リーダー（黒）は 5V** のサーボです。アダプターを取り違えないように、アダプターに印を付けておきます。
:::

汎用品のアダプターを使う場合は、次を満たすものを選びます。

- プラグ: 5.5mm × 2.1mm、センタープラス、PSE マーク付き
- 12V（白）: 2A 以上
- 5V（黒）: 3A 以上（4A を推奨）

最初に電源を入れるときと、キャリブレーションをするときは、すぐにコンセントを抜ける状態にしておきました。

## 机に固定する

組み立て済みなので、やることは机への固定と配線だけです。

- 2 本とも、付属のクランプ（1 本につき 2 個）で天板の奥の縁に固定し、土台の間は 60cm ほど離しました。フォロワーが腕を伸ばしても、リーダーに当たらない距離です
- リーダーは手元側（PC の隣）、フォロワーは右に置き、フォロワーの手前を作業スペースにしました
- ケーブルは天板の上を低く通し、関節の動く範囲にかからないようにしました
- USB-C は 2 本とも PC の背面に直接差しました。USB-C はデータ用なので、電源は AC アダプターから別に取ります

壁との間が狭い配置ですが、この机ではこれが限界でした。これが後のキャリブレーションで効いてきます。

# 4. セットアップ

## LeRobot を入れる

AI 関係のプロジェクトは、1 つの作業フォルダ（できれば OS とは別のディスク）にまとめておくと、容量の管理やバックアップがしやすくなります。LeRobot もそこに置きます。以下、この作業フォルダを `$AI_ROOT` と書きます。システムの Python（apt で入れた 3.12.3）は使わず、uv で専用の仮想環境を作ります。
2026 年 12 月時点の LeRobot は、Python 3.12 以上・PyTorch 2.10 以上が必要です。

uv で入れる場合は、動画の読み書きに使う ffmpeg を apt で入れておきます。

```bash
sudo apt install ffmpeg
```

LeRobot は、キャリブレーションと収録したデータセットを `HF_HOME` の下に保存します（未設定なら `~/.cache/huggingface`）。データセットは動画を含んで大きくなるので、LeRobot を使うときだけ `HF_HOME` を作業フォルダに向ける `env.sh` を作りました。`~/.bashrc` は変えないので、ほかの環境には影響しません。

```bash:$AI_ROOT/robotics/lerobot/env.sh
# LeRobot 用。作業の始めに、このファイルを source する
export AI_ROOT=/path/to/ai   # 自分の作業フォルダに合わせる
export HF_HOME=$AI_ROOT/cache/huggingface
export UV_CACHE_DIR=$AI_ROOT/.uv-cache
source $AI_ROOT/robotics/lerobot/.venv/bin/activate
```

```bash
export AI_ROOT=/path/to/ai   # 自分の作業フォルダに合わせる
mkdir -p $AI_ROOT/robotics/lerobot && cd $AI_ROOT/robotics/lerobot
uv venv --python 3.12 --python-preference only-managed   # システムの Python ではなく uv が管理する 3.12 を使う
source env.sh
uv pip install "lerobot[core_scripts,feetech,training]==0.7.0"
```

v0.7.0 の基本のインストールは最小限なので、使う機能に合わせて追加パッケージを指定します。

| 追加パッケージ | 用途 |
|---|---|
| `feetech` | SO-101 のサーボ（Feetech 製）を動かす |
| `core_scripts` | 収録などのコマンド（Rerun の表示を含む） |
| `training` | 方策の学習 |

:::note warn
最初は `lerobot[feetech]` だけを入れていました。このとき `lerobot-info` を見ると、`Datasets version` と `Torchcodec version` が `N/A` になっていて、収録や学習に必要なライブラリが入っていませんでした。`core_scripts` と `training` を追加すると、datasets 5.2.0、torchcodec 0.17.0、rerun-sdk 0.33.1 など 35 個のパッケージが入りました。
:::

インストールには、合わせて 11 分ほどかかりました（PyTorch などの依存を含む）。

:::note warn
キャリブレーションは保存した場所から読み込まれます。`env.sh` を読み込まずにコマンドを実行すると、キャリブレーションが見つからなくなるので、作業の始めに必ず `source` します。
:::

## GPU が使えるか確認する

入れた直後に確認します。依存関係の都合で、PyTorch が GPU なしの版に置き換わることがあるためです。

```bash
python -c "import torch; print(torch.__version__, torch.version.cuda, torch.cuda.is_available(), torch.cuda.get_device_name(0))"
lerobot-info
```

```text:出力
2.15.0+cu132 13.2 True NVIDIA GeForce RTX 4070
- LeRobot version: 0.7.0
- Python version: 3.12.13
- FFmpeg version: 6.1.1-3ubuntu5
- PyTorch version: 2.15.0+cu132
- Is PyTorch built with CUDA support?: True
- Cuda version: 13.2
- GPU model: NVIDIA GeForce RTX 4070
- Datasets version: 5.2.0
- Torchcodec version: 0.17.0+cu130
```

PyTorch は CUDA 13.2 対応の版が入り、GPU も認識されました。追加パッケージを入れた後も、PyTorch は GPU なしの版に置き換わっていませんでした。

## ポートを確認する

USB でつなぐと `/dev/ttyACM*` として見えます。毎回 `chmod 666` で開けるのではなく、ユーザーを `dialout` グループに入れて恒久的に使えるようにしました（入れた後はログインし直す）。

```bash
sudo usermod -aG dialout $USER
```

どちらのアームがどのポートかは、`lerobot-find-port` で調べられます。途中でケーブルを抜くよう指示され、抜いて Enter を押すと、消えたポートが表示される仕組みです。

```bash
lerobot-find-port
```

ただ、私の環境では 2 回失敗しました。1 回目は抜く前に Enter を押して「差分なし」、2 回目は 2 つのポートが両方とも消えて「複数見つかった」というエラーです。

そこで、`/dev/serial/by-id/` を見る方法に切り替えました。ここには、基板ごとのシリアル番号が入った名前が作られます。

```bash
ls -l /dev/serial/by-id/
```

```text:出力（シリアル番号は伏せています）
usb-1a86_USB_Single_Serial_XXXXXXXXXX-if00 -> ../../ttyACM0
usb-1a86_USB_Single_Serial_YYYYYYYYYY-if00 -> ../../ttyACM1
```

フォロワー（白）の USB だけを抜いてもう一度見ると、残った方がリーダー（黒）です。

`/dev/ttyACM0` と `/dev/ttyACM1` の番号は、つなぐ順番や再起動で入れ替わることがあります。by-id の名前は入れ替わらないので、`env.sh` に変数として書いておき、以降のコマンドではこれを使いました。

```bash:env.sh に追記
export SO101_FOLLOWER_PORT=/dev/serial/by-id/usb-1a86_USB_Single_Serial_YYYYYYYYYY-if00   # 白（12V）
export SO101_LEADER_PORT=/dev/serial/by-id/usb-1a86_USB_Single_Serial_XXXXXXXXXX-if00     # 黒（5V）
```

## キャリブレーション

組み立て済みのキットでも、キャリブレーションは省略しません。ここで初めて AC アダプターをコンセントに差して、電源を入れます。

`--robot.id` / `--teleop.id` に付けた名前ごとにキャリブレーションが保存され、以降のコマンドもこの名前で探します。名前は固定にしておきます。

```bash
# フォロワー（白・12V）
lerobot-calibrate \
    --robot.type=so101_follower \
    --robot.port="$SO101_FOLLOWER_PORT" \
    --robot.id=so101_follower

# リーダー（黒・5V）
lerobot-calibrate \
    --teleop.type=so101_leader \
    --teleop.port="$SO101_LEADER_PORT" \
    --teleop.id=so101_leader
```

手順は 2 段階です。

1. 画面の図のとおり、真ん中の姿勢にして Enter を押す（土台は正面、上腕は真上、前腕は水平、手首は前腕と一直線）
2. 肩の回転・肩の上下・肘・手首の上下・グリッパーを、それぞれ端から端まで動かして Enter を押す

キャリブレーション中はサーボの力が抜けているので、腕は自重で垂れます。真ん中の姿勢は手で支え、範囲もすべて手で動かします。自動では動きません。

### フォロワーは 5 回やり直した

フォロワーのキャリブレーションは、完了までに 5 回かかりました（うち 1 回は、操作を間違えて前のファイルが使われただけ）。つまずいた点は 3 つです。

**1. フォロワーは手で動かすと重い。** フォロワーのサーボには減速比 1:345 の歯車が入っていて、力が抜けていても、手で回すとかなり重く感じます。1 回目はほとんど動かせず、グリッパーの最小値と最大値が同じになって、エラーで止まりました。

```text
ValueError: Some motors have the same min and max values:
['gripper']
```

**2. 記録した範囲は、サーボの動く範囲の上限・下限にもなる。** 2 回目は肩の上下が約 55° 分しか記録できていませんでした。LeRobot は記録した範囲をサーボに書き込むので、このままだとテレオペで腕を机の近くまで下ろせません。

**3. 範囲の中央が 0° になる。** 3 回目は肩の上下を前に大きく倒せたものの、後ろ側は壁に当たって、真上からほとんど倒せませんでした。LeRobot 0.7.0 のコードを読むと、この設定（`use_degrees: True`）では、記録した範囲の中央を 0° とみなして角度を計算しています。

```python:lerobot/motors/motors_bus.py（抜粋）
elif self.motors[motor].norm_mode is MotorNormMode.DEGREES:
    mid = (min_ + max_) / 2
    max_res = self.resolution(self._id_to_model(id_)) - 1
    normalized_values[id_] = (val - mid) * 360 / max_res
```

片側しか動かせないと中央がずれ、リーダーと同じ姿勢をとっても、フォロワーの肩が約 50° ずれて動くことになります。

最後は、**肩の回転で腕を真横に向けてから**、肩・肘・手首を前後に動かしました。こうすると腕が壁と平行に動くので、両側とも端まで動かせます。

| 関節 | フォロワー（MIN〜MAX） | リーダー（MIN〜MAX） |
|---|---|---|
| shoulder_pan | 794〜3511 | 698〜3404 |
| shoulder_lift | 814〜3195 | 817〜3244 |
| elbow_flex | 821〜3036 | 924〜3125 |
| wrist_flex | 929〜3271 | 744〜3088 |
| gripper | 1781〜3256 | 1684〜2867 |

値は 0〜4095 で 1 回転を表し、2048 付近が真ん中の姿勢です。リーダーは軽く動くので、1 回で範囲を記録できました。ただ、グリッパー（取っ手の引き金）を動かし忘れて、1 度だけやり直しています。

:::note info
2 回目以降は、`Press ENTER to use provided calibration file ...` と聞かれます。そのまま Enter を押すと前のファイルが使われるので、やり直すときは `c` を入力してから Enter を押します。
:::

キャリブレーションのファイルは、`HF_HOME` の下に保存されました。

- フォロワー: `$AI_ROOT/cache/huggingface/lerobot/calibration/robots/so_follower/so101_follower.json`
- リーダー: `$AI_ROOT/cache/huggingface/lerobot/calibration/teleoperators/so_leader/so101_leader.json`

# 5. テレオペ

## カメラなし

まずカメラなしで、リーダーを動かしたときにフォロワーが同じ動きをするかを確認します。

```bash
lerobot-teleoperate \
    --robot.type=so101_follower \
    --robot.port="$SO101_FOLLOWER_PORT" \
    --robot.id=so101_follower \
    --teleop.type=so101_leader \
    --teleop.port="$SO101_LEADER_PORT" \
    --teleop.id=so101_leader
```

:::note warn
起動した瞬間に、フォロワーはリーダーと同じ姿勢へ一気に動きます。起動前に、2 本を同じ姿勢にしておきます。また、Ctrl+C で止めるとフォロワーのサーボの力が抜けて、腕が自重で倒れます。止める前に折りたたんだ姿勢に戻しておきます。
:::

冒頭の GIF が、カメラなしのテレオペの様子です。

約 3 分（195.8 秒）動かしたときの、制御ループの記録です（Ctrl+C で止めたときに表示されます）。

| 項目 | 値 |
|---|---|
| 目標の周期 | 60Hz（1 回あたり 16.7ms） |
| 実際の周期 | 59.48Hz（11,645 回） |
| 1 回の処理時間 | 平均 2.5ms、最大 8.7ms |
| 処理が 16.7ms を超えた回数 | 0 回 |

処理の内訳は、フォロワーの状態の読み取りが平均 1.16ms、リーダーの読み取りが 1.12ms、フォロワーへの指令が 0.14ms でした。PC の CPU には十分な余裕があります。

2 本を同じ姿勢（真上にまっすぐ伸ばす）にして横と正面から見比べ、関節の角度にずれがないことも確認しました。

## カメラあり

カメラは 2 台使います。

- **手首**: キット付属の 32×32mm の USB カメラ。手首のブラケットに、M2 の小ねじとナットで留めました（キットにナットが入っていなかったので買い足しました）
- **正面**: 手持ちのロジクール C920。マットの手前に三脚で置きました

カメラの番号と解像度を調べます。見つかったカメラの画像は、実行したフォルダの `outputs/captured_images` に保存されます。

```bash
lerobot-find-cameras opencv
```

`/dev/video*` の番号も、つなぐ順番で入れ替わることがあります。ポートと同じく `/dev/v4l/by-id/` の名前を `env.sh` に書いておきました。

```bash:env.sh に追記
export SO101_WRIST_CAM=/dev/v4l/by-id/usb-Generic_USB_HD_Camera_XXXXXXXXXXXX-video-index0   # 手首
export SO101_FRONT_CAM=/dev/v4l/by-id/usb-046d_HD_Pro_Webcam_C920_XXXXXXXX-video-index0     # 正面（C920）
```

カメラの向きを合わせるときは、ffplay でライブ映像を見ると楽です。

```bash
ffplay -f v4l2 -video_size 640x480 "$SO101_FRONT_CAM"
```

:::note warn
ffplay を開いたままにすると、ほかのプログラムがカメラを開けません。合わせ終わったら閉じます。
:::

次に、Rerun で映像と関節の角度を表示しながら操作します。

```bash
lerobot-teleoperate \
    --robot.type=so101_follower \
    --robot.port="$SO101_FOLLOWER_PORT" \
    --robot.id=so101_follower \
    --robot.cameras="{ wrist: {type: opencv, index_or_path: $SO101_WRIST_CAM, width: 640, height: 480, fps: 30}, front: {type: opencv, index_or_path: $SO101_FRONT_CAM, width: 640, height: 480, fps: 30} }" \
    --teleop.type=so101_leader \
    --teleop.port="$SO101_LEADER_PORT" \
    --teleop.id=so101_leader \
    --display_data=true
```

![カメラを付けて最初に試し撮りしたときの正面カメラ（左上は経過時間）。このあと、マットと容器が入る向きに直した](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/4472357/04a883e6-398c-493c-8fa6-4e939afee405.jpeg)

約 3 分（175.7 秒）動かして、周期は 59.48Hz とカメラなしと同じでした。1 回の処理時間は平均 4.0ms（カメラなしは 2.5ms）に増えましたが、16.7ms には十分収まっています。

:::note info
Rerun はメモリの使用量が上限（1GB）に達すると、古い履歴を捨てていきます。`--display_compressed_images=true` を付けると、映像を圧縮して送るので軽くなります。
:::

# 6. データ収録

## 課題を決める

課題は 1 つに絞りました: **サイコロ 1 個をつかんで、プラスチックの容器に入れる**

選んだ理由は、成功したかどうかが「容器に入ったか」で一目でわかり、1 回の動きも短いためです。手元にあったサイコロ（1 辺 約 1.6cm）と容器を使い、マットは裏返して黒い面にしました。

## 配置

収録の前に、リーダーを机からラックワゴンに移しました。フォロワーの作業スペースを広く取るためです。キャリブレーションはそのまま使え、by-id のポート名も変わりませんでした。

- 正面のカメラは、フォロワー・容器・マットの手前側が入る向きにしました。これ以上は引けなかったので、サイコロを置く範囲を画面の中に寄せました
- 机の配置、照明、背景、置く物は、収録から評価まで変えないようにしました

## 収録する

```bash
lerobot-record \
    --robot.type=so101_follower \
    --robot.port="$SO101_FOLLOWER_PORT" \
    --robot.id=so101_follower \
    --robot.cameras="{ wrist: {type: opencv, index_or_path: $SO101_WRIST_CAM, width: 640, height: 480, fps: 30}, front: {type: opencv, index_or_path: $SO101_FRONT_CAM, width: 640, height: 480, fps: 30} }" \
    --teleop.type=so101_leader \
    --teleop.port="$SO101_LEADER_PORT" \
    --teleop.id=so101_leader \
    --dataset.repo_id=local/so101_dice_box \
    --dataset.root=$AI_ROOT/cache/huggingface/lerobot/local/so101_dice_box \
    --dataset.push_to_hub=false \
    --dataset.single_task="Pick up the die and place it in the box" \
    --dataset.num_episodes=10 \
    --dataset.episode_time_s=60 \
    --dataset.reset_time_s=15 \
    --dataset.streaming_encoding=true \
    --dataset.encoder_threads=2
```

主な設定の意味です。

| 設定 | 意味 |
|---|---|
| `--dataset.push_to_hub=false` | Hugging Face にアップロードしない（手元だけに保存） |
| `--dataset.episode_time_s=60` | 1 回の収録の上限（秒）。最初は 40 秒にしていたが、足りなかったので 60 秒にした |
| `--dataset.reset_time_s=15` | 次の回までの、物を置き直す時間（秒） |
| `--dataset.streaming_encoding=true` | 収録しながら動画に変換する（終わった後の待ち時間が減る） |

動画は AV1（SVT-AV1）で保存されます。10 回ずつ 2 回に分けて収録し、2 回目は `--resume=true` で続きから追加しました。

収録中はキーボードで操作します。→ か `n` で保存して次へ、← か `r` でやり直し、Esc か `q` で終了です。

:::note warn
収録中の Rerun の表示（`--display_data=true`）はおすすめしません。試しの収録で、Rerun への送信が詰まって、収録全体が約 47 秒止まりました。本番の収録では表示を付けずに実行しました。
:::

| 項目 | 値 |
|---|---|
| エピソード数 | 20 回（うち失敗 2 回を除いた 18 回を学習に使用） |
| 1 エピソードの長さ | 平均 約 40 秒 |
| 学習に使ったデータ | 21,914 コマ（30fps で約 12 分） |
| 収録の周期 | 29.89Hz（目標 30Hz） |
| データセットの容量 | 432MB（20 回分。動画は AV1） |

失敗した 2 回は、キーを押しすぎて 1〜2 秒で終わってしまった回です（詳しくは「9. つまずいた点」）。

## 収録してわかったこと

- お手本 1 回が平均 約 40 秒と長くなりました。サイコロの真上で、つかむ位置に迷う時間が多かったためです。後で振り返ると、ここが学習の結果に効いていた可能性があります（「8. 評価」）
- キーは短く押し、物を置き直す時間には押さないようにします
- 収録をデスクトップで実行すると、ほかのウィンドウで押したキーも拾います

# 7. 学習

学習中は GPU をほかの用途に使わないよう、Forge・ComfyUI・mytool・kohya・Isaac Sim を止めておきます。
方式は、まず定番の ACT にしました。ACT は、カメラの映像と関節の角度から、この先の約 100 コマ分の動きをまとめて予測する方式です。

```bash
lerobot-train \
    --dataset.repo_id=local/so101_dice_box \
    --dataset.root=$AI_ROOT/cache/huggingface/lerobot/local/so101_dice_box \
    --dataset.episodes="[0,1,2,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19]" \
    --policy.type=act \
    --policy.device=cuda \
    --policy.push_to_hub=false \
    --output_dir=outputs/train/act_so101_dice_box_v1 \
    --job_name=act_so101_dice_box_v1 \
    --steps=20000 \
    --save_freq=5000 \
    --batch_size=8
```

- `--dataset.episodes` で、失敗した 2 回（episode_index が 3 と 4）を除いています
- `--policy.push_to_hub=false` を付けないと、学習の後に Hugging Face へアップロードしようとします

| 項目 | 値 |
|---|---|
| 方式 | ACT |
| ステップ数 / バッチサイズ | 20,000 / 8 |
| 学習時間 | 52 分 48 秒（6.31 ステップ/秒） |
| loss | 7.031（200 ステップ目）→ 0.089（20,000 ステップ目）。うち l1_loss は 0.472 → 0.077 |
| GPU 利用率（平均） | 97.5 % |
| GPU メモリ（最大） | 6,463 MiB |
| 消費電力（平均） | 182.9 W |

GPU の使用状況は、学習と並べて `nvidia-smi` で 5 秒ごとに CSV に記録しました。12GB のうち約半分しか使っていないので、バッチサイズを増やす余地はあります。

![ACT の学習の loss](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/4472357/29271fc9-70df-43c2-a804-4a75edb3ff6c.png)

loss は最初の 2,000 ステップで大きく下がり、その後はゆっくり下がり続けました。20,000 ステップの時点でも、まだ少しずつ下がっています。ただし、loss が下がることと、実機でつかめることは別の話でした（「8. 評価」）。

![ACT の学習中の GPU](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/4472357/b7513eb0-03b0-4e7c-afad-cacce87c0e26.png)

学習中はほぼずっと、利用率 95〜100%、消費電力 180W 台でした。ときどき一瞬下がっているのは、データの読み込みやチェックポイントの保存のタイミングと考えられます。メモリは 5.5〜6.5GB で、上限の 12GB まではまだ余裕があります。

# 8. 評価

評価のコマンドは LeRobot の版によって違います。新しい版では `lerobot-rollout`、v0.5.1 では `lerobot-record` を使います。今回入れた 0.7.0 では `lerobot-rollout` を使いました。

```bash
lerobot-rollout \
    --strategy.type=base \
    --policy.path=outputs/train/act_so101_dice_box_v1/checkpoints/020000/pretrained_model \
    --robot.type=so101_follower \
    --robot.port="$SO101_FOLLOWER_PORT" \
    --robot.id=so101_follower \
    --robot.cameras="{ wrist: {type: opencv, index_or_path: $SO101_WRIST_CAM, width: 640, height: 480, fps: 30}, front: {type: opencv, index_or_path: $SO101_FRONT_CAM, width: 640, height: 480, fps: 30} }" \
    --task="Pick up the die and place it in the box" \
    --duration=60
```

:::note info
カメラの名前（wrist / front）と設定、課題の文（`--task`）は、収録したときと同じにします。
:::

| 試行数 | 成功 | 成功率 |
|---|---|---|
| 2 | 0 | 0 % |

失敗のパターン:

- 動き始めて数秒で、サイコロの真上まで行く。ここまではお手本どおり
- その後、サイコロの上で止まったり小さく揺れたりして、グリッパーを閉じない
- 暴れたり、机にぶつかったりはしなかった

60 秒たつと、アームは折りたたんだ姿勢に戻ります。これは学習した動きではなく、LeRobot が終了するときに始めの姿勢へ戻す動きです。

推論は 1 回 約 21ms（最初の 1 回だけ 226ms）、周期は 29.78Hz で、GPU のメモリは 1.73GB でした。推論の速さは問題になっていません。

## つかめなかった原因の候補

- **お手本の迷い**: お手本でもサイコロの上で迷う時間が長く、方策が「上で迷う」動きまで真似した可能性がある
- **お手本の数**: 18 回は、ACT の例としては少ない（公式の例は 50 回前後）
- **物が小さい**: サイコロは約 1.6cm で、つかむ位置の許容範囲が狭い

次は、迷いのない短いお手本（15〜20 秒）を追加して 50 回前後に増やし、学習も 50,000 ステップほどに延ばして比べる予定です。

# 9. つまずいた点

キャリブレーション以外でつまずいた点です。

| 症状 | 原因 | 対処 |
|---|---|---|
| テレオペで `Checksum error`（elbow_flex と gripper） | 前のテレオペが終わっておらず、2 つのプログラムが同じポートを使っていた | 始める前に `pgrep -af lerobot` で確認する |
| 収録でカメラが開けない | ffplay がカメラを開いたままだった | ffplay を閉じる |
| 収録の途中でフォロワーが動かなくなった | Rerun への送信が詰まり、収録全体が約 47 秒止まった | 収録では `--display_data` を付けない |
| `--resume=true` でエラー | 続きから追加するには、データセットのフォルダの指定が必要 | `--dataset.root` を付ける |
| やり直すと「フォルダが既にある」 | データセットのフォルダは、アームやカメラにつなぐ前に作られる。接続で失敗すると空のフォルダが残る | 中身が空なのを確かめてから消す |
| 1〜2 秒で終わる回ができた | キーを長押しすると、キーリピートで `n` が何回も入る | キーは短く押す。置き直しの時間には押さない |

# 10. シミュレーションとの比較

| 観点 | 8 本目：シミュレーションの強化学習 | 今回：実機の模倣学習 |
|---|---|---|
| 課題 | 手先を目標の位置へ動かす（Reach） | サイコロをつかんで容器に入れる |
| 使った道具 | Isaac Lab 3.0.0 / PhysX、RSL-RL | LeRobot 0.7.0、ACT |
| 何から学ぶか | 報酬（自分で設計する） | 人が操作したお手本 |
| データの集め方 | 4096 環境を同時に動かす | 1 台を手で操作して 20 回（約 40 秒 × 20） |
| 手間がかかったところ | 報酬とカリキュラムの設計、土台の高さのずれ | キャリブレーション、お手本の収録 |
| 学習時間 | 約 8 分（1000 回） | 52 分 48 秒（20,000 ステップ） |
| GPU | 平均利用率 49.5%、最大 4,970MiB、平均 82.5W | 平均利用率 97.5%、最大 6,463MiB、平均 182.9W |
| 結果の測り方 | 位置の誤差（cm） | 実機での成功率 |
| 結果 | 位置の誤差 1.54cm | 成功 0 / 2 回 |


シミュレーションでは、データはいくらでも作れる代わりに、報酬の設計に結果が大きく左右されました。実機の模倣学習では、報酬を考える必要はない代わりに、**お手本の質と量がそのまま結果に出ます**。そしてそのお手本は、人が 1 回ずつ手で作るしかありません。

20 回の収録でも、置き直しを含めると手間は大きく、50 回、100 回と増やすのは現実的ではありません。シミュレーションでお手本を自動で作り、実機のお手本と混ぜて学習できれば、両方の良いところを取れるはずです。[次の記事](https://qiita.com/k1nos/items/70ec1c1c95a8d37da012)では、その第一歩として、実機そっくりのシミュレーションを作り、そこで計算した動きで実機にサイコロを入れさせました。

# 11. 今後

:::note info
**追記（2026-12-13）**: その後、正面カメラを机の右側に置き直し、マットの 7 か所に印を付けて、今のカメラで 21 回のお手本を撮り直しました。そのお手本で同じ ACT を 5 万ステップ学習させ、マットの 5 か所に 1 回ずつ置いて試すと、5 回中 3 回、サイコロを容器に入れられました。お手本の撮り方やカメラの置き方で、結果が大きく変わることがわかりました。シミュレーションで作った動きで実機を動かした話は[次の記事](https://qiita.com/k1nos/items/70ec1c1c95a8d37da012)に、撮り直したお手本での学習の詳しい話は、今後の記事で書きます。
:::

- 迷いのない短いお手本を増やして、ACT で再挑戦する
- Isaac Lab で同じ課題を作り、お手本をシミュレーションで自動で作る。実機のお手本と混ぜて学習する
- リーダーなしで動かす（失敗したときだけ人が手直しする DAgger や、自宅の外からの遠隔操作）
- 外装を設計する（SolidCraft で設計して 3D プリンターで出力する）

# 参考

- [LeRobot ドキュメント](https://huggingface.co/docs/lerobot/en)
- [LeRobot: SO-101](https://huggingface.co/docs/lerobot/en/so101)
- [LeRobot: Cheat sheet](https://huggingface.co/docs/lerobot/en/cheat-sheet)
- [8 本目：実機なしで SO-101 を強化学習する](https://qiita.com/k1nos/items/8fb2436e24f1b30e4c22)
- [7 本目：DCGM による GPU 監視](https://qiita.com/k1nos/items/28cb4ea95a179f5dadcf)
