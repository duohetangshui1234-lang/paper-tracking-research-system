# 第 4 阶段：图表驱动的方法链与证据链

论文：Tao Wang, Tonghui Dou, Ke Xu, "Photonic Integrated Stream Cipher Using on-Chip Diffractive Metasurfaces", *Laser & Photonics Reviews*, 2026, 20:e02184. DOI: [10.1002/lpor.202502184](https://doi.org/10.1002/lpor.202502184)

本阶段使用图 1-5、图注和图页附近正文来构造方法链 v1 和主张-证据矩阵 v1。图表能说明系统结构、仿真映射、器件实物、实验谱线和图像扰乱结果，但仍不能替代第 5 阶段的正文机制校正和安全性判断。

## 0. 工作对象边界

本阶段读取：

- 第 3 阶段故事链 v2；
- 第 1-3 阶段问题集；
- 作者最终贡献主张；
- 图 1-5、图注和图页附近正文。

本阶段更新：

- 图表总览；
- 方法图展开；
- 方法链 v1；
- 主张-证据矩阵 v1；
- 图表已解答的问题；
- 图表新产生的问题；
- 故事链更新。

本阶段不最终确定：

- 正文中的机制解释；
- 实验设置细节；
- 最终证据强度；
- 密码学安全性判断。

证据类型说明：

- 论文内部证据：图 1-5、图注和图页附近正文。
- 外部文献证据：本阶段不新增外部文献。
- 我的推断：图表类型分类、方法链抽象、证据强度的初步分级。

## 1. 图表总览

| 图表 | 图表类别 | 子类型 | 主要作用 | 对应故事链位置 |
|---|---|---|---|---|
| 图 1 | 架构 / 方法 / 原理图 | 系统流程图、光路图、器件结构图、三层超表面结构图 | 说明 PISC 的输入、编码、调制、OEU、映射规则、输出和重构流程；展示三层 cascaded metasurface 的空间结构 | 方法 / 机制 |
| 图 2 | 仿真结果图 | FDTD 电场分布、输出强度剖面、阈值判决热图、映射规则矩阵 | 证明在仿真中七种非零输入逻辑态产生可区分输出，并可用 0.5 阈值得到映射规则 | 机制 / 仿真证据 |
| 图 3 | 实验器件 / 校准图 | 芯片显微图、输入/输出波导局部图、SEM、热光开关功率、传输谱 | 证明器件已制造，输入输出波导和 metasurface array 存在，调制器 ON/OFF 和参考端口消光可测 | 器件实现 / 实验准备 |
| 图 4 | 实验结果 / 字符流加密示例 | 七种输入态输出谱、1550 nm 归一化输出、字符 “HELLO,WORLD” 加密流程 | 实验验证设计映射规则，并展示 ASCII 字符串经过三路 bit stream 和映射后得到 ciphertext | 实验映射 / 应用演示 |
| 图 5 | 图像加密结果 / 频域分析 | 灰度图和彩色图明文/密文对比、MSE/SSIM、FFT 幅度谱 | 展示图像数据经 PISC 映射后视觉信息被扰乱，频域结构变得更分散 | 应用展示 / 扰乱效果证据 |

缺席或未充分出现的图表类别：

- 没有看到独立 benchmark comparison 图；
- 没有看到误码率、吞吐率、能耗、插入损耗或安全攻击实验图；
- 温度和 ±20 nm 工艺容差似乎只在 Discussion 指向 Note S4，本阶段主文图 1-5 中未见对应图表。

## 2. 方法图展开：图 1

图 1 是本阶段最高优先级图，因为它直接给出系统架构和方法流程。

### 图 1a：片上光学加密-解密系统

图表类型：架构 / 方法 / 原理图。

输入：

- 原始信息可以是 image 或 symbol；
- symbol 可转成 ASCII bit sequence；
- image 可表示为 binary bit matrix。

表示 / 编码：

- 原始信息被 reshape 成 bit 序列或矩阵；
- 之后形成三路并行 bit stream，对应三输入端口；
- 图中显示 mapping rule，例如 `001 -> 100`、`010 -> 010`、`011 -> 110`、`100 -> 001`、`101 -> 101`、`110 -> 011`、`111 -> 111`。

核心结构：

- laser 和 optical interface 提供光输入；
- modulation unit 将 sequential input 转换为并行光信号；
- optical encryption unit，简称 OEU，是核心加密结构；
- OEU 后接输出 optical interface；
- 输出侧可形成 ciphertext image / symbol，并可根据协议 reconstruction。

信息 / 光场 / 数据流：

原始信息 -> bit 序列 / bit matrix -> 三路并行输入 -> 调制到光载波 -> 输入 OEU -> metasurface 产生映射后的三路输出 -> ciphertext -> 通过映射规则或协议进行 reconstruction / decryption。

可调或可设计组件：

- mapping rule；
- metasurface geometry / layer response；
- 三路输入 / 输出端口；
- 后续 Discussion 中说端口数可扩展，但图 1 只展示三端口版本。

核心机制：

- 图 1a 将加密表达为输入 bit state 到输出 bit state 的映射；
- 机制不是电子域 XOR，而是光经过 OEU 后被映射成不同输出强度 / 端口逻辑。

输出 / 读出：

- 三个输出端口给出 ciphertext；
- 输出可能是图像或符号形式的密文；
- 真正的二值判决和解密规则需要结合图 2、图 4 和正文进一步确认。

为什么这个架构重要：

- 它把光互连中的数据安全处理嵌入 optical I/O / silicon photonic transceiver 语境；
- 它展示了 PISC 不是单个超表面元件，而是“输入编码 + 调制 + OEU + 端口读出 + 映射协议”的系统。

可能回应的旧限制：

- 相比电子域逐 bit 加密，图 1 暗示加密可发生在光传播过程中；
- 相比自由空间光学加密，图 1 展示片上 / 封装内实现路径；
- 这些优势目前仍是图示和作者表述，需要第 5 阶段正文验证。

### 图 1b：级联超表面层与 OEU 结构

图表类型：器件结构 / 光路图 / 原理图。

输入：

- 三路输入波导 I1、I2、I3；
- 每一路来自一个 MZI 调制路径；
- 1x2 MMI、heater、2x2 MMI 组成调制器相关结构。

核心结构：

- 三层 metasurface layer；
- 每层之间标注 225 um；
- slot / meta-atom 尺寸标注为 180 nm 和 500 nm；
- 材料示意中区分 silicon 和 silica；
- 输出端口为 O1、O2、O3。

光场流动：

- 三路输入在 metasurface array 内部传播；
- 光场经过 Layer 1、Layer 2、Layer 3 后发生复杂重分布；
- 输出端口采样目标位置的强度，得到输出 bit。

可设计组件：

- 每层 metasurface 的 slot 几何；
- 三层级联间距；
- 输入 / 输出端口位置；
- 输出采样波导。

核心机制：

- 图 1b 暗示 OEU 利用多层衍射传播和相位 / 振幅响应累积来完成映射；
- 具体设计目标、优化方法和数学模型需第 5 阶段正文验证。

输出 / 读出：

- 输出端口 O1、O2、O3；
- 图中每个输出旁有类似数字波形，表示输出被转化为 bit stream。

## 3. 方法链 v1

基于图 1，并结合图 2-4 的读出逻辑，方法链 v1 可以写成：

原始信息输入（图像或符号） -> 转换为 binary matrix 或 ASCII bit sequence -> reshape / zero-padding / 分成三路 bit stream -> 三个调制器将并行 bit 信息编码到光载波 -> 三路光信号从 I1-I3 输入 OEU -> 三层片上衍射超表面通过设计好的相位 / 振幅响应重分布光场 -> 输出平面由三个输出波导 O1-O3 采样强度 -> 使用 0.5 阈值把输出强度判为 ON/OFF bit -> 得到 ciphertext bit stream / ciphertext image / ciphertext symbol -> 解密端按照同一映射协议和同类 / 同一 PISC 响应恢复 plaintext。

本阶段方法链中的不确定点：

- zero-padding 和三路并行化的细节主要在图 4o 和图页正文中出现，正式算法需第 5 阶段确认；
- “同一芯片解密”依赖对称映射或反向注入，图 1 只给出概念，需正文确认；
- mapping rule 的密钥含义仍未从图中充分定义；
- 输出阈值 0.5 在图 2 / 图 4 中使用，但阈值鲁棒性需要正文或补充材料确认。

## 4. 主张-证据矩阵 v1

| 图 / 子图 | 结果类型 | 支持的主张 | 变量 / 指标 | 观察到的趋势或对比 | 初步支持强度 | 仍需正文解释的问题 |
|---|---|---|---|---|---|---|
| 图 1a | 架构图 | PISC 可把明文图像 / 符号转换为三路 bit stream，并输出 ciphertext | 系统模块、mapping rule、plaintext / ciphertext 流程 | 图中显示 image / symbol -> bit matrix / sequence -> modulation unit -> OEU -> ciphertext / reconstruction | 中等支持 | 这是概念架构，不是实验；需要正文定义协议和数据格式 |
| 图 1b | 器件结构图 | OEU 由三层级联 metasurface 和三输入 / 三输出端口构成 | I1-I3、O1-O3、Layer 1-3、225 um、180 nm / 500 nm | 图中展示三层 metasurface、输入输出波导和调制器路径 | 中等支持 | 需正文解释 metasurface 的具体设计、优化和制造参数 |
| 图 2a | 仿真结果 | 不同输入逻辑态会在输出平面形成可区分的电场分布 | 七种非零输入态、FDTD 电场分布 | 七个输入态的传播场图案明显不同 | 中等支持 | 需正文说明仿真条件、边界、与 RS 模型关系 |
| 图 2b | 仿真结果 | 输出端口可通过强度峰值采样得到不同逻辑输出 | 归一化强度、O1/O2/O3 位置、0.5 阈值 | 目标输出端口附近出现强度峰，阈值线可区分 ON/OFF | 中等支持 | 阈值裕度、噪声敏感性和串扰需正文解释 |
| 图 2c-d | 仿真映射 | 阈值判决可得到明确 bit mapping rule，支持 encryption-decryption behavior | 输出强度热图、二值输出矩阵 | 归一化强度经 0.5 阈值转为 0/1 映射表 | 中等支持 | 仅为仿真映射；需实验验证和解密逻辑说明 |
| 图 3a-d | 器件实物 / 显微 / SEM | PISC 芯片、输入输出波导和 metasurface array 已制造 | 光学显微图、局部波导图、SEM | 可见 heater、metasurface array、I/O 波导和 slot structure | 强支持 | 需正文说明工艺流程、尺寸容差和实际缺陷 |
| 图 3e | 实验校准 | 三个热光调制路径可被独立设定 ON/OFF | 功率 mW；I1/I2/I3 | 图中给出 6.37/6.85/7.05 mW 监测端 constructive interference，以及 26.02/27.43/28.54 mW turn-on | 中等支持 | 需正文解释 ON/OFF 定义、功耗是否代表最终高速调制器 |
| 图 3f-h | 实验谱线 | 三个调制器具有可区分 ON/OFF 传输状态和较大消光 | transmission dB、1525-1575 nm、ON/OFF | ON/OFF 曲线分离，正文附近称 1550 nm 附近 extinction ratio >33.63 dB | 中等支持 | 需正文说明参考端口与 metasurface 输入端口的关系 |
| 图 4a-g | 实验结果 | 七种输入态在 1549.8-1550.2 nm 输出谱上可区分 | 输出端口 transmission spectra、输入逻辑态 | 不同输入态对应不同端口谱线强弱组合 | 强支持 | 需正文说明测量重复性、噪声和波长稳定性 |
| 图 4h-n | 实验结果 | 1550 nm 归一化输出经过 0.5 阈值可复现实验 mapping rule | 归一化 transmission、O1/O2/O3、0.5 阈值 | 多个输入态的端口输出可二值化，和设计映射相符 | 强支持 | 需正文说明误差条、阈值裕度和所有逻辑态准确率 |
| 图 4o | 应用演示 | 字符串可按 ASCII -> zero-padding -> 三路 stream cipher -> ciphertext 流程加密 | “HELLO,WORLD”、8-bit ASCII、zero-padding、三路 3-bit stream | 示例输出 ciphertext 为类似 “HQXXY~UY$XP” 的符号串 | 中等支持 | 需正文说明为何选前 8 个字符作为 ciphertext、解密是否实验展示 |
| 图 5a-d | 图像加密展示 | 灰度和彩色图像经 PISC 后视觉内容被扰乱 | plain image / cipher image、MSE、SSIM | 灰度图 MSE=5053.37、SSIM=0.308；彩图 MSE=5682.74、SSIM=0.281 | 中等支持 | MSE/SSIM 证明视觉差异，不等价于密码安全 |
| 图 5e-f | 频域分析 | 加密后图像频域结构更分散，低频和方向性结构被削弱 | FFT magnitude spectrum | 明文有中心能量和方向结构，密文频谱更 diffuse / directionless | 中等支持 | 需正文说明频域混淆指标、是否与攻击鲁棒性相关 |

说明：这里的“强支持 / 中等支持”只表示图表对对应作者主张的图示或实验支持程度，不表示最终贡献或密码安全性已经成立。第 5 阶段可能下调或修正。

## 5. 图表解答的问题

1. PISC 的基本数据流程是什么？
   - 图 1 解答：图像 / 符号被转换为 bit 序列或矩阵，经调制和 OEU 得到 ciphertext。

2. OEU 的核心硬件是什么？
   - 图 1b 解答：三层级联 metasurface，三输入端口 I1-I3，三输出端口 O1-O3。

3. 片上衍射是否能形成可区分输出模式？
   - 图 2a-b 解答：FDTD 中不同输入态产生不同输出平面电场和强度峰。

4. 映射规则是否能从输出强度读出？
   - 图 2c-d 和图 4h-n 解答：使用 0.5 阈值可把输出强度判为 bit。

5. 器件是否实际制造？
   - 图 3a-d 解答：显微图和 SEM 展示了 fabricated chip、waveguide 和 slot structure。

6. 调制器输入是否有可测 ON/OFF 差异？
   - 图 3e-h 解答：三个端口有对应功率设定和 ON/OFF 传输谱差异。

7. 设计映射是否被实验谱线支持？
   - 图 4a-n 解答：七种输入态的测量谱线和 1550 nm 归一化输出支持实验映射。

8. 字符数据能否按该映射展示加密？
   - 图 4o 解答：以 “HELLO,WORLD” 展示了 ASCII、zero-padding、三路 stream cipher 和 ciphertext。

9. 图像数据是否能被扰乱到视觉上不可识别？
   - 图 5a-d 解答：灰度和彩色图的 cipher image 显著不同于 plain image，MSE 高、SSIM 低。

10. 图像频域结构是否被打散？
    - 图 5e-f 解答：明文频谱的低频集中和方向性结构在密文中减弱。

## 6. 图表产生的新问题

1. 图 1 的 reconstruction / decryption 具体算法是什么？是否完全由光学反向传播完成，还是依赖电域阈值判决和协议？
2. 图 1 的 mapping rule 是否就是 encryption key，还是只是 key 的表现形式？
3. 图 2 的 FDTD 与正文中提到的 RS scalar diffraction framework 如何对应？仿真和设计优化各自承担什么角色？
4. 图 2 / 图 4 都使用 0.5 阈值，这个阈值是否在噪声、温度漂移和工艺误差下稳定？
5. 图 3 使用热光调制器验证原理，但摘要和引言强调高速光互连；热光调制器是否只是 proof-of-principle？
6. 图 3f-h 的参考输出端口谱线如何外推到 metasurface input port 的实际消光？
7. 图 4 是否展示了解密实验，还是只展示加密映射和字符加密？
8. 图 4o 中 ciphertext 的字符选择规则是什么？为什么正文说出于展示目的选择前 8 个字符？
9. 图 5 的图像加密是否真实经过实验器件逐 bit 映射，还是基于实验验证映射规则后的离线处理？
10. 图 5 的 MSE / SSIM / FFT 只能说明视觉和频域差异，是否足以支撑 secure communication 仍需正文或外部安全分析。
11. Discussion 提到的 alternative mapping、四端口扩展、85°C 温度和 ±20 nm 容差没有出现在主文图 1-5 中，是否全部依赖 Supporting Information？

## 7. 故事链更新

图表对第 3 阶段故事链 v2 的主要修正 / 加深是：

- “PISC 是一个封装级安全概念”被图 1 具体化为：输入信息编码、三路调制、OEU、三路输出、ciphertext 和 reconstruction 的系统流程。
- “metasurface chip 物理支配密钥”被图 1-2 初步具体化为：三层 metasurface 形成固定的输入-输出 bit mapping；但 key 的严格定义仍未解决。
- “通过片上衍射扰乱光场”被图 2 的 FDTD 电场图和输出强度剖面具体化。
- “fabricated metasurfaces can perform as a stream cipher” 被图 3-4 具体化为：芯片已制造、调制器已校准、七种输入态的实验输出可按阈值得到映射。
- “安全芯片间数据通信”被图 4o 和图 5具体化为字符流和图像数据的演示，但图表仍没有给出完整威胁模型、误码率、吞吐率或密码学安全证明。

更新后的故事链 v3（图表层面）：

光互连场景需要互连层数据安全 -> 原始图像或符号被编码为 bit 序列 / bit matrix -> 数据被 reshape / zero-padding 并分成三路并行 bit stream -> 三个调制器将 bit 信息加载到光载波 -> 三层片上衍射 metasurface OEU 对光场进行复杂重分布 -> 三个输出波导采样输出平面强度并用 0.5 阈值判决为 ciphertext bits -> 仿真和实验均显示七种非零输入态可形成设计映射 -> 字符串和图像示例展示该映射可扰乱可读信息 -> 但真正的安全性、解密完整性、系统速率、鲁棒性和可扩展性仍需正文和补充材料核查。

## 8. 中间工作区更新

本阶段更新：

- 图表总览：
  - 图 1：架构 / 方法 / 原理图；
  - 图 2：仿真映射图；
  - 图 3：器件实物与调制器校准图；
  - 图 4：实验映射和字符加密演示；
  - 图 5：图像加密与频域分析。

- 方法图展开：
  - 图 1a 展开为信息输入、bit 编码、三路并行调制、OEU、ciphertext 和 reconstruction；
  - 图 1b 展开为三输入 / 三输出、三层 metasurface、225 um 层间距、180 nm / 500 nm slot 尺寸和输出端口读出。

- 方法链 v1：
  原始信息 -> binary / ASCII 表示 -> reshape / zero-padding -> 三路 bit stream -> 光调制 -> 三层衍射 metasurface OEU -> 输出强度采样 -> 0.5 阈值二值判决 -> ciphertext -> 按映射协议解密 / reconstruction。

- 主张-证据矩阵 v1：
  - 图 1 支持系统架构；
  - 图 2 支持仿真映射；
  - 图 3 支持芯片制造和调制器校准；
  - 图 4 支持实验映射和字符加密演示；
  - 图 5 支持视觉和频域扰乱展示。

- 图表已解答的问题：
  - PISC 的基本流程；
  - OEU 的三层 metasurface 结构；
  - FDTD 中不同输入态的光场差异；
  - 阈值化映射规则；
  - 器件制造和调制校准；
  - 字符和图像加密演示。

- 图表新产生的问题：
  - key 的严格定义；
  - 解密是否完整实验展示；
  - 0.5 阈值鲁棒性；
  - 热光调制是否只是原理验证；
  - 图像加密是否为离线处理；
  - 安全性指标和威胁模型缺失；
  - 扩展性、温度和工艺容差是否只在补充材料中。

- 故事链更新：
  - 图表把 PISC 从“作者声明的系统概念”具体化为“编码-调制-OEU-采样-阈值-密文”的图表层方法链；
  - 图表支持“能产生映射并扰乱字符 / 图像数据”的阶段性判断；
  - 图表尚不能支持“强密码学安全”或“工程可部署”的最终判断。

仍需第 5 阶段验证：

- 正式方法定义和设计公式；
- RS / FDTD / 优化策略的关系；
- PISC key 和 mapping rule 的严格定义；
- 解密过程的完整实现；
- 实验设置、误差、噪声、重复性；
- 热光调制器与高速 MZM 的关系；
- 安全性评估、威胁模型和对比基线；
- Supporting Information 中的 Note S1-S4。

本阶段完成。下一步建议进入第 5 阶段：正文校正与深化。
