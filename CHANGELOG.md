# 变更日志 / Changelog

本项目遵循语义化版本 / This project follows Semantic Versioning.

## 0.1.0 - 2026-12-04

### 新增 / Added

- 建立肠道微生物组与宿主代谢/免疫互作课题的中英双语摘要仓库。
- Added bilingual abstract repository for the gut microbiome and host metabolism/immunity topic.
- 加入 Lean 4 开放命题 stub（`Topic.lean`），`namespace NobelDaily`，`sorry` 为未完成证明。
- Added Lean 4 open-conjecture stub (`Topic.lean`) under `namespace NobelDaily`; `sorry` marks an unfinished proof.
- 加入 Lake 工程配置、工具链 `leanprover/lean4:v4.37.0-rc1` 与忽略规则。
- Added Lake configuration, toolchain `leanprover/lean4:v4.37.0-rc1` and ignore rules.

### 说明 / Notes

- 选题判断不构成获奖预测；云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过。
- Selection is not a prize prediction; the cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed to pass.
