# 投稿雷达 · Venue Radar

[![CI](https://github.com/XiaoMa-77/venue-radar/actions/workflows/ci.yml/badge.svg)](https://github.com/XiaoMa-77/venue-radar/actions/workflows/ci.yml)
[![Deploy Pages](https://github.com/XiaoMa-77/venue-radar/actions/workflows/pages.yml/badge.svg)](https://xiaoma-77.github.io/venue-radar/)
[![Daily Sync](https://github.com/XiaoMa-77/venue-radar/actions/workflows/sync.yml/badge.svg)](https://github.com/XiaoMa-77/venue-radar/actions/workflows/sync.yml)
[![Release](https://img.shields.io/github/v/release/XiaoMa-77/venue-radar)](https://github.com/XiaoMa-77/venue-radar/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

[中文](README.md) · [English](README_EN.md) · [Live Site](https://xiaoma-77.github.io/venue-radar/) · [Changelog](CHANGELOG.md)

在同一页查 AI、机器人、智能规划与机器学习方向的会议和期刊。按方向或等级筛选，对照原时区和北京时间，分别查看摘要与全文截止日。

[在线查看](https://xiaoma-77.github.io/venue-radar/) · [手机界面](docs/board-mobile.png) · [本地预览](#本地预览) · [同步机制](#同步机制说明)

![投稿雷达桌面版，展示来源、截止时间和投稿要求](docs/board.png)

**如何判断日期是否可靠**

- “官方”对应官网信息，“追踪”来自社区数据，“预估”参考历史规律。截图记录的是当时的数据。投稿前请打开卡片中的官网核对最新 CFP。
- 学院等级按特定培养要求整理，其他院校请按自己的文件调整。CCF 分类采用第七版口径。
- 静态站点的“立即更新”重新读取已发布的数据。同步任务按北京时间每天 09:00 计划运行。只有部署同步后端后，按钮才可触发上游抓取。

## 本地预览

```bash
cd venue-radar
python -m http.server 8000
# 浏览器打开 http://localhost:8000
```

> 直接双击 index.html（file://）无法 fetch 数据，请通过任意静态服务器访问。

## 部署

### 方式一：纯静态（最简）

任意静态托管（GitHub Pages / Vercel / nginx）直接上传根目录即可。此时「立即更新」= 强制绕过缓存重新拉取 `data/venues.json`，配合 GitHub Actions 每日自动同步即可保持数据新鲜。

<details>
<summary>GitHub Pages 开启方法</summary>

在 Settings → Pages 中将 Source 设为 GitHub Actions，运行仓库的 `deploy-pages` 工作流。部署完成后，从工作流摘要中打开站点地址。
</details>

### 方式二：带同步后端（推荐部署到云服务器）

```bash
git clone https://github.com/XiaoMa-77/venue-radar.git
cd venue-radar/server
pip install -r requirements.txt
cp .env.example .env      # 填入 MiniMax 密钥（见下）
python app.py             # 0.0.0.0:8787
```

页面会自动探测到 `/api/sync`，点击「立即更新」即触发真实同步。

生产环境建议：`gunicorn -w 1 -b 0.0.0.0:8787 app:app`（单 worker，避免同步锁竞争）。

## 配置 MiniMax（用于官网 DDL 抽取核对）

`server/.env`（已被 `.gitignore` 排除，**永远不会进入仓库**）：

```ini
LLM_BASE_URL=https://api.minimaxi.com/v1
LLM_API_KEY=你的密钥
LLM_MODEL=MiniMax-M2      # 以 MiniMax 开放平台实际模型列表为准
```

配置后 `python server/sync.py` 会依次抓取各会议官网 CFP 页面正文，交给模型抽取
摘要/全文/通知日期与时区，成功则把条目升级为 `✓ 官方` 置信度；未配置密钥时自动跳过该环节，
仅做 CCFDDL 结构化同步。

## 同步机制说明

模型给出的时间缺失时区或格式不合法时会被拒绝。同步先在同一目录写完临时文件，再替换 JSON。后端同步超时返回 HTTP 504，请检查日志后重试。

```
带后端的「立即更新」 / 每日 GitHub Actions
        │
        ├─ ① CCFDDL（github.com/ccfddl/ccf-deadlines）
        │     社区维护的结构化 DDL 库 → 置信度「追踪」
        │
        ├─ ② 官网抽取（可选，需 MiniMax key）
        │     抓 CFP 页面 → 模型抽取日期/时区 → 置信度「官方」
        │
        └─ ③ 合并写回 data/venues.json（official 条目不被低优先级来源覆盖）
              meta.syncedAt / syncLog 记录每次变更，可回溯
```

## 学院毕业等级速查（已内置页面）

学术硕士需 **≥1 项第 1-4 类 E 等以上成果**：

| 成果类型 | 学院等级 | 备注 |
|---|---|---|
| CCF-A 国际会议（CVPR/ICCV/ICLR/ICML/NeurIPS/ACL/AAAI/ACM MM） | **C 等** | 录用通知即可，无需见刊 |
| CCF-B 国际会议（ICRA/ECCV/EMNLP/NAACL/IJCAI⑦/ICAPS/AAMAS） | **D 等** | 须正式见刊 |
| CCF-C 会议（IROS/ACCV/BMVC 等，均 EI 收录） | **E 等** | |
| CCF-A 期刊（TPAMI/IJCV/TMM/JMLR） | **B 等** | |
| SCIE 中科院 1-2 区 | **C 等** | RA-L(2区)/PR/TNNLS/T-ITS 等 |
| 附件1 增补（T-RO/IJRR/Science Robotics/TAC/Automatica…） | **B 等** | |
| EI 收录国际会议/期刊 | **E 等** | 保底线 |

署名要求：第一署名单位为本人所在院校 + 学生第一作者 + 导师署名；英文论文须 online（有 DOI）。

> ⚠️ CCF 第七版（2026-03）将 IJCAI 降为 B、ICLR 升为 A；学院认定适用版本请与学院确认。
> IROS 在 CCF 目录中长期为 **C 类**（ICRA 为 B 类），经 EI 收录口径满足 E 等。

## 测试与验证

项目包含完整的离线自动化测试（网络与 LLM 调用全部 mock，不消耗 token）：

```bash
pip install -r server/requirements.txt
bash scripts/verify.sh
```

一键脚本会依次运行：Python 语法检查、同步引擎单元测试、31 条数据契约校验、Flask 集成测试、
JS 语法检查、前端逻辑测试（Node 内置 test runner，无需 npm）、JSON 校验。测试覆盖跨时区换算、到期状态变化和同步失败处理。

手动分组运行：

```bash
python -m unittest discover -s tests -p 'test_*.py' -v   # 后端 + 数据 + 集成
node --test tests/js/*.test.js                           # 前端
```

CI：`.github/workflows/ci.yml` 在每次 push / PR 到 `main` 时自动跑全套校验；
`.github/workflows/sync.yml` 每日 09:00（北京时间）自动同步 DDL。

## 设计文档

架构、接口、数据流、数据契约、边界与异常场景、假设与待确认项见 **[DESIGN.md](DESIGN.md)**。

## 数据维护

- 手动修订：直接编辑 `data/venues.json`（字段说明见文件内注释风格：`ddl` 各键存 ISO8601 带时区偏移的时间，JS 自动换算北京时间并计算倒计时）
- 新增条目：复制一个同类条目改字段即可，页面自动纳入筛选与统计
- 撤销同步：`meta.syncLog` 保留最近 50 次变更记录

## 结构

```
venue-radar/
├── index.html            # 单页应用
├── assets/
│   ├── style.css         # 纸感手帐 × 现代简约样式
│   └── app.js            # 渲染/倒计时/筛选/更新逻辑
├── data/
│   └── venues.json       # 唯一数据源（31 条，人工核验于 2026-11-17）
├── server/
│   ├── app.py            # 可选 Flask 后端：静态托管 + POST /api/sync
│   ├── sync.py           # 同步引擎：CCFDDL + MiniMax 官网抽取
│   ├── .env.example      # 密钥配置模板（.env 不入库）
│   └── requirements.txt
├── tests/
│   ├── _helpers.py       # 测试辅助：按路径加载模块
│   ├── test_sync.py      # 同步引擎单元测试
│   ├── test_data.py      # 数据契约校验
│   ├── test_app.py       # Flask 集成测试
│   └── js/app.test.js    # 前端逻辑测试（Node test runner）
├── scripts/
│   └── verify.sh         # 一键校验脚本
├── DESIGN.md             # 设计文档
├── .github/workflows/
│   ├── sync.yml          # 每日自动同步
│   └── ci.yml            # push/PR 自动测试
```

## 免责

本工具仅用于个人科研管理。DDL、分级、分区信息均可能变动，投稿前务必以官网最新 CFP 与学院最新文件为准。
