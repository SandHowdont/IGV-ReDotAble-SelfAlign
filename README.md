# IGV × Re-dot-able 序列自比对

<p align="center">
  <b>在 IGV 里圈定一条 ROI，右键一键送入 Re-dot-able，让这条序列与自身比对。</b><br/>
  <sub>One ROI. One sequence. Both axes. Zero manual export/import.</sub>
</p>

<p align="center">
  <a href="https://github.com/SandHowdont/IGV-ReDotAble-SelfAlign/releases/latest"><img alt="Download" src="https://img.shields.io/badge/Download-v1.2.0-e11d48?style=for-the-badge&logo=github"></a>
  <img alt="Windows x64" src="https://img.shields.io/badge/Windows-x64-2563eb?style=for-the-badge&logo=windows11&logoColor=white">
  <img alt="Self comparison" src="https://img.shields.io/badge/alignment-self-0d9488?style=for-the-badge">
  <img alt="No Java required" src="https://img.shields.io/badge/Java-bundled-f59e0b?style=for-the-badge&logo=openjdk&logoColor=white">
</p>

![IGV 到 Re-dot-able 自比对的工作流示意图](assets/workflow.png)

## 这是什么？

这是一个把 **IGV 2.16.0** 和 **Re-dot-able 1.2** 串起来的 Windows 自比对发行版。

在 IGV 中用 **Define a Region of Interest** 选定区段后，只要在 ROI 覆盖的序列区域单击右键，菜单中选择：

> **导入 Re-dot-able 自比对（ROI × 自身，自动 aligning）**

IGV 就会只导出这一个 ROI 的参考序列，随后自动打开 Re-dot-able，把**同一份序列分别放到 X 轴和 Y 轴**，并自动执行 **Start Aligning**，直接得到该序列的自比对点图。

> [!IMPORTANT]
> 这里做的是**自比对（self-comparison）**：X 轴与 Y 轴是同一份 ROI 序列，不是两条不同序列的互相比对，也不会拿整条染色体来作对照。这里的 *aligning* 指 Re-dot-able 基于精确匹配词的点图计算，不替代 BWA / minimap2 等碱基级序列比对工具。

## 为什么好用

| | 传统流程 | 本工具 |
|---|---|---|
| 取序列 | 在 IGV 里选中 ROI → 复制/另存序列 → 手工整理 FASTA | 点击菜单项，自动读取当前参考基因组并导出唯一 FASTA |
| 准备两个输入 | 手工确认两个轴是不是同一条序列 | `x.file == y.file`，元数据明确标记 `alignment.type=self` |
| 启动软件 | 找到 Re-dot-able → 打开 X → 打开 Y → 点 Start Aligning | 自动启动、自动载入、自动开始 aligning |
| 环境依赖 | 另一台电脑还要装 IGV、Re-dot-able、Java | 安装包完整独立，自带 Java 11，开箱即用 |
| 数据安全 | — | 全部本地读取、本地导出、本地计算，不上传序列 |

## 下载与安装

### 系统要求

- Windows 10 / 11 **x64**（或兼容的 Windows x64 环境）
- 约 160 MB 可用磁盘空间用于安装，另加导出作业所需空间
- **不需要**预先安装 IGV、Re-dot-able 或 Java

### 一键下载

