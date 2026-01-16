# 故障排除指南

本文档记录常见问题和解决方案，基于项目实际开发中的调试经验。

---

## 📋 目录

- [训练相关问题](#训练相关问题)
- [MATLAB 相关问题](#matlab-相关问题)
- [性能分析问题](#性能分析问题)
- [安装与配置问题](#安装与配置问题)
- [数据与指标问题](#数据与指标问题)

---

## 训练相关问题

### Q: 训练过程中程序卡死/假死？

**症状**：
- 训练过程中界面无响应
- CPU/GPU 使用率异常
- 控制台无输出或输出停滞

**原因分析**：
训练循环中开启 Grad-CAM 注意力热力图生成导致资源争用和显存溢出。

**解决方案**：
✅ **已修复**：训练阶段已禁用 `render_attention_maps` 调用。

**验证方法**：
```python
# 检查 worker/train_thread.py
# 应该看到以下注释：
# 【已禁用】训练过程中不再生成注意力热力图，以避免卡死和提升速度
```

**如果问题仍然存在**：
1. 检查是否使用了旧版本代码
2. 确认训练循环中没有调用 `render_attention_maps`
3. 检查显存使用情况，考虑减小批次大小

---

### Q: 训练时 CUDA 内存不足（OOM）？

**症状**：
```
RuntimeError: CUDA out of memory
```

**解决方案**：

1. **减小批次大小**
   ```python
   # 在训练界面中
   batch_size = 4  # 从 8 或 16 降低到 4 或 2
   ```

2. **降低图像分辨率**
   ```python
   # 在数据加载时
   image_size = (256, 256)  # 从 512x512 降低
   ```

3. **禁用混合精度训练**
   ```python
   # 如果启用了 AMP，尝试禁用
   use_amp = False
   ```

4. **启用梯度累积**
   ```python
   # 模拟更大的批次大小
   accumulation_steps = 2  # 每 2 步更新一次
   ```

5. **清理显存**
   ```python
   # 训练循环中定期清理
   if torch.cuda.is_available():
       torch.cuda.empty_cache()
   ```

---

## MATLAB 相关问题

### Q: 报错 `MatlabExecutionError` 或 "未找到数据"？

**症状**：
```
MatlabExecutionError: 未找到注意力层数据
或
MatlabExecutionError: 未找到有效数据，跳过绘图
```

**原因分析**：

1. **Python 字典 Keys 与 MATLAB 脚本不匹配**
   - Python 端保存的 `.mat` 文件字段名与 MATLAB 脚本期望的不一致

2. **Grad-CAM 数据未生成却被调用**
   - 训练过程中已禁用注意力热力图，但代码中仍有残留调用

**解决方案**：

#### 方案 1：检查数据字段名

**Python 端**（`worker/train_thread.py`）：
```python
# 确保字段名与 MATLAB 脚本一致
payload = {
    'avg_metrics_values': group_means,  # MATLAB 脚本期望的字段名
    'std_metrics_values': group_stds,
    'avg_metrics_names': metric_names_array,
}
savemat(payload_path, payload)
```

**MATLAB 端**（`matlab_scripts/render_performance_analysis.m`）：
```matlab
% 确保字段名匹配
if 'avg_metrics_values' in data
    group_means = data.avg_metrics_values;
end
```

#### 方案 2：检查注意力热力图调用

**验证代码**：
```bash
# 搜索残留的注意力热力图调用
grep -r "render_attention_maps" worker/train_thread.py

# 应该只看到注释掉的代码，没有实际调用
```

**如果发现未注释的调用**：
```python
# 注释掉或删除以下代码
# self.matlab_viz_bridge.render_attention_maps(...)
```

#### 方案 3：添加数据验证

**Python 端添加验证**：
```python
# 保存前验证数据
if len(group_means) == 0:
    print("[警告] 没有有效数据，跳过绘图")
    return

# 打印保存的 keys，方便调试
print(f"[调试] 保存的 keys: {list(payload.keys())}")
```

---

### Q: MATLAB 引擎启动失败？

**症状**：
```
❌ MATLAB 引擎启动失败: 找不到指定的程序
或
❌ MATLAB 预热失败: DLL 加载失败
```

**解决方案**：

#### 步骤 1：安装 Visual C++ Redistributable

1. 下载：https://aka.ms/vs/17/release/vc_redist.x64.exe
2. 安装后重启计算机
3. 重新运行程序

#### 步骤 2：检查 MATLAB 安装

```bash
# Windows
# 检查 MATLAB 是否可正常启动
"C:\Program Files\MATLAB\R2025b\bin\matlab.exe"

# 检查安装路径
dir "C:\Program Files\MATLAB\R2025b\bin\win64"
```

#### 步骤 3：重新安装 MATLAB Engine

```bash
# 以管理员权限运行
cd "C:\Program Files\MATLAB\R2025b\extern\engines\python"
python setup.py install
```

#### 步骤 4：检查环境变量

```bash
# Windows
echo %PATH% | findstr MATLAB

# 应该包含：
# C:\Program Files\MATLAB\R2025b\bin\win64
```

---

### Q: 启动程序时界面无反应？

**症状**：
- 运行 `python main.py` 后，界面长时间无响应（10-30 秒）
- 控制台显示 "正在预热 MATLAB 引擎..."

**原因**：
这是**正常的引擎预热过程**，不是程序卡死。

**预热流程**：
1. 检测 MATLAB 安装路径（1-2 秒）
2. 配置 DLL 路径（1-2 秒）
3. 启动 MATLAB 引擎（5-10 秒）
4. 添加脚本路径（<1 秒）
5. 锁定 DLL 到进程内存（1-2 秒）

**总耗时**：约 10-15 秒（首次启动）

**解决方案**：
✅ **无需操作**，请耐心等待。如果超过 30 秒仍无反应，请：

1. 查看控制台输出的详细错误信息
2. 检查 MATLAB 是否正常安装
3. 检查 Visual C++ Redistributable 是否安装
4. 参考 [MATLAB 引擎启动失败](#q-matlab-引擎启动失败) 的解决方案

**后续启动**：
- 首次启动后，MATLAB 引擎常驻内存
- 后续调用几乎瞬间响应（<1 秒）

---

## 性能分析问题

### Q: 性能分析图 (Bar Chart) 的 Dice 值偏低（如 0.2）？

**症状**：
- 日志显示 `Mean Dice (全样): 0.7762`
- 但图表显示 Dice = 0.2 左右
- 图表显示的是前景 Dice，而不是全局 Dice

**原因分析**：
Python 端默认读取了**前景指标**（仅基于有病灶的样本，如 391 个样本），而不是**全局指标**（基于所有样本，包括空mask，如 1120 个样本）。

**解决方案**：
✅ **已修复**：Python 端已强制优先读取全局指标。

**修复代码**（`worker/train_thread.py`）：
```python
# 【关键修复】直接使用验证循环中计算的全局指标变量
global_metrics = {
    'dice': val_dice,  # 使用 val_dice（全局 Mean Dice，基于所有样本）
    'iou': avg_iou,    # 全局 IoU
    'precision': avg_precision,  # 全局 Precision
    'recall': avg_recall,       # 全局 Recall
}

# 优先使用全局指标
mean_val = global_metrics.get(metric_name, float('nan'))
if np.isnan(mean_val):
    # 回退到 avg_epoch_metrics
    mean_val = avg_epoch_metrics.get(metric_name, float('nan'))
```

**验证方法**：
```bash
# 查看日志输出
[性能分析] 使用全局指标: dice = 0.7762 (全样，与日志一致)
```

**如果问题仍然存在**：
1. 检查 `val_dice` 变量是否正确计算
2. 检查 `global_metrics` 字典是否正确构建
3. 查看日志中的调试信息

---

### Q: 性能分析图表 X 轴标签不显示？

**症状**：
- 图表显示正常，但 X 轴没有标签（Dice、IoU、Precision、Recall）
- 只有数字刻度，没有文字标签

**原因分析**：
MATLAB 的 `bar` 函数可能重置了 X 轴标签设置，或标签格式转换失败。

**解决方案**：
✅ **已修复**：MATLAB 脚本已添加多重保障机制。

**修复代码**（`matlab_scripts/render_performance_analysis.m`）：

1. **使用 categorical 数组**（自动设置标签）：
```matlab
% 使用 categorical 数组作为 X 轴数据
x_categorical = categorical(x_tick_labels, x_tick_labels, 'Protected', true);
b = bar(ax, x_categorical, group_means);
```

2. **强制设置标签**（在所有绘图操作之后）：
```matlab
% 强制设置 X 轴标签
set(ax, 'XTick', 1:length(group_means));
set(ax, 'XTickLabel', x_tick_labels);
xtickangle(ax, 45);
```

3. **硬编码兜底**（如果转换失败）：
```matlab
catch
    % 兜底：使用硬编码标签
    x_tick_labels = {'Dice', 'IoU', 'Precision', 'Recall'};
end
```

**验证方法**：
- 查看生成的图表，X 轴应该显示 "Dice"、"IoU"、"Precision"、"Recall"
- 查看 MATLAB 控制台输出：
  ```
  [MATLAB] 使用 categorical 数组绘制柱状图
  [MATLAB] X轴标签数量: 4
  [MATLAB] X轴标签内容: Dice, IoU, Precision, Recall
  ```

---

## 安装与配置问题

### Q: `numpy>=2.0.0` 导致兼容性问题？

**症状**：
```
TypeError: numpy.ndarray size changed
或
ImportError: numpy.core.multiarray failed to import
```

**原因**：
本项目要求 `numpy<2.0.0`，但系统安装了 `numpy>=2.0.0`。

**解决方案**：
```bash
# 卸载新版本
pip uninstall numpy

# 安装兼容版本
pip install "numpy>=1.21.0,<2.0.0"
```

**验证**：
```bash
python -c "import numpy; print(numpy.__version__)"
# 应该显示 1.x.x，而不是 2.x.x
```

---

### Q: PyTorch CUDA 版本不匹配？

**症状**：
```
RuntimeError: CUDA error: no kernel image is available for execution
或
CUDA version mismatch
```

**解决方案**：

1. **查看 CUDA 版本**：
```bash
nvidia-smi
# 查看 CUDA Version 行
```

2. **安装对应版本的 PyTorch**：
```bash
# CUDA 11.8
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118

# CUDA 12.1
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu121

# CPU 版本（如果没有 GPU）
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
```

3. **验证安装**：
```python
import torch
print(torch.__version__)
print(torch.cuda.is_available())  # 应该为 True（如果有 GPU）
print(torch.version.cuda)         # 应该与系统 CUDA 版本匹配
```

---

## 数据与指标问题

### Q: 指标计算不一致（训练 vs 测试）？

**症状**：
- 训练时显示的 Dice 与测试时不同
- 日志中的 "Mean Dice (全样)" 与图表中的不一致

**原因分析**：
可能存在两套指标计算逻辑：
1. **前景指标**：仅基于有病灶的样本（如 391 个样本）
2. **全局指标**：基于所有样本，包括空mask（如 1120 个样本）

**解决方案**：
✅ **已修复**：统一使用全局指标。

**验证方法**：
```bash
# 查看日志
[整体表现] Mean Dice (全样): 0.7762  <-- (用于 Best Model 判定)
[性能分析] 使用全局指标: dice = 0.7762 (全样，与日志一致)
```

**如果问题仍然存在**：
1. 检查 `val_dice` 的计算逻辑
2. 检查 `global_metrics` 的构建逻辑
3. 查看 `avg_epoch_metrics` 是否包含正确的全局指标

---

### Q: 空 Mask 样本处理不正确？

**症状**：
- 空 Mask 样本的 Dice 计算异常
- 指标统计不准确

**解决方案**：
系统已实现完整的空 Mask 处理机制：

```python
# 空 Mask 样本的 Dice 计算规则
if mask_sum <= empty_threshold_pixels:
    # GT 为空
    if pred_sum <= 1e-7:
        dice = 1.0  # GT 为空，预测也为空，Dice=1.0
    else:
        dice = 0.0  # GT 为空，预测不为空（假阳性），Dice=0.0
```

**验证方法**：
- 查看日志中的分组详情：
  ```
  [分组详情]
     - 空 Mask (729/1120): 0.xxxx  (反映背景抑制能力)
     - 前景类 (391/1120): 0.xxxx  (反映病灶识别能力)
  ```

---

## 调试技巧

### 启用详细日志

```python
# 在代码中添加调试输出
print(f"[调试] 变量值: {variable}")
print(f"[调试] 数据类型: {type(variable)}")
print(f"[调试] 数据形状: {variable.shape if hasattr(variable, 'shape') else 'N/A'}")
```

### 检查 MATLAB 引擎状态

```python
from utils.matlab_bridge import MatlabService

# 检查引擎是否运行
if MatlabService.is_running():
    print("✅ MATLAB 引擎正在运行")
else:
    print("❌ MATLAB 引擎未运行")
    MatlabService.start()  # 尝试启动
```

### 验证数据格式

```python
# 保存前验证数据
import numpy as np
from scipy.io import savemat

# 检查数据
print(f"group_means: {group_means}, dtype: {group_means.dtype}")
print(f"group_stds: {group_stds}, dtype: {group_stds.dtype}")
print(f"metric_names: {metric_names}")

# 保存并验证
savemat("test.mat", {
    'avg_metrics_values': group_means,
    'std_metrics_values': group_stds,
    'avg_metrics_names': metric_names
})

# 加载验证
from scipy.io import loadmat
data = loadmat("test.mat")
print(f"加载的 keys: {list(data.keys())}")
```

---

## 获取帮助

如果以上解决方案都无法解决问题，请：

1. **查看详细错误日志**：复制完整的错误堆栈信息
2. **检查环境配置**：运行 `python verify_installation.py`（如果存在）
3. **提交 Issue**：包含错误信息、环境信息和复现步骤

---

## 相关文档

- **[安装指南](Installation.md)** - 详细的安装和配置步骤
- **[架构文档](Architecture.md)** - 系统架构和设计原理
- **[项目主页](Home.md)** - 项目简介和快速开始

---

<div align="center">

💡 遇到问题时，先查看本文档，大多数问题都有现成的解决方案！

</div>

