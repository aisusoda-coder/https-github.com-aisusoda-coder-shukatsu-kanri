# スマホアプリ化メモ

このアプリはPWAとして使える構成です。GitHub PagesでHTTPS公開すると、スマホのホーム画面に追加できます。

公開対象は `public-app` です。ここには初期企業データやログインIDを入れません。

## GitHub Pages

1. GitHubで空のリポジトリを作る。
2. ローカルで `.\publish-to-github.ps1 -RemoteUrl "https://github.com/<user>/<repo>.git"` を実行する。
3. GitHubの `Settings > Pages` で `Source` を `GitHub Actions` にする。
4. `Deploy mobile PWA to GitHub Pages` が成功するとURLが発行される。

## iPhone

1. GitHub PagesのURLをSafariで開く。
2. 共有ボタンを押す。
3. `ホーム画面に追加` を選ぶ。

## Android

1. GitHub PagesのURLをChromeで開く。
2. メニューから `アプリをインストール` または `ホーム画面に追加` を選ぶ。

## 注意

スマホとPCのデータは自動同期されません。データ移行にはアプリ内の `JSON保存` と `JSON読み込み` を使います。
