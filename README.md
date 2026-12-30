<div align="center">

# Icebingk · Hardware & Systems Portfolio

**数字 IC · FPGA · 嵌入式系统 · 工程工具**

专注于把可综合 RTL、高速接口链路、嵌入式软硬协同与自动化脚本沉淀为可复盘的真实项目。

[![Portfolio](https://img.shields.io/badge/🚀%20项目作品集-icebingk.github.io-2563eb?style=for-the-badge)](https://icebingk.github.io)
[![Projects](https://img.shields.io/badge/📦%20全部项目与源码-Projects-0284c7?style=for-the-badge)](https://icebingk.github.io/projects/)
[![Nowcoder Quiz](https://img.shields.io/badge/🧠%20牛客专项题库-764%20题在线刷题-059669?style=for-the-badge)](https://icebingk.github.io/nowcoder-quiz/)
[![Blog](https://img.shields.io/badge/📝%20技术笔记-Blog-4f46e5?style=for-the-badge)](https://icebingk.github.io/blog/)

<br/>

<a href="https://icebingk.github.io/projects/">
  <img src="./assets/code-showcase.svg" alt="Icebingk 真实硬件 RTL 代码动态展示：uart_rx.v / mem_ecc_check.v / FIR.v" width="100%" />
</a>

</div>

---

## 🧭 项目版图

```mermaid
flowchart LR
    A["硬件与系统工程"] --> B["数字 IC 前后端"]
    A --> C["FPGA 架构与信号链"]
    A --> D["嵌入式与软硬协同"]
    A --> E["工程脚本与在线工具"]

    B --> B1["UART 全流程芯片<br/>RTL → DC → ICC → GDSII"]
    C --> C1["16 端口共享 SRAM 控制器<br/>SP/WRR · 64/72 ECC"]
    C --> C2["RISC-V + AD9238 + HDMI<br/>双通道波形系统"]
    C --> C3["高速接口板级验证<br/>PCIe / DDR / DP / MIPI"]
    D --> D1["FPGA + STM32 混合信号链<br/>AD/DA · 流水线 FIR · SPI"]
    D --> D2["PSoC 5LP 事件驱动 HMI<br/>125μs 时基 · UDB PWM"]
    E --> E1["牛客 764 题在线题库<br/>本地优先 + Supabase 三方合并"]
    E --> E2["Silicon Studio 个人主页<br/>Jekyll + IDE 代码展示窗"]
```

---

## 🚀 核心项目矩阵

| 方向 | 项目 | 关键架构与实测指标 | 技术栈 | 入口 |
| :--- | :--- | :--- | :--- | :--- |
| **数字 IC** | [**基于串口的全流程 IC 设计**](https://icebingk.github.io/projects/uart-asic/) | 115200 bps UART + 64-Byte 双环形缓冲；RTL→DC→ICC→GDSII，Clock Skew `0.09 ns` · Setup `+9.77 ns` · `0.23 mW` · DRC/LVS 0 错 | `Verilog` `DC` `ICC` `STA` | [详情与 RTL](https://icebingk.github.io/projects/uart-asic/) |
| **FPGA** | [**高速多端口共享缓存管理模块**](https://icebingk.github.io/projects/sram-controller/) | 16 端口 × 8 优先级队列，300 MHz，管理 32–64 块 288 Kbit SRAM；支持 SP/WRR QoS、17 端口轮询仲裁与 Hamming 64/72 SEC-DED 纠错 | `Verilog` `SV` `MMU` `ECC` `WRR` | [详情与 RTL](https://icebingk.github.io/projects/sram-controller/) |
| **FPGA** | [**RISC-V 芯片系统应用**](https://icebingk.github.io/projects/riscv-system/) | 三级流水线 `tinyriscv` SoC 集成双通道 AD9238 采集、双层 HDMI 实时波形叠加与 SPWM 激励链路 | `RISC-V` `Verilog` `AD9238` `HDMI` | [详情与 RTL](https://icebingk.github.io/projects/riscv-system/) |
| **FPGA** | [**FPGA 高速接口验证与顶层设计**](https://icebingk.github.io/projects/fpga-intern/) | PCIe / DDR / DisplayPort / MIPI 板级验证、Vivado ILA 协议抓波定位与多子模块顶层集成 | `FPGA` `PCIe` `DDR` `Vivado ILA` | [项目记录](https://icebingk.github.io/projects/fpga-intern/) |
| **嵌入式** | [**2025 全国电子设计大赛**](https://icebingk.github.io/projects/national-electronic-competition/) | FPGA 高速并行通路 + STM32 控制通信；含 AD9226/DA9764、异步 FIFO、参数化流水线 FIR（Python Q31 导出 `.coe`）与双 FIFO SPI | `FPGA` `STM32` `FIR` `Python` | [详情与源码](https://icebingk.github.io/projects/national-electronic-competition/) |
| **FPGA** | [**FPGA 程序设计实验集**](https://icebingk.github.io/projects/fpga-design/) | 双时钟域 `dpram2048x8` 光电门 HDMI 波形叠加、双 ROM SPWM 载波比较与死区时序 | `Verilog` `VHDL` `Vivado` | [详情与 RTL](https://icebingk.github.io/projects/fpga-design/) |
| **嵌入式** | [**基本人机接口实验**](https://icebingk.github.io/projects/basic-hmi-experiment/) | PSoC 5LP 125 μs 硬件时基非阻塞事件架构 + UDB 硬件门控调光，寄存器写入由 ~8000 次/秒降至 ~2 次/秒 | `PSoC 5LP` `C` `UDB` `PWM` | [项目记录](https://icebingk.github.io/projects/basic-hmi-experiment/) |
| **工具** | [**牛客专项知识题库**](https://icebingk.github.io/projects/nowcoder-quiz/) | 764 道数字电路 / Verilog / FPGA 专项题；本地优先 + Supabase 基线三方安全合并同步，零服务器部署 | `JS` `Supabase` `PostgreSQL` `RLS` | [在线使用](https://icebingk.github.io/nowcoder-quiz/) · [源码](https://github.com/Icebingk/nowcoder-quiz) |
| **工具** | [**个人技术主页**](https://icebingk.github.io) | 基于 Jekyll Collection 的项目作品集，Silicon Studio 双主题 + 首页交互式真实代码窗 + 零框架筛选搜索 | `Jekyll` `Liquid` `CSS` `JS` | [访问主页](https://icebingk.github.io) · [源码](https://github.com/Icebingk/Icebingk.github.io) |

---

## 💻 核心代码速览

点击展开即可在 GitHub 主页直接查看各项目真实核心片段，完整设计与上下文见作品集项目页：

<details open>
<summary><strong>🔹 Verilog · Hamming (72, 64) SEC-DED 单比特自动纠错（高速共享 SRAM 控制器）</strong></summary>

```verilog
// 伴随式计算：重算 8-bit 校验位 ^ 读出校验位
always @(*) begin
    chkbits_comp = (!sram_rst) ? 8'b0 : (chkbits_new ^ chkbits_old);
end

// 单比特错误自动定位翻转纠正，双比特错误置位 dbit_err 上报
always @(*) begin
    data_chk_out_r = data_chk_out_w;
    case (chkbits_comp[7])
        1'b1: begin
            if (chkbits_comp[6:0] <= 71) begin
                sbit_err_r = 1'b1;
                dbit_err_r = 1'b0;
                data_chk_out_r[chkbits_comp[6:0] - 1] =
                    ~data_chk_out_r[chkbits_comp[6:0] - 1];
            end else begin
                sbit_err_r = 1'b0;
                dbit_err_r = 1'b1;
            end
        end
        1'b0: begin
            sbit_err_r = 1'b0;
            dbit_err_r = (chkbits_comp[6:0] != 7'd0);
        end
    endcase
end
```

👉 [查看 16 端口共享 SRAM 控制器完整架构与仲裁 / WRR 代码](https://icebingk.github.io/projects/sram-controller/)

</details>

<details>
<summary><strong>🔹 Verilog · UART 接收两级同步器与波特率中点采样（UART 全流程 IC 设计）</strong></summary>

```verilog
// 两级同步器捕获起始位下降沿，降低亚稳态与毛刺误触发风险
always @(posedge sys_clk or negedge rst_n) begin
    if (!rst_n) begin
        rx_r1 <= 1'b1;
        rx_r2 <= 1'b1;
    end else begin
        rx_r1 <= rx;
        rx_r2 <= rx_r1;
    end
end
assign rx_nege = ~rx_r1 && rx_r2;

// 在单 bit 波特率周期中点采样数据位 (115200 bps @ 50 MHz)
always @(posedge sys_clk or negedge rst_n) begin
    if (!rst_n)
        rx_temp <= 8'd0;
    else if (cstate == DATA && cnt_baud == (MAX_1bit >> 1))
        rx_temp[cnt_bit] <= rx_r1;
end
```

👉 [查看 UART 前后端签核指标与 64-Byte 环形缓冲 RTL](https://icebingk.github.io/projects/uart-asic/)

</details>

<details>
<summary><strong>🔹 Verilog · 参数化流水线 FIR 滤波器（乘法器延迟补偿 + 定点截位）</strong></summary>

```verilog
genvar k;
generate
    for (k = 0; k < TAPS; k = k + 1) begin : acc_pipe_gen
        always @(posedge sys_clk or negedge rst_n) begin
            if (!rst_n)
                acc_pipe[k] <= 0;
            else if (enable && valid_pipe[k + MULT_LATENCY])
                acc_pipe[k] <= (k == 0)
                    ? mult_result[k]
                    : (acc_pipe[k-1] + mult_result[k]);
        end
    end
endgenerate

always @(posedge sys_clk or negedge rst_n) begin
    if (!rst_n) begin
        data_out   <= 0;
        data_ready <= 0;
    end else if (enable) begin
        data_out   <= acc_pipe[TAPS-1][Scale_factor-1 : Scale_factor-14];
        data_ready <= valid_pipe[TAPS + MULT_LATENCY];
    end
end
```

👉 [查看完整电赛信号链、Python Kaiser 窗 `.coe` 生成脚本与双 FIFO SPI](https://icebingk.github.io/projects/national-electronic-competition/)

</details>

<details>
<summary><strong>🔹 JavaScript · 基于基线快照的三方安全合并算法（牛客专项知识题库）</strong></summary>

```javascript
function progressStrength(value) {
  if (value?.submitted) return 2;
  if (value?.viewed) return 1;
  return 0;
}

function resolveProgressConflict(localValue, remoteValue) {
  return progressStrength(remoteValue) > progressStrength(localValue)
    ? remoteValue
    : localValue;
}
```

👉 [查看跨设备云同步与恢复备份机制](https://icebingk.github.io/projects/nowcoder-quiz/) · [直接在线刷题](https://icebingk.github.io/nowcoder-quiz/)

</details>

---

## 🛠️ 技术栈与工具链

<table>
  <tr>
    <td><strong>HDL 与语言</strong></td>
    <td>
      <img src="https://img.shields.io/badge/Verilog-HDL-4f46e5?style=flat-square" alt="Verilog" />
      <img src="https://img.shields.io/badge/SystemVerilog-RTL%20%26%20TB-6366f1?style=flat-square" alt="SystemVerilog" />
      <img src="https://img.shields.io/badge/VHDL-Hardware-d97706?style=flat-square" alt="VHDL" />
      <img src="https://img.shields.io/badge/C-Embedded-334155?style=flat-square&logo=c&logoColor=white" alt="C" />
      <img src="https://img.shields.io/badge/Python-DSP%20%26%20Scripts-2563eb?style=flat-square&logo=python&logoColor=white" alt="Python" />
      <img src="https://img.shields.io/badge/Tcl-EDA%20Flow-0284c7?style=flat-square" alt="Tcl" />
      <img src="https://img.shields.io/badge/JavaScript-Web%20Tools-eab308?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
    </td>
  </tr>
  <tr>
    <td><strong>FPGA / IC EDA</strong></td>
    <td>
      <img src="https://img.shields.io/badge/Vivado%20%26%20ILA-Xilinx-dc2626?style=flat-square" alt="Vivado" />
      <img src="https://img.shields.io/badge/ModelSim-Simulation-0ea5e9?style=flat-square" alt="ModelSim" />
      <img src="https://img.shields.io/badge/VCS%20%2B%20Verdi-Verification-0f766e?style=flat-square" alt="VCS Verdi" />
      <img src="https://img.shields.io/badge/Design%20Compiler-Synthesis-0369a1?style=flat-square" alt="Design Compiler" />
      <img src="https://img.shields.io/badge/IC%20Compiler-P%26R%20%2F%20STA-6d28d9?style=flat-square" alt="IC Compiler" />
    </td>
  </tr>
  <tr>
    <td><strong>接口与平台</strong></td>
    <td>
      <code>PCIe</code> · <code>DDR</code> · <code>DisplayPort</code> · <code>MIPI</code> · <code>HDMI</code> · <code>SRAM</code> · <code>FIFO</code> · <code>SPI</code> · <code>I²C</code> · <code>UART</code> · <code>RISC-V</code> · <code>STM32</code> · <code>PSoC 5LP</code>
    </td>
  </tr>
</table>

---

## 📫 交流与链接

- 🌐 **作品集主页：** [https://icebingk.github.io](https://icebingk.github.io)
- 📦 **全部项目与源码节选：** [https://icebingk.github.io/projects/](https://icebingk.github.io/projects/)
- 🧠 **牛客数字 IC / FPGA 专项题库：** [https://icebingk.github.io/nowcoder-quiz/](https://icebingk.github.io/nowcoder-quiz/)
- 📧 **Email：** `z1520349663@163.com`
