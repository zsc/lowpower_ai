# 第14章：时钟与电源管理

本章深入探讨低功耗AI推理芯片中的时钟与电源管理技术。时钟和电源是数字芯片功耗的两大核心要素，有效的管理策略可以在不影响性能的前提下显著降低功耗。我们将从基础的时钟门控开始，逐步深入到复杂的电源域管理、状态保存机制以及自适应电压调节技术。通过Intel Movidius VPU的工业案例，读者将了解这些技术在实际产品中的应用。最后，我们将探讨共振时钟等前沿的能量回收技术。

## 14.1 时钟门控技术

时钟门控（Clock Gating）是降低数字电路动态功耗最有效的技术之一。在AI推理芯片中，由于计算的稀疏性和条件执行特性，时钟门控可以带来显著的功耗节省。

### 14.1.1 时钟功耗的本质

时钟网络是芯片功耗的主要贡献者，通常占总功耗的30-50%。时钟功耗主要来自三个方面：

**1. 时钟树功耗**

时钟信号需要驱动整个芯片的时序单元，其功耗可表示为：

$$P_{clock} = \alpha \cdot C_{clock} \cdot V_{dd}^2 \cdot f_{clk}$$

其中：
- $\alpha$ 是活动因子（对时钟通常为1）
- $C_{clock}$ 是时钟网络的总电容
- $V_{dd}$ 是供电电压
- $f_{clk}$ 是时钟频率

时钟网络电容包括：
- 缓冲器的输入输出电容
- 互连线电容
- 触发器的时钟输入电容

**2. 触发器内部功耗**

即使数据不变化，触发器内部的时钟缓冲器和传输门仍在切换：

```
    CLK →┐
         ├─[INV]─[INV]─→ 内部时钟
         └─[TG]─[Latch]─[TG]─[Latch]─→ Q
            ↑                    ↑
            D                    主从结构
```

**3. 无效切换功耗**

当寄存器的数据输入不变时，时钟切换导致的功耗是浪费的。在AI推理中，这种情况非常普遍：
- 权重寄存器在推理期间保持不变
- 控制寄存器在配置后很少改变
- 中间结果在某些层可能被旁路

### 14.1.2 细粒度时钟门控

细粒度时钟门控在寄存器级别或小规模寄存器组上实施，适用于数据相关的条件执行。

**基本门控单元设计**

标准的集成时钟门控单元（ICG）结构：

```
         ┌─────────────┐
    EN ──┤             │
         │    Latch    ├──┐
    CLK─┬┤             │  │
        │└─────────────┘  │
        │                 ▼
        └────────────────[AND]──→ GCLK
```

Latch避免了毛刺（glitch）的产生，确保门控时钟的完整性。使能信号EN必须在时钟下降沿之前稳定。

**自动插入策略**

EDA工具通过分析RTL代码自动插入时钟门控：

```verilog
// RTL代码示例
always @(posedge clk) begin
    if (enable) begin
        data_reg <= data_in;  // 工具会自动为data_reg插入时钟门控
    end
end
```

插入阈值分析：
- 门控开销：ICG单元本身的功耗和面积
- 收益分析：节省的时钟功耗
- 最小寄存器数：通常3-8个寄存器共享一个ICG

**活动率分析驱动的优化**

基于仿真得到的活动率信息，选择性地插入时钟门控：

$$\text{净收益} = P_{saved} - P_{ICG} = (1-\alpha_{EN}) \cdot N \cdot P_{FF\_clk} - P_{ICG\_dynamic}$$

其中：
- $\alpha_{EN}$ 是使能信号的活动率
- $N$ 是门控的寄存器数量
- $P_{FF\_clk}$ 是单个触发器的时钟功耗
- $P_{ICG\_dynamic}$ 是ICG的动态功耗

### 14.1.3 粗粒度时钟门控

粗粒度时钟门控在模块或子系统级别实施，可以完全关闭未使用的功能块。

**层次化时钟门控架构**

```
    主时钟
      │
      ├─[ICG_L1]──→ 处理核心
      │    │
      │    ├─[ICG_L2]──→ ALU阵列
      │    ├─[ICG_L2]──→ 乘法器阵列
      │    └─[ICG_L2]──→ 特殊功能单元
      │
      ├─[ICG_L1]──→ 存储子系统
      │    │
      │    ├─[ICG_L2]──→ L1缓存
      │    └─[ICG_L2]──→ L2缓存
      │
      └─[ICG_L1]──→ 接口模块
```

