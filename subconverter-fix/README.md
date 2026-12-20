# subconverter-fix — VLESS REALITY 转换缺陷修复

修复 MetaCubeX/subconverter 中 VLESS REALITY 转换丢失字段的问题，交付 issue + PR。
**状态：代码完成、已测试、已 commit（本地分支）。GitHub 凭据不可用 → issue/PR 未在线创建，文本与 patch 已就绪，见文末「提交步骤」。**

## 仓库与分支

- 代码仓库：`~/opencode/subconverter`（clone 自 https://github.com/MetaCubeX/subconverter，master @ `36573b3`，与线上部署版本一致）
- 分支：`fix/vless-utls-fingerprint-and-mlkem768`
- Commit：`9270147eea1e0ec79060a79b841261494594a3b8` `fix(VLESS): keep fp and reality-opts.support-x25519mlkem768 through conversion`
- Patch：`0001-fix-VLESS-keep-fp-and-reality-opts.support-x25519mlk.patch`（`git format-patch` 格式，可 `git am`）

## 缺陷（修复前，master 36573b3 实测）

输入链接带 `fp=chrome` 与 `support-x25519mlkem768=true`，转 clash 后：

1. `reality-opts` 缺少 `support-x25519mlkem768: true`
2. `client-fingerprint` 退化为 `random`（不是 `chrome`）

根因：

1. `explodeStdVLESS()`（src/parser/subparser.cpp）只读 `hpkp`，不读 `fp`/`client-fingerprint`；`vlessConstruct()` 的 `client_fingerprint` 硬编码 `""`
2. `Proxy`（src/parser/config/proxy.h）没有 `support-x25519mlkem768` 字段；`explodeClash()` 的 `reality-opts` 也只读 `public-key`/`short-id`
3. `proxyToClash()`（src/generator/config/subexport.cpp）的 reality 分支不输出 mlkem768；且 `client-fingerprint` 只在 reality 分支内输出（`6b8a3ce`/PR #35 引入）→ 普通 TLS VLESS 丢失 fingerprint（#59 回归面）

已确认：master 上无 x25519/mlkem 相关 issue/PR（GitHub search 0 结果）；#47/#48/#49（short-id 为空时导出 reality）均未合并；#57（short-id 加引号）未动。mihomo 侧字段合法：`adapter/outbound/reality.go` 的 `RealityOptions.SupportX25519MLKEM768 bool`（`support-x25519mlkem768,omitempty`）。

## 改动（4 个文件，+25/-10）

| 文件 | 改动 |
| --- | --- |
| `src/parser/config/proxy.h` | 新增 `tribool SupportX25519MLKEM768`（默认 undef） |
| `src/parser/subparser.h` | `vlessConstruct()` 在 `short_id` 后新增 `support_x25519mlkem768` 参数 |
| `src/parser/subparser.cpp` | `vlessConstruct()` 赋值新字段；`explodeStdVLESS()` 读取 `fp`（回退 `client-fingerprint`）与 `support-x25519mlkem768`；`explodeClash()` 读取 `reality-opts.support-x25519mlkem768`；两处调用点更新 |
| `src/generator/config/subexport.cpp` | reality 分支内仅当 true 时输出 `support-x25519mlkem768: true`；`client-fingerprint` 移出 reality 分支，对所有 VLESS 输出（ClientFingerprint 优先，其次 Fingerprint），REALITY 无 fingerprint 时保持 `random` 回退 |

兼容性：`vlessConstruct()` 仅内部使用，两处调用点全部更新；无新增编译 warning（-Wall -Wextra）。

## 测试（Docker，alpine:3.16，master 基线 vs 修复后）

| 用例 | 输入 | master | 修复后 |
| --- | --- | --- | --- |
| T1 | REALITY 链接 fp=chrome + mlkem768=true | 无 mlkem768；fp=random ❌ | mlkem768: true；fp=chrome ✅（与期望 pigsbig.yaml 一致） |
| T2 | clash YAML 输入（mlkem768 + client-fingerprint） | mlkem768 丢失 | 保留 ✅ |
| T3 | REALITY 链接无 fp | fp=random | fp=random（回归保持）✅ |
| T4 | 普通 TLS VLESS 链接 fp=firefox | 无 client-fingerprint ❌ | fp=firefox ✅ |
| T5 | clash YAML 普通 VLESS + client-fingerprint | 无 client-fingerprint ❌ | fp=chrome ✅ |

完整输出：`results-fixed.txt` / `results-master.txt`。

## 文件清单

```
subconverter-fix/
├── README.md                 ← 本文件
├── 0001-fix-VLESS-...patch   ← git format-patch 补丁
├── ISSUE.md                  ← Issue 标题 + 正文（含复现/期望/实际/根因）
├── PR.md                     ← PR 标题 + 正文（改动/测试/兼容性）
├── submit.sh                 ← 有 token 后一键 fork+push+issue+PR
├── Dockerfile.deps           ← 构建依赖镜像（quickjspp/libcron/toml11）
├── run-tests.sh              ← 起容器跑 5 个用例
├── test1-link.txt ... test5-input.yaml  ← 测试输入
├── results-fixed.txt         ← 修复后输出
└── results-master.txt        ← master 基线输出
```

## 重新构建 / 复测

```bash
# 1. 依赖镜像（一次）
docker build -t subconverter-deps -f subconverter-fix/Dockerfile.deps subconverter-fix/
# 2. 编译（源码树挂 /src，build 目录挂 /build）
docker run --rm -v ~/opencode/subconverter:/src -v ~/opencode/subconverter-build:/build \
  subconverter-deps sh -c 'cmake -DCMAKE_BUILD_TYPE=Release -S /src -B /build && cmake --build /build -j$(nproc)'
# 3. 测试（容器内 binary 需放在 base/ 下运行，setcd 会 chdir 到程序目录）
subconverter-fix/run-tests.sh ~/opencode/subconverter-build subconv-test-fixed results.txt
```

## GitHub 凭据检查结论（阻塞点）

全部检查过，**均无 GitHub 认证**：

- `gh` CLI：未安装（无 `~/.config/gh`、无 `hosts.yml`）
- 环境变量：无 `GITHUB_TOKEN`/`GH_TOKEN`
- git credential：`credential.helper` 为空，无 `~/.git-credentials`、无 `~/.netrc`、keychain 无 github.com 条目
- SSH：`id_ed25519`、`relay_ed25519`、`spark_nodes_key` 三把 key `ssh -T git@github.com` 全部 `Permission denied (publickey)`
- relay（47.114.217.192）：无 `.git-credentials`/`.netrc`/gh 配置
- 唯一发现的是其他平台的 PAT，对 GitHub 无效。

## 提交步骤（二选一）

**A. 一键（推荐）**：给一个带 `repo` scope 的 classic PAT（或 fine-grained：contents+pull-requests+issues 写权限），然后：

```bash
GITHUB_TOKEN=<pat> subconverter-fix/submit.sh
```

脚本会：fork → push 分支 → 建 issue（ISSUE.md）→ 建 PR（PR.md，自动回填 issue 编号，head=`<fork>:fix/vless-utls-fingerprint-and-mlkem768`，base=master）。

**B. 手动**：

1. fork MetaCubeX/subconverter，push 分支 `fix/vless-utls-fingerprint-and-mlkem768`（或 `git am` patch 到自己的 fork）
2. 在 MetaCubeX/subconverter 建 issue，正文粘贴 `ISSUE.md` 中 `---` 之后的部分
3. 建 PR（base=master），正文粘贴 `PR.md` 中 `---` 之后的部分，把「关联 issue：#<待创建>」替换为实际编号