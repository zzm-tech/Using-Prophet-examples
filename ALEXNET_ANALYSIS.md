# Project Summary

该项目是一个基于 TensorFlow 1.x 的 AlexNet 微调实现，核心思想是利用预训练的 BVLC AlexNet 权重（以 .npy 格式提供）在自定义数据集上进行迁移学习。模型结构严格遵循原始 AlexNet：包含 5 个卷积层（其中 conv2、conv4、conv5 采用分组卷积以适配早期两路 GPU 设计），LRN 局部响应归一化，最大池化，以及 3 个全连接层（fc6、fc7、fc8）。代码通过 alexnet.py 构建计算图：输入为 [N, 227, 227, 3] 的 BGR 图像，先经 conv→lrn→pool 堆叠提取特征，随后 flatten 接 fc6/Dropout→fc7/Dropout→fc8 输出未缩放的 logits。微调策略在 finetune.py 中体现：仅训练指定层（默认 ['fc8', 'fc7', 'fc6']）的可训练变量，其他层虽然变量本身是可训练的，但通过 var_list 过滤不会被优化器更新（不参与微调）；优化器使用梯度下降（SGD），损失为 softmax 交叉熵，并带有 TensorBoard 直方图与标量摘要。权重加载机制通过 AlexNet.load_initial_weights(sess) 完成，直接从 bvlc_alexnet.npy 读入一个字典（np.load(...).item()），遍历各层名，在对应 variable_scope 下将名为 'weights' 和 'biases' 的变量赋值；其中 .npy 内每个层保存为列表，代码依据数组维度区分权重（多维）与偏置（一维）。数据输入管线使用 tf.contrib.data.Dataset 与可重初始化迭代器，训练与验证分别初始化不同数据集；图像预处理包含 resize 到 227×227、按 ImageNet 均值中心化、RGB→BGR 通道翻转。整体架构清晰、可复用，适用于小样本分类的迁移学习场景；通过选择性解冻高层，全网络特征保持稳健，收敛更快且过拟合风险较低。在训练循环中，按 epoch 迭代，定期写入 summary，按验证集评估准确率并保存 checkpoint。该实现强调轻量与可读性，利于教学与快速实验。

---

# Dataset Format

数据集以两个文本清单文件提供：train.txt 与 val.txt。每个文件按行组织样本，行格式为：

/path/to/image_0001.png <空格> <整数类别ID>

例如：

/home/user/data/cats/cat001.png 0
/home/user/data/dogs/dog101.png 1

解析逻辑在 datagenerator.py 的 ImageDataGenerator._read_txt_file 中实现：逐行 split(' ')，第一个字段作为图像绝对或相对路径，第二个字段转换为 int 作为类别标签。在 _parse_function_train/_parse_function_inference 中：
- 读取 PNG（tf.image.decode_png，channels=3），随后 resize 到 [227, 227]。
- 减去 IMAGENET_MEAN = [123.68, 116.779, 103.939] 做零中心化。
- 执行通道翻转得到 BGR 排列（img[:, :, ::-1]），符合 AlexNet 预处理约定。
- 标签经 tf.one_hot(label, num_classes) 转为 one-hot。

生成的 Dataset 会 batch(batch_size)，训练模式可选 shuffle(buffer_size)，并通过 Iterator.from_structure 创建 next_batch 以供会话中 sess.run 提取。由此，代码运行所需的最小数据结构即：
- 一个 train.txt，包含若干 "图像路径 空格 类别ID" 的行。
- 一个 val.txt，格式相同用于验证。
- 图像文件实际存在并可被 tf.read_file 访问，推荐 PNG（代码当前使用 decode_png）。

---

# Validation Tag

2026-02-zzm