**动态时钟管理策略**

1. **预测性门控**：基于指令流预测未来的模块使用
2. **延迟门控**：检测到空闲后延迟若干周期再门控
3. **分级唤醒**：按需逐级开启时钟域

**AI推理的特殊考虑**

在神经网络推理中，计算具有明显的阶段性：

```
推理流程：
[输入层] → [卷积层1] → [池化] → [卷积层2] → ... → [全连接] → [输出]
    ↓          ↓          ↓         ↓                  ↓
  激活      激活→关闭    激活→关闭   激活→关闭         激活→关闭
```

可以实现流水线式的时钟管理，每个阶段完成后立即关闭相应模块的时钟。

### 14.1.4 时钟门控的实现策略

**1. 基于FSM的门控控制**

有限状态机可以精确控制各模块的时钟：

```verilog
// 状态机控制的时钟门控
typedef enum {IDLE, CONV, POOL, FC} state_t;
state_t current_state;

assign conv_clk_en = (current_state == CONV);
assign pool_clk_en = (current_state == POOL);
assign fc_clk_en   = (current_state == FC);
```

**2. 基于计数器的自动门控**

```verilog
// 空闲检测与自动门控
reg [7:0] idle_counter;
wire auto_gate = (idle_counter > IDLE_THRESHOLD);

always @(posedge clk) begin
    if (activity_detected)
        idle_counter <= 0;
    else if (!idle_counter[7])  // 未溢出
        idle_counter <= idle_counter + 1;
end
```

**3. 软件控制的门控**

通过配置寄存器允许软件精确控制时钟门控：

```c
// 软件控制示例
#define CLK_GATE_REG  0x10000100
#define CONV_CLK_BIT  (1 << 0)
#define DSP_CLK_BIT   (1 << 1)

void enable_conv_clock() {
    *((volatile uint32_t*)CLK_GATE_REG) |= CONV_CLK_BIT;
}
```

### 14.1.5 时钟门控效率分析

**门控效率指标**

1. **时钟门控覆盖率**：
$$\text{覆盖率} = \frac{\text{门控寄存器数}}{\text{总寄存器数}} \times 100\%$$

2. **有效门控率**：
$$\text{有效率} = \frac{\text{实际节省功耗}}{\text{理论最大节省功耗}} \times 100\%$$

3. **门控开销**：
$$\text{开销} = \frac{P_{ICG\_total}}{P_{clock\_total}} \times 100\%$$

**优化准则**

1. **避免过度门控**：
   - 频繁切换的信号不适合门控
   - 活动率 > 0.5 时门控收益有限

2. **门控粒度选择**：
   - 细粒度：8-32个寄存器
   - 中粒度：32-256个寄存器  
   - 粗粒度：整个功能模块

3. **时序影响考虑**：
   - ICG引入的延迟影响时钟偏斜
   - 需要在时钟树综合时特殊处理

**实际案例数据**

在典型的AI推理芯片中，时钟门控的效果：
- 卷积层：40-50%时钟功耗降低
- 全连接层：30-40%降低
- 控制逻辑：60-70%降低
- 整体芯片：35-45%时钟功耗降低

## 14.2 电源门控与电源岛

电源门控（Power Gating）是减少静态功耗的关键技术，通过完全切断不活跃模块的电源来消除泄漏电流。在AI推理芯片中，由于计算的间歇性特征，电源门控可以显著降低待机功耗。

### 14.2.1 电源门控原理

**静态功耗的来源**

随着工艺节点的缩小，静态功耗占比不断增加：

$$P_{static} = V_{dd} \cdot I_{leak} = V_{dd} \cdot (I_{sub} + I_{gate} + I_{junction})$$

其中：
- $I_{sub}$：亚阈值泄漏电流，与$e^{-V_{th}/nkT}$成正比
- $I_{gate}$：栅极泄漏电流，随氧化层厚度减小指数增长
- $I_{junction}$：结泄漏电流

**电源门控的基本架构**

```
    VDD
     │
    [P型开关]  ← 睡眠控制信号（SLEEP_N）
     │
   VVDD（虚拟VDD）
     │
  [逻辑块]
     │
   VGND（虚拟GND）
     │
    [N型开关]  ← 睡眠控制信号（SLEEP）
     │
    GND
```

