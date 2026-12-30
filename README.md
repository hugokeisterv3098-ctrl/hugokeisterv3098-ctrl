# Hi, I'm DangGui 👋

石油工程专业在读学生，平时喜欢用 **Python + NumPy + Matplotlib** 从零实现和复现石油工程相关的数值模拟与科学计算小项目。

A petroleum engineering student building open-source, pure-Python/NumPy simulations and engineering tools for drilling, reservoir modeling, and geothermal scientific machine learning (SciML). Learning & iterating continuously — issues and PRs are welcome!

[![geotwin-fno](https://github.com/hugokeisterv3098-ctrl/geotwin-fno/actions/workflows/ci.yml/badge.svg)](https://github.com/hugokeisterv3098-ctrl/geotwin-fno/actions)
[![wellguard-drillsim](https://github.com/hugokeisterv3098-ctrl/wellguard-drillsim/actions/workflows/ci.yml/badge.svg)](https://github.com/hugokeisterv3098-ctrl/wellguard-drillsim/actions)
[![resflow-esmda](https://github.com/hugokeisterv3098-ctrl/resflow-esmda/actions/workflows/ci.yml/badge.svg)](https://github.com/hugokeisterv3098-ctrl/resflow-esmda/actions)

> 📖 **在线图文计算报告 / Online Reports**: https://hugokeisterv3098-ctrl.github.io/

---

## 开源项目 · Projects

| 项目 | 方向 | 主要内容（纯 Python + NumPy） | 单元测试 |
|---|---|---|:---:|
| **[geotwin-fno](https://github.com/hugokeisterv3098-ctrl/geotwin-fno)** | 地热 EGS · SciML | 二维 THM 热流耦合、手写 NumPy 2D 物理约束傅里叶神经算子（PI-FNO）、闭环 MPC 调度与 D-最优布井 | 51 |
| **[wellguard-drillsim](https://github.com/hugokeisterv3098-ctrl/wellguard-drillsim)** | 钻井与井控 | 三维最小曲率与 Pareto 轨道、软绳摩阻扭矩、赫巴流变、二阶 MUSCL-TVD 漂移流井控、摩阻反演与因果气侵预警 | 54 |
| **[resflow-esmda](https://github.com/hugokeisterv3098-ctrl/resflow-esmda)** | 油藏数模与历史拟合 | 2D/3D 两相 IMPES、Buckley–Leverett 校验、9 井 BHP 局部化 ES-MDA、Mean–CVaR 鲁棒注采优化与聚合物驱 | 53 |

---

## 部分算例图 · Selected Figures

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/hugokeisterv3098-ctrl/geotwin-fno">
        <img src="https://raw.githubusercontent.com/hugokeisterv3098-ctrl/geotwin-fno/main/docs/figures/04_closed_loop_mpc_economics.png" alt="GeoTwin-FNO" width="100%"/>
      </a><br/>
      <b>geotwin-fno</b> · PI-FNO 驱动的 30 年地热闭环调度对比
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/hugokeisterv3098-ctrl/wellguard-drillsim">
        <img src="https://raw.githubusercontent.com/hugokeisterv3098-ctrl/wellguard-drillsim/main/docs/figures/05_drift_flux_vs_piston_wellcontrol.png" alt="WellGuard-DrillSim" width="100%"/>
      </a><br/>
      <b>wellguard-drillsim</b> · 一阶迎风 vs 二阶 MUSCL-TVD 两相漂移流井控
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <a href="https://github.com/hugokeisterv3098-ctrl/resflow-esmda">
        <img src="https://raw.githubusercontent.com/hugokeisterv3098-ctrl/resflow-esmda/main/docs/figures/fig4_waterflood_npv_optimization.png" alt="ResFlow-ESMDA" width="68%"/>
      </a><br/>
      <b>resflow-esmda</b> · 确定性均值优化 vs 40 成员鲁棒集合优化
    </td>
  </tr>
</table>

---

## 说明 · Notes

- 所有仓库均基于 **Python 3.12 + NumPy + Matplotlib** 编写，不依赖商业软件或重型深度学习框架，可直接 `pip install -e .` 后运行 `unittest` 与 `run_demo.py` 复现。
- 每个项目都附带一个零依赖的本地交互网页工作台（`python -m <pkg>.web_app`）和离线 HTML 计算报告。
- 当前算例均为教学与研究用途的合成数据，未做真实油田现场标定；后续其他方向的笔记也会陆续整理开源，欢迎提 Issue 交流！
