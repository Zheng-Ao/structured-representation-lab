# 文献索引

核对日期统一为 **2026-10-10**。以下均查阅一手来源，均未在本库复现。代码可见性按核对时状态记录；“有仓库”不等于“实现完整可运行”。

| ID | 论文与锁定版本 | 类型与方法卡 | 官方代码状态 |
| --- | --- | --- | --- |
| L001 | [Diffusion Transformers with Representation Autoencoders，2510.11690v1，2025-10-13](https://arxiv.org/abs/2510.11690v1) | [RAE：生成桥接](../methods/rae.md) | [RAE](https://github.com/bytetriper/RAE)，实现可见；README 提示后续重构／配置差异 |
| L002 | [Equivariant Adaptation of Large Pretrained Models，NeurIPS 2023](https://proceedings.neurips.cc/paper_files/paper/2023/hash/9d5856318032ef3630cb580f4e24f823-Abstract-Conference.html)；[2310.01647v2，2023-10-29](https://arxiv.org/abs/2310.01647v2) | [输入规范化](../methods/equivariant-adaptation.md) | [equiadapt](https://github.com/arnab39/equiadapt)，现含后续工作，需锁论文对应配置 |
| L003 | [Equivariant Latent Alignment via Flow Matching under Group Symmetries，2605.30705v2，2026-06-02](https://arxiv.org/abs/2605.30705v2) | [RLF：NFT／ViT latent 校正](../methods/residual-latent-flow.md) | [官方仓库](https://github.com/jaehoon-hahm/residual-latent-flow)，仅 README，未见可运行实现 |
| L004 | [Hyperspherical Autoencoder for High-Fidelity Image Reconstruction and Generation，2601.22904v2，2026-05-09](https://arxiv.org/abs/2601.22904v2) | [HAE：DINOv3 适配与球面生成](../methods/hae.md) | [HAE](https://github.com/wkdgnsgo/HAE)，README 已读，完整发布状态未确认 |
| L005 | [Gauge Flow Matching: Efficient Constrained Generative Modeling over General Convex Set and Beyond，ICLR 2026](https://openreview.net/forum?id=vxq1OnaAMq)；[作者 PDF](https://www.mhchen.com/papers/GFM.ICLR.26.pdf)，修订日期未知 | [几何约束旁支](../methods/gauge-flow-matching.md) | [GFM](https://github.com/icyLee0274/GFM)，实现目录可见，未运行 |

## 核验记录与版本陷阱

- **RAE**：读取 arXiv 版本记录、正文 §3–5／附录及官方 README。预训练表征可用于生成，不代表无损、严格等变或已经在本库复现。
- **Equivariant Adaptation**：核对正式 proceedings 与 v2 正文。核心是输入 canonicalization 和姿态先验；不同任务的冻结策略不同，点云配置尚待逐项核清。
- **RLF**：v2 §3.3 明确 NFT／ViT autoencoder 与分阶段训练。当前官方仓库仅 README；论文“代码可用”的文字不能替代实现检查。没有 DINO 实验依据。
- **HAE**：v1 使用 DINO-SAE 题名，v2 已改为 HAE；不把旧标题与新内容混用。球面几何约束不能自动推出输入群等变。
- **GaugeFM**：以作者正式 PDF 和作者主页的代码链接确认身份。它不是同名相近的 Gauge Flow Models；PDF 修订日期仍未知。

未锁代码 commit 的条目只能用于文献导航；准备复现时必须另外锁定源码、checkpoint、环境与指标协议。新增或更新版本时保留旧版本差异摘要，并标明是否影响原卡片结论。
