<div align="center">

<img src="./assets/avatar.png" width="120" alt="" />

# nickfu66

**光学仿真 · 设计自动化 · AI 工具链**

把「一句人话需求」变成「可验收、可复现」的工程结果

<img src="https://img.shields.io/badge/-Python-1C1916?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/-COMSOL-1C1916?style=flat-square" />
<img src="https://img.shields.io/badge/-Zemax%20ZOS--API-1C1916?style=flat-square" />
<img src="https://img.shields.io/badge/-MCP-1C1916?style=flat-square" />
<img src="https://img.shields.io/badge/-Git-1C1916?style=flat-square&logo=git&logoColor=white" />

</div>

---

## 在做的事

**把工程判断固化成可执行的东西**——不是「能跑通」的脚本，而是先定判据、再验证、最后能复现的流程。

<table>
<tr>
<td width="50%" valign="top">

#### 仿真工作流

任务书驱动 · 判据冻结 · 断点续跑

用语义指纹和 provenance 防止陈旧结果混过验收

</td>
<td width="50%" valign="top">

#### 设计自动化

从物理上限倒推可行性

几何 → 波前 → MTF 分级优化，用优化器之外的量验收

</td>
</tr>
</table>

---

## 代表项目

<table>
<tr>
<td width="50%" valign="top">

#### [comsol-sim-kit](https://github.com/nickfu66/comsol-sim-kit)

物理中立的 COMSOL 仿真工作框架。任务书冻结判据，三层语义指纹支持逐点断点续跑，双模型哈希 + provenance 保证结果可复现。

<img src="https://img.shields.io/github/stars/nickfu66/comsol-sim-kit?style=flat-square&label=stars&labelColor=E7DACE&color=1C1916" />
<img src="https://img.shields.io/github/last-commit/nickfu66/comsol-sim-kit?style=flat-square&label=last%20commit&labelColor=E7DACE&color=1C1916" />
<img src="https://img.shields.io/github/license/nickfu66/comsol-sim-kit?style=flat-square&labelColor=E7DACE&color=1C1916" />

</td>
<td width="50%" valign="top">

#### [zemax_mcp_agent](https://github.com/nickfu66/zemax_mcp_agent)

给 AI agent 用的 Zemax OpticStudio 工具包。单后端驱动真引擎，判据优先、分级优化，用 FFT MTF / 点列独立验收。

<img src="https://img.shields.io/github/stars/nickfu66/zemax_mcp_agent?style=flat-square&label=stars&labelColor=E7DACE&color=1C1916" />
<img src="https://img.shields.io/github/last-commit/nickfu66/zemax_mcp_agent?style=flat-square&label=last%20commit&labelColor=E7DACE&color=1C1916" />
<img src="https://img.shields.io/badge/-MCP-1C1916?style=flat-square" />

</td>
</tr>
</table>

---

## 我坚持的

<table>
<tr><td width="22%" valign="top"><b>判据先行</b></td><td>先算衍射上限，目标不可达就别优化。每个任务先定数值判据。</td></tr>
<tr><td valign="top"><b>验收独立</b></td><td>优化器指标下降不算成功，必须用另一套量重新测。</td></tr>
<tr><td valign="top"><b>诚实标注</b></td><td>没测到的标 <code>INDETERMINATE</code>，不写 0，不拿历史结果当新证据。</td></tr>
<tr><td valign="top"><b>可复现</b></td><td>指纹、哈希、provenance 冻结结果。跑完 ≠ 正确。</td></tr>
</table>

---

## 环境

| 环节 | 配置 |
|:--|:--|
| 仿真引擎 | COMSOL 6.3 · mph + JPype 进程内 standalone |
| 光学设计 | OpticStudio 18.9（2024 R1）· ZOS-API |
| 运行时 | Python 3.11+ · Windows |
| 智能体接入 | MCP（stdio）· 55 个工具契约自检 |

---

<div align="center">

<sub>先算上限，再定判据，最后才动手。</sub>

</div>
