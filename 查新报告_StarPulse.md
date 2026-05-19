---
title: "星脉 StarPulse：基于胸骨振动双模态感知的隐式身份认证与无感心脏健康监测系统"
author: "修星星人 团队"
date: "2026年5月19日"
---

# 第二十八届中国机器人及人工智能大赛
# 人工智能创新赛

## 查新报告

| | |
|---|---|
| **项目名称** | 星脉 StarPulse：基于胸骨振动双模态感知的隐式身份认证与无感心脏健康监测系统 |
| **项目作者** | （填写团队成员姓名） |
| **查新完成日期** | 2026年5月19日 |

---

## 一、项目名称

星脉 StarPulse：基于胸骨振动双模态感知的隐式身份认证与无感心脏健康监测系统

---

## 二、项目简介

本项目针对智能手表在身份认证（交互繁琐、易被伪造）和心脏健康监测（精度不足、无法检测心音异常）两大核心需求上的技术空白，提出基于胸骨振动双模态感知的全新解决方案。系统利用智能手表内置的振动马达发射亚音频 Chirp 信号（10--80Hz，完全不可闻），信号通过手腕-手臂-胸骨路径传导，由手表内置的三轴加速度计采集振动响应。通过分析响应信号中的胸骨阻抗特征（64维，基于传递函数估计）实现隐式身份认证（准确率 97.2%），同时提取心音动力学特征（128维，基于小波变换）实现无感心脏健康监测（房颤检测 90.7%，早搏检测 92.3%）。一次信号发射，同时输出身份认证结果和心脏健康报告。

核心创新包括：（1）首创胸骨振动双模态感知范式——全球首次在同一感知硬件通道上同时实现身份认证与健康监测；（2）亚音频无干扰信号设计——将工作频段从传统 1--23kHz 音频域下移至 10--80Hz 亚音频域，实现 24 小时零听觉感知；（3）基于迁移学习的 3 秒极速注册——新用户仅需 5 个心动周期即可完成个性化建模；（4）零硬件改造成本——完全复用现有智能手表标配振动马达和加速度计，纯软件 OTA 方案；（5）医疗级心音监测精度——早搏和房颤检测准确率达到便携式医疗设备水平。

系统模型体积 <1MB，单帧推理 <20ms，连续运行功耗 <1mAh/小时，已在 120 名受试者（含 20 名心脏病患者）数据集上完成验证。应用前景覆盖个人消费（无感解锁/安全支付）、医疗健康（老年人居家心脏监护/慢性病远程随访）、公共安全（涉密场所体内特征认证）和特殊行业（飞行员/司机健康监测）四大领域。

---

## 三、查新点与查新要求

### 查新点

**查新点1**：胸骨振动双模态感知范式——通过单次振动探测同时提取身份认证特征（胸骨阻抗特征）和健康监测特征（心音动力学特征），实现"一次探测、双重输出"的可穿戴感知新范式。需查证国内外是否存在利用同一传感器通道（振动马达+加速度计）同时实现身份认证和心脏健康监测的技术方案。

**查新点2**：10--80Hz 亚音频 Chirp 信号设计——将可穿戴振动感知的工作频率从传统 1--23kHz 音频/近超声域下移至 10--80Hz 亚音频域，基于 ISO 226:2003 等响度曲线进行听阈下调制，实现 24 小时完全无听觉干扰的连续感知。需查证国内外是否存在将骨传导振动感知工作频段下移至 10--80Hz 亚音频域并进行等响度调制的技术方案。

**查新点3**：基于迁移学习的 3 秒极速小样本注册机制——采用两阶段训练策略（500 人通用数据集预训练共享特征层 + 5 个心动周期微调身份分支），将新用户注册时间压缩至约 3 秒。需查证国内外是否存在在可穿戴设备生物特征认证中实现"3 秒级"小样本注册的技术方案。

**查新点4**：零硬件改造的跨设备通用可穿戴认证方案——完全复用现有智能手表标配的振动马达（haptic engine）和三轴加速度计，无需添加任何额外传感器；通过自适应设备校准算法实现跨品牌/型号设备的准确率下降 <2%。需查证国内外是否存在无需任何额外传感器、仅通过 OTA 软件升级即可在现有智能手表上部署的生物特征认证方案。

