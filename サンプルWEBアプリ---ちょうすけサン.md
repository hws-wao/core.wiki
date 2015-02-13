### まずはドキュメント構造を決めよう

```json
{ "name": "イベント名",
  "memo": "備考",
  "schedule": [
    { "date": "2/3 19:00～" },
    { "date": "2月中旬" },
    { "date": "13:00前後" }
  ],
  "entry": [
    { "name": "たろう",
      "comment": "がんばります！",
      "schedule": [
        { "reply": "○" },
        { "reply": "○" },
        { "reply": "○" }
      ]
    },
    { "name": "はなこ",
      "comment": "あまり飲めません",
      "schedule": [
        { "reply": "×" },
        { "reply": "△" },
        { "reply": "○" }
      ]
    }
  ]
}
```