# Wandex — Walking Route Generator

[English](README.md) | [日本語](README.ja.md)

指定距離に近く、同じ道をできるだけ往復しないループ状の散歩ルートを現在地周辺から生成するPWAです。

[Live Demo](https://splendid-belekoy-0768b0.netlify.app/) · [Repository](https://github.com/LIAR0309/Wandex) · [![CI](https://github.com/LIAR0309/Wandex/actions/workflows/ci.yml/badge.svg)](https://github.com/LIAR0309/Wandex/actions/workflows/ci.yml)

![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=111) ![PWA](https://img.shields.io/badge/PWA-Service%20Worker-5A0FC8?logo=pwa)

## 概要

WandexはOpenStreetMapの道路データをローカルの歩行グラフに変換し、複数のルート候補を探索して、目標距離・往路と復路の分離・最近のルートとの重複のバランスが取れたループを選択します。

散歩の目的地を決めるアプリではなく、「今日は3km歩きたい」という入力から出発地点へ戻る経路を提案するツールです。

## 課題

毎回同じ散歩ルートになり、距離を変えたい日でも新しい周回コースを考えるのが面倒になる。

## 解決策

現在地と目標距離から歩行可能な道路を取得し、複数のループ候補を自動生成します。目標距離との差、往路と復路の重複、過去ルートとの重複を評価して、最も条件に近い候補を地図に表示します。

## 機能

| 機能 | 実装 |
| --- | --- |
| 距離の目標 | 0.5–10kmの範囲をスライダーで指定 |
| 道路データ | Overpass APIからOpenStreetMapの歩行可能way/nodeを取得 |
| ルート探索 | 道路グラフ上でランダムコストを含むA*探索を反復 |
| ループの品質 | 往路使用edgeへのペナルティで復路の重複を低減 |
| ルート履歴 | 最大10件を端末に保存し、過去edgeとの重複率を評価 |
| ナビへの受け渡し | waypointを含むGoogle Maps経路URLを生成 |
| インストール可能なUI | Web App ManifestとService Workerを含むPWA |

## アーキテクチャ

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

## 技術的な課題

- OSMのnode/wayレスポンスを、探索可能な隣接グラフへ変換する
- API endpointの失敗や不完全な道路網を扱う
- A*探索にランダム性を加えながら、処理時間を制限する
- 復路で往路edgeへ重いコストを与え、単純な往復を避ける
- 複数の方角と距離scaleを試し、指定距離に近い候補を選ぶ
- 過去ルートのedge集合と比較し、同じコースの再提案を減らす

## 技術スタック

- HTML, CSS, Vanilla JavaScript
- [Leaflet](https://leafletjs.com/)（CARTOのベースマップタイル使用）
- [OpenStreetMap](https://www.openstreetmap.org/)データ（[Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API)経由）
- Web App ManifestとService Worker
- ブラウザのGeolocationとlocalStorage

## はじめ方

位置情報とService Workerを利用するため、ファイルを直接開かずlocalhostで配信します。

```bash
git clone https://github.com/LIAR0309/Wandex.git
cd Wandex
npx --yes serve -p 3000
```

`http://localhost:3000` を開き、求められたら位置情報へのアクセスを許可してください。

## 使い方

1. 目標距離を0.5–10kmから選ぶ。
2. `ルートを生成` を押し、位置情報を許可する。
3. 距離と過去ルート重複率を確認する。
4. 必要なら再生成し、`Google Mapsで開く` からナビへ渡す。

## 設計・エンジニアリング上の判断

- **ルーティング用バックエンドなし:** OSM取得から探索までをブラウザ内で完結させ、運用コストを抑えています。
- **複数のOverpass endpoint:** 単一endpoint障害時に別endpointを試します。
- **完全禁止ではなくペナルティ:** 往路や履歴のedgeを完全禁止せずコストを上げるため、道路が少ない地域でも候補を残します。
- **試行回数の上限:** 方角・距離scaleを変えて探索しますが、回数とtimeoutを設けてUI停止を避けます。
- **オフラインのシェル、オンラインのルートデータ:** UI assetはキャッシュしますが、新しい道路データの取得にはネット接続が必要です。

## 制限事項

- OSMデータの欠落、私道、工事、通行規制を完全には判断できません。現地表示と交通ルールを優先してください。
- Overpass APIの混雑やレート制限で生成に失敗する場合があります。
- ルートは最適性や安全性を保証するものではありません。
- Google Maps側でwaypointが再解釈され、表示ルートと完全一致しない場合があります。
- 自動テストは未整備です。現在の確認は静的検査と手動ブラウザ操作が中心です。

## 今後の改善

- グラフ構築、A*、重複率、距離scoreのunit test
- 階段、坂、歩道、路面など道路特性によるfilter/scoring
- 生成結果のshare/exportと履歴比較UI
- endpoint状態、取得範囲、失敗理由の診断表示
- 実歩行ログを使った距離・経路品質の検証

## ライセンス

ソースコードは[MIT License](LICENSE)の下で利用できます。地図データは© OpenStreetMap contributorsで、ODbLの下で利用できます。
