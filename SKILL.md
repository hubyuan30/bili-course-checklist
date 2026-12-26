---
name: bili-course-checklist
description: 把 B 站课程（BV 号或视频链接）整理成学习待办清单，可输出黑白打印版 PDF，也可输出可交互的单文件 HTML（点选打勾、自动记录完成日期、自绘日历改日期、总进度与章进度条及百分比、打勾随机弹英文夸赞、防误删备份与导出/导入）。当用户给出 B 站课程链接并要求生成待办表、学习计划、进度清单，或要求修改已有清单的列与格式时使用。
---

# B 站网课待办清单（PDF / HTML）

把一门 B 站课程变成一张能打印、能打勾的进度表。核心是三件事：**数据只来自 B 站接口**、**分章合理**、**排版规整（不跨页错位）**。

## 输入与输出

**输入**

| 项 | 说明 |
|---|---|
| 必须 | 一个 B 站视频链接或 BV 号（合集里的单集也可以，会自动取整个合集） |
| 可选 | 要 PDF、要 HTML，或两者都要（默认两者都出） |
| 可选 | 章节划分偏好、是否略去某些分P（如推广、插曲、结语） |
| 可选 | 输出文件名（默认 `科目-老师-网课清单`；实际输出自动带版本后缀，如 `科目-老师-网课清单-v1.html`，每次生成自动递增，不覆盖旧版本） |

**输出**

| 文件 | 形态 | 说明 |
|---|---|---|
| `科目-老师-网课清单-vN.pdf` | A4 打印版 | 六列表格，纯黑白，「完成」「完成时间」留空手写 |
| `科目-老师-网课清单-vN.html` | 单文件网页 | 同样六列，可点选打勾，勾上自动写入当天日期，日历图标可改日期，顶部总进度（含「还剩 X 小时 Y 分」）+ 每章进度条及百分比，左侧方块视图（每讲一块、可点击跳转），打勾居中弹英文夸赞，数据存本地浏览器；清空记录前自动备份，可一键恢复，也可导出/导入备份文件；「标红模式」可把不用看的课标红划掉并从统计中剔除 |

文件名里的 `-vN` 是版本后缀：生成时扫描输出目录里已有的 `-v数字` 文件，自动取最大号 +1，旧版本保留不覆盖。

两者共用同一份课程数据（`checklist_data.py` 里的 `CONFIG` 与 `CHAPTERS`），改一处即可同时更新。

## 输出规格（最新版，务必照此）

表格六列，顺序固定：

| 编号 | 课程内容 | 时长 | 本章累计（到本节上完） | 完成 | 完成时间 |
|---|---|---|---|---|---|
| 3 | 本征半导体、杂质半导体 | 38 min | 38 min |  |  |

- **编号**：全课连续 1…N
- **课程内容**：原视频分P标题（可去【】序号、可修错别字，需在回复中说明）
- **时长**：**只到分钟、英文单位**（向下取整，与本章累计同口径）：`38 min`、`1 h 24 min`，不显示秒
- **本章累计**：本章第一节到本节上完的累计时长，英文单位、只到分钟：`38 min`、`1 h 34 min`
- **完成**：PDF 留空白格子手写打勾；HTML 是可点的方框
- **完成时间**：PDF 留空手写；HTML 只记日期 `YYYY-MM-DD`，勾选时自动写入当天，取消勾选即清空；每行右侧有自绘日历图标，可点开自绘日历改日期

样式（PDF）：

- 纯黑白：白底、纯黑字、内网格 0.5pt `#333333`、外框 1pt 黑
- 章标题行：跨列合并、加粗、字号 13.5、下方 1pt 黑线，文案 `第X章　名称　共 N 讲 · X 小时 Y 分`
- 页头：标题（19–20pt 加粗居中）+ 副标题（`UP主：xxx｜副标题（共 N 讲，总时长 X 小时 Y 分）`）+ 使用说明一行
- 每页重复表头；章标题不允许单独落在页面最底部
- A4，左右 0.7in，上 0.65in，下 0.6in

样式（HTML）：

- 正文黑白，只用一个深墨绿 `#2a6249` 做强调：进度数字、进度条、勾选框对勾、完成日期文字、有进度的章计数与章进度条
- 打印时强调色自动转黑，保持纸面纯黑白
- 顶部一条工具条：`已学 X / N 讲 · 已学时长 / 总时长 · 还剩 X 小时 Y 分`（剩余时长 = 未标红总时长 − 已学时长，实时更新）、进度条 + 百分比、`打印 / 存为 PDF`、`清空记录`、`导出备份`、`导入备份`（有备份时显示「恢复上次记录」）；下滑后吸顶悬浮（position:sticky，吸附时加阴影）；打印时整条隐藏
- 每个章标题行：章名 + `共 N 讲 · X 小时 Y 分` + 章进度条（flex 撑满中间）+ 右侧 `已勾 / 总数` + 章百分比
- 完成日期列末尾是内嵌 SVG 日历图标，点开**自己画的日历弹层**（切月、今天、清除日期、点空白/Esc 关闭），不使用 `<input type="date">`
- 每次打勾在屏幕正中弹出英文夸赞大字（`GOOD! / GREAT! / AMAZING! / EXCELLENT! / UNBELIEVABLE!`），每次从其余词里等概率随机选，保证不与上一次相同；带弹跳、白色描边和四散星星，约 1.3 秒消失，无声音；取消勾选不弹
- 勾选记录存 `localStorage`，key 为 `checklist:<BV号>`；旧版存的 `YYYY-MM-DD HH:MM` 也能兼容显示（只取前 10 位日期）
- 防误删：点「清空记录」确认后，旧进度先存入 `checklist:<BV号>:backup`，工具条出现「恢复上次记录」按钮，点一下还原；「导出备份」下载 `科目-老师-进度备份-YYYY-MM-DD.json`，「导入备份」选择该文件即可恢复（换浏览器/电脑也能用）
- 标红模式：工具条「标红模式：开/关」按钮（开时红字红框）；开启后每行最右侧（完成时间列右端）出现淡红方框 X，点击变深红、整行画黑色横线划掉（再点取消）；已打勾的课不显示 X、不能标红；标红的课不计入总/章讲数、时长、进度条、百分比与「本章累计」，并禁用打勾和日历；状态存 `state[i] = {skip:true}`，重置备份/导出导入一并生效；打印时 X 按钮隐藏、横线保留
- 左侧方块视图：窗口宽度 ≥1160px 时显示，紧贴主界面左侧 14px 而非屏幕最左（`position:fixed; right:calc(50vw + 444px); top:40px`，宽度 `min(200px, calc(50vw - 452px))`、最小 132px，高度超限可滚动）；每讲一个 13px、圆角 3px 的小方块按章分组（章名只显示短名，如「第1章」）；未学白、已学深墨绿、标红浅红带红线，随勾选/标红实时变化；悬停显示「第N讲 标题 · 时长」，点击平滑跳到对应课程行并高亮 1.2 秒（偏移吸顶工具条高度）；窄屏（≤1159px）和打印时自动隐藏

## 执行流程

### 1. 取数据

从链接里取 BV 号，然后：

```
GET https://api.bilibili.com/x/web-interface/view?bvid={BV}
Header: User-Agent: Mozilla/5.0 ... ; Referer: https://www.bilibili.com/
```

- `data.pages[]` 给 `part`（标题）与 `duration`（秒）
- `data.duration` 是整段总秒数，用于校验
- 若 `data.ugc_season` 存在：说明这是合集里的单集，**必须改用** `data.ugc_season.sections[].episodes[]`（字段 `title` / `arc.duration` / `bvid`），否则只能拿到 1 集

### 2. 校验时长

待收录的每节秒数求和，与 `data.duration` 对比：

- 全收：两者必须相等
- 略去非教学分P：`总和 + 被略去分P秒数 = data.duration`

对不上说明有漏或重复，不要直接出文件。

### 3. 分章

B 站课程基本没有官方章节，按分P标题归纳到教材/知识结构：

- 章节名用教材口径：`第1章　常用半导体器件`（章号与名称之间一个全角空格）
- 原视频标题里的 `§1.1` 这类小节号照原样保留，不重新编号
- 原视频跳号（如只有 §4 直接到 §6）就照抄，并在页脚备注说明
- 一门课里套两门课（如傅里叶 + 拉普拉斯，各自有第1章）时只分两个大章，用 `第一章 / 第二章`
- 开场说明、结束语可归一个「课程说明（预备）」或直接略去

