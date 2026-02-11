# 基于 TensorFlow 的 AlexNet 微调项目解析

## Project Summary
该项目是一个基于 TensorFlow 框架实现的 AlexNet 模型微调（Fine-tuning）工具库，旨在帮助开发者快速将预训练的 AlexNet 模型迁移至任意自定义数据集上。
核心架构完全复现了经典的 AlexNet 网络结构，包含 5 层卷积层（Convolutional Layers）和 3 层全连接层（Fully Connected Layers）。其中，为了兼容原始 Caffe 模型的权重结构，代码中对部分卷积层（如 conv2, conv4, conv5）实现了分组卷积（Group Convolution）。

项目的核心优势在于其灵活的微调策略。通过 `finetune.py` 脚本中的配置项，用户可以明确指定需要重新训练的层（`train_layers`，默认配置为全连接层 fc6, fc7, fc8），从而实现“冻结”特征提取层参数、仅更新分类层参数的迁移学习模式。这种策略在小样本数据集上能有效防止过拟合。

在权重加载机制上，项目通过 `alexnet.py` 中的 `load_initial_weights` 方法，智能处理 `.npy` 格式的预训练权重文件。它能够识别权重层名称，并仅加载那些**不**在跳过列表（`skip_layer`）中的层参数，确保了微调过程的正确初始化。此外，项目利用 TensorFlow 的 `Dataset` API（或早期的 `contrib.data`）构建了高效的数据输入管道，支持批量读取、打乱和预处理图片数据，便于在不同硬件配置下进行训练。

## Dataset Format
该项目要求用户准备特定的数据集索引文件来驱动训练流程。

1. **索引文件 (Text Lists)**:
   需要准备两个文本文件，通常命名为 `train.txt` 和 `val.txt`。
   文件内容格式如下（每行一条数据，以空格分隔图片路径和类别索引）：
   ```text
   /path/to/train/image1.png 0
   /path/to/train/image2.png 1
   /path/to/train/image3.png 2
   ...
   ```
   *   第一列：图片的绝对路径或相对路径。
   *   第二列：对应的整数类别标签（Class Label）。

2. **预训练权重 (.npy)**:
   必须提供预训练的 AlexNet 权重文件（如 `bvlc_alexnet.npy`）。该文件本质上是一个 Python 字典（通过 Numpy 保存），键为层名称（如 `conv1`），值为包含权重（weights）和偏置（biases）的列表或字典。代码会自动检测并加载对应层的参数。

## Validation Tag
2026-02-zzm
