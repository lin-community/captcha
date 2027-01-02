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

## 安装

```toml
[dependencies]
"lin-community/captcha" = "0.1.4"
```

要求 Lin `>=0.22.0`。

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

在 `Lin 0.22.0`（`aarch64-macos`，`lin bench --opt speed --time 100ms --samples 3 .`）上实测：

| 基准项 | `0.1.4` 中位数 | 内存 / 分配 |
| --- | ---: | ---: |
| `BenchGenerateTextCaptcha` | `1.3 ms` | `351.8 KB / 59 allocs` |
| `BenchVerifySliderToken` | `4.9 us` | `476 B / 11 allocs` |

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