### 4. 生成文件

数据写进 `checklist_data.py`（`CONFIG` + `CHAPTERS`），再分别跑两个模板：

- `python make_todo_pdf.py` → PDF
- `python make_todo_html.py` → HTML

### 5. 自检（必做）

不要只看脚本没报错，生成后重新读文件核验：

- PDF 页数是否合理（约 25 行/页）；每页条目数相加 = N
- **每页最后一行不是章标题**（用 PyMuPDF 取每页文本最后一行判断）
- 累计列最后一节 = 该章总时长（分钟口径一致）
- HTML 用 Playwright 打开：勾 3 讲看总进度与章进度条是否联动、弹字是否出现且相邻两次不同、取消 1 讲看日期是否清空、点日历图标选日期是否写入、`page.pdf()` 看打印页数与表头重复
- 目视抽查首页、跨页页、末页

## 数据规则

- 标题、时长、UP 主全部来自接口，**不编造、不估算**
- 略去非教学分P（推广、插曲、结语）时，页脚写明略去了什么、多少秒
- 原视频标题有错别字可以修正（如「开发电路」→「运算电路」），但要说明改了什么
- 章节划分是归纳结果，页脚注明「原视频未提供官方章节」

## 生成 PDF（代码模板）

```python
# -*- coding: utf-8 -*-
"""课程数据 -> A4 黑白待办清单 PDF"""
import os
from reportlab.lib.pagesizes import A4
from reportlab.lib.units import inch
from reportlab.lib.colors import HexColor
from reportlab.lib.styles import ParagraphStyle
from reportlab.lib.enums import TA_CENTER, TA_LEFT
from reportlab.pdfbase import pdfmetrics
from reportlab.pdfbase.ttfonts import TTFont
from reportlab.platypus import (SimpleDocTemplate, Paragraph, Spacer, Table,
                                TableStyle, PageBreak)

from checklist_data import CONFIG, CHAPTERS


def _reg(name, paths):
    for p in paths:
        if os.path.exists(p):
            try:
                pdfmetrics.registerFont(TTFont(name, p, subfontIndex=0))
                return True
            except Exception:
                try:
                    pdfmetrics.registerFont(TTFont(name, p))
                    return True
                except Exception:
                    continue
    return False


def register_cjk_font():
    ok = _reg("CJKFont", ["C:/Windows/Fonts/msyh.ttc",
                          "C:/Windows/Fonts/simsun.ttc",
                          "C:/Windows/Fonts/msyh.ttf"])
    bold_ok = _reg("CJKFont-Bold", ["C:/Windows/Fonts/msyhbd.ttc",
                                    "C:/Windows/Fonts/simhei.ttf"])
    if ok and bold_ok:
        pdfmetrics.registerFontFamily("CJKFont", normal="CJKFont",
                                      bold="CJKFont-Bold",
                                      italic="CJKFont",
                                      boldItalic="CJKFont-Bold")
    elif ok:
        pdfmetrics.registerFontFamily("CJKFont", normal="CJKFont",
                                      bold="CJKFont", italic="CJKFont",
                                      boldItalic="CJKFont")
    return "CJKFont" if ok else None


CJK = register_cjk_font()
CJK_BOLD = "CJKFont-Bold" if "CJKFont-Bold" in pdfmetrics.getRegisteredFontNames() else CJK

title_s = ParagraphStyle('title', fontName=CJK_BOLD, fontSize=19, leading=26,
                         textColor=HexColor('#000000'), alignment=TA_CENTER,
                         spaceAfter=6, wordWrap='CJK')
sub_s = ParagraphStyle('sub', fontName=CJK, fontSize=11, leading=16,
                       textColor=HexColor('#000000'), alignment=TA_CENTER,
                       spaceAfter=2, wordWrap='CJK')
foot_s = ParagraphStyle('foot', fontName=CJK, fontSize=9, leading=14,
                        textColor=HexColor('#000000'), alignment=TA_LEFT,
                        wordWrap='CJK')
cell_s = ParagraphStyle('cell', fontName=CJK, fontSize=10.5, leading=15,
                        textColor=HexColor('#000000'), alignment=TA_LEFT,
                        wordWrap='CJK')
num_s = ParagraphStyle('num', fontName=CJK, fontSize=10.5, leading=15,
                       textColor=HexColor('#000000'), alignment=TA_CENTER,
                       wordWrap='CJK')
ch_s = ParagraphStyle('ch', fontName=CJK_BOLD, fontSize=13.5, leading=19,
                      textColor=HexColor('#000000'), alignment=TA_LEFT,
                      wordWrap='CJK')
meta_s = ParagraphStyle('meta', fontName=CJK, fontSize=10, leading=16,
                        textColor=HexColor('#000000'), alignment=TA_CENTER,
                        spaceAfter=2, wordWrap='CJK')
head_s = ParagraphStyle('head', fontName=CJK_BOLD, fontSize=9.5, leading=13,
                        textColor=HexColor('#000000'), alignment=TA_CENTER,
                        wordWrap='CJK')


def fmt_dur(sec):
    m, s = divmod(int(sec), 60)
    return "%d:%02d" % (m, s)


def fmt_sum(sec):
    total_min = int(sec) // 60
    h, m = divmod(total_min, 60)
    return ("%d 小时 %d 分" % (h, m)) if h else ("%d 分钟" % m)


def fmt_cum(sec):
    total_min = int(sec) // 60
    h, m = divmod(total_min, 60)
    return ("%d h %d min" % (h, m)) if h else ("%d min" % m)


col_widths = [0.5 * inch, 2.95 * inch, 0.6 * inch, 1.32 * inch,
              0.5 * inch, 0.93 * inch]          # 合计 6.80in <= 版心 6.87in

TOTAL_N = sum(len(items) for _, items in CHAPTERS)
TOTAL_SEC = sum(sec for _, items in CHAPTERS for _, sec in items)

HEADER = ["编号", "课程内容", "时长", "本章累计<br/>（到本节上完）", "完成", "完成时间"]

prefix = [
    Spacer(1, 8),
    Paragraph(CONFIG["title"], title_s),
    Paragraph("UP主：%s%s（共 %d 讲，总时长 %s）"
              % (CONFIG["up"],
                 ("｜" + CONFIG["subtitle"]) if CONFIG.get("subtitle") else "",
                 TOTAL_N, fmt_sum(TOTAL_SEC)), meta_s),
    Paragraph("使用说明：“本章累计”为该节上完后本章累计已学时长，便于估算章节进度。", sub_s),
    Spacer(1, 10),
]

PAD_TB, PAD_LR = 6, 7


def row_style(span_rows):
    cs = [
        ('FONTNAME', (0, 0), (-1, -1), CJK),
        ('VALIGN', (0, 0), (-1, -1), 'MIDDLE'),
        ('ALIGN', (0, 0), (0, -1), 'CENTER'),
        ('ALIGN', (2, 0), (2, -1), 'CENTER'),
        ('ALIGN', (3, 0), (3, -1), 'CENTER'),
        ('ALIGN', (4, 0), (4, -1), 'CENTER'),
        ('ALIGN', (5, 0), (5, -1), 'CENTER'),
        ('TOPPADDING', (0, 0), (-1, -1), PAD_TB),
        ('BOTTOMPADDING', (0, 0), (-1, -1), PAD_TB),
        ('LEFTPADDING', (0, 0), (-1, -1), PAD_LR),
        ('RIGHTPADDING', (0, 0), (-1, -1), PAD_LR),
        ('BACKGROUND', (0, 0), (-1, -1), HexColor('#ffffff')),
        ('GRID', (0, 0), (-1, -1), 0.5, HexColor('#333333')),
        ('BOX', (0, 0), (-1, -1), 1, HexColor('#000000')),
        ('TOPPADDING', (0, 0), (-1, 0), 7),
        ('BOTTOMPADDING', (0, 0), (-1, 0), 7),
    ]
    for r in span_rows:
        cs += [('SPAN', (0, r), (-1, r)),
               ('TOPPADDING', (0, r), (-1, r), 9),
               ('BOTTOMPADDING', (0, r), (-1, r), 9),
               ('LINEBELOW', (0, r), (-1, r), 1, HexColor('#000000'))]
    return TableStyle(cs)


all_rows = []
seq = 1
for ch_title, items in CHAPTERS:
    ch_sec = sum(sec for _, sec in items)
    all_rows.append(([Paragraph("<b>%s</b>　共 %d 讲 · %s"
                                % (ch_title, len(items), fmt_sum(ch_sec)), ch_s),
                      "", "", "", "", ""], True))
    cum = 0
    for name, sec in items:
        cum += sec
        all_rows.append(([Paragraph(str(seq), num_s),
                          Paragraph(name, cell_s),
                          Paragraph(fmt_dur(sec), num_s),
                          Paragraph(fmt_cum(cum), num_s),
                          Paragraph("", cell_s),
                          Paragraph("", cell_s)], False))
        seq += 1

TABLE_W = sum(col_widths)
PAGE_H = A4[1] - 0.65 * inch - 0.6 * inch

prefix_h = sum((f.height if isinstance(f, Spacer) else f.wrap(TABLE_W, PAGE_H)[1])
               + getattr(f, 'getSpaceAfter', lambda: 0)() for f in prefix)


def make_page_table(page_rows):
    cells = [[Paragraph(h, head_s) for h in HEADER]] + [r[0] for r in page_rows]
    spans = [i + 1 for i, r in enumerate(page_rows) if r[1]]
    t = Table(cells, colWidths=col_widths, repeatRows=0)
    t.setStyle(row_style(spans))
    return t


pages, idx, first_page = [], 0, True
while idx < len(all_rows):
    limit = PAGE_H - (prefix_h if first_page else 0) - 2
    take = 0
    while idx + take < len(all_rows):
        if make_page_table(all_rows[idx:idx + take + 1]).wrap(TABLE_W, 10 ** 6)[1] <= limit:
            take += 1
        else:
            break
    if take == 0:
        take = 1
    if idx + take < len(all_rows) and all_rows[idx + take - 1][1] and take > 1:
        take -= 1
    pages.append(all_rows[idx:idx + take])
    idx += take
    first_page = False

story = list(prefix)
for pi, page_rows in enumerate(pages):
    story.append(make_page_table(page_rows))
    if pi < len(pages) - 1:
        story.append(PageBreak())

story.append(Spacer(1, 10))
story.append(Paragraph(CONFIG["note"], foot_s))

out = os.path.join(os.path.dirname(os.path.abspath(__file__)),
                   CONFIG["stem"] + ".pdf")
doc = SimpleDocTemplate(out, pagesize=A4,
                        leftMargin=0.7 * inch, rightMargin=0.7 * inch,
                        topMargin=0.65 * inch, bottomMargin=0.6 * inch,
                        title=CONFIG["title"])
doc.build(story)
print("PDF_OK:", out)
print("TOTAL:", TOTAL_N, "讲", TOTAL_SEC, "秒 =", fmt_sum(TOTAL_SEC))
```

