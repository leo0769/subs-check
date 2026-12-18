# 更新记录

本仓库是在 [beck-8/subs-check](https://github.com/beck-8/subs-check) 基础上做的 **GitHub Actions 定制版**。
这里只记录**人工改动**（配置、脚本、工作流）；每天自动生成的 `节点检测 YYYY-MM-DD HH:MM` 提交不收录。

---

## 2026-12-18

**fix(mail)：换掉已失效的订阅镜像，邮件改为官方源 + 可用备用**

| 提交 | 内容 |
|---|---|
| `1f628a1` | `scripts/mail_report.py` 的订阅链接从 `https://ghfast.top/...` 改为官方源主链接，并附两条备用镜像 |

- 现象：Clash 订阅更新失败，反馈"订阅链接更新不了"。
- 排查：Actions 运行正常（可用节点 301~314），仓库 `result/*` 每次都在更新；**是镜像域名 `ghfast.top` 挂了**（连接被拒）。
- 修复：
  - 主链接 `https://raw.githubusercontent.com/leo0769/subs-check/master/result/clash_full.yaml`
  - 备用 `https://gh-proxy.com/<官方源>` 、`https://cdn.jsdelivr.net/gh/leo0769/subs-check@master/result/clash_full.yaml`
  - 报告里新增提示：ghfast.top 已失效；jsDelivr 走分支缓存，最长滞后 12 小时。

---

## 2026-10-30

**fix(clash)：修复策略组结构 + 补上速度门槛**

| 提交 | 内容 |
|---|---|
| `02939bb` | `scripts/build_simple_clash.py`：策略组 2 个 → 5 个 |
| `a14b9f5` | `config/config.yaml`：`alive-test-url` 改 https |
| `b853609` | `config/config.yaml`：`min-speed` 0 → 1024 |

- 现象①：Clash「节点选择」里只剩「自动选择 + DIRECT」，节点全堆在 url-test 组里。
  - 原因：原模板把 `🚀 节点选择` 的 members 写死成 `["♻️ 自动选择", DIRECT]`，节点只靠 `♻️ 自动选择` 的 `include-all: true` 注入。
  - 修复：改为标准五组 —— `节点选择`(select) / `自动选择`(url-test) / `故障转移`(fallback) / `手动选择`(select, include-all) / `负载均衡`(load-balance)；探测地址 `http://` → `https://`，补 `lazy: false`、`timeout: 5000`。
- 现象②：节点数量不少但整体质量差、延迟高。
  - 原因：`min-speed: 0` 完全不筛速度，25% 节点 <1MB/s（最低 6KB/s），而 url-test 只挑延迟最低，正中小口子；`success-limit: 300` 是「攒够 300 个就熔断」，只有 44% 节点被测过，收录的是"最先响应的"而非"最快的"。
  - 修复：`min-speed: 1024`（**注意单位是 KB/s，不是 MB/s**，官方示例默认 512）。
- 效果：315 节点 / 79 个 <1MB/s → **304 节点 / 0 个 <1MB/s**，速度 min 1.0、中位 2.6、p75 5.0 MB/s。

---

## 2026-10-29

**fix：邮件报告三连修**

| 提交 | 内容 |
|---|---|
| `a806467` | "较上轮"对比改取 `HEAD~1`（脚本在「提交结果」之后运行，原取 HEAD 导致 delta 恒为 0） |
| `ffe3789` | `subprocess` 显式 UTF-8，规避 runner locale 差异导致的 surrogate 报错 |
| `087df60` | 重写 `mail_report.py`，修正 blob 提交转义问题 |

---

## 2026-10-28

**项目搭建**

| 提交 | 内容 |
|---|---|
| `4751966` / `d9b44da` | 添加定时节点检测工作流 + Actions 定制配置 |
| `111a3eb` | `timeout: 2000` + `success-limit: 300`，移除已弃用的 SmartSub 源 |
| `086b1ee` | `node-type` 只保留 vless / trojan / hysteria2 / vmess |
| `baad062` / `bcc4510` | 新增 `scripts/build_simple_clash.py`：本地极简规则合成，规避被墙的规则集 CDN |
| `726e6c2` / `3003c20` | 新增 `scripts/mail_report.py` 并接入邮件发送 |
| `3018163` / `155cc4a` | 重命名工作流文件以重新注册 schedule（解决 fork 后 schedule 不触发） |

---

## 当前生效的关键参数（2026-12-18）

```yaml
# config/config.yaml
timeout: 2000              # 延迟门槛 ms
success-limit: 300         # 攒够 300 个合格节点即熔断流水线
min-speed: 1024            # KB/s，约 1MB/s 下限
node-type: [vless, trojan, hysteria2, vmess]
alive-test-url: https://www.gstatic.com/generate_204
```

```
# 订阅地址（Clash 里填这条）
https://raw.githubusercontent.com/leo0769/subs-check/master/result/clash_full.yaml
```

---

## 维护约定

- 每做一次人工改动（脚本 / 配置 / 工作流），在 **本文件最上方** 新增一节，格式：`## YYYY-MM-DD` → 一句话摘要 → 提交表 → 原因/效果。
- 自动提交（`节点检测 ...`）不需要记录。
