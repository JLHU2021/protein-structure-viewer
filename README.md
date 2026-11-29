# Protein Structure Viewer 🧬 / 蛋白质三维结构可视化工具

> **Superseded by [ProteoVista](https://github.com/JLHU2021/ProteoVista)** — a rebuilt viewer that adds one-click structure comparison: automatic superposition, RMSD/TM-score and per-residue deviation. This repository stays available as the original, lighter 3Dmol.js tool.
>
> **已由 [ProteoVista](https://github.com/JLHU2021/ProteoVista) 取代** —— 重写版增加了一键结构比对：自动叠合、RMSD/TM-score、逐残基偏差。本仓库作为更轻量的 3Dmol.js 原始版本保留。

[![GitHub Pages](https://img.shields.io/badge/demo-GitHub%20Pages-brightgreen)](https://jlhu2021.github.io/protein-structure-viewer/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

A web-based protein 3D structure viewer built with [3Dmol.js](https://3dmol.csb.pitt.edu/), featuring secondary structure annotation.

基于 [3Dmol.js](https://3dmol.csb.pitt.edu/) 的蛋白质三维结构可视化工具，支持二级结构标注。

![Screenshot / 截图](assets/screenshot.png)

---

## ✨ Features / 功能特性

- 🎨 **Secondary Structure Coloring** / **二级结构着色**: α-helix (red), β-sheet (yellow), coil (cyan) / α-螺旋（红色）、β-折叠（黄色）、无规卷曲（青色）
- 📂 **Multiple Loading Methods** / **多种加载方式**: PDB ID, file upload, drag & drop, examples / 输入 PDB ID、上传文件、拖拽、示例
- 🔄 **6 Representation Styles** / **6 种显示模式**: Cartoon, Ribbon, Stick, Line, Sphere, Surface / 卡通、带状、棍棒、线条、球体、表面
- 🎯 **Interactive Controls** / **交互控制**: Rotate, zoom, pan, click for atom info / 旋转、缩放、平移、点击查看原子信息
- 📊 **Real-time Statistics** / **实时统计**: Residue counts and percentages by SS type / 按二级结构类型统计残基数量与占比
- 📷 **Screenshot Export** / **截图导出**: One-click PNG save / 一键保存 PNG
- 🌈 **5 Color Schemes** / **5 种配色**: SS, chain, spectrum, residue type, B-factor / 二级结构、链、光谱、残基类型、B 因子
- 💧 **Ligands & Water** / **配体与水分子**: Toggle HET and water visibility / 切换 HET 配体和水分子显示

---

## 🚀 Quick Start / 快速开始

### Online Demo / 在线访问

👉 [https://jlhu2021.github.io/protein-structure-viewer/](https://jlhu2021.github.io/protein-structure-viewer/)

### Local Development / 本地运行

No installation required. Just serve with any HTTP server:

无需安装任何依赖，使用任意 HTTP 服务器即可：

```bash
# Python 3
python3 -m http.server 8080

# Node.js
npx http-server -p 8080
```

Open [http://localhost:8080](http://localhost:8080) in your browser.

---

## 📖 Usage / 使用说明

### Load Protein / 加载蛋白质

| Method | Description | 方法 | 描述 |
|--------|-------------|------|------|
| PDB ID | Enter 4-character ID (e.g., `1UBQ`) and press Enter | PDB ID | 输入 4 位 ID 并按回车 |
| Upload | Click or drag `.pdb` file | 上传 | 点击或拖拽 `.pdb` 文件 |
| Examples | Click example buttons | 示例 | 点击示例按钮 |

### Mouse Controls / 鼠标操作

| Action | Function | 操作 | 功能 |
|--------|----------|------|------|
| Left drag | Rotate | 左键拖拽 | 旋转 |
| Scroll | Zoom | 滚轮 | 缩放 |
| Right drag | Pan | 右键拖拽 | 平移 |
| Click atom | Info card | 点击原子 | 信息卡片 |

---

## 🛠️ Tech Stack / 技术栈

- [3Dmol.js](https://3dmol.csb.pitt.edu/) — WebGL molecular visualization / 分子可视化
- Vanilla JavaScript / 原生 JavaScript
- CSS Grid
- [RCSB PDB](https://www.rcsb.org/) API

---

## 📁 Project Structure / 项目结构

```
protein-structure-viewer/
├── index.html          # Main app (single-file) / 主应用（单文件）
├── README.md           # This file / 本文件
├── LICENSE             # MIT License / MIT 协议
├── CHANGELOG.md        # Version history / 版本记录
├── .gitignore          # Git ignore rules / Git 忽略规则
├── .github/
│   └── workflows/
│       └── deploy.yml  # GitHub Pages CI / 自动部署
└── assets/
    └── screenshot.png  # Screenshot / 项目截图
```

---

## 🤝 Contributing / 贡献

Contributions are welcome! / 欢迎贡献！

1. Fork the repo / 复刻仓库
2. Create feature branch (`git checkout -b feature/AmazingFeature`) / 创建分支
3. Commit changes (`git commit -m 'Add AmazingFeature'`) / 提交更改
4. Push to branch (`git push origin feature/AmazingFeature`) / 推送分支
5. Open a Pull Request / 创建 Pull Request

---

## 📄 License / 开源协议

[MIT License](LICENSE)

---

## 🙏 Acknowledgments / 致谢

- [3Dmol.js](https://3dmol.csb.pitt.edu/)
- [RCSB PDB](https://www.rcsb.org/)

---

⭐ Star this repo if you find it helpful! / 如果对你有帮助，请给个 Star！