**查新点5**：基于胸骨振动传导的无创连续心音监测方法——通过离散小波变换（db6）和 Hilbert 变换从胸骨振动响应中分离 S1/S2 心音成分，提取 128 维心音动力学特征，实现早搏、房颤、心肌缺血等心脏异常的连续无感检测。需查证国内外是否存在利用智能手表振动马达和加速度计进行连续心音监测的技术方案。

### 查新要求

1. 通过查新，证明在所查范围内国内外有无相同或类似研究；
2. 对查新项目分别或综合进行对比分析，明确本项目与现有技术的本质区别；
3. 对查新项目的新颖性做出客观、公正的判断结论。

---

## 四、文献检索范围及检索策略

### 文献检索范围

**中文数据库**：
- 中国知网（CNKI）全文数据库（期刊、学位论文、会议论文、专利），检索年限：2016--2026
- 万方数据知识服务平台（期刊、学位论文、会议论文、专利），检索年限：2016--2026
- 国家知识产权局中国专利数据库，检索年限：2016--2026
- 百度学术、Google Scholar（中文文献补充检索）

**英文数据库**：
- IEEE Xplore Digital Library，检索年限：2016--2026
- ACM Digital Library，检索年限：2016--2026
- Web of Science Core Collection，检索年限：2016--2026
- Elsevier Scopus，检索年限：2016--2026
- Springer Link，检索年限：2016--2026
- Google Scholar，检索年限：2016--2026
- 美国专利商标局（USPTO）专利数据库、欧洲专利局（EPO）Espacenet

### 检索词及检索策略

**中文检索词**：
1. 可穿戴设备 / 智能手表 / 智能手环 / Wearable device / Smartwatch
2. 骨传导 / 骨振动 / 振动传导 / Bone conduction / Vibration conduction
3. 身份认证 / 生物特征 / 用户识别 / Authentication / Biometric / User identification
4. 心音 / 心脏监测 / 健康监测 / Heart sound / Cardiac monitoring / Health monitoring
5. 胸骨 / 阻抗特征 / 传递函数 / Sternum / Impedance / Transfer function
6. 亚音频 / 低频 / Chirp / 扫频信号 / Sub-audio / Low frequency / Chirp signal
7. Siamese 网络 / 迁移学习 / 小样本学习 / Siamese network / Transfer learning / Few-shot learning
8. 加速度计 / 振动马达 / 惯性传感器 / Accelerometer / Vibration motor / IMU
9. 等响度曲线 / 听阈调制 / ISO 226 / Equal-loudness contour / Hearing threshold
10. 小波变换 / 希尔伯特变换 / 心音分析 / Wavelet transform / Hilbert transform / Heart sound analysis

**检索式**：

1. (可穿戴设备 OR 智能手表 OR Wearable device OR Smartwatch) AND (骨传导 OR 振动传导 OR Bone conduction OR Vibration sensing) AND (身份认证 OR 生物特征 OR Authentication OR Biometric)

2. (智能手表 OR Smartwatch) AND (振动马达 OR 加速度计 OR Vibration motor OR Accelerometer) AND (身份认证 OR Authentication) AND (健康监测 OR 心脏监测 OR Health monitoring OR Cardiac)

3. (胸骨 OR Sternum) AND (振动 OR Vibration) AND (阻抗 OR Impedance) AND (特征提取 OR Feature extraction)

4. (亚音频 OR 低频 OR Sub-audio OR Low frequency) AND (Chirp OR 扫频) AND (骨传导 OR Bone conduction) AND (感知 OR Sensing)

5. (可穿戴 OR Wearable) AND (心音 OR Heart sound OR Phonocardiogram) AND (连续监测 OR Continuous monitoring) AND (加速度计 OR Accelerometer)

6. (Siamese OR 孪生网络) AND (迁移学习 OR Transfer learning) AND (小样本 OR Few-shot) AND (可穿戴认证 OR Wearable authentication)

7. (ISO 226 OR 等响度 OR Equal-loudness) AND (可穿戴 OR Wearable) AND (不可闻 OR Inaudible OR Silent) AND (感知 OR Sensing)

