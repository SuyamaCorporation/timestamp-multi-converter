# タイムスタンプ多形式コンバータ
- rank: 443
- category: I-utility
- track: practical
- 概要: UNIX 秒/ミリ秒/ISO 8601/RFC 2822/日本語形式/和暦などを相互変換。タイムゾーン 12 種（JST/UTC/PST/EST/CST/GMT/CET/SGT/IST/AEST 他）切替、現在時刻スナップショット、最近 10 件履歴を localStorage 保存。

## 使い方
1. テキストボックスにタイムスタンプを入力（UNIX 秒/ミリ秒/ISO/RFC/和暦/日本語）。
2. 「表示タイムゾーン」を選択すると ISO/日本語/和暦の表示が切替。
3. 「現在時刻」ボタンで現在の UNIX 秒を即入力。
4. 結果カードをクリックでクリップボードへコピー。
5. 入力するたび履歴に追記され、「再変換」で復元可。

## 仕様
- 静的 SPA・Tailwind CDN・localStorage 永続化
