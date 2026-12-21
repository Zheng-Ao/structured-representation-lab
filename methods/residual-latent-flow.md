# M003 · Residual Latent Flow（RLF）

- 转换类型：已知群表示下的潜变量残差校正
- 证据状态：仅文献
- 实践进度：未开始
- 核对日期：2026-10-10

## 方法与空间

| 字段 | 内容 |
| --- | --- |
| 基础模型 | NFT（Neural Fourier Transform）框架的 ViT encoder／decoder；先训练 ERL autoencoder，非 DINO 实验。 |
| 输入空间 | 同一对象的配对视图及已知变换 `g`；source latent 为 `ρ(g)Φ(x)`。 |
| 输出空间 | 与目标视图编码 `Φ(g·x)` 对齐的 latent，再由 decoder 输出图像。 |
| 转换模块 | 以配对 latent 构造 flow matching 路径，学习校正流；不是简单从独立高斯噪声生成图像。 |
| 群作用与约束 | SO(2)／SO(3)，使用解析群表示，包括 Wigner D 分块；关注经验错位与视角合成质量。 |
| 数据与训练策略 | ABO-Material、ModelNet10-SO(3)、ComplexBRDFs 等；先训练 autoencoder，再冻 encoder 训练 flow，最后冻 encoder／flow、仅微调 decoder。 |
| 任务与指标 | 新视角合成：PSNR↑、LPIPS↓；latent／像素误差↓；附加旋转估计角度误差↓。 |

方法和阶段见[论文 §3、§4、附录 A/F/G](https://arxiv.org/html/2605.30705v2)。该文还包含 RotatedMNIST、SmallNORB 及 day-to-night 外观变化设置；不能将不同设置统称任意自然图像的精确群作用。

## 来源与版本

- Sunghyun Kim、Jaehoon Hahm、Jeongwoo Shin、Joonseok Lee，*Equivariant Latent Alignment via Flow Matching under Group Symmetries*；[arXiv:2605.30705v2，2026-06-02](https://arxiv.org/abs/2605.30705v2)。
- [论文链接的官方仓库](https://github.com/jaehoon-hahm/residual-latent-flow)：核对时仅 README、1 次 commit，未见可运行实现。仓库自述 ICML 2026；本卡技术描述以 arXiv v2 为准。未锁训练代码 commit。

### 待核验元数据

本卡未逐项锁定以下元数据：

- 模型的完整 checkpoint 标识与预训练配置／目标（如适用），以及对应训练代码 commit。
- 上表列举设置之外的输入／输出精确尺寸、预处理、数据划分与训练超参。
- 逐配置条件变量、整个系统的可逆性条件，以及指标公式／参考统计量。

已明确的字段以表中记录为准；剩余项须在复现前补齐，不能把此卡当作运行配置。

## 结果证据

- 作者报告：配对校正减小错位并改善合成；本文未摘录数值。
- 本库结果：无；代码尚未完整发布，未复现。

## 限制与下一步

论文报告端到端联合训练不稳定，采用分阶段训练。其经验改善不证明 frozen encoder 对所有输入严格等变，更不证明 DINO 可直接套用。

本库分析：在相同条件、同一时间区间下，同一确定性可逆 ODE 流不能把多个不同起点精确合并为同一点；不同条件下的流不能直接套用此结论。latent 碰撞的歧义也不会被 flow 名称自动解决。分布拟合、随机性与逐样本确定性群作用必须区分，参见[理论边界](../docs/conceptual-boundaries.md)。

下一步先等待／核验实现；若另设计 DINO 迁移，应新建假设卡，并单独检查输入信息、条件变量、群复合与任务指标。
