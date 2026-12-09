# sh

自用 VPS 代理与服务器管理脚本集合，以及 Clash / Subconverter 分流规则配置。

## 目录概览

### 1. 一键部署与管理脚本

| 脚本 | 适用环境 | 功能说明 |
| --- | --- | --- |
| `proxy.sh` | Debian / Ubuntu / RHEL (systemd) | Xray 一键管理面板，支持 **VLESS Reality** 与 **VLESS WS + Cloudflare Argo Quick Tunnel**。安装时动态调用 `xray x25519`、`xray uuid` 与 `openssl rand` 生成密钥对、UUID 和 ShortID，不硬编码任何敏感凭据。 |
| `alpine.sh` | Alpine Linux (OpenRC) | sing-box 一键管理脚本，同时部署 **Hysteria2** 与 **VLESS Reality**，配置 OpenRC 服务与 BBR 拥塞控制；仓库安装失败时自动查询 GitHub 最新 Release 下载（失败回退 `1.10.1`）。 |
| `naive_universal.sh` | Debian / Ubuntu (systemd) | NaiveProxy 通用部署脚本，基于集成 `forwardproxy` 的 Caddy，自动配置 443 端口与 Let's Encrypt 证书及伪装站点；密码留空时自动生成 16 位随机字母数字密码。 |
| `nezha.sh` | Linux (systemd / OpenRC) | 哪吒监控（Nezha）官方 `scriptgen` 生成的管理脚本，用于快速安装与维护 Nezha Dashboard / Agent。 |

### 2. Clash / Subconverter 配置与分流规则

| 文件 | 类型 | 用途说明 |
| --- | --- | --- |
| `clash.ini` | Subconverter 远程配置 | 结合 ACL4SSR 国内直连规则与本仓库自定义规则集，划分 `🚀 节点选择`、`🎯 全球直连`、`💱 交易所`、`🤖 AI`、`🐟 漏网之鱼` 策略组。 |
| `direct.ini` | Subconverter 远程配置 | 精简版分流配置：拦截 UDP 443（QUIC），按 `GEOSITE`（`google` / `private` / `cn`）与 `GEOIP`（`private` / `CN`）分为 `Proxy` 与 `Direct`。 |
| `AI.list` | Clash 规则集 (`DOMAIN-SUFFIX`) | 非中国大陆主流 AI 服务域名列表，覆盖 OpenAI / ChatGPT、Claude、Grok (x.ai)、Groq、Perplexity、Mistral、Cohere、Hugging Face、Copilot 等。 |
| `CRYPTO.list` | Clash 规则集 (`DOMAIN-SUFFIX`) | 主流加密货币交易所域名列表，覆盖 Binance、OKX、Bybit、Coinbase、Kraken、KuCoin 等。 |
| `GooglePlayDownload.list` | Clash 规则集 | Google Play 商店与应用下载相关域名及关键词规则，用于引导应用更新与下载流量走代理或指定节点。 |

## 快速使用

> 请以 `root` 权限运行部署脚本，运行前建议先查看对应脚本内容确认端口与依赖要求。

```bash
# Xray (VLESS Reality + Argo WS)
bash <(curl -fsSL https://raw.githubusercontent.com/nilgnemiew/sh/main/proxy.sh)

# Alpine Linux sing-box (Hysteria2 + VLESS Reality)
bash <(curl -fsSL https://raw.githubusercontent.com/nilgnemiew/sh/main/alpine.sh)

# NaiveProxy (Caddy + Let's Encrypt)
bash <(curl -fsSL https://raw.githubusercontent.com/nilgnemiew/sh/main/naive_universal.sh)

# 哪吒监控管理脚本
sh <(curl -fsSL https://raw.githubusercontent.com/nilgnemiew/sh/main/nezha.sh)
```

### Subconverter 订阅转换配置引用

可在订阅转换后端的 `config` 参数中使用以下 Raw 链接：

- 完整规则模板：`https://raw.githubusercontent.com/nilgnemiew/sh/main/clash.ini`
- 精简直连分流模板：`https://raw.githubusercontent.com/nilgnemiew/sh/main/direct.ini`

## 安全说明

- `proxy.sh` 与 `alpine.sh`、`naive_universal.sh` 均在目标服务器安装阶段本地动态生成 UUID、Reality 公私钥对、ShortID 与随机密码，仓库本身不包含任何预设凭据。
- 请勿将生成的配置文件（如 `/etc/xray/config.json`、`/etc/xray/reality.key`、`/etc/caddy/Caddyfile`）或节点分享链接提交到公开仓库。
