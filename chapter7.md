# 第7章：布局规划与布线

布局规划与布线是数字电路物理设计的核心阶段，直接影响芯片的性能、面积和功耗特性。本章将深入介绍OpenROAD完整物理设计流程，掌握Magic版图编辑器的使用技巧，并学习设计规则检查(DRC)的实施与问题修复。通过本章学习，您将能够独立完成从网表到最终版图的完整后端设计流程，并具备解决复杂物理设计问题的实战能力。

**学习目标：**
- 掌握OpenROAD完整物理设计流程的配置与执行
- 熟练使用Magic进行版图查看、编辑和优化
- 理解DRC检查原理，能快速定位和修复设计规则违例
- 建立完善的物理设计工程管理体系

## OpenROAD完整流程

OpenROAD是当前最成熟的开源物理设计工具，集成了从网表到版图的完整流程。其模块化架构使得各个设计阶段既可独立运行，又能无缝衔接，是构建自动化后端设计流程的理想选择。

### 工具架构与核心组件

OpenROAD采用统一的数据库架构，各功能模块共享设计数据，避免了传统EDA工具间的格式转换开销：

```
OpenROAD Architecture
┌─────────────────────────────────────────┐
│              OpenROAD-flow              │
├─────────────────────────────────────────┤
│  Floorplan │ Placement │ CTS │ Routing  │
├─────────────────────────────────────────┤
│           OpenDB (Unified Database)      │
├─────────────────────────────────────────┤
│  Netlist │ Constraints │ Technology     │
└─────────────────────────────────────────┘
```

**核心模块功能：**
- **Floorplan**: 芯片轮廓定义、电源规划、宏单元预布局
- **Placement**: 标准单元布局优化，支持全局和详细布局
- **CTS**: 时钟树综合，时钟偏斜和功耗优化
- **Routing**: 全局和详细布线，DRC/LVS clean实现

### 环境配置与工程初始化

首先建立OpenROAD设计工程的标准目录结构：

```bash
# 创建工程目录
mkdir -p openroad_project/{src,scripts,constraints,results,reports}
cd openroad_project

# 目录结构说明
tree .
├── src/              # RTL源码和网表文件
├── scripts/          # 设计流程脚本
├── constraints/      # 时序约束文件
├── results/          # 中间结果文件
└── reports/          # 分析报告
```

配置工艺库环境变量：

```bash
# 设置PDK路径 (以sky130为例)
export PDK_ROOT=/path/to/sky130
export PDK=sky130A

# OpenROAD环境配置
export OPENROAD_ROOT=/opt/openroad
export PATH=$OPENROAD_ROOT/bin:$PATH
```

### Floorplan设计与规划

Floorplan阶段确定芯片的整体布局框架。创建基础配置文件 `scripts/floorplan.tcl`：

```tcl
# OpenROAD Floorplan脚本
source $::env(PDK_ROOT)/sky130A/libs.tech/openlane/sky130_fd_io/config.tcl

# 读取网表和库文件
read_lef $::env(PDK_ROOT)/sky130A/libs.ref/sky130_fd_sc_hd/techlef/sky130_fd_sc_hd.tlef
read_lef $::env(PDK_ROOT)/sky130A/libs.ref/sky130_fd_sc_hd/lef/sky130_fd_sc_hd.lef

read_def results/synthesis.def
read_liberty $::env(PDK_ROOT)/sky130A/libs.ref/sky130_fd_sc_hd/lib/sky130_fd_sc_hd__tt_025C_1v80.lib

# 设置核心区域利用率
set core_utilization 0.65
set aspect_ratio 1.0

# 执行floorplan
initialize_floorplan \
  -utilization $core_utilization \
  -aspect_ratio $aspect_ratio \
  -core_space 5 \
  -die_space 10

# 电源环规划
add_global_connection -net VDD -pin_pattern ^VDD$ -power
add_global_connection -net VDD -pin_pattern ^VDDA$ -power
add_global_connection -net VSS -pin_pattern ^VSS$ -ground
add_global_connection -net VSS -pin_pattern ^VSSA$ -ground

# 电源条带设置
pdngen -verbose

# 输出结果
write_def results/floorplan.def
report_design_area
```

执行Floorplan：

```bash
cd scripts
openroad -no_init floorplan.tcl | tee ../reports/floorplan.log
```

**关键参数调优指导：**
- `core_utilization`: 0.6-0.8为最佳范围，过高影响布线，过低浪费面积
- `aspect_ratio`: 接近1.0的正方形芯片通常布线效果最佳
- `core_space/die_space`: 根据焊盘需求调整，一般5-20um

### Placement优化策略

Placement阶段的目标是最小化线长和时序违例。创建 `scripts/placement.tcl`：

```tcl
# 读取floorplan结果
read_def results/floorplan.def

# 全局布局优化
global_placement -density 0.65 \
                -pad_left 2 \
                -pad_right 2

# 布局合法化
legalize_placement

# 详细布局优化，多次迭代
for {set i 0} {$i < 5} {incr i} {
    puts "Detailed placement iteration $i"
    detailed_placement
    improve_placement

    # 中间结果检查
    check_placement -verbose
    report_worst_slack
}

# 输出布局结果
write_def results/placement.def

# 生成布局质量报告
report_design_area
report_power
set timing_report [report_worst_slack]
puts "布局后最差时序松弛: $timing_report"
```

