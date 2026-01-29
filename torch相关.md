**getitem获取数据**  https://blog.csdn.net/QLeelq/article/details/121388746   

import torch  
from torch.utils.data import Dataset  


class MyDataset(Dataset):  
    def __init__(self):  
        # 创建一个5行2列的2维数据集  
        self.data = torch.tensor([[2, 5], [3, 6], [4, 7], [5, 8], [6, 9]])  
        # 5个数据的标签  
        self.label = torch.tensor([0, 1, 0, 1, 2])  

    def __getitem__(self, index):  
        # 根据索引获取data和label  
        return self.data[index], self.label[index]  

    def __len__(self):  
        return len(self.data)  


d1 = MyDataset()  
print(f'data size is : {len(d1)}')  
print(d1[1])  # 获取索引为1的data和label  
'''
 
**VGG架构卷积神经网络**  
vgg块、 加载数据块、 构建模型块、 损失函数、优化器，包括完整代码
https://blog.csdn.net/beilizhang/article/details/114832700     