电源开关可以是header（PMOS，切断VDD）或footer（NMOS，切断GND）配置。Header更常用因为PMOS有更好的导通特性。

**功耗节省分析**

电源门控的功耗模型：

$$P_{total} = P_{active} \cdot t_{on} + P_{sleep} \cdot t_{off} + E_{transition} \cdot f_{switch}$$

其中：
- $P_{active}$：活跃时的功耗
- $P_{sleep}$：睡眠时的残余功耗（开关泄漏）
- $E_{transition}$：状态切换能量开销
- $f_{switch}$：切换频率

盈亏平衡时间（Break-even time）：

$$t_{BE} = \frac{E_{overhead}}{P_{active} - P_{sleep}}$$

只有当关断时间 > $t_{BE}$ 时，电源门控才有正收益。

### 14.2.2 电源岛设计

**电源岛划分策略**

电源岛（Power Island）是可以独立控制电源的逻辑区域。合理的划分需要考虑：

1. **功能相关性**：
   - 同时使用的模块划分到同一岛
   - 独立功能模块各自成岛

2. **粒度权衡**：
   ```
   粗粒度                          细粒度
   ┌─────────────┐              ┌───┬───┬───┐
   │             │              │岛1│岛2│岛3│
   │   单一大岛   │      vs      ├───┼───┼───┤
   │             │              │岛4│岛5│岛6│
   └─────────────┘              └───┴───┴───┘
   
   优点：开销小                  优点：灵活性高
   缺点：灵活性差                缺点：面积开销大
   ```

3. **AI推理的典型划分**：
   ```
   ┌─────────────────────────────────────┐
   │            Always-On域              │
   │  (控制器、配置寄存器、中断处理)        │
   └─────────────────────────────────────┘
   
   ┌──────────┐ ┌──────────┐ ┌──────────┐
   │  卷积岛   │ │  DSP岛   │ │ 向量处理岛 │
   └──────────┘ └──────────┘ └──────────┘
   
   ┌──────────┐ ┌──────────┐ ┌──────────┐
   │  SRAM岛1 │ │  SRAM岛2 │ │  DMA岛   │
   └──────────┘ └──────────┘ └──────────┘
   ```

**跨电源域接口设计**

不同电源岛之间需要特殊的接口电路：

1. **隔离单元（Isolation Cell）**：
   ```verilog
   // 隔离单元功能
   assign isolated_signal = iso_enable ? 1'b0 : input_signal;
   ```

2. **电平转换器（Level Shifter）**：
   当不同岛使用不同电压时需要

3. **保持单元（Retention Cell）**：
   保存关键状态信息

**电源域交叉的时序处理**

```
   域A（开启）           域B（关断→开启）
      │                     │
      │    ISO=1            │ (输出被钳位)
      ├─────────X──────────→│
      │                     │
      │    ISO=0            │ 域B唤醒
      ├─────────────────────→│ (正常传输)
```

### 14.2.3 开关单元设计

**开关晶体管尺寸优化**

开关尺寸影响性能和面积的权衡：

$$R_{switch} = \frac{V_{drop}}{I_{peak}} = \frac{V_{dd} \cdot \delta}{I_{peak}}$$

其中$\delta$是允许的电压降比例（通常3-5%）。

开关宽度计算：
$$W_{switch} = \frac{I_{peak} \cdot L}{μ \cdot C_{ox} \cdot (V_{gs} - V_{th}) \cdot V_{drop}}$$

**分布式vs集中式开关**

```
分布式开关：                   集中式开关：
┌─┬─┬─┬─┬─┬─┬─┬─┐          ┌──────────────┐
│S│S│S│S│S│S│S│S│          │              │
├─┴─┴─┴─┴─┴─┴─┴─┤          │   大开关阵列  │
│               │          │              │
│    逻辑块     │          ├──────────────┤
│               │          │    逻辑块     │
└───────────────┘          └──────────────┘

优点：IR drop小              优点：控制简单
缺点：面积开销大             缺点：IR drop大
```

**开关控制时序**

渐进式开启减少涌流（Rush Current）：

```
SLEEP_N信号：
      ┌─────┐
──────┘     └─── (粗开关，快速)
        ┌───────┐
────────┘       └─ (细开关，延迟开启)

电流曲线：
     ╱╲    (涌流峰值被削减)
    ╱  ╲___
   ╱        ───
```

**多阈值开关设计**

使用高阈值（HVT）晶体管作为开关以减少泄漏：

