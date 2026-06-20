# HTML 交互式报告填充指南

本文档说明如何使用 `assets/report_template.html` 模板生成交互式 HTML 报告。

## 变量替换清单

以下 `{{VARIABLE}}` 占位符需要在生成时替换为实际内容：

| 变量 | 说明 | 示例值 |
|------|------|--------|
| `{{REPORT_TITLE}}` | 完整报告标题（用于 `<title>`） | `人工智能行业头部上市公司深度分析报告` |
| `{{REPORT_TITLE_SHORT}}` | 短标题（用于 Header Logo） | `AI行业深度分析` |
| `{{DATE}}` | 分析日期 | `2026-06-20` |
| `{{INDUSTRY_NAME}}` | 行业名称 | `人工智能` |
| `{{INDUSTRY_DESC_ONE_LINER}}` | 一句话行业概述 | `AI算力需求爆发，A股科技新核心资产` |
| `{{COMPANY_COUNT}}` | 头部公司数量 | `8` |

## HTML 区块填充标记

以下 `<!-- FILL_xxx -->` 注释标记了需要填充的 HTML 区块。每个标记处需替换为完整的 HTML 片段。

### Tab 1: 行业概览

#### `<!-- FILL_OVERVIEW_TABLE -->`
替换为行业现状的表格行，格式：
```html
<tr><td>发展阶段</td><td>🚀 快速成长期</td></tr>
<tr><td>市场规模</td><td>2024年7,330亿元，2026E 12,534亿元</td></tr>
<tr><td>A股上市公司数量</td><td>AI概念股约200+家</td></tr>
<tr><td>行业景气度</td><td>🔥 火热</td></tr>
```

#### `<!-- FILL_DRIVERS -->`
替换为驱动因素列表。使用带标题的描述段落，格式：
```html
<p><strong>1. 政策驱动：</strong>科创板第五套标准扩容至AI大模型企业，国家算力网战略推进。</p>
<p><strong>2. 产业驱动：</strong>大模型商业化加速，AI算力需求指数级增长。</p>
```

### Tab 2: 头部公司

#### `<!-- FILL_SECTOR_OPTIONS -->`
板块筛选下拉选项：
```html
<option value="科创板">科创板</option>
<option value="创业板">创业板</option>
<option value="主板">主板</option>
```

#### `<!-- FILL_COMPANY_TABLE -->`
公司总表行，每行格式（注意市值金额超过万亿时需加 "万" 单位以便排序）：
```html
<tr>
  <td>1</td>
  <td>中际旭创</td>
  <td>sz300308</td>
  <td>创业板</td>
  <td class="text-right">15,300</td>
  <td class="text-right">~30x</td>
  <td class="text-right">—</td>
  <td>800G/1.6T高速光模块</td>
  <td>全球光模块龙头</td>
</tr>
```

#### `<!-- FILL_COMPANY_DETAILS -->`
每家公司一个详情卡片。格式参考：
```html
<div class="card" id="company-xxgf">
  <div class="company-header">
    <h3>中际旭创</h3>
    <span class="company-code">sz300308</span>
    <span class="company-badge">创业板 · 光模块</span>
  </div>
  <div class="metrics-grid">
    <div class="metric-card">
      <div class="metric-value">15,300亿</div>
      <div class="metric-label">总市值</div>
    </div>
    <div class="metric-card">
      <div class="metric-value">~30x</div>
      <div class="metric-label">PE(TTM)</div>
    </div>
    <div class="metric-card">
      <div class="metric-value">194.96亿</div>
      <div class="metric-label">2026Q1 营收</div>
      <div class="metric-change text-green">+192.12%</div>
    </div>
    <div class="metric-card">
      <div class="metric-value">57.35亿</div>
      <div class="metric-label">2026Q1 净利润</div>
      <div class="metric-change text-green">+262.28%</div>
    </div>
  </div>
  <h4 style="margin:14px 0 8px;color:var(--text-secondary);">竞争优势</h4>
  <ul style="list-style-position:inside;font-size:0.88rem;color:var(--text-secondary);">
    <li>全球1.6T光模块市占率50-70%，客户覆盖英伟达/谷歌/微软</li>
    <li>技术迭代速度快于同业，800G → 1.6T 切换期已确立领先</li>
  </ul>
</div>
```

### Tab 3: 指数成分

#### `<!-- FILL_INDEX_TABLE -->`
```html
<tr>
  <td>中际旭创</td>
  <td>✅</td><td>—</td><td>✅</td><td>—</td><td>人工智能主题指数(930713)第一权重</td><td>✅</td>
</tr>
```
✅ / —  分别表示"是"和"否"。

