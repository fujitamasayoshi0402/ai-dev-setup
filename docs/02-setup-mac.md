<!-- nav-top -->
[目次](../README.md#目次全ページ) ＞ ① はじめる ＞ **02 Mac セットアップ**
<!-- /nav-top -->

# Mac セットアップ

macOS（Apple Silicon / Intel）で AI 駆動開発を始めるための手順です。**プログラミング経験がなくても進められる**ように、3つのコースに分けています。

| コース | 対象 | 入れるもの |
|---|---|---|
| [基本コース](#基本コース全員) | 全員 | Git ＋ AIエージェント1つ ＋ 作業フォルダ ＋ Orca |
| [ステップアップ](#ステップアップ) | バックアップ・共有もしたい人 | Homebrew、GitHub アカウント、GitHub CLI |
| [開発者向け](#開発者向け) | Web アプリなどを本格的に作る人 | Node.js / mise、ripgrep / jq、エディタ |

まずは **基本コースだけ** で大丈夫です。足りないものが出てきたら、その時点で AI に「〇〇を入れて」と頼めば入れてくれます。

> **このページの前に**: [01 AI エージェントの選び方](01-choose-agent.md) で、入れるエージェントを1つ決めておいてください。

## ターミナルの開き方

> 「ファイル」「フォルダ」「ターミナル」などの言葉に自信がない場合は、先に [はじめに: ファイル・フォルダ・ターミナルの基本](00-basics.md) を読んでください。

`⌘ + Space` で Spotlight を開き、「ターミナル」と入力して Enter を押します。以降のコマンドは、ここにコピー＆ペーストして Enter で実行します。

## パソコンの種類（arm64 / x64）を確認する

アプリをダウンロードするとき、パソコンの頭脳にあたる部品（**プロセッサ**）の種類によって、選ぶファイルが分かれていることがあります。最初に確認しておくと迷いません。

**画面で確認する（おすすめ）**

画面左上の Apple メニュー（りんごのマーク）→「この Mac について」を開きます。

| 表示 | あなたの Mac | ダウンロードで選ぶもの |
|---|---|---|
| 「チップ」に **Apple M1・M2・M3** など | Apple Silicon（arm64） | `Apple Silicon`・`arm64`・`aarch64` と書かれたもの |
| 「プロセッサ」に **Intel** | Intel（x64） | `Intel`・`x64`・`x86_64` と書かれたもの |

**ターミナルで確認する**

```zsh
uname -m
```

| 表示 | あなたの Mac |
|---|---|
| `arm64` | Apple Silicon |
| `x86_64` | Intel |

- `universal`（ユニバーサル）と書かれたものは、どちらの Mac でも使えます
- このページの `curl ...` や `brew install ...` のように**コマンドで入れるもの**は、ほとんどの場合、自動で合うものが選ばれます
- 画面とコマンドの結果が違う場合は、画面での確認を優先してください

---

## 基本コース（全員）

### 1. Git を入れる

Git は「ファイルの変更履歴を残す仕組み」です。**AI が変更を壊しても元に戻せる、取り消しボタン**の役割をします。Orca が1タスクごとに作業フォルダを分ける機能（worktree）も Git を使っています。

```zsh
xcode-select --install
```

ダイアログが出たら「インストール」を押します（数分かかります）。終わったら確認します。

```zsh
git --version
```

`git version 2.xx` のように表示されれば OK です。

続けて、変更履歴に残す名前とメールアドレスを設定します。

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

```zsh
git config --global user.name "あなたの名前"
```

```zsh
git config --global user.email "you@example.com"
```

- 書き換えるのは `"` と `"` の間だけです（例: `"Taro Yamada"`）。`"` は消さずに残します
- コピーしたらメモアプリなどに貼り付けて書き換え、それをターミナルに貼り付けると簡単です
- メールアドレスも変更履歴に残ります。後で GitHub を使うときに、公開されない専用のアドレスに変更できます

**② そのまま実行する1行**

```zsh
git config --global init.defaultBranch main
```

設定できたか確認します。書き換えた名前とメールアドレスが表示されれば OK です。

```zsh
git config --global user.name
git config --global user.email
```

> Git のコマンドを覚える必要はありません。「ここまでの変更を保存して（コミットして）」「さっきの状態に戻して」と AI に頼めば操作してくれます。

### 2. AIコーディングエージェントを1つ入れる

どれか1つあれば始められます。**どれにするか迷ったら、[どのエージェントを選ぶか](01-choose-agent.md#どのエージェントを選ぶか)** の選び方の流れを見てください。すでに契約しているサービスがあればそれを、特になければインストールが簡単な **Claude Code** か **Antigravity** がおすすめです。GitHub アカウントがあれば、無料プランのある **GitHub Copilot** も選べます。

#### Claude Code（Anthropic）

公式の手順: [Claude Code のセットアップ](https://code.claude.com/docs/en/setup)

```zsh
curl -fsSL https://claude.ai/install.sh | bash
```

ターミナルを開き直してから起動します。初回はブラウザが開いてログインを求められます。

```zsh
claude
```

#### Antigravity（Google の Gemini）

Antigravity は、[配布ページ](https://antigravity.google/download)で使い方ごとに分かれています。**Orca から使うには CLI 版（Antigravity CLI）が必要**です。

| 配布ページの名前 | どんなときに入れるか |
|---|---|
| **Antigravity CLI** | Orca やターミナルで使う（このガイドの基本） |
| **Antigravity IDE (Standalone)** | エディタでファイルを見ながら使いたい |

1. CLI 版を入れます（配布ページの Antigravity CLI と同じコマンドです）

```zsh
curl -fsSL https://antigravity.google/cli/install.sh | bash
```

2. エディタでも使いたい場合は、配布ページから **Antigravity IDE (Standalone)** の Mac 版をダウンロードしてインストールします（種類が分かれている場合は、[パソコンの種類](#パソコンの種類arm64--x64を確認する)に合うものを選びます）
3. ターミナルを開き直してから、次のコマンドで使い方が表示されれば OK です。初回は Google アカウントでログインします。Google AI Pro / Ultra（Google One）を契約している場合は、**契約している Google アカウント**でログインします（[料金プランについて](01-choose-agent.md#antigravity-の料金プランはgoogle-ai-pro--ultra)）

```zsh
agy --help
```

#### Codex（OpenAI）

公式のインストーラーで入れます（公式の手順: [Codex CLI](https://learn.chatgpt.com/docs/codex/cli)）。

```zsh
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

> Homebrew を入れている場合は `brew install --cask codex` でも入ります。

インストールが終わったら、**表示される案内に従い、ターミナルを閉じて開き直してから**起動します（開き直さないと `command not found` と出ることがあります）。初回は ChatGPT アカウントでのログインを求められます。

```zsh
codex
```

#### GitHub Copilot（GitHub）

GitHub Copilot の CLI 版です。**このガイドでは GitHub アカウントでログインします**（[ステップアップ](#ステップアップ) の手順でアカウントを作っておきます。会社の Microsoft Entra アカウントでログインできる場合もあります: [ログイン方法](https://docs.github.com/ja/copilot/how-tos/copilot-cli/set-up-copilot-cli/authenticate-copilot-cli)）。公式のインストールスクリプトで入れます（公式の手順: [Copilot CLI のインストール](https://docs.github.com/ja/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli)）。

```zsh
curl -fsSL https://gh.io/copilot-install | bash
```

> Homebrew を入れている場合は `brew install --cask copilot-cli` でも入ります。

インストールが終わったら、**表示される案内に従い、ターミナルを閉じて開き直してから**起動します。初回は GitHub アカウントでのログインを求められます（画面の案内に沿って `/login` を実行します）。

```zsh
copilot
```

#### 「command not found」と出たら

多くのエージェントは `~/.local/bin` にインストールされます。次を実行してから、ターミナルを開き直してください。

```zsh
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
```

- 実行したら、**ターミナルを閉じて開き直して**ください
- このコマンドは**1回だけ**実行します（くり返すと、同じ設定が何度も書き足されてしまいます）

### 3. 作業フォルダを作る

これから作るもの（このガイド・AI 仕事部屋・アプリなど）を置く場所を、先に作っておきます。**どこに何を置くか迷わない**ように、このガイドでは次の形にそろえます。

```
~/orca/              ← ホームフォルダの中の「orca」
├── projects/        本体を置く（このガイド・AI 仕事部屋・作ったアプリ）
├── workspaces/      Orca が自動で作る作業フォルダ（自分では触らない）
└── templates/       自分で作った雛形（最初は空。あとで AI が作る）
```

次のコマンドで、3つのフォルダをまとめて作ります（すでにあっても大丈夫です）。

```zsh
mkdir -p ~/orca/projects ~/orca/workspaces ~/orca/templates
```

Finder で確かめます。ホームフォルダが開き、`orca` フォルダが選ばれた状態になります。

```zsh
open -R ~/orca
```

> 選ばれている `orca` フォルダを、Finder の左側のサイドバー（よく使う項目）にドラッグしておくと、次からすぐに開けます。

### 4. Orca を入れる

[onOrca.dev/download](https://onorca.dev/download) から DMG をダウンロードします。Apple Silicon 用と Intel 用に分かれているので、[パソコンの種類](#パソコンの種類arm64--x64を確認する)に合うものを選びます（[GitHub Releases](https://github.com/stablyai/orca/releases) では、Apple Silicon は `orca-macos-arm64.dmg`、Intel は `orca-macos-x64.dmg`）。

使い方は [04-orca.md](04-orca.md) を参照してください。

### 5. 動作確認

```zsh
git --version
```

続けて、入れたエージェントのコマンドを実行します。バージョン（数字）や使い方が表示されれば OK です。

Claude Code：

```zsh
claude --version
```

Codex：

```zsh
codex --version
```

Antigravity：

```zsh
agy --help
```

GitHub Copilot：

```zsh
copilot --version
```

ここまでできれば、AI 駆動開発を始められます。次は [04-orca.md](04-orca.md) へ進みます。

### 6. 効率化アプリ（任意・おすすめ）

各公式サイトからダウンロードできます（Homebrew があれば `brew install --cask raycast shottr clipy` でも入ります）。

| アプリ | 用途 |
|---|---|
| [Raycast](https://www.raycast.com/) | ランチャー。アプリ起動・クリップボード履歴・ウィンドウ整列・よく使う文章の登録など |
| [Alfred](https://www.alfredapp.com/) | Raycast と役割が近いランチャー。どちらか1つで十分 |
| [Shottr](https://shottr.cc/) | スクリーンショット。注釈・モザイク・画像内の文字のコピー（OCR）ができる |
| [Clipy](https://clipy-app.com/) | 無料のクリップボード履歴。過去にコピーした文章を呼び出せる。よく使う文章（スニペット）も登録できる |

公式サイトは次のような画面です。ダウンロードするときの目印にしてください（見た目は更新されることがあります）。

Raycast（raycast.com）：

![Raycast の公式サイト](images/02-raycast-site.png)

Alfred（alfredapp.com）：

![Alfred の公式サイト](images/02-alfred-site.png)

Shottr（shottr.cc）：

![Shottr の公式サイト](images/02-shottr-site.png)

Clipy（clipy-app.com）。下の青い部分の画像が、Clipy のメニュー（コピーの履歴とスニペット）の例です：

![Clipy の公式サイト](images/02-clipy-site.png)

使い方は [10-tools.md](10-tools.md#効率化アプリ) を参照してください。

---

## ステップアップ

### Homebrew（アプリをコマンドで入れる仕組み）

公式サイト: [brew.sh](https://brew.sh/ja/)

```zsh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

完了時に表示される「Next steps」の2行（`echo ... >> ~/.zprofile` と `eval ...`）を必ず実行してください。

```zsh
brew --version
```

### GitHub アカウントと GitHub CLI

GitHub を使うと、作ったものを**ネット上にバックアップ**したり、**他の人と共有・レビュー**したりできます。1人で手元だけで作るなら、なくても困りません。

> **仕事で使う場合**は、会社が管理する GitHub（会社の組織のアカウント・リポジトリ）を使います。仕事の成果物を、個人のアカウントに置かないようにします（[仕事で使う場合](01-choose-agent.md#仕事で使う場合)）。

1. [github.com](https://github.com/) でアカウントを作成
2. GitHub CLI を入れてログイン

```zsh
brew install gh
```

ログインします。質問には `GitHub.com` → `HTTPS` → `Login with a web browser` の順に答えます。

```zsh
gh auth login
gh auth setup-git
```

ログインできたか確認します。

```zsh
gh auth status
```

3. 変更履歴のメールアドレスを、GitHub の非公開用アドレスに変更（公開リポジトリでメールアドレスを出さないため）
   - GitHub の Settings → Emails にある `xxxx+ユーザー名@users.noreply.github.com` を使います
   - 次の1行目は、`"` の間を自分のアドレスに書き換えてから実行します。2行目はそのまま実行します

```zsh
git config --global user.email "xxxx+ユーザー名@users.noreply.github.com"
```

```zsh
git config --global push.autoSetupRemote true
```

4. 作ったものを GitHub にバックアップします。いちばん簡単なのは、そのプロジェクトでエージェントに頼むことです。

```
このプロジェクトを GitHub の非公開リポジトリにバックアップして
```

自分で行う場合は、プロジェクトのフォルダ（例: `my-app`）に移動して、次を実行します。**非公開（private）**のリポジトリが作られ、これまでの変更がまとめて送られます。

```zsh
cd ~/orca/projects/my-app
gh repo create my-app --private --source=. --remote=origin --push
```

GitHub のページ（`https://github.com/あなたのユーザー名/my-app`）を開いて、自分のファイルが表示されれば完了です。2回目からは、エージェントに「GitHub に送って（push して）」と頼むだけです。

---

## 開発者向け

Web アプリなどを本格的に作るときに使います。

```zsh
brew install mise ripgrep jq
echo 'eval "$(mise activate zsh)"' >> ~/.zshrc
source ~/.zshrc
mise use -g node@lts
node -v
```

| ツール | 説明 |
|---|---|
| `mise` + Node.js | プログラムの実行環境。Web アプリ開発や、npm でツールを入れるときに必要 |
| `ripgrep` (`rg`) | 高速なファイル検索 |
| `jq` | JSON の整形 |

エディタ（AI が書いたコードを確認する用）：

```zsh
brew install --cask visual-studio-code
```

---

## よくあるトラブル

| 症状 | 対処 |
|---|---|
| `command not found` | ターミナルを開き直す。それでもダメなら、基本コース2の「command not found と出たら」を実行 |
| `xcode-select` で「すでにインストールされています」 | Git はもう入っています。そのまま次へ |
| `brew: command not found` | Homebrew の「Next steps」が未実行。`~/.zprofile` を確認 |
| `git push` で認証エラー | `gh auth setup-git` を実行 |
| 何をすればいいかわからない | エラー文をそのまま AI に貼って「どうすればいい？」と聞く |

---

<!-- nav-bottom -->
| ← 前へ: [01 AI エージェントの選び方](01-choose-agent.md) | [目次](../README.md#目次全ページ) | 次へ: [04 Orca のセットアップ](04-orca.md) → |
|:---|:---:|---:|
<!-- /nav-bottom -->
