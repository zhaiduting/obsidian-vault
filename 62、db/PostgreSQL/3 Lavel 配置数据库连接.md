通过 `.env` 文件配置数据库的连接，类似如下

```sh
DB_CONNECTION=postgres
DATABASE_URL=postgres://postgres@127.0.0.1/laravel
```

### 1. 拆解 DATABASE_URL

它采用 PostgreSQL 标准连接 URI 格式：

```
postgres://用户名:密码@主机地址:端口/数据库名称
```

各部分含义：

| 部分     | 示例          | 含义                 |
| -------- | ------------- | -------------------- |
| Scheme   | `postgres://` | 使用 PostgreSQL 驱动 |
| Username | `postgres`    | PostgreSQL 用户名    |
| Password | 未填写        | 没有提供密码         |
| Host     | `127.0.0.1`   | 本机服务器           |
| Port     | 未填写        | 使用默认端口 5432    |
| Database | `laravel`     | 连接 laravel 数据库  |

所以：

```
postgres://postgres@127.0.0.1/laravel
```

实际上等价于：

```
postgres://postgres:@127.0.0.1:5432/laravel
```

这里没有提供密码。

### 2. 为什么没有密码仍然可以连接？

[前文已述](2%20配置%20pg_hba.conf.md)，目前 `pg_hba.conf` 的配置：

```
host    all    all    127.0.0.1/32    trust
```

这意味着：

1. Laravel Rust 通过 TCP/IP 连接 PostgreSQL。
2. 目标地址是 `127.0.0.1`。
3. 访问数据库 `laravel`。
4. 使用 PostgreSQL 用户 `postgres`。
5. 匹配 `trust` 身份验证规则。
6. PostgreSQL 不要求提供密码。

因此，Laravel Rust 不需要在 `.env` 中配置数据库密码。

但要注意：`trust` 只是跳过密码验证，**并不意味着可以使用不存在的用户名或不存在的数据库**。

### 3. Laravel Rust 其实支持配置密码

官方文档明确支持在 `DATABASE_URL` 中填写用户名和密码。

例如：

```
DB_CONNECTION=postgres
DATABASE_URL=postgres://postgres:123456@127.0.0.1:5432/laravel
```

这里：

- 用户名：`postgres`
- 密码：`123456`
- 主机：`127.0.0.1`
- 端口：`5432`
- 数据库：`laravel`

如果使用 `scram-sha-256` 身份验证，就需要提供正确的密码。
