## User
### ユーザー登録機能

```mermaid
  sequenceDiagram
  autonumber
  participant User
  participant Frontend
  participant API

  User->>+Frontend: メールアドレスを入力する
  Frontend->>+API: メールアドレスを受け取る
  API->>+User: メールを送信する
  User->>+Frontend: メールに記載されたURLにアクセスする
  Frontend->>+API: クエリパラメータに含まれたトークンをAPIに送信する
  API->>API: トークンを検証する
  alt トークンが有効である場合
    API->>+Frontend: メールアドレスを返す
  else トークンが無効である場合
    API->>+Frontend: エラーを返す
  end
  User->>+Frontend: ユーザー名とパスワードを入力する
  Frontend->>+API: 入力値を送信する
  API->>API: 入力値を検証する
  alt 有効である場合
    API->>API: ユーザー情報をDBに保存する
    API->>+Frontend: 登録を完了する
  else 無効である場合
    API->>+Frontend: エラーを返す
  end
```

1. ユーザーはフロントからメールアドレス入力してAPIに送信する。
2. APIからユーザーに登録用のURLが記載されたメールを送信する。
3. ユーザーがメールからユーザー登録用のフロントのURLにアクセスする。
4. ユーザーはフロントからユーザー登録用のURLにクエリパラメーターとして付与されたトークンをAPIに送信する。
5. APIでトークンを検証し、有効であればメールアドレスをフロントに返す。無効であればエラーを返す。
6. ユーザーはフロントでユーザー名とパスワードを入力してAPIに送信する。
7. APIはユーザー登録用のリクエストパラメータに含まれたトークンを再検証して有効であれば、ユーザー情報をDBに保存して登録を完了する。

#### POST `/user/send-sign-up-email`
ユーザー登録時のメールを送信する。

処理内容
- メールにはユーザー登録のURLを記載する。
- メールの送信時にuuidを生成してURLのクエリパラメーターにユーザー登録用のトークンとして付与する。uuidをキーにしてメールアドレスを有効期限30分でRedisに保存する。

#### POST `/user/verify-sign-up-token`
処理内容
- クライアントサイドでメールで送信したURLに遷移した際にトークンの検証を行う。有効なトークンであればクライアントサイドにメールアドレスを返す。


#### POST `/user/sign-up`
- ユーザー情報登録の際にAPIに再度トークンを送信する。APIではトークンを照合して有効なトークンであればユーザー登録を実行しDBにユーザー情報を保存する。
- 実行後トークンをRedisから削除する。


### Task