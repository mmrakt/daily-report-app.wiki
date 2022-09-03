参考記事。
https://qiita.com/ciffelia/items/dcce1f9e67bb25479b11

walログをリセットしたら治った。

```
docker compose run --user=DB_USER_NAME COMPOSE_SERVICE_NAME pg_resetwal /var/lib/postgresql/data
```
ユーザーはpostgresで

