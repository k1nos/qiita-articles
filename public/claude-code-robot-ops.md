---
title: Claude Code に実機ロボットの作業を任せた 3 日間の運用ルール（指示書・報告・許可・遠隔）
tags:
  - ClaudeCode
  - 生成AI
  - ロボット
  - tmux
  - Tailscale
private: true
updated_at: ''
id: null
organization_url_name: null
slide: false
ignorePublish: true
---

<!--
下書きメモ（Qiita では表示されない）
- 10 本目（実機そっくりのシミュレーションで作った動きで SO-101 にサイコロをつかませる）の番外編
- ホスト名は ubuntu-host、ユーザー名は user に置き換え済み。スクリーンショットを入れるときも同じ
- 画像の TODO: tmux の中の Claude Code の画面（manual mode の表示がわかるもの）、報告のフォルダの一覧
-->

# 1. はじめに

[10 本目の記事](TODO: 10 本目の URL)では、Isaac Lab に実機そっくりのシミュレーションを作り、そこで計算した動きで、実機の SO-101 にサイコロをつかませました。コードはほぼすべて、自宅の PC で動く Claude Code（Anthropic のコーディング用 AI）に書いてもらっています。

この記事は、その番外編です。**AI に、実機のロボットが動く作業を任せるとき、どんなルールと仕組みで進めたか**をまとめます。普段はインフラの仕事をしているので、「権限」「記録」「遠隔」の 3 つは特に気を配りました。

## 体制

AI は 2 つ使っていました。

| 役 | 何を使ったか | 担当 |
|---|---|---|
| 実行役 | 自宅の PC（以下、母艦）の Claude Code | コードを書く、シミュレーションを動かす、報告を書く |
| 相談役 | スマホやタブレットの Claude アプリ（claude.ai） | 報告を読んで確認する、次の指示の文を一緒に考える |
| 人（私） | — | 方針を決める、寸法を測る、実機に立ち会う、許可を出す |

相談役を置いたのは、外出先からでも状況を確かめて、次の指示を考えられるようにするためです。実行役の報告を相談役が読み、気になる点を指摘する、という二重の確認になりました。

# 2. 作業指示書: 段階ごとに止める

最初に、Claude Code が読むための作業指示書を書きました（相談役の Claude と一緒に作成）。ノートアプリ（Obsidian）で管理している Git のリポジトリ（以下、brain-vault）に置き、Claude Code には「これを読んで段階 0 から進めて」と頼みます。

## 指示書の構成

| 節 | 中身 |
|---|---|
| 目的 | 何のための作業か。人のお手本の手間を減らす、など |
| 背景 | これまでの結果。前回の失敗とその原因の候補 |
| 最初に読むもの | 記録のルール、関係するノート、PC の環境のノート |
| 守ること | 権限・安全のルール（下に抜粋） |
| 環境 | 3 つある Isaac の環境のうち、どれを使い、どれを触らないか |
| 実機の課題と配置 | シミュレーションで再現する対象 |
| データの形 | 実機のデータセットの名前・単位。**「0° はキャリブレーションの範囲の中央」と明記** |
| 段階 0〜5 | 各段階のやること、判定の基準、ユーザーに確認すること |

いちばん大事なのは、冒頭のこの 1 文です。

```markdown
この指示書は、母艦の Claude Code が読んで作業するためのもの。各段階の終わりで必ず止まり、
結果を報告して、ユーザーの確認を取ってから次の段階に進むこと。
```

## 「守ること」の抜粋

```markdown
- GPU を使う作業は同時に 1 つ。始める前に nvidia-smi で空いていることを確かめる
- sudo が要る操作、パッケージの追加・削除、設定ファイルの変更、ファイルの削除は、
  実行前に内容を示してユーザーの確認を取る
- システムの Python は使わない。AI の資産は /mnt/ai に置く
- NVIDIA ドライバは変えない。ほかの環境がすべて影響を受ける
- 日本語やバッククォートを含むファイルの書き換えに sed を使わない（Python で行う）
- トークンやパスワードをファイルに書かない
- 実機（SO-101）を動かす作業は、ユーザーがその場にいて、すぐに 12V の電源を抜ける状態のときだけ行う
```

