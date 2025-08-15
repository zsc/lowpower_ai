# 第9章：数字存内计算架构

本章深入探讨数字存内计算（Processing-In-Memory, PIM）架构，这是突破冯诺依曼瓶颈、大幅降低数据搬移功耗的关键技术。我们将从存储墙问题出发，系统分析SRAM和DRAM两种主流数字PIM实现方案，探讨算子映射策略，并通过Samsung HBM-PIM等工业案例理解实际设计权衡。本章还将深入讨论近数据计算中的缓存一致性挑战，为设计高效能数字PIM系统提供理论和实践指导。

## 9.1 冯诺依曼瓶颈与存储墙

### 9.1.1 冯诺依曼架构的根本限制

冯诺依曼架构自1945年提出以来，一直是现代计算机系统的基础。其核心特征是计算单元与存储单元的物理分离，通过总线进行数据交换。这种架构在传统计算中运行良好，但在数据密集型的AI推理任务中暴露出严重的效率问题。

从信息理论角度看，冯诺依曼架构的根本问题在于信息的时空局部性失配。AI推理中的张量运算具有高度的数据并行性，理想情况下应该在数据存储位置就地计算。然而，传统架构强制要求数据必须经过以下路径：

```
存储器 → 缓存层次 → 寄存器 → ALU → 寄存器 → 缓存层次 → 存储器
```

这种往返搬移不仅增加延迟，更关键的是消耗大量能量。根据45nm工艺节点的测量数据：
- 32位整数加法：0.1 pJ
- 32位SRAM访问：5 pJ
- 32位DRAM访问：640 pJ

可见，数据搬移的能耗比实际计算高出2-3个数量级。对于具有百亿参数的大模型，仅权重读取就需要数十焦耳的能量，这在边缘设备上是不可接受的。

### 9.1.2 存储墙的量化分析

存储墙（Memory Wall）问题可以从带宽和功耗两个维度量化分析。我们定义计算强度（Computational Intensity）为：

$$CI = \frac{\text{Operations}}{\text{Memory Access}} \quad [\text{OPs/Byte}]$$

对于典型的矩阵乘法 $\mathbf{C} = \mathbf{A} \times \mathbf{B}$，其中 $\mathbf{A} \in \mathbb{R}^{M \times K}$，$\mathbf{B} \in \mathbb{R}^{K \times N}$：
- 计算量：$2MNK$ OPs
- 内存访问：$(MK + KN + MN) \times \text{sizeof(datatype)}$ Bytes

当无法充分重用数据时，$CI$ 值很低。以 GEMM 为例，假设 $M=N=K=1024$，使用FP16：
$$CI = \frac{2 \times 1024^3}{3 \times 1024^2 \times 2} \approx 341 \text{ OPs/Byte}$$

而现代GPU的计算吞吐量与内存带宽之比（机器平衡点）为：
$$\text{Machine Balance} = \frac{\text{Peak FLOPS}}{\text{Memory Bandwidth}}$$

以NVIDIA A100为例：
- 峰值FP16性能：312 TFLOPS
- HBM2e带宽：2039 GB/s
- 机器平衡点：$\frac{312 \times 10^{12}}{2039 \times 10^9} \approx 153$ OPs/Byte

当 $CI < \text{Machine Balance}$ 时，系统受内存带宽限制。这解释了为什么许多AI工作负载无法充分利用计算资源。

### 9.1.3 数据搬移的能耗分解

数据搬移能耗可以分解为多个层次，每个层次的访问能耗呈指数级增长：

```
寄存器文件 (RF)：  0.1-0.5 pJ/access
L1 Cache：        1-5 pJ/access  
L2 Cache：        5-20 pJ/access
L3 Cache：        20-50 pJ/access
DRAM：            200-640 pJ/access
Off-chip I/O：    1000-2500 pJ/access
```

