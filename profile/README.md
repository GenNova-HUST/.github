# GenNova

[华中科技大学计算机科学与技术学院张书豪课题组](https://me.sage.org.ai/team.html#research-group)自主研发了 **GenNova**，一款面向昇腾处理器的大模型推理引擎。课题组依托[集群与网格计算湖北省重点实验室（CGCL）](https://grid.hust.edu.cn/sysgk/zzjg.htm)，研究大模型推理系统中的并发调度、显存管理与推理延迟。

The **Shuhao Zhang Research Group** at Huazhong University of Science and Technology (HUST, CGCL) in Wuhan, China develops GenNova, an LLM inference engine for Ascend processors. Our work spans request scheduling, memory management and inference serving.

[GenNova 官网](https://gennova.sage.org.ai/) · [研究成果](https://gennova.sage.org.ai/research) · [张书豪教授](https://me.sage.org.ai/) · [IntelliStream](https://lab.sage.org.ai/#hust)

## 课题组的大模型推理系统研究

[课题组专题主页](https://me.sage.org.ai/llm-inference/) · [LLM inference systems at HUST](https://me.sage.org.ai/llm-inference/en/)

- [BidKV](https://me.sage.org.ai/team.html#bidkv) · [SC 2026](https://sc26.conference-program.com/presentation/?id=pap1108&sess=sess210) — KV 缓存紧张时，比较暂停不同请求能释放的缓存和恢复代价，选择暂停哪个请求。[论文代码](https://github.com/CGCL-codes/BidKV)
- [LatchMoE](https://me.sage.org.ai/team.html#latchmoe) · MoE expert offloading — 显存容不下全部专家权重时，根据推理时的路由选择调入所需的专家，减少不必要的权重搬运。

课题组还与开源社区共同维护 [vLLM-HUST](https://github.com/vLLM-HUST)，开展 vLLM 的昇腾适配、插件开发与性能评测。
