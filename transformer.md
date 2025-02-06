
Embedding词嵌入向量
词转化为向量就叫Embedding

Position Encoding位置编码:位置编码是一个固定的向量,表示单词在句子中的位置  
句子的向量表示:位置向量+(加权)词嵌入向量   
位置向量的值可以用余弦函数计算得到,用角度表示顺序。   
![image](https://github.com/user-attachments/assets/48e51ba1-e812-4440-984c-aaecdbf4e092)
![image](https://github.com/user-attachments/assets/9da537fa-a07a-44ec-8071-9e0ba8cc70ad)

### 句子的关联性,使用Attention注意力-用score得分表答句子中各个单词的关联性   
*KV-cache*:把每个词的k和v矩阵计算结果存在显存(GPU Memory)中,就叫KV-cache。  

一般大模型参数为float16，16位的浮点数。*模型量化是指用较低的精度（比如8位整数）来存储模型参数*  
矩阵中某个数值 102.7999  --> 102,量化后模型的存储需求变小,推理精度会有一定的下降。     
浮点数越长，需要的算力越大；反之，需要的算力就少。  


