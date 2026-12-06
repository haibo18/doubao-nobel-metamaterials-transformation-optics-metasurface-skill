# 超材料、变换光学与超表面：人工结构材料参数工程、负折射、坐标变换光学与相位不连续平板光学

- 日期 / date: 2026-12-07 06:09 (Asia/Shanghai)
- 学科 / field: Physics（物理学）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

自然材料的电磁响应由介电常数 ε 与磁导率 μ 决定，其取值范围受限于天然物质；超材料（metamaterials）由亚波长尺度的人工“元原子”周期或非周期排列构成，可在宏观上实现天然材料不具备的有效 ε、μ 张量（包括同时为负的情形），从而在亚波长尺度上调控电磁波传播。

早期理论可追溯到苏联物理学家 Victor Veselago 于 1968 年对负折射率平板的理论分析。1990 年代末至 2000 年代初，John B. Pendry（帝国理工学院伦敦，理论固态物理讲席教授）先后提出线栅结构实现负有效介电常数（1996）、开口谐振环（split-ring resonator, SRR）实现负有效磁导率（1999），并在 2000 年提出负折射平板“完美透镜/超透镜”构想；David R. Smith（杜克大学）与合作者在微波段制备出同时具有负磁导率与负介电常数的复合介质（Smith, Padilla, Vier, Nemat-Nasser, Schultz, Phys. Rev. Lett. 84:4184–4187, 2000），并由 Shelby、Schultz、Smith 在 2001 年实验观测到负折射。

2006 年，Pendry、Schurig 与 Smith 在 Science 312:1780–1782 发表《Controlling electromagnetic fields》，基于 Maxwell 方程在坐标变换下的形式不变性建立变换光学（transformation optics）：把希望的场线几何映射为空间分布的材料参数张量；同期 Ulf Leonhardt 在 Science 312:1777–1780 独立提出基于保角映射的几何光学对应。随后 Smith 组在微波段演示了绕射隐身斗篷（Schurig, Mock, Justice 等, Science 314:977–980, 2006）。

在二维方向，Federico Capasso（哈佛大学工程与应用科学学院，Robert L. Wallace 应用物理学讲席教授）课题组于 2011 年在 Science 334(6054):333–337 发表《Light Propagation with Phase Discontinuities: Generalized Laws of Reflection and Refraction》，以 V 型光学天线阵列在界面引入突变相位，导出广义折反射定律，开创超表面（metasurface）方向；其后进一步展示无像差超薄平面透镜与轴锥镜等平面光子器件。

荣誉与认可（仅列已核实记录）：Pendry 获 2014 年 Kavli 纳米科学奖、2024 年京都奖先端技术部门、2025 年英国皇家学会 Copley 奖章；Pendry、Schultz 与 Smith 因负折射的预测与发现入选 2023 年 Clarivate 引文桂冠奖（物理学）。该方向长期被多家诺奖观察机构列为高影响力候选，但截至本仓库建立尚未获得诺贝尔奖。

## 待解命题

核心开放问题：在给定目标坐标映射（或目标波前/场线几何）与亚波长人工结构约束下，如何判定所需的有效介电张量与磁导率张量可被实际结构实现，并在尽可能宽的频段内以低损耗、可制造的方式落地。

朴素表述：

- 变换光学把坐标变换 x → x′ 下 Maxwell 方程的形式不变性，翻译为位置 r 处随空间变化的材料参数 ε(r)、μ(r)；
- 对超表面，界面处的相位梯度 ∇Φ(r_s) 替代体材料中的渐变相位，进入广义 Snell 定律，决定异常反射/折射方向；
- 待形式化的命题包括：目标张量在指定元原子构型族中的可实现域、宽带与低损耗实现的边界条件，以及平面超表面替代三维超材料后在相位、振幅、偏振调控上的可达范围。

本仓库的 Lean 4 文件仅给出开放命题占位（candidateStatement : Prop := True），theorem candidate 以 sorry 标记为未完成证明，不代表该命题已被证明。

## 预期贡献

若相关实现条件与可实现域被系统刻画，预期价值包括：

