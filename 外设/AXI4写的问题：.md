
AXI4 写通道有三个寻址方式：
1. addr
2. wstrb
3. size （来自aw通道，控制窄传输）


根据你描述的问题（即数据在总线上的位置偏移与预期不符），该协议规范中主要有三个关键章节解释了 AXI 硬件应如何处理地址与数据通路（Byte Lane）的映射：

### 1. 核心数学定义：第 A3.1.6 节 "Transaction equations" (第 50 页)
这是最权威的参考位置。该章节给出了确定每一跳传输中“字节通道”位置的数学公式：

*   **Lower_Byte_Lane** 的计算公式：
    `Lower_Byte_Lane = Start_Addr - (INT(Start_Addr/Data_Bytes) * Data_Bytes)`
*   这个公式明确指出：**数据在总线上的位置（Lane）完全由地址（Start_Addr）决定**。
*   例如，如果你的数据位宽是 32 位（4 字节），地址末两位是 `01`，那么计算结果就是 `1`。这意味着有效数据必须从 `DATA[15:8]`（Lane 1）开始，而不是 `DATA[7:0]`。

### 2. 物理映射规则：第 A3.2.1.1 节 "Write strobes" (第 54 页)
该章节解释了写掩码（WSTRB）与数据位的对应关系：
> "There is one write strobe for each 8 bits of the write data channel, therefore **WSTRB[n] corresponds to WDATA[(8n)+7:(8n)]**."

结合上一章节的地址公式，如果地址指向 `0x...01`，那么 `WSTRB[1]` 必须为高，且数据必须放置在 `WDATA[15:8]` 中。

### 3. 非对齐访问的视觉证明：第 A3.2.5 节与图 A3.6 (第 58-59 页)
这是解决你困惑的最直观证据。
*   **第 58 页 (A3.2.5)** 明确规定：“Manager 可以提供一个对齐的地址，并使用字节通道选通（Byte Lane Strobes）来发出非对齐起始地址的信号。”
*   **第 59 页 (图 A3.6)** 展示了 **"Aligned and unaligned transfers on a 32-bit data channel"**。
    *   看图中 **Address: 0x01** 的例子：在第一跳传输（1st transfer）中，地址起始于 `0x01`，你可以清晰地看到 **0x00 位置（Lane 0）是置灰不传输的**。
    *   数据 `0x01` 对应的字节位于总线的 **Lane 1**。

### 总结
你遇到的“写地址问题”是因为 MROM 违反了 **A3.1.6** 定义的字节通道公式。按照规约，Manager 发出 `0x20000151` 这种非对齐地址时，Slave 必须通过地址低位识别出数据在 `rdata/wdata[15:8]`（Lane 1），而不能简单地要求数据总是在 `[7:0]`。



简单直接的回答是：**对于每一跳（Beat）传输的起始字节位置（Lower_Byte_Lane），Size 没有影响；它只影响这一跳传输的结束位置（Upper_Byte_Lane）以及后续传输的地址累加。**

结合你之前遇到的 MROM 读取错位问题，我们可以从 AXI 规范的第 50 页（A3.1.6 节）给出的数学公式来拆解：

### 1. 公式分析：Lower_Byte_Lane 的决定因素
规范中定义的公式如下：
> `Lower_Byte_Lane = Start_Addr - (INT(Start_Addr / Data_Bytes) * Data_Bytes)`

*   **Start_Addr**: 你在 AW/AR 通道发出的地址（例如 `0x...51`）。
*   **Data_Bytes**: 总线宽度（32位总线则为 4）。
*   **Size**: **完全没有出现在这个公式里。**

**结论：** 无论你请求的是 1 字节（Size=0）、2 字节（Size=1）还是 4 字节（Size=2），只要起始地址是 `0x...51`，数据在 32 位总线上的起始物理通道永远是 **Lane 1** (`rdata/wdata[15:8]`)。

---

### 2. Size 真正影响的是什么？
虽然 `Size` 不决定起始位置，但它决定了**数据窗口的宽度**。

在同一节（第 50 页）中，第一跳传输的 **Upper_Byte_Lane** 公式：
> `Upper_Byte_Lane = Aligned_Addr + (Size - 1) - (INT(Start_Addr / Data_Bytes) * Data_Bytes)`

*   如果你访问地址 `0x51`，且 **Size = 1 字节**：
    *   `Lower_Byte_Lane = 1`
    *   `Upper_Byte_Lane = 1`
    *   **有效数据仅在 Lane 1。**
*   如果你访问地址 `0x51`，且 **Size = 2 字节**（假设设备支持非对齐）：
    *   `Lower_Byte_Lane = 1`
    *   `Upper_Byte_Lane = 2`
    *   **有效数据在 Lane 1 和 Lane 2。**

---

### 3. 对你遇到的问题的关键影响
你提到的 MROM 问题是因为 MROM 实现者错误地理解了 AXI 的非对齐支持。

*   **标准 AXI 行为**：当 CPU 发出 `Addr=0x51, Size=1` 时，它去总线的 **Lane 1** 取数据。
*   **你的 MROM 行为**：它看到了 `Addr=0x51`，它把这个字节放在了 **Lane 0**。它可能认为：“既然你向我要这个地址的字节，我就把它作为 `rdata` 的第一个字节给你”。
*   **冲突点**：CPU LSU 看到地址低位是 `01`，雷打不动地去 **Lane 1** 找。结果 Lane 1 此时放的是 MROM 里的 `0x52` 地址的数据（即字符 'c'），所以你拿到了 `0x63`。

### 总结：AW 通道 Size 的作用域
1.  **第一跳（First Beat）**：`Size` 决定这一跳有多少个 Lane 载有有效数据，但不改变起始地址对应的 Lane 索引。
2.  **写掩码（WSTRB）**：`Size` 配合 `Addr` 决定了哪些 `WSTRB` 位应该拉高。
3.  **突发传输（Burst）**：`Size` 决定了从第一跳到第二跳时，地址增加的步长。

**针对你的情况：**
你的 CPU LSU 是标准的，它根据 `Addr[1:0]` 去选 Byte Lane。导致错误的是 MROM 模块，它不应该根据 `Addr[1:0]` 来对数据做“内部对齐”后再吐出来，而应该像 SRAM 那样直接返回对齐的字，让 CPU 自己根据 `Addr[1:0]` 去挑 Lane。