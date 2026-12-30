# 用途別の構成例

資料の用途ごとに、`main_figure` に使う図と、折りたたみに入れる内容の例を示す。

## 構成の一覧

| 用途 | `main_figure` | `decisions` | `sections`(折りたたみ) |
| --- | --- | --- | --- |
| 説明が伝わらなかった | つまずいた箇所だけの `diagram`、または実際の画面を描いた `figure` | なし | なし |
| 方針の承認 | 前と後を並べた `columns` | 採用する案 | `table`(変更するファイル、テスト) |
| 選択肢の比較 | 案を並べた `columns`、または短い `table` | どの案にするか | `table`(判断軸ごとの詳細) |
| 仕組みの説明 | `diagram` | なし | `table`(用語)、`code` |
| 調査メモ、記事 | 結論を示す `bars` か `diagram` | なし | `table`、`resources`、`raw_markdown` |
| 障害報告 | 原因の箇所を `error` にした `diagram` | 再発防止策 | `flow`(時系列)、`table`(担当、期限) |
| 仕様書 | `diagram`(構成) | 未決事項 | `table`(要件、API)、`code`、`raw_markdown` |
| 業務フロー | `lane` で担当者を分けた `diagram` | なし | `table`(手順ごとの入力と出力) |
| テーブル設計 | `fields` で列を書いた `diagram` | 主キーなど、後から変えにくい点 | `table`(変更点)、`code`(SQL) |

## `columns` で前と後を並べる

比較しやすいよう、各列のブロックの種類と順番を揃える。`diagram` を並べるときは、図の向きも `direction` で揃える。

```json
{
  "type": "columns",
  "items": [
    {
      "title": "WebSocket",
      "blocks": [
        { "type": "diagram", "direction": "down", "edges": [["ブラウザA", "サーバー"], ["サーバー", "ブラウザB"]] }
      ]
    },
    {
      "title": "WebRTC",
      "tag": { "text": "おすすめ", "kind": "success" },
      "blocks": [
        { "type": "diagram", "direction": "down", "edges": [{ "from": "ブラウザA", "to": "ブラウザB", "label": "直接", "both": true }] }
      ]
    }
  ]
}
```

## 短い `table` で案を比べる

`main_figure` に置く表は、1マスを20字以内にする。文章を入れると、読まないと比べられなくなる。

```json
{
  "type": "table",
  "headers": ["", "A: 自作する", "B: 既製品を使う"],
  "row_headers": true,
  "rows": [
    ["使い始める日", "3週間後", "[[success|今日]]"],
    ["毎月の費用", "[[success|0円]]", "3,000円"],
    ["項目の追加", "[[success|自由]]", "できない"]
  ]
}
```

## `code` で修正前後を比較する

```json
{
  "type": "code",
  "items": [
    { "title": "修正前", "tag": { "text": "Bad", "kind": "error" }, "text": "HTTP/1.1 200 OK\n\n{ \"success\": false }" },
    { "title": "修正後", "tag": { "text": "Good", "kind": "success" }, "text": "HTTP/1.1 403 Forbidden\n\n{ \"status\": 403 }" }
  ]
}
```

## `bars` で内訳を表示する

```json
{
  "type": "bars",
  "title": "DBの時間が340ms減った",
  "series": ["DB", "外部API", "描画"],
  "unit": "ms",
  "items": [
    { "label": "改善前", "values": [420, 310, 90] },
    { "label": "改善後", "values": [80, 310, 90] }
  ]
}
```

グラフの最大値は `max` で指定する。省略した場合はデータの最大値になり、`display` か `unit` に `%` が含まれる場合は100になる。

## `banner` と `notice` の使い分け

- `banner`: 必ず読んでほしい重要な情報。多用すると重要度が伝わらなくなる。
- `notice`: 読まなくても本文を理解できる補足情報。