```
特性对比：
           标准Vt    高Vt开关
泄漏电流     1x       0.1x
导通电阻     1x       1.5x
面积需求     1x       1.5x
```

### 14.2.4 唤醒序列优化

**唤醒延迟分析**

电源岛的唤醒时间包括：

1. **电源稳定时间**：
   $$t_{power} = \frac{C_{total} \cdot V_{dd}}{I_{charge}}$$

2. **时钟稳定时间**：PLL/DLL锁定

3. **状态恢复时间**：从保持寄存器恢复

**分级唤醒策略**

```
时间 →
T0: Always-On域 ━━━━━━━━━━━━━━━━━━━━━━━
T1: 控制逻辑    ━━━━━━━━━━━━━━━━━
T2: SRAM        ━━━━━━━━━━━━
T3: 计算单元          ━━━━━━━━━
T4: 接口                    ━━━━

功耗峰值被分散，减少电源网络压力
```

**预测性唤醒**

基于历史模式预测未来需求：

```python
# 预测算法伪代码
def predict_wakeup(history, threshold):
    # 计算平均睡眠时长
    avg_sleep = mean(history.sleep_durations)
    
    # 如果接近典型唤醒时间，提前唤醒
    if current_sleep_time > avg_sleep - margin:
        initiate_wakeup()
    
    # 基于活动模式的预测
    if detect_pattern(history.activity):
        schedule_wakeup(predicted_time)
```

**唤醒能量优化**

最小化唤醒能量开销：

$$E_{wakeup} = C_{decap} \cdot V_{dd}^2 + \int_0^{t_{wakeup}} P_{leakage}(t) dt$$

优化方法：
1. 减少去耦电容充电
2. 使用部分唤醒（只唤醒需要的部分）
3. 电荷回收技术

**AI推理的唤醒优化**

针对神经网络推理的特殊优化：

```
层间流水线唤醒：
Layer N-1: ████████░░░░░░
Layer N:   ░░██████████░░
Layer N+1: ░░░░████████░░

每层在前一层完成前适时唤醒，
实现零等待的流水线执行
```

实际测量数据（28nm工艺）：
- 唤醒时间：10-100 μs
- 唤醒能量：10-100 pJ/gate
- 泄漏降低：10-1000x
- 面积开销：5-15%

## 14.3 保持寄存器与状态保存

在电源门控期间，逻辑块内的所有状态信息都会丢失。保持寄存器（Retention Register）技术允许在断电前保存关键状态，并在上电后快速恢复，这对于维持系统连续性至关重要。

### 14.3.1 状态保存的必要性

**状态丢失的影响**

当电源被切断时，所有易失性存储元件（触发器、锁存器、SRAM）的内容都会丢失。这包括：

1. **架构状态**：
   - 程序计数器（PC）
   - 状态寄存器（PSR）
   - 中断使能/屏蔽寄存器
   - 配置寄存器

2. **微架构状态**：
   - 流水线寄存器
   - 缓存标签和有效位
   - 分支预测器状态
   - TLB内容

3. **应用数据**：
   - 中间计算结果
   - 累加器值
   - 循环计数器
   - 临时变量

**状态分类与保存策略**

不是所有状态都需要保存，根据重要性和恢复成本可分为：

```
状态类型        保存策略              示例
─────────────────────────────────────────────
关键状态        必须保存              PC、中断状态
重要状态        选择性保存            配置寄存器
可重建状态      不保存，重新计算       缓存内容
临时状态        不保存                临时变量
```

**保存开销分析**

状态保存的总开销包括：

$$E_{retention} = E_{save} + E_{hold} \cdot t_{sleep} + E_{restore}$$

其中：
- $E_{save}$：保存状态的能量
- $E_{hold}$：保持期间的静态能量
- $E_{restore}$：恢复状态的能量
- $t_{sleep}$：睡眠时间

只有当节省的能量大于保存开销时才有意义：

$$E_{saved} = P_{active} \cdot t_{sleep} > E_{retention}$$

### 14.3.2 保持寄存器架构

**基本保持触发器结构**

保持触发器包含两个存储元件：主触发器（Master FF）和影子锁存器（Shadow Latch）：

```
          VDD_MAIN (可断电)           VDD_RET (始终供电)
               │                           │
         ┌─────┴──────┐             ┌──────┴──────┐
    D ──→│  主触发器   │────SAVE───→│  影子锁存器  │
         │   (工作)    │←──RESTORE──│   (保持)    │
    CLK→│            │             │             │
         └──────┬─────┘             └─────────────┘
                ↓
                Q
```

