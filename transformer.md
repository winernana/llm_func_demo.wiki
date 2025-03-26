
Embedding词嵌入向量
词转化为向量就叫Embedding

Position Encoding位置编码:位置编码是一个固定的向量,表示单词在句子中的位置  
句子的向量表示:位置向量+(加权)词嵌入向量   
位置向量的值可以用余弦函数计算得到,用角度表示顺序。   
![image](https://github.com/user-attachments/assets/48e51ba1-e812-4440-984c-aaecdbf4e092)
![image](https://github.com/user-attachments/assets/9da537fa-a07a-44ec-8071-9e0ba8cc70ad)


### 句子的关联性,使用Attention注意力-用score得分表答句子中各个单词的关联性   
*KV-cache*:把每个词的k和v矩阵计算结果存在显存(GPU Memory)中,就叫KV-cache。  


**残差网络**：神经网络层数过多，做训练，要做梯度的反向链式求导会存在梯度爆炸的问题，在此之前深度神经网络一般都不会很深，基于残差网络链接神经网络的层数可以不断的加深，可以避免梯度爆炸带来的影响。

一般大模型参数为float16，16位的浮点数。*模型量化是指用较低的精度（比如8位整数）来存储模型参数*  
矩阵中某个数值 102.7999  --> 102,量化后模型的存储需求变小,推理精度会有一定的下降。     
浮点数越长，需要的算力越大；反之，需要的算力就少。  

multi-head attention多头注意力机制:其主要就是将一个多维的矩阵(n*d)拆分为多个head1:(n*d/2)和head2:(n*d/2),拆分后2个head可以并行计算,计算完成后拼接合并mutl-head=(head1+head2)  

把一台服务器上prefill阶段产生的kv-cache传给另一台服务器的decode阶段使用,是当前网络创新的主要发力点,比如流式输出.  

transformer运作可视化界面:   https://poloclub.github.io/transformer-explainer/   
三维可视化llm推理过程:   https://bbycroft.net/llm   

大模型系统学习课程:刘知远 [清华NLP]刘知远团队大模型公开课全网首发|带你从入门到实践
大模型系统学习课程:吴恩达, llm cookbook

模型蒸馏是一种知识迁移技术，其核心在于将一个大规模、预训练的教师模型（Teacher Model）所蕴含的知识传递给一个规模较小的学生模型（Student Model）  


