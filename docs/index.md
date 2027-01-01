# arXiv 自动驾驶论文

Generated: 2027-01-01 01:04 UTC

当前展示 225 篇论文的最新版本。旧版本只保留 arXiv 链接。

<table style="table-layout: fixed; width: 100%;">
  <colgroup>
    <col style="width: 23%;">
    <col style="width: 13%;">
    <col style="width: 10%;">
    <col style="width: 34%;">
    <col style="width: 20%;">
  </colgroup>
  <thead>
    <tr>
      <th>标题 / 作者</th>
      <th>信息</th>
      <th>关键词</th>
      <th>摘要</th>
      <th>简短总结</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>1. ESD: Beyond Data and Model Scaling for Embodied Self-Driving</strong><br><span>Zixiang Ren, Dongxin Fu, Zhengzhi Yu, Xiaolei Chen, Haifeng Shi, Xucheng Guo, Jinhao Chai, Runxi Zhang, Yongbin Huang, Wenlong Liao, Hui Xue</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-12-30</div><div>2026-12-30</div><div><a href="http://arxiv.org/abs/2612.48132v1">2612.48132v1</a> / <a href="https://arxiv.org/pdf/2612.48132v1">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端（E2E）自动驾驶的规模化通常依赖于扩大数据集规模或增加在线模型容量。然而，在标准的轨迹模仿学习下，每个记录的场景主要由单一执行的自车轨迹进行监督，导致空间背景、短时交通动态以及多目标行为约束未得到充分利用。我们提出了监督效率的概念，即在固定的数据集、感知接口和车载预算下，最大化每帧记录中提取的决策相关学习信号。并将其实例化为 ESD（具身自动驾驶），这是一个基于 64-token 场景瓶颈的紧凑型 BEV 转轨迹规划器。ESD 结合了三种离线集约机制：(i) 非对称的全局 + 导航查询瓶颈（32G+32N），将与路线无关的全局背景与路线锚定的走廊检索分离开来；(ii) 一个轻量级的、仅在训练阶段使用的残差世界模型，它在训练全局查询时，在分离的当前几何结构之上预测短时动态前景演变，且运行零成本；(iii) DriveOptimizer，一种训练后的梯度协调器，它围绕主要的模仿锚点分解辅助运动学、安全性和舒适性目标，以防止轨迹漂移。在 731 万帧规划数据上进行训练，并在 7510 帧的片段不相交基准测试中进行评估，ESD 将 5 秒位移误差（ADE5/FDE5）分别降低了 21.85%/23.47%，并将无碰撞率（NC）提高了 5.62 个百分点（达到 96.74%），且在单张 A100 GPU 上仅包含 1021 万个有效参数，FP32 延迟为 18.23 毫秒。因此，结构化的空间、时间以及梯度层面的监督，显著提高了在固定语料库和几乎不变的在线占用规模下 E2E 规划的准确性和安全性。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶中监督信号利用不足的问题，本文提出了 ESD 框架，通过引入非对称查询瓶颈、训练时残差世界模型以及梯度协调器来优化监督效率。该方法在不增加模型在线计算开销的前提下，显著提升了轨迹规划的精度和安全性，并在大规模数据集上验证了其优越性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>2. LaGym: Optimizing Autonomous Driving through Closed-Loop Interaction with Latent World Models</strong><br><span>Chengen Xie, Haochen Tian, Yihong Xu, Alexandre Boulch, Zhenjie Yang, Hongyang Li, Andrei Bursuc</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-12-30</div><div>2026-12-30</div><div><a href="http://arxiv.org/abs/2612.48061v1">2612.48061v1</a> / <a href="https://arxiv.org/pdf/2612.48061v1">PDF</a></div><div>cs.RO, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">world model, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>潜在世界模型提供了一种预测驾驶行为后果的高效方法。然而，现有的真实世界驾驶数据方法仅将这些预测用于规划，而缺乏用于策略学习的闭环交互。为了弥补这一差距，我们引入了 LaGym，这是首个支持在真实驾驶场景中进行端到端策略学习和闭环交互的潜在世界模型框架。从传感器观测和自身状态出发，端到端策略通过想象的状态反复进行规划。为了训练该框架，我们通过在重建的真实驾驶场景中进行有针对性的轨迹采样构建了 LaGym-Data，提供了动作条件下的传感器序列和离线奖励监督。潜在展开（Latent rollouts）避免了图像合成，从而实现了高效的基于模型的强化学习和测试时优化（TTO）。这两者均利用学习到的动力学和奖励，无需进一步的模拟器交互或外部计算奖励。LaGym 实现了领先的闭环性能，在 HUGSIM 上 HD-Score 达到 42.1，在 AlpaSim nuPlan 上场景得分达到 91.04。它还在 NavSafe-∞ 上取得了 68.98 的驾驶得分，展现了领先的安全关键性能，并在 NAVSIM v1 上取得了 90.9 的 PDMS，表现出具有竞争力的开环性能。代码已在 https://github.com/ChengenXie/LaGym 开源。</td>
      <td style="width: 20%; vertical-align: top;">针对现有自动驾驶方法缺乏潜在世界模型下闭环策略学习的问题，论文提出了 LaGym 框架，通过在重建的真实场景中进行潜在空间下的预测与交互实现端到端策略优化。该方法通过引入动作条件下的离线轨迹数据，无需实时模拟器即可进行高效的基于模型的强化学习，并在多个自动驾驶基准测试中达到了领先水平。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>3. SimpleAD: Exploring Temporal Modeling in Scene-Centric End-to-End Autonomous Driving</strong><br><span>Xiaoyu Li, Jiajia Fu, Xian Wu, Jianyun Xu, Chunyong Hu, Ruihang Li, Zhiqiang Jiang, Sheng Yang, Lijun Zhao, Lining Sun</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-12-29</div><div>2026-12-29</div><div><a href="http://arxiv.org/abs/2612.46121v1">2612.46121v1</a> / <a href="https://arxiv.org/pdf/2612.46121v1">PDF</a></div><div>cs.CV, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>时间建模对于端到端自动驾驶（E2EAD）至关重要，它能够复用历史上下文以实现一致的规划。现有方法通常通过鸟瞰图（BEV）特征或特定于任务的实例查询来整合时间上下文。在本文中，我们提出了 SimpleAD，这是一个以场景为中心且无需感知的 E2EAD 框架，它将潜在场景预测集成到时间驱动策略中。SimpleAD 将环境编码为具有全局上下文的稀疏场景标记，从中轻量级规划解码器可以直接预测未来航点。这种紧凑的设计免去了显式的感知监督，在降低标注成本和推理延迟的同时，减轻了级联感知误差。对于时间建模，SimpleAD 将场景传播表述为一种“预测-更新”估计过程。一个基于动作条件 Transformer 的场景预测器充当潜在世界模型，产生直接为后续时间步规划提供信息的任务相关先验。随后，交叉注意力时间编码器利用当前观测值更新这些先验，产生用于规划和进一步传播的后验场景表示。SimpleAD 仅使用摄像头输入和专家轨迹监督进行训练，在基于 ResNet-34 主干的大规模 NAVSIM 基准测试中，以 86.2 FPS 的速度达到了 86.7 的 PDMS 分数，展现了规划精度与计算效率之间的良好平衡。在使用更强的主干网络时，SimpleAD 在无需感知的方法中达到了最先进的性能，优于许多需要感知监督的方法。在照片级逼真的闭环基准测试中，SimpleAD 也匹配或超越了当前领先的基准模型。</td>
      <td style="width: 20%; vertical-align: top;">本文针对端到端自动驾驶中的时间建模问题，提出了 SimpleAD 这一以场景为中心且无需显式感知监督的框架。该方法通过将场景传播建模为预测-更新过程，利用动作条件 Transformer 实现时序推理，在实现高效规划的同时保持了极高的计算速度。实验结果表明，该模型在多个基准测试中展现了优异的规划精度与性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>4. Scenario-Driven Post-Training of End-to-End Autonomous Driving Models via Dual-Source Trajectory Distillation</strong><br><span>Wei Liu, Fengxiang Guo, Yonggang Liu, Fuxing Wei, Zheng Chen, Bowen Chen</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-12-26</div><div>2026-12-26</div><div><a href="http://arxiv.org/abs/2612.42813v1">2612.42813v1</a> / <a href="https://arxiv.org/pdf/2612.42813v1">PDF</a></div><div>cs.RO, cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>适应复杂的交通交互对于基于视觉的端到端自动驾驶模型来说仍然具有挑战性。虽然修正性后训练可以改善特定场景下的规划表现，但它可能会损害模型先前学到的行为。此外，仅仅增加训练数据量并不一定能改善适应性，而重复计算未改变的规划表示会带来不必要的计算开销。为了应对这些挑战，本文提出了一种场景驱动的后训练框架，集成了交互式场景构建、双源轨迹蒸馏和规划输入重用。ADISS-20套件包含20条系统设计的路线，旨在捕捉多样化的交通交互、不同复杂程度和道路几何形状。来自特权教师的修正与初始模型的预测相结合，以平衡行为适应与保持，同时将冻结的规划表示在优化迭代中进行缓存和重用，以减少冗余计算。所提框架在UniAD上进行了实例化，并在禁用教师的情况下在Bench2Drive v0.0.4上进行了评估。利用仅从15条主动路线收集的11,055个修正样本，ADISS-20修正模型在所有220条路线上实现了44.19的平均驾驶评分，超过了已发表的UniAD参考值38.69分，提升了5.50分。在44条开发路线上的五个本地评估模型中，它达到了47.19的最高驾驶评分，优于46.31的基准以及历史64条路线适应的40.15和37.22分。这些结果通过进度惩罚分解和匹配预算保留分析得到了进一步验证，表明精心设计的交互式场景可以在大幅减少修正数据收集需求的情况下，实现有效的闭环适应。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶模型在复杂交通环境下适应性不足及训练效率低的问题，本文提出了一种场景驱动的后训练框架。该方法通过ADISS-20交互场景集、双源轨迹蒸馏策略及规划输入缓存重用机制，在平衡模型行为保持与适应的同时减少了计算开销。实验结果表明，该框架在显著减少数据需求的前提下，有效提升了自动驾驶模型的规划性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>5. ReSightDrive:Learning from Privileged Futures and Sample Disagreement in World-Action Models</strong><br><span>Yuhao Su, Boyang Jia, Wanjun Du, Jiawei Pan, Yang Li, Shunli Zhang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-12-24</div><div>2026-12-24</div><div><a href="http://arxiv.org/abs/2612.43213v1">2612.43213v1</a> / <a href="https://arxiv.org/pdf/2612.43213v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>基于视频生成的动作世界模型（WAMs）通过联合预测未来场景和自身轨迹，将预训练的视频生成器扩展到了自动驾驶领域。然而，不准确的想象未来可能会误导轨迹生成，且同一场景下重复的轨迹采样在驾驶质量上存在巨大差异。我们提出了 ReSightDrive，这是一个集成了高效动作世界模型与两种新型后训练方法的端到端驾驶系统：想象交换蒸馏（ISD）和基于分歧的学习（LfD）。ISD 旨在将以记录的未来观测为条件的教师模型的规划引导迁移至学生模型。ISD 不仅仅是模仿人类或教师的轨迹，而是在学生自身的生成过程中蒸馏教师的规划行为，从而改善学生基于其想象未来的规划能力。为了更一致地生成高质量轨迹，我们提出了 LfD，通过场景内分歧进行学习。它利用奖励对比来指导策略更新，同时保持策略在不同场景间的相对强度。ReSightDrive 在 NAVSIM 数据集上的同类 WAM 中实现了最先进的性能。它在 navtest 上获得了 92.7 的 PDMS 分数，在 navhard 上获得了 43.5 的 EPDMS 分数，引入 SimScale 数据后这些分数分别提升至 93.3 和 51.9。我们的模型在 PhysicalAI-AV 和 WOD-E2E 上也表现出色，证明了其在不同驾驶数据集上的通用性。</td>
      <td style="width: 20%; vertical-align: top;">针对动作世界模型在轨迹生成中面临的未来预测不准确及采样质量不一致问题，本文提出了 ReSightDrive 系统。该系统通过引入想象交换蒸馏与基于分歧的学习方法，利用教师引导与场景内奖励对比优化规划策略。实验结果表明，该模型在多个自动驾驶基准测试中均达到了领先的性能水平。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>6. ORIGIN-0: Embracing Action-Centric Physical AI Pretraining</strong><br><span>Zikang Zhou, Chantong Wang, Hongxin Chen, Liang Zhong, Yangxin Wu, Ruixiang Sun, Yiming Wan, Bin Zhang, Yi Sun, Kai Liang, Ruoyu Chen, Hua Hu, Xingtai Gui, Chuangrong Chen, Jianming Li, Hao Sun, Haokun Wang, Linjunhao Xiao, Lu Zhang, Wei Zhang, Zhaoyuan Zou, Zichao Guo, Peiliang Li, Xiaozhi Chen</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-12-24</div><div>2026-12-25</div><div><a href="http://arxiv.org/abs/2612.40796v2">2612.40796v2</a> / <a href="https://arxiv.org/pdf/2612.40796v2">PDF</a></div><div class="old-versions">旧版：<a href="http://arxiv.org/abs/2612.40796v1">v1</a></div><div>cs.AI, cs.CV, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">world model, distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>尽管多模态大语言模型（MLLMs）已在数字世界中实现了规模化，但通往物理智能的路径在视觉-语言-动作模型、世界-动作模型和动作条件世界模型之间仍然呈现碎片化。在这种碎片化之下隐藏着一个根本性问题：什么样的学习目标和架构能使物理人工智能（Physical AI）实现规模化？正如以语言为中心的“下一个标记预测”支撑着多模态大语言模型，本研究探讨了物理智能的同等逻辑，即“以动作为中心”的学习。通过在物理交互序列上进行自监督的“下一个潜变量预测”，同时仅解码动作而不生成像素，一种自包含的目标函数在潜空间内统一了表征学习、世界建模和策略预训练——我们将这一范式称为表征-动作-世界（RAW）学习。实现这一原则需要超越数字人工智能抽象的物理原生架构。我们引入了世界 Transformer（WoT），这是一个时空动作骨干网络，具备跨任意传感器的原生 4D 建模、面向可扩展编码的去 ViT 化多模态潜变量融合，以及针对异构实体生成任意维度和可变长度动作块的能力。在此基础上，我们推出了 ORIGIN-0，这是首个在完全端到端机制下从零开始预训练的物理原生基础模型，无需知识蒸馏且为单阶段训练，并由一个整合了 28,000 小时驾驶、操作、导航和自我中心数据的通用数据引擎驱动。ORIGIN-0 在 10 亿参数的紧凑规模下，可在自动驾驶和具身智能应用之间无缝迁移。据我们所知，这是首个在非玩具、多领域物理人工智能基准测试中达到前沿性能的端到端联合嵌入预测架构（JEPA），为不同的任务和实体建立了共享的基础。</td>
      <td style="width: 20%; vertical-align: top;">针对物理人工智能领域缺乏统一可扩展学习范式的问题，本文提出了以动作为中心的 RAW 学习范式，并设计了物理原生架构 World Transformer。通过在 2.8 万小时多模态数据上进行端到端的联合嵌入预测训练，ORIGIN-0 模型在自动驾驶和具身智能任务中展现了高效的迁移能力与前沿性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>7. AutoSandbox: Driving Logs as Sandboxes for Efficient Reinforcement Learning of End-to-End Driving</strong><br><span>Zhidong Wang, Qihang Huang, Yangang Ren, Zirui Li, Zhan Chen, Han Yu, Chen Lv</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-12-23</div><div>2026-12-23</div><div><a href="http://arxiv.org/abs/2612.38555v1">2612.38555v1</a> / <a href="https://arxiv.org/pdf/2612.38555v1">PDF</a></div><div>cs.RO, cs.LG</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶主要依赖于对专家日志的模仿，这种范式存在分布偏移、因果混淆和示范不完美等问题。强化学习（RL）有望在不继承专家偏差的情况下实现闭环鲁棒性，但受限于大规模闭环交互的高昂成本。我们转而直接在日志本身上构建闭环：AutoSandbox 将标注的驾驶日志编译为包含反应式交通、可验证奖励和可重置状态的验证任务，通过在特征空间进行观测渲染，使大规模闭环强化学习成为可能。DMR-PPO（关键时刻重置 PPO）将特权标注保留在学习器内部：它在日志中的关键时刻之前重启训练，并将标注引导至评价器，同时对重启引入的偏差给出了形式化的界限。在 Bench2Drive 基准测试中，使用来自两种不同驾驶风格专家和两种感知预训练范式的日志进行评估，在预训练的感知骨干网络上从零开始进行强化学习，首次在不使用模仿学习的情况下，使端到端策略达到接近最先进水平（24个GPU小时内成功率达75.9%，驾驶得分为90.4），而对 TransFuser++ 进行强化学习后训练则将其驾驶得分从84.2提升至89.8。案例研究进一步表明，强化学习策略能够避免专家在某些场景下出现的故障。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶训练中模仿学习的局限性和强化学习交互成本高的问题，本文提出了 AutoSandbox 系统，通过将驾驶日志转化为可闭环训练的虚拟沙箱，显著降低了大规模强化学习的成本。该研究引入了 DMR-PPO 算法，利用特权标注辅助训练，在无需模仿学习的情况下实现了接近当前最优的驾驶表现，并有效提升了现有预训练模型的性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>8. MoEAD: Efficient Heterogeneous Behavior Mixture-of-Experts for Real-Time End-to-End Diffusion Driving</strong><br><span>Runxi Zhang, Hengke Chen, Wenlong Liao, Hui Xue, Wenhao Li, Bo Jin</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-12-23</div><div>2026-12-23</div><div><a href="http://arxiv.org/abs/2612.43201v1">2612.43201v1</a> / <a href="https://arxiv.org/pdf/2612.43201v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>十亿参数规模的视觉-语言-动作（VLA）基础模型在计算和内存需求方面给实时自动驾驶带来了日益增长的效率鸿沟。我们研究了如何在不增加模型规模的情况下，通过架构专门化和计算共享来提升规划性能。我们提出了 MoEAD，这是一个用于端到端扩散驾驶的高效异构专家混合框架。MoEAD 在冻结的 ResNet-34 主干之上仅需 1256 万个可训练参数，通过基于轨迹的 Top-2 路由将共享扩散基座与四个行为特定的专家相结合，在单次两步去噪过程中生成多样化的轨迹候选。为了解决多分支训练过程中的梯度不平衡和方向冲突，我们引入了 AnchorGrad，这是一种非对称梯度协调器，它施加了相对范数边界和以主任务为中心的信任域。我们在优化器预处理之前建立了主梯度对齐的理论下界，且不产生额外的推理成本。在 12,146 个 NAVSIM 导航测试场景中，MoEAD 在三个推理噪声种子下的平均预测驾驶员模型得分为 89.98，在无需在线强化学习的情况下峰值达到 90.04。在 NVIDIA RTX PRO 6000 上，以批次大小为 1 时，MoEAD 在 FP32 下达到 39.2 FPS，峰值 GPU 内存占用为 322 MB；使用 FP32 CUDA Graph 重放时达到 110.4 FPS。将候选池从 20 个扩大到 100 个，MoEAD 仅需增加 1.0 毫秒，而使用相同排序器的重复 DiffusionDrive 采样在 FP32 下需增加 23.0 毫秒。与同等 GPU 上默认缩减精度的 WAM-Diff 相比，MoEAD 在 FP32 下实现了 167 倍的推理速度提升，且峰值 GPU 内存使用量减少了 82 倍。这些结果证明了架构专门化和计算共享在高效自动驾驶方面的潜力。</td>
      <td style="width: 20%; vertical-align: top;">本文针对自动驾驶中大型基础模型带来的计算与内存效率挑战，提出了 MoEAD 框架。该方法通过异构专家混合架构与 AnchorGrad 梯度协调机制，在保持轻量化参数的同时实现了高效的轨迹生成。实验结果表明，MoEAD 在显著提升推理速度与降低内存开销的同时，保持了卓越的规划性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>9. Driving-OPD: Learning Complementary Driving Experts with Reward Variance-Aware RL and On-Policy Distillation</strong><br><span>Zhiqi Xia, Yihuan Wang, Jinlong Hu, Yikang Zhou, Congliang Li, Junjie Yao, Chao Lu, Huanran Wang, Zhiyong Cui, Shunping Ji</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-12-23</div><div>2026-12-24</div><div><a href="http://arxiv.org/abs/2612.38396v2">2612.38396v2</a> / <a href="https://arxiv.org/pdf/2612.38396v2">PDF</a></div><div class="old-versions">旧版：<a href="http://arxiv.org/abs/2612.38396v1">v1</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">distillation, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>强化学习（RL）正日益被用于端到端自动驾驶视觉-语言-动作（VLA）模型的后训练中。然而，现有方法主要优化单一策略，而不同强化学习处理方式对驾驶能力的影响尚缺乏深入探讨。在结构化驾驶奖励下，我们发现 GRPO 的方差依赖缩放改变了回放组间的相对优化重点。受此启发，我们引入了奖励方差感知的强化学习，通过探索对方差依赖缩放的不同处理方式来诱导互补的驾驶专业化能力。具体而言，Dr.GRPO 移除了标准差归一化并产生了一个以安全为导向的专家，而我们的方差门控缩放 GRPO（VGS-GRPO）保留了受控的方差依赖缩放，并从相同的基础策略和 RL 数据中产生了一个以进度为导向的专家。基于这一发现，我们提出了 Driving-OPD，这是一个包含监督微调（SFT）、用于互补专家学习的奖励方差感知强化学习，以及用于专家整合的策略内蒸馏（OPD）的三阶段后训练框架。我们利用基于胜率边际的场景选择和双教师路由，通过提供更有效的专家特定监督来改进多专家蒸馏。在没有显式思维链推理或额外规划模块的情况下，Driving-OPD 直接以自回归方式生成轨迹，并在 NAVSIM v1 上实现了 92.8 的 PDMS，在 NAVSIM v2 上实现了 91.4 的 EPDMS，突显了自回归驾驶 VLA 的强大后训练潜力。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶模型中单一策略优化不足的问题，本文提出了 Driving-OPD 框架，通过引入奖励方差感知强化学习来训练互补的专家策略。该方法利用方差处理差异诱导出安全与进度导向的专家，并通过策略内蒸馏和双教师路由技术将专家能力整合，显著提升了自回归驾驶 VLA 模型的规划性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>10. Interaction-Aware Diffusion for Safety-Critical Scenario Generation via Latent World Models</strong><br><span>Huiwen Yang, Yu Zhou, Luciano Baresi, Taolue Chen</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-12-21</div><div>2026-12-21</div><div><a href="http://arxiv.org/abs/2612.36025v1">2612.36025v1</a> / <a href="https://arxiv.org/pdf/2612.36025v1">PDF</a></div><div>cs.RO, cs.SE</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>自动驾驶系统（ADS）的有效模拟测试需要真实且具备安全性挑战的场景，其中周围车辆需与自动驾驶车辆交互以暴露不安全的决策。然而，基于搜索的方法依赖昂贵的模拟运行来观察此类交互，而基于学习的方法要么受限于预定义的行为模板，要么主要由忽视交互结果的对抗性目标所引导。在本文中，我们提出了 DiffScenario，这是一种将条件扩散模型与潜在世界模型相结合的交互感知场景生成框架。世界模型预测自动驾驶车辆如何响应周围车辆的候选轨迹，并评估场景风险和交互强度，这些信息被用于微调扩散模型以生成安全性挑战场景。此外，采样过程中的平滑度引导确保生成的轨迹能被模拟器控制器跟踪。我们在两个自动驾驶系统上对比了 DiffScenario 与四个基线方法。结果表明，在过滤掉误报碰撞后，DiffScenario 在两个自动驾驶系统上分别达到了 21.00% 和 18.50% 的最高有效碰撞率，比最强基线分别高出 31.25% 和 23.33%，同时保持了生成轨迹的真实性和可执行性。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶测试中生成高交互性挑战场景的需求，该论文提出了 DiffScenario 框架，通过结合条件扩散模型与潜在世界模型，实现了对场景风险和交互强度的精细预测与评估。该方法有效提升了碰撞场景生成的质量与有效性，在保证轨迹真实可执行的前提下，显著优于现有的搜索或学习类基线模型。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>11. R$^2$-VLA: From Post-training to Representation Repair for Driving VLAs</strong><br><span>Tian Zhang, Jiachun Shi, Hongrui Ye, Yusen Wang, Zengmao Wang, Qingping Zheng, Kaixuan Zhou, Chen Zhao, Yu Wu, Yadong Shao, Honglin Li, Rui Huang, Tao Chen</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-12-18</div><div>2026-12-18</div><div><a href="http://arxiv.org/abs/2612.30211v1">2612.30211v1</a> / <a href="https://arxiv.org/pdf/2612.30211v1">PDF</a></div><div>cs.CV, cs.AI, cs.LG</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉-语言-动作（VLA）模型已成为端到端自动驾驶轨迹规划中一种具有前景的范式，其中后训练在纠正规划失败方面起着关键作用。然而，其有效性受到巨大计算开销和收集额外长尾失败数据的高昂成本的限制。为了应对这些挑战，我们提出了 R$^2$-VLA，这是首个通过对中间 VLA 特征进行表征修复来实现高效轨迹优化的框架。它仅利用现有训练数据中的失败案例，同时保持视觉-语言模型（VLM）和动作头完全冻结。具体而言，我们首先开发了一个对比修复整合（CRC）模块，以构建一个能够捕捉跨场景共享模式的修复算子库。这些算子是通过对比基础 VLA 的失败轨迹预测与相应的真实轨迹，并仅使用现有训练集获得的特征偏移量推导出来的。随后，我们引入了修复预览路由（RPR），这是一种轻量级路由网络，可根据场景观察和轨迹预览选择合适的修复算子。所选算子被应用于 VLM 表征，随后输入动作头以生成最终轨迹。在 NAVSIM 上的广泛实验表明，R$^2$-VLA 将 PDMS 从 90.48 提升至 92.76，将 ePDMS 从 86.30 提升至 91.04，在 1,251 个失败场景中平均提升了 47.9 分，且无需微调 VLM 或动作头。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶 VLA 模型后训练成本高昂的问题，本文提出了 R$^2$-VLA 框架，通过在中间特征层进行表征修复来优化轨迹。该方法利用现有训练数据中的失败案例构建轻量级修复算子库，并通过路由网络动态调整 VLM 输出，在冻结模型参数的情况下有效提升了规划性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>12. SkipDreaming: Renderless Closed-Loop Training for End-to-End Driving</strong><br><span>Edoardo Palladin, Parker Ewen, Dmitriy Rivkin, Behdad Chalaki, Mario Bijelic, Felix Heide</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-12-17</div><div>2026-12-17</div><div><a href="http://arxiv.org/abs/2612.29704v1">2612.29704v1</a> / <a href="https://arxiv.org/pdf/2612.29704v1">PDF</a></div><div>cs.CV, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">world model, distillation, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端（E2E）自动驾驶模型将原始传感器观测直接映射为动作，减少了对感知、预测和规划之间手动设计接口的依赖。在闭环（CL）仿真中扩展其训练需要通过视频世界模型或神经渲染来合成这些观测，并每一步重新编码传感器信息，这会带来巨大的计算成本，从而限制了训练规模。我们引入了SkipDreaming，这是一种无需渲染的闭环仿真方法，通过直接合成驾驶模型的感知潜变量来跳过像素级渲染。我们首先在开环数据上训练感知编码器，然后学习一个状态条件特征模型，从模拟器状态中预测其潜变量表示。在一个高吞吐量的向量化物理模拟器中，我们利用强化学习（RL）训练了一个基于特权状态的教师策略，进行了超过150亿步的智能体训练。随后，我们通过闭环DAgger将该教师模型蒸馏到E2E模型的轨迹头中：学生在模拟器中驾驶，特征模型提供其感知特征，教师则在学生访问的状态下提供目标轨迹。在训练过程中无需渲染或编码任何图像。在NAVSIM v2基准测试中，SkipDreaming将DrivoR的EPDMS从48.3提升至52.3，将DrivoR-BEV的EPDMS从47.4提升至50.8。在HUGSIM上，它实现了0.395的计划HD-Score和最高的实现HD-Score（0.426）。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶闭环训练中因渲染导致的高计算成本问题，该论文提出了SkipDreaming方法，通过直接合成感知潜变量替代像素级渲染。该方法结合了基于状态的强化学习教师策略与闭环蒸馏技术，实现了高效的自动驾驶模型训练。实验结果表明，该方法在多个基准测试中显著提升了驾驶性能指标。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>13. Closed-Loop Post-Training of Flow-Matching Policies for Autonomous Driving</strong><br><span>Yuxiao Chen, Maximilian Igl, Peter Karkus, Alexander Naumann, Jef Packer, Bertrand Douillard, Michael Watson, Lan Feng, Boris Ivanovic, Marco Pavone</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-12-17</div><div>2026-12-17</div><div><a href="http://arxiv.org/abs/2612.29249v1">2612.29249v1</a> / <a href="https://arxiv.org/pdf/2612.29249v1">PDF</a></div><div>cs.RO, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">distillation, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端驾驶策略主要通过行为克隆（BC）使用人类数据进行训练。当此类策略自主驾驶时，细微的错误可能使其进入演示数据中罕见的各种状态，导致误差累积。闭环训练解决了这种不匹配问题，但因缺乏可扩展的基础设施以及训练方法复杂（尤其是针对高性能自动驾驶策略中广泛使用的流匹配（FM）动作头）而很少应用。我们解决了这两个问题。首先，我们构建了一个可扩展且与模型无关的闭环训练基础设施，支持对如 VLA 等大型端到端自动驾驶策略进行后训练所需的高吞吐量。其次，我们展示了强大的流匹配策略可以通过 Flow-GRPO 策略梯度法和闭环监督微调（CL-SFT）在闭环中进行有效后训练。我们引入了修正自蒸馏（CSD）这一新型 CL-SFT 方法来构建自蒸馏目标。具体而言，其中一种变体 E-CSD 从专家演示中推导目标；另一种变体 R-CSD 则从自定义奖励中推导目标，通过检查策略的规划是否符合场景几何结构及记录的参与者未来轨迹，修复或重定向失败的规划并据此蒸馏策略。在 AlpaSim 仿真器中，R-CSD 将强大的基础 VLA 策略 Alpamayo 2 Edge 的平均单次事故行驶距离提高了 2.6 倍，并将停车标志场景下的成功率提高了 6 倍，且计算成本不到行为克隆预算的 3%。结果表明，在行为克隆达到瓶颈后，闭环训练仍能显著提升即使是性能已经很强的基础自动驾驶策略。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端驾驶策略在闭环场景下因误差累积导致性能受限的问题，本文提出了一种可扩展的闭环后训练基础设施及修正自蒸馏（CSD）方法。该研究通过引入专家及基于奖励的自蒸馏策略，有效修复了失效的路径规划，在 AlpaSim 仿真实验中显著提升了主流 VLA 模型的事故行驶距离和任务成功率。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>14. UniPLM: Unified Physical Language Model for Autonomous Driving</strong><br><span>Weixuan Qiao, Zichao Dong, Xiaolu Liu, Xin Zhan, Junbo Chen, Jianke Zhu</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-12-17</div><div>2026-12-17</div><div><a href="http://arxiv.org/abs/2612.28074v1">2612.28074v1</a> / <a href="https://arxiv.org/pdf/2612.28074v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">VLM, world model, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>近期视觉-语言模型（VLM）和生成式世界模型的进步推动了端到端自动驾驶的范式转变。然而，整合这些技术受到两个限制：通用VLM缺乏物理基础，以及序列架构导致严重的推理延迟。为了弥补这些差距，我们提出了UniPLM，这是一个统一框架，在轻量级VLM骨干网络中共同集成了未来场景生成、轨迹规划和场景推理。为了保证规划的可行性和高保真生成的一致性，我们引入了双阶段时空保真度细化策略来增强未来帧的生成质量。同时，世界先验注入机制聚合场景动态并将其作为直接先验注入动作模型，物理量编码器将车辆状态和轨迹约束映射到VLM中，使生成和规划都建立在物理现实之上。大量实验表明，在无强化学习的方法中，我们紧凑的10亿参数模型达到了最先进的性能，在具有挑战性的NAVSIM基准测试中实现了89.7的PDM闭环规划分数，在NVIDIA PhysicalAI数据集上的未来帧生成FID为6.1。此外，任务特定模块的设计避免了灾难性遗忘，保留了基础模型强大的场景推理能力。</td>
      <td style="width: 20%; vertical-align: top;">针对现有自动驾驶模型缺乏物理基础及推理延迟高的问题，UniPLM通过集成物理先验、轨迹规划和轻量化VLM骨干网络，实现了一个高效的统一框架。该方法通过双阶段细化策略和物理量注入机制，在保证推理速度的同时，显著提升了场景生成和规划的准确性与物理一致性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>15. Learning from Expert Takeovers: Adaptive Single-Stage Post-Training for Closed-Loop Autonomous Driving</strong><br><span>Deqing Liu, Yinfeng Gao, Xueyi Liu, Yiqing Zhang, Xun Yang, Wenxin Wen, Zichong Gu, Dong Pan, Ningyu Che, Jie Ling, Qiankun Yu, Qichao Zhang, Dongbin Zhao</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-12-11</div><div>2026-12-15</div><div><a href="http://arxiv.org/abs/2612.17955v2">2612.17955v2</a> / <a href="https://arxiv.org/pdf/2612.17955v2">PDF</a></div><div class="old-versions">旧版：<a href="http://arxiv.org/abs/2612.17955v1">v1</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>基于固定演示训练的端到端驾驶策略会遭受闭环分布偏移，微小的错误可能导致进入未曾预见的安全性关键状态。专家接管数据为这些失败提供了有针对性的纠正，无需进行不安全的试错。然而，有效利用这些数据仍然具有挑战性：基于偏好学习的方法缺乏主动探索，而顺序应用监督微调（SFT）和强化学习（RL）的流水线不仅成本高昂，且对SFT初始化非常敏感。因此，我们提出了“接管驱动的监督-强化微调（TD-SRFT）”，这是一种利用专家接管数据的高效单阶段后训练框架。接管触发的收集器捕获多种策略条件下的失败，而专家锚定的SFT稳定了学习过程，基于伪模拟的RL则用于探索替代动作。TD-SRFT进一步引入了“能力感知优化与数据自适应（CODA）”，以抑制无信息的RL更新，并在单阶段后训练中优先考虑表现不佳的语义场景。通过将样本级RL门控与场景级自适应采样相结合，CODA随着策略能力的演进动态平衡了模仿与探索。重复的收集与后训练过程构成了针对策略剩余失败的迭代课程。在Bench2Drive基准测试中，TD-SRFT持续提升了VLA策略SimLingo和视觉-动作（VA）策略TFv5的性能，后训练后的SimLingo在VLA驾驶方法中达到了最先进的水平。在Longest6 v2上的额外评估显示了明显的增益，消融实验和多轮实验验证了该框架的效率及迭代学习的优势。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端驾驶策略在闭环环境中因分布偏移导致的安全性问题，该论文提出了TD-SRFT框架，通过专家接管数据进行高效的单阶段监督与强化微调。该方法引入了能力感知优化与数据自适应（CODA）机制，能够动态平衡模仿学习与强化探索。实验结果表明，该框架能显著提升不同驾驶策略的性能，并达到了领域内的领先水平。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>16. GeoAuto: Output-Level Geometry Supervision for Driving VLAs</strong><br><span>Feng Qiao, Wei Liu, Mingdian Liu, Chongruo Wu, Chenxi Lin, Qirui Wu, Jinyun Zhou, Yikai Wang, Yifeng Xiong, Nathan Jacobs, Jian Huang, Xianming Liu, Hang Zhang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-12-09</div><div>2026-12-09</div><div><a href="http://arxiv.org/abs/2612.15210v1">2612.15210v1</a> / <a href="https://arxiv.org/pdf/2612.15210v1">PDF</a></div><div>cs.CV, cs.AI, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉-语言-动作（VLA）模型将视觉-语言模型（VLM）的世界知识引入端到端自动驾驶，但它们通常在2D图像-文本对齐上进行预训练，缺乏度量性的3D结构信息。现有方法要么在输入层提供LiDAR或估计深度，要么在特征层引入冻结的3D基础模型特征，但这两种方式都存在缺陷：VLM仅是被动接收几何信息而非自主学习，且推理过程中必须依赖外部几何源。GeoAuto提出在输出层进行几何监督：VLM根据自身的视觉标记预测度量点图，同时通过占用专家预测类别无关的占用率及其场景流。这些目标是在离线阶段利用LiDAR和3D框生成的，且所有几何头在训练后会被移除，因此GeoAuto始终是一个纯视觉VLA，保持了其基础模型的输入方式与延迟表现。消融实验显示，输出层监督在不增加推理成本的情况下改善了规划性能，而输入层和特征层注入不仅增加了37-62%的延迟和近乎翻倍的内存占用，且未能提升规划效果。此外，只有当目标是类别无关且梯度能够作用于完整训练的视觉编码器时，输出层监督才有效。GeoAuto在nuScenes数据集（无自车状态）上取得了对比方法中的最佳规划结果，在Bench2Drive上获得了最高的驾驶分数，并在NAVSIM上达到了最高的PDMS指标。</td>
      <td style="width: 20%; vertical-align: top;">针对VLA模型缺乏3D几何感知的问题，本文提出了GeoAuto方法，通过在输出层引入度量级几何监督，使模型能自主学习几何特征。该方法在训练后移除额外的几何预测头，从而在不增加推理延迟和内存消耗的前提下，显著提升了自动驾驶的规划性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>17. BATPriors: Learning Behavior-Aware Trajectory Priors for End-to-End Autonomous Driving</strong><br><span>Haojie Gui, Kai Yang, Yuansheng Lian, Anyou Wang, Ning Deng, Mengchi Cai, Junjie Zhang, Xiaolin Tang, Meng Li, Shen Li</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-12-08</div><div>2026-12-08</div><div><a href="http://arxiv.org/abs/2612.13257v1">2612.13257v1</a> / <a href="https://arxiv.org/pdf/2612.13257v1">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>单个驾驶场景可能支持多种可行的操作，但现有的驾驶数据集通常每个场景仅提供一条专家轨迹。因此，从这种监督中学习与行为无关的策略是不适定的：确定性回归会对合理的模态进行平均，而赢家通吃的训练则需要可靠的模态分配，并可能遭受稀疏或有偏监督的影响。预先计算的锚点可以恢复显式的多模态，但固定的路径-速度模式在场景特定覆盖范围与在线选择成本之间进行了权衡。为了应对这些挑战，我们提出了学习行为感知轨迹先验（BATPriors），这是一个端到端的规划框架，为不同的驾驶行为生成场景条件轨迹先验。具体而言，每个可学习的行为查询都代表了横向和纵向操作的组合，并关注来自视觉语言模型（VLM）多层的隐藏表示。轨迹解码器将行为特征转换为对应不同驾驶行为的轨迹先验。基于行为条件的轨迹先验，BATPriors为每种驾驶行为生成多个候选轨迹，并利用在车辆几何感知区域内采样的局部BEV特征对它们进行细化。这些特征增强了车辆在未来位姿下与道路及周围交通参与者空间关系的表示，为轨迹细化提供了局部几何信息。BATPriors在NAVSIM v1上达到了92.7的PDMS，在NAVSIM v2上达到了89.3的EPDMS。</td>
      <td style="width: 20%; vertical-align: top;">针对现有轨迹预测中单一专家监督导致的多模态学习困难问题，本文提出了BATPriors框架。该方法利用视觉语言模型的特征学习行为感知的轨迹先验，并通过结合车辆几何信息的局部BEV特征对多模态候选轨迹进行细化。实验结果表明，该方法在多个基准测试中表现出色，有效提升了自动驾驶轨迹规划的准确性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>18. Retrospection, Inspection and Prospection: Holistic Temporal Modeling for Vision-and-Language Navigation</strong><br><span>Nan Song, Bozhou Zhang, Xiatian Zhu, Jiankang Deng, Li Zhang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-12-08</div><div>2026-12-08</div><div><a href="http://arxiv.org/abs/2612.13021v1">2612.13021v1</a> / <a href="https://arxiv.org/pdf/2612.13021v1">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>大型视觉语言模型（VLM）在场景理解方面展现出了广阔的应用前景，能够增强驾驶行为的可解释性及与用户的交互性。现有方法主要通过在多视角图像和驾驶相关文本上微调通用 VLM，或将其集成到端到端（E2E）驾驶系统中。然而，这些方法通常缺乏复杂驾驶场景所需的有效跨视角交互、特定任务适配以及结构化的空间和运动先验。为解决这些局限性，我们提出了一种名为 TriPNav 的新型自动驾驶视觉语言框架。我们的框架通过将全局场景理解和任务专用结构融入 VLM，模拟了现代端到端驾驶范式。具体而言，我们引入了初步交互（PI）编码器，通过交替注意力机制捕获跨视角场景关系；并利用并行 LoRA（P-LoRA）实现感知、预测和规划任务的专业化推理。此外，我们集成了预训练端到端驾驶模型的中间特征，并辅以数值和文本提示，以增强空间感知和运动理解能力。在 DriveLM 上的大量实验表明，TriPNav 能持续提升三种代表性 VLM 基干模型的效果，其最终得分分别提高了 1.57、1.58 和 1.72 个绝对百分点。在 nuScenes-QA 数据集上，TriPNav 实现了 51.8% 的整体准确率，比表现最好的对比基准高出 1.3 个百分点。</td>
      <td style="width: 20%; vertical-align: top;">针对现有自动驾驶视觉语言模型在跨视角交互和任务适配方面的不足，本论文提出了 TriPNav 框架。该方法通过引入 PI 编码器进行跨视角交互，并结合 P-LoRA 和预训练的端到端驾驶特征，显著提升了模型在场景理解、预测及规划任务上的性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>19. LoopDrive: Compact End-to-End Autonomous Driving with Selectively Looped Transformers</strong><br><span>Haodi Weng, Bohan Li, Tong Zhao, Dongcheng Luo, Zhenxin Diao, Xiwu Chen, Feiyang Tan, Hangning Zhou, Hao Zhao</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-12-03</div><div>2026-12-03</div><div><a href="http://arxiv.org/abs/2612.06316v1">2612.06316v1</a> / <a href="https://arxiv.org/pdf/2612.06316v1">PDF</a></div><div>cs.CV, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶越来越依赖于 Transformer 架构，然而其参数量的增加和推理成本的上升仍然是实时部署的主要障碍。我们研究了循环 Transformer（即在计算步骤中复用少量块）是否能够在不牺牲驾驶性能的情况下降低模型规模和推理成本。以一个强大的基于 Transformer 的驾驶架构为实验平台，我们系统地将其感知、轨迹生成和轨迹评分模块引入了循环机制。我们发现，循环机制对于感知和轨迹生成是有效的，能够在保持竞争力驾驶性能的同时减少模型规模和计算量。令人惊讶的是，同样的策略对轨迹评分器没有帮助，反而略微降低了驾驶性能。这种不对称性可能反映了底层计算的本质：感知和轨迹生成是对表示的迭代细化，而评分涉及多种不同的判断，单个共享块可能无法同等胜任。我们进一步发现，直接将预训练视觉主干适配到循环架构的效果不如先进行蒸馏。因此，我们采用两阶段训练策略：首先将预训练的 DINOv2 特征蒸馏到循环编码器中，然后在保持蒸馏主干冻结的情况下，利用轻量级 LoRA 参数使其适应驾驶任务。综上所述，这些发现促成了 LoopDrive，这是一种具有选择性循环 Transformer 的紧凑型端到端驾驶架构，实现了更好的模型大小、计算和性能权衡。除了模型压缩，我们的研究还揭示了循环机制的益处取决于每个模块的计算角色，为设计紧凑型自动驾驶模型提供了实用原则。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶中 Transformer 架构参数量大且推理成本高的问题，本文提出了 LoopDrive 架构，通过选择性地对感知和轨迹生成模块应用循环 Transformer 机制实现模型压缩。研究发现循环机制的有效性与模块计算角色相关，并通过两阶段蒸馏与 LoRA 适配策略在保持驾驶性能的前提下实现了更优的计算效率平衡。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>20. Learning from Failures via Privileged Self-Distillation in VLAs for Autonomous Driving</strong><br><span>Milan Ganai, Brett Barkley, Katie Luo, Dragomir Anguelov, Mingxing Tan, Payam Nikdel, Kaylee Burns</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-12-01</div><div>2026-12-01</div><div><a href="http://arxiv.org/abs/2612.02720v1">2612.02720v1</a> / <a href="https://arxiv.org/pdf/2612.02720v1">PDF</a></div><div>cs.AI, cs.CV, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM, distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>用于自动驾驶的开源视觉-语言-动作 (VLA) 模型在面对具有挑战性的场景时可能会产生系统性错误，而额外的监督训练可能会加剧这些失败。特权自蒸馏有望将训练时可用的信息转化为部署时策略的改进。我们介绍了 CritiqueWheel，这是一个利用模型失败评论作为轨迹生成 VLA 特权监督的评论特权自蒸馏框架。在预训练驾驶 VLA 后，我们挖掘出糟糕的轨迹预测，并使用 VLM 评论家根据地面实况轨迹诊断每个错误，生成文本评论。我们利用失败的轨迹和评论作为教师模型的特权上下文，然后将其行为蒸馏给仅接收部署时输入的学生模型。为了防止教师模型过度依赖学生无法获得的信息，我们引入了一个特权信息瓶颈，将其正则化至原始的非特权 VLA。我们发现最准确的特权教师并非最佳的蒸馏目标，这揭示了利用纠正性反馈与保持可蒸馏性之间的权衡。与持续监督训练、标准自蒸馏以及缺乏信息反馈的变体相比，我们的方法显著提高了下游驾驶指标。在 WOD-E2E 基准测试中，CritiqueWheel 达到了最先进的评估者反馈评分；在 NAVSIM 基准测试中，它改善了跨多个 VLA 主干网络的伪闭环规划，并随着重复的失败挖掘周期持续改进。我们的研究结果表明，自蒸馏纠正性评论可以将仅在训练期间可用的特权信息转化为改进的部署时策略，同时表明控制教师对该信息的依赖对于有效的迁移至关重要。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶 VLA 模型在复杂场景下的系统性失效问题，本文提出了 CritiqueWheel 自蒸馏框架，利用包含 ground-truth 诊断信息的文本评论作为特权上下文来训练学生模型。通过引入特权信息瓶颈以平衡纠正反馈与模型的可蒸馏性，该方法在多个自动驾驶基准测试中显著提升了规划性能，优于传统的持续监督训练和标准自蒸馏方法。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>21. InterScenes: A Multimodal Interaction-Evolution Dataset for VLA Evaluation and Safety Validation in Automated Driving</strong><br><span>Mengjie Tian, Xinrui Zhang, Peizhi Zhang, Guirong Zhuo, Zhuoren Li, Qixiang Zhang, Junpeng Huang, Haojie Feng, Lu Xiong</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-11-28</div><div>2026-11-28</div><div><a href="http://arxiv.org/abs/2611.38619v1">2611.38619v1</a> / <a href="https://arxiv.org/pdf/2611.38619v1">PDF</a></div><div>cs.CV, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>理解并响应动态交互是自动驾驶系统（ADS），尤其是端到端和视觉-语言-动作（VLA）模型的核心。然而，许多现有的交互导向数据集主要支持短期的运动预测，很少刻画交通交互的时间演变，包括冲突形成、风险升级及最终解决过程。此外，这些数据集往往以轨迹为中心，缺乏同步的车载多模态观测和基于物理的交互演变描述，限制了其在VLA评估和安全验证中的应用。我们引入了InterScenes，这是一个用于VLA评估和安全验证的真实世界多模态交互演变数据集。InterScenes将交通交互表示为时间过程，并提供同步的多视角图像、激光雷达点云、自车及周围代理轨迹，以及基于物理的交互演变描述。我们开发了一个轨迹增强的视觉-语言模型标注流水线，通过整合视觉观测与轨迹导出的物理线索，自动生成这些描述。该数据集包含1,190个交互片段，涵盖了多样的道路环境、交通参与者和交互类型（包括交互式接管），其中24.2%的片段显示最小冲突点时间差小于3秒。跨数据集评估表明，InterScenes对基于VLA的轨迹规划提出了更大挑战，而基于物理的交互演变描述提高了模拟中语义引导场景生成的物理真实度，并支持用于ADS安全验证的试验场部署。</td>
      <td style="width: 20%; vertical-align: top;">针对现有数据集缺乏交通交互时序演变描述和多模态同步的问题，本论文提出了InterScenes数据集，通过轨迹增强的VLA标注流程提供包含物理线索的交互描述。该数据集通过包含高风险交互片段的丰富数据，为自动驾驶系统的VLA模型评估及安全验证提供了更具挑战性的基准。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>22. Commit2Drive: Perception-Grounded Language Decisions as Commitments for Trajectory Planning in Vision-Language-Action Driving Models</strong><br><span>Zikai Zhang, Hubert P. H. Shum, Toby P. Breckon</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-11-25</div><div>2026-11-30</div><div><a href="http://arxiv.org/abs/2611.34614v2">2611.34614v2</a> / <a href="https://arxiv.org/pdf/2611.34614v2">PDF</a></div><div class="old-versions">旧版：<a href="http://arxiv.org/abs/2611.34614v1">v1</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉-语言-动作（VLA）模型将语言推理引入了端到端自动驾驶，能够输出语言决策和轨迹，从而增强了规划器的可解释性。然而，现有方法中的语言决策要么是独立输出，要么是用于从候选轨迹中选择的索引，且其标注并未与轨迹进行一致性验证，导致闭环驾驶中语言决策与轨迹往往不一致。为此，我们提出了 Commit2Drive 框架，将语言决策作为轨迹规划的一致性约束。该决策是一个“承诺”，即一种带有连续参数的机动类别，可由确定性规则从任意轨迹中提取，并基于模型自身感知到的事实。通过“机动库”（Maneuver Bank）将承诺映射为具有运动学意义的代码，并利用一致性损失训练规划器执行场景中的每个可行决策，从而确保轨迹遵循决策。我们设计了自动数据流水线提供监督：从专家未来动作中标记决策，通过反事实执行联合训练决策与轨迹，并使用基于规则的函数与视觉语言模型（VLM）生成、审核及精炼语言标注。由于该代码采用无需语言模型隐状态的查找方式，Commit2Drive 可扩展至规则驱动的决策，且无需重训即可由同一规划器执行。Commit2Drive 使用 0.5B 参数的语言模型，可在单张消费级显卡上实现实时闭环推理。在 Bench2Drive 基准测试中，Commit2Drive 以轻量化模型达到了 78.50 的驾驶评分（DS）和 55.91% 的成功率（SR），在达到顶尖水平的同时显著降低了语言与动作之间的不一致性。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶中语言决策与轨迹不一致的问题，本文提出了 Commit2Drive 框架，将语言决策转化为轨迹规划的硬性约束。该方法通过机动库映射和一致性损失训练，确保模型在执行决策时轨迹与所承诺的机动类别严格对齐。实验表明，该方案在轻量化模型下实现了优秀的驾驶性能，并有效提升了推理结果的可解释性与一致性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>23. CodeWAM: A Code World Action Model for End-to-End Autonomous Driving</strong><br><span>Zhisheng Chen, Jinpeng Wang, Beicheng Lou, Zhengwei Xie, Hao Wu, Rui Qian, Kun Wang, Vivian W. H. Wong</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-11-24</div><div>2026-11-24</div><div><a href="http://arxiv.org/abs/2611.32483v1">2611.32483v1</a> / <a href="https://arxiv.org/pdf/2611.32483v1">PDF</a></div><div>cs.RO, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>驾驶世界模型通过表现世界如何演变来预见行动后果。对于自动驾驶而言，这些表征必须同时捕捉周围场景以及在候选计划下自车的运动。我们提出了 CodeWAM，这是一种将可执行代码作为其世界表征一部分的驾驶世界模型。代码通过表达车辆状态在计划执行下如何演变来表示自车动力学，而学习到的视觉模型则捕捉与场景相关的后果。执行代码会产生一个候选条件下的运动序列，并根据先前的计划和记录的运动历史进行评估。由此产生的执行后果与学习到的场景结果共同代表了候选计划的未来，使规划器能够评估计划可能导致的后果以及车辆如何过渡到该未来。选定的计划成为下一次决策执行上下文的一部分，从而在模型内连接了连续的选择。CodeWAM 在 NAVSIM v1 navtest 上达到 93.6 PDMS，在 v2 navtest 上达到 92.1 EPDMS，并在 NAVHARD 上达到 50.6 EPDMS。进一步的实验表明，该模型在无需额外训练的情况下提高了成对执行的一致性，并在 Hydra-MDP 和 DrivoR 上取得了增益，这证明了可执行代码作为驾驶世界模型补充表征的有效性。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶中的未来预测问题，本文提出了 CodeWAM 模型，将可执行代码与视觉模型结合以表征自车动力学及场景演变。该方法通过代码显式建模运动轨迹，提升了规划的评估能力及决策的一致性，并在多个基准测试中验证了其有效性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>24. Pruning Autonomous Driving VLAs: What to Preserve for Reasoning and Action</strong><br><span>Seongchan Kim, Soowon Son, Sangoh Kim, Hyunah Ko, Eunbeen Hong, Hyunkoo Lee, Sanghyun Lee, WonJun Moon, Kihong Kim, Dongyeon Son, Woongchan Nam, Seungryong Kim</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-11-23</div><div>2026-11-23</div><div><a href="http://arxiv.org/abs/2611.31240v1">2611.31240v1</a> / <a href="https://arxiv.org/pdf/2611.31240v1">PDF</a></div><div>cs.CV, cs.LG, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>用于自动驾驶的推理视觉-语言-动作 (VLA) 模型利用思维链 (CoT) 推理来指导动作生成，但会带来高昂的内存和计算成本。我们研究了这些模型的结构化剪枝，重点在于同时保留场景理解和轨迹预测能力。通过对 Alpamayo-1.5-10B 进行泰勒重要性分析，我们发现推理和轨迹目标对相同的视觉-语言模型 (VLM) 结构赋予了不同的重要性。在动作专家模块中，MLP 通道在去噪步骤中比查询头表现出更稳定的重要性排名，且极少数通道占据了大部分测量出的重要性。基于这些发现，我们提出了 MoOP 方法，该方法结合了两个目标的重要性排名进行 VLM 剪枝，并汇总分步重要性来选择一组固定的专家 MLP 通道。在参数减少 24.0% 的情况下，仅剪枝 VLM 的 MoOP 方法在驾驶任务中的表现与最强基线相当或略优，同时保留了 94.0% 的 LingoQA 得分，远超其他方法。在 30.0% 的更高压缩比下，MoOP 的性能下降幅度远小于其他所有方法，且是唯一没有发生推理崩溃的模型。移除 93.75% 的专家 MLP 通道可将总参数减少量提升至 39.4%，其开环误差与仅剪枝 VLM 相比几乎无变化，且表现出极具竞争力的闭环性能。最终模型在无需剪枝后微调的情况下，实现了 1.37 倍的端到端推理加速，峰值内存占用较稠密模型降低了 36.6%。</td>
      <td style="width: 20%; vertical-align: top;">本文针对自动驾驶 VLA 模型计算成本高的问题，提出了一种名为 MoOP 的结构化剪枝方法。该方法通过整合推理和轨迹预测的目标重要性，实现了对 VLM 结构及专家 MLP 通道的精准剪枝。实验表明，该方法在显著提升推理速度和降低内存占用的同时，仍能保持优秀的场景推理和动作控制能力。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>25. AXE: AlpaSim E2E Closed Loop Challenge Technical Report</strong><br><span>Joonhee Lim, Seonmyeong Lee, Sihwan Hwang, Hanbin Jang, Hiwon Shin, Dogun Kim, Hyelin Jo, Hyeonjun Jeong, Yongjae Lee, Junseong Kwak, Junhyeok Park, Satyam Mishra, Juyeb Shin, Uisung Kim, Hyeonseo Kim, Saparkhan Kassymbekov, Hailemichael Molla Gashaw, Abi Rahman Syamil, Mingyu Kim, Hyeongjun Kim, Yeina Lee, Moogeun Park, Dongsuk Kum</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-11-23</div><div>2026-11-23</div><div><a href="http://arxiv.org/abs/2611.30511v1">2611.30511v1</a> / <a href="https://arxiv.org/pdf/2611.30511v1">PDF</a></div><div>cs.RO, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>本报告提出了一个用于 Physical AI AV 赛道的端到端（E2E）自动驾驶模型开发综合流程。该框架包含数据筛选、高精地图自动标注、数据驱动的模仿学习以及基于模拟器的强化学习。为确保闭环环境下的安全性，我们引入了一种基于选择的端到端规划方法，利用目标检测和鸟瞰图（BEV）分割技术来过滤掉可能导致碰撞或偏离道路的轨迹候选。我们的方法在 NVIDIA NuRec 和 NVIDIA PAI-AV 数据集上进行训练，对固定的轨迹候选集进行评分，考虑碰撞风险、可行驶区域合规性以及通过模拟滚动学习到的进度，并选择通过过滤器且得分最优的候选轨迹。该设计凸显了将端到端规划与基于感知的轨迹过滤相结合，对于实现安全可靠的闭环自动驾驶的有效性。</td>
      <td style="width: 20%; vertical-align: top;">本文针对端到端自动驾驶闭环控制问题，提出了一种结合数据驱动模仿学习与模拟器强化学习的开发框架。该方法通过引入基于感知结果的轨迹过滤机制，确保了规划路径的安全性和可靠性，有效提升了自动驾驶系统在闭环环境中的表现。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>26. ROSE-Drive: Runtime Orchestration and System Evolution for Autonomous Driving</strong><br><span>Qihang Huang, Zhidong Wang, Zirui Li, YuJie Yan, Jingsong Liang, Shiyu Fang, Collister Chua, Zhan Chen, Chen Lv</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-11-23</div><div>2026-11-23</div><div><a href="http://arxiv.org/abs/2611.30438v1">2611.30438v1</a> / <a href="https://arxiv.org/pdf/2611.30438v1">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM, distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶模型已取得显著进展，但在复杂交通环境下的可靠闭环驾驶仍具挑战性。除了改进单一模型外，系统级编排通过协调驾驶能力和计算资源提供了一种互补方案。我们提出了ROSE-Drive（运行时编排与系统演进），这是一种与模型无关的框架，用于联合编排驾驶执行与计算。它将冻结的驾驶模型与驾驶技能、感知工具及反馈控制器进行协调。一个蒸馏后的视觉语言模型（VLM）负责提出驾驶任务和场景关系。共享的物理状态和持久化任务支持能力组合、任务连续性和自适应调度。编排器结合跨控制通道的模型与技能输出，通过交接维持任务责任，并利用执行反馈来选择控制器、重用有效的运动参考及调度模型推理。离线修订利用执行记录通过稳定的任务接口来优化技能及其协调。后续系统阶段继承这些修订，同时模型、感知和VLM的权重保持不变。在Bench2Drive v0.0.3、v0.0.4和Fail2Drive上对四种驾驶模型的评估显示，在目标基准修订前实现了能力积累与迁移。在未见过的Longest6数据集上，随着系统阶段的演进，AutoMoT的驾驶分数（DS）从25提升至52，SimLingo从22提升至47，同时两个系统在超过71%的控制步骤中跳过了新的模型推理。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶在复杂环境下的可靠性挑战，本文提出了ROSE-Drive框架，通过联合编排驾驶模型、技能和感知工具实现系统级优化。该方法利用蒸馏VLM进行任务规划，并结合执行反馈进行动态调度和技能演进，显著提升了驾驶性能并大幅减少了推理计算需求。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>27. PAD: Policy-Aware Data Valuation for Autonomous Driving</strong><br><span>Chengkai Xu, Yicheng Guo, Jiaqi Liu, Yiming Cui, Shiyu Fang, Peng Hang, Hao Zhang, Jian Sun</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-11-19</div><div>2026-11-19</div><div><a href="http://arxiv.org/abs/2611.25604v1">2611.25604v1</a> / <a href="https://arxiv.org/pdf/2611.25604v1">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;"></td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶越来越依赖于扩大训练演示数据的规模，但数据量的增长并不一定能带来相应的性能提升。事实上，额外的数据并不能保证生成更好的策略：对一个规划器有益的演示数据，对另一个规划器来说可能是冗余甚至有害的。现有的筛选方法通常从样本的内在属性或依赖于训练的代理指标中推断数据价值，而这些指标无法衡量下游策略的效用。为了解决这个问题，我们引入了策略感知数据评估（PAD）框架，该框架为每个候选演示分配一个针对目标驾驶策略的特定效用值。PAD 将场景级校准反馈与投影策略梯度以及局部训练几何的正则化近似相结合，为策略生成可扩展的基于影响力的评估值。受控的组移除研究确立了这些价值的方向忠实度，而跨规划器分析表明，同一个候选数据池在不同的规划器系列中会产生截然不同的排名。在 DiffusionDrive 上，PAD 在 NavTest 和 NavHard 数据集上将 EPDMS 分别提升了 3.5 点和 5.0 点。策略特定的数据筛选在扩散模型、回归模型和流匹配模型驱动的规划器中，均始终优于仅使用真实数据训练和全量数据池训练，并显著减少了场景级的回归问题。这些结果确立了策略感知数据评估作为一种基础方法，能够取代不加区分的数据积累，实现有针对性的策略改进，从而推动自动驾驶系统更高效、更可靠的扩展。</td>
      <td style="width: 20%; vertical-align: top;">该论文针对自动驾驶中数据质量不一的问题，提出了一种策略感知数据评估（PAD）框架，通过结合场景校准反馈与投影策略梯度来量化演示数据对特定规划器的效用。实验表明，该方法能有效筛选出对目标策略最有价值的数据，在多种规划器架构中实现了性能提升，并降低了大规模数据训练带来的无效冗余。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>28. DRIFT: Detachable Reasoning for Runtime-Flexible and Efficient End-to-End Driving</strong><br><span>Emad Aghajanzadeh, Bethany Anne Wong, Leonhard Kunze, Moritz Thoma, Maximilian Forstenhäusler, Nael Fasfous, Manoj Rohit Vemparala, Pierpaolo Mori, Christos Anagnostopoulos, Daniel Mueller-Gritschneder, Ulf Schlichtmann</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-11-18</div><div>2026-11-18</div><div><a href="http://arxiv.org/abs/2611.24719v1">2611.24719v1</a> / <a href="https://arxiv.org/pdf/2611.24719v1">PDF</a></div><div>cs.CV, cs.CL, cs.LG, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM, distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉语言模型（VLM）集成到端到端（E2E）自动驾驶中，通过提供场景描述和推理能力展现了巨大潜力。然而，VLM 计算成本高昂，且在不损害闭环性能的前提下在运行时切换语言推理功能尚未得到充分验证，这阻碍了其实际应用。为了解决这些问题，我们提出了 DRIFT，这是一种集成了轻量级语言模型（LM）的 E2E 自动驾驶框架，用于视觉问答和行动解说。通过将中间驾驶表征高效投影到语言嵌入空间，我们证明了一个紧凑的语言模型（少于 1.5 亿参数）即可实现出色的场景描述和行动解说。此外，我们引入了一个运行时灵活的规划模块，该模块在从语言模型蒸馏的代理推理特征上进行训练，并能在推理时根据语言模型或代理推理特征进行条件设置。这种设计使得在部署约束需要时，可以在不牺牲驾驶性能的情况下完全绕过语言模型。DRIFT 总参数仅为 2.55 亿，通过在选定的推理频率下交替使用语言模型和代理推理，在 Bench2Drive 基准测试中驾驶得分（DS）达到 97.03，成功率达到 89.39%（三次运行平均值）。这不仅与最强的非语言模型表现相当，而且比现有的 VLM 模型更加紧凑。DRIFT 在真实世界的 NAVSIM 和 AlpaSim 基准测试中也取得了具有竞争力的结果，且计算成本远低于现有的 VLM 模型。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶中 VLM 计算成本高昂且难以灵活启用的问题，DRIFT 框架引入了轻量级语言模型和可绕过的规划模块。该方法通过将驱动表征映射至语言空间并使用代理推理特征进行训练，在保持高性能的同时实现了运行时的计算效率与灵活性。实验表明，该模型在多个基准测试中以极低的参数量实现了与先进模型相当的驾驶表现。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>29. Urban State Representation for Autonomous Mobility: A Survey of Multimodal Perception, Architectures, Datasets, and Benchmarks</strong><br><span>Binay Kumar Singh, Niels Da Vitoria Lobo</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-11-18</div><div>2026-11-18</div><div><a href="http://arxiv.org/abs/2611.28129v1">2611.28129v1</a> / <a href="https://arxiv.org/pdf/2611.28129v1">PDF</a></div><div>cs.CV, cs.AI, cs.LG, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>城市正同时被多个平台感知：自动驾驶车辆上的车载摄像头、激光雷达和雷达，路口的联网单元，空中的无人机和卫星，以及数百万次出行的GNSS轨迹。然而，大多数已学习的表征都是针对单一平台、单一城市和单一任务构建的。我们通过“城市状态表征（USR）”这一单一视角对这一分散的领域进行了综述：它是一种地理参考、分层、随时间变化且具有不确定性意识的状态，任何感知平台都可以向其写入数据，任何下游任务都可以从中读取数据。我们（i）对USR及其五个需求进行了形式化，并将其与鸟瞰图（BEV）特征、占用栅格、矢量化地图、神经场和3D高斯、场景图、道路网络图、语言标记及世界模型潜变量联系起来；（ii）将感知平台、跨视角（地面-空中）匹配、融合算子、3D几何基础模型、端到端与视觉-语言-动作模型、生成式世界模型及数据引擎整合进一个涵盖从传感器到决策的分类体系中；（iii）汇总了涵盖自车、协作（V2X）、空中、轨迹和语言设置的26个城市数据集和模拟器，并提供了指标词汇表、跨基准结果快照、趋势分析以及平台覆盖差距分析；（iv）回顾了应用领域，并提出了USR-5作为展望，这是一个包含明确参考和一个聚合分数的五项测试协议，用于衡量状态是否可共享，同时提出了包含跨城市与跨传感器迁移、不确定性、效率、仿真到现实评估及治理等六个开放性研究问题的研究议程。本综述是计算机视觉、自动驾驶、交通和城市计算研究人员的切入点；相关论文列表、数据集和USR-5代码库位于 https://github.com/binayksingh/Awesome-Urban-State-Representation。</td>
      <td style="width: 20%; vertical-align: top;">该论文针对城市自动驾驶领域中感知平台分散和表征割裂的问题，提出了“城市状态表征（USR）”概念，旨在建立一种统一的、跨平台的空间状态描述框架。文章系统性地梳理了相关模型架构、感知数据集和评估基准，并提出了USR-5评估协议与未来研究议程，为跨传感器和跨场景的通用自动驾驶感知提供了理论框架与实践指导。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>30. Teaching VLMs What to Say, Not How to Reason: Rethinking Counterfactual Reasoning in Autonomous Driving</strong><br><span>Hayeon Oh, Donghwan Lee</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-11-18</div><div>2026-11-18</div><div><a href="http://arxiv.org/abs/2611.24376v1">2611.24376v1</a> / <a href="https://arxiv.org/pdf/2611.24376v1">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶系统已被证明存在捷径学习和因果混淆问题，限制了其在分布偏移下的鲁棒泛化能力。为了缓解这些局限性，近期基于视觉语言模型（VLM）的研究探索了将语言推理能力引入驾驶决策，并报告了驾驶性能的提升。其中，反事实（CF）推理被提出用于实现自我反思的高级因果理解。然而，目前尚不清楚基于语言的推理是真正缓解了捷径学习，还是仅仅将其从视觉表征转移到了语言模式上，从而制造了因果理解的错觉。此外，现有方法往往将基于干预的推理与反事实推理混为一谈，使得真正的反事实推理效果未得到充分探讨。本研究分析了反事实推理在基于VLM的自动驾驶中实际诱导的结果，发现它使动作分布向更保守的行为偏移，同时增加了推理和决策的不确定性。这种影响在强化学习微调后依然存在，表明它并非单纯的瞬态伪影。此外，视觉注意力分析显示反事实推理并未改变视觉定位，而因果干预实验表明，在事故场景中遮蔽因果相关和非相关因素会导致相似的决策改变率。总的来说，这些结果表明反事实推理并未诱导出基于视觉证据的真正因果推理。相反，它作为一种语言捷径重塑了动作分布，教会了模型“说什么”，却未教会模型“如何推理”，凸显了自动驾驶中基于语言的推理与因果理解之间的差距。</td>
      <td style="width: 20%; vertical-align: top;">本文探讨了自动驾驶领域中基于视觉语言模型的反事实推理有效性问题。研究发现，反事实推理并未建立真正的视觉因果关联，而是作为一种语言捷径调整了模型的输出分布，导致模型仅学会了“说什么”而非“如何推理”。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>31. FedE2E: One-Shot Federated Learning for End-to-End Autonomous Driving with Closed-Loop Evaluation</strong><br><span>Tao Lian, Antonio M. López</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-11-18</div><div>2026-11-19</div><div><a href="http://arxiv.org/abs/2611.24254v2">2611.24254v2</a> / <a href="https://arxiv.org/pdf/2611.24254v2">PDF</a></div><div class="old-versions">旧版：<a href="http://arxiv.org/abs/2611.24254v1">v1</a></div><div>cs.AI, stat.ML</div></td>
      <td style="width: 10%; vertical-align: top;">distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>联邦学习能够在不共享数据集的情况下实现协作模型训练。然而，现有的自动驾驶联邦学习方法通常需要多轮通信，且缺乏闭环评估，而一次性（one-shot）方法主要集中在感知任务上。为了解决这些局限性，我们提出了 FedE2E，这是一种用于端到端自动驾驶的一次性联邦学习方法。它包含多客户端校准、基于锚点的特征对齐以及基于标记的共识蒸馏，旨在从异构模型中提取知识。在 Bench2Drive 上的闭环评估证明了 FedE2E 在一次性和多轮联邦学习中的有效性。在一次性设置下，该方法获得了 55.85 分的驾驶评分，比之前的工作高出 4.07 分。在多轮设置下，它在五轮通信后达到了 60.35 分，在相同通信轮数下表现优于所有对比方法。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶中联邦学习存在的高通信成本和缺乏闭环评估问题，该论文提出了 FedE2E 一次性联邦学习框架。通过多客户端校准、特征对齐和共识蒸馏技术，该方法实现了异构模型的高效协作训练，并在 Bench2Drive 基准测试中显著提升了驾驶性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>32. Learning Agent-Centric Vision-Language-Action World Models for Autonomous Driving</strong><br><span>Guoqing Wang, Pin Tang, Xiangxuan Ren, Chao Ma</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-11-17</div><div>2026-11-17</div><div><a href="http://arxiv.org/abs/2611.22880v1">2611.22880v1</a> / <a href="https://arxiv.org/pdf/2611.22880v1">PDF</a></div><div>cs.CV, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">world model, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>近期将视觉-语言-动作 (VLA) 模型与世界模型相结合的研究，通过允许系统推理想象的未来而非仅仅对当前观测做出反应，显著推动了端到端自动驾驶的发展。然而，大多数世界 VLA 模型在像素级别生成未来帧，包含大量密集的视觉 Token。尽管这些生成的未来画面在视觉上合理，但它们保留了许多与驾驶无关的外观细节，即只有一小部分 Token 直接编码了关键的规划相关因素，如主体几何结构、运动动力学和交互。这引入了显著的性能瓶颈。因此，一个重要的问题随之产生：世界 VLA 模型应基于何种世界状态进行推理以支持超越像素级预测的规划？我们认为，面向规划的世界建模应聚焦于一种紧凑且结构化的以主体为中心（Agent-Centric）的潜在状态，以捕获驾驶场景中物体随时间的变化交互。为此，我们引入了 AgentWorld，这是一种以主体为中心的 VLA 世界模型，它联合使用离散主体 Token 进行推理和轨迹规划。每个 Token 都动态地与周围主体及其对象状态（如语义身份、3D 几何、运动和交互上下文）相关联。AgentWorld 通过三个关键过程学习这些 Token：显式几何接地、面向推理的监督微调以及面向主体的强化学习。在不同驾驶场景下进行的大量开环和闭环实验表明，AgentWorld 增强了规划能力，充分利用了视觉证据和主体动力学，并产生了可解释的以主体为中心的世界状态。</td>
      <td style="width: 20%; vertical-align: top;">针对现有 VLA 模型在像素级预测中保留过多无关细节导致规划效率低的问题，本文提出了 AgentWorld 模型。该模型通过采用紧凑且结构化的以主体为中心的潜在状态，并结合几何接地、监督微调和强化学习等过程，实现了更高效的轨迹规划与更具解释性的场景建模。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>33. Making the World React Realistically: A Closed-Loop Interactive World Model for Autonomous Driving</strong><br><span>Jia Hu, Yang Chang, Panqu Wang, Zhijun Fu, Chang Liu, Changjian Yu, Jintao Lai</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-11-17</div><div>2026-11-17</div><div><a href="http://arxiv.org/abs/2611.22691v1">2611.22691v1</a> / <a href="https://arxiv.org/pdf/2611.22691v1">PDF</a></div><div>cs.RO, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">world model, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>世界模型（WMs）能够生成超出记录日志的驾驶场景，从而支持在未见过的交互中训练和评估自动驾驶系统。然而，现有的世界模型难以同时确保行为真实性和视觉保真度，因为它们忽略了车辆交互与自车视觉观测之间的关系。我们提出了一种闭环交互式世界模型，将行为建模与视觉渲染相结合。首先，背景车辆（BV）策略通过模仿学习进行初始化，随后在闭环中与对渲染图像做出反应的端到端自车规划器进行多智能体强化学习微调，以使交互行为与真实日志相符。其次，这些交互产生的视点引导对每个三维高斯车辆资产进行逐高斯诊断，在保留观测到的外观的同时，减弱观测不足高斯上的视角相关颜色，并用生成的高斯填充从未观测到的表面。第三，通过一个编辑器根据车辆的驾驶意图渲染信号灯，该编辑器通过基于灯光状态分类器的反事实微调，学习车辆未观测到的灯光状态。在长尾闭环场景中，我们的方法将与真实世界交互行为的偏差降低了85%，并将新视角下的车辆峰值信噪比（PSNR）比最先进的世界模型提高了2.0dB。研究结果表明了背景车辆信号灯在世界模型中的重要性，渲染的信号灯传达的驾驶意图间接影响了四分之一场景中的自车驾驶行为。</td>
      <td style="width: 20%; vertical-align: top;">针对现有世界模型难以平衡驾驶场景行为真实性与视觉保真度的问题，本文提出了一种闭环交互式世界模型，将背景车辆的行为建模与视觉渲染相耦合。该方法通过多智能体强化学习和三维高斯诊断，显著提升了交互行为的真实性及渲染质量，有效支持了长尾场景下的自动驾驶评估。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>34. AR-WAM: efficient streaming world-action modeling for autonomous driving</strong><br><span>Baiting Luo, Shatadal Mishra, Ahmadreza Moradipari, Nejib Ammar</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-11-16</div><div>2026-11-16</div><div><a href="http://arxiv.org/abs/2611.21851v1">2611.21851v1</a> / <a href="https://arxiv.org/pdf/2611.21851v1">PDF</a></div><div>cs.CV, cs.AI, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>自动驾驶既需要预测交通演变，又需快速响应新观察。视频基础模型虽具备预测能力，但其重复的历史编码和迭代视频生成过程在驾驶场景中成本高昂。我们提出了 AR-WAM，这是一种高效的流式世界-动作模型，结合了自回归时序建模与单次前向的未来条件化。由于其视频主干是因果的，AR-WAM 可增量更新视觉上下文，复用以往计算并将未来预测建立在已观测运动的基础上。我们进一步假设，从近期观测中计算出的未来特征无需迭代视频生成即可提高动态交通中的泛化能力。因此，AR-WAM 在单次前向传递中获取这些特征并用于条件化轨迹生成，随后通过强化学习直接优化驾驶奖励来改进策略。在仅使用单前视摄像头的情况下，AR-WAM 在 NAVSIM-v1 上经监督训练后达到 91.5 PDMS，强化学习后达到 94.0，优于同类主流端到端世界-动作模型。在连续驾驶的动态环境中，受监督的 AR-WAM 能在决策过程中保持视觉历史，并超越了现有的强大基准模型。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶中视频基础模型计算成本高昂的问题，该论文提出了一种高效的流式世界-动作模型 AR-WAM。该模型利用因果视频主干和单次前向的未来条件化技术，在减少计算开销的同时实现了更佳的轨迹规划和驾驶性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>35. SuperGlance: Driving at a Glance with a Vision-Language Model</strong><br><span>Jieyuan Pei, Xin Yan, Mingwei Xu, Haiyi Zhang, Siyu Zou, Zhangyi Hu, Zhuoxuan Li, Yuguang Yang, Rongjunchen Zhang, Cheng Chi, Hui Xiong, Yan Wang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-11-14</div><div>2026-11-18</div><div><a href="http://arxiv.org/abs/2611.19138v2">2611.19138v2</a> / <a href="https://arxiv.org/pdf/2611.19138v2">PDF</a></div><div class="old-versions">旧版：<a href="http://arxiv.org/abs/2611.19138v1">v1</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>自动驾驶正转向视觉-语言-动作（VLA）模型。这些模型通过逐个解码来回答和规划，每一步都需要进行一次前向传播，因此生成一个规划可能耗时超过一秒。具身智能通常将这种缓慢的推理“系统 2”与快速行动的“系统 1”配对。人类驾驶员通过“系统 1”一瞥即可完成规划。更快速的设计通常将“系统 1”置于视觉-语言模型（VLM）之外，通过一个不具备 VLM 能力的规划器实现。然而，在 VLM 输出第一个标记之前，它已经将场景读取为一个隐藏状态。我们证明，一旦训练完成，该隐藏状态足以用于驾驶并回答关于模型所见场景的问题。SuperGlance 通过读取此隐藏状态，将仅含解码器的 VLM 转化为编码器风格的驾驶策略。其线性头对 5,273 条候选轨迹进行评分。由于集合固定，奖励可以在离线计算，从而使监督目标可以进行奖励加权，强化学习也能最大化精确的期望奖励。在策略训练前后，通过多选题训练使 VLM 在单次传递中保持其视觉能力，确保策略仍能回答关于驾驶场景的问题。训练问题针对捷径问题进行了构建，每个问题必须在两种选项顺序下均回答正确。为防止偏移，通过 KL 散度项使每个阶段保持在起始模型附近。单次传递为 VLA 提供了一条更可行的“系统 1”路径。SuperGlance 在回答视觉多选题方面的表现与基础 VLM 的解码能力相当。它在 84 毫秒的 GPU 时间内完成规划，比 Qwen-Drive-1.0 快六倍，且在 NAVSIM、PAI-AV 和 WOD-E2E 上的表现至少相当。在 AlpaSim 闭环测试中，两个规划器的每责任事故公里数在延迟 300 毫秒内保持一致，超过此值后下降。若将 GPU 时间计为延迟，SuperGlance 相较于 Qwen-Drive-1.0 的领先优势从 2.8 倍扩大至 3.9 倍。在延迟 1.2 秒时，我们模型的表现低于 Qwen-Drive-1.0 在 518 毫秒延迟时的表现。</td>
      <td style="width: 20%; vertical-align: top;">针对现有 VLA 模型规划推理缓慢的问题，SuperGlance 提出了一种利用 VLM 已有隐藏状态实现快速驾驶规划的方法。该方法通过将 VLM 转化为编码器风格的策略并直接对候选轨迹进行评分，在保持视觉理解能力的同时大幅提升了推理速度。实验表明，该系统在保证驾驶性能的前提下，显著降低了 GPU 推理延迟。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>36. Ego2Flow: Benchmarking the Traffic-System Impact of Autonomous Driving on Maps Distilled from Real-World Roads</strong><br><span>Yu Dong, Weiying Shen, Hangyu Li, Shu Han, Hong Li, Xiangbo Gao, Keshu Wu, Zhengzhong Tu, Soyoung Ahn, Zhiyuan Liu, Xiaopeng Li</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-11-13</div><div>2026-11-13</div><div><a href="http://arxiv.org/abs/2611.17720v1">2611.17720v1</a> / <a href="https://arxiv.org/pdf/2611.17720v1">PDF</a></div><div>cs.RO, cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶的评估主要侧重于自车的安全性和任务完成情况。然而，其在城市交通中的部署会产生车辆之间持续的相互作用，而这些集体效应尚未得到充分评估。我们引入了 Ego2Flow，这是一个用于评估自动驾驶对从真实城市提炼出的地图所产生的交通系统影响的闭环基准。为了构建用于持续闭环交通仿真的逼真三维城市环境，我们开发了一个代理引导的地图提炼框架，将真实世界的地图和观测结果与互补的地理信息相结合。通过迭代反馈机制和共同引导场景生成的交通信息图，该框架保留了车道拓扑、关键道路几何结构和决策相关的视觉条件，同时简化了非必要细节并补全了未观测区域。利用所提框架，我们生成并公开了六个来自 Argoverse 2 数据集的 CARLA 地图，这些地图覆盖了相应的真实世界区域，能够对真实和模拟观测下的驾驶行为进行配对比较。在这些地图上，Ego2Flow 评估了自动驾驶策略如何影响不同道路结构下的交通效率、安全、稳定性和能源消耗。与现有构建方法相比，我们的框架在配对的真实和模拟观测下的规划输出之间实现了最低的平均位移误差。我们进一步对具有代表性的驾驶策略进行了基准测试，以表征其对城市交通的系统级影响。</td>
      <td style="width: 20%; vertical-align: top;">针对当前自动驾驶评估缺乏对城市交通系统整体影响关注的问题，本文提出了 Ego2Flow 基准测试。该研究开发了一种代理引导的地图提炼框架，能够从真实城市数据生成逼真的闭环交通仿真环境。通过在这些地图上评估不同驾驶策略的系统级表现，该方法有效提升了仿真与真实观测的一致性，并为量化自动驾驶对交通效率与安全的影响提供了工具。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>37. From Foundation VLM to Versatile Driving VLM: A Triplet Incremental Training Approach</strong><br><span>Shengtao Wu, Zichao Dong, Weixuan Qiao, Xiaolu Liu, Xin Zhan, Junbo Chen, Jianke Zhu</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-11-12</div><div>2026-11-12</div><div><a href="http://arxiv.org/abs/2611.16727v1">2611.16727v1</a> / <a href="https://arxiv.org/pdf/2611.16727v1">PDF</a></div><div>cs.CV, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">VLM, distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>人们通常认为，要将通用视觉-语言模型（VLM）适配于自动驾驶（AD）领域，需要引入繁重的3D空间先验或进行侵入式的架构改造，以弥补其空间定位能力的不足。在本研究中，我们开展了一项反直觉的初步研究：现成的通用VLM已经在各种驾驶任务中表现出显著的适应性，而精确的度量深度才是主要的缺失环节，且这一瓶颈可以通过车载传感器和深度基础模型轻松解决。为此，我们提出了三元增量训练框架（Triplet Incremental Training Framework），这是一种非侵入式范式，能够在完全保留通用VLM开放世界能力的同时，无缝地为其注入3D几何感知能力。该框架由自动构建的（图像，深度，问答对）三元组驱动，通过统一的三流训练流水线运行：一个非冻结的主VLM流以适应驾驶任务，一个通过显式几何约束引导视觉骨干网络隐式构想3D场景几何的辅助深度流，以及一个采用对数级KL散度蒸馏以防止语义漂移的冻结孪生VLM流。关键在于，辅助深度分支在部署时会被丢弃，确保增强的几何感知不会带来任何推理开销。我们在涵盖3D空间感知、驾驶导向语言推理、端到端规划和通用多模态理解这四个不同能力的四个主要基准上对该框架进行了评估。我们的方法优于最先进的自动驾驶VLM，在3D感知方面可与领域特定专家模型相媲美，并成功保留了其原始的通用推理能力。这表明，三元增量训练为将通用基础模型转变为稳健的驾驶智能提供了一种统一且可直接部署的范式。</td>
      <td style="width: 20%; vertical-align: top;">针对通用视觉-语言模型在自动驾驶中空间感知能力不足的问题，本文提出了一种三元增量训练框架，通过引入辅助深度流和KL散度蒸馏，在不改变模型架构且保留通用能力的前提下增强其3D感知。该方法在无需额外推理成本的情况下，实现了自动驾驶任务性能的显著提升，并在多项基准测试中表现优异。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>38. ActWorld-JEPA: Action-Conditioned JEPA World Models Meet Latent Planning for End-to-End Autonomous Driving</strong><br><span>Ziying Song, Shengkai Zhang, Caiyan Jia, Lei Yang, Lin Liu, Yuchen Liu, Ziyang Liu, Zirui Li, Gang Wang, Peiliang Wu, Li Wang, Yadan Luo, Chen Lv</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-11-12</div><div>2026-11-12</div><div><a href="http://arxiv.org/abs/2611.16579v1">2611.16579v1</a> / <a href="https://arxiv.org/pdf/2611.16579v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>联合嵌入预测架构（JEPA）能够在潜在空间中进行未来预测，而无需进行像素重构。然而，仅凭潜在预测一致性并不能建立候选规划的相对驾驶质量。我们提出了 ActWorld-JEPA，这是一种用于基于候选方案驾驶的联合嵌入公式。其中，计划条件化JEPA（PC-JEPA）利用全局和逐步的轨迹意图来引导循环潜在预测，并通过门控交叉注意力将预测的未来与当前场景相结合；关系残差重排序（R3）在规划监督下对计划与未来表征之间的一致性和差异进行建模，从而产生针对基础规划得分的有界、门控残差修正。该公式在推理时仅使用观测到的上下文和提议的轨迹，将潜在预测与候选方案选择连接起来。基准测试结果显示，在 NAVSIM v1 navtest 上报告了 94.1 的 PDMS，最终选择器使用聚合的 NAVTEST 反馈进行了校准，在 NAVSIM v2 navtest 和 navhard 上分别报告了 91.6 和 42.7 的 EPDMS。在 nuScenes 评估中，报告了 1--6 秒内 1.20 米的平均 L2 误差和 0.76% 的预测碰撞率。这项工作为从 JEPA 的预测表征到基于预期后果的驾驶决策提供了一条有效的路径。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶中候选规划质量评估的问题，本文提出了 ActWorld-JEPA 框架，通过计划条件化预测架构和关系残差重排序机制，实现了潜在预测与驾驶决策的有效结合。该方法能够在无需像素重构的情况下，利用预测的未来后果对候选轨迹进行筛选，在多个自动驾驶基准测试中表现出色。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>39. CARE-Drive: Coupled Alternating Refinement for Ego-trajectories</strong><br><span>Xiao Ma, Yijun Chen, Zhiquan Hu, Jicheng Zhao, Ran Ji, Yuming Li, Chuang Dai</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-11-11</div><div>2026-11-13</div><div><a href="http://arxiv.org/abs/2611.15360v2">2611.15360v2</a> / <a href="https://arxiv.org/pdf/2611.15360v2">PDF</a></div><div class="old-versions">旧版：<a href="http://arxiv.org/abs/2611.15360v1">v1</a></div><div>cs.CV, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉-语言-动作（VLA）模型为端到端自动驾驶带来了多模态理解和世界知识。为了进一步提高预测轨迹的质量，现有研究引入了候选优化、残差去噪和标记校正。然而，这些方法通常关注整个轨迹的统一优化，对不同的物理量及其相互作用关注有限。我们进一步研究了轨迹优化中的物理专业化与协调，聚焦于位置和航向，以实现更简单、更直观的校正建模。为此，我们提出了CARE-Drive（自车轨迹的耦合交替优化），将轨迹优化分解为路径点残差校正和位置条件下的航向生成。通过模仿学习和未来标记辅助任务，主干网络提供预测表征和基础轨迹。位置专家预测有界的度量路径点残差，而航向专家在校正后的路径条件下，从相邻角度增量重建车辆方向。在冻结主干网络的情况下，两名专家通过监督初始化和强化微调交替优化。这种设计通过明确的物理专业化简化了优化过程，同时在预测和优化过程中保留了条件耦合。在NAVSIM v1数据集上，CARE-Drive达到了88.8的PDMS分数，比同一主干网络生成的未优化基础轨迹提高了2.4个点。消融研究进一步支持了专业化专家和分阶段训练的有效性。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶中轨迹预测优化不足的问题，本文提出了CARE-Drive框架，将轨迹优化分解为位置残差校正与位置条件下的航向生成两个专门任务。该方法通过耦合专家网络交替优化实现了更精准的轨迹修正，实验结果表明其在NAVSIM v1数据集上显著提升了预测性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>40. Route-Time Conflict Maps for Cooperative End-to-End Autonomous Driving</strong><br><span>Haohua Que, Mingkai Liu, Tianle Zhu, Zhipeng Bao, Yiping Li, Handong Yao</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-11-10</div><div>2026-11-10</div><div><a href="http://arxiv.org/abs/2611.13494v1">2611.13494v1</a> / <a href="https://arxiv.org/pdf/2611.13494v1">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>现有的协作端到端驾驶工作大多处于 SAE J3216 协作驾驶自动化 (CDA) 的 A 类（状态共享）水平：车辆仅交换感知信息而非意图，导致每辆车独立规划通行时间，这限制了协作，并可能在双方都礼让时导致死锁，或在双方都通行时导致碰撞。我们提出了 When2Go，这是一个通过在 CDA B 类及以上级别共享意图来学习何时通行的协作端到端驾驶系统。每辆车广播其激光雷达检测结果及其预测运动作为实例标记，连同其计划和预期轨迹。接收方将融合的检测结果、预测和合作伙伴的计划绘制成“路线-时间冲突图”，即规划范围内沿其路线的占用情况，规划器在此基础上对候选速度曲线进行评分。在两条预期轨迹冲突处，一个顺序门（基于通行权规则提炼的优先网络）决定谁先通行；由于两辆车根据相同信息进行评估，因此能达成一致的通行顺序。When2Go 模仿了 V2Xverse 的专家规则系统，通过对规划视野内无法观察到的停止行为进行重标定，避免了在无明显原因时学习等待。在我们的实验中，基准测试的 PID 控制器根据 When2Go 的航点而非预设路线进行转向，并关闭了对长时间等待车辆的强制推动功能。凭借单一模型，When2Go 在三个闭环 CARLA 基准测试中均创下了最先进的性能：在 InterDrive 无流量和有流量情况下分别获得 97.8 和 90.7 的驾驶评分（此前最高分别为 90.1 和 78.9），在公共 V2Xverse 协议上获得 70.0 分（重测 16 种方法中的最佳为 59.1），在 MDrive 上获得 88.2 分（重测最佳为 85.1），其车辆碰撞率为 95.0%（对比基准 87.7%）。</td>
      <td style="width: 20%; vertical-align: top;">针对现有自动驾驶协作中因缺乏意图共享导致的死锁或碰撞问题，本文提出了 When2Go 系统。该系统通过共享意图并构建“路线-时间冲突图”来协调车辆通行顺序，并利用基于规则的蒸馏网络进行决策。在多个闭环仿真基准测试中，When2Go 在驾驶评分和安全性方面均表现出显著优于现有方法的性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>41. DeltaForge: A Post-hoc Mixture-of-Experts VLA for Multi-Domain Autonomous Driving</strong><br><span>Bingzhang Wang, Mo Poorsartep, Yasaman Esfandiari</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-11-09</div><div>2026-11-09</div><div><a href="http://arxiv.org/abs/2611.11856v1">2611.11856v1</a> / <a href="https://arxiv.org/pdf/2611.11856v1">PDF</a></div><div>cs.LG, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>驾驶视觉-语言-动作（VLA）模型通常是针对特定领域逐个开发的：每个运营商在私有数据上对共享基础模型进行微调，从而产生难以整合到单一模型中的专用专家模型。随着异构领域的增加，权重合并会导致精度损失，而密集型专家混合路由的整合成本又极其昂贵。我们提出了 DeltaForge，据我们所知，这是首个用于自动驾驶的事后专家混合（post-hoc MoE）VLA 模型，它仅通过权重和一个小型代理数据集，就能将 N 个独立微调的领域模型整合为一个多领域模型。当不同运营商微调同一基础模型时，它们的权重更新往往共享大量结构。我们通过奇异值分解（SVD）共同分解所有更新，将每个更新拆分为共享部分（跨领域相同）和微小的领域特定部分，从而利用了这一特性。路由器随后仅需处理这些微小的领域特定部分，而非完整的专家权重，这保证了方法的效率。此外，我们在代理数据集的软标签上训练了两个协作的片段级盲路由器，分别针对视觉语言模型（VLM）推理专家和流匹配动力学专家。在涵盖城市、越野和高速公路等六个不同领域（包括汽车、卡车和全地形车）的测试中，DeltaForge 的精度接近各领域专家模型，且在参数量和计算成本接近单模型的情况下，超越了所有合并、路由、集中式和联邦学习基线。添加新领域仅需将其权重更新投影到共享基上，无需进行端到端的再训练。最终生成的模型还能泛化至从未明确训练过的领域组合。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶 VLA 模型难以高效整合多个领域模型的问题，DeltaForge 提出了一种事后专家混合方法，通过 SVD 分解权重更新来提取共享结构，从而在极低的计算成本下实现领域整合。该方法仅需少量代理数据即可完成训练，不仅在性能上超越了多种基线模型，还支持高效添加新领域且具备良好的泛化能力。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>42. Trajectory Evaluation via Rollout-Free World Model for End-to-end Autonomous Driving</strong><br><span>Junzhe Wang, Jinqing Zhang, Qingjie Liu</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-11-03</div><div>2026-11-03</div><div><a href="http://arxiv.org/abs/2611.05072v1">2611.05072v1</a> / <a href="https://arxiv.org/pdf/2611.05072v1">PDF</a></div><div>cs.RO, cs.AI, cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>尽管现有的候选轨迹评估器已显著提升了端到端规划的准确性，但其底层机制仍非最优。基于模型的评估器通常通过在规划范围内显式预测候选条件下的未来状态（即“展开”/rollout）来对评分进行未来感知。然而，展开过程会带来高昂的推理成本并累积预测误差。我们认为规划无需为每个候选轨迹重建完整的未来场景，仅需获取可靠比较所需的未来相关信息。因此，我们提出了RFWorld，一种用于端到端轨迹评估的无展开（Rollout-Free）世界模型。RFWorld构建了一个共享场景记忆，并通过带有语义监督的轻量级训练时时序读取机制将其塑造为可读取未来的表征，从而保持较低的训练开销。在推理阶段，候选轨迹通过稀疏空间读取直接查询共享记忆进行评分，这减少了约“规划范围乘以候选轨迹数量”倍的计算量，并避免了递归展开带来的误差。在NAVSIM和Bench2Drive上的实验表明，RFWorld学习到了更符合规划需求的世界表征，并取得了SOTA性能。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶中传统轨迹评估器因递归展开（rollout）导致的计算成本高及误差累积问题，本文提出了RFWorld无展开世界模型。该方法通过构建共享场景记忆并利用稀疏读取机制直接评估轨迹，在显著降低计算复杂度的同时避免了预测误差的传递，在多项基准测试中达到了领先水平。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>43. INTERACT: Learning Interaction-Aware World Dynamics from Driving Videos for Autonomous Driving</strong><br><span>Zhan Chen, Songyan Zhang, Wenhui Huang, Zirui Li, Zhidong Wang, Qihang Huang, Shiyu Fang, Chen Lv</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-11-02</div><div>2026-11-02</div><div><a href="http://arxiv.org/abs/2611.02526v1">2611.02526v1</a> / <a href="https://arxiv.org/pdf/2611.02526v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">world model, distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>安全自动驾驶不仅需要识别当前场景，还要求自车能够预测周围交通参与者在自身运动影响下的演变情况。然而，现有的端到端驾驶模型通常将场景编码为密集的视觉或鸟瞰图（BEV）特征，使得对象层面的交互保持隐式。我们提出了INTERACT（交互感知动作条件轨迹学习），这是一个三阶段框架，旨在从无标签的驾驶视频中学习基于槽位（slot-based）的对象中心世界模型，并将其迁移到轨迹规划中。INTERACT首先学习循环槽位，在无需对象标注的情况下将密集视觉特征分组为具有时间结构的场景实体表征；接着从槽位上下文和视频转换中推断潜在的自车动作，并利用这些动作来条件化未来槽位预测，从而捕捉自车运动与周围实体如何共同演化；最后，将学到的槽位、潜在动作和未来预测蒸馏到轨迹规划器中，以指导轨迹的生成与选择。在NAVSIM和nuScenes上的大量实验验证了INTERACT的有效性。特别是在NAVSIM上，该模型取得了最先进的性能，并在安全关键碰撞指标上有所提升。</td>
      <td style="width: 20%; vertical-align: top;">针对现有自动驾驶模型难以显式建模对象交互的问题，该论文提出了一种基于槽位的交互感知世界模型框架INTERACT。该方法通过从无标签视频中学习对象中心表征并引入动作条件预测，实现了对环境演化的建模，在提升轨迹规划安全性和性能方面表现优异。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>44. X-World 1.6: Building Controllable Virtual Cities with World Models</strong><br><span> XPeng,  :, Boyang Wang, Boyi Sun, Chaoda Zheng, Dongbin Zhang, Guangfeng Jiang, Hanlong Chen, Hongbin Lin, Jianlei Zheng, Jinhao Deng, Kai Yang, Kangjie Chen, Linkun Xu, Minqi Wang, Puyi Wang, Rongliang Cheng, Ruixin Liu, Shijia Chen, Shuang Deng, Sijia Chen, Sin Wai Choo, Tianyuan Xie, Xiangyu Li, Xianming Liu, Xingjie Liu, Xinlong Zheng, Xuejie Lv, Xuezhi Yang, Yi Guo, Yixiao Zeng, Yu Zhang, Yuecheng Ma, Yuhao Wang, Yuqi Zhang, Yuxin Peng</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-10-31</div><div>2026-10-31</div><div><a href="http://arxiv.org/abs/2611.00596v1">2611.00596v1</a> / <a href="https://arxiv.org/pdf/2611.00596v1">PDF</a></div><div>cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>将生成式世界模型应用于端到端的闭环评估和策略学习，需要精确的场景控制、一致的观测结果以及在长时间交互过程中维持高质量的生成能力。本报告介绍了 X-World 1.6，它推动了 X-World 1.0 向更可靠、更多功能的驾驶模拟器发展。升级后的基础模型提供了对交通语义（包括交通灯和道路标线）更细粒度的控制，并增强了多摄像头之间的空间一致性。虚拟城市功能通过一系列以多样化 2D 和 3D 参考为条件的模型扩展了场景构建能力，包括支持从单张图像生成多摄像头的未来视频。增强的后训练框架实现了高效的因果、少步生成，具有更强的时间相干性、在更长回放中更好的质量保持，以及与人类偏好更佳的对齐。我们还引入了专门的评估套件，以支持系统化评估并指导模型迭代。综上所述，这些升级扩展了 X-World 可以模拟的场景，提高了生成观测的效率和可靠性，从而支持其在自动驾驶开发中的更广泛应用。</td>
      <td style="width: 20%; vertical-align: top;">为了提升自动驾驶仿真中场景控制与长期生成的一致性，X-World 1.6 引入了更细粒度的交通语义控制、多视角空间一致性优化以及高效的因果生成框架。该研究通过增强的后训练方法和配套的评估套件，显著提升了虚拟城市场景生成的质量与可靠性，为端到端自动驾驶开发提供了更有效的仿真支持。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>45. Let LiDAR Decide Where to Look: Geometry-Measured Token Selection for Efficient Sparse Latent World Models</strong><br><span>Zeping Zhang, Zhuoya Zhao, Robert Laganière</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-10-29</div><div>2026-10-29</div><div><a href="http://arxiv.org/abs/2610.40935v1">2610.40935v1</a> / <a href="https://arxiv.org/pdf/2610.40935v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>以视觉为中心的自动驾驶模型每一帧会编码数以千计的图像标记，但其中大部分描绘的是天空、建筑物或空旷道路等与规划无关的内容。更糟糕的是，这些标记会分散规划器的注意力：研究表明，随机丢弃75%的标记其效果反而优于密集模型，因为规划器可以集中关注剩余的驾驶关键内容。基于这一发现，我们提出了几何感知标记选择（GATS），该方法利用激光雷达和雷达点投影，在视觉骨干网络运行前选择一小部分图像标记。由于选择器是基于测量的三维几何而非视觉特征进行操作，骨干网络仅对选定的图块进行编码，从而将端到端的计算量（FLOPs）降低了高达18倍。每个保留的标记都会从其激光雷达点获得一个三维锚点，并被输入到一个自监督的潜在世界模型中，该模型可以在无需框注释的情况下预测未来特征和三维位移。在25%的计算预算下，GATS在nuScenes数据集上的3秒L2位移误差为0.520米，NAVSIM上的EPDMS为88.9，以减少6.6倍的总计算量超越了密集基线（0.573米/85.9）。在极端的10%预算下（24 GFLOPs，18倍减少），它在nuScenes（0.537米对0.573米L2）和NAVSIM（87.9对85.9 EPDMS）上依然优于密集基线。在739个意图关键场景中，GATS覆盖了95.8%的危险车辆，并将碰撞率降至0.09%，比密集模型（0.34%）降低了73.5%。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶模型中冗余图像标记消耗计算资源的问题，本文提出了几何感知标记选择（GATS）方法，利用激光雷达几何信息在编码前筛选关键区域。该方法通过显著减少处理的图像标记数量，在大幅降低计算开销的同时，在规划任务和安全性指标上均超过了传统的密集模型。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>46. IntNet: A Communication-Driven Multi-Agent Reinforcement Learning Framework for Cooperative Autonomous Driving</strong><br><span>Leandro Parada, Kevin Yu, Panagiotis Angeloudis</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-10-25</div><div>2026-10-25</div><div><a href="http://arxiv.org/abs/2610.34466v1">2610.34466v1</a> / <a href="https://arxiv.org/pdf/2610.34466v1">PDF</a></div><div>cs.RO, cs.LG</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>通过多智能体强化学习（MARL）实现自动驾驶的安全性是一项关键且具挑战性的任务，原因在于环境的非平稳性、部分可观测性以及智能体间有效协作的必要性。尽管早期的协作式 MARL 方法旨在通过共享编码后的状态观测来改善协作，但我们发现这些策略在安全关键场景下是不够的。为了填补这一空白，我们提出了 IntNet，这是一种新颖的 MARL 框架，通过将车辆意图传输和自适应通信调度集成到一个统一的端到端学习范式中，共同优化所有组件以实现安全协作，从而提高安全性。我们方法的核心是一个观测预测模块，使智能体能够预测后续的策略输出，进而通过车联网络进行共享。我们的无模型架构采用图注意力网络来处理传入消息，并使用调度器组件动态优化通信图以提高带宽效率。我们在包含自动驾驶车辆和人类驾驶车辆的复杂城市环境中，将 IntNet 与最先进的通信式 MARL 方法进行了比较，结果显示该方法实现了更好的协作，降低了碰撞率，并将通信开销减少了高达 60%。通过大量实验，我们评估了该框架的学习效率、可扩展性以及在实现无碰撞轨迹时信息共享与带宽使用之间的平衡。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶在复杂协作场景下的安全挑战，本文提出了 IntNet 框架，通过引入意图预测共享与自适应通信调度机制来优化多智能体间的协作。该方法利用图注意力网络处理通信，在实现高效协同并显著降低通信带宽需求的同时，有效降低了碰撞率。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>47. TerraTransfer++: Demonstration-Free End-to-End Planner</strong><br><span>Zikang Xiong, Weixin Li, Zhouchonghao Wu, Akshay Rangesh, Saarth Bonde, Grantland Hall, Chen Tang, Yihan Hu, Wei Zhan</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-10-21</div><div>2026-10-21</div><div><a href="http://arxiv.org/abs/2610.30319v1">2610.30319v1</a> / <a href="https://arxiv.org/pdf/2610.30319v1">PDF</a></div><div>cs.RO, cs.AI, cs.CV, cs.LG</div></td>
      <td style="width: 10%; vertical-align: top;">distillation, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶在基准测试和实际部署中均已达到顶尖水平。然而，其标准训练范式在所有现有模式下都十分昂贵：模仿学习需要大规模驾驶日志，其行为分布仅能覆盖极少数的安全关键情况；而在逼真模拟器中进行的闭环强化学习，虽然能提供多样化行为，但受限于样本效率、每步渲染成本以及大型视觉骨干网络的计算开销。向量化模拟器中的自我博弈改变了这一经济性：通过每秒数百万次的采样步数，可以获得包含驾驶日志中不存在的碰撞、近距离避让和恢复等自然多样化的状态分布，并从基本的驾驶质量奖励中衍生出高度响应的策略。我们的方法利用了这种非对称性。我们通过自我博弈预训练单一策略，将其轨迹蒸馏为一种既能规划又能执行的流匹配教师模型，并在冻结的预训练视觉骨干网络上训练轻量级适配器，通过动作KL散度、批次关系低秩结构损失以及轨迹匹配损失来重现教师模型的潜在空间。所有目标都溯源于自我博弈策略，因此对齐过程无需监督已记录的轨迹：仅需（图像，场景状态）对齐数据集即可，无需模仿学习预训练所依赖的精选专家演示。通过这一自我博弈教师模型，我们获得了两个端到端学生模型：一个在逼真3D高斯溅射闭环基准测试HUGSim上表现优于所有已发布模仿学习方法的闭环策略，以及一个在NAVSIM navhard上达到59.4 EPDMS（超过了包括DriveZero-Scale在内的所有已发布方法）且在navtest上达到95.5 PDMS的规划器，且全程无需人工演示。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶对昂贵人工演示数据的依赖，该论文提出了一种基于自我博弈的无演示训练框架TerraTransfer++。该方法通过自我博弈生成多样化轨迹并将其蒸馏给学生模型，从而在无需人工示教的情况下，在闭环基准测试和规划任务中均实现了优于现有方法的性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>48. SafeDriveVLA: Navigation-Conditioned World Model Dreaming for Conflict-Aware End-to-End Autonomous Driving</strong><br><span>Shaoyuan Xie, Zihan Zhang, Jingxuan Wang, Jiashu Qu, Xiaoqing Liang, Lingdong Kong, Junchi Lu, Henrik I. Christensen, Qi Alfred Chen</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-10-14</div><div>2026-10-14</div><div><a href="http://arxiv.org/abs/2610.20609v1">2610.20609v1</a> / <a href="https://arxiv.org/pdf/2610.20609v1">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉-语言-动作（VLA）模型在自动驾驶领域正受到关注，它们继承了大型语言模型（LLMs）的常识先验，并将导航接口从固定的指令集扩展为自由形式的自然语言指令。然而，这种开放式接口暴露了一个新的脆弱面：粗心的驾驶员可能会发出在当前场景下不安全的指令，恶意用户也可能故意发出危险指令。我们提出了第一个同时评估导航遵循、冲突意识以及对抗鲁棒性的基准套件。现有的 VLA 模型在上述两方面均表现不足：SimLingo 在闭环中无法完成任何语言指令下的变道，且所有模型在面对冲突信号时性能都会急剧下降。我们提出了 SafeDriveVLA，这是第一个自动驾驶 VLA 模型，它（1）明确预测三级导航合规模式，以将冲突推理与动作生成解耦；（2）利用导航条件下的世界模型幻象（dreaming）来指导这一预测。与以往推出专家或规划动作的世界模型不同，我们的模型专注于严格遵循导航信号，从而展示何时遵循指令是安全的。SafeDriveVLA 在 Bench2Drive 上达到了 88.16 的驾驶得分（DS）和 68.64% 的成功率（SR），与最好的 SimLingo 变体相比，闭环语言遵循能力提升了 49.3%，在不安全指令下的碰撞次数从 60 次减少到 38 次。视频演示可在我们的项目页面观看。</td>
      <td style="width: 20%; vertical-align: top;">针对开放式语言指令可能引发的不安全自动驾驶行为，本文提出了 SafeDriveVLA 模型。该模型通过引入导航合规模式预测和导航条件下的世界模型幻象，有效实现了冲突推理与动作生成的解耦。实验证明，该方法在提升导航遵循能力的同时，显著增强了系统在面对不安全指令时的安全性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>49. OccWAM: Occupancy World-Action Models with Joint Scene-to-Ego Flow Matching</strong><br><span>Qihang Huang, Wenhui Huang, Collister Chua, Shiyu Fang, Zhan Chen, Songyan Zhang, Zhidong Wang, Daiying Tian, Chen Lv</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-10-13</div><div>2026-10-13</div><div><a href="http://arxiv.org/abs/2610.17688v1">2610.17688v1</a> / <a href="https://arxiv.org/pdf/2610.17688v1">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>占用世界模型为未来的驾驶场景提供了结构化的度量表示，使其成为端到端自动驾驶的有前景的基础。然而，现有的占用感知规划器通常通过分层耦合或并行多任务学习将占用预测与动作生成结合起来。分层方法将占用作为动作生成前完全预测的未来，或作为动作条件的推演用于轨迹评估；而并行多任务方法则通过单独的分支或辅助目标在规划的同时预测占用。这些接口要么保留明确的生成顺序，要么存在角色不对称，限制了轨迹形成过程中世界预测与动作生成之间的相互作用。我们提出了OccWAM，一种占用原生的世界-动作模型，通过以场景表示为条件的流匹配，联合生成密集的未来占用和连续的自我车辆轨迹。基于这种联合表述，我们引入了场景到自我（scene-to-ego）的世界-动作流匹配，这是一种两阶段表述。第一阶段预测以场景为中心的占用情况以及绝对自我轨迹，为未来场景演变提供稳定的表示。随后，相同的预测世界被重新索引到由初始轨迹诱导的未来自我框架中，其中自我运动通过相邻位姿增量表示，第二个联合流细化了以自我为中心的占用和运动，以实现与动作对齐的规划。与基于视频的世界-动作模型不同，OccWAM保留了明确的语义几何结构，无需像素合成即可进行直接的规划推理。在Bench2Drive和nuScenes上的大量实验表明，该模型在闭环驾驶、开环规划和未来占用预测方面均达到了最先进的性能。</td>
      <td style="width: 20%; vertical-align: top;">针对现有占用感知规划方法中世界预测与动作生成交互不足的问题，本文提出了OccWAM模型。该方法采用两阶段流匹配机制，通过联合建模场景占用与自我轨迹，实现了更加紧密且稳定的规划与预测。实验证明，该模型在闭环及开环驾驶任务中均取得了优异的性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>50. AUGUstus: Autonomous Driving VLA Model with Unified Generation and Understanding</strong><br><span>Yuqi Ye, Caigao Jiang, Zhuonan Wang, Congyuan Pei, Chao Qu, Changhao Peng, Junhong Lin, Qize Yu, Zetian Song, Guangzhao Fu, Chongruo Wu, Shiyu Huang, Shuchang Zhou, Honggou Yang, Wei Gao</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-10-12</div><div>2026-10-12</div><div><a href="http://arxiv.org/abs/2610.16985v1">2610.16985v1</a> / <a href="https://arxiv.org/pdf/2610.16985v1">PDF</a></div><div>cs.CV, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉-语言-动作（VLA）模型通过利用世界知识和理解能力来应对长尾场景，在端到端自动驾驶方面展现出巨大潜力。然而，现有的 VLA 模型存在两个局限性：1）退化为视觉-动作（VA）模型。为了实现低延迟，基于回归或流的方法直接生成动作，但未能充分利用视觉语言模型（VLM）的理解能力，导致动作不安全且不可解释。2）自回归带来的高延迟。自回归方法通过序列化生成思维链（CoT）和动作 Token 来充分利用 VLM 的理解能力，但高延迟阻碍了其部署。为了在利用 CoT 辅助动作生成的同时实现低延迟部署，我们提出了 AUGUstus，一个具有统一生成与理解能力的自动驾驶 VLA 模型。我们将基于扩散的动作生成与自回归的 CoT 理解统一在一个模型中，其中理解仅服务于生成。联合 CoT 监督在共享表示中保留了 VLM 的空间理解能力，从而实现更安全、更准确的轨迹规划。AUGUstus 的模式将动作生成置于 CoT 之前，使得训练期间 CoT 能够监督可靠的动作，而推理时仅需动作输出，从而实现低延迟。我们还提出了统一的 GRPO 算法 AUGUstus-GRPO，用于联合优化动作和 CoT，进而提升动作表现。实验表明，AUGUstus 在 NAVSIMv1 上达到 94.6 PDMS，在 NAVSIMv2 上达到 90.7 EPDMS，无需评分模块即可达到 SOTA 规划性能。在 nuScenes 数据集上，它取得了 0.27 米的平均 L2 误差和 0.05% 的平均碰撞率，优于对比方法。为了验证其实用性，我们在内部数据上使用 512 张 NVIDIA H800 GPU 训练约 2 天，并在 1000 公里的内部数据集上进行评估，同时在实车上进行了初步部署，实现了 12 Hz 的运行速度。</td>
      <td style="width: 20%; vertical-align: top;">针对现有自动驾驶 VLA 模型在低延迟与高质量理解能力之间的权衡问题，该论文提出了 AUGUstus 模型，通过将基于扩散的动作生成与自回归思维链理解统一，实现了低延迟的推理。该模型通过联合 CoT 监督优化轨迹性能，在多项基准测试中表现卓越，并已成功在实车上进行初步部署。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>51. ConDenseDrive: Knowledge-Dense, Token-Sparse Visual Encoder for End-to-End Autonomous Driving</strong><br><span>Shengzhen Li, Yongkang Li, Hao Gao, Chenxi Wu, Yajing Sun, Lu Hou, Wenyu Liu, Xinggang Wang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-10-12</div><div>2026-10-12</div><div><a href="http://arxiv.org/abs/2610.16908v1">2610.16908v1</a> / <a href="https://arxiv.org/pdf/2610.16908v1">PDF</a></div><div>cs.CV, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶需要在严格的延迟限制下，通过丰富的时空表征来支持场景理解和轨迹规划。然而，大多数系统使用通用的图像预训练来初始化视觉编码器，并对每个摄像机视图和输入帧的所有补丁标记（patch tokens）进行密集处理，这限制了表征质量和推理效率。为了应对这些挑战，我们提出了 ConDenseDrive，这是一种用于端到端自动驾驶的知识密集型、标记稀疏型视觉编码器。我们的三阶段框架首先通过从三个视觉基础模型中蒸馏互补的视觉、语义和几何知识，使编码器达到知识密集。随后，它将蒸馏后的编码器适配到多帧端到端驾驶任务中，并将时空上下文集成到用于规划的寄存器标记（register tokens）中。最后，通过应用寄存器引导的标记压缩，使编码器实现标记稀疏化，在减少冗余补丁计算的同时实现了 2.0 倍的加速，并提升了规划性能。ConDenseDrive 在 NAVSIM v1 上达到 94.5 PDMS，在 NAVSIM v2 上达到 90.8 EPDMS，并在 HUGSIM 的零样本评估中取得了 37.4 的 HD-Score。广泛的实验和定性分析表明，视觉编码器的设计为实现可靠且高效的端到端驾驶提供了一条有效的路径。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶中视觉编码器计算效率低和表征能力不足的问题，本文提出了 ConDenseDrive。该方法通过多模型知识蒸馏增强表征能力，并利用寄存器引导的标记压缩技术实现计算稀疏化。实验表明，该模型在显著提升推理速度的同时，在多项驾驶评估基准上实现了更优的规划性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>52. YOUDrive: Driving Style as a Composable Direction for End-to-End Autonomous Driving</strong><br><span>Guantian Zheng, Lidong Yu, Tianyu Gao, Jiaxing Chen, Jiashu Li, Chen Lv</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-10-10</div><div>2026-10-10</div><div><a href="http://arxiv.org/abs/2610.14802v1">2610.14802v1</a> / <a href="https://arxiv.org/pdf/2610.14802v1">PDF</a></div><div>cs.CV, cs.AI, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端驾驶策略在实现强大任务性能的同时，对驾驶风格的控制能力有限。驾驶风格描述了车辆如何加速、制动和保持距离。未经显式偏好调节训练的策略在推理时缺乏直接调整这些行为的机制。我们提出了YOUDrive，这是一个用于连续且可组合驾驶风格控制的视觉-语言-动作规划器。我们将每个教师的行为蒸馏为任务向量，即一种学习到的参数更新，旨在规划器的表征中诱导出一个风格方向。这些方向可以在推理时进行缩放和组合，而无需重新训练骨干网络。在这些方向的调节下，流匹配解码器对多模态轨迹分布进行建模，并生成运动学上可行的运动方案。我们引入了风格对齐得分（SAS），用于描述在经过安全和任务筛选后的人类参考运动学行为。在NAVSIM navtest测试中，单个系数即可单调控制六种教师派生角色在驾驶激进程度上的表现，同时PDMS在测试的个体和混合配置下均保持在0.90以上，最高达到0.954。进一步分析表明，在控制场景上下文后，存在系统性的策略特定运动学特征，而所评估的离散风格标签提供的解释力有限。相关代码、检查点和指标将会发布。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶中驾驶风格难以直接调节的问题，该论文提出了YOUDrive，通过将教师行为蒸馏为可组合的任务向量，实现了对驾驶风格的连续控制。该方法利用流匹配解码器生成运动学上可行的轨迹，在保持高性能的同时，允许推理阶段灵活调节驾驶行为的激进程度。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>53. ManeuverFlow: Maneuver Hypothesis Generation with Future Evidence for Trajectory Evaluation and Refinement in End-to-End Autonomous Driving</strong><br><span>Yuhao Wei, Yong Chen, Chen Yang, Yingchen Wang, Delin Ouyang, Lingfeng Qi, Qi Lan, Zhanhua Zhang, Jie Li, Guofa Li</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-10-09</div><div>2026-10-09</div><div><a href="http://arxiv.org/abs/2610.13409v1">2610.13409v1</a> / <a href="https://arxiv.org/pdf/2610.13409v1">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>复杂场景下的端到端规划必须利用场景上下文和未来风险来建模多样的驾驶意图，并选择最合适的轨迹。然而，多查询回归方法可能会退化为单一模式，而基于锚点和生成式的规划器则面临扩展性瓶颈：较小的候选集合限制了机动覆盖率或高质量轨迹的发现，而较大的集合则增加了生成和评分的成本。我们提出了ManeuverFlow，它能够一步生成不同意图下的轨迹，并利用当前和未来的证据对其进行评估和优化。该模型选择相关的机动模式，从高斯混合先验中提取相应的噪声，并通过机动路由的专家混合MeanFlow场将其映射为特定意图的轨迹。模型将当前特征与世界模型预测的未来特征沿各候选路径进行聚合，形成用于PDM因子预测的轨迹特定证据。利用相同的证据，优化器为所选候选者预测局部Frenet残差；随后对优化并保留的候选者进行联合重新评分以进行选择。凭借轻量级的TransFuser风格ResNet-34主干网络，ManeuverFlow在NAVSIM v1/v2 navtest上分别达到了90.6的PDMS和90.1的EPDMS。在WorldEngine最近的3DGS闭环基准测试中，它在记录交通和IDM控制交通下分别取得了75.19和74.58的最高PDMS*评分。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶中轨迹生成与评估的扩展性瓶颈，该论文提出了ManeuverFlow框架。该方法通过机动路由的混合专家场生成轨迹，并利用世界模型预测的未来特征进行证据聚合，实现了轨迹的精准评估与精细化调整。实验表明，该模型在多个基准测试中均取得了领先的性能指标。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>54. FPD-Drive: Future Policy Distillation for End-to-End Autonomous Driving</strong><br><span>Li-Heng Chen, Qifeng Chen, Chengwei Wu, Yingjie Zhang, Sheng Yang, Hongbo Fu, Shaoqing Ren</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-10-09</div><div>2026-10-09</div><div><a href="http://arxiv.org/abs/2610.13232v1">2610.13232v1</a> / <a href="https://arxiv.org/pdf/2610.13232v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶模型通常在真实驾驶日志上进行训练，这些日志仅记录了每个场景中实际执行的轨迹，这为学习其他有效行为提供了有限的监督。多目标监督可以缓解这一局限性，但更广泛的轨迹覆盖范围使得安全候选者的选择更具挑战性。我们提出了 FPD-Drive，这是一种端到端规划器，它将特权的未来知识提炼到视觉驾驶策略中，以改善多轨迹监督和安全选择。具体而言，我们引入了“未来特权多目标蒸馏”（Future-Privileged Multi-Target Distillation），将能够访问已记录未来观测结果的教师模型中的多样化、高质量轨迹目标转移给学生模型，从而将监督范围扩展到单一的人类轨迹记录之外。在候选者选择方面，我们进一步引入了“安全感知评分校正”（Safety-Aware Score Correction），以纠正附近安全与不安全候选者之间的排序错误，并提高安全候选者被低估的安全评分。在部署时，学生模型既不需要未来观测数据，也不需要教师模型推理。我们的基础模型在 NAVSIM v1 navtest 上达到了 94.9 的 PDMS，在 NAVSIM v2 navhard 上达到了 55.9 的 EPDMS。扩展后的 FPD-Drive-Pro 将这些分数分别提升至 95.5 PDMS 和 58.1 EPDMS，在两个基准测试中均达到了对比方法中的最佳性能（SOTA）。在 HUGSIM 上的零样本闭环评估进一步产生了 45.1 的 HD-Score 和 55.3 的 RC。</td>
      <td style="width: 20%; vertical-align: top;">该论文针对端到端自动驾驶模型仅能从单一真实轨迹学习的局限性，提出了 FPD-Drive 框架。该方法通过蒸馏特权未来信息实现多目标监督，并引入安全感知评分校正机制以优化候选轨迹的选择，从而显著提升了驾驶策略的安全性和规划性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>55. SDPAD: A Fully Spike-Driven Pipeline for End-to-End Autonomous Driving</strong><br><span>Chengjun Zhang, Yuhao Zhang, Jie Yang, Mohamad Sawan</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-10-08</div><div>2026-10-08</div><div><a href="http://arxiv.org/abs/2610.11583v1">2610.11583v1</a> / <a href="https://arxiv.org/pdf/2610.11583v1">PDF</a></div><div>cs.RO, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶需要兼顾高精度与边缘部署低成本的轨迹规划器。最先进的人工神经网络（ANN）规划器虽然满足了精度要求，但伴随着沉重的密集计算代价；而脉冲神经网络（SNN）虽然通过稀疏的事件驱动算术展现了显著的节能潜力，但在规划精度上仍大幅落后。我们提出了 SDPAD，一个全脉冲驱动的端到端规划管线，旨在弥合这一差距。SDPAD 通过量化的 ANN2SNN 转换将预训练的 ANN 感知栈转换为整数脉冲形式，利用脉冲驱动最大值（SDM）深度分布（Spike-3D-Lift）将多视图图像提升至鸟瞰图（BEV）空间，并引入 Spike-QFormer 进行规划。Spike-QFormer 是一种脉冲查询 Transformer，其中从 BEV 场景中提取的自车、智能体和地图查询通过可学习的路径点查询进行融合，并辅以可变形脉冲交叉注意力细化。所有操作均由整数脉冲控制，推理过程为单次前向传播，无需时间模拟循环。在 nuScenes 开环基准测试中，SDPAD 的平均 L2 误差为 0.40 米，碰撞率为 0.12%，与强大的 ANN 规划器相当，且能耗仅为 69.9 mJ，不足近期 ANN 基线模型的 2%。在 NAVSIM 的闭环评估中，SDPAD 达到 86.3 PDMS，超过了先前的 SNN 规划器 SAD 4.3 分，并在极低的能耗下与主流 ANN 规划器水平相当。据我们所知，SDPAD 是首个在端到端自动驾驶中进行评估的全脉冲驱动规划器，证明了 SNN 在复杂驾驶任务中能够媲美密集型 ANN。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶中高能耗与规划精度之间的平衡问题，本文提出了一种名为 SDPAD 的全脉冲驱动规划管线。该方法通过 ANN2SNN 转换、脉冲驱动的 BEV 空间提升以及脉冲查询 Transformer，在保持与主流 ANN 规划器相当精度的同时，显著降低了能耗。实验结果表明，SDPAD 在 nuScenes 和 NAVSIM 基准测试中均展现了优异性能，验证了 SNN 在复杂驾驶任务中的竞争力。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>56. PlanWAM: Planning-Shaped Future Representations for End-to-End Autonomous Driving</strong><br><span>Jinchang Xu, Hongda Yu, Fengwei Dong, Wenhui Huang, Xi Wei, Yongzhi Liu, Sunan Zhang, Jirao Wang, Chen Lv, Bingbing Li, Guodong Yin, Weichao Zhuang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-10-08</div><div>2026-10-08</div><div><a href="http://arxiv.org/abs/2610.11382v1">2610.11382v1</a> / <a href="https://arxiv.org/pdf/2610.11382v1">PDF</a></div><div>cs.RO, cs.LG</div></td>
      <td style="width: 10%; vertical-align: top;">world model, distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶中的世界模型通过预测未来的场景演变，为轨迹规划提供前瞻性信息。现有方法主要研究如何预测未来以及如何利用预测结果，但很少探讨哪种未来表示形式对规划最为有效。为此，我们提出了PlanWAM，即规划驱动的世界动作模型。其核心思想是让规划任务塑造未来的状态表示，从而保留对规划最关键的信息。潜空间世界模型通过历史观测预测这种经过规划塑造的未来潜表示，并将其用于实现前瞻性规划。具体而言，我们首先使用时间寄存器金字塔（Temporal Register Pyramid）以感知最近状态的方式压缩多帧历史信息，学习面向未来推理和规划的紧凑历史表示。随后，我们引入一个能够观测真实未来帧的特权未来后验分支，并通过轨迹规划目标来塑造其未来潜表示，从而获得规划导向的未来潜表示。通过“后见之明到前瞻之见”（Hindsight-to-Foresight）的蒸馏过程，训练仅依赖历史的先验分支来预测该未来潜表示。预测出的未来潜表示作为规划上下文，引导轨迹的生成与选择。PlanWAM在NAVSIM-v1/v2 navtest上分别取得了93.8 PDMS/90.9 EPDMS的成绩，并在零样本设置下的闭环HUGSIM中达到了38.7的HD-Score，展示了在开环和闭环评估中领先的规划性能。广泛的实验进一步证明，规划塑造的未来表示为世界动作模型提供了一种有效且可部署的前瞻性形式。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶中未来表示对规划有效性不足的问题，本文提出了PlanWAM模型。该方法通过将规划任务嵌入到潜空间的未来表示学习中，利用特权蒸馏技术让模型学习对轨迹规划最具价值的前瞻性信息。实验表明，PlanWAM在开环和闭环自动驾驶任务中均表现出优异的规划性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>57. Towards Reliable Vision-Language Models for Autonomous Driving</strong><br><span>Manasa Mariam Mammen, Priyanka Mary Mammen, Zafer Kayatas, Stefan Wagner</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-10-01</div><div>2026-10-01</div><div><a href="http://arxiv.org/abs/2610.01531v1">2610.01531v1</a> / <a href="https://arxiv.org/pdf/2610.01531v1">PDF</a></div><div>cs.AI, cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉-语言模型（VLMs）在自动驾驶领域的场景理解、驾驶推理、决策制定及端到端驾驶等任务中正得到越来越多的探索。随着其作用日益显著，确保其鲁棒性和可靠性变得愈发重要。在现实条件下，视觉输入可能会因传感器缺陷和环境状况而退化，这可能影响模型的预测及其置信度。这种退化在自动驾驶中尤为令人担忧，因为安全关键型决策要求模型不仅能做出准确预测，还要能识别预测何时可能不可靠。在这项工作中，我们在四个与驾驶相关的问答数据集上评估了五种视觉-语言模型（Qwen3.5-9B、Gemma4-E4B、LLaVA-OneVision-7B、DriveFusion/DriveFusionQA-4B 和 NVIDIA Alpamayo-1.5-10B），涵盖了单帧、多视图、多帧和单目输入等不同的视觉输入设置。结果显示，视觉损坏对模型、数据集和输入设置的影响各不相同，准确性和置信度的可靠性也随条件而异。随后，我们应用了一种近期的推理时方法——视觉证据增强（VEA），以检验其能否提高模型在退化视觉条件下的可靠性。我们发现 VEA 在某些模型和数据集上提升了性能，尽管这种增益并非在所有设置中都保持一致。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶中视觉退化影响模型可靠性的问题，本文评估了五种主流视觉-语言模型在多种输入设置下的表现。研究表明视觉损坏对模型性能影响显著且具有差异性，并验证了视觉证据增强方法在部分场景下能有效提升模型性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>58. RoXDrive: Closed-Loop Reinforcement Learning for End-to-End Autonomous Driving via Action-Faithful Rollouts</strong><br><span>Hongbin Lin, Chaoda Zheng, Yiming Yang, Xiangyu Li, Shijia Chen, Jinhao Deng, Kangjie Chen, Dongbin Zhang, Jie Feng, Yu Zhang, Xianming Liu, Shuguang Cui, Boyang Wang, Zhen Li</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-09-29</div><div>2026-09-30</div><div><a href="http://arxiv.org/abs/2609.36851v2">2609.36851v2</a> / <a href="https://arxiv.org/pdf/2609.36851v2">PDF</a></div><div class="old-versions">旧版：<a href="http://arxiv.org/abs/2609.36851v1">v1</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">world model, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶策略通常通过在记录的演示数据上进行模仿学习进行训练，而无需观察其自身行为的后果，这导致在闭环实际部署中产生因果混淆。为了解决这一问题，强化学习（RL）后训练通过利用世界模型作为交互式训练环境来生成未来场景以改进策略，提供了一种有前景的替代方案。然而，现有方法要么依赖基于重构的模拟器，提供有限的反事实交互，要么采用合成模拟器以实现长视野闭环交互，但代价是存在巨大的仿真到现实（sim-to-real）差距。最近，视频世界模型表现出了生成逼真的多步未来预测的能力，但可能无法忠实反映动作条件，导致动作与视觉的不匹配。在本文中，我们引入了RoXDrive，这是一个即插即用的闭环强化学习框架，通过识别动作忠实的世界模型预测结果来实现可靠的策略优化。该框架包含两个阶段：1）模型预训练：除了基于模仿的策略预训练外，我们设计了一个动作-视觉忠实度评估器，利用我们几何感知的辅助轨迹监督进行逆动力学估计，从而能够对视觉动力学是否忠实反映动作条件进行长视野评估。2）动作忠实强化学习后训练：智能体与世界模型进行迭代交互以形成长视野场景预测，并仅保留动作忠实的结果用于密集的安全感知评分和场景级闭环强化学习后训练。在nuScenes和一个包含超过13万个训练场景的内部数据集上的广泛实验表明，该方法在各类规划器中均实现了持续的性能提升，在使用DiffusionDrive于nuScenes上时，安全违规率降低了27.6%，在使用Qwen3-VL于内部数据上时，安全违规率降低了33.7%。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶中模仿学习导致的因果混淆问题，本文提出了RoXDrive框架，通过引入动作-视觉忠实度评估器筛选高质量的世界模型预测结果。该方法通过在闭环强化学习中仅保留动作忠实的预测进行训练，有效解决了视频生成与动作不匹配的问题，显著提升了自动驾驶策略的安全性和规划能力。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>59. AD-E2E-JEPA: A Joint-Embedding Predictive Architecture For End-to-End Autonomous Driving</strong><br><span>Haoran Zhu, Wancong Zhang, Yann LeCun, Anna Choromanska</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-09-28</div><div>2026-09-28</div><div><a href="http://arxiv.org/abs/2609.34085v1">2609.34085v1</a> / <a href="https://arxiv.org/pdf/2609.34085v1">PDF</a></div><div>cs.RO, cs.AI, cs.CV, cs.LG</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>自动驾驶需要能够理解物理世界、进行推理规划并安全操作的世界模型。本文首先系统地评估了现有的动作条件联合嵌入预测架构（JEPA）世界模型在端到端自动驾驶（E2EAD）中的应用，包括 LeWM、DINO-WM 和 JEPA-WM。为了将世界模型质量与策略学习隔离开来，我们采用了目标条件零样本规划设置，在不训练任何驾驶策略的情况下，利用地面真值未来观测作为目标来评估这些模型。我们发现现有的基于 JEPA 的世界模型要么在驾驶方面准确但计算昂贵，要么计算高效但不足以进行规划。为了解决这一权衡，我们提出了 AD-E2E-JEPA，它引入了一种应用于投影块嵌入的 SIGReg 正则化可学习投影器。该投影器将规划块数量减少了 16 倍，将嵌入维度减少了 4 倍，在保持规划性能的同时实现了 100 倍的推理加速，在 256 条候选轨迹上进行 8 帧展开的运行时间仅为 0.8 秒。在不训练任何驾驶策略的情况下，该世界模型本身在 256/8,192 个候选轨迹词汇表上进行展开，平均能在 4.0/2.8 米的位移内到达 20 米远的目标。在 NAVSIMv2 基准测试中，它在目标条件零样本规划中实现了 67.3/72.9 的 EPDMS（含乘法安全指标）和 84.1/86.5 的 EPDMS$^{\dagger}$（不含安全指标）。实验进一步表明，自监督预训练的投影器将下游模仿学习的性能从 80.2 提升至 85.4 EPDMS。源代码可在 https://github.com/HaoranZhuExplorer/AD-E2E-JEPA 获取。</td>
      <td style="width: 20%; vertical-align: top;">针对现有自动驾驶 JEPA 世界模型在推理效率与规划精度之间的权衡问题，本文提出了 AD-E2E-JEPA 架构。该模型通过引入 SIGReg 正则化的投影器，在显著提升推理速度的同时保持了良好的零样本规划性能，并有效提升了下游模仿学习的效果。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>60. Sim-to-Real Aware End-to-End Learning Environment for Micromobility</strong><br><span>Shouma Amano, Takuya Azumi</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-09-24</div><div>2026-09-24</div><div><a href="http://arxiv.org/abs/2609.28969v1">2609.28969v1</a> / <a href="https://arxiv.org/pdf/2609.28969v1">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>尽管端到端自动驾驶系统展现出了潜力，但模拟器无法捕捉差速驱动和全向轮等特定运动学特性，这阻碍了其在微移动车辆上的应用。本文提出了一个面向WHILL Model CR车辆的、具备仿真到现实（sim-to-real）感知能力的端到端学习环境，该环境基于AWSIM和ROS 2构建。为了最小化仿真与现实之间的差距，研究利用真实世界数据通过贝叶斯优化调整物理参数，从而降低了各种驾驶场景下的轨迹误差。此外，本文引入了一种为基于世界模型的智能体稳定训练而设计的同步架构。在模拟避障设置中，使用DreamerV3训练的端到端策略表现出了学习进展并实现了任务完成。进一步地，该策略展示了从仿真到实体车辆的直接迁移能力，使车辆能够在无需微调的情况下，在现实世界的走廊复制环境中绕过纸箱导航。本文为微移动仿真到现实策略的研究提供了实践基础。</td>
      <td style="width: 20%; vertical-align: top;">针对微移动车辆仿真与现实差距大的问题，本文构建了一个基于AWSIM和ROS 2的专用端到端学习环境，通过贝叶斯优化对物理参数进行校准。研究引入了同步架构以支持基于世界模型的智能体稳定训练，并成功实现了DreamerV3策略从模拟环境到物理车辆的无微调迁移。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>61. AnchorReasoning: A Visual Grounding and Causal Reasoning Dataset in Long-Tail Autonomous Driving Scenarios</strong><br><span>Zhipeng Bao, Wenjie Zhao, Tianle Zhu, Haohua Que, Chence Yang, Geng Yuan, Qianwen Li</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-09-23</div><div>2026-09-23</div><div><a href="http://arxiv.org/abs/2609.28366v1">2609.28366v1</a> / <a href="https://arxiv.org/pdf/2609.28366v1">PDF</a></div><div>cs.CV, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉语言模型（VLM）为长尾自动驾驶提供了一种有前景的方案，但现有的驾驶数据集在连接决策关键的视觉证据与推理规划方面提供的监督有限。我们介绍了 AnchorReasoning，这是一个基于 WOD-E2E 构建的视觉基础推理数据集，包含 416,119 帧标注数据和涵盖四大类及 19 个细分类型的 395,379 个决策关键元素。每一帧均组织为视觉基础思维链（VG-CoT），将决策关键元素的识别与定位、元素属性与影响、驾驶行为原理以及动作与轨迹规划联系起来。我们进一步开发了一种课程监督微调策略，逐步学习这些层次化能力，并提出了一种用于评估定位质量的目标尺寸感知基础指标。在八种通用、具身 AI 和自动驾驶专用主干网络上的实验表明，VG-CoT 监督改善了基础推理和轨迹预测效果。在各模型中，5 秒的 ADE 和 FDE 分别降低了 7.84 和 11.86，而 RFS Frame 和 Cluster 分别提升了 1.66 和 1.70。这些性能增益是在平均减少 18.5 个推理 token 和降低 0.32 秒/帧推理延迟的情况下实现的，证明了以决策为中心的视觉基础监督对于长尾自动驾驶中 VLM 推理和规划的价值。</td>
      <td style="width: 20%; vertical-align: top;">针对长尾自动驾驶场景中缺乏决策关键视觉推理数据的问题，本研究提出了 AnchorReasoning 数据集，构建了包含视觉基础思维链的层次化标注体系。通过采用课程监督微调策略和目标尺寸感知评估指标，该方法有效提升了视觉语言模型在复杂驾驶任务中的推理精度与轨迹预测性能，同时降低了推理延迟。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>62. ForeDrive: Foresight-Guided End-to-End Autonomous Driving with a Planning-Relevant Latent World Model</strong><br><span>Sinuo Wang, Zichong Gu, Yuhan Huang, Wenxin Wen, Xun Yang, Yiqing Zhang, Xingyu Zhang, Ningyu Che, Jie Ling, Qiankun Yu, Wei Liu, Jing Xu, Xinggang Wang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-09-22</div><div>2026-09-23</div><div><a href="http://arxiv.org/abs/2609.26299v2">2609.26299v2</a> / <a href="https://arxiv.org/pdf/2609.26299v2">PDF</a></div><div class="old-versions">旧版：<a href="http://arxiv.org/abs/2609.26299v1">v1</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">world model, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>现有的潜在世界模型通常针对未来可预测性进行优化，但由此生成的表征并不一定对自动驾驶的规划任务有用。预测通常用于预训练或辅助监督，而非作为轨迹生成的直接条件信号。我们提出了 ForeDrive，它学习了一种与规划相关的潜在表征，并将其非对称地耦合到扩散变换器（DiT）规划器中。该规划器利用 JEPA 风格的世界模型学习的多视界潜在未来表征；规划梯度更新共享的在线编码器，同时通过停止梯度路由仅利用预测损失来训练潜在预测器。由于预测的未来在不同视界下可靠性不一，且鸟瞰图（BEV）轨迹与图像标记未对齐，我们采用了门控视觉融合、未来状态注入和轨迹自适应偏差（TAB）技术，在不覆盖当前观测的情况下引入未来潜在表征作为引导。ForeDrive 仅通过纯模仿学习进行训练，且在推理时仅使用当前的正面视角图像作为视觉输入，在 NAVSIM v1 上达到了 89.9 的 PDMS 分数，在 NAVSIM v2 上达到了 90.0 的单阶段 EPDMS 分数，且无需强化学习或外部轨迹评分器。</td>
      <td style="width: 20%; vertical-align: top;">针对现有世界模型表征对规划任务支持不足的问题，本文提出了 ForeDrive，通过将与规划相关的潜在表征与扩散规划器非对称耦合，提升了预测信息的利用效率。该方法引入了门控视觉融合与轨迹自适应偏差等机制，使规划器能有效融合未来预测信息，在无需强化学习的情况下实现了高性能的端到端自动驾驶。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>63. ZYT-World: A Real-Time Controllable World Model for Closed-Loop Autonomous-Driving Simulation</strong><br><span>Boni Hu, Xiong Wei, Haoming Huang, Yong Huang, Chenbo Wang, Yi Yang, Jiancheng Wang, Ruicheng Zhu, Zhimin Yang, Guanglai Liu, Qiaowan Jin, Dongzhuo Wang, Haiwei Kuang, Jiajun Fan, Yue Wu, Jiaxin Wei, Hao Sun, Feihong Yan, Yuyao Zhou, Wei Bi, Kaixuan Wang, Zichao Guo, Xiaozhi Chen</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-09-18</div><div>2026-09-22</div><div><a href="http://arxiv.org/abs/2609.21712v2">2609.21712v2</a> / <a href="https://arxiv.org/pdf/2609.21712v2">PDF</a></div><div class="old-versions">旧版：<a href="http://arxiv.org/abs/2609.21712v1">v1</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">world model, distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>生成式世界模型为端到端及视觉-语言-动作驾驶策略提供了可控且可重复的闭环仿真，但实际部署中存在三个未解决的需求：忠实地以原生分辨率重现鱼眼和针孔混合相机阵列；协调因果化的单步交互与长时稳定性及低延迟；以及在重访地点时保持场景身份的一致性。我们提出了ZYT-World，这是一种单一架构，可原生生成四个视场角大于180°的鱼眼视图和三个针孔视图。投影特定的Plucker适配器编码相机几何结构，自我运动自适应层归一化提供全局运动控制，轻量级的像素对齐布局通过实例级边框、朝向和颜色来调节交通参与者和信号。异构训练结合了全阵列几何覆盖与高分辨率细节。通过教师强制、因果一致性蒸馏、自我滚存分布匹配蒸馏和RigCritic评估，我们将40步双向教师模型转化为单步潜空间流式生成器，并由RigCritic对七视图阵列进行联合评估。1900万参数的变分自编码器解码器（TinyVAE）、W8A8量化以及推理引擎分别降低了解码、主干网络和增量执行成本。最后，源自真实采集的跨轨迹对训练了一个插件式隐式记忆模块，以保留特定地点的证据。在内部多视图测试集上，单步模型保留了超过90%的教师模型PSNR和SSIM，而FID、FVD和LPIPS指标保持在教师模型的11%以内。在仅考虑生成器的时间测试中，其速度比40步双向教师模型快107.7倍。TinyVAE的解码速度比Wan快59.8倍。30秒的滚存测试和跨轨迹重访展示了预期的长时性能和记忆行为。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶闭环仿真中多相机阵列生成面临的分辨率、延迟及记忆一致性挑战，本文提出了ZYT-World模型。该方法通过采用投影适配器、轻量级布局调节以及多种蒸馏技术，实现了高效的单步流式多视角图像生成。实验结果表明，该架构在保持高画质的同时显著提升了推理速度，并具备良好的长时稳定性与场景记忆能力。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>64. OPTED: On-Policy Fine-Tuning for End-to-End Driving using a Render-Free Teacher</strong><br><span>Damiano Da Col, Maximilian Igl, Peter Karkus, Kashyap Chitta, Boris Ivanovic, Marco Pavone, Konrad Schindler, Christos Sakaridis</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-09-17</div><div>2026-09-17</div><div><a href="http://arxiv.org/abs/2609.20756v1">2609.20756v1</a> / <a href="https://arxiv.org/pdf/2609.20756v1">PDF</a></div><div>cs.RO, cs.CV, cs.LG</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>由于仅增加预训练数据规模带来的收益递减，后训练在自动驾驶等物理人工智能领域变得日益重要。端到端驾驶策略通常在开环环境下通过行为克隆人类示范进行预训练。然而，闭环部署期间的累积误差可能导致车辆脱离训练数据分布，从而增加发生安全事故的风险。虽然闭环后训练可以缓解这一风险，但对于基于传感器的策略而言，这需要昂贵的仿真支持。我们提出了 OPTED（一种用于端到端驾驶的同策略微调方法），它将强化学习从端到端策略的后训练中解耦：利用特权教师模型在向量化输入（高清地图和边界框）上进行强化学习训练，随后该教师在闭环后训练过程中为预训练的学生模型提供监督。我们将 OPTED 应用于 TransFuser 和 VaVAM 两个基于摄像头的模型，并利用真实驾驶日志的神经重建（3DGS）在 AlpaSim 中对其进行微调。实验结果显示，驾驶得分分别提升了 1.6 倍和 9.5 倍。受控实验表明，OPTED 在闭环性能上与直接强化学习后训练相当，但所需的模拟器交互次数减少了约三个数量级，同时能更好地保持人类先验。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶模型在闭环部署中的累积误差问题，本文提出了一种名为 OPTED 的同策略微调方法。该方法通过引入基于向量化输入的特权教师模型来指导学生模型的闭环后训练，显著降低了仿真需求并提升了驾驶性能。实验证明，该方法在保持人类先验的同时，能以极高的效率显著增强现有模型的驾驶表现。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>65. MILER: Semantic Mid-Level Representation for Sim-to-Real Reinforcement Learning in Unstructured Autonomous Driving</strong><br><span>Thomas Steinecker, Denis Trescher, Alexander Bienemann, Thorsten Luettel, Mirko Maehlisch</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-09-17</div><div>2026-09-17</div><div><a href="http://arxiv.org/abs/2609.20747v1">2609.20747v1</a> / <a href="https://arxiv.org/pdf/2609.20747v1">PDF</a></div><div>cs.RO, cs.LG</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>强化学习因其具备超越人类表现的潜力和自主学习策略的能力，成为一种极具前景的方法。然而，由于非结构化环境在模拟到真实（Sim-to-Real）迁移方面存在挑战，强化学习在非结构化自主驾驶中的应用依然稀缺。本研究提出了 MILER，一个支持零样本（Zero-shot）模拟到真实迁移的端到端策略框架。在离线训练阶段，我们利用自定义的语义中级表示（MLR）模拟器，通过强化学习训练策略网络，并将控制输出直接应用于自行车模型。在真实车辆部署阶段，通过 BEVFusion 处理摄像头和激光雷达数据，生成与 MLR 模拟器一致的语义鸟瞰图表示。策略网络生成的动作并非直接作用于真实车辆，而是采用轨迹对齐策略，实现了感知与控制的零样本模拟到真实迁移。我们在包含多种障碍物、发夹弯、高达 33.6 km/h 的速度及越野路段等多挑战的测试轨道上对该框架进行了广泛评估。实验中，我们在 3.0 公里的测试轨道上使用两辆不同的车辆完成了 17.3 公里的无人干预驾驶，验证了该方法的有效性。此外，整套软件栈均可在 Jetson AGX Orin 上运行。</td>
      <td style="width: 20%; vertical-align: top;">针对非结构化环境自主驾驶在模拟到真实迁移中的挑战，本文提出了 MILER 框架。该方法通过引入语义中级表示和轨迹对齐策略，实现了感知与控制的零样本迁移，并在实车测试中表现出良好的自动驾驶性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>66. RAF-VLA: Representation Alignment with the Future for End-to-End Autonomous Driving</strong><br><span>Dogun Kim, Yongjae Lee, Joonhee Lim, Yeina Lee, Junhyeok Park, Moogeun Park, Dongsuk Kum</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-09-15</div><div>2026-09-15</div><div><a href="http://arxiv.org/abs/2609.17728v1">2609.17728v1</a> / <a href="https://arxiv.org/pdf/2609.17728v1">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;"></td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>近期用于自动驾驶的视觉-语言-动作（VLA）模型通过在预测驾驶动作的同时预测未来驾驶场景来整合世界模型，展现出了强大的规划性能。未来驾驶场景被用作密集监督信号，鼓励策略学习对规划有用的丰富内部表示。然而，这些世界建模型VLA依赖于显式的未来生成来学习此类表示，从而引入了两个关键限制：额外的训练负担和推理延迟。为了解决这些限制，我们提出了RAF-VLA（Representation Alignment with the Future），这是一种基于VLA的自动驾驶框架，通过来自未来帧表示的直接引导来塑造与规划相关的内部表示。RAF-VLA采用了“未来对齐监督微调”方法，通过一种简单的正则化手段，在学习驾驶动作的同时，将策略的隐藏状态与从预训练世界编码器获得的未来帧表示进行对齐。这种简单的对齐方式使RAF-VLA避免了与未来生成相关的训练负担和推理延迟。在NAVSIM基准测试上的大量实验表明，RAF-VLA在训练样本量显著减少的情况下，达到了与最先进的VLA规划器相当的规划性能。此外，RAF-VLA仅产生了3.8%的训练开销和可忽略不计的1毫秒推理开销。</td>
      <td style="width: 20%; vertical-align: top;">针对现有世界建模型VLA自动驾驶模型依赖显式未来生成带来的计算负担和延迟问题，该论文提出了RAF-VLA框架。该方法通过将策略隐藏状态与预训练世界编码器的未来帧表示进行直接正则化对齐，在无需生成未来场景的情况下有效提升了规划性能。实验结果证明，该方法在显著降低训练和推理开销的同时，保持了与主流模型相当的规划效果。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>67. DriveZero: End-to-End Driving Beyond Human Demonstrations</strong><br><span>Hao He, Chengcheng Hu, Zirun Su, Heng Zhang, Haisong Liu, Jinke Li, Haochen Tian, Zhenwei Shen, Hongyang Li, Zhichao Li, Yunchen Yang, Bochao Huang, Siyu Zhang, Kuangye Chen, Xiongjie Zhang, Wentao Dai, Hengchen Dai, Siyuan Liu, Zehao Huang, Naiyan Wang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-09-05</div><div>2026-09-05</div><div><a href="http://arxiv.org/abs/2609.06055v1">2609.06055v1</a> / <a href="https://arxiv.org/pdf/2609.06055v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>大多数端到端自动驾驶系统通过模仿人类驾驶日志进行学习，导致其习得行为受限于记录轨迹的质量和覆盖范围。本报告提出了 DriveZero，这是一个超越人类演示学习驾驶行为的端到端系统。它将驾驶分解为感知模型和动作模型，分别在各自最适用的领域进行预训练，并将其结合为一个端到端规划器。这两个模型需要不同的学习方法：感知模型必须理解世界，受益于大规模且多样化的视觉数据；动作模型必须与世界交互，需要闭环反馈。在动作方面，我们引入了 DriveRL，这是一个混合智能体闭环强化学习框架。它将真实驾驶日志转化为交互式世界，并通过闭环演练利用 PPO 训练特权教师策略。在感知模型方面，DriveVFM 仅通过原始图像将多个冻结的视觉基础模型（包括 DINOv3、SigLIP2、SAM 和 Depth Anything V2）整合为单一主干，无需任何特定任务的标注。DriveZero 随后统一了这两者：一个仅依赖摄像头的规划器，通过其演练轨迹提炼冻结的 DriveRL 教师模型。该目标条件教师还可以在增强驾驶意图下进行查询，提供记录数据无法实现的、多样且目标一致的监督信号。在 nuPlan 上，DriveRL 配合价值引导的测试时动作搜索，在 Val14、Test14-hard 和 Test14-random 社区划分的非响应和响应模式下均取得了 93.57 的平均分，在所有三个划分上均超过了 Log-Replay 专家模型。DriveZero 在无需任何人际轨迹监督的情况下，在 NAVSIMv1、NAVSIMv2 和闭环 HUGSIM 基准测试中实现了最先进的性能。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶受限于人类演示质量的问题，本文提出了 DriveZero 系统，将感知与动作模型分开预训练并整合为闭环规划器。该方法通过引入闭环强化学习框架 DriveRL 和视觉基础模型整合方案 DriveVFM，实现了无需人类轨迹监督的训练。实验结果表明，DriveZero 在多个主流自动驾驶基准测试中均达到了最先进的性能水平。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>68. Continuous Actions from Discrete Minds: Latent-Aligned Planning for End-to-End Autonomous Driving</strong><br><span>Ruoyu Yao, Yusen Xie, Qingzhao Liu, Pei Liu, Zewei Yang, Yipeng Zhu, Xiaolong Wang, Jun Ma</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-09-03</div><div>2026-09-03</div><div><a href="http://arxiv.org/abs/2609.04070v1">2609.04070v1</a> / <a href="https://arxiv.org/pdf/2609.04070v1">PDF</a></div><div>cs.CV, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>弥合视觉语言模型（VLM）的离散推理与自动驾驶中物理约束连续性之间的差距仍然是一项重大挑战。在这项工作中，我们介绍了LaPla，这是一个统一的视觉-语言-行动（VLA）框架，其特征在于潜在对齐规划（latent-aligned planning），能够将语义理解无缝地基础于精确的运动执行中。我们首先设计了一种基于残差向量量化变分自编码器（VQ-VAE）的动作分词器，旨在捕捉车辆运动学并将轨迹特征编码到结构化的潜在空间中。LaPla并没有依赖会导致量化误差的离散码本查找，而是将这种表征重新用作物理先验，以弥合高维语义与原始行动空间之间的模态差距。具体而言，给定集成了多视图图像、历史动作和文本指令的多模态输入，LaPla结合了并发动作查询，在单次前向传递中因果地关注多模态上下文，并将隐藏状态直接投影到预训练的VQ-VAE潜在空间中。随后，冻结的解码器将这些连续的潜在变量转化为动作，有效消除了量化误差并确保了物理上合理的轨迹，同时避开了耗时的自回归生成。在nuScenes基准测试上的广泛实验表明，LaPla实现了具有竞争力的开环性能，与最先进的VLA方法相比，将长程L2误差降低了15.52%。在NVIDIA AlpaSim模拟器上的闭环评估进一步证实了其在确保平稳驾驶进度方面的卓越能力，成功率提高了33.34个百分点，并显著降低了推理延迟。</td>
      <td style="width: 20%; vertical-align: top;">针对视觉语言模型难以直接输出符合物理约束的自动驾驶动作问题，本文提出了LaPla框架。该方法通过设计基于VQ-VAE的动作分词器实现潜在对齐规划，将多模态语义直接映射到连续的动作潜在空间。实验结果表明，该方法在减少计算延迟的同时，显著提升了自动驾驶轨迹预测的精确度与成功率。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>69. SV-WAM: An Efficient Surround-View World-Action Model for End-to-End Autonomous Driving</strong><br><span>Jinyang Wang, Shiwei Li, Junjian Wang, Zhiqiang Deng, Jianbin Gao, Yihang Zhao, Liu Liu, Yongjia Zhao, Jinlong Chen, Huirui Xu, Yifeng Pan, Kangwei Liu, Fan Ren, Ji Tao, Minghao Yang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-09-03</div><div>2026-09-03</div><div><a href="http://arxiv.org/abs/2609.03602v1">2609.03602v1</a> / <a href="https://arxiv.org/pdf/2609.03602v1">PDF</a></div><div>cs.CV, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>世界模型（WMs）通过学习未来场景动态的预测表示，在端到端自动驾驶领域展现出巨大潜力。然而，在推理过程中生成未来视频会引入巨大的计算开销，导致许多近期的驾驶世界模型为了高效部署而仅采用单前置摄像头作为输入。这种设计限制了在变道、合流和转弯等安全关键场景下的空间覆盖能力。为了解决这一局限性，我们提出了SV-WAM，这是一种在保持高效推理的同时保留全六目摄像头观测的环视世界-动作模型（WAM）。SV-WAM利用未来视频预测作为共享生成模型内部动作学习的密集训练监督，而不是作为推理时的输出。该设计的核心是一个以动作为中心的因果掩码，它在联合动作-视频去噪过程中阻止动作标记关注未来视频标记。因此，视频分支可以在部署时被丢弃，从而实现高效的纯动作规划。此外，我们引入了一种可微的可行驶区域合规正则化器，用于惩罚接近或越过可行驶边界的车辆足迹角，从而提高了规划的安全性和边界感知能力。在闭环NAVSIMv2基准测试和开环nuScenes基准测试上的广泛实验表明，SV-WAM以较低的推理延迟实现了最先进的规划性能，并具备卓越的零样本迁移能力。</td>
      <td style="width: 20%; vertical-align: top;">针对现有端到端自动驾驶世界模型在环视覆盖与计算效率之间的权衡问题，本文提出了一种名为SV-WAM的高效环视世界-动作模型。该模型通过在训练中引入视频预测作为监督信号，并配合以动作为中心的因果掩码，实现了在推理阶段仅输出动作规划的轻量化部署。实验表明，该方法在保证较低延迟的同时，显著提升了驾驶规划的安全性与性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>70. Long-Horizon Consistent and Interaction-Aware World Models for Multi-Style End-to-End Driving</strong><br><span>Yuxuan Han, Kunyuan Wu, Liyunong Yang, Zilu Wang, Cansen Jiang, Yi Xiao, Liang Hu</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-09-03</div><div>2026-09-03</div><div><a href="http://arxiv.org/abs/2609.03225v1">2609.03225v1</a> / <a href="https://arxiv.org/pdf/2609.03225v1">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">world model, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶越来越多地采用基于世界模型的强化学习框架，通过“想象回放”（imagined rollouts）来提高学习效率。然而，现有的世界模型存在三个主要局限：长程想象回放中的时间不一致性、对自我-环境交互建模不足，以及对多样化驾驶风格的适应性有限。为了应对这些挑战，我们提出了 StyleDrive，这是一个基于世界模型的学习框架，在统一的学习范式下同时实现了长程一致性、显式解耦的交互交通状态，并支持多风格策略优化。首先，我们引入了一种时间一致性正则化方法，通过门控交叉注意力机制整合历史潜在状态，从而稳定长程想象回放并减轻误差累积。其次，我们设计了一个显式状态解耦模块，将与自我相关的交互状态与无关状态分离开来，使得在复杂交通场景下的决策更具可解释性和效率。第三，我们通过群组相对策略优化实现了多风格驾驶行为，用轨迹级相对优势取代了单步奖励优化，在无需重训的情况下降低了奖励方差并支持了多种驾驶风格。我们在 Bench2Drive 闭环驾驶基准上评估了 StyleDrive，获得了 88.44 的驾驶评分（较之前最好的基于世界模型的方法提升了 17.08）和 66.82 的成功率（提升了 16.58）。此外，我们将 StyleDrive 部署在真实的自动导引车平台上，展示了其在动态驾驶场景中良好的模拟到现实（sim-to-real）迁移能力。</td>
      <td style="width: 20%; vertical-align: top;">针对现有自动驾驶世界模型在长程一致性、交互建模及风格适应性上的不足，本文提出了 StyleDrive 框架。该方法通过引入时间一致性正则化、显式状态解耦模块以及群组相对策略优化，显著提升了驾驶决策的稳定性和多样性。实验证明该方法在闭环基准测试中表现卓越，并具备良好的实车迁移潜力。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>71. Roadside-Cooperative Autonomous Driving: From Data Platform to Vision-Language End-to-End Reasoning</strong><br><span>Yitao Xu, Tong Wu, Yiyan Wu, Guoji Xu, Yanbo Jiang, Jiahao Wang, Zehong Ke, Junkai Jiang, Fang Zhang, Jianqiang Wang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-08-21</div><div>2026-08-21</div><div><a href="http://arxiv.org/abs/2608.21032v1">2608.21032v1</a> / <a href="https://arxiv.org/pdf/2608.21032v1">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>车路协同（V2X）技术能够实现视距外感知，缓解单车感知中的遮挡问题。然而，现有的 V2X 基准测试对闭环评估和语言引导监督的支持有限，阻碍了用于端到端协同驾驶的视觉语言模型（VLM）的发展。为了解决这些限制，我们推出了 V2XBench，这是一个具有同步车端-路侧感知和闭环评估功能的仿真平台，以及 Chat-V2XBench，一个用于协同推理的渐进式结构化视觉问答（VQA）数据集。基于这一基准设施，我们提出了 AURORA，这是一个端到端协同驾驶框架。AURORA 配备了双视角感知架构，通过查询级跨视角查询对齐与融合（CQAF）模块，缓解了车端和路侧视角之间的空间和语义差异。利用生成的统一 Token，经过 LoRA 微调的 VLM 能够连接语义推理与生成式轨迹规划。在 V2XBench 上进行的广泛闭环评估表明，AURORA 在严重遮挡场景下达到了最先进的性能，路径完成率为 98.21%，驾驶评分为 76.02，同时仅需较低的路侧通信带宽。总之，这项工作开创了一种可扩展的 V2X-VLM 范式，为下一代协同自动驾驶铺平了道路。</td>
      <td style="width: 20%; vertical-align: top;">针对现有车路协同基准测试在闭环评估与语言监督方面的不足，本文提出了 V2XBench 仿真平台及 Chat-V2XBench 数据集。在此基础上，研究团队设计了名为 AURORA 的端到端协同驾驶框架，通过跨视角融合与视觉语言模型实现了高效的推理与轨迹规划。实验证明，该方法在严重遮挡环境下显著提升了驾驶性能，且具备低带宽通信的优势。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>72. Planning-Oriented End-to-End Autonomous Driving: Architectures, Evaluation, and Emerging Paradigms</strong><br><span>Yanchen Guan, Xingcheng Liu, Bin Rao, Chengyue Wang, Guofa Li, Yunjian Li, Lishengsa Yue, Zhiyong Cui, Chengzhong Xu, Zhenning Li</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-08-20</div><div>2026-08-20</div><div><a href="http://arxiv.org/abs/2608.20111v1">2608.20111v1</a> / <a href="https://arxiv.org/pdf/2608.20111v1">PDF</a></div><div>cs.RO, cs.ET</div></td>
      <td style="width: 10%; vertical-align: top;">world model, distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶已从摄像头到控制的回归模型，演变为使用结构化表征、轨迹级输出以及日益逼真的评估协议的规划导向系统。本综述回顾了这一转变过程，涵盖了行为克隆、条件模仿学习、特权蒸馏、BEV与向量化规划、统一感知-预测-规划架构、基于世界模型的规划器以及视觉-语言-动作系统。我们认为，现代端到端驾驶的关键区别不在于是否使用了中间表征，而在于这些表征是否经过学习、监督和评估，以支持安全、可行且符合路线要求的规划。为了整理相关文献，我们从输入表征、规划输出、监督信号和评估协议四个维度对现有方法进行了归纳。我们进一步审视了基准测试从开环轨迹匹配向闭环仿真、非反应式真实日志评估、长尾测试以及基于人类偏好的指标的转变。我们的分析强调，若脱离与基准一致的评估，架构的进步将难以解读，且单纯基于位移的开环指标对于证明安全和符合人类行为的驾驶证据有限。最后，我们总结了在不确定性感知规划、学习者与专家不匹配、运行时安全保障、语言-动作映射、世界模型验证以及可复现基准测试方面所面临的挑战。</td>
      <td style="width: 20%; vertical-align: top;">该论文系统回顾了端到端自动驾驶从简单控制模型向规划导向架构的演进，总结了现有方法的关键分类维度并分析了评估基准的转变。文章指出，未来研究需聚焦于闭环评估与更安全的规划方案，以解决当前领域在真实驾驶场景及基准测试中所面临的挑战。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>73. BrainWAM: Action-Space Coordination of Semantic Priors and Predictive Dynamics for Autonomous Driving</strong><br><span>Bing Zhan, Shuyao Shang, Jiahao Gu, Shuo Lu, Yuan Xu, Zhao Wang, Yida Wang, Xueyang Zhang, Kun Zhan, Lue Fan, Zhaoxiang Zhang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-08-13</div><div>2026-08-13</div><div><a href="http://arxiv.org/abs/2608.12854v1">2608.12854v1</a> / <a href="https://arxiv.org/pdf/2608.12854v1">PDF</a></div><div>cs.RO, cs.AI, cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>自动驾驶需要在语义约束和预测动力学下进行规划。然而，现有的端到端驾驶方法通常只强调这一需求的一个方面：视觉-语言-动作（VLA）模型利用 VLM 先验进行语义推理，而世界动作模型（WAM）通过生成式世界建模提供具备未来感知能力的预测。这自然激发了能够同时利用语义先验和预测动力学的统一规划器的需求。然而，我们发现通过联合标记级注意力进行的简单组合会遭遇注意力分配不匹配的问题，即语义捷径会主导共享注意力空间并抑制预测动力学。受神经科学中复杂行为源于功能专门化系统间协调的证据启发，我们提出了 BrainWAM，这是一种结构化的动作空间协调框架，它将语义推理和预测性世界建模转化为两条专门的动作导向路径，并在紧凑动作表示层面将它们对齐。我们进一步引入了一种异步修正流推理策略，通过视频与动作去噪解耦，在缩短推理延迟的同时保留了与规划相关的预测上下文。BrainWAM 在 NAVSIM v1（89.5 PDMS）和 NAVSIM v2（89.6 EPDMS）上均达到了最先进的性能，始终优于仅使用 VLA 或 WAM 的方法，凸显了 BrainWAM 作为自动驾驶系统一种实用且有前景的方向。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶中语义推理与预测动力学难以有效结合的问题，本文提出了 BrainWAM 框架，通过在动作空间协调两个专门的路径并配合异步修正流推理策略，实现了两者的有机融合。该方法在 NAVSIM 基准测试中优于现有的单一范式方法，展示了在自动驾驶规划任务中的优越性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>74. FactorDrive: Adaptive Multi-Step Reasoning Driven by Planning-Critical Factors for End-to-End Autonomous Driving</strong><br><span>Guolei Huang, Tengfei She, Yuxuan Lu, Yao Huang, Yuqi Ye, Yongjun Shen</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-08-10</div><div>2026-08-10</div><div><a href="http://arxiv.org/abs/2608.09591v1">2608.09591v1</a> / <a href="https://arxiv.org/pdf/2608.09591v1">PDF</a></div><div>cs.RO, cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉-语言模型（VLMs）提升了场景理解能力，并实现了端到端自动驾驶中的显式推理。然而，现有方法在将空间-物理证据整合到规划推理方面尚显不足，推理适应性仍然较为粗糙，无法满足特定场景的规划需求。此外，在自动驾驶后训练中，针对规划质量的推理路径优化研究尚属空白。为了解决这些局限性，我们提出了 FactorDrive，这是一个由规划关键因素（PCFs）驱动的自适应多步推理端到端自动驾驶框架。我们首先执行大规模驾驶领域指令微调以建立基础驾驶知识。在此基础上，我们构建了 PCF-CoT，这是一个将规划推理建立在轨迹相关空间-物理证据之上的思维链（CoT）数据集，并围绕场景特定的 PCF 组织推理，使推理路径的构成和深度能够适应不同的规划需求。我们进一步引入了质量搜索引导的组相对策略优化（QS-GRPO），它利用轨迹级规划奖励引导蒙特卡洛树搜索（MCTS）以发现更高规划质量的推理路径，并利用产生的响应通过 GRPO 优化策略，从而提升轨迹规划性能。在开环（nuScenes）和闭环导向（NAVSIM）基准测试上的广泛实验表明，FactorDrive 实现了最先进的规划性能。</td>
      <td style="width: 20%; vertical-align: top;">该研究针对现有自动驾驶模型推理能力不足和规划需求适配性差的问题，提出了 FactorDrive 框架。该方法通过引入规划关键因素驱动的思维链数据集，以及结合质量搜索引导的组相对策略优化，有效提升了自动驾驶系统的推理深度与轨迹规划性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>75. DH-VLM: Dual-Horizon Cooperative Latent Reasoning for Autonomous Driving</strong><br><span>Ziyi Song, Chen Xia, Hang Yu, Sheng Zhou, Zhisheng Niu</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-08-10</div><div>2026-08-10</div><div><a href="http://arxiv.org/abs/2608.09333v1">2608.09333v1</a> / <a href="https://arxiv.org/pdf/2608.09333v1">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>面向自动驾驶的大规模语言模型能够增强全局理解和长程规划能力。然而，当部署在独立车辆上时，有限的传感范围和遮挡问题限制了决策的可靠性，且巨大的计算和延迟开销使得车载部署变得不切实际。协作驾驶通过利用外部代理进行信息交换提供了潜在的解决方案，但现有方法在实际约束下的语义推理能力仍然有限。为了应对这些挑战，我们提出了DH-VLM，这是一个双视野协作潜在推理框架，实现了基础设施与自车之间的非对称语义协作。基础设施聚合多层隐藏状态以形成全局推理视野的潜在引导，并通过“基础设施驱动的潜在演化”机制集成到自车模型中，用于条件化潜在优化。这使得自车能够在保持局部规划视野内自动决策的同时，利用长程的上下文理解能力。此外，我们构建了一个面向协作的问答（QA）数据集，涵盖了基础场景理解和自车个性化理解，以支持反事实和安全感知推理。广泛的实验表明，DH-VLM实现了最先进的规划性能，在L2误差上比现有最佳方法提升了14.6%，碰撞率降低了26.9%。与基于查询的端到端协作驾驶方法相比，我们的方法在通信成本上降低了57.3%，GPU内存使用率降低了25.5%，同时保持了对基础设施引导误差的强鲁棒性，为协作式自动驾驶提供了一种实用且稳健的范式。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶中单车感知局限与协作通信开销大的问题，该论文提出了DH-VLM双视野协作潜在推理框架。该方法通过基础设施向自车提供全局潜变量引导，实现了兼顾局部决策与全局长程上下文理解的非对称协作。实验证明，该方案在提升驾驶性能的同时显著降低了计算与通信成本。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>76. Lingjing: A Simulation Testbed for Multi-Agent Embodied Tasks in Open-Ended Cities</strong><br><span>Xiaohe Li, Yiru Wang, Junhao Fan, Mingyuan Liu, Jie Huang, Kaixin Zhang, Jiahao Li, Chen Qian, Zide Fan</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-08-08</div><div>2026-08-08</div><div><a href="http://arxiv.org/abs/2608.08045v1">2608.08045v1</a> / <a href="https://arxiv.org/pdf/2608.08045v1">PDF</a></div><div>cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>城市具身智能需要在动态城市中实现异构智能体（如无人机、地面机器人和自动驾驶车辆）之间的协调，因此仿真器为开发和评估此类协调提供了可扩展的基础。然而，现有平台将不同的具身形态隔离开来，并将它们与任务设计和评估解耦。我们提出了“灵境”（Lingjing），这是一个用于开放式城市环境中异构多智能体具身智能的仿真平台。灵境基于地理数据重建并渲染演进中的城市，同步多个物理引擎，并向智能体公开共享的物理和结构化城市状态。其类 Gym 的接口支持用户自定义 ReAct 智能体以及具有可配置星型或广播通信及资源约束的单智能体或多智能体自然语言任务。每个片段都成为可归因的回放，将智能体轨迹、通信与关系图变化、资源消耗及基于引擎的评估相关联，以进行系统性诊断。我们在共享的引擎在环协议下，对九个城市任务中的十二个视觉语言模型进行了评估。受控研究进一步探讨了通信、可扩展性、鲁棒性和失败溯源。结果揭示了在基础映射（Grounding）和长程执行方面存在的持续瓶颈。研究还显示了任务相关的协调权衡，以及增加容量带来的边际效应递减，同时更重的负载会进一步降低成功率。灵境提供了一个统一的测试平台，实现了城市多智能体具身智能中可复现的端到端评估和系统性故障诊断。</td>
      <td style="width: 20%; vertical-align: top;">该论文提出了一个名为“灵境”的仿真平台，旨在解决城市环境中异构多智能体协同工作的开发与评估难题。该系统通过整合地理数据重建、多物理引擎同步及统一的任务接口，支持对智能体进行端到端的性能评估与故障诊断。实验结果揭示了模型在长程执行与任务协调方面存在的瓶颈，为具身智能研究提供了可复现的测试基准。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>77. SimWAM: A Simple World Action Model for End-to-End Autonomous Driving</strong><br><span>Zongchuang Zhao, Xin Zhou, Tianyang Xu, Zhengyang Sun, Kaixuan Zhou, Honglin Li, Dingkang Liang, Xiang Bai</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-08-07</div><div>2026-08-11</div><div><a href="http://arxiv.org/abs/2608.07468v2">2608.07468v2</a> / <a href="https://arxiv.org/pdf/2608.07468v2">PDF</a></div><div class="old-versions">旧版：<a href="http://arxiv.org/abs/2608.07468v1">v1</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>世界动作模型（WAMs）通过将视频动态先验迁移到动作预测，提升了端到端自动驾驶的性能，但现有方法在测试阶段需要耗费高昂的未来场景想象成本。我们提出了SimWAM，这是一种简单而有效的WAM，它利用未来视频预测作为训练阶段的监督信号。该方法通过联合流匹配共同训练一个预训练的视频专家和一个轻量级的动作专家。一个独立的注意力掩码使动作预测不再依赖于未来帧，从而在推理时无需显式生成未来帧即可实现轨迹预测。由于两个专家不共享参数且仅通过统一的注意力接口进行交互，因此可以在不修改学习目标或推理流程的情况下替换视频主干或独立缩放动作专家。此外，我们应用强化学习来优化超出轨迹模仿范畴的复合驾驶奖励。SimWAM在NAVSIM上达到了91.5的PDMS得分，在显著降低延迟的同时超越了现有的基于WAM的规划器，并实现了对nuScenes的零样本迁移。这些结果表明SimWAM是一个简单且扎实的基线模型，能够直接从视频生成技术的进步中获益，实现高效的自动驾驶。</td>
      <td style="width: 20%; vertical-align: top;">该研究针对现有自动驾驶世界动作模型在推理时计算成本高的问题，提出了SimWAM模型。该方法将未来视频预测作为训练监督信号，并通过解耦的注意力机制实现推理时的高效轨迹预测，无需显式生成未来帧。实验结果表明，该模型在保持高精度的同时大幅降低了推理延迟，并展现了良好的跨数据集迁移能力。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>78. Adaptive-WAM: Quality-Guided Early-Exit Planning from Intermediate Video-Diffusion Features</strong><br><span>Sining Ang, Yuguang Yang, Yan Wang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-08-06</div><div>2026-08-06</div><div><a href="http://arxiv.org/abs/2608.06008v1">2608.06008v1</a> / <a href="https://arxiv.org/pdf/2608.06008v1">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>大型视频扩散模型为自动驾驶提供了丰富的时空先验，但现有的世界-动作模型往往继承了迭代式未来视频生成的计算开销，而实际部署仅需自车轨迹。我们提出了一个基础问题：为了做出可靠的驾驶决策，究竟需要执行多少视频扩散模型的计算？通过对视频去噪时间步和扩散Transformer（DiT）深度进行对照研究，我们发现规划性能对测试的视频噪声水平基本不敏感，且从中间层已经可以解码出高质量的轨迹。基于此观察，我们提出了Adaptive-WAM，这是一种基于Wan2.2-5B骨干网的质量感知多出口规划器。轨迹扩散头被附加到选定的DiT块上，轻量级轨迹质量评分器在当前最佳解码轨迹满足阈值时终止推理，否则从缓存的隐藏状态继续计算直到更深层的出口。因此，部署的规划器避免了未来视频合成所需的迭代式无分类器引导去噪循环和VAE解码，并根据轨迹质量动态分配骨干网深度。在NAVSIM上，自适应单轨迹规划器实现了90.8的PDMS；固定出口变体在64个提议下达到了92.6的PDMS。它在NAVSIM v2上获得了89.9的EPDMS，在所对比的前视视频世界模型规划器中表现最佳。在无需目标域微调的情况下，Adaptive-WAM迁移到nuScenes数据集，平均L2误差为0.88米，碰撞率为0.08%。在A100上，自适应路由将PDMS从90.62提升至90.79，平均端到端规划延迟为170毫秒，分别比固定的第15块规划器（190毫秒）和全深度规划器（320毫秒）快约10%和47%。代码将开源。</td>
      <td style="width: 20%; vertical-align: top;">本文针对视频扩散模型在自动驾驶规划中计算冗余的问题，提出了一种Adaptive-WAM规划框架。通过在DiT中间层添加轨迹头并结合轻量级质量评分机制，该方法实现了动态的早期退出推理，在显著降低计算延迟的同时保持了高精度的轨迹规划能力。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>79. STAR-VLM: Spatiotemporal Grounding Vision-Language Models for Motion and Velocity Estimation via Automotive Radar Supervision</strong><br><span>Pou-Chun Kung, Aryaman Rao, Utkrisht Sahai, Hemanth Murali, Yi Liu, Rui-Yu Lin, Katherine A. Skinner</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-08-02</div><div>2026-08-02</div><div><a href="http://arxiv.org/abs/2608.01535v1">2608.01535v1</a> / <a href="https://arxiv.org/pdf/2608.01535v1">PDF</a></div><div>cs.CV, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉-语言模型（VLMs）正成为具身智能的关键组成部分，在自动标注和端到端自动驾驶中的应用日益广泛。然而，现有的提升 VLM 时空推理能力的方法往往依赖复杂的预处理流程、昂贵的人工标注或合成数据，这限制了可扩展性并引入了潜在的仿真到现实（sim-to-real）差距。此外，尽管这些方法改进了时空理解，但在处理动态场景的度量推理（例如在真实世界单位中估计物体运动）方面仍显不足。先前的研究探讨了利用基于激光雷达的度量深度监督来增强空间感知，但并未直接解决时间推理问题。我们提出了 STAR-VLM，这是一个通过车载雷达监督的框架，旨在增强视觉-语言模型在自动驾驶中的运动推理和速度度量估计能力。车载雷达是一种低成本且广泛部署的传感器，通过距离和多普勒测量提供互补的时空监督信息。通过在训练期间将这些测量值用作无标注的真值，STAR-VLM 提升了 VLM 的度量时空推理能力。在驾驶场景的实验表明，STAR-VLM 在运动分类和速度度量估计任务上均达到了最先进的水平，甚至优于专门为各项任务设计的特定方法。这些结果突显了车载雷达作为一种可扩展且经济高效的监督来源，能够用于构建面向真实世界自动驾驶的度量感知型时空 VLM。</td>
      <td style="width: 20%; vertical-align: top;">针对视觉-语言模型在自动驾驶中缺乏动态场景度量推理能力的问题，本文提出了 STAR-VLM 框架，利用车载雷达提供的距离和多普勒测量作为无标注监督信号。该方法有效增强了模型在运动推理和速度度量估计方面的性能，在多个基准测试中达到了领先水平，展示了一种低成本且可扩展的训练路径。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>80. PRISM: Privileged Probabilistic Latent Supervision for End-to-End Autonomous Driving Motion Planning</strong><br><span>Volodymyr Havrylov, Faris Janjoš, Andreas Look, Jürgen Mathes, Andreas Geiger</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-08-02</div><div>2026-08-02</div><div><a href="http://arxiv.org/abs/2608.01201v1">2608.01201v1</a> / <a href="https://arxiv.org/pdf/2608.01201v1">PDF</a></div><div>cs.RO, cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶（E2E AD）系统将感知、预测和规划集成到一个可微分的架构中。尽管这些模型展现出巨大潜力，但其标准训练通常依赖于仅输出的监督，这可能导致日益复杂的模型隐藏层梯度较弱。近期的研究通过整合视觉语言模型（VLM）对潜在特征进行监督来解决这一问题，并取得了显著的实证进展，但其潜在的理论机制尚不明确。我们对该方法的研究发现，性能的提升并非源于先前认为的 VLM 推理能力，而是源于训练过程中在 E2E AD 模型与真实值（GT）数据之间建立的潜在联系。基于此见解，我们提出了一个概率深度监督框架，直接利用真实值数据对中间潜在表征进行正则化。通过将模型潜在变量视为可重参数化的分布，我们通过证据下界（ELBO）对架构进行了优化。在 nuScenes 数据集上的评估表明，利用未来真实轨迹路径对轨迹相关潜在变量进行监督，能持续提升规划性能。在训练数据和 E2E 架构完全相同的情况下，我们的方法相较于竞争性的向量化基线，规划 L2 误差降低了 8%，碰撞率降低了 3%，且计算开销可忽略不计。</td>
      <td style="width: 20%; vertical-align: top;">本文针对端到端自动驾驶中隐层监督不足的问题，指出基于VLM的监督方法实则依赖于对真实值数据的潜在连接。为此，作者提出了一种基于证据下界（ELBO）的概率深度监督框架，通过利用真实轨迹数据对中间潜在表征进行正则化。实验结果表明，该方法在不增加额外计算负担的情况下，显著提升了自动驾驶系统的规划精度并降低了碰撞率。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>81. WAM-Diff2: Hierarchical AR-to-Diffusion Distillation for Highly Efficient Autonomous Driving VLA</strong><br><span>Zhihao Zhu, Hanlin Shang, Mingwang Xu, Feipeng Cai, Zhuolin He, Yaoyi Li, Jianhua Han, Hang Xu, Siyu Zhu</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-08-02</div><div>2026-08-02</div><div><a href="http://arxiv.org/abs/2608.01035v1">2608.01035v1</a> / <a href="https://arxiv.org/pdf/2608.01035v1">PDF</a></div><div>cs.RO, cs.AI, cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉-语言-动作 (VLA) 模型已成为端到端自动驾驶的重要范式；然而，其高效部署受到序列自回归解码带来的高计算延迟和曝光偏差的严重限制。相反，虽然专门的扩散策略能够实现低延迟的并行执行，但从零开始训练它们通常会导致缺乏全面视觉-语言推理能力的狭窄单任务架构。将预训练的自回归通用模型成功转化为并行扩散模型，可以将多任务认知智能与执行效率相结合，但由于注意力模式（因果与双向）的不匹配和优化目标的分歧，这种转变提出了巨大的架构挑战。为了弥合这一差距，我们引入了 WAM-Diff2，这是一个由三阶段分层蒸馏策略驱动的多任务离散扩散 VLA 框架。通过结构化的架构转换，包括逐步的块级适配、块级蒸馏和模型级跨尺度蒸馏，WAM-Diff2 在加速推理的同时保留了基础模型的底层语义基础。在驾驶理解、感知和规划基准上的广泛评估表明，WAM-Diff2 有效地减轻了曝光偏差，并实现了与自回归基线相当的性能。关键的是，自回归到扩散的转换带来了 2.8 倍的解码加速，在结合 FlashInfer 和 CUDA Graphs 等系统级优化后，最终可实现 15.1 倍的加速。</td>
      <td style="width: 20%; vertical-align: top;">该研究针对自回归 VLA 模型在自动驾驶中存在的计算延迟和曝光偏差问题，提出了 WAM-Diff2 框架。通过创新的三阶段分层蒸馏策略，将自回归通用模型转化为并行扩散模型，在保持多任务推理能力的同时显著提升了推理速度。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>82. Latent-Centroid Steering: Single-Pass Classifier-Free Guidance for Command-Aligned Autonomous Driving</strong><br><span>Meibo Hu, Jiamian Wang, Pichao Wang, Zhiqiang Tao</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-07-31</div><div>2026-07-31</div><div><a href="http://arxiv.org/abs/2608.00237v1">2608.00237v1</a> / <a href="https://arxiv.org/pdf/2608.00237v1">PDF</a></div><div>cs.CV, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉语言模型（VLMs）近期成为端到端自动驾驶的一种有前景的范式，使智能体能够将多模态输入和高级导航指令直接映射为可执行轨迹。然而在实践中，这些模型表现出持续的指令遵循鸿沟：预测轨迹往往对导航指令的敏感度较低，导致在关键决策点出现错误行为。我们将此问题识别为一种条件策略崩溃，即在多模态轨迹分布下基于回归的训练，促使模型依赖占主导地位的视觉先验，同时边缘化了语言条件的信号。为了解决这一问题，我们为基于回归的视觉语言驾驶引入了一种原则性的分类器自由引导（CFG）公式。我们展示了 CFG 可以被解释为通过对比条件预测和无条件预测，在动作空间中分离由指令诱导的残差，从而在推理时明确放大导航指令的影响。然而，标准的双向 CFG 引入了对于实时控制而言过高的延迟，并产生了嘈杂的实例级引导方向。基于对 CFG 的均值漂移解释，我们提出了潜在质心引导（LCS），这是一种单向引导机制，用类级潜在位移取代了实例级残差。通过将条件表示投影到预计算的特定指令质心，LCS 基于聚类几何执行类级潜在引导，这种方法既更稳定又具有计算效率。我们证明，LCS 在闭环（Bench2Drive）和开环（nuScenes）基准测试中，在将推理延迟降低约 50% 的同时，实现了更强的指令遵循能力和改进的驾驶性能。代码将开源。</td>
      <td style="width: 20%; vertical-align: top;">针对视觉语言驾驶模型中常见的导航指令遵循不足问题，本文分析其为条件策略崩溃，并引入了潜在质心引导（LCS）机制。该方法通过将条件表示投影至预计算的类级指令质心，在实现单向推理的同时显著提升了计算效率与导航指令的执行准确度。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>83. Outcome-Guided Distillation: A Teacher-Student Framework to Advance VLM Reasoning in Autonomous Driving</strong><br><span>Zeyu Dong, Yimin Zhu, Yu Wu, Yu Sun</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-07-31</div><div>2026-07-31</div><div><a href="http://arxiv.org/abs/2607.29052v1">2607.29052v1</a> / <a href="https://arxiv.org/pdf/2607.29052v1">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM, distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端（E2E）自动驾驶旨在学习从视觉观测到控制动作的直接映射。然而，这些E2E模型通常充当黑盒，且难以处理复杂场景。为了解决这个问题，近期研究引入视觉语言模型（VLMs）以提供显式推理，从而增强可解释性和驾驶鲁棒性。这些方法通常依赖于预生成的标注，但这些标注可能存在缺陷且耗费大量人力。本文提出了一种新框架，通过教师-学生架构整合结构化推理与几何精度。教师模型引入反思性推理，即由VLM生成逻辑解释，并在真实动作的监督下反思性地优化推理，从而在无需中间标签的情况下增强零样本泛化能力。学生模型通过监督微调提取教师的推理能力。此外，我们设计了一个独立的路径点解码器，将文本推理转化为连续轨迹。我们提出的解决方案整合了两个目标：为可解释性提供显式推理，以及提供稳健且准确的驾驶性能。该框架利用分阶段推理引擎中这两个目标之间的协同作用来增强驾驶性能，并明确使用推理来指导驾驶预测。在Waymo基准测试上的评估表明，我们的框架在零样本推理、路径点准确性和推理效率方面优于经典的推理基线方法。实验验证了该设计，证明推理文本对驾驶推理有显著贡献，与不具备推理能力的同类模型相比，性能提升约24%。我们的工作推动了基于推理的自动驾驶向可解释和可部署系统迈进。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶模型缺乏可解释性及对标注数据依赖的问题，该论文提出了一种基于教师-学生架构的“结果引导蒸馏”框架。该方法通过教师模型的反思性推理指导学生模型，并结合路径点解码器实现从文本推理到控制轨迹的转化。实验表明，该方法在保持高推理效率的同时，有效提升了自动驾驶的可解释性与执行精度。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>84. Auto-JEPA: A Latent World Model of Continuous Intent for End-to-End Autonomous Driving</strong><br><span>Jiwei Yang, Zhengxian Chen, Chaosheng Huang, Jun Li</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-07-31</div><div>2026-07-31</div><div><a href="http://arxiv.org/abs/2607.29031v1">2607.29031v1</a> / <a href="https://arxiv.org/pdf/2607.29031v1">PDF</a></div><div>cs.RO, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>现有的自动驾驶世界模型通常会对未来视频、占用状态、鸟瞰图（BEV）表示或智能体运动进行密集预测。我们认为，规划无需重构完整的未来世界，只需关注影响未来自动驾驶车辆行为的场景特征。基于这一观点，我们提出了 Auto-JEPA，这是一个面向行为的潜在世界模型，通过联合嵌入预测学习连续的未来驾驶意图。给定视觉观测、自运动历史和导航指令，Auto-JEPA 可以预测出一个与未来自车轨迹的潜在表示对齐的意图嵌入。预测出的意图从固定的轨迹库中检索可执行轨迹，然后由一个场景条件下的候选选择模块进行排序。Auto-JEPA 保持视觉编码器冻结，不需要明确的感知标注，也不使用学习型的轨迹生成器。通过仅优化用于轨迹表示、意图预测和候选选择的任务特定模块，Auto-JEPA 在 NAVSIM v1 上取得了 91.3 PDMS，在 NAVSIM v2 上取得了 89.1 EPDMS。语义遮挡实验表明，遮挡动态智能体区域引起的意图变化平均是等面积随机遮挡的 2.97 倍。此外，遮挡影响未来驾驶的车辆会显著改变预测的意图和选定的轨迹，而遮挡非影响车辆时两者基本保持不变。这些结果表明，未来意图预测促使模型关注与规划相关的视觉特征，并在无需密集未来世界建模的情况下支持高质量的规划。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶规划中无需完整重构未来世界的问题，本文提出了 Auto-JEPA 模型，通过联合嵌入预测学习直接关联驾驶行为的潜在意图。该方法通过从预存轨迹中检索和选择最优路径，在无需密集感知标注的情况下，实现了高效且具备可解释性的自动驾驶规划。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>85. HyWorldVLA: A Vision-Language-Action Model with Hybrid World Modeling for Autonomous Driving</strong><br><span>Quanfu Yu, Xian Wu, Hao Xu, Liulong Ma</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-07-23</div><div>2026-07-23</div><div><a href="http://arxiv.org/abs/2607.20988v1">2607.20988v1</a> / <a href="https://arxiv.org/pdf/2607.20988v1">PDF</a></div><div>cs.CV, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>融合世界模型的视觉-语言-动作 (VLA) 模型是实现端到端自动驾驶的一种有前景的范式。尽管像素级的未来预测能够实现精细的时空推理，但在复杂的驾驶场景中会降低鲁棒性。相反，基于潜空间的世界模型虽然缓解了这种敏感性，但由于缺乏像素级的接地（grounding），往往导致可解释性受限和表征退化。为了调和这一权衡，我们提出了 HyWorldVLA，这是一个统一了像素级监督和潜空间表征学习的混合式世界-VLA 框架。在预训练阶段，HyWorldVLA 既预测由预训练视频 VAE 编码的视频潜变量，又同时重构视频帧以提供精确的像素级接地。在随后的协同微调阶段，模型仅预测潜特征，并将其输入到动作专家模块以生成轨迹。在 NAVSIM v1 和 v2 基准测试上的大量实验表明，HyWorldVLA 的性能显著优于基于像素和基于潜空间的世界模型基线。值得注意的是，我们首次对自动驾驶中世界模型的噪声鲁棒性进行了全面的定性和定量分析，为评估未来架构建立了新的基准。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶中像素级预测鲁棒性差与潜空间表征缺乏可解释性的矛盾，该论文提出了 HyWorldVLA 混合框架，通过结合像素级重构监督与潜空间学习来增强模型性能。该方法在预训练阶段引入多重约束，并在微调阶段优化轨迹生成，在 NAVSIM 基准测试中展现了优于现有基线的性能与噪声鲁棒性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>86. PerceptDrive: Perception Prior World-Action Modeling with Adaptive Expert Routing for End-to-End Autonomous Driving</strong><br><span>Yushan Liu, Tianxiong Lv, Bohua Wang, Hangqi Fan, Chenxu Zhao, He Zheng, Xuchang Zhong, Yifan Xie, Congyang Zhao, Zhihao Liao, Leigang Luo, Yang Cai, Xiao-Ping Zhang, Wenbo Ding</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-07-22</div><div>2026-07-22</div><div><a href="http://arxiv.org/abs/2607.20175v1">2607.20175v1</a> / <a href="https://arxiv.org/pdf/2607.20175v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>冻结的感知基础模型编码了丰富的几何、语义和动态知识。然而，狭窄的调节接口可能会削弱与任务相关的线索，而静态融合无法针对每个场景调整专家贡献。我们将此挑战表述为先验到规划的迁移问题，并引入了 PerceptDrive，这是一个具有自适应专家路由的感知先验世界-动作建模框架。PerceptDrive 将来自冻结的、驾驶适应性提供者的教师蒸馏先验和来自冻结的自监督视频编码器的密集观测潜变量馈送到可训练的专家路由世界-动作模型中。专家特定的查询分支处理这些信号，而先验保留目标将每个分支锚定到其先验上。路由器从共享场景表示中预测软门控，并在轨迹生成之前组合专家条件。在训练过程中，用于分支特定轨迹草案的特权规则子度量估计提供了软门控蒸馏目标。预测的无动作未来潜变量调节流匹配动作生成器。在推理时，特权组件不存在；仅使用一个前置摄像头，PerceptDrive 在每个规划步骤生成一条轨迹，无需测试时评分、重排序或搜索。实验表明，PerceptDrive 在 NAVSIM v1 上达到 90.4 PDMS，在 NAVSIM v2 上达到 90.2 EPDMS，性能优于现有方法。消融实验证实了先验保留和场景条件路由带来的互补收益，以及对三种先验的不同依赖性。这些结果表明，保留并自适应地路由感知先验可以在无需测试时候选选择的情况下改善直接规划。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶中感知先验利用不足和融合僵化的问题，该论文提出了PerceptDrive框架。该方法通过引入自适应专家路由机制，将冻结的感知先验与动态场景表示相结合，无需推理时的候选搜索即可实现高效轨迹生成。实验结果证明，该模型在NAVSIM基准测试上达到了领先的性能水平。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>87. Ego-Dynamics-Augmented World Model for Autonomous Driving with Zero-Shot Cross-Chassis Adaptation</strong><br><span>Zhidong Wang, Jingsong Liang, Zirui Li, Zhan Chen, Han Yu, Chen Lv</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-07-15</div><div>2026-07-15</div><div><a href="http://arxiv.org/abs/2607.13410v1">2607.13410v1</a> / <a href="https://arxiv.org/pdf/2607.13410v1">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">world model, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>基于世界模型（WM）的强化学习通过在潜在空间中想象长跨度轨迹，实现了样本高效的端到端自动驾驶学习。然而，大多数驾驶世界模型运行在鸟瞰图（BEV）表示上，这种表示本质上是以自我为中心的：连续帧之间的转换将自车的运动与场景动态交织在一起。结果，世界模型花费了大量容量从扭曲的观测中恢复自我运动，从而牺牲了场景建模的保真度和想象的准确性。本文提出了 DynaDreamer，这是一种动力学增强的 Dreamer 风格强化学习方法，通过用显式的自我动力学先验来增强世界模型以解决这一问题。一个物理信息驱动的自我动力学编解码器将自我状态历史提取为紧凑且可识别的上下文，用以调节因果 Transformer 世界模型，从而对其先验和后验潜在变量进行条件化。在想象过程中，自我动力学预测器向前传播此上下文，以保持自我动力学先验与滚动过程同步。信息论分析表明，以该上下文为条件可以降低观测转换的预测熵以及先验与后验之间的 Kullback-Leibler 散度，将世界模型的建模负担限制在自我运动之外的场景动态上。该方法的另一个优势是零样本跨底盘适应：由于自我动力学上下文依赖于可识别的底盘参数，具有此前未见过的动态特性的车辆无需重新训练即可将世界模型适应到新底盘。实验表明，DynaDreamer 在城市和高速公路驾驶场景中分别将任务成功率比最强基准提高了 28% 和 61%，在推广到未知底盘时优势甚至提升至 73%。</td>
      <td style="width: 20%; vertical-align: top;">针对现有自动驾驶世界模型中自车运动与场景动态耦合导致的建模效率低下问题，本文提出了 DynaDreamer 方法。该方法通过引入物理驱动的自我动力学先验来解耦场景动态，有效降低了预测难度。实验证明该方法在复杂驾驶场景下显著提升了任务成功率，并具备出色的零样本跨底盘适应能力。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>88. BucketKD: A Safety-Aware Bucket-Based Knowledge Distillation Framework for End-to-End Motion Planning</strong><br><span>Md Nahidul Islam, Mohd Hasan Ali, Dipankar Dasgupta, Myounggyu Won</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-07-12</div><div>2026-07-12</div><div><a href="http://arxiv.org/abs/2607.10565v1">2607.10565v1</a> / <a href="https://arxiv.org/pdf/2607.10565v1">PDF</a></div><div>cs.RO, cs.LG</div></td>
      <td style="width: 10%; vertical-align: top;">distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端运动规划已成为自动驾驶中一种有前景的范式，通过深度神经网络将原始传感器数据直接映射为控制指令。尽管具有诸多优势，但其庞大的模型规模阻碍了在资源受限平台上的部署。在本文中，我们提出了 BucketKD，这是一种基于分桶的知识蒸馏框架，旨在生成紧凑且具有安全意识的端到端规划器。与依赖简化规划状态表示的现有先进方法相比，BucketKD 将关键的环境变量离散化为自适应桶，在保持效率的同时捕捉更丰富的场景语义。此外，我们设计了一种安全感知路径点注意力机制，通过交通研究中广泛使用的碰撞时间（TTC）公式，综合考虑障碍物邻近度和相对运动来评估每个路径点的风险水平。这使得学生模型在蒸馏过程中能更好地保留安全关键行为。在 CARLA 环境中使用 Bench2Drive 数据集进行的广泛实验表明，BucketKD 在规划准确性和安全性方面均显著优于现有的先进方法，同时保持了强大的压缩比。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶模型规模大且安全性不足的问题，本文提出了 BucketKD 知识蒸馏框架。该方法通过基于环境变量的自适应分桶技术提升语义捕捉能力，并引入了基于碰撞时间（TTC）的安全感知路径点注意力机制。实验证明，该框架在保持高压缩比的同时，显著提升了模型在规划精度与安全性方面的表现。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>89. WCog-VLA: A Dual-Level World-Cognitive Vision-Language-Action Model for End-to-End Autonomous Driving</strong><br><span>Xuerun Yan, Zhexi Lian, Nuoheng Zhang, Shiyu Fang, Haoran Wang, Chen Lv, Jia Hu, Binyang Song</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-07-09</div><div>2026-07-09</div><div><a href="http://arxiv.org/abs/2607.08375v1">2607.08375v1</a> / <a href="https://arxiv.org/pdf/2607.08375v1">PDF</a></div><div>cs.CV, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉-语言-动作（VLA）模型推动了端到端自动驾驶的发展。然而，现有方法要么缺乏全面的世界认知，要么受限于零碎的世界预判，本质上将这些模型局限于反应式驾驶。为了解决这一局限性，我们提出了WCog-VLA，这是一种新颖的双层世界认知VLA框架，成功地将语义世界预测与生成式世界演化相结合，从而实现了主动式自动驾驶。在语义层面，WCog-VLA通过整合3D空间感知并引入智能体Token来捕捉世界动态，同时启用博弈论思维链（Game-CoT）推理，从而统一了世界认知与推理。在生成层面，我们引入了对齐解耦扩散Transformer（ADDT）作为强大的生成式世界模型，用于合成物理上合理的联合多智能体轨迹。通过场景表示对齐，ADDT减少了所需的去噪步数，从而显著加快了推理速度。为了促进战略推理，我们进一步构建了一个包含8.5万条Game-CoT标注的大规模数据集。在NAVSIM基准测试上的广泛实验表明，WCog-VLA实现了92.9的PDMS得分，达到业界领先水平。</td>
      <td style="width: 20%; vertical-align: top;">针对现有VLA模型在端到端自动驾驶中缺乏世界认知和前瞻性决策的问题，该论文提出了WCog-VLA框架，通过整合语义层的博弈论思维链推理与生成层的对齐解耦扩散模型，实现了从反应式到主动式的自动驾驶。该研究还构建了大规模Game-CoT数据集，并在NAVSIM基准测试中证明了其在路径规划与决策任务上的优越性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>90. PixelPilot: Scalable Vision-Language-Action Models for End-to-End Autonomous Driving</strong><br><span>Pin Tang, Guoqing Wang, Xiangxuan Ren, Zhongdao Wang, Guodongfang Zhao,  Bailan, Chao Ma</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-07-06</div><div>2026-07-06</div><div><a href="http://arxiv.org/abs/2607.04637v1">2607.04637v1</a> / <a href="https://arxiv.org/pdf/2607.04637v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉-语言-动作模型（VLAs）利用视觉-语言模型（VLMs）的高级推理能力，在复杂的自动驾驶场景中展现出良好的泛化前景。现有的 VLAs 通常从 2D 图像预测和优化 3D 轨迹。尽管这种方法很直观，但其 2D 到 3D 的预测过程本质上与相机参数耦合，限制了在异构驾驶数据集上的数据可扩展性。此外，直接在 3D 空间进行优化会导致模型收敛到平凡解，使得 VLAs 依赖于自我状态而非视觉场景理解。为了解决这些问题，我们提出了 PixelPilot，这是一种具有解耦规划和提升范式的新型 VLA。在规划阶段，PixelPilot 将场景理解和轨迹预测重构为图像平面上与传感器无关的 2D 到 2D 任务，从而促进了跨不同数据集的可扩展训练。规划出的 2D 轨迹仅在推理过程中确定性地提升至 3D，确保了对视觉线索的充分利用以及跨不同车辆的泛化能力。为了实现这一范式，我们提出了一种知识灌输策略学习策略，通过组相对策略优化（GRPO）应用密集的中间奖励，以强化从视觉感知到空间规划的严格因果链。大量实验表明，PixelPilot 在开环和闭环设置中均达到了最先进的性能，验证了其卓越的可扩展性和视觉推理能力。</td>
      <td style="width: 20%; vertical-align: top;">针对现有自动驾驶 VLA 模型在 3D 轨迹预测中存在的相机参数耦合与泛化瓶颈，PixelPilot 提出了一种解耦的 2D 到 2D 规划与提升范式。该方法通过在图像平面进行规划并引入基于 GRPO 的知识灌输策略，有效增强了模型的视觉推理能力与数据可扩展性，在开环和闭环测试中均表现出显著的性能提升。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>91. RoboVista: Evaluating Vision Language Models for Diverse Robot Applications</strong><br><span>Shuangyu Xie, Kaiyuan Chen, Ziyang Chen, Simeon Adebola, Yixuan Huang, Zehan Ma, Tianshuang Qiu, Wentao Yuan, Dhruv Shah, Pannag R. Sanketi, Ken Goldberg</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-07-06</div><div>2026-07-06</div><div><a href="http://arxiv.org/abs/2607.04610v1">2607.04610v1</a> / <a href="https://arxiv.org/pdf/2607.04610v1">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>机器人技术的多元化应用（如工业和农业）要求机器人能够在不同的机体、多变的视觉条件和复杂的规划场景下运行。视觉语言模型（VLM）为通用且可解释的机器人推理提供了一个有前景的基础。将 VLM 与多样化的机器人应用对齐，需要对机器人行为背后的个体决策组件进行模块化理解。对于主要基于遥操作端到端数据集的传统机器人基准测试而言，捕捉这种结构具有挑战性。我们提出了机器人问答（RQA）这一模块化评估框架，以及由真实机器人系统、研究论文和专家标注整理而成的基准测试 RoboVista。RoboVista 包含 474 个带有专家推理标注的视觉问答（VQA）实例，涵盖了农业、工业、家庭、手术机器人、自动驾驶和开放机器人数据集中的 39 种独特任务类型。在 RoboVista 上的实验表明，最先进的 VLM 仍存在显著差距。物理机器人实验结果显示，RoboVista 的性能表现与现实世界任务的执行效果之间存在强相关性。</td>
      <td style="width: 20%; vertical-align: top;">针对机器人领域缺乏模块化评估标准的问题，本文提出了 RoboVista 基准测试框架，通过 474 个真实世界的视觉问答实例来评估视觉语言模型的推理能力。该研究揭示了现有模型在机器人应用中的表现差距，并证明了该基准测试结果与现实环境下的机器人任务执行成功率具有强相关性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>92. CritiqueDriveVLM: From Verifier-Guided Reinforcement Learning to Latent Thought Distillation for Autonomous Driving</strong><br><span>Zhaohong Liu, Hao Ye, Xianlin Zhang, Mengshi Qi</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-07-05</div><div>2026-07-05</div><div><a href="http://arxiv.org/abs/2607.04179v1">2607.04179v1</a> / <a href="https://arxiv.org/pdf/2607.04179v1">PDF</a></div><div>cs.CV, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">VLM, distillation, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端视觉语言模型（VLM）在自动驾驶领域展现出巨大潜力。然而，标准的监督微调（SFT）往往存在推理幻觉和保守偏差问题。尽管传统的工具增强框架和思维链（CoT）方法能够缓解这些问题，但它们会导致过高的 token 消耗和无法接受的延迟，使得实时部署变得不切实际。为了解决这种可靠性与效率之间的权衡，我们提出了 CritiqueDriveVLM，这是一个新型的三阶段统一框架，将推理过程直接内化到 VLM 中。首先，我们引入了由多维验证器引导的批判驱动多轮强化学习（RL）。通过提供细粒度的标量反馈和多轮惩罚，我们迫使策略内化逻辑推导，从而培养出一个无需脆弱外部工具即可实现高精度的鲁棒“系统2”教师模型。随后，我们提出了潜在思维蒸馏法来克服延迟瓶颈。通过将学生模型的潜在表征与教师模型完全收敛的推理状态对齐，我们将深层的逻辑能力压缩为一个快速且无需 CoT 的“系统1”学生模型。在广泛使用的 DriveLMM-01 基准测试上的大量实验表明，该方法取得了显著改进。与基础模型相比，我们的无工具教师模型将多项选择题（MCQ）准确率从 55.54% 提升至 76.54% 的行业领先水平。更关键的是，我们蒸馏出的学生模型在保持竞争力的推理深度的同时，将生成长度大幅缩减至平均仅 28 个 token。这使推理延迟降低了 88%（从 3482 毫秒降至 416 毫秒），为低延迟自动驾驶铺平了一条高度稳健的道路。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶中端到端 VLM 推理效率低和可靠性不足的问题，本文提出了 CritiqueDriveVLM 框架。通过基于多维验证器的强化学习构建高性能教师模型，并利用潜在思维蒸馏技术训练出快速、无须思维链的学生模型。实验表明，该方法在大幅降低推理延迟的同时，显著提升了模型的逻辑推理精度。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>93. CLEAR: Closed-Loop Reinforcement Learning at Scale for End-to-End Autonomous Driving</strong><br><span>Yunxiao Shi, Hong Cai, Mohammad Ghavamzadeh, Fatih Porikli</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-07-03</div><div>2026-07-03</div><div><a href="http://arxiv.org/abs/2607.02841v1">2607.02841v1</a> / <a href="https://arxiv.org/pdf/2607.02841v1">PDF</a></div><div>cs.RO, cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶（E2E-AD）旨在将原始传感器信息直接映射为驾驶动作。近期，随着多模态大语言模型（MLLM）的快速发展，研究人员提出了用于 E2E-AD 的视觉-语言-动作（VLA）模型范式，旨在将视觉感知、语言理解和动作预测整合到一个策略中。然而，现有的基于 VLA 的策略主要采用模仿学习，仅通过优化记录的专家轨迹的距离指标来学习驾驶。这种开环训练与闭环推理之间的分布偏移导致了闭环规划中的性能不佳。为了缩小这一差距，我们提出了 CLEAR，这是一个支持在大规模端到端自动驾驶中利用强化学习（RL）进行闭环训练的系统。我们提出围绕预训练 VLA 策略中的航点先验学习一种新型残差航点策略，从而有效利用其中蕴含的知识。此外，扩展基于视觉策略的强化学习的主要挑战之一是并行仿真环境的数量，因为强化学习对数据需求巨大。为此，我们设计了一个异构流水线，将仿真器和 VLA 学习器置于不同的计算组中，这使我们能够在避免资源竞争并保持训练稳定性的同时，大幅增加并行运行的仿真环境数量。研究表明，仅使用简单的奖励函数，CLEAR 就能显著优于先前的方法，并在具有挑战性的 CARLA longest6 v2 和 Bench2Drive 基准测试中达到了新的最优性能。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶中模仿学习存在的开环训练与闭环推理分布偏移问题，本论文提出了名为 CLEAR 的强化学习闭环训练系统。该系统通过引入残差航点策略有效利用预训练模型知识，并设计异构流水线提升了大规模并行仿真效率。实验结果表明，该方法在 CARLA 等主流基准测试中显著提升了自动驾驶的闭环规划性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>94. Teaching Vision-Language-Action Models What to See and Where to Look</strong><br><span>Yuguang Yang, Canyu Chen, Zhewen Tan, Yizhi Wang, Zichao Feng, Chunyang Liu, Kehua Sheng, Juan Zhang, Linlin Yang, Baochang Zhang, Yan Wang, Bo Zhang, Xianbin Cao</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-07-02</div><div>2026-07-02</div><div><a href="http://arxiv.org/abs/2607.01658v1">2607.01658v1</a> / <a href="https://arxiv.org/pdf/2607.01658v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉-语言-动作（VLA）模型已成为端到端自动驾驶的一种有前景的范式。然而，现有 VLA 的训练过于依赖以文本为中心的视觉问答和思维链推理数据，这强调了语言推理而非动作导向的规划。因此，所学习的表征虽然捕捉到了语义知识，但缺乏对可靠轨迹预测至关重要的空间依赖性。我们提出了 DriveTeach-VLA 框架，明确地教导 VLA 看到什么以及看向哪里。驾驶感知视觉蒸馏（DVD）将驾驶特定的感知先验注入视觉编码器，而二维轨迹引导提示（2D-TGP）则提供了与可行驾驶轨迹对齐的空间条件。它们共同构成了一个视觉引导的学习流水线：看到什么（DVD 预训练）- 看向哪里（TGP 引导的监督微调）- 如何行动（TGP 引导的组相对策略优化）。DriveTeach-VLA 在 NAVSIM 和 nuScenes 数据集上达到了最先进的性能。代码已开源。</td>
      <td style="width: 20%; vertical-align: top;">针对现有 VLA 模型在自动驾驶任务中缺乏空间依赖性和动作规划能力的问题，本文提出了 DriveTeach-VLA 框架。该方法通过驾驶感知视觉蒸馏和轨迹引导提示，显式地向模型注入感知先验并提供空间条件。实验表明，该方法在 NAVSIM 和 nuScenes 基准测试中实现了性能提升。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>95. OWMDrive: Causality-Aware End-to-End Autonomous Driving via 4D Occupancy World Model</strong><br><span>Junjie Cheng, Ruiqi Song, Ye Wu, Nanxing Zeng, Ximiao Li, Yunfeng Ai</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-06-29</div><div>2026-06-29</div><div><a href="http://arxiv.org/abs/2606.30421v1">2606.30421v1</a> / <a href="https://arxiv.org/pdf/2606.30421v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>自动驾驶系统正稳步向端到端范式转变，以减轻基于规则的流程在复杂交通环境中适应性不足的问题。然而，大多数现有的学习方法仍基于当前场景的静态表示进行决策，缺乏对交通交互中未来演变过程的明确预测或时间因果动态建模。这种局限性常导致在遮挡和突发事件等高不确定性条件下，规划结果不稳定或过于保守。为了克服这些挑战，我们引入了OWMDrive，这是一个基于4D占用世界模型的生成式端到端驾驶框架，用于多步3D占用预测，作为引导基于扩散规划的条件先验。规划器在当前观测和预测未来状态的约束下，迭代细化候选轨迹以生成增强的驾驶轨迹。通过对未来视界的场景演变进行显式建模，OWMDrive捕捉了关键的时空因果依赖关系，从而实现了更具前瞻性和鲁棒性的轨迹生成。大量实验表明，OWMDrive显著提高了规划的可靠性和安全性，特别是在具有挑战性和部分可观测的驾驶场景中。</td>
      <td style="width: 20%; vertical-align: top;">针对现有端到端自动驾驶模型缺乏时空因果建模导致决策不稳定的问题，本文提出了OWMDrive框架。该方法通过构建4D占用世界模型预测未来场景演变，并将其作为先验信息引导扩散模型进行轨迹规划。实验证明，该方法在复杂及遮挡场景下显著提升了驾驶轨迹的安全性与鲁棒性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>96. LWDrive: Layer-Wise World-Model-Guided Vision-Language Model Planning for Autonomous Driving</strong><br><span>Chen Yang, Yuhao Wei, Ze Xu, Ziheng Zou, Shuang Liang, Delin Ouyang, Lingfeng Qi, Jie Li, Guofa Li</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-06-29</div><div>2026-06-30</div><div><a href="http://arxiv.org/abs/2606.29879v2">2606.29879v2</a> / <a href="https://arxiv.org/pdf/2606.29879v2">PDF</a></div><div class="old-versions">旧版：<a href="http://arxiv.org/abs/2606.29879v1">v1</a></div><div>cs.CV, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">VLM, world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉语言模型（VLM）为端到端自动驾驶（E2E-AD）规划提供了强大的语义理解和常识推理能力。然而，直接由 VLM 生成的轨迹往往只包含粗略的驾驶意图，不足以实现几何精确、具有前瞻性且基于多视角场景的规划。为了解决这些局限性，我们开发了层级世界模型引导的驾驶框架（LWDrive）。LWDrive 是一个通过层级世界模型引导来优化粗略轨迹的 VLM 规划框架。LWDrive 不将 VLM 的输出视为最终轨迹，而是将其用作意图感知的粗略计划，在周围扩展多样化的候选空间，并通过前瞻级联规划器（FCP）逐步优化这些候选轨迹。具体而言，我们引入了未来帧生成监督，以鼓励 VLM 学习前瞻性的场景表征，从而将其内部隐藏状态中注入与规划相关的预测动力学。基于这些经世界模型监督的表征，FCP 利用 VLM 多层特征，并整合历史时间状态、动作查询表征以及当前帧多视角鸟瞰图（BEV）特征，以由粗到细的方式优化候选轨迹。这种设计能够实现对空间位置和运动趋势的逐步修正，同时在利用多视角场景线索进行轨迹细化的同时，保留了大模型产生的高层驾驶意图。最后，评分头对优化后的候选轨迹进行评估，并选择最优轨迹作为最终规划输出。实验表明，LWDrive 在 NAVSIM 基准测试上取得了 92.0 的分数，在 NAVSIM-v2 上取得了 89.6 的分数。代码和模型将公开。</td>
      <td style="width: 20%; vertical-align: top;">针对直接由视觉语言模型生成的轨迹缺乏几何精度和前瞻性的问题，本研究提出了 LWDrive 框架。该方法利用未来帧生成监督优化 VLM 的内部表征，并结合前瞻级联规划器，通过多视角场景信息对粗略意图进行由粗到细的轨迹细化。实验证明该方法在自动驾驶规划基准测试中表现出色。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>97. PlanRL: A Trajectory Planning Architecture for Reinforcement Learning-based Driving Experts</strong><br><span>Joonhee Lim, Yongjae Lee, Jangho Shin, Dongsuk Kum</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-06-25</div><div>2026-06-25</div><div><a href="http://arxiv.org/abs/2606.26858v1">2606.26858v1</a> / <a href="https://arxiv.org/pdf/2606.26858v1">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>强化学习（RL）已成为开发自动驾驶专家系统的主要框架。然而，大多数现有的基于强化学习的专家系统旨在输出直接控制指令（如油门、转向），这些方法存在可解释性差、学习道路几何结构的空间复杂度高以及与现代端到端规划架构兼容性差等问题。为了解决这些局限性，我们提出了一种新的用于强化学习驾驶专家的轨迹规划架构，该架构将强化学习策略与基于多项式的轨迹规划器相结合。通过采用Frenet坐标系，我们的方法将复杂的道路几何结构简化为曲线框架，提供了一个有助于策略学习的结构化坐标先验。此外，我们将运动学可行性检查纳入规划阶段，以确保生成的轨迹保持在车辆的物理限制内，从而有效缓解了规划系统中常见的累积跟踪误差。我们在关键的CARLA基准测试中评估了我们的方法，结果显示其性能显著优于现有的基于控制的强化学习专家系统。在CARLA离线排行榜v1和NoCrash基准测试中，我们的方法分别将驾驶得分提高了5%和11%，并将成功率分别提高了8%和19%。</td>
      <td style="width: 20%; vertical-align: top;">针对现有基于强化学习的自动驾驶方案在可解释性和兼容性上的不足，本文提出了一种集成强化学习策略与轨迹规划器的PlanRL架构。该方法利用Frenet坐标系简化几何表征，并通过运动学可行性检查保障轨迹质量。实验结果表明，该方案在多个CARLA基准测试中的性能优于现有的控制型强化学习专家系统。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>98. ASSCG: Just-Right Gating over Chattering for Fast-Slow LLM Planning in Autonomous Driving</strong><br><span>Sining Ang, Yuan Chen, Liu Haiyan, Xuanyao Mao, Jason Bao,  Xuliang, Bingchuan Sun, Yan Wang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-06-24</div><div>2026-06-24</div><div><a href="http://arxiv.org/abs/2606.25509v1">2606.25509v1</a> / <a href="https://arxiv.org/pdf/2606.25509v1">PDF</a></div><div>cs.RO, cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">VLM, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>大语言模型（LLM）能够改善自动驾驶规划，但在线查询成本高昂；现有的快慢规划器往往依赖人工设计的触发规则，导致慢速系统调用过度或时机不当。我们将慢速系统调用建模为一个资源感知的序列决策问题，并提出了自适应慢速系统控制门（ASSCG），它能在帧级别做出查询/缓存/丢弃的决策，以决定刷新、重用或抑制慢速指导。ASSCG 使用 RWKV 主干网络进行高效的长程门控，并经过监督微调及后续的 GRPO 风格计算感知强化微调训练。我们将 ASSCG 应用于两种快慢架构：(i) 在 nuPlan Hard20 闭环评估中，ASSCG 将 AsyncDriver 的得分提升至 67.28（+2.28），同时将端到端平均推理延迟降低了 60%；(ii) 在基于 RecogDrive 的双系统评估中，我们将原始 VLM-2B 模块替换为轻量级 ViT 快速规划器并添加 LLM 慢速规划器，在 NAVSIM 上取得了 91.4 的 PDMS（+0.6）并将平均速度提升了 25%。项目页面（含视频可视化和额外结果）见 https://williamxuanyu.github.io/asscg/。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶中大模型规划成本高且触发机制僵化的问题，本文提出了 ASSCG 框架，将慢速系统的调用建模为资源感知决策问题。通过使用基于 RWKV 的门控机制并结合强化学习训练，该方法在保持自动驾驶规划性能的同时，显著降低了计算延迟并提升了推理效率。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>99. Lagrange: An Open-Vocabulary, Energy-Based Sparse Framework for Generalized End-to-End Driving</strong><br><span>Shihao Ji, HongXi Li, Zihui Song, Mingyu Li</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-06-18</div><div>2026-06-18</div><div><a href="http://arxiv.org/abs/2606.20274v1">2606.20274v1</a> / <a href="https://arxiv.org/pdf/2606.20274v1">PDF</a></div><div>cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>将端到端自动驾驶扩展到复杂的开放世界环境，需要感知模型能够推广到异常场景，并需要规划器生成运动学上有效的轨迹。现有的范式在表征效率和泛化能力之间面临明显的二分法。稠密模型（如占用网络）虽然在几何上很鲁棒，但会导致关键的计算瓶颈，并且难以进行高级语义推理。相反，稀疏的、基于查询的规划器虽然高效，但依赖于封闭集的定义，这使其容易受到分布外（OOD）事件的影响。尽管最近的视觉-语言-动作（VLA）模型提供了开放词汇的推理能力，但它们的自回归、离散令牌生成方式与车辆动力学对连续、高频控制的要求存在根本冲突。为了解决这个问题，我们提出了 Lagrange，一个基于掩码潜在场（MLF）的开放词汇、计算稀疏的驾驶框架。Lagrange 不依赖稠密的体积重建或封闭集查询机制，而是利用视觉-语言模型（VLM）将与类别无关的对象提议编码为连续的语义视觉令牌。我们引入了一个意图驱动的掩码交叉注意力模块，用于在时间上过滤不相关的实体，将注意力令牌解码为定义在空间坐标上的隐式连续能量场。通过将决策问题框定为跨越该能量场的拉格朗日作用量最小化问题，我们在执行避障的同时强制执行对车辆运动学的严格遵从。在标准（nuScenes）和长尾（CODA）基准测试上的广泛离线评估表明，Lagrange 为稳健、可解释且运动学上可行的开放世界自动驾驶建立了一个有前景的框架。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶在计算效率与泛化能力间的平衡难题，本文提出了基于掩码潜在场（MLF）的 Lagrange 框架。该方法利用视觉-语言模型处理开放词汇语义，并通过拉格朗日作用量最小化将决策过程转化为连续能量场优化。实验表明，该方法在保持计算稀疏性的同时，有效提升了复杂场景下自动驾驶的运动学可行性与稳健性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>100. Scaling Self-Play for End-to-End Driving</strong><br><span>Luke Rowe, Roger Girgis, Rodrigue de Schaetzen, Daphne Cornelisse, Alaap Grandhi, Felix Heide, Eugene Vinitsky, Christopher Pal, Liam Paull</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-06-17</div><div>2026-06-19</div><div><a href="http://arxiv.org/abs/2606.19641v2">2606.19641v2</a> / <a href="https://arxiv.org/pdf/2606.19641v2">PDF</a></div><div class="old-versions">旧版：<a href="http://arxiv.org/abs/2606.19641v1">v1</a></div><div>cs.RO, cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">distillation, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶模型通常基于离线人类演示数据集进行训练，这些数据集不仅状态覆盖范围有限，且往往缺乏闭环反馈，导致模型在闭环部署时容易出现累积误差，且对长尾代理交互表现脆弱。为克服这些局限性，我们提出了一种训练端到端驾驶模型的新策略：在仿真中直接从像素进行大规模自我博弈。尽管先前的自我博弈方法已在自动驾驶的真实迁移方面表现出潜力，但它们通常依赖于矢量化的鸟瞰图（BEV）观测，这与直接处理传感器观测的端到端策略不兼容。为此，我们引入了 Gigapixel，这是一个具有透视渲染功能的高吞吐量批量驾驶仿真器，支持直接从像素观测进行可扩展的自我博弈。Gigapixel 不追求计算成本高昂的真实感传感器仿真，而是渲染保留关键场景结构的简化包围盒世界，实现了每秒 5 万步代理交互的吞吐量。由于直接在像素空间进行自我博弈强化学习对于端到端模型而言样本效率极低，我们提出了自我博弈 DAgger 训练方法：通过特权强化学习教师的策略蒸馏，在自我博弈中训练基于像素的策略。为了弥合仿真与现实的差距，我们随后通过轻量级的感知适配将训练好的自我博弈策略迁移到真实世界的传感器数据上。在 Gigapixel 中训练并适配到真实传感器数据的策略，在没有人类轨迹监督的情况下，于 HUGSIM 和 NAVSIM-v2 基准测试中达到了具有竞争力的性能。此外，扩展自我博弈训练可带来模型性能的成比例提升，证明了自我博弈是训练端到端模型的一种实用且可扩展的策略。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶模型在离线训练中存在的闭环鲁棒性差与长尾问题，本文提出了 Gigapixel 仿真器以支持大规模像素级自我博弈训练。通过引入基于特权强化学习教师的自我博弈 DAgger 训练与轻量级感知适配，该方法在无需人类监督的情况下实现了在基准测试上的优异表现，并验证了自我博弈在端到端驾驶模型中的可扩展性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>101. Formal Verification of Learned Multi-Agent Communication Policies via Decision Tree Distillation</strong><br><span>Ahmad Farooq, Kamran Iqbal</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-06-17</div><div>2026-06-17</div><div><a href="http://arxiv.org/abs/2606.19632v1">2606.19632v1</a> / <a href="https://arxiv.org/pdf/2606.19632v1">PDF</a></div><div>cs.RO, cs.AI, cs.LG, cs.LO, cs.MA</div></td>
      <td style="width: 10%; vertical-align: top;">distillation, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>多智能体强化学习（MARL）使智能体能够通过涌现通信发展协作策略，但神经策略缺乏无人机群和自动驾驶车队等安全关键型机器人部署所需的正式安全保障。我们提出了首个通过策略抽象对学习到的多智能体通信策略进行安全验证的端到端框架：将神经策略蒸馏为可解释的决策树，随后进行形式化验证，实证分析确认了验证后的安全属性可以迁移回原始网络。我们的四阶段流程包括从智能体观测中提取领域特定特征、实现与神经策略保真度达 97.9% +/- 1.2% 的决策树蒸馏、自动翻译为具有完整特征到状态变量对应关系的 PRISM 概率模型检查器规范，以及通过成对分解、联合边界聚合和经验邻居建模进行的概率计算树逻辑（PCTL）属性组合验证。在评估 5-7 个智能体协作的矢量量化变分信息瓶颈（VQ-VIB）策略时，我们验证了 18 个涉及安全、活性和协作的时序逻辑属性，属性满足度达到 88.9%，并满足所有五个安全阈值（碰撞概率为 0.3%，阈值为 1%）。对原始神经策略的蒙特卡洛验证证实，验证后的安全属性迁移偏差小于等于 0.6 个百分点（95% 置信区间）。离散 VQ-VIB 消息相较于连续方法在保真度上具有 11.6 到 13.6 个百分点的优势，并使验证速度提升 3-4 倍。我们的框架为蒸馏策略抽象提供了经过实证验证的安全保障，成为深度 MARL 与多机器人部署正式安全工作流之间的实用桥梁。</td>
      <td style="width: 20%; vertical-align: top;">针对多智能体强化学习策略缺乏安全保障的问题，本文提出了一种通过决策树蒸馏将神经策略转换为可解释模型并进行形式化验证的框架。该方法通过将策略抽象为决策树并结合概率模型检测，在无人机协作任务中实现了高效的属性验证。实验证明，该方法不仅能保证高保真度，还成功将安全属性迁移至原始网络，为复杂多机器人系统的安全部署提供了有效手段。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>102. TerraTransfer: Learning End-to-End Driving Policies Without Expert Demonstrations</strong><br><span>Zikang Xiong, Weixin Li, Zhouchonghao Wu, Akshay Rangesh, Saarth Bonde, Grantland Hall, Chen Tang, Yihan Hu, Wei Zhan</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-06-16</div><div>2026-06-16</div><div><a href="http://arxiv.org/abs/2606.17386v1">2606.17386v1</a> / <a href="https://arxiv.org/pdf/2606.17386v1">PDF</a></div><div>cs.CV, cs.AI, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶在基准测试和实际部署中均已实现顶尖性能。然而，其标准的训练方案在各个阶段的成本均较高：收集和标注数百万帧驾驶数据耗资巨大，而基于图像的闭环强化学习又受限于照片级真实渲染及大型视觉主干网络的单步推理成本。在向量化模拟器中进行的自我博弈改变了这一经济性：每秒可完成数百万次 rollout，且状态分布自然涵盖了驾驶日志中不存在的碰撞、险情及恢复场景。我们的方法通过解耦“驾驶学习”与“感知学习”来利用这种不对称性。我们首先通过自我博弈预训练一个单一策略，然后通过动作 KL 散度及批量关系低秩结构损失，将其潜在空间与预训练的视觉主干网络对齐。动作目标源自自我博弈策略，因此对齐过程无需依赖带标注的轨迹数据。仅需成对的（图像，场景状态）数据集即可，无需模拟预训练所必需的精选专家演示数据。在基于 3D 高斯溅射的照片级真实感闭环场景中，所生成的端到端策略达到了或超过了先前的端到端方法。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶训练对高质量专家数据依赖性强、成本高昂的问题，该论文提出一种名为 TerraTransfer 的方法。该方法通过在向量化模拟器中进行自我博弈预训练驾驶策略，并利用潜在空间对齐技术将其迁移至视觉主干网络，从而在无需专家演示的情况下实现了高效的端到端学习。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>103. DriveJudge: Rethinking Autonomous Driving Evaluation with Vision-Language Models</strong><br><span>Xinglong Sun, Kevin Xie, Jenny Schmalfuss, Despoina Paschalidou, Xiuming Zhang, Sanja Fidler, Kashyap Chitta, Jose M. Alvarez</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-06-15</div><div>2026-06-15</div><div><a href="http://arxiv.org/abs/2606.17362v1">2606.17362v1</a> / <a href="https://arxiv.org/pdf/2606.17362v1">PDF</a></div><div>cs.CV, cs.AI, cs.LG, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>自动驾驶已转向端到端策略学习，由于驾驶质量高度依赖于场景，因此可靠且可解释的策略评估成为一项基础性挑战。常用的基于规则的驾驶指标（如 EPDMS）虽具可解释性但缺乏对情境的感知，而近期基于视觉语言模型（VLM）的评估方法虽然具备情境感知能力，却受限于 VLM 输出的模糊性和物理基础薄弱的问题。为了实现既具可解释性又具备情境感知的驾驶评估，我们提出了 DriveJudge。DriveJudge 是一款驾驶评估代理，它将基于规则的评估与视觉语言模型推理相结合，在解读环境背景后选择性地调用具备物理基础的确定性规则函数。为了训练和评估 DriveJudge，我们策划了一个包含 33,577 个具有挑战性的驾驶样本的大规模数据集，并附有人类对给定场景下驾驶行为是否合理的标注。基于该数据集，我们探讨了驾驶指标评估这一尚未充分研究的问题，并引入了两项符合人类价值观的基准任务：驾驶质量分类和轨迹偏好选择。实验结果显示，DriveJudge 在驾驶质量分类方面较 EPDMS 提升了 21.23 的 AUC 值，在轨迹偏好选择方面较近期基于 VLM 的 DriveCritic 提升了 6.5%，为可解释且精确的驾驶评估设定了新标准。</td>
      <td style="width: 20%; vertical-align: top;">针对现有自动驾驶评估方法在可解释性与情境感知之间的权衡难题，本文提出了 DriveJudge 评估代理，通过结合 VLM 推理与物理规则约束来实现更精准的评估。研究团队构建了一个大规模人工标注数据集，并在驾驶质量分类与轨迹偏好选择任务上验证了该方法优于现有基准的性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>104. HOLO-MPPI: Multi-Scenario Motion Planning via Hierarchical Policy Optimization</strong><br><span>Youngjae Min, Jovin D&#x27;sa, Faizan M. Tariq, David Isele, Navid Azizan, Sangjae Bae</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-06-15</div><div>2026-06-15</div><div><a href="http://arxiv.org/abs/2606.16480v1">2606.16480v1</a> / <a href="https://arxiv.org/pdf/2606.16480v1">PDF</a></div><div>cs.RO, cs.AI, eess.SY</div></td>
      <td style="width: 10%; vertical-align: top;">world model, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>部署在现实世界中的机器人必须能够在无需针对每个场景重新调整的情况下，跨多种场景规划运动。端到端强化学习（RL）可以跨场景泛化，但在分布偏移、奖励设定错误和随机交互下往往变得脆弱。模型预测路径积分（MPPI）控制可以在无需梯度的情况下实现强大的实时优化，但其性能取决于良好的采样先验，而手动设计先验无法扩展到多场景部署。我们提出了 HOLO-MPPI（高层离线，底层在线 MPPI），这是一个将高层策略学习与底层随机最优控制相结合的多场景运动规划框架。离线时，我们学习一个高层策略，在抽象动作空间中提出稳健的场景规划，并结合学习到的世界模型进行在线演练。在线时，该策略作为数据驱动的先验生成器，根据当前观测和目标对 MPPI 的采样分布进行参数化。随后，MPPI 在此先验周围实时优化底层控制序列，以适应局部干扰。我们通过设计有效的高层动作空间和定制的模型架构，将 HOLO-MPPI 应用于自动驾驶。在各种驾驶场景中的评估表明，HOLO-MPPI 在保持实时控制的同时，超越了 MPPI 和端到端 RL 基准。</td>
      <td style="width: 20%; vertical-align: top;">针对机器人多场景运动规划中通用性与鲁棒性的挑战，本文提出了 HOLO-MPPI 框架。该方法结合了离线高层策略学习与在线 MPPI 随机最优控制，利用高层策略生成自适应采样先验，实现了对局部环境干扰的实时优化。实验证明，该框架在自动驾驶任务中显著提升了规划性能与泛化能力。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>105. GraphWorld: Long-Horizon Planning with World Models for End-to-End Autonomous Driving</strong><br><span>Ziying Song, Caiyan Jia, Lin Liu, Lei Yang, Shengkai Zhang, Feiyang Jia, Fengda Zhao, Peiliang Wu, Shaoqing Xu, Chen Lv, Yadan Luo</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-06-15</div><div>2026-06-15</div><div><a href="http://arxiv.org/abs/2606.16274v1">2606.16274v1</a> / <a href="https://arxiv.org/pdf/2606.16274v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶通过在单一学习框架内统一感知、预测和规划，在短视界决策方面取得了显著进展。然而，大多数现有的端到端自动驾驶方法仍局限于短视界规划，缺乏对长期时间依赖性的建模能力，这严重限制了其在复杂且高度交互的驾驶场景中的泛化能力和安全性。在这项工作中，我们提出了 GraphWorld，这是一个通过潜在世界模型明确增强长视界规划的端到端自动驾驶框架。我们引入了以自我为中心的交互图，基于空间邻近性自适应地建模关键相邻代理，并通过跨节点交叉注意力将关系上下文传播到规划查询中。我们提出了世界状态条件规划，通过建模自车与周围代理之间的交互来学习以自我为中心的潜在世界表征。这种潜在世界状态捕捉了关键的交互动力学和与安全相关的语义，并作为条件信号来指导长视界、具有安全意识的轨迹规划。在 Bench2Drive、NAVSIMv1/2 和 nuScenes 上的大量实验表明，GraphWorld 显著降低了碰撞率并提高了长视界规划性能，验证了其在复杂驾驶环境中的有效性。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶在长视界规划和长期交互建模上的不足，本文提出了 GraphWorld 框架。该方法通过构建以自我为中心的交互图和学习潜在世界状态，有效捕捉关键交互动态并指导安全轨迹规划。实验证明，该框架在多个基准测试中显著提升了长视界规划性能并降低了碰撞率。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>106. RT-VLA: Real-Time Vision-Language-Action Models via Knowledge Distillation</strong><br><span>Xiangyu Huang, Zhenlin Hua, Han Zhou, Shounak Sural, Ragunathan Rajkumar</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-06-12</div><div>2026-06-12</div><div><a href="http://arxiv.org/abs/2606.14010v1">2606.14010v1</a> / <a href="https://arxiv.org/pdf/2606.14010v1">PDF</a></div><div>cs.CV, cs.LG, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉-语言-动作（VLA）模型通过联合建模视觉感知、语言推理、可解释性和动作预测，在端到端自动驾驶方面展现出巨大潜力。然而，它们庞大的视觉-语言骨干网络和推理模块导致了严重的推理延迟，从而阻碍了其在复杂的道路网络环境中的实际部署。我们提出了 RT-VLA，这是一种轻量级的蒸馏 VLA 模型，它通过多级监督蒸馏将最先进的 SimLingo 模型的驾驶和推理能力转移到一个紧凑的学生模型中。RT-VLA 保留了基于语言的推理能力，并通过对安全关键驾驶时刻进行离线语言分析来支持事后解释，且不会增加实时控制的延迟。与 SimLingo 教师模型相比，RT-VLA 在保持具有竞争力的闭环驾驶和语言推理性能的同时，将纯视觉模式下的推理时间缩短了 44.8 倍，在视觉+语言模式下缩短了 7.9 倍。这些结果表明，监督蒸馏是构建实时、可解释的 VLA 式自动驾驶模型的实用方法。</td>
      <td style="width: 20%; vertical-align: top;">针对大型 VLA 模型在自动驾驶应用中推理延迟过高的问题，本文提出了 RT-VLA 轻量级模型。通过采用多级监督蒸馏技术，该模型成功将 SimLingo 的驾驶与推理能力转移至紧凑网络中，在显著降低推理延迟的同时，有效保证了闭环驾驶性能与可解释性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>107. Multi-Agent Embodied Autonomous Driving: From V2X Information Exchange to Shared World Models</strong><br><span>Senkang Hu, Zhengru Fang, Yihang Tao, Zihan Fang, Sam Tak Wu Kwong, Yuguang Fang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-06-11</div><div>2026-06-11</div><div><a href="http://arxiv.org/abs/2606.13840v1">2606.13840v1</a> / <a href="https://arxiv.org/pdf/2606.13840v1">PDF</a></div><div>cs.RO, cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>自动驾驶正从孤立的车辆智能转向多智能体具身系统，这些系统在不确定性下共享感知、推断意图并协调行动。本综述通过共享世界模型（SWMs）的视角审视了这一转变，即车辆、基础设施和其他交通参与者之间维护的预测性跨智能体表征。我们回顾了超过380篇文献，涵盖车联网（V2X）通信、协作感知、智能体间认知、协同规划、端到端协同驾驶，以及用于闭环验证的仿真和数据引擎。核心问题是如何将交换的观测结果转化为对齐的状态、感知意图的交互以及协调的后续行动。在所调查的文献中，评估仍集中在仿真、精选基准测试和离线协议中。基于基础模型的协调在开放交通中也缺乏经过验证的实时安全保障。这些差距促成了多智能体具身自动驾驶（MAEAD）的关键研究重点：可验证的共享状态维护、稳健的意图与规划对齐，以及在通信、延迟和部署约束下的安全协调行动。</td>
      <td style="width: 20%; vertical-align: top;">该论文综述了多智能体具身自动驾驶领域，探讨了从车联网通信向共享世界模型（SWMs）的演进。研究分析了协作感知与规划的技术现状，并指出了当前方法在实时安全保障和评估协议方面的局限性，为未来可验证的共享状态与稳健协同研究指明了方向。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>108. Planning-aligned Token Compression for Long-Context Autonomous Driving</strong><br><span>Zhixuan Liang, Yuxiao Chen, Yurong You, Peter Karkus, Wenhao Ding, Boyi Li, Alexander Popov, Yan Wang, Maximilian Igl, Yiming Li, Danfei Xu, Nikolai Smolyanskiy, Boris Ivanovic, Ping Luo, Marco Pavone</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-06-05</div><div>2026-06-05</div><div><a href="http://arxiv.org/abs/2606.07464v1">2606.07464v1</a> / <a href="https://arxiv.org/pdf/2606.07464v1">PDF</a></div><div>cs.RO, cs.AI, cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;"></td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>单体视觉-动作模型是自动驾驶领域的一种新兴范式。然而，当此类架构为复杂交互编码长时序上下文时，生成的标记序列会迅速超过实时计算预算。尽管线性 Transformer 和外部存储器等方法试图减轻上下文负担，但标记压缩技术因无需修改骨干网络而与现有架构最为兼容。然而，现有的压缩方法多采用基于时间衰减的规则启发式方案，且与规划任务解耦，存在丢失决策关键信息的风险。我们提出了 COMPACT-VA，这是一种基于条件 VQ-VAE 的规划对齐工作记忆框架，旨在将扩展的上下文压缩为有界的表示。压缩过程同时受到历史轨迹和学习到的规划意图的制约，前者由后验编码器在训练期间从未来轨迹中提取，后者则由先验编码器从压缩观测中预测。压缩后的记忆与预测的潜在状态拼接后输入策略网络进行端到端优化，从而实现保留决策关键信息的规划。我们在历史上下文对行为准确性至关重要的高信号动态场景（如停车、让行或通行）中进行了评估，并相应设计了行为指标。在同等标记预算下，我们的成功率提升了超过 6%（达到 68.3%），且在各项指标上均表现出持续的增长。消融实验验证了规划对齐耦合的有效性。闭环评估证实，COMPACT-VA 在保持常规驾驶性能的同时，实现了 3.3 倍的速度提升和 2.7 倍的内存节省。</td>
      <td style="width: 20%; vertical-align: top;">针对长时序自动驾驶中标记数量过大导致计算开销过高的问题，本文提出了 COMPACT-VA 框架，通过引入规划对齐的条件 VQ-VAE 压缩机制来保留决策关键信息。该方法利用规划意图引导压缩过程，在显著减少计算资源占用的同时，提升了模型在复杂交通场景下的决策成功率与推理效率。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>109. PLAN-S: Bridging Planning with Latent Style Dynamics for Autonomous Driving World Models</strong><br><span>Xiaoyun Qiu, Jingtao He, Yijie Chen, Yusong Huang, Haotian Wang, Yixuan Wang, Xinhu Zheng</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-06-04</div><div>2026-06-04</div><div><a href="http://arxiv.org/abs/2606.06014v1">2606.06014v1</a> / <a href="https://arxiv.org/pdf/2606.06014v1">PDF</a></div><div>cs.AI, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>潜在世界模型（LWMs）通过预测紧凑的场景动态来强化端到端自动驾驶的下游规划。然而，现有的基于LWM的规划器通常直接从纠缠的潜在表征中生成轨迹。这种紧凑的潜在空间到规划器的路径缺乏对风险、可行驶性及多样化驾驶风格偏好的显式建模，导致在最终轨迹选择前难以对驾驶风格动态进行监督、检查或调节。我们提出了PLAN-S（基于潜在风格动态的规划），这是一个面向规划器的桥接结构，通过从潜在表征中解码出受风格条件约束的四通道语义代价图，解决了这种紧凑性与可控性之间的困境。该代价图以自我状态和驾驶风格为条件，并通过两种宿主端接口作用于规划决策之前：针对回归规划器的注意力级融合和针对锚点评分规划器的奖励级融合。我们在nuScenes上的ResWorld和NAVSIM上的WoTE这两个架构不同的宿主模型上验证了PLAN-S，并保持宿主骨干网络固定以分离该桥接结构的贡献。在nuScenes上，PLAN-S在所有预测时间范围内的L2误差均低于基线，平均L2为0.55米，且3秒碰撞率相对降低了42%。在NAVSIM上，规则代价变体达到了89.4的预测驾驶模型评分（PDMS），而学习到的代价变体在基线模型难以处理的场景中提供了补充增益。消融实验表明，代价路径对更安全的轨迹选择贡献最为直接。定性结果进一步显示，PLAN-S能够生成多样化的代价图，并展现出与不同驾驶风格相符的空间一致性变化。</td>
      <td style="width: 20%; vertical-align: top;">针对现有潜在世界模型在自动驾驶规划中缺乏对风险和风格显式控制的问题，该研究提出了PLAN-S框架，通过引入受风格约束的语义代价图来优化路径规划。该方法通过注意力或奖励融合接口与不同规划器集成，在nuScenes和NAVSIM基准测试中显著提升了行驶安全性和轨迹预测准确度。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>110. Discrete-WAM: Unified Discrete Vision-Action Token Editing for World-Policy Learning</strong><br><span>Ziyang Yao, Haochen Liu, Yuncheng Jiang, Zeyu Zhu, Zibin Guo, Jingru Wang, Tianle Liu, Jianwei Cui, Kuiyuan Yang, Hongwei Xie, Jingwei Zhao, Guang Chen, Hangjun Ye</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-06-04</div><div>2026-06-09</div><div><a href="http://arxiv.org/abs/2606.05645v2">2606.05645v2</a> / <a href="https://arxiv.org/pdf/2606.05645v2">PDF</a></div><div class="old-versions">旧版：<a href="http://arxiv.org/abs/2606.05645v1">v1</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>自动驾驶不仅需要将观测结果映射为动作，还需要推理自我行为如何塑造未来世界演变。然而，大多数端到端方法依赖于直接的状态到动作模仿，而现有的世界模型往往与下游策略生成之间缺乏有效的对齐。我们引入了 Discrete-WAM，这是一个统一的离散视觉-动作世界-策略框架，它在共享的标记空间内表示视觉观测、未来状态、高层决策和自我动作。基于这种离散对齐，Discrete-WAM 通过多任务和多阶段预训练联合训练世界建模、世界策略建模和策略建模，从而使基于动作的未来预测能够直接支持策略生成。在下游规划方面，Discrete-WAM 进一步将策略生成分解为分层决策预测和并行动作标记编辑，其中决策标记提供高层规划框架，基于置信度的调度则有效地优化了密集的未来动作。在大规模自动驾驶基准测试上的实验表明，Discrete-WAM 在实现强大规划性能的同时，还支持可控的未来生成、反事实评估、基于惊奇度的世界模型分析以及高效的并行策略解码。这些结果表明，离散表示对齐、统一的世界-策略训练和分层标记编辑为物理人工智能提供了一种有前景的设计范式。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶中世界建模与策略生成不匹配的问题，该论文提出了 Discrete-WAM 框架，将视觉观测、决策和动作统一在离散标记空间中。该方法通过联合预训练和分层标记编辑，实现了动作条件下的未来预测与高效的策略规划。实验证明，该方法在保持高性能规划的同时，具备了可控生成和高效解码等优势。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>111. IDOL: Inverse-Dynamics-Guided Future Prediction for End-to-End Autonomous Driving</strong><br><span>Chenghao Zhang, Timin Li, Dongmei Li</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-05-29</div><div>2026-05-29</div><div><a href="http://arxiv.org/abs/2605.31476v1">2605.31476v1</a> / <a href="https://arxiv.org/pdf/2605.31476v1">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶作为一种直接从传感器观测中学习规划的新兴范式，近年来通过世界模型方法进一步丰富，使其能够对场景演化进行显式推理。然而，仅靠未来预测并不能保证获得更好的规划，除非预测的演化能转化为与规划相关的轨迹更新。现有的许多方法在预测未来场景状态时，未能显式解码状态转换中蕴含的运动含义。因此，未来推理往往仅在描述层面有用，而与可执行的运动生成耦合较弱。为了解决这一局限性，我们提出了 IDOL，这是一种用于潜空间 BEV 世界模型端到端规划的逆动力学引导未来预测框架，其中逆动力学作为未来预测与轨迹优化之间的关键桥梁。IDOL 首先利用 BEV 世界模型预测多个未来的潜场景状态，然后应用逆动力学模型对相邻的潜状态进行解码，提取感知转换的轨迹特征，并恢复与规划相关的运动增量，从而解释潜世界如何随时间演变。这些源自逆动力学的信号被用于优化规划轨迹，将未来预测从被动的场景预演转化为可操作的规划指导。一个轻量级的闭环优化模块通过重用优化后的轨迹进行新一轮的未来感知推理，进一步提升了长程一致性。通过将逆动力学引入潜未来推理中，IDOL 加强了世界建模与规划之间的耦合。在 NAVSIM v1 和 NAVSIM v2 基准测试上的大量实验表明，IDOL 在同类方法中达到了最先进的性能。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶中未来预测与轨迹规划耦合较弱的问题，该论文提出了 IDOL 框架，引入逆动力学作为桥梁，将潜空间中的场景演化显式转化为可操作的运动增量。通过利用逆动力学模型提取转换特征并结合闭环优化模块，该方法显著提升了规划轨迹的质量，在 NAVSIM 基准测试中表现优异。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>112. Before Parc Fermé: RL-Time Pruning for Efficient Embodied LLMs in Autonomous Driving</strong><br><span>Luca Benfenati, Ali Azimi, Matteo Risso, Fabio Carapellese, Daniele Jahier Pagliari, Alessio Burrello</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-05-29</div><div>2026-05-29</div><div><a href="http://arxiv.org/abs/2605.31256v1">2605.31256v1</a> / <a href="https://arxiv.org/pdf/2605.31256v1">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>具身大语言模型（LLMs）正越来越多地作为机器人控制流程中的推理模块，以改善人机交互，但其内存占用和生成延迟使得实时部署变得困难。模型剪枝可以降低这些成本，但对于经历多个训练阶段的控制器而言，关键问题不仅在于剪枝多少，还在于何时剪枝。在本研究中，我们提出了“Before Parc Fermé”（BPF）策略，这是一种在强化学习（RL）期间执行的剪枝方案，旨在压缩仍在优化闭环行为的具身LLM控制器。该方法使得剪枝决策能够考虑到塑造最终控制器的任务特定监督和闭环反馈。我们提出了两种变体：BPF-RL，通过在预定义的训练间隔移除模型部分来进行迭代剪枝；以及BPF-SFT/RL，先在有监督微调（SFT）阶段剪枝部分结构，随后在RL期间继续压缩直到达到目标剪枝比率。我们在基于LLM的自动驾驶控制流程RobotxR1上使用LLM-Pruner框架评估了BPF，并将其与训练后剪枝、带RL恢复的训练后剪枝、SFT阶段剪枝及同系列较小稠密模型进行了比较。结果表明，在考虑的所有剪枝策略中，BPF在任务性能与内存及吞吐量之间提供了最佳的权衡。在压缩大型RobotxR1模型时，BPF-SFT/RL实现的规模与端到端性能权衡比直接选择同系列较小稠密模型提升了1.69倍（按每损失一个百分点控制适应度所移除的参数量衡量）。在目标机器人平台的Jetson AGX Orin上，紧凑模型使解码吞吐量提升了最高27%。</td>
      <td style="width: 20%; vertical-align: top;">本文针对自动驾驶中具身大模型部署的内存与延迟瓶颈，提出了一种在强化学习训练过程中进行剪枝的策略BPF。该方法通过在闭环优化期间动态调整模型结构，在保持任务性能的同时显著降低了模型规模并提升了推理吞吐量，优于传统的训练后剪枝方案。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>113. NTR: Neural Token Reconstruction for Scene Token Bottleneck in End-to-End Driving</strong><br><span>Jiahui Li, Jiawei Sun, Zixiang Ren, Ming Liu, Jiamin Shi, Ruiteng Zhao, Zhiyang Liu, Liying Liu, Zuoguan Wang, Kaidi Yang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-05-29</div><div>2026-05-29</div><div><a href="http://arxiv.org/abs/2605.31116v1">2605.31116v1</a> / <a href="https://arxiv.org/pdf/2605.31116v1">PDF</a></div><div>cs.CV, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>近期的无感知端到端自动驾驶方法通过将密集的图像块 Token 压缩为紧凑的场景 Token，从而绕过了显式的感知输出，直接用于后续的轨迹生成与评分。然而，尽管这些场景 Token 为规划器构成了紧凑的视觉瓶颈，但它们仅受到规划目标的监督，导致对编码视觉信息的约束有限。为了解决这一局限性，我们引入了神经 Token 重建（NTR），这是一个直接约束无感知驾驶中紧凑场景 Token 瓶颈的表征学习框架。NTR 引入了一种自蒸馏掩码潜在重建目标，仅利用紧凑的场景 Token 作为重建记忆来恢复被掩码的块级潜在特征。这强制重建梯度完全通过场景 Token 瓶颈，从而促使场景 Token 为规划保留更丰富且冗余度更低的视觉表征。我们进一步引入了源自基础模型标注的语义先验，作为一种弱语义接口，在不引入显式感知头的情况下，将重建目标偏向于驾驶相关的结构。推理时，所有辅助重建组件都会被移除，部署的规划器保持不变。NTR 在三个公开自动驾驶基准测试上实现了最先进的性能，包括在 Waymo E2E 上达到 8.0461 RFS，以及在 NavSim1&amp;2 上达到 94.1 PDMS / 90.9 EPDMS。所学习的场景 Token 展示出更低的成对冗余度和更高的有效秩，表明有效的瓶颈监督提升了紧凑视觉表征学习和规划性能。</td>
      <td style="width: 20%; vertical-align: top;">针对无感知端到端自动驾驶中场景 Token 瓶颈缺乏约束的问题，本文提出了神经 Token 重建（NTR）框架。该方法通过引入自蒸馏掩码潜在重建目标和弱语义先验，迫使场景 Token 编码更丰富、冗余度更低的视觉信息。实验结果表明，该方法在多个基准测试中均取得了最优性能，显著提升了驾驶规划的表征质量。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>114. DriveWAM: Video Generative Priors Enable Scalable World-Action Modeling for Autonomous Driving</strong><br><span>Chen Shi, Jinrui Xu, Shaoshuai Shi, Kehua Sheng, Bo Zhang, Li Jiang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-05-27</div><div>2026-05-27</div><div><a href="http://arxiv.org/abs/2605.28544v1">2605.28544v1</a> / <a href="https://arxiv.org/pdf/2605.28544v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>预训练基础模型已成为端到端自动驾驶的重要基石。与主要在静态图文对上预训练的视觉语言模型不同，视频生成模型捕捉了天然适合驾驶场景的时序动态和运动先验。我们提出了 DriveWAM，这是一种驾驶世界-动作模型，它将预训练的视频扩散 Transformer 适配为自回归的视频-动作策略。DriveWAM 将视频流和动作流组织成统一的时序 Token 序列，并在联合流匹配目标下进行训练，在保留预训练视频生成架构的同时，将其大规模视频先验适配到动作生成中。为了结合高层场景理解，我们引入了场景演化驾驶引导，利用冻结的视觉语言模型（VLM）生成特定片段的语义意图以指导视频-动作的生成。为了使长时程预测保持稳定，我们进一步引入了选择性 KV 内存，在推理时通过相关性-冗余性缓存选择来维护有界的模态感知视频和动作内存池。在 NAVSIM 和 PhysicalAI-Autonomous-Vehicles 基准测试上的实验表明，DriveWAM 实现了强大的规划性能，从 4k 到 100k 驾驶片段的数据扩展研究进一步证实了世界-动作建模在端到端自动驾驶中的扩展潜力。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶任务，该论文提出了 DriveWAM，这是一种通过将预训练的视频扩散模型适配为视频-动作策略的端到端世界-动作模型。该方法通过引入场景语义引导和选择性 KV 内存机制，实现了对驾驶环境的有效理解及长时程规划，并在大规模驾驶数据上验证了其出色的扩展性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>115. SparseWorld: Enhancing End-to-End Autonomous Driving via World Models with Sparse Scene Representation</strong><br><span>Ruoyu Wang, Jingke Wang, Yukai Ma, Yuehao Huang, Shuangming Lei, Guanglin Xu, Aixue Ye, Yong Liu</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-05-23</div><div>2026-05-23</div><div><a href="http://arxiv.org/abs/2605.24354v1">2605.24354v1</a> / <a href="https://arxiv.org/pdf/2605.24354v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>最近，世界模型通过未来情境预测和改进场景理解，在增强端到端自动驾驶系统方面取得了显著进展。然而，现有的驾驶世界模型通常建立在密集场景表示之上，导致计算成本高昂且存在冗余信息。在本文中，我们提出了 SparseWorld，这是一个轻量级世界模型，专注于仅预测场景的关键布局，从而为端到端驾驶系统实现高效的未来预测。SparseWorld 首先执行自回归展开来预测未来的地图元素和周围参与者，使模型能够学习驾驶场景如何随时间演变。然后，它利用这些预测的未来来优化下游的运动预测和轨迹规划。具体而言，我们提出了一个稀疏梦想家（Sparse Dreamer），通过联合时空注意力机制在潜在空间中预判未来实例。通过与预测的未来实例交互，运动规划器能够捕获更准确的运动模式，并生成更具信息量和安全意识的轨迹。大量实验表明，SparseWorld 显著降低了碰撞风险，并在 nuScenes 数据集的开环规划指标上达到了 0.05% 的碰撞率，取得了最先进的性能。此外，它在 Bench2Drive 基准测试的闭环规划指标上也大幅优于基线方法。</td>
      <td style="width: 20%; vertical-align: top;">针对现有自动驾驶世界模型基于密集表示导致计算资源冗余的问题，本研究提出了 SparseWorld 轻量级模型，通过预测关键场景布局来实现高效的未来情境预测。该模型引入稀疏梦想家（Sparse Dreamer）模块，在潜在空间进行时空建模，有效提升了下游运动规划的准确性与安全性。实验结果表明，该方法在 nuScenes 和 Bench2Drive 等基准测试中均表现出优异的规划性能并显著降低了碰撞风险。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>116. ChainFlow-VLA: Causal Flow Planning with Vision-Language Models</strong><br><span>Xiyang Wang, Xinlin Wang, Tingguang Zhou, Gong Chen, Xingtai Gui, Zhi Xu, Xiaolei Wu, Feiyang Tan, Hangning Zhou, Mu Yang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-05-22</div><div>2026-05-22</div><div><a href="http://arxiv.org/abs/2605.23270v1">2605.23270v1</a> / <a href="https://arxiv.org/pdf/2605.23270v1">PDF</a></div><div>cs.CV, cs.AI, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>当前的端到端自动驾驶系统从根本上受到时间因果推理与全局轨迹一致性之间不匹配的限制。自回归（AR）模型通过因果分解捕捉交互感知的时间依赖性，但其逐步解码导致了误差累积和次优的全局结构。相比之下，扩散模型虽然对轨迹进行全局优化，却缺乏明确的因果约束，在交互式和安全关键场景下表现不可靠。这种二分法揭示了一个更深层的问题：现有方法将因果建模和全局优化视为独立的范式，缺乏在单一轨迹分布中统一两者的原则性方法。为此，我们提出了 ChainFlow-VLA，它在统一的概率框架内整合了因果生成和全局细化。我们将规划表述为 AR 诱导模态的混合，并学习以视觉语言模型（VLM）为条件的模态残差分布。自回归生成器（Chain）产生一组离散的因果轨迹模态，随后基于扩散的细化器（Flow）利用 VLM 隐藏状态作为语义先验，在保持因果结构的同时在残差空间内执行模态条件下的修正。这种直接的条件设置将高级场景理解无缝注入到细粒度的轨迹调整中。实验表明，ChainFlow-VLA 在模糊和长尾场景中实现了稳健的规划，在 NAVSIM v1 排行榜上获得了 94.85 的最先进分数，达到了人类水平的表现（94.8）。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶中因果推理与全局轨迹一致性难以兼顾的问题，本文提出了 ChainFlow-VLA 框架。该方法结合了自回归生成器的因果建模能力与扩散模型的全局优化能力，并引入 VLM 作为语义先验进行轨迹细化。实验结果表明，该模型在复杂场景下的规划能力达到了人类水平。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>117. LVDrive: Latent Visual Representation Enhanced Vision-Language-Action Autonomous Driving Model</strong><br><span>Xiaodong Mei, Diankun Zhang, Hongwei Xie, Guang Chen, Hangjun Ye, Dan Xu</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-05-21</div><div>2026-05-21</div><div><a href="http://arxiv.org/abs/2605.22089v1">2605.22089v1</a> / <a href="https://arxiv.org/pdf/2605.22089v1">PDF</a></div><div>cs.CV, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉-语言-动作（VLA）模型已成为端到端自动驾驶的一种有前景的框架。然而，现有的VLA模型通常依赖稀疏的动作监督，未能充分利用其强大的场景理解和推理能力。近期尝试通过世界模型引入密集视觉监督的方法，往往过于强调像素级的图像重建，而忽略了语义上有意义的场景表征学习。在本文中，我们提出了LVDrive，一个用于自动驾驶的潜在视觉表征增强型VLA框架。LVDrive在VLA范式中引入了未来场景预测任务，通过预训练视觉骨干网络的辅助监督，在高级潜在空间中学习未来表征。不同于低效的自回归生成，我们将未来场景和运动预测在统一的嵌入空间中联合建模，并通过单次前向传递进行未来感知推理。我们进一步设计了一种两阶段轨迹解码策略，明确利用学习到的潜在未来表征来优化轨迹生成。在具有挑战性的Bench2Drive基准测试上的大量实验表明，LVDrive在闭环驾驶性能上取得了显著提升，优于动作监督方法和基于图像重建的世界模型方法。</td>
      <td style="width: 20%; vertical-align: top;">针对当前自动驾驶VLA模型在利用场景理解能力和高效预测方面的不足，本文提出了LVDrive框架。该方法通过在潜在空间内联合建模未来场景与运动预测，并引入两阶段轨迹解码策略，实现了更精准的决策。实验证明，该模型在闭环自动驾驶性能上优于现有的动作监督及图像重建方案。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>118. Distill to Think, Foresee to Act: Cognitive-Physical Reinforcement Learning for Autonomous Driving</strong><br><span>Yang Wu, Qiang Meng, Zhaojiang Liu, Youquan Liu, Jian Yang, Jin Xie</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-05-20</div><div>2026-05-22</div><div><a href="http://arxiv.org/abs/2605.21139v2">2605.21139v2</a> / <a href="https://arxiv.org/pdf/2605.21139v2">PDF</a></div><div class="old-versions">旧版：<a href="http://arxiv.org/abs/2605.21139v1">v1</a></div><div>cs.CV, cs.LG</div></td>
      <td style="width: 10%; vertical-align: top;">VLM, world model, distillation, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>当前端到端自动驾驶模型从根本上受到模仿学习中行为克隆上限的限制。虽然强化学习为实现更智能的自动驾驶提供了路径，但它缺少两个关键基础设施：(1) 理解交通语义和驾驶意图的认知基础，以及 (2) 能够预见候选动作后果的物理预测环境。为此，我们提出了 CoPhy，一种用于自动驾驶的认知-物理强化学习框架。为了实现“蒸馏以思考”，我们将视觉语言模型（VLM）知识蒸馏到鸟瞰图（BEV）编码器中，随后完全舍弃 VLM，在零推理成本下保留认知能力，并将认知通道作为可选人类语言指令的可插拔接口。为了实现“预见以行动”，我们构建了一个自回归 BEV 世界模型，能够根据候选动作显式预测未来的语义地图，作为可直接导出安全指标的物理沙箱。基于此双重基础设施，我们通过 GRPO 优化驾驶策略，并采用一种新型双重奖励机制：由 BEV 预测推导出的物理奖励强化了硬性安全约束，而源自语言对齐评分器的认知奖励确保了意图的一致性。大量实验表明，CoPhy 不仅在 NAVSIM v1 和 v2 基准测试中取得了最先进的成果，还通过认知引导的场景合规性实现了更安全的驾驶，并支持通过用户定义的语言指令进行灵活的意图控制。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶模型在模仿学习中的局限性，本文提出了 CoPhy 框架，通过将 VLM 知识蒸馏至 BEV 编码器以赋予模型认知能力，并利用自回归世界模型预测未来场景以辅助决策。该方法结合了物理安全约束与语言意图导向的奖励机制，显著提升了自动驾驶系统在 NAVSIM 基准测试中的性能、安全性和灵活性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>119. VL-DPO: Vision-Language-Guided Finetuning for Preference-Aligned Autonomous Driving</strong><br><span>Zhefan Xu, Ghassen Jerfel, Marina Haliem, Qi Zhao, Jeonhyung Kang, Khaled S. Refaat</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-05-19</div><div>2026-05-19</div><div><a href="http://arxiv.org/abs/2605.20082v1">2605.20082v1</a> / <a href="https://arxiv.org/pdf/2605.20082v1">PDF</a></div><div>cs.CV, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>自动驾驶数据集的快速增长推动了强大的运动预测模型的发展。尽管大规模预训练提供了出色的性能，但标准的模仿学习目标可能无法完全捕捉人类驾驶偏好的复杂细微之处。与此同时，视觉语言模型（VLM）的最新进展展示了其令人印象深刻的推理和常识理解能力。基于这些能力，本文提出了VL-DPO，这是一个视觉语言引导的框架，旨在使自动驾驶车辆运动预测模型与人类偏好对齐。我们的方法利用VLM作为零样本推理器，自动从预训练模型的输出中生成偏好对，随后通过直接偏好优化（DPO）对模型进行微调。我们在Waymo端到端自动驾驶数据集（WOD-E2E）上微调模型，并使用评分反馈分数（RFS）和平均位移误差（ADE）对照保留的人类偏好标注评估性能。实验证实，VLM的轨迹选择是人类偏好的高质量代理。我们的最终模型VL-DPO在RFS上比预训练模型提高了11.94%，在ADE上降低了10.01%。</td>
      <td style="width: 20%; vertical-align: top;">针对现有自动驾驶运动预测模型难以完全契合人类驾驶偏好的问题，本文提出了一种基于视觉语言模型（VLM）引导的微调框架VL-DPO。该方法利用VLM自动生成偏好对，并通过直接偏好优化（DPO）对模型进行对齐，有效提升了轨迹预测的质量及与人类偏好的一致性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>120. HEAT: Heterogeneous End-to-End Autonomous Driving via Trajectory-Guided World Models</strong><br><span>Hoonhee Cho, Giwon Lee, Jae-Young Kang, Hyemin Yang, Heejun Park, Kuk-Jin Yoon</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-05-19</div><div>2026-05-19</div><div><a href="http://arxiv.org/abs/2605.19631v1">2605.19631v1</a> / <a href="https://arxiv.org/pdf/2605.19631v1">PDF</a></div><div>cs.RO, cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶已成为传统模块化方案的一种极具吸引力的替代方案，它能直接将原始传感器数据映射为驾驶动作。尽管最近的方法在单域数据集上表现出色，但在多个异构域上联合训练时，性能会显著下降。然而在实践中，自动驾驶系统必须在包括不同城市、传感器配置和交通模式等具有异构分布的多样化环境中运行，且无需针对特定域进行再训练。这一差距突显了多域学习中的一个核心挑战：异构域间的特定变化引入了冲突的学习信号，导致模型倾向于得出在各域中表现均欠佳的折中方案。为了解决这一问题，我们提出了一种以轨迹为驱动的学习范式，围绕规划轨迹组织训练，使模型能够捕捉到驾驶意图的域不变表示。此外，我们结合了一个以自车动作为条件的未来潜空间特征预测世界模型，从而提高了特征的一致性并减轻了域诱导的偏差。我们在nuScenes、NAVSIM和Waymo端到端数据集这三个基准上评估了我们的方法，并证明其在所有域中均显著优于现有方法。研究结果表明，单个统一模型可以在异构数据集上进行训练，同时保持各域内的强大性能，这标志着向可扩展的现实世界部署迈出了一步。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶模型在多异构域联合训练时性能下降的问题，本文提出了一种基于轨迹引导和世界模型的端到端学习框架。通过引入轨迹驱动的学习范式与条件化未来特征预测，该方法有效缓解了跨域冲突信号，显著提升了模型在不同驾驶场景下的通用性与任务性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>121. SafeAlign-VLA: A Negative-Enhanced Safe Alignment Framework for Risk-Aware Autonomous Driving</strong><br><span>Kefei Tian, Yuansheng Lian, Kai Yang, Xiangdong Chen, Shen Li</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-05-19</div><div>2026-05-19</div><div><a href="http://arxiv.org/abs/2605.19524v1">2605.19524v1</a> / <a href="https://arxiv.org/pdf/2605.19524v1">PDF</a></div><div>cs.RO, cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶系统在常见场景中表现出色，但在安全关键的长尾案例中却面临挑战。视觉-语言-动作（VLA）模型因其强大的推理能力而备受期待。然而，大多数基于 VLA 的方法主要依赖正向专家演示，很少利用负面样本，导致对风险行为和安全边界的理解不足。为了解决这一局限性，我们提出了 SafeAlign-VLA，这是一个统一的负增强安全对齐框架，将负面数据纳入监督学习和强化学习中。首先，我们开发了一种反事实安全配对范式，通过反事实推理从风险场景中生成结构化安全标签和反事实正向轨迹。随后，采用两阶段训练策略：首先进行负增强监督微调以实现失败反馈和轨迹纠正，随后采用基于锚点的组相对策略优化，利用正负轨迹作为对比锚点来引导采样，并通过组相对优势惩罚高风险行为。在 NAVSIM 和 DeepAccident 上的实验验证了该框架的有效性。SafeAlign-VLA 在 NAVSIM v1 测试集上达到了 89.1 的 PDMS，比不使用负面数据的基线提高了 1.3%。在 DeepAccident 上，它将碰撞率降低至 3.36%，同时达到了 84.2% 的语言准确率和 85.8% 的风险预测准确率。这些结果证明了所提出的负增强安全对齐框架对于实现安全稳健的自动驾驶的有效性。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶在处理安全关键长尾案例时对风险理解不足的问题，本文提出了 SafeAlign-VLA 框架。该方法通过反事实推理生成负面样本，并采用负增强监督微调与基于对比锚点的强化学习，显著提高了系统对高风险行为的识别与避障能力。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>122. Xiaomi EV World Model: A Joint World Model Integrating Reconstruction and Generation for Autonomous Driving</strong><br><span>Lijun Zhou, Hongcheng Luo, Zhenxin Zhu, Cheng Chi, Mingfei Tu, Kaixin Xiong, Lei Gong, Zhanqian Wu, Zehan Zhang, Fangzhen Li, Hao Li, Yingying Shen, Jiale He, Haohui Zhu, Shan Zhao, Kai Wang, Zhiwei Zhan, Yuechuan Pu, Kaiyuan Tan, Ruiling Yang, Xianqi Wang, Tianyi Yan, Jiawei Zhou, Lei Zhang, Jingyang Zhao, Xi Zhou, Chitian Sun, Chenming Wu, Jiong Deng, Hongwei Xie, Ming Lu, Kun Ma, Long Chen, Guang Chen, Hangjun Ye, Bing Wang, Haiyang Sun</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-05-18</div><div>2026-05-19</div><div><a href="http://arxiv.org/abs/2605.18137v2">2605.18137v2</a> / <a href="https://arxiv.org/pdf/2605.18137v2">PDF</a></div><div class="old-versions">旧版：<a href="http://arxiv.org/abs/2605.18137v1">v1</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">world model, distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>本报告提出了一个统一的技术系统，旨在解决自动驾驶世界模型的核心能力：世界表征与世界生成。在世界表征方面，我们提出了 WorldRec，这是一种由稀疏场景查询驱动的前馈重建架构。WorldRec 在 3D 空间中初始化结构化查询，利用它们聚合跨视图、跨时间的特征，从而自然地增强了帧间的空间一致性，并生成紧凑且高保真的 3D 高斯场景表示。在世界生成方面，我们提出了 WorldGen，这是一个包含双向预训练和因果微调的两阶段训练框架，通过三个循序渐进的阶段（教师强制、ODE 蒸馏和 DMD），实现了低至 4 步去噪的高质量在线因果视频生成。基于这两个模块，我们进一步引入了 JWM，深度整合了 WorldRec 和 WorldGen，以在生成稳定性、帧间一致性和视觉保真度方面实现协同增效，为自动驾驶的闭环仿真、数据合成和端到端训练提供了坚实基础。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶中的世界表征与生成问题，本文提出了集成 WorldRec 重建架构与 WorldGen 生成框架的 JWM 系统。该系统通过 3D 高斯场景表示与分阶段高效去噪生成，显著提升了视频生成的一致性、稳定性和保真度，为自动驾驶仿真与训练提供了支持。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>123. CLOVER: Closed-Loop Value Estimation and Ranking for End-to-End Autonomous Driving Planning</strong><br><span>Sining Ang, Yuguang Yang, Canyu Chen, Yan Wang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-05-14</div><div>2026-05-15</div><div><a href="http://arxiv.org/abs/2605.15120v2">2605.15120v2</a> / <a href="https://arxiv.org/pdf/2605.15120v2">PDF</a></div><div class="old-versions">旧版：<a href="http://arxiv.org/abs/2605.15120v1">v1</a></div><div>cs.RO, cs.AI, cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶规划器通常通过模仿单一的记录轨迹进行训练，但却使用衡量安全性、可行性、进度和舒适度的基于规则的规划指标进行评估。这导致了训练与评估之间的不匹配：接近记录路径的轨迹可能违反规划规则，而偏离示范的替代方案可能依然有效且评分更高。这种不匹配对于提案选择型规划器尤为局限，因为其性能取决于候选集的覆盖范围和评分器的排名质量。我们提出了 CLOVER，一种用于端到端自动驾驶规划的闭环价值估计与排名框架。CLOVER 遵循轻量级的生成器-评分器架构：生成器产生多样的候选轨迹，评分器在推理时预测规划指标的子分数以进行排名。为了将提案支持扩展到单一轨迹模仿之外，CLOVER 构建了经评估器过滤的伪专家轨迹，并利用集合级覆盖监督来训练生成器。随后，它执行保守的闭环自蒸馏：评分器拟合生成提案上的真实评估器子分数，同时通过稳定性正则化将生成器向教师选定的 Top-k 和向量帕累托目标进行精炼。我们分析了不完美的评分器何时能改进生成器，并证明当评分器选定的目标在真实评估器下得到丰富且更新保持保守时，评分器介导的精炼是可靠的。在 NAVSIM 上，CLOVER 达到了 94.5 的 PDMS 和 90.4 的 EPDMS，确立了新的技术水平。在更具挑战性的 NavHard 分集上，它获得了 48.3 的 EPDMS，与已报道的最强结果相当。在补充的 nuScenes 开环评估中，CLOVER 在对比方法中实现了最低的 L2 误差和碰撞率。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶规划中训练模仿轨迹与规则评估指标不匹配的问题，该论文提出了 CLOVER 框架。通过采用生成器-评分器架构，结合集合级覆盖监督和闭环自蒸馏策略，CLOVER 有效提升了候选轨迹的质量与排名准确性。在多个公开数据集上的实验表明，该方法在规划性能和安全性方面均达到了领先水平。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>124. MAPLE: Latent Multi-Agent Play for End-to-End Autonomous Driving</strong><br><span>Rajeev Yasarla, Deepti Hegde, Hsin-Pai Cheng, Shizhong Han, Yunxiao Shi, Meysam Sadeghigooghari, Hanno Ackermann, Litian Liu, Pranav Desai, Fatih Porikli, Mohammad Ghavamzadeh, Hong Cai</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-05-13</div><div>2026-05-13</div><div><a href="http://arxiv.org/abs/2605.14201v1">2605.14201v1</a> / <a href="https://arxiv.org/pdf/2605.14201v1">PDF</a></div><div>cs.RO, cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉-语言-动作（VLA）模型作为端到端运动规划器非常有效，但由于在传统的模仿学习框架下进行训练，在闭环设置中评估时可能表现得不够稳健。现有的闭环监督方法缺乏可扩展性，且无法完全建模反应式环境。我们提出了 MAPLE，这是一个用于在 VLA 模型的潜在空间中进行动态驾驶场景的反应式、多智能体演练的新颖框架。自动驾驶车辆和附近的交通智能体在多步时间范围内被独立控制，同时对场景中的其他智能体做出反应，从而实现闭环训练。MAPLE 包含两个训练阶段：（1）基于真实轨迹的潜在演练的监督微调，随后（2）通过全局和智能体特定的奖励进行强化学习，以鼓励安全性、进度和交互真实性。我们进一步提出了多样性奖励，鼓励模型生成日志驾驶数据中可能不存在的规划行为。值得注意的是，我们的闭环训练框架具有可扩展性，不需要外部模拟器，因为外部模拟器在运行上计算成本高昂且在真实世界的视觉保真度上有限。MAPLE 在 Bench2Drive 上实现了最先进的驾驶性能，并为稳健的端到端自动驾驶系统展示了可扩展的、闭环的多智能体博弈。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶模型在闭环环境下的稳健性不足问题，该论文提出了 MAPLE 框架，通过在 VLA 模型潜在空间中进行多智能体交互式演练进行训练。该方法结合了监督微调与包含多样性奖励的强化学习，无需依赖外部模拟器即可实现可扩展的闭环训练。实验结果表明，MAPLE 在 Bench2Drive 基准测试中达到了领先性能，有效提升了自动驾驶系统的交互与规划能力。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>125. MindVLA-U1: VLA Beats VA with Unified Streaming Architecture for Autonomous Driving</strong><br><span>Yuzhou Huang, Benjin Zhu, Hengtong Lu, Victor Shea-Jay Huang, Haiming Zhang, Wei Chen, Jifeng Dai, Yan Xie, Hongsheng Li</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-05-12</div><div>2026-05-14</div><div><a href="http://arxiv.org/abs/2605.12624v2">2605.12624v2</a> / <a href="https://arxiv.org/pdf/2605.12624v2">PDF</a></div><div class="old-versions">旧版：<a href="http://arxiv.org/abs/2605.12624v1">v1</a></div><div>cs.RO, cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>自动驾驶已从模块化流程转向端到端统一，而视觉-语言-动作（VLA）模型是这一趋势超越单纯视觉-动作（VA）模型的自然延伸。在实践中，驾驶类 VLA 模型在规划质量上往往落后于 VA，这表明问题不在于模型规模，而在于结合语义推理、时间上下文与连续控制的接口方式。我们认为，这一差距反映了 VLA 的构建方式——即将其视为孤立的子任务改进，从而无法形成连贯的驾驶能力，而非 VLA 本身的问题。我们提出了 MindVLA-U1，这是首个用于自动驾驶的统一流式 VLA 架构。统一的 VLM 主干在单一前向传播中基于共享表示生成自回归语言 Token（可选）和流匹配连续动作轨迹，保持了各模态的原始输出形式。完整的流式设计以帧为单位处理驾驶视频，而非在昂贵的时间 VLM 建模下处理固定的视频-动作块。规划的轨迹在帧间平滑演变，同时通过学习到的流式记忆通道携带和更新时间上下文。该统一架构通过灵活的自注意力上下文管理，在密集和稀疏的多对象追踪（MoT）主干上实现了快/慢系统，并为动作暴露了一条可衡量的语言-控制路径：语言预测的驾驶意图通过无分类器引导（CFG）驱动动作扩散，将语言端的意图转化为连续动作规划的控制信号。在长尾 WOD-E2E 基准测试中，MindVLA-U1 在 2 步扩散下首次超越了人类驾驶员的表现（RFS 为 8.20，而人类 GT RFS 为 8.13），在规划 ADE 指标上大幅超越了此前的 VA/VLA 模型，并在保持人车交互自然语言接口的同时，达到了与 VA 相当的延迟（1B 参数规模下为 16 FPS，而 RAP 为 18 FPS）。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶 VLA 模型规划质量不足且处理效率低的问题，本文提出了 MindVLA-U1 统一流式架构。该方法通过以帧为单位的流式处理与共享表征，实现了语言与动作的同步生成及平滑轨迹规划。实验证明，该架构在达到实时驾驶延迟的同时，在长尾驾驶任务中的表现首次超过了人类水平。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>126. DeepSight: Long-Horizon World Modeling via Latent States Prediction for End-to-End Autonomous Driving</strong><br><span>Lingjun Zhang, Changjie Wu, Linzhe Shi, Jiangyang Li, Jiaxin Liu, Lei Yang, Hang Zhang, Mu Xu, Hong Wang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-05-11</div><div>2026-05-11</div><div><a href="http://arxiv.org/abs/2605.10564v1">2605.10564v1</a> / <a href="https://arxiv.org/pdf/2605.10564v1">PDF</a></div><div>cs.CV, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM, world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶系统正越来越多地整合视觉-语言模型（VLM）架构，通过引入文本推理或视觉推理来增强驾驶决策的鲁棒性和准确性。然而，大多数方法中采用的推理机制是从通用领域直接改编而来，缺乏针对自动驾驶场景的深入探索，尤其是在视觉推理模块内部。在本文中，我们提出了一种驾驶世界模型，该模型在鸟瞰图（BEV）空间中对连续未来帧的潜在语义特征进行并行预测，从而实现了未来世界状态的长期建模。我们还引入了一种高效且自适应的文本推理机制，该机制利用额外的社会知识和推理能力，进一步改善了在具有挑战性的长尾场景中的驾驶性能。我们提出了一种新颖、高效且有效的方法，并在闭环Bench2drive基准测试中取得了最先进（SOTA）的结果。</td>
      <td style="width: 20%; vertical-align: top;">当前端到端自动驾驶系统中的推理机制缺乏针对驾驶场景的深入定制。本文提出了一种驾驶世界模型，通过在鸟瞰图（BEV）空间中并行预测未来帧的潜在语义特征，实现长期世界状态建模。此外，还引入了高效自适应的文本推理机制来应对长尾场景，该方法在闭环Bench2drive基准测试中取得了最先进的成果。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>127. CoWorld-VLA: Thinking in a Multi-Expert World Model for Autonomous Driving</strong><br><span>Minqing Huang, Yujiao Xiang, Zihan Liang, Jiajie Huang, Jingqi Wang, Zhi Xu, Feiyang Tan, Hangning Zhou, Mu Yang, Gong Che</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-05-11</div><div>2026-05-13</div><div><a href="http://arxiv.org/abs/2605.10426v2">2605.10426v2</a> / <a href="https://arxiv.org/pdf/2605.10426v2">PDF</a></div><div class="old-versions">旧版：<a href="http://arxiv.org/abs/2605.10426v1">v1</a></div><div>cs.CV, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉-语言-动作（VLA）模型已成为端到端自动驾驶的一种有前途的范式。然而，现有的推理机制在提供面向规划的中间表征方面仍存在困难：文本思维链（CoT）无法保留连续的时空结构，而潜在的世界推理仍难以直接作为动作生成的条件。在本文中，我们提出了 CoWorld-VLA，这是一种用于自动驾驶的多专家世界推理框架，其中世界表征作为引导动作规划的显式条件。CoWorld-VLA 通过多源监督提取互补的世界信息，并将其编码为 VLA 中的专家标记，从而提供规划器可访问的条件信号。具体而言，我们构建了四种类型的标记：语义交互、几何结构、动态演化和自车轨迹标记，分别对交互意图、空间结构、未来时间动态和行为目标进行建模。在动作生成过程中，CoWorld-VLA 采用了一种基于扩散的分层多专家融合规划器，该规划器在整个联合去噪过程中与场景上下文相结合，以生成连续的自车轨迹。实验表明，CoWorld-VLA 在 NAVSIM v1 基准测试的未来场景生成和规划方面均取得了具有竞争力的结果，在防碰撞和轨迹准确性方面表现出强大的性能。消融实验进一步验证了专家标记的互补性及其作为动作生成规划条件的有效性。代码地址：https://github.com/AFARI-Research/CoWorld-VLA。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶中现有 VLA 模型难以获取有效的面向规划的中间表征的问题，本研究提出了 CoWorld-VLA 框架。该方法通过引入四种互补的专家标记来建模时空信息，并结合基于扩散的分层规划器进行动作生成。实验结果证明，该方法能显著提升自动驾驶中的轨迹准确性和防碰撞能力。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>128. MTA-RL: Robust Urban Driving via Multi-modal Transformer-based 3D Affordances and Reinforcement Learning</strong><br><span>Guangli Chen, Dianzhao Li, Wenjian Zhong, Bangquan Xie, Ostap Okhrin</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-05-11</div><div>2026-05-11</div><div><a href="http://arxiv.org/abs/2605.10177v1">2605.10177v1</a> / <a href="https://arxiv.org/pdf/2605.10177v1">PDF</a></div><div>cs.CV, cs.AI, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>鲁棒的城市自动驾驶需要在密集的交互下实现可靠的3D场景理解和稳定的决策。然而，现有的端到端模型缺乏可解释性，而模块化流水线则面临脆弱接口间的误差传播问题。本文提出了MTA-RL，这是首个通过多模态基于Transformer的3D可供性（Affordances）和强化学习（RL）来连接感知与控制的框架。与之前直接回归动作的融合模型不同，MTA-RL使用Transformer架构融合RGB图像和LiDAR点云，以预测显式、几何感知的可供性表示。这些结构化表示作为紧凑的观测空间，使得强化学习策略能够纯粹基于预测的驾驶语义进行操作，从而显著提高了样本效率和稳定性。在CARLA Town01-03中，对不同交通密度（20-60辆背景车辆）进行的广泛评估表明，MTA-RL持续优于最先进的基线方法。我们的方法仅在Town03上进行训练，但在未见过的城镇中表现出卓越的零样本泛化能力，将路线完成度提高了9.0%，总距离增加了11.0%，并且将每次违规行驶距离改善了83.7%。此外，消融研究证实，我们的多模态融合和奖励塑形至关重要，显著优于仅使用图像和未塑形的变体，证明了MTA-RL在鲁棒城市自动驾驶中的有效性。</td>
      <td style="width: 20%; vertical-align: top;">现有的城市自动驾驶模型在可解释性和误差传播方面面临挑战。本文提出MTA-RL框架，通过多模态Transformer融合RGB图像和LiDAR点云，预测几何感知的3D可供性表示，并将其作为强化学习策略的紧凑观测空间。实验证明，MTA-RL在CARLA环境中显著优于现有方法，并在未见城镇中展现出卓越的零样本泛化能力，有效提升了鲁棒城市自动驾驶的表现。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>129. DriveFuture: Future-Aware Latent World Models for Autonomous Driving</strong><br><span>Yufeng Hong, Xiaotian Zhou, Yingyan Li, Xiangpo Zhou, Lin Liu, Yadan Luo, Shaoqing Xu, Lei Yang, Ziying Song</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-05-10</div><div>2026-05-10</div><div><a href="http://arxiv.org/abs/2605.09701v1">2605.09701v1</a> / <a href="https://arxiv.org/pdf/2605.09701v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>现有的自动驾驶潜在世界模型为面向未来的驾驶智能开辟了一条有前景的道路。然而，它们通常将未来潜在状态视为预测目标或辅助信号，而不是直接作为轨迹规划的条件。这可能会使潜在空间中的当前和未来特征纠缠不清。在这项工作中，我们提出了 DriveFuture，一个面向未来的自动驾驶潜在世界建模框架，它通过将当前潜在状态建模过程以未来世界状态为条件，明确学习面向规划的预见性。具体而言，在训练期间，模型首先从当前潜在状态和自我行动中预测未来潜在世界状态，然后通过交叉注意力根据真实未来潜在状态对预测进行修正。由此产生的面向未来的潜在状态作为基于扩散的轨迹规划器的明确条件。在推理期间，DriveFuture 以预测的未来潜在状态为条件，而不是真实未来状态。DriveFuture 在公共 NAVSIM 基准测试中取得了最先进的性能，在 NAVSIM-v2 navhard 上达到了 55.5 EPDMS，在 NAVSIM-v2 navtest 上达到了 89.9 EPDMS，在 NAVSIM-v1 navtest 上达到了 90.7 PDMS。这些结果表明，潜在世界建模的关键不仅在于模拟未来状态，更重要的是在于将当前的决策建立在未来状态的条件下。值得注意的是，截至 2026 年 4 月，DriveFuture 在 NAVSIM-v2 navhard 排行榜上排名第一，并在 NAVSIM-v1 navtest 上取得了最先进的性能。</td>
      <td style="width: 20%; vertical-align: top;">现有的自动驾驶潜在世界模型未能直接将未来潜在状态用于轨迹规划，导致特征纠缠。本文提出了 DriveFuture 框架，通过让当前潜在状态建模以未来世界状态为条件，明确学习面向规划的预见性。该方法在 NAVSIM 基准测试中取得了最先进的性能，强调了将当前决策与未来状态结合的重要性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>130. See Tomorrow, Act Today: Foresight-Driven Autonomous Driving</strong><br><span>Bozhou Zhang, Nan Song, Yuang Wang, Jiankang Deng, Xiatian Zhu, Li Zhang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-05-08</div><div>2026-05-08</div><div><a href="http://arxiv.org/abs/2605.07195v1">2605.07195v1</a> / <a href="https://arxiv.org/pdf/2605.07195v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>当前的端到端自动驾驶规划器本质上是被动的：它们根据历史和当前的观测来预测未来的动作。我们认为，自动驾驶智能体应该在做出决定之前想象未来的场景，就像人类驾驶员在行动前会心理模拟“接下来会发生什么”一样。我们引入了 ForeSight，一个以基础世界模型为中心的规划框架，它将自动驾驶重新定义为预见性决策。ForeSight 没有将世界模型视为辅助组件，而是将未来场景的想象作为动作预测的主要驱动力。我们的方法分两个阶段运行：（1）通过预训练的世界模型生成合理的未来视觉世界，以及（2）根据这些想象的未来规划动作。这种从“我现在该做什么？”到“会发生什么，我该如何应对？”的范式转变，实现了真正的预见性规划而非被动式规划。通过将决策基于预期的情境而非仅仅当前的观测，ForeSight 更有效地应对动态、交互式场景。在 NAVSIM 和 nuScenes 上的大量实验表明，显式的未来想象显著优于之前的最先进替代方案，验证了我们这种预见性驱动的方法。</td>
      <td style="width: 20%; vertical-align: top;">当前自动驾驶规划器多为被动式，仅依据历史和当前观测做决策。本论文提出了 ForeSight 框架，通过引入基础世界模型来想象未来场景，进而在此基础上规划动作，将自动驾驶重塑为预见性决策。实验结果表明，这种预见性驱动的方法能够更有效地应对动态交互场景，并显著超越了现有最先进的替代方案。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>131. GSDrive: Reinforcing Driving Policies by Multi-mode Trajectory Probing with 3D Gaussian Splatting Environment</strong><br><span>Ziang Guo, Chen Min, Xuefeng Zhang, Yixiao Zhou, Zufeng Zhang, Dzmitry Tsetserukou</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-04-30</div><div>2026-05-01</div><div><a href="http://arxiv.org/abs/2604.28111v2">2604.28111v2</a> / <a href="https://arxiv.org/pdf/2604.28111v2">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端（E2E）自动驾驶提供了一种有前景的方法，可将感知输入直接转化为驾驶动作。然而，高昂的标注成本和时序数据质量下降阻碍了其长期实际部署。尽管结合模仿学习（IL）和强化学习（RL）是改进策略的常见策略，但传统的RL训练依赖于延迟的、基于事件的奖励——策略仅从碰撞等灾难性结果中学习，导致过早收敛到次优行为。为了解决这些局限性，我们引入了GSDrive，这是一个利用3D高斯泼溅（3DGS）进行端到端驾驶策略改进中可微分、基于物理的奖励塑形的框架。我们的方法在3DGS模拟器中整合了一个基于流匹配的轨迹预测器，实现了多模态轨迹探测，其中候选轨迹被模拟以评估预期奖励。这通过将奖励函数建立在物理模拟的交互信号上，在IL和RL之间建立了双向知识交换，提供了即时密集反馈，而非稀疏的灾难性事件。在重建的nuScenes数据集上进行评估，我们的方法在闭环实验中超越了现有基于仿真的RL驾驶方法。代码可在 https://github.com/ZionGo6/GSDrive 获取。</td>
      <td style="width: 20%; vertical-align: top;">端到端自动驾驶面临高昂标注成本和传统强化学习中稀疏、延迟奖励导致策略次优的问题。GSDrive提出了一个框架，利用3D高斯泼溅（3DGS）在端到端驾驶策略改进中提供可微分、基于物理的奖励塑形，并通过在3DGS模拟器中嵌入流匹配的轨迹预测器进行多模态轨迹探测来评估潜在奖励。该方法在模仿学习和强化学习之间建立了双向知识交换，提供即时密集反馈，并在重建的nuScenes数据集上的闭环实验中超越了现有基于仿真的RL驾驶方法。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>132. ProDrive: Proactive Planning for Autonomous Driving via Ego-Environment Co-Evolution</strong><br><span>Chuyao Fu, Shengzhe Gan, Zhuoli Ouyang, Yuhan Rui, Xiaowei Chi, Sirui Han, Jiankun Wang, Hong Zhang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-04-28</div><div>2026-04-28</div><div><a href="http://arxiv.org/abs/2604.25329v1">2604.25329v1</a> / <a href="https://arxiv.org/pdf/2604.25329v1">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶规划器通常仅根据当前观测生成轨迹。然而，现实世界的驾驶高度动态，这种反应式规划无法预测未来的场景演变，常常导致短视决策和安全关键故障。我们提出了 ProDrive，一个基于世界模型的主动规划框架，它能够实现自动驾驶中的自我-环境协同演化。ProDrive 端到端地联合训练一个以查询为中心的轨迹规划器和一个鸟瞰图（BEV）世界模型：规划器生成多样化的候选轨迹和规划感知的自我令牌，而世界模型则根据这些信息预测未来的场景演变。通过将规划器特征注入世界模型并并行评估所有候选方案，ProDrive 保留了端到端梯度流，并允许对未来结果的评估直接影响规划。这种双向耦合使得主动规划超越了当前观测驱动的决策。在 NAVSIM v1 上的实验表明，ProDrive 在安全性和规划效率方面均优于强大的基线，而消融实验则验证了所提出的自我-环境耦合设计的有效性。</td>
      <td style="width: 20%; vertical-align: top;">传统自动驾驶规划器仅依赖当前观测，导致在动态环境中做出短视且可能不安全的决策。ProDrive 提出一个基于世界模型的主动规划框架，通过端到端地联合训练轨迹规划器和世界模型，实现自我-环境协同演化。该方法通过将规划器特征注入世界模型并评估未来结果来指导规划，实验证明其在安全性和规划效率上优于现有基线。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>133. Reasoning About Traversability: Language-Guided Off-Road 3D Trajectory Planning</strong><br><span>Byounggun Park, Soonmin Hwang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-04-23</div><div>2026-04-23</div><div><a href="http://arxiv.org/abs/2604.21249v1">2604.21249v1</a> / <a href="https://arxiv.org/pdf/2604.21249v1">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>尽管视觉-语言模型（VLM）能够为端到端自动驾驶（尤其是在非结构化环境中）提供高级语义推理能力，但现有的越野数据集存在语言标注与车辆动作和地形几何形状弱对齐的问题。为解决这种不对齐问题，我们提出了一种语言精炼框架，将标注重构为与动作对齐的对，使VLM能够直接从单张图像生成精炼的场景描述和3D未来轨迹。为了进一步鼓励地形感知规划，我们引入了一种偏好优化策略，该策略构建了几何感知硬负样本，并明确惩罚与局部高程剖面不一致的轨迹。此外，我们提出了越野专用指标来量化可通行性符合度和高程一致性，解决了传统公路评估的局限性。在ORAD-3D基准上的实验表明，我们的方法将平均轨迹误差从1.01米降低到0.97米，将可通行性符合度从0.621提高到0.644，并将高程不一致性从0.428降低到0.322，这突出了动作对齐监督和地形感知优化对于鲁棒越野驾驶的有效性。</td>
      <td style="width: 20%; vertical-align: top;">针对越野自动驾驶中语言标注与车辆动作和地形几何结构不匹配的问题，本文提出了一种语言精炼框架，将标注重构为与动作对齐的对，并引入偏好优化策略，通过几何感知硬负样本来鼓励地形感知规划。该方法使视觉-语言模型能够直接从图像生成地形感知的3D轨迹。在ORAD-3D基准上的实验表明，本文方法显著降低了轨迹误差，提高了可通行性符合度并减少了高程不一致性，验证了其在鲁棒越野驾驶中的有效性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>134. SpanVLA: Efficient Action Bridging and Learning from Negative-Recovery Samples for Vision-Language-Action Model</strong><br><span>Zewei Zhou, Ruining Yang, Xuewei, Qi, Yiluan Guo, Sherry X. Chen, Tao Feng, Kateryna Pistunova, Yishan Shen, Lili Su, Jiaqi Ma</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-04-21</div><div>2026-04-21</div><div><a href="http://arxiv.org/abs/2604.19710v1">2604.19710v1</a> / <a href="https://arxiv.org/pdf/2604.19710v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉-语言-动作 (VLA) 模型提供了一种有前途的自动驾驶范式，可以利用世界知识和推理能力，尤其是在长尾场景中。然而，现有的 VLA 模型在使用自回归生成框架进行动作生成时，经常面临高延迟问题，并且表现出有限的鲁棒性。在本文中，我们提出了 SpanVLA，一个新颖的端到端自动驾驶框架，它整合了自回归推理和一个流匹配动作专家。首先，SpanVLA 引入了一种高效的桥接机制，利用视觉语言模型 (VLM) 的视觉和推理指导，通过以历史轨迹初始化为条件的流匹配策略来高效规划未来轨迹，这显著减少了推理时间。其次，为了进一步提高 SpanVLA 模型的性能和鲁棒性，我们提出了一种基于 GRPO 的后训练方法，使 VLA 模型不仅能从积极的驾驶样本中学习，还能学习如何避免典型的负面行为并学习恢复行为。我们进一步介绍了 mReasoning，一个关注复杂、需要推理的场景以及负面-恢复样本的全新真实世界驾驶推理数据集。在 NAVSIM (v1 和 v2) 上的大量实验证明了 SpanVLA 模型的竞争性性能。此外，在不同场景下的定性结果突出了我们模型的规划性能和鲁棒性。</td>
      <td style="width: 20%; vertical-align: top;">本文针对现有视觉-语言-动作 (VLA) 模型在自动驾驶中动作生成高延迟和鲁棒性不足的问题，提出了 SpanVLA 框架。该框架通过一个高效桥接机制将 VLM 的推理能力与流匹配动作专家结合，显著降低了轨迹规划的推理时间；同时，引入基于 GRPO 的后训练方法，使模型能从正面及负面恢复样本中学习，并提出了 mReasoning 数据集以强化复杂场景推理。实验结果表明 SpanVLA 在规划性能和鲁棒性上具有强大的竞争力。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>135. From Particles to Perils: SVGD-Based Hazardous Scenario Generation for Autonomous Driving Systems Testing</strong><br><span>Linfeng Liang, Xiao Cheng, Tsong Yueh Chen, Xi Zheng</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-04-20</div><div>2026-04-20</div><div><a href="http://arxiv.org/abs/2604.18918v1">2604.18918v1</a> / <a href="https://arxiv.org/pdf/2604.18918v1">PDF</a></div><div>cs.SE, cs.LG</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>自动驾驶系统（ADS）的基于仿真的测试必须在密集、异构的交通中发现真实且多样化的故障。然而，现有的基于搜索的种子生成方法（例如遗传算法）在高维空间中表现不佳，常常收敛到有限的模式并遗漏许多故障场景。我们提出了 PtoP，一个结合自适应随机种子生成和斯坦变分梯度下降（SVGD）的框架，以生成多样化、能诱发故障的初始条件。SVGD 平衡了向高风险区域的吸引力和粒子之间的排斥力，从而产生了寻求风险但又在多个故障模式中分布良好的种子。PtoP 是即插即用的，通过提供有原则的种子来增强现有的在线测试方法（例如基于强化学习的测试器）。在 CARLA 中对两个工业级 ADS（Apollo、Autoware）和一个原生端到端系统进行的评估表明，PtoP 在安全违规率（高达 27.68%）、场景多样性（9.6%）和地图覆盖率（16.78%）方面均优于基线方法。</td>
      <td style="width: 20%; vertical-align: top;">自动驾驶系统测试中，现有搜索方法在高维空间难以有效生成多样化故障场景。本文提出 PtoP 框架，结合自适应随机种子生成与斯坦变分梯度下降（SVGD），以产生多样化、能诱发故障的初始条件。实验证明，PtoP 能显著提高安全违规率、场景多样性和地图覆盖率，有效增强现有在线测试方法。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>136. Asset Harvester: Extracting 3D Assets from Autonomous Driving Logs for Simulation</strong><br><span>Tianshi Cao, Jiawei Ren, Yuxuan Zhang, Jaewoo Seo, Jiahui Huang, Shikhar Solanki, Haotian Zhang, Mingfei Guo, Haithem Turki, Muxingzi Li, Yue Zhu, Sipeng Zhang, Zan Gojcic, Sanja Fidler, Kangxue Yin</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-04-20</div><div>2026-04-20</div><div><a href="http://arxiv.org/abs/2604.18468v1">2604.18468v1</a> / <a href="https://arxiv.org/pdf/2604.18468v1">PDF</a></div><div>cs.CV, cs.AI, cs.GR, cs.LG</div></td>
      <td style="width: 10%; vertical-align: top;">distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>闭环仿真作为自动驾驶车辆 (AV) 开发的核心组成部分，使得在实际部署前进行可扩展的测试、训练和安全验证成为可能。神经场景重建能将驾驶日志转换为用于仿真的交互式 3D 环境，但它无法生成代理操纵和大规模视角新视图合成所需的完整 3D 对象资产。为解决这一挑战，我们提出了 Asset Harvester，这是一个图像到 3D 模型和端到端管线，能将来自真实驾驶日志的稀疏、野外对象观测转换为完整的、可用于仿真的资产。我们没有仅仅依赖单一模型组件，而是为真实世界的 AV 数据开发了一个系统级设计，该设计结合了以对象为中心的大规模训练元组的策划、跨异构传感器的几何感知预处理，以及一个稳健的训练配方，将稀疏视图条件下的多视图生成与 3D 高斯提升相结合。在此系统内，SparseViewDiT 经过专门设计，用于解决有限角度视图和其他真实世界数据挑战。结合混合数据策划、增强和自蒸馏，该系统能够将稀疏的 AV 对象观测可扩展地转换为可重用的 3D 资产。</td>
      <td style="width: 20%; vertical-align: top;">自动驾驶车辆的闭环仿真急需完整的 3D 对象资产，但现有神经场景重建无法提供。本文提出了 Asset Harvester，一个端到端的图像到 3D 管线，能将驾驶日志中稀疏的野外对象观测转换为完整的、可用于仿真的 3D 资产。该系统通过大规模数据整理、几何感知预处理和结合稀疏视图条件多视图生成与 3D 高斯提升的稳健训练方法，实现了可扩展的 3D 资产提取。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>137. OneDrive: Unified Multi-Paradigm Driving with Vision-Language-Action Models</strong><br><span>Yiwei Zhang, Xuesong Chen, Jin Gao, Hanshi Wang, Fudong Ge, Weiming Hu, Shaoshuai Shi, Zhipeng Zhang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-04-20</div><div>2026-04-20</div><div><a href="http://arxiv.org/abs/2604.17915v1">2604.17915v1</a> / <a href="https://arxiv.org/pdf/2604.17915v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉语言模型（VLM）在自回归文本生成方面表现出色，然而，端到端自动驾驶需要多任务学习，包括结构化输出和异构解码行为，例如自回归语言生成、并行目标检测和轨迹回归。为了适应这些差异，现有系统通常引入单独或级联的解码器，导致架构碎片化和骨干网络重用受限。在这项工作中，我们提出了一个基于预训练 VLM 的统一自动驾驶框架，其中异构解码行为在单个 Transformer 解码器中得到协调。我们证明了预训练 VLM 的注意力机制在纯语言建模之外表现出强大的可迁移性。通过在单个因果解码器中组织视觉和结构化查询令牌，结构化查询可以通过原始注意力机制自然地依赖视觉上下文。文本和结构化输出共享一个共同的注意力骨干网络，从而实现异构任务之间的稳定联合优化。轨迹规划通过引入结构化轨迹查询在同一因果 LLM 解码器中实现。这种统一的公式使得规划能够与图像和感知令牌共享预训练的注意力骨干网络。在端到端自动驾驶基准测试中进行的广泛实验证明了最先进的性能，包括 nuScenes 开放循环评估中的 0.28 L2 和 0.18 碰撞率，以及 NAVSIM 闭环评估中的竞争性结果（86.8 PDMS）。完整模型保留了多模态生成能力，而高效推理模式将延迟降低了约 40%。代码和模型可在 https://github.com/Z1zyw/OneDrive 获取。</td>
      <td style="width: 20%; vertical-align: top;">该论文提出了一个名为 OneDrive 的统一自动驾驶框架，它基于预训练的视觉语言模型（VLM）。该框架通过在一个 Transformer 解码器中整合不同的解码行为，解决了现有系统因使用独立解码器而导致的架构碎片化问题。OneDrive 证明了预训练 VLM 的注意力机制在自动驾驶任务中具有很强的迁移能力，并在 nuScenes 和 NAVSIM 等端到端自动驾驶基准测试中取得了最先进的性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>138. Infrastructure-Centric World Models: Bridging Temporal Depth and Spatial Breadth for Roadside Perception</strong><br><span>Siyuan Meng, Chengbo Ai</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-04-19</div><div>2026-04-19</div><div><a href="http://arxiv.org/abs/2604.17651v1">2604.17651v1</a> / <a href="https://arxiv.org/pdf/2604.17651v1">PDF</a></div><div>cs.CV, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>世界模型，即模拟环境演变方式的生成式AI系统，正在彻底改变自动驾驶领域，然而所有现有方法都采用以自我车辆为中心的视角，而忽略了基础设施视角。我们认为，以基础设施为中心的世界模型提供了一种根本上互补的能力：路侧系统独有的鸟瞰、多传感器、持久的视角。我们论点核心是时空互补性：固定的路侧传感器擅长时间深度，能够积累包括罕见安全关键事件在内的长期行为分布，而车载传感器擅长空间广度，可以在大型道路网络中采样多样化的场景。本文提出了一个分为三个阶段的以基础设施为中心的世界模型（I-WM）愿景：(I) 具有质量感知不确定性传播的生成式场景理解，(II) 具有多智能体反事实推理的物理感知预测动力学，以及 (III) 通过潜在空间对齐实现V2X通信的协作世界模型。我们提出了一种双层架构，将无标注感知作为多模态数据引擎，为端到端生成式世界模型提供数据，并采用从激光雷达到4D雷达、信号相位数据再到事件相机的分阶段传感器策略。我们建立了驾驶世界模型范式的分类体系，将I-WM置于LeCun的JEPA、李飞飞的空间智能和VLA架构的背景下进行定位，并引入基础设施VLA（I-VLA）作为路侧感知、语言指令和交通控制行动的新型统一体。我们的愿景建立在现有多激光雷达管道之上，并确定了每个阶段的开源基础，为实现能够理解和预测交通的基础设施提供了一条途径。</td>
      <td style="width: 20%; vertical-align: top;">当前自动驾驶世界模型主要以车载视角为主，忽略了基础设施视角。本文提出了一种以基础设施为中心的世界模型（I-WM）愿景，利用路侧系统的鸟瞰、多传感器优势，实现时空互补的生成式场景理解和预测动力学。通过双层架构和分阶段传感器策略，该研究旨在构建能够理解并预测交通的基础设施，并引入基础设施VLA（I-VLA）统一路侧感知、语言指令和交通控制。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>139. Beyond Conservative Automated Driving in Multi-Agent Scenarios via Coupled Model Predictive Control and Deep Reinforcement Learning</strong><br><span>Saeed Rahmani, Gözde Körpe, Zhenlin, Xu, Bruno Brito, Simeon Craig Calvert, Bart van Arem</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-04-15</div><div>2026-04-15</div><div><a href="http://arxiv.org/abs/2604.13891v1">2604.13891v1</a> / <a href="https://arxiv.org/pdf/2604.13891v1">PDF</a></div><div>cs.RO, cs.AI, eess.SY</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>无信号灯交叉路口的自动驾驶具有挑战性，原因在于复杂的车辆间交互以及需要在安全性和效率之间取得平衡。模型预测控制 (MPC) 通过优化提供结构化的约束处理，但它依赖于手工设计的规则，这些规则通常会产生过于保守的行为。深度强化学习 (RL) 从经验中学习适应性行为，但通常在安全保障和对未见环境的泛化方面遇到困难。在本研究中，我们提出了一种集成的 MPC-RL 框架，以提高多智能体场景中的导航性能。实验表明，MPC-RL 在三种交通密度水平下均优于独立的 MPC 和端到端 RL。总体而言，与纯 MPC 相比，MPC-RL 将碰撞率降低了 21%，成功率提高了 6.5%。我们进一步评估了在不重新训练的情况下对高速公路合并场景进行零样本迁移。基于 MPC 的方法都比端到端 PPO 具有更好的迁移能力，这突出了 MPC 主干在跨场景鲁棒性中的作用。该框架在训练期间还显示出比端到端 RL 更快的损失稳定速度，这表明学习负担有所减轻。这些结果表明，该集成方法可以在多智能体交叉路口场景中改善安全性能和效率之间的平衡，同时 MPC 组件为跨驾驶环境的泛化提供了坚实的基础。实施代码已开源。</td>
      <td style="width: 20%; vertical-align: top;">本研究旨在解决无信号灯交叉路口自动驾驶中安全性与效率难以平衡的问题，指出传统 MPC 过于保守而纯 RL 缺乏安全保障和泛化能力。作者提出了一种集成的 MPC-RL 框架，以结合两者的优势。实验结果表明，该框架在多智能体场景下显著优于独立 MPC 和端到端 RL，不仅降低了碰撞率并提高了成功率，还展示了更好的跨场景泛化能力和更快的训练收敛速度。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>140. Learning Vision-Language-Action World Models for Autonomous Driving</strong><br><span>Guoqing Wang, Pin Tang, Xiangxuan Ren, Guodongfang Zhao, Bailan Feng, Chao Ma</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-04-10</div><div>2026-04-10</div><div><a href="http://arxiv.org/abs/2604.09059v1">2604.09059v1</a> / <a href="https://arxiv.org/pdf/2604.09059v1">PDF</a></div><div>cs.CV, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">world model, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉-语言-动作 (VLA) 模型最近在端到端自动驾驶领域取得了显著进展，它将感知、推理和控制集成到统一的多模态框架中。然而，它们通常缺乏对时间动态和全局世界一致性的明确建模，这限制了它们的预见性和安全性。相比之下，世界模型可以模拟合理的未来场景，但通常难以对其生成的想象未来进行推理或评估。在这项工作中，我们提出了 VLA-World，一个简单而有效的 VLA 世界模型，它将预测性想象与反思性推理相结合，以提高驾驶预见性。VLA-World 首先利用动作衍生的可行轨迹来指导下一帧图像的生成，捕获描述周围环境如何演变的丰富的空间和时间线索。然后，模型对这个自我生成的未来想象帧进行推理，以完善预测轨迹，从而实现更高的性能和更好的可解释性。为了支持这一流程，我们整理了 nuScenes-GR-20K，一个源自 nuScenes 的生成式推理数据集，并采用了包括预训练、监督微调和强化学习在内的三阶段训练策略。大量实验表明，VLA-World 在规划和未来生成基准测试中，始终超越了最先进的 VLA 和世界模型基线。项目页面：https://vlaworld.github.io</td>
      <td style="width: 20%; vertical-align: top;">现有端到端自动驾驶VLA模型缺乏时间动态和全局一致性建模，限制了其预见性，而世界模型虽能模拟未来但难以推理。本文提出VLA-World，一个结合预测性想象和反思性推理的VLA世界模型，它利用动作轨迹指导未来场景生成，再对生成结果进行推理以优化预测轨迹。该模型显著提升了自动驾驶的预见性、性能和可解释性，并在规划和未来生成任务上超越了当前先进基线。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>141. LMGenDrive: Bridging Multimodal Understanding and Generative World Modeling for End-to-End Driving</strong><br><span>Hao Shao, Letian Wang, Yang Zhou, Yuxuan Hu, Zhuofan Zong, Steven L. Waslander, Wei Zhan, Hongsheng Li</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-04-09</div><div>2026-04-09</div><div><a href="http://arxiv.org/abs/2604.08719v1">2604.08719v1</a> / <a href="https://arxiv.org/pdf/2604.08719v1">PDF</a></div><div>cs.CV, cs.AI, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM, world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>近年来，自动驾驶取得了显著进展，但泛化到长尾和开放世界场景仍然是大规模部署的主要瓶颈。为应对这一挑战，一些研究利用大型语言模型（LLMs）和视觉语言模型（VLMs）进行视觉-语言理解和推理，使车辆在生成动作时能够解释罕见和安全关键的情境。另一些研究则探索生成式世界模型，以捕捉驾驶场景的时空演变，使智能体能够在行动前设想可能的未来。受人类智能统一理解和想象的启发，我们探索了一种用于自动驾驶的统一模型。我们提出了LMGenDrive，这是第一个将基于LLM的多模态理解与生成式世界模型相结合，实现端到端闭环驾驶的框架。鉴于多视角摄像头输入和自然语言指令，LMGenDrive能够生成未来的驾驶视频和控制信号。这种设计提供了互补的优势：视频预测改善了时空场景建模，而LLM则从大规模预训练中贡献了强大的语义先验和指令基础。我们进一步提出了一种渐进式三阶段训练策略，从视觉预训练到多步长时程驾驶，以提高稳定性和性能。LMGenDrive支持低延迟在线规划和自回归离线视频生成。实验表明，它在具有挑战性的闭环基准测试中显著优于现有方法，在指令遵循、时空理解以及对罕见场景的鲁棒性方面均有明显提升。这些结果表明，统一多模态理解和生成是实现更具泛化性和鲁棒性的具身决策系统的一个有前景的方向。</td>
      <td style="width: 20%; vertical-align: top;">本文旨在解决自动驾驶在长尾和开放世界场景中泛化能力不足的问题，通过统一理解与想象来提升性能。作者提出了LMGenDrive框架，它首次将基于LLM的多模态理解与生成式世界模型相结合，用于端到端闭环驾驶，能够同时生成未来驾驶视频和控制信号。实验结果表明，LMGenDrive在指令遵循、时空理解和罕见场景的鲁棒性方面显著优于现有方法，为实现更具泛化性和鲁棒性的自动驾驶系统提供了新方向。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>142. Fuzzy Encoding-Decoding to Improve Spiking Q-Learning Performance in Autonomous Driving</strong><br><span>Aref Ghoreishee, Abhishek Mishra, Lifeng Zhou, John Walsh, Anup Das, Nagarajan Kandasamy</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-04-06</div><div>2026-04-06</div><div><a href="http://arxiv.org/abs/2604.16436v1">2604.16436v1</a> / <a href="https://arxiv.org/pdf/2604.16436v1">PDF</a></div><div>cs.NE, cs.LG</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>本文开发了一种端到端的模糊编码-解码架构，用于增强自动驾驶中基于视觉的多模态深度脉冲Q网络。该方法解决了脉冲强化学习的两个核心局限性：一是密集视觉输入转换为稀疏脉冲序列导致的信息损失，二是基于脉冲的价值函数表示能力有限，这通常导致Q值估计的区分度较弱。编码器引入了可训练的模糊隶属函数来生成富有表现力的、基于种群的脉冲表示，解码器则使用轻量级神经解码器从脉冲输出中重建连续的Q值。在HighwayEnv基准上的实验表明，所提出的架构显著提高了决策准确性，并缩小了脉冲与非脉冲多模态Q网络之间的性能差距。结果突出了该框架在利用脉冲神经网络实现高效实时自动驾驶方面的潜力。</td>
      <td style="width: 20%; vertical-align: top;">这篇论文解决了脉冲强化学习在自动驾驶中面临的信息损失和Q值区分度不足的问题。研究人员提出了一种端到端的模糊编码-解码架构，通过模糊隶属函数生成丰富的脉冲表示，并利用神经解码器重建连续Q值。实验结果表明，该方法显著提升了决策准确性，缩小了脉冲与非脉冲Q网络间的性能差距，展现了其在高效实时自动驾驶中的潜力。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>143. HAD: Combining Hierarchical Diffusion with Metric-Decoupled RL for End-to-End Driving</strong><br><span>Wenhao Yao, Xinglong Sun, Zhenxin Li, Shiyi Lan, Zi Wang, Jose M. Alvarez, Zuxuan Wu</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-04-04</div><div>2026-04-04</div><div><a href="http://arxiv.org/abs/2604.03581v1">2604.03581v1</a> / <a href="https://arxiv.org/pdf/2604.03581v1">PDF</a></div><div>cs.RO, cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端规划已成为自动驾驶的主导范式，其中最近的模型通常采用评分-选择框架从大量候选轨迹中进行选择，而基于扩散的解码显示出强大的前景。然而，直接从整个候选空间中选择仍然难以优化，并且扩散中使用的 Gaussian 扰动常常引入不切实际的轨迹，从而使去噪过程复杂化。此外，为了训练这些模型，强化学习 (RL) 显示出前景，但现有的端到端 RL 方法通常依赖于没有结构化信号的单一耦合奖励，从而限制了优化效率。为了解决这些挑战，我们提出了 HAD，一个具有分层扩散策略的端到端规划框架，它将规划分解为从粗到精的过程。为了改进轨迹生成，我们引入了结构保持轨迹扩展，它在保持运动学结构的同时生成真实的候选轨迹。为了策略学习，我们开发了度量解耦策略优化 (MDPO)，以实现跨多个驾驶目标的结构化 RL 优化。大量实验表明，HAD 在 NAVSIM 和 HUGSIM 上均实现了新的最先进性能，以巨大的优势超越了现有技术：NAVSIM 上提高了 +2.3 EPDMS，HUGSIM 上提高了 +4.9 路线完成度。</td>
      <td style="width: 20%; vertical-align: top;">本研究旨在解决自动驾驶端到端规划中轨迹选择优化困难、扩散模型生成非真实轨迹以及强化学习奖励耦合导致的优化效率低下等问题。为此，论文提出了 HAD 框架，结合分层扩散策略以粗到精的方式进行规划，并利用结构保持轨迹扩展生成真实轨迹，同时采用度量解耦策略优化实现多目标强化学习。实验证明，HAD 在 NAVSIM 和 HUGSIM 数据集上均达到了最先进的性能，显著优于现有方法。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>144. ExploreVLA: Dense World Modeling and Exploration for End-to-End Autonomous Driving</strong><br><span>Zihao Sheng, Xin Ye, Jingru Luo, Sikai Chen, Liu Ren</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-04-03</div><div>2026-04-03</div><div><a href="http://arxiv.org/abs/2604.02714v1">2604.02714v1</a> / <a href="https://arxiv.org/pdf/2604.02714v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">world model, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>基于视觉-语言-动作（VLA）架构的端到端自动驾驶模型通过在专家演示上进行行为克隆学习驾驶策略，已显示出有希望的结果。然而，模仿学习固有地将模型限制在复制观察到的行为，而无法探索多样化的驾驶策略，使其在新颖或分布外场景中表现脆弱。强化学习（RL）通过实现超越专家分布的策略探索，提供了一种自然的补救方法。然而，VLA模型通常在离线数据集上训练，缺乏直接可观察的状态转换，因此需要一个学习到的世界模型来预测动作后果。在这项工作中，我们提出了一个统一的理解-生成框架，该框架利用世界建模同时实现有意义的探索并提供密集监督。具体来说，我们将轨迹预测与未来RGB和深度图像生成相结合，作为密集世界建模目标，要求模型学习细粒度的视觉和几何表示，从而极大地丰富规划主干。除了作为监督信号外，世界模型还充当策略探索的内在奖励来源：其图像预测不确定性自然地衡量轨迹相对于训练分布的新颖性，其中高不确定性表示分布外场景，如果安全，则代表有价值的学习机会。我们将这种探索信号整合到一个安全门控奖励中，并通过群组相对策略优化（GRPO）来优化策略。在NAVSIM和nuScenes基准测试上的实验证明了我们方法的有效性，在NAVSIM上实现了93.7的PDMS分数和88.8的EPDMS分数，达到了最先进水平。代码和演示将在 https://zihaosheng.github.io/ExploreVLA/ 公开提供。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端VLA自动驾驶模型在陌生场景中探索不足的问题，本文提出了ExploreVLA框架。该框架利用密集世界模型预测未来的RGB和深度图像，从而提供丰富的视觉几何表示进行规划，并以预测不确定性作为内在奖励来指导安全探索。实验表明，ExploreVLA在NAVSIM和nuScenes基准测试上实现了最先进的性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>145. $AutoDrive\text{-}P^3$: Unified Chain of Perception-Prediction-Planning Thought via Reinforcement Fine-Tuning</strong><br><span>Yuqi Ye, Zijian Zhang, Junhong Lin, Shangkun Sun, Changhao Peng, Wei Gao</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-03-30</div><div>2026-03-30</div><div><a href="http://arxiv.org/abs/2603.28116v1">2603.28116v1</a> / <a href="https://arxiv.org/pdf/2603.28116v1">PDF</a></div><div>cs.RO, cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">VLM, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉语言模型（VLM）因其在处理长尾场景方面的卓越表现，正越来越多地被采用于端到端自动驾驶系统。然而，当前基于VLM的方法存在两个主要局限性：1）一些VLM直接输出规划结果，没有经过思维链（CoT）推理，绕过了关键的感知和预测阶段，这产生了显著的领域差距并损害了决策能力；2）其他VLM可以为感知、预测和规划任务生成输出，但采用的是碎片化的决策方法，这些模块独立运行，导致协同作用严重缺乏，从而削弱了真正的规划性能。为了解决这些局限性，我们提出了${AutoDrive\text{-}P^3}$，一个通过结构化推理无缝整合\textbf{感知}、\textbf{预测}和\textbf{规划}的新颖框架。我们引入了${P^3\text{-}CoT}$数据集以促进连贯推理，并提出了${P^3\text{-}GRPO}$，一种分层强化学习算法，为所有三个任务提供渐进式监督。具体而言，${AutoDrive\text{-}P^3}$逐步生成感知、预测和规划的CoT推理和答案，其中感知为后续的预测和规划提供基本信息，而感知和预测共同为最终的规划决策做出贡献，从而实现更安全、更可解释的自动驾驶。此外，为了平衡推理效率和性能，我们引入了双重思维模式：详细思维和快速思维。在开环（nuScenes）和闭环（NAVSIMv1/v2）基准上进行的广泛实验表明，我们的方法在规划任务中取得了最先进的性能。代码可在https://github.com/haha-yuki-haha/AutoDrive-P3获取。</td>
      <td style="width: 20%; vertical-align: top;">当前基于视觉语言模型的自动驾驶系统存在思维链缺失或感知-预测-规划模块协同不足的问题。为解决此，${AutoDrive\text{-}P^3}$框架通过结构化推理无缝整合感知、预测和规划，并引入${P^3\text{-}CoT}$数据集和分层强化学习算法${P^3\text{-}GRPO}$以实现协同决策。该方法通过逐步生成思维链推理，实现了更安全、可解释的自动驾驶，并在多个基准测试中展现出最先进的规划性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>146. Collision-Aware Vision-Language Learning for End-to-End Driving with Multimodal Infraction Datasets</strong><br><span>Alex Koran, Dimitrios Sinodinos, Hadi Hojjati, Takuya Nanri, Fangge Chen, Narges Armanfard</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-03-26</div><div>2026-03-26</div><div><a href="http://arxiv.org/abs/2603.25946v1">2603.25946v1</a> / <a href="https://arxiv.org/pdf/2603.25946v1">PDF</a></div><div>cs.CV, cs.AI, cs.LG</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>高违规率仍然是端到端（E2E）自动驾驶的主要瓶颈，这在CARLA排行榜上的低驾驶分数中得到了体现。尽管与碰撞相关的违规是闭环评估中的主要故障模式，但碰撞感知表征学习受到的关注有限。为了解决这一空白，我们首先开发了一个视频-语言增强异常检测器（VLAAD），它利用多实例学习（MIL）公式来获取稳定、时间局部化的碰撞信号，用于主动预测。为了将这些能力转化到闭环模拟中，我们必须克服现有模拟器数据集的局限性，这些数据集缺乏多模态性，并且经常局限于简单的交叉路口场景。因此，我们引入了CARLA-Collide，这是一个大规模多模态数据集，用于捕获高度多样化路网中的真实碰撞事件。在这些多样化的模拟器数据上进行训练后，VLAAD可作为一个碰撞感知插件模块，无缝集成到现有的E2E驾驶模型中。通过将我们的模块集成到预训练的TransFuser++代理中，我们证明了在最小微调的情况下，驾驶分数相对提高了14.12%。除了闭环评估，我们还使用真实世界的驾驶数据在开环设置中进一步评估了VLAAD的泛化能力。为了支持这项分析，我们引入了Real-Collide，这是一个多模态数据集，包含多样化的行车记录仪视频，并配有语义丰富的碰撞检测和预测注释。在此基准上，尽管VLAAD仅包含0.6亿参数，但它超越了一个多亿参数的视觉-语言模型，在AUC方面实现了23.3%的改进。</td>
      <td style="width: 20%; vertical-align: top;">端到端自动驾驶面临高违规率（尤其是碰撞）瓶颈，而碰撞感知学习不足。本文提出VLAAD（视频-语言增强异常检测器），利用多实例学习实现主动碰撞预测，并构建了CARLA-Collide和Real-Collide两个多模态数据集。VLAAD作为一个可插拔模块，能显著提升现有E2E驾驶模型的驾驶分数（相对提高14.12%），并在真实世界数据上展现出优异的泛化能力，超越了参数量更大的视觉-语言模型。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>147. COIN: Collaborative Interaction-Aware Multi-Agent Reinforcement Learning for Self-Driving Systems</strong><br><span>Yifeng Zhang, Jieming Chen, Tingguang Zhou, Tanishq Duhan, Jianghong Dong, Yuhong Cao, Guillaume Sartoretti</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-03-26</div><div>2026-03-26</div><div><a href="http://arxiv.org/abs/2603.24931v1">2603.24931v1</a> / <a href="https://arxiv.org/pdf/2603.24931v1">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>多智能体自动驾驶（MASD）系统为协调自动驾驶车辆提供了一种有效的解决方案，旨在未来智能交通系统中减少拥堵，并提高安全性和运营效率。多智能体强化学习（MARL）已成为开发先进的端到端MASD系统的一种有前途的方法。然而，在具有复杂智能体交互的密集场景中，实现动态MASD系统中的高效安全协作仍然是一个重大挑战。为了解决这一挑战，我们提出了一种新颖的协作式（CO-）交互感知（-IN）MARL框架，命名为COIN。具体来说，我们开发了一种新的反事实个体-全局双延迟深度确定性策略梯度（CIG-TD3）算法，该算法以“集中式训练、分布式执行”（CTDE）方式精心设计，旨在共同优化智能体的个体目标（导航）和全局目标（协作）。我们进一步引入了一种双层交互感知集中式评论家架构，该架构捕获了局部成对交互和全局系统级依赖关系，从而实现了更准确的全局价值估计和改进的信用分配，以促进协作策略学习。我们在密集的城市交通环境中进行了广泛的仿真实验，结果表明，COIN在各种系统规模下，在安全性和效率方面始终优于其他先进的基线方法。这些结果突显了其在复杂动态MASD场景中的优越性，并通过真实世界机器人演示得到了进一步验证。补充视频可在 https://marmotlab.github.io/COIN/ 查看。</td>
      <td style="width: 20%; vertical-align: top;">针对多智能体自动驾驶系统在复杂密集场景中实现高效安全协作的挑战，本文提出了COIN框架。该框架引入了CIG-TD3算法来同时优化智能体的个体和全局目标，并设计了双层交互感知集中式评论家架构以捕捉多层次交互。实验结果表明，COIN在安全性和效率方面均优于现有方法，验证了其在复杂MASD场景中的有效性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>148. Latent-WAM: Latent World Action Modeling for End-to-End Autonomous Driving</strong><br><span>Linbo Wang, Yupeng Zheng, Qiang Chen, Shiwei Li, Yichen Zhang, Zebin Xing, Qichao Zhang, Xiang Li, Deheng Qian, Pengxuan Yang, Yihang Dong, Ce Hao, Xiaoqing Ye, Junyu han, Yifeng Pan, Dongbin Zhao</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-03-25</div><div>2026-03-25</div><div><a href="http://arxiv.org/abs/2603.24581v1">2603.24581v1</a> / <a href="https://arxiv.org/pdf/2603.24581v1">PDF</a></div><div>cs.CV, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>我们引入了Latent-WAM，这是一种高效的端到端自动驾驶框架，它通过空间感知和动态信息丰富的潜在世界表示实现强大的轨迹规划。现有的基于世界模型的规划器存在表示压缩不足、空间理解有限以及时间动态利用不足的问题，导致在受限的数据和计算预算下规划效果不佳。Latent-WAM通过两个核心模块解决了这些局限性：一个空间感知压缩世界编码器（SCWE），它从基础模型中提取几何知识，并通过可学习查询将多视图图像压缩为紧凑的场景令牌；以及一个动态潜在世界模型（DLWM），它采用因果Transformer，根据历史视觉和运动表示自回归地预测未来世界状态。在NAVSIM v2和HUGSIM上进行的大量实验表明，该方法取得了新的最先进结果：在NAVSIM v2上达到89.3 EPDMS，在HUGSIM上达到28.9 HD-Score，以显著更少的训练数据和紧凑的104M参数模型，超越了之前最佳的无感知方法3.2 EPDMS。</td>
      <td style="width: 20%; vertical-align: top;">本文介绍了Latent-WAM，一个用于端到端自动驾驶的框架，旨在解决现有世界模型在表示压缩、空间理解和时间动态方面的不足。它通过空间感知压缩世界编码器（SCWE）和动态潜在世界模型（DLWM）实现高效的轨迹规划。该方法在NAVSIM v2和HUGSIM上取得了最先进的成果，验证了其在数据和计算效率上的优越性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>149. LongTail Driving Scenarios with Reasoning Traces: The KITScenes LongTail Dataset</strong><br><span>Royden Wagner, Omer Sahin Tas, Jaime Villa, Felix Hauser, Yinzhe Shen, Marlon Steiner, Dominik Strutz, Carlos Fernandez, Christian Kinzig, Guillermo S. Guitierrez-Cabello, Hendrik Königshof, Fabian Immel, Richard Schwarzkopf, Nils Alexander Rack, Kevin Rösch, Kaiwen Wang, Jan-Hendrik Pauls, Martin Lauer, Igor Gilitschenski, Holger Caesar, Christoph Stiller</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-03-24</div><div>2026-04-06</div><div><a href="http://arxiv.org/abs/2603.23607v2">2603.23607v2</a> / <a href="https://arxiv.org/pdf/2603.23607v2">PDF</a></div><div>cs.CV, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>在自动驾驶等现实世界领域中，对罕见场景的泛化仍然是一个基本挑战。为了解决这个问题，我们引入了一个新的数据集，专为端到端驾驶设计，侧重于长尾驾驶事件。我们提供多视角视频数据、轨迹、高级指令和详细的推理轨迹，以促进上下文学习和少样本泛化。这个为多模态模型（如VLM和VLA）提供的基准测试，通过评估指令遵循和模型输出之间的语义连贯性，超越了安全和舒适性指标。英文、西班牙文和中文的多语言推理轨迹来自具有不同文化背景的领域专家。因此，我们的数据集是研究不同形式的推理如何影响驾驶能力的独特资源。我们的数据集可在：https://hf.co/datasets/kit-mrt/kitscenes-longtail 获取。</td>
      <td style="width: 20%; vertical-align: top;">自动驾驶在罕见场景的泛化能力上存在挑战。为解决此问题，本文推出了KITScenes LongTail数据集，专注于长尾驾驶事件，并提供多视角视频、轨迹、高级指令及多语言推理轨迹。该数据集为多模态模型提供了一个新的基准，通过评估指令遵循和语义连贯性来衡量驾驶能力，并可用于研究不同推理形式对驾驶能力的影响。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>150. X-World: Controllable Ego-Centric Multi-Camera World Models for Scalable End-to-End Driving</strong><br><span>Chaoda Zheng, Sean Li, Jinhao Deng, Zhennan Wang, Shijia Chen, Liqiang Xiao, Ziheng Chi, Hongbin Lin, Kangjie Chen, Boyang Wang, Yu Zhang, Xianming Liu</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-03-20</div><div>2026-03-31</div><div><a href="http://arxiv.org/abs/2603.19979v2">2603.19979v2</a> / <a href="https://arxiv.org/pdf/2603.19979v2">PDF</a></div><div>cs.CV, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>在自动驾驶的端到端时代，视觉-语言-动作（VLA）策略直接将原始传感器数据流映射为驾驶动作，因此可扩展且可靠的评估变得愈发关键。然而，当前的评估流水线仍严重依赖现实世界道路测试，不仅成本高昂、场景覆盖有限，且难以复现。这些挑战推动了对真实世界模拟器的需求，该模拟器能够在给定建议动作下生成逼真的未来观测结果，同时在长时程内保持可控性和稳定性。我们提出了 X-World，这是一种基于动作条件的视觉-语言多相机生成式世界模型，可直接在视频空间模拟未来观测。给定同步的多视角相机历史序列和未来的动作序列，X-World 可以生成遵循指定动作的未来多相机视频流。为了确保场景推演的可复现性和可编辑性，X-World 进一步支持对动态交通主体和静态道路元素的可选控制，并保留了用于外观层面控制（如天气和时间）的文本提示接口。除了世界模拟，X-World 还通过在保持潜在动作和场景动力学的同时，对外观提示进行条件化，实现了视频风格转换。X-World 的核心是一个多视角潜在视频生成器，旨在明确鼓励在不同控制信号下保持跨视角的几何一致性和时间连贯性。实验表明，X-World 实现了高质量的多视角视频生成，具有以下特点：（i）极强的跨相机视角一致性，（ii）长时程推演中稳定的时间动力学，以及（iii）在严格遵循动作和忠实执行场景控制方面具有高可控性。这些特性使 X-World 成为可扩展和可复现评估的实用基础。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶评估中依赖实车测试导致的成本高、覆盖有限及难以复现等问题，本文提出了 X-World 多相机生成式世界模型。该方法通过动作条件和多视角一致性约束，能够生成受控的高质量多相机视频流，为自动驾驶系统的可扩展评估提供了一个稳健且可编辑的模拟基础。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>151. DriveVLM-RL: Neuroscience-Inspired Reinforcement Learning with Vision-Language Models for Safe and Deployable Autonomous Driving</strong><br><span>Zilin Huang, Zihao Sheng, Zhengyang Wan, Yansong Qu, Junwei You, Sicong Jiang, Sikai Chen</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-03-18</div><div>2026-03-18</div><div><a href="http://arxiv.org/abs/2603.18315v1">2603.18315v1</a> / <a href="https://arxiv.org/pdf/2603.18315v1">PDF</a></div><div>cs.RO, cs.AI, cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">VLM, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>尽管端到端学习方法取得了快速进展，但确保自动驾驶汽车的决策安全仍然是一个根本性的挑战。传统的强化学习（RL）方法依赖于手动设计的奖励或稀疏的碰撞信号，这无法捕捉安全驾驶所需的丰富上下文理解，并使得在现实世界环境中不可避免地出现不安全的探索。尽管最近的视觉语言模型（VLM）提供了有前景的语义理解能力，但它们的高推理延迟和幻觉敏感性阻碍了其在实时车辆控制中的直接应用。为了解决这些限制，本文提出了 DriveVLM-RL，这是一个受神经科学启发的框架，通过双路径架构将 VLM 集成到强化学习中，以实现安全且可部署的自动驾驶。该框架将语义奖励学习分解为两条路径：一条是利用基于 CLIP 的对比语言目标进行持续空间安全评估的静态路径；另一条是利用轻量级检测器和大型 VLM 进行注意力门控多帧语义风险推理的动态路径。一种分层奖励合成机制将语义信号与车辆状态融合，而异步训练流水线则将高昂的 VLM 推理与环境交互解耦。所有 VLM 组件仅在离线训练期间使用，并在部署时移除，从而确保了实时可行性。在 CARLA 模拟器中的实验表明，该方法在碰撞避免、任务成功率以及跨不同交通场景的泛化能力方面均有显著提升，即便在没有显式碰撞惩罚的情况下也表现出强大的鲁棒性。这些结果证明，DriveVLM-RL 提供了一种在不影响实时可行性的前提下将基础模型集成到自动驾驶中的实用范式。</td>
      <td style="width: 20%; vertical-align: top;">针对传统强化学习在自动驾驶中奖励机制不足及 VLM 实时推理延迟的问题，本文提出了 DriveVLM-RL 框架。该方法通过受神经科学启发的双路径架构，在离线训练阶段利用 VLM 提供语义风险评估，并将训练好的模型部署于实时控制中，有效提升了自动驾驶的安全性和任务执行能力。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>152. Learning from Mistakes: Post-Training for Driving VLA with Takeover Data</strong><br><span>Yinfeng Gao, Deqing Liu, Qichao Zhang, Yupeng Zheng, Haochen Tian, Guang Li, Hangjun Ye, Long Chen, Da-Wei Ding, Dongbin Zhao</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-03-16</div><div>2026-03-16</div><div><a href="http://arxiv.org/abs/2603.14972v1">2603.14972v1</a> / <a href="https://arxiv.org/pdf/2603.14972v1">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>当前端到端自动驾驶中的视觉-语言-动作（VLA）范式依赖于静态数据集的离线训练，使其容易受到分布偏移的影响。近期的后训练方法通过使用接管数据来增强数据集以缓解这一问题，但存在两个主要局限性：监督仅限于接管时刻之后的阶段，导致策略的安全余量有限；被动偏好优化缺乏对最优性能的主动探索。在本文中，我们提出了TakeVLA，这是一种新颖的VLA后训练框架，通过两项互补的创新克服了这些缺点。首先，我们引入了接管前语言监督，使VLA能够从错误中主动学习。通过明确教授模型在易错情况下应采取的操作，我们培养了一种能及早预测危险并大幅扩大安全余量的预防性思维。其次，我们提出了场景梦想（Scenario Dreaming），这是一种在重建的接管场景中运行的强化微调范式，鼓励超越单纯偏好拟合的主动探索。在Bench2Drive基准测试上的实验表明，TakeVLA实现了最先进的闭环性能，驾驶得分超过了强基线模型SimLingo 4.93分，并且平均避撞时间（TTC）提高了11.76%，证明了其增强的安全余量。</td>
      <td style="width: 20%; vertical-align: top;">针对现有VLA模型在自动驾驶中存在的分布偏移和安全余量不足问题，本文提出了TakeVLA框架。通过引入接管前语言监督来强化预防性学习，并结合场景梦想强化微调范式进行主动探索，该方法在提升自动驾驶闭环性能和安全性方面取得了显著效果。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>153. Bridging Scene Generation and Planning: Driving with World Model via Unifying Vision and Motion Representation</strong><br><span>Xingtai Gui, Meijie Zhang, Tianyi Yan, Wencheng Han, Jiahao Gong, Feiyang Tan, Cheng-zhong Xu, Jianbing Shen</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-03-16</div><div>2026-03-16</div><div><a href="http://arxiv.org/abs/2603.14948v1">2603.14948v1</a> / <a href="https://arxiv.org/pdf/2603.14948v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶旨在从原始传感器输入中生成安全且合理的规划策略。驾驶世界模型通过预测驾驶场景的未来演变，在学习丰富表征方面展现出巨大潜力。然而，现有的驾驶世界模型主要关注视觉场景表征，而运动表征并未被显式设计为可供规划器共享与继承，导致视觉场景生成优化与精确运动规划需求之间存在割裂。我们提出了WorldDrive，这是一个通过统一视觉和运动表征来耦合场景生成与实时规划的整体框架。我们首先引入了一种轨迹感知的驾驶世界模型，该模型以轨迹词汇为条件，强制视觉动态与运动意图之间的一致性，从而能够根据特定轨迹生成多样化且合理的未来场景。我们将视觉和运动编码器迁移到下游的多模态规划器，确保驾驶策略在场景生成预优化的成熟表征上运行。运动表征、视觉表征与自车状态之间的简单交互即可生成高质量的多模态轨迹。此外，为了利用世界模型的预见性，我们提出了一个未来感知奖励器，通过从冻结的世界模型中提取未来潜在表征，实时评估并选择最优轨迹。在NAVSIM、NAVSIM-v2和nuScenes基准测试上的广泛实验表明，WorldDrive在纯视觉方法中实现了领先的规划性能，同时保持了高保真的动作受控视频生成能力，为统一视觉和运动表征以实现鲁棒自动驾驶提供了有力证据。</td>
      <td style="width: 20%; vertical-align: top;">该论文针对现有自动驾驶世界模型在视觉生成与运动规划之间的表征割裂问题，提出了WorldDrive框架。通过统一视觉和运动表征，该方法不仅实现了受控的未来场景生成，还利用提取的未来潜在表征来优化实时轨迹规划。实验证明，该方法在保持高质量视频生成的同时，显著提升了端到端自动驾驶的规划性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>154. PerlAD: Towards Enhanced Closed-loop End-to-end Autonomous Driving with Pseudo-simulation-based Reinforcement Learning</strong><br><span>Yinfeng Gao, Qichao Zhang, Deqing Liu, Zhongpu Xia, Guang Li, Kun Ma, Guang Chen, Hangjun Ye, Long Chen, Da-Wei Ding, Dongbin Zhao</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-03-16</div><div>2026-03-16</div><div><a href="http://arxiv.org/abs/2603.14908v1">2603.14908v1</a> / <a href="https://arxiv.org/pdf/2603.14908v1">PDF</a></div><div>cs.RO, cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">world model, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>基于模仿学习（IL）的端到端自动驾驶策略由于开环训练目标不足与实际驾驶需求之间的不匹配，在闭环执行中往往表现不佳。虽然强化学习（RL）通过奖励信号直接优化驾驶目标提供了一种解决方案，但基于渲染的训练环境存在渲染偏差，且因计算成本高而效率低下。为了克服这些挑战，我们提出了一种名为 PerlAD 的新型基于伪仿真的闭环端到端自动驾驶 RL 方法。PerlAD 基于离线数据集构建了一个在向量空间运行的伪仿真环境，实现了高效、免渲染的试错训练。为了弥合静态数据集与动态闭环环境之间的差距，PerlAD 引入了一个预测世界模型，能够根据自动驾驶车辆的计划生成响应式代理轨迹。此外，为了促进高效规划，PerlAD 利用了一种分层解耦规划器，将用于横向路径生成的 IL 与用于纵向速度优化的 RL 相结合。全面的实验结果表明，PerlAD 在 Bench2Drive 基准测试中实现了最先进的性能，在无需昂贵的在线交互的情况下，其驾驶得分超过了之前的端到端 RL 方法 10.29%。在 DOS 基准测试上的额外评估进一步证实了其在处理安全关键遮挡场景时的可靠性。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶中模仿学习的闭环偏差和渲染驱动强化学习的计算成本问题，本文提出了 PerlAD 方法。该方法通过在向量空间中构建伪仿真环境并结合预测世界模型与分层解耦规划器，实现了高效的闭环训练。实验表明，PerlAD 在保持高性能的同时显著提升了自动驾驶系统在复杂和安全关键场景下的可靠性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>155. AutoMoT: A Unified Vision-Language-Action Model with Asynchronous Mixture-of-Transformers for End-to-End Autonomous Driving</strong><br><span>Wenhui Huang, Songyan Zhang, Qihang Huang, Zhidong Wang, Zhiqi Mao, Collister Chua, Zhan Chen, Long Chen, Chen Lv</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-03-16</div><div>2026-03-18</div><div><a href="http://arxiv.org/abs/2603.14851v2">2603.14851v2</a> / <a href="https://arxiv.org/pdf/2603.14851v2">PDF</a></div><div>cs.CV, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>将视觉语言模型（VLM）整合到端到端（E2E）自动驾驶（AD）系统中在提升场景理解能力方面展现出了前景。然而，现有的整合策略存在若干局限性：它们要么难以解决推理空间与动作空间之间的分布不匹配问题，要么未能充分利用预训练 VLM 的通用推理能力，要么在生成动作策略时产生大量的推理延迟，从而降低了驾驶性能。为了应对这些挑战，我们在本工作中提出了 AutoMoT，这是一个将推理和动作生成统一在单一视觉-语言-动作（VLA）模型中的端到端自动驾驶框架。我们的方法利用了具有联合注意力共享的混合 Transformer（MoT）架构，通过在不同任务频率下进行异步执行，在保留预训练 VLM 通用推理能力的同时，实现了高效的快慢推理。在开环和闭环设置下的多项基准测试表明，AutoMoT 达到了与最先进方法相媲美的性能。我们进一步探讨了预训练 VLM 在自动驾驶中的功能边界，研究了何时需要针对自动驾驶进行微调。结果表明，预训练 VLM 仅通过语义提示即可实现具有竞争力的多任务场景理解性能，而微调对于决策和轨迹规划等动作级任务仍然至关重要。</td>
      <td style="width: 20%; vertical-align: top;">针对现有自动驾驶模型中推理与动作生成脱节、效率低下等问题，本文提出了 AutoMoT 统一视觉-语言-动作模型。该方法采用异步混合 Transformer 架构，在保持预训练 VLM 推理能力的同时实现了高效的快慢推理。实验验证了该模型在场景理解和复杂驾驶任务中的竞争力，并明确了预训练模型在不同自动驾驶任务中是否需要微调的功能边界。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>156. WorldVLM: Combining World Model Forecasting and Vision-Language Reasoning</strong><br><span>Stefan Englmeier, Katharina Winter, Fabian B. Flohr</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-03-15</div><div>2026-03-17</div><div><a href="http://arxiv.org/abs/2603.14497v2">2603.14497v2</a> / <a href="https://arxiv.org/pdf/2603.14497v2">PDF</a></div><div>cs.CV, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM, world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>自动驾驶系统依赖于能够对高层场景上下文进行推理并准确预测周围环境动态的模型。视觉语言模型（VLMs）作为决策和场景理解的有力工具近期备受关注，并在上下文推理方面表现出强大的能力。然而，其有限的空间理解能力限制了它们作为端到端驾驶模型的有效性。世界模型（WMs）将环境动态内化以预测未来场景的演变。作为自我运动预测器和自动驾驶的基础模型，它们近期被探索为解决该领域关键挑战的一个有前景的方向，特别是在保持动态预测的同时增强泛化能力。为了利用基于上下文的决策和预测的互补优势，我们提出了WorldVLM：一种统一了VLM和WM的混合架构。在我们的设计中，高层VLM生成行为指令来引导驾驶WM，从而实现可解释且具有上下文意识的动作。我们评估了条件化策略，并提供了对混合设计挑战的见解。</td>
      <td style="width: 20%; vertical-align: top;">针对视觉语言模型在自动驾驶中空间理解能力不足的问题，本文提出了WorldVLM混合架构。该模型通过结合VLM的高层上下文决策能力与世界模型的未来场景预测能力，实现了更具解释性和环境感知力的自动驾驶决策。研究探讨了多种条件化策略，并分析了此类混合架构的设计难点。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>157. Fine-tuning is Not Enough: A Parallel Framework for Collaborative Imitation and Reinforcement Learning in End-to-end Autonomous Driving</strong><br><span>Zhexi Lian, Haoran Wang, Xuerun Yan, Weimeng Lin, Xianhong Zhang, Yongyu Chen, Jia Hu</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-03-14</div><div>2026-04-10</div><div><a href="http://arxiv.org/abs/2603.13842v3">2603.13842v3</a> / <a href="https://arxiv.org/pdf/2603.13842v3">PDF</a></div><div>cs.RO, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶通常基于模仿学习（IL），但其性能受限于人类演示数据的质量。为了克服这一局限，现有方法常采用顺序微调的方式引入强化学习（RL）。然而，这种范式仍非最优：顺序的RL微调可能会导致策略漂移，并因过度依赖预训练的IL策略而遭遇性能瓶颈。针对这些问题，我们提出了PaIR-Drive，这是一个用于端到端自动驾驶的协作式模仿与强化学习并行框架。在训练阶段，PaIR-Drive将IL和RL拆分为两个具有无冲突训练目标的并行分支，实现了完全协同的优化，且应用新IL策略时无需重新训练RL。在推理阶段，RL利用IL策略进一步优化最终规划，从而实现超越IL先验知识的性能。此外，我们在RL分支中引入了一种树状轨迹神经采样器，用于优化分组相对策略（GRPO），从而增强了探索能力。在NAVSIMv1和v2基准测试上的广泛分析表明，PaIR-Drive在Transfuser和DiffusionDrive等IL基线基础上，达到了91.2 PDMS和87.9 EPDMS的竞争性表现。PaIR-Drive始终优于现有的RL微调方法，甚至能够纠正人类专家的次优行为。定性结果进一步证实，PaIR-Drive能够有效地探索并生成高质量的轨迹。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶中模仿学习性能受限于人工演示及传统顺序微调导致的策略漂移问题，本文提出了PaIR-Drive并行框架。该方法将模仿学习与强化学习拆分为协作分支进行优化，并引入树状轨迹神经采样器增强探索能力。实验证明，该框架在保持竞争力的同时，能有效超越预训练策略的性能上限并纠正人工驾驶中的次优行为。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>158. FlowAD: Ego-Scene Interactive Modeling for Autonomous Driving</strong><br><span>Mingzhe Guo, Yixiang Yang, Chuanrong Han, Rufeng Zhang, Shirui Li, Ji Wan, Zhipeng Zhang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-03-11</div><div>2026-03-11</div><div><a href="http://arxiv.org/abs/2603.13399v1">2603.13399v1</a> / <a href="https://arxiv.org/pdf/2603.13399v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>高效的环境建模是自动驾驶的基础，支撑着从感知到规划的各项任务。然而，当前的范式往往未能充分考虑自身运动对观测的反馈，导致对驾驶过程的理解不完整，进而限制了规划能力。为了解决这一问题，我们引入了一种新颖的自我-场景交互建模范式。受人类识别机制的启发，该范式将自我-场景交互表示为相对于自动驾驶车辆的场景流。这一概念化过程允许在特征学习模式中对自我运动反馈进行建模，从而有效地利用现有的日志回放数据集，而非依赖场景模拟。我们专门提出了 FlowAD，这是一个用于自动驾驶的通用流基框架。在该框架中，自我引导的场景划分首先构建基础流单元以量化场景流。车辆的前进方向和转向速度直接决定了划分方式，从而反映了车辆自身的运动。随后，基于流单元进行空间和时间上的流预测，以建模场景流的动态，包括空间位移和时间变化。最终的任务感知增强策略利用所学习的时空流动态，通过对象和区域层面的策略使多种任务受益。我们还提出了一种新的“正确规划前帧数”（FCP）指标来评估场景理解能力。在开环和闭环评估中的实验证明了 FlowAD 在感知、端到端规划和视觉语言模型（VLM）分析方面的通用性和有效性。值得注意的是，FlowAD 在 nuScenes 数据集上将碰撞率降低了 19%，FCP 指标提升了 1.39 帧（60%），并在 Bench2Drive 上取得了 51.77 分的驾驶成绩，证明了其优越性。</td>
      <td style="width: 20%; vertical-align: top;">针对现有自动驾驶建模忽略车辆自身运动反馈的问题，本文提出了 FlowAD 范式，通过将交互建模为相对于自车的场景流来强化理解。该方法利用自车运动引导的场景划分及预测时空流动态，提升了感知、规划及分析任务的性能，并在 nuScenes 和 Bench2Drive 基准测试中展现出显著优势。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>159. Open-World Motion Forecasting</strong><br><span>Nicolas Schischka, Nikhil Gosala, B Ravi Kiran, Senthil Yogamani, Abhinav Valada</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-03-10</div><div>2026-03-16</div><div><a href="http://arxiv.org/abs/2603.09420v2">2603.09420v2</a> / <a href="https://arxiv.org/pdf/2603.09420v2">PDF</a></div><div>cs.CV, cs.AI, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>运动预测旨在预测场景中动态主体的未来轨迹，使自动驾驶车辆能够有效地对场景演变进行推理。现有方法在封闭世界环境下运行，假设对象类别固定且具备高质量的感知能力。因此，它们在感知不完善且对象类别随时间演变的现实世界设置中表现不佳。本研究通过引入“开放世界运动预测”来弥补这一根本差距，这是一种新的设置，其中新对象类别随时间顺序引入，且直接从摄像机图像估计未来对象轨迹。我们通过提出首个端到端类别增量运动预测框架来解决此设置，旨在缓解灾难性遗忘，同时学习预测新引入的类别。当引入新类别时，我们的框架采用伪标签策略，首先为所有已知类别生成运动预测伪标签，然后由视觉-语言模型进行处理以过滤不一致和过度自信的预测。同时，我们的方法通过使用一种利用查询特征方差来采样具有信息丰富运动模式的先前序列的创新重放采样策略，进一步缓解了灾难性遗忘。在 nuScenes 和 Argoverse 2 数据集上的广泛评估表明，我们的方法成功抵御了灾难性遗忘，在保持对先前学习类别的性能的同时，提高了对新类别的适应性。此外，我们证明了该方法支持到现实世界驾驶的零样本迁移，并自然扩展到端到端类别增量规划，实现了完整自动驾驶系统的持续适应。</td>
      <td style="width: 20%; vertical-align: top;">本文针对现有运动预测方法难以应对现实世界中类别演变和感知缺陷的问题，提出了“开放世界运动预测”新设置。作者设计了一个端到端类别增量框架，结合伪标签过滤和基于查询特征方差的重放采样策略，有效克服了灾难性遗忘并提升了对新类别的适应能力。该方法不仅在基准数据集上表现出色，还支持零样本迁移及自动驾驶系统的持续增量更新。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>160. NaviDriveVLM: Decoupling High-Level Reasoning and Motion Planning for Autonomous Driving</strong><br><span>Ximeng Tao, Pardis Taghavi, Dimitar Filev, Reza Langari, Gaurav Pandey</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-03-09</div><div>2026-03-09</div><div><a href="http://arxiv.org/abs/2603.07901v1">2603.07901v1</a> / <a href="https://arxiv.org/pdf/2603.07901v1">PDF</a></div><div>cs.RO, cs.LG</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉语言模型（VLM）通过联合建模视觉观测、驾驶环境和基于语言的推理，已成为端到端自动驾驶（AD）的一个有前途的方向。然而，现有的基于VLM的系统在高层推理和运动规划之间面临权衡：大模型提供强大的语义理解能力但难以适应精确控制，而小VLM模型虽然可以高效微调，但通常表现出较弱的推理能力。我们提出了NaviDriveVLM，这是一个解耦框架，利用大规模的“导航器”和轻量级可训练的“驾驶员”将推理与动作生成分离开来。这种设计保留了推理能力，降低了训练成本，并为下游规划提供了显式且可解释的中间表示。在nuScenes基准测试上的实验表明，NaviDriveVLM在端到端运动规划方面优于大型VLM基准模型。</td>
      <td style="width: 20%; vertical-align: top;">针对现有端到端自动驾驶模型在高层推理能力与运动规划精确度之间的权衡问题，本研究提出了NaviDriveVLM框架，通过将大规模推理模块与轻量级运动规划模块解耦，实现了高效的动作生成。该方法不仅降低了训练成本，还提供了更具可解释性的中间表示，并在nuScenes基准测试中展现出优于大模型基线的性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>161. BEVLM: Distilling Semantic Knowledge from LLMs into Bird&#x27;s-Eye View Representations</strong><br><span>Thomas Monninger, Shaoyuan Xie, Qi Alfred Chen, Sihao Ding</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-03-06</div><div>2026-03-06</div><div><a href="http://arxiv.org/abs/2603.06576v1">2603.06576v1</a> / <a href="https://arxiv.org/pdf/2603.06576v1">PDF</a></div><div>cs.CV, cs.AI, cs.LG, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>将大型语言模型（LLMs）集成到自动驾驶中，因其强大的推理和语义理解能力而备受关注，这对处理复杂决策和长尾场景至关重要。然而，现有方法通常将来自多视图和多帧图像的标记独立输入到LLM中，导致计算冗余和空间一致性受限。这种视觉处理的分离阻碍了精确的3D空间推理，且无法在不同视图间保持几何一致性。另一方面，从几何标注任务（如目标检测）中学习到的鸟瞰图（BEV）表示虽然提供了空间结构，但缺乏基础视觉编码器的语义丰富性。为了弥合这一差距，我们提出了BEVLM框架，将空间一致且经过语义蒸馏的BEV表示与LLM连接起来。通过大量实验，我们证明了BEVLM利用BEV特征作为统一输入，使LLM能够在跨视图驾驶场景中进行更有效的推理，准确率提高了46%。此外，通过将LLM的语义知识蒸馏到BEV表示中，BEVLM在安全关键场景下的闭环端到端驾驶性能显著提升了29%。</td>
      <td style="width: 20%; vertical-align: top;">本文针对现有自动驾驶模型在处理多视图数据时空间一致性不足且缺乏语义深度的问题，提出了BEVLM框架。该方法将经过语义蒸馏的鸟瞰图（BEV）表示与大语言模型结合，通过统一的BEV特征输入，显著增强了模型在复杂场景下的推理能力与端到端驾驶安全性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>162. TADPO: Reinforcement Learning Goes Off-road</strong><br><span>Zhouchonghao Wu, Raymond Song, Vedant Mundheda, Luis E. Navarro-Serment, Christof Schoenborn, Jeff Schneider</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-03-06</div><div>2026-03-06</div><div><a href="http://arxiv.org/abs/2603.05995v1">2603.05995v1</a> / <a href="https://arxiv.org/pdf/2603.05995v1">PDF</a></div><div>cs.RO, cs.AI, cs.LG</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>越野自动驾驶在导航未经地图标注、动态多变且不确定的地形时面临严峻挑战，这要求系统具备高效的长程规划能力与自适应控制能力。强化学习（RL）通过从交互中直接学习控制策略提供了一种有前景的解决方案，但由于越野驾驶属于长程任务且奖励信号稀疏，标准强化学习方法难以直接应用。本文介绍了 TADPO，这是一种扩展了近端策略优化（PPO）的新型策略梯度公式，通过利用离线轨迹进行教师指导，并结合在线轨迹进行学生探索。基于此，我们开发了一种基于视觉的端到端越野驾驶强化学习系统，能够在大坡度和多障碍地形中实现高速行驶。我们在仿真环境中验证了该方法的性能，并实现了在全尺寸越野车上的零样本仿真到实机（sim-to-real）迁移。据我们所知，这是首次在全尺寸越野平台上部署基于强化学习的驾驶策略。</td>
      <td style="width: 20%; vertical-align: top;">针对越野驾驶长程任务中奖励稀疏和环境复杂的问题，本文提出了 TADPO 策略梯度方法，结合离线教师指导与在线学生探索以提升学习效率。该方法构建了一个端到端视觉强化学习系统，成功实现了全尺寸越野车辆在复杂地形下的高速驾驶及零样本实机迁移。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>163. Risk-Aware World Model Predictive Control for Generalizable End-to-End Autonomous Driving</strong><br><span>Jiangxin Sun, Feng Xue, Teng Long, Chang Liu, Jian-Fang Hu, Wei-Shi Zheng, Nicu Sebe</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-02-26</div><div>2026-02-26</div><div><a href="http://arxiv.org/abs/2602.23259v1">2602.23259v1</a> / <a href="https://arxiv.org/pdf/2602.23259v1">PDF</a></div><div>cs.CV, cs.AI, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">world model, distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>随着模仿学习（IL）和大规模驾驶数据集的发展，端到端自动驾驶（E2E-AD）近年来取得了巨大进步。目前，基于IL的方法已成为主流范式：模型依赖专家提供的标准驾驶行为，并通过最小化自身行为与专家行为之间的差异进行学习。然而，这种“仅模仿专家”的目标限制了泛化能力：当遇到专家演示分布之外的罕见或长尾场景时，模型由于缺乏先验经验往往会做出不安全的决策。这提出了一个根本性问题：端到端自动驾驶系统能否在没有专家行为监督的情况下做出可靠决策？为此，我们提出了一个名为“风险感知世界模型预测控制”（RaWMPC）的统一框架，旨在通过鲁棒控制解决这一泛化困境，且不依赖专家演示。在实践中，RaWMPC利用世界模型预测多种候选动作的后果，并通过显式的风险评估选择低风险动作。为了使世界模型具备预测危险驾驶行为后果的能力，我们设计了一种风险感知交互策略，系统地让世界模型接触危险行为，从而使灾难性后果变得可预测并可避免。此外，为了在测试时生成低风险候选动作，我们引入了一种自我评估蒸馏方法，将风险规避能力从训练好的世界模型蒸馏到一个生成式动作建议网络中，而无需任何专家演示。大量实验表明，RaWMPC在分布内和分布外场景下均优于最先进的方法，同时提供了卓越的决策可解释性。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶模型在长尾场景中泛化能力不足的问题，本文提出了一种基于世界模型预测控制的RaWMPC框架。该方法通过引入风险感知交互策略和自我评估蒸馏机制，实现了在无需专家演示的情况下进行鲁棒的风险评估与动作决策。实验结果显示，该方法在提升决策安全性的同时，增强了模型在复杂场景下的泛化能力和可解释性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>164. Unleashing the Potential of Diffusion Models for End-to-End Autonomous Driving</strong><br><span>Yinan Zheng, Tianyi Tan, Bin Huang, Enguang Liu, Ruiming Liang, Jianlin Zhang, Jianwei Cui, Guang Chen, Kun Ma, Hangjun Ye, Long Chen, Ya-Qin Zhang, Xianyuan Zhan, Jingjing Liu</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-02-26</div><div>2026-02-26</div><div><a href="http://arxiv.org/abs/2602.22801v1">2602.22801v1</a> / <a href="https://arxiv.org/pdf/2602.22801v1">PDF</a></div><div>cs.RO, cs.AI, cs.LG</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>扩散模型已成为机器人决策任务的热门选择，最近也被考虑用于解决自动驾驶任务。然而，它们在自动驾驶中的应用和评估仍局限于仿真或实验室环境。扩散模型在大型、复杂的现实世界场景（如端到端自动驾驶，E2E AD）中的全部潜力尚未得到充分探索。本研究基于海量的实车数据和道路测试，进行了系统且大规模的调查，旨在释放扩散模型作为 E2E AD 规划器的潜力。通过全面且严格控制的研究，我们确定了对 E2E 规划性能有显著影响的关键洞察，涵盖了扩散损失空间、轨迹表示和数据扩展。此外，我们还提供了一种有效的强化学习后训练策略，以进一步增强所学习规划器的安全性。由此产生的基于扩散的学习框架“超扩散规划器”（HDP）已部署在实车平台上，并在 6 种城市驾驶场景和 200 公里的真实世界测试中进行了评估，实现了比基准模型高出 10 倍的性能提升。我们的工作表明，当经过精心设计和训练时，扩散模型可以作为复杂真实世界自动驾驶任务中有效且可扩展的 E2E AD 规划器。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶中扩散模型应用不足的问题，本研究通过大规模真实数据和严谨实验，分析了影响规划性能的关键因素并提出了超扩散规划器（HDP）。该方法引入了强化学习后训练策略以提升安全性，并在实车测试中实现了显著的性能提升，验证了扩散模型在复杂驾驶任务中的有效性和可扩展性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>165. MindDriver: Introducing Progressive Multimodal Reasoning for Autonomous Driving</strong><br><span>Lingjun Zhang, Yujian Yuan, Changjie Wu, Xinyuan Chang, Xin Cai, Shuang Zeng, Linzhe Shi, Sijin Wang, Hang Zhang, Mu Xu</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-02-25</div><div>2026-02-25</div><div><a href="http://arxiv.org/abs/2602.21952v1">2602.21952v1</a> / <a href="https://arxiv.org/pdf/2602.21952v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">VLM, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉语言模型（VLM）展现出强大的推理能力，在端到端自动驾驶系统中显示出应用前景。思维链（CoT）作为VLM广泛使用的推理策略，正面临严峻挑战。现有的文本思维链在文本语义空间与轨迹物理空间之间存在巨大鸿沟。尽管最近的方法利用未来图像代替文本作为CoT过程，但缺乏明确的规划导向目标引导来生成场景演化准确的图像。为了解决这些问题，我们创新性地提出了MindDriver，这是一个渐进式多模态推理框架，使VLM能够模仿人类的渐进式思维进行自动驾驶。MindDriver包含语义理解、语义到物理空间的想象以及物理空间的轨迹规划。为了在MindDriver中实现对齐的推理过程，我们开发了一个反馈引导的自动数据标注流水线，以生成对齐的多模态推理训练数据。此外，我们开发了一种渐进式强化微调方法，通过基于渐进式高层奖励的学习来优化对齐效果。MindDriver在nuScenes开环评估和Bench2Drive闭环评估中均表现出优越的性能。</td>
      <td style="width: 20%; vertical-align: top;">针对现有端到端自动驾驶中思维链缺乏物理空间对齐的问题，本文提出了MindDriver渐进式多模态推理框架。该方法通过引入语义到物理空间的想象及渐进式强化微调，实现了更准确的场景预测与轨迹规划。实验证明，该框架在开环和闭环自动驾驶评估中均取得了优异表现。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>166. Efficient and Explainable End-to-End Autonomous Driving via Masked Vision-Language-Action Diffusion</strong><br><span>Jiaru Zhang, Manav Gagvani, Can Cui, Juntong Peng, Ruqi Zhang, Ziran Wang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-02-24</div><div>2026-02-24</div><div><a href="http://arxiv.org/abs/2602.20577v1">2602.20577v1</a> / <a href="https://arxiv.org/pdf/2602.20577v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>大型语言模型（LLMs）和视觉语言模型（VLMs）已成为端到端自动驾驶的有前途的候选方案。然而，这些模型通常面临推理延迟、动作精度和可解释性方面的挑战。现有的自回归方法在逐个标记生成方面速度缓慢，而之前的基于扩散的规划器往往依赖于冗长且通用的语言标记，缺乏明确的几何结构。在本文中，我们提出了用于自动驾驶的掩码视觉-语言-动作扩散模型（MVLAD-AD），这是一个旨在通过掩码视觉-语言-动作扩散模型弥合高效规划与语义可解释性之间差距的新型框架。与强行将动作纳入语言空间的方法不同，我们引入了一种离散动作标记化策略，利用真实驾驶分布构建了运动学可行航点的紧凑码本。此外，我们提出了几何感知嵌入学习，以确保潜在空间中的嵌入近似物理几何度量。最后，引入了一种动作优先解码策略来优化轨迹生成。在 nuScenes 及其派生基准上的广泛实验表明，MVLAD-AD 在规划精度上实现了卓越的效率并优于最先进的自回归和扩散基线，同时提供了高保真且可解释的推理能力。</td>
      <td style="width: 20%; vertical-align: top;">针对现有自动驾驶模型推理延迟高和可解释性不足的问题，本文提出了 MVLAD-AD 框架。该方法通过离散动作标记化和几何感知嵌入学习，在实现高效轨迹规划的同时，提升了动作的精确度和推理的可解释性。实验结果验证了该模型在规划精度和效率上均优于主流的自回归和扩散基准方法。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>167. The Five Ws of Multi-Agent Communication: Who Talks to Whom, When, What, and Why -- A Survey from MARL to Emergent Language and LLMs</strong><br><span>Jingdi Chen, Hanqing Yang, Zongjun Liu, Carlee Joe-Wong</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-02-12</div><div>2026-02-12</div><div><a href="http://arxiv.org/abs/2602.11583v1">2602.11583v1</a> / <a href="https://arxiv.org/pdf/2602.11583v1">PDF</a></div><div>cs.AI, cs.LG</div></td>
      <td style="width: 10%; vertical-align: top;">distillation, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>多智能体序贯决策驱动着从自动驾驶、机器人技术到协作式AI助手等诸多现实世界系统。在动态、部分可观测的环境中，通信往往是降低不确定性并实现协作的关键。本综述通过五个“W”来审视多智能体通信（MA-Comm）：谁与谁通信、通信的内容是什么、何时进行通信以及为何通信是有益的。这种框架提供了一种简洁的方式来连接不同研究领域间的思想。我们梳理了通信方法在三个主要范式中的演变。在多智能体强化学习（MARL）中，早期方法使用手工设计或隐式协议，随后转向针对奖励和控制进行优化的端到端学习通信。虽然取得了一定成功，但这些协议通常是特定于任务的且难以解释，这推动了新兴语言（EL）的研究，旨在使智能体通过交互发展出更具结构性或符号化的通信。然而，EL方法在基础性、泛化性和可扩展性方面仍面临挑战，这也促使近期人们开始关注大语言模型（LLM），它们为开放式环境下的推理、规划和协作引入了自然语言先验。在MARL、EL和基于LLM的系统之间，我们强调了不同的选择如何塑造通信设计、主要的权衡点在哪里以及哪些问题尚未解决。我们提炼了实用的设计模式和亟待解决的挑战，以支持未来结合学习、语言和控制的混合系统，从而实现可扩展且可解释的多智能体协作。</td>
      <td style="width: 20%; vertical-align: top;">该综述系统地分析了多智能体通信（MA-Comm）在多智能体强化学习、新兴语言及大语言模型三个范式下的演变与应用。文章通过“五个W”分析框架，探讨了通信设计的核心决策、权衡点及主要挑战，并为构建可扩展且可解释的协作系统提供了设计模式建议。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>168. ResWorld: Temporal Residual World Model for End-to-End Autonomous Driving</strong><br><span>Jinqing Zhang, Zehua Fu, Zelin Xu, Wenying Dai, Qingjie Liu, Yunhong Wang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-02-11</div><div>2026-02-11</div><div><a href="http://arxiv.org/abs/2602.10884v1">2602.10884v1</a> / <a href="https://arxiv.org/pdf/2602.10884v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>世界模型在驾驶场景中的综合理解能力显著提高了端到端自动驾驶框架的规划精度。然而，对静态区域的冗余建模以及与轨迹之间缺乏深度交互，阻碍了世界模型发挥其全部效能。本文提出了时间残差世界模型（TR-World），旨在专注于动态目标建模。通过计算场景表示的时间残差，可以在不依赖检测和跟踪的情况下提取动态目标信息。TR-World 仅以时间残差作为输入，从而更精确地预测动态目标的未来空间分布。通过将该预测与当前 BEV 特征中包含的静态物体信息相结合，可以获得准确的未来 BEV 特征。此外，我们提出了未来引导轨迹细化（FGTR）模块，用于在先验轨迹（由当前场景表示预测）与未来 BEV 特征之间进行交互。该模块不仅能够利用未来路况来细化轨迹，还为未来 BEV 特征提供了稀疏的时空监督，以防止世界模型坍塌。在 nuScenes 和 NAVSIM 数据集上的综合实验表明，我们的方法（ResWorld）实现了最先进的规划性能。代码已开源。</td>
      <td style="width: 20%; vertical-align: top;">针对现有自动驾驶世界模型在动态建模上的冗余及与轨迹交互不足的问题，本文提出了 ResWorld 方法。该方法通过时间残差建模动态对象，并引入未来引导轨迹细化（FGTR）模块实现时空监督，显著提升了端到端自动驾驶的规划准确性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>169. Found-RL: foundation model-enhanced reinforcement learning for autonomous driving</strong><br><span>Yansong Qu, Zihao Sheng, Zilin Huang, Jiancong Chen, Yuhao Luo, Tianyi Wang, Yiheng Feng, Samuel Labi, Sikai Chen</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-02-11</div><div>2026-02-11</div><div><a href="http://arxiv.org/abs/2602.10458v1">2602.10458v1</a> / <a href="https://arxiv.org/pdf/2602.10458v1">PDF</a></div><div>cs.AI, cs.LG</div></td>
      <td style="width: 10%; vertical-align: top;">VLM, distillation, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>强化学习（RL）已成为端到端自动驾驶（AD）的主流范式。然而，RL 在复杂场景中存在样本效率低下和语义可解释性不足的问题。基础模型，特别是视觉语言模型（VLM），通过提供丰富的上下文感知知识可以缓解这一问题，但它们的高推理延迟阻碍了在高频 RL 训练循环中的部署。为了弥补这一差距，我们提出了 Found-RL，这是一个旨在利用基础模型高效增强自动驾驶 RL 的平台。其核心创新在于异步批量推理框架，它将繁重的 VLM 推理与仿真循环解耦，有效解决了延迟瓶颈以支持实时学习。我们引入了多种监督机制：价值边界正则化（VMR）和优势加权动作引导（AWAG），以有效地将专家级的 VLM 动作建议提取到 RL 策略中。此外，我们采用高吞吐量的 CLIP 进行稠密奖励塑造。我们通过条件对比动作对齐解决了 CLIP 的动态盲点问题，该方法将提示词条件化为离散的速度/命令，并从上下文特定的动作锚点评分中产生归一化的基于边界的奖励。Found-RL 提供了一个用于微调 VLM 集成的端到端流水线，并表明轻量级 RL 模型可以在维持实时推理（约 500 FPS）的同时，达到与十亿参数规模 VLM 相媲美的性能。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶强化学习中样本效率低和推理延迟高的问题，本文提出了 Found-RL 框架。该研究通过引入异步批量推理、新型奖励塑造及策略引导机制，成功将基础模型的先验知识蒸馏至轻量级 RL 模型中。实验表明，该方法在保持高实时推理性能的同时，实现了接近大型视觉语言模型的驾驶表现。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>170. DriveWorld-VLA: Unified Latent-Space World Modeling with Vision-Language-Action for Autonomous Driving</strong><br><span>Feiyang jia, Lin Liu, Ziying Song, Caiyan Jia, Hangjun Ye, Xiaoshuai Hao, Long Chen</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-02-06</div><div>2026-02-06</div><div><a href="http://arxiv.org/abs/2602.06521v1">2602.06521v1</a> / <a href="https://arxiv.org/pdf/2602.06521v1">PDF</a></div><div>cs.CV, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端（E2E）自动驾驶近年来在整合视觉-语言-动作（VLA）与世界模型以提升决策能力和前瞻性想象力方面备受关注。然而，现有方法由于潜在状态共享不足，无法在单一架构内有效统一未来场景演变与动作规划，限制了视觉想象力对动作决策的影响。为解决这一局限，我们提出了 DriveWorld-VLA，这是一个在潜在空间内统一世界建模与规划的新颖框架。通过在表征层面深度整合 VLA 与世界模型，使 VLA 规划器能够直接从整体场景演变建模中获益，并减少对密集标注监督的依赖。此外，DriveWorld-VLA 将世界模型的潜在状态作为 VLA 规划器的核心决策状态，帮助规划器评估候选动作如何影响未来场景演变。通过在潜在空间内完整执行世界建模，DriveWorld-VLA 支持特征层面的、可控的动作条件化想象，避免了昂贵的像素级演化。广泛的开环和闭环评估验证了 DriveWorld-VLA 的有效性，其在 NAVSIMv1 上达到 91.3 PDMS，在 NAVSIMv2 上达到 86.8 EPDMS，在 nuScenes 上达到 0.16 的 3 秒平均碰撞率，实现了最先进的性能。</td>
      <td style="width: 20%; vertical-align: top;">针对现有自动驾驶方法中世界建模与动作规划整合不足的问题，论文提出了 DriveWorld-VLA 框架，在潜在空间内实现了视觉-语言-动作与世界模型的深度融合。该方法利用世界模型的潜在状态增强规划器的决策能力，并支持高效的可控动作预测。实验结果表明，该模型在多个自动驾驶基准测试中均达到了最优性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>171. AppleVLM: End-to-end Autonomous Driving with Advanced Perception and Planning-Enhanced Vision-Language Models</strong><br><span>Yuxuan Han, Kunyuan Wu, Qianyi Shao, Renxiang Xiao, Zilu Wang, Cansen Jiang, Yi Xiao, Liang Hu, Yunjiang Lou</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-02-04</div><div>2026-02-04</div><div><a href="http://arxiv.org/abs/2602.04256v1">2602.04256v1</a> / <a href="https://arxiv.org/pdf/2602.04256v1">PDF</a></div><div>cs.RO, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶已成为一种将感知、决策和控制集成在统一学习框架中的有前景的范式。最近，视觉语言模型（VLM）因其在增强端到端驾驶模型在多样化和未知场景下的鲁棒性和泛化能力方面的潜力而备受关注。然而，现有的基于VLM的方法仍面临车道感知不佳、语言理解偏差以及处理边缘情况困难等挑战。为了解决这些问题，我们提出了AppleVLM，这是一种用于稳健端到端驾驶的增强型感知与规划VLM模型。AppleVLM引入了一种新颖的视觉编码器和规划策略编码器来提升感知与决策能力。首先，视觉编码器利用可变形Transformer机制融合来自多个时间步的多视图图像的时空信息，增强了对相机变化的鲁棒性，并促进了在不同车辆平台上的可扩展部署。其次，与传统的基于VLM的方法不同，AppleVLM引入了一种专门的规划模态，用于编码明确的鸟瞰图（BEV）空间信息，减轻了导航指令中的语言偏差。最后，通过分层思维链微调的VLM解码器将视觉、语言和规划特征进行整合，输出稳健的驾驶路点。我们在两个CARLA基准测试的闭环实验中评估了AppleVLM，实现了最先进的驾驶性能。此外，我们将AppleVLM部署在AGV平台上，并成功展示了其在复杂户外环境下的真实世界端到端自动驾驶能力。</td>
      <td style="width: 20%; vertical-align: top;">针对现有VLM自动驾驶模型在感知和规划上的不足，本文提出了AppleVLM模型。该方法通过引入时空信息融合的视觉编码器和BEV规划策略编码器，并结合分层思维链微调，显著提升了驾驶决策的鲁棒性。在CARLA模拟器和真实AGV平台上的实验证明，该方法实现了领先的端到端驾驶性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>172. Natural Language Instructions for Scene-Responsive Human-in-the-Loop Motion Planning in Autonomous Driving using Vision-Language-Action Models</strong><br><span>Angel Martinez-Sanchez, Parthib Roy, Ross Greer</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-02-04</div><div>2026-02-04</div><div><a href="http://arxiv.org/abs/2602.04184v1">2602.04184v1</a> / <a href="https://arxiv.org/pdf/2602.04184v1">PDF</a></div><div>cs.CV, cs.AI, cs.LG, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>指令导向的自动驾驶要求车辆在运动前理解乘客的语言意图以指导轨迹规划。然而，大多数现有的指令遵循规划器依赖于模拟或固定的命令词汇，限制了其在现实世界中的泛化能力。doScenes 是第一个将自由形式的指令（具备指代性）与 nuScenes 真实路况运动数据相关联的现实世界数据集，从而实现了基于指令的轨迹规划。在本文中，我们将 OpenEMMA（一个基于多模态大模型、输入前视摄像头视图和自身状态并输出10步速度-曲率轨迹的端到端驾驶框架）适配到该场景中，提出了一个基于 doScenes 的可复现指令条件基准，并研究了人类指令提示对预测驾驶行为的影响。我们将 doScenes 指令作为乘客风格的提示整合进 OpenEMMA 的视觉-语言接口，从而在生成轨迹前实现语言条件化控制。通过在849个标注场景中利用平均位移误差（ADE）进行评估，我们发现指令条件化通过防止极端基准故障显著增强了鲁棒性，使平均 ADE 降低了 98.7%。在剔除这些异常值后，指令仍能影响轨迹的对齐程度，良好的提示语可使 ADE 进一步提升多达 5.1%。基于此分析，我们讨论了对 OpenEMMA 框架而言什么样的指令是“好的”。我们发布了评估提示词和脚本，旨在为指令感知规划建立可复现的基准。</td>
      <td style="width: 20%; vertical-align: top;">本文针对自动驾驶中指令导向轨迹规划泛化能力不足的问题，利用 doScenes 数据集将自由形式的乘客指令引入 OpenEMMA 视觉-语言端到端规划框架。通过将指令作为条件输入，该方法显著减少了极端运动规划错误，并验证了高质量语言提示对于提升轨迹预测准确性的有效性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>173. HERMES: A Holistic End-to-End Risk-Aware Multimodal Embodied System with Vision-Language Models for Long-Tail Autonomous Driving</strong><br><span>Weizhe Tang, Junwei You, Jiaxi Liu, Zhaoyi Wang, Rui Gan, Zilin Huang, Feng Wei, Bin Ran</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-02-01</div><div>2026-02-01</div><div><a href="http://arxiv.org/abs/2602.00993v1">2602.00993v1</a> / <a href="https://arxiv.org/pdf/2602.00993v1">PDF</a></div><div>cs.RO, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶模型越来越多地受益于大视觉-语言模型以实现语义理解，但在长尾条件下确保安全且精确的操作仍然具有挑战性。这些挑战在长尾混合交通场景中尤为突出，自动驾驶车辆必须在复杂且不确定的条件下与包括人类驾驶车辆及弱势道路使用者在内的异构道路参与者进行交互。本文提出了HERMES，一个整体式风险感知端到端多模态驾驶框架，旨在将明确的长尾风险提示注入轨迹规划中。HERMES采用基础模型辅助的标注流水线，生成结构化的长尾场景上下文和长尾规划上下文，捕捉以危险为中心的提示以及操纵意图和安全偏好，并利用这些信号指导端到端规划。HERMES进一步引入了一个三模态驾驶模块，融合了多视角感知、历史运动线索和语义引导，确保在长尾场景下实现风险感知的精确轨迹规划。在真实世界长尾数据集上的实验表明，HERMES在长尾混合交通场景下的表现始终优于现有的端到端和基于VLM的基准模型。消融实验验证了关键组件的互补贡献。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶在长尾混合交通场景中难以处理复杂风险的问题，本文提出了HERMES框架。该框架通过引入基础模型辅助的上下文标注生成机制和三模态驾驶模块，将风险提示有效融入端到端轨迹规划过程。实验证明，该方法在提升长尾场景下的驾驶安全性和轨迹规划准确度方面优于现有主流方法。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>174. Drive-JEPA: Video JEPA Meets Multimodal Trajectory Distillation for End-to-End Driving</strong><br><span>Linhan Wang, Zichong Yang, Chen Bai, Guoxiang Zhang, Xiaotong Liu, Xiaoyin Zheng, Xiao-Xiao Long, Chang-Tien Lu, Cheng Lu</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-01-29</div><div>2026-01-29</div><div><a href="http://arxiv.org/abs/2601.22032v1">2601.22032v1</a> / <a href="https://arxiv.org/pdf/2601.22032v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">world model, distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶正越来越多地利用自监督视频预训练来学习可迁移的规划表征。然而，目前针对场景理解的视频世界模型预训练所带来的改进仍然有限。这种局限性因驾驶环境固有的模糊性而加剧：每个场景通常仅提供单一的人类轨迹，使得学习多模态行为变得困难。在这项工作中，我们提出了 Drive-JEPA，这是一个将视频联合嵌入预测架构（V-JEPA）与多模态轨迹蒸馏相结合的端到端驾驶框架。首先，我们将 V-JEPA 应用于端到端驾驶，通过在大规模驾驶视频上预训练 ViT 编码器，生成与轨迹规划对齐的预测性表征。其次，我们引入了一种以提案为中心的规划器，通过蒸馏模拟器生成的多种轨迹以及人类轨迹，并结合动量感知选择机制，以促进稳定且安全的驾驶行为。在 NAVSIM 上的评估表明，在无感知条件下，结合简单 Transformer 解码器的 V-JEPA 表征比现有方法提升了 3 个 PDMS。完整的 Drive-JEPA 框架在 v1 版本上达到 93.3 PDMS，在 v2 版本上达到 87.8 EPDMS，创下了新的技术水平。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端驾驶中场景理解能力受限及行为多模态学习困难的问题，本文提出了 Drive-JEPA 框架。该方法通过将 V-JEPA 预训练表征与多模态轨迹蒸馏规划器相结合，在 NAVSIM 基准测试中实现了性能提升，创造了新的最优结果。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>175. Generative Scenario Rollouts for End-to-End Autonomous Driving</strong><br><span>Rajeev Yasarla, Deepti Hegde, Shizhong Han, Hsin-Pai Cheng, Yunxiao Shi, Meysam Sadeghigooghari, Shweta Mahajan, Apratim Bhattacharyya, Litian Liu, Risheek Garrepalli, Thomas Svantesson, Fatih Porikli, Hong Cai</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-01-16</div><div>2026-01-16</div><div><a href="http://arxiv.org/abs/2601.11475v1">2601.11475v1</a> / <a href="https://arxiv.org/pdf/2601.11475v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉-语言-动作（VLA）模型正逐渐成为端到端自动驾驶系统中极为有效的规划模型。然而，目前的研究大多依赖于稀疏轨迹标注的模仿学习，且未能充分利用其作为生成模型的能力。我们提出了生成式场景推演（GeRo），这是一个为 VLA 模型设计的即插即用框架，通过自回归推演策略联合执行基于语言的未来交通场景规划与生成。首先，VLA 模型在规划、运动和语言任务的监督下进行训练，将自车和智能体动态编码为潜在标记，以促进文本对齐的生成。接下来，GeRo 执行语言条件的自回归生成。在给定多视角图像、场景描述和自车动作问题的情况下，它生成未来的潜在标记和文本响应以指导长时程推演。推演一致性损失利用真值或伪标签稳定预测，减轻漂移并保持文本与动作的对齐。该设计使 GeRo 能够执行时间一致、语言驱动的推演，从而支持长时程推理和多智能体规划。在 Bench2Drive 评测中，GeRo 的驾驶评分和成功率分别提升了 15.7 和 26.2。通过将强化学习与生成式推演相结合，GeRo 在闭环和开环性能上均达到了领先水平，并展现出强大的零样本鲁棒性。这些结果凸显了生成式、语言条件推理作为构建更安全、更具可解释性端到端自动驾驶系统的基础潜力。</td>
      <td style="width: 20%; vertical-align: top;">针对当前端到端自动驾驶中 VLA 模型未能充分发挥生成潜力的问题，本文提出了 GeRo 框架，通过自回归推演策略实现基于语言的未来场景预测与规划。该方法结合了推演一致性损失与强化学习，在长时程推理和多智能体场景中显著提升了驾驶性能与模型鲁棒性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>176. SGDrive: Scene-to-Goal Hierarchical World Cognition for Autonomous Driving</strong><br><span>Jingyu Li, Junjie Wu, Dongnan Hu, Xiangkai Huang, Bin Sun, Zhihui Hao, Xianpeng Lang, Xiatian Zhu, Li Zhang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-01-09</div><div>2026-01-12</div><div><a href="http://arxiv.org/abs/2601.05640v2">2601.05640v2</a> / <a href="https://arxiv.org/pdf/2601.05640v2">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>近期的端到端自动驾驶方法利用视觉语言模型（VLM）来增强复杂驾驶场景中的规划能力。然而，VLM 本质上是通用模型，缺乏对三维时空中驾驶特定推理的专业理解。当应用于自动驾驶时，这些模型难以建立结构化的时空表征，从而无法捕捉对安全轨迹规划至关重要的几何关系、场景上下文和运动模式。为了解决这些局限性，我们提出了 SGDrive，这是一个围绕驾驶特定知识层次结构显式构建 VLM 表征学习的新框架。SGDrive 基于预训练的 VLM 主干，将驾驶理解分解为模拟人类驾驶认知的“场景-智能体-目标”层次结构：驾驶员首先感知整体环境（场景上下文），然后关注安全关键的智能体及其行为，最后在执行动作前制定短期目标。这种层次化分解提供了通用 VLM 所缺乏的结构化时空表征，将多层次信息集成到紧凑而全面的格式中，用于轨迹规划。在 NAVSIM 基准测试上的大量实验表明，SGDrive 在 PDMS 和 EPDMS 上均达到了仅使用摄像头方法的最先进性能，验证了层次化知识结构化对于将通用 VLM 适配到自动驾驶领域的有效性。</td>
      <td style="width: 20%; vertical-align: top;">针对通用视觉语言模型在自动驾驶领域缺乏结构化时空理解的问题，本文提出了 SGDrive 框架。该方法通过引入“场景-智能体-目标”的层次化知识结构，将驾驶认知过程分解，有效提升了复杂场景下的轨迹规划能力。实验证明，该方法在 NAVSIM 基准测试中实现了纯视觉自动驾驶任务的最优性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>177. FLARE: Learning Future-Aware Latent Representations from Vision-Language Models for Autonomous Driving</strong><br><span>Chengen Xie, Chonghao Sima, Tianyu Li, Bin Sun, Junjie Wu, Zhihui Hao, Hongyang Li</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-01-09</div><div>2026-03-09</div><div><a href="http://arxiv.org/abs/2601.05611v2">2601.05611v2</a> / <a href="https://arxiv.org/pdf/2601.05611v2">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>尽管视觉语言模型（VLM）为端到端自动驾驶提供了丰富的世界知识，但当前方法严重依赖劳动密集型的语言标注（如视觉问答）来连接感知与控制。这种范式在离散语言标记与连续驾驶轨迹之间存在根本性的不匹配，往往导致次优的控制策略以及对预训练知识的低效利用。为了解决这些挑战，我们提出了FLARE（未来感知潜表征），这是一个在无需语言监督的情况下激活预训练VLM视觉语义能力的创新框架。我们没有采用与文本对齐的方式，而是引入了一种自监督的未来特征预测目标。该机制迫使模型直接在潜空间中预判场景动态和自车运动，从而能够从大规模无标签轨迹数据中学习稳健的驾驶表征。此外，我们将组相对策略优化（GRPO）集成到规划过程中，以提升决策质量。在NAVSIM基准测试上的广泛实验表明，FLARE达到了最先进的性能，验证了通过预测性自监督而非显式语言生成来利用VLM知识的有效性。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶中依赖语言标注的局限，该论文提出了FLARE框架，通过引入自监督的未来特征预测目标，使模型能在无语言监督下从大规模轨迹数据中学习驾驶表征。该方法利用未来状态预测和组相对策略优化，在NAVSIM基准测试中实现了最优的决策性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>178. FROST-Drive: Scalable and Efficient End-to-End Driving with a Frozen Vision Encoder</strong><br><span>Zeyu Dong, Yimin Zhu, Yu Wu, Yu Sun</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2026-01-06</div><div>2026-01-06</div><div><a href="http://arxiv.org/abs/2601.03460v1">2601.03460v1</a> / <a href="https://arxiv.org/pdf/2601.03460v1">PDF</a></div><div>cs.CV, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>自动驾驶中的端到端（E2E）模型旨在将传感器输入直接映射为控制指令，但其对新颖且复杂场景的泛化能力仍是一项关键挑战。在驾驶数据集上对视觉编码器进行全量微调的常规做法，可能会因模型过度拟合训练数据而限制其泛化能力。本研究对这种训练范式提出了质疑，并提出了FROST-Drive，这是一种旨在保留和利用视觉语言模型（VLM）预训练视觉编码器强大泛化能力的新型E2E架构。通过冻结编码器权重，我们的方法将VLM中丰富的通用世界知识直接迁移至驾驶任务中。模型架构结合了该冻结编码器、用于多模态融合的Transformer适配器以及用于生成平滑航点的GRU解码器。此外，我们引入了一种专门设计的自定义损失函数，用于直接优化评估者反馈分数（RFS），该指标优先考虑鲁棒的轨迹规划。我们在精心筛选长尾场景的大规模数据集Waymo Open E2E上进行了大量实验，结果表明我们的冻结编码器方法显著优于采用全量微调的模型。研究结果提供了有力证据，表明保留高性能VLM的广泛知识比高强度的领域特定适应，在实现鲁棒且可泛化的驾驶性能方面更为有效。这为开发能够更好地处理真实世界应用场景复杂性的视觉模型提供了新途径。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶模型在微调过程中容易过拟合训练数据的问题，本文提出了FROST-Drive方法，通过冻结预训练视觉语言模型的编码器来保留其泛化知识。该方法结合了多模态适配器和针对轨迹规划优化的损失函数，在长尾场景数据集上的表现显著优于全量微调方案，证明了利用预训练模型通用知识的有效性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>179. Dichotomous Diffusion Policy Optimization</strong><br><span>Ruiming Liang, Yinan Zheng, Kexin Zheng, Tianyi Tan, Jianxiong Li, Liyuan Mao, Zhihao Wang, Guang Chen, Hangjun Ye, Jingjing Liu, Jinqiao Wang, Xianyuan Zhan</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-12-31</div><div>2026-02-01</div><div><a href="http://arxiv.org/abs/2601.00898v2">2601.00898v2</a> / <a href="https://arxiv.org/pdf/2601.00898v2">PDF</a></div><div>cs.LG, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>基于扩散的策略因其卓越的表达能力和推理过程中的可控生成，在解决各类决策任务中日益受到欢迎。然而，使用强化学习（RL）有效训练大型扩散策略仍然具有挑战性。现有方法要么因直接最大化价值目标而导致训练不稳定，要么因依赖粗糙的高斯似然近似（需要大量极小的去噪步骤）而面临计算问题。在这项工作中，我们提出了DIPOLE（二分扩散策略改进），这是一种专为稳定且可控的扩散策略优化设计的新型强化学习算法。我们首先重新审视了强化学习中的KL正则化目标，该目标为扩散策略提取提供了理想的加权回归目标，但往往难以平衡贪婪性与稳定性。随后，我们制定了一种贪婪策略正则化方案，自然地将最优策略分解为一对稳定学习的二分策略：一个旨在最大化奖励，另一个侧重于最小化奖励。在这种设计下，推理过程中可以通过线性组合二分策略的分数来生成优化动作，从而实现对贪婪程度的灵活控制。在ExORL和OGBench的离线及离线到在线强化学习环境下的评估证明了我们方法的有效性。我们还利用DIPOLE训练了一个用于端到端自动驾驶（AD）的大型视觉-语言-动作（VLA）模型，并在大规模真实世界AD基准NAVSIM上进行了评估，突显了其在复杂真实世界应用中的潜力。</td>
      <td style="width: 20%; vertical-align: top;">针对大型扩散策略在强化学习训练中存在的不稳定和计算效率问题，本文提出了DIPOLE算法。该方法通过将最优策略分解为最大化和最小化奖励的二分策略，实现了对策略贪婪程度的灵活与稳定控制。实验表明，该方法在离线强化学习基准及自动驾驶场景中均表现出优异的性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>180. Spatial-aware Vision Language Model for Autonomous Driving</strong><br><span>Weijie Wei, Zhipeng Luo, Ling Feng, Venice Erin Liong</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-12-30</div><div>2025-12-30</div><div><a href="http://arxiv.org/abs/2512.24331v1">2512.24331v1</a> / <a href="https://arxiv.org/pdf/2512.24331v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>尽管视觉语言模型（VLM）通过利用语言模型中嵌入的常识，在端到端自动驾驶方面展现出巨大潜力，但它们对二维图像线索的依赖在复杂场景理解和决策制定方面形成了安全和可靠性的关键瓶颈。当前的图像方法难以进行精确的度量空间推理和几何推断，导致了不可靠的驾驶策略。为了弥补这一差距，我们提出了 LVLDrive（激光雷达-视觉-语言），这是一种旨在通过引入激光雷达点云作为额外输入模态，从而利用稳健的三维度量空间理解来升级现有 VLM 的新框架。一个关键挑战在于减轻迥异的三维数据对预训练 VLM 造成的灾难性干扰。为此，我们引入了一种渐进式融合 Q-Former，它能够逐步注入激光雷达特征，确保 VLM 现有知识库的稳定性和完整性。此外，我们开发了一个空间感知问答（SA-QA）数据集，旨在明确教导模型具备高级的三维感知和推理能力。在驾驶基准测试上的广泛实验表明，与纯视觉模型相比，LVLDrive 在场景理解、度量空间感知和可靠的驾驶决策制定方面实现了优越的性能。我们的工作突显了显式三维度量数据对于构建可信的基于 VLM 的自动驾驶系统的必要性。</td>
      <td style="width: 20%; vertical-align: top;">针对现有视觉语言模型在自动驾驶中空间推理能力不足的问题，本文提出了 LVLDrive 框架，通过引入激光雷达点云模态并设计渐进式融合 Q-Former，在保持模型原有知识的基础上增强了三维感知。此外，作者构建了空间感知问答数据集，实验证明该方法在场景理解与驾驶决策的准确性及可靠性上均优于纯视觉方案。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>181. ColaVLA: Leveraging Cognitive Latent Reasoning for Hierarchical Parallel Trajectory Planning in Autonomous Driving</strong><br><span>Qihang Peng, Xuesong Chen, Chenye Yang, Shaoshuai Shi, Hongsheng Li</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-12-28</div><div>2026-02-27</div><div><a href="http://arxiv.org/abs/2512.22939v3">2512.22939v3</a> / <a href="https://arxiv.org/pdf/2512.22939v3">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>自动驾驶需要从复杂的多模态输入中生成安全可靠的轨迹。传统的模块化流水线将感知、预测和规划分离开来，而近期的端到端（E2E）系统则联合学习这些过程。视觉语言模型（VLMs）通过引入跨模态先验和常识推理进一步丰富了这一范式，但当前基于 VLM 的规划器面临三个关键挑战：(i) 离散文本推理与连续控制之间的不匹配，(ii) 自回归思维链解码导致的高延迟，以及 (iii) 低效或非因果规划器限制了实时部署。我们提出了 ColaVLA，这是一个统一的视觉-语言-动作框架，它将推理从文本迁移到一个统一的潜空间，并将其与分层并行轨迹解码器耦合。认知潜推理器通过自我适应选择和仅两次 VLM 前向传播，将场景理解压缩为紧凑的、面向决策的元动作嵌入。分层并行规划器随后在单次前向传播中生成多尺度、因果一致的轨迹。这些组件共同保留了 VLM 的泛化性和可解释性，同时实现了高效、准确且安全的轨迹生成。在 nuScenes 基准测试上的实验表明，ColaVLA 在开环和闭环设置中均达到了最先进的性能，并具有良好的效率和稳健性。</td>
      <td style="width: 20%; vertical-align: top;">该研究针对现有基于视觉语言模型的自动驾驶规划器在实时性、连续控制和推理效率方面的不足，提出了 ColaVLA 框架。该框架利用认知潜推理器将场景理解压缩为元动作嵌入，并结合分层并行轨迹解码器实现高效的轨迹生成。实验结果表明，该方法在保持模型泛化性和可解释性的同时，显著提升了自动驾驶系统在基准测试中的性能和部署效率。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>182. WorldRFT: Latent World Model Planning with Reinforcement Fine-Tuning for Autonomous Driving</strong><br><span>Pengxuan Yang, Ben Lu, Zhongpu Xia, Chao Han, Yinfeng Gao, Teng Zhang, Kun Zhan, XianPeng Lang, Yupeng Zheng, Qichao Zhang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-12-22</div><div>2025-12-22</div><div><a href="http://arxiv.org/abs/2512.19133v1">2512.19133v1</a> / <a href="https://arxiv.org/pdf/2512.19133v1">PDF</a></div><div>cs.RO, cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">world model, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>潜在世界模型通过时间自监督学习增强了场景表示，为端到端自动驾驶提供了一种无需感知标注的范式。然而，以重构为导向的表示学习将感知与规划任务耦合，导致规划任务的优化次优。为了应对这一挑战，我们提出了WorldRFT，一个面向规划的潜在世界模型框架。该框架通过分层规划分解和局部感知交互细化机制，将场景表示学习与规划对齐，并辅以强化学习微调（RFT）以增强安全关键策略的性能。具体而言，WorldRFT集成了一个视觉几何基础模型以提升3D空间感知，采用分层规划任务分解引导表示优化，并利用局部感知迭代细化导出面向规划的驾驶策略。此外，我们引入了组相对策略优化（GRPO），通过轨迹高斯化和碰撞感知奖励来微调驾驶策略，从而系统性地提高了安全性。WorldRFT在开环nuScenes和闭环NavSim基准测试中均达到了最先进（SOTA）水平。在nuScenes上，它将碰撞率降低了83%（从0.30%降至0.05%）。在NavSim上，仅使用纯视觉传感器输入，其性能即与基于激光雷达的SOTA方法DiffusionDrive相当（PDMS得分为87.8对88.1）。</td>
      <td style="width: 20%; vertical-align: top;">针对现有世界模型因重构导向导致规划性能受限的问题，本文提出了WorldRFT框架，通过分层规划分解和局部感知细化机制优化场景表示。该方法结合强化学习微调策略，在保持感知鲁棒性的同时显著提升了端到端自动驾驶的安全性和决策性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>183. Pseudo-Expert Regularized Offline RL for End-to-End Autonomous Driving in Photorealistic Closed-Loop Environments</strong><br><span>Chihiro Noguchi, Takaki Yamamoto</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-12-21</div><div>2026-04-09</div><div><a href="http://arxiv.org/abs/2512.18662v2">2512.18662v2</a> / <a href="https://arxiv.org/pdf/2512.18662v2">PDF</a></div><div>cs.RO, cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>仅以摄像头图像作为输入并直接预测未来轨迹的端到端（E2E）自动驾驶模型，因其计算效率和通过统一优化实现泛化的潜力而备受关注；然而，由于对模仿学习（IL）的依赖，此类模型仍存在持续的失败模式。尽管在线强化学习（RL）可以缓解模仿学习带来的问题，但基于神经渲染模拟的高计算负担以及庞大的端到端网络使得迭代式奖励和超参数调整成本高昂。我们引入了一种仅使用摄像头的端到端离线强化学习框架，该框架无需额外的探索，且仅在固定的模拟器数据集上进行训练。离线强化学习具有较高的数据效率和快速的实验迭代能力，但容易受到分布外（OOD）动作高估带来的不稳定性影响。为解决此问题，我们利用专家驾驶记录构建伪基准轨迹，并将其用作行为正则化信号，在抑制不安全或次优行为模仿的同时稳定价值学习。训练和闭环评估均在从公共nuScenes数据集学习到的神经渲染环境中进行。实验结果表明，与模仿学习基准相比，所提方法在碰撞率和路线完成率方面均有显著提升。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶模型依赖模仿学习导致的性能局限，本文提出了一种基于伪专家正则化的离线强化学习框架。该方法通过利用专家轨迹进行行为正则化以缓解分布外动作的高估问题，在无需在线探索的情况下，显著提升了模型在神经渲染闭环环境中的驾驶安全性和任务完成率。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>184. LLaViDA: A Large Language Vision Driving Assistant for Explicit Reasoning and Enhanced Trajectory Planning</strong><br><span>Yudong Liu, Spencer Hallyburton, Jiwoo Kim, Yueqian Lin, Yiming Li, Qinsi Wang, Hui Ye, Jingwei Sun, Miroslav Pajic, Yiran Chen, Hai Li</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-12-20</div><div>2025-12-20</div><div><a href="http://arxiv.org/abs/2512.18211v1">2512.18211v1</a> / <a href="https://arxiv.org/pdf/2512.18211v1">PDF</a></div><div>cs.RO, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>轨迹规划是自动驾驶中一个基础但具有挑战性的组成部分。端到端规划器在恶劣天气、不可预测的人类行为或复杂的道路布局下经常失效，这主要是因为它们缺乏超出训练数据的强大泛化能力或少样本学习能力。我们提出了 LLaViDA，这是一种大型语言视觉驾驶助手，它利用视觉语言模型（VLM）进行物体运动预测、语义接地，并利用思维链推理进行自动驾驶中的轨迹规划。两阶段训练流程——监督微调随后进行轨迹偏好优化（TPO）——通过注入基于回归的监督来增强场景理解和轨迹规划，从而产生了一个强大的“用于自动驾驶的 VLM 轨迹规划器”。在 NuScenes 基准测试中，LLaViDA 在开环轨迹规划任务中超越了最先进的端到端及其他近期基于 VLM/LLM 的基准模型，在 NuScenes 测试集上实现了 0.31 米的平均 L2 轨迹误差和 0.10% 的碰撞率。本文代码已在 GitHub 上提供。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶规划器在复杂场景下泛化能力不足的问题，本文提出了 LLaViDA 模型。该方法通过结合视觉语言模型、思维链推理及两阶段训练优化，显著提升了场景理解与轨迹规划性能，在 NuScenes 基准测试中表现优于现有主流方法。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>185. Vision-Language-Action Models for Autonomous Driving: Past, Present, and Future</strong><br><span>Tianshuai Hu, Xiaolu Liu, Song Wang, Yiyao Zhu, Ao Liang, Lingdong Kong, Guoyang Zhao, Zeying Gong, Jun Cen, Zhiyu Huang, Xiaoshuai Hao, Linfeng Li, Hang Song, Xiangtai Li, Jun Ma, Shaojie Shen, Jianke Zhu, Dacheng Tao, Ziwei Liu, Junwei Liang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-12-18</div><div>2026-01-04</div><div><a href="http://arxiv.org/abs/2512.16760v2">2512.16760v2</a> / <a href="https://arxiv.org/pdf/2512.16760v2">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>自动驾驶长期以来一直依赖于模块化的“感知-决策-行动”流程，其中手工设计的接口和基于规则的组件在复杂或长尾场景下经常失效。这种级联设计还会进一步传播感知误差，降低下游规划和控制的性能。视觉-行动（VA）模型通过学习从视觉输入到动作的直接映射解决了一些限制，但它们仍然不够透明，对分布偏移敏感，且缺乏结构化推理或遵循指令的能力。大型语言模型（LLM）和多模态学习的最新进展推动了视觉-语言-行动（VLA）框架的出现，这些框架将感知与基于语言的决策相结合。通过统一视觉理解、语言推理和可操作的输出，VLA 为实现更具可解释性、泛化能力和符合人类意图的驾驶策略提供了路径。本文对自动驾驶领域新兴的 VLA 图景进行了结构化描述。我们追踪了从早期 VA 方法到现代 VLA 框架的演变，并将现有方法归纳为两个主要范式：将感知、推理和规划集成在单个模型中的端到端 VLA，以及将慢速审议（通过 VLM）与快速、安全关键型执行（通过规划器）分离的双系统 VLA。在这些范式中，我们进一步区分了诸如文本与数值动作生成器以及显式与隐式引导机制等子类。我们还总结了用于评估基于 VLA 的驾驶系统的代表性数据集和基准，并重点阐述了鲁棒性、可解释性和指令忠实度等关键挑战与开放方向。总体而言，本工作旨在为推进与人类兼容的自动驾驶系统建立连贯的基础。</td>
      <td style="width: 20%; vertical-align: top;">本文综述了自动驾驶中视觉-语言-行动（VLA）模型的演进与现状，提出了端到端和双系统两种核心技术范式。文章系统分类了现有方法，探讨了关键的评估基准，并指出了该领域在鲁棒性和可解释性等方面面临的主要挑战与未来发展方向。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>186. OmniDrive-R1: Reinforcement-driven Interleaved Multi-modal Chain-of-Thought for Trustworthy Vision-Language Autonomous Driving</strong><br><span>Zhenguo Zhang, Haohan Zheng, Yishen Wang, Le Xu, Tianchen Deng, Xuefeng Chen, Qu Chen, Bo Zhang, Wuxiong Huang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-12-16</div><div>2026-04-30</div><div><a href="http://arxiv.org/abs/2512.14044v3">2512.14044v3</a> / <a href="https://arxiv.org/pdf/2512.14044v3">PDF</a></div><div>cs.CV, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">VLM, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉语言模型（VLMs）在自动驾驶（AD）等安全关键领域的部署受到了可靠性故障的严重阻碍，其中最显著的是物体幻觉问题。这种故障源于模型对基于文本的、缺乏视觉基础（ungrounded）的思维链（CoT）推理的依赖。虽然现有的多模态思维链方法试图缓解这一问题，但它们存在两个根本缺陷：（1）感知和推理阶段分离，导致无法进行端到端的联合优化；（2）依赖昂贵的密集定位标签。因此，我们引入了 OmniDrive-R1，这是一个专为自动驾驶设计的端到端 VLM 框架，通过交错式多模态思维链（iMCoT）机制统一了感知与推理。我们的核心创新在于强化驱动的视觉基础能力，使模型能够自主引导注意力并“放大”关键区域进行细粒度分析。这一能力通过我们纯粹的两阶段强化学习训练流程和 Clip-GRPO 算法实现。至关重要的是，Clip-GRPO 引入了一种无需标注的、基于过程的视觉基础奖励机制。该奖励不仅消除了对密集标签的需求，还通过强制执行视觉焦点与文本推理之间的实时跨模态一致性，规避了外部工具调用的不稳定性。在 DriveLMM-o1 上的大量实验证明了我们模型的显著提升。与基准模型 Qwen2.5VL-7B 相比，OmniDrive-R1 的整体推理得分从 51.77% 提升至 80.35%，最终答案准确率从 37.81% 提升至 73.62%。</td>
      <td style="width: 20%; vertical-align: top;">为解决自动驾驶中视觉语言模型推理不可靠和依赖密集标注的问题，该研究提出了 OmniDrive-R1 框架。该框架利用交错式多模态思维链和基于 Clip-GRPO 的强化学习算法，实现了无需额外标注的端到端视觉基础推理。实验证明，该方法显著提升了模型在自动驾驶场景下的推理能力与决策准确性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>187. Tackling Snow-Induced Challenges: Safe Autonomous Lane-Keeping with Robust Reinforcement Learning</strong><br><span>Amin Jalal Aghdasian, Farzaneh Abdollahi, Ali Kamali Iglie</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-12-15</div><div>2025-12-15</div><div><a href="http://arxiv.org/abs/2512.12987v1">2512.12987v1</a> / <a href="https://arxiv.org/pdf/2512.12987v1">PDF</a></div><div>cs.RO, cs.AI, cs.CV, cs.LG</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>本文针对自动驾驶汽车在雪天道路环境下运行，提出了两种车道保持系统（LKS）的新算法。这些算法利用深度强化学习（DRL）来处理不确定性和打滑问题，包括动作鲁棒递归深度确定性策略梯度（AR-RDPG）和端到端动作鲁棒卷积神经网络注意力确定性策略梯度（AR-CADPG）两种决策方法。在AR-RDPG方法中，感知层首先利用多尺度神经网络对相机图像进行去噪，随后通过预训练的深度卷积神经网络（DCNN）提取中心线系数，并将这些系数与驾驶特性结合后输入到控制层。AR-CADPG方法则提出了一种端到端方案，将卷积神经网络（CNN）和注意力机制集成在DRL框架内。两种方法均在CARLA模拟器中进行训练，并在多种雪天场景下进行了验证。基于Jetson Nano的自动驾驶汽车实地实验证实了所学策略的可行性和稳定性。在两个模型中，AR-CADPG方法表现出更优的路径跟踪精度和鲁棒性，突显了在自动驾驶汽车中结合时间记忆、对抗防御和注意力机制的有效性。</td>
      <td style="width: 20%; vertical-align: top;">本文针对自动驾驶在雪天环境下车道保持的挑战，提出了AR-RDPG和AR-CADPG两种基于深度强化学习的动作鲁棒决策算法。通过引入图像去噪、特征提取及注意力机制，显著提升了车辆在复杂雪天条件下的路径跟踪精度与鲁棒性，并经仿真与实车实验验证了其有效性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>188. From Human Intention to Action Prediction: Intention-Driven End-to-End Autonomous Driving</strong><br><span>Huan Zheng, Yucheng Zhou, Tianyi Yan, Jiayi Su, Hongjun Chen, Dubing Chen, Xingtai Gui, Wencheng Han, Runzhou Tao, Zhongying Qiu, Jianfei Yang, Jianbing Shen</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-12-13</div><div>2026-01-07</div><div><a href="http://arxiv.org/abs/2512.12302v2">2512.12302v2</a> / <a href="https://arxiv.org/pdf/2512.12302v2">PDF</a></div><div>cs.CV, cs.CL, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>尽管端到端自动驾驶在几何控制方面取得了显著进展，但目前的系统仍受限于依赖简单导航指令的命令遵循范式。要转向真正智能的代理，需要具备解释和实现高层、抽象人类意图的能力。然而，这一进步受到缺乏专用基准和语义感知评估指标的阻碍。在本文中，我们正式定义了“意图驱动的端到端自动驾驶”任务，并提出了旨在弥补这一差距的综合基准 Intention-Drive。我们构建了一个大规模数据集，其中包含复杂的自然语言意图以及高保真传感器数据。为了克服传统基于轨迹指标的局限性，我们引入了“想象未来对齐”（IFA），这是一种利用生成式世界模型评估人类目标语义实现情况的新型评估协议，而不仅仅是评估几何准确性。此外，我们通过提出两种不同的范式来探索解决方案空间：端到端视觉语言规划器和基于层次化代理的框架。实验揭示了一个关键的二分法，即现有模型表现出令人满意的驾驶稳定性，但在意图实现方面却十分吃力。值得注意的是，所提出的框架在与人类意图的对齐方面表现出优越性。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶系统缺乏理解高层人类意图能力的问题，本文提出了“意图驱动的端到端自动驾驶”任务及配套基准 Intention-Drive，并引入了基于生成式世界模型的语义评估协议。研究通过提出两种创新架构，弥补了现有模型在语义意图理解上的不足，有效提升了自动驾驶系统对人类意图的实现能力。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>189. Semantic-Drive: Democratizing Long-Tail Data Curation via Open-Vocabulary Grounding and Neuro-Symbolic VLM Consensus</strong><br><span>Antonio Guillen-Perez</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-12-12</div><div>2025-12-16</div><div><a href="http://arxiv.org/abs/2512.12012v2">2512.12012v2</a> / <a href="https://arxiv.org/pdf/2512.12012v2">PDF</a></div><div>cs.CV, cs.AI, cs.CL, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>稳健自动驾驶（AV）的发展受限于“长尾”训练数据的匮乏。尽管车队收集了海量的视频日志，但识别罕见的安全关键事件（如不规则横穿马路、道路施工导向）仍然是一个人工且成本高昂的过程。现有的解决方案要么依赖缺乏精度的粗略元数据搜索，要么依赖侵犯隐私且昂贵的云端视觉语言模型（VLM）。我们推出了 Semantic-Drive，这是一个用于语义数据挖掘的本地优先、神经符号框架。我们的方法将感知过程解耦为两个阶段：（1）通过实时开放词汇检测器（YOLOE）进行符号化定位，以锁定注意力；（2）通过推理型 VLM 进行认知分析，以执行法医级的场景解析。为了减轻幻觉，我们实施了一种“系统 2”推理时对齐策略，并采用了多模型“评判-侦察”（Judge-Scout）共识机制。在 nuScenes 数据集上针对 Waymo 开放数据集（WOD-E2E）分类法进行的基准测试显示，Semantic-Drive 的召回率达到 0.966（CLIP 为 0.475），且风险评估误差比最佳单一侦察模型降低了 40%。该系统完全运行在消费级硬件（NVIDIA RTX 3090）上，提供了一种保护隐私的云端替代方案。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶长尾数据挖掘成本高且隐私敏感的问题，Semantic-Drive 提出了一种基于神经符号框架的本地化处理方法。该方法结合开放词汇检测与多模型共识机制，显著提升了罕见场景的识别召回率并降低了风险评估误差。系统实现了在消费级硬件上的高效运行，为大规模数据筛选提供了一种低成本且保护隐私的解决方案。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>190. FutureX: Enhance End-to-End Autonomous Driving via Latent Chain-of-Thought World Model</strong><br><span>Hongbin Lin, Yiming Yang, Yifan Zhang, Chaoda Zheng, Jie Feng, Sheng Wang, Zhennan Wang, Shijia Chen, Boyang Wang, Yu Zhang, Xianming Liu, Shuguang Cui, Zhen Li</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-12-12</div><div>2025-12-12</div><div><a href="http://arxiv.org/abs/2512.11226v1">2512.11226v1</a> / <a href="https://arxiv.org/pdf/2512.11226v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>在自动驾驶中，端到端规划器通过原始传感器数据学习场景表示，并据此生成运动规划或控制动作。然而，完全依赖当前场景进行运动规划在高度动态的交通环境中可能会导致次优响应，因为车辆自身的动作会进一步改变未来的场景。为了模拟未来场景的演变，我们利用世界模型来表示车辆与其环境如何随时间相互作用和变化，这需要复杂的推理。思维链（CoT）通过预测一系列未来思维来指导轨迹细化，提供了一种有前景的解决方案。在本文中，我们提出了 FutureX，这是一个由思维链驱动的流水线，通过未来场景潜在推理和轨迹细化来增强端到端规划器的复杂运动规划能力。具体而言，“自动思考开关”会检查当前场景并决定是否需要额外的推理来生成更高质量的运动规划。一旦 FutureX 进入“思考模式”，潜在世界模型会进行由思维链引导的推演以预测未来场景表示，从而使总结模块能够进一步细化运动规划。否则，FutureX 将以“即时模式”运行，针对相对简单的场景通过前向传播生成运动规划。大量实验表明，FutureX 在不牺牲效率的前提下，通过生成更合理的运动规划并减少碰撞，增强了现有方法，从而实现了显著的整体性能提升，例如在 NAVSIM 上将 TransFuser 的性能提升了 6.2 个 PDMS。代码将开源。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶在复杂场景下规划效果不佳的问题，本文提出了 FutureX 框架，通过引入思维链驱动的潜在世界模型实现未来场景推理与轨迹细化。该方法利用自动思考开关在即时和思考模式间动态切换，在保证运行效率的同时，显著提升了运动规划的合理性并降低了碰撞率。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>191. SpaceDrive: Infusing Spatial Awareness into VLM-based Autonomous Driving</strong><br><span>Peizheng Li, Zhenghao Zhang, David Holtz, Hang Yu, Yutong Yang, Yuzhi Lai, Rui Song, Andreas Geiger, Andreas Zell</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-12-11</div><div>2025-12-11</div><div><a href="http://arxiv.org/abs/2512.10719v1">2512.10719v1</a> / <a href="https://arxiv.org/pdf/2512.10719v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>基于视觉语言模型（VLM）的端到端自动驾驶方法，凭借大规模预训练所获得的通用视觉理解和强大的推理能力，经历了快速发展。然而，我们发现当前的 VLM 在理解细粒度 3D 空间关系方面存在困难，而这对与物理世界交互的系统来说是一项基本要求。为了解决这个问题，我们提出了 SpaceDrive，这是一个空间感知型 VLM 驾驶框架，它将空间信息视为显式位置编码（PE）而非文本数字标记，从而实现对语义和空间表征的联合推理。SpaceDrive 采用统一的位置编码器，对源自多视图深度估计、历史自车状态和文本提示的所有 3D 坐标进行编码。这些 3D 位置编码首先与相应的 2D 视觉标记叠加以进行增强。同时，它们作为任务无关的坐标表征，取代数字式数值标记，作为 VLM 的输入和输出。这种机制使模型能够在空间推理中更好地索引特定的视觉语义，并直接回归轨迹坐标而非逐位生成数字，从而提高了规划精度。大量实验证明，SpaceDrive 在 nuScenes 数据集上实现了最先进的开环性能，并在 Bench2Drive 闭环基准测试中以 78.02 的驾驶得分位列现有基于 VLM 方法的第二名。</td>
      <td style="width: 20%; vertical-align: top;">针对现有 VLM 在自动驾驶中缺乏细粒度 3D 空间理解能力的问题，该论文提出了 SpaceDrive 框架。该方法通过引入显式 3D 位置编码来增强视觉特征并优化坐标输入输出，实现了对语义和空间信息的联合推理。实验表明，SpaceDrive 在多个自动驾驶基准测试中显著提升了规划精度和整体驾驶性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>192. Closing the Navigation Compliance Gap in End-to-end Autonomous Driving</strong><br><span>Hanfeng Wu, Marlon Steiner, Michael Schmidt, Alvaro Marcos-Ramiro, Christoph Stiller</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-12-11</div><div>2026-03-26</div><div><a href="http://arxiv.org/abs/2512.10660v2">2512.10660v2</a> / <a href="https://arxiv.org/pdf/2512.10660v2">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>轨迹评分规划器在遵循专家原始指令时具有较高的导航合规性，但在路口面对替代指令时表现不佳，超过30%的此类指令被忽略。我们将这种导航合规性差距归因于两个根本原因：（1）现有的指标（如Ego Progress）未能明确衡量导航依从性，从而淡化了路线内与路线外轨迹之间的差距；（2）当前数据集为每个场景仅配对一个指令，阻碍了模型学习指令依赖行为。我们通过引入二元导航合规性指标（NAVI）和派生的可控性度量（CM）来解决指标差距，并利用包含14,918个路口场景及所有可行替代指令和路由标注的NavControl数据集解决数据差距，从而产生了超过34,000个方向样本。在此基础上，我们提出了NaviHydra，这是一种融合了NAVI蒸馏和基于鸟瞰图（BEV）轨迹聚合的轨迹评分规划器，用于上下文位置感知的轨迹特征提取。NaviHydra在NAVSIM navtest拆分上获得了92.7的PDM分数，在NavControl测试拆分上获得了77.5的CM分数。使用NavControl进行训练改善了各种架构的可控性，证实了它是提升导航合规性的有效增强手段。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶在路口执行替代指令时合规性不足的问题，本文通过引入新的合规性评价指标NAVI和大规模增强数据集NavControl，弥补了评估标准与训练数据的缺失。提出的NaviHydra模型结合了指标蒸馏与BEV特征提取，显著提升了模型在复杂路口场景下的导航指令遵循能力。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>193. Latent Chain-of-Thought World Modeling for End-to-End Driving</strong><br><span>Shuhan Tan, Kashyap Chitta, Yuxiao Chen, Ran Tian, Yurong You, Yan Wang, Wenjie Luo, Yulong Cao, Philipp Krahenbuhl, Marco Pavone, Boris Ivanovic</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-12-11</div><div>2026-04-14</div><div><a href="http://arxiv.org/abs/2512.10226v2">2512.10226v2</a> / <a href="https://arxiv.org/pdf/2512.10226v2">PDF</a></div><div>cs.CV, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">world model, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>近期用于自动驾驶的视觉-语言-动作（VLA）模型正在探索推理时推理，以期提升复杂场景下的驾驶性能与安全性。以往多数研究在生成驾驶动作前使用自然语言来表达思维链（CoT）推理，但文本可能并非最高效的推理表示形式。本文提出了 Latent-CoT-Drive（LCDrive）：一种在潜在语言中表达思维链的模型，该语言能够捕捉所考虑驾驶动作的可能结果。我们的方法通过在动作对齐的潜在空间中表示思维链推理与决策，将两者统一起来。模型不使用自然语言，而是交替使用以下两类标记进行推理：一是与模型输出动作共享词表的动作提议标记，二是基于学习到的潜在世界模型并表达动作未来结果的世界模型标记。我们通过基于场景真实未来推演监督模型的动作提议和世界模型标记，对潜在思维链进行冷启动，随后通过闭环强化学习进行后训练以增强推理能力。在一个大规模端到端驾驶基准测试中，与非推理及文本推理基线相比，LCDrive 实现了更快的推理速度、更好的轨迹质量，并从交互式强化学习中获得了更大的性能提升。</td>
      <td style="width: 20%; vertical-align: top;">本文针对自动驾驶推理效率问题，提出了一种名为 LCDrive 的模型，通过在潜在空间中交替使用动作提议和世界模型标记来执行思维链推理。该方法将推理与决策统一在动作对齐的潜在空间中，并通过闭环强化学习进一步优化。实验表明，该模型在端到端驾驶任务中显著提升了推理速度和轨迹质量。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>194. UniUGP: Unifying Understanding, Generation, and Planing For End-to-end Autonomous Driving</strong><br><span>Hao Lu, Ziyang Liu, Guangfeng Jiang, Yuanfei Luo, Sheng Chen, Yangang Zhang, Ying-Cong Chen</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-12-10</div><div>2025-12-10</div><div><a href="http://arxiv.org/abs/2512.09864v1">2512.09864v1</a> / <a href="https://arxiv.org/pdf/2512.09864v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">VLM, world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>由于世界知识有限和视觉动态建模能力较弱，自动驾驶（AD）系统在长尾场景中表现不佳。现有的基于视觉-语言-动作（VLA）的方法无法利用未标记视频进行视觉因果学习，而基于世界模型的方法则缺乏大语言模型的推理能力。在本文中，我们构建了多个专门的数据集，为复杂场景提供推理和规划标注。随后，我们提出了一个名为 UniUGP 的统一理解-生成-规划框架，通过混合专家架构协同场景推理、未来视频生成和轨迹规划。通过集成预训练的视觉语言模型（VLM）和视频生成模型，UniUGP 利用视觉动态和语义推理来增强规划性能。该模型以多帧观测和语言指令作为输入，能够输出可解释的思维链推理、物理一致的轨迹以及连贯的未来视频。我们引入了一种四阶段训练策略，在多个现有自动驾驶数据集及所提出的专业数据集上逐步构建这些能力。实验表明，该方法在感知、推理和决策方面达到了最先进的性能，并在应对具有挑战性的长尾情况时展现出优越的泛化能力。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶在长尾场景中推理与规划能力不足的问题，本文提出了 UniUGP 框架，通过集成视觉语言模型与视频生成模型，实现了场景理解、未来预测与轨迹规划的统一。该模型通过混合专家架构与多阶段训练策略，在提升感知和决策性能的同时，展现了出色的长尾场景泛化能力。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>195. COVLM-RL: Critical Object-Oriented Reasoning for Autonomous Driving Using VLM-Guided Reinforcement Learning</strong><br><span>Lin Li, Yuxin Cai, Jianwu Fang, Jianru Xue, Chen Lv</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-12-10</div><div>2025-12-10</div><div><a href="http://arxiv.org/abs/2512.09349v1">2512.09349v1</a> / <a href="https://arxiv.org/pdf/2512.09349v1">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶框架在泛化能力、训练效率和可解释性方面持续面临挑战。虽然近期方法利用视觉语言模型（VLM）在大型数据集上进行监督学习以提高推理能力，但它们在面对新场景时往往缺乏鲁棒性。相反，基于强化学习（RL）的方法虽然增强了适应性，但存在数据效率低下且缺乏透明决策的问题。为了解决这些局限性，我们提出了 COVLM-RL，这是一种将关键面向对象（CO）推理与 VLM 引导的强化学习相结合的全新端到端驾驶框架。具体而言，我们设计了一种思维链（CoT）提示策略，使 VLM 能够对关键交通要素进行推理并生成高层语义决策，从而有效地将多视角视觉输入转化为结构化的语义决策先验。这些先验降低了输入维度，并将任务相关知识注入到强化学习循环中，从而加速了训练并提高了策略的可解释性。然而，将高层语义引导与连续的底层控制相结合仍然并非易事。为此，我们引入了一种一致性损失函数，旨在促进 VLM 的语义规划与强化学习智能体的控制输出之间的一致性，进而增强了可解释性和训练稳定性。在 CARLA 仿真器中进行的实验表明，COVLM-RL 在训练过的驾驶环境中将成功率提高了 30%，在未见过的环境中提高了 50%，凸显了其强大的泛化能力。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶在泛化性和可解释性上的不足，本文提出了 COVLM-RL 框架。该方法通过思维链引导 VLM 生成语义决策先验，并结合一致性损失将高层推理与强化学习控制相结合。实验证明，该方法显著提升了模型在已知及未知环境下的驾驶成功率与泛化能力。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>196. DiffusionDriveV2: Reinforcement Learning-Constrained Truncated Diffusion Modeling in End-to-End Autonomous Driving</strong><br><span>Jialv Zou, Shaoyu Chen, Bencheng Liao, Zhiyu Zheng, Yuehao Song, Lefei Zhang, Qian Zhang, Wenyu Liu, Xinggang Wang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-12-08</div><div>2025-12-08</div><div><a href="http://arxiv.org/abs/2512.07745v1">2512.07745v1</a> / <a href="https://arxiv.org/pdf/2512.07745v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶的生成式扩散模型往往面临模式坍塌的问题，倾向于生成保守且同质化的行为。尽管DiffusionDrive利用代表不同驾驶意图的预定义锚点来划分动作空间并生成多样的轨迹，但其对模仿学习的依赖缺乏足够的约束，导致在多样性和高质量一致性之间陷入两难。在本文中，我们提出了DiffusionDriveV2，利用强化学习来约束低质量模式并探索更优的轨迹。这在保留其核心高斯混合模型固有模态的同时，显著提升了整体输出质量。首先，我们使用适合轨迹规划的尺度自适应乘法噪声来促进广泛探索。其次，我们采用锚点内GRPO（组相对策略优化）来管理单一锚点生成样本间的优势估计，并使用锚点间截断GRPO来整合跨锚点的全局视角，从而防止不同意图（如转弯与直行）之间不恰当的优势比较，这有助于避免进一步的模式坍塌。DiffusionDriveV2在NAVSIM v1数据集上达到了91.2的PDMS，在NAVSIM v2数据集上达到了85.5的EPDMS（闭环评估，基于对齐的ResNet-34主干），创下了新纪录。进一步的实验验证了我们的方法解决了截断扩散模型在多样性和高质量一致性之间的两难困境，实现了最佳平衡。代码和模型将在https://github.com/hustvl/DiffusionDriveV2发布。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶中扩散模型生成行为单一且质量不稳定的问题，本文提出了DiffusionDriveV2模型。通过引入尺度自适应噪声以及锚点内外的GRPO强化学习机制，该方法在保证轨迹多样性的同时有效提升了质量，在NAVSIM数据集的闭环评估中取得了领先表现。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>197. TrajMoE: Scene-Adaptive Trajectory Planning with Mixture of Experts and Reinforcement Learning</strong><br><span>Zebin Xing, Pengxuan Yang, Linbo Wang, Yichen Zhang, Yiming Hu, Yupeng Zheng, Junli Wang, Yinfeng Gao, Guang Li, Kun Ma, Long Chen, Zhongpu Xia, Qichao Zhang, Hangjun Ye, Dongbin Zhao</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-12-08</div><div>2025-12-09</div><div><a href="http://arxiv.org/abs/2512.07135v2">2512.07135v2</a> / <a href="https://arxiv.org/pdf/2512.07135v2">PDF</a></div><div>cs.CV, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>目前的自动驾驶系统通常偏好端到端框架，即利用神经网络将图像等传感器输入映射到轨迹空间。既往研究表明，当模型具备可能的轨迹先验分布时，可以实现更好的规划性能。然而，这些方法通常忽视了两个关键方面：1）合适的轨迹先验在不同的驾驶场景中差异巨大；2）其轨迹评估机制缺乏由策略驱动的优化，仍受限于单阶段监督训练的局限性。为解决这些问题，我们探索了两个关键领域的改进。针对问题1，我们采用专家混合（MoE）技术，针对不同场景应用量身定制的轨迹先验。针对问题2，我们利用强化学习对轨迹评分机制进行微调。此外，我们整合了具有不同感知骨干网的模型以增强感知特征。我们的集成模型在navsim ICCV基准测试中取得了51.08分，位列第三。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶中场景通用性差和轨迹评估受限于监督学习的问题，本文提出了TrajMoE框架。该方法利用专家混合模型实现场景自适应的轨迹先验，并通过强化学习对轨迹评分机制进行优化。实验结果显示，该方法在navsim ICCV基准测试中表现优异，提升了规划的准确性和鲁棒性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>198. Spatial Retrieval Augmented Autonomous Driving</strong><br><span>Xiaosong Jia, Chenhe Zhang, Yule Jiang, Songbur Wong, Zhiyuan Zhang, Chen Chen, Shaofeng Zhang, Xuanhe Zhou, Xue Yang, Junchi Yan, Yu-Gang Jiang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-12-07</div><div>2025-12-07</div><div><a href="http://arxiv.org/abs/2512.06865v1">2512.06865v1</a> / <a href="https://arxiv.org/pdf/2512.06865v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;"></td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>现有的自动驾驶系统依赖车载传感器（摄像头、激光雷达、惯性测量单元等）进行环境感知。然而，这种范式受限于驾驶过程中的感知视域，在视野受限、遮挡或黑暗、雨天等极端条件下往往表现不佳。相比之下，人类驾驶员即便在能见度较差的情况下也能回想道路结构。为了赋予模型这种“回想”能力，我们提出了空间检索范式，引入离线检索的地理图像作为额外输入。这些图像无需额外传感器即可从离线缓存（如谷歌地图或已存储的自动驾驶数据集）中轻松获取，使其成为现有自动驾驶任务的即插即用扩展。在实验方面，我们首先利用谷歌地图API检索的地理图像扩展了nuScenes数据集，并将新数据与自车轨迹对齐。我们建立了五个核心自动驾驶任务的基准：目标检测、在线地图绘制、占用预测、端到端规划以及生成式世界建模。广泛的实验表明，这种扩展模态可以提升某些任务的性能。我们将开源数据集整理代码、数据和基准，以供对这一新型自动驾驶范式的进一步研究。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶系统在受限环境或极端条件下感知能力不足的问题，本文提出了一种空间检索范式，通过引入离线地理图像作为补充输入来提升模型表现。该方法作为即插即用的扩展，在目标检测、规划和世界建模等多个核心任务中均展现出性能改进，并提供了相应的基准数据集。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>199. WAM-Diff: A Masked Diffusion VLA Framework with MoE and Online Reinforcement Learning for Autonomous Driving</strong><br><span>Mingwang Xu, Jiahao Cui, Feipeng Cai, Hanlin Shang, Zhihao Zhu, Shan Luan, Yifang Xu, Neng Zhang, Yaoyi Li, Jia Cai, Siyu Zhu</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-12-06</div><div>2025-12-06</div><div><a href="http://arxiv.org/abs/2512.11872v1">2512.11872v1</a> / <a href="https://arxiv.org/pdf/2512.11872v1">PDF</a></div><div>cs.RO, cs.AI, cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>基于视觉-语言-动作（VLA）模型的端到端自动驾驶系统集成了多模态传感器输入和语言指令，以生成规划与控制信号。尽管自回归大语言模型和连续扩散策略已较为普遍，但离散掩码扩散在轨迹生成中的潜力仍未得到充分探索。本文提出了 WAM-Diff，这是一种采用掩码扩散迭代优化表示未来自车轨迹的离散序列的 VLA 框架。我们的方法具有三个关键创新：一是系统性地调整了适用于自动驾驶的掩码扩散，支持灵活的非因果解码顺序；二是通过稀疏专家混合（MoE）架构实现了可扩展的模型容量，并在运动预测和面向驾驶的视觉问答（VQA）任务上进行联合训练；三是使用组序列策略优化（GSPO）进行在线强化学习，以优化序列级的驾驶奖励。值得注意的是，我们的模型在 NAVSIM-v1 上达到了 91.0 的 PDMS，在 NAVSIM-v2 上达到了 89.7 的 EPDMS，证明了掩码扩散在自动驾驶中的有效性。该方法为自回归和基于扩散的策略提供了一种有前景的替代方案，支持场景感知的轨迹生成解码策略。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶轨迹生成问题，本文提出了 WAM-Diff 框架，通过引入掩码扩散模型、稀疏 MoE 架构以及基于 GSPO 的在线强化学习来优化轨迹预测。该方法在 NAVSIM 基准测试中表现优异，为端到端自动驾驶系统提供了一种高效的非自回归生成策略。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>200. BeLLA: End-to-End Birds Eye View Large Language Assistant for Autonomous Driving</strong><br><span>Karthik Mohan, Sonam Singh, Amit Arvind Kale</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-12-05</div><div>2025-12-05</div><div><a href="http://arxiv.org/abs/2512.06096v1">2512.06096v1</a> / <a href="https://arxiv.org/pdf/2512.06096v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉语言模型（VLM）和多模态语言模型（MLLM）的快速发展，通过实现更丰富的场景理解、情境感知推理和更具可解释性的决策，显著重塑了自动驾驶研究领域。然而，许多现有工作往往依赖于单视角编码器，无法利用多相机系统的空间结构，或者在缺乏统一空间表示的聚合多视图特征上运行，这使得推断以自我为中心的方位、物体关系和更广泛的背景变得更加困难。因此，我们提出了 BeLLA，这是一种将统一的 360° BEV 表示与大语言模型连接起来的端到端架构，用于自动驾驶中的问答。我们主要使用 NuScenes-QA 和 DriveLM 两个基准测试来评估我们的工作，结果显示 BeLLA 在需要更强空间推理的问题（如涉及物体相对位置和附近物体行为理解的问题）上持续优于现有方法，在某些任务上实现了高达 +9.3% 的绝对性能提升。在其他类别中，BeLLA 的表现也具有竞争力，证明了其处理多样化问题的能力。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶中多视图特征空间表示不统一、难以进行复杂空间推理的问题，本文提出了 BeLLA 架构，将 360° 鸟瞰图（BEV）与大语言模型相结合。实验结果表明，该方法在 NuScenes-QA 和 DriveLM 等基准测试中，尤其在涉及空间推理和行为理解的任务上取得了显著的性能提升。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>201. dVLM-AD: Enhance Diffusion Vision-Language-Model for Driving via Controllable Reasoning</strong><br><span>Yingzi Ma, Yulong Cao, Wenhao Ding, Shuibai Zhang, Yan Wang, Boris Ivanovic, Ming Jiang, Marco Pavone, Chaowei Xiao</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-12-04</div><div>2025-12-04</div><div><a href="http://arxiv.org/abs/2512.04459v1">2512.04459v1</a> / <a href="https://arxiv.org/pdf/2512.04459v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>自动驾驶领域正日益关注如何应对分布外（OOD）驾驶场景所带来的挑战。一种主流的研究趋势是通过整合视觉语言模型（VLM）来增强端到端（E2E）驾驶系统，利用其丰富的世界知识和推理能力来提高在不同环境下的泛化能力。然而，大多数现有的VLM或视觉语言智能体（VLA）是基于自回归（AR）模型构建的。在本文中，我们观察到现有的基于AR的VLM受限于因果注意力和序列Token生成，往往难以在高层推理和底层规划之间保持一致性和可控性。相比之下，最近配备双向注意力的离散扩散VLM通过迭代去噪表现出了卓越的可控性和可靠性。基于这些观察，我们引入了dVLM-AD，这是一种基于扩散的视觉语言模型，将感知、结构化推理和底层规划统一用于端到端驾驶。在nuScenes和WOD-E2E上的评估表明，尽管dVLM-AD使用了较小的骨干网络，但仍能产生更一致的推理-动作对，并实现了与现有驾驶VLM/VLA系统相当的规划性能。在长尾WOD-E2E场景中，其行为轨迹一致性提高了9%，RFS提高了6%，优于基于AR的基准模型。这些结果表明了一种可控且可靠的、可扩展的端到端驾驶实现路径。</td>
      <td style="width: 20%; vertical-align: top;">针对现有基于自回归的视觉语言模型在自动驾驶任务中难以平衡推理与规划一致性的问题，本文提出了dVLM-AD模型。该方法利用扩散模型的双向注意力和迭代去噪机制，实现了感知、推理与规划的统一。实验结果表明，该模型在端到端驾驶中表现出了更高的一致性和更好的长尾场景处理能力。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>202. MindDrive: An All-in-One Framework Bridging World Models and Vision-Language Model for End-to-End Autonomous Driving</strong><br><span>Bin Sun, Yaoguang Cao, Yan Wang, Rui Wang, Jiachen Shang, Xiejie Feng, Jiayi Lu, Jia Shi, Shichun Yang, Xiaoyu Yan, Ziying Song</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-12-04</div><div>2025-12-08</div><div><a href="http://arxiv.org/abs/2512.04441v2">2512.04441v2</a> / <a href="https://arxiv.org/pdf/2512.04441v2">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">VLM, world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶（E2E-AD）已成为一种新的范式，其中轨迹规划发挥着至关重要的作用。现有研究主要遵循两个方向：面向轨迹生成的方法，侧重于通过简单的决策机制产生高质量轨迹；面向轨迹选择的方法，通过多维度评估选择最佳轨迹，但缺乏足够的生成能力。本文提出了 MindDrive，这是一个将高质量轨迹生成与全面决策推理相集成的统一框架。它建立了一个“情境模拟-候选生成-多目标权衡”的结构化推理范式。特别地，所提出的基于世界动作模型（WaM）的未来感知轨迹生成器（FaTG），执行以自我为条件的“假设”模拟，以预测潜在的未来场景并生成具有前瞻性的候选轨迹。在此基础上，面向视觉语言模型的评估器（VLoE）利用大视觉语言模型的推理能力，在安全性、舒适性和效率维度上进行多目标评估，从而实现合理且符合人类偏好的决策。在 NAVSIM-v1 和 NAVSIM-v2 基准测试上的广泛实验表明，MindDrive 在多维度驾驶指标上达到了最先进的性能，显著增强了安全性、合规性和泛化能力。这项工作为迈向可解释和认知驱动的自动驾驶提供了一条有前景的路径。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶中轨迹生成与决策推理分离的问题，MindDrive 框架整合了基于世界模型的轨迹生成与基于视觉语言模型的推理评估。该方法通过“情境模拟-候选生成-多目标权衡”范式，有效提升了自动驾驶系统在安全性、舒适性与效率方面的表现，并增强了决策的可解释性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>203. RoaD: Rollouts as Demonstrations for Closed-Loop Supervised Fine-Tuning of Autonomous Driving Policies</strong><br><span>Guillermo Garcia-Cobo, Maximilian Igl, Peter Karkus, Zhejun Zhang, Michael Watson, Yuxiao Chen, Boris Ivanovic, Marco Pavone</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-12-01</div><div>2025-12-01</div><div><a href="http://arxiv.org/abs/2512.01993v1">2512.01993v1</a> / <a href="https://arxiv.org/pdf/2512.01993v1">PDF</a></div><div>cs.RO, cs.AI, cs.CV, cs.LG</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>自动驾驶策略通常通过对人类演示进行开环行为克隆来训练。然而，此类策略在闭环部署时会遭遇协变量偏移，导致误差累积。我们引入了“回放即演示”（RoaD），这是一种简单高效的方法，通过利用策略自身的闭环回放作为额外的训练数据来缓解协变量偏移。在回放生成过程中，RoaD 结合专家指导，引导轨迹向高质量行为偏移，从而产生既具信息量又真实的演示数据用于微调。该方法能够实现稳健的闭环适配，所需数据量比强化学习少几个数量级，并避免了先前闭环监督微调（CL-SFT）方法中限制性的假设，使其能够应用于包括端到端驾驶在内的更广泛领域。我们在大规模交通模拟基准 WOSAC 上验证了 RoaD 的有效性，其表现优于或持平于之前的 CL-SFT 方法；在基于高保真神经重建的端到端驾驶模拟器 AlpaSim 中，RoaD 将驾驶评分提高了 41%，并将碰撞率降低了 54%。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶策略在闭环部署中因协变量偏移导致的误差累积问题，本文提出了 RoaD 方法，通过结合专家指导的闭环回放数据进行微调。该方法在无需强化学习大规模数据的前提下，有效提升了自动驾驶策略的鲁棒性和性能，在多个仿真基准中显著改善了驾驶评分并降低了碰撞率。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>204. New Spiking Architecture for Multi-Modal Decision-Making in Autonomous Vehicles</strong><br><span>Aref Ghoreishee, Abhishek Mishra, Lifeng Zhou, John Walsh, Nagarajan Kandasamy</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-12-01</div><div>2025-12-01</div><div><a href="http://arxiv.org/abs/2512.01882v1">2512.01882v1</a> / <a href="https://arxiv.org/pdf/2512.01882v1">PDF</a></div><div>cs.LG</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>本文提出了一种用于自动驾驶车辆高层决策的端到端多模态强化学习框架。该框架通过基于交叉注意力机制的 Transformer 感知模块，集成了包括摄像头图像、激光雷达点云和车辆航向信息在内的异构传感器输入。尽管 Transformer 已成为现代多模态架构的核心，但其高昂的计算成本限制了其在资源受限边缘环境中的部署。为克服这一挑战，我们提出了一种具有时间感知能力的脉冲 Transformer 类架构，该架构利用三值脉冲神经元实现计算高效的多模态融合。在高速公路环境的多项任务中进行的全面评估证明了该方法在实时自动驾驶决策方面的有效性和效率。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶中多模态感知与高层决策的计算资源限制问题，本文提出了一种基于三值脉冲神经元的时间感知 Transformer 架构。该方法实现了多模态信息的高效融合，在保证自动驾驶决策有效性的同时，显著提升了在资源受限环境下的计算效率。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>205. OpenREAD: Reinforced Open-Ended Reasoning for End-to-End Autonomous Driving with LLM-as-Critic</strong><br><span>Songyan Zhang, Wenhui Huang, Zhan Chen, Chua Jiahao Collister, Qihang Huang, Chen Lv</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-12-01</div><div>2025-12-02</div><div><a href="http://arxiv.org/abs/2512.01830v2">2512.01830v2</a> / <a href="https://arxiv.org/pdf/2512.01830v2">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">VLM, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>近期，两阶段微调策略（例如通过监督微调（SFT）获取基础驾驶知识，并进一步通过强化微调（RFT）增强决策与规划）在推进知识驱动型自动驾驶（AD）范式方面展现出巨大潜力。然而，SFT的学习本质限制了推理的泛化能力，进而制约了驾驶性能的全面发挥。同时，当前的RFT方法主要应用于下游任务，因为场景理解是一个开放式问题，其相应的奖励难以量化。为了解决这些限制，我们提出了OpenREAD，这是一种基于视觉-语言模型（VLM）的开放式推理强化自动驾驶框架，实现了从高层推理到低层轨迹规划的全流程端到端RFT。具体而言，我们首先在开源驾驶相关知识数据集上构建大规模思维链（CoT）标注，并采用强大的Qwen3大语言模型（LLM）作为RFT中的评论家，在奖励建模过程中量化开放式问题的推理质量。大量实验证实，联合端到端RFT在上下游任务中均带来了显著提升，使OpenREAD在推理和规划基准测试中达到了最先进的性能。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶中推理泛化能力不足及开放式场景奖励难以量化的问题，本文提出了OpenREAD框架。该研究利用大模型作为评论家进行强化微调，实现了从推理到规划的端到端优化。实验证明，该方法在驾驶推理和轨迹规划任务上均取得了业内领先的性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>206. RoboDriveVLM: A Novel Benchmark and Baseline towards Robust Vision-Language Models for Autonomous Driving</strong><br><span>Dacheng Liao, Mengshi Qi, Peng Shu, Zhining Zhang, Yuxin Lin, Liang Liu, Huadong Ma</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-12-01</div><div>2025-12-01</div><div><a href="http://arxiv.org/abs/2512.01300v1">2512.01300v1</a> / <a href="https://arxiv.org/pdf/2512.01300v1">PDF</a></div><div>cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">VLM, distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>当前基于视觉语言模型（VLM）的端到端自动驾驶系统，通常利用大语言模型根据对当前场景的理解直接生成驾驶决策。然而，此类系统在现实驾驶场景中引入了多种风险。为了评估VLM是否真正适用于自动驾驶，我们推出了RoboDriveBench，这是首个专注于端到端轨迹预测任务的鲁棒性基准测试。该基准通过涵盖各种损坏类型的11个模拟场景，系统地评估了VLM端到端自动驾驶系统面临的两类关键现实挑战：包括6种由环境变化引起的传感器损坏场景，以及5种由人为干预和数据传输故障导致的提示词损坏案例。每种损坏类型包含250个独特的驾驶场景和5,689帧数据，每次评估总计产生64,559个轨迹预测案例。为了克服这些挑战，我们提出了一种名为RoboDriveVLM的新型VLM自动驾驶框架，通过将更多多模态数据（如激光雷达和雷达数据）映射到统一的潜空间来增强鲁棒性。此外，我们引入了一种基于跨模态知识蒸馏的测试时适应（TTA）方法，以提高VLM自动驾驶系统的鲁棒性。通过广泛的实验，我们的工作揭示了当前VLM端到端自动驾驶系统的局限性，并为现实部署提供了更可靠的解决方案。源代码和数据集将公开。</td>
      <td style="width: 20%; vertical-align: top;">针对基于VLM的自动驾驶系统在真实场景中的鲁棒性问题，本文提出了RoboDriveBench基准测试以评估传感器和提示词损坏带来的影响。为此，作者开发了RoboDriveVLM框架，通过引入多模态融合与测试时适应（TTA）方法，显著提升了系统的鲁棒性与可靠性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>207. CoT4AD: A Vision-Language-Action Model with Explicit Chain-of-Thought Reasoning for Autonomous Driving</strong><br><span>Zhaohui Wang, Tengbo Yu, Hao Tang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-11-27</div><div>2025-11-27</div><div><a href="http://arxiv.org/abs/2511.22532v1">2511.22532v1</a> / <a href="https://arxiv.org/pdf/2511.22532v1">PDF</a></div><div>cs.CV, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>视觉-语言-动作（VLA）模型因其强大的推理能力和丰富的世界知识，近期在端到端自动驾驶领域备受关注。然而，现有的 VLA 模型往往在数值推理能力方面存在局限，且输入输出映射过于简化，这阻碍了它们在需要逐步因果推理的复杂驾驶场景中的表现。为了应对这些挑战，我们提出了 CoT4AD，这是一个新颖的 VLA 框架，旨在将思维链（CoT）推理引入自动驾驶，以增强视觉语言模型（VLM）的数值推理和因果推理能力。CoT4AD 集成了视觉观测和语言指令，用于执行语义推理、场景理解和轨迹规划。在训练期间，它显式地建模了“感知-提问-预测-动作”的思维链，以跨多个驾驶任务对齐推理空间与动作空间。在推理期间，它执行隐式思维链推理，从而在动态环境中实现一致的数值推理和稳健的决策。在 nuScenes 和 Bench2Drive 等真实世界和模拟基准测试上的大量实验表明，CoT4AD 在开环和闭环评估中均达到了最先进的性能。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶中现有 VLA 模型数值与因果推理能力不足的问题，本文提出了 CoT4AD 框架。该模型通过显式建模“感知-提问-预测-动作”的思维链，有效增强了复杂场景下的推理和决策能力，在多项主流自动驾驶基准测试中表现卓越。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>208. AD-R1: Closed-Loop Reinforcement Learning for End-to-End Autonomous Driving with Impartial World Models</strong><br><span>Tianyi Yan, Tao Tang, Xingtai Gui, Yongkang Li, Jiasen Zhesng, Weiyao Huang, Lingdong Kong, Wencheng Han, Xia Zhou, Xueyang Zhang, Yifei Zhan, Kun Zhan, Cheng-zhong Xu, Jianbing Shen</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-11-25</div><div>2026-03-11</div><div><a href="http://arxiv.org/abs/2511.20325v3">2511.20325v3</a> / <a href="https://arxiv.org/pdf/2511.20325v3">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">world model, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶模型有望直接从传感器数据中学习复杂行为，但在安全性和处理长尾事件方面面临严峻挑战。强化学习（RL）为克服这些局限性提供了一条有希望的途径，但其在自动驾驶领域的成功一直难以实现。我们发现阻碍这一进展的根本缺陷在于：强化学习所使用的世界模型中存在深层的乐观偏差。为了解决这个问题，我们引入了一个围绕“公正世界模型”（Impartial World Model）构建的策略后训练优化框架。我们的主要贡献在于训练该模型诚实地预判危险。我们通过一种新颖的数据合成流水线——反事实合成（Counterfactual Synthesis）来实现这一点，该方法系统地生成了一套丰富的、合理的碰撞和偏离道路事件课程。这使得模型从被动的场景补全者转变为能够忠实于动作与结果之间因果关系的真实预测者。随后，我们将此公正世界模型集成到我们的闭环强化学习框架中，使其充当内部评估器。在优化过程中，智能体通过查询该评估器来“梦境模拟”候选动作的结果。通过包括全新风险预见基准在内的大量实验证明，我们的模型在预测失败方面显著优于基准方法。因此，当将其作为评估器使用时，它能够在具有挑战性的模拟中显著减少安全违规，证明了教导模型“预见危险”是构建真正安全且智能的自动驾驶智能体的关键一步。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶强化学习中世界模型的乐观偏差问题，本文提出了一种包含“公正世界模型”的闭环优化框架，通过反事实数据合成提升模型对潜在危险的预测能力。该方法通过将模型作为内部评估器指导策略学习，在模拟实验中显著降低了安全违规率，验证了提升模型危险预判能力对自动驾驶安全的重要性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>209. Map-World: Masked Action planning and Path-Integral World Model for Autonomous Driving</strong><br><span>Bin Hu, Zijian Lu, Haicheng Liao, Chengran Yuan, Bin Rao, Yongkang Li, Guofa Li, Zhiyong Cui, Cheng-zhong Xu, Zhenning Li</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-11-25</div><div>2025-11-25</div><div><a href="http://arxiv.org/abs/2511.20156v1">2511.20156v1</a> / <a href="https://arxiv.org/pdf/2511.20156v1">PDF</a></div><div>cs.CV, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">world model, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>自动驾驶的运动规划必须在处理多种可能未来的同时保持计算效率。近期的端到端系统和基于世界模型的规划器虽然能预测丰富的多模态轨迹，但通常依赖手工设计的锚点或强化学习来选择单一最佳模式进行训练和控制。这种选择方式丢弃了关于替代性未来的信息，并增加了优化的复杂度。我们提出了MAP-World，这是一种无先验的多模态规划框架，将掩码动作规划与路径加权世界模型相结合。掩码动作规划（MAP）模块将未来的自车运动视为掩码序列补全问题：过去的航点被编码为可见令牌，未来航点表现为掩码令牌，且驾驶意图路径提供了粗略的框架。紧凑的潜空间规划状态通过注入噪声扩展为多个轨迹查询，从而在无需锚点库或教师策略的情况下产生多样且时间一致的模态。随后，一个轻量级的世界模型根据每个候选轨迹展开未来的鸟瞰图（BEV）语义。在训练过程中，语义损失通过模态期望计算，并使用轨迹概率作为离散路径权重，使得规划器能够从所有合理未来的完整分布中学习，而非仅从单一路径中学习。在NAVSIM数据集上，我们的方法与基于锚点的方法表现相当，并在基于世界模型的方法中达到了最先进的性能，同时避免了强化学习并保持了实时推理延迟。</td>
      <td style="width: 20%; vertical-align: top;">针对现有自动驾驶规划依赖人工锚点或强化学习导致优化复杂的问题，本文提出了MAP-World框架。该方法将未来轨迹预测建模为掩码序列补全任务，并利用路径加权世界模型进行多模态学习，从而在无需复杂策略的情况下实现了高效、多样且全局优化的路径规划。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>210. CoC-VLA: Delving into Adversarial Domain Transfer for Explainable Autonomous Driving via Chain-of-Causality Visual-Language-Action Model</strong><br><span>Dapeng Zhang, Fei Shen, Rui Zhao, Yinda Chen, Peng Zhi, Chenyang Li, Rui Zhou, Qingguo Zhou</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-11-25</div><div>2025-11-25</div><div><a href="http://arxiv.org/abs/2511.19914v1">2511.19914v1</a> / <a href="https://arxiv.org/pdf/2511.19914v1">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>自动驾驶是人工智能的一个重要应用领域。近期的研究重点已从仅关注常见场景转向解决复杂的长尾问题，如微妙的人类行为、交通事故及违规驾驶模式。鉴于大型语言模型（LLMs）在理解视觉和自然语言输入以及遵循指令方面的强大能力，现有方法已将LLMs整合进自动驾驶系统，以增强其在多种场景下的推理、可解释性和性能。然而，目前的方法通常要么依赖于适用于工业部署的真实世界数据，要么依赖于针对罕见或困难场景设计的仿真数据，很少有方法能有效结合两者的互补优势。为了解决这一局限性，我们提出了一种新颖的由VLM引导的端到端对抗性迁移框架，名为CoC-VLA，旨在将仿真环境中的长尾处理能力迁移至真实世界部署。该框架由教师VLM模型、学生VLM模型和判别器组成。教师和学生VLM模型共享一种名为因果链视觉语言模型（CoC VLM）的基础架构，该架构通过端到端文本适配器整合了时间信息，并支持思维链推理以推断复杂的驾驶逻辑。教师和学生VLM模型分别在仿真数据集和真实世界数据集上进行预训练。判别器则通过一种新颖的反向传播策略进行对抗性训练，以促进学生VLM模型将处理长尾场景的能力从仿真环境迁移到真实世界环境。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶在复杂长尾场景下的处理难题，本文提出了一种基于因果链视觉语言模型（CoC-VLA）的对抗性迁移框架。该方法利用教师模型在仿真数据上的训练优势，通过对抗性学习将长尾场景处理能力迁移至真实世界的学生模型中，从而提升了自动驾驶系统的推理能力和鲁棒性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>211. Percept-WAM: Perception-Enhanced World-Awareness-Action Model for Robust End-to-End Autonomous Driving</strong><br><span>Jianhua Han, Meng Tian, Jiangtong Zhu, Fan He, Huixin Zhang, Sitong Guo, Dechang Zhu, Hao Tang, Pei Xu, Yuze Guo, Minzhe Niu, Haojie Zhu, Qichao Dong, Xuechao Yan, Siyuan Dong, Lu Hou, Qingqiu Huang, Xiaosong Jia, Hang Xu</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-11-24</div><div>2025-11-24</div><div><a href="http://arxiv.org/abs/2511.19221v1">2511.19221v1</a> / <a href="https://arxiv.org/pdf/2511.19221v1">PDF</a></div><div>cs.CV, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>自动驾驶在很大程度上依赖于准确且稳健的空间感知。许多失效案例源于感知的不准确和不稳定，特别是在长尾场景和复杂交互中。然而，当前的视觉语言模型（VLM）在空间定位和理解方面较为薄弱，因此构建在这些模型之上的视觉-语言-动作（VLA）系统表现出有限的感知和定位能力。为了应对这些挑战，我们引入了Percept-WAM，这是一个感知增强的世界感知-动作模型。它是首个将2D/3D场景理解能力隐式集成到单个视觉语言模型中的系统。Percept-WAM没有依赖问答式的空间推理，而是通过World-PV和World-BEV标记将2D/3D感知任务统一起来，这些标记同时编码了空间坐标和置信度。我们提出了一种用于密集目标感知的网格条件预测机制，结合了IoU感知评分和并行自回归解码，提升了在长尾、远距离和小目标场景下的稳定性。此外，Percept-WAM利用预训练的VLM参数保留了通用智能（如逻辑推理），并能直接输出感知结果和轨迹控制指令。实验表明，Percept-WAM在下游感知基准测试中匹配或超越了经典的检测器和分割器，在COCO 2D检测和nuScenes BEV 3D检测上分别达到了51.7和58.9的mAP。当与轨迹解码器集成时，它进一步提升了在nuScenes和NAVSIM上的规划性能，例如在NAVSIM上的PMDS指标比DiffusionDrive高出2.1。定性结果进一步突显了其强大的开放词汇表和长尾泛化能力。</td>
      <td style="width: 20%; vertical-align: top;">针对现有视觉语言模型在自动驾驶中空间定位与感知不足的问题，本文提出了Percept-WAM模型。该模型通过引入World-PV和World-BEV标记以及网格条件预测机制，在统一框架内实现了稳健的2D/3D感知与轨迹规划，并在多项基准测试中展现了优于传统方法的感知与规划性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>212. Enhancing End-to-End Autonomous Driving with Risk Semantic Distillaion from VLM</strong><br><span>Jack Qin, Zhitao Wang, Yinan Zheng, Keyu Chen, Yang Zhou, Yuanxin Zhong, Siyuan Cheng</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-11-18</div><div>2025-11-18</div><div><a href="http://arxiv.org/abs/2511.14499v1">2511.14499v1</a> / <a href="https://arxiv.org/pdf/2511.14499v1">PDF</a></div><div>cs.CV, cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">VLM, distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>自动驾驶（AD）系统在复杂驾驶场景中表现出色，但泛化能力仍是当前系统的关键瓶颈，特别是在处理未见场景或陌生传感器配置时。相关研究探索了利用视觉语言模型（VLM）来处理少样本或零样本任务。尽管前景广阔，但这些方法引入了新的挑战：产生了一个混合型自动驾驶系统，即使用两个不同的系统来规划轨迹，这可能导致不一致性。其他研究方向探讨了从VLM直接生成控制动作的视觉-语言-动作（VLA）框架，但这些端到端解决方案表现出过高的计算需求。为克服这些挑战，我们引入了风险语义蒸馏（RSD），这是一种利用VLM来增强端到端（E2E）自动驾驶主干网络训练的新型框架。通过为关键对象提供风险关注，RSD解决了泛化问题。具体而言，我们引入了一个名为RiskHead的插件模块，它将视觉语言模型中的因果风险估计蒸馏到鸟瞰图（BEV）特征中，从而产生可解释的风险关注图。这种方法使BEV特征能够学习更丰富、更精细的风险关注表示，直接增强了模型处理空间边界和风险对象的能力。通过专注于风险关注，RSD能更好地与类人驾驶行为对齐，这对在复杂和动态环境中行驶至关重要。我们在Bench2Drive基准测试上的实验证明了RSD在应对复杂和不可预测驾驶条件方面的有效性。由于RSD启用了增强的BEV表示，我们观察到感知和规划能力均得到了显著提升。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶系统在复杂环境下的泛化难题，本文提出了风险语义蒸馏（RSD）框架。该方法通过将视觉语言模型的风险知识蒸馏至BEV特征中，增强了模型对风险对象的关注与空间感知能力。实验表明，该方案在不增加推理计算负担的情况下，显著提升了自动驾驶系统的感知与规划性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>213. CorrectAD: A Self-Correcting Agentic System to Improve End-to-end Planning in Autonomous Driving</strong><br><span>Enhui Ma, Lijun Zhou, Tao Tang, Jiahuan Zhang, Junpeng Jiang, Zhan Zhang, Dong Han, Kun Zhan, Xueyang Zhang, XianPeng Lang, Haiyang Sun, Xia Zhou, Di Lin, Kaicheng Yu</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-11-17</div><div>2025-11-17</div><div><a href="http://arxiv.org/abs/2511.13297v1">2511.13297v1</a> / <a href="https://arxiv.org/pdf/2511.13297v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端规划方法是当前自动驾驶系统的既定标准，但由于臭名昭著的长尾问题（即罕见但对安全至关重要的故障案例），数据驱动方法的鲁棒性受到了影响。在这项工作中，我们探讨了最近基于扩散的视频生成方法（即世界模型）与结构化3D布局相结合，是否能够实现一个全自动流程来自我修正此类故障案例。我们首先引入了一个模拟产品经理角色的智能体，称为PM-Agent，它制定数据需求以收集与故障案例相似的数据。然后，我们使用了一个能够模拟数据收集和标注的生成模型。然而，现有的生成模型难以基于3D布局生成高保真的数据。为了解决这个问题，我们提出了DriveSora，它可以生成与PM-Agent请求的3D标注对齐的时空一致视频。我们将这些组件集成到我们的自我修正智能体系统CorrectAD中。重要的是，我们的流程是一个端到端且与模型无关的系统，可以应用于改进任何端到端规划器。在nuScenes和一个更具挑战性的内部数据集上，针对多个端到端规划器进行的评估显示，CorrectAD修正了62.5%和49.8%的故障案例，分别将碰撞率降低了39%和27%。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶端到端规划中的长尾故障问题，本文提出了CorrectAD智能体系统，通过引入PM-Agent制定数据需求并利用DriveSora生成高质量对齐视频来自动修正错误。该方法不依赖于特定模型，通过对故障案例的定向重训练显著降低了碰撞率，提升了端到端规划器的鲁棒性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>214. Decoupling Scene Perception and Ego Status: A Multi-Context Fusion Approach for Enhanced Generalization in End-to-End Autonomous Driving</strong><br><span>Jiacheng Tang, Mingyue Feng, Jiachao Liu, Yaonong Wang, Jian Pu</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-11-17</div><div>2025-11-18</div><div><a href="http://arxiv.org/abs/2511.13079v2">2511.13079v2</a> / <a href="https://arxiv.org/pdf/2511.13079v2">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>面向规划的自动驾驶模块化设计显著推动了端到端系统的发展。然而，现有架构仍然受到对自身状态（ego status）过度依赖的限制，阻碍了泛化能力和稳健的场景理解。我们确定其根本原因在于这些架构中的固有设计，使得自身状态容易被用作捷径。具体而言，在上游 BEV 编码器中过早融合自身状态，导致该强先验信息主导了下游规划模块。为了应对这一挑战，我们提出了 AdaptiveAD，这是一种基于多上下文融合策略的架构级解决方案。其核心是一个明确解耦场景感知与自身状态的双分支结构。一个分支基于多任务学习进行场景驱动推理，但特意在 BEV 编码器中排除了自身状态；另一个分支则仅基于规划任务进行自身驱动推理。随后，一个场景感知融合模块自适应地整合来自两个分支的互补决策，以形成最终的规划轨迹。为确保这种解耦不会损害多任务学习，我们引入了一种用于自身-BEV 交互的路径注意力机制，并增加了两个针对性的辅助任务：BEV 单向蒸馏和自回归在线建图。在 nuScenes 数据集上的广泛评估表明，AdaptiveAD 实现了最先进的开环规划性能。至关重要的是，它显著减轻了对自身状态的过度依赖，并在各种场景中展现了出色的泛化能力。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶中因过度依赖自身状态而导致的泛化瓶颈，本文提出了 AdaptiveAD 架构。该方法通过双分支结构明确解耦场景感知与自身状态，并通过场景感知融合模块与辅助任务机制，显著提升了系统的泛化能力与规划性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>215. Prompt-Driven Domain Adaptation for End-to-End Autonomous Driving via In-Context RL</strong><br><span>Aleesha Khurram, Amir Moeini, Shangtong Zhang, Rohan Chandra</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-11-16</div><div>2025-11-16</div><div><a href="http://arxiv.org/abs/2511.12755v1">2511.12755v1</a> / <a href="https://arxiv.org/pdf/2511.12755v1">PDF</a></div><div>cs.RO, cs.LG</div></td>
      <td style="width: 10%; vertical-align: top;">VLM, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>尽管自动驾驶领域取得了显著进展，但许多端到端系统在领域自适应（DA）方面仍面临挑战，例如将在晴朗天气下训练的策略迁移到恶劣天气条件下。文献中典型的DA策略包括在目标领域收集额外数据或重新训练模型，甚至两者并举。随着驾驶任务规模和复杂性的增加，这些策略很快变得不切实际。这些局限性促使研究界关注在推理阶段利用大语言模型（LLM）和视觉语言模型（VLM）进行的少样本和零样本提示驱动DA。这些方法通过在推理时向提示词中添加少量状态-动作轨迹（类似于上下文学习）来发挥作用。然而，这种方法存在两个局限性：(i) 目前提示驱动的DA方法仅限于检测和分割等感知任务；(ii) 它们需要专家级的少样本数据。在这项工作中，我们提出了一种新的方法，即利用上下文强化学习（ICRL）在恶劣天气下实现闭环自动驾驶的推理阶段少样本提示驱动DA。与其他提示驱动的DA方法类似，我们的方法不需要更新任何模型参数，也不需要在恶劣天气环境下额外收集数据。此外，我们的方法通过利用推理期间观察到的通用轨迹扩展到闭环驾驶，提升了提示驱动DA的技术水平。我们在CARLA模拟器上的实验表明，与最先进的提示驱动DA基线相比，ICRL在目标领域中实现了更安全、更高效且更舒适的驾驶策略。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶在恶劣天气下领域自适应困难的问题，本文提出了一种基于上下文强化学习（ICRL）的提示驱动方法。该方法无需模型微调或额外数据采集，利用推理时的通用轨迹实现闭环驾驶，实验证明其在安全性和驾驶表现上优于现有的提示驱动基线。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>216. VLA-R: Vision-Language Action Retrieval toward Open-World End-to-End Autonomous Driving</strong><br><span>Hyunki Seong, Seongwoo Moon, Hojin Ahn, Jehun Kang, David Hyunchul Shim</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-11-16</div><div>2025-11-16</div><div><a href="http://arxiv.org/abs/2511.12405v1">2511.12405v1</a> / <a href="https://arxiv.org/pdf/2511.12405v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>以端到端的方式探索开放世界场景是一项充满前景但也极具挑战的任务，因为它需要强大的泛化能力。特别是在非结构化户外环境下的端到端自动驾驶，经常会遇到训练期间未曾见过的情况。在本文中，我们提出了视觉-语言动作检索（VLA-R），这是一种开放世界端到端自动驾驶（OW-E2EAD）框架，它将开放世界感知与一种新颖的视觉-动作检索范式相结合。我们利用一个冻结的视觉-语言模型进行开放世界检测和分割，无需领域特定微调即可获得多尺度、提示引导且可解释的感知特征。一个 Q-Former 瓶颈层将细粒度的视觉表示与语言对齐的视觉特征进行聚合，从而连接了感知域和动作域。为了学习可迁移的驾驶行为，我们引入了一种视觉-动作对比学习方案，通过对齐视觉-语言嵌入和动作嵌入，实现有效的开放世界推理和动作检索。我们在真实机器人平台上的实验表明，即使在数据有限的情况下，该方法在非结构化且未见过的环境中也表现出强大的泛化能力和探索性能。补充材料中提供了演示视频。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶在开放世界和非结构化环境中面临的泛化难题，本文提出了 VLA-R 框架。该方法结合了冻结视觉-语言模型的感知能力与视觉-动作对比学习，通过动作检索范式实现了在未见环境下的有效驾驶决策。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>217. FLAD: Federated Learning for LLM-based Autonomous Driving in Vehicle-Edge-Cloud Networks</strong><br><span>Tianao Xiang, Mingjian Zhi, Yuanguo Bi, Lin Cai, Yuhao Chen</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-11-12</div><div>2025-11-12</div><div><a href="http://arxiv.org/abs/2511.09025v1">2511.09025v1</a> / <a href="https://arxiv.org/pdf/2511.09025v1">PDF</a></div><div>cs.LG</div></td>
      <td style="width: 10%; vertical-align: top;">distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>大型语言模型（LLMs）在自动驾驶（AD）领域展现了出色的数据融合与推理能力。然而，训练用于自动驾驶的LLMs面临着计算传输成本高昂以及敏感驾驶数据隐私担忧等重大挑战。联邦学习（FL）有望使自动驾驶车辆（AVs）能够在不共享原始数据的情况下协同训练模型。我们提出了基于联邦LLM的自动驾驶（FLAD），这是一种利用异构环境中AVs分布式多模态传感器数据的联邦学习框架。FLAD包含三项关键创新：（1）一种云-边-端协同架构，旨在降低通信延迟并保护数据隐私；（2）一种智能并行协同训练机制，包含通信调度算法以优化训练效率，从而利用资源不足的终端设备进行模型训练；（3）一种知识蒸馏方法，可根据异构边缘数据个性化调整LLM。此外，我们在基于NVIDIA Jetson的测试平台上对FLAD进行了原型验证，克服了资源受限设备中的CPU/GPU内存共享、动态模型分区以及容错训练等实际实施挑战。大量的实验评估表明，FLAD在高效利用分布式车载资源的同时，实现了卓越的端到端自动驾驶性能，为未来协作式自动驾驶模型训练与知识共享开辟了新途径。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶中LLM训练面临的资源受限及隐私保护挑战，该论文提出了FLAD框架。该框架采用云-边-端协同架构，通过智能并行调度与知识蒸馏技术，实现了高效的分布式协同训练。实验结果表明，该方法在保障数据隐私的同时，显著提升了资源受限环境下的自动驾驶模型性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>218. Constructing the Umwelt: Cognitive Planning through Belief-Intent Co-Evolution</strong><br><span>Shiyao Sang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-10-30</div><div>2026-02-08</div><div><a href="http://arxiv.org/abs/2511.05540v3">2511.05540v3</a> / <a href="https://arxiv.org/pdf/2511.05540v3">PDF</a></div><div>cs.RO, cs.AI, cs.CV, cs.LG, cs.NE</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>本文挑战了端到端自动驾驶中一个普遍的认识论假设，即高性能规划需要高保真的世界重建。受认知科学启发，我们提出了心理贝叶斯因果世界模型（MBCWM），并将其实现为一种新型认知计算架构：标记化意图世界模型（TIWM）。其核心哲学认为，智能并非源于像素级的客观保真度，而是源于智能体内在的意图世界与物理现实之间的“认知一致性”。通过将冯·尤克斯的“环境（Umwelt）”理论、神经集群假说和三重因果模型（结合符号演绎、概率归纳和力动力学）合成到一个端到端具身规划系统中，我们在nuPlan基准测试上证明了该范式的可行性。开环验证实验结果证实，我们的“信念-意图协同进化”机制有效提升了规划性能。关键在于，在闭环模拟中，该系统展现出了类似人类的突发认知行为，包括对地图可供性的理解、自由探索和自我恢复策略。我们确定认知一致性是核心学习机制：在长期训练过程中，信念（状态理解）和意图（未来预测）通过隐式计算回放自发形成一种自组织平衡，从而实现内在表征与物理世界可供性之间的语义对齐。TIWM为基于重建的规划器提供了一种神经符号化、认知优先的替代方案，确立了一个新的研究方向：将规划视为主动理解而非被动反应。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶中过度依赖高保真世界重建的问题，本文提出了一种基于认知科学的“标记化意图世界模型”（TIWM）。该方法通过信念与意图的协同进化机制建立认知一致性，使系统能够在闭环模拟中展现出主动理解、探索与自适应的类人认知行为。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>219. Alpamayo-R1: Bridging Reasoning and Action Prediction for Generalizable Autonomous Driving in the Long Tail</strong><br><span>NVIDIA, :, Yan Wang, Wenjie Luo, Junjie Bai, Yulong Cao, Tong Che, Ke Chen, Yuxiao Chen, Jenna Diamond, Yifan Ding, Wenhao Ding, Liang Feng, Greg Heinrich, Jack Huang, Peter Karkus, Boyi Li, Pinyi Li, Tsung-Yi Lin, Dongran Liu, Ming-Yu Liu, Langechuan Liu, Zhijian Liu, Jason Lu, Yunxiang Mao, Pavlo Molchanov, Lindsey Pavao, Zhenghao Peng, Mike Ranzinger, Ed Schmerling, Shida Shen, Yunfei Shi, Sarah Tariq, Ran Tian, Tilman Wekel, Xinshuo Weng, Tianjun Xiao, Eric Yang, Xiaodong Yang, Yurong You, Xiaohui Zeng, Wenyuan Zhang, Boris Ivanovic, Marco Pavone</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-10-30</div><div>2026-01-07</div><div><a href="http://arxiv.org/abs/2511.00088v2">2511.00088v2</a> / <a href="https://arxiv.org/pdf/2511.00088v2">PDF</a></div><div>cs.RO, cs.AI, cs.LG</div></td>
      <td style="width: 10%; vertical-align: top;">VLM, RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>通过模仿学习训练的端到端架构虽然通过扩大模型规模和数据量推动了自动驾驶的发展，但在监督数据稀疏且因果理解有限的安全关键长尾场景中，其性能依然脆弱。我们引入了Alpamayo-R1 (AR1)，这是一种将因果链推理与轨迹规划相结合的视觉-语言-动作模型 (VLA)，适用于复杂的驾驶场景。我们的方法有三个关键创新：(1) 因果链 (CoC) 数据集，通过混合自动标注和人机协同流程构建，生成与驾驶行为对齐的、具有决策依据的因果推理轨迹；(2) 模块化 VLA 架构，结合了为物理人工智能预训练的视觉-语言模型 Cosmos-Reason 和基于扩散的轨迹解码器，能够实时生成动态可行的轨迹；(3) 多阶段训练策略，利用监督微调激发推理能力，并通过强化学习 (RL) 强化推理与动作的一致性并优化推理质量。与纯轨迹基准相比，AR1 在挑战性案例中的规划准确率提高了 12%，在闭环仿真中的近距离接触率降低了 35%。强化学习后训练使推理质量提高了 45%，推理-动作一致性提高了 37%。模型从 0.5B 到 7B 参数的扩展显示出持续的性能提升。车载路测证实了其实时性能（99 毫秒延迟）及城市部署的成功。通过连接可解释的推理与精确控制，AR1 展示了一条通往 L4 级自动驾驶的实践路径。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶在长尾场景下因果理解不足的问题，本文提出了Alpamayo-R1模型，通过引入因果链推理数据集和多阶段训练策略，有效提升了决策的鲁棒性。该方法利用模块化VLA架构实现了推理与轨迹规划的深度融合，显著改善了规划准确率和闭环场景下的安全性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>220. ZTRS: Zero-Imitation End-to-end Autonomous Driving with Trajectory Scoring</strong><br><span>Zhenxin Li, Wenhao Yao, Zi Wang, Xinglong Sun, Jingde Chen, Nadine Chang, Maying Shen, Jingyu Song, Zuxuan Wu, Shiyi Lan, Jose M. Alvarez</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-10-28</div><div>2025-10-28</div><div><a href="http://arxiv.org/abs/2510.24108v1">2510.24108v1</a> / <a href="https://arxiv.org/pdf/2510.24108v1">PDF</a></div><div>cs.RO, cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶将原始传感器输入直接映射为自车轨迹，旨在避免感知模块导致的级联误差并利用丰富的语义线索。现有框架主要依赖模仿学习（IL），其效果常受限于次优的专家示范和部署过程中的协变量偏移。另一方面，强化学习（RL）虽然近期在模拟扩展方面表现出潜力，但通常局限于低维符号输入（如三维物体和地图），难以实现从原始传感器数据进行完全端到端的学习。我们提出了ZTRS（基于轨迹评分的零模仿端到端自动驾驶），一个结合了两方优势的框架：在保留传感器信息的同时利用强化学习进行鲁棒的规划。据我们所知，ZTRS是首个通过仅从奖励中学习，且直接在原始高维传感器数据上运行，从而完全摒弃模仿学习的框架。ZTRS利用离线强化学习以及我们提出的穷举策略优化（EPO），这是一种专为可枚举动作和奖励设计的策略梯度变体。ZTRS在三个基准测试中展现了强劲的性能：Navtest（通用的真实世界开环规划）、Navhard（具挑战性的真实世界和合成场景中的开环规划）以及HUGSIM（模拟闭环驾驶）。具体而言，ZTRS在Navhard上取得了最先进的结果，并在HUGSIM上优于基于模仿学习的基准方法。代码将在https://github.com/woxihuanjiangguo/ZTRS开源。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶中模仿学习依赖专家数据及强化学习难以直接处理高维输入的问题，本文提出了ZTRS框架。该方法引入了穷举策略优化（EPO），实现了在不使用模仿学习的前提下，直接从原始传感器数据进行离线强化学习训练。实验表明，ZTRS在多个驾驶基准测试中优于现有的模仿学习方法，验证了其在复杂场景下的规划性能。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>221. VR-Drive: Viewpoint-Robust End-to-End Driving with Feed-Forward 3D Gaussian Splatting</strong><br><span>Hoonhee Cho, Jae-Young Kang, Giwon Lee, Hyemin Yang, Heejun Park, Seokwoo Jung, Kuk-Jin Yoon</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-10-27</div><div>2025-10-27</div><div><a href="http://arxiv.org/abs/2510.23205v1">2510.23205v1</a> / <a href="https://arxiv.org/pdf/2510.23205v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶（E2E-AD）作为一种将感知、预测和规划统一到整体数据驱动框架中的新兴范式，展现出巨大潜力。然而，由于车辆配置的多样性，如何实现对不同相机视角的鲁棒性仍是一个尚未解决的难题。为此，我们提出了 VR-Drive，这是一种新型的 E2E-AD 框架，它通过将 3D 场景重建作为辅助任务进行联合学习，从而实现感知规划的视图合成，以解决视角泛化问题。与以往针对特定场景的合成方法不同，VR-Drive 采用前馈推理策略，支持在无需额外标注的情况下进行稀疏视图的在线训练时增强。为了进一步提高视角一致性，我们引入了视角混合记忆库以促进多视角的时序交互，并采用视角一致性蒸馏策略将知识从原始视图迁移到合成视图。VR-Drive 以完全端到端的方式进行训练，有效地减轻了合成引起的噪声，并改善了视角偏移下的规划效果。此外，我们发布了一个新的基准数据集，用于评估 E2E-AD 在新视角下的性能，从而进行全面分析。实验结果表明，VR-Drive 为端到端自动驾驶系统的实际部署提供了一种可扩展且鲁棒的解决方案。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶中不同相机视角导致的鲁棒性不足问题，本文提出了 VR-Drive 框架。该方法通过引入基于前馈 3D 高斯喷溅的辅助场景重建、视角混合记忆库及一致性蒸馏策略，有效提升了系统在视角变化下的规划性能。此外，作者还发布了相关评估数据集以支持该领域的进一步研究。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>222. VGD: Visual Geometry Gaussian Splatting for Feed-Forward Surround-view Driving Reconstruction</strong><br><span>Junhong Lin, Kangli Wang, Shunzhou Wang, Songlin Fan, Ge Li, Wei Gao</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-10-22</div><div>2025-10-22</div><div><a href="http://arxiv.org/abs/2510.19578v1">2510.19578v1</a> / <a href="https://arxiv.org/pdf/2510.19578v1">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">distillation</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>前馈式环视自动驾驶场景重建提供了快速且具有泛化能力的推理功能，其核心挑战在于如何在提升新视角质量的同时确保泛化性。由于环视图像重叠区域较少，现有方法通常难以保证新视角的几何一致性和重建质量。为了解决这一矛盾，我们提出必须显式学习几何信息，并利用所得特征来引导提升新视角的语义质量。在本文中，我们引入了“视觉高斯驾驶”（VGD），这是一种为应对上述挑战而设计的新型前馈端到端学习框架。为了实现可泛化的几何估计，我们设计了轻量级的VGGT架构变体，将预训练VGGT的几何先验高效蒸馏到几何分支中。此外，我们设计了一个融合多尺度几何标记的“高斯头”，用于预测新视角渲染的高斯参数，该头部与几何分支共享相同的补丁主干。最后，我们整合了来自几何和高斯头分支的多尺度特征，共同监督语义精炼模型，并通过特征一致性学习优化渲染质量。在nuScenes数据集上的实验表明，我们的方法在多种设置下的客观指标和主观质量方面均显著优于现有最先进的方法，验证了VGD的可扩展性与高保真环视重建能力。</td>
      <td style="width: 20%; vertical-align: top;">针对环视自动驾驶场景中几何一致性和重建质量难以兼顾的问题，本文提出了一种名为VGD的前馈端到端学习框架。通过蒸馏预训练模型的几何先验并设计高斯头，该方法利用多尺度特征实现了高保真的新视角渲染。实验证明，该模型在nuScenes数据集上表现优于当前主流方法，具有良好的泛化能力。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>223. SimpleVSF: VLM-Scoring Fusion for Trajectory Prediction of End-to-End Autonomous Driving</strong><br><span>Peiru Zheng, Yun Zhao, Zhan Gong, Hong Zhu, Shaohua Wu</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-10-20</div><div>2025-10-28</div><div><a href="http://arxiv.org/abs/2510.17191v2">2510.17191v2</a> / <a href="https://arxiv.org/pdf/2510.17191v2">PDF</a></div><div>cs.RO, cs.AI</div></td>
      <td style="width: 10%; vertical-align: top;">VLM</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶已成为实现鲁棒且智能驾驶策略的一种有前景的范式。然而，现有的端到端方法仍面临显著挑战，例如在复杂场景下决策欠佳。在本文中，我们提出了 SimpleVSF（一种简单的视觉语言模型评分融合框架），这是一种利用视觉语言模型（VLM）的认知能力和先进轨迹融合技术来增强端到端规划的新型框架。我们使用了传统评分器和新型 VLM 增强型评分器，并利用鲁棒的权重融合器进行定量聚合，以及强大的基于 VLM 的融合器进行定性、上下文感知的决策。作为 ICCV 2025 NAVSIM v2 端到端驾驶挑战赛的领先方法，我们的 SimpleVSF 框架展示了最先进的性能，在安全性、舒适性和效率之间实现了优越的平衡。</td>
      <td style="width: 20%; vertical-align: top;">针对端到端自动驾驶在复杂场景下决策能力不足的问题，本文提出了 SimpleVSF 框架。该方法结合了传统评分器与 VLM 增强评分器，通过权重融合与基于 VLM 的定性融合技术，显著提升了驾驶规划的综合性能，在 ICCV 2025 相关挑战赛中达到了业界领先水平。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>224. Vision-Centric 4D Occupancy Forecasting and Planning via Implicit Residual World Models</strong><br><span>Jianbiao Mei, Yu Yang, Xuemeng Yang, Licheng Wen, Jiajun Lv, Botian Shi, Yong Liu</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-10-19</div><div>2026-02-08</div><div><a href="http://arxiv.org/abs/2510.16729v3">2510.16729v3</a> / <a href="https://arxiv.org/pdf/2510.16729v3">PDF</a></div><div>cs.CV</div></td>
      <td style="width: 10%; vertical-align: top;">world model</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>端到端自动驾驶系统越来越依赖以视觉为中心的世界模型来理解和预测其环境。然而，这些模型的一个常见缺陷是对未来场景进行完全重构，这在冗余建模静态背景上浪费了大量能力。为了解决这个问题，我们提出了 IR-WM，这是一种专注于建模当前状态和世界演变的隐式残差世界模型。IR-WM 首先通过视觉观察建立当前状态稳健的鸟瞰图（BEV）表示。然后，它利用前一时间步的 BEV 特征作为强大的时间先验，仅预测“残差”，即基于自车动作和场景上下文的变化。为了减轻随时间推移产生的误差累积，我们进一步应用了一个对齐模块来校准语义和动态的不对齐。此外，我们研究了不同的预测与规划耦合方案，并证明了由世界模型生成的隐式未来状态显著提高了规划精度。在 nuScenes 基准测试中，IR-WM 在 4D 占用预测和轨迹规划方面均取得了顶尖性能。</td>
      <td style="width: 20%; vertical-align: top;">针对现有世界模型在处理静态背景时效率低下的问题，该论文提出了一种隐式残差世界模型（IR-WM），通过仅建模动态变化来提高预测效率。该方法利用时间先验和对齐模块来增强预测的稳健性，并结合隐式未来状态预测提升了自动驾驶轨迹规划的准确性。</td>
    </tr>
    <tr>
      <td style="width: 23%; vertical-align: top;"><strong>225. VDRive: Leveraging Reinforced VLA and Diffusion Policy for End-to-end Autonomous Driving</strong><br><span>Ziang Guo, Zufeng Zhang</span></td>
      <td style="width: 13%; vertical-align: top;"><div>2025-10-17</div><div>2026-02-10</div><div><a href="http://arxiv.org/abs/2510.15446v2">2510.15446v2</a> / <a href="https://arxiv.org/pdf/2510.15446v2">PDF</a></div><div>cs.RO</div></td>
      <td style="width: 10%; vertical-align: top;">RL</td>
      <td style="width: 34%; vertical-align: top;"><strong>中文摘要</strong><br>在自动驾驶中，动态环境和边缘案例对自动驾驶车辆的状态理解和决策稳健性提出了巨大挑战。我们引入了 VDRive，这是一种用于端到端自动驾驶的新型流程，通过显式建模状态-动作映射来应对这些挑战，从而实现可解释且稳健的决策。通过利用视觉语言动作模型 (VLA) 的先进状态理解能力以及基于生成式扩散策略的动作头，VDRive 从情境和几何层面引导驾驶行为。在情境层面，VLA 通过标记生成预训练来预测未来观测，其中观测值由条件向量量化变分自编码器 (CVQ-VAE) 表示为离散代码；在几何层面，我们对 VLA 进行强化学习微调，以根据当前驾驶条件预测未来的轨迹和动作。VLA 为动作策略头提供当前状态标记和预测的状态标记，以生成分层动作和轨迹。在策略训练过程中，学习到的评论家 (critic) 会评估策略生成的动作并提供基于梯度的反馈，从而形成一个支持基于强化学习的策略训练框架的演员-评论家 (actor-critic) 结构。实验表明，VDRive 在 Bench2Drive 闭环基准测试和 nuScenes 开环规划任务中均达到了最先进的性能。</td>
      <td style="width: 20%; vertical-align: top;">针对自动驾驶在动态环境下决策稳健性的难题，本文提出了 VDRive 端到端自动驾驶框架。该方法结合了视觉语言动作模型 (VLA) 的感知能力与扩散策略，并引入强化学习进行微调，实现了更具解释性和鲁棒性的轨迹与动作生成。实验结果证明，该模型在 Bench2Drive 和 nuScenes 等关键基准测试中均展现了领先性能。</td>
    </tr>
  </tbody>
</table>
