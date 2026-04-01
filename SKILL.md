# verilog-code-inspector

Verilog 代码审查技能。用于深入分析 Verilog/SystemVerilog 代码，从**设计哲学、设计方法、作者习惯**等隐藏层面入手，发现潜在漏洞。

## 激活条件

- 提到 Verilog 代码审查、代码审计
- 提到 Verilog 漏洞挖掘、硬件安全分析
- 要求分析代码风格、设计模式、编码习惯

## 核心方法论

### 一、设计哲学分析

**目标**：理解作者的设计意图和核心原则

| 维度 | 问题 | 检查点 |
|------|------|--------|
| **架构思路** | 顶层是如何划分子模块的？ | 时钟域划分、复位策略、接口定义 |
| **设计假设** | 作者默认了什么前提？ | 数据位宽、时钟频率、信号有效性 |
| **复杂度控制** | 如何管理状态机和逻辑深度？ | 状态编码方式、流水线级数 |
| **可配置性** | 参数化设计的边界？ | 参数默认值、配置灵活性 |

**常用命令**：
```bash
# 提取 module 定义
grep -n "^module" *.v

# 提取参数
grep -n "parameter" *.v

# 提取时钟域
grep -n "clk\|clock" *.v
```

### 二、设计方法识别

**目标**：识别作者使用的设计方法和模式

#### 1. 状态机模式
- **一段式**：所有状态逻辑在一个 always 块
- **二段式**：状态更新 + 输出组合分离
- **三段式**：现态→次态→输出三段分离

**检查点**：
```verilog
// 观察状态编码方式
parameter S_IDLE = 3'b000;  // binary
parameter S_IDLE = 3'd0;   // decimal
parameter S_IDLE = 3'b001;  // one-hot
```

#### 2. 跨时钟域 CDC 处理
- **同步器**：2级触发器 vs 3级
- **FIFO**：握手 vs 异步 FIFO
- **gray code**：指针编码

**检查点**：
```verilog
// 检查同步器级数
always @(posedge clk) begin
    sync1 <= async_in;
    sync2 <= sync1;  // 2级？3级？
end
```

#### 3. 复位策略
- **同步复位**：`always @(posedge clk) if (rst) ...`
- **异步复位**：`always @(posedge clk or negedge rst_n) ...`
- **混合**：部分同步部分异步

#### 4. 流水线设计
- **级数**：多少级 register 延迟
- **反压**：flow control 机制
- **冒险**：组合逻辑路径是否平衡

### 三、作者习惯指纹

**目标**：从代码风格推断作者背景和习惯

| 特征 | 可能的背景 |
|------|-----------|
| 使用 `'` 还是 `.` 命名 | 数字电路 vs 软件背景 |
| 状态机风格 | 资深 vs 新手 |
| 注释密度 | 重视文档 vs 快速实现 |
| 命名风格 | snake_case / camelCase / 全大写 |
| 参数化程度 | 可配置 vs 硬编码 |

**关键习惯检查**：
```verilog
// 1. 命名风格
clk_gen u_clk (.clk_in, .clk_out);  // Instance 命名
// vs
CLK_GEN u0 (.CLK_IN(CLK_IN), .CLK_OUT(CLK_OUT));

// 2. 时序控制
always @(*)       // 组合逻辑
always @(posedge) // 时序逻辑

// 3. 赋值方式
assign y = a & b;   // 组合
always @(posedge clk) y <= a & b;  // 时序
```

### 四、漏洞挖掘路径

基于前三步的分析结果，定位潜在漏洞：

#### 1. 设计假设漏洞
- **位宽溢出**：参数边界未检查
- **时钟域混淆**：异步信号未同步
- **复位顺序**：多复位冲突

```verilog
// 漏洞示例：位宽未考虑扩展
parameter WIDTH = 8;
always @(*) y = a + b;  // 如果 a,b = 255+255 溢出？
```

#### 2. 边界条件漏洞
- **状态机死锁**：未覆盖所有状态
- **FIFO 溢出/下溢**：指针边界
- **计数器回绕**：未考虑最大值

```verilog
// 漏洞示例：状态未完整
case (state)
    S_IDLE: next = S_READY;
    S_READY: next = S_IDLE;
    // 缺少 default？枚举未完整？
endcase
```

#### 3. 硬件特有漏洞
- **latch 意外生成**：组合逻辑未赋值
- **毛刺传播**：组合逻辑 Delay
- **glitch 敏感**：异步采样

```verilog
// 漏洞示例：意外 latch
always @(*) begin
    if (en)
        y = a;  // en=0 时 y 保持？ latch！
end
```

#### 4. 接口协议漏洞
- **握手未完成**：缺少 ready/valid
- **时序余量不足**：setup/hold margin
- **错误处理缺失**：异常分支

### 五、分析流程

```
1. 文件收集
   ↓
2. 设计哲学分析（架构、假设）
   ↓
3. 设计方法识别（FSM、CDC、流水线）
   ↓
4. 作者习惯指纹（风格、偏好）
   ↓
5. 漏洞假设生成（基于 2-4 的结论）
   ↓
6. 验证（仿真、形式验证）
```

### 六、常用工具

| 工具 | 用途 |
|------|------|
| `iverilog` | 仿真 |
| `verilator` | Lint + 仿真 |
| `gtkwave` | 波形查看 |
| `sv2v` | SystemVerilog → Verilog |
| `opal` | 形式验证 |

---

## 输出模板

```markdown
# Verilog 代码审查报告

## 1. 设计哲学
- 架构：
- 设计假设：
- 复杂度控制：

## 2. 设计方法
- 状态机类型：
- CDC 处理：
- 复位策略：
- 流水线：

## 3. 作者习惯
- 命名风格：
- 编码偏好：
- 注释密度：

## 4. 潜在漏洞
| 位置 | 风险 | 依据 |
|------|------|------|
|      |      |      |
```

---

## 相关技能

- `chip-protocol-corner-case` - 芯片协议 corner case 分析
- `verilog-security-baseline` - (future) Verilog 安全基线

## 扩展阅读

- **Verilog 编码规范**：IEEE 1364-2005, IEEE 1800-2017
- **硬件安全**：CHES, USENIX Security 硬件安全论文
- **CDC 设计**：Clifford Cummings 论文集
