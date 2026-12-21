# M005 · Gauge Flow Matching（GaugeFM / GFM）

- 转换类型：可行域几何约束生成，旁支
- 证据状态：仅文献
- 实践进度：未开始
- 核对日期：2026-10-10

## 方法与空间

| 字段 | 内容 |
| --- | --- |
| 基础模型 | 一般方法不依赖 foundation encoder；CIFAR-10 实验另从公开预训练 U-Net flow checkpoint 蒸馏。 |
| 输入空间 | 单位球先验及约束域中的训练样本；可有任务条件。 |
| 输出空间 | 满足指定约束的样本，如有界时间序列、矩阵或受约束图像坐标。 |
| 转换模块 | gauge 双射连接可行域与单位球，球内 flow／边界 reflection 后映射回原域。 |
| 群作用与约束 | 主要为紧凸集，并扩展到特定星凸、测地凸集合；不提供 DINO latent 的输入群等变保证。 |
| 数据与训练策略 | 合成分布、机械臂、PEMS-BAY、CIFAR-10；球内速度回归，水印任务另做 teacher／student 蒸馏。具体冻结与配置待实现级核对。 |
| 任务与指标 | 可行率↑、MMD↓、KS statistic↓、FID↓及耗时；需按约束任务分别比较。 |

技术与数据依据[作者提供的 ICLR 2026 正式论文 §4、§7、附录 E](https://www.mhchen.com/papers/GFM.ICLR.26.pdf)。

## 来源与版本

- Xinpeng Li、Enming Liang、Minghua Chen，*Gauge Flow Matching: Efficient Constrained Generative Modeling over General Convex Set and Beyond*；[ICLR 2026 / OpenReview](https://openreview.net/forum?id=vxq1OnaAMq)。
- 本卡使用作者提供的正式 PDF；文件具体修订日期未知，不能用网页更新时间替代论文版本时间。
- [作者主页](https://emliang.github.io/)链接[官方 GFM 代码](https://github.com/icyLee0274/GFM)，可见实现、configs、scripts 与 environment.yml；未运行，代码 commit 未锁定。
- 不与另文 *Gauge Flow Models*（arXiv:2507.13414）混淆。

### 待核验元数据

本卡未逐项锁定以下元数据：

- 模型的完整 checkpoint 标识与预训练配置／目标（如适用），以及对应训练代码 commit。
- 上表列举设置之外的输入／输出精确尺寸、预处理、数据划分与训练超参。
- 逐配置条件变量、整个系统的可逆性条件，以及指标公式／参考统计量。

已明确的字段以表中记录为准；剩余项须在复现前补齐，不能把此卡当作运行配置。

## 结果证据

- 作者报告：可行率、分布质量与效率评估；本卡未摘录数值。
- 本库结果：无，未运行。

## 限制与下一步

其价值是“以几何映射约束转换”的旁支参考，不是现成的 foundation 表征适配方案，也不能推广为任意非凸域的保证。预训练 U-Net 蒸馏不等于 DINO 编码器适配。

未来若借用到表征空间，应另建假设卡：先定义可行域、可计算 gauge 映射及任务价值，再验证可行性与信息损失；当前未建立这条迁移路线的实验证据。
