## 公式ドキュメント
https://docs.nestjs.com

## プロジェクト作成
```
nest new nestjs-practice
```

サーバーを起動
```
npm run start

npm run start:dev　// ホットリロードが有効になる
```

## コントローラー作成
ShopControllerを作成
```
nest generate controller shop
```

```
# GET
curl localhost:3000/shop
curl localhost:3000/shop/1

# POST
curl -X POST -H "Content-Type: application/json" -d '{"id": 1, "name":"ラーメン屋"}' localhost:3000/shop
```

## プロバイダー
サービス作成
```
nest generate servise shop
```

## モジュール
コントローラーやサービスをmoduleにまとめる役割
```
nest generate module shop
```

## ミドルウェア
クライアントからのリクエストとコントローラーの間に処理を入れる役割



