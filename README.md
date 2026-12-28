<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/header-mobile-dark.svg">
    <source media="(max-width: 600px)" srcset="assets/header-mobile-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <img src="assets/header-light.svg" width="900" alt="Parin Gupta: B.E. Computer Engineering (9.72 CGPA, TIET), AI/ML Systems, Edge Inference and Security, Google Student Ambassador (Gemini)">
  </picture>
</p>

<p align="center">
  <a href="https://linkedin.com/in/guptaparin"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0369a1?style=for-the-badge"></a>
  <a href="mailto:paringupta17@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-1e293b?style=for-the-badge&logo=gmail&logoColor=22d3ee"></a>
  <a href="https://github.com/huggingface/huggingface_hub/pull/5140"><img alt="Merged Hugging Face pull request" src="https://img.shields.io/badge/Merged_PR-huggingface__hub-0e7490?style=for-the-badge&logo=huggingface&logoColor=white"></a>
</p>

### Currently

- **Building** CPU-efficient ML systems, AI agent security and real-time anomaly detection.
- **Open source:** `huggingface_hub` contributor, with a fix shipped in [`v2.3.0`](https://github.com/huggingface/huggingface_hub/releases/tag/v2.3.0).
- **Hardware roots:** Verilog and FPGA work at the BITS Pilani 5G Systems Lab.
- **Open to** AI Engineer, ML Systems and SWE internships.

## Featured engineering systems

| System | Verified results |
| :--- | :--- |
| **[MCP Runtime Security Firewall](https://github.com/guptaparin/mcp-runtime-security-firewall)**<br>4-layer offline JSON-RPC 2.0 proxy for AI agent tool calls<br><sub>Python · FastAPI · ONNX Runtime · SQLite · Next.js</sub> | **77.2% blocked** of 6,382 replayed attacks on 31 held-out MCPTox servers<br>54 ms p50 tool call · FP32 kept: INT8 halved p95 but more than doubled clean-tool false positives<br>246 pytest tests |
| **[NASA Telemetry Anomaly Engine](https://github.com/guptaparin/nasa-telemetry-engine)**<br>ONNX 1D-TCN plus deterministic guards over 81 SMAP/MSL channels<br><sub>Python · ONNX Runtime · PyTorch · FastAPI · Next.js</sub> | **73.0% vs 41.9% event recall** (static limits) on 57 held-out channels, at lower precision (0.240 vs 0.674)<br>CPU per frame: 0.19 ms p50 · 0.30 ms p95<br>270 pytest + 71 Vitest tests |
| **[UEBA Behavior Modeling System](https://github.com/guptaparin/ueba-behavior-modeling-system)**<br>Random Forest + Isolation Forest login scoring with SHAP reasons<br><sub>Python · FastAPI · scikit-learn · SHAP · Next.js</sub> | **98.6% critical recall · 0.981 PR-AUC** on a chronological split of synthetic data<br>~23 ms explained scoring<br>87 tests |

**Open source** · [`huggingface/huggingface_hub`](https://github.com/huggingface/huggingface_hub/pull/5140): exported the missing `list_scheduled_jobs` public API, fixing a documented import.<br>
**Hardware internship** · BITS Pilani 5G Systems Lab (Jun to Jul 2026): Verilog design, testbenches and XDC constraints, deployed to FPGA with Vivado.

## Core stack

<table>
<tr><td><b>Languages</b></td><td>
  <img alt="Python" src="https://img.shields.io/badge/Python-1e293b?style=flat-square&logo=python&logoColor=22d3ee">
  <img alt="C++" src="https://img.shields.io/badge/C%2B%2B-1e293b?style=flat-square&logo=cplusplus&logoColor=22d3ee">
  <img alt="C" src="https://img.shields.io/badge/C-1e293b?style=flat-square&logo=c&logoColor=22d3ee">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-1e293b?style=flat-square&logo=typescript&logoColor=22d3ee">
  <img alt="SQL" src="https://img.shields.io/badge/SQL-1e293b?style=flat-square">
  <img alt="Verilog" src="https://img.shields.io/badge/Verilog-1e293b?style=flat-square">
</td></tr>
<tr><td><b>AI &amp; ML Systems</b></td><td>
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-1e293b?style=flat-square&logo=pytorch&logoColor=22d3ee">
  <img alt="ONNX Runtime" src="https://img.shields.io/badge/ONNX%20Runtime-1e293b?style=flat-square&logo=onnx&logoColor=22d3ee">
  <img alt="Hugging Face" src="https://img.shields.io/badge/Hugging%20Face-1e293b?style=flat-square&logo=huggingface&logoColor=22d3ee">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-1e293b?style=flat-square&logo=scikitlearn&logoColor=22d3ee">
  <img alt="SHAP" src="https://img.shields.io/badge/SHAP-1e293b?style=flat-square">
</td></tr>
<tr><td><b>Backend &amp; Web</b></td><td>
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-1e293b?style=flat-square&logo=fastapi&logoColor=22d3ee">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-1e293b?style=flat-square&logo=nextdotjs&logoColor=22d3ee">
  <img alt="React" src="https://img.shields.io/badge/React-1e293b?style=flat-square&logo=react&logoColor=22d3ee">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-1e293b?style=flat-square&logo=sqlite&logoColor=22d3ee">
  <img alt="NumPy" src="https://img.shields.io/badge/NumPy-1e293b?style=flat-square&logo=numpy&logoColor=22d3ee">
</td></tr>
<tr><td><b>Testing &amp; Infra</b></td><td>
  <img alt="Pytest" src="https://img.shields.io/badge/Pytest-1e293b?style=flat-square&logo=pytest&logoColor=22d3ee">
  <img alt="Vitest" src="https://img.shields.io/badge/Vitest-1e293b?style=flat-square&logo=vitest&logoColor=22d3ee">
  <img alt="Git" src="https://img.shields.io/badge/Git-1e293b?style=flat-square&logo=git&logoColor=22d3ee">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-1e293b?style=flat-square&logo=linux&logoColor=22d3ee">
  <img alt="Vivado" src="https://img.shields.io/badge/Vivado-1e293b?style=flat-square">
</td></tr>
</table>

## Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=guptaparin&theme=transparent&hide_border=true&ring=22d3ee&fire=22d3ee&currStreakLabel=22d3ee&sideNums=f8fafc&currStreakNum=f8fafc&sideLabels=94a3b8&dates=94a3b8">
    <img src="https://streak-stats.demolab.com/?user=guptaparin&theme=transparent&hide_border=true&ring=0e7490&fire=0e7490&currStreakLabel=0e7490&sideNums=0f172a&currStreakNum=0f172a&sideLabels=475569&dates=475569" alt="GitHub contribution streak">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/guptaparin/guptaparin/output/github-contribution-grid-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/guptaparin/guptaparin/output/github-contribution-grid-snake.svg">
    <img src="https://raw.githubusercontent.com/guptaparin/guptaparin/output/github-contribution-grid-snake.svg" alt="Snake animation eating my GitHub contribution graph">
  </picture>
</p>

---

<p align="center"><sub>AWS Generative AI &amp; AI Agents · Google AI Professional · <a href="https://academy.claude.com/verify/417763c3a4d61bbc7b99b76c31e8f632">Anthropic AI Fluency (Claude Academy)</a></sub></p>
