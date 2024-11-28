# 概要
このリポジトリのバックエンドAPIのコードを使って、フロントエンドのアウトプットをしていく準備方法を説明します。

## 準備方法

既存アプリからフロントエンドのディレクトリを削除します。

````
// 削除するディレクトリ
web-front
````


またdocker-compose.ymlファイルの3行目から16行目をコメントアウト


````

version: "3.9"
// コメントアウト開始
//services:
//  frontend:
//    container_name: nuxtjs_output_with_crud_frontend
//    build: ./web-front
//    tty: true
//    ports:
//      - 80:3000
//    volumes:
//      - ./web-front:/frontend
//      - /etc/localtime:/etc/localtime:ro # タイムゾーンを日本時刻に設定
//    environment:
//      TZ: Asia/Tokyo # タイムゾーンを日本時刻に設定
//    security_opt:
//      - seccomp:unconfined
//    command: sh -c 'npm install && npm run dev'
// コメントアウト終了
````


これで、docker-compose up -dでバックエンドとDBのコンテナだけが立ち上がるようになります。


APIのurlがhttp://localhost:8080 なので、そのurlを指定してフロントエンドを実装していってください。


## API仕様


|   | メソッド | URI | 権限 |
| ------------- | ------------- | ------------- | ------------- |
| Todo一覧取得  | GET  | /api/todo  | なし  |
| Todo詳細取得  | GET  | /api/todo/:id  | なし  |
| Todo新規登録  | POST  | /api/todo  | なし  |
| Todo更新  | PATCH  | /api/todo/:id  | なし  |
| Todo削除  | DELETE  | /api/todo/:id  | なし  |



