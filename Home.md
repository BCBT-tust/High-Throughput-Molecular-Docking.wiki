# 分子对接基础教程
**天津科技大学生物催化与生物转化研究室**

## 目录
1. [[分子对接概述](https://github.com/BCBT-tust/High-Throughput-Molecular-Docking/wiki/Home/_edit#%E5%88%86%E5%AD%90%E5%AF%B9%E6%8E%A5%E6%A6%82%E8%BF%B0)](#1-分子对接概述)
2. [[高通量分子对接工作站介绍](https://github.com/BCBT-tust/High-Throughput-Molecular-Docking/wiki/Home/_edit#2-%E9%AB%98%E9%80%9A%E9%87%8F%E5%88%86%E5%AD%90%E5%AF%B9%E6%8E%A5%E5%B7%A5%E4%BD%9C%E7%AB%99%E4%BB%8B%E7%BB%8D)](#2-高通量分子对接工作站介绍)
3. [[工作流程概览](https://github.com/BCBT-tust/High-Throughput-Molecular-Docking/wiki/Home/_edit#3-%E5%B7%A5%E4%BD%9C%E6%B5%81%E7%A8%8B%E6%A6%82%E8%A7%88)](#3-工作流程概览)
4. [[环境配置](https://github.com/BCBT-tust/High-Throughput-Molecular-Docking/wiki/Home/_edit#4-%E7%8E%AF%E5%A2%83%E9%85%8D%E7%BD%AE)](#4-环境配置)
5. [[分子结构准备](https://github.com/BCBT-tust/High-Throughput-Molecular-Docking/wiki/Home/_edit#5-%E5%88%86%E5%AD%90%E7%BB%93%E6%9E%84%E5%87%86%E5%A4%87)](#5-分子结构准备)
6. [[对接参数配置](https://github.com/BCBT-tust/High-Throughput-Molecular-Docking/wiki/Home/_edit#6-%E5%AF%B9%E6%8E%A5%E5%8F%82%E6%95%B0%E9%85%8D%E7%BD%AE)](#6-对接参数配置)
7. [[批量对接运行](https://github.com/BCBT-tust/High-Throughput-Molecular-Docking/wiki/Home/_edit#7-%E6%89%B9%E9%87%8F%E5%AF%B9%E6%8E%A5%E8%BF%90%E8%A1%8C)](#7-批量对接运行)
8. [[常见问题解答](https://github.com/BCBT-tust/High-Throughput-Molecular-Docking/wiki/Home/_edit#7-%E6%89%B9%E9%87%8F%E5%AF%B9%E6%8E%A5%E8%BF%90%E8%A1%8C)](#8-常见问题解答)

## 分子对接概述

分子对接(Molecular Docking)是计算机辅助药物设计领域的核心技术，用于预测小分子与蛋白质等大分子的结合模式和结合亲和力。其基本原理是通过计算手段模拟分子间的相互作用，寻找最优的结合构象和位置。

### 应用场景


* **酶工程**：分析酶与底物的相互作用
* **生物催化剂设计**：优化酶催化效率
* **突变体预测**：预测蛋白质突变对底物识别的影响
* **药物发现**：筛选潜在药物分子

### 对接理论基础

分子对接基于"锁钥理论"，核心是预测小分子(钥匙)如何与蛋白质活性位点(锁)结合。对接算法通常包含两个主要组成部分：

1. **搜索算法**：探索小分子在蛋白质活性位点的可能结合构象
2. **评分函数**：评估各种构象的结合能力

分子对接的结果通常以"结合能"(Binding Energy)表示，单位为kcal/mol，数值越低表示结合能力越强。

## 2. 高通量分子对接工作站介绍

高通量分子对接工作站是我们开发的一站式分子对接解决方案，基于Google Colab平台，无需本地复杂安装，直接在云端执行高效的分子对接计算。

### 主要特点

* **高通量处理**：同时处理多达数百个分子结构
* **云端计算**：利用Google提供的计算资源，无需本地配置
* **全自动化**：从文件准备到结果分析的完整工作流程
* **用户友好**：图形化界面，降低技术门槛
* **开源免费**：面向科研用户免费开放

### 技术架构

* **核心引擎**：AutoDock Vina 1.2
* **分子处理**：OpenBabel + MGLTools
* **环境配置**：自动化Python脚本
* **结果分析**：定制化可视化模块

## 3. 工作流程概览

使用高通量分子对接工作站的完整流程如下：

1. **环境配置**：自动化安装所有必要的组件和依赖
2. **文件准备**：
   * 准备受体蛋白质文件(PDB格式)
   * 准备配体小分子文件(多种格式支持)
3. **结构预处理**：
   * 蛋白质文件处理(加氢、电荷分配等)
   * 配体文件格式转换和处理
4. **对接参数获取**：自动计算对接盒子参数
5. **高通量对接**：批量执行分子对接计算
6. **结果分析**：生成可视化报告和统计分析
7. **可选分析**：受体蛋白质物理化学性质分析

## 4. 环境配置

我们的工作站在Google Colab平台上运行，环境配置通过自动化脚本完成，无需手动安装。

### 配置步骤

1. 打开Google Colab平台
2. 运行环境配置单元格
3. 等待自动安装完成

环境配置脚本会自动安装以下组件：

* **Miniconda**：基础Python环境
* **Python 2.7**：用于MGLTools兼容
* **OpenBabel**：分子文件处理工具
* **AutoDockTools**：分子结构准备工具
* **AutoDock Vina**：分子对接引擎

配置完成后，系统会自动验证各组件的安装状态，确保所有功能正常可用。

```python
# 环境配置代码示例(自动运行)
!wget -q https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
!bash Miniconda3-latest-Linux-x86_64.sh -b -f -p /usr/local
!apt-get update -qq && apt-get install -y python2.7 csh
```

## 5. 分子结构准备

分子对接前需要对原始分子文件进行适当处理，以符合对接软件的要求。

### 配体文件准备

配体(小分子)文件准备分为两个主要步骤：

#### 5.1 文件格式转换

如果您的小分子文件不是PDB格式，需要先进行格式转换：

1. 运行"配体文件格式转换"模块
2. 上传原始配体文件(支持SDF、MOL、MOL2等格式)
3. 系统自动转换为PDB格式并输出

```python
# 配体格式转换代码示例
from openbabel import pybel
mol = next(pybel.readfile(ext, input_file))
mol.addh()
if not mol.OBMol.Has3D():
    mol.make3D()
mol.write("pdb", pdb_file, overwrite=True)
```

#### 5.2 PDB到PDBQT转换

对接软件需要PDBQT格式的文件，此步骤完成：
* 添加氢原子
* 计算电荷
* 设置灵活性
* 输出PDBQT格式

1. 运行"配体文件处理"模块
2. 上传PDB格式的配体文件
3. 系统自动处理并输出PDBQT文件

```python
# 使用MGLTools处理PDB文件
cmd = f"cd {script_dir} && {mgltools_path} {os.path.basename(prepare_ligand4_path)} -l {base_name} -o {output_pdbqt} -A hydrogens"
```

### 受体蛋白质准备

受体(蛋白质)文件准备通常包括：
* 去除水分子
* 去除杂质
* 添加氢原子
* 计算电荷

受体文件应当为PDB格式，处理后系统会自动输出PDBQT格式。

## 6. 对接参数配置

AutoDock Vina需要设置对接盒子参数，定义小分子搜索的空间范围。

### 自动参数计算

1. 运行"蛋白质对接参数获取"模块
2. 上传PDB格式的蛋白质文件
3. 系统自动计算对接盒子参数并输出参数文件

```python
# 对接参数计算代码示例
def get_protein_bounds(pdb_file):
    coordinates = []
    with open(pdb_file, 'r') as file:
        for line in file:
            if line.startswith('ATOM') or line.startswith('HETATM'):
                x = float(line[30:38])
                y = float(line[38:46])
                z = float(line[46:54])
                coordinates.append((x, y, z))
    
    coordinates = np.array(coordinates)
    min_coords = np.min(coordinates, axis=0)
    max_coords = np.max(coordinates, axis=0)
    
    center = (min_coords + max_coords) / 2
    size = (max_coords - min_coords) + 10  # 添加缓冲
    
    return center[0], center[1], center[2], size[0], size[1], size[2]
```

### 参数文件格式

生成的参数文件包含以下信息：

```
center_x = 25.38
center_y = 31.15
center_z = 54.29

size_x = 30.25
size_y = 25.13
size_z = 28.76
```

这些参数定义了对接搜索空间的中心坐标和尺寸，单位为埃(Å)。

## 7. 批量对接运行

高通量分子对接工作站最强大的功能是能够自动批量处理多个受体和配体的对接计算。

### 批量对接流程

1. 运行"高通量分子对接管道"模块
2. 上传准备好的文件：
   * 受体文件(PDBQT格式)
   * 配体文件(PDBQT格式)
   * 参数文件(TXT格式)
3. 设置对接模式数量(默认为10)
4. 系统自动运行所有组合的对接任务

```python
# 批量对接执行代码示例
cmd = (
    f"./{VINA_FILE} "
    f"--receptor \"{receptor}\" "
    f"--ligand \"{ligand}\" "
    f"--center_x {params['center_x']} "
    f"--center_y {params['center_y']} "
    f"--center_z {params['center_z']} "
    f"--size_x {params['size_x']} "
    f"--size_y {params['size_y']} "
    f"--size_z {params['size_z']} "
    f"--num_modes {num_modes} "
    f"--out \"{output_file}\""
)
```

### 对接结果输出

对接完成后，系统会自动生成一个ZIP文件，包含：
* 所有对接构象的PDBQT文件
* 对接日志文件(包含评分信息)
* 对接摘要报告

## 8. 常见问题解答

**Q: 我的蛋白质文件格式不是PDB，该怎么处理？**  
A: 您需要先将蛋白质文件转换为PDB格式。可以使用PyMOL、Chimera或OpenBabel等工具进行转换。

**Q: 对接过程中出现错误，如何排查？**  
A: 检查您的输入文件格式是否正确，确保蛋白质和配体文件都已正确处理成PDBQT格式。查看对接日志文件中的错误信息。

**Q: 如何确定合适的对接盒子大小？**  
A: 通常建议对接盒子比您感兴趣的结合位点大约5-10埃。如果您知道活性位点的具体位置，可以根据活性位点调整对接盒子参数。

**Q: 对接结果如何判断好坏？**  
A: 通常结合能(Binding Energy)越低越好，表示结合越稳定。同时需要考虑分子的结合姿势是否合理，关键相互作用是否形成。详细分析方法请参考[[结果分析与解读方法](https://github.com/BCBT-tust/High-Throughput-Molecular-Docking/wiki/analysis)](https://github.com/BCBT-tust/High-Throughput-Molecular-Docking/wiki/analysis)。

**Q: 可以一次性上传多少个分子？**  
A: 理论上没有严格限制，但建议每次批处理不超过100个分子，以避免运行时间过长导致Colab会话超时。

**Q: 我能保存工作站的环境吗？**  
A: Google Colab环境是临时的，但您可以保存所有输出文件和中间结果。如果需要恢复环境，只需重新运行配置脚本即可。

---

如需更详细的教程或遇到其他问题，请联系我们：chunruzhou@mail.tust.edu.cn

© 2025 天津科技大学生物催化与生物转化研究室