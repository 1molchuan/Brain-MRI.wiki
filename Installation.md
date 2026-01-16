# 安装与部署指南

本文档详细说明如何安装和配置本项目的运行环境。

---

## 📋 目录

- [前置依赖](#前置依赖)
- [Python 环境配置](#python-环境配置)
- [MATLAB Engine 配置](#matlab-engine-配置)
- [项目配置](#项目配置)
- [验证安装](#验证安装)
- [常见安装问题](#常见安装问题)

---

## 前置依赖

### 系统要求

- **操作系统**：Windows 10/11, Linux, macOS
- **Python**：3.8 或更高版本（推荐 3.10）
- **MATLAB**：R2025b 或兼容版本（R2020b+）
- **GPU**（可选但推荐）：NVIDIA GPU，支持 CUDA 11.0+

### 关键库列表

| 库名 | 版本要求 | 用途 |
|------|---------|------|
| `torch` | ≥2.0.0 | PyTorch 深度学习框架 |
| `matlab.engine` | - | MATLAB Engine for Python（需单独安装） |
| `streamlit` | ≥1.28.0 | Web 应用框架 |
| `fastapi` | ≥0.104.0 | API 框架 |
| `PyQt5` | ≥5.15.0 | GUI 框架 |
| `numpy` | ≥1.21.0,<2.0.0 | 科学计算 |
| `scipy` | ≥1.7.0 | 科学计算（包含 `savemat`/`loadmat`） |
| `opencv-python` | ≥4.5.0 | 图像处理 |
| `albumentations` | ≥1.3.0 | 数据增强 |

---

## Python 环境配置

### 1. 创建虚拟环境（推荐）

**使用 Anaconda/Miniconda**：

```bash
# 创建环境
conda create -n medical-seg python=3.10
conda activate medical-seg
```

**使用 venv**：

```bash
# 创建环境
python -m venv venv

# 激活环境
# Windows
venv\Scripts\activate
# Linux/macOS
source venv/bin/activate
```

### 2. 安装 Python 依赖

```bash
# 安装所有依赖
pip install -r requirements.txt
```

**核心依赖安装**：

```bash
# PyTorch（根据 CUDA 版本选择）
# CUDA 11.8
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118

# CUDA 12.1
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu121

# CPU 版本
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu

# 其他核心依赖
pip install PyQt5 streamlit fastapi uvicorn
pip install numpy scipy opencv-python albumentations
pip install segmentation-models-pytorch
```

### 3. 验证 Python 环境

```bash
# 验证核心库
python -c "import torch; import cv2; import numpy; print('✅ 核心依赖安装成功')"

# 验证 GUI 框架
python -c "import PyQt5; print('✅ PyQt5 安装成功')"

# 验证 Web 框架
python -c "import streamlit; import fastapi; print('✅ Web 框架安装成功')"
```

---

## MATLAB Engine 配置

### 前置条件

1. **已安装 MATLAB R2025b（或兼容版本）**
   - 确保 MATLAB 可以正常启动
   - 检查 MATLAB 安装路径（默认：`C:\Program Files\MATLAB\R2025b`）

2. **Python 版本匹配**
   - 确保 Python 版本与 MATLAB 支持的版本匹配
   - MATLAB R2025b 支持 Python 3.8 - 3.11

### 安装步骤

#### Windows

```bash
# 1. 打开命令提示符（管理员权限）
# 2. 切换到 MATLAB 引擎安装目录
cd "C:\Program Files\MATLAB\R2025b\extern\engines\python"

# 3. 安装引擎（方法一：使用 setup.py）
python setup.py install

# 或使用 pip（方法二：推荐）
python -m pip install .

# 4. 验证安装
python -c "import matlab.engine; print('✅ MATLAB Engine 安装成功')"
```

#### Linux/macOS

```bash
# 1. 切换到 MATLAB 引擎安装目录
cd /usr/local/MATLAB/R2025b/extern/engines/python

# 2. 安装引擎
python setup.py install

# 或使用 pip
python -m pip install .

# 3. 验证安装
python -c "import matlab.engine; print('✅ MATLAB Engine 安装成功')"
```

### 常见安装问题

#### Q: 安装时提示 "找不到指定的程序" 或 DLL 加载失败？

**解决方案**：

1. **安装 Visual C++ Redistributable**
   - 下载地址：https://aka.ms/vs/17/release/vc_redist.x64.exe
   - 安装后重启计算机

2. **检查环境变量**
   - 确保 MATLAB bin 目录在 `PATH` 中
   - Windows：`C:\Program Files\MATLAB\R2025b\bin\win64`
   - Linux：`/usr/local/MATLAB/R2025b/bin`

3. **以管理员权限运行**
   - 以管理员权限打开命令提示符
   - 重新执行安装命令

#### Q: 安装后仍无法导入 `matlab.engine`？

**解决方案**：

1. **检查 Python 版本兼容性**
   ```bash
   python --version  # 确保是 3.8 - 3.11
   ```

2. **检查 MATLAB 安装完整性**
   - 确保 MATLAB 可以正常启动
   - 检查 MATLAB 安装路径是否正确

3. **重新安装引擎**
   ```bash
   # 卸载旧版本
   pip uninstall matlabengineforpython
   
   # 重新安装
   cd "C:\Program Files\MATLAB\R2025b\extern\engines\python"
   python setup.py install
   ```

---

## 项目配置

### 1. 项目结构要求

确保项目目录结构如下：

```
projects/
├── main.py                    # PyQt5 GUI 主入口
├── app.py                     # Streamlit Web App
├── server.py                  # FastAPI 后端服务
├── requirements.txt           # Python 依赖列表
├── matlab_scripts/            # ⚠️ 必须位于项目根目录
│   ├── render_performance_analysis.m
│   ├── render_test_results.m
│   ├── render_prediction_grid.m
│   ├── render_training_history.m
│   └── render_attention_maps.m
├── utils/
│   └── matlab_bridge.py      # MATLAB 桥接模块
└── worker/
    └── train_thread.py       # 训练线程
```

**重要**：`matlab_scripts/` 文件夹**必须**位于项目根目录，系统会自动检测并添加到 MATLAB 路径。

### 2. MATLAB 路径配置

系统会自动配置 MATLAB 路径，无需手动设置。启动流程：

1. 系统检测 `matlab_scripts/` 目录是否存在
2. 启动 MATLAB 引擎时自动调用 `addpath()`
3. 所有 `.m` 脚本函数可直接调用

### 3. 首次运行配置

#### 引擎预热

**重要提示**：首次运行 `main.py` 时，需要等待 **10-15 秒** 进行 MATLAB 引擎预热。

**预热过程**：
1. 检测 MATLAB 安装路径
2. 配置 DLL 路径（Windows）
3. 启动 MATLAB 引擎
4. 添加 `matlab_scripts/` 到路径
5. 锁定 DLL 到进程内存

**控制台输出**：
```
[System] 正在预热 MATLAB 引擎 (防止 DLL 冲突，约需 5-10秒)...
✅ MATLAB 引擎预热成功！核心 DLL 已锁定。
🚀 正在启动 MATLAB 引擎（常驻模式）...
✅ MATLAB 脚本路径已添加: C:\...\projects\matlab_scripts
✅ MATLAB 引擎启动完毕（常驻模式）
```

**注意事项**：
- ⚠️ **请勿在预热期间强制关闭程序**
- ⚠️ **首次启动后，后续调用几乎瞬间响应**
- ⚠️ **如果预热失败，请检查 MATLAB 安装和 Visual C++ 运行库**

---

## 验证安装

### 完整验证脚本

创建 `verify_installation.py`：

```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-
"""验证安装完整性"""

print("=" * 60)
print("开始验证安装...")
print("=" * 60)

# 1. 验证 Python 核心库
print("\n[1/5] 验证 Python 核心库...")
try:
    import torch
    import cv2
    import numpy as np
    import scipy
    print("  ✅ torch:", torch.__version__)
    print("  ✅ opencv-python:", cv2.__version__)
    print("  ✅ numpy:", np.__version__)
    print("  ✅ scipy:", scipy.__version__)
except ImportError as e:
    print(f"  ❌ 导入失败: {e}")

# 2. 验证 GUI 框架
print("\n[2/5] 验证 GUI 框架...")
try:
    import PyQt5
    print("  ✅ PyQt5 安装成功")
except ImportError:
    print("  ❌ PyQt5 未安装")

# 3. 验证 Web 框架
print("\n[3/5] 验证 Web 框架...")
try:
    import streamlit
    import fastapi
    print("  ✅ streamlit:", streamlit.__version__)
    print("  ✅ fastapi:", fastapi.__version__)
except ImportError as e:
    print(f"  ❌ 导入失败: {e}")

# 4. 验证 MATLAB Engine
print("\n[4/5] 验证 MATLAB Engine...")
try:
    import matlab.engine
    print("  ✅ MATLAB Engine 安装成功")
    
    # 尝试启动引擎（测试）
    print("  🔄 测试启动 MATLAB 引擎...")
    eng = matlab.engine.start_matlab()
    eng.quit()
    print("  ✅ MATLAB 引擎启动测试成功")
except ImportError:
    print("  ⚠️ MATLAB Engine 未安装（可选，但推荐安装）")
except Exception as e:
    print(f"  ⚠️ MATLAB 引擎启动失败: {e}")
    print("  💡 提示：如果不需要 MATLAB 可视化，可以跳过此步骤")

# 5. 验证项目结构
print("\n[5/5] 验证项目结构...")
import os
if os.path.exists("matlab_scripts"):
    print("  ✅ matlab_scripts/ 目录存在")
    scripts = os.listdir("matlab_scripts")
    print(f"  ✅ 找到 {len(scripts)} 个 MATLAB 脚本")
else:
    print("  ❌ matlab_scripts/ 目录不存在")

print("\n" + "=" * 60)
print("验证完成！")
print("=" * 60)
```

运行验证：

```bash
python verify_installation.py
```

---

## 常见安装问题

### Q: `numpy>=2.0.0` 导致兼容性问题？

**A**: 本项目要求 `numpy<2.0.0`，如果已安装 2.0+ 版本：

```bash
pip install "numpy>=1.21.0,<2.0.0"
```

### Q: PyTorch 安装失败或 CUDA 版本不匹配？

**A**: 根据实际 CUDA 版本选择对应的 PyTorch：

```bash
# 查看 CUDA 版本
nvidia-smi

# 安装对应版本的 PyTorch
# CUDA 11.8
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118

# CUDA 12.1
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu121
```

### Q: MATLAB Engine 安装后仍无法使用？

**A**: 检查以下几点：

1. **Python 版本兼容性**：确保 Python 版本在 MATLAB 支持范围内
2. **MATLAB 安装完整性**：确保 MATLAB 可以正常启动
3. **环境变量**：确保 MATLAB bin 目录在 `PATH` 中
4. **Visual C++ 运行库**：安装最新版本的 Visual C++ Redistributable

### Q: 首次启动时界面无反应？

**A**: 这是正常的引擎预热过程（10-15 秒），请耐心等待。如果超过 30 秒仍无反应，请检查：

1. MATLAB 是否正常安装
2. Visual C++ Redistributable 是否安装
3. 查看控制台输出的错误信息

---

## 下一步

安装完成后，请参考：

- **[架构文档](Architecture.md)** - 了解系统架构和设计原理
- **[故障排除](Troubleshooting.md)** - 查看常见问题和解决方案
- **[项目主页](Home.md)** - 了解项目功能和快速开始

---

<div align="center">

✅ 安装完成后，运行 `python main.py` 开始使用！

</div>

