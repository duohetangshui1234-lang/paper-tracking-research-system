# 第 1 阶段：关键词解释与历史谱系

论文：Tao Wang, Tonghui Dou, Ke Xu, "Photonic Integrated Stream Cipher Using on-Chip Diffractive Metasurfaces", *Laser & Photonics Reviews*, 2026, 20:e02184. DOI: [10.1002/lpor.202502184](https://doi.org/10.1002/lpor.202502184)

本阶段只建立“入口关键词表”和“文献谱系图”。本文的完整问题链、方法链、图表证据链和贡献判断暂不展开，留到第 2 阶段以后处理。

## 0. 工作对象边界

本阶段读取：

- 论文题名、作者关键词、摘要、引言中与关键词和参考文献有关的线索；
- 论文参考文献列表；
- 少量外部核验文献的 DOI / 出版页面。

本阶段更新：

- 入口关键词表；
- 文献谱系图；
- 问题集中的“待核实问题”；
- 建议关键词学习顺序。

本阶段不更新：

- 故事链；
- 方法链；
- 主张-证据矩阵。

证据类型说明：

- 论文内部证据：题名、作者关键词、摘要、引言、图 1 文字线索和参考文献列表。
- 外部文献证据：用于核验不在本文参考文献中的经典入口文献，例如 Shannon 1949、Refregier & Javidi 1995、Soref 2006、Yu 2011、Lin 2018。
- 我的推断：将 `optical interconnects / optical I/O`、`optical encryption`、`photonic integrated stream cipher` 补充为入口关键词，是基于题名、摘要和引言中的概念密度，不是作者关键词列表直接给出。

## 1. 关键词来源

关键词状态：作者关键词 + Agent 补充关键词。

作者关键词完整列表：

1. `diffractive metasurfaces`
2. `silicon photonics`

本阶段重点分析关键词：

- `silicon photonics`，即硅光子学。来源为作者关键词；属于器件平台 / 制造生态入口。它帮助读者理解本文为什么强调 SOI 平台、MPW 工艺、片上调制器、光栅耦合、封装兼容和晶圆级制造。
- `optical interconnects / optical I/O`，即光互连 / 光 I/O。来源为 Agent 推断；属于应用场景 / 问题族入口。它解释本文为什么把“芯片间数据安全”放在光通信和 AI 集群互连背景中。
- `optical encryption`，即光学加密。来源为 Agent 推断；属于方法族 / 应用任务入口。它帮助读者理解本文与自由空间图像加密、散射加密、超表面加密和通信流加密之间的关系。
- `diffractive metasurfaces`，即衍射超表面。来源为作者关键词；属于核心技术对象 / 物理机制入口。它是理解片上复杂光场映射和扰乱机制的入口。
- `photonic integrated stream cipher`，即光子集成流密码。来源为题名、摘要和正文反复出现的 `PISC`；属于系统功能 / 加密体制入口。它连接“流密码”和“光子集成器件”两条知识线。

未选入重点分析的作者关键词：无。两个作者关键词都适合作为入门关键词。

## 2. 关键词逐个解释与文献谱系

### 关键词 1：`silicon photonics`，即硅光子学

#### 关键词解释

- 直接含义：在硅或硅基材料平台上实现光波导、调制、探测、耦合、复用和集成光路。
- 领域层面的含义：它把微电子制造工艺和光通信 / 光计算器件结合起来，使光学功能能够进入芯片、封装和晶圆级制造流程。
- 概念类型：器件平台 / 制造生态。
- 为什么它是入口关键词：本文的器件、封装、调制器、波导、光栅耦合器、MPW 流片和工艺兼容性都依赖硅光子学背景。
- 初学者应先理解：SOI 波导、片上调制器、光栅耦合、CMOS / 硅光工艺兼容性，以及为什么硅光适合高带宽低能耗互连。
- 说明：该关键词在本文中的确切角色将在第 2 阶段及后续阶段澄清。

#### 奠基性文献：这个关键词从哪里来

##### 文献 1：`The Past, Present, and Future of Silicon Photonics`，R. Soref，2006

链接 / DOI：[10.1109/JSTQE.2006.883151](https://doi.org/10.1109/JSTQE.2006.883151)

核实状态：外部核验。

这篇文献系统回顾了硅光子学的发展历史、核心器件路线和未来方向，适合作为硅光子学入门的奠基性综述入口。它和本文关键词的关系在于：本文并不是在任意光学平台上做加密，而是在硅光平台上把调制、波导、无源结构、超表面和封装接口组织为一个片上系统。读者阅读这篇文献时应关注“为什么光子器件可以放到硅片上”以及“硅平台的制造兼容性为什么重要”。

#### 发展性文献 / 综述：这个关键词如何成为一个研究方向

##### 文献 1：`Silicon-based on-chip Multiplexing Technologies and Devices for Peta-bit Optical Interconnects`，D. Dai and J. E. Bowers，2014

链接 / DOI：[10.1515/nanoph-2013-0021](https://doi.org/10.1515/nanoph-2013-0021)

核实状态：论文参考文献 #5。

这篇综述把硅基片上复用技术、器件和 peta-bit 级光互连需求联系起来。它推动了硅光子学从“单个器件平台”走向“高容量互连系统平台”的理解。对当前论文来说，它补上了一个重要背景：为什么作者会把光子器件的高速传输能力和互连层安全问题放在一起讨论。

##### 文献 2：`Roadmapping the next Generation of Silicon Photonics`，S. Shekhar et al.，2024

链接 / DOI：[10.1038/s41467-024-44750-0](https://doi.org/10.1038/s41467-024-44750-0)

核实状态：论文参考文献 #3。

这篇路线图梳理了下一代硅光子学在通信、计算、封装、异构集成和制造生态中的发展方向。它适合作为继续阅读文献，因为本文强调的“光 I/O package 内部实现加密”正落在硅光从单器件走向封装级系统的语境中。

#### 近期代表性文献：这个关键词现在发展到哪里

##### 文献 1：`Massively Scalable Kerr Comb-driven Silicon Photonic Link`，A. Rizzo et al.，2023

链接 / DOI：[10.1038/s41566-023-01244-7](https://doi.org/10.1038/s41566-023-01244-7)

谨慎标签：近期代表性工作。

核实状态：论文参考文献 #4。

这篇文献展示了由 Kerr comb 驱动的可扩展硅光链路，体现了硅光链路向高带宽、可扩展互连方向推进。它和当前论文的潜在关系在于：当前论文关注的是安全数据传输，而这类高容量硅光链路说明了“需要被保护的数据通道”正在快速扩大。

##### 文献 2：`Three-dimensional Photonic Integration for Ultra-low-energy, High-bandwidth Interchip Data Links`，S. Daudlin et al.，2025

链接 / DOI：[10.1038/s41566-025-01633-0](https://doi.org/10.1038/s41566-025-01633-0)

谨慎标签：近期代表性工作。

核实状态：论文参考文献 #2。

这篇文献展示面向芯片间数据链路的三维光子集成，代表硅光和封装技术正向低能耗、高带宽的 interchip data links 推进。读者可以借它理解本文为什么反复提到 optical I/O package 和 secure inter-chip data communications。

#### 关键词发展链条

早期阶段：硅光子学首先解决的是把光波导、调制、探测和耦合等功能搬到硅基平台上。

形成阶段：SOI 平台和 CMOS 兼容工艺让硅光器件具备规模制造可能。

发展阶段：复用、调制、片上互连和晶圆级制造成为重点。

近期阶段：硅光进一步进入光 I/O、AI 集群互连、封装内集成和异构系统。

这条发展链条对阅读当前论文的帮助是：先理解硅光子学，才能理解本文为什么强调“无额外电子电路、被动传播、MPW 工艺兼容、封装内实现”。

### 关键词 2：`optical interconnects / optical I/O`，即光互连 / 光 I/O

#### 关键词解释

- 直接含义：用光信号而不是纯电信号在芯片、板级、机架或数据中心内部传输数据。
- 领域层面的含义：AI 加速、多芯片系统和高性能计算需要更高带宽、更低延迟、更低能耗的数据搬运，光互连是重要路线之一。
- 概念类型：应用场景 / 问题族。
- 为什么它是入口关键词：本文的加密需求不是孤立提出的，而是由大规模互连带来的攻击面扩大、窃听和篡改风险推动。
- 初学者应先理解：带宽、延迟、能耗、chiplet / multi-core 系统、光 I/O 封装，以及互连层安全风险。
- 说明：该关键词在本文中的确切角色将在第 2 阶段及后续阶段澄清。

#### 奠基性文献：这个关键词从哪里来

##### 文献 1：`Silicon-based on-chip Multiplexing Technologies and Devices for Peta-bit Optical Interconnects`，D. Dai and J. E. Bowers，2014

链接 / DOI：[10.1515/nanoph-2013-0021](https://doi.org/10.1515/nanoph-2013-0021)

核实状态：论文参考文献 #5。

这篇综述是理解片上光互连技术的基础入口之一。它梳理了硅基复用技术如何服务于 peta-bit 级互连目标，把“硅光平台”和“互连带宽瓶颈”连接起来。对当前论文来说，它提供了一个前提：如果互连层的数据量和速度持续上升，那么在互连层内部做安全处理就会变得有工程意义。

##### 文献 2：`In-datacenter Performance Analysis of a Tensor Processing Unit`，N. P. Jouppi et al.，2017

链接 / DOI：[10.1145/3079856.3080246](https://doi.org/10.1145/3079856.3080246)

核实状态：论文参考文献 #1。

这不是光互连本身的奠基文献，而是本文引言用来建立 AI 计算负载和多核心协同背景的基础文献。它帮助读者理解为什么现代计算系统会产生强烈的数据搬运需求，从而间接解释光互连和光 I/O 为什么成为当前论文的问题场景。

#### 发展性文献 / 综述：这个关键词如何成为一个研究方向

##### 文献 1：`Roadmapping the next Generation of Silicon Photonics`，S. Shekhar et al.，2024

链接 / DOI：[10.1038/s41467-024-44750-0](https://doi.org/10.1038/s41467-024-44750-0)

核实状态：论文参考文献 #3。

这篇路线图把硅光子学放到下一代通信、计算和封装生态中讨论。它推动读者把光互连理解为系统工程问题，而不只是单个波导或调制器问题。本文中的 optical I/O package 语境可以从这里补背景。

##### 文献 2：`Security of Electrical, Optical, and Wireless on-chip Interconnects: A Survey`，H. Weerasena and P. Mishra，2024

链接 / DOI：[10.1145/3631117](https://doi.org/10.1145/3631117)

核实状态：论文参考文献 #6。

这篇综述直接讨论电、光、无线片上互连的安全问题。它和当前关键词的关系最直接：它把互连从“性能瓶颈”扩展为“安全攻击面”。读者可以借它区分互连性能问题和互连安全问题。

#### 近期代表性文献：这个关键词现在发展到哪里

##### 文献 1：`Massively Scalable Kerr Comb-driven Silicon Photonic Link`，A. Rizzo et al.，2023

链接 / DOI：[10.1038/s41566-023-01244-7](https://doi.org/10.1038/s41566-023-01244-7)

谨慎标签：近期代表性工作。

核实状态：论文参考文献 #4。

这篇工作展示可扩展 Kerr comb 驱动硅光链路，是高带宽硅光互连生态中的代表。它不直接解决加密问题，但说明高通量互连链路正在变成真实系统目标。

##### 文献 2：`Three-dimensional Photonic Integration for Ultra-low-energy, High-bandwidth Interchip Data Links`，S. Daudlin et al.，2025

链接 / DOI：[10.1038/s41566-025-01633-0](https://doi.org/10.1038/s41566-025-01633-0)

谨慎标签：近期代表性工作。

核实状态：论文参考文献 #2。

这篇文献面向芯片间数据链路展示三维光子集成，和当前论文的 inter-chip secure communication 场景高度相邻。它帮助读者理解本文的应用场景不是传统长距离光通信，而是封装和芯片间数据搬运。

##### 文献 3：`Secure Optical Interconnects Using Orbital Angular Momentum Beams Multiplexing/Multicasting`，Y. Zhao et al.，2023

链接 / DOI：[10.1117/1.APN.3.1.016004](https://doi.org/10.1117/1.APN.3.1.016004)

谨慎标签：相关近期工作。

核实状态：论文参考文献 #7。

这篇文献把 secure optical interconnects 作为明确问题来处理，说明“光互连安全”已经不是当前论文单独提出的孤立语境。它适合作为理解安全互连问题族的补充阅读。

#### 关键词发展链条

早期阶段：计算系统性能提升主要关注算力和电互连瓶颈。

形成阶段：硅光和复用技术被引入片上 / 芯片间高带宽链路。

发展阶段：光互连从实验链路走向可扩展封装和数据中心场景。

近期阶段：AI 集群、chiplet 和光 I/O 让互连层安全成为更具体的问题。

这条发展链条对阅读当前论文的帮助是：它解释了本文为什么不是只做一个“有趣的光学器件”，而是在高速 chip interconnect 的安全语境中提出问题。

### 关键词 3：`optical encryption`，即光学加密

#### 关键词解释

- 直接含义：利用光的相位、振幅、偏振、波长、散射、衍射或空间模式等自由度对信息进行隐藏、扰乱或编码。
- 领域层面的含义：光学系统可以天然并行处理二维或多维信息，长期用于图像安全、全息加密、散射加密和超表面加密。
- 概念类型：方法族 / 应用任务。
- 为什么它是入口关键词：本文把光场扰乱用于数据流加密；如果不理解光学加密传统，很难判断本文与自由空间图像加密、超表面加密和通信流加密的差别。
- 初学者应先理解：双随机相位编码、空间光调制器、散射介质、全息加密、超表面信息编码，以及图像加密和流数据加密的差异。
- 说明：该关键词在本文中的确切角色将在第 2 阶段及后续阶段澄清。

#### 奠基性文献：这个关键词从哪里来

##### 文献 1：`Optical Image Encryption Based on Input Plane and Fourier Plane Random Encoding`，P. Refregier and B. Javidi，1995

链接 / DOI：[10.1364/OL.20.000767](https://doi.org/10.1364/OL.20.000767)

核实状态：外部核验。

这篇文献提出双随机相位编码框架，是光学图像加密的重要早期入口。它和当前关键词的关系在于：它展示了“用光学传播和相位扰乱隐藏信息”的基本思想。读者读它时应重点关注随机相位、傅里叶平面和光学变换如何共同构造加密映射。

##### 文献 2：`Optical Image Encryption by Random Shifting in Fractional Fourier Domains`，B. Hennelly and J. T. Sheridan，2003

链接 / DOI：[10.1364/OL.28.000269](https://doi.org/10.1364/OL.28.000269)

核实状态：论文参考文献 #15。

这篇文献把分数傅里叶域随机变换用于图像加密，是经典光学图像加密路线的一部分。本文引言将其放在 optical image encryption 文献群中，因此它适合帮助读者理解早期光学加密为什么主要围绕图像和空间光场展开。

#### 发展性文献 / 综述：这个关键词如何成为一个研究方向

##### 文献 1：`Addressable Metasurfaces for Dynamic Holography and Optical Information Encryption`，J. Li et al.，2018

链接 / DOI：[10.1126/sciadv.aar6768](https://doi.org/10.1126/sciadv.aar6768)

核实状态：论文参考文献 #24。

这篇文献把可寻址超表面用于动态全息和光学信息加密。它推动了光学加密从传统自由空间元件走向可设计、薄层化和可控制的超表面器件。读者可以借它理解为什么 metasurface 会成为信息加密的重要硬件对象。

##### 文献 2：`Reprogrammable Meta-hologram for Optical Encryption`，G. Qu et al.，2020

链接 / DOI：[10.1038/s41467-020-19312-9](https://doi.org/10.1038/s41467-020-19312-9)

核实状态：论文参考文献 #22。

这篇文献展示可重编程 meta-hologram 用于光学加密，代表超表面加密从静态编码走向可调 / 可编程。它适合继续阅读，因为当前论文也关注“映射规则”和“可替换密钥”，只是其具体系统形态要等后续阶段验证。

##### 文献 3：`Cryptography Metasurface for One-Time-Pad Encryption and Massive Data Storage`，Z. Li et al.，2022

链接 / DOI：[10.1002/lpor.202200113](https://doi.org/10.1002/lpor.202200113)

核实状态：论文参考文献 #23。

这篇文献把 cryptography metasurface、一次一密和大容量数据存储联系起来。它显示超表面已经被用作更明确的密码学叙事对象。对当前论文来说，它是理解“超表面加密”这个背景方向的有用补充，但不能直接等同为本文方法的前身。

#### 近期代表性文献：这个关键词现在发展到哪里

##### 文献 1：`High-security Learning-based Optical Encryption Assisted by Disordered Metasurface`，Z. Yu et al.，2024

链接 / DOI：[10.1038/s41467-024-46946-w](https://doi.org/10.1038/s41467-024-46946-w)

谨慎标签：相关近期工作。

核实状态：论文参考文献 #17。

这篇工作结合无序超表面和学习方法进行高安全光学加密，和当前论文共享“复杂光场响应产生扰乱”的思想背景。它适合作为比较自由空间 / 无序超表面加密与片上流密码的近期文献。

##### 文献 2：`Large-scale Scattering-augmented Optical Encryption`，L. Bian et al.，2024

链接 / DOI：[10.1038/s41467-024-54168-3](https://doi.org/10.1038/s41467-024-54168-3)

谨慎标签：相关近期工作。

核实状态：论文参考文献 #16。

这篇工作利用散射增强实现大规模光学加密，说明“复杂散射 / 衍射响应用于信息扰乱”仍是近期活跃方向。读者可以用它建立直觉：光学复杂介质可以把可读信息变成难以识别的输出分布。

##### 文献 3：`Sparse Point Spread Function-based Multi-image Optical Encryption`，N. Xu et al.，2025

链接 / DOI：[10.1038/s42005-025-02105-1](https://doi.org/10.1038/s42005-025-02105-1)

谨慎标签：近期代表性工作。

核实状态：论文参考文献 #12。

这篇文献用稀疏点扩散函数实现多图像光学加密，代表图像域光学加密仍在发展。它对当前论文的帮助主要是提供对照：本文讨论的是 bit / stream 层面的加密系统，而不是只在图像域展示加密效果。

#### 关键词发展链条

早期阶段：光学加密主要从图像加密开始，典型思路是随机相位、傅里叶域编码和光学变换。

形成阶段：SLM、散射介质和全息方法扩展了可用自由度。

发展阶段：超表面进入光学信息加密，提供更薄、更集成、更可设计的光场调控器件。

近期阶段：学习辅助、散射增强、稀疏 PSF 和可重编程超表面等方法提升复杂性和可扩展性。

这条发展链条对阅读当前论文的帮助是：读者会看到，本文借用了光学加密中“光场复杂扰乱”的思想，但把目标从自由空间图像加密推进到片上数据流加密。

### 关键词 4：`diffractive metasurfaces`，即衍射超表面

#### 关键词解释

- 直接含义：由亚波长结构单元组成、可控制入射光振幅和相位，并通过衍射传播形成目标光场分布的超表面。
- 领域层面的含义：衍射超表面把“光场调控”和“计算 / 映射功能”压缩到薄层或片上结构中，可用于波前整形、成像、光计算、模式变换和信息处理。
- 概念类型：核心技术对象 / 物理机制。
- 为什么它是入口关键词：本文加密的物理基础是多层片上超表面对光场进行复杂衍射扰乱；不理解衍射超表面，就无法理解 PISC 的物理实现。
- 初学者应先理解：meta-atom、相位 / 振幅响应、波前整形、衍射传播、多层级联、输出平面采样。
- 说明：该关键词在本文中的确切角色将在第 2 阶段及后续阶段澄清。

#### 奠基性文献：这个关键词从哪里来

##### 文献 1：`Light Propagation With Phase Discontinuities: Generalized Laws of Reflection and Refraction`，N. Yu et al.，2011

链接 / DOI：[10.1126/science.1210713](https://doi.org/10.1126/science.1210713)

核实状态：外部核验。

这篇文献提出用相位突变调控光传播的广义反射 / 折射规律，是理解超表面波前调控的基础入口。它帮助读者理解亚波长结构如何通过局部相位响应改变光传播方向和波前。

##### 文献 2：`All-optical Machine Learning Using Diffractive Deep Neural Networks`，X. Lin et al.，2018

链接 / DOI：[10.1126/science.aat8084](https://doi.org/10.1126/science.aat8084)

核实状态：外部核验。

这篇文献展示多层衍射结构执行光学推理。它不是本文直接引用的片上超表面文献，但适合作为“多层衍射结构通过传播完成映射 / 计算”的概念入口。读者可以借它建立一个关键直觉：光的传播过程本身可以承担部分映射功能。

#### 发展性文献 / 综述：这个关键词如何成为一个研究方向

##### 文献 1：`On-chip Wavefront Shaping With Dielectric Metasurface`，Z. Wang et al.，2019

链接 / DOI：[10.1038/s41467-019-11578-y](https://doi.org/10.1038/s41467-019-11578-y)

核实状态：论文参考文献 #38。

这篇文献把介质超表面波前调控带入片上平台，是理解 `on-chip diffractive metasurfaces` 的重要前置文献。它推动读者从自由空间超表面转向片上波导 / 芯片环境中的光场整形。

##### 文献 2：`Space-efficient Optical Computing With an Integrated Chip Diffractive Neural Network`，H. H. Zhu et al.，2022

链接 / 引用：*Nature Communications* 13:1044。

核实状态：论文参考文献 #36；DOI 仍需进一步核实。

这篇文献展示集成芯片衍射神经网络用于光计算。它与当前关键词的关系在于：它说明片上衍射结构可以执行计算型映射。读者阅读时应关注“空间紧凑的片上衍射结构如何形成可用输出”。

##### 文献 3：`Large-scale Neuromorphic Optoelectronic Computing With a Reconfigurable Diffractive Processing Unit`，T. Zhou et al.，2021

链接 / DOI：[10.1038/s41566-021-00796-w](https://doi.org/10.1038/s41566-021-00796-w)

核实状态：论文参考文献 #37。

这篇文献展示可重构衍射处理单元用于大规模神经形态光电计算。它说明衍射处理不只是静态光学元件，也可以进入可重构的信息处理系统。

#### 近期代表性文献：这个关键词现在发展到哪里

##### 文献 1：`Multimodal Deep Learning Using on-chip Diffractive Optics With in Situ Training Capability`，J. Cheng et al.，2024

链接 / DOI：[10.1038/s41467-024-50677-3](https://doi.org/10.1038/s41467-024-50677-3)

谨慎标签：近期代表性工作。

核实状态：论文参考文献 #32。

这篇工作用片上衍射光学实现多模态深度学习和原位训练，体现片上衍射结构的可训练、可设计能力。它帮助读者理解本文的 metasurface 设计优化背景。

##### 文献 2：`Scalable on-chip Diffractive Speckle Spectrometer With High Spectral Channel Density`，Z. Zhang et al.，2025

链接 / DOI：[10.1038/s41377-025-01797-y](https://doi.org/10.1038/s41377-025-01797-y)

谨慎标签：近期代表性工作。

核实状态：论文参考文献 #30。

这篇文献用片上衍射 speckle 实现高通道密度光谱仪，和当前论文共享“复杂衍射响应 + 采样 / 解码”的思想。它能帮助读者理解复杂光场响应如何变成可用功能。

##### 文献 3：`Diffraction-Driven Parallel Convolution Processing With Integrated Photonics`，Y. Huang et al.，2025

链接 / DOI：[10.1002/lpor.202400972](https://doi.org/10.1002/lpor.202400972)

谨慎标签：近期代表性工作。

核实状态：论文参考文献 #31。

这篇文献用集成光子平台实现衍射驱动的并行卷积处理，表明片上衍射可用于高速并行信息处理。它对当前论文的帮助是建立“以光速传播完成映射”的背景直觉。

#### 关键词发展链条

早期阶段：超表面研究首先解决亚波长结构如何控制相位、振幅和波前。

形成阶段：多层衍射结构被用于光学计算、分类和复杂映射。

发展阶段：衍射超表面进入集成芯片平台，实现片上波前整形和计算。

近期阶段：片上衍射光学被用于多任务处理、光谱感知、卷积、深度学习和信息处理。

这条发展链条对阅读当前论文的帮助是：本文把“片上衍射结构可实现复杂映射”的能力转用于加密，而不是分类或光谱测量。

### 关键词 5：`photonic integrated stream cipher`，即光子集成流密码

#### 关键词解释

- 直接含义：在光子集成芯片或光 I/O 封装内实现的流式加密系统，使数据流在光域传播时完成加密或相关映射。
- 领域层面的含义：它试图把传统流密码的逐 bit / byte 数据流加密与光子器件的高速、低延迟、低功耗传播结合。
- 概念类型：系统功能 / 加密体制。
- 为什么它是入口关键词：这是题名中的核心对象，决定本文不是只做超表面器件，也不是只做图像光学加密，而是面向互连数据流的光子集成安全系统。
- 初学者应先理解：流密码、密钥、明文 / 密文映射、bit-level encryption、光域调制、阈值判决、光子集成器件。
- 说明：该关键词作为独立成熟术语的程度仍需后续核实；其在本文中的确切角色将在第 2 阶段及后续阶段澄清。

#### 奠基性文献：这个关键词从哪里来

##### 文献 1：`Communication Theory of Secrecy Systems`，C. E. Shannon，1949

链接 / DOI：[10.1002/j.1538-7305.1949.tb00928.x](https://doi.org/10.1002/j.1538-7305.1949.tb00928.x)

核实状态：外部核验。

这不是光子集成文献，而是保密通信和密码系统的信息论基础。它适合作为本关键词的基础入口，因为读者需要先把“光学扰乱”与“密码学安全”区分开。后续阶段需要检查本文的安全性主张是否是密码学意义上的安全，还是主要来自物理映射复杂性和实验扰乱效果。

##### 文献 2：`QAM Quantum Stream Cipher Using Digital Coherent Optical Transmission`，M. Nakazawa et al.，2014

链接 / DOI：[10.1364/OE.22.004098](https://doi.org/10.1364/OE.22.004098)

核实状态：论文参考文献 #11。

这篇文献在相干光传输中展示 QAM quantum stream cipher，是光通信流密码背景中的早期代表之一。它帮助读者理解“stream cipher”如何进入光通信语境，但它和本文的片上无源超表面路线不同。

#### 发展性文献 / 综述：这个关键词如何成为一个研究方向

##### 文献 1：`Mode-Oriented Permutation Cipher Encryption and Passive Signal Switching Based on Multiobjective Optimized Silicon Subwavelength Metastructures`，H. Jia et al.，2020

链接 / DOI：[10.1021/acsphotonics.0c00640](https://doi.org/10.1021/acsphotonics.0c00640)

核实状态：论文参考文献 #27。

谨慎标签：可能的直接前身，需第 5 阶段结合引言精读确认。

这篇文献用硅亚波长结构实现模式导向的置换加密和无源信号切换。本文引言把它作为 compact passive meta-waveguide 方案来讨论，因此它是理解“无源片上结构用于加密 / 置换”的重要文献。读者应关注它如何把 bit 序列分块、编码到模式并通过模式交换改变顺序。

##### 文献 2：`On-chip Silicon Photonic Microring Processor Lights up Optical Image Encryption`，Z. Zhao et al.，2024

链接 / DOI：[10.1364/OL.525962](https://doi.org/10.1364/OL.525962)

核实状态：论文参考文献 #26。

这篇文献用片上硅光微环处理器实现光学图像加密。本文引言将其作为 on-chip stream cipher / image encryption 相关前置工作讨论。它说明片上硅光结构可以承担加密处理功能，但其多激光源和数字域解密等细节需要在后续阶段与本文路线比较。

#### 近期代表性文献：这个关键词现在发展到哪里

##### 文献 1：`Device-compatible Ultra-high-order Quantum Noise Stream Cipher Based on Delta-sigma Modulator and Optical Chaos`，H. Luo et al.，2024

链接 / DOI：[10.1038/s44172-024-00171-x](https://doi.org/10.1038/s44172-024-00171-x)

谨慎标签：相关近期工作。

核实状态：论文参考文献 #9。

这篇文献将 delta-sigma 调制和光混沌用于量子噪声流密码，代表高速光通信安全中的另一条路线。它适合作为本文路线的对照：本文不是依赖混沌光源或量子噪声，而是依赖片上衍射超表面映射。

##### 文献 2：`High-speed Secure Stream Cipher Using Synchronized Chaos and the RC4 Algorithm for Optical Communications`，C. Xue et al.，2025

链接 / DOI：[10.1364/OE.545721](https://doi.org/10.1364/OE.545721)

谨慎标签：相关近期工作。

核实状态：论文参考文献 #8。

这篇文献结合同步混沌和 RC4 算法实现高速安全流密码，代表光通信流密码中“混沌 + 算法”的路线。它可作为本文“避免电子域开销、通过光传播加密”这一主张的背景对照，但具体优劣需要后续阶段依据方法和实验来判断。

##### 文献 3：`Photonic logic tensor computing Beyond Tbit/s per core`，W. Zhang et al.，2025

链接 / DOI：[10.1364/OPTICA.557867](https://doi.org/10.1364/OPTICA.557867)

谨慎标签：当前研究语境。

核实状态：论文参考文献 #28。

这篇文献展示可编程光逻辑与光子张量计算，并被本文引言作为 reconfigurable photonic tensor logic core 相关工作提及。它和本文共同处在“光子集成逻辑 / 加密”语境中，有助于比较可编程 MRM / MZI 路线与无源 metasurface 路线。

#### 关键词发展链条

早期阶段：密码学建立明文、密文、密钥和保密通信的基本框架。

形成阶段：流密码被用于高速通信，光通信场景进一步探索量子噪声和混沌光源。

发展阶段：片上硅光器件开始用于加密、置换、图像处理或模式交换。

近期阶段：研究正在尝试把流式加密、可编程光子逻辑和无源片上结构放入高速互连链路。

这条发展链条对阅读当前论文的帮助是：读者需要同时保持两个判断，本文是光子集成器件论文，也是加密系统论文；后续阶段要分别检查它的“光学实现优势”和“密码安全性”由什么证据支持。

## 3. 关键词学习顺序建议

注意：这是关键词学习顺序，不是本文论文主线。

1. 先学 `silicon photonics`，即硅光子学。原因：建立平台、工艺、片上器件和封装直觉。
2. 再学 `optical interconnects / optical I/O`，即光互连 / 光 I/O。原因：理解高速互连为什么需要安全机制。
3. 再学 `optical encryption`，即光学加密。原因：知道光学系统怎样隐藏或扰乱信息。
4. 再学 `diffractive metasurfaces`，即衍射超表面。原因：理解片上衍射结构如何产生复杂映射。
5. 最后学 `photonic integrated stream cipher`，即光子集成流密码。原因：把密码体制、光域传播、片上器件和互连应用连接起来。

## 4. 待核实问题

1. 问题：本文声称的 “a new prospect for optical encryption for the first time” 具体指“片上衍射超表面用于光流密码”，还是更宽泛的 “metasurface optical encryption”？
   为什么需要核实：Stage 1 只能定位文献谱系，不能判断 novelty 边界。
   建议检索词：`on-chip diffractive metasurface optical stream cipher first`, `photonic integrated stream cipher metasurface`.

2. 问题：`photonic integrated stream cipher` 是否已有稳定定义，还是本文为系统命名的工程性概念？
   为什么需要核实：如果术语尚未成熟，后续阶段应把它当作作者构造的系统概念，而不是成熟独立领域。
   建议检索词：`photonic integrated stream cipher`, `on-chip stream cipher silicon photonics`, `passive photonic stream cipher`.

3. 问题：本文的安全性是由 bit mapping 和物理器件复杂性支持，还是包含密码学安全分析？
   为什么需要核实：光学扰乱不必然等于密码学意义上的安全，后续第 3 到第 5 阶段需要特别检查。
   建议检索词：`optical encryption cryptographic security analysis metasurface`, `physical layer optical encryption stream cipher security`.

4. 问题：作者提到可通过增加端口数扩展 key length / mapping complexity；这个扩展性是否只在 Supporting Information 中通过设计示例说明？
   为什么需要核实：Stage 1 不能直接判断可扩展性强弱，需要后续读讨论、图表和补充材料。
   建议检索词：`PISC mapping rule port number key length`, `lpor.202502184 supporting information Note S3`.

5. 问题：本文使用光域加密，但仍涉及 SerDes、调制器、阈值判决和电域接收。哪些步骤是真正 all-optical / passive，哪些步骤仍依赖电域？
   为什么需要核实：这会影响后续对系统优势和工程边界的判断。
   建议检索词：`optical I/O package passive metasurface encryption SerDes thresholding`.

## 5. 中间工作区更新

本阶段更新：

- 已选重点关键词：
  - `silicon photonics`，即硅光子学；
  - `optical interconnects / optical I/O`，即光互连 / 光 I/O；
  - `optical encryption`，即光学加密；
  - `diffractive metasurfaces`，即衍射超表面；
  - `photonic integrated stream cipher`，即光子集成流密码。

- 关键词基本解释：
  - 硅光子学是本文的制造与集成平台入口；
  - 光互连 / 光 I/O 是本文的问题场景入口；
  - 光学加密是本文的方法族入口；
  - 衍射超表面是本文的物理机制与器件对象入口；
  - 光子集成流密码是本文的系统功能入口。

- 文献谱系图：
  - 硅光子学：Soref 2006；Dai & Bowers 2014；Shekhar 2024；Rizzo 2023；Daudlin 2025。
  - 光互连 / 光 I/O：Dai & Bowers 2014；Jouppi 2017；Shekhar 2024；Weerasena & Mishra 2024；Rizzo 2023；Daudlin 2025；Zhao 2023。
  - 光学加密：Refregier & Javidi 1995；Hennelly & Sheridan 2003；Li 2018；Qu 2020；Li 2022；Yu 2024；Bian 2024；Xu 2025。
  - 衍射超表面：Yu 2011；Lin 2018；Wang 2019；Zhu 2022；Zhou 2021；Cheng 2024；Zhang 2025；Huang 2025。
  - 光子集成流密码：Shannon 1949；Nakazawa 2014；Jia 2020；Zhao 2024；Luo 2024；Xue 2025；Zhang 2025。

- 待核实问题：
  - “first time / new prospect” 的 novelty 边界；
  - `photonic integrated stream cipher` 术语成熟度；
  - 安全性证据是否达到密码学意义上的强度；
  - key length / mapping complexity 的可扩展性；
  - 光域与电域步骤的边界。

- 关键词学习顺序：
  1. 硅光子学；
  2. 光互连 / 光 I/O；
  3. 光学加密；
  4. 衍射超表面；
  5. 光子集成流密码。

本阶段不更新：

- 故事链：本阶段不更新。
- 方法链：本阶段不更新。
- 主张-证据矩阵：本阶段不更新。

本阶段完成。下一步建议进入第 2 阶段：摘要逐句分析与初步故事链。
