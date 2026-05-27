# infopoke.net 30 天增长计划

更新时间：2026-05-27  
默认币种：USD

## 当前基线

Adsterra 截图基线：

```text
周期：2026-05-23 至 2026-05-27
Impressions：3,038
Clicks：45
CTR：1.481%
CPM：$0.915
Revenue：$2.78
日均收入：约 $0.56
```

历史 SEO 记忆基线：

```text
infopoke.net：历史捕获的 3 个月 GSC 快照为 9,990 clicks / 2.36M impressions / 11.6 average position
```

这条历史数据需要刷新验证，不能直接当作当前状态。

## 目标

把 `infopoke.net` 做成第一个可复制的现金流样板站。

收入阶梯：

```text
Phase 1：稳定超过 $1/day
Phase 2：达到 $10/day
Phase 3：达到 $50/day
```

30 天目标是完成 Phase 1，并找到通往 Phase 2 的清晰路径。

## 第 1 周：测量和基线

目标：先知道什么在工作，再做改动。

任务：

- 按 domain、placement、country、device、OS、browser、date 导出 Adsterra 数据。
- 如果站点启用了 AdSense，同步导出 AdSense 数据。
- 导出 GSC 最近 28 天和最近 3 个月的 top pages / top queries。
- 找出点击最多的 20 个页面。
- 找出 impressions 高但 CTR 低的 20 个页面。
- 找出搜索位置不错但广告变现弱的页面。
- 记录当前广告位和页面模板。

交付物：

- `opc/reports/infopoke-adsterra-baseline.md`
- `opc/reports/infopoke-gsc-baseline.md`
- 20 个优先优化页面列表

## 第 2 周：已有页面优化

目标：先提升已经有搜索曝光的页面。

任务：

- 更新 20 个高 impressions、低 CTR 页面的 title 和 meta description。
- 从高流量页面给目标页面补内链。
- 改善首屏结构，但不伤害可用性。
- 在搜索意图支持时添加 FAQ block。
- 检查 canonical、schema、breadcrumbs 和 indexability。
- 在测量稳定前避免大规模改模板。

交付物：

- 20 页改动日志
- title / description before-after 表
- GSC 标注日期

## 第 3 周：变现测试

目标：知道哪些广告位和受众真正付费。

任务：

- 按 country 和 device 比较 Adsterra 表现。
- 比较 placement 表现。
- 每次只测试一个保守的广告位改动。
- 保持用户体验，避免伤害 SEO。
- 如果 AdSense 同时启用，按页面组对比 AdSense 和 Adsterra 表现。

交付物：

- placement 测试日志
- country / device RPM 记录
- keep / change / remove 建议

## 第 4 周：程序化扩张

目标：建立可复制页面生产闭环。

候选页面集群：

- Pokemon by generation
- Pokemon by type
- legendary / mythical pages
- starter Pokemon pages
- shiny pages
- evolution chains
- abilities
- moves
- game-specific pages
- comparison pages

任务：

- 只选一个 cluster。
- 建一个页面模板。
- 如果数据质量足够，生成 30-100 个页面。
- 从已有相关页面补内链。
- 提交 sitemap / 在合适场景请求 indexing。
- 跟踪 impressions 和 indexing。

交付物：

- 一个页面模板
- 一个生成页面集群
- indexing log
- 下一个 cluster 建议

## 每周复盘问题

1. 日收入是否接近或超过 $1/day？
2. impressions 是否增长，CTR 是否没有明显崩掉？
3. 哪个 country / device / placement 在产生收入？
4. 哪种页面类型值得继续生产？
5. 什么应该沉淀成 SOP 或 skill？
6. 本周有哪些内容可以用 Moon 公开发布？

## 30 天内不要做

- 不要重设计整个站。
- 不要同时开三个新站点方向。
- 不要因为单日 spike 判断成功。
- 不要为了短期收入牺牲搜索可用性。
- 不要在模板和 index 质量没检查前大规模生成页面。