考虑一个简单的向量加法 $\mathbf{c} = \mathbf{a} + \mathbf{b}$，其中向量长度为 $n$：
- 计算能耗：$E_{compute} = n \times E_{add} \approx 0.1n$ pJ
- DRAM访问能耗：$E_{mem} = 3n \times E_{DRAM} \approx 1920n$ pJ
- 能耗比：$\frac{E_{mem}}{E_{compute}} \approx 19200$

这个巨大的差异促使我们重新思考计算架构。数据搬移的能耗还可以用RC模型建模：

$$E_{wire} = \alpha \cdot C_{wire} \cdot V_{dd}^2 \cdot L$$

其中 $C_{wire}$ 是单位长度电容，$L$ 是互连长度，$\alpha$ 是活动因子。随着芯片面积增大，长距离互连的能耗问题愈发严重。

### 9.1.4 存内计算的基本原理

存内计算（Processing-In-Memory, PIM）通过将计算单元集成到存储阵列中，从根本上消除了数据搬移开销。其核心思想是利用存储阵列的内在并行性执行计算。

数字PIM的基本操作模式包括：

1. **行并行计算**：同时激活多行，在位线上执行逻辑运算
2. **列并行计算**：对整行数据并行处理
3. **阵列级计算**：利用存储阵列作为查找表或计算矩阵

以SRAM为例，传统读操作只激活一行，而PIM模式可以：
```
传统模式：激活Row[i] → 读取Data[i] → 送至ALU
PIM模式：激活Row[i]和Row[j] → 位线上直接计算AND/OR → 写回Row[k]
```

这种计算方式的能效优势来自：
- **短距离**：计算在存储单元附近完成，互连长度从毫米级降至微米级
- **高并行度**：一次操作可处理整行/列数据
- **低电压摆幅**：利用位线的小信号特性

存内计算的理论能效极限可以用Landauer原理估算：
$$E_{min} = k_B T \ln(2) \approx 2.87 \times 10^{-21} \text{ J/bit} \quad (@300K)$$

虽然实际电路远未达到这个极限，但相比传统架构已有数量级的改进空间。

## 9.2 SRAM数字存内计算

### 9.2.1 SRAM-PIM基本架构

SRAM作为片上存储的主力，具有高速、低延迟的特点，是实现数字PIM的理想载体。标准6T SRAM单元由两个交叉耦合的反相器和两个访问晶体管组成：

```
     VDD                VDD
      |                  |
    ┌─┴─┐              ┌─┴─┐
    │MP1│              │MP2│
    └─┬─┘              └─┬─┘
      ├────────┬────────┤
      │        │        │
    ┌─┴─┐    ┌─┴─┐    ┌─┴─┐
WL──┤MN3├────┤   ├────┤MN4├──WL
    └───┘    │ Q │    └───┘
             └───┘
      │                  │
    ┌─┴─┐              ┌─┴─┐
    │MN1│              │MN2│
    └───┘              └───┘
      │                  │
     GND                GND
      │                  │
     BL                 BLB
```

在PIM模式下，SRAM阵列不仅存储数据，还执行计算。关键创新在于利用位线（BL）的电荷共享机制实现逻辑运算。基本的SRAM-PIM架构包括：

1. **计算使能逻辑**：控制多行同时激活
2. **感知放大器增强**：支持多值检测
3. **局部ALU**：每列或每几列配置简单运算单元
4. **结果缓冲器**：暂存中间计算结果

典型的SRAM-PIM操作序列：
```
1. 预充电位线至VDD/2
2. 同时激活多个字线（WL）
3. 位线电压根据存储值发生变化
4. 感知放大器检测并放大信号
5. 结果写回指定行或输出
```

这种架构的关键优势是复用现有SRAM结构，仅需少量额外逻辑即可实现PIM功能。

### 9.2.2 位线计算技术

位线计算是SRAM-PIM的核心技术，通过控制多行激活实现不同的逻辑功能。当两行同时激活时，位线电压由两个单元的存储值共同决定：

