# Issue 正文

标题：

    [BUG] VLESS REALITY 转换丢失 support-x25519mlkem768，且分享链接 fp=chrome 丢失（client-fingerprint 退化为 random）

---

### 确认版本最新

- [x] 我已经确认在最新 master（`36573b3`，即 v0.9.1-36573b3）编译的版本中复现

### 检索 issue

- [x] 我已经确认之前没有 issue 涉及此 BUG。相关的 #28、#59 提到解析后 `ClientFingerprint`/`Fingerprint` 为空导致丢失或退化为 random，#35 只修了导出侧（REALITY 分支内的 fingerprint 与 random 回退），但**分享链接解析侧**仍然拿不到 `fp`，且 `support-x25519mlkem768` 完全没有对应字段

### subconverter版本

latest（本地复现：master `36573b3`）

### 转换过程

vless 分享链接 → clash（mihomo）

### 转换设置

默认（`target=clash`）

### 复现步骤

输入分享链接：

```
vless://c56e8cd5-9c8d-4325-8c51-f9b42efb44f5@ca4.pigsbig.com:443?encryption=none&flow=xtls-rprx-vision&fp=chrome&pbk=tr-HXwwi_BNijlkAen4xkBs_v6AHZ4zsG3du4rlUV1Y&security=reality&sid=5b928e19&sni=downloads.pigsbig.com&spx=%2F3097d6a7e559fbb&support-x25519mlkem768=true&type=tcp#%F0%9F%9A%80%E7%81%AB%E7%AE%AD%2FLA%E7%9B%B4%E8%BF%9E%2FVLESS-KEKE-V4
```

```
GET /sub?target=clash&url=<上面的链接>
```

### 期望结果

链接里带有 `fp=chrome` 与 `support-x25519mlkem768=true`，期望导出（与 mihomo 客户端自身生成的配置一致）：

```yaml
proxies:
  - name: 火箭/LA直连/VLESS-KEKE-V4
    type: vless
    server: ca4.pigsbig.com
    port: 443
    uuid: c56e8cd5-9c8d-4325-8c51-f9b42efb44f5
    servername: downloads.pigsbig.com
    host: downloads.pigsbig.com
    flow: xtls-rprx-vision
    tls: true
    reality-opts:
      public-key: tr-HXwwi_BNijlkAen4xkBs_v6AHZ4zsG3du4rlUV1Y
      short-id: 5b928e19
      support-x25519mlkem768: true
    client-fingerprint: chrome
```

### 实际结果

```yaml
proxies:
  - name: 火箭/LA直连/VLESS-KEKE-V4
    type: vless
    server: ca4.pigsbig.com
    port: 443
    uuid: c56e8cd5-9c8d-4325-8c51-f9b42efb44f5
    servername: downloads.pigsbig.com
    host: downloads.pigsbig.com
    flow: xtls-rprx-vision
    tls: true
    reality-opts:
      public-key: tr-HXwwi_BNijlkAen4xkBs_v6AHZ4zsG3du4rlUV1Y
      short-id: 5b928e19
    client-fingerprint: random
```

两处丢失：

1. `reality-opts` 缺少 `support-x25519mlkem768: true`
2. `client-fingerprint` 是 `random`，而不是链接里的 `chrome`

### 错误信息

无报错，纯字段丢失。

### 根因分析（代码走读）

1. `src/parser/subparser.cpp` 的 `explodeStdVLESS()` 只读取 `hpkp`（`fingerprint = getUrlArg(addition, "hpkp")`），不读取 `fp` / `client-fingerprint`；调用 `vlessConstruct()` 时 `client_fingerprint` 参数硬编码为 `""`（`..., public_key, short_id, "", tribool(), tfo, scv, "")`）。
2. `src/parser/config/proxy.h` 的 `Proxy` 结构没有保存 `support-x25519mlkem768` 的字段，YAML 输入侧 `explodeClash()` 的 `reality-opts` 也只读取 `public-key` / `short-id`。
3. `src/generator/config/subexport.cpp` 的 `proxyToClash()` 中 `reality-opts` 分支不输出 `support-x25519mlkem768`；另外 `client-fingerprint` 只在 `reality-opts` 分支内输出（`6b8a3ce` "fix REALITY client-fingerprint" 引入），导致普通（非 REALITY）TLS VLESS 节点在 clash→clash 转换时丢失 `client-fingerprint`（即 #59 的回归面）。

mihomo 侧 `reality-opts.support-x25519mlkem768` 是合法字段（`adapter/outbound/reality.go`：`RealityOptions.SupportX25519MLKEM768 bool`，yaml tag `support-x25519mlkem768,omitempty`），VLESS 的 `fingerprint` 与 `client-fingerprint` 也都是 vless 的合法导出字段。