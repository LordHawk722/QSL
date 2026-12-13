# 业余无线电 QSL 卡片模板（LaTeX）

呼号 **BH4HVT** 的双面 QSL 卡片模板，标准尺寸 **140 mm × 90 mm**，使用 **XeLaTeX** 编译。同一份源码可在 Windows 本机、[Overleaf](https://www.overleaf.com) 与 [TexPage](https://www.texpage.com) 上直接编译（字体自动回退，无需修改）。

## 成品一览

| 正面 | 背面 |
| :--: | :--: |
| ![正面](preview-front.png) | ![背面](preview-back.png) |

## 文件清单

```
├── QSL_BH4HVT.tex    # 卡片源码
├── 同济logo.png       # 正面左上角标识
├── preview-front.png # 正面预览图
├── preview-back.png  # 背面预览图
├── README.md         # 本说明
└── QSL_BH4HVT.pdf    # 编译产物
```

> `同济logo.png` 若未与 tex 同目录，左上角会自动回退为文字「同济大学」，仍可正常编译。

## 环境要求

- **XeLaTeX**（必需，请勿使用 pdfLaTeX；本模板依赖中文字体与字体字距特性）
- 完整 TeX 发行版：TeX Live / MiKTeX（Windows），或在线平台 Overleaf / TexPage

## 快速开始

### 本机编译

```bash
xelatex QSL_BH4HVT.tex
```

Windows + TeX Live 下开箱即用（自动使用 Arial、微软雅黑、楷体、黑体）。

### Overleaf 编译

1. 登录 [Overleaf](https://www.overleaf.com) → New Project → **Blank Project**；
2. 删除示例文件，把 `QSL_BH4HVT.tex` 和 `同济logo.png` 一起**拖拽上传**（PNG 也要传，否则左上角回退为文字）；
3. 左上角 **Menu → Compiler → XeLaTeX**；
4. 点 Recompile，即可预览两页卡片。

> **免费版编译技巧**：若因项目偏大提示编译超时/超限，先在 Menu 的 **Compile mode** 里勾选 **Skip images**（忽略图片）编译一次，再取消勾选编译即可。

### TexPage 编译

1. 登录 [TexPage](https://www.texpage.com) → 新建项目；
2. 把 `QSL_BH4HVT.tex` 和 `同济logo.png` 一起**上传**（PNG 也要传，否则左上角回退为文字）；
3. 编译器选择 **XeLaTeX**；
4. 点击编译，即可预览两页卡片。

> Overleaf / TexPage 上自动回退到 Fandol 中文字体与 TeX Gyre Heros 西文字体，版式与本机基本一致。

## 自定义指南

编辑 [QSL_BH4HVT.tex](QSL_BH4HVT.tex)，所有可改内容都集中在文件顶部「模板变量」配置区；背面表格中的通联数据（对方呼号、日期、时间、频率、信号报告等）在**打印后手写**填写。

### 模板变量（换台 / 换址 / 换标）

| 变量 | 默认值 | 说明 |
| ---- | ------ | ---- |
| `\mycallsign` | `BH4HVT` | 呼号（正面大号 + 背面页眉同步更新；背面摩尔斯电码装饰条也随呼号**自动生成**，支持 A–Z、0–9、`/`） |
| `\myUniv` | `同济大学` | 学校名称（背面 QTH 底栏；logo 文件缺失时的回退文字） |
| `\myQTH` | `上海市杨浦区四平路1239号` | 地址（背面底栏） |
| `\myEmail` | `1393200587@qq.com` | 电子邮箱（背面） |
| `\myITU` | `44` | ITU 分区（上海 = 44） |
| `\myCQ` | `24` | CQ 分区（上海 = 24） |
| `\myGrid` | `PM01rg` | 梅登海德网格定位（四平路校区） |
| `\tjlogo` | `同济logo.png` | 同济 logo 文件路径（透明背景 PNG，缺失自动回退为文字） |

### 呼号大小

正面呼号宽度由 `\resizebox{85mm}{!}` 的第一个参数控制（源码中有注释标注），改大改小即可。

## 打印指南

- **正面为满版蓝色**（色彩直达纸边），建议交打印店用「无边距」模式输出后裁切；家用喷墨/激光打印机无法打印到纸边，可 1:1 印在 A4 纸上再沿边框（5 mm 版框）裁切；
- **双面打印**请选「短边翻转」，正反面版框位置一致，便于对齐裁切；
- 深蓝色在 CMYK 印刷下会变暗，打印店输出前建议先出小样确认；
- 常用纸张：200–300 g 白卡纸，手感接近正式 QSL 卡。

## 设计说明

- **同济蓝 #003F87** 满版正面，取自同济视觉识别色系；
- **学校 logo**（透明背景 PNG）直接置于正面左上角蓝底上，缩放无损；
- **朱红印章**「同舟共济」；
- **摩尔斯电码条**由 `\mycallsign` 自动生成（内置 A–Z、0–9、`/` 的摩尔斯码对照表，两遍扫描自动居中），换呼号无需任何其他修改。

## 常见问题（FAQ）

| 问题 | 解决 |
| ---- | ---- |
| 编译报错 `FandolHei-Regular not found` | 用了 pdfLaTeX？必须选 **XeLaTeX** |
| 左上角没有 logo、只有「同济大学」文字 | `同济logo.png` 未与 tex 同目录（Overleaf / TexPage 需一并上传） |
| 中文显示为方块/乱码 | 同样先确认编译器是 XeLaTeX |
| 呼号想改字号 | 改正面 `\resizebox{85mm}{!}` 的 `85mm` |
| 双面打印对不齐 | 打印机驱动选「短边翻转」，并确认 A4 打印比例为 100%（无缩放） |
| 想换其他高校标识 | 替换 `\tjlogo` 宏指向的文件即可 |