工作模式：
1. **正常模式**：主触发器工作，影子锁存器空闲
2. **保存模式**：SAVE信号将数据传输到影子锁存器
3. **睡眠模式**：主电源关断，影子锁存器保持数据
4. **恢复模式**：RESTORE信号将数据传回主触发器

**保持触发器的设计变体**

1. **球形保持触发器（Balloon Retention FF）**：
   ```verilog
   module retention_ff (
       input  wire d, clk, save, restore,
       input  wire vdd_main, vdd_ret,
       output reg  q
   );
       reg shadow;  // 使用VDD_RET供电
       
       always @(posedge clk)
           if (!restore) q <= d;
       
       always @(posedge save)
           shadow <= q;
           
       always @(posedge restore)
           q <= shadow;
   endmodule
   ```

2. **主从保持触发器**：
   利用主从结构，从锁存器作为保持元件：
   ```
   主锁存器(VDD_MAIN) → 从锁存器(VDD_RET)
                        ↓
                     保持元件
   ```

3. **基于FRAM的非易失触发器**：
   使用铁电材料实现真正的非易失性，无需持续供电

**保持触发器的开销**

```
指标          标准FF    保持FF    开销比例
───────────────────────────────────────
面积          1.0x      1.5-2x    +50-100%
延迟          1.0x      1.05x     +5%
动态功耗      1.0x      1.1x      +10%
泄漏功耗      1.0x      1.2x      +20%
```

**选择性替换策略**

不是所有触发器都需要替换为保持触发器：

```python
def select_retention_registers(design, critical_ratio=0.2):
    """选择需要保持的寄存器"""
    # 1. 识别关键路径
    critical_regs = identify_critical_state(design)
    
    # 2. 成本效益分析
    candidates = []
    for reg in design.registers:
        benefit = calc_retention_benefit(reg)
        cost = calc_retention_cost(reg)
        if benefit/cost > threshold:
            candidates.append(reg)
    
    # 3. 总量控制
    num_retention = min(
        len(candidates),
        int(len(design.registers) * critical_ratio)
    )
    
    return candidates[:num_retention]
```

### 14.3.3 扫描链保存策略

扫描链不仅用于测试，还可以用于状态保存和恢复，特别适合大规模状态保存。

**扫描链基础结构**

```
正常模式：
D0→[FF0]→Q0  D1→[FF1]→Q1  D2→[FF2]→Q2  D3→[FF3]→Q3

扫描模式（SCAN_EN=1）：
SCAN_IN→[FF0]→[FF1]→[FF2]→[FF3]→SCAN_OUT
```

**用于状态保存的扫描链设计**

1. **专用保存扫描链**：
   ```
   工作触发器链：
   [FF0]─[FF1]─[FF2]─[FF3]─...─[FFn]
     ↓     ↓     ↓     ↓         ↓
   保存扫描链：
   [SR0]─[SR1]─[SR2]─[SR3]─...─[SRn]→外部存储
   ```

2. **分段扫描链**：
   将长链分成多个短链，并行操作：
   ```
   链1: [FF0-FF255]   → SRAM Bank0
   链2: [FF256-FF511] → SRAM Bank1
   链3: [FF512-FF767] → SRAM Bank2
   链4: [FF768-FF1023]→ SRAM Bank3
   
   并行度=4, 保存时间减少4倍
   ```

**扫描链保存的时序控制**

```
保存序列：
CLK:     ┐┌┐┌┐┌┐┌┐┌┐┌┐┌┐┌┐┌┐┌
SCAN_EN: ────┐═══════════════┌──
SAVE:    ──┐═══════════════════
         准备  扫出(N周期)   完成

恢复序列：
CLK:     ┐┌┐┌┐┌┐┌┐┌┐┌┐┌┐┌┐┌┐┌
SCAN_EN: ────┐═══════════════┌──
RESTORE: ──┐═══════════════════
         准备  扫入(N周期)   完成
```

**压缩技术**

减少保存的数据量：

1. **运行长度编码（RLE）**：
   ```
   原始: 00000000111111110000
   编码: 0x8, 1x8, 0x4
   压缩比: 20bits → 6 symbols
   ```