段階 0 には、「この結果なら、この案は終わり」という判定の基準も書きました。実際、段階 0 は 10 秒で落ち、Claude Code は判定どおりに「案 A は終了。段階 1 に進む」と報告して止まりました。基準を先に決めておくと、AI も人も迷いません。

:::note info
「データの形」の節に「0° はキャリブレーションの範囲の中央（URDF の 0 rad とは一致しない）」と書いておいたのに、10 本目の記事のとおり、最初は換算でこのずれを足し忘れていました。書いておいても、確かめ方（見分けにくい姿勢で確かめない）までは伝わっていなかった、という教訓です。
:::

# 3. 報告を残し、別の Claude が読む

## 報告をファイルにも保存する

Claude Code の報告は、ターミナルの画面に出るだけだと、スクリーンショットを撮って相談役に貼る手間がかかります。そこで、母艦の `~/.claude/CLAUDE.md`（Claude Code がどのフォルダで起動しても読む設定ファイル）に、次の決まりを足しました。

<!-- TODO: 母艦の ~/.claude/CLAUDE.md の実際の文に差し替える（下は要旨） -->
```markdown:~/.claude/CLAUDE.md（要旨）
## 報告の保存
- ユーザーへの報告（作業の区切りで画面に出すまとめ）は、同じ全文を
  /mnt/ai/claude-code/reports/<作業名>/YYYYMMDD-HHMM.md にも保存する。
  <作業名> は英小文字とハイフン（例: so101-sim-datagen）
- 報告で見せる画像は、同じフォルダにコピーし、報告からは相対パスで参照する
- 別のチャットの Claude が、このフォルダを読んで確認する
```

:::note warn
最初はフォルダ名に空白を入れて作ってしまいました（`claude code`）。コマンドで毎回引用符が必要になるので、`claude-code` に直しました。
:::

## 相談役が直接読む

Claude のデスクトップアプリには、チャットから PC のフォルダを読む機能があります（フォルダごとに許可を出す）。相談役のチャットに `/mnt/ai/claude-code/reports` を読む許可を出したので、私は「報告を見て」と送るだけになりました。相談役は、報告の文章だけでなく、添えられた画像（シミュレーションと実機の重ね合わせなど）も直接見て確認します。

この作業だけで、報告は 2 日あまりで 40 本を超えました。後から経緯をたどるのにも役立っています。

<!-- TODO: 報告のフォルダの一覧のスクリーンショット -->

## brain-vault への記録

段階の区切りでは、brain-vault のノートにも記録してもらいました。brain-vault の決まりは次のとおりです。

- 作業の前に `git pull` する。`main` で作業する
- `logs/log.md` に、日付と 1 行のまとめを足す
- **commit の前に差分を見せて、許可を取る**

`log.md` への 1 行の追記は、日本語を含むので、`sed` ではなく Python で行います。

```bash
python3 - <<'EOF'
p = "logs/log.md"
line = "- 2026-12-09: 母艦の Claude Code の設定に、git push を毎回確認するルールを追加。[[homepc-管理]]\n"
s = open(p, encoding="utf-8").read()
if not s.endswith("\n"):   # 最後の行に改行がなければ足してから
    s += "\n"
open(p, "w", encoding="utf-8").write(s + line)
EOF
git diff logs/log.md       # 1 行だけ増えていることを確かめてから commit
```

# 4. 許可の設計

## GitHub への書き込みは 2 つの経路がある

| どこの Claude | GitHub への接続 | 歯止め |
|---|---|---|
| クラウドの Claude（アプリ） | GitHub アプリの権限 | リポジトリを選んで許可する。使うときだけ足す |
| 母艦の Claude Code | 母艦の SSH 鍵 | Claude Code の設定で、push を毎回確認にする |

見落としやすいのは、母艦の Claude Code です。母艦の SSH 鍵で動くので、**私が push できるリポジトリには、すべて手が届きます**。そこで、`git push` だけは、ほかの許可の状態に関係なく毎回確認が出るようにしました。

