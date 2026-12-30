# captcha

[English](README.md) | 简体中文

基于 [`lin-community/draw2d`](https://github.com/lin-community/draw2d)、[`lin-community/image`](https://github.com/lin-community/image) 与 [`lin-community/bytes`](https://github.com/lin-community/bytes) 构建的纯 Lin 验证码库。

## 功能特性

- **三种 PNG 验证码生成器**：
  - `GenerateText` — 扭曲字母数字验证码（含干扰线、噪点、字符抖动与斜切，排除易混淆字符 `0`/`O`/`1`/`I`/`L`）。
  - `GenerateMath` — 算术数学题验证码（`+`、`-`、`*`）。
  - `GenerateSlider` — 程序化风景背景 PNG、带凹凸缺口的拼图滑块 PNG 与垂直目标坐标 `targetY`。
- **无状态签名 `ChallengeToken`**：
  - 格式：`v1.<payload_b64url>.<hmac_sha256_b64url>`。
  - 文本与算术答案仅保存 HMAC-SHA256 摘要（`ans:<nonce>:<answer>`）；滑块 `targetX` 使用 HMAC 派生掩码异或隐藏。
  - 使用 `std.crypto.ConstantTimeEq` 常量时间校验签名与摘要，并严格校验 TTL 过期。
  - 滑块验证支持签名容差窗口（`|userX - targetX| <= tolerancePx`）。
- **有界防重放 `ReplayCache`**：单次 nonce 记录，自动清理过期条目并在满容量时按 FIFO 淘汰最旧记录。

## 使用示例

```lin
import bytes
import captcha

let secret = bytes.FromStringBytes("replace-with-32-byte-secret-key!")
var cache = captcha.ReplayCache.Default()
let challenge = captcha.GenerateText(secret.AsSlice(), nowSec, 300, 5, 160, 56)?
// 将 challenge.imagePng 与 challenge.token 返回客户端后校验：
captcha.VerifyText(secret.AsSlice(), challenge.token, userInput, verifySec, var cache)?
```

## 基准测试

在 `Lin 0.22.0-rc.1`（`aarch64-macos`，`--opt speed --samples 5 --time 200ms`）上实测：

| 基准项 | `0.1.1` 基线 | `0.1.2` 优化后 | 加速比 |
| --- | --- | --- | --- |
| `BenchGenerateTextCaptcha` | `2.1 ms`（`823.2 KB / 72 allocs`） | **`1.1 ms`**（`351.9 KB / 65 allocs`） | **1.91x** |
| `BenchVerifySliderToken` | `6.1 us`（`1.6 KB / 28 allocs`） | **`4.3 us`**（`470 B / 11 allocs`） | **1.42x** |

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
