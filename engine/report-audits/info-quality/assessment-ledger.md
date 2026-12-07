# 信息质量评估台账

> 运行日期：2026-12-07　|　评估范围：全项目 21 个主题
> 数据来源：info_quality_check.py 程序化判定（《信息质量评估提示词体系》可执行子集）

## 四维度量化指标（修复前）

| 维度 | 指标 | 实测值 | 门槛 | 判定 |
|---|---|---|---|---|
| 完整性 | 必需要素覆盖率 | 100.0% | ≥ 95% | 达标 |
| 完整性 | 完整主题数 | 21/21 | — | — |
| 一致性 | 矛盾/口径问题数 | 0 | = 0 | 达标 |
| 一致性 | 逻辑断层数 | 0 | — | — |
| 准确性 | 来源标注覆盖率 | 94.1% | ≥ 20% | 达标 |
| 准确性 | 语义目标完成度（向 100%，单独公示） | 94.1% | 目标 100%（不阻断） | — |
| 准确性 | 过期未标注报告数 | 0 | = 0 | 达标 |
| 关联性 | 重复冗余率 | 0.2% | ≤ 10% | 达标 |
| 关联性 | 跨报告事实重复率 | 1.6% | ≤ 10% | 达标 |
| 完整性 | 空模块占比 | 0.0% | ≤ 20% | 达标 |
| 关联性 | 归属错误数 | 0 | = 0 | 达标 |
| 关联性 | 交叉引用有效率 | 100.0% | = 100% | 达标 |
| 问题分布 | P0 / P1 / P2 | 0 / 0 / 6 | — | — |

## 问题明细

| 编号 | 级别 | 主题 | 位置 | 位置描述 | 判定依据 | 修复规范 | 状态 |
|---|---|---|---|---|---|---|---|
| C-03 | P2 | 05-industry-autonomous | 05-industry-autonomous/reports/2026-11-industry-autonomous.md | 跨文档重复 | 约 715 字的段落与 06-industry-technology/reports/2026-12-industry-technology.md 相似度 ≥ 80%，疑似研究正文交叉重复，建议确认是否需保留 | S-02 | 待处理 |
| C-03 | P2 | 05-industry-autonomous | 05-industry-autonomous/reports/2026-12-industry-autonomous.md | 跨文档重复 | 约 715 字的段落与 06-industry-technology/reports/2026-12-industry-technology.md 相似度 ≥ 80%，疑似研究正文交叉重复，建议确认是否需保留 | S-02 | 待处理 |
| C-03 | P2 | 08-visa-immigration | 08-visa-immigration/reports/2026-12-visa-immigration.md | 跨文档重复 | 约 250 字的段落与 09-politics-law/reports/2026-12-politics-law.md 相似度 ≥ 80%，疑似研究正文交叉重复，建议确认是否需保留 | S-02 | 待处理 |
| C-03 | P2 | 16-exit-transition-return | 16-exit-transition-return/reports/2026-12-exit-transition-return.md | 跨文档重复 | 约 299 字的段落与 17-migration-compliance/reports/2026-12-migration-compliance.md 相似度 ≥ 80%，疑似研究正文交叉重复，建议确认是否需保留 | S-02 | 待处理 |
| C-16 | P2 | 08-visa-immigration | 08-visa-immigration/data/visa_immigration_indicator_registry.md | 来源质量扩展列 | v2 活值表缺来源质量扩展列：来源类型/独立性/转述层级 | S-06 | 待处理 |
| C-16 | P2 | 08-visa-immigration | 08-visa-immigration/data/visa_immigration_indicator_registry.md | 来源质量扩展列 | v2 活值表缺来源质量扩展列：来源类型/独立性/转述层级 | S-06 | 待处理 |
