# 广告收入分析流程

适用于 AdSense、Adsterra 和其他广告网络。

默认币种：USD

## 必需导出维度

导出数据时尽量包含：

- date
- domain
- placement
- country
- device format
- operating system
- browser

如果平台支持，也导出：

- page URL
- ad unit
- revenue
- impressions
- clicks
- CTR
- CPM / RPM

## 核心指标

```text
CTR = clicks / impressions
CPM = revenue / impressions * 1000
Daily revenue = 按 date 汇总 revenue
Monthly run rate = 日均 revenue * 30
```

如果平台报告的是 page views 而不是 ad impressions，则使用 RPM。

## 分析顺序

1. Domain
   - 哪个站点真正赚钱？
   - 哪个站点有流量但收入弱？

2. Country
   - 哪些国家 CPM 高？
   - 哪些国家 impressions 多但 CPM 低？

3. Device
   - mobile 是否贡献主要 impressions？
   - desktop 是否单价更高？

4. Placement
   - 哪个广告位赚钱且 CTR 不异常？
   - 哪个广告位有 impressions 但没有收入？

5. Date
   - 增长是稳定趋势，还是单日噪音？
   - 是否有某个站点、模板、广告位改动造成明显变化？

6. Page / Query
   - 哪类页面产生收入？
   - 哪类 query 值得继续扩展页面？

## 输出模板

```text
周期：
广告网络：
域名：

摘要：

收入最高的 segment：

较弱的 segment：

风险 / 异常：

下一步测试：

保留：

修改：

停止：
```

## 决策规则

- 如果收入上升但 CTR 异常高，检查广告位质量。
- 如果 impressions 上升但 CPM 下降，检查 country 和 device mix。
- 如果页面有高 GSC impressions 但广告收入弱，检查页面布局和用户意图。
- 如果某个 cluster 能赚钱，先检查 indexing 质量，再生产相邻页面。
- 如果广告位伤害用户体验，即使短期收入上升，也应该移除或减弱。
