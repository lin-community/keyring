# keyring

[English](README.md) | 简体中文

纯 Lin 实现的本地加密凭据保险库与统一 Keyring 抽象，基于 Argon2id（`lin-community/argon2`）、AES-256-GCM（`std.crypto`）、原子落盘（`grove.fs.WriteAtomic`）与内存密钥清零（`grove.crypto.ZeroizeBytes`）。

- **100% 纯 Lin**：零 `std.ffi`、零 `@Extern`、零 `@Link`、零 `unsafe`、零外部进程调用。
- **跨平台一致**：Linux、macOS 与 Windows 行为完全一致；纯 Sans-IO 编解码核与 `MemoryKeyring` 与文件系统 IO 解耦。
- **动态分发友好**：`KeyringBackend` 全部方法接收者均为 `self`，支持 `dyn KeyringBackend`。

## 近期变更（`0.1.3`）

- 将 AES-256-GCM 加解密迁移至 `std.crypto`，移除外部 `lin-community/crypto` 依赖并升级至 Lin `>=0.22.0`。
- 新增 SIMD UTF-8 校验、单缓冲 `SealInto` 与零分配复合条目解码。

## 安装

```toml
[dependencies]
"lin-community/keyring" = "0.1.3"
```

要求 Lin `>=0.22.0`。依赖：`lin-community/argon2 >=0.1.1`、`lin-community/grove >=0.7.0`（`features = ["crypto"]`）。

## 快速上手

```lin
import keyring

pub fun Demo(vaultPath: String) -> String ! keyring.KeyringError {
	let limits = keyring.KeyringLimits.Default()
	let vault = try keyring.EncryptedFileKeyring.Open(vaultPath, "your-master-password", limits)
	try vault.Set("openai", "prod", "sk-example-token")
	let secret = try vault.Get("openai", "prod")
	vault.Lock()
	.Ok(secret)
}
```

通过 `KeyringBackend` trait 使用 `MemoryKeyring`：

```lin
import keyring

pub fun DemoMemory() -> List[String] ! keyring.KeyringError {
	let mem = keyring.MemoryKeyring.New()
	let backend: dyn keyring.KeyringBackend = mem
	try backend.Set("github", "alice", "token-1")
	try backend.Set("github", "bob", "token-2")
	backend.ListAccounts("github")
}
```

## 公开 API 概览

- **错误类型**：`KeyringErrorKind`（`NotFound`、`InvalidInput`、`AuthFailed`、`Corrupted`、`Locked`、`LimitExceeded`、`Io`）、`KeyringError { kind, message }`。
- **预算与 KDF 参数**：
  - `KeyringLimits { maxEntries: I64 = 4096; maxSecretBytes: I64 = 65536; maxNameBytes: I64 = 256 }`
  - `VaultKdfParams { memoryKiB: U32 = 19456; iterations: U32 = 2; parallelism: U32 = 1 }`
- **统一接口**：`KeyringBackend`（`Get`、`Set`、`Delete`、`ListAccounts`，全部使用 `self` 接收者）。
- **内置实现**：
  - `MemoryKeyring.New()` / `MemoryKeyring.NewWithLimits(limits)`（堆箱状态 + 同级 `Channel[Bool](1)` 互斥锁）。
  - `EncryptedFileKeyring.Open(path, masterPassword, limits)` / `OpenWithParams(path, masterPassword, limits, kdfParams)` / `Lock(self)` / `IsLocked(self)`.
- **纯 Sans-IO 编解码辅助函数**：`EncodeVaultHeader`、`DeriveVaultKey`、`EncodeEntriesPayload`、`DecodeEntriesPayload`、`SealVaultEnvelope`、`MaxVaultFileBytes`。

## 二进制信封与安全模型

加密保险库采用带版本号的 `"LKRG"` v1 小端二进制格式：

