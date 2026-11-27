---
source: /c/6b081d8a-3be8-83e9-87fe-10830969859d
---
两种 Server Function 都可以通过 Rust 函数调用，也都可以通过 HTTP URL 调用。区别在于 URL 是否固定，以及是否需要自己处理 HTTP 请求。

## 1. 使用 `#[post("/api/do_thing")]`

```rust
#[post("/api/do_thing")]
async fn do_thing() -> Result<String> {
    Ok("Hello".to_string())
}
```

有两种调用方式：

**方式 A：直接通过函数名称调用**

```rust
let result = do_thing().await?;
```

Dioxus 自动生成客户端 HTTP 请求代码。

**方式 B：直接通过 URL 调用**

```sh
curl -X POST http://localhost:8080/api/do_thing
```

也可以使用 `reqwest` 自己发送请求。

URL 固定为 `/api/do_thing`。

## 2. 使用 `#[server]`

```rust
#[server]
async fn do_thing() -> Result<String> {
    Ok("Hello".to_string())
}
```

同样有两种调用方式：

**方式 A：直接通过函数名称调用**

```rust
let result = do_thing().await?;
```

这是最方便的方式，Dioxus 自动处理 URL、参数序列化和 HTTP 请求。

**方式 B：直接通过 URL 调用**

假设生成的 URL 是：

```
http://localhost:8080/api/do_thing12nldkj2378jnakls
```

那么也可以通过 `curl` 或 `reqwest` 调用它。

只不过这个 URL 不保证长期稳定，函数签名或函数体发生变化后，生成的路径可能改变。

## 3. 最终对比

|对比项目|`#[post]`|`#[server]`|
|---|---|---|
|Rust 函数调用|(支持)|(支持)|
|HTTP URL 调用|(支持)|(支持)|
|URL 固定|是|否|
|客户端自动生成请求代码|是|是|
|适合第三方 HTTP 客户端|是|可以，但不推荐依赖动态路径|

**还有一个值得注意的地方：**

`#[server]` 并不是不能指定固定路径。Dioxus 0.7 还支持通过 `endpoint` 参数指定 API 前缀，但如果你的目的就是明确指定 HTTP 路由，直接使用 `#[post]`、`#[get]` 会更加直观。

参考：[Dioxus 0.7 Server Functions](https://dioxuslabs.com/learn/0.7/essentials/fullstack/server_functions/)

一句话总结：**两者都是 HTTP API，只是 `#[post]` 把 URL 明确交给你管理，而 `#[server]` 把 URL 交给 Dioxus 自动管理。**