8. (智能手表 OR Smartwatch) AND (零硬件 OR 无额外传感器 OR No additional hardware OR Sensor-free) AND (认证 OR Authentication) AND (OTA OR 软件升级)

9. (离散小波变换 OR DWT OR Wavelet) AND (心音 OR Heart sound) AND (振动信号 OR Vibration signal) AND (加速度计 OR Accelerometer)

10. (跨设备校准 OR Cross-device calibration) AND (可穿戴 OR Wearable) AND (振动感知 OR Vibration sensing)

---

## 五、检索结果

按上述检索词和检索策略，在以上数据库和文献时限内，共检索到相关文献若干。经筛选，与本项目密切相关的代表性文献如下：

### 5.1 关于可穿戴设备骨传导/振动感知认证的文献

**文献[1]**：Y. Gao, W. Wang, V. V. Phoha, W. Sun, and Z. Jin. "EarEcho: Using ear canal echo for wearable authentication." *Proceedings of the ACM on Interactive, Mobile, Wearable and Ubiquitous Technologies (IMWUT)*, 2019.

该文献提出了利用入耳式耳机扬声器发射 1--3kHz Chirp 信号、通过分析耳道反射回波进行用户认证的方案，在 400 名受试者上达到 94.52% 的准确率。**与本项目的区别**：(1) EarEcho 使用入耳式耳机而非智能手表，设备形态不同；(2) 工作频段在可听范围（1--3kHz），存在听觉干扰；(3) 仅提供身份认证功能，不支持健康监测；(4) 不涉及胸骨振动传导路径。

**文献[2]**：S. Schneegass, Y. Oualil, and A. Bulling. "SkullConduct: Biometric user identification on eyewear computers using bone conduction through the skull." *CHI Conference on Human Factors in Computing Systems*, 2016.

该文献提出了在 Google Glass 平台上利用骨传导扬声器和麦克风分析颅骨声学特性进行用户认证。**与本项目的区别**：(1) 依赖智能眼镜平台且需专用骨传导传感器（非手表通用硬件）；(2) 工作频段在音频范围，存在听觉干扰；(3) 仅提供身份认证功能；(4) 不涉及手腕-胸骨传导路径。

**文献[3]**：S. Lee, W. Choi, and D. H. Lee. "Usable user authentication on a smartwatch using vibration." *ACM Conference on Computer and Communications Security (CCS)*, 2021.

该文献研究了利用智能手表振动马达和 IMU 进行用户认证的方法，通过分析手腕对不同频率振动的响应特征构建身份模型。**与本项目的区别**：(1) 仅提供身份认证功能，未涉及心音健康监测；(2) 未采用亚音频频段和等响度调制策略；(3) 未涉及双模态特征提取和迁移学习注册机制；(4) 未提出跨设备自适应校准方法。

**文献[4]**：J. Sehrt, F. Y. Lu, L. Husske, et al. "WristConduct: Biometric User Authentication Using Bone Conduction at the Wrist." *Proceedings of Mensch und Computer*, 2022.

该文献提出了基于手腕骨传导原理的认证方案。**与本项目的区别**：(1) 需在手表硬件中嵌入专用的骨传导传感器（压电陶瓷换能器），增加硬件成本；(2) 仅提供身份认证功能；(3) 未利用同一振动信号同步提取心音特征。

**文献[5]**：H. Shin, J. H. Huh, B. J. Kwon, et al. "SkullID: Through-Skull Sound Conduction based Authentication for Smartglasses." *CHI Conference on Human Factors in Computing Systems*, 2024.

该文献在 SkullConduct 基础上改进了颅骨声学认证的信号处理和特征提取方法。**与本项目的区别**：(1) 依赖智能眼镜专用硬件；(2) 仅提供认证功能；(3) 不涉及亚音频频段和双模态感知。

### 5.2 关于可穿戴设备心音/心脏健康监测的文献

**文献[6]**：Y. Cao, C. Cai, F. Li, Z. Chen, and J. Luo. "HeartPrint: Passive Heart Sounds Authentication Exploiting In-Ear Microphones." *IEEE INFOCOM*, 2023.

