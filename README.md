# blockchain · 一个能跑起来的迷你区块链

用 Rust 从零写的教学级区块链：PoW 挖矿、交易池、链式校验、libp2p 点对点广播、JSON 持久化，还有一个交互式 REPL。

不是玩具级"几个 struct 摆一起"——两个节点能真的在本地互相发现、同步区块。

---

## 模块

```
src/
├── main.rs        CLI 入口 + 交互模式（19 KB）
├── blockchain.rs  Transaction / Block / Blockchain：哈希、PoW、校验（6.8 KB）
├── p2p.rs         libp2p 网络层：floodsub 广播 + mdns 局域网发现（10 KB）
└── algo.rs        大整数实验（见下）
```

### 区块链核心

- **Transaction**：`from` / `to` / `amount`，`serde` 序列化
- **Block**：`index` / `timestamp` / `transactions` / `prev_hash` / `nonce` / `hash`，SHA-256
- **PoW**：不断累加 `nonce` 直到哈希满足难度前缀
- **校验**：重算每条哈希，检查 `prev_hash` 链式衔接

### P2P

用 `libp2p 0.40` 的 `tcp-tokio` + `noise`（加密传输）+ `mplex`（多路复用）+ `floodsub`（消息广播）+ `mdns`（局域网自动发现）。新挖出的块通过 floodsub 推给所有 peer。

### algo.rs（实验）

`main.rs` 里 `mod algo;` 但没有任何地方调用它——这是一次**手写大整数**的尝试：用 `Vec<u8>` 逐位存十进制，自己实现比较、解析和校验，绕开 `num-bigint` 依赖。当时的想法是挖矿难度要用超大数，但最后的 PoW 实现还是用了简单的字符串前缀匹配，这个模块就没接上。

留着而不是删掉，是因为它是"不引入依赖自己造轮子"的一次完整记录。**它会触发一个 dead_code 警告**，属于预期。

---

## 使用

### 新手

```bash
cargo build
cargo run -- --interactive
```

进入 REPL，可以依次敲 `transaction`、`mine`、`balance`、`save` 等命令。

### 手动

```bash
# 启动节点
cargo run -- --listen /ip4/0.0.0.0/tcp/8000

# 另一个节点连上来
cargo run -- --listen /ip4/0.0.0.0/tcp/8001 --peer /ip4/127.0.0.1/tcp/8000

# 发起交易
cargo run -- transaction Alice Bob 50.0

# 挖块
cargo run -- mine MinerAddress

# 查余额
cargo run -- balance Alice

# 存 / 读
cargo run -- save ~/blockchain.json
cargo run -- load ~/blockchain.json
```

> 注意 `save` / `load` 是**进程内**操作：链只活在当前进程的内存里，退出就没了（除非先 save）。这是教学实现的简化。

---

## 已知限制

- 余额不落盘、不校验：`balance` 是从链上交易倒推的，没有 UTXO/账户模型，也**不检查付款方余额是否足够**
- 没有共识算法：floodsub 是"收到就收"，最长链规则靠各节点自己判断，会出现分叉
- PoW 难度写死，不随算力调整
- `algo.rs` 未接入，编译有 dead_code 警告

这些是刻意留白的——目的是把"区块链最少需要哪几块"讲清楚，不是造一条能用的链。

## 许可证

MIT