**高级布局优化技巧：**

1. **拥塞感知布局**：
```tcl
# 启用拥塞感知模式
set_global_routing_layer_adjustment metal1-metal6 0.5
global_placement -congestion_driven -target_density 0.6
```

2. **时序驱动布局**：
```tcl
# 读取时序约束
read_sdc constraints/design.sdc
# 时序驱动全局布局
global_placement -timing_driven -skip_initial_place
```

### Routing实现与优化

布线是物理设计的最终阶段，需要在满足DRC的前提下实现所有网络连接。创建 `scripts/routing.tcl`：

```tcl
# 读取布局结果
read_def results/placement.def

# 全局布线配置
set_global_routing_layer_adjustment metal1-metal3 0.8
set_global_routing_layer_adjustment metal4-metal6 1.0

# 全局布线执行
global_route -guide_file results/route.guide \
            -verbose 1 \
            -overflow_iterations 100

# 详细布线优化
detailed_route -guide results/route.guide \
              -output_drc results/route.drc \
              -output_maze results/route.maze

# 多次优化迭代，解决DRC违例
for {set i 0} {$i < 3} {incr i} {
    puts "详细布线优化轮次 $i"

    # DRC修复
    if {[file exists results/route.drc]} {
        repair_design -max_wire_length 500
    }

    # 天线效应修复
    repair_antennas

    # 重新执行详细布线
    detailed_route -guide results/route.guide
}

# 最终结果输出
write_def results/route.def
write_gds results/final_layout.gds

# 生成分析报告
report_checks -format full_clock_expanded
report_tns
report_wns
puts "布线完成，DRC违例数：[check_drc -report results/drc_final.rpt]"
```

**高级布线优化策略：**

1. **层次化布线管理**：
```tcl
# 为不同信号类型分配布线层
set_routing_layers -signal metal1-metal6
set_routing_layers -clock metal3-metal6
set_routing_layers -power metal4-metal6
```

2. **关键网络布线约束**：
```tcl
# 为时钟网络设置特殊约束
create_route_type -name clock_route \
                 -width_multiplier 2 \
                 -spacing_multiplier 2

set_net_routing_type [get_nets clk*] clock_route
```

### 完整自动化流程脚本

将所有阶段整合为自动化脚本 `scripts/run_backend.tcl`：

```tcl
#!/usr/bin/env tclsh
# OpenROAD完整后端自动化流程

proc run_backend_flow {design_name} {
    puts "开始 $design_name 后端设计流程"

    # 阶段1：Floorplan
    puts "执行Floorplan..."
    source scripts/floorplan.tcl
    if {![file exists results/floorplan.def]} {
        error "Floorplan失败"
    }

    # 阶段2：Placement
    puts "执行Placement..."
    source scripts/placement.tcl

    # 检查布局质量
    set slack [report_worst_slack]
    if {$slack < -0.5} {
        puts "警告：布局后时序较差，slack = $slack ns"
    }

    # 阶段3：Routing
    puts "执行Routing..."
    source scripts/routing.tcl

    # 最终质量检查
    set drc_count [check_drc]
    set lvs_clean [check_connectivity]

    puts "后端流程完成"
    puts "DRC违例: $drc_count"
    puts "连通性检查: $lvs_clean"

    return [expr {$drc_count == 0 && $lvs_clean}]
}

# 执行流程
if {[run_backend_flow "my_design"]} {
    puts "后端设计成功完成"
} else {
    puts "后端设计存在问题，需要手工修复"
}
```

**Makefile自动化集成**：

```makefile
# OpenROAD后端设计Makefile
DESIGN_NAME = my_design
PDK_ROOT = /path/to/sky130

.PHONY: backend clean reports

backend: results/final_layout.gds

results/floorplan.def: src/$(DESIGN_NAME).v constraints/$(DESIGN_NAME).sdc
	mkdir -p results reports
	openroad -no_init scripts/floorplan.tcl

results/placement.def: results/floorplan.def
	openroad -no_init scripts/placement.tcl

results/route.def: results/placement.def
	openroad -no_init scripts/routing.tcl

results/final_layout.gds: results/route.def
	openroad -no_init -c "read_def results/route.def; write_gds results/final_layout.gds"

reports: results/final_layout.gds
	@echo "生成设计报告..."
	@openroad -no_init scripts/generate_reports.tcl

clean:
	rm -rf results/* reports/*

# 质量检查目标
check: results/final_layout.gds
	magic -dnull -noconsole -T $(PDK_ROOT)/sky130A/libs.tech/magic/sky130A.tech \
	      -c "gds read results/final_layout.gds; drc check; quit"
```

通过这套完整的OpenROAD流程，可以实现从RTL到GDSII的全自动后端设计。流程的关键在于合理的参数配置和多轮迭代优化，确保最终设计满足时序、面积和DRC要求。
