---
title: 模拟卷A 作业与错题
course: 机器学习 Machine Learning
chapter: 模拟卷A
tags: [作业, 错题, 圈题, 模拟卷]
aliases: []
source: 模拟卷A（ML_Final_Mock_A_Paper.pdf）+ 辅导对话批改
---

# 模拟卷A 作业与错题

关联章节：[[C1.3 熵与信息增益]] · [[C2.7 过拟合与正则化]] · [[C5.1 问题设定与高斯密度]] · [[C6.3 偏斜类与精确率召回率]] · [[C9.2 模型选择与偏差方差诊断]] · [[C9.3 正则化选择与学习曲线]] · [[C10.3 核 SVM 的训练与模型选择]] · [[C13.2 神经网络的表示与前向传播]] · [[C14.2 梯度检验与训练]] · [[C16.4 条件独立与贝叶斯网络的定义]] · [[C16.5 图上的推断与从数据学表]] · [[C18.1 一门课一个学习环]] · [[机器学习期末总复习提纲]]

---

## 第 1 次模考 · Mock Examination A（2026-12-20）

> [!info] 得分与收录范围
> **预估总分：约 `82.0 / 100`** （闭卷主干稳定；失分集中在 `Laplace → L1` 重复踩坑、算术抄错分母、分子放反与解释消除基准混淆）。
> - **Section I 单选（20×2=40）** ：36.0 / 40；错题 `I.4`、`I.7`；圈题（做对） `I.8`、`I.9`。
> - **Section II 判断（20×1=20）** ：19.0 / 20；错题 `II.15`；圈题（做对） `II.5`、`II.10`、`II.13`、`II.16`、`II.17`、`II.19`、`II.20`。（另 `II.4, II.6, II.16` 字母略潦草。）
> - **Section III 计算（26）** ：18.0 / 26；`III.1`（5.5/9）、`III.2`（6.0/9）、`III.3`（6.5/8）。
> - **Section IV 诊断与设计（14）** ：9.0 / 14；`IV.1`（5.5/7）、`IV.2`（3.5/7）。
> - **蓝色笔迹（查阅资料）** ：`III.1(c)` 基尼公式备注、`III.1(d)` 增益率公式与底部说明、`III.2` CPT 表 `P(S=1)/P(B=1)` 蓝圈、`IV.2` 末尾 `Solution: use multivariate Gaussian Distribution` 。

---

### I.4 ❌ 错因：权重矩阵行列写反

A three-layer neural network takes 6 input features (plus a bias unit), has 5 units in the single hidden layer (plus a bias unit), and outputs 3 class probabilities. What are the shapes of $\Theta^{(1)}$ and $\Theta^{(2)}$, and how many total trainable weights (including biases) does the network contain?

- A. $5\times 6$ and $3\times 5$; total = 45
- B. $6\times 5$ and $5\times 3$; total = 45
- C. $5\times 7$ and $3\times 6$; total = 53
- D. $7\times 5$ and $6\times 3$; total = 53

> [!bug] 我的作答
> D

**错在哪**：权重矩阵维度规则是 **`(下一层单元数) × (当前层单元数 + 1 偏置)`** 。输入 6→隐藏 5 得 **`5×7`** ；隐藏 5→输出 3 得 **`3×6`** ；总数 $= 35 + 18 = 53$ 。

> [!success] 标准答案
> **C.** $5\times 7$ and $3\times 6$; total = 53

---

### I.7 ❌ 错因：再次混淆 Laplace 先验（L1）与 Gaussian 先验（L2）

In a Bayesian derivation of MAP estimation for linear regression, fixed-variance Gaussian observation noise is combined with a **zero-mean Laplace prior** on the weights. Which loss–regularization pair results?

- A. Squared-error loss; L2 regularization
- B. Cross-entropy loss; L2 regularization
- C. Squared-error loss; L1 regularization
- D. Hinge loss; L1 regularization

> [!bug] 我的作答
> A

**错在哪**：固定方差高斯噪声 → 平方误差损失；**零均值拉普拉斯先验 → L1 正则** （高斯先验才是 L2）。连续两张模拟卷都在这里失分，务必死记 **Gaussian → L2，Laplace → L1** 。

> [!success] 标准答案
> **C.** Squared-error loss; L1 regularization

---

### I.8 ⭕ 做对但圈出 `8.`

A tabular dataset has $m = 800$ training examples and $n = 12$ original features. If you apply a Gaussian-kernel SVM using **all training examples as landmarks**, what is the shape of the resulting kernel similarity feature matrix?

- A. $800 \times 12$
- B. $12 \times 12$
- C. $800 \times 800$
- D. $12 \times 800$

