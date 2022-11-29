# Welcome to the autoplay-test wiki!

このアプリケーションはTauriフロントエンドのオーディオ自動再生についての検証用として作成しました。

## 経緯
Tauriを使用した簡単な[アラームアプリケーション](https://github.com/marochat/weekly-alarm)を作成しています。
Macで開発を行い、運用はRaspberryPi(Debian Linux11)を搭載した据置機器にて行います。
しかし、開発時(Mac)では再生出来ていたアラーム音が実装環境(Linux)では再生出来ませんでした。
その問題点を検証するためのテストプログラムを作成しました。

## テストプログラムの内容

- sample1: play with user interactive (button push)
- sample2: play with user interactive (but pre-create AudioContext non-interactive)
- sample3: play after 1s timer play == autoplay test


## テスト結果
||mac|windows|Linux|
|-|-|-|-|
|sample1|OK|OK|OK|
|sample2|OK|OK|NG|
|sample3|OK|OK|NG|

Linux環境では、ユーザーアクションをトリガとせずにオーディオ再生を行うことが出来なかった（sample3）。また、ユーザーアクションをトリガとせずに作成されたAudioContextを用いたオーディオ再生が出来なかかった(sample2)。

