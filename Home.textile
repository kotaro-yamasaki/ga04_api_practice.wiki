google cloud platform

>コンソールを開く>プロジェクトを新規作成する
>APIとサービス>ライブラリ>Google Analytics Reporting APIを検索して有効化する
>サービスアカウントを作成する>jsonキーを取得する
>サービスアカウントのメールアドレスをコピーしておく

Google Analytics

>管理⚙️>ユーザー管理>アカウントの権限を追加する、さっきのメールアドレスを登録
>Google analyticsのプロパティIDをコピーしておく

ターミナル
 pip install google-analytics-data

コード
pythonファイル、jsonキー、.envファイル、gitignoreファイルを作成する
KEY_FILE ="jsonファイルの名前"
PROPERTY_ID ="GA4のプロパティID"を指定する

import json
import os
from dotenv import load_dotenv
from google.analytics.data_v1beta import BetaAnalyticsDataClient
from google.analytics.data_v1beta.types import RunReportRequest, DateRange, Dimension, Metric, OrderBy
…



