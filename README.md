# 中国城市气象数据分析系统

**China Urban Weather Data Analysis System**

本项目是一个基于真实气象数据的可视化分析系统，用于对中国典型城市的气温、降水等气象要素进行系统性分析。

---

## 项目概述

本项目使用真实公开的气象数据（来自 Open-Meteo 开源 API），对中国20个代表性城市进行气象数据分析，包括：

- 气温时空分布特征分析
- 降水变化趋势分析
- 季节性周期研究
- 气象因素相关性分析

**注意**: 本项目严格遵守数据真实性原则，不使用任何模拟或伪造数据。

---

## 系统要求

### 运行环境

- **操作系统**: Linux / Windows / macOS
- **Python**: 3.8+
- **Conda**: 需要 conda 环境支持

### 运行环境配置

```bash
conda activate test
cd 课程报告
pip install -r requirements.txt
python src/run_all.py
```

**重要**: 本项目统一使用 `test` conda 环境，请确保激活该环境后再运行。

---

## 中文字体说明

本项目针对 Linux 系统优化了中文字体支持。

### Linux 系统

Linux 系统优先使用以下字体：

1. **Noto Sans CJK SC** (推荐) - Google 开源中文字体
2. **Noto Sans CJK TC** - 繁体中文
3. **AR PL UMing CN** - 文鼎开源字体
4. **AR PL UKai CN** - 文鼎开源字体
5. **WenQuanYi Micro Hei** - 思源字体

#### 安装中文字体 (Ubuntu/Debian)

```bash
sudo apt-get update
sudo apt-get install fonts-noto-cjk
# 或安装文鼎字体
sudo apt-get install fonts-arphic-uming fonts-arphic-ukai
# 刷新字体缓存
sudo fc-cache -f -v
```

#### 安装中文字体 (CentOS/RHEL)

```bash
sudo yum install google-noto-sans-cjk-fonts
# 或
sudo yum install wqy-microhei-fonts
sudo fc-cache -f -v
```

### Windows 系统

Windows 系统会自动使用以下字体：

1. Microsoft YaHei (微软雅黑) - 优先
2. SimHei (黑体)
3. SimSun (宋体)

### 字体验证

运行以下命令验证字体配置：

```bash
python -c "from src.utils import setup_chinese_font; print(setup_chinese_font())"
```

---

## 快速开始

### 1. 环境配置

```bash
# 克隆项目后，进入项目目录
cd 课程报告

# 创建并激活 conda 环境（如果需要）
conda env create -f environment.yml
conda activate test

# 安装依赖
pip install -r requirements.txt
```

### 2. 运行分析

```bash
# 确保已激活 test 环境
conda activate test

# 运行完整分析流程
cd 课程报告
python src/run_all.py
```

### 3. 查看结果

分析完成后，结果保存在以下位置：

```
课程报告/
├── report/
│   ├── report.md          # Markdown 报告
│   ├── report.docx        # Word 报告
│   └── main.tex          # LaTeX 报告
├── figures/               # 生成的可视化图表
│   ├── chapter1/         # 第一章图表
│   ├── chapter3/         # 第三章图表
│   ├── chapter4/         # 第四章图表
│   └── chapter5/         # 第五章图表
└── data/
    ├── raw/              # 原始数据
    └── processed/        # 处理后数据
```

---

## 项目结构

```
课程报告/
├── src/
│   ├── __init__.py
│   ├── config.py              # 项目配置
│   ├── utils.py               # 工具函数
│   ├── collect_data.py        # 数据采集
│   ├── clean_data.py          # 数据清洗
│   ├── feature_engineering.py # 特征工程
│   ├── visualization_professional.py  # 可视化
│   ├── generate_report.py     # 报告生成
│   ├── run_all.py             # 主程序入口
│   └── visual_theme.py        # 视觉主题系统
├── assets/
│   └── fonts/                 # 项目字体目录
├── data/
│   ├── raw/                   # 原始数据
│   └── processed/             # 处理后数据
├── figures/                   # 可视化输出
│   ├── chapter1/              # 研究框架图
│   ├── chapter3/              # 描述性统计图
│   ├── chapter4/              # 时空分析图
│   └── chapter5/              # 高级分析图
├── report/                    # 报告输出
│   ├── report.md
│   ├── report.docx
│   └── main.tex
├── README.md
├── requirements.txt
└── environment.yml
```

