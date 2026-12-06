# Changelog / 变更记录

All notable changes to this project are documented here. 本项目所有重要变更均记录于此。

## [0.1.0] - 2026-12-07 (Asia/Shanghai)

### Added / 新增

- Initial candidate-topic scaffold for Physics: metamaterials, transformation optics and metasurfaces (Pendry / Smith / Capasso).
- 物理学候选课题初始脚手架：超材料、变换光学与超表面（Pendry / Smith / Capasso）。
- Bilingual README: README.md (Chinese) and README.en.md (English), aligned section by section.
- 双语 README：README.md（中文）与 README.en.md（英文），章节逐条对齐。
- Lean 4 open-problem stub Topic.lean (namespace NobelDaily; sorry marks an unfinished proof).
- Lean 4 开放命题占位文件 Topic.lean（namespace NobelDaily；sorry 标记未完成证明）。
- Lake configuration lakefile.toml and pinned lean-toolchain (leanprover/lean4:v4.37.0-rc1).
- Lake 工程配置 lakefile.toml 与锁定工具链 lean-toolchain（leanprover/lean4:v4.37.0-rc1）。

### Notes / 说明

- The possible-award framing is a selection judgment based on public visibility and influence; it is not an award prediction and does not represent original research.
- “有望获奖”为基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果。
- The cloud runtime has no Lean toolchain or Mathlib cache; lake build is not guaranteed to pass, and sorry does not mean a completed proof.
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；sorry 不代表已完成证明。