## 生成 HTML（代码模板）

```python
# -*- coding: utf-8 -*-
"""把课程数据渲染成单文件 HTML 待办清单（可点选、自动保存、可直接打印）

用法：同目录放 checklist_data.py（提供 CONFIG 与 CHAPTERS），然后
    python make_todo_html.py
"""
import os
import html as html_lib

from checklist_data import CONFIG, CHAPTERS

TOTAL_N = sum(len(items) for _, items in CHAPTERS)
TOTAL_SEC = sum(sec for _, items in CHAPTERS for _, sec in items)

CAL_SVG = (
    '<button type="button" class="cal-btn" aria-label="选择完成日期" title="选择日期">'
    '<svg viewBox="0 0 16 16" width="14" height="14" aria-hidden="true">'
    '<rect x="1.6" y="2.8" width="12.8" height="11.2" rx="1.6" fill="none" stroke="currentColor" stroke-width="1.3"/>'
    '<path d="M1.6 6.1h12.8" stroke="currentColor" stroke-width="1.2"/>'
    '<path d="M5 1.4v2.6M11 1.4v2.6" stroke="currentColor" stroke-width="1.3" stroke-linecap="round"/>'
    '<rect x="4.2" y="8" width="1.9" height="1.9" fill="currentColor"/>'
    '<rect x="7.05" y="8" width="1.9" height="1.9" fill="currentColor"/>'
    '<rect x="9.9" y="8" width="1.9" height="1.9" fill="currentColor"/>'
    '<rect x="4.2" y="10.7" width="1.9" height="1.9" fill="currentColor"/>'
    '</svg></button>'
)


def fmt_dur(sec):
    """单节时长：只到分钟（与「本章累计」同口径，向下取整）"""
    total_min = int(sec) // 60
    h, m = divmod(total_min, 60)
    return ("%d h %d min" % (h, m)) if h else ("%d min" % m)


def fmt_sum(sec):
    total_min = int(sec) // 60
    h, m = divmod(total_min, 60)
    return ("%d 小时 %d 分" % (h, m)) if h else ("%d 分钟" % m)


def fmt_cum(sec):
    return fmt_dur(sec)


CSS = """
:root{
  --ink:#111; --ink-2:#555; --line:#b9b9b9; --line-strong:#111; --paper:#fff;
  --accent:#2a6249;
}
*{box-sizing:border-box}
html,body{margin:0;padding:0}
body{
  background:#efefed;
  color:var(--ink);
  font-family:"Microsoft YaHei","PingFang SC","Hiragino Sans GB",system-ui,sans-serif;
  font-size:13px;
  line-height:1.5;
  -webkit-font-smoothing:antialiased;
  padding:28px 14px 60px;
}
.sheet{
  width:860px; max-width:100%; margin:0 auto; background:var(--paper);
  padding:44px 52px 40px; box-shadow:0 1px 2px rgba(0,0,0,.08),0 12px 32px rgba(0,0,0,.06);
}
.head{text-align:center;margin-bottom:22px}
h1{margin:0 0 8px;font-size:22px;line-height:1.35;font-weight:700;letter-spacing:.2px}
.meta{margin:0;font-size:12.5px;color:var(--ink-2)}
.hint{margin:8px 0 0;font-size:12px;color:#888}
.rule{height:2px;background:var(--ink);margin:18px 0 0}

.bar-wrap{
  position:sticky;top:0;z-index:30;
  display:flex;align-items:center;gap:14px;flex-wrap:wrap;
  margin:16px 0 14px;padding:10px 12px;border:1px solid #e2e2e2;background:#fafafa;
  transition:box-shadow .15s ease;
}
.bar-wrap.stuck{background:#fff;border-color:#d6d6d6;box-shadow:0 6px 18px rgba(0,0,0,.12)}
.stat{font-size:12.5px;color:var(--ink);white-space:nowrap}
.stat b{font-weight:700;color:var(--accent)}
.track{flex:1 1 160px;height:6px;background:#e3e3e3;position:relative;min-width:120px}
.fill{position:absolute;left:0;top:0;bottom:0;width:0;background:var(--accent);transition:width .18s ease}
.acts{display:flex;gap:8px;flex-wrap:wrap;justify-content:flex-end}
button{
  font:inherit;font-size:12px;padding:5px 12px;border:1px solid var(--ink);
  background:var(--ink);color:#fff;cursor:pointer;border-radius:2px;
}
button.ghost{background:#fff;color:var(--ink)}
button:hover{opacity:.85}

table{width:100%;border-collapse:collapse;margin-top:4px;font-variant-numeric:tabular-nums}
col.c-no{width:5%}
col.c-name{width:46%}
col.c-time{width:10%}
col.c-cum{width:16%}
col.c-chk{width:7%}
col.c-doneat{width:16%}
th{
  font-size:12px;font-weight:700;padding:9px 5px;border:1px solid var(--line-strong);
  background:#fff;line-height:1.35;
}
td{border:1px solid var(--line);padding:7px 8px;vertical-align:middle}
td.c-no,td.c-time,td.c-cum,td.c-chk,td.c-doneat{text-align:center}
td.c-time,td.c-cum{white-space:nowrap}
tbody tr.item:hover{background:#f7f7f7}

tr.ch td{
  border-top:1.6px solid var(--line-strong);border-bottom:1px solid var(--line-strong);
  padding:10px 8px;font-weight:700;font-size:13.5px;
}
.ch-row{display:flex;align-items:center;gap:10px;width:100%}
.ch-name{white-space:nowrap}
.ch-meta{font-weight:400;color:var(--ink-2);font-size:12px;white-space:nowrap}
.ch-bar{flex:1 1 auto;min-width:60px;height:5px;background:#e6e6e6;position:relative}
.ch-fill{position:absolute;left:0;top:0;bottom:0;width:0;background:var(--accent);transition:width .18s ease}
.ch-prog{flex:0 0 auto;font-weight:400;font-size:11.5px;color:#8a8a8a;letter-spacing:.3px;min-width:38px;text-align:right}
.ch-prog.has{color:var(--accent)}
.ch-pct{flex:0 0 auto;font-weight:700;font-size:11.5px;color:var(--accent);letter-spacing:.2px;min-width:34px;text-align:right;font-variant-numeric:tabular-nums}
.pct{font-size:12.5px;font-weight:700;color:var(--accent);min-width:36px;text-align:right;font-variant-numeric:tabular-nums;white-space:nowrap}

/* 左侧方块视图 */
.block-nav{
  position:fixed;right:calc(50vw + 444px);top:40px;width:min(200px,calc(50vw - 452px));min-width:132px;
  max-height:calc(100vh - 56px);overflow-y:auto;box-sizing:border-box;
  background:var(--paper);border:1px solid #ddd;padding:10px 9px 8px;
  z-index:20;box-shadow:0 2px 8px rgba(0,0,0,.07);
}
.bn-title{font-size:12px;font-weight:700;color:var(--ink);margin-bottom:6px}
.bn-legend{display:flex;align-items:center;gap:4px;font-size:10.5px;color:#888;margin-bottom:8px;white-space:nowrap}
.bn-legend .bn-sq{cursor:default;pointer-events:none}
.bn-ch{margin-bottom:8px}
.bn-ch-name{font-size:10.5px;color:var(--ink-2);margin-bottom:4px;font-weight:700;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.bn-grid{display:flex;flex-wrap:wrap;gap:3px}
.bn-sq{
  display:inline-block;width:13px;height:13px;border:1px solid #cfcfcf;background:#fff;
  padding:0;border-radius:3px;cursor:pointer;position:relative;vertical-align:middle;
}
.bn-sq:hover{border-color:var(--accent);box-shadow:0 0 0 1px var(--accent)}
.bn-sq.done{background:var(--accent);border-color:var(--accent)}
.bn-sq.skip{background:#f7dede;border-color:#dfb3b3}
.bn-sq.skip::after{content:"";position:absolute;left:1px;right:1px;top:50%;height:1px;background:#b3261e}
tr.item.flash td{background:#fff3c4}
@media (max-width:1159px){.block-nav{display:none}}

tr.done .c-name,tr.done .c-time,tr.done .c-cum,tr.done .c-no{color:#adadad}

.done-at{font-size:12px;color:var(--accent);font-variant-numeric:tabular-nums;letter-spacing:.2px}
td.c-doneat{white-space:nowrap;position:relative}
.cal-btn{
  background:transparent;border:0;padding:2px;margin-left:4px;color:#9b9b9b;
  cursor:pointer;vertical-align:middle;line-height:0;border-radius:2px;
}
.cal-btn:hover{color:var(--accent);background:#f1f1f1}
.cal-btn:focus-visible{outline:1px dashed #999;outline-offset:1px}

/* 标红模式：不用看的课 */
.skip-btn{
  display:none;align-items:center;justify-content:center;position:absolute;z-index:2;
  right:4px;top:50%;transform:translateY(-50%);
  width:18px;height:18px;margin:0;padding:0;
  border:1.5px solid #e6a3a3;background:#fff;color:#e6a3a3;
  cursor:pointer;border-radius:2px;line-height:1;
}
.skip-btn:hover{background:#fdf4f4}
.skip-btn svg{display:block}
body.mark-mode tr.item:not(.done) .skip-btn{display:inline-flex}
tr.item.skip .skip-btn{border-color:#b3261e;color:#b3261e;background:#fdecec}
tr.item.skip .cal-btn{display:none}
tr.item.skip td{position:relative;color:#a9a9a9}
tr.item.skip td::after{
  content:"";position:absolute;left:0;right:0;top:50%;height:1.6px;
  background:#111;transform:translateY(-50%);pointer-events:none;
}
tr.item.skip input[type=checkbox]{opacity:.35;cursor:not-allowed}
input[type=checkbox]:disabled{pointer-events:none}

/* 自绘日历弹层 */
.cal-pop{
  position:absolute;z-index:60;width:236px;background:#fff;
  border:1px solid var(--line-strong);box-shadow:0 8px 24px rgba(0,0,0,.16);
  padding:10px 10px 8px;user-select:none;
  font-family:inherit;color:var(--ink);
}
.cal-pop[hidden]{display:none}
.cal-head{display:flex;align-items:center;justify-content:space-between;margin-bottom:6px}
.cal-title{font-size:12.5px;font-weight:700;letter-spacing:.3px}
.cal-nav{
  background:#fff;border:1px solid #d8d8d8;color:var(--ink);width:24px;height:24px;
  padding:0;border-radius:2px;font-size:13px;line-height:1;cursor:pointer;
}
.cal-nav:hover{border-color:var(--accent);color:var(--accent)}
.cal-grid{display:grid;grid-template-columns:repeat(7,1fr);gap:2px}
.cal-wd{font-size:10.5px;color:#888;text-align:center;padding:3px 0}
.cal-day{
  border:0;background:transparent;color:var(--ink);font:inherit;font-size:12px;
  height:28px;padding:0;cursor:pointer;border-radius:2px;font-variant-numeric:tabular-nums;
}
.cal-day:hover{background:#f0f2f1}
.cal-day.other{color:#c4c4c4}
.cal-day.today{box-shadow:inset 0 0 0 1px var(--accent)}
.cal-day.sel{background:var(--accent);color:#fff;font-weight:700}
.cal-foot{display:flex;justify-content:space-between;align-items:center;margin-top:6px;padding-top:6px;border-top:1px solid #ececec}
.cal-foot button{background:#fff;border:1px solid #d8d8d8;color:#555;font-size:11px;padding:3px 8px;border-radius:2px;cursor:pointer}
.cal-foot button:hover{border-color:var(--accent);color:var(--accent)}

/* 打勾庆祝（参考消除类游戏的居中弹字） */
.cheer{
  position:fixed;inset:0;z-index:100;display:flex;align-items:center;justify-content:center;
  pointer-events:none;overflow:hidden;
}
.cheer-word{
  position:relative;font-family:"Arial Black","Arial Rounded MT Bold",Impact,"Microsoft YaHei",sans-serif;
  font-weight:900;font-style:italic;letter-spacing:1px;line-height:1;white-space:nowrap;
  font-size:clamp(54px,11vw,112px);
  color:var(--c,#ffb02e);
  -webkit-text-stroke:7px #fff;
  paint-order:stroke fill;
  filter:drop-shadow(0 6px 0 rgba(0,0,0,.22)) drop-shadow(0 10px 18px rgba(0,0,0,.16));
  animation:cheerPop 1.15s cubic-bezier(.2,.8,.3,1) both;
}
.cheer-spark{
  position:absolute;left:50%;top:50%;width:12px;height:12px;margin:-6px 0 0 -6px;
  background:var(--sc,#ffd23f);border-radius:50%;opacity:0;
  clip-path:polygon(50% 0,62% 38%,100% 50%,62% 62%,50% 100%,38% 62%,0 50%,38% 38%);
  animation:sparkFly .85s ease-out both;
}
@keyframes cheerPop{
  0%{transform:scale(.15) rotate(-18deg);opacity:0}
  38%{transform:scale(1.28) rotate(-5deg);opacity:1}
  55%{transform:scale(.94) rotate(-4deg)}
  70%{transform:scale(1.06) rotate(-4deg);opacity:1}
  84%{transform:scale(1) rotate(-4deg);opacity:1}
  100%{transform:scale(1.12) rotate(-4deg) translateY(-14px);opacity:0}
}
@keyframes sparkFly{
  0%{opacity:0;transform:translate(0,0) scale(.3) rotate(0)}
  25%{opacity:1}
  100%{opacity:0;transform:translate(var(--tx),var(--ty)) scale(1) rotate(140deg)}
}

input[type=checkbox]{
  appearance:none;-webkit-appearance:none;width:15px;height:15px;margin:0;
  border:1.4px solid var(--ink);background:#fff;cursor:pointer;position:relative;vertical-align:middle;
  transition:border-color .12s ease;
}
input[type=checkbox]:hover{border-color:var(--accent)}
input[type=checkbox]:checked{border-color:var(--accent)}
input[type=checkbox]:checked::after{
  content:"";position:absolute;left:4px;top:1px;width:4px;height:8px;
  border:solid var(--accent);border-width:0 1.6px 1.6px 0;transform:rotate(42deg);
}

.foot{margin:16px 0 0;font-size:11px;line-height:1.7;color:#777}

@media (max-width:720px){
  body{padding:12px 0 40px}
  .sheet{padding:24px 16px}
  h1{font-size:18px}
  table{font-size:12px}
  td{padding:6px 5px}
  .ch-row{flex-wrap:wrap;gap:4px 8px}
  .ch-name,.ch-meta{white-space:normal}
  .ch-meta{margin-left:0}
  .ch-bar{flex:1 1 100%;min-width:0}
  .ch-prog{min-width:0;text-align:left}
}

@media print{
  @page{size:A4 portrait;margin:14mm 12mm}
  :root{--accent:#111}
  body{background:#fff;padding:0;font-size:10.5pt}
  .sheet{width:auto;max-width:none;margin:0;padding:0;box-shadow:none}
  .no-print{display:none !important}
  h1{font-size:16pt}
  table{font-size:9.5pt}
  th{padding:6px 4px}
  td{padding:4.5px 5px}
  tbody tr{break-inside:avoid;page-break-inside:avoid}
  tr.ch{break-after:avoid;page-break-after:avoid}
  thead{display:table-header-group}
  tr.ch td{padding:7px 5px}
  .foot{margin-top:10px}
  input:focus{outline:none}
  .cal-btn,.cal-pop,.cheer,.skip-btn{display:none !important}
  tr.item.skip td::after{-webkit-print-color-adjust:exact;print-color-adjust:exact}
  .ch-bar,.ch-fill{-webkit-print-color-adjust:exact;print-color-adjust:exact}
  .ch-bar{background:#e6e6e6}
}
"""

JS = """
(function(){
  var KEY = 'checklist:' + CONFIG_ID;
  var rows = Array.prototype.slice.call(document.querySelectorAll('tr.item'));
  var totalN = rows.length;
  var totalSec = rows.reduce(function(a, r){ return a + parseInt(r.dataset.sec, 10); }, 0);
  var statEl = document.getElementById('stat');
  var fillEl = document.getElementById('fill');
  var chEls = {};
  var chFillEls = {};
  var chPctEls = {};
  var chMetaEls = {};
  var bnSqEls = {};

  function fmtSum(sec){
    var m = Math.floor(sec / 60), h = Math.floor(m / 60), mm = m % 60;
    return h ? (h + ' 小时 ' + mm + ' 分') : (mm + ' 分钟');
  }

  function load(){
    try { return JSON.parse(localStorage.getItem(KEY) || '{}'); }
    catch(e){ return {}; }
  }
  function save(s){
    try { localStorage.setItem(KEY, JSON.stringify(s)); } catch(e){}
  }
  function pad(n){ return n < 10 ? '0' + n : '' + n; }
  function nowStr(){
    var d = new Date();
    return d.getFullYear() + '-' + pad(d.getMonth() + 1) + '-' + pad(d.getDate());
  }

  var state = load();

  function fmtCum(sec){
    var m = Math.floor(sec / 60), h = Math.floor(m / 60), mm = m % 60;
    return h ? (h + ' h ' + mm + ' min') : (mm + ' min');
  }

  /* ---------- 左侧方块视图：每讲一个方块，点击跳到对应行 ---------- */
  function buildBlockNav(){
    var body = document.getElementById('bnBody');
    if (!body) return;
    var curGrid = null, idx = 0;
    Array.prototype.forEach.call(document.querySelectorAll('table tr'), function(tr){
      if (tr.classList.contains('ch')){
        var full = ((tr.querySelector('.ch-name') || {}).textContent || '').trim();
        var shortName = full.split(/[\\u3000\\s]/)[0] || full;
        var box = document.createElement('div');
        box.className = 'bn-ch';
        var hd = document.createElement('div');
        hd.className = 'bn-ch-name';
        hd.textContent = shortName;
        hd.title = full;
        box.appendChild(hd);
        curGrid = document.createElement('div');
        curGrid.className = 'bn-grid';
        box.appendChild(curGrid);
        body.appendChild(box);
      } else if (tr.classList.contains('item')){
        var i = idx++;
        var no = ((tr.querySelector('.c-no') || {}).textContent || '').trim();
        var name = ((tr.querySelector('.c-name') || {}).textContent || '').trim();
        var dur = ((tr.querySelector('.c-time') || {}).textContent || '').trim();
        var sq = document.createElement('button');
        sq.type = 'button';
        sq.className = 'bn-sq';
        sq.title = '第' + no + '讲 ' + name + ' · ' + dur;
        sq.setAttribute('aria-label', sq.title);
        sq.addEventListener('click', function(){ jumpTo(i); });
        if (curGrid) curGrid.appendChild(sq);
        bnSqEls[i] = sq;
      }
    });
  }
  function jumpTo(i){
    var r = rows[i];
    if (!r) return;
    var bar = document.querySelector('.bar-wrap');
    var off = (bar ? bar.getBoundingClientRect().height : 0) + 14;
    var y = r.getBoundingClientRect().top + window.pageYOffset - off;
    window.scrollTo({top: Math.max(0, y), behavior: 'smooth'});
    r.classList.add('flash');
    setTimeout(function(){ r.classList.remove('flash'); }, 1200);
  }

  function apply(){
    var doneN = 0, doneSec = 0, liveN = 0, liveSec = 0, perCh = {}, runCh = {};
    rows.forEach(function(r, i){
      var rec = state[i] || {};
      var box = r.querySelector('input[type=checkbox]');
      var when = r.querySelector('.done-at');
      var skipped = !!rec.skip && !rec.done;
      box.checked = !!rec.done;
      box.disabled = skipped;
      when.textContent = rec.done ? (rec.doneAt || '').slice(0, 10) : '';
      r.classList.toggle('done', box.checked);
      r.classList.toggle('skip', skipped);
      var bnSq = bnSqEls[i];
      if (bnSq){ bnSq.classList.toggle('done', box.checked); bnSq.classList.toggle('skip', skipped); }
      var ch = r.dataset.ch;
      var sec = parseInt(r.dataset.sec, 10);
      perCh[ch] = perCh[ch] || {n:0, d:0, sec:0};
      runCh[ch] = runCh[ch] || 0;
      if (!skipped){
        liveN++;
        liveSec += sec;
        perCh[ch].n++;
        perCh[ch].sec += sec;
        runCh[ch] += sec;
      }
      r.querySelector('.c-cum').textContent = fmtCum(runCh[ch]);
      if (box.checked){
        doneN++;
        doneSec += sec;
        perCh[ch].d++;
      }
    });
    statEl.innerHTML = '已学 <b>' + doneN + '</b> / ' + liveN + ' 讲 · ' +
      '<b>' + fmtSum(doneSec) + '</b> / ' + fmtSum(liveSec) +
      ' · 还剩 <b>' + fmtSum(Math.max(0, liveSec - doneSec)) + '</b>';
    fillEl.style.width = (liveN ? (doneN / liveN * 100) : 0).toFixed(1) + '%';
    document.getElementById('pct').textContent = (liveN ? Math.round(doneN / liveN * 100) : 0) + '%';
    Object.keys(chEls).forEach(function(k){
      var p = perCh[k] || {n:0, d:0, sec:0};
      chEls[k].textContent = p.d + ' / ' + p.n;
      chEls[k].classList.toggle('has', p.d > 0);
      if (chFillEls[k]) chFillEls[k].style.width = (p.n ? (p.d / p.n * 100) : 0).toFixed(1) + '%';
      if (chPctEls[k]) chPctEls[k].textContent = (p.n ? Math.round(p.d / p.n * 100) : 0) + '%';
      if (chMetaEls[k]) chMetaEls[k].textContent = '共 ' + p.n + ' 讲 · ' + fmtSum(p.sec);
    });
  }

  /* ---------- 标红模式：把不用看的课标红划掉（已看过的课不能标） ---------- */
  var markOn = false;
  try { markOn = localStorage.getItem('checklist-markmode') === 'on'; } catch(e){}
  var markBtn = document.getElementById('markBtn');
  function syncMarkBtn(){
    document.body.classList.toggle('mark-mode', markOn);
    markBtn.textContent = markOn ? '标红模式：开' : '标红模式：关';
    markBtn.setAttribute('aria-pressed', markOn ? 'true' : 'false');
    markBtn.style.color = markOn ? '#b3261e' : '';
    markBtn.style.borderColor = markOn ? '#b3261e' : '';
    markBtn.style.background = markOn ? '#fdecec' : '';
  }
  markBtn.addEventListener('click', function(){
    markOn = !markOn;
    try { localStorage.setItem('checklist-markmode', markOn ? 'on' : 'off'); } catch(e){}
    syncMarkBtn();
  });
  syncMarkBtn();

  rows.forEach(function(r, i){
    var box = r.querySelector('input[type=checkbox]');
    box.addEventListener('change', function(){
      if (box.checked){
        var rec = state[i] || {};
        if (rec.skip){ box.checked = false; return; }
        state[i] = {done: true, doneAt: nowStr()};
        celebrate();
      } else {
        delete state[i];
      }
      save(state);
      apply();
    });

    var cell = r.querySelector('.c-doneat');
    var calBtn = r.querySelector('.cal-btn');
    var skipBtn = document.createElement('button');
    skipBtn.type = 'button';
    skipBtn.className = 'skip-btn';
    skipBtn.title = '不用看这节课（标红划掉）';
    skipBtn.setAttribute('aria-label', '标红：不用看这节课');
    skipBtn.innerHTML = '<svg viewBox="0 0 12 12" width="10" height="10" aria-hidden="true"><path d="M2 2l8 8M10 2l-8 8" stroke="currentColor" stroke-width="1.7" stroke-linecap="round"/></svg>';
    if (calBtn && calBtn.nextSibling) cell.insertBefore(skipBtn, calBtn.nextSibling);
    else cell.appendChild(skipBtn);
    skipBtn.addEventListener('click', function(e){
      e.stopPropagation();
      var rec = state[i] || {};
      if (rec.done) return;            /* 已经看过的课不能标红 */
      if (rec.skip) delete state[i];   /* 再点一次取消标红 */
      else state[i] = {skip: true};
      save(state);
      apply();
    });
  });

  /* ---------- 打勾庆祝：居中大字，随机夸赞且不与上次重复 ---------- */
  var CHEERS = [
    {w:'GOOD!', c:'#6ed158'},
    {w:'GREAT!', c:'#3aa9ff'},
    {w:'AMAZING!', c:'#ffb02e'},
    {w:'EXCELLENT!', c:'#ff6aa9'},
    {w:'UNBELIEVABLE!', c:'#a56bff'}
  ];
  var lastCheerIdx = -1;
  function celebrate(){
    var idx = Math.floor(Math.random() * (CHEERS.length - 1));
    if (idx >= lastCheerIdx && lastCheerIdx >= 0) idx++;
    lastCheerIdx = idx;
    var item = CHEERS[idx];

    var wrap = document.createElement('div');
    wrap.className = 'cheer';
    wrap.style.setProperty('--c', item.c);

    var word = document.createElement('div');
    word.className = 'cheer-word';
    word.textContent = item.w;
    wrap.appendChild(word);

    var n = 12 + Math.floor(Math.random() * 13);
    for (var k = 0; k < n; k++){
      var sp = document.createElement('i');
      sp.className = 'cheer-spark';
      var ang = (Math.PI * 2 * k / n) + (Math.random() - .5) * .4;
      var dist = 130 + Math.random() * 150;
      sp.style.setProperty('--tx', Math.round(Math.cos(ang) * dist) + 'px');
      sp.style.setProperty('--ty', Math.round(Math.sin(ang) * dist) + 'px');
      sp.style.setProperty('--sc', k % 3 === 0 ? '#ffd23f' : (k % 3 === 1 ? '#fff' : item.c));
      sp.style.animationDelay = (Math.random() * .08).toFixed(2) + 's';
      wrap.appendChild(sp);
    }
    document.body.appendChild(wrap);
    setTimeout(function(){ if (wrap.parentNode) wrap.parentNode.removeChild(wrap); }, 1300);
  }

  /* ---------- 自绘日历弹层（不依赖系统 date 控件） ---------- */
  var calPop = document.createElement('div');
  calPop.className = 'cal-pop';
  calPop.hidden = true;
  document.body.appendChild(calPop);
  var calTarget = -1;
  var calView = new Date();

  function ymd(d){
    return d.getFullYear() + '-' + pad(d.getMonth() + 1) + '-' + pad(d.getDate());
  }
  function closeCal(){ calPop.hidden = true; calTarget = -1; }

  function renderCal(){
    var y = calView.getFullYear(), m = calView.getMonth();
    var todayStr = ymd(new Date());
    var rec = calTarget >= 0 ? (state[calTarget] || {}) : {};
    var selStr = rec.doneAt ? rec.doneAt.slice(0, 10) : '';

    var offset = (new Date(y, m, 1).getDay() + 6) % 7; /* 周一开头 */
    var dim = new Date(y, m + 1, 0).getDate();
    var dprev = new Date(y, m, 0).getDate();

    var html = '<div class="cal-head">' +
      '<button type="button" class="cal-nav" data-act="prev" aria-label="上个月">&#8249;</button>' +
      '<span class="cal-title">' + y + ' 年 ' + (m + 1) + ' 月</span>' +
      '<button type="button" class="cal-nav" data-act="next" aria-label="下个月">&#8250;</button>' +
      '</div><div class="cal-grid">';
    ['一','二','三','四','五','六','日'].forEach(function(w){
      html += '<span class="cal-wd">' + w + '</span>';
    });
    var i, d, ds;
    for (i = offset - 1; i >= 0; i--){
      d = new Date(y, m, -i);
      ds = ymd(d);
      html += '<button type="button" class="cal-day other" data-date="' + ds + '">' + (dprev - i) + '</button>';
    }
    for (i = 1; i <= dim; i++){
      ds = ymd(new Date(y, m, i));
      var cls = 'cal-day' + (ds === todayStr ? ' today' : '') + (ds === selStr ? ' sel' : '');
      html += '<button type="button" class="' + cls + '" data-date="' + ds + '">' + i + '</button>';
    }
    var tail = (7 - ((offset + dim) % 7)) % 7;
    for (i = 1; i <= tail; i++){
      d = new Date(y, m + 1, i);
      ds = ymd(d);
      html += '<button type="button" class="cal-day other" data-date="' + ds + '">' + i + '</button>';
    }
    html += '</div><div class="cal-foot">' +
      '<button type="button" data-act="today">今天</button>' +
      '<button type="button" data-act="clear">清除日期</button></div>';
    calPop.innerHTML = html;
  }

  function openCal(i, btn){
    calTarget = i;
    var rec = state[i] || {};
    var base = rec.doneAt ? rec.doneAt.slice(0, 10) : '';
    var d = base ? new Date(base + 'T00:00:00') : new Date();
    if (isNaN(d.getTime())) d = new Date();
    calView = new Date(d.getFullYear(), d.getMonth(), 1);
    renderCal();
    calPop.hidden = false;

    var r = btn.getBoundingClientRect();
    var pw = calPop.offsetWidth, ph = calPop.offsetHeight;
    var vw = document.documentElement.clientWidth;
    var left = r.right + window.scrollX - pw;
    if (left < 8 + window.scrollX) left = 8 + window.scrollX;
    if (left + pw > vw + window.scrollX - 8) left = vw + window.scrollX - pw - 8;
    calPop.style.left = left + 'px';
    var top = r.bottom + window.scrollY + 6;
    if (top + ph > window.scrollY + window.innerHeight - 8){
      top = r.top + window.scrollY - ph - 6;
    }
    calPop.style.top = top + 'px';
  }

  function pickDate(i, dstr){
    if (state[i] && state[i].skip) return;
    state[i] = {done: true, doneAt: dstr};
    save(state);
    apply();
    closeCal();
  }

  calPop.addEventListener('click', function(e){
    var b = e.target.closest('button');
    if (!b) return;
    e.stopPropagation();
    if (b.dataset.act === 'prev'){
      calView = new Date(calView.getFullYear(), calView.getMonth() - 1, 1);
      renderCal();
    } else if (b.dataset.act === 'next'){
      calView = new Date(calView.getFullYear(), calView.getMonth() + 1, 1);
      renderCal();
    } else if (b.dataset.act === 'today'){
      pickDate(calTarget, ymd(new Date()));
    } else if (b.dataset.act === 'clear'){
      var rec = state[calTarget] || {};
      if (rec.done) state[calTarget] = {done: true, doneAt: ''};
      save(state);
      apply();
      closeCal();
    } else if (b.dataset.date){
      pickDate(calTarget, b.dataset.date);
    }
  });

  rows.forEach(function(r, i){
    var btn = r.querySelector('.cal-btn');
    if (!btn) return;
    btn.addEventListener('click', function(e){
      e.stopPropagation();
      if (!calPop.hidden && calTarget === i){ closeCal(); return; }
      openCal(i, btn);
    });
  });

  document.addEventListener('click', function(e){
    if (calPop.hidden) return;
    if (calPop.contains(e.target) || (e.target.closest && e.target.closest('.cal-btn'))) return;
    closeCal();
  });
  document.addEventListener('keydown', function(e){
    if (e.key === 'Escape') closeCal();
  });
  window.addEventListener('resize', closeCal);

  Array.prototype.forEach.call(document.querySelectorAll('[data-chpct]'), function(el){
    chPctEls[el.dataset.chpct] = el;
  });

  Array.prototype.forEach.call(document.querySelectorAll('[data-chprog]'), function(el){
    var td = el.parentNode;
    var nameEl = td.querySelector('.ch-name');
    var metaEl = td.querySelector('.ch-meta');
    if (nameEl && metaEl){
      var rowEl = document.createElement('div');
      rowEl.className = 'ch-row';
      var barEl = document.createElement('span');
      barEl.className = 'ch-bar';
      var fillElCh = document.createElement('span');
      fillElCh.className = 'ch-fill';
      barEl.appendChild(fillElCh);
      td.appendChild(rowEl);
      rowEl.appendChild(nameEl);
      rowEl.appendChild(metaEl);
      rowEl.appendChild(barEl);
      rowEl.appendChild(el);
      var pctEl = td.querySelector('.ch-pct');
      if (pctEl) rowEl.appendChild(pctEl);
      chFillEls[el.dataset.chprog] = fillElCh;
      var metaEl2 = rowEl.querySelector('.ch-meta');
      if (metaEl2) chMetaEls[el.dataset.chprog] = metaEl2;
    }
    chEls[el.dataset.chprog] = el;
  });

  /* ---------- 防误删：重置前自动备份 + 恢复 / 导出 / 导入 ---------- */
  var BACKUP_KEY = KEY + ':backup';
  var exportBtn = document.getElementById('exportBtn');
  var importBtn = document.getElementById('importBtn');
  var importFile = document.getElementById('importFile');
  var restoreBtn = document.getElementById('restoreBtn');

  function countEntries(s){
    if (!s || typeof s !== 'object') return 0;
    var n = 0;
    Object.keys(s).forEach(function(k){ if (s[k] && (s[k].done || s[k].skip)) n++; });
    return n;
  }
  function syncRestoreBtn(){
    var has = false;
    try { has = countEntries(JSON.parse(localStorage.getItem(BACKUP_KEY) || 'null')) > 0; } catch(e){}
    restoreBtn.style.display = has ? '' : 'none';
  }
  restoreBtn.addEventListener('click', function(){
    var bak = null;
    try { bak = JSON.parse(localStorage.getItem(BACKUP_KEY) || 'null'); } catch(e){}
    if (!countEntries(bak)){ syncRestoreBtn(); return; }
    if (!confirm('用上次重置前的记录覆盖当前进度？（备份中有 ' + countEntries(bak) + ' 讲已标记）')) return;
    state = bak;
    save(state);
    try { localStorage.removeItem(BACKUP_KEY); } catch(e){}
    apply();
    syncRestoreBtn();
  });

  exportBtn.addEventListener('click', function(){
    var payload = { key: KEY, savedAt: new Date().toISOString(), state: state };
    var blob = new Blob([JSON.stringify(payload, null, 2)], {type: 'application/json'});
    var a = document.createElement('a');
    a.href = URL.createObjectURL(blob);
    a.download = STEM + '-进度备份-' + nowStr() + '.json';
    document.body.appendChild(a);
    a.click();
    setTimeout(function(){ URL.revokeObjectURL(a.href); a.remove(); }, 100);
  });

  importBtn.addEventListener('click', function(){ importFile.value = ''; importFile.click(); });
  importFile.addEventListener('change', function(){
    var f = importFile.files && importFile.files[0];
    if (!f) return;
    var reader = new FileReader();
    reader.onload = function(){
      var data = null;
      try { data = JSON.parse(String(reader.result)); } catch(e){}
      var s = data && typeof data === 'object' && data.state ? data.state : data;
      if (!s || typeof s !== 'object' || Array.isArray(s)){
        alert('备份文件格式不对，无法导入。');
        return;
      }
      var n = countEntries(s);
      if (!confirm('导入备份将覆盖当前进度（备份中有 ' + n + ' 讲已标记），确定？')) return;
      state = s;
      save(state);
      apply();
    };
    reader.readAsText(f);
  });
  syncRestoreBtn();

  /* ---------- 顶部工具条：下滑后悬浮置顶 ---------- */
  var barWrap = document.querySelector('.bar-wrap');
  function syncStuck(){
    barWrap.classList.toggle('stuck', barWrap.getBoundingClientRect().top <= 0.5 && window.scrollY > 0);
  }
  window.addEventListener('scroll', syncStuck, {passive:true});
  window.addEventListener('resize', syncStuck);
  syncStuck();

  document.getElementById('printBtn').addEventListener('click', function(){ window.print(); });
  document.getElementById('resetBtn').addEventListener('click', function(){
    if (!confirm('清空所有打勾记录和完成时间？')) return;
    if (countEntries(state) > 0){
      try { localStorage.setItem(BACKUP_KEY, JSON.stringify(state)); } catch(e){}
    }
    state = {};
    save(state);
    rows.forEach(function(r){
      r.querySelector('input[type=checkbox]').checked = false;
    });
    apply();
    syncRestoreBtn();
  });

  buildBlockNav();
  apply();
})();
"""


def build_rows():
    out = []
    seq = 1
    ch_index = 0
    for ch_title, items in CHAPTERS:
        ch_sec = sum(sec for _, sec in items)
        out.append(
            '<tr class="ch"><td colspan="6">'
            '<span class="ch-name">%s</span>'
            '<span class="ch-meta">共 %d 讲 · %s</span>'
            '<span class="ch-prog" data-chprog="%d">0 / %d</span>'
            '<span class="ch-pct" data-chpct="%d">0%%</span>'
            '</td></tr>' % (html_lib.escape(ch_title), len(items),
                            fmt_sum(ch_sec), ch_index, len(items), ch_index))
        cum = 0
        for name, sec in items:
            cum += sec
            out.append(
                '<tr class="item" data-ch="%d" data-sec="%d">'
                '<td class="c-no">%d</td>'
                '<td class="c-name">%s</td>'
                '<td class="c-time">%s</td>'
                '<td class="c-cum">%s</td>'
                '<td class="c-chk"><input type="checkbox" aria-label="第 %d 讲 完成"></td>'
                '<td class="c-doneat"><span class="done-at"></span>%s</td>'
                '</tr>' % (ch_index, sec, seq, html_lib.escape(name),
                           fmt_dur(sec), fmt_cum(cum), seq, CAL_SVG))
            seq += 1
        ch_index += 1
    return "\n".join(out)


rows_html = build_rows()
meta = "UP主：%s%s（共 %d 讲，总时长 %s）" % (
    CONFIG["up"],
    ("｜" + CONFIG["subtitle"]) if CONFIG.get("subtitle") else "",
    TOTAL_N, fmt_sum(TOTAL_SEC))

html_doc = """<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>{title}</title>
<style>{css}</style>
</head>
<body>
<aside class="block-nav no-print" id="blockNav" aria-label="方块视图">
  <div class="bn-title">方块视图</div>
  <div class="bn-legend"><span class="bn-sq"></span>未学 <span class="bn-sq done"></span>已学 <span class="bn-sq skip"></span>标红</div>
  <div id="bnBody"></div>
</aside>
<div class="sheet">
  <header class="head">
    <h1>{title}</h1>
    <p class="meta">{meta}</p>
    <p class="hint no-print">点“完成”列打勾，右侧会自动记下完成日期，也可点日历图标自行选日期；取消勾选则清除。进度保存在本机浏览器，可直接打印或另存为 PDF。</p>
    <div class="rule"></div>
  </header>

  <div class="bar-wrap no-print">
    <span class="stat" id="stat">已学 <b>0</b> / {total_n} 讲 · <b>0 分钟</b> / {total_time} · 还剩 <b>{total_time}</b></span>
    <span class="track"><span class="fill" id="fill"></span></span>
    <span class="pct" id="pct">0%</span>
    <span class="acts">
      <button id="printBtn">打印 / 存为 PDF</button>
      <button id="resetBtn" class="ghost">清空记录</button>
      <button id="exportBtn" class="ghost" title="把当前进度保存为备份文件">导出备份</button>
      <button id="importBtn" class="ghost" title="从备份文件恢复进度">导入备份</button>
      <button id="restoreBtn" class="ghost" style="display:none" title="恢复上次重置前的记录">恢复上次记录</button>
      <input id="importFile" type="file" accept=".json,application/json" style="display:none">
      <button id="markBtn" class="ghost" aria-pressed="false" title="开启后，每行最右侧出现 X，点击把不用看的课标红划掉">标红模式：关</button>
    </span>
  </div>

  <table>
    <colgroup>
      <col class="c-no"><col class="c-name"><col class="c-time">
      <col class="c-cum"><col class="c-chk"><col class="c-doneat">
    </colgroup>
    <thead>
      <tr>
        <th>编号</th>
        <th>课程内容</th>
        <th>时长</th>
        <th>本章累计<br>（到本节上完）</th>
        <th>完成</th>
        <th>完成时间</th>
      </tr>
    </thead>
    <tbody>
{rows}
    </tbody>
  </table>

  <p class="foot">{note}</p>
</div>
<script>
var CONFIG_ID = {cid};
var STEM = {stem};
{js}
</script>
</body>
</html>
""".format(title=html_lib.escape(CONFIG["title"]), css=CSS, meta=html_lib.escape(meta),
           total_n=TOTAL_N, total_time=fmt_sum(TOTAL_SEC), rows=rows_html,
           note=html_lib.escape(CONFIG["note"]),
           cid="'%s'" % CONFIG["id"], stem="'%s'" % CONFIG["stem"], js=JS)

outdir = os.path.join(os.path.dirname(os.path.abspath(__file__)), "..", "output", "html")
os.makedirs(outdir, exist_ok=True)
import re as _re
_ver = 1
_pat = _re.compile(r"^" + _re.escape(CONFIG["stem"]) + r"-v(\d+)\.html$")
for _f in os.listdir(outdir):
    _m = _pat.match(_f)
    if _m:
        _ver = max(_ver, int(_m.group(1)) + 1)
out = os.path.join(outdir, CONFIG["stem"] + "-v%d.html" % _ver)
with open(out, "w", encoding="utf-8") as f:
    f.write(html_doc)

print("HTML_OK:", out)
print("TOTAL:", TOTAL_N, "讲", TOTAL_SEC, "秒 =", fmt_sum(TOTAL_SEC))
```