---

## 生成的图表

项目运行后将生成以下图表：

### 第一章：研究框架
| 图表编号 | 图表名称 | 说明 |
|---------|---------|------|
| fig1_1 | 研究流程框架图 | 展示数据获取、处理、分析与报告生成的完整流程 |

### 第三章：描述性统计
| 图表编号 | 图表名称 | 说明 |
|---------|---------|------|
| fig3_1 | 中国典型城市空间分布 | 展示20个研究城市的地理分布 |
| fig3_2 | 典型城市年均气温变化趋势 | 反映城市间气温差异与变化规律 |
| fig3_3 | 典型城市年均降水量变化趋势 | 揭示降水时空分布特征 |
| fig3_4 | 四季气温对比分析 | 揭示气温的年内季节性周期 |

### 第四章：时空分析
| 图表编号 | 图表名称 | 说明 |
|---------|---------|------|
| fig4_1 | 城市-月份气温热力图 | 揭示气温时空分布特征 |
| fig4_2 | 城市-月份降水量热力图 | 揭示降水时空分布规律 |
| fig4_3 | 各区域年均气温分布箱线图 | 揭示气温的空间分异 |
| fig4_4 | 日均气温日历热力图 | 展示日尺度气温变化 |
| fig4_5 | 气温季节性玫瑰图 | 直观展示气温年内周期变化 |

### 第五章：相关性分析
| 图表编号 | 图表名称 | 说明 |
|---------|---------|------|
| fig5_5 | 气象因素相关性矩阵 | 揭示气象要素间的关联特征 |

---

## 视觉设计标准

本项目采用统一的视觉设计规范：

### 配色方案

| 颜色名称 | 色值 | 用途 |
|---------|------|------|
| 深蓝 | #2F5D9F | 主色调 |
| 青绿 | #2A9D8F | 辅助色 |
| 橙色 | #F4A261 | 强调色 |
| 珊瑚红 | #E76F51 | 数据点 |
| 紫色 | #8E6BBE | 分组 |
| 金黄 | #E9C46A | 高亮 |
| 中性灰 | #6B7280 | 标签 |

### 字体设置

- **标题**: 18pt, 加粗
- **副标题**: 14pt
- **轴标签**: 12pt
- **图例**: 10pt
- **中文**: Noto Sans CJK SC / Microsoft YaHei

### 图表风格

- 白底背景
- 浅灰网格线
- 无上边框和右边框
- 圆角节点（如框架图）
- 300 DPI 分辨率导出

---

## 数据来源

### 气象数据

- **来源**: Open-Meteo API (https://open-meteo.com/)
- **类型**: 气象再分析数据
- **覆盖**: 全球范围
- **要素**: 气温、降水、风速、湿度等

### 数据真实性声明

本项目严格遵守以下原则：

1. **不使用模拟数据**: 所有数据必须来自真实数据源
2. **不使用随机生成数据**: 禁止使用 np.random 等生成的数据
3. **如实报告**: 如果某类数据无法获取，将如实说明而非伪造

---

## 故障排除

### 字体显示问题

如果图表中出现方块或问号，说明中文字体未正确安装：

1. 确认已安装上述中文字体
2. 运行 `fc-list :lang=zh` 检查字体列表
3. 重新运行 `python src/run_all.py`

### 数据获取失败

如果数据获取失败：

1. 检查网络连接
2. 确认 API 是否可访问
3. 查看日志文件 `logs/project.log` 获取详细错误

### 环境问题

如果遇到环境问题：

```bash
# 重新创建环境
conda env remove -n test
conda env create -f environment.yml
conda activate test
pip install -r requirements.txt
```

---

## 技术栈

- **数据处理**: pandas, numpy
- **可视化**: matplotlib, seaborn, plotly
- **报告生成**: python-docx, markdown
- **字体处理**: matplotlib.font_manager
- **环境管理**: conda

---

## 许可证

本项目仅用于课程报告目的。

---

## 联系方式

如有问题，请在 Issues 中提出。

---

**最后更新**: 2026年5月
