# 開発タスクまとめ

## 優先Task
* (App) Push通知で朝昼晩のニュースを通知（購読業種の最新ニュース）
* (Admin) 業種IDでSubscription検索
* (Admin) subscription|industry removeを簡単に。

## IndustryNews(android)
* 電源OFFからONにした時にリストが表示されない不具合対応
* Click順ソートに切り替える機能
* Reloadタイミングの制御（同じ内容なら極力APIを叩きたくない）
* 新着ソート時のPaging（できれば自動に）

## ifinance-common
* Subscriptionにactiveフラグを追加

## ifinance-api
* アプリケーションサーバーを別途立てる

## ifinance-batch
* Subscriptionにactiveフラグを追加