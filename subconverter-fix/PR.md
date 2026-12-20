# PR 正文

标题：

    fix(VLESS): 转换时保留 fp 与 reality-opts.support-x25519mlkem768

分支：`fix/vless-utls-fingerprint-and-mlkem768` → `master`

---

关联 issue：#<待创建>（VLESS REALITY 转换丢失 support-x25519mlkem768，且 fp=chrome 丢失）

## 问题

VLESS REALITY 分享链接转 clash 时：

1. **`fp` 丢失**：`explodeStdVLESS()` 只读取 `hpkp`，不读取 `fp` / `client-fingerprint`，且调用 `vlessConstruct()` 时 `client_fingerprint` 硬编码为 `""`。于是 `fp=chrome` 被丢弃，导出时 REALITY 分支走 `random` 回退。
2. **`support-x25519mlkem768` 丢失**：mihomo 的 `reality-opts.support-x25519mlkem768`（`RealityOptions.SupportX25519MLKEM768`，`omitempty`）在 `Proxy` 结构里没有对应字段——分享链接 query 参数、Clash YAML 输入、Clash 导出三处都没有它。
3. **`client-fingerprint` 只在 REALITY 分支输出**：`6b8a3ce`（fix REALITY client-fingerprint，#35）把 `client-fingerprint` 的导出移进了 `reality-opts` 分支，普通 TLS VLESS 节点（clash→clash 或链接带 `fp`）因此丢失 `client-fingerprint`（#59 的回归面）。

## 改动

| 文件 | 改动 |
| --- | --- |
| `src/parser/config/proxy.h` | `Proxy` 新增 `tribool SupportX25519MLKEM768`（默认 undef） |
| `src/parser/subparser.h/.cpp` | `vlessConstruct()` 新增 `support_x25519mlkem768` 参数（位于 `short_id` 之后），并赋值 `node.SupportX25519MLKEM768 = tribool(...)`；两处调用点全部更新 |
| `src/parser/subparser.cpp` `explodeStdVLESS()` | 读取 `fp`（为空时回退 `client-fingerprint`）与 `support-x25519mlkem768` query 参数，传入 `vlessConstruct()` |
| `src/parser/subparser.cpp` `explodeClash()` | `reality-opts` 块内读取 `support-x25519mlkem768`（YAML 输入侧），传入 `vlessConstruct()` |
| `src/generator/config/subexport.cpp` `proxyToClash()` | `reality-opts` 内仅当为 true 时输出 `support-x25519mlkem768: true`；`client-fingerprint` 移出 REALITY 分支，对所有 VLESS 节点输出（优先 `ClientFingerprint`，其次 `Fingerprint`），REALITY 且两者都为空时保持 `random` 回退 |

导出逻辑（新）：

```cpp
if (!x.PublicKey.empty() && !x.ShortID.empty()) {
    singleproxy["reality-opts"]["public-key"] = x.PublicKey;
    singleproxy["reality-opts"]["short-id"] = x.ShortID;
    if (x.SupportX25519MLKEM768.get())
        singleproxy["reality-opts"]["support-x25519mlkem768"] = true;
}
// client-fingerprint is not exclusive to REALITY: keep the parsed fingerprint
// for regular TLS VLESS as well, and only fall back to random for REALITY
// nodes without any fingerprint.
if (!x.ClientFingerprint.empty()) {
    singleproxy["client-fingerprint"] = x.ClientFingerprint;
} else if (!x.Fingerprint.empty()) {
    singleproxy["client-fingerprint"] = x.Fingerprint;
} else if (!x.PublicKey.empty() && !x.ShortID.empty()) {
    singleproxy["client-fingerprint"] = "random";
}
```

## 兼容性

- `vlessConstruct()` 签名变更：新参数无默认值，但仓库内两处调用点（`explodeClash` / `explodeStdVLESS`）均已同步更新；该函数仅在 `subparser.h/.cpp` 内部使用。
- `SupportX25519MLKEM768` 为 `tribool`，默认 undef；导出仅当显式为 true 时输出（与 mihomo `omitempty` 语义一致）。
- REALITY 无 fingerprint 时 `client-fingerprint: random` 的既有行为（#35/#59）保持不变。
- 未触碰 short-id 加引号（#57）等无关逻辑。

## 测试

Docker 构建（`alpine:3.16`，deps 同 `scripts/Dockerfile` builder 阶段），master `36573b3` 基线 vs 本分支，`target=clash`：

| 用例 | 输入 | master（修复前） | 本分支（修复后） |
| --- | --- | --- | --- |
| T1 | REALITY 链接，`fp=chrome` + `support-x25519mlkem768=true` | `reality-opts` 无 mlkem768；`client-fingerprint: random` ❌ | `support-x25519mlkem768: true`；`client-fingerprint: chrome` ✅ |
| T2 | clash YAML 输入（`reality-opts.support-x25519mlkem768: true` + `client-fingerprint: chrome`） | mlkem768 丢失 | 原样保留 ✅ |
| T3 | REALITY 链接，无 `fp` | `client-fingerprint: random` | `client-fingerprint: random`（回归保持）✅ |
| T4 | 普通 TLS VLESS 链接，`fp=firefox` | 无 `client-fingerprint` ❌ | `client-fingerprint: firefox` ✅ |
| T5 | clash YAML 输入，普通 VLESS + `client-fingerprint: chrome` | 无 `client-fingerprint` ❌（#59 回归） | `client-fingerprint: chrome` ✅ |

T1 修复后输出（与 mihomo 客户端生成的期望配置一致）：

```yaml
- {name: 火箭/LA直连/VLESS-KEKE-V4, server: ca4.pigsbig.com, port: 443, type: vless, tls: true, uuid: c56e8cd5-9c8d-4325-8c51-f9b42efb44f5, servername: downloads.pigsbig.com, host: downloads.pigsbig.com, flow: xtls-rprx-vision, reality-opts: {public-key: tr-HXwwi_BNijlkAen4xkBs_v6AHZ4zsG3du4rlUV1Y, short-id: 5b928e19, support-x25519mlkem768: true}, client-fingerprint: chrome}
```

编译无新增 warning（`-Wall -Wextra`）。