# PHONE TELEMETRY

F1のステアリングホイールのディスプレイ風に、スマホの機種名・スペック・バッテリー残量などを表示するWebアプリ（PWA）です。

- 機種名・バッテリー等、ブラウザで取得できる情報は実測値を表示します
- CPU使用率・CPU温度などWebから取得できない項目は「SIM（推定）」と明示したシミュレーション表示です
- CPU名・ストレージ総容量などは、機種名やGPU名などから推定し「推定」と明示します
- データは端末内でのみ表示され、外部に送信されることはありません

## GitHub Pagesで公開する

1. GitHubで `phone-telemetry` というリポジトリを作成する
2. このフォルダの中身（`index.html` / `manifest.json` / `sw.js` / `icon-192.png` / `icon-512.png` / `README.md`）をリポジトリのルートにアップロードする
3. リポジトリの Settings → Pages → Source を `Deploy from a branch`、Branch を `main` / `(root)` にして保存する
4. 数分後、`https://<ユーザー名>.github.io/phone-telemetry/` で公開されます

## スマホにインストールする（PWA）

- Android（Chrome）: URLを開いて、画面内の「アプリを入れる」ボタンをタップ（出ない場合はメニュー「⋮」→「アプリをインストール」）
- iPhone（Safari）: URLを開いて、「アプリを入れる」ボタンの案内どおり、共有ボタン →「ホーム画面に追加」

ホーム画面のアイコンから、アドレスバーなしの全画面で起動します。

## Androidアプリ版

CapacitorでビルドしたAPK版もあります。ネイティブ機能でストレージ総容量・メモリ・SoC名・バッテリー温度・熱状態を実測表示できます。
