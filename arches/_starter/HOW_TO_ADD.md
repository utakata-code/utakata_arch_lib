# 独自アーキテクチャの追加方法

このディレクトリは、あなた自身のアーキテクチャ(社内標準・オレオレアーキテクチャ)を
utakata に追加するための雛形です。

## 手順

1. このディレクトリを `arches/<your_arch_id>/` としてコピーする
2. `arch_definition.yaml` を編集する(全キーの説明はファイル内のコメント参照)
   - `id` はディレクトリ名と一致させる
   - `layers` にレイヤーとディレクトリ構成を定義する
   - `naming_rules` に命名規則(正規表現)を定義する
3. `layers/` 配下に、各レイヤーディレクトリと `GUIDE.md`(実装ガイド)を置く
4. `principles/` に絶対遵守のルール(アーキテクチャ概要・命名規則の説明)を置く
5. `skills/`(任意)に、このアーキテクチャ専用の Claude Code SKILL を置く

## 検証

utakata CLI から参照して動作を確認する:

```sh
utakata arch list                  # 一覧に <your_arch_id> が出る
utakata arch show <your_arch_id>   # レイヤー構造と命名規則が表示される
```

プロジェクトで使うには `utakata.yaml` の `project.architecture` に id を指定する。
独自リポジトリで公開する場合は、このリポジトリを fork するか、同じ構造の
リポジトリを作って `utakata.yaml` の `project.knowledge_repo.url` に指定する。

## ディレクトリ構造(必須は arch_definition.yaml のみ)

```
arches/<your_arch_id>/
├── arch_definition.yaml   # 必須。CLI が読む唯一の機械可読定義
├── principles/            # 推奨。絶対遵守ルール(人間・AI 向け)
├── layers/                # 推奨。レイヤーごとの GUIDE.md
├── dependencies/          # 任意。推奨パッケージの定義
└── skills/                # 任意。Claude Code SKILL(utakata skills sync が同期)
```
