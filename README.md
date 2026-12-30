# captcha

English | [简体中文](README.zh-CN.md)

Pure-Lin captcha library built on [`lin-community/draw2d`](https://github.com/lin-community/draw2d), [`lin-community/image`](https://github.com/lin-community/image), and [`lin-community/bytes`](https://github.com/lin-community/bytes).

## Features

- **Three PNG Captcha Generators**:
  - `GenerateText` — distorted alphanumeric text captcha with interference lines, dots, jitter, and shear (excludes ambiguous characters `0`/`O`/`1`/`I`/`L`).
  - `GenerateMath` — arithmetic challenge (`+`, `-`, `*`) rendered to PNG.
  - `GenerateSlider` — procedural scenic background PNG, notched jigsaw puzzle piece PNG, and target vertical offset `targetY`.
- **Stateless Signed `ChallengeToken`**:
  - Format: `v1.<payload_b64url>.<hmac_sha256_b64url>`.
  - Text/math answers are stored only as HMAC-SHA256 digests (`ans:<nonce>:<answer>`); slider `targetX` is XOR-masked with an HMAC-derived pad.
  - Verified with `std.crypto.ConstantTimeEq` and strict TTL expiration.
  - Slider verification enforces the signed horizontal tolerance window (`|userX - targetX| <= tolerancePx`).
- **Bounded Anti-Replay `ReplayCache`**: single-use nonce tracking with expired-entry purging and FIFO capacity eviction.

## Usage

```lin
import bytes
import captcha

let secret = bytes.FromStringBytes("replace-with-32-byte-secret-key!")
var cache = captcha.ReplayCache.Default()
let challenge = captcha.GenerateText(secret.AsSlice(), nowSec, 300, 5, 160, 56)?
// Send challenge.imagePng and challenge.token to client, then verify:
captcha.VerifyText(secret.AsSlice(), challenge.token, userInput, verifySec, var cache)?
```

## Benchmarks

Verified on `Lin 0.22.0-rc.1` (`aarch64-macos`, `--opt speed --samples 5 --time 200ms`):

| Benchmark | `0.1.1` Baseline | `0.1.2` Optimized | Speedup |
| --- | --- | --- | --- |
| `BenchGenerateTextCaptcha` | `2.1 ms` (`823.2 KB / 72 allocs`) | **`1.1 ms`** (`351.9 KB / 65 allocs`) | **1.91x** |
| `BenchVerifySliderToken` | `6.1 us` (`1.6 KB / 28 allocs`) | **`4.3 us`** (`470 B / 11 allocs`) | **1.42x** |

## License

Apache-2.0 — see [LICENSE](LICENSE).
