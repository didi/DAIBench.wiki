# DAIBench

`DAIBench` 是一套面向多云异构环境的 `AI` 性能评测集，为 `AI` 平台和服务提供快速、直观、有效、可信的评测结果，为服务器选型、业务模型设计与迭代、全链路压测、软件性能优化等不同项目实施阶段提供可靠的数据支持和设计参考。

## 支持测试
针对各层次，目前 `DAIBench` 已支持以下测试：

- 硬件层： 单/双精度计算吞吐（`cudaSamples/batchCUBLAS`），`GPU PCIE`吞吐（`cudaSamples/bandwidthTest`）
- 框架/算子层（基于DeepBench）：`GEMM`、`RNN`、`GRU`、`LSTM`
- 模型层（基于 `MLPerf`）：图像分类、物体识别、自然语言处理等。

部分模型测试参数如下图所示，后续将会持续更新。
|应用|模型|数据集|指标|
|:-:|:-:|:-:|:-:|
|图像分类	|Resnet-50 v1.5|ImageNet|75.90% classification|
|物体识别	|Mask R-CNN|COCO|0.377 Box min AP  0.339 Mask min AP|
|物体识别	|SSD|COCO|23.0% mAP|
|机器翻译	|Transformer|WMT	|25.00 BLEU|

## 开源信息
项目地址：<https://github.com/didi/DAIBench>