# infra-lab

<!--
  Project-specific instructions.
  Common standards (style, Git, Nix) live in ~/dotfiles/home/claude/AGENTS.md (global).
  Keep this file short — only project-specific deltas.
-->

## Purpose

インフラ構成の学習と方式設計を行う実験場。1ファイルのHTMLアプリとして、構成要素の台帳、要件×方式案の比較表、SPOF・境界・制約のチェックリストを備える。

## Tech Stack

- HTML + CSS + JavaScript（単一ファイル、CDNなし、外部通信なし）
- 保存: localStorage + JSONの書き出し／読み込み

## Work Location

- 作業は Orca のワークツリー（ブランチ単位）で行う。main を直接編集しない（方針 B）
- ブランチ名・コミット形式は `~/dotfiles/home/claude/rules/git.md` に従う
- PR は、作業が完了して実装が確認できた時点で作る。merge はオーナーが指示したときだけ行う

## Common Commands

```bash
# Run: app/index.html をブラウザで開く（ビルド不要）
open app/index.html

# Test: 手動確認（自動テストはMVP対象外）
```

## Project-Specific Notes

- 成果物は `app/index.html` の1ファイル。外部依存を入れない
- 業務データは入れない（会社PCでも使えるようにするため）
- JSONの書き出し先は `exports/`（Gitで追跡しない。`.gitignore` に追加する）。Vault（Officer）には書かない
- 要件定義書は `docs/requirements.md` に置く（Vaultの `01_PROJECT/` には作らない）
- 優先順位: writing-dojo の後。MVP: 構成要素の台帳（レイヤ別）、要件×方式案の比較表、SPOF・境界・制約のチェックリスト
- 後回し: 検索の拡張、サイジング計算機、検証メモ、技術差分ログ、シミュレータ
