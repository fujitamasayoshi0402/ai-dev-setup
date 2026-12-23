<!-- nav-top -->
[目次](../README.md#目次全ページ) ＞ ① はじめる ＞ **03 Windows セットアップ**
<!-- /nav-top -->

# Windows セットアップ

Windows 10 / 11 で AI 駆動開発を始めるための手順です。**プログラミング経験がなくても進められる**ように、3つのコースに分けています。

| コース | 対象 | 入れるもの |
|---|---|---|
| [基本コース](#基本コース全員) | 全員 | Git for Windows ＋ AIエージェント1つ ＋ 作業フォルダ ＋ Orca |
| [ステップアップ](#ステップアップ) | バックアップ・共有もしたい人 | GitHub アカウント、GitHub CLI |
| [開発者向け](#開発者向け) | Web アプリなどを本格的に作る人 | Node.js、ripgrep / jq、WSL2、エディタ |

まずは **基本コースだけ** で大丈夫です。足りないものが出てきたら、その時点で AI に「〇〇を入れて」と頼めば入れてくれます。

> **このページの前に**: [01 AI エージェントの選び方](01-choose-agent.md) で、入れるエージェントを1つ決めておいてください。

## ターミナルの開き方

> 「ファイル」「フォルダ」「ターミナル」などの言葉に自信がない場合は、先に [はじめに: ファイル・フォルダ・ターミナルの基本](00-basics.md) を読んでください。

スタートメニューで「ターミナル」（Windows Terminal）と検索して開きます。Windows 10 で見つからない場合は、Microsoft Store から「Windows Terminal」を入れてください。
以降のコマンドは、ここ（PowerShell）にコピー＆ペーストして Enter で実行します。**管理者として実行する必要はありません**（WSL2 の手順だけは例外です）。

## パソコンの種類（arm64 / x64）を確認する

アプリをダウンロードするとき、パソコンの頭脳にあたる部品（**プロセッサ**）の種類によって、選ぶファイルが分かれていることがあります。最初に確認しておくと迷いません。

**画面で確認する（おすすめ）**

1. スタートメニューから「設定」を開きます
2. 「システム」→「バージョン情報」（Windows 10 では「詳細情報」）を開きます
3. 「デバイスの仕様」にある「**システムの種類**」を見ます

| 表示 | あなたのパソコン | ダウンロードで選ぶもの |
|---|---|---|
| 「64 ビット オペレーティング システム、**x64 ベース プロセッサ**」 | x64（Intel・AMD のプロセッサ） | `x64`・`amd64`・`x86_64` と書かれたもの |
| 「64 ビット オペレーティング システム、**ARM ベース プロセッサ**」 | arm64（Snapdragon などのプロセッサ） | `arm64`・`aarch64` と書かれたもの |

**ターミナルで確認する**

```powershell
$env:PROCESSOR_ARCHITECTURE
```

| 表示 | あなたのパソコン |
|---|---|
| `AMD64` | x64（Intel のプロセッサでもこう表示されます） |
| `ARM64` | arm64 |

- 種類が書かれていないファイルは、多くの場合 x64 用です。arm64 のパソコンでは、`arm64` 用があればそちらを選びます
- `winget install ...` や `irm ... | iex` のように**コマンドで入れるもの**は、ほとんどの場合、自動で合うものが選ばれます
- 画面とコマンドの結果が違う場合は、画面での確認を優先してください
- 「32 ビット オペレーティング システム」や `x86` と表示される場合は、古いパソコンの可能性があります。入れられないツールがあるので、AI か詳しい人に相談してください

---

## 基本コース（全員）

### 1. Git for Windows を入れる

Git は「ファイルの変更履歴を残す仕組み」です。**AI が変更を壊しても元に戻せる、取り消しボタン**の役割をします。Orca が1タスクごとに作業フォルダを分ける機能（worktree）も Git を使っています。また、AIエージェントの多くは Git for Windows に入っている「Git Bash」を使ってコマンドを実行します。

```powershell
winget install --id Git.Git -e
```

> `winget` が使えない場合は、[git-scm.com](https://git-scm.com/downloads/win) からインストーラー（x64 用か arm64 用かは[パソコンの種類](#パソコンの種類arm64--x64を確認する)に合わせる）をダウンロードし、設定はすべて初期値のまま「Next」で進めます。

**インストールしたら、ターミナルを一度閉じて開き直してください。**

```powershell
git --version
```

続けて、変更履歴に残す名前とメールアドレスなどを設定します。

**名前はどんなものにすればいい？**

ここで決める名前は、ログイン用の名前やパスワードではありません。ファイルを変更したときに「**誰が変更したか**」として変更履歴に残る、名札のようなものです。

| こんなとき | 名前の例 |
|---|---|
| 迷ったら | 本名のローマ字（例: `Taro Yamada`） |
| 本名を出したくない | ニックネームや GitHub のユーザー名（例: `taro-dev`） |
| お店・屋号で活動している | 屋号（例: `Hanako Bakery`） |
| 仕事（会社）で使う | 会社のルールがあれば、それに従う |

- 日本語（例: `山田 太郎`）も使えます。迷ったら、ローマ字にしておくと無難です
- GitHub で公開したプロジェクトでは、変更履歴の名前を誰でも見られます。本名を出したくない場合は、ニックネームや屋号にします
- あとから同じコマンドで変えられます。ただし、変える前の変更履歴には、前の名前が残ります

**① 自分のものに書き換えてから実行する2行**（1行ずつコピーできます）

```powershell
git config --global user.name "あなたの名前"
```

```powershell
git config --global user.email "you@example.com"
```

- 書き換えるのは `"` と `"` の間だけです（例: `"Taro Yamada"`）。`"` は消さずに残します
- コピーしたらメモ帳などに貼り付けて書き換え、それをターミナルに貼り付けると簡単です
- メールアドレスも変更履歴に残ります。後で GitHub を使うときに、公開されない専用のアドレスに変更できます

**② そのまま実行する3行**

```powershell
git config --global init.defaultBranch main
git config --global core.autocrlf input
git config --global core.longpaths true
```

- `core.autocrlf input` … 改行コードを揃えて、Mac のメンバーとのトラブルを防ぎます
- `core.longpaths true` … 長いファイル名でのエラーを防ぎます

設定できたか確認します。書き換えた名前とメールアドレスが表示されれば OK です。

```powershell
git config --global user.name
git config --global user.email
```

> Git のコマンドを覚える必要はありません。「ここまでの変更を保存して（コミットして）」「さっきの状態に戻して」と AI に頼めば操作してくれます。

### 2. AIコーディングエージェントを1つ入れる

どれか1つあれば始められます。**どれにするか迷ったら、[どのエージェントを選ぶか](01-choose-agent.md#どのエージェントを選ぶか)** の選び方の流れを見てください。すでに契約しているサービスがあればそれを、特になければインストールが簡単な **Claude Code** か **Antigravity** がおすすめです。GitHub アカウントがあれば、無料プランのある **GitHub Copilot** も選べます。

#### Claude Code（Anthropic）

公式の手順: [Claude Code のセットアップ](https://code.claude.com/docs/en/setup)

```powershell
irm https://claude.ai/install.ps1 | iex
```

ターミナルを開き直してから起動します。初回はブラウザが開いてログインを求められます。

```powershell
claude
```

#### Antigravity（Google の Gemini）

Antigravity は、[配布ページ](https://antigravity.google/download)で使い方ごとに分かれています。**Orca から使うには CLI 版（Antigravity CLI）が必要**です。

| 配布ページの名前 | どんなときに入れるか |
|---|---|
| **Antigravity CLI** | Orca やターミナルで使う（このガイドの基本） |
| **Antigravity IDE (Standalone)** | エディタでファイルを見ながら使いたい |

1. CLI 版を入れます（配布ページの Antigravity CLI と同じコマンドです）

```powershell
irm https://antigravity.google/cli/install.ps1 | iex
```

2. エディタでも使いたい場合は、配布ページから **Antigravity IDE (Standalone)** の Windows 版をダウンロードしてインストールします（種類が分かれている場合は、[パソコンの種類](#パソコンの種類arm64--x64を確認する)に合うものを選びます）
3. ターミナルを開き直してから、次のコマンドで使い方が表示されれば OK です。初回は Google アカウントでログインします。Google AI Pro / Ultra（Google One）を契約している場合は、**契約している Google アカウント**でログインします（[料金プランについて](01-choose-agent.md#antigravity-の料金プランはgoogle-ai-pro--ultra)）

```powershell
agy --help
```

#### Codex（OpenAI）

公式のインストーラーで入れます（公式の手順: [Codex CLI](https://learn.chatgpt.com/docs/codex/cli)）。

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"
```

ターミナルを開き直してから起動します。初回は ChatGPT アカウントでのログインを求められます。

```powershell
codex
```

> Node.js を入れている場合は `npm install -g @openai/codex` でも入ります。

#### GitHub Copilot（GitHub）

GitHub Copilot の CLI 版です。**このガイドでは GitHub アカウントでログインします**（[ステップアップ](#ステップアップ) の手順でアカウントを作っておきます。会社の Microsoft Entra アカウントでログインできる場合もあります: [ログイン方法](https://docs.github.com/ja/copilot/how-tos/copilot-cli/set-up-copilot-cli/authenticate-copilot-cli)）。公式の手順: [Copilot CLI のインストール](https://docs.github.com/ja/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli)

**Windows では PowerShell 7 以降が必要です。** Windows に最初から入っている PowerShell は 5.1 なので、先に PowerShell 7 を入れます。

```powershell
winget install --id Microsoft.PowerShell -e
```

続けて Copilot CLI を入れます。

```powershell
winget install --id GitHub.Copilot -e
```

ターミナルを閉じて開き直し、タブの「∨」から **PowerShell 7**（「PowerShell」と表示されるもの。「Windows PowerShell」ではない方）を開いて起動します。初回は GitHub アカウントでのログインを求められます（画面の案内に沿って `/login` を実行します）。

```powershell
copilot
```

#### 「認識されません」と出たら

ターミナルを開き直しても見つからない場合は、インストール先を PATH に追加します。Claude Code の例です（インストール先はエージェントによって違います）。

```powershell
[Environment]::SetEnvironmentVariable("Path", "$env:USERPROFILE\.local\bin;" + [Environment]::GetEnvironmentVariable("Path", "User"), "User")
```

- 実行したら、**ターミナルを閉じて開き直して**ください
- このコマンドは**1回だけ**実行します（くり返すと、同じ場所が何度も登録されてしまいます）

### 3. 作業フォルダを作る

これから作るもの（このガイド・AI 仕事部屋・アプリなど）を置く場所を、先に作っておきます。**どこに何を置くか迷わない**ように、このガイドでは次の形にそろえます。

```
C:\dev\orca\
├── projects\       本体を置く（このガイド・AI 仕事部屋・作ったアプリ）
├── workspaces\     Orca が自動で作る作業フォルダ（自分では触らない）
└── templates\      自分で作った雛形（最初は空。あとで AI が作る）
```

> Windows では、ユーザー名に日本語や空白が入っていてもトラブルにならないように、ホームフォルダではなく `C:\dev\orca` に置きます。

次のコマンドで、3つのフォルダをまとめて作ります（すでにあっても大丈夫です）。

```powershell
mkdir C:\dev\orca\projects, C:\dev\orca\workspaces, C:\dev\orca\templates -Force
```

エクスプローラーで確かめます。`C:\dev` が開き、`orca` フォルダがあれば OK です。

```powershell
explorer C:\dev
```

> `orca` フォルダを右クリックして「クイック アクセスにピン留めする」を選んでおくと、次からすぐに開けます。

### 4. Orca を入れる

[onOrca.dev/download](https://onorca.dev/download) または [GitHub Releases](https://github.com/stablyai/orca/releases) から Windows 版（`.exe`）をダウンロードして実行します。[パソコンの種類](#パソコンの種類arm64--x64を確認する)に合うものを選びます（GitHub Releases では、x64 は `orca-windows-setup.exe`、arm64 は `orca-windows-setup-arm64.exe`）。

> Windows 向けの修正が RC（リリース候補）版にだけ入っている時期があります。うまく動かない場合は、Releases ページで最新の RC 版を試してください。

使い方は [04-orca.md](04-orca.md) を参照してください。

### 5. 動作確認

```powershell
git --version
```

続けて、入れたエージェントのコマンドを実行します。バージョン（数字）や使い方が表示されれば OK です。

Claude Code：

```powershell
claude --version
```

Codex：

```powershell
codex --version
```

Antigravity：

```powershell
agy --help
```

GitHub Copilot（**PowerShell 7** のタブで実行します）：

```powershell
copilot --version
```

ここまでできれば、AI 駆動開発を始められます。次は [04-orca.md](04-orca.md) へ進みます。

### 6. 効率化アプリ（任意・おすすめ）

| アプリ | 用途 |
|---|---|
| PowerToys（`winget install --id Microsoft.PowerToys -e`） | ランチャー（`Alt + Space`）、ウィンドウ整列、画面上の文字のコピー（OCR）など |
| Snipping Tool（標準） | スクリーンショット（`Win + Shift + S`） |
| クリップボード履歴（標準） | `Win + V`。最初に一度オンにしておく |

---

## ステップアップ

### GitHub アカウントと GitHub CLI

GitHub を使うと、作ったものを**ネット上にバックアップ**したり、**他の人と共有・レビュー**したりできます。1人で手元だけで作るなら、なくても困りません。

> **仕事で使う場合**は、会社が管理する GitHub（会社の組織のアカウント・リポジトリ）を使います。仕事の成果物を、個人のアカウントに置かないようにします（[仕事で使う場合](01-choose-agent.md#仕事で使う場合)）。

1. [github.com](https://github.com/) でアカウントを作成
2. GitHub CLI を入れます

```powershell
winget install --id GitHub.cli -e
```

**ターミナルを閉じて開き直してから**、ログインします。質問には `GitHub.com` → `HTTPS` → `Login with a web browser` の順に答えます。

```powershell
gh auth login
gh auth setup-git
```

ログインできたか確認します。

```powershell
gh auth status
```

3. 変更履歴のメールアドレスを、GitHub の非公開用アドレスに変更（公開リポジトリでメールアドレスを出さないため）
   - GitHub の Settings → Emails にある `xxxx+ユーザー名@users.noreply.github.com` を使います
   - 次の1行目は、`"` の間を自分のアドレスに書き換えてから実行します。2行目はそのまま実行します

```powershell
git config --global user.email "xxxx+ユーザー名@users.noreply.github.com"
```

```powershell
git config --global push.autoSetupRemote true
```

4. 作ったものを GitHub にバックアップします。いちばん簡単なのは、そのプロジェクトでエージェントに頼むことです。

```
このプロジェクトを GitHub の非公開リポジトリにバックアップして
```

自分で行う場合は、プロジェクトのフォルダ（例: `my-app`）に移動して、次を実行します。**非公開（private）**のリポジトリが作られ、これまでの変更がまとめて送られます。

```powershell
cd C:\dev\orca\projects\my-app
gh repo create my-app --private --source=. --remote=origin --push
```

GitHub のページ（`https://github.com/あなたのユーザー名/my-app`）を開いて、自分のファイルが表示されれば完了です。2回目からは、エージェントに「GitHub に送って（push して）」と頼むだけです。

---

## 開発者向け

Web アプリなどを本格的に作るときに使います。入れたらターミナルを開き直してください。

```powershell
winget install --id OpenJS.NodeJS.LTS -e
winget install --id BurntSushi.ripgrep.MSVC -e
winget install --id jqlang.jq -e
winget install --id Microsoft.VisualStudioCode -e
```

| ツール | 説明 |
|---|---|
| Node.js | プログラムの実行環境。Web アプリ開発や、npm でツールを入れるときに必要 |
| ripgrep (`rg`) | 高速なファイル検索 |
| jq | JSON の整形 |
| VS Code | AI が書いたコードを確認するエディタ |

> Node のバージョンを複数使い分けたい場合は、`winget install --id jdx.mise -e` で mise も使えます。

### PowerShell の実行ポリシー（エラーが出た場合のみ）

`npm` などを実行して「このシステムではスクリプトの実行が無効になっている」と出る場合：

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

### WSL2（Linux 環境が必要な場合のみ）

Docker を使う開発など、Linux 前提のツールが必要なときだけ使います。

**この手順だけは管理者権限が必要です。** スタートメニューで「ターミナル」を右クリック →「管理者として実行」で開いてから実行し、終わったらパソコンを再起動します（公式の手順: [WSL のインストール](https://learn.microsoft.com/ja-jp/windows/wsl/install)）。

```powershell
wsl --install
```

再起動後の Ubuntu の中では、[Mac 版](02-setup-mac.md) の手順のうち Homebrew 以外（`curl ... | bash` 形式のインストールなど）がほぼそのまま使えます。リポジトリは Windows 側（`C:\`）ではなく WSL 側（`~/`）に置くと高速です。

---

## よくあるトラブル

| 症状 | 対処 |
|---|---|
| 「〇〇 は認識されません」 | ターミナルを開き直す。それでもダメなら PATH を確認 |
| 「スクリプトの実行が無効」 | 開発者向けの「実行ポリシー」を実行 |
| 改行コードの違いで大量の差分が出る | `core.autocrlf input` を設定し、リポジトリに `.gitattributes`（`* text=auto eol=lf`）を置く |
| `Filename too long` | `git config --global core.longpaths true` |
| ユーザー名が日本語で動作が不安定 | 日本語や空白を含まない作業フォルダ（例: `C:\dev`）を使う |
| 何をすればいいかわからない | エラー文をそのまま AI に貼って「どうすればいい？」と聞く |

---

<!-- nav-bottom -->
| ← 前へ: [01 AI エージェントの選び方](01-choose-agent.md) | [目次](../README.md#目次全ページ) | 次へ: [04 Orca のセットアップ](04-orca.md) → |
|:---|:---:|---:|
<!-- /nav-bottom -->
