PostgreSQL 默认情况下使用 trust 认证，意思是：允许客户端无条件登录，不需要密码或其他身份验证。

# 启用密码

为使密码生效，可按照下面步骤操作：

## 一、停止 PostgreSQL

打开 Postgres.app，点击 `Stop`。

## 二、修改身份验证配置

1. 点击 `Server Settings...`。
2. 找到 HBA 文件（`pg_hba.conf`）。
3. 点击 `Show` 打开文件。
4. 找到其中的 `trust` 配置。
5. 将需要密码验证的规则中的 `trust` 改成 `scram-sha-256`。

原来：

```
local   all   all                   trust
host    all   all   127.0.0.1/32    trust
host    all   all   ::1/128         trust
```

修改为：

```
local   all   all                   scram-sha-256
host    all   all   127.0.0.1/32    scram-sha-256
host    all   all   ::1/128         scram-sha-256
```

注意：如果文件中还有其他 `trust` 规则，也要检查它们的适用范围。PostgreSQL 按照 `pg_hba.conf` 中规则的顺序进行匹配，不能只看某一行。

## 三、确认用户密码

在 Postgres.app 中：

1. 点击 `Server Settings...`。
2. 找到 `Change Password...`。
3. 分别为需要登录的 PostgreSQL 用户设置密码。

注意：密码是设置给 PostgreSQL 用户（Role）的，而不是给数据库设置的。

## 四、重启 PostgreSQL

点击 `Start`。

以上步骤也是 Postgres.app 官方推荐的密码保护方式。

# 解读 `pg_hba.conf`

**pg_hba.conf 不只是配置密码，它实际上是 PostgreSQL 的客户端访问控制规则（Client Authentication）。**

每条规则决定五件事：

1. 客户端通过什么方式连接？
2. 客户端要访问哪个数据库？
3. 客户端使用哪个 PostgreSQL 用户？
4. 客户端从哪个 IP 地址连接？
5. 服务器采用什么方式验证身份？

基本格式：

```
TYPE  DATABASE  USER  ADDRESS  METHOD  [OPTIONS]
```

## 一、TYPE：为什么有 local 和 host 的区别？

它们代表两种完全不同的网络连接方式。

### 1. local：Unix Domain Socket

```
local   all   all   trust
```

`local` 并不是指 localhost，也不是指 127.0.0.1。

它表示通过 **Unix Domain Socket（Unix 域套接字）** 连接 PostgreSQL。

这是 macOS、Linux 等 Unix 系统提供的一种本机进程间通信机制。

特点：

- 只能在数据库服务器所在的本机使用。
- 不经过 TCP/IP 网络协议。
- 不需要指定 IP 地址和端口。
- 通常通过本地 Socket 文件进行通信。

例如：

```
psql -U zdt
```

在没有指定 `-h` 的情况下，psql 通常优先使用 Unix Domain Socket。

### 2. host：TCP/IP Socket

```
host    all   all   127.0.0.1/32   trust
```

`host` 表示通过 TCP/IP 协议连接 PostgreSQL。

例如：

```
psql -h localhost -U zdt
```

特点：

- 使用 TCP/IP 协议。
- 需要指定服务器地址和端口。
- 可以连接本机，也可以连接远程服务器。
- 可以根据 IP 地址限制访问范围。

你这里的：

```
127.0.0.1/32
```

表示只允许来自 IPv4 本机回环地址的连接。

而：

```
::1/128
```

表示只允许来自 IPv6 本机回环地址的连接。

### 3. local 和 host 的区别总结

| 对比项目         | local              | host          |
| ---------------- | ------------------ | ------------- |
| 通信方式         | Unix Domain Socket | TCP/IP Socket |
| 是否使用 IP      | 否                 | 是            |
| 是否需要端口     | 否                 | 是            |
| 是否支持远程连接 | 否                 | 是            |
| 是否支持 SSL     | 不适用             | 可以          |
| 是否支持密码验证 | 可以               | 可以          |

