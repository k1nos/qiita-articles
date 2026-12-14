---
title: 実機なしで SO-101 を強化学習する：Isaac Lab 2.3 で詰まり、3.0 で動かした（RTX 4070）
tags:
  - IsaacSim
  - IsaacLab
  - 強化学習
  - ロボットアーム
  - so101
private: false
updated_at: '2026-11-17T20:53:00+09:00'
id: 8fb2436e24f1b30e4c22
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## はじめに

SO-101 は、Hugging Face の LeRobot で広く使われている低価格のロボットアームです。キットを買う前に、まずシミュレーションで「強化学習で手先を目標の位置に伸ばす（Reach）」ところまでやってみました。

最初は SO-101 用の公開リポジトリ（Isaac Lab 2.3 / Isaac Sim 5.1）で始めましたが、**学習はできても、結果を画面で見ることができませんでした**。原因は GPU ドライバの版です。そこで Isaac Lab 3.0 の正式版に移し、学習から再生まで通しました。

この記事は、その記録です。

- 環境構築と、途中で詰まった箇所
- 2.3 と 3.0 で同じ Reach を学習させたときの、時間・精度・GPU の比較
- 3.0 に SO-101 の Reach を追加したパッチ

![SO-101 が目標に手先を合わせている様子](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/4472357/8f837640-2d81-4b42-a1d1-ef180c97de47.png)

## 環境

| 項目 | 内容 |
|---|---|
| OS | Ubuntu 24.04.5 LTS（X11） |
| CPU | Intel Core i5-12400 |
| メモリ | 31 GB |
| GPU | GeForce RTX 4070（12 GB） |
| ドライバ | 595.99.02（CUDA 13.2） |
| 作業場所 | `$AI_ROOT/robotics`（OS とは別のディスク） |

コマンド中の `$AI_ROOT` は、AI 関係のプロジェクトをまとめた作業フォルダです。自分の環境に合わせて置き換えてください（例: `export AI_ROOT=/path/to/ai`）。

試した組み合わせは次の 2 つです。

