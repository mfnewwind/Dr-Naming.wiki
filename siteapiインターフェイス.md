## siteapiとは

本サービスサイト内で使用するapiのことである。

## 共通

- フォーマット：JSON
- 外部からの接続を弾く

## ログイン制限

- ログイン制限のある部分は、`ensureAuthenticated()`にログインしていない場合の挙動を記述する
- ログインしてない場合は`{auth: false}`を返す。ステータスは200共通。50xはエラー時に限る。

## URL一覧

|URL|機能|auth|not auth|
|---|---|----|--------|
|/auth|ユーザはログインしているか？(最初に見に行く)|ユーザ詳細|{auth: false}|
|/users/:user/:repo|指定Repo取得|repoデータ|repoデータ|
|/users/:user|ユーザデータ取得|ユーザデータ|{auth: false}|