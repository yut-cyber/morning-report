<p align="center">
  <img src="assets/banner.webp" alt="AI 每日早报 — GitHub 热门 · HuggingFace 论文 · ASR 前沿" width="100%">
</p>

<p align="center">
  <a href="https://github.com/yut-cyber/morning-report/actions/workflows/daily.yml"><img src="https://github.com/yut-cyber/morning-report/actions/workflows/daily.yml/badge.svg" alt="Daily Morning Report"></a>
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/GitHub%20Pages-在线看板-4c86c5" alt="GitHub Pages">
  <img src="https://img.shields.io/badge/成本-默认免费方案-green" alt="默认免费方案">
</p>

# AI 每日早报

面向 AI 开发者与语音算法从业者：每天北京时间 **10:00** 计划触发（GitHub cron 可能延迟），自动聚合 GitHub 热门、HuggingFace 论文与 ASR 研究前沿，生成网页看板 + 微信推送。默认使用免费方案、无人值守。

- **📰 只看早报**：[在线看板 yut-cyber.github.io/morning-report](https://yut-cyber.github.io/morning-report/)（含历史归档）
- **🛠️ 部署自己的**：[快速开始](#快速开始)（本地试用不用配任何 key）

<p align="center">
  <img src="assets/board.png" alt="AI 每日早报看板" width="100%">
  <br>
  <sub>在线看板（每日更新）</sub>
</p>

## 它能做什么

| 数据源 | 内容 | 数量 |
|---|---|---|
| GitHub Trending | 热门开源项目（名称/描述/星数/今日新增） | Top 10 |
| HuggingFace Papers | 每日热门 AI 论文 | 6 篇 |
| arXiv cs.SD / eess.AS | 语音算法与 ASR 前沿（识别、声学、说话人、语音大模型），不足时放宽到语音/音频兜底 | 最多 6 条 |
| HackerNews | 技术/AI 快讯（AI 相关优先） | 8 条 |

所有内容通过 OpenRouter 免费大模型生成**中文一句话内容摘要**；未配置 key 或模型不可用时自动降级为免费机器翻译（此时为标题/描述翻译，不做内容概括），然后：

1. 生成报纸风格响应式看板 → `docs/index.html`（GitHub Pages 托管）
2. 历史归档 → `docs/archive/日期.html`
3. Markdown 卡片推送到**个人微信**（PushPlus）
4. 生成失败时尝试通过微信推送「⚠️ 早报生成失败」告警（依赖 PushPlus 可用），不悄悄漏跑

## 快速开始

### 先本地试用（不用配 key）

```bash
git clone https://github.com/yut-cyber/morning-report.git
cd morning-report
pip install -r requirements.txt
python main.py
```

生成的页面在 `docs/index.html`，浏览器直接打开。先体验，再配微信推送与自动化。

### 部署自己的（GitHub Actions + 微信推送）

完整步骤见 [DEPLOY.md](DEPLOY.md)，概要：

1. Fork/创建本仓库（Public）
2. 配置仓库 Secrets：`OPENROUTER_API_KEY`、`PUSHPLUS_TOKEN`
3. 配置仓库 Variables：`DASHBOARD_URL`（Pages 网址）、可选 `OPENROUTER_MODEL`
4. 开启 GitHub Pages：Settings → Pages → Branch 选 `main` + `/docs`
5. Actions 页手动 Run workflow 验证

## 配置项

| 环境变量 | 要求 | 说明 |
|---|---|---|
| `OPENROUTER_API_KEY` | 推荐 | OpenRouter 的 key，`sk-or-v1-` 开头；不配或鉴权失败时自动走免费翻译（Google → MyMemory） |
| `PUSHPLUS_TOKEN` | 推荐 | [pushplus.plus](http://www.pushplus.plus/) 微信扫码登录获取；**需实名认证**后才能推送 |
| `DASHBOARD_URL` | 可选 | 微信卡片顶部「查看完整看板」链接 |
| `OPENROUTER_MODEL` | 可选 | 默认 `google/gemma-4-31b-it:free`；可换 OpenRouter 上任意模型 ID |
| `MYMEMORY_EMAIL` | 可选 | 填写邮箱后 MyMemory 每日额度从 5k 提升到 50k 字符，供翻译兜底使用 |

> ⚠️ OpenRouter 免费模型会不定期下线，若日志报 404/「unavailable for free」，去 https://openrouter.ai/models 筛选 `:free` 换一个模型 ID 填入变量即可，无需改代码。

## 工作原理

```
GitHub Actions cron (UTC 02:00 = 北京 10:00)
  → main.py 抓取四个数据源
  → OpenRouter 免费模型生成中文摘要（失败自动降级翻译）
  → 写入 docs/index.html + docs/archive/日期.html，bot 自动提交
  → PushPlus 推送 Markdown 卡片到微信
```

## 定时与排错

- GitHub 免费版 cron 有排队延迟，一般 10:00–10:20 送达，属正常现象
- 常见问题对照表见 [DEPLOY.md 第 8 节](DEPLOY.md)

## 安全

所有密钥只放 GitHub Secrets，不入代码库。怀疑泄露时去 OpenRouter / pushplus 重置后更新 Secrets 即可。

## License

[MIT](LICENSE) © 2026 田宇 (yut-cyber)
