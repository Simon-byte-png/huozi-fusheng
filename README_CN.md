[English](./README.md) | 简体中文

# 活字·复生

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Python](https://img.shields.io/badge/Python-stdlib-3776AB?logo=python&logoColor=white)](./server.py)
[![HTML](https://img.shields.io/badge/Frontend-HTML%2FCSS%2FJS-E34F26?logo=html5&logoColor=white)](./index.html)

怀素《大草千字文》AI 集字海报生成器。用户输入几个字，系统用原帖透明字模集成一张可下载、适合朋友圈传播的草书海报，并可调用 `mimo-v2.5` 生成书法讲解文案。

## 快速开始

纯前端可直接打开 `index.html`。

如需 AI 讲解，先准备 `dist/`（放入 `index.html`、`styles.css`、`script.js`、`assets/`、`data/`；`server.py` 只从 `dist/` 提供静态文件），再设置环境变量并启动：

```bash
MIMO_API_KEY=... MIMO_BASE_URL=https://token-plan-cn.xiaomimimo.com/anthropic MIMO_MODEL=mimo-v2.5 python3 server.py
```

默认监听 `HOST=0.0.0.0`、`PORT=8000`。可参考 `.env.example`。健康检查：`GET /health`。讲解接口：`POST /api/explain`。

## 功能

- 草书海报：输入 2–24 个汉字，自动竖排成方图或竖版海报，Canvas 渲染高清 PNG。
- 朋友圈传播：内置宣纸、墨拓、朱砂三种视觉风格，一键下载。
- AI 讲解：服务端代理调用 `mimo-v2.5`，生成适合汇报/分享的书法文案。
- 字源证明：每个字显示来自哪一页、哪个坐标，用于评审证明真实数据来源。
- 缺字策略：第一版用离线 AI 补字占位标注；后续可接入字体生成模型批量补全。

## 数据来源

- 母本：唐怀素《大草千字文》，余子俊于明成化六年摹刻，明刊本。
- 本仓库只保留网页可用的渲染页图与坐标元数据；原始上传 PDF 不纳入正式发布说明。

## 目录结构

| 路径 | 作用 |
| --- | --- |
| `index.html` / `script.js` / `styles.css` | 集字海报前端 |
| `data/` | 字模坐标元数据 |
| `assets/` | 页图资源 |
| `server.py` | `dist/` 静态服务与 `/api/explain` |
| `tools/extract_glyphs.py` | 字模提取辅助脚本 |
| `.env.example` | `MIMO_API_KEY` / `MIMO_BASE_URL` / `MIMO_MODEL` |

## 边界说明

- AI 讲解需要 `MIMO_API_KEY`（`server.py` 也接受 `ANTHROPIC_API_KEY` / `OPENAI_API_KEY` 作为回退）。
- 未准备 `dist/` 时，`server.py` 无法提供前端；本地直接打开 `index.html` 仍可做海报合成。

## License

MIT。详见 [LICENSE](./LICENSE)。
