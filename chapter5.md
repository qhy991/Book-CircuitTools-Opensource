# 第5章：形式化验证工具

## 学习目标

本章将深入探讨数字电路形式化验证的开源工具链，重点介绍SymbiYosys形式化验证框架、断言驱动验证方法论以及模型检查技术。读者将掌握：

- SymbiYosys的安装配置与基本使用方法
- 断言（assertion）的编写与验证策略
- 有界模型检查（BMC）与归纳证明技术
- 复杂时序属性的形式化表达与验证
- 形式化验证在工程实践中的最佳应用场景

形式化验证是数字电路设计中的"数学证明"，它不同于传统仿真的"测试驱动"方式，而是通过严格的数学推理来证明设计的正确性。对于安全关键应用（如航空航天、医疗设备、金融系统），形式化验证是不可或缺的质量保证手段。

## 5.1 SymbiYosys形式化验证框架

### 5.1.1 SymbiYosys架构与原理

SymbiYosys（简称`sby`）是Yosys生态系统中的形式化验证前端，它将SystemVerilog断言（SVA）转换为适合各种SAT/SMT求解器的格式。其核心架构如下：

```
Verilog/SystemVerilog     SymbiYosys        求解器引擎
      RTL代码         ────────────────▶   ┌─ ABC (BMC)
        +              解析转换         ├─ Yices2 (SMT)
     SVA断言           验证任务生成       ├─ Z3 (SMT)
                                       └─ Boolector (BV)
```

SymbiYosys的核心优势在于其求解器无关性——同一套断言可以在不同的求解引擎上运行，充分利用各求解器的专长：

- **ABC**：擅长组合逻辑和短时序的BMC
- **Yices2/Z3**：处理复杂约束和算术运算
- **Boolector**：位向量运算和内存模型

### 5.1.2 安装配置与环境准备

```bash
# 安装SymbiYosys及相关依赖
git clone https://github.com/YosysHQ/sby.git
cd sby && make install

# 安装常用求解器
# ABC (已包含在Yosys中)
# Yices2
wget https://yices.csl.sri.com/releases/2.6.2/yices-2.6.2-x86_64-pc-linux-gnu-static-gmp.tar.gz
tar -xzf yices-*.tar.gz && sudo cp yices-*/bin/* /usr/local/bin/

# Z3
sudo apt install z3 # 或从GitHub编译最新版本
```

验证安装是否成功：

```bash
$ sby --help
$ yices-smt2 --version
$ z3 --version
```

### 5.1.3 第一个形式化验证实例：计数器验证

让我们通过一个简单的4位计数器来演示SymbiYosys的基本使用：

**counter.sv**：
```systemverilog
module counter(
    input wire clk,
    input wire rst,
    input wire en,
    output reg [3:0] count
);

always @(posedge clk) begin
    if (rst)
        count <= 4'b0000;
    else if (en)
        count <= count + 1;
end

// 形式化验证属性
`ifdef FORMAL
    // 属性1：复位后计数器为0
    initial assume (rst);
    always @(posedge clk) begin
        if ($past(rst))
            assert(count == 0);
    end

    // 属性2：计数器不会溢出到非法状态
    always @(posedge clk) begin
        if (!$past(rst) && $past(en))
            assert(count == (($past(count) + 1) % 16));
    end

    // 属性3：使能信号无效时计数器保持不变
    always @(posedge clk) begin
        if (!$past(rst) && !$past(en))
            assert(count == $past(count));
    end
`endif

endmodule
```

**counter.sby**配置文件：
```ini
[tasks]
bmc
prove

[options]
bmc: mode bmc
bmc: depth 20
prove: mode prove
prove: depth 20

[engines]
bmc: abc bmc3
prove: abc pdr

[script]
read -formal counter.sv
prep -top counter

[files]
counter.sv
```

执行验证：

