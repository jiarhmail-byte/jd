# On-device AI Role Map

## 必须会

- LLM、Embedding、RAG、向量检索的基本概念。
- 端侧推理的约束：算力、内存、延迟、功耗、包体积。
- 常见部署方案：TensorFlow Lite、ONNX Runtime、Core ML、ML Kit、MediaPipe。
- 模型量化：FP16、INT8、4-bit 的基本收益与代价。
- 隐私、离线可用、云端/端侧协同的产品取舍。

## 能讲深

- 端侧 RAG：文本切分、embedding、向量索引、召回、重排、答案生成。
- 多模态场景：OCR、语音、图片理解、轻量分类/检测。
- 推理性能分析：冷启动、模型加载、内存峰值、token latency。
- App 工程集成：模型文件管理、版本更新、降级策略、灰度发布。

## 项目证明

- 一个移动端本地知识库问答 Demo。
- 一个端侧分类/OCR/语义检索 Demo。
- 一份性能评估记录：模型大小、首响、平均延迟、内存峰值、准确率观察。

