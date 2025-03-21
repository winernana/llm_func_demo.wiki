# 大模型训练之路
https://wqw547243068.github.io/llm_train

**TP**:在LLM 分布式推理中最经常使用的是张量并行（TP）
**DP**:数据并行    **pp**:流水线并行  **EP**:专家并行   

LLM 大模型训练之路  

**transformer代码结构**:https://blog.csdn.net/dgvv4/article/details/125491693  
**Transformer详细解读和代码案例**:https://mlln.cn/2022/12/10/Transformer%E8%AF%A6%E7%BB%86%E8%A7%A3%E8%AF%BB%E5%92%8C%E4%BB%A3%E7%A0%81%E6%A1%88%E4%BE%8B/  

**归一化**:输入特征的尺度会影响梯度下降算法的迭代步数以及梯度更新的难度，从而影响训练的,因此，我们需要对特征进行归一化，即使得各个特征有相似的尺度。  

**Batch Normalization**: 作用,稳定训练,加速收敛;更好的尺度不变性、更平滑的优化地形、隐性的正则化效果、对参数初始化和学习率大小不太敏感;   
  
**torch.compile**:目的是提高计算速度。通常使用只需要一行代码即可完成,model = torch.compile(model);   

**静态链接库**:会在程序载入内存之前完成所有的链接操作   

**而动态链接库**:是在程序载入内存后再进行链接操作。
****
****
****
****
****
****