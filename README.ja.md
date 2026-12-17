# TripCast — Weather API Backend

TripCastのAndroidアプリに天気・大気質・都市情報・旅行先推薦を提供するFastAPIサーバーです。OpenWeather APIのデータを旅行日程に合わせて整形し、Firestoreに保存された天気情報の変化を監視する処理も備えています。

[プロジェクト全体の紹介](https://github.com/Mobile-Programming-Team1/TripCast)

## 技術スタック

- Python、FastAPI、Uvicorn、Pydantic
- OpenWeather API、timezonefinder、pandas
- Firebase Admin SDK、Cloud Firestore、FCM
- schedule、Docker / Docker Compose

## 主なREST API

| メソッド | パス | 内容 |
| --- | --- | --- |
| POST | `/weather/` | 都市・開始日・終了日を指定した日別天気情報の取得 |
| POST | `/air/` | 都市・期間を指定した大気質情報の取得（1〜5段階） |
| GET | `/cities` | 対応都市一覧の取得 |
| GET | `/recommendation` | 指定の天気・日付に対応する都市の推薦 |

API仕様の詳細は起動後のSwagger UI（`http://localhost:8000/docs`）から確認できます。

### APIリクエスト例

```bash
curl -X POST "http://localhost:8000/weather/?city=Seoul&start_date=20250605&end_date=20250605"
```

## ソース構成

| ファイル | 役割 |
| --- | --- |
| `app/main.py` | FastAPIアプリ、ルーター、監視スレッドの起動 |
| `app/api/weather.py` | 天気情報API |
| `app/api/air.py` | 大気質情報API |
| `app/api/city.py` | 都市一覧API |
| `app/api/recommendation.py` | 都市推薦API |
| `app/api/util.py` | 都市座標、タイムゾーン、日付変換など |
| `app/weather_checker.py` | 天気監視・Firestore参照・FCM送信 |
| `app/model.py` | APIレスポンスモデル |

## データ取得・変換

都市名から座標とタイムゾーンを取得し、旅行日程の日付を基準にOpenWeather APIのリクエストを組み立てます。天気や大気質の取得可能期間を超える日付では前年のデータを参照する処理があり、取得結果を日別に整形してアプリに返します。前年のデータは将来の実際の予報とは異なります。

## 天気変化監視（担当：イ・ジュンヒョク）

Pythonの天気監視モジュールを追加し、以下の処理を実装しました。

1. Firestoreのユーザー情報と旅行日程を取得する。
2. 保存された都市・旅行日・天気情報を取り出す。
3. Weather APIから同じ都市・日付の天気情報を再取得する。
4. 大文字・小文字の違いを吸収して保存時の値と比較する。
5. 変化があれば該当端末のFCMトークンへ通知を送る。

```mermaid
flowchart TD
    S["定期実行"] --> F["Firestoreから旅行データ取得"]
    F --> W["Weather APIへリクエスト"]
    W --> C{"保存値と異なるか"}
    C -->|Yes| N["FCMで変更を通知"]
    C -->|No| E["通知なし"]
    N --> E
```

現在の `app/weather_checker.py` はテスト用に10秒間隔に設定されています。FastAPI起動時にバックグラウンドスレッドで監視処理が開始されます。運用時は監視頻度や通知の重複防止、エラー時の再試行などを調整する想定です。

## 起動方法

OpenWeatherおよびFirebaseの接続設定を準備してください。APIキーやサービスアカウントの秘密鍵は環境変数や安全な設定ファイルで管理します。

Docker Composeを利用する場合：

```bash
docker compose up -d --build
```

ローカルで実行する場合：

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
```

## 関連リポジトリ

- [TripCast Androidアプリ](https://github.com/Mobile-Programming-Team1/TripCast)
- [Firebase 初期実装](https://github.com/Mobile-Programming-Team1/Firebase)
