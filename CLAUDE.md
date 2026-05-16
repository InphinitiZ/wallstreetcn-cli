# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

华尔街见闻 (Wallstreet CN) 7x24 快讯 CLI 工具 — 单文件 Python 命令行工具，从华尔街见闻抓取实时财经快讯，支持终端浏览和 curses 实时监控模式。

## Running

```bash
# 所有代码在 wallstreetcn_com/wscn.py，无外部依赖（仅 Python 标准库）
python wallstreetcn_com/wscn.py                    # 默认获取最新20条要闻
python wallstreetcn_com/wscn.py -c 美股 -n 50      # 指定频道和条数
python wallstreetcn_com/wscn.py --live              # curses 实时监控模式
python wallstreetcn_com/wscn.py --live --important  # 只看重要快讯
python wallstreetcn_com/wscn.py --id 3063705        # 按 ID 获取
python wallstreetcn_com/wscn.py -n 5 --json         # JSON 输出
```

无构建步骤、无测试框架、无 lint 配置。验证方式为直接运行并检查输出。

## Architecture

单文件 `wallstreetcn_com/wscn.py`，分为几个层次：

- **API 层**: `fetch_page()`, `fetch_by_ids()` — 调用 `api-one.wallstcn.com` 接口，用 `next_cursor` 分页
- **数据处理**: `parse_item()` — 将 API 原始数据转为结构化字典，合并 `content` + `content_more`（展开内容），提取图片、关联文章、财经日历数据
- **收集逻辑**: `collect_news()` — 按条数/时间范围/重要性过滤，循环翻页
- **终端输出**: `print_news()` — ANSI 彩色输出；`render_item_lines()` — 生成 (tag, text) 行列表供 curses 渲染
- **Live 监控**: `live_monitor()` — curses TUI，支持自动刷新、vim 键位导航、`/` 搜索、鼠标滚轮、日期分隔、底部触发加载历史

## Key Technical Details

- **CJK 宽度处理**: `display_width()` 和 `cjk_wrap()` 用 `unicodedata.east_asian_width` 计算中文双宽度字符，替代 `textwrap.wrap` 以防行溢出。`cjk_wrap` 会把 `\n` 当作强制断行（应用 `subsequent_indent`），调用方传含 `\n` 的文本是安全的——若产出的行嵌着 `\n`，`stdscr.addnstr` 会把它当真换行处理，撑出额外屏幕行并被后续 `display_lines` 覆盖（在 cls 项目踩过这个坑）
- **频道映射**: `CHANNEL_MAP` 将中文名（要闻/A股/美股/港股/外汇/商品/债券/科技）映射为 API channel 参数
- **重要性标记**: API 返回 `score` 字段：1=普通，2=重要（红色），3=非常重要（加粗红色）
- **财经日历**: `is_calendar=true` 的条目额外有 `wscn_ticker` 和 `calendar_key`，数据解读 URL 为 `wallstreetcn.com/data-analyse/{ticker}/{MacrodataSuffix}`
- **完整内容**: `content_text` 只含折叠前文本，需合并 `content`（HTML）+ `content_more`（展开 HTML）再 `html_to_text()` 才能获取完整内容
