# GA4・GTM 計測設計／動作検証テンプレート

企業サイトの問い合わせ・資料請求の計測を設計し、実装後の動作確認から公開判定まで管理する無料テンプレートです。Excel・Google スプレッドシート・Notionなどで編集できるCSVとMarkdownを用意しています。

A Japanese-language measurement planning and QA template for Google Analytics 4 (GA4) and Google Tag Manager (GTM).

## ダウンロード・使い方

1. GitHubの「Code」から「Download ZIP」を選択します。
2. [計測設計テンプレート](GA4-GTM-QA-template.md)を読み、対象サイトのKPIとイベントを定義します。
3. 必要なCSVを表計算ソフトにインポートし、設計・テスト結果・公開判定・効果測定を記録します。CSVはUTF-8 BOM付きです。
4. 実サイトの計測設定・同意管理に合わせて検証してください。

| ファイル | 内容 |
|---|---|
| [GA4-GTM-QA-template.md](GA4-GTM-QA-template.md) | 計測設計・検証手順・公開判定 |
| [event-design.csv](csv/event-design.csv) | イベント設計（サンプル3行） |
| [qa-cases.csv](csv/qa-cases.csv) | 動作確認（9ケース） |
| [performance.csv](csv/performance.csv) | 比較前後のKPI管理 |
| [change-log.csv](csv/change-log.csv) | 変更履歴 |

## 特徴

- フォームのクリック、送信成功、有効問い合わせを区別
- 二重計測、入力エラー、サーバーエラー、再読み込み、同意設定を確認
- 計測設計と検証記録をイベントIDで関連づけ
- 未取得の数字を0として扱わない
- 外部API、会員登録、実行プログラムは不要

サンプルは架空です。この配布物はタグを自動で設定・送信するプログラムではありません。CSVとMarkdownの照合検証は実施していますが、個々のサイトでのGA4・GTM計測結果を保証するものではありません。認証情報や個人情報を記入・共有しないでください。

## 利用条件

[利用条件](USAGE.md)をご確認ください。

## 制作

株式会社unravel｜Webマーケティング支援・SEO・広告・サイト改善

[GA4・GTMの計測設計、設定や改善について相談する](https://unravelling-the-world.co.jp/media/contact/?utm_source=github&utm_medium=template&utm_campaign=ga4_gtm_qa)