2. **差分编码**：
   只保存相对于默认值的差异：
   ```python
   def differential_save(current_state, default_state):
       diff_mask = current_state ^ default_state
       diff_positions = get_bit_positions(diff_mask)
       return (diff_positions, extract_bits(current_state, diff_mask))
   ```

3. **哈希签名验证**：
   ```
   保存时: signature = hash(state)
   恢复时: verify(restored_state, signature)
   ```

**扫描链保存的优缺点**

优点：
- 复用现有测试基础设施
- 可保存所有触发器状态
- 易于实现和验证

缺点：
- 保存/恢复时间长（N个周期）
- 需要额外的存储器
- 功耗开销较大

### 14.3.4 部分状态保存优化

并非所有状态都需要保存，智能的部分保存策略可以显著减少开销。

**状态重要性分析**

基于静态和动态分析确定状态重要性：

1. **静态分析**：
   ```python
   def analyze_state_criticality(rtl_design):
       critical_states = set()
       
       # 架构可见状态
       critical_states.update(find_arch_registers())
       
       # 控制路径状态
       critical_states.update(find_fsm_registers())
       
       # 配置寄存器
       critical_states.update(find_config_registers())
       
       # 跨时钟域同步器
       critical_states.update(find_cdc_registers())
       
       return critical_states
   ```

2. **动态分析**：
   基于仿真的活性分析：
   ```
   寄存器活性 = 状态改变次数 / 总周期数
   
   低活性(<0.01): 可能是配置寄存器，需要保存
   中活性(0.01-0.5): 选择性保存
   高活性(>0.5): 临时数据，不需保存
   ```

**分层保存策略**

```
第0层（必须保存）：
├── PC、SP等架构寄存器
├── 中断控制器状态
└── 电源管理FSM

第1层（建议保存）：
├── 配置寄存器
├── DMA描述符
└── 定时器计数器

第2层（可选保存）：
├── 性能计数器
├── 调试寄存器
└── 统计信息

第3层（不保存）：
├── 流水线寄存器
├── 临时计算结果
└── 缓存内容
```

**自适应保存策略**

根据预期睡眠时间动态决定保存范围：

$$\text{保存层数} = \begin{cases}
0层 & \text{if } t_{sleep} < 10\mu s \\
0-1层 & \text{if } 10\mu s \leq t_{sleep} < 100\mu s \\
0-2层 & \text{if } 100\mu s \leq t_{sleep} < 1ms \\
全部 & \text{if } t_{sleep} \geq 1ms
\end{cases}$$

**增量保存技术**

只保存自上次保存以来发生变化的状态：

```verilog
module incremental_save (
    input clk, save_en,
    input [31:0] state_vector,
    output reg [31:0] saved_state,
    output reg [31:0] dirty_mask
);
    always @(posedge clk) begin
        if (save_en) begin
            dirty_mask <= dirty_mask & ~(state_vector ^ saved_state);
            saved_state <= state_vector;
        end else begin
            dirty_mask <= dirty_mask | (state_vector ^ saved_state);
        end
    end
endmodule
```

**AI推理的状态保存优化**

神经网络推理的特殊考虑：

1. **权重不需保存**：推理时权重是只读的
2. **激活值选择性保存**：只保存无法重算的中间结果
3. **批处理状态**：批次间可以完全断电
4. **流水线状态**：可以drain流水线而不保存

实际案例数据（移动AI芯片）：
- 总触发器数：~500K
- 保持触发器数：~50K (10%)
- 状态保存时间：~100μs
- 状态恢复时间：~50μs
- 能量开销：~10nJ
- 睡眠盈亏点：~1ms

## 14.4 自适应电压调节（AVS）

### 14.4.1 AVS基本原理

### 14.4.2 过程监控器设计

### 14.4.3 闭环控制系统

### 14.4.4 AVS与DVFS的协同

## 14.5 工业界案例：Intel Movidius VPU

### 14.5.1 Myriad架构概览

### 14.5.2 多级功耗管理

### 14.5.3 SHAVE处理器的时钟门控

### 14.5.4 功耗岛划分策略

### 14.5.5 实测能效分析

## 14.6 高级话题：共振时钟与能量回收

### 14.6.1 共振时钟原理

### 14.6.2 LC谐振网络设计

### 14.6.3 能量回收架构

### 14.6.4 实际设计挑战

## 本章小结

## 练习题

## 常见陷阱与错误

## 最佳实践检查清单