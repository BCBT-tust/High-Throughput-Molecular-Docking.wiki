# 🧪 分子对接基础教程 
**天津科技大学生物催化与生物转化研究室**  

[Open in Colab](https://colab.research.google.com/drive/1Xl7yiv7bxn4sN7SOX1X7HntDvP9g-54Y?usp=sharing)(中文版)  
[📥 示例文件下载](示例文件链接) | [📹 视频教程](视频链接) | [❓ 提交问题](问题反馈链接)

---

## 🌟 快速导航
<details>
<summary>📜 展开目录</summary>

1. [五分钟快速入门](#-五分钟快速入门)
2. [核心概念解析](#-核心概念解析)
3. [全流程操作指南](#-全流程操作指南)
   - [环境配置](#1-环境配置)
   - [分子预处理](#2-分子预处理)
   - [对接参数设置](#3-对接参数设置)
   - [批量对接执行](#4-批量对接执行)
4. [结果分析指南](#-结果分析指南)
5. [FAQ与问题排查](#-faq与问题排查)
6. [附录与资源](#-附录与资源)
</details>

---

## 🚀 五分钟快速入门

### 新手必读流程图
```mermaid
graph TD
    A[准备PDB文件] --> B{文件预处理}
    B --> C[受体加氢/电荷]
    B --> D[配体格式转换]
    C --> E[对接参数计算]
    D --> E
    E --> F[批量对接]
    F --> G[结果分析]
```

### 极简操作步骤
1. **上传文件**  
   - 受体：`protein.pdb`（去除结晶水）
   - 配体：`ligands.sdf`（含多个分子）

2. **运行核心模块**  
   ```python
   # Colab单元格执行顺序
   1. 环境配置 → 2. 文件预处理 → 3. 参数计算 → 4. 批量对接
   ```

3. **获取结果**  
   - 下载`results.zip`包含：
     - 对接构象（`.pdbqt`）
     - 结合能排名（`ranking.csv`）
     - 可视化报告（`report.html`）

[遇到问题？点击查看常见解决方案](#-faq与问题排查)

---

## 🔬 核心概念解析

### 关键术语表
<details>
<summary>📚 展开查看专业术语</summary>

| 术语 | 说明 | 典型值 |
|------|------|-------|
| **PDBQT** | 包含原子电荷和类型的对接专用格式 | 受体：`protein.pdbqt` |
| **对接盒子** | 定义配体搜索空间的三维区域 | 尺寸：30×30×30Å |
| **结合能** | 负值越大表示结合越稳定 | -7.5 kcal/mol |
| **Vina Score** | 综合评估结合强度的指标 | <-5较理想 |
</details>

---

## 🛠️ 全流程操作指南

### 1. 环境配置
```bash
# 自动配置脚本（Colab单元格执行）
!wget -q https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
!bash Miniconda3-latest-Linux-x86_64.sh -b -f -p /usr/local
!apt-get update -qq && apt-get install -y python2.7 csh
```

**验证安装成功**：
```python
import pybel
print("OpenBabel版本:", pybel._version__)  # 应显示3.1.1+
```

---

### 2. 分子预处理

#### 受体处理流程
```mermaid
graph LR
    A[原始PDB] --> B[去水/去离子]
    B --> C[加氢/加电荷]
    C --> D[生成PDBQT]
```

#### 配体转换代码
```python
from openbabel import pybel

def convert_to_pdbqt(input_file, output_file):
    mol = next(pybel.readfile(input_file.split('.')[-1], input_file))
    mol.addh()
    if not mol.OBMol.Has3D():
        mol.make3D()
    mol.write('pdbqt', output_file, overwrite=True)
```

> **⚠️ 注意**：确保配体包含完整的3D结构信息！

---

### 3. 对接参数设置

**自动计算对接盒子**：
```python
import numpy as np

def calculate_docking_box(pdb_file):
    coords = []
    with open(pdb_file) as f:
        for line in f:
            if line.startswith(('ATOM','HETATM')):
                x = float(line[30:38])
                y = float(line[38:46])
                z = float(line[46:54])
                coords.append([x,y,z])
    
    min_coords = np.min(coords, axis=0)
    max_coords = np.max(coords, axis=0)
    center = (min_coords + max_coords)/2
    size = max_coords - min_coords + 10  # 10Å缓冲
    
    return center, size
```

**参数文件示例**：
```ini
# config.txt
center_x = 15.2
center_y = 22.8
center_z = 18.5
size_x = 25.0
size_y = 25.0
size_z = 25.0
```

---

### 4. 批量对接执行

**多任务处理脚本**：
```python
import concurrent.futures

def run_docking(ligand):
    vina_cmd = f"vina --receptor {receptor} --ligand {ligand} --config config.txt"
    !{vina_cmd}
    return f"{ligand}_output.pdbqt"

with concurrent.futures.ThreadPoolExecutor() as executor:
    results = list(executor.map(run_docking, ligand_files))
```

**结果文件结构**：
```
results/
├── docking_logs/
│   ├── ligand1.log
│   └── ligand2.log
├── poses/
│   ├── ligand1.pdbqt
│   └── ligand2.pdbqt
└── summary.csv
```

---

## 📊 结果分析指南

### 结合能排名示例
| 配体ID | 最佳结合能 | 平均结合能 | 构象数 |
|--------|------------|------------|--------|
| L001   | -9.2       | -8.7       | 8      |
| L002   | -8.5       | -7.9       | 6      |

### 可视化分析
```python
import matplotlib.pyplot as plt

scores = [-9.2, -8.5, -7.8, -6.5]
plt.bar(range(len(scores)), scores)
plt.title('配体结合能比较')
plt.ylabel('kcal/mol')
plt.xticks(rotation=45)
plt.show()
```

---

## ❓ FAQ与问题排查

<details>
<summary>🔍 常见错误速查表</summary>

| 错误现象 | 可能原因 | 解决方案 |
|---------|---------|---------|
| `RuntimeError: OpenBabel conversion failed` | 文件格式不兼容 | 使用`obabel input.sdf -O output.pdb`转换 |
| `Vina crashed with code 127` | 依赖库缺失 | 重新运行环境配置单元格 |
| `No valid poses generated` | 盒子尺寸过小 | 增加size_x/y/z参数值 |
</details>

---

## 📚 附录与资源

### 推荐工具集
| 工具 | 用途 | 链接 |
|------|------|------|
| PyMOL | 结构可视化 | [官网](https://pymol.org/) |
| ChimeraX | 分子处理 | [下载](https://www.cgl.ucsf.edu/chimerax/) |
| RDKit | 分子分析 | [文档](https://www.rdkit.org/) |

### 参考文献
1. Eberhardt J, Santos-Martins D, Tillack AF, Forli S. AutoDock Vina 1.2.0: New Docking Methods, Expanded Force Field, and Python Bindings. J Chem Inf Model. 2021 Aug 23;61(8):3891-3898. doi: [10.1021/acs.jcim.1c00203](https://doi.org/10.1021/acs.jcim.1c00203). Epub 2021 Jul 19. PMID: 34278794; PMCID: [PMC10683950](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10683950).
2. 本工作站开发论文: DOI: (待发表)

---

**技术支持**：chunruzhou@mail.tust.edu.cn  
**更新日期**：2025-03-25  
© 天津科技大学生物催化与生物转化研究室