# keyring

English | [简体中文](README.zh-CN.md)

Pure-Lin encrypted local secret vault and uniform keyring abstraction powered by Argon2id (`lin-community/argon2`), AES-256-GCM (`std.crypto`), atomic persistence (`grove.fs.WriteAtomic`), and in-memory key zeroization (`grove.crypto.ZeroizeBytes`).

- **100% pure Lin** — zero `std.ffi`, zero `@Extern`, zero `@Link`, zero `unsafe`, zero external processes.
- **Cross-platform consistent** — works identically on Linux, macOS, and Windows (pure Sans-IO codec and `MemoryKeyring` stay decoupled from filesystem I/O).
- **Dyn-safe trait** — all `KeyringBackend` methods take `self`, allowing `dyn KeyringBackend` dispatch.

## Recent Changes (`0.1.5`)

- Removed all 6 remaining `unsafe` blocks (`6 -> 0 unsafe`), replacing SIMD/unaligned-pointer helpers with 100% safe pure-Lin UTF-8 validation, endian codecs, and stack-buffered key composition.
- Upgraded `lin-community/grove` to `>=0.8.3` (`features = ["crypto"]`) and refreshed `lin.lock` (`argon2`, `bytes`).
- Added Windows `core.autocrlf false` CI guard and single-pass `IsValidUtf8NoControl` validation.

## Installation

```toml
[dependencies]
"lin-community/keyring" = "^0.1.5"
```

Requires Lin `>=0.22.0-rc.1`. Dependencies: `lin-community/argon2 >=0.1.1`, `lin-community/grove >=0.8.3` (`features = ["crypto"]`).

## Quick Start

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

Using `MemoryKeyring` via the `KeyringBackend` trait:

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

## Public API

- **Errors**: `KeyringErrorKind` (`NotFound`, `InvalidInput`, `AuthFailed`, `Corrupted`, `Locked`, `LimitExceeded`, `Io`), `KeyringError { kind, message }`.
- **Budgets & KDF**:
  - `KeyringLimits { maxEntries: I64 = 4096; maxSecretBytes: I64 = 65536; maxNameBytes: I64 = 256 }`
  - `VaultKdfParams { memoryKiB: U32 = 19456; iterations: U32 = 2; parallelism: U32 = 1 }`
- **Trait**: `KeyringBackend` (`Get`, `Set`, `Delete`, `ListAccounts`, all `self` receivers).
- **Backends**:
  - `MemoryKeyring.New()` / `MemoryKeyring.NewWithLimits(limits)` (heap-boxed state + sibling `Channel[Bool](1)` lock).
  - `EncryptedFileKeyring.Open(path, masterPassword, limits)` / `OpenWithParams(path, masterPassword, limits, kdfParams)` / `Lock(self)` / `IsLocked(self)`.
- **Pure Sans-IO Vault Helpers**: `EncodeVaultHeader`, `DeriveVaultKey`, `EncodeEntriesPayload`, `DecodeEntriesPayload`, `SealVaultEnvelope`, `MaxVaultFileBytes`.

## Binary Format & Security Model

Encrypted vaults use the versioned `"LKRG"` v1 little-endian envelope:

| Offset | Size | Field |
| --- | --- | --- |
| `0` | `4` | Magic `"LKRG"` |
| `4` | `1` | Format version (`1`) |
| `5` | `1` | KDF ID (`1` = Argon2id) |
| `6` | `2` | Reserved (`0x00, 0x00`) |
| `8` | `4` | Argon2id `memoryKiB` (`U32`) |
| `12` | `4` | Argon2id `iterations` (`U32`) |
| `16` | `4` | Argon2id `parallelism` (`U32`) |
| `20` | `4` | Salt length (`16`) |
| `24` | `16` | Random salt |
| `40` | `12` | Random AES-256-GCM nonce (rotated on every write) |
| `52` | `4` | `ciphertextWithTag` byte length (`U32`) |
| `56` | `N` | AES-256-GCM `ciphertext \|\| tag(16)` with bytes `[0..56]` as AAD |
| `56+N` | `32` | `SHA-256(bytes[0..56+N])` envelope integrity trailer |

Key protections:

- **Tamper vs. wrong password separation**: Any modification to the header, salt, nonce, length, ciphertext, tag, or trailer (or truncation / trailing bytes) fails the SHA-256 integrity check *before* running Argon2id and returns `KeyringErrorKind.Corrupted`. A valid envelope opened with the wrong password fails AES-256-GCM authentication and returns `KeyringErrorKind.AuthFailed`.
- **Anti-DoS bounds**: Header KDF parameters are validated against `memoryKiB <= 262144`, `iterations <= 64`, `parallelism <= 16`, and `saltLen == 16` before allocating Argon2id memory. Vault file reads are capped by `MaxVaultFileBytes(limits)`.
- **Secret hygiene**: Error messages never include plaintext secrets or master passwords. `service` and `account` reject empty strings, NUL, and ASCII control bytes (`0x00..0x1F`, `0x7F`).
- **Key zeroization**: Calling `Lock()` wipes all 32 bytes of the derived key in memory with `grove.crypto.ZeroizeBytes`, clears cached entries, and causes all subsequent backend calls to return `KeyringErrorKind.Locked`.
- **Atomic writes**: Every `Set` and effective `Delete` rotates the 12-byte nonce and persists via `grove.fs.WriteAtomic` before committing in-memory updates.

## Known Limitations

- **File-backed vault vs. OS native keychains**: This package is a pure-Lin encrypted local vault and does not bind to macOS Keychain, Windows Credential Manager, or Linux Secret Service (no FFI).
- **Linux `File.Sync()` historical note**: `grove.fs.WriteAtomic` calls `Sync()` before `Close()` and `Rename()`, though on Linux under older Lin `0.20.2` runtimes `File.Sync()` invoked `fflush` rather than `fsync`.
- **Unkeyed trailer limitation**: If an attacker modifies ciphertext bytes *and* also recomputes the unkeyed trailing SHA-256 digest, AES-256-GCM still rejects the vault, returning `AuthFailed` rather than `Corrupted`.
- **Best-effort zeroization**: Memory wiping relies on `grove.crypto.ZeroizeBytes` in user space and cannot prevent OS swap or GC-copied string remnants in managed heaps.
- **Security audit disclaimer**: This implementation has not undergone an independent third-party cryptographic audit.

## Performance Baselines

Measured on **Lin 0.22.0-rc.1** (`aarch64-macos`, `lin bench --opt speed --samples 5 --time 200ms .`):

| Benchmark | Before (`0.1.4`) | After (`0.1.5`, `0 unsafe`) | Speedup | Throughput | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchMemoryKeyringGetSet` | `1.1 us (11a)` | `1.2 us (9a)` | `-2 allocs` | `-` | `178 B` | `9` |
| `BenchVaultSeal100Entries` | `85.6 us (11a)` | `74.2 us (11a)` | `1.15x` | `-` | `16.8 KB` | `11` |
| `BenchVaultOpen100Entries` | `774.3 us (721a)` | `122.3 us (227a)` | `6.33x` | `51.4 MB/s` | `84.9 KB` | `227` |
| `BenchDeriveVaultKeyFast` | `635.2 us (502a)` | `47.9 us (8a)` | `13.26x` | `-` | `64.2 KB` | `8` |

## Development

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 200ms
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
