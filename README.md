# utakata_arch_lib

**[utakata](https://github.com/utakata-code/utakata)** code が参照するアーキテクチャナレッジの公式リポジトリ。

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
├── arch_definition.yaml   # CLI が読む唯一の機械可読定義(レイヤー・命名規則・ガイド)
├── principles/            # 絶対遵守ルール(アーキテクチャ概要・構造と命名・協働ルール)
├── layers/                # レイヤーごとの GUIDE.md(実装ガイド)
├── dependencies/          # 推奨パッケージ
└── skills/                # このアーキテクチャ専用の Claude Code SKILL
```

## utakata からの利用

- **デフォルト**: utakata パッケージはこのリポジトリの内容をリリース時に同梱する。
  通常の利用でネットワークアクセスは発生しない。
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

## ライセンス

utakata 本体と同じデュアルライセンス(GPL v3 / 商用)。詳細は utakata リポジトリを参照。
