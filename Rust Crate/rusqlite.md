修改 `Cargo.toml`

```toml
[dependencies]
# ....
rusqlite = { version = "...", optional = true } # <--- add rusqlite

[features]
# ....
server = ["dioxus/server", "dep:rusqlite"] # <---- add dep:rusqlite
```

其中 `optional = true` 的作用在于：默认情况下，编译结果不含 `rusqlite` 库代码；只有针对 `[features]` 下明确标注了 `"dep:rusqlite"` 的 server 端编译结果才会包含 `rusqlite`
