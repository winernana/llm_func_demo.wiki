linux free详解
![image](https://github.com/user-attachments/assets/ebae629f-3742-4b5b-984d-a1abbc1dff9e)

zero-shot:直接给出任务等待模型返回结果<br>
few-shot: 再给出任务时同时会给模型一些样例对任务进行阐释,帮助模型明确用户意图<br>
finetuning扮演的角色:<br>
1. 拿到数据后,想要用预训练模型处理的时候,会首先将最后一层全连接层打开,其余层冻结(transfer learning),看预训练模型在新数据上的效果怎么样，先摸个底，如果效果可以，就考虑打开更多的层，进行fine tuning;<br>
2. 如果新的数据集和预训练数据集差别很大，一方面考虑从头训练，另一方面考虑打开更多的层，或干脆用预训练模型的参数作为初始值，对模型进行完整的训练<br>