> [!success] 标准答案与圈标解析
> **C.** 全部 $m=800$ 个训练样本当作 landmark 时，每个样本要与 800 个地标计算相似度，矩阵尺寸从 $m\times n$（$800\times 12$）变为 **$m\times m$（$800\times 800$）** 。

---

### I.9 ⭕ 做对但圈出 `PCA`

Which statement about Principal Component Analysis (PCA) is correct?

- A. PCA uses class labels $y$ to maximize the separation between positive and negative clusters.
- B. PCA finds orthogonal directions of maximum feature variance, though high variance does not necessarily imply high usefulness for predicting $y$.
- C. Retaining 95% of feature variance always guarantees higher classification accuracy than using raw features.
- D. PCA eliminates the need to normalize features measured on vastly different physical units.

> [!success] 标准答案与圈标解析
> **B.** PCA 是无监督线性降维，只保留方差最大的正交方向；方差大不等于对预测标签 $y$ 最有用，且使用前仍需做特征缩放。

---

### II.5 ⭕ 做对但圈出 `5.`

Naive Bayes directly optimizes the conditional log-likelihood of $P(Y \mid X)$ without estimating class priors $P(Y)$ or class-conditional densities $P(X_j \mid Y)$.

> [!success] 标准答案与圈标解析
> **F.** 直接优化 $P(Y \mid X)$ 条件对数似然的是 **逻辑回归（判别式）** ；朴素贝叶斯是 **生成式** 模型，需要估计 $P(Y)$ 和 $P(X_j \mid Y)$ 。

---

### II.10 ⭕ 做对但圈出 `10.`

In a directed Bayesian network, a node's Markov blanket consists of its parents, its children, and its children's other parents.

> [!success] 标准答案与圈标解析
> **T.** 马尔可夫毯固定三件套：**父节点 + 子节点 + 子节点的其他父节点** 。

---

### II.13 ⭕ 做对但圈出 `13.`

In a multi-layer neural network, initializing all layer weights to exact zero causes hidden units in the same layer to compute identical activations and gradients, failing to break symmetry.

> [!success] 标准答案与圈标解析
> **T.** 全零初始化会导致同层神经元前向输出与反向梯度完全一致、无法打破对称性，必须随机初始化。

---

### II.15 ❌ 错因：高偏差时误判“加 10 倍数据最有效”

When a learning curve indicates high bias (underfitting), gathering ten times more training data from the same distribution is generally the most effective way to fix the problem.

> [!bug] 我的作答
> T

**错在哪**：高偏差（欠拟合）表现为训练误差与验证误差都高且贴得很近，**再加同分布数据几乎无效** ；应增加有效特征、提升模型容量或减小 $\lambda$ 。

> [!success] 标准答案
> **F.**

---

### II.16 ⭕ 做对但圈出 `16.`

Replacing sigmoid activations with ReLU helps mitigate the vanishing-gradient problem in deeper neural networks.

> [!success] 标准答案与圈标解析
> **T.** Sigmoid 在 $\lvert z \rvert$ 较大时导数趋近 0（饱和），深层易梯度消失；ReLU 在正区间导数恒为 1，有效缓解该问题。

---

### II.17 ⭕ 做对但圈出 `reduces`

In Gaussian anomaly detection (flagging $p(x) < \varepsilon$ as anomalous), increasing the density threshold $\varepsilon$ reduces the number of samples flagged as anomalous.

> [!success] 标准答案与圈标解析
> **F.** 判定规则是 $p(x) < \varepsilon$ ，**抬高 $\varepsilon$** 会让更多样本落入异常区域，报警数量 **增加** 而非减少。

---

### II.19 ⭕ 做对但圈出 `19.`

Because a unique sample ID carries no generalizable pattern, Information Gain automatically assigns it a score of zero at the root of an ID3 decision tree.

> [!success] 标准答案与圈标解析
> **F.** 唯一 ID 把每条样本单独分一枝，$H(S \mid \text{ID})=0$ ，ID3 的 Information Gain 反而会给它 **最大值 $H(S)$** 。

---

### II.20 ⭕ 做对但圈出 `20.`

Feature scaling accelerates gradient descent convergence when features have wildly different numerical scales, yet exact rank-based decision-tree splits are unaffected by monotonic rescaling.

> [!success] 标准答案与圈标解析
> **T.** 梯度下降的等高线受量纲拉伸影响需要缩放；决策树只看特征排序切分阈值，不受单调缩放影响。

---

### III.1 ⚠️ 扣分：抄错 `Intact` 总数（`6 → 5`）及 `(d)` 概念矛盾

