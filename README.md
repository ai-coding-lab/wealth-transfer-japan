# wealth-transfer-japan

日銀の家計金融資産統計や相続税関連の公的資料をもとに、相続時のお金の動きを説明用モデルとして 9:16 の縦長画面で可視化する Web アプリです。

## Run

```bash
docker compose up --build
```

ブラウザで以下を開きます。

- `http://127.0.0.1:8887`
- `http://127.0.0.1:8887/summary.html`

## Files

- `src/index.html`: メインの可視化
- `src/summary.html`: 冒頭 3 秒向けサマリーページ
- `src/narration-script.json`: ナレーション用の場面構成
- `doc/README.md`: 構成・データフロー資料

## Notes

- 金額や配分率は公的統計を参考にした説明用モデルです
- 外部ライブラリは使わず、Canvas 2D と素の JavaScript で実装しています
