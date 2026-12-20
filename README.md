# Galanthus キャラDB

『FLOWER KNIGHT GIRL』のキャラのステータス・スキル・アビリティ・花言葉などを検索・比較し、自分の所持状況や編成を管理できる**非公式**のファンツールです。
合同会社EXNOA・ゲーム運営とは関係がありません。

## 使い方
- **ブラウザで使う**：https://shroudf-wq.github.io/galanthus-chara-db/ を開くだけで使えます。スマホではホーム画面に追加するとアプリとして起動し、オフラインでも使えます。
- **Windows版**：[Releases](https://github.com/shroudf-wq/galanthus-chara-db/releases/latest) の `Galanthus-win32-x64.zip` を展開し、`Galanthus.exe` を起動します。署名していないので、初回は「WindowsによってPCが保護されました」と出ることがあります。「詳細情報」→「実行」で起動できます。
- **Android版**：同じ Releases の `Galanthus.apk` を入れます。提供元不明のアプリのインストールを許可する必要があります。

どの版も、起動時に最新のキャラデータを自動で取り込みます。

## できること
- キャラの一覧・絞り込み・並べ替え、ひらがなや略称でのまとめ検索、効果で探す、2〜3体の比較
- キャラ詳細（スキル・アビリティ・花言葉・誕生花・モチーフの花の解説）
- 所持状況・スキルLv・タグ・メモの記録、集計
- 編成と出撃セット、効果の合計、高難易度ステージ向けのおすすめ、URL・QRコードでの共有

## データの扱い
- 所持状況・メモ・アイコンなど自分で入れた内容は、その端末（ブラウザ）の中にだけ保存され、どこにも送られません。
- 通信するのは、最新データの確認（GitHub）と文字のフォント（Google Fonts）だけです。アクセス解析や広告は入っていません。
- 「登録・管理」タブのバックアップで、別の端末へ移せます。

## 不具合・データの誤り
[Issues](https://github.com/shroudf-wq/galanthus-chara-db/issues) からお知らせください。

---

以下は作者向けのメモです。

- サーバー不要の静的サイトです。GitHub Pages などにそのまま置けば動きます。

## ファイル
- `index.html` … アプリ本体
- `data/chars.json` … キャラの基本データ（`updated` に更新日）
- `data/details.json` … スキル・アビリティなど（キーはNo.）
- `data/memories.json` … フラワーメモリー（`id` は所持記録のキーなので、既存の `id` は変えずに新しいものを末尾に追加する）
- `data/stages.json` … 高難易度ステージ（敵の名前・弱点属性・アビリティ、注意点のタグ。`id` は編成に記録されるので変えない）
- `sw.js` / `manifest.webmanifest` / `icons/` … オフライン対応とホーム画面用

## キャラデータの更新
1. `data/chars.json`・`data/details.json`・`data/memories.json`・`data/stages.json` を更新する
2. `data/chars.json` の `rev` と `data/version.json` の `rev` を、同じ数字で1つ上げる（`updated` も更新）
3. main ブランチに push する

アプリ（Web版・Windows版とも）は起動時に `version.json` を GitHub から確認し、`rev` が新しければ最新データを取得して切り替えます。
取得したデータは端末に保存されるので、次回からはオフラインでも最新データで起動します。
利用者の所持状況・アイコン・自分で編集した値はそのまま残ります（編集した値は、そのキャラについては利用者の値が優先されます）。

## Windows版
`desktop/` にElectron用の `main.js` と `package.json` があります。`desktop/web/` にこのリポジトリの `index.html`（Service Worker登録を除いたもの）・`data/`・`icons/` を置いて、`@electron/packager` で `--platform=win32 --arch=x64` を指定してビルドします。

### 新しいバージョンのお知らせ
Windows版は起動時に `desktop/latest.json` の `version` を確認し、自分より新しければ画面上部にお知らせを出します（ダウンロードページは GitHub の Releases に固定。アプリが自分で実行ファイルを入れ替えることはしません）。
新しい版を出すときは、先に Releases に zip を載せてから、`desktop/latest.json` の `version` を上げて push します（順番が逆だと、ダウンロードできない状態でお知らせが出ます）。

## 編成の共有
「編成」タブの「共有・読み込み」で、今の編成を URL・QRコード・コード（`GT1.` で始まる文字列）にできます。
URL は Web 版（GitHub Pages）を指していて、開くと取り込むか確認してから新しい編成として入ります。アプリ版では同じ画面の入力欄に URL かコードを貼り付けて読み込みます。
中身はキャラの No.・メモリーの `id`・百花錬成・ステージの `id` だけなので、これらの番号は変えないでください（所持状況やアイコンは含みません）。

## データの出典
スキル・アビリティ・花言葉・フラワーメモリー・高難易度ステージの敵情報は「FLOWER KNIGHT GIRL Wiki*」（wikiwiki.jp/flower2ch）の公開情報をもとにしています。ステータスは作者がゲーム内で記録した値です。誕生花と花の解説は、アプリ内の各欄に出典を載せています。
ゲームの画像・テキスト等の著作権は合同会社EXNOAに帰属します（『FLOWER KNIGHT GIRL』©2015 EXNOA LLC）。
キャラの画像は含みません（アイコンは各利用者が自分のスクショから端末内に登録します）。