这里还有三个容易混淆的类型：

| TYPE        | 含义                          |
| ----------- | ----------------------------- |
| `host`      | TCP/IP，允许加密或不加密      |
| `hostssl`   | 只允许 SSL 加密的 TCP/IP 连接 |
| `hostnossl` | 只允许非 SSL 的 TCP/IP 连接   |

另外还有 `hostgssenc` 和 `hostnogssenc`，分别用于要求或排除 GSSAPI 加密的 TCP/IP 连接。

**结合你的 Postgres.app：** 你使用 pgAdmin 连接 `localhost:5432`，通常走的是 `host` 规则，而不是 `local` 规则。具体取决于客户端实际采用的连接方式。

## 二、DATABASE：为什么有 all 和 replication 的区别？

这一列决定的是：**客户端要连接什么类型的数据库资源。**

它并不负责判断用户是否有权限访问数据库，而是决定当前规则适用于哪些连接请求。

### 1. all：匹配所有普通数据库

例如：

```
local   all   all   trust
```

这里第一个 `all` 表示所有普通数据库。

假设你的 PostgreSQL 实例有：

- `postgres`
- `template1`
- `zdt`
- `dev`

那么这些数据库都能匹配这条规则。

不过，有一个特别重要的例外：

**`all` 不匹配 `replication`。**

这是 PostgreSQL 专门设计的行为。

### 2. replication：匹配物理复制连接

```
local   replication   all   trust
```

`replication` 不是一个真正的数据库名称，而是 PostgreSQL 预留的特殊关键字。

它用于匹配物理流复制（Physical Replication）连接。

例如，假设你有两台 PostgreSQL 服务器：

**主服务器（Primary）**

负责处理写入和数据变更

Streaming Replication

**备用服务器（Standby）**

接收并重放主服务器的 WAL 日志

备用服务器需要向主服务器建立复制连接。

这种连接不是普通的数据库连接，不会像 pgAdmin 那样指定 `postgres` 或 `zdt` 作为目标数据库，而是使用特殊的复制协议。

因此，PostgreSQL 使用 `replication` 这个特殊标识来区分复制连接。

### 3. 为什么复制连接需要单独配置？

因为数据库访问和数据复制是两种不同的操作。

| 对比项目           | 普通数据库连接     | 物理复制连接  |
| ------------------ | ------------------ | ------------- |
| 目的               | 查询、修改数据     | 同步 WAL 日志 |
| 是否指定普通数据库 | 是                 | 否            |
| DATABASE 匹配项    | `all` 或数据库名称 | `replication` |
| 主要用途           | 应用程序、pgAdmin  | 主从复制      |

另外，`replication` 还涉及 PostgreSQL 用户的复制权限。

例如：

```
CREATE ROLE replicator WITH LOGIN REPLICATION PASSWORD '密码';
```

这里的 `REPLICATION` 是用户权限属性，而 `replication` 是 `pg_hba.conf` 中的特殊匹配关键字。两者有关联，但不是同一个概念。

### 4. DATABASE 还有哪些特殊值？

你提供的注释中实际上还提到了两个：

| 值            | 含义                           |
| ------------- | ------------------------------ |
| `all`         | 所有普通数据库                 |
| `sameuser`    | 数据库名称必须与登录用户名相同 |
| `samerole`    | 用户必须属于与数据库同名的角色 |
| `replication` | 物理复制连接                   |

例如：

```
local   sameuser   all   scram-sha-256
```

假设用户 `zdt`：

- 连接数据库 `zdt`：匹配。
- 连接数据库 `postgres`：不匹配。

这里的 `sameuser` 是 PostgreSQL 的特殊关键字，不是用户名。

注意：`samerole` 判断的是角色成员关系，并不是简单地判断用户名与数据库名是否相同。

### 5. DATABASE 能否设置成某个数据库的名称？

当然可以，而且这是 pg_hba.conf 中非常重要的一项功能。假设你的 PostgreSQL 实例有以下数据库：