Smart-Battery Quality Inspection Decision Tree (10 records: 4 `Yes`, 6 `No`; `Casing`: 6 `Intact` [1 Yes, 5 No], 4 `Dented` [3 Yes, 1 No]; `CycleBand`: 5 `Low` [1 Yes, 4 No], 5 `High` [3 Yes, 2 No]; `BatchCode`: unique ID).

> [!bug] 我的作答
> - `(b)` 把 `Intact` 写成 `1/5, 4/5` （漏了 1 条），得出 $H(S \mid \text{Casing}) = 0.7577$ 、 $IG = 0.2133$ 。
> - `(c)` 连带错误得到 `24/125 + 12/80 = 0.35` （且 `0.192 + 0.15 = 0.342` ）。
> - `(d)` （蓝字备注）写 `those that splits too much will get a low GainRatio` ，但自己算出的 `0.2923 (BatchCode) > 0.2197 (Casing)` 与此矛盾。

**错在哪**：`Intact` 共 **6** 条不是 5 条，导致 `(b)(c)(d)` 中 `Casing` 相关数值全部连带出错；另外小样本（$m=10$）上 `BatchCode` 的增益率依然高于 `Casing`，必须靠预处理直接删掉 ID 列。

> [!success] 正确结果（Python 复核）
> - **(a)** `4 Yes, 6 No`，$H(S) \approx \mathbf{0.9710}$
> - **(b)** $H(S \mid \text{Casing}) = 0.6\times 0.6500 + 0.4\times 0.8113 \approx \mathbf{0.7145}$ ，$IG(S, \text{Casing}) \approx \mathbf{0.2564}$ ；$H(S \mid \text{CycleBand}) \approx \mathbf{0.8464}$ ，$IG(S, \text{CycleBand}) \approx \mathbf{0.1245}$ $\Rightarrow$ 选 **`Casing`**
> - **(c)** $\text{Gini}_{\text{Casing}}(S) = \frac{19}{60} \approx \mathbf{0.3167}$ ；$\text{Gini}_{\text{CycleBand}}(S) = \frac{2}{5} = \mathbf{0.4000}$ $\Rightarrow$ 选 **`Casing`** （与 ID3 一致）
> - **(d)** $IG(S, \text{BatchCode}) = 0.9710$ ，$\text{SplitInfo} = 3.3219$ ，$\text{GainRatio}(\text{BatchCode}) = \mathbf{0.2923}$ ；$\text{GainRatio}(\text{Casing}) = 0.2564 / 0.9710 = \mathbf{0.2641}$ 。

---

### III.2 ⚠️ 扣分：分子代错 & 解释消除比较基准错

Offshore Wind-Turbine Fault Bayesian Network ($S, B, V, O, A$).

> [!bug] 我的步骤
> - `(c.ii)` 已正确算出 $P(B=1, V=1)=0.083$ 、 $P(V=1)=0.227$ ，但最终相除时误把 $P(B=0, V=1)=0.144$ 代进分子，算出 `0.6344` 。
> - `(d)` 正确算出 $P(B=1 \mid V=1, S=1) = 0.1496$ 并写出 `explaining away` ，但拿它和先验 `0.10` 比较得出 **`increases`** 。

**错在哪**：`(c.ii)` 分子应为 $P(B=1, V=1)=0.083$ ；`(d)` 题干是“先观测到 $V=1$ ，再观测到 $S=1$ ”，应与 **$P(B=1 \mid V=1)=0.3656$** 比较，从 `0.3656` 降到 `0.1496` ，故为 **`decreases`** 。

> [!success] 正确结果（Python 复核）
> - **(a)** $P(S,B,V,O,A) = P(S)P(B)P(V \mid S,B)P(O \mid B)P(A \mid V)$
> - **(b)** `1+1+4+2+2 = 10` ；全表 `2^5 - 1 = 31` ；减少 **`67.74%`**
> - **(c.i)** $0.2\times 0.9\times 0.6\times 0.9\times 0.9 = \mathbf{0.08748}$
> - **(c.ii)** $P(B=1 \mid V=1) = \frac{0.083}{0.227} \approx \mathbf{0.3656}$
> - **(d)** **`decreases`** （从 `0.3656` 降至 `0.1496` ），现象为 **`explaining away`** 。

---

### III.3 ⚠️ 小扣分：`(c)` 漏写指标优先级

Fraud-Detection Evaluation & Threshold Trade-off (10 transactions, 4 actual frauds).

> [!bug] 我的作答问题
> `(a)(b)` 数值全部正确；`(b)` 未引用具体数值变化（如 $\tau = 0.50 \to 0.80$ 时 $P$ 波动）；`(c)` 只写了 `lower τ` / `higher τ` ，漏写对应的指标优先级。

