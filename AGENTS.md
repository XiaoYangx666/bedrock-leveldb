# Agent 入口（我们的 fork）

上游：`BE-Community-Dev/bedrock-leveldb`。本仓库：`XiaoYangx666/bedrock-leveldb`，本地 `/server/mcdev/bedrock-leveldb`。

- 只在本 fork 改，不向上游 push、开 PR、开 issue 或评论
- 被 `XiaoYangx666/bedrock-world` 的 fork 依赖

## 相对上游的改动

| 改动 | 说明 |
|---|---|
| `compact_range_with` | 压实可指定表块大小（`block_size`）与 zlib 级别（`0..=9`） |

默认值仍是 4 KB / level 1，普通读写行为不变。

## 压实 BDS 世界

BDS 写表用的块更大，跨记录冗余更多。用默认参数重写 BDS 世界会**变大**（实测 15 MB → 52 MB）；对 BDS 世界必须显式传 256 KB / 9：

```rust
db.compact_range_with(None, None, 256 * 1024, 9)?;
```

## 验证

```sh
cargo test --release
```
