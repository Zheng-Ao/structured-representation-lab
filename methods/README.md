# 方法索引

按主要转换类型组织；类型不是必须同时满足的组件清单。

| ID／方法卡 | 转换类型 | 起点 | 关键边界 | 证据状态 |
| --- | --- | --- | --- | --- |
| [M001 · RAE](rae.md) | 表征优先的生成桥接 | 冻结 DINOv2／SigLIP2／MAE | 解码和 latent 生成不证明无损或等变 | 仅文献 |
| [M002 · Equivariant Adaptation](equivariant-adaptation.md) | 输入规范化与预训练模型适配 | 预训练识别模型＋规范化网络 | 不是 latent flow matching | 仅文献 |
| [M003 · Residual Latent Flow](residual-latent-flow.md) | 已知群表示下的 latent 校正 | NFT／ViT autoencoder | 不是 DINO 实验；代码尚未完整发布 | 仅文献 |
| [M004 · HAE](hae.md) | 重建适配与球面生成 | DINOv3-L | v2 已更名；球面不等于输入旋转等变 | 仅文献 |
| [M005 · GaugeFM / GFM](gauge-flow-matching.md) | 可行域几何约束，旁支 | 约束分布；部分任务蒸馏预训练 flow | 非现成 foundation encoder 适配方案 | 仅文献 |

本库没有已复现方法。新增方案使用[假设模板](../templates/hypothesis-card.md)，实际执行另建[实践记录](../templates/reproduction-record.md)。
