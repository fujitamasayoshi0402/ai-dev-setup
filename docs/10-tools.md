<!-- nav-top -->
[目次](../README.md#目次全ページ) ＞ ④ 広げる ＞ **10 便利ツール**
<!-- /nav-top -->

# 便利ツールの紹介と使い方

AI エージェントの基本操作と、作業を楽にするツール・アプリ、タイピング練習を紹介します。エージェントの選び方は [01-choose-agent.md](01-choose-agent.md) を参照してください。

## AI エージェントの基本操作

どのエージェントでも、次の流れは共通です。

作業したいフォルダに移動して、エージェントのコマンド（`claude` / `codex` / `agy` など）を実行すると、対話モードで起動します。

```zsh
cd your-repo
claude
```

| やりたいこと | Claude Code | Codex | Antigravity CLI | GitHub Copilot CLI |
|---|---|---|---|---|
| 対話モードで起動 | `claude` | `codex` | `agy` | `copilot` |
| 1回だけ実行して結果を表示 | `claude -p "..."` | `codex exec "..."` | `agy -p "..."` | `copilot -p "..."` |
| 直前の会話を再開 | `claude -c` | `codex resume --last` | `agy -c` | [公式ドキュメント](https://docs.github.com/ja/copilot/reference/copilot-cli-reference/cli-command-reference)参照 |

起動後によく使う操作（名前は違っても、どのエージェントにもだいたいあります）：

| 操作 | 用途 |
|---|---|
| 計画モード（Plan） | いきなり実装させず、まず計画を出させて確認する |
| 会話のリセット | タスクが変わったら新しい会話にする（古い文脈が残ると精度が落ちる）。Claude Code・Copilot は `/clear`、Codex・Antigravity は `/new` |
| 会話の要約 | 会話が長くなったら、要約して軽くする。どのエージェントも `/compact`（[くわしく](07-how-to-ask.md#6-会話を整理する新しい会話要約)） |
| モデルの切り替え | 速さ重視・賢さ重視で使い分ける |
| 権限（許可）の設定 | よく使う安全なコマンドは確認なしで実行させる |
| 中断 | `Esc` や `Ctrl + C` で途中で止める |
| ファイルの指定 | `@ファイル名` で特定のファイルを読ませる |

詳しい操作は、各エージェントの中で `/help` を実行するか、公式ドキュメントで確認してください。

## 拡張機能（共通の考え方）

エージェントは、次のような仕組みで「できること」を増やせます。

```mermaid
flowchart TB
    agent(["AI エージェント"])
    skills["Skills / ルール<br>手順書をまとめて渡す"] --> agent
    hooks["Hooks<br>決まったタイミングで自動処理"] --> agent
    agent --> mcp["MCP<br>外部サービスとつなぐ"]
    agent --> sub["サブエージェント<br>役割ごとに分担"]
    mcp --> ext["GitHub・Jira・<br>ブラウザなど"]
```

| 機能 | 概要 |
|---|---|
| Skills / ルール | 手順書をまとめて、必要なときにエージェントに読ませる。取り込み・共有の方法は [11-skills.md](11-skills.md) |
| MCP | GitHub・Jira・ブラウザなどの外部サービスとつなぐ共通規格。主要なエージェントのほとんどが対応している |
| Hooks | 「ファイルを編集したら自動で formatter を走らせる」などの自動処理 |
| サブエージェント | 調査・レビューなど、役割ごとにお手伝い役の AI に任せる（[使い方](13-subagents.md)） |

## 複数のエージェントを使い分けるコツ

- **作る AI とチェックする AI を分ける**と、見落としが減ります（例: A が作る → B がレビュー）
- 1つが利用枠の上限に達しても、引き継ぎメモを作れば別のエージェントで続けられます
- [Orca](04-orca.md) を使うと、複数のエージェントを1つの画面で並べて管理できます

詳しくは [12-multi-agent.md](12-multi-agent.md) を参照してください。

## GitHub CLI（gh）— ステップアップ

GitHub を使う場合に入れます。GitHub を使わないなら不要です。

手元のパソコン（ローカル）と GitHub（リモート）の関係は次のとおりです。`gh` があると、AI がこの流れを代わりに操作できます。

```mermaid
flowchart TD
    subgraph local["あなたのパソコン"]
        work["作業フォルダ"] -- "コミット<br>（保存）" --> repo[("手元の履歴")]
    end
    subgraph github["GitHub"]
        remote[("GitHub の履歴")] --> pr["PR<br>変更の確認"]
        pr -- "マージ" --> main[("main")]
    end
    repo -- "push（送る）" --> remote
    main -. "pull（取り込む）" .-> repo
```

| コマンド | 用途 |
|---|---|
| `gh repo create my-app --private --source=. --remote=origin --push` | 今いるプロジェクトを、非公開のリポジトリとして GitHub にバックアップ（初回） |
| `gh repo create my-app --private --clone` | 空の非公開リポジトリを GitHub に作って、手元に取得 |
| `gh pr create --fill` | PR を作成 |
| `gh pr list` | PR の一覧 |
| `gh pr checkout 12` | 12番の PR を手元に取得 |
| `gh issue list` | Issue の一覧 |
| `gh run watch` | CI（自動チェック）の進捗を見る |

AIエージェントも `gh` を使って PR の作成や CI の確認ができるので、ログインしておくと任せられる範囲が広がります。

## mise — 開発者向け

プロジェクトごとにランタイムのバージョンを固定します。

| コマンド | 用途 |
|---|---|
| `mise use node@22` | このフォルダで Node 22 を使う（`mise.toml` が作られる） |
| `mise install` | `mise.toml` に書かれたバージョンをまとめてインストール |

`mise.toml` をコミットしておけば、メンバー全員（と AI）が同じバージョンで動かせます。

## ripgrep / jq — 開発者向け

| コマンド | 用途 |
|---|---|
| `rg "useState" src/` | `src/` の中から `useState` を高速に検索 |
| `jq '.items[0]' data.json` | JSON ファイルの一部を取り出して見やすく表示 |

## 効率化アプリ

AI に指示を出す・結果を確認する、という往復を速くするためのアプリです。

```mermaid
flowchart TD
    err["エラーや気になる画面"] -- "スクリーンショット<br>（Shottr など）" --> agent["AI エージェント"]
    snip["よく使う指示文"] -- "スニペットで呼び出し<br>（Raycast・Clipy など）" --> agent
    agent -- "修正・回答" --> check["画面で確認"]
```

### Mac

| アプリ | 主な使い方 |
|---|---|
| **Raycast** | `⌘ + Space`（設定で変更）でアプリ起動・ファイル検索。クリップボード履歴、ウィンドウ整列、スニペット（よく使うプロンプトの定型文登録）が便利 |
| **Alfred** | Raycast と同じランチャー系。Powerpack（有料）でワークフローやクリップボード履歴が使える。Raycast とはどちらか1つで十分 |
| **Shottr** | スクリーンショットを撮って、注釈・モザイク・OCR（画像内の文字のコピー）ができる。エラー画面を AI に渡すときに便利 |
| **Clipy** | 無料のクリップボード履歴アプリ。ショートカット（キーは設定で決める）で、過去にコピーした文章を一覧から選んで貼り付けられる。よく使う文章を**スニペット**としてフォルダ分けして登録できる。Raycast や Alfred と一緒に使ってもよい |

画面の例です（公式サイトの画面は [02-setup-mac.md](02-setup-mac.md#6-効率化アプリ任意おすすめ) にあります）。

Raycast を開くと出てくる検索欄。ここに文字を入れて、アプリやコマンドを探します：

![Raycast の検索画面](images/10-raycast-search.png)

Raycast のスニペット登録画面。Name に名前、Snippet によく使う文章を入れて保存します：

![Raycast のスニペット登録画面](images/10-raycast-snippet.png)

Alfred で「Terminal」と入力したところ。Enter でターミナルが開きます：

![Alfred の検索画面](images/10-alfred-search.png)

Shottr で撮った画像を開いたところ。上のボタンで、文字や枠、手書きの線などを書き込めます：

![Shottr の編集画面](images/10-shottr-editor.png)

おすすめの使い方：

- **よく使うプロンプトをスニペットに登録**しておく（例: `;rv` → 「この変更をレビューして、問題点を箇条書きで」）。Clipy なら「レビュー用」「調べもの用」のようにフォルダ分けしておくと選びやすい
- **AI の回答やエラー文をコピーしておけば、クリップボード履歴（Clipy など）からいつでも貼り直せる**。別のエージェントに同じ指摘を渡すときに便利
- **パスワードや API キーをコピーしたあとは、クリップボード履歴から消す**。履歴に残ったままだと、うっかり AI に貼り付けてしまうことがある（Clipy・Raycast・Windows の `Win + V` のどれでも同じ）
- **エラー画面は Shottr で撮って、そのまま AI に貼る**（画像を読めるエージェントが多い）
- **ウィンドウ整列**で「左: エージェント / 右: エディタ」の配置をショートカット1つで作る

#### 使い方の動画（日本語）

動きを見たほうがわかりやすい人向けに、YouTube の解説動画を紹介します。このガイドとは別の人が作った動画なので、画面や機能が今のバージョンと違うことがあります（2026年12月時点で公開を確認）。

**Raycast**

- [【効率厨界隈】いま世界で一番キテいる生産性爆上げツール「Raycast」の魅力とおすすめ機能12選。](https://www.youtube.com/watch?v=nhjlJk6ryB0)（TECH WORLD・約27分・2026年9月）
- [【無料】Macの神アプリが遂にWindowsに！絶対に使うべき神アプリ『Raycast』の機能・魅力・使い方を徹底解説します](https://www.youtube.com/watch?v=zBMVHUTuVsQ)（ウェブマニア・約12分・2026年4月。Windows 版の紹介もあり）

**Alfred**

- [作業効率がメチャクチャ上がる！Alfredの使い方徹底解説！初心者でもわかるように自分の使い方を解説しました！](https://www.youtube.com/watch?v=J34z8fS5iMo)（basara669_VLOG・約34分・2021年10月）
- [エンジニアの必需品！ Mac 用便利ツール Alfred の紹介](https://www.youtube.com/watch?v=ujBpjIF3nq0)（やっすんが世界を変えるまで・約11分・2020年10月）

**Clipy**

- [Mac用アプリ『Clipy』の使い方とインストール方法を解説【作業効率化】](https://www.youtube.com/watch?v=RyJ5rRxEB3k)（レオ@PCブログ・約8分・2023年1月）
- [Macユーザーなのに知らなかった！無料アプリ「Clipy」でコピペが激変する使い方【完全版】](https://www.youtube.com/watch?v=F1OCb0mD-rA)（チェンマイロングステイ・約11分・2026年4月）

Alfred の動画は少し前のものです。今の Alfred は画面や機能が変わっていることがあります。Shottr は日本語の動画が見つからなかったため、[公式サイト](https://shottr.cc/)を見てください。

### Windows

| アプリ | 主な使い方 |
|---|---|
| **PowerToys** | `Alt + Space` でランチャー、FancyZones でウィンドウ整列、Text Extractor で画面上の文字を認識してコピー |
| Snipping Tool（標準） | `Win + Shift + S` でスクリーンショット |
| クリップボード履歴（標準） | `Win + V` |

## タイピング練習

AI 駆動開発では、**コードを書く量は減っても、AI に指示を書く量は増えます**。速く正確に打てると、指示を丁寧に書けるようになり、結果の質も上がります。

| サイト | 特徴 |
|---|---|
| [寿司打](https://sushida.net/) | 定番の日本語タイピングゲーム。まずは「お手軽 3,000円コース」でクリアを目指す |
| [e-typing](https://www.e-typing.ne.jp/) | 腕試しでスコアとレベルが出るので、上達を記録しやすい |
| [Monkeytype](https://monkeytype.com/) | 英語・数字・記号の練習向け。コマンドやコードの入力に効く |

練習のコツ：

- **ホームポジション**（左手人差し指が `F`、右手人差し指が `J`）を守り、キーボードを見ないで打つ
- 最初は速さより**正確さ**を優先する（ミスが減ると自然に速くなります）
- **記号**（`-` `_` `/` `|` `~` `{}` `[]` `"`）はプログラミングで多用するので重点的に練習する
- 1日10分を毎日続けるのが一番効果があります
- 目安: 寿司打の「お勧め 5,000円コース」で元が取れれば、指示を書くのに困らないレベルです

## その他おすすめ

| ツール | 用途 |
|---|---|
| VS Code / Cursor など | AI が書いた差分の確認・手直し |
| Docker Desktop | DB などのミドルウェアをローカルで動かす |
| 音声入力（OS標準） | 長めの指示や仕様の説明を話して入力する |

---

<!-- nav-bottom -->
| ← 前へ: [09 アプリ・サイトを作る](09-build-projects.md) | [目次](../README.md#目次全ページ) | 次へ: [11 スキルの取り込みと共有](11-skills.md) → |
|:---|:---:|---:|
<!-- /nav-bottom -->
