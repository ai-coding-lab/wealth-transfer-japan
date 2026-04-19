# wealth-transfer-japan ドキュメント

## ディレクトリ構成

```text
wealth-transfer-japan/
├── PROMPT.md
├── README.md
├── CONVERSATION.md
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
├── .gitignore
├── doc/
│   └── README.md
└── src/
    ├── index.html
    ├── summary.html
    ├── narration-script.json
    └── data/
        └── scenario.json
```

## 使用ライブラリ一覧

| 名前 | 種別 | 用途 |
|------|------|------|
| なし | Built-in | HTML / CSS / JavaScript / Canvas 2D のみで実装 |

## コンテナレベルのデータフロー

```mermaid
flowchart LR
    Browser["Browser / Viewer"] -->|HTTP :8887| Nginx["nginx container"]
    Nginx --> Index["index.html"]
    Nginx --> Summary["summary.html"]
    Nginx --> Narration["narration-script.json"]
    Nginx --> Scenario["data/scenario.json"]
```

## モジュールレベルのデータフロー

```mermaid
flowchart TD
    Scenario["scenario.json"] --> State["Simulation State"]
    State --> Events["Inheritance Event Generator"]
    Events --> Particles["Particle Flow Renderer"]
    Events --> Metrics["HUD Metrics"]
    Events --> Log["Event Log"]
    Metrics --> UI["DOM HUD Panels"]
    Particles --> Canvas["Canvas 2D"]
    UI --> Viewer["Viewer"]
    Canvas --> Viewer
```
