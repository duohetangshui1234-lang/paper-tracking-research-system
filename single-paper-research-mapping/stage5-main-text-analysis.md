# 第 5 阶段：正文校正与深化

论文：Tao Wang, Tonghui Dou, Ke Xu, "Photonic Integrated Stream Cipher Using on-Chip Diffractive Metasurfaces", *Laser & Photonics Reviews*, 2026, 20:e02184. DOI: [10.1002/lpor.202502184](https://doi.org/10.1002/lpor.202502184)

本阶段不从零总结全文，而是用正文校正第 1-4 阶段形成的工作对象：入口关键词表、文献谱系、故事链、问题集、方法链 v1 和主张-证据矩阵 v1。

## 0. 工作对象边界

本阶段读取：

- 第 1 阶段入口关键词表和文献谱系；
- 第 2-4 阶段故事链；
- 第 1-4 阶段问题集；
- 第 4 阶段方法链 v1；
- 第 4 阶段主张-证据矩阵 v1；
- 论文 Introduction、Principle and Design、Results、Discussion、Methods。

本阶段更新：

- 经正文校正后的入口关键词表；
- 经正文校正后的文献谱系图；
- 最终动机链；
- 最终方法链；
- 实验 / 仿真验证链；
- 最终主张-证据矩阵；
- 问题集状态；
- 对第 1-4 阶段判断的最终修正。

证据类型说明：

- 论文内部证据：正文、图表、Methods。
- 外部文献证据：本阶段不新增外部文献，只使用论文自身引用关系校正 Stage 1。
- 我的推断：对证据强度、贡献边界和 unresolved issues 的判断。

## 1. 引言分析：校正文献谱系与研究缺口

### 1.1 Stage 1 判断与 Introduction 的对应

| Stage 1 文献 / 概念判断 | Introduction 是否支持 | Introduction 给出的修正 | 处理动作 |
|---|---|---|---|
| `optical interconnects / optical I/O` 是问题场景入口。 | 支持。引言以 AI workload、多计算核心协同、chip 间通信和光互连低延迟 / 高能效优势开场。 | 该场景不仅是“光互连”，更具体是 AI / 多芯片计算中 chip-level data transfer 的安全问题。 | 保留并具体化。 |
| `optical encryption` 是方法族入口。 | 支持。引言明确回顾 optical encryption for image security，并列出 SLM、random scattering plane、metasurface 等器件。 | 引言强调传统 optical encryption 多面向 2D image data 和 free-space components，因此与本文的 bit / byte data stream 有区别。 | 保留并拆出“图像光学加密”和“数据流加密”的差异。 |
| `photonic integrated stream cipher` 是系统功能入口。 | 支持。引言直接讨论 classical / quantum optical stream cipher、on-chip stream cipher、PISC 和 meta-waveguide 方案。 | PISC 在引言中不是完全孤立术语，作者把它放在 on-chip stream cipher / passive photonic encryption 的脉络里。 | 保留，术语成熟度由“仍需核实”下调为“论文中已有相邻用法，但本文重新定义为 layered diffractive metasurface PISC”。 |
| `diffractive metasurfaces` 是核心物理机制入口。 | 支持。引言说本文使用 layered diffractive metasurfaces，并引用 on-chip metasurface 在 optical computing、switching、sensing 中的应用。 | 引言把本文的 novelty 放在“用 on-chip diffractive metasurfaces 展示 optical encryption 的新前景”，但 “for the first time” 的边界仍要谨慎。 | 保留；novelty 表述保持谨慎。 |
| `silicon photonics` 是平台入口。 | 支持。引言结尾强调 PISC fabrication fully compatible with silicon photonics，可享受 mature manufacturing facility 和 wafer-scale production。 | Introduction 将硅光子学的作用从“背景平台”提升为“可制造和可规模化的工程条件”。 | 保留并提升为工程平台关键词。 |
| Stage 1 中把 Shannon 1949 作为密码学基础入口。 | Introduction 没有引用。 | 作者没有在主文中建立严格密码学安全理论谱系；安全性更多由互连风险、光流密码背景、映射复杂性和物理芯片叙述支撑。 | 保留为读者补充背景，但不作为本文内部文献谱系。 |

### 1.2 作者如何构造领域历史

作者构造的领域历史是四层推进：

1. AI 工作负载推动多计算核心协同，带来高速 chip-to-chip communication 和 optical interconnects 需求。
2. 光互连低延迟、低能耗，但复杂互连扩大 attack surface，数据可能被 interception 或 compromise。
3. 传统 optical stream ciphers 可用于安全光通信，但 bit-level encryption coding heavily relies on electronics；在 hundreds of Gb/s 和 nanosecond latency 场景中，电子域加密会增加复杂度、功耗和成本。
4. optical encryption 在图像安全中发展充分，但很多自由空间光学组件 bulk 且 misalignment-sensitive；片上方案已有 MRM、meta-waveguide、photonic tensor logic core 等，但分别有多激光源、数字域解密、block altering 过简单或面向矩阵乘法等限制。

### 1.3 旧方法类别与代表文献

- AI / 光互连背景：Jouppi 2017；Daudlin 2025；Shekhar 2024；Rizzo 2023；Dai & Bowers 2014。
- 互连安全背景：Weerasena & Mishra 2024；Zhao 2023。
- classical / quantum optical stream cipher：Xue 2025；Luo 2024；Zhang 2022；Nakazawa 2014。
- free-space optical image encryption：Xu 2025；Zhang 2024；Kong 2023；Hennelly & Sheridan 2003；Bian 2024；Yu 2024；Han 2020；Yang 2023；Yan 2022；Song 2021；Qu 2020；Li 2022；Li 2018。
- on-chip / photonic encryption precursors：Zhao 2024 的 microring processor；Jia 2020 的 passive meta-waveguide；Zhang 2025 的 photonic tensor logic core。
- on-chip metasurface / diffractive photonics 背景：Liu 2025；Zhang 2025；Huang 2025；Cheng 2024；Gao 2024；Yan 2022；Wang 2022；Zhu 2022；Zhou 2021；Wang 2019。

### 1.4 具体研究缺口

正文把研究缺口明确为：

- 高速光互连需要安全机制，但电子域 bit-level encryption 难以跟上高速、低延迟要求，并增加复杂度、功耗和成本。
- 传统光学图像加密多依赖自由空间组件，体积大且对准敏感。
- 已有片上方案各有限制：MRM 图像加密需要 multiple laser sources，解密需 FPGA；meta-waveguide block altering 太简单，容易被 compromised；photonic tensor logic core 可用于安全光矩阵向量乘，但不是本文这样的 PISC 路线。
- 因此作者提出 layered diffractive metasurface PISC，目标是把加密通过光在片上超表面中的传播完成。

### 1.5 最终动机链

AI / 多核心计算需要高速数据搬运 -> 光互连适合低延迟和高能效 chip-to-chip communication -> 互连复杂性扩大安全攻击面 -> 电子域流密码加密难以匹配 hundreds of Gb/s 与纳秒级延迟，并带来复杂度 / 功耗 / 成本 -> 自由空间 optical encryption 不适合集成封装 -> 既有片上加密方案仍有多光源、数字域解密、映射过简单或应用范围限制 -> layered on-chip diffractive metasurface 有望在硅光平台中通过被动光传播完成 bit-level mapping -> 因而本文提出 PISC 用于 secure inter-chip data communications。

## 2. 方法分析：校正 Stage 4 方法链

### 2.1 Stage 4 方法骨架

Stage 4 从图表推断的方法骨架是：

原始信息 -> binary / ASCII 表示 -> reshape / zero-padding -> 三路 bit stream -> 光调制 -> 三层衍射 metasurface OEU -> 输出强度采样 -> 0.5 阈值二值判决 -> ciphertext -> 按映射协议解密 / reconstruction。

正文总体支持该骨架，但补充了关键细节：三路 bit stream 来自 parallel-to-serial conversion / SerDes；实验中使用 TO modulator 只是验证原理；真正高速调制可由 silicon free-carrier depletion 实现；解密依赖 symmetric mapping 和从同一 PISC 的输出端反向注入 ciphertext。

### 2.2 方法验证表

| 方法组件 | Stage 4 从图中推断 | 正文补充了什么 | 涉及公式 / 参数 / 结构 | 剩余不确定性 |
|---|---|---|---|---|
| 输入 | 输入可为图像或符号。 | 符号通常转为 ASCII bit sequence；图像可转成 binary bit matrix，彩色和灰度图都可 pixelated 并 merge into a matrix。 | arbitrary images or symbols；ASCII；binary matrix。 | 图像转 bit 的具体通道顺序、色彩编码和离线处理流程需更细说明。 |
| 表示 / 编码 | reshape / zero-padding / 三路 bit stream。 | sequences or matrices transformed to three channels of bit streams via parallel-to-serial conversion，可由 high-speed SerDes 实现；图 4o 中 8-bit ASCII 为适配三通道而 zero-padding 成 9-bit。 | three channels；SerDes；zero-padding；3-bit parallel groups。 | SerDes 是系统设想还是实验实现未完全展开。 |
| 调制层 | 三个调制器把 bit 加到光载波。 | 三个 Mach-Zehnder modulators 将 parallel bit information 编码到 optical carrier；实验中使用 TO modulator validate working principle；高速版本可由 silicon free-carrier depletion 实现。 | 三个 MZM；TO modulator；free-carrier depletion；hundreds of bit/sec 文中应为 hundreds of Gb/s 语境。 | 实验调制速度不能代表最终高速互连速度。 |
| 核心结构 | OEU 是三层级联 metasurface。 | OEU 是 all-passive three-layer diffractive metasurface；multi-layer metasurfaces cascaded to accumulate scrambling and construct target intensity distribution。 | 三层 metasurface；output plane；target intensity distribution。 | Note S1 的优化策略未在主文展开。 |
| 物理机制 | 片上衍射扰乱光场。 | dedicated phase and amplitude responses are introduced；slot length 控制 intensity and phase response；RS scalar diffraction framework 用于设计优化；FDTD 用于验证 RS model。 | SOI 220 nm silicon / 2 um BOX；slot width 180 nm；spacing 500 nm；metasurface width 75 um；150 meta-atoms；thickness within 2.2 um；layer spacing 225 um。 | RS 模型公式和优化目标在 Note S1，当前文件夹无 SI。 |
| 可设计组件 | mapping rule / metasurface geometry / 端口数。 | slot length 从 0.18 到 2.2 um 变化以控制响应；Discussion 说可设计 alternative mapping rule，端口数增加可扩展 mapping complexity。 | slot length 0.18-2.2 um；three-port / four-port examples。 | alternative mapping、四端口扩展在 Note S2/S3，不在主文图中。 |
| 输出 / 读出 | 三个输出波导采样强度，0.5 阈值判决。 | output plane x=900 um；三个 tapered waveguides separated by 18 um；half-maximum threshold / 0.5 threshold；实验在 1550 nm 提取归一化输出。 | x=900 um；18 um output spacing；0.5 threshold；1549.8-1550.2 nm sweep。 | 阈值鲁棒性、误码率、噪声裕度未充分给出。 |
| 解密 | 图示 reconstruction / decryption，可能同一芯片反向传播。 | ODU can be implemented using identical PISC；three-channel metasurfaces have symmetric mapping；ciphered bit sequence inversely launched from output ports of same PISC chip；photodetectors receive ciphertext，intensity-thresholding quantization 后转为 electrical binary ciphertext，再按 same protocol decrypt。 | symmetric mapping；same PISC chip；three photodetectors；thresholding quantization。 | 图 4/5 更强调加密演示，完整解密实验和误码统计未清晰展示。 |
| 与旧方法差异 | 不用电子域 XOR，靠光传播映射。 | 引言明确对比：电子域 bit-level coding 有速度/功耗/复杂度问题；MRM 方案需 multiple lasers 和 FPGA 解密；meta-waveguide block altering too simple；本文通过 light propagation through metasurfaces 实现 bit encoding。 | electronic XOR keystream 对比；MRM；meta-waveguide；photonic tensor logic core。 | 对比主要定性，缺少统一 benchmark。 |

### 2.3 图中可见但正文仍不够清楚的部分

| 图中可见但正文不够清楚的部分 | 为什么重要 | 处理方式 |
|---|---|---|
| 图 1 中 ciphertext image / symbol 的 reconstruction 箭头。 | 关系到解密是否纯光、是否需要协议、是否需数字后处理。 | 标为仍需验证；正文说明需要 photodetector 和 electrical binary ciphertext。 |
| 图 1 中 mapping rule 是否等同于 key。 | 关系到安全性和密钥定义。 | 正文 Discussion 说 key physically governed by metasurface chip，但没有严格定义。 |
| 图 4o 中选择前 8 个字符作为 ciphertext。 | 关系到字符流加密示例的输出长度和可解释性。 | 正文只说 illustrative purposes，不能作为完整协议证明。 |
| 图 5 图像加密是否完全实验在线完成。 | 关系到“physically encrypted”的强度。 | 正文说 image data processed following protocol and then encrypted physically，但缺少逐 bit 在线实验细节。 |

### 2.4 正文解释但图中不明显的部分

| 正文解释但图中不明显的部分 | 正文位置 | 如何改变方法链 |
|---|---|---|
| TO modulator 只是 validate working principle，高速调制可由 free-carrier depletion 实现。 | Principle and Design。 | 最终方法链需要区分“实验原理验证版本”和“面向高速互连的设想版本”。 |
| 解密依赖 symmetric mapping 和从同一 PISC 输出端反向注入 ciphertext。 | Principle and Design。 | 方法链中解密环节从笼统 reconstruction 改为“反向注入 + 同一协议 + 阈值判决”。 |
| RS scalar diffraction framework 用于设计优化，FDTD 验证 RS model。 | Principle and Design / Results。 | 方法链中加入“RS 设计优化 -> FDTD 验证 -> 实验验证”的分层。 |
| output plane x=900 um，输出波导 lateral spacing 18 um。 | Results。 | 输出读出从抽象端口采样具体化为输出平面和波导采样。 |
| metasurface 尺寸和 slot 参数。 | Principle and Design。 | 核心结构从“超表面”具体化为 SOI 220 nm 平台上的 1D slot array。 |

### 2.5 最终方法链

最终方法链如下：

原始图像或符号 -> 图像 pixelated / merge 为 binary matrix，符号转 ASCII bit sequence -> 通过 parallel-to-serial / SerDes 思路形成三通道 bit streams，必要时 zero-padding 适配 3-bit 并行输入 -> 三个 MZM 将 bit 信息编码到 optical carrier，实验原理验证中使用三个 TO MZI 调制器 -> 三路光信号从 I1-I3 输入 all-passive three-layer diffractive metasurface OEU -> metasurface slot length 和层间传播引入专门设计的 phase / amplitude response，经过 RS 模型优化并由 FDTD 验证，形成目标输出强度分布 -> 输出平面 x=900 um 处由三个 tapered output waveguides 采样强度 -> 对归一化输出应用 0.5 阈值 / half-maximum threshold 得到 binary ciphertext -> 对字符或图像展示 ciphertext 结果 -> 解密理论上由 identical / same PISC 的 symmetric mapping 实现：将 ciphered bit sequence 从输出端反向注入，经 photodetectors 接收和 intensity-thresholding quantization，再按相同协议恢复 plaintext。

关键校正：

- Stage 4 的“光学解密”需要加上电域 photodetector 和 thresholding 步骤；不是全流程纯光。
- 实验调制器是 TO modulator，属于工作原理验证；不能直接代表高速 MZM 的最终速率。
- 密钥不是传统软件 keystream；作者把 metasurface chip / mapping rule 视为物理密钥，但严格密码学定义不足。

## 3. 实验 / 仿真验证链

| 要验证的主张 | 仿真 / 实验设置 | 改变的变量 | 控制条件 | 指标 | 对应图表 | 是否有效验证该主张 |
|---|---|---|---|---|---|---|
| 设计的 metasurface 可产生目标 bit mapping。 | RS 框架设计，FDTD 仿真七种非零输入态。 | 输入逻辑态 001-111。 | 三层 metasurface、output plane x=900 um。 | 电场分布、输出强度剖面、0.5 阈值二值输出。 | 图 2。 | 有效验证仿真层面的映射；不能替代实验。 |
| FDTD 验证 RS 模型有效。 | 作者称 Figure 2a 的 FDTD results validate effectiveness and accuracy of RS model。 | 输入态变化。 | 同一设计结构。 | FDTD 场分布与设计目标一致性。 | 图 2a。 | 部分有效；定量误差未在主文给出。 |
| 器件可被制造。 | commercial silicon photonic foundry MPW shuttle；显微图和 SEM。 | 不适用。 | SOI 工艺、193 nm DUV、ICP etch。 | 芯片显微图、slot SEM。 | 图 3a-d；Methods。 | 强验证器件制造存在。 |
| 三路调制器可形成 ON/OFF 输入态。 | 激光、偏振控制、光栅耦合、1x3 MMI 分光、TO MZI 调制。 | 加热功率。 | 监测端口 / 参考输出端口测量。 | turn-on power、ON/OFF transmission spectra、extinction ratio >33.63 dB。 | 图 3e-h。 | 有效验证原理实验输入控制；不验证高速性能。 |
| fabricated metasurface 可复现 expected bit mapping rule。 | 七种逻辑态输入，扫 1549.8-1550.2 nm，1550 nm 提取归一化输出。 | 输入逻辑态。 | 同一芯片、0.5 阈值。 | 输出谱线、归一化 transmission、二值输出。 | 图 4a-n。 | 较强验证三端口实验映射。 |
| 字符流可按该映射加密。 | “HELLO,WORLD” ASCII -> zero-padding -> 三路 3-bit sequence -> mapping。 | 字符输入。 | 使用 experimentally validated bit-mapping rule。 | 输出 ciphertext 示例 “HQXXY~UY$XP”。 | 图 4o。 | 中等验证应用流程；主要是示例，解密未完整统计。 |
| 图像数据被扰乱。 | 灰度 853x853、彩色 620x620 图像，按前述协议处理并加密。 | 图像类型。 | 使用同一 bit-level protocol。 | MSE、SSIM、FFT magnitude spectrum。 | 图 5。 | 中等验证视觉和频域扰乱；不等同于安全证明。 |
| 温度和工艺容差下仍正确。 | Discussion 称 multi-physics model 到 85°C，±20 nm fabrication tolerance simulation。 | 温度、尺寸容差。 | 见 Note S4。 | encryption-decryption correctness。 | 主文无图；Note S4。 | 主文证据不足；需 Supporting Information。 |

## 4. 结果 / 讨论分析：最终主张-证据矩阵

| 作者主张 | 结果证据 | 证据类型 | 支持强度 | 推理说明 | 是否需要外部比较 |
|---|---|---|---|---|---|
| PISC 可在硅光平台上实现。 | SOI 设计参数、MPW 制造、显微图 / SEM、Methods 工艺流程。 | 实验器件 + 工艺说明。 | 强支持。 | 芯片确实制造并测试。 | 不需要外部比较。 |
| OEU 由三层被动衍射 metasurface 完成光场扰乱。 | 图 1b 结构、Principle 中 all-passive three-layer diffractive metasurface、图 2 FDTD 场分布。 | 设计 + 仿真。 | 强支持。 | 结构和仿真都支持“片上衍射扰乱”机制。 | 不需要外部比较。 |
| PISC 可执行三端口 bit mapping。 | 图 2 仿真映射、图 4 实验谱线和阈值化输出。 | 仿真 + 实验。 | 强支持。 | 七种非零输入态的实验输出复现 expected bit mapping rule。 | 不需要外部比较。 |
| 解密可由同一芯片完成。 | Principle 说明 symmetric mapping、inverse launch from output ports of same PISC。 | 正文机制说明，图示支持。 | 中等支持。 | 正文解释机制，但主文图中缺少完整解密实验统计。 | 需要与实验误码 / 恢复准确率结合。 |
| 加密在光传播中完成，减少电子域加密开销。 | Principle 说 bit 信息通过 metasurface propagation 映射；引言对比电子域 XOR / coding。 | 机制说明 + 定性对比。 | 中等支持。 | 光域 mapping 已展示；系统级功耗 / 延迟 / 速率未实测比较。 | 需要外部或系统 benchmark。 |
| 适合高速 optical interconnects。 | 引言说可由 free-carrier depletion 调制到 hundreds of Gb/s；实验用 TO modulator 验证原理。 | 文献背景 + 原理实验。 | 弱到中等支持。 | 实验本身没有高速调制演示。 | 需要高速实验或系统 benchmark。 |
| 可集成到 optical I/O package / transceiver。 | Figure 1 架构图和 Discussion 表述。 | 架构设想 + 作者主张。 | 中等支持。 | 器件是硅光兼容，但没有完整封装演示。 | 需要封装级验证。 |
| key physically governed by metasurface chip。 | Discussion 表述、mapping rule 和芯片响应。 | 作者解释 + 映射实验。 | 中等支持。 | 物理映射存在；但 key 的密码学定义不严格。 | 需要安全模型比较。 |
| 即使器件被盗仍需数据处理协议。 | Discussion 表述。 | 作者安全性论述。 | 弱支持。 | 没有攻击模型或协议泄露分析。 | 需要密码学 / 安全分析。 |
| mapping rule 可灵活改变，key compromised 后可替换 updated PISC。 | Discussion 指向 Note S2。 | 作者主张 + 补充材料引用。 | 弱支持。 | 主文没有展示 alternative mapping 图或实验。 | 需 Supporting Information 和工程成本分析。 |
| port number 扩展可增加 complexity、encoding space、parallelism。 | Discussion 四端口例子指向 Note S3。 | 作者主张 + 补充材料引用。 | 弱支持。 | 主文没有实验和系统限制分析。 | 需要外部 / 补充材料 / 工程比较。 |
| 图像加密有效隐藏视觉内容。 | 图 5 MSE/SSIM、FFT、密文图像视觉不可识别。 | 图像实验 / 离线处理展示。 | 中等支持。 | 支持视觉和频域扰乱，不等于密码安全。 | 需要安全攻击分析。 |
| 温度和工艺容差下仍保持性能。 | Discussion 指向 Note S4。 | 作者主张 + 补充材料引用。 | 弱支持。 | 主文没有对应图表和细节。 | 需要 Supporting Information。 |

## 5. 问题集状态更新

| 问题 | 当前状态 | 解答来源 | 后续处理 |
|---|---|---|---|
| PISC 的输入 / 输出 / 明文 / 密文如何定义？ | 部分解答。 | Principle and Design；图 1；图 4o。 | Stage 6 可将其整理为核心概念。 |
| mapping rule 是否就是 key？ | 部分解答但不充分。 | Discussion 说 key physically governed by chip；图 1/2/4 给 mapping。 | 保留为未完全解答；需安全模型。 |
| 解密为什么可行？ | 部分解答。 | symmetric mapping；inverse launch；same PISC chip；photodetectors + thresholding。 | 需确认完整解密实验和误码表现。 |
| 方案是否 all-optical / passive？ | 已修正。 | OEU 是 all-passive；但调制、接收、thresholding 仍涉及电域。 | Stage 6 应作为必须掌握边界。 |
| TO 调制器能否代表高速互连？ | 已修正。 | 正文明确 TO modulator 用于 validate working principle，高速可由 free-carrier depletion 实现。 | 将高速性能标为未实测。 |
| 安全性是否达到密码学意义？ | 未解答。 | 主文没有完整威胁模型、攻击分析或安全证明。 | 保留为重大未解问题。 |
| key length 如何扩展？ | 部分解答。 | Discussion 指向 port number 和四端口例子。 | 缺少严格定义和主文图表；需 SI。 |
| 图像加密是否证明安全通信？ | 已下调。 | 图 5 证明视觉 / 频域扰乱，不证明密码安全。 | Stage 7 最终贡献判断需谨慎。 |
| 温度 / 工艺容差鲁棒性是否验证？ | 主文不足。 | Discussion 指向 Note S4。 | 若无 SI，只能标为 unresolved。 |
| Supporting Information Note S1-S4 是否可核查？ | 当前文件夹未见 SI。 | 文件夹中只有主 PDF。 | 标为材料缺失导致未解。 |

## 6. 对第 1-4 阶段判断的最终修正

| 早期判断 | 来自阶段 | 正文后的状态 | 修正说明 |
|---|---|---|---|
| `photonic integrated stream cipher` 术语成熟度仍需核实。 | 第 1 阶段 | 修正。 | 引言显示已有 on-chip stream cipher 和 PISC 相邻用法，但本文的 layered diffractive metasurface PISC 是特定实现。 |
| 本文可能是 all-optical / passive 加密。 | 第 2-4 阶段问题 | 修正。 | 被动的是 OEU / metasurface propagation；系统仍有调制器、photodetectors、electrical-domain binary ciphertext 和 thresholding。 |
| 解密可能由同一芯片完成。 | 第 2-4 阶段 | 部分确认。 | 正文明确 same PISC chip、inverse launch、symmetric mapping；但完整实验统计不足。 |
| key length 可扩展。 | 第 2-3 阶段 | 降级为未充分验证主张。 | 主文只在 Discussion 中用端口数和四端口例子说明，主要指向 Note S3。 |
| 图 4/5 支持 secure communication。 | 第 4 阶段 | 下调。 | 图 4/5 支持映射和扰乱展示，不足以证明强安全通信。 |
| 高速优势已被实验支持。 | 隐含风险 | 下调。 | 实验用 TO modulator 原理验证；高速自由载流子调制是可行性说明，不是本文实测核心结果。 |
| 温度和工艺容差鲁棒性有主文证据。 | 第 3-4 阶段问题 | 下调。 | 主文只文字说明并指向 Note S4；未在主文图表中展开。 |
| Stage 4 方法链 v1。 | 第 4 阶段 | 保留并修正。 | 加入 SerDes / parallel-to-serial、TO modulator proof-of-principle、RS/FDTD 层级、same PISC inverse-launch decryption 和 electrical thresholding。 |

## 7. 中间工作区更新

本阶段更新：

- 经校正的入口关键词表：
  - `silicon photonics`：无重大修正，提升为制造 / 封装兼容平台关键词；
  - `optical interconnects / optical I/O`：无重大修正，具体化为 AI / 多核心计算的 chip-level data transfer 场景；
  - `optical encryption`：无重大修正，但需区分 free-space image encryption 和本文 bit-level stream cipher；
  - `diffractive metasurfaces`：无重大修正，具体化为三层片上 1D slot-array metasurface；
  - `photonic integrated stream cipher`：修正为“已有相邻术语背景 + 本文特定 layered diffractive metasurface 实现”。

- 经校正的文献谱系图：
  - Introduction 支持 Stage 1 中的光互连、光学加密、硅光、片上衍射超表面和 PISC 五条谱系；
  - Shannon 1949 作为读者密码学背景仍有价值，但不是本文内部引用谱系。

- 最终动机链：
  AI / 多核心计算 -> 光互连 -> 互连安全风险 -> 电子域加密难以匹配高速低延迟 -> 自由空间光学加密不利于集成 -> 既有片上方案存在多光源、FPGA 解密、block altering 简单等限制 -> layered diffractive metasurface PISC 通过片上光传播完成 bit mapping。

- 最终方法链：
  原始信息 -> binary / ASCII -> SerDes / 三路 bit stream -> MZM / TO MZI 调制 -> 三层被动衍射 metasurface OEU -> RS 设计 / FDTD 验证的光场重分布 -> 输出波导采样 -> 0.5 阈值判决 -> ciphertext -> symmetric mapping + same PISC inverse launch + photodetector / thresholding 解密。

- 实验 / 仿真验证链：
  RS 设计 -> FDTD 验证七态映射 -> MPW 制造 -> TO MZI 校准 -> 七态实验谱线验证 mapping -> “HELLO,WORLD” 字符示例 -> 灰度 / 彩色图像扰乱与 FFT 分析 -> Discussion 中温度 / 容差仿真主张但主文缺图。

- 最终主张-证据矩阵：
  - 芯片制造、三层 OEU、三端口映射：强支持；
  - 解密机制、光传播加密、图像/字符扰乱：中等支持；
  - 高速互连性能、强安全性、key 扩展、updated-key 替换、温度/容差鲁棒性：弱支持或主文不足。

- 更新后问题集：
  - 已部分解答：输入输出定义、方法链、解密机制、OEU 结构；
  - 已修正：并非全流程 all-optical；TO 调制器只是原理验证；
  - 仍未解：密码学安全性、严格 key 定义、威胁模型、误码率 / 吞吐率 / 能耗、SI 中 Note S1-S4 的细节。

- 被拒绝 / 降级 / 未解决的早期判断：
  - “强安全通信已被图表证明”：降级；
  - “高速性能已实测”：降级；
  - “key length 扩展已充分验证”：降级；
  - “温度和工艺容差已由主文图表验证”：降级；
  - “all-optical / passive 全流程”：修正为 OEU 被动，系统含电域步骤。

下一阶段建议重点：

- 第 6 阶段应把核心概念按“必须掌握 / 应当了解 / 可暂缓”分级，尤其要帮助读者分清：PISC、mapping rule、physical key、symmetric mapping、OEU passive propagation、electrical thresholding、proof-of-principle TO modulation 与高速互连设想之间的边界。

本阶段完成。下一步建议进入第 6 阶段：核心概念回收与学习路径。
