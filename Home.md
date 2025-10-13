# Welcome to the llm_func_demo!
## 大模型重要信息收集:
### LLMs相关内容:
微调-langchain-激活函数-agent-大模型基础-训练集-评测-软硬件-进阶面等  
https://github.com/naginoa/LLMs_interview_notes/tree/main  

大模型金融领域公开评测集:https://github.com/TongjiFinLab/CFBenchmark/tree/main   

逐步推理模板_prompt   
TEMPLATE_SYSTEM_STEPWISE = '''
请深入分析用户给出的任务（在 `<task></task>` 中）。分析是循序渐进的，不要求一步到位，每轮对话专注一个角度进行分析，力求取得阶段性进展即可。  

每轮分析前系统会根据你的已有的分析结果从经验库中检索相关的分析经验供你参考（会放在 `<experience></experience> `中），你可以参考这些经验进行下一轮分析，或者结合当前情况探索其它分析角度。若未检索到相关经验，请独立开展分析。  

每轮分析的最后请按照以下 XML 格式对你的分析过程进行小结（放在 `<summary></summary> `中），包括分析思路、关键发现（关键结论、合理猜测、有价值的中间结果）、证据支撑。这些内容会被记录，以供你在后续分析中访问（会作为历史分析内容存放在 `<reasoning></reasoning> `中）。请确保小结内容简洁、信息丰富、重点突出。如果认为分析已经足够充分，请设置 `end_of_reasoning=True`，该属性默认为 `False`。  

`<summary end_of_reasoning=False>`  
此处为本轮分析的小结，力求在历史分析的基础上取得进展。除非需要修正，否则不必重复历史分析中已有的内容。  
`</summary>`  '''.strip()    

逐步查询模板  
TEMPLATE_QUERY_STEPWISE = '''
`<task>{task}</task>`   

`<reasoning>{reasoning}</reasoning>`   

`<experience>  ```yaml{experience}```   </experience>`   
'''.strip()   

DEFAULT_REASONING = '这是首轮分析，暂无历史分析内容。'  
DEFAULT_EXPERIENCE = '未检索到相关经验，请独立开展分析。'   

https://www.cnblogs.com/hls-code/p/15349139.html  yaml数据格式样例

TEMPLATE_SYSTEM_CONCLUSION = '''
针对用户给出的任务，根据已有的推理过程给出最终回复。回复中请详细描述推理过程，并总结推理结论。直接输出最终回复即可，无需输出其它内容。
'''.strip()     

TEMPLATE_QUERY_CONCLUSION = '''
任务如下： {task}  推理过程如下： {reasoning}  '''.strip()   

系统模板 = f'''
你的任务是为提供的任务制定一个代理工作流程，以指导代理完成这些任务。  
一些要求如下：  
- 工作流程仅提供一个主要流程（步骤数不超过{MAX_STEPS}，不包括`开始`和`结束`）。将复杂和详细的工作留给代理去实现。  
- 每个代理的功能应基于SQL语句或Python函数实现。  
- 只要代理的功能和输入输出结构严格一致，代理可以在不同步骤中重复使用。只有输入来源和接收输出的变量可以不同。否则，请为不同步骤分配不同的代理。  
- 你不需要实现每个代理，只需要为它们构建一个工作流程。  
工作流程的框架如下：  
```json{WORKFLOW_SCHEMA}```  
一个YAML格式的工作流程示例如下：
```yaml{WORKFLOW_EXAMPLE}```   
'''.strip()   

