![alt](url)Welcome to the Brain-MRI wiki!
# 项目架构与使用指南

## 目录

- [项目架构](#项目架构)
- [MATLAB 集成架构](#matlab-集成架构)
- [matlab_scripts 文件夹](#matlab_scripts-文件夹)
- [MatlabService 单例模式](#matlabservice-单例模式)
- [依赖安装](#依赖安装)
- [常见问题](#常见问题)

---

## 项目架构

### 整体架构

本项目采用**模块化设计**，主要分为以下几个层次：

```
┌─────────────────────────────────────────────────────────┐
│                    用户界面层                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  PyQt5 GUI   │  │ Streamlit    │  │  FastAPI     │  │
│  │  (main.py)   │  │  (app.py)    │  │ (server.py)  │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────┐
│                    业务逻辑层                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │ TrainThread  │  │ TestThread   │  │PredictThread │  │
│  │ (训练线程)    │  │ (测试线程)    │  │ (预测线程)    │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────┐
│                    工具服务层                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │ MatlabBridge │  │ ModelLoader  │  │PostProcessing│  │
│  │ (MATLAB桥接)  │  │ (模型加载)    │  │ (后处理)      │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────┐
│                    数据与模型层                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │   Dataset    │  │    Models    │  │  MATLAB      │  │
│  │  (数据加载)   │  │  (模型架构)   │  │  Scripts     │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
```

### 核心模块说明

- **`main.py`**: PyQt5 桌面应用主入口，提供完整的训练、测试、预测功能
- **`app.py`**: Streamlit Web 应用，专注于推理和可视化
- **`server.py`**: FastAPI 后端服务，提供 RESTful API 接口
- **`worker/`**: 工作线程模块，包含训练、测试、预测的异步执行逻辑
- **`utils/`**: 工具函数模块，包含 MATLAB 桥接、模型加载、后处理等
- **`models.py`**: 所有深度学习模型架构定义
- **`matlab_scripts/`**: MATLAB 可视化脚本集合

---

## MATLAB 集成架构

### Python 调用 MATLAB 的工作流程

本项目通过 **MATLAB Engine for Python** 实现 Python 与 MATLAB 的集成，具体流程如下：

```
┌─────────────────────────────────────────────────────────────┐
│                    Python 端 (train_thread.py)                │
│                                                               │
│  1. 准备数据 (numpy arrays)                                   │
│     ↓                                                         │
│  2. 保存为 .mat 文件 (scipy.io.savemat)                      │
│     ↓                                                         │
│  3. 调用 MatlabVisualizationBridge                          │
│     ↓                                                         │
│  4. 通过 MatlabService 获取 MATLAB 引擎                       │
│     ↓                                                         │
│  5. 调用 MATLAB 函数 (eng.render_xxx())                      │
└─────────────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────────┐
│                    MATLAB 引擎 (常驻内存)                      │
│                                                               │
│  - 单例模式，启动后常驻内存                                    │
│  - 自动添加 matlab_scripts 到路径                             │
│  - 线程安全访问                                                │
└─────────────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────────┐
│              MATLAB 脚本 (matlab_scripts/*.m)                  │
│                                                               │
│  1. 加载 .mat 文件 (load)                                     │
│     ↓                                                         │
│  2. 处理数据 (绘图、分析)                                      │
│     ↓                                                         │
│  3. 保存图像 (exportgraphics/print)                           │
└─────────────────────────────────────────────────────────────┘
```

### 数据传递方式

**Python → MATLAB**:
- 使用 `scipy.io.savemat()` 将 Python 数据保存为 `.mat` 文件
- 数据格式：NumPy 数组转换为 MATLAB 兼容格式（`double`、`single`、`uint8` 等）
- 字符串数组转换为 MATLAB cell array 或 string array

**MATLAB → Python**:
- MATLAB 脚本直接保存图像文件（PNG 格式）
- 通过文件路径返回结果，无需数据回传

### 性能优化策略

1. **常驻引擎模式**：MATLAB 引擎启动后常驻内存，避免每次调用都重启（性能提升：从 10-15 秒降低到几乎瞬间响应）
2. **数据预处理**：在 Python 端完成所有数据处理，MATLAB 仅负责绘图
3. **线程安全**：通过 `threading.Lock` 确保多线程环境下的安全访问

---

## matlab_scripts 文件夹

### 文件夹结构

```
matlab_scripts/
├── render_performance_analysis.m    # 性能分析柱状图
├── render_test_results.m            # 测试结果可视化
├── render_prediction_grid.m         # 预测网格可视化
├── render_training_history.m       # 训练历史曲线
└── render_attention_maps.m          # 注意力热力图（已禁用）
```

### 各脚本功能说明

#### 1. `render_performance_analysis.m`

**功能**：绘制性能指标柱状图（Dice、IoU、Precision、Recall）

**输入参数**：
- `group_means`: 指标均值向量（列向量）
- `group_stds`: 指标标准差向量（列向量）
- `metric_names`: 指标名称字符串数组
- `save_path`: 输出图像保存路径

**输出**：高分辨率 PNG 图像（300 DPI）

**特点**：
- 使用 `categorical` 数组自动设置 X 轴标签
- 支持误差棒显示
- 自动调整图表布局和字体大小

#### 2. `render_test_results.m`

**功能**：渲染测试结果对比图（原图、GT、预测、叠加）

**输入参数**：
- `payload_path`: `.mat` 文件路径，包含 `images`, `masks`, `preds`, `dice`, `iou`
- `save_path`: 输出图像保存路径

**输出**：多样本对比网格图

#### 3. `render_prediction_grid.m`

**功能**：批量预测结果网格可视化

**输入参数**：
- `payload_path`: `.mat` 文件路径
- `save_path`: 输出图像保存路径

#### 4. `render_training_history.m`

**功能**：绘制训练历史曲线（Loss、Dice 变化趋势）

**输入参数**：
- `payload_path`: `.mat` 文件路径，包含训练历史数据
- `save_path`: 输出图像保存路径

#### 5. `render_attention_maps.m`

**功能**：注意力热力图可视化（**训练过程中已禁用**）

**状态**：保留脚本文件，但训练流程中不再调用，以避免卡死和提升速度

### 脚本调用方式

所有 MATLAB 脚本通过 `MatlabVisualizationBridge` 类调用：

```python
# 示例：调用性能分析脚本
bridge = MatlabVisualizationBridge.instance()
bridge.render_performance_analysis(
    payload_mat_path="data.mat",  # Python 端准备的 .mat 文件
    save_path="output.png"        # 输出图像路径
)
```

---

## MatlabService 单例模式

### 设计目的

`MatlabService` 采用**单例模式**，确保整个应用生命周期中只有一个 MATLAB 引擎实例，避免重复启动带来的性能开销。

### 实现原理

```python
class MatlabService:
    """MATLAB 引擎常驻服务（单例模式）"""
    _instance = None      # 类变量：存储单例实例
    _engine = None       # 类变量：存储 MATLAB 引擎对象
    _lock = threading.Lock()  # 线程锁：确保线程安全
    _started = False     # 启动标志：防止重复启动
    
    @classmethod
    def start(cls):
        """启动引擎（线程安全）"""
        with cls._lock:  # 获取锁
            if cls._engine is None and not cls._started:
                # 启动 MATLAB 引擎
                cls._engine = matlab.engine.start_matlab()
                # 添加脚本路径
                cls._engine.addpath("matlab_scripts", nargout=0)
                cls._started = True
    
    @classmethod
    def get_engine(cls):
        """获取引擎实例"""
        if cls._engine is None:
            raise RuntimeError("MATLAB 引擎未运行")
        return cls._engine
```

### 单例模式的关键特性

1. **双重检查锁定（Double-Checked Locking）**：
   ```python
   if cls._engine is None and not cls._started:  # 第一次检查
       with cls._lock:
           if cls._engine is None and not cls._started:  # 第二次检查
               # 启动引擎
   ```
   确保在多线程环境下只启动一次引擎。

2. **线程安全**：
   - 使用 `threading.Lock()` 保护关键代码段
   - 所有对 `_engine` 的访问都通过锁保护

3. **自动路径管理**：
   - 启动时自动将 `matlab_scripts` 目录添加到 MATLAB 路径
   - 确保所有脚本函数可直接调用

### 使用示例

```python
# 启动 MATLAB 引擎（只需调用一次）
MatlabService.start()

# 获取引擎实例（可在多处调用）
engine = MatlabService.get_engine()

# 调用 MATLAB 函数
engine.render_performance_analysis(
    matlab.double([0.7, 0.8, 0.9]),
    matlab.double([0.1, 0.1, 0.1]),
    ["Dice", "IoU", "Precision"],
    "output.png",
    nargout=0
)

# 检查引擎状态
if MatlabService.is_running():
    print("MATLAB 引擎正在运行")

# 关闭引擎（程序退出时）
MatlabService.quit()
```

### 与 MatlabVisualizationBridge 的关系

`MatlabVisualizationBridge` 也采用单例模式，但它依赖于 `MatlabService`：

```
MatlabVisualizationBridge (单例)
    ↓ 依赖
MatlabService (单例)
    ↓ 管理
MATLAB Engine (常驻内存)
```

这种设计确保了：
- 整个应用只有一个 MATLAB 引擎实例
- 所有可视化功能共享同一个引擎
- 线程安全的访问机制

---

## 依赖安装

### 基础依赖

#### 1. Python 环境

**要求**：Python 3.7 - 3.12

**推荐**：使用 Anaconda 或 Miniconda 管理环境

```bash
# 创建虚拟环境（推荐）
conda create -n medical-seg python=3.10
conda activate medical-seg
```

#### 2. 核心依赖安装

```bash
# 安装所有依赖
pip install -r requirements.txt
```

**主要依赖包**：

| 包名 | 版本 | 用途 |
|------|------|------|
| `torch` | ≥2.0.0 | PyTorch 深度学习框架 |
| `torchvision` | ≥0.15.0 | 图像处理工具 |
| `PyQt5` | ≥5.15.0 | GUI 框架（桌面应用） |
| `streamlit` | ≥1.28.0 | Web 框架 |
| `fastapi` | ≥0.104.0 | API 框架 |
| `numpy` | ≥1.21.0,<2.0.0 | 科学计算 |
| `scipy` | ≥1.7.0 | 科学计算（包含 `savemat`/`loadmat`） |
| `opencv-python` | ≥4.5.0 | 图像处理 |
| `albumentations` | ≥1.3.0 | 数据增强 |
| `segmentation-models-pytorch` | ≥0.3.0 | 分割模型库（U-Net++、DeepLabV3+） |

#### 3. MATLAB Engine for Python（可选）

**前提条件**：
- 已安装 MATLAB R2020b 或更高版本
- Python 版本与 MATLAB 支持的版本匹配

**安装步骤**：

**Windows**:
```bash
# 1. 打开命令提示符（管理员权限）
# 2. 切换到 MATLAB 引擎安装目录
cd "C:\Program Files\MATLAB\R2025b\extern\engines\python"

# 3. 安装引擎
python setup.py install

# 4. 验证安装
python -c "import matlab.engine; print('MATLAB Engine 安装成功')"
```

**Linux/macOS**:
```bash
# 1. 切换到 MATLAB 引擎安装目录
cd /usr/local/MATLAB/R2025b/extern/engines/python

# 2. 安装引擎
python setup.py install

# 3. 验证安装
python -c "import matlab.engine; print('MATLAB Engine 安装成功')"
```

**注意事项**：
- 如果遇到 DLL 加载错误，请安装 **Visual C++ Redistributable (2015-2022)**
- 确保 MATLAB 可以正常启动
- 检查环境变量 `PATH` 是否包含 MATLAB bin 目录

#### 4. 可选依赖

**Grad-CAM 可视化**（可选但推荐）：
```bash
pip install pytorch-grad-cam>=1.4.0
```

**AI 辅助诊断**（可选）：
```bash
pip install openai>=1.0.0  # 或其他 LLM SDK
```

### 安装验证

运行以下命令验证安装：

```bash
# 验证核心依赖
python -c "import torch; import cv2; import numpy; print('✅ 核心依赖安装成功')"

# 验证 MATLAB Engine（如果已安装）
python -c "import matlab.engine; print('✅ MATLAB Engine 安装成功')" 2>/dev/null || echo "⚠️ MATLAB Engine 未安装（可选）"

# 验证 GUI 框架
python -c "import PyQt5; print('✅ PyQt5 安装成功')"

# 验证 Web 框架
python -c "import streamlit; import fastapi; print('✅ Web 框架安装成功')"
```

### 常见安装问题

#### Q: `torch` 安装失败或版本不匹配？

**A**: 根据 CUDA 版本选择对应的 PyTorch：

```bash
# CUDA 11.8
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118

# CUDA 12.1
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu121

# CPU 版本
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
```

#### Q: MATLAB Engine 安装后仍报错 "找不到指定的程序"？

**A**: 
1. 安装 Visual C++ Redistributable (2015-2022)
2. 检查 MATLAB 安装完整性
3. 以管理员权限运行 Python 程序
4. 确保环境变量 `PATH` 包含 MATLAB bin 目录

#### Q: `numpy>=2.0.0` 导致兼容性问题？

**A**: 本项目要求 `numpy<2.0.0`，如果已安装 2.0+ 版本：

```bash
pip install "numpy>=1.21.0,<2.0.0"
```

---

## 常见问题

### MATLAB 相关

#### Q: 如何判断 MATLAB 功能是否可用？

**A**: 系统会自动检测，如果 MATLAB 不可用，会回退到 Matplotlib 绘图：

```python
# 在代码中检查
from utils.matlab_bridge import MATLAB_ENGINE_AVAILABLE
if MATLAB_ENGINE_AVAILABLE:
    print("MATLAB 功能可用")
else:
    print("MATLAB 功能不可用，将使用 Matplotlib")
```

#### Q: MATLAB 引擎启动失败怎么办？

**A**: 
1. 检查 MATLAB 是否正常安装
2. 确认已安装 MATLAB Engine for Python
3. 检查 Visual C++ Redistributable 是否安装
4. 查看错误日志中的诊断信息

#### Q: 如何禁用 MATLAB 功能？

**A**: 在 PyQt5 GUI 中，系统会自动检测。如果 MATLAB 不可用，会自动使用 Matplotlib。也可以手动禁用：

```python
# 在 train_thread.py 初始化时
train_thread = TrainThread(..., enable_matlab_plots=False)
```

### 性能优化

#### Q: MATLAB 调用很慢怎么办？

**A**: 
- 确保使用 `MatlabService` 单例模式（常驻引擎）
- 避免频繁启动/关闭引擎
- 在 Python 端完成数据处理，MATLAB 仅负责绘图

#### Q: 如何提升训练速度？

**A**:
- 训练过程中已禁用注意力热力图生成（提升速度）
- 使用 GPU 训练
- 启用混合精度训练（AMP）
- 优化 DataLoader 的 `num_workers`

---

## 总结

本项目通过 **MATLAB Engine for Python** 实现了 Python 与 MATLAB 的无缝集成，采用**单例模式**管理 MATLAB 引擎，确保高性能和线程安全。`matlab_scripts` 文件夹包含所有可视化脚本，通过统一的桥接接口调用，实现了模块化和可维护的架构设计。

**关键优势**：
- ✅ 常驻引擎模式，性能提升 10-15 倍
- ✅ 线程安全，支持多线程环境
- ✅ 自动路径管理，脚本调用便捷
- ✅ 优雅降级，MATLAB 不可用时自动使用 Matplotlib