前往 [**Releases → v1.2.0**](https://github.com/SandHowdont/IGV-ReDotAble-SelfAlign/releases/tag/v1.2.0)，下载：

- `IGV_ReDotAble_SelfAlign_Setup_1.2.0.exe` — 完整独立安装包（约 52.3 MB）
- `IGV_ReDotAble_SelfAlign_Setup_1.2.0.exe.sha256.txt` — SHA-256 校验值

或直接点击：[**下载 IGV_ReDotAble_SelfAlign_Setup_1.2.0.exe**](https://github.com/SandHowdont/IGV-ReDotAble-SelfAlign/releases/latest/download/IGV_ReDotAble_SelfAlign_Setup_1.2.0.exe)

```text
SHA-256: 4C9E135119DB224A136B1B4CF438F8B278F95A818BAEEABCA4C2970ADFA4DED2
```

### 安装步骤

1. 双击 `IGV_ReDotAble_SelfAlign_Setup_1.2.0.exe`，按**中文安装向导**完成安装。
2. 默认按当前用户安装到 `%LOCALAPPDATA%\Programs\IGV_ReDotAble_SelfAlign`，**不需要管理员权限**，也不会改动电脑上原有的 IGV / Re-dot-able。
3. 安装完成后，使用新创建的快捷方式 **“IGV - Re-dot-able 自比对”** 启动。

> [!NOTE]
> 安装程序没有购买商业代码签名证书，其他电脑首次运行时可能出现 Windows SmartScreen“未知发布者”提示。请先核对上面的 SHA-256，再选择“更多信息 → 仍要运行”。安装包是自解压的 Inno Setup 安装程序，不包含广告或捆绑软件。

## 三步完成自比对

1. **定义 ROI**：用安装后的新快捷方式打开 IGV，载入参考基因组，用 `Define a Region of Interest` 圈出目标区段。
2. **ROI 内右键**：把鼠标移到 ROI 覆盖的序列区域单击右键，菜单出现 **“导入 Re-dot-able 自比对（ROI × 自身，自动 aligning）”**；在 IGV 顶部表示 ROI 的彩色条带上右键也有同一入口。在 ROI 外右键不会出现这一项。
3. **看结果**：点击后 IGV 后台导出唯一 FASTA 并启动 Re-dot-able；Re-dot-able 自动把同一序列载入 X、Y 并开始 aligning，几秒后显示自比对点图。

![IGV 与 Re-dot-able 的本地工作架构](assets/architecture.png)

## 真实数据实测

下面是用本工具在真实参考基因组上导出的一个 ROI，由 Re-dot-able 自身的绘图引擎生成的自比对点图：

![Or_gla Chr02 ROI 的 Re-dot-able 自比对点图](assets/self-dotplot.png)

| 项目 | 实测值 |
|---|---|
| 参考基因组 | *Oryza glaberrima* / `01.Or_gla.fasta` |
| ROI（IGV 1-based 显示） | `Chr02_NH265:12932294-13066609` |
| ROI 长度 | 134,316 bp |
| 导出文件 | 只有 1 个 ROI FASTA |
| X 轴 / Y 轴 | 同一份序列，`x.file == y.file` |
| 元数据 | `alignment.type=self`、`alignment.autoStart=true` |
| Re-dot-able 状态 | `Aligning complete; mode=self; diagonals=237957` |
| 导出 + 启动 + 自动对齐 | 约 2 秒（该区段实测） |

**怎么看这张图？**

- 贯穿方框的红色**主对角线**表示序列与自身同一位置的匹配；
- 主对角线两侧密集的红色信号来自该重复富集区段内部的重复匹配，以及反向互补匹配；这是自比对预期会看到的信号，不是重复绘制；
- Re-dot-able 默认使用 50 bp 的精确匹配窗口。极短 ROI（约不足 51 bp）可能没有可显示的对角线；很长的重复富集区段可能需要更长计算时间，并会产生更多对角线。

## 导出的文件长什么样？

每次点击都会在当前用户的本地目录创建一个独立作业目录：

```text
%LOCALAPPDATA%\IGV-ReDotAble-Bridge\
├── bridge.log
└── job_20261218_194118_550_Chr02_NH265_12932294-13066609\
    ├── ROI_Chr02_NH265_12932294-13066609_self.fa   ← 唯一导出的选定序列
    ├── job.properties                              ← ROI / 参考基因组 / X、Y 元数据
    ├── redotable-status.log                        ← mode=self、diagonals=...
    ├── launch.txt                                  ← 启动模式、进程号、完整命令
    └── redotable.log
```

`job.properties` 的关键字段：

```properties
roi.chromosome=Chr02_NH265
roi.display.start.oneBased=12932294
roi.display.end=13066609
roi.length.bp=134316
x.file=ROI_Chr02_NH265_12932294-13066609_self.fa
y.file=ROI_Chr02_NH265_12932294-13066609_self.fa
alignment.type=self
alignment.autoStart=true
```

导出文件只保留在本机，不上传网络。卸载程序不会删除这些历史作业文件。

## 安装包里有什么？

```text
IGV_ReDotAble_SelfAlign\
├── IGV_2.16.0\                 # 已集成桥接的 IGV + 自带 Java 11 运行时
│   ├── lib\igv.jar             # 含 RedotAbleBridge 与右键菜单接入
│   └── jdk-11\                 # 同时用于启动 Re-dot-able，无需系统 Java
├── redotable\                  # 已修改入口的 Re-dot-able 1.2
├── source\redotable\           # Re-dot-able 完整对应源码（GPLv3）
├── docs\
│   ├── 使用说明.txt
│   └── 第三方组件与修改说明.txt
└── unins000.exe                # 标准 Windows 卸载程序
```

### 关键实现

- **IGV 侧**：新增 `org.broad.igv.redotable.RedotAbleBridge`；在 `TrackMenuUtils.addPluginItems(...)` 中按右键坐标是否落在真实 ROI 内来贡献菜单项；`RegionOfInterestPanel.getPopupMenu(...)` 也加入同项。
- **序列读取**：通过 IGV 当前参考基因组的 `Genome.getSequence(chr, start, end)` 读取，ROI 坐标为 0-based 半开区间，FASTA 中按 80 列换行并大写。
- **Re-dot-able 侧**：修改 `RedotableApplication` 增加 `--igv-bridge-job=<作业目录>` 入口；同一个 FASTA 被独立解析为 X、Y 两个 `SequenceCollection`，两者就绪后自动调用原程序的 `align()`。
- **自带运行时**：独立版自动发现同级 `redotable` 目录与 IGV 自带的 `jdk-11\bin\javaw.exe`，用 `-Xss4m -Xmx2g` 启动 Re-dot-able，因此目标电脑不需要安装 Java 8。
- **零网络依赖**：菜单点击后的读取、导出、启动、对齐与显示全部在本机完成。

## 已验证清单

- [x] 在**含中文和空格的隔离目录**中静默安装成功，桌面与开始菜单快捷方式目标正确；
- [x] 安装后的独立副本完成真实数据端到端测试：导出唯一 ROI FASTA → 启动自带 Re-dot-able → `mode=self`、`diagonals=237957`；
- [x] 启动日志显示 `mode=bundled-java`，实际使用安装目录内的 Java 11 与 Re-dot-able；
- [x] 卸载后安装目录、快捷方式与卸载注册项全部清理，历史导出作业保留；
- [x] 安装包 SHA-256 校验一致。

## 常见问题

<details>
<summary><b>我电脑上原来就有 IGV，应该打开哪一个？</b></summary>

请使用安装后新创建的快捷方式 **“IGV - Re-dot-able 自比对”**。本安装包采用完整独立副本，不会修改你原有的 IGV / Re-dot-able；原来的快捷方式仍是原版，不会出现新菜单项。
</details>

<details>
<summary><b>右键时为什么没有看到导入选项？</b></summary>

- 请确认使用的是新快捷方式启动的 IGV，并已经定义 ROI；
- 请在 **ROI 覆盖的轨道区域内部**右键，或在顶部 ROI 彩色条带上右键；
- 在 ROI 之外右键不会出现该选项，这是有意的行为。
</details>

<details>
<summary><b>点图为什么几乎全红、有很多线？</b></summary>

本工具比较的是同一条序列的自身匹配。重复序列区段天然会产生大量非对角匹配，反向互补的匹配也会被 Re-dot-able 的哈希对齐器检出；红色主对角线是同一位置的匹配。若选择非重复区段，点图会稀疏得多。
</details>

<details>
<summary><b>结果保存在哪里？如何卸载？</b></summary>

结果位于 `%LOCALAPPDATA%\IGV-ReDotAble-Bridge\job_*`。在 Windows“设置 → 应用 → 已安装的应用”中找到 **“IGV Re-dot-able 自比对”** 卸载，或使用开始菜单中的卸载入口。卸载不会删除你的历史作业。
</details>

## 许可证与第三方组件

| 组件 | 版本 | 许可证 | 说明 |
|---|---|---|---|
| IGV | 2.16.0 | MIT | 已加入桥接菜单与 `RedotAbleBridge`；原始发行说明随安装保留 |
| Re-dot-able | 1.2 | GNU GPL v3 | 已修改入口以支持自动自比对；完整对应源码随安装包提供 |
| OpenJDK / Temurin | 11 | GPLv2 + Classpath Exception 等 | 使用 IGV 原发行版所附运行时，许可文件位于 `jdk-11\legal\` |

安装包不包含任何用户基因组数据或历史作业；README 中的点图仅用于展示真实运行结果。
