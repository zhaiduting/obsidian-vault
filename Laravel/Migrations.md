---
author:
  - ChatGPT
---

我把 `laravel make:migration` 的命名规则分成两套整理。两套的区别只有一点：**是否在迁移名称末尾保留 `_table`**。

先说明：下面总结的是 Laravel Rust 文档中描述的自动推断规则，不是说所有以这些单词开头的名称都能自动识别。无法匹配规则时，可以通过 `--create` 或 `--table` 指定目标表。

## 一、保留 `_table` 的命名格式

### 1. 创建表

格式：

```sh
laravel make:migration create_xxx_table
```

示例：

```sh
laravel make:migration create_users_table
laravel make:migration create_posts_table
laravel make:migration create_user_roles_table
```

生成 `schema().create()` 模板。

### 2. 添加字段

格式：

```sh
laravel make:migration add_xxx_to_yyy_table
```

示例：

```sh
laravel make:migration add_email_to_users_table
laravel make:migration add_slug_to_posts_table
laravel make:migration add_status_to_orders_table
```

生成 `schema().alter()` 模板。

### 3. 删除字段

格式：

```sh
laravel make:migration drop_xxx_from_yyy_table
```

示例：

```sh
laravel make:migration drop_avatar_from_users_table
laravel make:migration drop_description_from_posts_table
```

### 4. 修改字段

格式：

```sh
laravel make:migration change_xxx_in_yyy_table
```

示例：

```sh
laravel make:migration change_email_in_users_table
laravel make:migration change_price_in_products_table
```

### 5. 其他修改操作

也可以使用其他符合识别规则的操作名称：

```sh
laravel make:migration rename_name_to_title_on_posts_table # 改 _in_
laravel make:migration remove_status_from_orders_table
```

注意：这类更复杂的命名不能仅凭名称就保证生成正确的模板，建议检查生成的文件。

> [!TIP]
> 删除字段时，建议统一使用前缀 `drop_` 不要混用 `remove_`
> 使用介词 `_in_` 不使用 `_on_`

---

## 二、不保留 `_table` 的命名格式

只需去掉末尾的 `_table`。

| 操作     | 命名格式              | 示例                        |
| -------- | --------------------- | --------------------------- |
| 创建表   | `create_xxx`          | `create_users`              |
| 添加字段 | `add_xxx_to_yyy`      | `add_email_to_users`        |
| 删除字段 | `drop_xxx_from_yyy`   | `drop_avatar_from_users`    |
| 修改字段 | `change_xxx_in_yyy`   | `change_price_in_products`  |
| 移除字段 | `remove_xxx_from_yyy` | `remove_status_from_orders` |

对应命令：

```sh
laravel make:migration create_users
laravel make:migration add_email_to_users
laravel make:migration drop_avatar_from_users
laravel make:migration change_price_in_products
laravel make:migration remove_status_from_orders
```

---

## 三、命名中的关键词总结

| 关键词    | 含义       | 用途       |
| --------- | ---------- | ---------- |
| `create_` | 创建       | 创建新表   |
| `add_`    | 添加       | 添加字段   |
| `drop_`   | 删除       | 删除字段   |
| `remove_` | 移除       | 删除字段   |
| `change_` | 修改       | 修改字段   |
| `_to_`    | 添加到     | 标识目标表 |
| `_from_`  | 从……移除   | 标识目标表 |
| `_in_`    | 在……中修改 | 标识目标表 |

这里有一个容易忽略的细节：

- `create_` 用于推断创建表操作。
- `_to_`、`_from_`、`_in_` 用于推断修改表操作。
- 对于修改表的名称，框架会根据最后一个匹配的分隔关键词提取目标表名。

## 四、无法自动推断时怎么办？

如果使用自定义名称，例如：

```sh
laravel make:migration user_database
```

可以通过参数明确指定操作类型和表名：

创建表：

```sh
laravel make:migration user_database --create=users
```

修改表：

```sh
laravel make:migration user_database --table=users
```

## 五、我的建议

**(推荐) 不保留 `_table`**

我建议你的项目统一使用第二套：

```sh
laravel make:migration create_users
laravel make:migration add_email_to_users
laravel make:migration drop_avatar_from_users
laravel make:migration change_price_in_products
```

理由很简单：

1. `_table` 没有提供额外的操作信息。
2. 命名更简洁。
3. 创建和修改表的意图依然清晰。
4. 官方文档允许省略 `_table`。

**最后提醒：** `rename_xxx_to_yyy` 这类命名要格外小心，不能简单套用 `add_xxx_to_yyy` 的规则。自动推断目标表不代表框架一定能推断出你想执行的具体操作。