| 偏移 | 长度 | 字段 |
| --- | --- | --- |
| `0` | `4` | 魔数 `"LKRG"` |
| `4` | `1` | 版本号（`1`） |
| `5` | `1` | KDF 标识（`1` = Argon2id） |
| `6` | `2` | 保留字节（`0x00, 0x00`） |
| `8` | `4` | Argon2id `memoryKiB`（`U32`） |
| `12` | `4` | Argon2id `iterations`（`U32`） |
| `16` | `4` | Argon2id `parallelism`（`U32`） |
| `20` | `4` | 盐长度（固定 `16`） |
| `24` | `16` | 随机盐 |
| `40` | `12` | 随机 AES-256-GCM nonce（每次写入轮换） |
| `52` | `4` | `ciphertextWithTag` 字节长度（`U32`） |
| `56` | `N` | AES-256-GCM `ciphertext \|\| tag(16)`（以 `[0..56]` 作为 AAD） |
| `56+N` | `32` | `SHA-256(bytes[0..56+N])` 信封完整性校验尾 |

关键安全保障：

- **损坏与密码错误严格区分**：头部、盐、nonce、长度字段、密文、认证标签或校验尾的任意篡改（以及截断或尾部附加字节）都会在执行 Argon2id 之前被 SHA-256 校验拦截并返回 `KeyringErrorKind.Corrupted`；完整性正常的信封在密码错误时于 AES-256-GCM 验签阶段返回 `KeyringErrorKind.AuthFailed`。
- **抗 DoS 预算校验**：在分配 Argon2id 内存前严格校验 `memoryKiB <= 262144`、`iterations <= 64`、`parallelism <= 16`、`saltLen == 16`；读取文件时按 `MaxVaultFileBytes(limits)` 做流式上限截断。
- **防凭据泄漏**：任何错误消息均不包含明文 secret 或主密码；`service` 与 `account` 拒绝空串、NUL 及 ASCII 控制字符（`0x00..0x1F`、`0x7F`）。
- **锁定时清零密钥**：`Lock()` 调用 `grove.crypto.ZeroizeBytes` 原地清零内存中的 32 字节派生密钥并清空缓存条目；此后所有读写操作均返回 `KeyringErrorKind.Locked`。
- **原子持久化**：每次 `Set` 与有效 `Delete` 均生成全新 12 字节随机 nonce，并经 `grove.fs.WriteAtomic` 成功落盘后才提交内存状态变更。

## 已知限制

- **本地加密库而非系统钥匙串绑定**：为保持 100% 纯 Lin 零 FFI，本包不调用 macOS Keychain、Windows Credential Manager 或 Linux Secret Service。
- **Linux `File.Sync()` 历史说明**：`grove.fs.WriteAtomic` 会在 `Close()` 与 `Rename()` 前显式调用 `Sync()`，在较早的 `Lin 0.20.2` Linux 运行时上 `File.Sync()` 仅调用 `fflush` 而非 `fsync`。
- **无密钥校验尾边界**：若攻击者篡改密文的同时重新计算了无密钥的尾部 SHA-256，AES-256-GCM 仍会拒绝解密，但此时返回 `AuthFailed` 而非 `Corrupted`。
- **尽力而为的内存清零**：`grove.crypto.ZeroizeBytes` 仅在用户态覆写派生密钥缓冲，无法阻止操作系统换出或托管堆中已存在的字符串副本。
- **安全审计声明**：本实现尚未经过独立第三方密码学安全审计。

## 历史性能基线

以下为 `0.1.3` `std.crypto`、SIMD UTF-8 与 `SealInto` 优化前在 **Lin 0.20.2**（`aarch64-macos`，`samples=5, warmup=50ms, time=200ms`）采集的历史基线：

```bash
lin bench . --samples 5 --time 200ms
```

| 基准用例 | Median | +/- | Mean | 吞吐 | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchMemoryKeyringGetSet` | `9.1 us` | `10.8%` | `9.6 us` | `-` | `222 B` | `10` |
| `BenchVaultSeal100Entries` | `5.3 ms` | `12.3%` | `5.6 ms` | `-` | `41.6 KB` | `188` |
| `BenchVaultOpen100Entries` | `8.1 ms` | `9.2%` | `8.3 ms` | `0.8 MB/s` | `189.8 KB` | `1030` |
| `BenchDeriveVaultKeyFast` | `2.1 ms` | `9.7%` | `2.2 ms` | `-` | `149.6 KB` | `502` |

## 开发与校验

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 200ms
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
