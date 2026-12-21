# Supercharger Open Access Tracker

Tracking how the Supercharger network opens up to other brands of electric vehicles — how many stalls are open, what the open rate is, and how it changes month over month, by country and region.

🌐 Live site: <https://tesla.gann.ing> ｜ Data source: [supercharge.info](https://supercharge.info)

[English](#supercharger-open-access-tracker) ｜ [简体中文](#超充开放追踪)

---

## Methodology

| Metric | Definition |
|---|---|
| All sites | supercharge.info sites with Status Open / Expanding / Construction / Permit / Plan |
| Open sites | Those sites flagged `otherEVs = True` (open to other brands) |
| Site open rate | Open sites ÷ all sites |
| Stall open rate | Open stalls inside open sites ÷ all stalls (**primary metric**) |

"Open" is only a flag from supercharge.info — it does not mean every stall is usable on site, nor that every other brand's vehicle is compatible.

## Site contents

| File | What it is |
|---|---|
| `index.html` | Home dashboard: stall open rates for the globe, four regions, and top countries |
| `map.html` + `map.js` | World map, countries shaded by open rate |
| `charts.html` + `charts.js` | Trend and comparison charts |
| `reports/index.html` | Monthly report list, one card per issue |
| `reports/YYYYMM.html` | A monthly report (e.g. `reports/202612.html`) |
| `about.html` | Methodology, legal notice, data credits |
| `archive.html` | Archive entry point |
| `ai.html` | AI page: copy-paste prompts for AI agents |
| `llms.txt` | Machine-readable contract for AI agents: data files, fields, rules, dev brief |

## Data files (`data/`)

| File | Contents |
|---|---|
| `countries_regions.json` | Current-month per-country figures: sites, stalls, generations, plug types, open rates |
| `countries_regions-YYYYMM.json` | Monthly snapshots |
| `country-history.json` | Per-country monthly history (total stalls, open stalls, stall open rate, public DC share) |
| `global-history.json` | Global monthly totals (from 2026-09 onward) |
| `country-meta.json` | Country/region metadata (names, region mapping) |
| `public-dc.json` | Public DC charger stock by country, for cross-reference |
| `world-50m.json` | Map boundaries (TopoJSON) |

## Automated updates

Runs once a month on the 1st:

1. Pull the full supercharge.info site dataset
2. Recompute global / regional / country metrics and write `data/`
3. Generate the monthly report `reports/YYYYMM.html`, refresh the report index card and the previous issue's pager link
4. Regenerate `sitemap.xml`
5. Commit to this repository — GitHub Pages deploys automatically

## Local preview

Plain static site, no build step:

```bash
python3 -m http.server 8000
# open http://localhost:8000/
```

## Tech stack

Vanilla HTML / CSS / JS — no framework, no bundler. Maps via [D3](https://d3js.org/) + topojson. Hosted on GitHub Pages. Analytics via [Umami](https://umami.is/) (cookieless).

## Disclaimer

This is an independent third-party data project. "Supercharger" is used here as a generic term for fast-charging sites; the mark belongs to its respective owner. The project has no affiliation, authorization, or sponsorship from any vehicle manufacturer or charging network operator. Data comes from supercharge.info and is provided "as is", without warranty of completeness or timeliness. Please credit <https://tesla.gann.ing> when reusing content.

---
---

# 超充开放追踪

追踪全球超充站（Supercharger）向其他品牌电动车开放的进展——按国家/地区看有多少桩开放了、开放率是多少、每个月变了多少。

🌐 线上地址：<https://tesla.gann.ing> ｜ 数据来源：[supercharge.info](https://supercharge.info)

## 核心口径

| 指标 | 定义 |
|---|---|
| 全部站点 | supercharge.info 中 Status 为 Open / Expanding / Construction / Permit / Plan 的站点 |
| 开放站点 | 上述站点中 `otherEVs = True`（标记为向其他品牌开放）的站点 |
| 站点开放率 | 开放站点 ÷ 全部站点 |
| 桩开放率 | 开放站点内的开放充电桩 ÷ 全部超充桩（**主口径**） |

“开放”只是 supercharge.info 的一个标记，不代表现场每个桩实时可用，也不代表所有车型都能兼容。

## 站点内容

| 页面 | 说明 |
|---|---|
| `index.html` | 首页仪表盘：全球 / 四大区域 / 国家排名的桩开放率 |
| `map.html` + `map.js` | 世界地图，按国家着色 |
| `charts.html` + `charts.js` | 趋势与对比图表 |
| `reports/index.html` | 月报列表，每期一张卡片 |
| `reports/YYYYMM.html` | 月度报告正文（如 `reports/202612.html`） |
| `about.html` | 口径说明、法律声明、数据致谢 |
| `archive.html` | 历史归档入口 |
| `ai.html` | AI 页：给 AI Agent 复制的提示词 |
| `llms.txt` | 写给 AI Agent 的完整说明：数据文件、字段、口径、开发任务书 |

## 数据文件（`data/`）

| 文件 | 内容 |
|---|---|
| `countries_regions.json` | 当月各国/地区的站点数、桩数、代际、接口、开放率 |
| `countries_regions-YYYYMM.json` | 各月快照存档 |
| `country-history.json` | 各国逐月历史（桩数、开放桩数、桩开放率、公共直流桩占比） |
| `global-history.json` | 全球逐月汇总（目前 2026-09 起） |
| `country-meta.json` | 国家/地区元数据（中英文名、区域归属等） |
| `public-dc.json` | 各国公共直流充电桩存量，用于交叉对比 |
| `world-50m.json` | 地图边界（TopoJSON） |

## 自动更新

每月 1 日自动执行一次完整流程：

1. 拉取 supercharge.info 全量站点数据
2. 重算全球 / 区域 / 国家指标，写入 `data/`
3. 生成当月月报 `reports/YYYYMM.html`，更新月报索引卡片与上期翻页链接
4. 重新生成 `sitemap.xml`
5. 提交到本仓库，GitHub Pages 自动部署

## 本地预览

纯静态站点，无构建步骤：

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000/
```

## 技术栈

原生 HTML / CSS / JS，无框架、无打包；地图用 [D3](https://d3js.org/) + topojson；托管在 GitHub Pages；访问统计用 [Umami](https://umami.is/)（无 cookie）。

## 声明

本项目是独立的第三方数据追踪项目。“Supercharger”在这里泛指超充站这一设施类别，该标识归其权利人所有；本项目与任何汽车厂商及充电网络运营方均无隶属、授权或赞助关系。

数据来自 supercharge.info 的公开数据，按“现状”提供，不保证完整性与实时性。引用或转载请注明来源 <https://tesla.gann.ing>。