对于AND操作：
- Cell1=1, Cell2=1 → BL保持高电平（逻辑1）
- Cell1=0, Cell2=X → BL下拉至低电平（逻辑0）
- Cell1=X, Cell2=0 → BL下拉至低电平（逻辑0）

位线电压可以建模为：
$$V_{BL} = V_{pre} + \frac{\Delta Q}{C_{BL}}$$

其中 $V_{pre}$ 是预充电压，$\Delta Q$ 是电荷变化量，$C_{BL}$ 是位线电容。

更复杂的运算通过级联基本操作实现。例如，全加器可以分解为：
```
Sum = A ⊕ B ⊕ Cin
Cout = AB + BCin + ACin
```

每个基本操作映射到一次或多次位线计算。通过精心设计激活序列，可以实现：
- **布尔运算**：AND, OR, XOR, NOT
- **算术运算**：加法、减法、比较
- **向量运算**：点积、归约操作

位线计算的能效优势来自：
$$E_{BL-compute} = C_{BL} \cdot V_{DD} \cdot \Delta V \approx 0.5-2 \text{ pJ/op}$$

相比传统ALU（~10-50 pJ/op），能效提升5-10倍。

### 9.2.3 多行激活与并行计算

传统SRAM设计中，多行激活会导致位线冲突和数据破坏。PIM设计通过以下技术实现安全的多行激活：

1. **弱激活技术**：降低字线电压，限制单元驱动能力
   $$V_{WL} = V_{DD} - \Delta V_{margin}$$
   
2. **时序控制**：精确控制激活时间窗口
   $$t_{active} < \frac{C_{BL} \cdot \Delta V_{sense}}{I_{cell}}$$

3. **隔离晶体管**：在关键路径插入隔离开关

并行度分析：假设SRAM阵列有 $m$ 行 $n$ 列，每次激活 $k$ 行：
- 并行度：$P = n \times k$
- 吞吐量：$T = \frac{n \times k}{t_{cycle}}$ ops/s
- 能效：$\eta = \frac{n \times k \times E_{op}}{P_{total}}$ ops/J

实际设计中，$k$ 的选择需要平衡：
- 过小：并行度不足，未充分利用硬件
- 过大：位线噪声增加，可能导致错误

典型设计选择 $k=2-8$，对应不同的计算模式：
```
k=2: 基本逻辑运算（AND/OR）
k=3: 三输入函数（全加器）
k=4-8: 复杂函数或查找表
```

### 9.2.4 SRAM-PIM的功耗优势

SRAM-PIM的功耗优势可以从多个层面分析：

**1. 数据搬移消除**
传统路径：SRAM → L1 → ALU → L1 → SRAM
PIM路径：SRAM内部完成

能耗节省：
$$\Delta E = n \times (E_{L1-read} + E_{L1-write} + E_{interconnect}) \approx 10-20 \text{ pJ/op}$$

**2. 电压摆幅降低**
- 传统：全摆幅（0 to VDD）
- PIM：小信号（~100-200mV）

功耗降低比例：
$$\frac{P_{PIM}}{P_{traditional}} = \left(\frac{\Delta V_{small}}{V_{DD}}\right)^2 \approx 0.01-0.04$$

**3. 并行计算摊销**
固定开销（如译码、时钟）被大量并行操作摊销：
$$E_{per-op} = \frac{E_{fixed} + n \times E_{variable}}{n}$$

当 $n$ 足够大时，$E_{per-op} \to E_{variable}$，接近理论下限。

**4. 实测功耗对比**
以1MB SRAM阵列执行矩阵乘法为例（28nm工艺）：

| 指标 | 传统架构 | SRAM-PIM | 改进比 |
|------|---------|----------|--------|
| 动态功耗 | 125 mW | 18 mW | 6.9× |
| 静态功耗 | 15 mW | 16 mW | 0.94× |
| 能效 | 0.8 TOPS/W | 5.5 TOPS/W | 6.9× |
| 面积开销 | 基准 | +8% | - |