- `postgres`
- `template1`
- `zdt`
- `laravel`

那么可以这样配置：

```
# 只允许连接 laravel 数据库
local   laravel   all                         scram-sha-256

# 只允许通过 IPv4 连接 laravel 数据库
host    laravel   all   127.0.0.1/32          scram-sha-256

# 只允许通过 IPv6 连接 laravel 数据库
host    laravel   all   ::1/128               scram-sha-256
```

这意味着：

| 数据库      | 是否匹配 |
| ----------- | -------- |
| `laravel`   | (匹配)   |
| `postgres`  | (不匹配) |
| `template1` | (不匹配) |
| `zdt`       | (不匹配) |

注意，这里的 `all` 是 USER 字段，表示所有 PostgreSQL 用户都可以匹配这条规则，但是否最终有权访问数据库，还要看 PostgreSQL 自身的权限设置。

也就是说：

**pg_hba.conf 可以同时限制数据库名称和用户名称。**

例如：

```
host    laravel   dev   127.0.0.1/32   scram-sha-256
```

只有访问 `laravel` 数据库、使用 `dev` 用户、从指定 IPv4 地址连接的请求才会匹配这条规则。

---

## 三、METHOD：密码验证方式不只有 scram-sha-256

没错！PostgreSQL 支持多种身份验证方式。

你贴出的注释已经列出了全部主要方法。

可以分为三大类：

### 1. 无密码验证

| 方法     | 作用                       |
| -------- | -------------------------- |
| `trust`  | 无条件允许连接，不验证密码 |
| `reject` | 无条件拒绝连接             |

`trust` 不代表密码正确，而是根本不检查密码。

`reject` 则可以用来禁止特定用户、数据库或 IP 地址连接。

### 2. 密码验证

| 方法            | 作用                   | 建议   |
| --------------- | ---------------------- | ------ |
| `password`      | 明文发送密码           | 不推荐 |
| `md5`           | MD5 密码验证           | 旧方式 |
| `scram-sha-256` | SCRAM-SHA-256 密码验证 | (推荐) |

这三种需要重点区分。

**password**

```
host all all 127.0.0.1/32 password
```

客户端直接发送密码，传输过程中没有密码保护。

如果没有 TLS 加密，存在密码被截获的风险。

**md5**

```
host all all 127.0.0.1/32 md5
```

采用旧式 MD5 挑战响应认证。

它比直接发送明文密码好，但安全性和抗攻击能力不如 SCRAM。

另外，PostgreSQL 还有一个兼容性机制：如果规则写的是 `md5`，而用户的密码实际存储为 SCRAM 格式，服务器会自动采用 SCRAM 认证。

**scram-sha-256**

```
host all all 127.0.0.1/32 scram-sha-256
```

使用 SCRAM-SHA-256 进行密码认证。

这是目前 PostgreSQL 推荐的密码验证方式。

它不直接传输用户的原始密码，并且能够抵御多种针对旧式密码认证的攻击。

### 3. 其他身份验证方式

除了密码认证，还有以下方法：

| 方法    | 作用                                                        |
| ------- | ----------------------------------------------------------- |
| `peer`  | 通过操作系统用户名进行身份验证，仅适用于 Unix Domain Socket |
| `ident` | 通过 Ident 服务查询客户端操作系统用户名                     |
| `cert`  | 使用客户端 SSL 证书验证身份                                 |
| `gss`   | 使用 GSSAPI 进行身份验证                                    |
| `sspi`  | 使用 Windows SSPI 身份验证                                  |
| `pam`   | 通过 PAM 系统进行身份验证                                   |
| `ldap`  | 通过 LDAP 服务器验证身份                                    |
| `oauth` | 使用 OAuth 2.0 进行身份验证                                 |

这些方式主要用于不同的操作系统环境、企业身份管理和安全架构。

对于你目前的 macOS 本地开发环境，暂时不需要考虑它们。
