Welcome to the FreeAeon-ML wiki!

# 功能介绍

https://github.com/jim-xie-cn/FreeAeon-ML/blob/main/docs/markdown/index.md

````md
# 📦 机器学习工具包 使用说明

本工具包按照机器学习的典型流程设计，并提供完整的演示代码，方便快速上手。
本工具包涵盖 **数据探索 → 数据预处理 → 特征选择 → 模型训练 → 模型评估 → 可视化与扩展** 等阶段。

---

## 🔍 1. 数据探索与统计分析

### 功能：
* 正态性检验(是否为高斯分布)    
* 正态拟合(拟合为正态分布）
* 检查两个分布是否相同
* 平稳性检查
* 格兰特因果检验
* 数据拟合(线性拟合、多项式拟合以及指数拟合)
* 计算常见统计量 

### 演示代码：
```bash
python tests/demo_DataEDA.py
````

---

## 🧹 2. 数据预处理

### 功能：
* 数据转换(正态转换，分布转换，缩放转换)
* 数据标准化(归一化，标准化)
* 异常值处理(z-score过滤)
* 分箱处理(等频/等宽分箱)

### 演示代码：

```bash
python tests/demo_DataPreprocess.py
```

---

## 📑 3. 特征选择

### 功能：

* 信息图谱
* 方差分析
* PCA 降维
* t-SNE降维
* Granger检验

### 演示代码：

```bash
python tests/demo_FeatureSelect.py
```

---

## 🧠 4. 模型训练
* 模型训练与保存
* 模型加载与复用

### 📌 分类模型

支持：

* DT（决策树）
* RF（随机森林）
* SVM（支持向量机）
* ANN（人工神经网络）
* GLM（广义线性模型）
* Naive Bayes（朴素贝叶斯）
* GBM（梯度提升机）
* XGBoosting

### 演示代码：

```bash
python tests/demo_ModelClassify.py
```

---

### 📌 回归模型

支持：

* RF
* ANN
* GLM
* GBM
* XGBoosting

### 演示代码：

```bash
python tests/demo_ModelRegression.py
```

---

### 📌 聚类模型

支持：

* GaussianMixture
* KMeans
* AffinityPropagation
* AgglomerativeClustering
* Birch
* MeanShift
* OPTICS

### 演示代码：

```bash
python tests/demo_ModelCluster.py
```

---

### 📌 时间序列模型

支持：

* ARIMA 分解与预测

### 演示代码：

```bash
python tests/demo_ModelSeries.py
```

---

## 📈 5. 模型评估

### 功能：

* 自动输出评估指标
* 特征重要性排序
* ROC 等曲线绘制

### 演示代码：

```bash
python tests/demo_Evaluation.py
```

---

## 🧬 6. 样本均衡与增强

### 功能：

* SMOTE 平衡采样
* 经典采样
* 自动切分
* 
### 演示代码：

```bash
python tests/demo_Sample.py
```

---

## 📊 7. 可视化

### 功能：

* 热力图
* 等高线图
* 桑基图
* 序列图

### 演示代码：

```bash
python tests/demo_Visualize.py
```

---

## ⚙️ 8. H2O 引擎集成

### 功能：

* GPU 加速
* 分布式计算
* 多客户端并发支持

---

## 📌 使用建议

按照机器学习流程依次运行演示脚本，可快速理解每个模块的功能与用法。

```
```