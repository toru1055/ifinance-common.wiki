# 開発タスクまとめ

## 優先Task
* (App) Titleの文字サイズ小さく、Title/Description文字数制限
* Subscriptionテーブルにactiveフラグを追加し、購読停止できるように
* (App) 電源OFFからONにした時にリストが表示されない不具合対応
* (Admin) 業種IDでSubscription検索 AND subscription list で業種IDも表示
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