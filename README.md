# Codex Auth JSON 生成器 · Codex Auth JSON Generator

<p align="center">
  <b>把已登录的 ChatGPT session 转成 Codex 可用的 <code>auth.json</code>——纯本地、单文件、可断网。</b><br>
  <i>Convert a logged-in ChatGPT session into a Codex-ready <code>auth.json</code> — fully local, single file, works offline.</i>
</p>

<p align="center">
  <img alt="local" src="https://img.shields.io/badge/100%25-local-success">
  <img alt="offline" src="https://img.shields.io/badge/works-offline-blue">
  <img alt="no build" src="https://img.shields.io/badge/dependencies-none-lightgrey">
  <img alt="license" src="https://img.shields.io/badge/license-MIT-green">
</p>

**🌐 [中文](#中文) | [English](#english)**

---

> ## ⚠️ 免责声明 / Disclaimer
>
> **中文：** 本工具仅供**学习研究与个人使用**。使用「复用 ChatGPT 网页 session 绕过 Codex 正常登录」这种方式，**可能违反 OpenAI 的服务条款**，并可能导致账号被限流或封禁，**风险与后果由使用者自行承担**。生成的 `auth.json` 与 `session` 数据**等同于账号密码**，请勿分享给任何人。工具本身**纯本地运行、不收集任何数据**；作者不对任何滥用或损失负责。
>
> **EN:** This tool is for **educational and personal use only**. Reusing a ChatGPT web session to bypass Codex's normal login **may violate OpenAI's Terms of Service** and could get your account rate-limited or banned. **You assume all risk.** The generated `auth.json` and `session` data are **equivalent to your account password** — never share them. The tool runs **entirely in your browser and collects no data**; the author is not liable for any misuse or loss.

---

## 中文

### 这是什么

一个**单 HTML 文件**的小工具：把你从已登录的 ChatGPT 网页拿到的 `session JSON`，转换成 OpenAI **Codex CLI** 能识别的 `~/.codex/auth.json`。适合「能登录 ChatGPT 网页，但在 Codex 登录时卡在手机号验证 / 接码」的情况。

- 🔒 **纯本地**：所有处理都在你的浏览器里完成，**不发起任何网络请求**（无 fetch / XHR / 信标）。
- 📴 **可断网**：拿到 session 后可以拔网线再生成。
- 📦 **零依赖、单文件**：不用装 Node / Python，双击即用，跨平台。

> 本项目是受社区里某个在线生成器启发、**逆向其原理后独立实现的离线版本**，并修正了原版的两个问题（见下文）。

### 工作原理（一分钟看懂）

1. **取出真凭证**：从 session 里拿到真实的 `access_token`——这是真正的身份凭证，由 OpenAI 服务器校验，伪造不了，也无需伪造。
2. **伪造 `id_token`**：拼一个 `alg:"none"`、签名段写死为 `synthetic` 的**未签名 JWT**。因为 Codex 读取 `id_token` 时**只做 base64 解码、不验证签名**，只为读出其中的 `chatgpt_account_id` / `chatgpt_plan_type` 等字段。所以手工拼一个即可。
3. **组装**：拼成 Codex 认得的结构 `{ auth_mode, OPENAI_API_KEY, tokens:{ id_token, access_token, refresh_token, account_id }, last_refresh }`。

> 💡 **一句话本质**：凡是「客户端只解码、不验签」的 token，其内容就是可伪造的——真正的信任锚点在别处（这里是 `access_token`）。

### 使用步骤

1. 浏览器打开本仓库的 **`index.html`**（直接双击文件即可）。
2. 登录 ChatGPT 后，新标签页打开 [`chatgpt.com/api/auth/session`](https://chatgpt.com/api/auth/session)，复制整段 JSON，粘贴到输入框 → 自动生成 `auth.json`。
3. 点「另存为 / 下载」，把文件放到对应系统的 Codex 目录：

   | 系统 | 路径 |
   |------|------|
   | Windows | `%USERPROFILE%\.codex\auth.json` |
   | macOS | `~/.codex/auth.json` |
   | Linux | `~/.codex/auth.json` |

### 相比原在线版的改进

| | 在线版 | 本项目 |
|---|---|---|
| 运行方式 | 第三方服务器托管 | 本机文件，可断网、可审计 |
| 账号 ID 取不到时 | 把占位文本写进文件 → **废文件** | 写空值 + **明确告警** |
| `refresh_token` | 不提取 | 有则提取（利于续期） |

### 安全须知

- **发工具，不发数据**：分享时只发这个空白的 `index.html`，**绝不要**发生成好的 `auth.json` 或你的 `session JSON`（里面是活凭证）。
- `access_token` 会过期（见 session 的 `expires`），过期后重新生成即可。
- 仓库已用 `.gitignore` 屏蔽 `auth.json` / `session*.json`，防止误提交凭证。

### License

[MIT](LICENSE) © 2026 YanZiBin

---

## English

### What is this

A **single-file HTML tool** that converts the `session JSON` from a logged-in ChatGPT web app into an `~/.codex/auth.json` that the OpenAI **Codex CLI** can use. Handy when you can log into ChatGPT on the web but get stuck on phone/SMS verification during Codex login.

- 🔒 **Fully local** — everything runs in your browser; **zero network requests** (no fetch / XHR / beacons).
- 📴 **Offline-capable** — once you have the session, you can disconnect and still generate.
- 📦 **No dependencies, single file** — no Node/Python; just open it. Cross-platform.

> This is an **independent, offline reimplementation** — reverse-engineered from a community online generator — with two bugs from the original fixed (below).

### How it works (in a minute)

1. **Take the real credential**: extract the genuine `access_token` from the session. This is the actual credential, verified server-side by OpenAI — it can't be (and needn't be) forged.
2. **Forge an `id_token`**: build an **unsigned JWT** with `alg:"none"` and the signature segment hard-coded to `synthetic`. Codex **only base64-decodes the `id_token` payload and never verifies the signature** — it just reads claims like `chatgpt_account_id` / `chatgpt_plan_type`. So a handcrafted one works.
3. **Assemble** the structure Codex expects: `{ auth_mode, OPENAI_API_KEY, tokens:{ id_token, access_token, refresh_token, account_id }, last_refresh }`.

> 💡 **The essence**: any token that a client only *decodes* (rather than the server *verifying*) is forgeable — the real trust anchor lives elsewhere (here, the `access_token`).

### Usage

1. Open **`index.html`** from this repo in a browser (double-click works).
2. While logged into ChatGPT, open [`chatgpt.com/api/auth/session`](https://chatgpt.com/api/auth/session) in a new tab, copy the whole JSON, and paste it into the box → `auth.json` is generated automatically.
3. Save/download the file to your Codex directory:

   | OS | Path |
   |------|------|
   | Windows | `%USERPROFILE%\.codex\auth.json` |
   | macOS | `~/.codex/auth.json` |
   | Linux | `~/.codex/auth.json` |

### Improvements over the original online version

| | Online version | This project |
|---|---|---|
| Runtime | Hosted on a 3rd-party server | Local file, offline & auditable |
| When account ID is missing | Writes placeholder text into the file → **broken file** | Writes empty value + **clear warning** |
| `refresh_token` | Not extracted | Extracted when present |

### Security notes

- **Share the tool, not the data**: only ever share the blank `index.html`. **Never** share a generated `auth.json` or your `session JSON` — those are live credentials.
- The `access_token` expires (see `expires` in the session); just regenerate when it does.
- `.gitignore` already blocks `auth.json` / `session*.json` to prevent accidentally committing credentials.

### License

[MIT](LICENSE) © 2026 YanZiBin