## git push を毎回確認にする

`~/.claude/settings.json` の `permissions.ask` に足します。既存の設定を消さないよう、Python で JSON を読み込んで書き足しました。

```bash
cp ~/.claude/settings.json ~/.claude/settings.json.bak-20261209   # 先にバックアップ
python3 - <<'EOF'
import json, os
f = os.path.expanduser("~/.claude/settings.json")
d = json.load(open(f, encoding="utf-8"))
perm = d.setdefault("permissions", {})      # なければ作る
ask = perm.setdefault("ask", [])
if "Bash(git push:*)" not in ask:            # 2 回実行しても重複しない
    ask.append("Bash(git push:*)")
json.dump(d, open(f, "w", encoding="utf-8"), ensure_ascii=False, indent=2)
print(json.dumps(d["permissions"], ensure_ascii=False, indent=2))
EOF
```

- `setdefault` で、`permissions` や `ask` がなければ作り、あればそのまま使います
- 同じ行がすでにあれば足さないので、何度実行しても同じ結果になります
- `ask` は `allow`（確認なしで許可）より優先されるので、作業中にうっかり「今後は確認しない」を選んでも、push だけは確認が出ます

:::note warn
これは「うっかり防止」です。`git -C ~/brain-vault push` のように `git push` で始まらない書き方はすり抜けます。主な歯止めは、次の「毎回確認するモード」と、commit 前に差分を見るルールです。
:::

## auto mode に戻っていないか、毎回見る

Claude Code には、許可の扱いを切り替えるモードがあります（Shift+Tab で切り替え）。

| モード | 動き |
|---|---|
| manual mode | 書き換えやコマンドのたびに確認を出す |
| accept edits on | ファイルの書き換えは確認なしで進む |
| plan mode on | 計画を立てるだけで、何も実行しない |
| auto mode on | 許可を Claude Code が自分で判断する |

今回は「都度許可する」方針で manual mode にしていたのですが、**起動し直すと auto mode に戻っていることが何度かありました**。気づいたのは、ファイルの書き換えの下に「Allowed by auto mode」と出ていたからです。作業を頼む前に、画面の下の表示を見る習慣を付けました。

<!-- TODO: 画面の下に manual mode と出ている Claude Code のスクリーンショット -->

## 本家のリポジトリに push しない

Isaac Lab は NVIDIA のリポジトリを複製（clone）して使っていたので、push 先（origin）が本家のままでした。自分のアカウントにフォークを作り、送り先を切り替えました。

```bash
cd /mnt/ai/robotics/IsaacLab-3.0.0
git remote add fork git@github.com:<自分のアカウント>/IsaacLab.git
git remote set-url --push origin no_push    # 本家へは push できないようにする
git config remote.pushDefault fork          # push の既定の送り先をフォークにする
git remote -v
```

`no_push` は存在しない送り先なので、間違えて `git push origin` としても失敗します。フォークでは、本家から引き継いだ自動テスト（GitHub Actions）が push のたびに動いて「失敗」のメールが来たので、フォークの設定で Actions を止めました。

なお、Isaac Lab のリポジトリには「AI の共著者の行を commit に付けない」という決まり（`AGENTS.md`）があり、Claude Code はそれに従っていました。リポジトリごとの決まりを読んで従ってくれるのは助かります。

# 5. 実機を動かすときのルール

シミュレーションと違い、実機はぶつかれば壊れます。次のルールで進めました。

| ルール | 中身 |
|---|---|
| 立ち会い | 実機が動く作業は、私がその場にいて、12V の電源をすぐ抜けるときだけ |
| 合図 | Claude Code は準備までで止まり、私の「始めて」の合図で動かす |
| 段階を踏む | 確認だけ（`--check`）→ 読むだけ（`--read`）→ 空振り → 本番 |
| スクリプトの安全装置 | 始める前に `yes`、1 回に動く量の上限、遅れの監視、始めの姿勢の確認（10 本目の 8 章） |

## ルールの穴

