# templates（雛形）

新しく何かを始めるときに、**中身をまるごとコピーして使う**フォルダです。このフォルダの中では作業しません。

> このガイドでは、プロジェクトのフォルダ一式を「**雛形**（フォルダの雛形）」、AI 仕事部屋の中の `templates/` にある企画書などの形を「**ひな形**（書類のひな形）」と呼び分けています。このページは「フォルダの雛形」の話です。

| 雛形 | 使う場面 | コピー先の例 |
|---|---|---|
| [`ai-workroom/`](ai-workroom/) | **AI 仕事部屋**。企画・文章・SNS・調べもの・SEO など、AI に仕事を手伝ってもらうとき（[説明](../docs/05-ai-workroom.md)） | `~/orca/projects/my-workroom/` |
| [`new-project/`](new-project/) | アプリ・ツール・Web サイトなどを作るとき | `~/orca/projects/my-app/` |
| [`obsidian-vault/`](obsidian-vault/) | Obsidian でメモ・ナレッジを管理するとき | `~/orca/projects/my-vault/` |

> Windows の場合、コピー先は `C:\dev\orca\projects\my-app\` のようになります。

## コピーのイメージ

```
~/orca/projects/
├── ai-dev-setup/                 ← このガイド（コピー元）
│   └── templates/
│       ├── new-project/          ──┐
│       ├── obsidian-vault/       ──┼─┐
│       └── ai-workroom/          ──┼─┼─┐
├── my-app/            ←────────────┘ │ │  新しいプロジェクト
├── my-vault/          ←──────────────┘ │  Obsidian の保管庫
└── my-workroom/       ←────────────────┘  AI 仕事部屋
```

**ポイント:** コピー先は `ai-dev-setup` の中ではなく、**隣**（同じ `projects/` の下）です。

## いちばん簡単な方法: AI に頼む

Orca で `ai-dev-setup` を開き、エージェントに次のように頼みます。手順はスキル `create-from-template` に書いてあるので、正しい場所に作ってくれます。

```
templates の new-project を使って、my-app という名前で新しいプロジェクトを作って
```

```
templates の obsidian-vault を使って、my-vault という名前で Obsidian の保管庫を作って
```

```
templates の ai-workroom を使って、my-workroom という名前で AI 仕事部屋を作って
```

自分でコピーする手順は [09-build-projects.md](../docs/09-build-projects.md#テンプレートから新しいプロジェクトを作る) を参照してください。

## 自分の雛形を作る

使っているプロジェクトや AI 仕事部屋を、**自分の雛形**にできます。Orca で `ai-dev-setup` を開き、次のように頼みます（スキル `make-template`）。

```
my-workroom を、shop-workroom という名前で雛形にして
```

- 自分の雛形は、`ai-dev-setup` の中ではなく **`orca/templates/`** に保存されます（このフォルダに足すと、「このガイドを最新にして」のときに変更がぶつかるため）
- 仕事の記録・個人情報・秘密情報は入れず、固有の内容は「〇〇」に置き換えます
- 使うときは、ガイドの雛形と同じように「templates の shop-workroom を使って、〇〇という名前で作って」と頼みます

```
~/orca/
├── projects/
│   ├── ai-dev-setup/templates/   ← ガイドの雛形（このフォルダ）
│   └── my-workroom/              ──┐ 雛形にする
└── templates/                      │
    └── shop-workroom/            ←─┘ 自分の雛形
```

くわしくは [09 の「自分の雛形を作る」](../docs/09-build-projects.md#自分の雛形を作る) を参照してください。
