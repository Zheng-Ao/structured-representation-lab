# M004 · Hyperspherical Autoencoder（HAE）

- 转换类型：重建适配＋球面潜空间生成
- 证据状态：仅文献
- 实践进度：未开始
- 核对日期：2026-10-10

## 方法与空间

| 字段 | 内容 |
| --- | --- |
| 基础模型 | DINOv3-L；冻结 Transformer 主干，训练分层卷积 patch embedding。 |
| 输入空间 | RGB 图像，ImageNet 256×256 设置。 |
| 输出空间 | 可解码 latent；生成过程使用逐 patch 球面的乘积流形。 |
| 转换模块 | 可训练卷积 stem、DC-AE 式 decoder、方向余弦对齐；后续 LightningDiT-XL 进行 Riemannian flow matching。 |
| 群作用与约束 | 球面切向速度及径向惩罚；这是潜空间几何约束，不是已知输入旋转群表示。 |
| 数据与训练策略 | ImageNet-1K；初期训练 stem 和 decoder，使用对齐、L1 与感知目标；后续冻整个 encoder，做 decoder 对抗适配与 latent smoothing，再训练生成器。 |
| 任务与指标 | 重建 rFID↓／PSNR↑；生成 gFID↓；线性探测检验语义保留。重建与生成质量需分别评估。 |

方法与实验见[论文 §3–4](https://arxiv.org/html/2601.22904v2)。

## 来源与版本

- Hun Chang、Byunghee Cha、Jong Chul Ye，*Hyperspherical Autoencoder for High-Fidelity Image Reconstruction and Generation*；[arXiv:2601.22904v2，2026-05-09](https://arxiv.org/abs/2601.22904v2)。
- [v1](https://arxiv.org/abs/2601.22904v1) 使用 DINO-SAE 题名；本卡采用 v2，不混用旧标题和新实验。
- [官方仓库](https://github.com/wkdgnsgo/HAE)与[README](https://raw.githubusercontent.com/wkdgnsgo/HAE/main/README.md)已核对；目录完整浏览未成功，可运行训练代码和权重的完整发布状态尚未确认。代码 commit 未锁定。

### 待核验元数据

本卡未逐项锁定以下元数据：

- 模型的完整 checkpoint 标识与预训练配置／目标（如适用），以及对应训练代码 commit。
- 上表列举设置之外的输入／输出精确尺寸、预处理、数据划分与训练超参。
- 逐配置条件变量、整个系统的可逆性条件，以及指标公式／参考统计量。

已明确的字段以表中记录为准；剩余项须在复现前补齐，不能把此卡当作运行配置。

## 结果证据

- 作者报告：包含重建、生成与平滑消融；本卡未摘录数值。
- 本库结果：无，未运行。

## 限制与下一步

不能把“方向对齐”当作无损保留，也不能把球面结构当作输入旋转等变。平滑存在重建与生成的取舍。

先核对官方实现与 checkpoint，再考虑最小重建和语义保留检查。若要研究旋转群作用，须另设明确的 `T_g`、`ρ_g` 与可证伪指标；原文的球面生成并未替代该工作。