SRAM-PIM特别适合以下场景：
- **位宽不敏感运算**：二值网络、三值网络
- **稀疏激活**：ReLU后的特征图
- **局部运算**：卷积、池化
- **查找表操作**：激活函数、量化/反量化

设计优化建议：
1. 采用分层位线减少电容
2. 使用本地感知放大器降低延迟
3. 实现可配置并行度适应不同工作负载
4. 集成压缩解码器直接处理压缩数据

## 9.3 DRAM-PIM架构（HBM-PIM）

### 9.3.1 DRAM存储层次与带宽限制

DRAM作为主存储器，容量大但访问延迟高，是系统性能的主要瓶颈。现代DRAM的层次结构为：

```
Channel → Rank → Chip → Bank → Subarray → Mat → Cell
```

每一层都引入了带宽限制：
- **通道带宽**：受I/O引脚数和频率限制，典型DDR4-3200为25.6 GB/s
- **Bank冲突**：多个请求访问同一Bank导致串行化
- **行缓冲局部性**：频繁的行激活/预充电开销

带宽利用率可以建模为：
$$BW_{eff} = BW_{peak} \times \eta_{bus} \times \eta_{bank} \times \eta_{row}$$

其中：
- $\eta_{bus}$：总线利用率（~70-80%）
- $\eta_{bank}$：Bank并行效率（~60-70%）
- $\eta_{row}$：行缓冲命中率（~50-80%）

实际有效带宽仅为峰值的25-45%。AI工作负载的随机访问模式使情况更糟：

以Transformer的注意力计算为例，访问模式近似随机：
$$P(row\_miss) = 1 - \frac{1}{n_{rows}} \approx 1 \quad (n_{rows} >> 1)$$

每次行未命中的开销：
$$t_{penalty} = t_{PRE} + t_{ACT} + t_{CAS} \approx 50-60 \text{ ns}$$

这相当于损失200-240个时钟周期的计算机会。

### 9.3.2 HBM架构与PIM集成

高带宽内存（HBM）通过3D堆叠和硅通孔（TSV）技术大幅提升带宽：

```
     ┌─────────────────┐
     │   Logic Die     │  ← PIM计算单元
     ├─────────────────┤
     │   DRAM Die 8    │  ← 16个Bank
     ├─────────────────┤     
     │   DRAM Die 7    │     每个Bank: 
     ├─────────────────┤     - 16-32MB容量
     │      ...        │     - 独立控制
     ├─────────────────┤     - 局部计算单元
     │   DRAM Die 1    │
     └─────────────────┘
            ││││
            ││││  ← TSV (每个~10-20 μm)
            ││││
     ┌─────────────────┐
     │  Silicon Inter- │
     │     poser       │
     └─────────────────┘
```

HBM-PIM的关键创新：
1. **Bank级PIM单元**：每个Bank配置专用计算逻辑
2. **TSV互连**：提供~1TB/s的内部带宽
3. **近数据处理**：计算单元距离存储阵列<1mm

HBM2E规格（8-Hi堆叠）：
- 容量：16GB（8层×2GB）
- 带宽：460 GB/s（1024-bit × 3.6 Gbps）
- Bank数：128个（8层×16 Banks）
- 功耗：~7-10W

PIM集成后的改进：
$$Speedup = \frac{BW_{internal}}{BW_{external}} = \frac{1024 \text{ GB/s}}{460 \text{ GB/s}} \approx 2.2×$$

但更重要的是消除了片外数据传输：
$$E_{saved} = n_{ops} \times (E_{HBM-controller} + E_{PHY} + E_{PCB}) \approx 15-20 \text{ pJ/bit}$$

### 9.3.3 Bank级并行计算

Bank级并行是HBM-PIM的核心优势。每个Bank可以独立执行计算，实现大规模并行：

