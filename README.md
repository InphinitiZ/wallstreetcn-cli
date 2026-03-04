# 华尔街见闻 7x24 快讯 CLI 工具

从[华尔街见闻](https://wallstreetcn.com/live)抓取 7x24 快讯的命令行工具，支持终端浏览和实时监控模式。

**零依赖** — 仅使用 Python 标准库，无需安装任何第三方包。

## 功能特性

- 多频道支持：要闻 / A股 / 美股 / 港股 / 外汇 / 商品 / 债券 / 科技
- 按条数、时间范围、指定 ID 灵活查询
- 重要性分级显示（score 1/2/3 三级，对应页面普通/红色/加粗红色）
- 完整内容抓取（包含"展开"部分、配图、关联文章、财经日历数据解读链接）
- JSON 格式输出，方便二次处理
- **Live 实时监控模式** — 基于 curses 的终端 UI：
  - 每 15 秒自动刷新（可自定义），新消息自动置顶并标记 `★ NEW`
  - Vim 键位导航（j/k/gg/G）、上下键、PageUp/PageDown、鼠标滚轮
  - `/` 搜索 + `n`/`N` 跳转匹配
  - 滚到底部自动加载更多历史，顶部按上键立即刷新
  - 跨天日期分隔线，顶部实时时间显示
  - 支持 `--important` 只看重要快讯

## 快速开始

```bash
# 获取最新 20 条要闻（默认）
python wscn.py

# 获取最新 50 条美股快讯
python wscn.py -c 美股 -n 50

# 获取今天的港股快讯
python wscn.py -c 港股 --today

# 获取指定时间段
python wscn.py --start 2026-03-03 --end 2026-03-04

# 按 ID 获取特定快讯
python wscn.py --id 3063705 3063718

# JSON 格式输出
python wscn.py -n 10 --json

# 只看重要快讯
python wscn.py -n 20 --important

# 实时监控模式
python wscn.py --live

# 实时监控 + 只看重要 + 自定义刷新间隔
python wscn.py --live --important --interval 10
```

## 参数说明

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `-c, --channel` | 频道：要闻/A股/美股/港股/外汇/商品/债券/科技 | 要闻 |
| `-n, --count` | 获取条数 | 20 |
| `--start` | 开始时间（YYYY-MM-DD 或 YYYY-MM-DD HH:MM） | — |
| `--end` | 结束时间 | — |
| `--today` | 只获取今天的快讯 | — |
| `--id` | 按 ID 获取，支持多个 | — |
| `--important` | 只显示重要快讯（score > 1） | — |
| `--live` | 实时监控模式 | — |
| `--interval` | 监控模式刷新间隔秒数 | 15 |
| `--json` | JSON 格式输出 | — |

## 输出示例

### 终端模式

```
📡 华尔街见闻快讯 | 频道: 要闻 | 最新 5 条
────────────────────────────────────────
[14:32:05] 标普、道指转跌

[14:30:12] 🔴 美国2月ISM非制造业指数 56.1，预期 53.5，前值 53.8。
         📊 数据解读  https://wallstreetcn.com/data-analyse/US151138/DXY.OTC

[14:28:45] ‼️  据新华社，全国政协十四届四次会议开幕
         📷 https://wpimg-wscn.awtmt.com/xxx.png

[14:25:00] 美股开盘走高
         📎 美国"小非农"超预期回暖  https://wallstreetcn.com/articles/3766668
```

### JSON 模式

```json
[
  {
    "time": "14:32:05",
    "datetime": "2026-03-04 14:32:05",
    "content": "标普、道指转跌",
    "title": "",
    "id": 3063700,
    "uri": "https://wallstreetcn.com/livenews/3063700",
    "images": [],
    "score": 1,
    "article": null,
    "calendar": null
  }
]
```

## Live 监控模式快捷键

| 按键 | 功能 |
|------|------|
| `j` / `↓` | 向下滚动 |
| `k` / `↑` | 向上滚动（顶部时触发刷新） |
| `gg` | 回到顶部 |
| `G` | 跳到底部 |
| `PageUp` / `PageDown` | 翻页 |
| 鼠标滚轮 | 上下滚动 |
| `/` | 搜索 |
| `n` / `N` | 下一个 / 上一个匹配 |
| `ESC` | 清除搜索（无搜索时退出） |
| `q` | 退出 |

## API 说明

本工具使用华尔街见闻前端内部 API（无官方文档），通过抓包逆向获得：

- **列表接口**: `GET https://api-one.wallstcn.com/apiv1/content/lives?channel={channel}&client=pc&limit={limit}`
- **单条接口**: `GET https://api-one.wallstcn.com/apiv1/content/lives/{id}`
- **分页**: 首页用 `first_page=true`，翻页用 `cursor={next_cursor}`

### 关键返回字段

| 字段 | 说明 |
|------|------|
| `content` | 正文 HTML（折叠前） |
| `content_more` | 展开部分 HTML |
| `content_text` | 纯文本（仅含折叠前，不完整） |
| `score` | 重要性：1=普通，2=重要，3=非常重要 |
| `images` | 配图数组 |
| `article` | 关联深度文章 |
| `is_calendar` | 是否为财经日历数据 |
| `wscn_ticker` | 数据指标代码（如 US141123） |

## 环境要求

- Python 3.6+
- 支持 curses 的终端（macOS / Linux，Windows 需使用 WSL）

## License

MIT
