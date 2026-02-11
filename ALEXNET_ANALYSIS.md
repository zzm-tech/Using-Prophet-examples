# 基于 GitHub 开源项目的模型解析

### Project Summary
本项目是一个基于 TensorFlow 实现的 AlexNet 微调（Fine-tuning）框架，旨在帮助用户方便地将预训练的 AlexNet 模型迁移到任意自定义数据集上。项目核心架构复现了经典的 AlexNet 网络，包含5个卷积层和3个全连接层，并集成了局部响应归一化（LRN）与最大池化操作，特别处理了卷积层中的分组（Group Convolution）机制以还原原始论文设计。

其微调策略灵活高效：用户通过配置文件指定需要训练的层（如全连接层 `fc8`, `fc7` 等），代码会自动冻结其余层的参数。在初始化阶段，未被指定训练的层将加载预训练的 ImageNet 权重（`.npy` 格式），而指定训练的层则采用随机初始化策略。在训练过程中，优化器仅更新指定层的参数，从而实现特征提取器的复用与特定任务分类头的快速收敛。

此外，项目采用了 TensorFlow 的 `tf.data` API 构建高效的输入流水线（Input Pipeline），通过 `ImageDataGenerator` 类实现了图像的读取、预处理（如减去 ImageNet 均值、RGB 转 BGR、缩放至 227x227）及批次生成，支持在 CPU 上并行处理数据以避免阻塞 GPU 训练。代码结构清晰，分为网络定义（`alexnet.py`）、数据处理（`datagenerator.py`）和训练脚本（`finetune.py`），用户仅需准备简单的文本列表文件即可开始训练，易于扩展和维护。

### Dataset Format
该项目运行所需的数据集文件结构包含两部分：

1.  **图像列表文件 (.txt)**：
    需要准备两个文本文件，通常命名为 `train.txt` 和 `val.txt`。文件中的每一行对应一张图像，格式为“图像绝对路径 类别标签”，中间用空格分隔。类别标签为整数。
    示例：
    ```text
    /path/to/train/image1.png 0
    /path/to/train/image2.png 1
    /path/to/train/image3.png 0
    ```

2.  **预训练权重文件 (.npy)**：
    项目依赖预训练的 AlexNet 权重文件（如 `bvlc_alexnet.npy`）。该文件必须是 NumPy 的 `.npy` 格式，其内部结构为一个字典（Python Dictionary），键为层名称（如 `conv1`, `fc6` 等），值为包含权重和偏置数组的列表。

### Validation Tag
2026-02-zzm