**并行度分析：**
- Bank数量：128个
- 每Bank计算单元：16-bit MAC × 16个
- 总并行度：128 × 16 = 2048个并行MAC

**Bank内计算架构：**
```
Row Buffer (8KB)
    ↓
┌─────────────────────────┐
│  16×16-bit MAC Array    │ ← 可编程计算单元
├─────────────────────────┤
│  Local Register File    │ ← 256B局部存储
├─────────────────────────┤
│  Control Logic          │ ← 指令译码
└─────────────────────────┘
    ↓
Global I/O
```

计算模式：
1. **SIMD模式**：所有Bank执行相同操作
   - 适合：矩阵乘法、卷积
   - 吞吐量：2048 × 16-bit MAC × 1.2GHz = 4.9 TOPS

2. **MIMD模式**：各Bank独立操作
   - 适合：稀疏运算、不规则访问
   - 灵活性高但编程复杂

3. **Pipeline模式**：Bank间流水线
   - 适合：深度网络推理
   - 降低中间结果传输

功耗效率分析：
$$\eta_{energy} = \frac{E_{compute}}{E_{compute} + E_{access}} = \frac{0.5}{0.5 + 20} \approx 2.4\%$$

PIM后：
$$\eta_{energy}^{PIM} = \frac{E_{compute}}{E_{compute} + E_{local}} = \frac{0.5}{0.5 + 2} = 20\%$$

能效提升约8倍。

### 9.3.4 DRAM刷新与PIM操作协调

DRAM需要定期刷新以保持数据，这与PIM操作产生冲突。标准DRAM刷新要求：
- 刷新周期：64ms（常温）/ 32ms（高温）
- 刷新时间：~350ns per row
- 刷新开销：~7%的带宽

PIM操作期间的刷新策略：

**1. 刷新感知调度**
将PIM操作划分为可中断的子任务：
$$T_{task} < T_{refresh\_interval} - T_{refresh\_time}$$

典型值：$T_{task} < 7.8\mu s - 350ns \approx 7.45\mu s$

**2. 选择性刷新**
只刷新包含有效数据的行：
```python
if (row.valid && row.age > threshold):
    refresh(row)
else:
    skip(row)
```

可减少30-50%的刷新开销。

**3. PIM操作作为隐式刷新**
某些PIM操作（如行复制）可以起到刷新作用：
$$Refresh_{implicit} = Read_{row} + Write_{row}$$

**4. 刷新并行化**
利用Bank级并行，交错执行刷新和PIM：
```
Bank0: PIM操作
Bank1: 刷新
Bank2: PIM操作
Bank3: 刷新
...
```

刷新对PIM性能的影响建模：
$$Performance_{degradation} = \frac{T_{refresh}}{T_{window}} \times P_{conflict}$$

其中 $P_{conflict}$ 是刷新与PIM操作冲突的概率。

优化后的协调机制可将性能损失控制在5%以内，关键技术包括：
- 智能刷新控制器：预测PIM操作模式
- 弹性刷新时序：根据温度和错误率调整
- 刷新-计算融合：将刷新操作扩展为简单计算

## 9.4 数字PIM的算子映射

### 9.4.1 矩阵乘法映射策略

### 9.4.2 卷积操作的PIM实现

### 9.4.3 激活函数与非线性操作

### 9.4.4 数据布局优化

## 9.5 工业界案例：Samsung HBM-PIM与UPMEM

### 9.5.1 Samsung HBM-PIM架构分析

### 9.5.2 UPMEM DPU设计

### 9.5.3 性能与功耗评估

### 9.5.4 应用场景与局限性

## 9.6 高级话题：近数据计算的缓存一致性

### 9.6.1 缓存一致性协议挑战

### 9.6.2 PIM感知的缓存管理

### 9.6.3 虚拟内存与地址转换

### 9.6.4 多核PIM系统的同步机制

## 本章小结

## 练习题

## 常见陷阱与错误

## 最佳实践检查清单