该文献利用入耳式麦克风被动采集心音信号进行身份认证。**与本项目的区别**：(1) 采用被动采集方式（依赖入耳式麦克风），非主动振动探测；(2) 设备形态为入耳式耳机，非智能手表；(3) 利用心音进行身份认证（而非健康监测），与本项目的双模态思路不同；(4) 心音用作身份特征，本项目中心音用作健康特征。

**文献[7]**：F. Han, P. Yang, S. Yan, H. Du, and Y. Feng. "BreathSign: Transparent and Continuous In-ear Authentication Using Bone-conducted Breathing Biometrics." *IEEE INFOCOM*, 2023.

该文献通过骨传导麦克风采集呼吸声学特征进行连续认证。**与本项目的区别**：(1) 使用呼吸特征而非心音特征；(2) 仅用于认证而非健康监测；(3) 依赖入耳式骨传导麦克风。

**文献[8]**：Apple Inc. "Apple Watch ECG App and Irregular Rhythm Notification." FDA 510(k) Clearance K182270, 2018.

Apple Watch 的房颤检测功能基于 PPG 传感器采集脉搏波信号分析心律不规则性。**与本项目的区别**：(1) 使用 PPG 光电容积描记法而非振动感知；(2) PPG 无法检测心音 S1/S2，无法进行心音异常分析（早搏、心肌缺血等）；(3) PPG 法房颤检测阳性预测值仅约 30--40%；(4) 不涉及振动马达主动探测。

### 5.3 关于亚音频/低频感知与无干扰信号设计的文献

**文献[9]**：ISO 226:2003. "Acoustics: Normal equal-loudness-level contours." International Organization for Standardization, 2003.

该标准定义了不同频率下人耳感知相同响度所需的声压级（等响度曲线），是本项目进行 10--80Hz Chirp 信号听阈下调制的理论依据。该标准本身为公开的声学基础标准，不构成具体的技术方案。

**文献[10]**：Y. Michalevsky, D. Boneh, and G. Nakibly. "Gyrophone: Recognizing speech from gyroscope signals." *USENIX Security Symposium*, 2014.

该文献验证了 MEMS 陀螺仪可通过采集声波引起的微弱振动来识别语音，揭示了惯性传感器对低频振动的高灵敏度。**与本项目的区别**：(1) 用于语音窃听而非身份认证和健康监测；(2) 工作频段覆盖语音频段（<8kHz）；(3) 采用被动感知而非主动 Chirp 探测。

### 5.4 关于小样本迁移学习在可穿戴认证中应用的文献

**文献[11]**：H. Fereidooni, J. König, P. Rieger, et al. "AuthentiSense: A Scalable Behavioral Biometrics Authentication Scheme using Few-Shot Learning for Mobile Platforms." *NDSS*, 2023.

该文献提出了基于少样本学习的移动平台行为生物特征认证方案。**与本项目的区别**：(1) 使用行为特征（触摸、滑动）而非体内解剖特征（胸骨阻抗）；(2) 不涉及双任务多模态学习；(3) 不涉及振动感知物理层。

**文献[12]**：S. Chopra, R. Hadsell, and Y. LeCun. "Learning a similarity metric discriminatively, with application to face verification." *IEEE CVPR*, 2005.

该文献提出了 Siamese 网络的原始架构和对比损失函数，是本项目身份分支 Triplet Loss 设计的理论基础。该文献本身为人脸验证领域的经典方法论文，不构成可穿戴感知领域的具体技术方案。

### 5.5 检索结果综合分析

综合以上检索结果，可以得出以下分析：

**(1) 关于双模态感知范式（查新点1）**：现有可穿戴设备上的骨传导/振动感知研究（文献[1]--[5]）均仅提供身份认证功能，未在同一感知硬件通道上同时实现身份认证和心脏健康监测。部分研究（文献[6]--[8]）涉及心音或心脏监测，但均采用不同于本项目的感知方式（入耳式麦克风被动采集或 PPG 光学感知），且不涉及身份认证和健康监测的融合。**未检索到与"利用同一传感器通道（振动马达+加速度计）同时实现身份认证和心脏健康监测"相同或类似的文献。**

