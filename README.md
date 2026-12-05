# note-tools

note（note.com）の記事を使った、小さなブラウザ向けツールを集めたリポジトリです。
いずれも単体のHTMLファイルが本体で、ブラウザで開いて使います。

## 公開ページ（GitHub Pages）

- [note 投稿カレンダー](https://mumei-no.github.io/note-tools/calendar.html)
  - ユーザーを指定する場合: https://mumei-no.github.io/note-tools/calendar.html?user=mumeino
- [note タイピング](https://mumei-no.github.io/note-tools/typing.html)

## ツール

処理フローや仕様の詳細は [docs/SPEC.md](docs/SPEC.md) にまとめています。

### `calendar.html` — note 投稿カレンダー

- note のアカウントのRSSフィードを取得し、記事を投稿日の月カレンダーに表示します（デフォルトは公式の `info`）
- 記事をクリックするとモーダルが開き、note の記事へリンクします
- 前月／次月／今月への移動と、文字サイズの切り替え（標準／大）ができます
- FullCalendar、jQuery、98.css をCDNから読み込んでおり、表示は 98.css 風のウィンドウデザインです
- URLパラメータ `?user=<ユーザー名>` で表示するユーザーを指定できます（カンマ区切りで複数指定も可）。指定がない場合は `info` を表示します

### `typing.html` — note タイピング

- note 公式（`info`）のRSSから最新記事を取得し、最初の1文をタイピング練習の課題にします
- kuromoji で漢字の読みを取得し、wanakana でローマ字に変換します。課題はローマ字で入力して進めます
- kuromoji 本体（`kuromoji.js`）と辞書（`dict/`）はローカルから読み込み、wanakana はCDNから読み込みます

## ファイル構成

| パス | 内容 |
| --- | --- |
| `calendar.html` | note 投稿カレンダー |
| `typing.html` | note タイピング |
| `kuromoji.js` | 日本語形態素解析ライブラリ kuromoji のバンドル（`typing.html` がローカルで使用） |
| `dict/` | kuromoji 用の辞書データ（`.dat` / `.dat.gz`） |

## 使い方

各HTMLファイルをブラウザで開いて使います。

- `typing.html` は `kuromoji.js` と `dict/` を相対パスで読み込むため、ファイル一式を同じ構成のまま配置してください
- どちらのツールも、RSSの取得に rss2json のAPI（`api.rss2json.com`）を利用するため、インターネット接続が必要です