```bash
$ sby counter.sby
SBY 15:42:31 [counter] engine_0: ##   0:00:01  Checking assumptions in step 0..
SBY 15:42:31 [counter] engine_0: ##   0:00:01  Checking assertions in step 0..
SBY 15:42:31 [counter] engine_0: ##   0:00:01  BMC failed to prove inductiveness
SBY 15:42:32 [counter] engine_0: ##   0:00:02  Status: passed
SBY 15:42:32 [counter] summary: Elapsed clock time [H:MM:SS (secs)]: 0:00:02 (2)
SBY 15:42:32 [counter] summary: Elapsed process time [H:MM:SS (secs)]: 0:00:01 (1)
SBY 15:42:32 [counter] PASSED
```

## 5.2 断言驱动验证

### 5.2.1 SystemVerilog断言语言基础

SystemVerilog断言（SVA）是形式化验证的核心语言，它提供了表达时序属性的丰富语法。关键概念包括：

**即时断言（Immediate Assertions）**：
```systemverilog
// 组合逻辑检查
always_comb begin
    assert (addr < MEM_SIZE) else $error("地址超出范围");
end

// 时钟边沿检查
always @(posedge clk) begin
    assert (valid_req |-> addr_in_range) else $fatal("无效请求");
end
```

**并发断言（Concurrent Assertions）**：
```systemverilog
// 请求-确认握手协议
property req_ack;
    @(posedge clk) req |=> ##[1:5] ack;
endproperty
assert property(req_ack) else $error("握手超时");

// FIFO满状态检查
property fifo_full_behavior;
    @(posedge clk) (fifo_full && push && !pop) |=> fifo_full;
endproperty
assert property(fifo_full_behavior);
```

### 5.2.2 时序操作符详解

SVA的时序操作符是表达复杂时序关系的关键：

| 操作符 | 含义 | 示例 |
|--------|------|------|
| `##n` | 延迟n个时钟周期 | `req ##3 ack` (req后3周期ack) |
| `##[m:n]` | 延迟m到n个周期 | `start ##[1:5] done` |
| `[*n]` | 重复n次 | `busy[*3]` (busy连续3周期) |
| `[*m:n]` | 重复m到n次 | `wait_state[*0:10]` |
| `[->n]` | 非连续n次出现 | `error[->3]` (累计3次error) |

**实际应用示例：AXI4总线协议验证**
```systemverilog
// AXI4写事务完整性检查
property axi_write_transaction;
    @(posedge clk)
    (AWVALID && AWREADY) |->
    ##[0:$] (WVALID && WREADY && WLAST) ##1
    ##[0:15] (BVALID && BREADY);
endproperty

// AXI4读突发长度检查
property axi_burst_length;
    @(posedge clk)
    (ARVALID && ARREADY) |->
    ##[1:$] (RVALID && RREADY)[*ARLEN+1] ##0 RLAST;
endproperty
```

### 5.2.3 约束驱动验证策略

在形式化验证中，合理的约束（assumptions）是确保验证有效性的关键。约束过强会导致过拟合，约束过弱会产生误报：

```systemverilog
// FIFO验证示例 - 约束与断言的平衡
module fifo_formal(
    input clk, rst,
    input push, pop,
    input [7:0] data_in,
    output [7:0] data_out,
    output full, empty
);

`ifdef FORMAL
    // 环境约束 - 合理的输入行为模式
    assume property (@(posedge clk) push && full |=> !push);
    assume property (@(posedge clk) pop && empty |=> !pop);

    // 初始状态约束
    initial assume (rst);
    assume property (@(posedge clk) $rose(rst) |=> empty && !full);

    // 关键不变量断言
    assert property (@(posedge clk) !(empty && full));
    assert property (@(posedge clk) empty |-> (fifo_count == 0));
    assert property (@(posedge clk) full |-> (fifo_count == DEPTH));

    // 数据一致性断言
    sequence push_seq;
        !full && push ##1 !empty;
    endsequence

    property data_integrity;
        @(posedge clk)
        (push_seq, data_in = $past(data_in)) |->
        ##[1:DEPTH] (pop && !empty, data_out = data_in);
    endproperty
    assert property(data_integrity);
`endif

endmodule
```

### 5.2.4 覆盖率驱动的断言优化