それでも穴がありました。夜中（0 時台）の作業で、Claude Code が**自分で正面カメラを撮り、フォロワーの関節の値を読み取っていた**ことがあります。読み取りだけでトルクには触れておらず、アームは動いていませんでしたが、「実機につながる操作」です。そこで、次の 1 文を足しました。

```text
実機のカメラを撮る、関節の値を読むなど、実機につながる操作は、私がその場にいるか確かめてからにして。
```

逆に、安全装置が実際に効いた場面もありました。手首を垂らしたままの姿勢で再生を始めてしまい、そのままなら手首を 5 秒で 173° 回すところでしたが、別の誤りでエラーになって止まりました。腕は動いていません。偶然に頼らないよう、Claude Code が「今の姿勢が始めの姿勢から 30° 以上離れていたら動かさない」をスクリプトに足しました。

# 6. 外出先から続ける

## Tailscale と SSH

自宅の母艦には、Tailscale（VPN）経由で SSH で入ります（ポートは 22 以外、鍵だけで認証）。

```powershell
PS> tailscale status
100.x.x.x   ubuntu-host   ...   linux   active; relay "tok", ...
PS> tailscale ping ubuntu-host
pong from ubuntu-host (100.x.x.x) via DERP(tok) in 16ms
```

外出先の回線によっては、直接つながらず、Tailscale の中継サーバー（`relay "tok"` = 東京）を経由します。それでも 10〜22ms で、SSH には十分でした。

:::note info
画面を転送する Moonlight（母艦側は Sunshine）も使えますが、画面の転送に GPU の動画エンコーダーを使います。学習中だったので、カメラで 1 枚撮るような作業は SSH で済ませました。
:::

## tmux で、SSH が切れても止まらないようにする

中継経由の回線は切れることがあります。SSH が切れると Claude Code も止まるので、tmux の中で動かしました。

```bash
sudo apt install tmux
tmux new -s isaac                 # 「isaac」という名前の作業を作る
cd /mnt/ai/robotics/IsaacLab-3.0.0 && claude
# 抜けるとき: Ctrl+B → D（Claude Code は動いたまま）
# 戻るとき:   tmux attach -t isaac
# 別の画面:   Ctrl+B → C
```

画面の下に緑の帯（`[isaac] 0:claude*`）が出ていれば、tmux の中にいます。

## ファイルの受け渡し

相談役の Claude が作ったファイル（指示書や記録のスクリプト）は、タブレットにダウンロードしてから、scp で母艦に送りました。

```powershell
scp -P <ポート> "C:\Users\<名前>\Downloads\so101-sim-datagen-指示書.md" user@ubuntu-host:~/ダウンロード/
```

:::note warn
1 回目は、SSH でつないだ母艦の側で scp を実行してしまい、「ファイルがない」と言われました。scp は、**ファイルがある側（タブレット）の PowerShell** で実行します。プロンプトが `user@ubuntu-host:~$` なのか `PS C:\...>` なのかを見れば区別できます。
:::

# 7. 作業のログを残す

## Claude Code の会話の記録

Claude Code は、会話の全記録を `~/.claude/projects/` の下に、作業フォルダごとの JSONL ファイルとして保存しています。これをコピーして、記事を書くための資料にしました。

中身を調べると、次のことがわかりました。

| 残っているもの | 残っていないもの |
|---|---|
| 私の指示、Claude の返事の文 | **内部の考え（思考）の全文** |
| 実行したコマンドと、その説明 | |
| ファイルの書き換えの中身 | |
| ツールの出力の全文 | |

思考のブロックは 404 個ありましたが、296 個は空で、残りの 108 個も「次に〜を確認します」程度の短い要約（合計約 1 万 1 千文字）でした。**判断の理由を後から読めるのは、画面に出した文と報告だけ**です。報告をファイルに残す決まりは、この点でも効きました。

:::note warn
記録には、アカウントの識別子などの欄も含まれます。外に出すときは、必要な部分だけを抜き出してください。
:::

## JSONL から時系列を作るスクリプト

