# WSLとDockerのinstall
[WSL(Ubuntu)にDocker環境を構築する](https://zenn.dev/thyt_lab/articles/fee07c278fcaa8)

# MySQL docker imageの取得

WSL上で実行

imageの取得
```
docker pull mysql:latest
```

imageの確認
```
docker images
```

# Dockerコンテナの起動
```
docker run --name mysql-container -e MYSQL_ROOT_PASSWORD=password -d mysql:latest
```

# Dockerへのアクセス
コンテナの状態確認
```
docker ps
```

コンテナへのアクセス
```
docker exec -it mysql-container mysql -u root -p
```

外部アクセスの設定、ポートマッピング
```
docker run --name mysql-container -e MYSQL_ROOT_PASSWORD=password -p 3306:3306 -d mysql:latest
```
