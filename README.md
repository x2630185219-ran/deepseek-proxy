# DeepSeek 云端代理（工具箱 AI 剪辑）

把 DeepSeek API Key 只放在后端，前端 `video.html` 只调用本代理生成文案 / 解析剪辑要求。
密钥永不出现在前端代码和浏览器里，避免被人扒走盗刷余额。

- 零依赖 Node.js（>= 18，自带 `fetch`），Render 免费档可直接跑
- 接口：`GET /health`、`POST /api/copy`、`POST /api/parse`
- 安全：CORS 白名单、每 IP 限流（默认 10 次/分钟）、请求体/入参长度限制、30 秒超时、错误不透传上游信息、提示词防注入

## 接口说明

### POST /api/copy 生成字幕文案
```json
// 请求（也兼容 video.html 现有字段 { "req": "...", "style": "...", "seconds": 30 }）
{ "requirement": "周末去海边旅行，轻松治愈", "style": "travel", "durationSec": 30 }
// 响应
{ "text": "出发吧，去看看外面的世界。路上的风，都是自由的味道。……" }
```
文案口语化、带标点断句、按约每秒 3 字控制字数，只返回正文。

### POST /api/parse 解析剪辑要求
```json
// 请求
{ "requirement": "剪成30秒竖屏快剪，节奏快，暖色调，加字幕，适合发抖音" }
// 响应（没提到的字段为 null，非法值会被服务端校验丢弃）
{ "durationSec": 30, "ratio": "9:16", "pace": "fast", "tone": "warm",
  "style": "general", "title": null, "subtitle": true }
```
字段取值：`ratio` ∈ `9:16|16:9|1:1|原比例`；`pace` ∈ `fast|normal|slow`；
`tone` ∈ `warm|cool|vivid|cinematic|bw|fresh|natural`；
`style` ∈ `wedding|travel|food|product|promo|sport|vlog|general`。

### GET /health
```json
{ "ok": true, "configured": true, "model": "deepseek-flash" }
```
`configured:false` 表示后端还没填 `DEEPSEEK_API_KEY`，此时 AI 接口返回 503 友好提示。

## 环境变量

| 变量 | 必填 | 说明 |
|---|---|---|
| `DEEPSEEK_API_KEY` | ✅ | DeepSeek 开放平台创建的 API Key。**只填在 Render 后台，不要写进代码/仓库/前端** |
| `ALLOWED_ORIGIN` | 建议 | 允许跨域的前端域名，默认 `https://x2630185219-ran.github.io`，多个用逗号分隔。`localhost` 任意端口始终允许（本地调试） |
| `PORT` | Render 自动注入 | 本地默认 3000 |
| `DEEPSEEK_MODEL` | 否 | 默认 `deepseek-flash` |
| `RATE_LIMIT_PER_MIN` | 否 | 每 IP 每分钟上限，默认 10 |

## Render 部署步骤

1. 把本目录推到一个 GitHub 仓库（可新建独立仓库如 `deepseek-proxy`，**不要**把真实 Key 提交进去，`.env` 已被忽略）。
   也可以和工具箱同仓不同目录，但独立仓库更干净、部署不互相影响。
2. 打开 [Render](https://render.com) → **New +** → **Web Service** → 连接该 GitHub 仓库。
3. 配置：
   - **Runtime**：Node
   - **Build Command**：留空或 `npm install`（零依赖，装了也无妨）
   - **Start Command**：`npm start`
   - **Instance Type**：Free（先验证）或付费常驻档
4. **Environment** 里添加环境变量：
   - `DEEPSEEK_API_KEY` = 你的 DeepSeek Key（在 platform.deepseek.com → API keys 创建）
   - `ALLOWED_ORIGIN` = `https://x2630185219-ran.github.io`
5. 点 **Create Web Service**，等部署完成，拿到地址如 `https://deepseek-proxy-xxxx.onrender.com`。
6. 验证：浏览器打开 `https://你的地址/health`，看到 `{"ok":true,"configured":true,...}` 即接通。

> ⚠️ Render 免费档闲置约 15 分钟会休眠，下一次请求需等约 50 秒唤醒。
> 前端已做「云端失败自动回退本地生成」，休眠时用户点生成文案会先等一会儿或拿到本地文案；
> 流量起来后建议升付费常驻档（约 $7/月）消除冷启动。

## 前端接入（video.html）

`video.html` 里已有预留位，改两处即可（部署代理后再改，并走正常确认上线流程）：

```js
var CLOUD_AI = { enabled: true, endpoint: 'https://你的代理地址.onrender.com/api/copy' };
```

现有 `cloudGenerateCopy()` 会 POST `{ req, style, seconds }`，本代理兼容该字段名，
返回 `{ text }` 与前端预期一致；云端失败/超时前端自动回退本地模板生成。

`/api/parse` 目前前端尚未接入，后续把「要求解析」切云端时 POST 到
`https://你的代理地址.onrender.com/api/parse`，入参 `{ requirement }` 即可。

## 本地运行与测试

```bash
# 本地跑（不填 Key 也能起，/health 正常，AI 接口返回 503）
node server.js
# 带 Key 本地调试（PowerShell 用 $env:DEEPSEEK_API_KEY="sk-..."）
DEEPSEEK_API_KEY=sk-xxx node server.js

# mock 测试（不访问真实 DeepSeek、不用真实 Key）
npm test
```

手动验证：
```bash
curl https://你的代理地址/health
curl -X POST https://你的代理地址/api/copy \
  -H 'Content-Type: application/json' \
  -d '{"requirement":"周末去海边旅行","style":"travel","durationSec":30}'
```

## 费用与防盗刷

- DeepSeek Flash 价格很低（生成一篇文案约几厘到一分钱量级），充值 ¥20 可用很久。
- 防盗刷靠三层：Key 只在后端 + CORS 只允许工具箱域名 + 每 IP 限流。
  注意 CORS 只能挡浏览器跨站调用，挡不住有人直接 curl 代理接口——限流是主要防线；
  若以后发现异常用量，可调小 `RATE_LIMIT_PER_MIN`、在 DeepSeek 后台看用量，或给代理加简单令牌校验。
- 定期到 platform.deepseek.com 查看余额与用量；Key 泄露时在后台删掉重建，更新 Render 环境变量即可。