> [!success] 补全要点
> - **(a)** $\tau=0.60$ ：`TP=3, FP=2, FN=1, TN=4` ；`P=0.6000, R=0.7500, F1=0.6667, Acc=0.7000`
> - **(b)** $\tau=0.80$ ：`TP=2, FP=1, FN=2, TN=5` ；`P=0.6667, R=0.5000, F1=0.5714` ；引用趋势：$	au=0.50,0.60,0.70,0.80$ 时 `P = 0.6667 → 0.6000 → 0.7500 → 0.6667` （非单调），`R = 1.0000 → 0.7500 → 0.7500 → 0.5000` （单调不增）。
> - **(c)** 癌症筛查优先 **`Recall`** （低 $\tau$ ，少漏诊）；高频交易买入优先 **`Precision`** （高 $\tau$ ，少误买）。

---

### IV.1 ⚠️ 扣分：`(c)` 少写 1 条改进措施 + 拼写细节

Chart-Based Model Debugging (Regularization curve points `P`, `Q` & Learning curve of `System B`).

> [!bug] 我的作答问题
> - `(c)` 题干要求 **three** concrete actions，只写了 2 条（减小 $\lambda$ 、增加特征），漏了“换用更大容量的模型 / 增加多项式交互项”。
> - 英文细节：`high dias` → `high bias` ；`abd mor features` → `add more features` ；`more dynamic parameters` → `more flexible / larger-magnitude parameters` ；`maybe helpful` → `may be helpful` 。

> [!success] 满分参考（约 138 词）
> **(a)** In Panel (a), **Point P** ($\lambda \approx 0.003$) exhibits **high variance (overfitting)**: weak regularization allows large parameter magnitudes $\theta_j$, driving training error near zero while validation error remains high. Conversely, **Point Q** ($\lambda \approx 300$) exhibits **high bias (underfitting)**: heavy regularization shrinks $\theta_j$ excessively toward zero, making the model too simple so both training and validation errors are high. **(b)** In Panel (b), System B suffers from **high bias** because training and validation errors converge to a similarly high plateau; collecting 5× more same-distribution data will **not** substantially reduce validation error. **(c)** Three effective fixes are: (1) **adding informative features** or polynomial interactions to increase expressiveness, (2) **switching to a higher-capacity model** (e.g., kernel SVM or a deeper network), and (3) **reducing regularization strength $\lambda$** so parameters can fit the underlying signal.

---

### IV.2 ⚠️ 扣分：概念硬伤（误写 supervised 与建模异常）+ 缺公式与选阈值方法

Constrained Algorithm Selection & Five-Part Summary (Semiconductor wafer inspection, 0.3% defective, novel defects).

> [!bug] 我的作答问题
> - **概念硬伤**：误写 Anomaly Detection 是 `supervised classification algorithm` （应为 **`unsupervised`** ），且误写建模对象是 `anomalies` （应建模大量 **`normal`** 样本）。
> - 缺失 $\mu_j, \sigma_j^2$ 参数估计公式、高斯密度公式，以及“在验证集上用 **Precision/Recall/F1**（而非 accuracy）选 $\varepsilon$”。
> - 蓝字补充：`Solution: use multivariate Gaussian Distribution` （查阅资料）。
> - 英文细节：`whos` → `whose` ；`anormaly` → `anomaly` ；`assum` → `assume` ；`requires significantly on number of` → `requires a large number of` ；`a effective feature` → `an effective feature` 。

> [!success] 满分参考（约 140 词）
> **(a)** Choose **Anomaly Detection**. Only 0.3% of wafers are defective (extreme imbalance), and new defect patterns appear quarterly; supervised classification struggles with rare, shifting failure modes, whereas anomaly detection learns strictly from abundant normal wafers. **(b) Role:** An **unsupervised** density-estimation algorithm that detects rare, unseen defects. **Input:** Mostly unlabeled normal sensor vectors $x^{(i)} \in \mathbb{R}^n$ plus a small labeled CV set. **Procedure:** Estimate per-feature mean $\mu_j = \frac{1}{m}\sum x_j^{(i)}$ and variance $\sigma_j^2 = \frac{1}{m}\sum (x_j^{(i)}-\mu_j)^2$, then compute $p(x) = \prod_{j=1}^n \frac{1}{\sqrt{2\pi}\sigma_j}\exp\bigl(-\frac{(x_j-\mu_j)^2}{2\sigma_j^2}\bigr)$. **Criterion:** Flag $x$ as anomalous if $p(x) < \varepsilon$, choosing $\varepsilon$ on the **CV set** using **Precision/Recall/F1** (never accuracy). **Characteristics:** Captures novel defects effectively, but assumes feature independence; for strongly correlated sensors, use a **multivariate Gaussian** with full covariance $\Sigma$ or engineer ratio/combined features.
