# utakata_arch_lib

**[utakata](https://github.com/utakata-code/utakata)** CLI が参照するアーキテクチャナレッジの公式リポジトリ。

アーキテクチャの知識(絶対遵守ルール・レイヤーガイド・AI スキル)をプロジェクトから分離して
一元管理し、utakata がこれを参照・同梱・フェッチする。

## 収録アーキテクチャ

| ID | 説明 |
|---|---|
| `clean_architecture` | Clean Architecture(4層): Domain → Infrastructure → Application → Presentation |
| `mvvm` | MVVM(3層): Model → ViewModel → View |
| `_starter` | 独自アーキテクチャを追加するための雛形([HOW_TO_ADD.md](arches/_starter/HOW_TO_ADD.md)) |

## ディレクトリ構造

```
arches/<arch_id>/
├── arch_definition.yaml   # 構造の機械可読定義(レイヤー・命名規則・層間依存グラフ・ガイド要約)
├── principles/            # 絶対遵守ルール(アーキテクチャ概要・構造と命名・協働ルール)
├── layers/                # レイヤーごとの GUIDE.md(実装ガイド)
├── dependencies/          # 外部依存の正: *.yaml(バージョン + 配置宣言)と *.md(解説)
└── skills/                # このアーキテクチャ専用の Claude Code SKILL
```

## utakata からの利用(v1.4.0 以降)

- **同梱されるもの**: utakata パッケージには実行時必須の `arch_definition.yaml`・
  `skills/`・`dependencies/*.yaml` が同梱される(リリース時に
  `tool/sync_arch_lib.dart` で同期)。構造コマンド(`create`/`apply`/`check`/
  `imports` 等)はこれだけで完結し、オフラインで動作する。
- **読み物(layers/ principles/ dependencies/*.md)**: 同梱されない。ガイドを初めて
  参照した時に、このリポジトリの**バージョン固定タグ**(CLI 側の
  `KnowledgeRepository.defaultRef` 定数が指す)から自動フェッチされ、
  `~/.utakata/cache/` にキャッシュされる。`utakata arch get` で事前取得も可能。
- **オーバーライド(オプトイン)**: 社内標準や独自アーキテクチャを使う場合は、
  同じ構造のリポジトリを作り、プロジェクトの `utakata.yaml` に指定する:

```yaml
project:
  knowledge_repo:
    url: "https://github.com/your-org/your_arch_lib.git"
    ref: "v1.0.0"
```

取得したコミット SHA は `utakata.lock` に固定され、`utakata arch get --update` で
明示的に更新するまで変わらない。

## リリース手順(メンテナ向け)

CLI は **main を追従しない**。既定ユーザーに届くのは常に「CLI に埋め込まれた
固定タグ」の内容であり、このリポジトリ側の変更が過去の CLI を壊さないための
仕組みなので、崩さないこと。

### 読み物(ガイド・principles・dependencies)だけを更新した場合

1. main へマージし、新しいタグを打つ(例: `v1.1.0`)
2. **既定ユーザーへ届けるには**: utakata CLI 側の
   `lib/src/1_domain/2_repositories/knowledge_repository.dart` の
   `defaultRef` 定数を新タグに更新し、CLI をパッチリリースする
   (バンドル再同期は不要 — 読み物は同梱されていないため)
3. リリースを待たずに使いたいユーザーは、`utakata.yaml` の `knowledge_repo` に
   新タグを明示して `utakata arch get` すればよい

### `arch_definition.yaml` / `skills/` / `dependencies/*.yaml` を更新した場合

これらは **CLI に同梱される**ため、タグだけでは既定ユーザーに届かない:

1. main へマージし、新しいタグを打つ
2. utakata CLI 側で `dart run tool/sync_arch_lib.dart <このリポジトリのパス>` を
   実行してバンドルを再生成し、`defaultRef` も新タグへ更新して CLI をリリースする

### 互換性の約束(CLI 側の取得処理が依存している)

- ルートは `arches/<arch_id>/` 構造を維持する(改名しない)
- `_` / `.` で始まるトップレベルディレクトリ(`_starter` 等)は取得対象外
- `arch_definition.yaml` の `detail_content_path` は
  アーキテクチャディレクトリからの相対パス(`layers/...`)で書く
  (CLI が取得時に `architectures/<id>/...` へ書き換える)
- 一度公開したタグは動かさない(SHA キャッシュの前提)

## ライセンス

utakata 本体と同じデュアルライセンス(GPL v3 / 商用)。詳細は utakata リポジトリを参照。
