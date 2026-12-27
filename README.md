<div align="center">

# 中国高考录取数据

### 院校录取 · 专业录取 · 招生计划 · 一分一段 · 批次线

面向志愿填报、教育研究与数据分析的结构化 Excel 数据库

[![访问数据商城](https://img.shields.io/badge/访问数据商城-1CBBB4?style=for-the-badge&logo=databricks&logoColor=white)](https://luwome.com/#/data-store)
[![浏览数据文件](https://img.shields.io/badge/浏览数据文件-1677FF?style=for-the-badge&logo=microsoftexcel&logoColor=white)](samples/)

[![Excel](https://img.shields.io/badge/Excel-632_份-217346?style=flat-square&logo=microsoftexcel&logoColor=white)](samples/)
[![覆盖地区](https://img.shields.io/badge/覆盖地区-30_省-1677FF?style=flat-square)](#覆盖地区)
[![数据年份](https://img.shields.io/badge/年份跨度-2011--2026-1CBBB4?style=flat-square)](#数据全景)
[![数据类型](https://img.shields.io/badge/数据类型-8_类-F59E0B?style=flat-square)](#数据目录)
[![数据规模](https://img.shields.io/badge/正式数据源-846万行-39B54A?style=flat-square)](#数据全景)

<sub>由 <a href="https://luwome.com/">洛沃数据</a> 整理与维护</sub>

</div>

---

## 这是什么

本仓库集中展示中国高考报考相关数据的真实字段、文件结构与内容形态。数据按省份、年份和业务类型归档，可直接使用 Excel、WPS、Python、R、Power BI 等工具打开或分析。

公开文件适合字段匹配、产品原型、课程研究与采购评估；完整数据、最新年份及持续更新服务由 **[洛沃数据商城](https://luwome.com/#/data-store)** 提供。

| 你可以在这里 | 说明 |
| :--- | :--- |
| 查看真实字段 | 不是空表模板，保留可理解的实际记录与字段关系 |
| 验证数据结构 | 提前确认省份、年份、科类、批次、院校、专业、分数与位次字段 |
| 评估数据质量 | 检查命名规范、字段完整度、表间关联能力和文件可读性 |
| 快速开始分析 | 632 份 Excel 按地区归档，可下载单表，也可结合清单批量处理 |

## 快速导航

| 数据入口 | 适合查看 |
| :--- | :--- |
| **[按地区浏览全部 Excel](samples/)** | 进入 30 个省级目录及“全国”基础库 |
| **[查看机器可读清单](samples-manifest.json)** | 获取文件路径、年份、行列数、大小及 SHA-256 |
| **[查看数据类型](#数据目录)** | 了解 8 类数据的文件数与主要字段 |
| **[查看字段结构](#字段结构)** | 对比院校录取、专业录取和招生计划 |
| **[查看完整数据](https://luwome.com/#/data-store)** | 按省份、年份和数据类型选择正式数据 |

## 数据全景

<table>
  <tr>
    <td align="center"><strong>30</strong><br><sub>省级地区</sub></td>
    <td align="center"><strong>632</strong><br><sub>Excel 文件</sub></td>
    <td align="center"><strong>8</strong><br><sub>数据类型</sub></td>
    <td align="center"><strong>2011–2026</strong><br><sub>年份跨度</sub></td>
    <td align="center"><strong>8,466,116</strong><br><sub>正式数据源记录</sub></td>
    <td align="center"><strong>6–46</strong><br><sub>单表字段数</sub></td>
  </tr>
</table>

> 数据年份与覆盖范围因地区、考试模式和官方发布进度而异，请以具体文件及商城产品说明为准。
>
> 2026 年院校录取、专业录取和报考师专家联表会随数据补录更新。当前覆盖范围和已购下载期限可在商城查看。

## 数据目录

| 数据类型 | 文件数 | 主要内容 | 常见用途 |
| :--- | ---: | :--- | :--- |
| **院校录取分数** | 300 | 批次、专业组、选科要求、最低分与位次、计划及录取人数 | 院校趋势、冲稳保分析 |
| **专业录取分数** | 150 | 院校与专业、专业代码、最低/平均/最高分及位次 | 专业定位、分数波动分析 |
| **招生计划** | 90 | 院校专业代码、选科要求、计划人数、学制、学费 | 招生变化、计划对比 |
| **历年一分一段** | 30 | 分数、本分人数、累计人数 | 同位次换算、考生分布 |
| **历年高考批次线** | 30 | 科类、批次、分数线、对应位次 | 批次趋势、过线分析 |
| **报考师专家版联表** | 30 | 招生计划、专业录取、院校录取和基础信息联表 | 咨询工作台、综合分析 |
| **全国院校基本信息** | 1 | 层次、性质、标签、硕博点、升学就业、联系方式 | 院校库、院校画像 |
| **全国专业基本信息** | 1 | 学历层次、学科门类、专业类及专业代码 | 专业库、专业分类 |

## 字段结构

以下字段来自仓库内实际 Excel 表头。不同省份、年份和考试模式可能存在差异，请以具体工作簿为准。

<details open>
<summary><strong>院校录取分数</strong> · 典型 17 列</summary>

`省份` `年份` `科类` `录取批次` `院校招生代码` `院校名称` `招生备注` `专业组代码` `选科要求` `最低分` `最低位次` `平均分` `平均位次` `最高分` `最高位次` `计划人数` `录取人数`

</details>

<details>
<summary><strong>专业录取分数</strong> · 典型 20 列</summary>

`省份` `年份` `科类` `录取批次` `院校招生代码` `院校名称` `招生备注` `专业组代码` `选科要求` `专业招生代码` `专业名称` `专业备注` `最低分` `最低位次` `平均分` `平均位次` `最高分` `最高位次` `计划人数` `录取人数`

</details>

<details>
<summary><strong>招生计划</strong> · 典型 15 列</summary>

`省份` `年份` `科类` `招生批次` `院校招生代码` `院校名称` `招生备注` `专业组代码` `选科要求` `专业招生代码` `专业名称` `专业备注` `计划人数` `学制` `学费`

</details>

<details>
<summary><strong>全国院校基本信息</strong> · 典型 25 列</summary>

`院校代码` `院校名称` `所在省份` `所在城市` `办学层次` `办学性质` `院校类型` `院校标签` `主管部门` `博士点数量` `硕士点数量` `本/研人数` `升学率` `保研率` `就业率` `重点学科与专业` `学科评估` `官方网站` `招生网站` `招生电话` `地址` `院校简介`

</details>

## 覆盖地区

| 区域 | 地区 |
| :--- | :--- |
| 华东 | [上海](samples/上海/) · [江苏](samples/江苏/) · [浙江](samples/浙江/) · [安徽](samples/安徽/) · [福建](samples/福建/) · [江西](samples/江西/) · [山东](samples/山东/) |
| 华北 | [北京](samples/北京/) · [天津](samples/天津/) · [河北](samples/河北/) · [山西](samples/山西/) · [内蒙古](samples/内蒙古/) |
| 华中 | [河南](samples/河南/) · [湖北](samples/湖北/) · [湖南](samples/湖南/) |
| 华南 | [广东](samples/广东/) · [广西](samples/广西/) · [海南](samples/海南/) |
| 西南 | [重庆](samples/重庆/) · [四川](samples/四川/) · [贵州](samples/贵州/) · [云南](samples/云南/) |
| 西北 | [陕西](samples/陕西/) · [甘肃](samples/甘肃/) · [青海](samples/青海/) · [宁夏](samples/宁夏/) · [新疆](samples/新疆/) |
| 东北 | [辽宁](samples/辽宁/) · [吉林](samples/吉林/) · [黑龙江](samples/黑龙江/) |
| 基础库 | [全国院校与专业信息](samples/全国/) |

## 文件组织

```text
gaokao-admission-data/
├─ README.md
├─ samples-manifest.json
└─ samples/
   ├─ 上海/
   │  ├─ 院校录取分数_上海_2024_样例.xlsx
   │  ├─ 专业录取分数_上海_2024_样例.xlsx
   │  ├─ 招生计划_上海_2024_样例.xlsx
   │  ├─ 历年一分一段_上海_历年_样例.xlsx
   │  └─ 历年高考批次线_上海_历年_样例.xlsx
   ├─ 广东/
   ├─ 浙江/
   ├─ ...
   └─ 全国/
      ├─ 院校基本信息_全国_最新_样例.xlsx
      └─ 专业基本信息_全国_最新_样例.xlsx
```

## 使用数据清单

[`samples-manifest.json`](samples-manifest.json) 适合程序化检索。每条记录包含数据类型、地区、年份、正式文件行列数、文件大小、SHA-256 和公开文件路径。

```json
{
  "sample_id": "专业录取分数_上海_2022_样例",
  "source": {
    "data_type": "major-score",
    "province_names": ["上海"],
    "years": ["2022"],
    "row_count": 4496,
    "column_count": 20
  },
  "sample": {
    "row_count": 100,
    "cloud_path": "samples/上海/专业录取分数_上海_2022_样例.xlsx"
  }
}
```

### Python 检索示例

```python
import json
from pathlib import Path

manifest = json.loads(
    Path("samples-manifest.json").read_text(encoding="utf-8")
)

shanghai_major_scores = [
    item for item in manifest["files"]
    if item["source"]["data_type"] == "major-score"
    and "上海" in item["source"]["province_names"]
]

print(f"找到 {len(shanghai_major_scores)} 份上海专业录取文件")
```

## 适用场景

| 场景 | 可使用的数据 |
| :--- | :--- |
| 志愿填报产品原型 | 院校录取、专业录取、招生计划、院校库、专业库 |
| 冲稳保与录取概率研究 | 历年最低分位次、一分一段、计划与录取人数 |
| 同位次与趋势分析 | 一分一段、院校录取、专业录取、批次线 |
| 教育咨询工作台 | 报考师专家版联表、院校信息、专业信息 |
| 数据课程与可视化 | Excel 文件、JSON 清单、跨年度结构化字段 |

## 数据质量与校验

- **结构清晰：** 使用明确的中文字段，便于查看、筛选和二次处理
- **命名统一：** 文件按数据类型、地区和年份命名，适合批量归档
- **来源可追踪：** 清单记录对应正式文件的年份、规模与交付信息
- **文件可校验：** 每份公开文件均记录 SHA-256，可用于完整性检查
- **产品可衔接：** 字段结构与洛沃数据商城对应数据产品保持一致

## 常见问题

<details>
<summary><strong>仓库中的文件能直接打开吗？</strong></summary>

可以。文件为标准 `.xlsx` 格式，可使用 Microsoft Excel、WPS、LibreOffice 或常见数据分析工具打开。

</details>

<details>
<summary><strong>为什么不同省份的字段不完全相同？</strong></summary>

各省考试模式、批次设置、专业组规则和官方发布格式不同。数据在保持统一核心字段的同时，也会保留地区特有信息。

</details>

<details>
<summary><strong>如何获取完整年份或更多记录？</strong></summary>

前往 [洛沃数据商城](https://luwome.com/#/data-store)，可按省份、年份和数据类型查看正式数据的覆盖范围、价格与更新权益。

</details>

<details>
<summary><strong>数据能否用于志愿填报决策？</strong></summary>

可以作为分析参考，但高考政策与招生计划可能调整。涉及实际填报时，应同时核验省级考试院、院校招生网等官方最新信息。

</details>

## 获取完整数据

<div align="center">

### 需要完整记录、更多年份或持续更新？

洛沃数据商城支持按省份、年份与数据类型组合选择，统一交付结构化 Excel 文件。

[![进入洛沃数据商城](https://img.shields.io/badge/进入洛沃数据商城-查看完整数据与价格-1CBBB4?style=for-the-badge)](https://luwome.com/#/data-store)

</div>

## 使用说明

本仓库内容用于数据结构评估、学习研究和购买决策。除非获得明确书面授权，不得批量转载、转售或用于建立同类商业数据产品。数据可能因主管部门后续发布或勘误而调整，涉及志愿填报决策时请结合官方最新信息核验。

## 关于洛沃数据

洛沃数据专注于高考志愿填报数据的整理、标准化与产品化，为个人开发者、教育机构、研究团队和报考服务从业者提供清晰、可用的 Excel 数据。

| 官方入口 | 地址 |
| :--- | :--- |
| 洛沃官网 | [luwome.com](https://luwome.com/) |
| 数据商城 | [luwome.com/#/data-store](https://luwome.com/#/data-store) |
| 运营主体 | 上海既白网络科技有限公司 |

---

<div align="center">

数据持续整理与更新。欢迎 Star 收藏，方便随时回来查找。

</div>
