# designer の環境構築

designer が準備の工程で上から順に確認し、結果をこのファイルに書く。
足りないものは自分で導入せず、PM に返す。導入はユーザーの了承を得てから行う。

- **確認日**: 未確認
- **結果**: 未確認（使える / 一部使えない / 使えない）

## 必要なもの

| 必要なもの | 使う目的 | 確認方法 | 結果 |
|---|---|---|---|
| Python 3 | ui-ux-pro-max の検索 | `python --version`。なければ `python3 --version`、`py -3 --version` | |
| `impeccable:impeccable` | 設計の進め方と品質の基準 | Skill ツールで呼び出せる | |
| `ui-ux-pro-max:ui-ux-pro-max` | 配色、書体、UX 指針の調査 | Skill ツールで呼び出せる。続けて検索を1回実行し、結果が返る | |

## 足りないときの導入方法（ユーザーが実行）

Python は PowerShell で `winget install Python.Python.3.12` を実行するか、python.org から入れる。

スキルは Claude Code で次を実行する。

```
/plugin marketplace add pbakaus/impeccable
# 続けて /plugin を開き、Impeccable を選んで導入

/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill
/plugin install ui-ux-pro-max@ui-ux-pro-max-skill
```

導入後は Claude Code を再起動し、上の表をもう一度確認する。

## 使えないものがあるとき

- ui-ux-pro-max だけ使えない: impeccable だけで進め、タスクファイルに書く。
- impeccable が使えない: 品質の基準がなくなるため、作業を止めて PM に返す。

## ファイルの置き場所

| 置くもの | 場所 |
|---|---|
| 画面ごとの仕様 | `ai-docs/design/<画面名>.md` |
| 画面のモック | `ai-docs/design/<画面名>.html`（ブラウザで直接開ける1ファイル） |
| 全画面に共通の見た目 | `DESIGN.md` |

## この環境で分かったこと

次回も必要になる注意点だけを書く。
