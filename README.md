# LAB NOTE（個人用 学習・復習アプリ）

## ファイル構成
| ファイル | 役割 |
|---|---|
| index.html | アプリ本体（CSS・JSもすべてこの1ファイル。外部依存なし） |
| manifest.webmanifest | ホーム画面追加用の設定 |
| sw.js | オフラインでも起動できるようにするキャッシュ |
| icon-180.png / icon-512.png | アイコン |

## iPhoneで使う（PWA）
1. この5ファイルをGitHub Pagesなど、HTTPSのURLで公開する
2. iPhoneのSafariでそのURLを開く
3. 共有ボタン →「ホーム画面に追加」
4. 以後はホーム画面のアイコンから起動する（Safariのタブで使うと、iOSが長期間未使用のデータを消すことがあるため、必ずホーム画面から使う）

## データ
- すべてiPhone内（そのアプリのlocalStorage）に保存。サーバーには送信しない
- 設定 →「バックアップを書き出す」でJSONを「ファイル」アプリ／iCloud Driveに保存。2週間バックアップがないと「今日」画面に知らせが出る
- 復元は 設定 →「読み込む」
- Markdown書き出し：ノート単位／タグ単位／全件。Obsidianのfrontmatter形式

## 将来Xcodeで自分のiPhoneに入れる場合
index.html が1ファイルで完結しているので、そのまま包めます。
1. Xcodeで iOS App（SwiftUI）を新規作成し、index.html と icon をプロジェクトに追加
2. WKWebView で `Bundle.main.url(forResource:"index", withExtension:"html")` を `loadFileURL` で読み込む
3. 自分のApple ID（無料）で署名して実機に転送（無料署名は7日ごとに再転送が必要。有料の開発者登録なら1年）
4. 注意：PWA版とXcode版はデータ保存場所が別。移行は「バックアップを書き出す → 読み込む」で行う
