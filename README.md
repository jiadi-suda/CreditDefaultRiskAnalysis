# CreditDefaultRiskAnalysis
基于 Python 的信贷违约风险分析 —— 逻辑回归与随机森林双模型对比

## 项目简介
本项目基于UCI德国信贷数据集（Statlog German Credit Data），针对客户信贷违约风险预测问题，构建逻辑回归与随机森林双模型，通过数据预处理、超参数调优、模型对比，识别违约风险核心影响因素，为金融机构信贷风控提供量化依据。

## 数据来源
- 原始数据集：UCI机器学习仓库（https://archive.ics.uci.edu/ml/datasets/Statlog+%28German+Credit+Data%29）
- 数据集规模：1000个客户样本，20个特征变量，1个目标变量（违约/未违约）
- 处理后数据：`data/processed_data.csv`（合并特征与目标变量，目标变量映射为0=未违约，1=违约）

## 运行环境
- Python版本：3.9+
- 依赖包及版本：
  - pandas==1.5.3
  - numpy==1.24.3
  - scikit-learn==1.2.2
  - matplotlib==3.7.1
  - imblearn==0.10.1
  - ucimlrepo==0.0.7（用于加载UCI数据集）
  - openpyxl==3.1.2（用于Excel导出，可选）

## 复现步骤
1. 克隆仓库到本地：
   ```bash
   git clone https://github.com/你的用户名/CreditDefaultRiskAnalysis.git
   cd CreditDefaultRiskAnalysis