| | 2.3 の環境 | 3.0 の環境 |
|---|---|---|
| Isaac Lab | 2.3.0 | 3.0.0（正式版） |
| Isaac Sim | 5.1 | 6.2 |
| Python | 3.11 | 3.12 |
| SO-101 のタスク | [isaac_so_arm101](https://github.com/MuammerBay/isaac_so_arm101) v1.2.0 | 公式の SO-101 モデル＋自作の設定（後述） |
| 導入方法 | `uv sync`（リポジトリ内の `.venv` に Isaac Sim ごと入る） | `uv run --extra isaacsim ...`（同上） |

どちらも、既存の Isaac Sim 6.0 ＋ Isaac Lab 3.0 beta2 の環境とは別のフォルダに入れています。

:::note warn
RTX 4070（12 GB）は、最新の Isaac Sim の最低要件（RTX 4080、16 GB）を下回ります。今回の Reach は軽いタスクなので、GPU メモリは 6 GB 台で収まりました。
:::

## 第 1 部：isaac_so_arm101（Isaac Lab 2.3 / Isaac Sim 5.1）

### 導入

```bash
mkdir -p $AI_ROOT/robotics && cd $AI_ROOT/robotics
git clone https://github.com/MuammerBay/isaac_so_arm101.git
cd isaac_so_arm101
export UV_CACHE_DIR=$AI_ROOT/.uv-cache
uv sync
```

`.venv` は約 18 GB になりました。

#### つまずき 1：flatdict のビルドが失敗する

```
ModuleNotFoundError: No module named 'pkg_resources'
```

setuptools 82 で `pkg_resources` が削除されたため、古い作り方の flatdict 4.0.1 がビルドできません。ビルドのときだけ setuptools を 82 未満に固定して解決しました。

```bash
sed -i '/^\[tool.uv\]$/a build-constraint-dependencies = ["setuptools<82"]' pyproject.toml
```

#### つまずき 2：ダウンロードがタイムアウトする

Isaac Sim のパッケージは大きく、既定の 30 秒で時間切れになりました。

```bash
export UV_HTTP_TIMEOUT=300
export UV_CONCURRENT_DOWNLOADS=4
uv sync
```

#### つまずき 3：README のタスク名が違う

README の例は SO-100 用で、登録されている名前は先頭に `Isaac-` が付きます。SO-101 の Reach は `Isaac-SO-ARM101-Reach-v0`（学習）と `Isaac-SO-ARM101-Reach-Play-v0`（再生）です。`uv run list_envs` で確認できます（終了時に出る `post_quit()` の `TypeError` は無害です）。

### 学習（画面なし）は通る

```bash
export OMNI_KIT_ACCEPT_EULA=YES
uv run train --task Isaac-SO-ARM101-Reach-v0 --headless
```

既定値の 4096 環境 × 1000 回で、**5 分 18 秒**でした（CPU の電力モードは `performance`、ほかのアプリは閉じた状態）。

![学習中の GPU（2.3）](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/4472357/365036b4-20cc-4694-8fd0-8336de02f9a5.png)

![学習曲線（2.3）](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/4472357/89b0cb31-8a9f-4367-bd32-9abb4b0945f0.png)

手先の位置の誤差は約 380 回目で最小（1.7 cm）になり、その後 3.2 cm までゆっくり悪化しました。この設定では 188 回目（4500 ステップ）に「動きのガタつき」と「関節の速さ」の罰が強まるので、正確さより滑らかさを優先する方向に学習が進んだと考えています（推測で、切り分けはしていません）。

### つまずき 4：画面を出すと落ちる

学習していないアームを画面に出す `zero_agent` と、学習結果の動画を作る `play --video` が、どちらも起動直後に落ちました。

```
[Fatal] [carb.crashreporter-breakpad.plugin] ... librtx.scenedb.plugin.so ...
```

NVIDIA のフォーラムに、同じ場所で落ちる報告がありました（RTX 4090、ドライバ 595.71、Isaac Sim 5.1）。NVIDIA の回答は「595 系のドライバは 5.1 では検証していない。5.1 の検証済みは 580.65.06」です。

| | 検証済みのドライバ（Linux） |
|---|---|
| Isaac Sim 5.1.0 | 580.65.06 |
| Isaac Sim 6.0.1 / 6.2.0 | 595.58.03 |

Isaac Sim は同じ PC に何個でも入れられますが、**ドライバは 1 つしか入れられません**。手元のドライバ（595.99）は 6.x に合わせてあるので、5.1 の描画が落ちていました。画面を使わない学習は通るので、「学習はできるが、結果を見られない」状態です。

ドライバを 580 に下げると 6.x 側が動かなくなるおそれがあるので、Isaac Lab 3.0 に移ることにしました。

### つまずき 5：GPU の記録を上書きした

`nvidia-smi ... > gpu_log.csv` を上矢印キーでもう一度実行してしまい、学習中の記録を消しました。以後はファイル名に時刻を入れています。

```bash
nvidia-smi --query-gpu=timestamp,power.draw,utilization.gpu,memory.used \
  --format=csv -l 1 > $AI_ROOT/robotics/gpu_log_$(date +%H%M%S).csv
```

## 第 2 部：Isaac Lab 3.0 に移す

### 3.0 には公式の SO-101 が入っていた

Isaac Lab 3.0.0 を調べると、SO-101 がすでに入っていました。

- `isaaclab_assets/robots/so101.py`：公式の SO-101 のモデル（`SO101_CFG`）。物理パラメータは実機から同定（SysID）したもの
- SO-101 のタスク：キーボードを打つタスク（`IsaacContrib-Keyboard-SO101`）、キューブを積むタスク（遠隔操作付き）
- NVIDIA の [so101-typing-task](https://github.com/NVIDIA/so101-typing-task)：シミュレーションで学習した方策を、LeRobot で実機の SO-101 に載せるまでの一式（実機側は GPU 不要）

ただし Reach はなかったので、3.0 標準の Reach タスクに SO-101 の設定を追加することにしました。

### 導入

```bash
cd $AI_ROOT/robotics
git clone https://github.com/isaac-sim/IsaacLab.git --branch v3.0.0 IsaacLab-3.0.0
cd IsaacLab-3.0.0
git switch -c so101-reach

export UV_HTTP_TIMEOUT=300 UV_CONCURRENT_DOWNLOADS=4 OMNI_KIT_ACCEPT_EULA=YES
alias il='uv run --extra isaacsim --extra rsl-rl isaaclab'
```

`il` は毎回同じ `--extra` を付けるための別名です。新しく開いた端末では使えないので、`~/.bashrc` に書いておきます。

2.x から変わった点のうち、今回関係したものです。

| 項目 | 2.3 | 3.0 |
|---|---|---|
| 実行 | `train.py` / `play.py` | `uv run isaaclab train --rl_library rsl_rl`（再生は `play`） |
| 画面なし | `--headless` | `--viz` を付けなければ画面なし |
| 画面あり | （既定） | `--viz kit` |
| 物理エンジン | PhysX | `physics=isaacsim_physx` / `newton_mjwarp` で選ぶ（Reach の既定は Newton） |
| 学習済みモデル | `--load_run` など | `--checkpoint latest` |
| クォータニオン | wxyz | **xyzw** |

クォータニオンの順序が変わったので、2.3 で学習した方策は 3.0 では使えません。3.0 で学習し直しました。

### 動作確認：Franka の Reach

まず、正しく動くと分かっている Franka で確かめました。

```bash
il train --rl_library rsl_rl --task Isaac-Reach-Franka physics=isaacsim_physx --max_iterations 2
il play  --rl_library rsl_rl --task Isaac-Reach-Franka physics=isaacsim_physx \
  --viz kit --num_envs 16 --checkpoint latest
```

**ドライバ 595.99 のまま、画面が落ちずに表示されました。**

![Isaac Lab 3.0 で Franka を表示](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/4472357/225ef9f9-1128-4e90-b979-ac5f6e036a10.png)

:::note info
初回の起動はシェーダーの準備に数分かかり、画面が黒いまま「応答がありません」と出ることがあります。「待機」を選んで待てば表示されます。
:::

### SO-101 の Reach を追加する

追加したのは `source/isaaclab_tasks/isaaclab_tasks/contrib/reach/config/so101/` の 4 ファイルです（タスク名 `IsaacContrib-Reach-SO101`）。isaac_so_arm101 と比べやすいように、報酬・目標の範囲・行動の設定をそろえました。

| 項目 | 設定 |
|---|---|
| ロボット | 公式の `SO101_CFG`。PhysX のときは `physx`、Newton のときは SysID の物理設定を選ぶ（公式の SO-101 タスクと同じ方法） |
| 向き | Z 軸まわりに 90° 回して、台の上を向かせる |
| 目標の範囲 | 2.3 と同じ（ロボットの土台の座標で x: ±0.1 m、y: -0.25〜-0.1 m、z: 0.1〜0.3 m）。5 秒ごとに変える |
| 報酬 | 位置の誤差（-0.2）、tanh の位置報酬（+0.1）、向きの重みは 0、成功ボーナスなし |
| 終了条件 | 時間切れのみ（12 秒） |
| 行動 | 全関節の目標角度、倍率 0.5 |
| 制御周期 | 30 Hz（2.3 と同じ） |
| PPO | 64×64 の MLP、1000 回、50 回ごとに保存（2.3 と同じ値） |

設定の中心部分です。

```python:joint_pos_env_cfg.py（抜粋）
EE_BODY = "gripper(_link)?"  # 公式モデルは "gripper"、isaac_so_arm101 は "gripper_link"

@configclass
class SO101ReachRewardsCfg(RewardsCfg):
    end_effector_position_tracking_fine_grained = RewTerm(
        func=mdp.position_command_error_tanh,
        weight=0.1,
        params={"asset_cfg": SceneEntityCfg("robot", body_names=[EE_BODY]), "std": 0.1, "command_name": "ee_pose"},
    )
    success: RewTerm | None = None
    action_magnitude: RewTerm | None = None


@configclass
class SO101ReachEnvCfg(ReachEnvCfg):
    rewards: SO101ReachRewardsCfg = SO101ReachRewardsCfg()

    def __post_init__(self):
        super().__post_init__()
        self.scene.robot = replace(
            SO101_CFG,
            prim_path="{ENV_REGEX_NS}/Robot",
            init_state=replace(
                SO101_CFG.init_state,
                pos=(0.0, 0.0, -0.03008),          # 修正パッチで追加（後述）
                rot=(0.0, 0.0, 2**-0.5, 2**-0.5),  # +90° about Z（xyzw）
                joint_pos={"shoulder_pan": 0.0, "shoulder_lift": 0.0, "elbow_flex": 0.0,
                           "wrist_flex": 1.57, "wrist_roll": 0.0, "gripper": 0.0},
            ),
            spawn=replace(
                SO101_CFG.spawn,
                variants={
                    "Robot": "robot",
                    "Sensor": "sensors",
                    "Physics": preset(default="physics", isaacsim_physx="physx",
                                      physx="physx", newton_mjwarp="physics"),
                },
            ),
        )
        # ...（台の位置、目標の範囲、報酬の対象、終了条件、行動を上の表のとおりに設定）
```

パッチは次の 2 つです。

- [so101_reach_isaaclab3.patch](https://github.com/k1nos/qiita-articles/blob/main/assets/so101-reach/so101_reach_isaaclab3.patch)（本体）
- [so101_reach_isaaclab3_fix_base_z.patch](https://github.com/k1nos/qiita-articles/blob/main/assets/so101-reach/so101_reach_isaaclab3_fix_base_z.patch)（ロボットの高さの修正。後述）

```bash
git apply so101_reach_isaaclab3.patch
git apply so101_reach_isaaclab3_fix_base_z.patch
il train --rl_library rsl_rl --task IsaacContrib-Reach-SO101 physics=isaacsim_physx
il play  --rl_library rsl_rl --task IsaacContrib-Reach-SO101 physics=isaacsim_physx \
  --viz kit --num_envs 4 --checkpoint latest
```

### 結果：2.3 と 3.0 の比較

どちらも 4096 環境 × 1000 回、PhysX、CPU は `performance`、ほかのアプリは閉じた状態です。

| 項目 | 2.3 / Isaac Sim 5.1 | 3.0 / Isaac Sim 6.2 |
|---|---|---|
| 学習時間 | 5 分 18 秒 | 7 分 2 秒 |
| 1 回あたり（平均） | 0.32 秒 | 0.42 秒 |
| 処理速度（最終回） | 約 31.6 万ステップ/秒 | 約 23.3 万ステップ/秒 |
| 手先の位置の誤差（最終） | 3.2 cm | **0.77 cm** |
| 手先の位置の誤差（最小） | 1.7 cm（381 回目） | 0.48 cm（212 回目） |
| 平均報酬（最終） | 0.61 | 1.06 |
| GPU 電力（学習中の平均） | 86 W | 80 W |
| GPU 利用率（学習中の平均） | 52% | 45% |
| GPU メモリ（最大、デスクトップ分を含む） | 6,510 MiB | 6,151 MiB |
| 画面での再生 | **落ちる** | できる |

![位置の誤差の比較](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/4472357/9bcf2a37-a39a-467a-9ace-b22fb4c2ac73.png)

![GPU の比較](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/4472357/db3f165a-ac68-4ce9-a469-db3255bb8c10.png)

3.0 は約 100 回で誤差が 1 cm を切り、最後まで 0.5〜0.8 cm で安定しました。2.3 で見られた後半の悪化も、ほとんどありません。

ただし、次の 3 点は条件が違います。精度の差がどれによるものかは切り分けていません。

1. **ロボットのモデル**：3.0 は実機から同定した公式モデル、2.3 は isaac_so_arm101 の URDF（手で調整したゲイン）
2. **物理計算の刻み**：制御はどちらも 30 Hz ですが、3.0 は 1/120 秒 × 4 回、2.3 は 1/60 秒 × 2 回。3.0 は物理計算が 2 倍で、**遅くなった主な原因はこれだと考えています**（データ集めの時間が 0.24 秒から 0.32 秒に増えている）
3. **最初の姿勢**：学習を始めた時点の誤差が、3.0 は 11.4 cm、2.3 は 29.7 cm

GPU 利用率はどちらも 50% 前後で、RTX 4070 を使い切れていません。方策のネットワークが小さく（64×64）、計算の軽いタスクなので、CPU 側の処理や待ち時間の割合が大きいと見ています。

### 学習した動き

![SO-101 の Reach（横から）](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/4472357/343a8e81-c4d0-4876-9fc6-e1aba0c61887.gif)

![SO-101 の Reach（別の角度）](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/4472357/549848dd-8072-4f2d-bd37-a8e5aa0117b0.gif)

目標（大きな矢印）は 5 秒ごとに変わります。そのたびにアームが姿勢を変え、手先の印（緑の玉）が目標の中心に収まります。

## 修正：ロボットが台から少し浮いていた

:::note warn
この記事の画像・動画・数値は、下の修正を入れる**前**のものです。ロボットの位置はパッチで修正済みですが、修正後の設定での再学習は確認していません。
:::

動画を見直すと、ロボットの土台の下に隙間があり、台から約 3 cm 浮いていました。

公式の SO-101 のキューブ積みタスクでは、ロボットの位置を下に 3.008 cm ずらして、土台を台の上面（z = 0）に乗せています。最初のパッチでは、この補正を入れていませんでした。

```diff:so101_reach_isaaclab3_fix_base_z.patch
             init_state=replace(
                 SO101_CFG.init_state,
-                pos=(0.0, 0.0, 0.0),
+                # Lower the root by 3.008 cm so the base foot rests on the table top (z = 0),
+                # the same mount correction as the official SO-101 cube-stack task.
+                pos=(0.0, 0.0, -0.03008),
                 rot=(0.0, 0.0, 2**-0.5, 2**-0.5),  # +90 deg about Z (xyzw)
```

土台は固定されているので、浮いていても学習は成り立ちます。目標の範囲は土台の座標で決まるため、アームと目標の位置関係も変わりません。ただし、台との高さ関係は変わるので、修正後に学習し直すと数値は少し変わる可能性があります。

**追記（2026-12-15）**: 修正後の設定で学習し直しました（2026-11-25、同じ 4096 環境 × 1000 回、画面なし）。学習時間は 8 分 19 秒、位置の誤差は最終 1.54 cm、最小 0.61 cm（125 回目）で、修正前（最終 0.77 cm、最小 0.48 cm）より悪くなりました。画面で再生すると、土台は台の上面に接していて、アームの動きにもおかしなところはありません。誤差は 125 回目ごろに最小になったあと、1.5 cm 前後まで上がって横ばいになりました。学習の途中で「動きの急さ」への罰則が強まる設定が効いている可能性がありますが、原因はまだ切り分けていません。

## まとめ

- isaac_so_arm101（Isaac Lab 2.3 / Isaac Sim 5.1）は、ドライバ 595 では学習のみ可能で、画面での再生は落ちた
- Isaac Lab 3.0 には公式の SO-101 が入っており、Reach の設定を足すだけで学習から再生まで通った
- 同じ報酬・目標の範囲で、3.0 は誤差 0.77 cm（2.3 は 3.2 cm）。学習時間は 7 分 2 秒（2.3 は 5 分 18 秒）

### 次にやりたいこと

- 実機（SO-101 のフォロワーアーム）に載せる。NVIDIA の so101-typing-task の手順（LeRobot で実機を動かす、関節角度の較正）を参考にする
- 実機に向けて、モーターの硬さや摩擦を学習のたびに変える（ドメインランダマイゼーション）
- 同じ環境で Franka の Reach も学習し、5 軸と 7 軸を比べる
- 物理エンジンを Newton（`physics=newton_mjwarp`）に変えて比べる

## 続編

- [9 本目：ついに実機を導入：SO-101（組み立て済み）を RTX 4070 + LeRobot で模倣学習させるまで](https://qiita.com/k1nos/items/722dda02b936772e78da)
- [10 本目：実機そっくりのシミュレーションで作った動きで、SO-101 にサイコロをつかませるまで](https://qiita.com/k1nos/items/70ec1c1c95a8d37da012)

## 参考

- [MuammerBay/isaac_so_arm101](https://github.com/MuammerBay/isaac_so_arm101)
- [Isaac Lab 3.0.0 Installation](https://isaac-sim.github.io/IsaacLab/v3.0.0/source/isaaclab/installation.html)
- [Migrating To 3.0（Isaac Lab）](https://isaac-sim.github.io/IsaacLab/main/source/isaaclab/migrating.html)
- [Isaac Sim 5.1.0 Requirements](https://docs.isaacsim.omniverse.nvidia.com/5.1.0/installation/requirements.html)
- [Isaac Sim 6.2.0 Requirements](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/installation/requirements.html)
- [Isaac Sim 5.1.0 crashes on startup with RTX 4090 on Ubuntu 24.04.4（NVIDIA Developer Forums）](https://forums.developer.nvidia.com/t/isaac-sim-5-1-0-crashes-on-startup-with-rtx-4090-on-ubuntu-24-04-4-segfaulting-in-librtx-scenedb-plugin-so-after-iommu-was-disabled/371957)
- [NVIDIA/so101-typing-task](https://github.com/NVIDIA/so101-typing-task)
