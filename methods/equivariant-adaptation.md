# M002 · Equivariant Adaptation of Large Pretrained Models

- 转换类型：输入规范化＋姿态先验正则化
- 证据状态：仅文献
- 实践进度：未开始
- 核对日期：2026-10-10

## 方法与空间

| 字段 | 内容 |
| --- | --- |
| 基础模型 | ResNet50、ViT-Base、Mask R-CNN、SAM；点云实验涉及 PointNet、DGCNN。不是 DINO latent 方案。 |
| 输入空间 | 图像／点云，经学习的 canonicalization 变换到规范姿态。 |
| 输出空间 | 分类预测、分割掩码或点云任务输出；需要空间输出时变回原坐标。 |
| 转换模块 | 小型等变规范化网络，配合数据集姿态先验正则，减小规范输入与预训练分布的偏移；不用 flow。 |
| 群作用与约束 | 分类图像实验 C8、实例分割 C4、点云 SO(3)。分类可采用不变输出；分割要求输出随输入变换。 |
| 数据与训练策略 | CIFAR10/100、STL10 分类联合训练／微调；COCO2017 实例分割冻结主模型，只训练规范化模块。点云 ModelNet40／ShapeNet-Part 的逐配置冻结策略待核清。 |
| 任务与指标 | 分类 Top-1↑（原始与群平均）；分割 mask-mAP↑；点云 accuracy↑／part mIoU↑。SAM 评估采用真值框条件。 |

方法、数据与协议见[论文 §2–4、表2–4](https://arxiv.org/html/2310.01647v2)，以及[作者对规范化流程的说明](https://mila.quebec/en/article/how-to-make-your-foundation-model-equivariant)。

## 来源与版本

- Arnab Kumar Mondal、Siba Smarak Panigrahi、Oumar Kaba、Sai Rajeswar Mudumba、Siamak Ravanbakhsh；[NeurIPS 2023 正式记录，卷36](https://proceedings.neurips.cc/paper_files/paper/2023/hash/9d5856318032ef3630cb580f4e24f823-Abstract-Conference.html)。姓名采用正式 proceedings 写法。
- [arXiv:2310.01647v2，2023-10-29](https://arxiv.org/abs/2310.01647v2)；[官方 equiadapt 仓库](https://github.com/arnab39/equiadapt)。当前仓库包含后续工作，代码 commit 未锁定。
- 与本库的关系：展示用外部结构模块利用已有模型的路线，不要求在 latent 上训练 flow。

### 待核验元数据

本卡未逐项锁定以下元数据：

- 模型的完整 checkpoint 标识与预训练配置／目标（如适用），以及对应训练代码 commit。
- 上表列举设置之外的输入／输出精确尺寸、预处理、数据划分与训练超参。
- 逐配置条件变量、整个系统的可逆性条件，以及指标公式／参考统计量。

已明确的字段以表中记录为准；剩余项须在复现前补齐，不能把此卡当作运行配置。

## 结果证据

- 作者报告：见正式论文任务表；本卡未摘录数值。
- 本库结果：无，未运行。

## 限制与下一步

依赖明确的群作用和规范化性质；图像重采样、对称姿态歧义及连续旋转优化影响实际表现。不能把所有实验写成冻结 backbone。

未来先核对具体实验配置与论文版本，再比较原模型、数据增强和规范化方案；同时测任务性能及变换一致性。
