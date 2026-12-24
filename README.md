# Imai

国土地理院の住所検索 API を利用したジオコーディングのサンプルです。住所や地名を入力すると、候補の一覧と緯度、経度を表示し、地図にピンを置きます。

![「銀座」の検索結果。左に住所の一覧、右に地図があり、選んだ住所の行に色が付き、ピンが赤で表示されている](Images/App01.png)

## 構成

ソリューション `Imai` には、次のものが含まれています。

| 名前 | 種類 | 内容 |
| :--- | :--- | :--- |
| AddressSearch | キャンバスアプリ | 住所の入力、候補の一覧、地図の表示 |
| AddressSearch | クラウドフロー | 住所検索 API を呼び出し、結果をアプリに返す |
| Imai 住所検索 API の URL (`ya_addresssearch_apiurl`) | 環境変数 | フローが呼び出す API の URL |

```mermaid
flowchart LR
  App[アプリ AddressSearch] --> Flow[フロー AddressSearch]
  Flow --> API[国土地理院 住所検索 API]
  App --> Map[空間サービス]
```

## 前提条件

- Dataverse を使用できる Power Platform の環境
- 環境のデータポリシーで、HTTP アクションと「空間サービス」コネクタを使用できること
- HTTP アクションと「空間サービス」は、プレミアムのコネクタです。必要なライセンスは、[Power Platform のライセンスの概要](https://learn.microsoft.com/ja-jp/power-platform/admin/pricing-billing-skus)で確認してください

## 導入

1. `Solutions/Imai_1_1_0_0.zip` をダウンロードします。
1. [Power Apps](https://make.powerapps.com/) で環境を選択し、[ソリューション] > [ソリューションをインポート] からファイルをインポートします。
1. フロー `AddressSearch` がオンになっていることを確認します。
1. アプリ `AddressSearch` を編集で開き (Power Apps Studio)、保存して公開します。
1. アプリ `AddressSearch` を起動し、接続の許可を求められたら許可します。

> [!IMPORTANT]
> 編集で開いて公開する手順は省略できません。インポートしただけでは、アプリを再生したときに、地図の代わりに「組織のデータ ソースが必要です」というメッセージが表示されます。

接続先を変更する場合は、環境変数 `ya_addresssearch_apiurl` に、`?` より前の部分の URL を設定します。設定しない場合は、`https://msearch.gsi.go.jp/address-search/AddressSearch` を使用します。

## 使い方

1. 住所または地名を入力し、[ジオコーディング] を選択します。
1. 一覧から住所を選択します。地図がその位置に移動し、選択した住所のピンが赤で表示されます。一覧の行にも色が付きます。

地図に表示するピンは 50 件までです。51 件目以降の住所を一覧で選択した場合も、その住所のピンは表示されます。

## フローの応答

| 状態コード | 意味 | 本文 |
| :--- | :--- | :--- |
| 200 | 検索に成功した | GeoJSON の Feature の配列。該当する住所がない場合は空の配列 |
| 400 | 住所が入力されていない | `error.message` に理由 |
| 502 | API を呼び出せなかった、または応答を読み取れなかった | `error.message` に理由 |

`geometry.coordinates` は、経度、緯度の順です。

## 1.0.0.0 からの更新

同じ環境に 1.1.0.0 をインポートすると、アプリとフローが更新されます。

1.0.0.0 のアプリのファイルには、作成元の環境にあるフローを呼び出せる署名付き URL が含まれています。1.1.0.0 では削除し、1.0.0.0 の zip もリポジトリの最新のファイルから外しました。1.0.0.0 を作成した環境では、元のフローを無効にするか、削除してください。

## ソース

`Solutions/src` は、ソリューションを `pac solution unpack` で展開したものです。zip は次のコマンドで作成できます。

```sh
pac solution pack --zipfile Imai.zip --folder Solutions/src --packagetype Unmanaged
```

---

Copyright (c) 2022 YA-androidapp(https://github.com/YA-androidapp) All rights reserved.
