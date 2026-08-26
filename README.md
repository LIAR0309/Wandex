# Wandex — Walking Route Generator

指定距離に近く、同じ道をできるだけ往復しないループ状の散歩ルートを現在地周辺から生成するPWAです。

[Live Demo](https://splendid-belekoy-0768b0.netlify.app/) · [Repository](https://github.com/LIAR0309/Wandex) · [![CI](https://github.com/LIAR0309/Wandex/actions/workflows/ci.yml/badge.svg)](https://github.com/LIAR0309/Wandex/actions/workflows/ci.yml)

![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=111) ![PWA](https://img.shields.io/badge/PWA-Service%20Worker-5A0FC8?logo=pwa)

## Overview

Wandex turns OpenStreetMap road data into a local walking graph, searches multiple route candidates, and selects a loop that balances target distance, outbound/return separation, and overlap with recent routes.

散歩の目的地を決めるアプリではなく、「今日は3km歩きたい」という入力から出発地点へ戻る経路を提案するツールです。

## Problem

毎回同じ散歩ルートになり、距離を変えたい日でも新しい周回コースを考えるのが面倒になる。

## Solution

現在地と目標距離から歩行可能な道路を取得し、複数のループ候補を自動生成します。目標距離との差、往路と復路の重複、過去ルートとの重複を評価して、最も条件に近い候補を地図に表示します。

## Features

| Feature | Implementation |
| --- | --- |
| Distance target | 0.5–10kmの範囲をスライダーで指定 |
| Road data | Overpass APIからOpenStreetMapの歩行可能way/nodeを取得 |
| Route search | 道路グラフ上でランダムコストを含むA*探索を反復 |
| Loop quality | 往路使用edgeへのペナルティで復路の重複を低減 |
| Route history | 最大10件を端末に保存し、過去edgeとの重複率を評価 |
| Navigation handoff | waypointを含むGoogle Maps経路URLを生成 |
| Installable UI | Web App ManifestとService Workerを含むPWA |

## Architecture

```mermaid
flowchart LR
    A[Current location + target distance] --> B[Overpass API]
    B --> C[OSM nodes and ways]
    C --> D[Walkable road graph]
    D --> E[A* candidate searches]
    E --> F[Distance and overlap scoring]
    F --> G[Leaflet route display]
    G --> H[Google Maps handoff]
    F --> I[Local route history]
```

## Technical challenges

- OSMのnode/wayレスポンスを、探索可能な隣接グラフへ変換する
- API endpointの失敗や不完全な道路網を扱う
- A*探索にランダム性を加えながら、処理時間を制限する
- 復路で往路edgeへ重いコストを与え、単純な往復を避ける
- 複数の方角と距離scaleを試し、指定距離に近い候補を選ぶ
- 過去ルートのedge集合と比較し、同じコースの再提案を減らす

## Tech stack

- HTML, CSS, Vanilla JavaScript
- [Leaflet](https://leafletjs.com/) with CARTO basemap tiles
- [OpenStreetMap](https://www.openstreetmap.org/) data via [Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API)
- Web App Manifest and Service Worker
- Browser Geolocation and localStorage

## Getting started

位置情報とService Workerを利用するため、ファイルを直接開かずlocalhostで配信します。

```bash
git clone https://github.com/LIAR0309/Wandex.git
cd Wandex
npx --yes serve -p 3000
```

Open `http://localhost:3000` and allow location access when prompted.

## Usage

1. 目標距離を0.5–10kmから選ぶ。
2. `ルートを生成` を押し、位置情報を許可する。
3. 距離と過去ルート重複率を確認する。
4. 必要なら再生成し、`Google Mapsで開く` からナビへ渡す。

## Design / engineering decisions

- **No routing backend:** OSM取得から探索までをブラウザ内で完結させ、運用コストを抑えています。
- **Multiple Overpass endpoints:** 単一endpoint障害時に別endpointを試します。
- **Penalties instead of hard bans:** 往路や履歴のedgeを完全禁止せずコストを上げるため、道路が少ない地域でも候補を残します。
- **Bounded attempts:** 方角・距離scaleを変えて探索しますが、回数とtimeoutを設けてUI停止を避けます。
- **Offline shell, online route data:** UI assetはキャッシュしますが、新しい道路データの取得にはネット接続が必要です。

## Limitations

- OSMデータの欠落、私道、工事、通行規制を完全には判断できません。現地表示と交通ルールを優先してください。
- Overpass APIの混雑やレート制限で生成に失敗する場合があります。
- ルートは最適性や安全性を保証するものではありません。
- Google Maps側でwaypointが再解釈され、表示ルートと完全一致しない場合があります。
- 自動テストは未整備です。現在の確認は静的検査と手動ブラウザ操作が中心です。

## Future improvements

- グラフ構築、A*、重複率、距離scoreのunit test
- 階段、坂、歩道、路面など道路特性によるfilter/scoring
- 生成結果のshare/exportと履歴比較UI
- endpoint状態、取得範囲、失敗理由の診断表示
- 実歩行ログを使った距離・経路品質の検証

## License

Source code is available under the [MIT License](LICENSE). Map data is © OpenStreetMap contributors and is available under the ODbL.
