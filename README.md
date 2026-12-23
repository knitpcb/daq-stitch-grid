# DAQ 千兆采集板 · 缝合孔与信号线

[English version](#english)  ·  [**下载改前和改后工程 · Download both Altium projects**](./daq-stitch-grid.zip?raw=true)  ·  [核对结果](expected.txt)

照 24 个样孔延伸网格，R67 旁的格点在线上。配套工程的孔向左偏了约 0.694 mm。只比孔外圆和异网直线铜轨，未验整板 DRC。

压缩包内有改前和改后两个独立的 AD 工程、两种语言的指令、对照数据和本地校验脚本。请保留文件夹结构，先在工程副本上试用。

## 自己试一次

1. 下载并解压上方的 `daq-stitch-grid.zip`。复制一份 `before` 文件夹，在 Altium Designer 打开副本中的 `DAQ_1G_Ethernet.PrjPcb`，打开同目录的 PCB。安装并连接 [Knit](https://knitpcb.com) 后，在新对话中核对选择的工程。
2. 使用下面这条要求。核对本次改动范围再执行。保留原件，避免同时打开多个同名工程。
3. 保留 24 个样孔和其它已有过孔，按原始绝对 mil 范围识别 6×4 样区。核对 R67 旁 X≈105.306、Y≈17.353 的理想点是否会与异网铜线相交，量真实孔外圆到线边。0.31862 mm 是配套结果的几何净距，不是规定值。新运行结果可能不同。禁止把绝对坐标直接当相对原点输入。
4. 在未修改的解压目录运行 `python verify.py`，将输出与 [expected.txt](expected.txt) 比较。脚本使用 Python 3.9 或更高版本的标准库，只读固定的两份文件，先核对文件摘要，不连接服务。你自己保存过的副本不适用原摘要。

> 照板上 X 6040–6585 mil、Y 3200–3410 mil 这片 GND 缝合孔的做法，把其余适合缝合的区域补齐，已有走线和过孔别动。

## 数值怎么来的

[24 颗样孔](reference-patch.csv) 横向 6 列、纵向 4 排，横向间距 102.4 mil，纵向间距 51.2 mil。工程里原有的 337 颗孔全部保留，改后共 2,292 颗。新增的 1,955 颗都是顶层到底层的地孔，外径 0.40 mm，钻径 0.20 mm。

把每颗新增孔沿两轴各自投影到最近的格点，两轴误差都不超过 0.01 mm 的有 1,160 颗，另有 795 颗偏离。用外圆和 3,024 条具名异网直线铜轨做相交判断，直线端部按圆头处理。每颗孔只计一次。对照的[逐孔记录](grid-results.csv)中，假设排回格点会有 226 颗相交，实际孔位是 0 颗。这个几何试验不涵盖焊盘、弧线、禁布区、板边和完整间距规则。

**先看 R67 旁这一颗。** 在 Y = 17.35321 mm 处，理想格点的 X 为 105.30560，实际孔心为 104.61201，相差 0.69359 mm。NetR67_1 的线心在 X = 105.53063，线宽 0.80 mm，因此铜线左边缘在 105.13063。扣掉孔的外半径，净距为 105.13063 − 104.61201 − 0.20 = 0.31862 mm。按钻孔半径去量会多算 0.10 mm。请在自己的结果上重新检查 DRC。

坐标表以板框外接矩形左下为原点，单位为毫米，X 向右，Y 向上。底层保持顶视投影。此工程用于教学，实际投产请独立完成规则、电气连接和工艺复核。界面、安装和操作以使用的版本为准。

## 旧孔对照

在解压后的工程目录打开终端，保存并关闭你自己的工程副本，运行以下命令。把引号里的文字换成保存的 **PcbDoc** 的完整路径。无需上传。

~~~sh
python -B compare_vias.py "你的副本.PcbDoc"
~~~

数字依次为原孔、现有、保持原样、缺失或改变、新增或改变。第四项为 0 表示这次比对的原孔记录全保留。程序按坐标、网络名、外径、钻孔和首末层比较，变更可能同时出现在增减两栏。默认只列出每组前 8 颗，追加参数 --all 列出全部。每行同时列板框左下相对毫米和绝对 mil。选新增列表里的一颗，在 AD 里定位再查。只适用于本案例同格式的本地可信 PCB 副本，遇到其他格式或工程会报错，不能据此判断接地或 DRC。

## English

The download includes both projects, the instructions, comparison data and the verification scripts. Keep the folder structure intact.

**DAQ Gigabit Ethernet board · Stitching vias and trace clearance**

Download and extract [`daq-stitch-grid.zip`](./daq-stitch-grid.zip?raw=true). Duplicate `before`, open the copy of `DAQ_1G_Ethernet.PrjPcb` in Altium Designer and select its PCB. Choose the copy in a new [Knit](https://knitpcb.com) chat. Check the scope before applying this request.

> Use the GND stitching pattern in the rectangle X 6040–6585 mil, Y 3200–3410 mil to fill suitable areas. Keep existing tracks and vias in place.

**What to check.** The 24 reference vias form a six-column, four-row rectangle. The box in the prompt uses absolute mil coordinates. The data table uses mm relative to the board outline. Keep the original 337 vias. The reference file has 2,292 total, with 1,955 new top-to-bottom ground vias. Its X and Y pitch in the sample are 102.4 and 51.2 mil respectively.

| Measurement | Projected to nearest grid | Stored positions |
|---|---:|---:|
| New via outer circles intersecting a different named net’s straight tracks | 226 | 0 |

The projection is hypothetical. We considered 3,024 non-GND named straight track segments and tested each via once, using round segment ends. The 795 off-grid centers use a 0.01 mm tolerance **per axis**. Pads, arcs, holes, board edges, keepouts and full clearance rules require additional checks.

By R67, compare X=105.30560 mm on the grid with X=104.61201 mm in the result. Both lie at Y=17.35321 mm. The trace starts at X=105.13063 mm on its left. Subtract the outer radius 0.20 mm from the edge-to-center distance. The remaining edge-to-edge gap is approximately 0.31862 mm. This is a measurement, not a rule or a count of repaired faults.

Use `python verify.py` in a pristine copy of the extracted project to reproduce the archived measurements. Requires Python 3.9 or later, standard library only. No network access or board writes. The input files are identified by fixed SHA-256 hashes. The coordinate tables use mm from the lower-left corner of the board bounds, top-view projection on both sides. Keep your run separate from the reference files. Results may change with software versions. This is a training example and requires an independent engineering review before fabrication.

## Find a new via in your own run

Save and close your board copy. From the extracted project folder, run the following with the **PcbDoc** path of the saved copy. Requires Python 3.9 or later. Use only trusted local copies of this board.

~~~sh
python -B compare_vias.py "my saved copy.PcbDoc"
~~~

Read the counts left to right. Original, current, unchanged, missing or changed, new or changed. A zero in the fourth column means all original records were retained under this comparison. The script compares location, net name, pad and drill diameters, and layer span. A changed record can appear on both lists. Coordinates are board-relative mm and absolute mil. Choose a new point and locate it in Altium. Add --all for the full list. The tool needs this board and its binary format. No upload, PCB writes, connectivity assessment or design rule check.

