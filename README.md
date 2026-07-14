# 电商客户价值分层 — RFM 模型 + KMeans 聚类

使用经典 RFM 模型 + KMeans 聚类，将 1,400 名电商客户自动分为 4 个价值层级，指导精准营销策略。

## 项目简介
- 模拟 10,000+ 条电商交易数据
- 计算 R（最近购买天数）、F（购买频率）、M（累计消费金额）三维指标
- KMeans 聚类将客户分为核心客户、潜力客户、普通客户、流失客户 4 类
- 各类型客户针对性营销策略

## 技术栈
`Python` `Pandas` `Scikit-learn` `StandardScaler` `KMeans` `Matplotlib` `Seaborn`

## 核心发现
| 客户类型 | 占比 | 策略 |
|------|------|------|
| 核心客户 | 5% | VIP 权益，新品优先 |
| 潜力客户 | 22% | 满减券拉升客单价 |
| 普通客户 | 46% | 小额优惠券维持 |
| 流失客户 | 28% | 大额召回券激活 |

## 运行方式
```bash
pip install pandas numpy scikit-learn matplotlib seaborn
jupyter notebook rfm_customer_analysis.ipynb
```
