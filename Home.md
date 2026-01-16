# 脑部 MRI 影像分析系统 - 项目主页

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![PyTorch](https://img.shields.io/badge/PyTorch-2.0.0+-orange.svg)
![MATLAB](https://img.shields.io/badge/MATLAB-R2025b-red.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

**基于 Python (PyTorch) 和 MATLAB 混合架构的脑部 MRI 影像分析系统**

[安装指南](Installation.md) • [架构文档](Architecture.md) • [故障排除](Troubleshooting.md)

</div>

---

## 📖 项目简介

本项目是一个**混合架构的医学图像分割系统**，巧妙结合了 **Deep Learning（深度学习分割）** 与 **MATLAB（出版级可视化）** 的优势，为脑部 MRI 影像分析提供完整的解决方案。

### 设计理念

- **Python (PyTorch)** 负责深度学习模型的训练、推理和后处理
- **MATLAB** 负责生成高质量的可视化报告（300 DPI 出版级图表）
- **常驻引擎模式** 确保 MATLAB 调用的高性能（<1秒响应）

### 应用场景

- 🏥 **医学影像分析**：脑肿瘤分割、病灶检测
- 📊 **科研报告生成**：自动生成性能分析图表和对比可视化
- 🔬 **模型评估**：多指标评估、阈值优化、注意力分析
- 🤖 **AI 辅助诊断**：集成 LLM，自动生成诊断报告

---

## ✨ 核心特性

### 1. Python + MATLAB 混合编程

**架构优势**：
- Python 端处理深度学习计算（训练、推理、后处理）
- MATLAB 端负责高质量可视化（柱状图、曲线图、对比图）
- 通过 `matlab.engine` API 实现无缝集成

**性能优化**：
- 常驻引擎模式：MATLAB 引擎启动后常驻内存
- 单例模式管理：避免重复启动带来的 10-15 秒延迟
- 数据预处理：Python 端完成所有数据处理，MATLAB 仅负责绘图

### 2. 常驻引擎 (Persistent Engine)

**技术实现**：
- `MatlabService` 单例类管理 MATLAB 引擎生命周期
- 双重检查锁定（Double-Checked Locking）确保线程安全
- 自动路径管理：启动时自动添加 `matlab_scripts/` 到 MATLAB 路径

**性能提升**：
- **启动延迟**：从每次 10-15 秒降低到首次启动后 <1 秒
- **响应速度**：后续调用几乎瞬间响应
- **资源占用**：单引擎实例，避免重复启动的资源浪费

### 3. 高清可视化

**支持的图表类型**：

| 图表类型 | 脚本文件 | 分辨率 | 用途 |
|---------|---------|--------|------|
| 性能分析柱状图 | `render_performance_analysis.m` | 300 DPI | Dice、IoU、Precision、Recall 指标对比 |
| 测试结果对比图 | `render_test_results.m` | 300 DPI | 原图、GT、预测、叠加对比 |
| 训练历史曲线 | `render_training_history.m` | 300 DPI | Loss 和 Dice 变化趋势 |
| 预测网格可视化 | `render_prediction_grid.m` | 300 DPI | 批量预测结果展示 |

**技术特点**：
- 使用 `exportgraphics` 或 `print` 函数导出高分辨率图像
- 自动调整图表布局和字体大小
- 支持误差棒、图例、标签等专业元素

### 4. 全栈交互

**三种使用方式**：

1. **🌐 Streamlit Web App** (`app.py`)
   - 现代化的 Web 界面
   - 批量图像处理
   - 实时阈值调节
   - AI 辅助诊断

2. **🖥️ PyQt5 GUI** (`main.py`)
   - 功能完整的桌面应用
   - 训练、测试、预测一体化
   - MATLAB 性能分析报告生成

3. **🔌 FastAPI 后端服务** (`server.py`)
   - RESTful API 接口
   - 模型推理服务
   - AI 聊天接口

---

## 🎯 核心优势

### 深度学习能力

- ✅ **7+ 种先进模型架构**：ImprovedUNet、ResNetUNet、TransUNet、DS-TransUNet、SwinUNet、U-Net++、DeepLabV3+
- ✅ **智能后处理**：数据驱动自适应后处理策略
- ✅ **高效阈值优化**：Brent 方法 + 多进程并行，30 秒内完成
- ✅ **多指标评估**：Dice、IoU、Precision、Recall、Specificity、HD95

### MATLAB 可视化能力

- ✅ **出版级图表**：300 DPI 高分辨率输出
- ✅ **专业布局**：自动调整图表尺寸、字体、标签
- ✅ **多种图表类型**：柱状图、曲线图、对比图、网格图
- ✅ **错误处理**：完善的异常处理和降级机制

### 系统集成能力

- ✅ **AI 辅助诊断**：集成 LLM（OpenAI/DeepSeek/Moonshot）
- ✅ **批量处理**：支持批量图像上传和处理
- ✅ **实时可视化**：三列对比展示、概率热力图
- ✅ **性能监控**：实时训练监控和性能分析

---

## 📸 效果展示

### 性能分析图表

> **提示**：请在此处上传性能分析柱状图（Performance Bar Chart）的截图
> 
> 示例：显示 Dice、IoU、Precision、Recall 四个指标的均值和标准差

![性能分析图表](placeholder_performance_chart.png)

### 脑部 MRI 分割结果对比

> **提示**：请在此处上传 Brain Overlay 对比图的截图
> 
> 示例：显示原图、Ground Truth、预测结果、叠加对比

![分割结果对比](placeholder_overlay.png)

### 训练历史曲线

> **提示**：请在此处上传训练历史曲线的截图
> 
> 示例：显示 Loss 和 Dice 随训练轮次的变化趋势

![训练历史曲线](placeholder_training_history.png)

---

## 🚀 快速开始

### 1. 安装依赖

```bash
# 安装 Python 依赖
pip install -r requirements.txt

# 安装 MATLAB Engine for Python
cd "C:\Program Files\MATLAB\R2025b\extern\engines\python"
python setup.py install
```

详细安装步骤请参考 [安装指南](Installation.md)

### 2. 运行应用

```bash
# 方式一：PyQt5 桌面应用
python main.py

# 方式二：Streamlit Web 应用
streamlit run app.py

# 方式三：FastAPI 后端服务
python server.py
```

### 3. 首次启动

**重要提示**：首次运行 `main.py` 时，需要等待 **10-15 秒** 进行 MATLAB 引擎预热，这是正常现象，请勿强制关闭程序。

---

## 📚 文档导航

- **[安装指南](Installation.md)** - 详细的安装和配置步骤
- **[架构文档](Architecture.md)** - 系统架构和设计原理
- **[故障排除](Troubleshooting.md)** - 常见问题和解决方案

---

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

---

## 📄 许可证

本项目采用 MIT 许可证。详见 [LICENSE](LICENSE) 文件。

---

<div align="center">

⭐ 如果这个项目对你有帮助，请给个 Star！

Made with ❤️ for Medical Image Segmentation

</div>

