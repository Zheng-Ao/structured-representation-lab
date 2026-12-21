# M001 · Representation Autoencoders（RAE）

- 转换类型：表征优先的生成桥接背景
- 证据状态：仅文献
- 实践进度：未开始
- 核对日期：2026-10-10

## 方法与空间

| 字段 | 内容 |
| --- | --- |
| 基础模型 | 冻结 DINOv2 with Registers、SigLIP2 或 MAE；主实验使用 DINOv2-B。 |
| 输入空间 | RGB 图像；DINOv2 配置将输入插值到 224，使用 patch tokens。 |
| 输出空间 | DINOv2-B 配置为 256×768 latent tokens，ViT decoder 重建 256×256 图像。 |
| 转换模块 | 先训练 decoder，再在 latent 上训练 LightningDiT／DiT with wide DDT head 的 flow matching 生成器。 |
| 群作用与约束 | 未指定输入群的严格等变保证；这是生成桥接，不是群表示校正。 |
| 数据与训练策略 | ImageNet-1K；encoder 冻结，decoder 使用 L1、LPIPS 与对抗重建目标；生成器另阶段训练。 |
| 任务与指标 | 重建 rFID↓；线性探测 Top-1↑；生成 gFID-50k↓。比较时须固定采样步数、引导、训练预算及参考统计量。 |

以上方法信息见[论文 §3–5、附录 C/D](https://arxiv.org/html/2510.11690v1)。

## 来源与版本

- Boyang Zheng、Nanye Ma、Shengbang Tong、Saining Xie，*Diffusion Transformers with Representation Autoencoders*；[arXiv:2510.11690v1，2025-10-13](https://arxiv.org/abs/2510.11690v1)，Technical Report。
- [作者项目页](https://rae-dit.github.io/)；[官方代码](https://github.com/bytetriper/RAE)。本次未锁定代码 commit、未下载 checkpoint。
- 官方 README 记录 2025 年 12 月代码重构，配置与原论文实验有差异；当前 main 不是原始实验快照。

### 待核验元数据

本卡未逐项锁定以下元数据：

- 模型的完整 checkpoint 标识与预训练配置／目标（如适用），以及对应训练代码 commit。
- 上表列举设置之外的输入／输出精确尺寸、预处理、数据划分与训练超参。
- 逐配置条件变量、整个系统的可逆性条件，以及指标公式／参考统计量。

已明确的字段以表中记录为准；剩余项须在复现前补齐，不能把此卡当作运行配置。

## 结果证据

- 作者报告：项目页提供 ImageNet 重建与生成结果；此卡不摘录性能数值，避免脱离具体配置比较。
- 本库结果：无，未运行。

## 限制与下一步

重建能力不等于逐像素无损。噪声增强、高维 latent 的模型宽度与噪声日程都需要匹配。不能从 RAE 推出 DINO 已天然等变。

未来若复现：先固定代码、权重和统计量，只做小样本重建与 frozen-feature baseline，再评估是否值得训练生成器；该计划尚未执行。
