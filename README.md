# 电磁门信标发射板 V2.0 · Rev A

基于[龙邱科技电磁门导航开源资料](https://gitee.com/lq-tech/Electromagnetic-Door-Beacon-Navigation)重绘的嘉立创 EDA 专业版工程。包含四页原理图、双层 PCB、物料表和试制用 Gerber。适合研究智能车电磁门的发射电路和自行改板。

> [!IMPORTANT]
> **尚未完成实板验证。** 150 kHz 是设计目标。谐振点、温升、有线与无线通信均待实测。J6 是 KF301-2P 线圈端子，J7 是 XT30PW-M 电源座，当前版本未实现比赛要求的 XT30(2+2)-M 线圈与控制组合接口。

![嘉立创 EDA 专业版 PCB1 裸板三维预览](docs/images/front.png)

*嘉立创 EDA 三维预览。工程未绑定元件模型，图中展示的是裸板。*

## 打开工程

1. 通过 GitHub 的 **Code → Download ZIP** 下载整个仓库并完整解压，或使用 Git 克隆。
2. 在嘉立创 EDA 专业版中打开 [Beacon.eprj3](hardware/Beacon.eprj3)，保留同目录的 `sch`、`pcb`、`panel` 子目录。核对环境为 4.1.128。
3. 查看 PCB1 或按页打开原理图。四页依次为外设与有线通信、半桥驱动与 LCC、电源与采样、主控与无线。Panel1 是空白模板。

## 资料索引

| 内容 | 文件 |
| --- | --- |
| 可编辑源文件 | [嘉立创工程](hardware/) · [PCB1](hardware/pcb/PCB1.epcb2) · [原理图](hardware/sch/Schematic1/) |
| 电路及布局 | [四页原理图](docs/schematic.pdf) · [布线前的布局图](docs/placement.pdf) · [优化后双层铜箔](docs/copper.pdf) |
| 物料 | [Excel 清单](bom/BOM.xlsx) · [单板 CSV](bom/BOM.csv) · [位号与引脚](bom/pins.csv) |
| 布线复核 | [走线对比](docs/changes.pdf) · [核对记录](docs/checks.txt) · [网表](hardware/netlist.json) |
| 试制参考 | [Gerber 与钻孔](fabrication/PCB1_Gerber_RevA.zip) · [器件位置表](docs/placement.csv) |
| 裸板预览 | [背面](docs/images/back.png) · [主控焊盘](docs/images/mcu.png) · [补偿网络](docs/images/lcc.png) |

单板实装 110 件，按 65 行汇总。Excel 采购清单的 C5 可修改板数，不含损耗。Cpp4、Cpp5、Cps2、Cps3、Cps4、P1、VDCGR 不装，SC1 至 SC4 为安装孔。位置表仅供定位，不能直接用作贴片机坐标。

## 设计与检查

- 板框约 98 × 55 mm，安装孔中心距约 91 × 48 mm。板框、孔位和接口位置根据参考图片重建，未确认与原厂机械结构互换。
- 双层板，GND 与 PGND 通过 RP3 汇接。Rev A 调整了拨码、SWDIO、B_RX 和邻近地线，过孔从 152 个减至 148 个。
- PCB DRC 通过，0 条飞线。核对 Gerber 顶底铜箔与 226 个金属化钻孔时，82 个网络未发现漏接或异网短接。原理图保留 TXD2、RLED 两项单端警告。

| 主控区域 | 补偿网络 |
| --- | --- |
| ![主控焊盘](docs/images/mcu.png) | ![补偿网络](docs/images/lcc.png) |

## 试制前检查

- [ ] 核实 D1/D2、D4、D6/D7 的型号、封装及极性，C10 的耐压与尺寸，U10 的散热焊盘。BOM 未绑定立创料号。
- [ ] 确认 U1 的 PC7、PC8 共接 VO 时的 GPIO 方向，并核查两项单端警告。
- [ ] 结合实测线圈复核 LCC 参数。图纸逐颗合计 Cpp 为 511.2 nF、Cps 为 37.4 nF，与参考方案表中的 511.7 nF、36.2 nF 存在差异。
- [ ] 检查板边丝印，部分丝印越过板框，最大约 1.06 mm。核对接口空间及安装孔。
- [ ] 核对功率器件绝缘、散热和回流路径。改板后重新铺铜、执行 DRC 并重新导出制造文件。

## 来源与许可

本工程为第三方重绘。原理图和封装依据龙邱科技 V2.0 发布目录中的 PDF、PcbLib、SCHLIB，布局参考其 PCB 三维图。版本号沿用目录名，参考图片及部分图纸仍标 V1.0。仓库未包含原厂 PCB、固件、计时控制器或车载接收板。

本仓库的重绘与布线修改沿用上游的 [GNU LGPL v3](LICENSE)，附 [GNU GPL v3 全文](COPYING)。上游资料和第三方内容保留原有权利及许可。请参阅[来源与修改记录](NOTICE.md)。