JSONL は 1 行が 1 つの出来事（指示、返事、コマンド、結果）です。Claude Code に、読みやすい時系列の Markdown にするスクリプトを書いてもらいました（抜粋）。

```python:make_timeline.py（抜粋）
JST = timezone(timedelta(hours=9))

def ts(s):
    """記録の時刻（UTC）を日本時間に直す"""
    return datetime.fromisoformat(s.replace("Z", "+00:00")).astimezone(JST).strftime("%m-%d %H:%M:%S")

def main(out, files):
    lines = ["# 会話の時系列（自動生成）", ""]
    for f in files:
        for raw in open(f):
            d = json.loads(raw)                       # 1 行 = 1 つの出来事
            t, m = d.get("type"), d.get("message")
            if t not in ("user", "assistant") or not isinstance(m, dict):
                continue
            when = ts(d["timestamp"]) if d.get("timestamp") else ""
            content = m.get("content")
            if t == "user":
                # ツールの結果は、失敗したものだけを拾う
                ...
                lines += ["", f"### {when} ユーザーの指示", "", "> " + clip(txt, 3000), ""]
            else:
                for c in content if isinstance(content, list) else []:
                    if c.get("type") == "text":         # Claude の返事の文
                        lines += ["", f"**{when} Claude**: " + clip(c["text"], 1500), ""]
                    elif c.get("type") == "tool_use":   # 実行したコマンド・書き換えたファイル
                        ...
    open(out, "w").write("\n".join(lines) + "\n")
```

- `type` が `user` の行には、私の指示と、ツールの結果の両方が入っています。ツールの結果は量が多いので、**失敗したもの（`is_error`）だけ**を拾っています
- 会話が長くなって要約された箇所（`isCompactSummary`）には、印を付けています。この前後で、Claude Code の記憶が要約に置き換わっているからです
- 長い文は `clip` で切り詰め、「何文字のうち何文字」と書き添えています

自動の時系列（約 250KB）とは別に、Claude Code に「指示・判断・結果・失敗と直したこと」を手でまとめた時系列も作ってもらい、記事はこちらを元に書きました。

# 8. 人が見つけたこと、AI が見つけたこと

3 日間を振り返ると、誤りや見落としは、人・相談役・実行役のどこからでも見つかりました。

| 見つけた側 | 内容 |
|---|---|
| 実行役（Claude Code） | 関節の換算の誤り（実機と重ねた画像から）。古いデータセットは、正面カメラの位置が今と違うこと |
| 相談役（Claude アプリ） | 「つかむ高さ +6mm」は手先の点の高さで、ジョーは上半分しか挟んでいない。空振りでは肩がほとんど回らない（0.15°）ので、回る向きを確かめられない |
| 人 | カメラの画像から求めた「サイコロが 5cm ずれている」は誤り（マットの寸法から中心に置けていた）。ジョーの閉じ方が足りない。手首の向きの微調整 |

一方、相談役の Claude が、カメラの置き場所について「背景に板を立てる」「アームで固定する」など注文を重ね過ぎ、私が「もう知らん。この配置を前提にしてくれ」と打ち切ったこともありました。**AI の提案は、正しくても、全部やる必要はありません。** どこで手を打つかを決めるのは人の役です。

# 9. まとめ

| 分野 | やったこと |
|---|---|
| 指示書 | 目的・守ること・判定の基準を書き、段階ごとに止める |
| 記録 | 報告を決まったフォルダに保存し、別の Claude が読んで確認する。区切りで brain-vault に記録する |
| 許可 | git push は毎回確認。manual mode を確かめる。本家への push はできないようにする |
| 実機 | 立ち会い・合図・自分で実行・段階を踏む。実機につながる操作は、読み取りでも確認を取る |
| 遠隔 | Tailscale + SSH + tmux。画面の転送より SSH |
| ログ | JSONL を残す。ただし思考は残らないので、報告をファイルに残すのが大事 |

AI に任せる範囲を広げるほど、「何を任せないか」をはっきりさせる必要がありました。インフラの運用で、権限を最小にして、変更の前に確認を取るのと同じ考え方です。