形式化验证的覆盖率分析有助于发现断言的盲点：

```systemverilog
// 覆盖率组定义
covergroup cg_fifo_states @(posedge clk);
    cp_fifo_level: coverpoint fifo_count {
        bins empty = {0};
        bins low = {[1:DEPTH/4]};
        bins mid = {[DEPTH/4+1:3*DEPTH/4]};
        bins high = {[3*DEPTH/4+1:DEPTH-1]};
        bins full = {DEPTH};
    }

    cp_operations: coverpoint {push, pop} {
        bins idle = {2'b00};
        bins push_only = {2'b10};
        bins pop_only = {2'b01};
        bins push_pop = {2'b11};
    }

    // 交叉覆盖 - 关键状态转换
    cross_ops_states: cross cp_fifo_level, cp_operations {
        ignore_bins illegal = binsof(cp_fifo_level.empty) && binsof(cp_operations.pop_only);
        ignore_bins illegal2 = binsof(cp_fifo_level.full) && binsof(cp_operations.push_only);
    }
endgroup

// 功能覆盖率断言
cover property (@(posedge clk) push && !full ##1 !empty);
cover property (@(posedge clk) pop && !empty ##1 !full);
cover property (@(posedge clk) (push && pop && !full && !empty)[*5]);
```

## 5.3 模型检查技术

### 5.3.1 有界模型检查（BMC）原理与实践

有界模型检查通过展开时序逻辑为有限步数的组合问题，利用SAT求解器验证属性在给定深度内的正确性：

$$
BMC(M, \phi, k) = Init(s_0) \land \bigwedge_{i=0}^{k-1} T(s_i, s_{i+1}) \land \bigvee_{i=0}^{k} \neg\phi(s_i)
$$

其中：
- $M$：系统模型
- $\phi$：待验证属性
- $k$：展开深度
- $T$：状态转换关系

**SymbiYosys中的BMC配置**：

```ini
# bmc_deep.sby - 深度BMC验证配置
[options]
mode bmc
depth 100        # 深度100步
skip 10          # 跳过前10步（用于初始化）
tbtop top.tb     # 指定testbench模块

[engines]
abc bmc3         # 使用ABC的BMC3引擎
# z3            # 备选：Z3 SMT求解器
# yices         # 备选：Yices2 SMT求解器

[script]
read -formal design.sv
read -formal tb.sv
prep -top tb
chformal -early    # 早期形式化转换
chformal -delay 5  # 延迟5个时钟周期开始检查
```

**实战案例：流水线处理器关键路径验证**

```systemverilog
// 简化的5级流水线处理器
module pipeline_cpu(
    input clk, rst,
    input [31:0] instruction,
    output [31:0] result,
    output reg pipeline_stall,
    output reg [4:0] hazard_detected
);

// 流水线寄存器
reg [31:0] if_id_inst, id_ex_inst, ex_mem_inst, mem_wb_inst;
reg [31:0] id_ex_data, ex_mem_data, mem_wb_data;

`ifdef FORMAL
    // BMC约束：指令序列的合理性
    assume property (@(posedge clk)
        $stable(instruction) || $past(pipeline_stall));

    // 关键时序属性：数据冒险检测
    property data_hazard_detection;
        @(posedge clk)
        (id_ex_inst[20:16] == if_id_inst[25:21] &&
         id_ex_inst[31:26] inside {6'h20, 6'h23}) // load指令
        |-> ##1 hazard_detected[0];
    endproperty
    assert property(data_hazard_detection);

    // 流水线完整性：指令必须在5个周期内完成
    property instruction_completion;
        @(posedge clk)
        !rst && $rose(valid_instruction) |->
        ##[1:5] instruction_retired;
    endproperty
    assert property(instruction_completion);

    // 覆盖率：关键指令类型组合
    cover property (@(posedge clk)
        (if_id_inst[31:26] == 6'h23) ##1  // load
        (if_id_inst[31:26] == 6'h20) ##1  // add
        (if_id_inst[31:26] == 6'h04));    // branch
`endif

endmodule
```