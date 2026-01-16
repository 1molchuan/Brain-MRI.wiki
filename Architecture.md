# 架构与原理文档

本文档详细说明本项目的系统架构、设计原理和关键技术实现。

---

## 📋 目录

- [混合架构设计](#混合架构设计)
- [MATLAB 集成架构](#matlab-集成架构)
- [数据流设计](#数据流设计)
- [脚本管理机制](#脚本管理机制)
- [性能优化策略](#性能优化策略)

---

## 混合架构设计

### 整体架构图

```
┌─────────────────────────────────────────────────────────────┐
│                      用户界面层                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  PyQt5 GUI   │  │ Streamlit    │  │  FastAPI     │      │
│  │  (main.py)   │  │  (app.py)    │  │ (server.py)  │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
└─────────┼──────────────────┼──────────────────┼─────────────┘
          │                  │                  │
┌─────────┼──────────────────┼──────────────────┼─────────────┐
│         │                  │                  │               │
│  ┌──────▼───────┐  ┌──────▼───────┐  ┌──────▼───────┐      │
│  │ TrainThread  │  │ TestThread   │  │PredictThread │      │
│  │ (训练线程)    │  │ (测试线程)    │  │ (预测线程)    │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
│         │                  │                  │               │
└─────────┼──────────────────┼──────────────────┼─────────────┘
          │                  │                  │
┌─────────┼──────────────────┼──────────────────┼─────────────┐
│         │                  │                  │               │
│  ┌──────▼──────────────────▼──────────────────▼───────┐      │
│  │         MatlabVisualizationBridge                 │      │
│  │         (MATLAB 可视化桥接)                          │      │
│  └───────────────────────┬────────────────────────────┘      │
│                          │                                    │
│  ┌───────────────────────▼────────────────────────────┐    │
│  │              MatlabService (单例)                      │    │
│  │         (MATLAB 引擎常驻服务)                           │    │
│  └───────────────────────┬────────────────────────────┘    │
└──────────────────────────┼───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│              MATLAB Engine (常驻内存)                         │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  matlab_scripts/ 目录（自动添加到路径）                  │  │
│  │  ├── render_performance_analysis.m                    │  │
│  │  ├── render_test_results.m                            │  │
│  │  ├── render_prediction_grid.m                         │  │
│  │  └── render_training_history.m                        │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 设计原则

1. **职责分离**：Python 负责计算，MATLAB 负责可视化
2. **性能优先**：常驻引擎模式，避免重复启动
3. **线程安全**：单例模式 + 锁机制
4. **优雅降级**：MATLAB 不可用时自动使用 Matplotlib

---

## MATLAB 集成架构

### MatlabService 单例模式

#### 核心类：`utils/matlab_bridge.py`

```python
class MatlabService:
    """
    MATLAB 引擎常驻服务（单例模式）
    
    性能提升：从每次 10-15 秒降低到几乎瞬间响应
    """
    _instance = None      # 类变量：存储单例实例
    _engine = None       # 类变量：存储 MATLAB 引擎对象
    _lock = threading.Lock()  # 线程锁：确保线程安全
    _started = False     # 启动标志：防止重复启动
```

#### 单例模式实现原理

**双重检查锁定（Double-Checked Locking）**：

```python
@classmethod
def start(cls):
    """启动引擎（线程安全）"""
    with cls._lock:  # 获取锁
        # 第一次检查：避免不必要的锁竞争
        if cls._engine is None and not cls._started:
            # 第二次检查：确保只启动一次
            if cls._engine is None and not cls._started:
                # 启动 MATLAB 引擎
                cls._engine = matlab.engine.start_matlab()
                # 添加脚本路径
                cls._engine.addpath("matlab_scripts", nargout=0)
                cls._started = True
```

**关键特性**：

1. **线程安全**：
   - 使用 `threading.Lock()` 保护关键代码段
   - 双重检查确保多线程环境下只启动一次

2. **自动路径管理**：
   - 启动时自动将 `matlab_scripts/` 添加到 MATLAB 路径
   - 确保所有脚本函数可直接调用

3. **生命周期管理**：
   - `start()`: 启动引擎（仅首次调用有效）
   - `get_engine()`: 获取引擎实例
   - `is_running()`: 检查引擎状态
   - `quit()`: 关闭引擎（程序退出时）

#### 性能对比

| 模式 | 每次调用耗时 | 适用场景 |
|------|------------|---------|
| **传统模式**（每次启动） | 10-15 秒 | 不推荐 |
| **常驻引擎模式**（单例） | <1 秒 | ✅ 推荐 |

**性能提升原因**：
- 避免重复启动 MATLAB 进程的开销
- 避免重复加载 MATLAB 核心 DLL
- 避免重复添加脚本路径

---

## 数据流设计

### Python → MATLAB 数据传递

#### 流程概览

```
Python 端计算指标
    ↓
打包为 .mat 文件 (scipy.io.savemat)
    ↓
调用 MatlabVisualizationBridge
    ↓
通过 MatlabService 获取引擎
    ↓
调用 MATLAB 函数 (eng.render_xxx())
    ↓
MATLAB 脚本加载 .mat 文件
    ↓
处理数据并绘图
    ↓
保存为 PNG 图像
```

#### 数据格式转换

**Python NumPy 数组 → MATLAB 数组**：

```python
import numpy as np
from scipy.io import savemat

# Python 端：准备数据
dice_scores = np.array([0.7, 0.8, 0.9], dtype=np.float64)
iou_scores = np.array([0.6, 0.7, 0.8], dtype=np.float64)

# 保存为 .mat 文件
savemat("metrics.mat", {
    'dice_scores': dice_scores,  # 自动转换为 MATLAB double 数组
    'iou_scores': iou_scores
})
```

**MATLAB 端：加载数据**：

```matlab
% MATLAB 脚本中
data = load('metrics.mat');
dice = data.dice_scores;  % 自动转换为 MATLAB 数组
iou = data.iou_scores;
```

#### 直接参数传递

**Python → MATLAB 函数参数**：

```python
import matlab.engine

eng = MatlabService.get_engine()

# 直接传递参数（推荐用于简单数据）
eng.render_performance_analysis(
    matlab.double([0.7, 0.8, 0.9]),  # 转换为 MATLAB double 数组
    matlab.double([0.1, 0.1, 0.1]),  # 标准差
    ["Dice", "IoU", "Precision"],     # 字符串数组
    "output.png",                     # 输出路径
    nargout=0                         # 无返回值
)
```

### MATLAB → Python 结果返回

**方式一：文件路径返回**（推荐）：

```python
# MATLAB 脚本保存图像
exportgraphics(fig, save_path, 'Resolution', 300);

# Python 端通过文件路径获取结果
# 无需数据回传，直接读取图像文件
```

**方式二：数据回传**（不常用）：

```python
# MATLAB 端返回数据
result = eng.compute_metrics(data, nargout=1)

# Python 端接收 MATLAB 数组
# 自动转换为 NumPy 数组
```

---

## 脚本管理机制

### matlab_scripts/ 目录的作用

#### 设计目标

将**嵌入式字符串代码**解耦为**独立的 `.m` 文件**，实现：

1. **可维护性**：脚本独立，便于调试和修改
2. **可复用性**：脚本可在 MATLAB 中直接运行
3. **版本控制**：`.m` 文件便于 Git 管理
4. **团队协作**：MATLAB 开发者可直接编辑脚本

#### 目录结构

```
matlab_scripts/
├── render_performance_analysis.m    # 性能分析柱状图
├── render_test_results.m            # 测试结果可视化
├── render_prediction_grid.m        # 预测网格可视化
├── render_training_history.m       # 训练历史曲线
└── render_attention_maps.m         # 注意力热力图（已禁用）
```

#### 自动路径管理

**启动时自动添加**：

```python
# MatlabService.start() 中
script_path = os.path.abspath("matlab_scripts")
if os.path.exists(script_path):
    cls._engine.addpath(script_path, nargout=0)
    print(f"✅ MATLAB 脚本路径已添加: {script_path}")
```

**MATLAB 端直接调用**：

```matlab
% 无需手动添加路径，系统已自动添加
% 可直接调用函数
render_performance_analysis(group_means, group_stds, metric_names, save_path);
```

#### 脚本调用流程

```python
# Python 端：worker/train_thread.py
bridge = MatlabVisualizationBridge.instance()
bridge.render_performance_analysis(
    payload_mat_path="metrics.mat",  # Python 准备的 .mat 文件
    save_path="output.png"          # 输出图像路径
)

# ↓ 内部调用流程

# utils/matlab_bridge.py
eng = MatlabService.get_engine()  # 获取常驻引擎
eng.render_performance_analysis(   # 调用 MATLAB 函数
    payload_path, save_path, nargout=0
)

# ↓ MATLAB 端执行

# matlab_scripts/render_performance_analysis.m
function render_performance_analysis(group_means, group_stds, metric_names, save_path)
    % 加载数据、绘图、保存
end
```

---

## 性能优化策略

### 1. 常驻引擎模式

**问题**：传统模式下，每次调用 MATLAB 都需要启动引擎，耗时 10-15 秒。

**解决方案**：单例模式管理，引擎启动后常驻内存。

**性能提升**：
- 首次启动：10-15 秒（一次性开销）
- 后续调用：<1 秒（几乎瞬间响应）

### 2. 数据预处理优化

**策略**：在 Python 端完成所有数据处理，MATLAB 仅负责绘图。

**优势**：
- 利用 Python 的丰富数据处理库（NumPy、SciPy）
- 减少 MATLAB 端的数据处理开销
- 降低 Python-MATLAB 数据传输量

**示例**：

```python
# Python 端：完整的数据处理
group_means = np.array([0.7, 0.8, 0.9])
group_stds = np.array([0.1, 0.1, 0.1])
metric_names = ["Dice", "IoU", "Precision"]

# 直接传递处理好的数据给 MATLAB
eng.render_performance_analysis(
    matlab.double(group_means.tolist()),
    matlab.double(group_stds.tolist()),
    metric_names,
    save_path,
    nargout=0
)
```

### 3. 线程安全机制

**问题**：多线程环境下，多个线程同时访问 MATLAB 引擎可能导致冲突。

**解决方案**：使用 `threading.Lock()` 保护关键代码段。

**实现**：

```python
class MatlabService:
    _lock = threading.Lock()  # 类级别的锁
    
    @classmethod
    def get_engine(cls):
        with cls._lock:  # 获取锁
            if cls._engine is None:
                raise RuntimeError("引擎未运行")
            return cls._engine  # 返回引擎（锁自动释放）
```

### 4. 优雅降级机制

**策略**：MATLAB 不可用时，自动使用 Matplotlib 绘图。

**实现**：

```python
# utils/matlab_bridge.py
MATLAB_ENGINE_AVAILABLE = False

try:
    import matlab.engine
    MATLAB_ENGINE_AVAILABLE = True
except ImportError:
    MATLAB_ENGINE_AVAILABLE = False

# worker/train_thread.py
if self.enable_matlab_plots and self.matlab_viz_bridge:
    # 使用 MATLAB 绘图
    self.matlab_viz_bridge.render_performance_analysis(...)
else:
    # 使用 Matplotlib 绘图（降级）
    self._render_with_matplotlib(...)
```

---

## 架构优势总结

### 技术优势

1. ✅ **高性能**：常驻引擎模式，响应速度提升 10-15 倍
2. ✅ **线程安全**：单例模式 + 锁机制，支持多线程环境
3. ✅ **可维护性**：脚本独立管理，便于调试和修改
4. ✅ **可扩展性**：易于添加新的 MATLAB 可视化脚本
5. ✅ **健壮性**：完善的错误处理和降级机制

### 设计模式应用

- **单例模式**：`MatlabService` 确保全局唯一引擎实例
- **桥接模式**：`MatlabVisualizationBridge` 桥接 Python 和 MATLAB
- **工厂模式**：`MatlabVisualizationBridge.instance()` 创建单例实例
- **策略模式**：MATLAB/Matplotlib 绘图策略可切换

---

## 相关文档

- **[安装指南](Installation.md)** - 详细的安装和配置步骤
- **[故障排除](Troubleshooting.md)** - 常见问题和解决方案
- **[项目主页](Home.md)** - 项目简介和快速开始

---

<div align="center">

📚 更多技术细节请参考源代码注释和 API 文档

</div>

