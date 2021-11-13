## 2021-11-11
### INPREM: An Interpretable and Trustworthy Predictive Model for Healthcare 
_Xianli Zhang, Buyue Qian, Shilei Cao, Yang Li, Hang Chen, Yefeng Zheng, Ian Davidson_

* 提出了用于得到具有可解释性、置信度高的健康预测模型INPREM
  * 将患者的表现与输入（访问序列）做线性映射，再用softmax函数得出预测结果和各个症状对于预测结果的影响程度
  * 生成贝叶斯神经网络，以提供结果的不确定度，让结果更加具有鲁棒性
* 用MIMIC-III的临床数据库来测试诊断预测任务的表现，INPREM的准确度比所有基线模型都要好
* 用真实EHR数据集来评估INPREM的风险预测能力，它的AUROC表现比所有基线模型都要好