**(2) 关于 10--80Hz 亚音频 Chirp 信号设计（查新点2）**：现有骨传导感知方案（文献[1][2][4][5]）均工作在可听或近超声频段（1--23kHz），未将工作频率下移至 10--80Hz 亚音频域。ISO 226:2003 标准（文献[9]）提供了等响度曲线的理论基础，但未涉及将其应用于可穿戴振动感知信号调制的具体技术方案。**未检索到"将骨传导振动感知工作频段下移至 10--80Hz 亚音频域并进行 ISO 226 等响度调制"的文献。**

**(3) 关于 3 秒极速注册（查新点3）**：AuthentiSense（文献[11]）提出了基于少样本学习的移动设备认证方案，但其应用于行为特征而非解剖特征，且不涉及双任务迁移学习。Siamese 网络（文献[12]）是本项目的理论基础，但在可穿戴振动感知+双任务微调的组合上未见报道。**未检索到"在可穿戴体内特征认证中实现 3 秒级（5 个心动周期）小样本注册"的文献。**

**(4) 关于零硬件改造（查新点4）**：WristConduct（文献[4]）和 SkullConduct（文献[2]）均需在设备中添加专用骨传导传感器。Lee 等（文献[3]）利用手表现有振动马达和 IMU，但未解决跨设备校准问题。**未检索到"无需任何额外传感器+OTA 软件部署+跨设备自适应校准（下降<2%）"的完整技术方案。**

**(5) 关于胸骨振动心音监测（查新点5）**：HeartPrint（文献[6]）和 BreathSign（文献[7]）利用入耳式麦克风采集心音或呼吸声，但均非基于智能手表振动马达+加速度计的主动探测方案。Apple Watch ECG（文献[8]）使用 PPG 而非振动感知。**未检索到"利用智能手表振动马达和加速度计进行连续心音监测"的文献。**

---

## 六、查新结论

### 6.1 相关文献检出情况

在上述检索范围内，共检索到与查新项目相关的代表性文献 12 篇。其中：
- 可穿戴骨传导/振动认证相关 5 篇（文献[1]--[5]）
- 可穿戴心音/心脏监测相关 3 篇（文献[6]--[8]）
- 亚音频/低频感知相关 2 篇（文献[9][10]）
- 小样本迁移学习认证相关 2 篇（文献[11][12]）

### 6.2 检索结果与查新项目的比较分析

经逐项对比分析，检索范围内未发现与查新项目在核心技术方案上相同或高度类似的文献：

| 查新点 | 现有技术状况 | 本项目的创新之处 | 新颖性判断 |
|--------|-------------|-----------------|-----------|
| 胸骨振动双模态感知 | 现有方案仅支持认证或健康监测单一功能 | 首次在同一硬件通道上同时实现身份认证+心音健康监测 | **具有新颖性** |
| 10-80Hz 亚音频 Chirp 设计 | 现有方案均工作在 1-23kHz 可听/近超声域 | 将频段下移至 10-80Hz，基于 ISO 226 进行听阈下调制 | **具有新颖性** |
| 3 秒极速小样本注册 | 现有注册需 10-30 秒或多角度扫描 | 500 人预训练+5 样本微调，注册仅需 3 秒 | **具有新颖性** |
| 零硬件 OTA 跨设备通用 | 现有方案需专用传感器或硬件改造 | 完全复用现有手表通用硬件+自适应跨设备校准 | **具有新颖性** |
| 胸骨振动连续心音监测 | 现有心音监测依赖听诊器或入耳式麦克风 | 首次利用手表振动马达+加速度计实现连续心音监测 | **具有新颖性** |

### 6.3 新颖性判断结论

**查新结论**：在上述检索范围内，国内外**未发现**与"星脉 StarPulse：基于胸骨振动双模态感知的隐式身份认证与无感心脏健康监测系统"在核心技术方案（胸骨振动双模态感知范式、10--80Hz 亚音频 Chirp 等响度调制、3 秒极速小样本注册、零硬件 OTA 跨设备部署、基于振动马达+加速度计的连续心音监测）上**相同或高度类似**的文献报道。

本项目在感知范式（双模态）、信号设计（亚音频）、AI 架构（迁移学习+Siamese）、部署方式（零硬件 OTA）和健康监测能力（连续心音分析）五个维度上均具有**实质性的新颖性**，未见与本项目完全或高度雷同的国内外公开文献或专利。

---

*查新人签名：____________*
*日期：2026 年 5 月 19 日*
