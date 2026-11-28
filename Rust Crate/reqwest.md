目标：给 `https://dog.ceo/api/breeds/image/random` 发送 get 请求，提取其中的图片网址。

直接用浏览器访问网址，发现返回的数据格式类似如下

```json
{
  "message": "https://images.dog.ceo/breeds/groenendael/n02105056_6998.jpg",
  "status": "success"
}
```

首先给项目装上依赖库，终端敲入以下命令

```sh
cargo add reqwest
cargo add serde
cargo add serde_json
```

由于只需要处理图片信息，因此结构体如下

```rust
#[derive(Deserialize)]
struct DogApi {
    message: String,
}
```

提取图片 url 的逻辑如下

```rust
let text = reqwest::get("https://dog.ceo/api/breeds/image/random")
    .await
    .unwrap()
    .text()
    .await
    .unwrap();
let dog: DogApi = serde_json::from_str(&text).unwrap();
dog.message // 闭包返回图片 url
```

使用 `use_resource` 包裹以上代码

```rust
let mut img_src = use_resource(|| async move {
    // 提取 dog.message
});
rsx! {
    img { src: img_src }  // 有效！
}
```