#### `<!-- FILL_INDEX_INSIGHTS -->`
指数分析要点列表：
```html
<p><strong>沪深300成分股数量：</strong>4家，行业头部已进入大盘蓝筹序列</p>
<p><strong>人工智能主题指数 (930713)：</strong>中际旭创、新易盛、寒武纪合计权重超30%，近6月涨幅超48%</p>
```

### Tab 4: 风险矩阵

#### `<!-- FILL_INDUSTRY_RISKS -->`
行业风险表格行，严重程度用 badge 标识：
```html
<tr>
  <td>中美科技博弈</td>
  <td>美国对华AI芯片/光模块出口管制可能升级</td>
  <td><span class="badge badge-risk-high">🔴 高</span></td>
  <td>硬件层全链条</td>
</tr>
```

#### `<!-- FILL_COMPANY_RISKS -->`
公司层面风险用风险卡片，每个公司一个 risk-item：
```html
<div class="risk-item high">
  <div class="risk-name">中际旭创 — 客户集中度</div>
  <div class="risk-desc">光模块需求高度依赖英伟达及海外云巨头，客户关系波动将直接影响订单</div>
  <div class="risk-level"><span class="badge badge-risk-high">🔴 高</span></div>
</div>
```
risk-item class: `high` / `mid` / `low`

#### `<!-- FILL_RISK_OPP_TABLE -->`
```html
<tr>
  <td>中际旭创</td>
  <td>英伟达供应关系波动</td>
  <td>1.6T全球50%+市占率持续扩大</td>
  <td><span class="badge badge-risk-mid">偏高</span></td>
</tr>
```

### Tab 5: 舆情热度

#### `<!-- FILL_SENTIMENT_OVERVIEW -->`
1-2段描述性文字，无特殊格式。

#### `<!-- FILL_SENTIMENT_TIMELINE -->`
每条舆情一个 sentiment-item：
```html
<div class="sentiment-item">
  <div class="sentiment-date">2026-06-18</div>
  <div class="sentiment-body">
    <div class="title">中际旭创市值+股价双超茅台</div>
    <div class="desc">A股首家市值+股价双超茅台的公司，1.53万亿登顶A股，标志科技股崛起</div>
    <div class="sentiment-tags">
      <span class="badge badge-bullish">利好</span>
      <span class="badge badge-risk-high">重大</span>
      <span class="badge badge-hot-3">🔥🔥🔥 高热</span>
      <span style="font-size:0.78rem;color:var(--text-muted);">长期</span>
    </div>
  </div>
</div>
```

#### `<!-- FILL_SENTIMENT_LINKAGE -->`
舆情-股价联动分析，每个事件一段：
```html
<p><strong>中际旭创双超茅台：</strong>股价当日涨+7.19%至1,367.88元。该事件已充分讨论，短期可能price in。</p>
```

#### `<!-- FILL_SENTIMENT_SCORES -->`
```html
<tr>
  <td>行业整体</td>
  <td>科创板扩容+算力网+业绩爆发</td>
  <td class="text-green">+2.3</td>
  <td>监管从严+估值偏高+美联储</td>
  <td class="text-red">-1.2</td>
  <td><strong>+1.1</strong></td>
</tr>
```

### Tab 6: 综合评估

#### `<!-- FILL_ATTRACTIVENESS -->`
评分项用 score-bar 可视化：
```html
<div class="score-bar-wrap">
  <div class="score-bar-label"><span>成长性</span><span>5/5</span></div>
  <div class="score-bar"><div class="score-bar-fill positive" style="width:100%"></div></div>
</div>
<div class="score-bar-wrap">
  <div class="score-bar-label"><span>确定性</span><span>3/5</span></div>
  <div class="score-bar"><div class="score-bar-fill positive" style="width:60%"></div></div>
</div>
```

#### `<!-- FILL_RECOMMENDATIONS -->`
```html
<tr>
  <td>1</td><td>中际旭创</td>
  <td>⭐⭐⭐ 重点关注</td>
  <td>AI算力产业链确定性最强环节，1.6T全球垄断</td>
</tr>
```

#### `<!-- FILL_TRACKING -->`
```html
<tr><td>英伟达季度出货指引</td><td>季度</td><td>直接影响光模块/芯片订单预期</td></tr>
```

## 关于中国股市颜色约定

- **涨幅 / 利好 → 红色** (var(--red), #e0556a, class: text-green 在A股语境下应为 text-red)
- **跌幅 / 利空 → 绿色** (var(--green), #4caf84)

模板中的 CSS 变量已按此约定设置：
- `.text-green` 实际颜色为绿色(#4caf84)，用于表示下跌/利空
- `.text-red` 实际颜色为红色(#e0556a)，用于表示上涨/利好

注意：在生成时需要反转直觉 — 涨幅用 red 色系，跌幅用 green 色系。