## 踩过的坑

**PDF 分页**

1. `Spacer.wrap()` 返回高度 0 —— 取 `f.height`
2. `Paragraph` 还要计入 `getSpaceAfter()`（少算 10pt 就会超页）
3. 表格总宽必须 **≤ 版心宽**（A4 8.27in − 0.7in×2 = 6.87in），超一点就会被 reportlab 二次拆分，出现「下一页只剩一行」
4. 不要用「单行高度累加」估算分页，会低估；正确做法是把候选行拼成整表 `wrap()` 实测
5. 章标题行做高度测量时必须带 `SPAN`，否则文字被挤进窄列，高度虚高到 300pt
6. 断页时若该页最后一行是章标题，把它挪到下一页

**HTML**

7. 不用原生 `<input type="date">`（空值会显示 `dd/mm/yyyy` 占位符，且样式不可控）；改为文本 span + 自绘 SVG 图标 + 自绘日历弹层，弹层按图标位置定位并在底部空间不足时向上翻转
8. 打印时 `:root{--accent:#111}` 把墨绿压成黑，避免彩色打印出现杂色；`.cal-btn/.cal-pop/.cheer` 打印隐藏
9. `<thead>` 要 `display:table-header-group` 才会每页重复；`tr.ch{break-after:avoid}` 防章标题落在页脚
10. `localStorage` 的 key 用 `checklist:<BV号>`，不同课程互不覆盖；日期只存 `YYYY-MM-DD`，旧数据带 `HH:MM` 时显示端 `slice(0,10)` 兼容，不清空旧记录
11. 章标题行进度条用内层 `div.ch-row`（flex）包住章名/时长/进度条/计数；直接给 `<td>` 设 flex 会破坏表格布局
12. 庆祝弹字用 `position:fixed;inset:0` 居中 + `pointer-events:none`，不影响继续点击；「不与上次重复」用 `随机 0..n-2，若 ≥ 上次下标则 +1` 实现等概率排除
13. 清空记录前先把当前 state 写入 `KEY + ':backup'`（仅当有已完成项时），再清空；恢复按钮按备份是否存在决定显隐；导出/导入用 JSON 文件（`{key, savedAt, state}`），导入兼容裸 state 对象
14. 版本化输出：生成前扫描输出目录的 `-v(\d+)` 取最大号 +1，输出 `<stem>-v<N>.<ext>`，不覆盖旧版；PDF 与 HTML 脚本同一规则
15. 标红模式的黑色横线用 `tr.item.skip td::after` 绝对定位在 50% 高度画线（`pointer-events:none`），避免 `text-decoration` 只划文字不跨格；X 按钮绝对定位在完成时间单元格最右侧（`td.c-doneat{position:relative}` + `right:4px;top:50%;z-index:2`）压在横线之上；`apply()` 统一按 `skip` 重算讲数/时长/进度/百分比/章标题「共 N 讲」与每行「本章累计」

