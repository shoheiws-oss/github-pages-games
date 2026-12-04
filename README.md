# オンラインゲーム置き場（GitHub Pages 用）

シャドウレイダーズと DORASURE（ドラスレ）を、スマホから URL で遊べるようにするための公開用フォルダです。
このフォルダは git リポジトリとして初期化・コミット済みです。

## 中身

- `index.html` … ゲーム選択ページ（トップ）
- `shadow-raiders/index.html` … シャドウレイダーズ本体（約6.5MB）
- `dorasure/index.html` … ドラスレ本体（約41MB）

## 公開手順（PC で作業）

ドラスレ本体が 41MB あるため、GitHub の Web 画面からのアップロード（25MB まで）では入りません。
**GitHub Desktop** を使うのが一番簡単です。

1. GitHub アカウントがなければ https://github.com で作成する（無料）
2. GitHub Desktop をインストールしてサインインする
   https://desktop.github.com/
3. このフォルダをダウンロードして解凍する
4. GitHub Desktop で `File → Add local repository` → 解凍したフォルダを選ぶ
   （リポジトリとして認識されます）
5. 右上の `Publish repository` を押す
   - Name は好きな名前で OK（例：`my-games`）
   - **「Keep this code private」のチェックを外す**（公開リポジトリにしないと無料プランでは Pages が使えません）
6. GitHub のリポジトリページを開き、`Settings → Pages` で
   - Source： `Deploy from a branch`
   - Branch： `main` / `(root)` を選んで Save
7. 数分待つと `https://（ユーザー名）.github.io/（リポジトリ名）/` で公開されます
   - シャドウレイダーズ： `https://（ユーザー名）.github.io/（リポジトリ名）/shadow-raiders/`
   - ドラスレ： `https://（ユーザー名）.github.io/（リポジトリ名）/dorasure/`

## 遊び方

- URL を友達に送るだけ。全員が同じ URL を開き、部屋コードを合わせればオンライン対戦できます
- スマホ・PC 混在 OK。iPhone の Safari でも開けます
- ドラスレは読み込みが重いので Wi-Fi 推奨

## 更新するとき

- ゲーム本体を差し替えたら、このフォルダの該当 `index.html` を新しいものに置き換えて、
  GitHub Desktop で Commit → Push すれば数分で反映されます

## 注意

- 公開リポジトリなので、置いたファイルは誰でも見られる状態になります
- ゲームのオンライン同期は Firebase を使っているため、公開しても対戦データの仕組みは変わりません
