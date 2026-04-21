# 基础数据分析 Skill V1.0.0

> **作者**: WuWenBin-BeiJing-ST

基础的数据分析涉及到数据清洗和数据整理，2026 年，这些基础工作应该交给 Skills。本 Skill 提供标准数据分析全流程能力——从原始数据到专业报告，一键搞定。

## 能力概览

1. **标准数据分析流程** — EDA → 清洗 → 分析 → 可视化 → 洞察 → 输出
2. **多格式支持** — CSV / Excel (.xlsx/.xls) / JSON
3. **四类图表** — 柱状图、饼状图、带数据标记的折线图、条形图
4. **AI 洞察** — 自动调用 Kimi / DeepSeek 生成自然语言业务洞察
5. **Word 报告** — 一键导出专业排版的数据分析报告

## 安装

### ClawHub

```bash
clawhub install basic-data-analysis
```

### 手动安装

将 `data-analysis` 文件夹放入 `~/.qclaw/skills/` 目录。

## 依赖

```bash
pip3 install pandas matplotlib numpy openpyxl python-docx
```

## 快速开始

```bash
# 1. 分析数据（EDA + 清洗 + 统计 + 图表）
python3 scripts/analyze.py <数据文件> --output-dir ./output

# 2. 导出 Word 报告
python3 scripts/export_report.py ./output/summary.json "<AI洞察文本>" --output ./报告.docx
```

## 图表类型

| 图表类型 | 适用场景 |
|---------|---------|
| 柱状图 | 数值分布、分类频次 |
| 饼状图 | 分类占比 |
| 折线图 | 数值趋势（带数据标记） |
| 条形图 | 分类排名（水平） |

## AI 洞察

本 Skill 需配置 Kimi 或 DeepSeek API Key：

```bash
export KIMI_API_KEY="your-kimi-api-key"
export DEEPSEEK_API_KEY="your-deepseek-api-key"
```

## 报告结构

1. 封面（标题、生成时间、数据文件名）
2. 数据概览（基本信息表、列信息表）
3. 数据清洗记录
4. 统计分析（数值列 + 分类列）
5. 可视化图表
6. AI 数据洞察
7. 结论与建议

## License

MIT