## 自检清单

- [ ] 秒数总和与接口 `data.duration` 一致（或差额正好等于被略去分P）
- [ ] 章节数、讲数、每章总时长三者自洽
- [ ] PDF 页数合理，每页最后一行不是章标题
- [ ] HTML 勾选 → 总进度与章进度条及百分比联动、日期写入、居中弹字且相邻两次不同；取消 → 日期清空；日历图标可选日期
- [ ] HTML 清空记录 → 自动备份并出现「恢复上次记录」，点恢复能还原；导出备份能下载 JSON，导入备份能恢复进度
- [ ] 生成文件带 `-vN` 版本后缀（已存在 v1 时再生成得 v2，不覆盖）
- [ ] HTML 标红模式：开启后未完成行出现淡红 X，点击变深红并整行划线，总/章讲数、时长、进度条、百分比、本章累计同步扣减；已看过的课无 X 且不能标红；再点 X 可恢复
- [ ] 打印预览：无工具条、表头重复、无空白占位符
- [ ] 文件里没有本机路径、真实姓名、邮箱等隐私信息

## 回复用户时

- 附 `computer://` 链接给出 PDF / HTML
- 报核心数字：N 讲、总时长、页数，以及与接口总秒数的校验结果
- 说明章节是归纳的、哪些非教学分P被略去
- 若修过原始标题的错别字，明说改了哪个
