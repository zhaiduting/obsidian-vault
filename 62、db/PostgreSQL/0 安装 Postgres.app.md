命令如下

```sh
brew install --cask postgres-app
```

### 配置 PATH

Postgres.app 自带 `psql`，但默认不会自动配置命令行环境。执行下面的命令，将其加入 zsh 环境变量：

```sh
echo 'export PATH="/Applications/Postgres.app/Contents/Versions/latest/bin:$PATH"' >> ~/.zshrc
```

重开终端后敲入以下命令验证

```sh
~ > which psql
/Applications/Postgres.app/Contents/Versions/latest/bin/psql
~ > psql --version
psql (PostgreSQL) 19.0 (Postgres.app)
```

### 额外说明

Postgres.app 自带的命令行工具包括：

| 命令         | 用途                    |
| ------------ | ----------------------- |
| `psql`       | PostgreSQL 命令行客户端 |
| `createdb`   | 创建数据库              |
| `dropdb`     | 删除数据库              |
| `pg_dump`    | 导出数据库              |
| `pg_restore` | 恢复数据库              |
| `pg_ctl`     | 管理 PostgreSQL 服务    |

### 建议

既然选择了 Postgres.app，就没必要再单独安装 `postgresql` 或 `libpq` 了。直接使用 Postgres.app 自带的工具即可。
