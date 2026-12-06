# MITSUTOYO現場管理（GitHub Pages ＋ Firebase 版）

スマホ・PCにインストールでき、全端末でデータが自動同期されるアプリです。
ログインID：`MITSUTOYO`　／　パスワード：Firebaseで自分で設定（コードには書かれていません）

## 手順（所要 約20分）

### 1. Firebaseの準備
1. https://console.firebase.google.com で「プロジェクトを追加」（Analyticsは不要）
2. **構築 → Authentication → 始める → ログイン方法 → 「メール/パスワード」を有効化**
3. **Authentication → ユーザー → ユーザーを追加**
   - メール：`mitsutoyo@mitsutoyo.example.com`（ログインID「MITSUTOYO」に対応）
   - パスワード：決めたパスワード（8文字以上）
4. **構築 → Firestore Database → データベースを作成**（本番モード、リージョンは asia-northeast1 など）
5. **Firestore → ルール** に `firestore.rules` の内容を貼り付けて「公開」
6. **プロジェクトの設定（歯車）→ マイアプリ → ウェブ（`</>`）** でアプリを登録し、表示される `firebaseConfig` の値を `firebase-config.js` に貼り付け

### 2. GitHubに公開
1. GitHubで新しいリポジトリを作成（例：`mitsutoyo-app`）
2. このフォルダの中身（`.nojekyll` を含む全ファイル）をアップロード
3. **Settings → Pages → Branch: main / root → Save**
4. 数分後に `https://ユーザー名.github.io/mitsutoyo-app/` で開けます
5. Firebase **Authentication → 設定 → 承認済みドメイン** に `ユーザー名.github.io` を追加

### 3. インストール
- iPhone：Safariで開く → 共有 → 「ホーム画面に追加」
- Android：Chromeで開く → メニュー → 「アプリをインストール」
- PC：Chrome/Edgeのアドレスバー右の「インストール」

### 4. 旧データの移行
今までのアプリの「設定 → データ → 書き出し」で保存 → 新アプリの「読み込み」で取り込み。

## 補足
- オフラインでも開けて入力でき、通信が戻ると自動で同期します。
- パスワードは「設定 → パスワード変更」から変更できます。
- 更新時は `sw.js` 内の `V='mt-…'` の値を変えるとスマホ側のキャッシュが更新されます。
- `firebase-config.js` の値は公開されても問題ありません。保護はログインとルールで行います。