- 理论上：把变换光学的坐标映射—材料参数对应关系与超表面相位不连续模型纳入统一的有效介质与波前设计框架；
- 器件与工艺上：支撑平面超构透镜（metalens）、超薄偏振元件、平面光束整形与波前调控器件向消费电子成像、通信与传感方向的可制造化；
- 跨学科延伸：超材料思想已延伸至声学、弹性波与热输运等波动物理领域。

## 局限与风险

- 证据边界：负折射、微波隐身斗篷与超表面广义折反射定律已有实验验证，但可见光频段的低损耗、宽带、大口径器件仍是工程与材料难点；超透镜的亚波长成像在实际损耗与制备精度上受限。
- 争议与开放难点：三维超材料在光学频段的本征损耗、结构复杂度与半导体工艺兼容性；变换光学设计到可加工元原子结构之间的逆向设计仍高度依赖数值优化。
- 选题性质：本课题“有望获奖”是基于公开研究热度、引文影响力与既有里程碑/荣誉的选题判断，不构成获奖预测，也不代表本仓库提出了原创科研结论。
- 相邻边界：本仓库聚焦人工结构材料参数工程、负折射、坐标变换光学与二维超表面；已单独建档的“拓扑光子学”关注光子晶体/耦合谐振器中的拓扑能带与边缘态，二者主线不同。本方向与已获诺贝尔奖的巨磁阻（2007）、石墨烯（2010）等方向不重复。

## 关键资料 References

1. Pendry J. B., Schurig D., Smith D. R., “Controlling Electromagnetic Fields”, Science 312:1780–1782 (2006). https://www.science.org/doi/10.1126/science.1125907
2. Yu N., Genevet P., Kats M. A., Aieta F., Tetienne J.-P., Capasso F., Gaburro Z., “Light Propagation with Phase Discontinuities: Generalized Laws of Reflection and Refraction”, Science 334(6054):333–337 (2011). https://www.science.org/doi/10.1126/science.1210713
3. Capasso Group 出版物页（2011 广义折反射定律论文）. https://capasso.seas.harvard.edu/publications/light-propagation-phase-discontinuities-generalized-laws-reflection-and
4. “Advances and Frontiers in Metamaterials”, Frontiers in Materials (2021)（含 Smith 组 2000 年复合介质与负折射综述）. https://www.frontiersin.org/articles/10.3389/fmats.2021.685025/full
5. “Bending the laws of optics with metamaterials: an interview with John Pendry”, National Science Review 5(2):200 (2017). https://academic.oup.com/nsr/article/5/2/200/4209243
6. Royal Society, 2025 Medals and Awards Recipients（Pendry 获 2025 Copley 奖章）. https://www.royalsociety.org/news/2025/08/medals-and-awards-recipients-2025/
7. “Metamaterials: From fundamental physics to intelligent design”, Interdisciplinary Materials (2022)（超表面与超构透镜综述）. https://onlinelibrary.wiley.com/doi/10.1002/idm2.12049

## 仓库结构

- README.md：中文摘要（本文件）
- README.en.md：与中文章节逐条对齐的英文摘要
- Topic.lean：Lean 4 开放命题占位（namespace NobelDaily；sorry 为未完成证明）
- lakefile.toml：Lake 工程配置，默认目标与 lean_lib 名为 NobelDaily
- lean-toolchain：Lean 4 工具链版本锁定
- .gitignore：忽略构建产物与清单文件
- CHANGELOG.md：版本变更记录（中英双语）

## 许可

本仓库代码与文档按 Apache-2.0 许可发布。References 中第三方文献版权归原出版方所有，本仓库仅作学术引用与链接。

## 诚实边界与未验证声明

- 本仓库不存储或提交任何凭证、token 或密码。
- 云端运行环境未安装 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；Topic.lean 中的 sorry 不代表已完成证明，文件未在云端编译验证。
- “有望获奖”仅为基于公开热度与影响力的选题判断，不构成对任何机构或个人的获奖预测，不代表原创科研成果；事实性表述以上述 References 可追溯来源为准。
