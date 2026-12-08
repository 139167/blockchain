# blockchain · 一个能跑起来的迷你区块链

用 Rust 从零写的教学级区块链：PoW 挖矿、交易池、链式校验、libp2p 点对点广播、JSON 持久化，还有一个交互式 REPL。

不是玩具级"几个 struct 摆一起"——两个节点能真的在本地互相发现、同步区块。

---

## 模块

```
src/
├── main.rs        CLI 入口 + 交互模式（19 KB）
├── blockchain.rs  Transaction / Block / Blockchain：哈希、PoW、校验（6.7 KB）
├── p2p.rs         libp2p 网络层：floodsub 广播 + mdns 局域网发现（9.8 KB）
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

### 交互模式（推荐）

```bash
cargo build
cargo run -- --interactive
```

进去以后可以依次敲 `transaction`、`mine`、`balance`、`validate`、`save`、`load`、`help`、`exit`。**链在同一个进程里累积**，这才是一条能连起来用的链。

### 单条子命令

```bash
cargo run -- mine MinerAddress
cargo run -- transaction Alice Bob 50.0
cargo run -- balance Alice
cargo run -- save ~/blockchain.json
cargo run -- load ~/blockchain.json
```

> ⚠️ **这些子命令之间不共享状态。** 每次 `cargo run` 都是一个新进程，启动时 `Blockchain::new()` 会建一条空链，执行完那条命令就退出——所以 `balance Alice` 永远返回 0，`save` 存下来的是空链。
>
> 现在它们只适合用来验证"某条命令能不能跑通"，不能用来搭一条累积的链。想累积就用 `--interactive`。修法见文末「已知限制」第一条。

### 双节点 P2P

```bash
# 终端 1
cargo run -- --listen /ip4/0.0.0.0/tcp/8000

# 终端 2
cargo run -- --listen /ip4/0.0.0.0/tcp/8001 --peer /ip4/127.0.0.1/tcp/8000
```

两个进程通过 mdns 发现对方、通过 floodsub 广播新块。

---

## 已知限制

1. **子命令不持久化**：每个 `cargo run` 都从 `Blockchain::new()` 开始，链不跨进程保留。最小的修法是给顶层加一个 `--load <path>` 参数，启动时若给了路径就 `Blockchain::load_from_disk()`，或者在发现默认数据文件时自动加载。
2. **余额不落盘、不校验**：`balance` 从链上交易倒推，没有 UTXO/账户模型，也**不检查付款方余额是否足够**（可以凭空转账）。
3. **没有共识算法**：floodsub 是"收到就收"，最长链规则靠各节点自己判断，并发挖块会出现分叉。
4. **PoW 难度写死**，不随算力调整，也不做难度目标校验。
5. **`algo.rs` 未接入**，编译会有 `dead_code` 警告。

这些是刻意留白的——目的是把"区块链最少需要哪几块"讲清楚，不是造一条能用的链。

## 许可证

MIT
