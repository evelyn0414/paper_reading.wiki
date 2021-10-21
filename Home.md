# Welcome to the paper reading notes!

## 2021-10-14
**Postmortem memory of public figures in news and social media**

_Robert West, Jure Leskovec, and Christopher Pottsc_
* 分析了跨度五年的新闻以及Twitter数据集，跟踪两千多个公众人物去世前后一年的mention frequency（去世时短期频率会飙升，然后急剧下降，回归到之前的水平）
* 提取几个特征，通过Kmeans聚类得到了四类不同的pattern，“blip,” “silence,” “rise,” and “decline”
* 通过回归分析得到更容易得到注意的人：死前很有名，年轻的，非自然死亡的
* 长期增长最多的是艺术家，最少的是政治领导；新闻比Twitter更关心年长的人的死亡

## 2021-10-21
**Accurate Multivariate Stock Movement Prediction via Data-Axis Transformer with Multi-Level Contexts**

_Jaemin Yoo, Yejun Soun, Yong-chan Park, and U Kang_
* 提出了用于股价预测的DTML模型，加入了对股票之间动态相关性的学习。
* DTML模型由“对于每只股票的价格使用的Time-axis attention”，“将每只股票价格分别与总体市场趋势进行Context aggregation”和“用transformer进行的Data-axis attention”三个模块组成，预测股票价格上涨或者下跌。
* 在6个数据集上进行实验：
  * 获得了高于其他模型的ACC和MCC；
  * 在模拟投资中获得了更高更稳定的收益；
  * 证实了其可以对于不同股票价格的相关性进行动态学习。