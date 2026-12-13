---
layout: default
title: COMP47460 · Machine Learning 期末速成复习
permalink: /notes/
---

> [→ 打开交互复习版](../)

# COMP47460 · Machine Learning 期末速成复习

UCD · 2026–27　／　11 站　／　165 道英文单选练习　／　23 类计算　／　1 组 Review 样题

## 先看考试规则

本次按 2026–27 Review PDF 第 5–6 页复习。120 分钟，Q1 必答 40 分，8 个短答各 5 分。Q2、Q3、Q4 各 30 分，各有三部分，选两题。三道都答取较高两道。各小问细分未公布。带非编程科学计算器，计算必须展示过程。01 Introduction 第 11–12 页列期末占课程总评 70%。

材料没有确切开考时间及你的可用天数。先按每天约 4 小时、共 3 天倒排。入场先用 5 分钟扫题和选题，Q1 用 44 分钟，两道大题各 33 分钟，最后 5 分钟核对题号、单位和分母。先选能写出所有分问步骤的两道，别把时间都给一道难题。

范围包括所有理论和 Tutorial 内容，明确排除 Weka 操作。Review 第 3 页简表漏列 Neural Networks，第 6 页与样题明确包含它。Summary 概览未单列 Evaluation，但 Review 和 Tutorial 都有。两章均保留。讲义内部偶有 COMP47490 等旧代码，本次依据 COMP47460 的说明。

章节选择题全是自编单选练习，用来检测英文辨认和概念混淆。正式卷没有在说明中列出选择题。每组做完请关掉答案，用英文写两三句理由，再做一遍纸笔题。每章 15 题，建议自测至少 12 题能讲清原因。这是训练目标，并非评分标准。

## 复习投入怎么分

| 优先级 | 范围 | 依据 |
| --- | --- | --- |
| 必掌握 | 第 1–7、10–11 站的核心步骤 | Q1 覆盖全课。仅见样卷的 Q2 是回归、评估、近邻，Q3 是树、误差、连接，Q4 是贝叶斯、质心、网络。题序不保证沿用。 |
| 能提分 | 第 8–9 站及 C02、C03、C09–14、C18–23 | 先学 Q1(f,h,j) 的短答，再处理 Tutorial 手算和讲义公式的变化问法。 |
| 可少花时间 | 工具操作、应用故事、额外推导 | Weka 菜单与实验截图明确排除。Big Ideas 的历史案例、完整特征方程推导排后，但要懂学习范式和 PCA 方向。 |

## 三天倒排

| 日期 | 内容 | 动作 | 过关标准 |
| --- | --- | --- | --- |
| 第 1 天 | 01–05 · 基础、评估、近邻、树、贝叶斯 | 80 分学概念（第 1–5 站的要点、重点概念和公式），60 分做五组选择题。75 分手写 C01、C04、C05、C06、C07，对照 Evaluation、kNN、决策树、朴素贝叶斯四套 Tutorial。25 分闭卷答 Q1(a,c,d,i)、Q2(b,c)、Q4(a)。 | 能换正类重算，解释平票，独立列出四列 IG 并选根，从原表写出全部条件概率并说明零概率的影响。 |
| 第 2 天 | 06–08 · 回归、网络、集成 | 80 分读讲义（回归一站留 40 分），45 分做三组选择题。90 分练 C08–C13，对照 Regression Tutorial 和补充自测 S1–S3。25 分写 Q1(b,f,g)、Q2(a)、Q4(c)。 | 能手算 OLS、R² 和斜率 t 检验并写结论，写一轮同步梯度更新、一次前向传播和交叉熵，讲清 bagging、random subspace、boosting 的区别。 |
| 第 3 天 | 09–11 · 降维、两章聚类及整卷 | 55 分学三章，45 分做三组题，20 分练 C15–C18（对照 Clustering Tutorial）。用 120 分钟模拟，Q1(a–h) 作八问，Q2–Q4 选二，按今年时间分配。 | 不翻资料算质心、更新矩阵，分清三个 linkage。结束后口述 Q1(i,j)，只回看写不出的步骤。 |

**只剩一天**　先读末页速查，做 C01、C06、C07、C08、C15，然后遮住解析复述 Q1 全部短答。选两道有把握的大题手写。**有五天**　把第 1 天拆为 01–03 和 04–05 两天，第 2 天拆为 06 单独一天和 07–08 一天，最后一天保持不变。

## 资料边界与题号

只找到 Review 内一组完整编号的样题，没有可独立核验的历年正式卷或评分细则。第 2 页称 Autumn 2024，第 4 页展示 2024/25 考卷封面，内嵌题页却可见 UCD 2018/19 SAMPLE 及旧课号。按一组混合来源样题处理，年份归属未定，不能据此推断高频或把它拆成两年。样卷 Q1 有 10 问各 2 分，共 20 分，Q2–Q4 每题 15 分、每部分 5 分。以今年 40+30+30 的结构备考。下文保留原题号，英文题意精简转述，数据按原表录入。除 Q1(i) 标注推导外，答案要点据教师 Review 讲解整理，算式独立复算，英文模板为自拟，均非正式评分标准。

页码按 PDF 阅读器从 1 起数，动画重复页也计入。正文对应目录内 14 份讲义（含 Big Ideas、Review 和 Module Summary）、9 份 Tutorial 题单及 5 份 Solutions，含 Notes 里的 Evaluation 解答。01 与 20 合为第 1 站，两份 08、两份 10 按主题区分。未见独立往届卷或具体开考日期。个人笔记、作业报告和软件操作不作为考试说明。

## 使用索引

| 站 | 主题 | 日 | 优先级 | 计算编号 |
| --- | --- | --- | --- | --- |
| 1 | Learning from data | 1 | 必掌握 | 概念题 |
| 2 | Evaluation in ML | 1 | 必掌握 | C01、C02、C03、C22 |
| 3 | k-Nearest Neighbours | 1 | 必掌握 | C04、C05、C19 |
| 4 | Decision Trees | 1 | 必掌握 | C06 |
| 5 | Naïve Bayes | 2 | 必掌握 | C07 |
| 6 | Regression & Gradient Descent | 2 | 必掌握 | C08、C09、C10、C11 |
| 7 | Neural Networks | 2 | 必掌握 | C12 |
| 8 | Ensembles | 2 | 能提分 | C13、C21 |
| 9 | Dimension Reduction | 3 | 能提分 | C14 |
| 10 | Clustering I · k-Means | 3 | 必掌握 | C15、C20、C23 |
| 11 | Clustering II · Validation | 3 | 必掌握 | C16、C17、C18 |

# 第一部分　从零开始

## 第 1 站　读懂机器学习 · Learning from data

**必掌握　/　第 1 天**　Q1(d) 与 Q3(b) 都需要这些底层概念。先用十几分钟学会读表。

01 Introduction pp.13–14、42–47、52–66 · 20 Big Ideas pp.5–9、15–24 · Evaluation p.24

**认题**　看到 predict、label、unseen、compare 时，先圈出要预测的目标，再看训练时有没有对应答案。

> 给了历史答案 → 类别用分类 / 数值用回归 → 留出新样本检验泛化

想象你在教电脑估算都柏林房租。表里一行是一套房 example，面积、距校园多远是 features，已知的月租是 target。模型拿许多行找规律，再替一套新房猜月租。把目标换成「会不会在一周内租出去」，同样的房子就变成另一种任务。

先遮住最后一列。训练时有标准答案叫 supervised learning。答案是类别就做 classification，是连续数值就做 regression。没有答案、只想把相似的房子放一起就是 unsupervised learning 里的 clustering。邮编写成数字依然是类别，不能因为能相减就认为差值有意义。

读公式时，xᵢ 是第 i 行特征，yᵢ 是真值，ŷᵢ 是预测，帽子表示估计。Σ 就是逐项加，Π 是逐项乘，argmax 要写出赢的那个类别。N 行 D 列特征构成 N×D 输入矩阵，目标列另放。D 是坐标轴的条数。

模型能画什么形状叫 representation，拿什么扣分叫 evaluation，如何把扣分降下来叫 optimisation。像考试前先定可用题型、再定评分细则、最后反复改答案。eager 学习先拟合规则，lazy 学习存旧例，到提问时才比较。

训练和新题都差，可能 underfitting，规则太粗。训练近乎全对，新题很差，留意 overfitting，连训练噪声都背了。前者可试更灵活模型，后者可剪枝、减少无用特征、补训练数据。只看训练分无法诊断泛化。

补读 Big Ideas 时抓信号从哪来。reinforcement learning 用行动后的奖励学策略，self-supervised learning 遮住已有信息再预测，generative AI 学数据规律用来生成新样本。历史案例优先级低。

**答题顺序**　写出任务、训练信号、输出类型和一个具体例子。比较两种方法时，用训练成本和预测成本两条共同标准。

**易丢分**　把分类器输出的概率当作回归任务，或者把训练集正确率直接叫作泛化能力。

### 术语对照

| English | 中文 |
| --- | --- |
| example | 样本，一行 |
| feature | 描述列 |
| class label | 类别答案 |
| supervised learning | 监督学习 |
| unsupervised learning | 无监督学习 |
| classification | 分类 |
| regression | 回归 |
| generalise | 推广到未见样本 |
| representation | 表示方式 |
| optimisation | 优化 |
| reinforcement learning | 强化学习 |
| self-supervised learning | 自监督学习 |

**例题 01｜预估一辆二手车的售价、判断它是否售出、给车辆自动分组，分别是哪类任务？**　解析见第四部分。

## 第 2 站　评估与混淆矩阵 · Evaluation in ML

**必掌握　/　第 1 天**　样卷 Q1(a)、Q2(b)、Q3(b)。矩阵、实验设计和简答可一起拿下。

08 Evaluation pp.3–5、10–31 · Evaluation Tutorial Q1–3

**认题**　题干的 of those predicted 指预测列，of all actual 指真实行。robust estimate 多半在问为什么做交叉验证。

> 圈正类 → 标实际与预测 → 填 TP FP FN TN → 分母跟着问题走

垃圾邮件拦截器说「这是垃圾邮件」。Precision 问被拦下的信里有多少真的该拦，Recall 问所有垃圾邮件里拦到了多少。前者看机器挑出来的一堆，后者看事实上的一堆。先把 spam 圈为正类 positive。

画个十字，行写 actual，列写 predicted。TP 真阳性是拦对了，FP 假阳性是好邮件被误拦，FN 假阴性是垃圾邮件漏过，TN 真阴性是好邮件放行。问另一个类时，把正负互换，TP↔TN，FP↔FN。看清题头，有的题会转置。

Precision=TP/(TP+FP)，Recall=TPR=TP/(TP+FN)，F1=2TP/(2TP+FP+FN)，Accuracy=(TP+TN)/N。F1 是调和平均，任一项很低都会拖下去。分母为零写未定义，除非题目另有规定。

Specificity=TNR=TN/(TN+FP)，FPR=1−TNR。BAR=(TPR+TNR)/2，BER=1−BAR。多数类压倒性多时，一律猜多数的 Accuracy 也会很高。BAR 让两类各有同样发言权。若从每封邮件的预测表开始，逐行给四格加一，再用同一公式。

ROC 像调拦截器灵敏度。阈值越低，报正的集合越大，TPR 和 FPR 都不会降低。横轴 FPR，纵轴 TPR，理想在左上。AUC 看整条曲线下的面积，交叉时还要看你能接受哪段误报率。假设检验里 Type I 是错拒真的 H₀，Type II 是没能拒绝假的 H₀。

Hold-out 一次划分可能碰上特别难的一组。k-fold 分成 k 份，每轮拿一份测试、其余训练，每行恰好测试一次，再平均。Leave-one-out 就是每次只留一行，要训练 N 次。调超参数用 validation，最后的 test 只作独立评估。每折内单独拟合归一化和选特征步骤，避免偷看。

**答题顺序**　先写正类和轴方向，再列四格、分母、代数和结论。解释误判代价时写清谁被错判成谁以及后果。

**易丢分**　把 FP/(TP+FP) 当 FPR，或拿测试集挑最佳参数。大小不同的折，逐折平均与把所有预测合并统计可能不同。

### 术语对照

| English | 中文 |
| --- | --- |
| confusion matrix | 混淆矩阵 |
| Precision | 查准率 |
| Recall | 查全率 |
| Sensitivity | 灵敏度，即 TPR |
| Specificity | 特异度，即 TNR |
| F1-measure | 精确率和召回率的调和平均 |
| Balanced Accuracy | 平衡准确率 |
| ROC Curve | 不同阈值的真假阳性率曲线 |
| AUC | 曲线下面积 |
| hold-out | 留出法 |
| cross validation | 交叉验证 |
| overfitting | 过拟合 |
| underfitting | 欠拟合 |

**例题 02｜样卷 Q2(b) 的 A 为什么 Precision 高于 Recall？**　解析见第四部分。

## 第 3 站　找最近的邻居 · k-Nearest Neighbours

**必掌握　/　第 1 天**　样卷 Q2(c) 要你解释选 k 和权重。Tutorial 有四种距离题，后面聚类还要用。

02 kNN pp.7–10、17–37、42–68 · 03 Tutorial Q1–4

**认题**　看到 query、labelled examples、weighted vote、range，圈 k 和距离规则。

> 统一尺度 → 逐行算距离 → 从小到大取 k 行 → 按类别合票

给陌生房子估类别，你可以找最相似的旧房子投票。k 是请来投票的邻居个数。kNN 属于 lazy learner，平时存例子，预测时才花时间算距离。标签藏好，只拿描述特征比较。

每一列先定尺子。连续量用绝对差。类别 nominal 用 overlap，同类记 0、不同记 1。有序 ordinal 先排等级再算差，Tutorial 解答把等级差除以等级总数。全是类别列时，把不相同的列数加起来叫 Hamming distance。把各列局部距离加起来是一种 heterogeneous distance。别把国家编号当长度。

Min-max normalisation 是把不同长度的尺子缩到相同范围。z=(x−min)/(max−min)。用题给范围或训练集范围，测试点可能超出 [0,1]。常量列分母为零，对训练内区分没用，可去掉。全数值且同尺度时常用 Euclidean distance，差值逐列平方，加起来后只开一次根号。

算完全体距离再升序，只留前 k 个。普通票每人一票，加权票各得 1/d，按类求和。d=0 的精确匹配单独处理。票数平局先写 tie 再声明规则，如比较同票类的距离总和。奇数 k 只能避免二分类普通票的数量平局。

k 很小，最近一条错标就能带偏。k 越大越平滑，接近样本数会偏向大类。用同一批验证折比较候选 k，按目标指标选，再评估独立测试集。

**答题顺序**　列每一列局部差、总距离、名次、票重、各类总票，最后写 predicted class。

**易丢分**　直接按表格顺序取前 k 行，或以距离本身作权重，让最远的人说了算。

### 术语对照

| English | 中文 |
| --- | --- |
| lazy learning | 惰性学习 |
| eager learning | 提前拟合 |
| query example | 待预测样本 |
| overlap | 类别相同与否 |
| Hamming distance | 不同属性的数量 |
| ordinal | 有顺序的类别 |
| Euclidean distance | 欧氏距离 |
| Min-max normalisation | 极差归一化 |
| majority voting | 多数投票 |
| weighted kNN | 加权近邻 |
| noise | 噪声 |

**例题 03｜03 Tutorial Q3，为什么四人投票打平，加权后却能分出胜负？**　解析见第四部分。

## 第 4 站　决策树与信息增益 · Decision Trees

**必掌握　/　第 1 天**　样卷 Q1(i)、Q3(a)。学会这一张表，也能读懂 Filter。

04 Decision Trees pp.8–24 · 05 Tutorial Q1–2

**认题**　看到 best root、purity、split、highest gain，要把每个候选属性都算一遍。

> 数父节点标签 → 按某列分组 → 加权子熵 → 比较增益 → 对子树重复

想玩「猜酒店会不会被预订」。第一问选星级还是泳池？谁能把 yes 和 no 分得更开，就先问谁。树根 root 是第一问，分支是某个取值，叶子 leaf 是最后结论。训练时先长树，所以是 eager。

Entropy 衡量标签有多混。先数各类占比 p，再算 H(S)=−Σ p log₂p，0 项记 0。二分类一边倒时不用猜，熵为 0，对半开时最难猜，熵为 1 bit。多分类最大值 log₂(类别数)。计算器没有 log₂ 就用 ln(p)/ln(2)。

试一个属性时，把数据按属性值分堆。堆内重新数标签比例算 H，堆外乘这一堆占父节点的比例。条件熵是各项之和。IG=父熵−条件熵。父熵相同时，条件熵最小就等价于 IG 最大。这里衡量的是切完以后标签的混乱程度。

ID3 选 IG 最大者，进每条分支重复，只用当前分支的行。全同类就停。没特征却有冲突时取叶内多数，平票声明处理办法。预测时沿树走，无需重算 IG。

每条记录独有的 ID 会把训练集切成一人一堆，表面上非常纯，却帮不了陌生人。IG 偏爱多取值属性。C4.5 可处理连续属性、缺失值并剪枝 pruning，降低记住噪声的风险。J48 是实现名。

**答题顺序**　表头写属性值、分类计数、子熵、比例、加权熵。每个属性小计后用父熵减，圈出最大项。

**易丢分**　直接平均各堆熵，或计算属性本身的熵。Name 和 ID 通常只是行标识，按题意排除。

### 术语对照

| English | 中文 |
| --- | --- |
| root node | 根节点 |
| leaf node | 叶节点 |
| node purity | 节点纯度 |
| Entropy | 熵 |
| Information Gain (IG) | 信息增益 |
| ID3 | 按信息增益递归建树 |
| inconsistent data | 同特征不同标签 |
| pruning | 剪枝 |
| C4.5 | 改进的决策树算法 |

**例题 04｜样卷 Q3(a)，Pool=N 的组对条件熵贡献多少？**　解析见第四部分。

## 第 5 站　从计数到概率 · Naïve Bayes

**必掌握　/　第 1 天**　样卷 Q1(c)、Q4(a)。完整列联表与最后分类都要会写。

06 Naive Bayes pp.6–19 · 07 Tutorial Q1–3

**认题**　看到 contingency table、given class、likelihood、estimate probability 时，先把竖线右侧的条件圈起来。

> 按类分表 → 填先验和类内比例 → 每类连乘 → 除以总分

猜一台笔记本会不会被买。什么规格都不知道时，先看过去有多少台被买，这叫 prior。现在知道它的硬盘类型，要问「被买的那批里，多少用了这种硬盘」，这个方向叫 likelihood。看完证据后问「这种机器被买的概率」才是 posterior。

竖线读成「已知」。P(c∣x)=P(x∣c)P(c)/P(x)。分母对所有类别相同，只比大小可以略。Naïve 的假设是给定类别之后，各特征联合概率能拆成乘积，不要求整张表里的特征互不相关。相关线索可能被重复计入。

先按类拆表。P(c)=该类行数/N，P(属性=v∣c)=该类中匹配行数/该类行数。每列属性的所有可能值在同一类下合计应为 1。给新样本逐类算 score(c)=P(c)×ΠⱼP(xⱼ∣c)，先验只乘一次。最后每类分数除以所有类分数之和。

乘积里有 0，整类就归零。所有类都是 0 时不能归一化。课上原始计数题按未平滑来做，题面要求平滑才按指定规则调整。连续数值可分箱 discretise 或按类估计正态分布均值和标准差，用密度比较。

文本版里先验分母数文档，词概率分母数该类所有词出现的位置。按文档词序把词概率乘进去，重复词会重复计入，词表外词按课件忽略。词语常结伴出现，独立假设虽不完全成立仍可能分类良好。

**答题顺序**　先验一行，每个属性值一行，每类一列。写完两行连乘，再归一化，报类别和概率。

**易丢分**　误用全体作条件概率分母，或者直接把尚未归一化的分数写成最终概率。

### 术语对照

| English | 中文 |
| --- | --- |
| prior probability | 先验概率 |
| conditional probability | 条件概率 |
| likelihood | 似然 |
| posterior probability | 后验概率 |
| contingency table | 列联表 |
| conditional independence | 条件独立 |
| discretise | 离散化 |
| Vocabulary | 词表 |

**例题 05｜样卷 Q4(a)，计算 P(HDD∣Yes) 该看哪些行？**　解析见第四部分。

## 第 6 站　回归与梯度下降 · Regression & Gradient Descent

**必掌握　/　第 2 天**　样卷 Q2(a) 覆盖截距、误差分解和 R²。Tutorial Q1 再要求手算拟合、相关和检验。

14 Regression pp.8–24、29、33–42 · 07 Regression Tutorial Q1–3

**认题**　给均值和斜率就先算截距；给散点表先中心化；给初值和 learning rate 才走迭代；给二元事件和 odds 就用 logistic。

[打开交互讲解和逐步演示](../#regression)　·　三点例为自编，样卷 Q2(a) 见 21 Review p.23。

### 01　为什么最小二乘直线经过均值点？　14 · pp.8–12

先用三个点练手，(0, 1)、(1, 3)、(2, 2)。如果只能猜一个数，平方误差最小的猜法是每次都猜平均值 ȳ = 2。现在允许预测随 x 改变，哪条直线能把误差再减小？后面会用梯度下降重新拟合这三个点。

总体模型写成 Yᵢ = β₀ + β₁xᵢ + εᵢ。β 是未知参数，εᵢ 是看不见的随机误差。用样本估出的系数记作 b₀、b₁（课件的 β̂₀、β̂₁）。给定 xᵢ，先算预测，再算可观察的残差。

> ŷᵢ = b₀ + b₁xᵢ，eᵢ = yᵢ − ŷᵢ

b₀ 是 x = 0 时的预测，b₁ 是 x 每增加一单位时预测值的变化量。点在线上方时 eᵢ 为正，说明模型低估了 y。直接相加会让正负抵消，所以普通最小二乘（OLS）最小化竖直残差的平方和。下文的 Σ 默认对 n 个样本求和。

> SSE(b₀, b₁) = Σ(yᵢ − b₀ − b₁xᵢ)²

#### 第一步　固定斜率，上下平移直线

把 b₁ 当作常数。每个残差对 b₀ 的导数是 −1，平方求导再乘 2eᵢ。令偏导为零，就得到了第一条正规方程。

> ∂SSE/∂b₀ = −2Σeᵢ = 0

> Σyᵢ = nb₀ + b₁Σxᵢ

> b₀ = ȳ − b₁x̄

两边除以 n 就能看出，代入 x̄ 时预测恰好等于 ȳ。这也解释了为什么样卷只给两个均值和斜率就够了。单凭残差和为零还定不下斜率，穿过均值点的每条直线都满足它。

#### 第二步　绕均值点转动直线

对原始 SSE 求另一个偏导，得到第二条正规方程。它说明各点残差还要按 x 加权平衡。

> ∂SSE/∂b₁ = −2Σxᵢeᵢ = 0

记 dxᵢ = xᵢ − x̄，dyᵢ = yᵢ − ȳ。代回截距后，残差变成 dyᵢ − b₁dxᵢ。把它平方再求和，就只剩一个未知数。

> Sxx = Σ(dxᵢ)² = Σxᵢ² − (Σxᵢ)²/n

> Sxy = Σdxᵢdyᵢ = Σxᵢyᵢ − (Σxᵢ)(Σyᵢ)/n

> Syy = Σ(dyᵢ)² = Σyᵢ² − (Σyᵢ)²/n

> SSE = Syy − 2b₁Sxy + b₁²Sxx

> −2Sxy + 2b₁Sxx = 0，故 b₁ = Sxy/Sxx

当 Sxx > 0 时，这个二次函数开口向上，导数为零的点就是最小值。若 x 全相同，Sxx = 0，数据只够确定该处的预测均值，无法唯一确定斜率。

#### 手算　先列离差，再填预测

三点的 x̄ = (0 + 1 + 2)/3 = 1，ȳ = (1 + 3 + 2)/3 = 2。数据少就逐行做下表，计算器已有 Σx、Σy、Σxy 等合计时用上面的等价式。注意 Σx² 先平方再求和，(Σx)² 先求和再平方。

| x | y | dx | dy | dx² | dx·dy | dy² |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 1 | −1 | −1 | 1 | 1 | 1 |
| 1 | 3 | 0 | 1 | 0 | 0 | 1 |
| 2 | 2 | 1 | 0 | 1 | 0 | 0 |
| 合计 | — | 0 | 0 | 2 | 1 | 2 |

> b₁ = 1/2 = 0.5，b₀ = 2 − 0.5 × 1 = 1.5。拟合线 ŷ = 1.5 + 0.5x。x 每增加 1，预测 y 增加 0.5。代入 x = 1 得 2，恰好通过均值点。

### 02　这条线比每次猜均值好多少？　14 · pp.13–19

同一行数据有三个高度，真值 yᵢ、预测 ŷᵢ 和基准 ȳ。按课件记号，T 看真值离均值多远，R 看拟合值离均值多远，E 看真值离拟合值多远。

| x | y | ŷ | e | (y−ȳ)² | (ŷ−ȳ)² | e² |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 1 | 1.5 | −0.5 | 1 | 0.25 | 0.25 |
| 1 | 3 | 2 | 1 | 1 | 0 | 1 |
| 2 | 2 | 2.5 | −0.5 | 0 | 0.25 | 0.25 |
| 合计 | — | — | 0 | 2 | 0.5 | 1.5 |

> 总平方和 SST = Σ(yᵢ − ȳ)² = Syy

> 解释平方和 SSR = Σ(ŷᵢ − ȳ)² = b₁²Sxx = b₁Sxy

> 残差平方和 SSE = Σeᵢ² = SST − SSR

#### 为什么平方后还能相加？

逐行都有 yᵢ − ȳ = (ŷᵢ − ȳ) + eᵢ。平方时会多出交叉项。看第三行就知道，0 并不等于 0.25 + 0.25。对带截距的训练集 OLS，把交叉项加起来才恰好抵消。

> Σ(ŷᵢ − ȳ)eᵢ = b₁Σdxᵢeᵢ

> b₁Σdxᵢeᵢ = b₁(Sxy − b₁Sxx) = 0

因此 SST = SSR + SSE。只知道斜率和离差和时，用 ŷᵢ − ȳ = b₁dxᵢ 就能直接算 SSR，省掉逐行算预测。

> R² = SSR/SST = 1 − SSE/SST

> r = Sxy/√(Sxx·Syy)，b₁ = r√(Syy/Sxx)

三点例中，基准误差为 2，拟合后降到 1.5，减少了 0.5。于是 R² = 0.5/2 = 0.25，解释了样本中 y 变异的 25%。r = 1/√(2 × 2) = +0.5，表示正相关。

简单带截距 OLS 有 R² = Sxy²/(Sxx·Syy) = r²。反求 r 要看斜率的符号。例如课件二手车的里程斜率为负，R² = 0.650 对应 r ≈ −0.806。相关性本身不能证明因果。

> 以上分解适用于带截距 OLS 的拟合样本。刚做一步梯度下降时应直接算残差。测试集上按 1 − SSE/SST 算出的 R² 可以为负，说明还不如猜测试集均值。若 y 全相同，SST = 0，按上述公式 R² 和 r 都无定义。

#### 样卷 Q2(a)　温度与电阻，按 1 + 2 + 2 分写

① 截距 b₀ = 19.5074 − 0.1021 × 75.325 = 11.8167175。写出电阻预测式 ŷ = 11.8167 + 0.1021T，温度每升高 1°C，预测电阻增加 0.1021 Ω。题目范围为 50–100°C，截距对应的 0°C 属于外推。

② 写全三个平方和定义，指出总变异由回归解释部分和残差部分组成。SST = 38.2648 + 1.6123 = 39.8771。

③ R² = 38.2648/39.8771 ≈ 0.95957。英文结论可以写成 “The fitted line explains about 95.96% of the observed variation in resistance.”

### 03　样本斜率离 0 有多少个标准误？　14 · pp.14–19

先写总体假设 H₀ 为 β₁ = 0，双尾备择 H₁ 为 β₁ ≠ 0。用 b₁ 估计 β₁。经典小样本 t 检验假设条件均值线性，误差独立、同方差且正态，要求 n > 2、Sxx > 0。

> s² = SSE/(n−2)，SE(b₁) = s/√Sxx

> t = (b₁ − 0)/SE(b₁)，df = n−2

估了截距和斜率两个参数，所以残差自由度是 n − 2。残差越分散，标准误越大。其他条件相同时，x 分布越开，Sxx 越大，斜率估计越精确。若残差全为零，标准误为零，常规 t 比值无法计算。

双尾显著性水平 α = 0.05 时左右各留 0.025。查自由度对应的 97.5% 分位数，比较 |t| 与正临界值。也可在 H₀ 下计算 p = 2P(T ≥ |t|)，T 服从该自由度的 t 分布。若 p ≤ α 就拒绝 H₀，否则写 fail to reject H₀，证据不足以断言有线性关系。

#### 对照两组数据　同样是正斜率，结论相同吗？

三点例的 s² = 1.5/(3−2) = 1.5，SE = √(1.5/2) ≈ 0.866，t ≈ 0.577。df = 1 时临界值约 12.706，不能拒绝 H₀。

Tutorial Q1 用 24 个星系的距离 x（Mpc）预测退行速度 y（km/s）。计算保留完整精度，表中只显示近似值。

| 步骤 | 代入与结果 |
| --- | --- |
| 求均值 | x̄ = 21.873/24 = 0.911375，ȳ = 8955/24 = 373.125 |
| 求离差和 | Sxx = 29.517795 − 21.873²/24 ≈ 9.58329，Sxy = 12513.695 − 21.873 × 8955/24 ≈ 4352.33188 |
| 拟合与预测 | b₁ ≈ 454.15844，b₀ ≈ −40.78365。代入 0.613 Mpc 得 237.62 km/s |
| 分解变异 | Syy = 6511425 − 8955²/24 = 3170090.625，SSR = b₁Sxy ≈ 1976648.26，SSE ≈ 1193442.37 |
| 标准误 | s² ≈ 1193442.37/22 ≈ 54247.38，SE ≈ √(54247.38/9.58329) ≈ 75.237 |
| 查表 | t ≈ 454.158/75.237 ≈ 6.036，df = 22，双尾 5% 临界值约 2.074 |

> 6.036 > 2.074，拒绝 H₀。样本支持距离与退行速度存在正的线性关系。r ≈ 0.78964，R² ≈ 0.62353，仍有约 37.65% 的变异未解释。检验斜率是否为零和判断每个点预测得多准，是两个问题。

还可以用 t = r√[(n−2)/(1−r²)] 交叉检查。这个捷径只用于带截距简单线性回归、检验零斜率且 |r| < 1 的情形。

### 04　概率、odds 和优势比怎么换算？　14 · pp.20–29

先圈出题目里被编码为 1 的事件。直线 z = b₀ + b₁x 能取任意实数，通过 sigmoid 把它映射到 0 和 1 之间，得到事件概率 p。以 0.5 为分类阈值时，p ≥ 0.5 等价于 z ≥ 0。

> p = P(Y=1 给定 x) = 1/(1+exp(−z)) = exp(z)/(1+exp(z))

> odds = p/(1−p) = exp(z)，ln[p/(1−p)] = z

例如 p = 0.75，odds = 0.75/0.25 = 3，即发生与不发生之比为 3∶1。反过来，若 odds = o，则 p = o/(1+o)。把事件从“生存”换成“未生存”，odds 和 OR 都变为原来的倒数。

#### 比较两个 x 时，截距为什么消失？

> OR = odds(x+Δx)/odds(x) = exp[b₀+b₁(x+Δx)] / exp(b₀+b₁x) = exp(b₁Δx)

分子和分母都含 exp(b₀ + b₁x)，相除后只留下 exp(b₁Δx)。固定其他特征，x 每增加 1，log-odds 增加 b₁，odds 乘 exp(b₁)，百分比变化为 (OR − 1) × 100%。对 0/1 指示变量，这个倍数比较的是取值 1 的组和参考组 0。

Tutorial Q2 若把生存记为 1，假设年龄系数为 −0.03，则多 1 岁的 OR ≈ 0.9704，生存 odds 降低约 2.96%。多 10 岁时 OR = exp(−0.30) ≈ 0.7408。这里用的是演示系数，实际答题先核对 Weka 的事件类别。

> C11 采用课件系数 z = −15.2459 + 1.0336x。x = 15 时 z = 0.2581，p ≈ 0.5642，odds ≈ 1.2945。x = 16 时 z = 1.2917，p ≈ 0.7844。odds 乘了 2.8112，概率增加约 22.03 个百分点。

### 05　为什么更新斜率要多乘一个 x？　14 · pp.33–37

OLS 直接求出使 SSE 最小的参数。梯度下降（GD）从一组初值出发，反复调整这两个参数。对于同一批数据，SSE 除以正常数不改变最低点的位置，但会改变梯度大小。

> δᵢ = ŷᵢ − yᵢ = b₀ + b₁xᵢ − yᵢ = −eᵢ

> J(b₀,b₁) = Σδᵢ²/(2n) = SSE/(2n)

#### 把链式法则拆成两步

① 外层对平方求导，得到 2δᵢ，恰好约掉 1/2。内层对参数求导，表示动一下这个参数，预测会怎样变。

> ∂J/∂bⱼ = Σ[2δᵢ · ∂δᵢ/∂bⱼ]/(2n)

② 把截距增加 1，每个预测都增加 1。把斜率增加 1，第 i 个预测增加 xᵢ。特别地，xᵢ = 0 的点无论误差多大，都只影响截距梯度。

> ∂δᵢ/∂b₀ = 1，∂δᵢ/∂b₁ = xᵢ

> g₀ = Σδᵢ/n，g₁ = Σδᵢxᵢ/n

> 新 b₀ = 旧 b₀ − αg₀

> 新 b₁ = 旧 b₁ − αg₁

梯度指向局部上升最快的方向，所以更新时用减号。若预测普遍偏低，g₀ < 0，减去负数会抬高直线。改用 eᵢ = yᵢ − ŷᵢ 记误差时，更新就要改成加上 α 乘相应平均值。

#### 先看损失函数，再决定乘数

| 题面损失 | 截距梯度 | 斜率梯度 |
| --- | --- | --- |
| SSE/(2n) | Σδᵢ/n | Σδᵢxᵢ/n |
| MSE = SSE/n | 2Σδᵢ/n | 2Σδᵢxᵢ/n |
| SSE | 2Σδᵢ | 2Σδᵢxᵢ |

例如从半 MSE 换成 MSE，保持同样的更新幅度就要把学习率减半。若有多个特征，约定 xᵢ₀ = 1，则每个参数都用 gⱼ = Σδᵢxᵢⱼ/n，截距也包括在内。

#### 回到三个点　手算两轮 Batch GD

取 b₀ = b₁ = 0，α = 0.3，损失用 SSE/(2n)。第一轮先把旧预测填完，再计算最后两列。

| x | y | 旧 ŷ | δ = ŷ−y | δx |
| --- | --- | --- | --- | --- |
| 0 | 1 | 0 | −1 | 0 |
| 1 | 3 | 0 | −3 | −3 |
| 2 | 2 | 0 | −2 | −4 |
| 合计 | — | — | −6 | −7 |

第一轮 g₀ = −6/3 = −2，g₁ = −7/3。同步更新得 b₀ = 0 − 0.3 × (−2) = 0.6，b₁ = 0 − 0.3 × (−7/3) = 0.7。若用刚算出的 0.6 重算斜率梯度，会错误地得到 b₁ = 0.52。

再验损失。原来 J = (1 + 9 + 4)/6 ≈ 2.3333。新预测为 (0.6, 1.3, 2)，所以 J = (0.4² + 1.7² + 0²)/6 ≈ 0.5083。

第二轮用新的 δ = (−0.4, −1.7, 0)，得到 g₀ = −2.1/3 = −0.7，g₁ = −1.7/3。更新后 b₀ = 0.81，b₁ = 0.87。斜率暂时超过 OLS 的 0.5，两个参数还会继续一起调整。

> 最低点如何检查？OLS 的残差满足 Σeᵢ = 0 和 Σxᵢeᵢ = 0，所以两个梯度同时为零。三点例的最优 J = 1.5/6 = 0.25。即使已经找到了最佳直线，残差也可以不全为零。

[打开第 6 站，逐步演示三点拟合](../#regression)

### 06　一轮训练究竟更新几次？　14 · pp.36–41

这里的 α 表示学习率，控制每一步走多远。前面 t 检验中的 α 表示显著性水平，两者相互独立。过小会让损失变化很慢，过大可能来回越过最低点，甚至使损失持续增大。不同特征的量纲差很多时，可以用训练集均值和标准差做标准化，再用相同变换处理新数据。

一次 epoch 指完整遍历一次训练集，一次 step 指更新一次参数。若每轮把 24 个样本打乱、不放回地用完，最后不足一批也保留，批大小为 m 时，每轮更新 ⌈24/m⌉ 次。

| 算法 | 每步用几行 | 每轮更新 | 梯度怎么取 |
| --- | --- | --- | --- |
| Batch GD | 24 | 1 次 | 全体平均，单步计算量大 |
| Mini-batch | 5 | 5 次 | 前四批各 5 行，末批 4 行就除以 4 |
| SGD | 1 | 24 次 | 用当前行，下一行用刚更新的参数 |

Batch 在学习率合适时可平稳下降。SGD 的单步方向由抽到的样本决定，全体损失可能暂时上升。常用停止条件有最大迭代次数、梯度范数足够小，或连续多次损失变化 |Jₖ₊₁ − Jₖ| 小于阈值。学习率太小也会造成变化很小，要结合损失和梯度判断。

#### Tutorial Q3　从 24 行 Hubble 数据走第一步

沿用 Q1 的合计。用原始 x、y，不做缩放、正则化或学习率衰减，初值都设为零，α = 0.01，整批更新。因为 δᵢ = −yᵢ，直接利用 Σy 和 Σxy 即可。

> b₀⁽¹⁾ = 0 + 0.01 × 8955/24 = 3.73125

> b₁⁽¹⁾ = 0 + 0.01 × 12513.695/24 ≈ 5.21404

J 从 135654.6875 降到 131585.2540。第一步截距为正，最终 OLS 截距却为负。随着斜率变大，原先偏低的预测会逐渐抬高，截距梯度也会改变符号。

> 本站按上述条件复算，以两个系数与未舍入 OLS 解的绝对差都小于 0.01 为准。α = 0.01 首次达标需要 5,149 轮，α = 0.001 需要 51,532 轮。对照 Weka 时要先核对初始化、批大小、缩放、损失定义和正则化设置。

### 07　逻辑回归也能用梯度下降吗？　拓展 · 14 pp.24、35

可以。线性回归使用平方损失时有闭式解。逻辑回归通常通过迭代最大化似然。设 yᵢ 取 0 或 1，pᵢ = σ(zᵢ)。观测条件独立时，把每个样本真实类别的概率乘起来就得到似然。

> L = ∏ pᵢ^yᵢ · (1−pᵢ)^(1−yᵢ)

取自然对数把连乘变成求和，再取负号并除以 n，就得到要最小化的平均二元交叉熵。单个样本若 y = 1，只剩 −ln p。若 y = 0，只剩 −ln(1−p)。

> ℓᵢ = −yᵢ ln pᵢ − (1−yᵢ) ln(1−pᵢ)

> J = Σℓᵢ/n，dpᵢ/dzᵢ = pᵢ(1−pᵢ)

> ∂ℓᵢ/∂pᵢ = −yᵢ/pᵢ + (1−yᵢ)/(1−pᵢ) = (pᵢ−yᵢ)/[pᵢ(1−pᵢ)]

> ∂ℓᵢ/∂zᵢ = (∂ℓᵢ/∂pᵢ)(dpᵢ/dzᵢ) = pᵢ−yᵢ

> ∂J/∂bⱼ = Σ(pᵢ−yᵢ)xᵢⱼ/n

两种更新式长得像，是因为 sigmoid 的导数与交叉熵求导的分母刚好约掉了。这里要代入连续概率 pᵢ，不能先按阈值变成 0 或 1。例如 y = 1、p = 0.8、x = 3，这一行对斜率梯度和的贡献是 (0.8−1) × 3 = −0.6。

**答题顺序**　写出拟合线和单位，再说明 R² 是解释的变异比例。做显著性检验还要写假设、自由度、比较和语境结论。

**易丢分**　把 SSE 和 SSR 互换，忘了 r 的正负号，或先更新截距又拿新截距去算旧斜率的梯度。

### 术语对照

| English | 中文 |
| --- | --- |
| ordinary least squares (OLS) | 普通最小二乘 |
| slope | 斜率 |
| intercept | 截距 |
| residual | 残差 |
| SST | 总平方和 |
| SSR | 回归解释平方和 |
| SSE | 残差平方和 |
| coefficient of determination | 决定系数 |
| degrees of freedom | 自由度 |
| odds ratio | 优势比 |
| learning rate | 学习率 |
| epoch | 完整遍历一次训练集 |

**例题 06｜Q2(a) 给均值和斜率，为什么够写出整条线？**　解析见第四部分。

## 第 7 站　神经元怎样做决定 · Neural Networks

**必掌握　/　第 2 天**　样卷 Q1(b,d,g)、Q4(c)。覆盖短答和大题中的解释题。

08 Neural Networks pp.4–19、22–30、33–34 · 16 Tutorial

**认题**　看到 neuron 图先找连线权重和常数 1 对应的 bias；看到 architecture 就描述信息怎么流。

> 线性加权加偏置 → 激活 → 算损失 → 反传求导 → 更新权重

神经元像把几门课按学分加权，再加一笔固定加分。每个 x 是输入，w 是正负影响，bias b 决定整体偏移。先算 z=Σwⱼxⱼ+b，再把 z 送给 activation function，输出 f(z)。简单 perceptron 用门槛输出 0 或 1，要先声明等号归哪边。

Sigmoid σ(z)=1/(1+exp(−z)) 是 S 形，把有限 z 压到 0 和 1 之间，适合输出二分类概率。tanh 在 −1 与 1 之间。ReLU=max(0,z)，负数归零，正数照放。没有非线性，连续几层仿射变换仍能合成一层。

单个感知机只会划一道直线或超平面。XOR 要把两个不同输入判真、两个相同输入判假，平面上正例占一条对角线，一刀切不开。加隐藏层先提取中间条件，再把条件组合。feedforward 指信号从输入到输出无环，训练时反向求梯度并不改变结构。

Cost function 是整批答卷的扣分规则。回归可用 MSE=平均 (ŷ−y)²。二分类交叉熵逐行是 −[y ln p+(1−y) ln(1−p)]，再取平均。y=1 只剩 −ln p，y=0 只剩 −ln(1−p)。自信又错惩罚大。

训练一次先 forward 算输出和损失，再 backpropagation 用链式法则求各权重与偏置梯度，最后优化器更新。步子过大会震荡，太小会慢。更多层提高容量，也可能更难训练或过拟合，要看验证表现。

**答题顺序**　逐节点写 z 和 f(z)，隐藏层全部算完再进输出层。简答写表达式、范围、用途和一个限制。

**易丢分**　把隐藏层原始加权和当作激活值，或把反向传播说成网络预测时有回路。

### 术语对照

| English | 中文 |
| --- | --- |
| perceptron | 感知机 |
| bias term | 偏置项 |
| activation function | 激活函数 |
| sigmoid | 逻辑函数 |
| ReLU | 修正线性单元 |
| hidden layer | 隐藏层 |
| feedforward | 前馈 |
| linearly separable | 线性可分 |
| cross entropy | 交叉熵 |
| backpropagation | 反向传播 |
| SGD | 随机梯度下降 |

**例题 07｜一层隐藏层的网络训练时从输出往回算，仍然是 feedforward 吗？**　解析见第四部分。

## 第 8 站　让模型一起投票 · Ensembles

**能提分　/　第 2 天**　样卷 Q1(f)。先掌握行、列、错例三种区别，能直接展开短答。

09 Ensembles pp.5–21 · 09 Tutorial Q1–3

**认题**　题干的 samples with replacement 提示 Bagging，subset of attributes 提示 subspace，misclassified 提示 Boosting。

> 制造不同训练材料 → 得到多个模型 → 投票 → 验证是否互补

几位同学各做一遍再投票，只有当他们有一定水平、又不总错在同一题上时，互补才有用。Condorcet 的理想二分类模型假定独立、同等正确率且比随机好，奇数人多数票有优势。现实中错误相关，新增成员意见重复就会进入平台期。

Bagging 对样本行有放回抽样。抽 n 次，不代表拿到 n 条不同记录。某行从没被抽到的概率是 (1−1/n)ⁿ，出现过的期望比例趋近 63.2%。没被抽到的行称为 out-of-bag (OOB)，可为没有用过它的成员提供检查样本。各模型可并行训练。对数据轻微变化就大变样的树尤其合适，通常降低 variance。

Random subspace 对特征列做随机子集。选太少，关键列可能不在，成员变弱。选太多，各人看到几乎同一份材料，diversity 下降。用验证集调大小，兼顾个体准确和分歧。

Boosting 按轮训练，错例在下一轮得到更高关注。如果反复错的是脏标签，后续模型会越追越偏。bias 是换训练集也常有的系统偏差，variance 是换一批训练样本结果就变很多。Bagging 偏向降方差，Boosting 也能改善偏差。

合并阶段再决定谁说了算。majority 每模型一票。课件 weighted voting 令 wᵢ=验证准确率ᵢ/所有准确率之和，同类权重相加。这里权重来自模型历史表现，和 kNN 的距离倒数来源不同。

**答题顺序**　用抽什么、是否依赖上一轮、主要好处、失败场景四个角度比较。

**易丢分**　把训练样本的权重和最终投票权混为一谈，或承诺增加成员一定涨分。

### 术语对照

| English | 中文 |
| --- | --- |
| ensemble | 集成 |
| diversity | 多样性 |
| bootstrap aggregation | 自助聚合，即 Bagging |
| out-of-bag (OOB) | 本轮未抽中的样本 |
| with replacement | 有放回 |
| random subspace | 随机特征子空间 |
| Boosting | 逐轮强化 |
| weighted voting | 加权投票 |
| bias | 系统偏差 |
| variance | 方差 |

**例题 08｜同一棵树原样复制很多份，再多数票，为什么没改善？**　解析见第四部分。

## 第 9 站　挑特征与换坐标 · Dimension Reduction

**能提分　/　第 3 天**　样卷 Q1(h,j)。先能比较三种方法，再练投影。

10 Dimension Reduction pp.3–10、14–18、21–34 · 11 Tutorial Q2–3

**认题**　看到 retain original features 用 selection；maximum variance、uncorrelated、eigenvectors 用 PCA；题目说 evaluate using a classifier 用 wrapper。

> 原列还在吗 → 在就看是否调用分类器 → 换新轴则看方差与投影

想给很多同学找相似的人。只问课程容易找到同伴，再要求年龄、住处、爱好全都相近，候选很快稀疏。维度越多，固定样本越稀，距离可能不再有区分度，计算成本上升，模型也更容易学到巧合。这就是 curse of dimensionality。

Feature selection 从原表里挑列，列名还在。Filter 像按单科成绩排名，用 IG 等统计量，不反复训练目标分类器，快但可能留下重复信息、漏掉组合才有用的特征。Wrapper 让具体模型用候选子集做验证，能看组合，却慢、可能对验证数据过拟合。换分类器要重新验证。

每列留或删，d 列有 2ᵈ 个子集，包含空集。Forward selection 从空集每步加最有帮助的一列。Backward elimination 从全体每步删一列，保留评分最好的剩余集合。两个都只看眼前一步，起点不同、不可回头，可能落在不同局部解。

Feature transformation 像转动相机角度，让投影尽量保留点云的展开程度。PCA 不看标签，先按列减均值得 Y，计算 C=YᵀY/(n−1)。Cv=λv 表示沿 v 方向的方差是 λ（v 为单位向量）。把最大几个 λ 的方向当新轴，投影 YV。

保留方差比例=所选特征值之和/全部特征值之和。新轴互相正交，分量不相关，不等于统计独立。方向正负翻转等价。量纲差很大时考虑先标准化。最高方差不保证最利于分类，拟合 PCA 也要限制在训练折。

**答题顺序**　比较是否用分类器、是否保留原列、速度和风险。投影题先写中心化，再写矩阵维度和保留率。

**易丢分**　将「过滤器不依赖分类器」误读为「一定不用标签」，或把 PC1 说成方差最大的原始列。

### 术语对照

| English | 中文 |
| --- | --- |
| curse of dimensionality | 维度灾难 |
| feature selection | 特征选择 |
| feature transformation | 特征变换 |
| Filter | 过滤式 |
| Wrapper | 包裹式 |
| greedy search | 贪心搜索 |
| forward selection | 前向选择 |
| backward elimination | 后向消除 |
| Principal Component Analysis (PCA) | 主成分分析 |
| covariance matrix | 协方差矩阵 |
| eigenvector | 特征向量 |
| eigenvalue | 特征值 |

**例题 09｜两列单独看都没用，合起来能解释 XOR。单变量 Filter 为什么可能失败？**　解析见第四部分。

## 第 10 站　找中心与重新分组 · Clustering I · k-Means

**必掌握　/　第 3 天**　样卷 Q4(b)。复用第 3 站距离计算，但这次没有标签投票。

10 Clustering Part 1 pp.3–22 · 20 Tutorial Q1、Q4

**认题**　题干给 C₁={…} 先算各组均值；给 μ₁、μ₂ 先算距离。分配新点通常只需比较，无需移动中心。

> 从当前分组求均值 → 同轮统一比较 → 重新分组 → 更新均值

想把宿舍分片安排自习室。先给每片找一个中心，再把每栋楼划给最近的中心，然后按新成员重新定中心。和 kNN 比，k 在这里是要分几组，预测过程不需要历史类别。

如果给了初始分组，就先按簇对每一列分别求平均，得到 centroid 向量。如果给的是初始中心，就直接做 assignment。所有点都比较同一轮旧中心，全部分配完成后再 update。反复到分组不变或达到停止条件。

SSE=Σ簇 Σ簇内点 ‖x−μ‖²，算每行到自己中心的距离平方再加起来，量化簇内紧凑度。固定成员时均值使平方和最小。固定中心时选最近中心也不会增加平方和，所以交替可改善目标，但可能停在局部解。

k 要预先给出，不同初始值可能不同。多次重启比较同 k 的 SSE，再用轮廓系数等比较不同 k。尺度大的列会主导距离，离群点会拖走均值。弯月形、大小密度差异大的簇可能分得不好。出现空簇要声明如何重新初始化。

另一个方法 Sequential Leader 适合数据逐个到来。先找最近 leader，距离不超过 τ 就加入，否则自立新簇。它对输入顺序敏感，τ 小通常更容易产生新组。

**答题顺序**　画每簇列和、人数、均值，再列新点到每个中心的逐项平方差和、开方值与归属。

**易丢分**　用全体样本数去除每一簇，或者把欧氏距离加总当 SSE。只比较大小可以不开方，但问距离要开方。

### 术语对照

| English | 中文 |
| --- | --- |
| clustering | 聚类 |
| partitional clustering | 划分式聚类 |
| Sequential Leader | 顺序首领法 |
| centroid | 质心 |
| assignment | 分配 |
| initialisation | 初始化 |
| SSE | 簇内平方误差和 |
| outlier | 离群点 |
| local minimum | 局部最小值 |

**例题 10｜样卷 Q4(b) 的 x₇ 要先加入两个簇再算两次均值吗？**　解析见第四部分。

## 第 11 站　层次聚类与验证 · Clustering II · Validation

**必掌握　/　第 3 天**　样卷 Q1(e)、Q3(c)。Tutorial 还要求每轮更新距离矩阵。

19 Clustering Part 2 pp.4–12、16–25 · 20 Tutorial Q2–3

**认题**　distance matrix 加 merge 要画树；问最受离群点影响，按课件选 complete 并讲最远点；问 choose k 要说验证指标。

> 定簇距规则 → 找最小簇距 → 合并并更新矩阵 → 切树或比较 ASW

想象一群互不认识的人逐渐结伴。Agglomerative 从每人一组开始，每轮合并距离最小的两组。Divisive 从所有人一组开始拆，比如 bisecting k-Means 每次选一组再二分。树状图 dendrogram 把先后关系记下来，横切且数穿过的竖枝就得到簇数。

先把两组之间所有跨组点对距离列全。Single linkage 只认最近的一对，容易被一串桥接点串成长链。Complete linkage 看最远的一对，远端离群点能拉高整个距离。Average linkage 对全部跨组点对求平均。无论用哪种，外层仍挑簇距最小者合并。

画矩阵时忽略对角线和镜像，圈最小非对角数，合并行列，未涉及的距离照抄。更新 average 时用原始点对重算，或按刚合并的两簇大小加权。横轴叶子顺序可旋转，合并关系和高度才是关键。若纵轴写 similarity，需要反过来读。

Silhouette 问「我和室友熟，还是和隔壁更熟？」a 是到本簇其余成员的平均距离，排除自己。对每个其他簇分别求平均，再取最小作为 b。s=(b−a)/max(a,b)。接近 1 表示本组紧而外组远，接近 0 表示边界，负数提示可能分错。单人簇通常约定 0。

ASW=所有点的 s 的平均。固定预处理和距离，对每个候选 k 重复聚类再看 ASW 峰值。没标签可做内部验证，有已知类别或领域信息可作 external validation。低 SSE 本身不足以单独选 k，因为分得更碎也能降低它。

**答题顺序**　写明 linkage、每轮最小值和新矩阵，记录合并高度。选 k 时说明为何越大越好的是 ASW。

**易丢分**　complete 的最大指簇间定义，合并仍取全局最小。b 取最小的簇均距，不能直接找最近一个人。

### 术语对照

| English | 中文 |
| --- | --- |
| agglomerative | 凝聚，自底向上 |
| divisive | 分裂，自顶向下 |
| dendrogram | 树状图 |
| single linkage | 最短连接 |
| complete linkage | 最长连接 |
| average linkage | 平均连接 |
| chaining | 链化 |
| cluster validation | 聚类验证 |
| silhouette width | 轮廓系数 |
| Average Silhouette Width (ASW) | 平均轮廓系数 |
| external validation | 外部验证 |

**例题 11｜为什么两小组并成大组以后，average linkage 不能总是取两个旧距离的算术平均？**　解析见第四部分。

# 第二部分　章节选择题 · 练习

每题只有一个最佳选项。先在纸上记下编号与答案。解析在第五部分。

## 01　Learning from data

**01-01**　A landlord predicts monthly rent. Which task fits?

- A. Classification
- B. Regression
- C. Clustering

**01-02**　Which training signal makes a task supervised?

- A. Known targets
- B. Unlabelled groups
- C. Feature scales

**01-03**　What is one row of a typical training table?

- A. An example
- B. A feature
- C. A decision boundary

**01-04**　Which input is nominal despite its numeric code?

- A. Floor area
- B. Postal district ID
- C. Walking time

**01-05**　Which variable should be excluded from inputs when predicting a final grade in advance?

- A. Earlier quiz scores
- B. Prior attendance
- C. The final grade itself

**01-06**　What does generalisation concern?

- A. Storage of training rows
- B. Number of parameters
- C. Performance on unseen examples

**01-07**　Which model is lazy in the lecture sense?

- A. A fitted decision tree
- B. kNN
- C. A trained feedforward network

**01-08**　Both training and validation errors remain high with a rigid line. What is likely?

- A. Underfitting
- B. Memorisation of noise
- C. Ideal generalisation

**01-09**　A deep tree memorises training labels but fails on fresh data. Which diagnosis fits?

- A. Overfitting
- B. Underfitting
- C. Unsupervised learning

**01-10**　Which step defines the family of allowed hypotheses?

- A. Representation
- B. Evaluation
- C. Optimisation

**01-11**　Which component scores a candidate hypothesis?

- A. Representation
- B. Evaluation
- C. Optimisation

**01-12**　What does gradient descent supply in the three-part view of learning?

- A. Labelling
- B. Representation
- C. Optimisation

**01-13**　An agent learns from rewards after actions. Which paradigm fits?

- A. Static clustering
- B. Reinforcement learning
- C. Ordinary labelled classification

**01-14**　Predicting hidden words from visible context exemplifies what?

- A. Self-supervised learning
- B. External cluster validation
- C. Manual annotation

**01-15**　A model produces a probability of cancellation and assigns yes or no. What is the task?

- A. Continuous regression
- B. Binary classification
- C. Clustering

## 02　Evaluation in ML

**02-01**　Among predicted positives, which fraction is correct?

- A. Recall
- B. Precision
- C. Specificity

**02-02**　Which measure equals sensitivity?

- A. Precision
- B. Recall
- C. Specificity

**02-03**　An actual positive is predicted negative. Which cell changes?

- A. FP
- B. TN
- C. FN

**02-04**　What is the denominator of the false positive rate?

- A. FP + TN
- B. TP + FP
- C. TP + FN

**02-05**　Which statistic is the harmonic mean of precision and recall?

- A. F1-measure
- B. Accuracy
- C. BAR

**02-06**　A classifier always predicts the dominant class. What may look deceptively good?

- A. Minority recall
- B. Overall accuracy
- C. Recall of both classes

**02-07**　Which two rates are averaged in BAR?

- A. TPR and FPR
- B. TPR and TNR
- C. Precision and recall

**02-08**　Which axes define an ROC plot in x,y order?

- A. TPR, FPR
- B. FPR, TPR
- C. Recall, precision

**02-09**　What happens when the positive threshold falls on fixed scores?

- A. FPR must decrease
- B. TPR cannot decrease
- C. Precision must increase

**02-10**　Which point is ideal on the ROC plane?

- A. Top right
- B. Bottom left
- C. Top left

**02-11**　Why average over folds instead of relying on one split?

- A. No training is required
- B. Less dependence on one unlucky split
- C. All bias disappears

**02-12**　In one standard k-fold run, how often is each row held out for testing?

- A. Once
- B. In every fold
- C. Never

**02-13**　Which set should guide hyperparameter choice in a three-way split?

- A. Validation set
- B. Final test set
- C. Training score alone

**02-14**　When should scaling ranges be learned during cross validation?

- A. Inside each training fold
- B. Before splitting all rows
- C. On each test fold alone

**02-15**　What is a Type I error?

- A. Failing to reject a false null
- B. Rejecting a false null
- C. Rejecting a true null

## 03　k-Nearest Neighbours

**03-01**　For continuous features in comparable units, which measure gives straight-line distance?

- A. Euclidean distance
- B. Sum of absolute differences
- C. Overlap alone

**03-02**　Why normalise before computing distance?

- A. To limit domination by large ranges
- B. To remove all outliers
- C. To supply class labels

**03-03**　What is the usual overlap distance between different colours?

- A. One
- B. Zero
- C. Their alphabetical gap

**03-04**　Which operation respects an ordinal meal scale?

- A. Use the word lengths
- B. Treat names as real measurements
- C. Compare ranked positions

**03-05**　What does k specify in kNN?

- A. Number of input features
- B. Number of neighbours consulted
- C. Number of possible classes

**03-06**　Which training records vote in ordinary kNN?

- A. The k smallest distances
- B. The k largest distances
- C. Only correctly classified rows

**03-07**　A single mislabeled point lies nearest the query. Which rule is most exposed?

- A. Voting over many clean neighbours
- B. 1-NN
- C. A constant majority rule

**03-08**　What can happen as k approaches the training size?

- A. Predictions rely only on the nearest point
- B. Predictions favour the global majority
- C. The feature count increases

**03-09**　Which weight favours a closer neighbour when d is positive?

- A. 1/d
- B. d
- C. A common constant

**03-10**　A weighted vote encounters an exact match. What should be done first?

- A. Handle exact matches separately
- B. Divide by zero as usual
- C. Discard all exact matches

**03-11**　Which tie can an odd k prevent in ordinary binary voting?

- A. Equal feature distances
- B. All weighted ties
- C. Equal class vote counts

**03-12**　What is a fair way to choose k?

- A. Pick using final test accuracy
- B. Always pick the smallest value
- C. Compare candidates on the same validation folds

**03-13**　Which is a heterogeneous distance strategy?

- A. Subtract arbitrary category codes
- B. Sum suitable per-feature distances
- C. Include the unknown label

**03-14**　A numeric training column is constant. What happens to min-max scaling?

- A. Every value becomes one automatically
- B. The denominator is zero
- C. The range grows

**03-15**　Where is most work deferred in a basic lazy classifier?

- A. An offline tree-building phase
- B. A backpropagation pass
- C. Query time

## 04　Decision Trees

**04-01**　What is stored at an internal decision node?

- A. Only a final class
- B. A nearest-neighbour list
- C. A feature test

**04-02**　What makes a node pure?

- A. All examples share a label
- B. All features have distinct values
- C. All classes are equally frequent

**04-03**　Which binary distribution maximises entropy?

- A. Equal class proportions
- B. A single class
- C. A strongly dominant class

**04-04**　How is a zero-probability term handled in entropy?

- A. Use its limiting contribution of zero
- B. Evaluate log of zero directly
- C. Add one bit

**04-05**　Which logarithm yields entropy in bits?

- A. Base ten
- B. Base two
- C. Natural logarithm without conversion

**04-06**　What is subtracted from parent entropy to obtain IG?

- A. The largest child entropy
- B. Weighted child entropy
- C. Feature cardinality

**04-07**　Which quantity weights a branch in the conditional entropy?

- A. Inverse branch size
- B. Branch size divided by parent size
- C. Its majority fraction

**04-08**　What does ID3 choose at a split?

- A. Largest remaining entropy
- B. Smallest parent entropy
- C. Largest information gain

**04-09**　A split preserves the parent class proportions in every branch. What is its gain?

- A. The full parent entropy for a mixed parent
- B. Strictly negative
- C. Zero

**04-10**　Why can an identifier score highly under IG?

- A. It generalises to unseen identifiers
- B. It produces pure singleton leaves
- C. It forces identical class proportions

**04-11**　Which rows determine a split below Hair=blonde?

- A. All original rows
- B. Only blonde examples
- C. Only previously misclassified rows

**04-12**　No attributes remain and conflicting labels persist. What can the leaf use?

- A. A new test on the target
- B. The local majority class
- C. A guaranteed pure split

**04-13**　Why prune a tree?

- A. To reduce fitting of noise
- B. To force every leaf to be pure
- C. To maximise training depth

**04-14**　Which extension is associated with C4.5 in the slides?

- A. Requiring complete numeric data
- B. Handling continuous attributes
- C. Replacing splits with distance votes

**04-15**　How is a new case classified by a fitted tree?

- A. Recompute all gains with its true label
- B. Follow feature tests to a leaf
- C. Average every leaf equally

## 05　Naïve Bayes

**05-01**　Which probability is the prior for a class c?

- A. P(c given x)
- B. P(x given c)
- C. P(c)

**05-02**　Which statement is the naive assumption?

- A. All features are marginally independent
- B. Features are independent given the class
- C. All classes have equal priors

**05-03**　Which denominator estimates P(Heavy given Buy=Yes)?

- A. Number of Heavy rows
- B. Number of Yes rows
- C. All laptops

**05-04**　Which score ranks a class for a fixed query?

- A. Sum of conditional likelihoods
- B. Prior alone
- C. Prior times the product of conditional likelihoods

**05-05**　Why may P(x) be omitted for classification by argmax?

- A. It is common to all classes
- B. It always equals one
- C. It depends only on the chosen class

**05-06**　How are nonzero total scores normalised?

- A. Divide by the largest
- B. Subtract the prior
- C. Divide each by their sum

**05-07**　What does one zero likelihood do without smoothing?

- A. It zeros that class score
- B. It zeros all other classes
- C. It is silently skipped

**05-08**　Every raw score is zero. What follows?

- A. The first class has posterior one
- B. Normalisation is undefined
- C. Every posterior is zero

**05-09**　How can numeric temperature be used in the lecture approach?

- A. Treat the reading itself as a probability
- B. Discretise it into intervals
- C. Use it as a new class label

**05-10**　What is estimated for a Gaussian feature model?

- A. One shared class count only
- B. A mean and standard deviation per class
- C. Only the maximum temperature

**05-11**　In the text model, what determines a class prior?

- A. Fraction of all tokens in that class
- B. Number of distinct words alone
- C. Fraction of documents in that class

**05-12**　In the slide token model, what is the word-count denominator?

- A. All token positions in the class
- B. All distinct words in the vocabulary
- C. Documents containing the query

**05-13**　What happens to out-of-vocabulary words under the slide rule?

- A. Ignore them
- B. Create a new target class
- C. Give the document posterior one

**05-14**　Why can correlated inputs be troublesome?

- A. They force identical priors
- B. Related evidence may be counted twice
- C. They make prediction impossible in every case

**05-15**　Which entries should sum to one in a contingency table?

- A. One query value across different classes
- B. All values of all features together
- C. All values of one feature within a fixed class

## 06　Regression & Gradient Descent

**06-01**　What is minimised by ordinary least squares?

- A. Sum of signed residuals
- B. Sum of squared vertical residuals
- C. Largest horizontal gap

**06-02**　What does the slope represent in simple linear regression?

- A. Fitted y at zero x
- B. Change in fitted y per unit x
- C. Average residual

**06-03**　Which point lies on an OLS line with an intercept?

- A. The origin
- B. The pair of sample means
- C. The largest observation

**06-04**　What is the usual signed residual?

- A. Fitted minus the response mean
- B. Observed minus fitted
- C. Squared observed value

**06-05**　Which sum measures variation around the response mean before fitting?

- A. SST
- B. SSR
- C. SSE

**06-06**　Which ratio gives R squared for OLS with an intercept and varying responses?

- A. SSE divided by SST
- B. SSR divided by SST
- C. SSR divided by SSE

**06-07**　A strong downward linear trend has which signature?

- A. Negative R squared in the fitted OLS decomposition
- B. Negative r and high R squared
- C. Positive r and low R squared

**06-08**　What is the null for the usual two-sided slope test?

- A. Population slope equals zero
- B. Intercept equals zero
- C. Slope is positive

**06-09**　Which degrees of freedom apply to the simple slope t-test?

- A. n minus one
- B. n
- C. n minus two

**06-10**　What does a large p-value justify at a fixed smaller significance level?

- A. Fail to reject the null
- B. Prove the null true
- C. Reject the null

**06-11**　What is linear in a basic logistic model?

- A. Probability itself
- B. Squared error
- C. Log odds

**06-12**　How does a one-unit increase in x act on odds with other inputs fixed?

- A. Add the coefficient to probability
- B. Multiply by the intercept
- C. Multiply by exp of its coefficient

**06-13**　Which direction is used in gradient descent?

- A. Positive gradient
- B. Always toward zero parameters
- C. Negative gradient

**06-14**　What distinguishes a batch update?

- A. Only one row contributes each time
- B. Only test rows contribute
- C. All training rows contribute before the step

**06-15**　Why compute both gradients before changing either coefficient?

- A. It removes the learning rate
- B. It guarantees convergence for any step size
- C. Both refer to the same parameter point

## 07　Neural Networks

**07-01**　What enters the activation function of a standard neuron?

- A. Weighted input sum plus bias
- B. Only the target label
- C. An average of class names

**07-02**　What is the role of a bias term?

- A. Shift the decision threshold
- B. Force every weight positive
- C. Compute the training loss

**07-03**　Which output rule describes a simple binary perceptron?

- A. Find a nearest centroid
- B. Average training targets
- C. Threshold the weighted sum

**07-04**　Which activation is S-shaped with finite outputs strictly between zero and one?

- A. Sigmoid
- B. ReLU
- C. Hyperbolic tangent

**07-05**　How does ReLU treat a negative input?

- A. Return zero
- B. Return its absolute value
- C. Return it unchanged

**07-06**　Which activation is bounded and allows negative outputs?

- A. Sigmoid
- B. ReLU
- C. tanh

**07-07**　Why can a single threshold perceptron not solve XOR?

- A. There are too many output classes
- B. The classes are not linearly separable
- C. The inputs must be continuous

**07-08**　What if all hidden layers have only affine maps?

- A. Depth alone creates nonlinear boundaries
- B. Their composition is still affine
- C. The network must output a constant

**07-09**　Which feature defines a feedforward architecture?

- A. No hidden layers allowed
- B. No backward gradient computation allowed
- C. No directed cycles in the forward graph

**07-10**　Why is a trained multilayer perceptron eager?

- A. It fits parameters before receiving queries
- B. It searches stored cases for each prediction
- C. It has a small learning rate

**07-11**　Which loss is highlighted for a binary probability output?

- A. Binary cross entropy
- B. Cluster SSE
- C. Information gain

**07-12**　What incurs a large cross-entropy penalty?

- A. High confidence in the correct class
- B. Large training-set size by itself
- C. Low probability assigned to the true class

**07-13**　What is computed by backpropagation?

- A. Gradients of loss with respect to parameters
- B. The optimal number of classes
- C. The independent test labels

**07-14**　What may an excessive learning rate cause?

- A. Guaranteed faster convergence
- B. Oscillation or divergence
- C. Removal of all hidden units

**07-15**　How should extra hidden layers be assessed?

- A. Assume deeper always wins
- B. Compare validation performance
- C. Inspect training loss alone

## 08　Ensembles

**08-01**　Why might several accurate classifiers improve on one?

- A. They must all agree
- B. They always share all parameters
- C. Their mistakes may differ

**08-02**　What does bootstrap aggregation sample?

- A. Feature names only
- B. Training rows with replacement
- C. Held-out test labels

**08-03**　Why may a bootstrap sample omit a case despite having the original size?

- A. Sampling is without replacement
- B. Repeated draws can select the same row
- C. All cases are deliberately removed once

**08-04**　Which learner often benefits from bagging?

- A. A predictor that always returns the same constant
- B. An unstable decision tree
- C. A model that ignores training data

**08-05**　What is bagging especially intended to reduce?

- A. The number of possible labels
- B. Variance
- C. The available test size

**08-06**　What varies directly in random subspace learning?

- A. Ground-truth labels
- B. The meaning of accuracy
- C. Available features

**08-07**　What is a risk of tiny random subspaces?

- A. Every member sees all features
- B. Important features may be missing
- C. Members necessarily become identical

**08-08**　What if nearly all attributes are retained for each member?

- A. All useful features disappear
- B. Training becomes unsupervised
- C. Diversity may fall

**08-09**　What does boosting emphasise in later rounds?

- A. Previously misclassified examples
- B. Only easy correct examples
- C. Unseen test cases

**08-10**　Why is boosting sensitive to noisy labels?

- A. Persistent mistakes attract repeated attention
- B. It removes every hard example
- C. All rounds are independent

**08-11**　Which training process is naturally parallel across members?

- A. Successive boosting corrections
- B. A single chain of gradient updates
- C. Independent bootstrap fits

**08-12**　Which quantity sets voting weights in the slide example?

- A. Individual accuracy
- B. Distance to the query
- C. Number of class names

**08-13**　Why might ensemble accuracy plateau?

- A. The test labels become unavailable
- B. Every model becomes perfect
- C. Extra members repeat existing voting patterns

**08-14**　What is meant by model variance here?

- A. Sensitivity to changes in training data
- B. Systematic miss across training sets
- C. Count of input attributes

**08-15**　Which condition supports the classical jury intuition for binary votes?

- A. Perfectly correlated errors
- B. Voters consistently worse than chance
- C. Independent voters better than chance

## 09　Dimension Reduction

**09-01**　Why can high dimension hurt nearest neighbours?

- A. All examples become identical
- B. Labels necessarily disappear
- C. Data become sparse relative to the space

**09-02**　Which method returns a subset of the original columns?

- A. PCA projection
- B. Feature selection
- C. A general rotation of axes

**09-03**　What makes a filter classifier-independent?

- A. It never uses class labels
- B. It scores features without repeatedly fitting that classifier
- C. It always learns a neural network

**09-04**　What may univariate ranking miss?

- A. Individual scores
- B. The original feature names
- C. Feature interactions

**09-05**　How does a wrapper judge a candidate subset?

- A. Evaluate a chosen learner using those features
- B. Use only alphabetical order
- C. Always use the largest eigenvalue

**09-06**　Why reconsider a kNN wrapper subset for a tree?

- A. Trees require the same distance function
- B. Learners have different inductive biases
- C. Wrapper subsets are universally optimal

**09-07**　Where does forward selection start?

- A. All features
- B. An empty feature set
- C. All principal components

**09-08**　Which move is used in backward elimination?

- A. Add one previously absent feature
- B. Rotate every axis
- C. Remove one feature from the current set

**09-09**　Why can two greedy searches disagree?

- A. Both evaluate every subset necessarily
- B. A dataset has only one possible subset
- C. Earlier choices constrain later candidates

**09-10**　What makes exhaustive subset search expensive?

- A. The subset count grows exponentially
- B. Only the empty set is checked
- C. All features are averaged once

**09-11**　What is the standard first data operation for covariance PCA?

- A. Sort rows by target
- B. Remove the observation with largest variance
- C. Subtract column means

**09-12**　Which direction defines the first principal component?

- A. Minimum classification error
- B. Maximum projected variance
- C. Smallest eigenvalue

**09-13**　How are principal directions ranked?

- A. By decreasing feature name length
- B. By row order
- C. By decreasing eigenvalue

**09-14**　Which property holds for distinct principal component scores in standard PCA?

- A. They are necessarily independent
- B. They are uncorrelated
- C. They are always original columns

**09-15**　Why might PCA discard a useful predictor?

- A. A low-variance direction may separate classes
- B. It maximises supervised accuracy
- C. It always keeps every direction

## 10　Clustering I · k-Means

**10-01**　What is the usual goal of clustering?

- A. Exact replication of supplied labels
- B. Maximum within-group spread
- C. High within-group similarity

**10-02**　What is k in k-Means?

- A. Number of clusters
- B. Number of neighbours voting
- C. Number of update rounds

**10-03**　Given memberships, how is a centroid obtained?

- A. Most frequent class label
- B. Mean of each coordinate in the cluster
- C. Farthest example

**10-04**　Must a centroid be an observed example?

- A. Yes, it must be the oldest point
- B. Yes, it must be an outlier
- C. No, it can lie between points

**10-05**　Given initial centroids, what is the next standard step?

- A. Compute supervised accuracy
- B. Choose a new k for every point
- C. Assign each point to its closest centre

**10-06**　Which centres are used during a standard batch assignment pass?

- A. A different randomly chosen set per point
- B. Only the global mean
- C. One fixed set for the whole pass

**10-07**　Which distance can replace Euclidean distance for nearest-centre comparisons?

- A. Inverse distance minimised
- B. Squared Euclidean distance
- C. Signed coordinate sum

**10-08**　Which terms make up the k-Means objective?

- A. Squared distances to assigned centroids
- B. Distances to every other centre
- C. Absolute errors in class labels

**10-09**　Why repeat k-Means with new starts?

- A. One run always finds the global optimum
- B. Different local solutions may occur
- C. The feature count must change

**10-10**　Which pattern is difficult for standard k-Means?

- A. Separated compact spherical groups
- B. Interlocking crescents
- C. Tight groups far apart

**10-11**　Why can one extreme observation matter?

- A. It is ignored by definition
- B. It switches the method to median updates
- C. It can shift the arithmetic mean

**10-12**　Why scale features measured in incompatible units?

- A. Scaling creates labels
- B. It guarantees a unique optimum
- C. Large numeric ranges can dominate distance

**10-13**　What is a natural stopping condition?

- A. Assignments no longer change
- B. Every point has a unique class label
- C. The objective must reach zero

**10-14**　When does Sequential Leader create a new leader after initialisation?

- A. Nearest leader is beyond the radius
- B. Nearest distance equals the radius
- C. A point matches an existing leader

**10-15**　Why avoid choosing k by minimum training SSE alone?

- A. SSE requires labelled examples
- B. SSE is identical for every k
- C. More groups can mechanically lower SSE

## 11　Clustering II · Validation

**11-01**　How does agglomerative clustering begin?

- A. One cluster per item
- B. One cluster containing everything
- C. A labelled majority class

**11-02**　Which method proceeds top down?

- A. Agglomerative clustering
- B. Divisive clustering
- C. Majority voting

**11-03**　Which pair merges next for distance-based agglomeration?

- A. Largest off-diagonal distance
- B. Smallest off-diagonal cluster distance
- C. Smallest diagonal entry

**11-04**　What defines single linkage?

- A. Maximum cross-cluster pair distance
- B. Distance between means
- C. Minimum cross-cluster pair distance

**11-05**　What defines complete linkage?

- A. Average pair distance
- B. Minimum pair distance
- C. Maximum cross-cluster pair distance

**11-06**　Which pairs enter average linkage?

- A. Only within-cluster pairs
- B. Only the two nearest items
- C. Every pair with one member from each cluster

**11-07**　Which linkage tends to form long chains?

- A. Complete
- B. Single
- C. Average

**11-08**　Which linkage is highlighted as sensitive to a very distant outlier?

- A. Single
- B. Average
- C. Complete

**11-09**　After merging unequal-sized groups, how should old average distances be combined?

- A. Give each group equal weight regardless of size
- B. Take their minimum
- C. Weight by group sizes

**11-10**　What does a horizontal cut of a distance dendrogram specify?

- A. A new training label for every feature
- B. The regression slope
- C. A partition at that height

**11-11**　For a non-singleton cluster, what is a in the silhouette formula?

- A. Distance to the nearest outsider
- B. Maximum distance to any point
- C. Mean distance to other members of the same cluster

**11-12**　What is b in the silhouette formula?

- A. Smallest distance to an individual outsider
- B. Mean over every outsider pooled together
- C. Smallest mean distance to a competing cluster

**11-13**　What does a negative silhouette suggest?

- A. Perfect separation
- B. All distances must be negative
- C. A competing cluster is closer on average

**11-14**　How can ASW guide the choice of k?

- A. Always minimise ASW
- B. Look for a peak across candidates
- C. Choose the largest k by definition

**11-15**　What is an external validation source?

- A. Within-cluster SSE
- B. Silhouette width alone
- C. Independent domain categories

# 第三部分　Review 样卷与计算题面

只找到 Review 内一组完整编号的样题，没有可独立核验的历年正式卷或评分细则。第 2 页称 Autumn 2024，第 4 页展示 2024/25 考卷封面，内嵌题页却可见 UCD 2018/19 SAMPLE 及旧课号。按一组混合来源样题处理，年份归属未定，不能据此推断高频或把它拆成两年。样卷 Q1 有 10 问各 2 分，共 20 分，Q2–Q4 每题 15 分、每部分 5 分。以今年 40+30+30 的结构备考。下文保留原题号，英文题意精简转述，数据按原表录入。除 Q1(i) 标注推导外，答案要点据教师 Review 讲解整理，算式独立复算，英文模板为自拟，均非正式评分标准。

## 样卷 Q1–Q4

### Q1(a) · Cross validation　Review PDF p.13 · 样卷 2 分

Why is k-fold cross validation more robust than a single random train-test split?

### Q1(b) · Activation function　Review PDF p.14 · 样卷 2 分

Outline one common nonlinear activation function.

### Q1(c) · Conditional independence　Review PDF p.15 · 样卷 2 分

Explain the independence assumption made by Naïve Bayes.

### Q1(d) · Lazy vs eager　Review PDF p.16 · 样卷 2 分

Contrast lazy and eager learning. Which describes a feedforward neural network and why?

### Q1(e) · Cluster validation　Review PDF p.17 · 样卷 2 分

Give one application of cluster validation in unsupervised learning.

### Q1(f) · Random subspace　Review PDF p.18 · 样卷 2 分

What happens when the subspace size is too small or too large?

### Q1(g) · Feedforward architecture　Review PDF p.19 · 样卷 2 分

What is a feed-forward architecture in a neural network?

### Q1(h) · Greedy wrappers　Review PDF p.20 · 样卷 2 分

Why might two wrappers using different greedy searches select different subsets on the same dataset?

### Q1(i) · Information Gain　Review PDF p.7 · 推导，另见 05 Tutorial Solutions p.12 · 样卷 2 分

Describe a problem with Information Gain when choosing a decision-tree feature.

### Q1(j) · Curse of dimensionality　Review PDF p.21 · 样卷 2 分

What is the curse of dimensionality? Give common ways to address it.

### Q2(a) · OLS · coefficient of determination　Review PDF p.23 · 样卷 5 分

(i) Fit resistance Ω against temperature T from 50°C to 100°C, given slope 0.1021, mean T 75.325 and mean Ω 19.5074. (ii) Relate total, explained and residual variation. (iii) Given SSE=1.6123 and SSR=38.2648, find R².

原题数据见下表。一行输入 x 均值、y 均值、斜率、SSE、SSR。写带截距的拟合线，分解变异并求 R²。原题 x 为温度 °C，y 为电阻 Ω。

~~~text
75.325 19.5074 .1021 1.6123 38.2648
~~~

### Q2(b) · Confusion matrix　Review PDF p.24 · 样卷 5 分

For the matrix below, calculate (i) precision for each class, (ii) recall for each class and (iii) overall classification accuracy.

原题数据见下表。写两行，真实 A、B，列为预测 A、B。求两类指标、总体准确率和均衡指标。

~~~text
470 160
50 120
~~~

### Q2(c) · Choosing k · voting　Review PDF p.25 · 样卷 5 分

(i) Suggest how to choose k in kNN. (ii) Contrast unweighted and weighted kNN and give a weight formula.

### Q3(a) · ID3 · best root　Review PDF p.26–30 · 样卷 5 分

(i) Find the overall entropy of Book. (ii) Use Information Gain to choose the best root feature for the seven hotels. Show all calculations.

原题数据见下表。首行为列名，最后一列是标签。属性均视作离散取值。算父熵、各分支、IG，选根节点。

~~~text
Stars Pool Beach Gym Book
2 N N Y no
2 Y N N yes
3 N Y N no
3 Y N Y no
3 N N N no
3 Y Y Y yes
4 Y Y Y yes
~~~

### Q3(b) · Generalisation · error costs　Review PDF p.31 · 样卷 5 分

(i) Distinguish overfitting from underfitting. (ii) Give a classification example where false positives and false negatives have different consequences.

### Q3(c) · Hierarchical linkage　Review PDF p.32 · 样卷 5 分

(i) Compare single, average and complete linkage in agglomerative clustering. (ii) Which is most affected by distant outliers?

### Q4(a) · Naïve Bayes · laptop　Review PDF p.33–34 · 样卷 5 分

(i) Construct the full contingency table for Buy. (ii) Estimate the probability of purchase for HDD, screen 15, Medium weight and Price>1k = No.

原题数据见下表。首行是属性名和目标名，第二行仅写查询的属性值，余下每行是带标签训练样本。不平滑。求先验、条件概率、后验与预测。Price 表示 Price>1k。

~~~text
Drive Screen Weight Price Buy
HDD 15 Medium No
SSD 15 Medium No Yes
SSD 13 Medium No Yes
HDD 15 Medium Yes No
SSD 11 Light No No
HDD 15 Heavy Yes No
HDD 15 Heavy No No
SSD 15 Heavy Yes Yes
SSD 13 Heavy No No
HDD 13 Medium No Yes
~~~

### Q4(b) · Centroid · assignment　Review PDF p.35–37 · 样卷 5 分

(i) Calculate centroids for C1={x2,x3,x6} and C2={x1,x4,x5}. (ii) Assign x7=(6,2.25,4.6,1.6). (iii) Outline disadvantages of k-Means.

原题数据见下表。首行是待分配的新点，后面每行是簇名和坐标。按原分组算均值和 SSE，再比较新点到各中心的欧氏距离。新点不计入原 SSE。

~~~text
6 2.25 4.6 1.6
C2 6.3 2.5 5 1.9
C1 4.6 3.4 1.4 .3
C1 5.4 3.9 1.7 .4
C2 6.7 3 5.2 2.3
C2 6.7 3.3 5.7 2.5
C1 5 3.6 1.4 .2
~~~

### Q4(c) · Perceptron · loss　Review PDF p.38 · 样卷 5 分

(i) Explain binary classification by a simple perceptron. (ii) What is the role of a cost function? Outline one for binary classification.

## 计算题库

C 为各工具默认例题，T 为同题型补充 Tutorial。Review 原数据按上文题号复用。仅有课件公式的扩展题标作练习。输入用空格分列。计算中保留完整精度，表格通常显示至小数点后五位，按题意最后取舍。

### C01　Review Q2(b)

写两行，真实 A、B，列为预测 A、B。求两类指标、总体准确率和均衡指标。

~~~text
470 160
50 120
~~~

### C02　Evaluation p.22 评分表 · 面积为加练

每行写概率、真实标签 0 或 1。规则 p > θ，扫过全部阈值，同分一并纳入。求各点和梯形面积。

~~~text
0.99 1
0.90 1
0.80 1
0.85 0
0.70 1
0.70 1
0.65 0
0.60 1
0.45 0
0.45 0
0.40 1
0.30 0
0.20 0
0.20 0
0.20 0
~~~

### C03　Evaluation Tutorial Q3

每行是一折。按类依次写正确数、错误数。求折准确率、平均与汇总。原题依次为 Cats、Dogs、People。原表每行合计 500，按印刷数据算，不能解释为 500 个样本常规十折各测 50 个。

~~~text
82 68 82 68 164 36
81 69 102 48 176 24
99 51 97 53 160 40
81 69 102 48 148 52
94 56 99 51 148 52
97 53 91 59 162 38
81 69 94 56 148 52
76 74 79 71 181 19
76 74 97 53 160 40
96 54 79 71 179 21
~~~

### C04　03 Tutorial Q1

首行写查询坐标，后续每行写类别和同维坐标。按给定数值直接比较，求最近类别。

~~~text
6.1 3 4.6 1.4
A 4.4 2.9 1.4 .2
B 5.6 3 4.5 1.5
~~~

### C05　03 Tutorial Q3(b,c) · 改 k=3 做 (a)

首行写 k，之后每行写类别和非负距离。比较普通票与 1/d 票。等距按原行序截取，遇零距离时加权票只让选中的精确匹配等票表决，总票同分列出并列。

~~~text
4
over 1.5
under 2.8
over 1.8
under 2.9
under 2.2
under 3
under 2.4
over 3.2
over 3.6
~~~

### C06　Review Q3(a)

首行为列名，最后一列是标签。属性均视作离散取值。算父熵、各分支、IG，选根节点。

~~~text
Stars Pool Beach Gym Book
2 N N Y no
2 Y N N yes
3 N Y N no
3 Y N Y no
3 N N N no
3 Y Y Y yes
4 Y Y Y yes
~~~

### C07　Review Q4(a)

首行是属性名和目标名，第二行仅写查询的属性值，余下每行是带标签训练样本。不平滑。求先验、条件概率、后验与预测。Price 表示 Price>1k。

~~~text
Drive Screen Weight Price Buy
HDD 15 Medium No
SSD 15 Medium No Yes
SSD 13 Medium No Yes
HDD 15 Medium Yes No
SSD 11 Light No No
HDD 15 Heavy Yes No
HDD 15 Heavy No No
SSD 15 Heavy Yes Yes
SSD 13 Heavy No No
HDD 13 Medium No Yes
~~~

### C08　Review Q2(a)

一行输入 x 均值、y 均值、斜率、SSE、SSR。写带截距的拟合线，分解变异并求 R²。原题 x 为温度 °C，y 为电阻 Ω。

~~~text
75.325 19.5074 .1021 1.6123 38.2648
~~~

### C09　07 Regression Tutorial Q1 · Hubble CSV

首行为待预测 x，之后每行 x y。带截距，双尾 α=0.05，求回归线、r、R²、斜率检验和预测。原题距离 Mpc，速度 km/s，与题给斜率 73 比较。

~~~text
.613
0.032 170
0.034 290
0.214 -130
0.263 -70
0.275 -185
0.275 -220
0.45 200
0.5 290
0.5 270
0.63 200
0.8 300
0.9 -30
0.9 650
0.9 150
0.9 500
1.0 920
1.1 450
1.1 500
1.4 500
1.7 960
2.0 500
2.0 850
2.0 800
2.0 1090
~~~

### C10　07 Regression Tutorial Q3 · 手算版

首行 b₀ b₁ α，之后每行 x y。按 J=Σ(ŷ−y)²/(2n) 做一轮整批同步更新。原数据沿用 Q3，初值自行设为零。

~~~text
0 0 .01
0.032 170
0.034 290
0.214 -130
0.263 -70
0.275 -185
0.275 -220
0.45 200
0.5 290
0.5 270
0.63 200
0.8 300
0.9 -30
0.9 650
0.9 150
0.9 500
1.0 920
1.1 450
1.1 500
1.4 500
1.7 960
2.0 500
2.0 850
2.0 800
2.0 1090
~~~

### C11　练习 · 系数取 Regression p.29，x 自拟

一行输入 b₀ b₁ x，求事件概率、odds 与 x 增加一单位的优势倍数。

~~~text
-15.2459 1.0336 15
~~~

### C12　Neural Networks pp.16–19 · 损失为加练

首行两个输入，接着三行依次是 h₁、h₂、输出节点的两权重和偏置。末行是真值 0/1。全用 sigmoid，p≥0.5 判 1，求预测和单例交叉熵。

~~~text
1 0
3.7 3.7 -1.5
2.9 2.9 -4.5
4.5 -5.2 -2
1
~~~

### C13　Ensembles p.13

每行写模型预测类别、验证准确率（0 到 1）。分别求普通票和按准确率归一化的加权票。

~~~text
1 .52
0 1
1 .57
1 .55
0 .95
~~~

### C14　练习 · Dimension Reduction pp.31–33

每行写两个坐标。按样本协方差除以 n−1，仅中心化，求第一主轴、投影和保留率。反向等价。

~~~text
1 2
2 1
3 4
4 3
~~~

### C15　Review Q4(b)

首行是待分配的新点，后面每行是簇名和坐标。按原分组算均值和 SSE，再比较新点到各中心的欧氏距离。新点不计入原 SSE。

~~~text
6 2.25 4.6 1.6
C2 6.3 2.5 5 1.9
C1 4.6 3.4 1.4 .3
C1 5.4 3.9 1.7 .4
C2 6.7 3 5.2 2.3
C2 6.7 3.3 5.7 2.5
C1 5 3.6 1.4 .2
~~~

### C16　20 Tutorial Q2

每行写簇名和坐标，只能有两个簇。求全部跨簇欧氏距离，再求三种 linkage。原表顺序为 x₁、x₂、x₃。

~~~text
C1 1.3 1.5
C2 .5 2.4
C1 0 3
~~~

### C17　20 Tutorial Q3

首行 single、complete 或 average。余下为完整对称非负距离矩阵，对角线 0，最多 12 点。并列取当前上三角行序第一对，给出每轮矩阵和合并高度。

~~~text
single
0 2 6 10 9
2 0 5 9 8
6 5 0 4 5
10 9 4 0 3
9 8 5 3 0
~~~

### C18　练习 · Clustering II pp.22–23

每行写簇名和坐标，使用欧氏距离。a 排除自己，b 先按其他簇分别平均再取最小。单人簇或 a=b=0 记 0。

~~~text
A 0
A 2
B 7
B 9
C 15
C 16
~~~

### C19　03 Tutorial Q2

首行为各列规则。cat 表示同 0 异 1，ord:等级数 用等级差除以等级数，最小:最大 用极差归一化。第二行查询，之后每行类别和属性值。按列求差再加总。原题 Meal 的 None 至 Full 编为 1 至 4。

~~~text
cat 50:150 1:16 ord:4 20:230
male 70 1 2 30
over female 60 4 4 90
under male 75 2 4 60
~~~

### C20　练习 · Clustering I p.13

首行非负半径 τ，后续每行一个坐标向量。按输入顺序，最近距离≤τ 就加入，平局取较早首领。首领不移动。

~~~text
2
0 0
1 0
3 0
5 0
~~~

### C21　练习 · Ensembles pp.9–10

一行输入原样本数 n 和有放回抽取次数 m。求某行未出现概率、不同样本期望比例及期望数量。

~~~text
100 100
~~~

### C22　Evaluation Tutorial Q2

每行第一列为真值，其余列分别是各模型的预测。1 表示 spam，0 表示 non-spam。原题模型顺序为 kNN、J48、SVM。比较各模型 Accuracy 和 spam 的 Precision。

~~~text
1 1 1 1
0 0 1 0
1 0 0 1
0 0 0 0
1 1 1 1
0 0 0 0
0 1 1 0
0 0 1 1
1 1 0 1
1 1 0 0
1 0 0 1
1 1 1 1
~~~

### C23　20 Tutorial Q1 · 全量迭代加练

每行是初始簇名和坐标。按列求初始中心，再统一分配、更新，直到成员不变。等距按簇名排序取首个，空簇保留旧中心。最多 30 轮。

~~~text
C1 5.1 3.8 1.6 .2
C2 4.6 3.2 1.4 .2
C1 5.3 3.7 1.5 .2
C2 5 3.3 1.4 .2
C2 7 3.2 4.7 1.4
C2 6.4 3.2 4.5 1.5
C1 6.9 3.1 4.9 1.5
C1 5.5 2.3 4 1.3
C2 6.5 2.8 4.6 1.5
C2 5.7 2.8 4.5 1.3
~~~

### T01　Evaluation Tutorial Q1 · A=Pass，B=Fail

写两行，真实 A、B，列为预测 A、B。求两类指标、总体准确率和均衡指标。

~~~text
407 93
108 160
~~~

### T02　03 Tutorial Q3(a)

首行写 k，之后每行写类别和非负距离。比较普通票与 1/d 票。等距按原行序截取，遇零距离时加权票只让选中的精确匹配等票表决，总票同分列出并列。

~~~text
3
over 1.5
under 2.8
over 1.8
under 2.9
under 2.2
under 3
under 2.4
over 3.2
over 3.6
~~~

### T03　05 Tutorial Q1 · 晒伤，另问 blonde average heavy no

首行为列名，最后一列是标签。属性均视作离散取值。算父熵、各分支、IG，选根节点。

~~~text
Hair Height Build Lotion Result
blonde average light no burn
blonde tall average yes none
brown short average yes none
blonde short average no burn
red average heavy no burn
brown tall heavy no none
brown average heavy no none
brown short light yes none
~~~

### T04　05 Tutorial Q2 · 贷款风险

首行为列名，最后一列是标签。属性均视作离散取值。算父熵、各分支、IG，选根节点。

~~~text
Credit Debt Income Risk
bad low 0to30 high
bad high 30to60 high
bad low 0to30 high
unknown high 30to60 high
unknown high 0to30 high
good high 0to30 high
bad low over60 medium
unknown low 30to60 medium
good high 30to60 medium
unknown low over60 low
unknown low over60 low
good low over60 low
good high over60 low
good high over60 low
~~~

### T05　07 Naïve Bayes Q1 X1 · H/M/L 为雨量高/中/低

首行是属性名和目标名，第二行仅写查询的属性值，余下每行是带标签训练样本。不平滑。求先验、条件概率、后验与预测。Price 表示 Price>1k。

~~~text
RR RT Temp Wind Sun Swim
H M Warm Light Some
M M Warm Light Some Yes
L M Warm Moderate None No
M M Cold Gale None No
M M Warm Light None Yes
M L Cold Light Some No
H L Cold Moderate Some Yes
L L Cold Moderate Some No
M M Cold Gale Some No
H H Warm Moderate None Yes
L L Cold Light Some No
~~~

### T06　07 Naïve Bayes Q1 X2 · H/M/L 为雨量高/中/低

首行是属性名和目标名，第二行仅写查询的属性值，余下每行是带标签训练样本。不平滑。求先验、条件概率、后验与预测。Price 表示 Price>1k。

~~~text
RR RT Temp Wind Sun Swim
L M Warm Light Some
M M Warm Light Some Yes
L M Warm Moderate None No
M M Cold Gale None No
M M Warm Light None Yes
M L Cold Light Some No
H L Cold Moderate Some Yes
L L Cold Moderate Some No
M M Cold Gale Some No
H H Warm Moderate None Yes
L L Cold Light Some No
~~~

### T07　07 Naïve Bayes Q2 · 晒伤

首行是属性名和目标名，第二行仅写查询的属性值，余下每行是带标签训练样本。不平滑。求先验、条件概率、后验与预测。Price 表示 Price>1k。

~~~text
Hair Height Build Lotion Result
blonde average heavy no
blonde average light no burn
blonde tall average yes none
brown short average yes none
blonde short average no burn
red average heavy no burn
brown tall heavy no none
brown average heavy no none
brown short light yes none
~~~

### T08　07 Naïve Bayes Q3 · 贷款风险

首行是属性名和目标名，第二行仅写查询的属性值，余下每行是带标签训练样本。不平滑。求先验、条件概率、后验与预测。Price 表示 Price>1k。

~~~text
Credit Debt Income Risk
bad low 30to60
bad low 0to30 high
bad high 30to60 high
bad low 0to30 high
unknown high 30to60 high
unknown high 0to30 high
good high 0to30 high
bad low over60 medium
unknown low 30to60 medium
good high 30to60 medium
unknown low over60 low
unknown low over60 low
good low over60 low
good high over60 low
good high over60 low
~~~

### T09　20 Tutorial Q1 · 用原分组重新分配 x1

首行是待分配的新点，后面每行是簇名和坐标。按原分组算均值和 SSE，再比较新点到各中心的欧氏距离。新点不计入原 SSE。

~~~text
5.1 3.8 1.6 .2
C1 5.1 3.8 1.6 .2
C2 4.6 3.2 1.4 .2
C1 5.3 3.7 1.5 .2
C2 5 3.3 1.4 .2
C2 7 3.2 4.7 1.4
C2 6.4 3.2 4.5 1.5
C1 6.9 3.1 4.9 1.5
C1 5.5 2.3 4 1.3
C2 6.5 2.8 4.6 1.5
C2 5.7 2.8 4.5 1.3
~~~

### T10　20 Tutorial Q1 · 用同一轮中心重新分配 x10

首行是待分配的新点，后面每行是簇名和坐标。按原分组算均值和 SSE，再比较新点到各中心的欧氏距离。新点不计入原 SSE。

~~~text
5.7 2.8 4.5 1.3
C1 5.1 3.8 1.6 .2
C2 4.6 3.2 1.4 .2
C1 5.3 3.7 1.5 .2
C2 5 3.3 1.4 .2
C2 7 3.2 4.7 1.4
C2 6.4 3.2 4.5 1.5
C1 6.9 3.1 4.9 1.5
C1 5.5 2.3 4 1.3
C2 6.5 2.8 4.6 1.5
C2 5.7 2.8 4.5 1.3
~~~

### T11　03 Tutorial Q4 · 车况 Poor 至 Excellent 编为 1 至 4，Price 不参与

首行为各列规则。cat 表示同 0 异 1，ord:等级数 用等级差除以等级数，最小:最大 用极差归一化。第二行查询，之后每行类别和属性值。按列求差再加总。原题 Meal 的 None 至 Full 编为 1 至 4。

~~~text
cat cat 1000:3000 cat 1000:100000 ord:4
Ford Fiesta 1100 Petrol 65000 4
014 Citroen BX 1800 Diesel 37000 2
~~~

# 第四部分　例题和样卷解析

## 各站小例

**例题 01｜预估一辆二手车的售价、判断它是否售出、给车辆自动分组，分别是哪类任务？**　售价是连续数值，用 regression。是否售出是二分类 classification。没有预先指定的组名，只按相似度分组，用 clustering。

**例题 02｜样卷 Q2(b) 的 A 为什么 Precision 高于 Recall？**　看表里两种错误。误报 A 的量少于漏掉的 A，所以预测 A 的集合比真实 A 集合小，分子相同，前者的比例更高。完整代入见 C01。

**例题 03｜03 Tutorial Q3，为什么四人投票打平，加权后却能分出胜负？**　最近两人都投 over，另外两人投 under。按人头打平，按距离倒数，近的两人各自都比远的票重。见 C05。

**例题 04｜样卷 Q3(a)，Pool=N 的组对条件熵贡献多少？**　三家全是 no，标签纯，子熵为 0。Pool=Y 还混着两种标签，所以整个特征的 IG 并不等于父熵。见 C06。

**例题 05｜样卷 Q4(a)，计算 P(HDD∣Yes) 该看哪些行？**　只读 Buy=Yes 的四台，其中一台是 HDD，得 1/4。反过来统计所有 HDD 里的购买比例回答的是另一问。见 C07。

**例题 06｜Q2(a) 给均值和斜率，为什么够写出整条线？**　带截距的 OLS 线通过均值点，代入该点就只剩一个未知数。见 C08。完整散点题再练 C09。

**例题 07｜一层隐藏层的网络训练时从输出往回算，仍然是 feedforward 吗？**　是。前向连接的拓扑没有环，反向走的是求导过程。按课件的 XOR 权重练 C12。

**例题 08｜同一棵树原样复制很多份，再多数票，为什么没改善？**　每次预测完全一致，错处也一样。提高成员数没有增加互补性。看 C13 怎样让较少但更可靠的成员改变结果。

**例题 09｜两列单独看都没用，合起来能解释 XOR。单变量 Filter 为什么可能失败？**　逐列评分看不见交互作用，可能把两列都扔掉。Wrapper 可以评价组合，但贪心搜索也可能没走到这一对。算投影见 C14。

**例题 10｜样卷 Q4(b) 的 x₇ 要先加入两个簇再算两次均值吗？**　不用。中心由原来的六个样本决定，拿新点去比两次距离即可。见 C15。

**例题 11｜为什么两小组并成大组以后，average linkage 不能总是取两个旧距离的算术平均？**　人数多的一组贡献更多跨组点对，必须按成员数加权。下一轮可从原矩阵重新枚举。见 C17。

## 样卷逐题解析

只找到 Review 内一组完整编号的样题，没有可独立核验的历年正式卷或评分细则。第 2 页称 Autumn 2024，第 4 页展示 2024/25 考卷封面，内嵌题页却可见 UCD 2018/19 SAMPLE 及旧课号。按一组混合来源样题处理，年份归属未定，不能据此推断高频或把它拆成两年。样卷 Q1 有 10 问各 2 分，共 20 分，Q2–Q4 每题 15 分、每部分 5 分。以今年 40+30+30 的结构备考。下文保留原题号，英文题意精简转述，数据按原表录入。除 Q1(i) 标注推导外，答案要点据教师 Review 讲解整理，算式独立复算，英文模板为自拟，均非正式评分标准。

### Q1(a)　Cross validation · Review PDF p.13 · 样卷 2 分

单次切分可能刚好把难例集中在测试集。分 k 折轮流留出，每行测试一次，平均后对某一次划分的依赖更小。

**英文示范**　A single hold-out estimate can depend heavily on an unlucky split. In k-fold cross validation each fold is tested once using a model trained on the remaining folds. Averaging the results reduces dependence on any one split.

### Q1(b)　Activation function · Review PDF p.14 · 样卷 2 分

写 sigmoid 公式、形状、范围，再说明为什么需要非线性。

**英文示范**　The sigmoid function σ(z)=1/(1+exp(−z)) is S-shaped and maps finite inputs into (0,1). Its nonlinearity allows hidden layers to represent more than an affine transformation.

### Q1(c)　Conditional independence · Review PDF p.15 · 样卷 2 分

给定类之后，特征联合似然才拆为各项条件概率之积。举例说购买者内部的硬盘类型与重量按独立处理。

**英文示范**　Naïve Bayes assumes that the features are conditionally independent given the class. Thus the joint likelihood of the observed features for a class is the product of their individual class-conditional likelihoods.

### Q1(d)　Lazy vs eager · Review PDF p.16 · 样卷 2 分

比较何时学习、预测时要做什么，再判定网络属于 eager。

**英文示范**　A lazy learner such as kNN stores examples and defers most work until a query arrives. An eager learner fits a model in advance. A feedforward neural network is eager because training estimates weights and biases before prediction.

### Q1(e)　Cluster validation · Review PDF p.17 · 样卷 2 分

没标签也想选簇数。试多个 k，比较平均轮廓系数，选高峰并检查稳定性。

**英文示范**　To select k, run k-Means for several candidate values and compute the average silhouette width for each partition. A peak indicates a useful balance between cohesion and separation.

### Q1(f)　Random subspace · Review PDF p.18 · 样卷 2 分

小到丢关键信息会让单个成员不准。大到成员看同样的列就缺少多样性。两端都要答。

**英文示范**　A very small subspace may omit informative features and weaken individual classifiers. A very large subspace makes members similar, reducing diversity and the benefit of voting.

### Q1(g)　Feedforward architecture · Review PDF p.19 · 样卷 2 分

输入向输出单向传播，前向图无环。梯度可以反传。

**英文示范**　Signals flow from input through any hidden layers towards the output. There are no directed cycles in the forward connections. Backpropagation during training does not create recurrent connections.

### Q1(h)　Greedy wrappers · Review PDF p.20 · 样卷 2 分

一个从空集加列，另一个从全集删列。早期决定会限制后续候选，局部最优可能不同。

**英文示范**　Forward selection starts empty whereas backward elimination starts with all features. Greedy choices restrict subsequent candidates. Neither search guarantees a global optimum, so they may end with different subsets.

### Q1(i)　Information Gain · Review PDF p.7 · 推导，另见 05 Tutorial Solutions p.12 · 样卷 2 分

Review 有题干，未见单独解答页。用学号做例子，每个学生一支会制造零子熵，却无法预测新学号。

**英文示范**　Information Gain favours attributes with many distinct values. An identifier can isolate every training case and produce pure leaves, yet provide little predictive value for an unseen case.

### Q1(j)　Curse of dimensionality · Review PDF p.21 · 样卷 2 分

固定样本数下空间更稀疏，近邻判断更困难，计算负担更重。给出选原列和构造新轴两种办法。

**英文示范**　As dimensionality increases, a fixed sample covers the space more sparsely. Distance comparisons can become less informative and computation more expensive. Feature selection or projection onto fewer principal components can help.

### Q2(a)　OLS · coefficient of determination · Review PDF p.23 · 样卷 5 分

(i) 代入均值点求截距，斜率单位 Ω/°C。(ii) 总变异围绕真值均值，解释部分看拟合值偏离均值，剩余看每个点离线多远。(iii) 用解释量除以总量。原题分配 1+2+2。

**ŷ = 11.81672 + (0.1021)x · R² = 0.95957**

拟合线过均值点。总变异=解释部分+残差部分，R² 取解释部分的比例。总变异为零时未定义。

| 步骤 | 代入 | 结果 |
| --- | --- | --- |
| 截距 | 19.5074 − (0.1021) × 75.325 | 11.81672 |
| SST | 38.2648 + 1.6123 | 39.8771 |
| R² | 38.2648 / 39.8771 | 0.95957 |

**英文示范**　The fitted line is Ω̂ = 11.8167 + 0.1021T. With an intercept, SST = Σ(y−ȳ)² = SSR + SSE, where SSR = Σ(ŷ−ȳ)² and SSE = Σ(y−ŷ)². R² ≈ 0.9596, so the line explains about 95.96% of the observed variation in resistance.

### Q2(b)　Confusion matrix · Review PDF p.24 · 样卷 5 分

Review 解答指定行是真实 A、B，列是预测 A、B。先按列算 P，再按行算 R。只算 A 会漏半题。表中 F1 与 BAR 供加练。

**Accuracy = 590/800 = 73.75% · BAR 0.72596 · BER 0.27404**

按行找真实总数，按列找预测总数。换正类时对角线互换、两种错误互换。BAR 平均两行的召回率。分母为零标未定义。

| 正类 | TP | FP | FN | TN | P = TP / 预测正 | R = TP / 实际正 | F1 = 2TP / (2TP+FP+FN) | FPR |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A | 470 | 50 | 160 | 120 | 470/520 = 0.90385 | 470/630 = 0.74603 | 940/1150 = 0.81739 | 0.29412 |
| B | 120 | 160 | 50 | 470 | 120/280 = 0.42857 | 120/170 = 0.70588 | 240/450 = 0.53333 | 0.25397 |

**英文示范**　Using actual classes as rows, precision is 470/520 for A and 120/280 for B. Recall is 470/630 for A and 120/170 for B. Overall accuracy is 590/800 = 73.75%.

### Q2(c)　Choosing k · voting · Review PDF p.25 · 样卷 5 分

固定验证折比较多个 k，选验证表现最好者。说出等票与距离倒数票怎样合并。

**英文示范**　Compare candidate k values by cross validation on the training data and choose the best mean validation accuracy. Ordinary kNN gives each neighbour one vote. Weighted kNN sums weights such as 1/d for each class, giving closer neighbours more influence. Handle exact matches separately.

### Q3(a)　ID3 · best root · Review PDF p.26–30 · 样卷 5 分

目标 yes 有 3，no 有 4。Stars 按类别分支。以泳池为例，无泳池全 no，有泳池 3 yes、1 no，子熵只需计后一支。完整比较四列再下结论。

**H = 0.98523 bit · 根 Pool**

父类计数 4，3，总数 7。H=−Σp log₂p，零项跳过。每列汇总乘积，父熵减小计。若父熵为零直接停在纯叶；全零增益时无正增益。

| 属性 | 取值 | 计数 no/yes | 子熵 | 权重 | 乘积 |
| --- | --- | --- | --- | --- | --- |
| Stars | 2 | 1，1 | 1 | 2/7 | 0.28571 |
| Stars | 3 | 3，1 | 0.81128 | 4/7 | 0.46359 |
| Stars | 4 | 0，1 | 0 | 1/7 | 0 |
| Pool | N | 3，0 | 0 | 3/7 | 0 |
| Pool | Y | 1，3 | 0.81128 | 4/7 | 0.46359 |
| Beach | N | 3，1 | 0.81128 | 4/7 | 0.46359 |
| Beach | Y | 1，2 | 0.9183 | 3/7 | 0.39356 |
| Gym | Y | 2，2 | 1 | 4/7 | 0.57143 |
| Gym | N | 2，1 | 0.9183 | 3/7 | 0.39356 |

| 候选 | IG | 加权子熵 |
| --- | --- | --- |
| Stars | 0.23593 | 0.7493 |
| Pool | 0.52164 | 0.46359 |
| Beach | 0.12809 | 0.85714 |
| Gym | 0.02024 | 0.96498 |

**英文示范**　H(Book) ≈ 0.9852 bits. The gains for Stars, Pool, Beach and Gym are approximately 0.2359, 0.5216, 0.1281 and 0.0202. I would split on Pool because it gives the largest reduction in entropy.

### Q3(b)　Generalisation · error costs · Review PDF p.31 · 样卷 5 分

过拟合连噪声都学，欠拟合连主趋势也没学好。以垃圾邮件为正类，错拦录取通知可能比漏过广告代价大。例子为自拟，教师以筛查为例。

**英文示范**　Overfitting captures training noise and generalises poorly. Underfitting fails to capture the underlying pattern even in training. In spam filtering, a false positive could hide a job offer, while a false negative may merely let an advertisement through.

### Q3(c)　Hierarchical linkage · Review PDF p.32 · 样卷 5 分

把两簇之间所有跨簇点对列出来，分别取最小、平均、最大。按 Review 选 complete，补上最远点决定距离的原因。

**英文示范**　Single, average and complete linkage use the minimum, mean and maximum of all cross-cluster pairwise distances, respectively. Complete linkage is particularly sensitive to a distant outlier because one extreme pair can determine the distance.

### Q4(a)　Naïve Bayes · laptop · Review PDF p.33–34 · 样卷 5 分

先验 Yes 4/9，No 5/9。Yes 类的四项分别为 1/4、2/4、3/4、3/4。写出另一类，再归一化。Review 把中间数显示为 0.0312 和 0.0552，按原始分数保留精度得到 0.03125 和 0.05525。

**预测 Yes · Yes / No 后验 0.56561，0.43439**

属性行的分母是该类样本数。仅取匹配查询的行相乘，带一次先验，再除以各类分数之和 0.05525。

| 属性 | 取值 | Yes | No |
| --- | --- | --- | --- |
| 先验 | — | 4/9 | 5/9 |
| Drive | SSD | 3/4 | 2/5 |
| Drive | HDD | 1/4 | 3/5 |
| Screen | 15 | 2/4 | 3/5 |
| Screen | 13 | 2/4 | 1/5 |
| Screen | 11 | 0/4 | 1/5 |
| Weight | Medium | 3/4 | 1/5 |
| Weight | Light | 0/4 | 1/5 |
| Weight | Heavy | 1/4 | 3/5 |
| Price | No | 3/4 | 3/5 |
| Price | Yes | 1/4 | 2/5 |

| 类 | 先验 × 似然 | 原始分 | 后验 |
| --- | --- | --- | --- |
| Yes | 4/9 × 1/4 × 2/4 × 3/4 × 3/4 | 0.03125 | 0.56561 |
| No | 5/9 × 3/5 × 3/5 × 1/5 × 3/5 | 0.024 | 0.43439 |

**英文示范**　The unnormalised scores are 0.03125 for Yes and 0.024 for No. Normalising gives P(Yes given x) = 0.03125/0.05525 ≈ 0.5656. I predict that the laptop will be purchased.

### Q4(b)　Centroid · assignment · Review PDF p.35–37 · 样卷 5 分

每簇三行，每列除以三。距离保留全精度比较，最后答初始化敏感、可能只到局部最优。表中原 SSE 为额外练习。

**分到 C2 · 原 SSE = 1.40667**

每一列单独求组内均值。新点与各中心相减后平方求和再开根，选最近。

| 簇 | 成员 | 各列合计 | 除以人数 | 质心 μ | 成员到 μ 的 d² | 簇 SSE |
| --- | --- | --- | --- | --- | --- | --- |
| C1 | x2 x3 x6 | 15，10.9，4.5，0.9 | 3 | 5，3.63333，1.5，0.3 | 0.22444，0.28111，0.02111 | 0.52667 |
| C2 | x1 x4 x5 | 19.7，8.8，15.9，6.7 | 3 | 6.56667，2.93333，5.3，2.23333 | 0.46，0.03667，0.38333 | 0.88 |

| 簇 | 新点各维差² | 求和 | 距离 |
| --- | --- | --- | --- |
| C1 | 1，1.91361，9.61，1.69 | 14.21361 | 3.77009 |
| C2 | 0.32111，0.46694，0.49，0.40111 | 1.67917 | 1.29583 |

**英文示范**　The centroids are (5,3.6333,1.5,0.3) and (6.5667,2.9333,5.3,2.2333). The Euclidean distances are about 3.770 and 1.296, so x7 joins C2. The result depends on initialisation and may be only locally optimal.

### Q4(c)　Perceptron · loss · Review PDF p.38 · 样卷 5 分

先写加权和加偏置，过阈值才输出 1。再说明损失量化误差并指导训练。交叉熵使用概率输出，不能直接把硬阈值结果生搬进对数。

**英文示范**　A perceptron outputs 1 if wᵀx+b reaches a threshold and 0 otherwise. A cost function measures disagreement with targets and guides training. For binary probability predictions, the mean binary cross entropy is −Σ[yᵢ ln pᵢ+(1−yᵢ)ln(1−pᵢ)]/n.

## 计算题逐步解答

本节为代码按讲义方法复算。各表依输入顺序编号，原题未要求的输出供自测。

### C01　Review Q2(b)

**Accuracy = 590/800 = 73.75% · BAR 0.72596 · BER 0.27404**

按行找真实总数，按列找预测总数。换正类时对角线互换、两种错误互换。BAR 平均两行的召回率。分母为零标未定义。

| 正类 | TP | FP | FN | TN | P = TP / 预测正 | R = TP / 实际正 | F1 = 2TP / (2TP+FP+FN) | FPR |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A | 470 | 50 | 160 | 120 | 470/520 = 0.90385 | 470/630 = 0.74603 | 940/1150 = 0.81739 | 0.29412 |
| B | 120 | 160 | 50 | 470 | 120/280 = 0.42857 | 120/170 = 0.70588 | 240/450 = 0.53333 | 0.25397 |

### C02　Evaluation p.22 评分表 · 面积为加练

**AUC = 0.83929**

纵轴除以实际正数 7，横轴除以实际负数 8。相邻面积 = 横向增量 × 两端高度的平均值。

| θ（含等分排除） | TP | FP | FPR | TPR | 新增面积 |
| --- | --- | --- | --- | --- | --- |
| 0.99 | 0 | 0 | 0 | 0 | 0 |
| 0.9 | 1 | 0 | 0 | 0.14286 | 0 |
| 0.85 | 2 | 0 | 0 | 0.28571 | 0 |
| 0.8 | 2 | 1 | 0.125 | 0.28571 | 0.03571 |
| 0.7 | 3 | 1 | 0.125 | 0.42857 | 0 |
| 0.65 | 5 | 1 | 0.125 | 0.71429 | 0 |
| 0.6 | 5 | 2 | 0.25 | 0.71429 | 0.08929 |
| 0.45 | 6 | 2 | 0.25 | 0.85714 | 0 |
| 0.4 | 6 | 4 | 0.5 | 0.85714 | 0.21429 |
| 0.3 | 7 | 4 | 0.5 | 1 | 0 |
| 0.2 | 7 | 5 | 0.625 | 1 | 0.125 |
| 低于最低分 | 7 | 8 | 1 | 1 | 0.375 |

### C03　Evaluation Tutorial Q3

**折平均 68.22% · 汇总 68.22%**

每折正确数除以该折总数，再等权平均。汇总则合计后再除。各类汇总召回率依次为 0.57533，0.61467，0.813。

| 折 | 各类正确数 | 正确合计 | 总数 | Accuracy |
| --- | --- | --- | --- | --- |
| 1 | 82+82+164 | 328 | 500 | 0.656 |
| 2 | 81+102+176 | 359 | 500 | 0.718 |
| 3 | 99+97+160 | 356 | 500 | 0.712 |
| 4 | 81+102+148 | 331 | 500 | 0.662 |
| 5 | 94+99+148 | 341 | 500 | 0.682 |
| 6 | 97+91+162 | 350 | 500 | 0.7 |
| 7 | 81+94+148 | 323 | 500 | 0.646 |
| 8 | 76+79+181 | 336 | 500 | 0.672 |
| 9 | 76+97+160 | 333 | 500 | 0.666 |
| 10 | 96+79+179 | 354 | 500 | 0.708 |

### C04　03 Tutorial Q1

**1-NN → B**

从各列差的平方和开根，取最小距离对应行。

| 样本 | 类 | 各维差² | 平方和 | √平方和 |
| --- | --- | --- | --- | --- |
| x1 | A | 2.89，0.01，10.24，1.44 | 14.58 | 3.81838 |
| x2 | B | 0.25，0，0.01，0.01 | 0.27 | 0.51962 |

### C05　03 Tutorial Q3(b,c) · 改 k=3 做 (a)

**普通票 并列 over / under · 加权票 over**

只让前 k 个参与。正距离取倒数，有精确匹配时只合计精确匹配。

| 原序 | 预测类 | 距离 | 普通票 | 权重 |
| --- | --- | --- | --- | --- |
| 1 | over | 1.5 | 1 | 0.66667 |
| 3 | over | 1.8 | 1 | 0.55556 |
| 5 | under | 2.2 | 1 | 0.45455 |
| 7 | under | 2.4 | 1 | 0.41667 |
| 2 | under | 2.8 | 0 | 0 |
| 4 | under | 2.9 | 0 | 0 |
| 6 | under | 3 | 0 | 0 |
| 8 | over | 3.2 | 0 | 0 |
| 9 | over | 3.6 | 0 | 0 |

| 类 | 票数 | 权重合计 |
| --- | --- | --- |
| over | 2 | 1.22222 |
| under | 2 | 0.87121 |

### C06　Review Q3(a)

**H = 0.98523 bit · 根 Pool**

父类计数 4，3，总数 7。H=−Σp log₂p，零项跳过。每列汇总乘积，父熵减小计。若父熵为零直接停在纯叶；全零增益时无正增益。

| 属性 | 取值 | 计数 no/yes | 子熵 | 权重 | 乘积 |
| --- | --- | --- | --- | --- | --- |
| Stars | 2 | 1，1 | 1 | 2/7 | 0.28571 |
| Stars | 3 | 3，1 | 0.81128 | 4/7 | 0.46359 |
| Stars | 4 | 0，1 | 0 | 1/7 | 0 |
| Pool | N | 3，0 | 0 | 3/7 | 0 |
| Pool | Y | 1，3 | 0.81128 | 4/7 | 0.46359 |
| Beach | N | 3，1 | 0.81128 | 4/7 | 0.46359 |
| Beach | Y | 1，2 | 0.9183 | 3/7 | 0.39356 |
| Gym | Y | 2，2 | 1 | 4/7 | 0.57143 |
| Gym | N | 2，1 | 0.9183 | 3/7 | 0.39356 |

| 候选 | IG | 加权子熵 |
| --- | --- | --- |
| Stars | 0.23593 | 0.7493 |
| Pool | 0.52164 | 0.46359 |
| Beach | 0.12809 | 0.85714 |
| Gym | 0.02024 | 0.96498 |

### C07　Review Q4(a)

**预测 Yes · Yes / No 后验 0.56561，0.43439**

属性行的分母是该类样本数。仅取匹配查询的行相乘，带一次先验，再除以各类分数之和 0.05525。

| 属性 | 取值 | Yes | No |
| --- | --- | --- | --- |
| 先验 | — | 4/9 | 5/9 |
| Drive | SSD | 3/4 | 2/5 |
| Drive | HDD | 1/4 | 3/5 |
| Screen | 15 | 2/4 | 3/5 |
| Screen | 13 | 2/4 | 1/5 |
| Screen | 11 | 0/4 | 1/5 |
| Weight | Medium | 3/4 | 1/5 |
| Weight | Light | 0/4 | 1/5 |
| Weight | Heavy | 1/4 | 3/5 |
| Price | No | 3/4 | 3/5 |
| Price | Yes | 1/4 | 2/5 |

| 类 | 先验 × 似然 | 原始分 | 后验 |
| --- | --- | --- | --- |
| Yes | 4/9 × 1/4 × 2/4 × 3/4 × 3/4 | 0.03125 | 0.56561 |
| No | 5/9 × 3/5 × 3/5 × 1/5 × 3/5 | 0.024 | 0.43439 |

### C08　Review Q2(a)

**ŷ = 11.81672 + (0.1021)x · R² = 0.95957**

拟合线过均值点。总变异=解释部分+残差部分，R² 取解释部分的比例。总变异为零时未定义。

| 步骤 | 代入 | 结果 |
| --- | --- | --- |
| 截距 | 19.5074 − (0.1021) × 75.325 | 11.81672 |
| SST | 38.2648 + 1.6123 | 39.8771 |
| R² | 38.2648 / 39.8771 | 0.95957 |

### C09　07 Regression Tutorial Q1 · Hubble CSV

**ŷ = -40.78365 + (454.15844)x · R² = 0.62353 · 拒绝 H₀**

H₀ 为斜率等于零，备择为不等于零。用 |t| 与临界值比较。df 超过 30 时临界值采用渐近展开。原题斜率与 73 相差 381.15844 km/s/Mpc，明显偏高。预测单位 km/s。

| x | y | dx | dy | dx² | dx·dy | dy² | 残差² |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0.032 | 170 | -0.87937 | -203.125 | 0.7733 | 178.62305 | 41259.76563 | 38514.28975 |
| 0.034 | 290 | -0.87737 | -83.125 | 0.76979 | 72.9318 | 6909.76563 | 99440.74227 |
| 0.214 | -130 | -0.69737 | -503.125 | 0.48633 | 350.8668 | 253134.76563 | 34747.29275 |
| 0.263 | -70 | -0.64837 | -443.125 | 0.42039 | 287.31117 | 196359.76563 | 22099.8018 |
| 0.275 | -185 | -0.63637 | -558.125 | 0.40497 | 355.1768 | 311503.51563 | 72420.1502 |
| 0.275 | -220 | -0.63637 | -593.125 | 0.40497 | 377.44992 | 351797.26563 | 92482.84475 |
| 0.45 | 200 | -0.46137 | -173.125 | 0.21287 | 79.87555 | 29972.26563 | 1325.85928 |
| 0.5 | 290 | -0.41137 | -83.125 | 0.16923 | 34.19555 | 6909.76563 | 10754.60852 |
| 0.5 | 270 | -0.41137 | -103.125 | 0.16923 | 42.42305 | 10634.76563 | 7006.43137 |
| 0.63 | 200 | -0.28137 | -173.125 | 0.07917 | 48.71305 | 29972.26563 | 2055.36819 |
| 0.8 | 300 | -0.11137 | -73.125 | 0.0124 | 8.1443 | 5347.26563 | 508.19152 |
| 0.9 | -30 | -0.01137 | -403.125 | 0.00013 | 4.58555 | 162509.76563 | 158371.32408 |
| 0.9 | 650 | -0.01137 | 276.875 | 0.00013 | -3.14945 | 76659.76563 | 79547.15516 |
| 0.9 | 150 | -0.01137 | -223.125 | 0.00013 | 2.53805 | 49784.76563 | 47506.1029 |
| 0.9 | 500 | -0.01137 | 126.875 | 0.00013 | -1.4432 | 16097.26563 | 17434.83948 |
| 1 | 920 | 0.08863 | 546.875 | 0.00785 | 48.4668 | 299072.26563 | 256669.10156 |
| 1.1 | 450 | 0.18863 | 76.875 | 0.03558 | 14.50055 | 5909.76563 | 77.27528 |
| 1.1 | 500 | 0.18863 | 126.875 | 0.03558 | 23.9318 | 16097.26563 | 1698.21169 |
| 1.4 | 500 | 0.48862 | 126.875 | 0.23875 | 61.9943 | 16097.26563 | 9032.25341 |
| 1.7 | 960 | 0.78863 | 586.875 | 0.62193 | 462.8243 | 344422.26563 | 52310.23081 |
| 2 | 500 | 1.08862 | 126.875 | 1.1851 | 138.1193 | 16097.26563 | 135080.67718 |
| 2 | 850 | 1.08862 | 476.875 | 1.1851 | 519.13805 | 227409.76563 | 307.41425 |
| 2 | 800 | 1.08862 | 426.875 | 1.1851 | 464.7068 | 182222.26563 | 4560.73753 |
| 2 | 1090 | 1.08862 | 716.875 | 1.1851 | 780.40805 | 513909.76563 | 49491.46253 |

| 求什么 | 代入 | 结果 |
| --- | --- | --- |
| x̄，ȳ | 逐列求和 / 24 | 0.91137，373.125 |
| Sxx，Sxy，Syy | 中间三列合计 | 9.58329，4352.33187，3170090.625 |
| b₁ | 4352.33187 / 9.58329 | 454.15844 |
| b₀ | 373.125 − 454.15844 × 0.91137 | -40.78365 |
| r | Sxy / √(Sxx·Syy) | 0.78964 |
| SSE | 末列合计 | 1193442.36627 |
| SE | √(SSE / (22 × Sxx)) | 75.23711 |
| t | b₁ / SE | 6.03636 |
| 临界值近似 | 双尾 5% · df=22 | 2.07387 |
| 预测 | -40.78365 + 454.15844 × 0.613 | 237.61548 |

### C10　07 Regression Tutorial Q3 · 手算版

**新 b₀ = 3.73125 · 新 b₁ = 5.21404**

使用同一个旧预测计算两列。更新前 J=135654.6875，更新后 J=131585.25404。

| x | y | 旧 ŷ | δ = ŷ−y | δx |
| --- | --- | --- | --- | --- |
| 0.032 | 170 | 0 | -170 | -5.44 |
| 0.034 | 290 | 0 | -290 | -9.86 |
| 0.214 | -130 | 0 | 130 | 27.82 |
| 0.263 | -70 | 0 | 70 | 18.41 |
| 0.275 | -185 | 0 | 185 | 50.875 |
| 0.275 | -220 | 0 | 220 | 60.5 |
| 0.45 | 200 | 0 | -200 | -90 |
| 0.5 | 290 | 0 | -290 | -145 |
| 0.5 | 270 | 0 | -270 | -135 |
| 0.63 | 200 | 0 | -200 | -126 |
| 0.8 | 300 | 0 | -300 | -240 |
| 0.9 | -30 | 0 | 30 | 27 |
| 0.9 | 650 | 0 | -650 | -585 |
| 0.9 | 150 | 0 | -150 | -135 |
| 0.9 | 500 | 0 | -500 | -450 |
| 1 | 920 | 0 | -920 | -920 |
| 1.1 | 450 | 0 | -450 | -495 |
| 1.1 | 500 | 0 | -500 | -550 |
| 1.4 | 500 | 0 | -500 | -700 |
| 1.7 | 960 | 0 | -960 | -1632 |
| 2 | 500 | 0 | -500 | -1000 |
| 2 | 850 | 0 | -850 | -1700 |
| 2 | 800 | 0 | -800 | -1600 |
| 2 | 1090 | 0 | -1090 | -2180 |

| 参数 | 梯度和 | 除以 n | 旧值 − α × 梯度 | 新值 |
| --- | --- | --- | --- | --- |
| b₀ | -8955 | -373.125 | 0 − 0.01 × -373.125 | 3.73125 |
| b₁ | -12513.695 | -521.40396 | 0 − 0.01 × -521.40396 | 5.21404 |

### C11　练习 · 系数取 Regression p.29，x 自拟

**p = 0.56417 · OR = 2.81117**

其他量固定，x 增一单位，odds 乘上 OR。概率本身不会按这一倍数变化。

| 量 | 计算 | 值 |
| --- | --- | --- |
| z | -15.2459 + 1.0336 × 15 | 0.2581 |
| p | 1/(1+exp(−z)) | 0.56417 |
| odds | exp(z) | 1.29447 |
| OR | exp(1.0336) | 2.81117 |

### C12　Neural Networks pp.16–19 · 损失为加练

**p = 0.76452 → 1 · loss = 0.26851**

隐藏层用激活后的值传给下一层。真值 1，所以用 −ln p。

| 节点 | 输入 | 权重乘输入 + 偏置 | z | σ(z) |
| --- | --- | --- | --- | --- |
| h₁ | 1，0 | 3.7 × 1 + 3.7 × 0 + (-1.5) | 2.2 | 0.90025 |
| h₂ | 1，0 | 2.9 × 1 + 2.9 × 0 + (-4.5) | -1.6 | 0.16798 |
| 输出 | 0.90025，0.16798 | 4.5 × 0.90025 + -5.2 × 0.16798 + (-2) | 1.17762 | 0.76452 |

### C13　Ensembles p.13

**普通票 1 · 加权票 0**

每个准确率除以总和 3.59，按预测类别加起来比大小。

| 原序 | 预测类 | 准确率 | 普通票 | 权重 |
| --- | --- | --- | --- | --- |
| 1 | 1 | 0.52 | 1 | 0.14485 |
| 2 | 0 | 1 | 1 | 0.27855 |
| 3 | 1 | 0.57 | 1 | 0.15877 |
| 4 | 1 | 0.55 | 1 | 0.1532 |
| 5 | 0 | 0.95 | 1 | 0.26462 |

| 类 | 票数 | 权重合计 |
| --- | --- | --- |
| 1 | 3 | 0.45682 |
| 0 | 2 | 0.54318 |

### C14　练习 · Dimension Reduction pp.31–33

**PC1 保留率 80%**

θ=atan2(2Cxy,Cxx−Cyy)/2，投影取中心化向量和单位方向的内积。保留率=λ₁/(λ₁+λ₂)。

| 量 | 计算 | 结果 |
| --- | --- | --- |
| 均值 | 各列合计 / n | 2.5，2.5 |
| Cxx，Cxy，Cyy | Σ(dx², dx·dy, dy²) / 3 | 1.66667，1，1.66667 |
| λ₁，λ₂ | (Cxx+Cyy ± √((Cxx−Cyy)²+4Cxy²))/2 | 2.66667，0.66667 |
| 第一主轴 | 单位化方向 (cos θ, sin θ) | 0.70711，0.70711 |

| dx | dy | dx² | dx·dy | dy² | PC1 投影 |
| --- | --- | --- | --- | --- | --- |
| -1.5 | -0.5 | 2.25 | 0.75 | 0.25 | -1.41421 |
| -0.5 | -1.5 | 0.25 | 0.75 | 2.25 | -1.41421 |
| 0.5 | 1.5 | 0.25 | 0.75 | 2.25 | 1.41421 |
| 1.5 | 0.5 | 2.25 | 0.75 | 0.25 | 1.41421 |

### C15　Review Q4(b)

**分到 C2 · 原 SSE = 1.40667**

每一列单独求组内均值。新点与各中心相减后平方求和再开根，选最近。

| 簇 | 成员 | 各列合计 | 除以人数 | 质心 μ | 成员到 μ 的 d² | 簇 SSE |
| --- | --- | --- | --- | --- | --- | --- |
| C1 | x2 x3 x6 | 15，10.9，4.5，0.9 | 3 | 5，3.63333，1.5，0.3 | 0.22444，0.28111，0.02111 | 0.52667 |
| C2 | x1 x4 x5 | 19.7，8.8，15.9，6.7 | 3 | 6.56667，2.93333，5.3，2.23333 | 0.46，0.03667，0.38333 | 0.88 |

| 簇 | 新点各维差² | 求和 | 距离 |
| --- | --- | --- | --- |
| C1 | 1，1.91361，9.61，1.69 | 14.21361 | 3.77009 |
| C2 | 0.32111，0.46694，0.49，0.40111 | 1.67917 | 1.29583 |

### C16　20 Tutorial Q2

**Single / Complete / Average = 0.78102，1.20416，0.99259**

依次取最小值、最大值、总和除以跨簇点对数 2。

| 跨簇点对 | 各维差² | 和 | 距离 |
| --- | --- | --- | --- |
| x1 ↔ x2 | 0.64，0.81 | 1.45 | 1.20416 |
| x3 ↔ x2 | 0.25，0.36 | 0.61 | 0.78102 |

### C17　20 Tutorial Q3

**合并高度 2，3，4，5**

每轮找最小非对角项。合并后和剩余各簇按原始跨簇点对的最小值重算。按末表从下往上画合并节点。

| 第 1 轮 | {1} | {2} | {3} | {4} | {5} |
| --- | --- | --- | --- | --- | --- |
| {1} | 0 | 2 | 6 | 10 | 9 |
| {2} | 2 | 0 | 5 | 9 | 8 |
| {3} | 6 | 5 | 0 | 4 | 5 |
| {4} | 10 | 9 | 4 | 0 | 3 |
| {5} | 9 | 8 | 5 | 3 | 0 |

| 第 2 轮 | {1,2} | {3} | {4} | {5} |
| --- | --- | --- | --- | --- |
| {1,2} | 0 | 5 | 9 | 8 |
| {3} | 5 | 0 | 4 | 5 |
| {4} | 9 | 4 | 0 | 3 |
| {5} | 8 | 5 | 3 | 0 |

| 第 3 轮 | {1,2} | {3} | {4,5} |
| --- | --- | --- | --- |
| {1,2} | 0 | 5 | 8 |
| {3} | 5 | 0 | 4 |
| {4,5} | 8 | 4 | 0 |

| 第 4 轮 | {1,2} | {3,4,5} |
| --- | --- | --- |
| {1,2} | 0 | 5 |
| {3,4,5} | 5 | 0 |

| 轮次 | 左枝 | 右枝 | 合并高度 |
| --- | --- | --- | --- |
| 1 | {1} | {2} | 2 |
| 2 | {4} | {5} | 3 |
| 3 | {3} | {4,5} | 4 |
| 4 | {1,2} | {3,4,5} | 5 |

### C18　练习 · Clustering II pp.22–23

**ASW = 0.7513**

逐点求 (b−a)/max(a,b)，再对全部点等权平均。负值表示另一组平均更近。

| 点 | 簇 | 同簇其余距离 | a | 竞争簇均距 | b | s |
| --- | --- | --- | --- | --- | --- | --- |
| x1 | A | 2 | 2 | B 8 / C 15.5 | 8 | 0.75 |
| x2 | A | 2 | 2 | B 6 / C 13.5 | 6 | 0.66667 |
| x3 | B | 2 | 2 | A 6 / C 8.5 | 6 | 0.66667 |
| x4 | B | 2 | 2 | A 8 / C 6.5 | 6.5 | 0.69231 |
| x5 | C | 1 | 1 | A 14 / B 7 | 7 | 0.85714 |
| x6 | C | 1 | 1 | A 15 / B 8 | 8 | 0.875 |

### C19　03 Tutorial Q2

**最近类别 under**

类别的处理值已是与查询的差异指示。数值用 (x−min)/(max−min)，等级用 rank/总等级数。原解 p.7 把第二条 Amount 的 1/15 写成 0.667，应为约 0.06667，分类不变。

| 样本 | 处理后各列 | 各列绝对差 | 总距离 |
| --- | --- | --- | --- |
| 查询 | 0，0.2，0，0.5，0.04762 | — | — |
| over | 1，0.1，0.2，1，0.33333 | 1，0.1，0.2，0.5，0.28571 | 2.08571 |
| under | 0，0.25，0.06667，1，0.19048 | 0，0.05，0.06667，0.5，0.14286 | 0.75952 |

### C20　练习 · Clustering I p.13

**分组序列 1，1，2，2**

逐行处理。组的第一个点固定为首领，等于阈值时也接纳。

| 序号 | 到当前首领的距离 | 最近距离 | 动作 | 组 |
| --- | --- | --- | --- | --- |
| 1 | — | — | 新建 | 1 |
| 2 | 1 | 1 | 加入 | 1 |
| 3 | 3 | 3 | 新建 | 2 |
| 4 | 5，2 | 2 | 加入 | 2 |

### C21　练习 · Ensembles pp.9–10

**期望覆盖率 63.39677%**

有放回使每次抽取独立。不同样本数的期望可为小数，不取整。

| 量 | 代入 | 结果 |
| --- | --- | --- |
| 单次未抽到 | 1−1/100 | 0.99 |
| 始终未抽到 | (1−1/100)^100 | 0.36603 |
| 至少一次 | 1−上式 | 0.63397 |
| 不同样本期望数 | 100 × 覆盖率 | 63.39677 |

### C22　Evaluation Tutorial Q2

**Accuracy 最佳 模型 3 · Precision 最佳 模型 3**

逐行用真值对预测，给每个模型各建一张四格表。准确率除总行数，查准率只除该列预测为 1 的行数。

| 行 | 真值 | 模型 1 | 模型 2 | 模型 3 |
| --- | --- | --- | --- | --- |
| 1 | 1 | TP | TP | TP |
| 2 | 0 | TN | FP | TN |
| 3 | 1 | FN | FN | TP |
| 4 | 0 | TN | TN | TN |
| 5 | 1 | TP | TP | TP |
| 6 | 0 | TN | TN | TN |
| 7 | 0 | FP | FP | TN |
| 8 | 0 | TN | FP | FP |
| 9 | 1 | TP | FN | TP |
| 10 | 1 | TP | FN | FN |
| 11 | 1 | FN | FN | TP |
| 12 | 1 | TP | TP | TP |

| 模型 | TP | FP | FN | TN | Accuracy | Precision |
| --- | --- | --- | --- | --- | --- | --- |
| 模型 1 | 5 | 1 | 2 | 4 | 9/12 = 0.75 | 5/6 = 0.83333 |
| 模型 2 | 3 | 3 | 4 | 2 | 5/12 = 0.41667 | 3/6 = 0.5 |
| 模型 3 | 6 | 1 | 1 | 4 | 10/12 = 0.83333 | 6/7 = 0.85714 |

### C23　20 Tutorial Q1 · 全量迭代加练

**成员稳定 · 2 轮 · SSE = 3.5425**

每轮距离都使用该轮开头的中心。所有点都选完最近簇，再更新中心和组内平方和。

| 第 1 轮 | 中心 | 当前 SSE 合计 |
| --- | --- | --- |
| C1 | 5.7，3.225，3，0.8 | 33.80583 |
| C2 | 5.86667，3.08333，3.51667，1.01667 | — |

| 样本 | 原组 | 到 C1 | 到 C2 | 新组 |
| --- | --- | --- | --- | --- |
| x1 | C1 | 1.73512 | 2.3328 | C1 |
| x2 | C2 | 2.03239 | 2.60101 | C1 |
| x3 | C1 | 1.73079 | 2.33137 | C1 |
| x4 | C2 | 1.84814 | 2.43829 | C1 |
| x5 | C2 | 2.22275 | 1.6868 | C2 |
| x6 | C2 | 1.79739 | 1.22418 | C2 |
| x7 | C1 | 2.35704 | 1.79312 | C2 |
| x8 | C1 | 1.4648 | 1.03051 | C2 |
| x9 | C2 | 1.96739 | 1.37427 | C2 |
| x10 | C2 | 1.63726 | 1.07484 | C2 |

| 第 2 轮 | 中心 | 当前 SSE 合计 |
| --- | --- | --- |
| C1 | 5，3.5，1.475，0.2 | 3.5425 |
| C2 | 6.33333，2.9，4.53333，1.41667 | — |

| 样本 | 原组 | 到 C1 | 到 C2 | 新组 |
| --- | --- | --- | --- | --- |
| x1 | C1 | 0.34004 | 3.52361 | C1 |
| x2 | C1 | 0.50559 | 3.79374 | C1 |
| x3 | C1 | 0.36142 | 3.51982 | C1 |
| x4 | C1 | 0.2136 | 3.63811 | C1 |
| x5 | C2 | 3.99132 | 0.75 | C2 |
| x6 | C2 | 3.59035 | 0.32016 | C2 |
| x7 | C2 | 4.14616 | 0.70887 | C2 |
| x8 | C2 | 3.04559 | 1.16297 | C2 |
| x9 | C2 | 3.76771 | 0.22174 | C2 |
| x10 | C2 | 3.36758 | 0.65256 | C2 |

| 末轮簇 | 成员 | 更新后质心 |
| --- | --- | --- |
| C1 | x1 x2 x3 x4 | 5，3.5，1.475，0.2 |
| C2 | x5 x6 x7 x8 x9 x10 | 6.33333，2.9，4.53333，1.41667 |

### T01　Evaluation Tutorial Q1 · A=Pass，B=Fail

**Accuracy = 567/768 = 73.82813% · BAR 0.70551 · BER 0.29449**

按行找真实总数，按列找预测总数。换正类时对角线互换、两种错误互换。BAR 平均两行的召回率。分母为零标未定义。

| 正类 | TP | FP | FN | TN | P = TP / 预测正 | R = TP / 实际正 | F1 = 2TP / (2TP+FP+FN) | FPR |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A | 407 | 108 | 93 | 160 | 407/515 = 0.79029 | 407/500 = 0.814 | 814/1015 = 0.80197 | 0.40299 |
| B | 160 | 93 | 108 | 407 | 160/253 = 0.63241 | 160/268 = 0.59701 | 320/521 = 0.6142 | 0.186 |

### T02　03 Tutorial Q3(a)

**普通票 over · 加权票 over**

只让前 k 个参与。正距离取倒数，有精确匹配时只合计精确匹配。

| 原序 | 预测类 | 距离 | 普通票 | 权重 |
| --- | --- | --- | --- | --- |
| 1 | over | 1.5 | 1 | 0.66667 |
| 3 | over | 1.8 | 1 | 0.55556 |
| 5 | under | 2.2 | 1 | 0.45455 |
| 7 | under | 2.4 | 0 | 0 |
| 2 | under | 2.8 | 0 | 0 |
| 4 | under | 2.9 | 0 | 0 |
| 6 | under | 3 | 0 | 0 |
| 8 | over | 3.2 | 0 | 0 |
| 9 | over | 3.6 | 0 | 0 |

| 类 | 票数 | 权重合计 |
| --- | --- | --- |
| over | 2 | 1.22222 |
| under | 1 | 0.45455 |

### T03　05 Tutorial Q1 · 晒伤，另问 blonde average heavy no

**H = 0.95443 bit · 根 Hair**

父类计数 3，5，总数 8。H=−Σp log₂p，零项跳过。每列汇总乘积，父熵减小计。若父熵为零直接停在纯叶；全零增益时无正增益。 Hair=brown → none，red → burn。blonde 三行内 Lotion=no 两人均 burn，yes 一人 none，按 Lotion 切成纯叶，查询预测 burn。

| 属性 | 取值 | 计数 burn/none | 子熵 | 权重 | 乘积 |
| --- | --- | --- | --- | --- | --- |
| Hair | blonde | 2，1 | 0.9183 | 3/8 | 0.34436 |
| Hair | brown | 0，4 | 0 | 4/8 | 0 |
| Hair | red | 1，0 | 0 | 1/8 | 0 |
| Height | average | 2，1 | 0.9183 | 3/8 | 0.34436 |
| Height | tall | 0，2 | 0 | 2/8 | 0 |
| Height | short | 1，2 | 0.9183 | 3/8 | 0.34436 |
| Build | light | 1，1 | 1 | 2/8 | 0.25 |
| Build | average | 1，2 | 0.9183 | 3/8 | 0.34436 |
| Build | heavy | 1，2 | 0.9183 | 3/8 | 0.34436 |
| Lotion | no | 3，2 | 0.97095 | 5/8 | 0.60684 |
| Lotion | yes | 0，3 | 0 | 3/8 | 0 |

| 候选 | IG | 加权子熵 |
| --- | --- | --- |
| Hair | 0.61007 | 0.34436 |
| Height | 0.26571 | 0.68872 |
| Build | 0.01571 | 0.93872 |
| Lotion | 0.34759 | 0.60684 |

### T04　05 Tutorial Q2 · 贷款风险

**H = 1.53062 bit · 根 Income**

父类计数 6，3，5，总数 14。H=−Σp log₂p，零项跳过。每列汇总乘积，父熵减小计。若父熵为零直接停在纯叶；全零增益时无正增益。

| 属性 | 取值 | 计数 high/medium/low | 子熵 | 权重 | 乘积 |
| --- | --- | --- | --- | --- | --- |
| Credit | bad | 3，1，0 | 0.81128 | 4/14 | 0.23179 |
| Credit | unknown | 2，1，2 | 1.52193 | 5/14 | 0.54355 |
| Credit | good | 1，1，3 | 1.37095 | 5/14 | 0.48963 |
| Debt | low | 2，2，3 | 1.55666 | 7/14 | 0.77833 |
| Debt | high | 4，1，2 | 1.37878 | 7/14 | 0.68939 |
| Income | 0to30 | 4，0，0 | 0 | 4/14 | 0 |
| Income | 30to60 | 2，2，0 | 1 | 4/14 | 0.28571 |
| Income | over60 | 0，1，5 | 0.65002 | 6/14 | 0.27858 |

| 候选 | IG | 加权子熵 |
| --- | --- | --- |
| Credit | 0.26565 | 1.26496 |
| Debt | 0.0629 | 1.46772 |
| Income | 0.96632 | 0.5643 |

### T05　07 Naïve Bayes Q1 X1 · H/M/L 为雨量高/中/低

**预测 Yes · Yes / No 后验 1，0**

属性行的分母是该类样本数。仅取匹配查询的行相乘，带一次先验，再除以各类分数之和 0.01875。

| 属性 | 取值 | Yes | No |
| --- | --- | --- | --- |
| 先验 | — | 4/10 | 6/10 |
| RR | M | 2/4 | 3/6 |
| RR | L | 0/4 | 3/6 |
| RR | H | 2/4 | 0/6 |
| RT | M | 2/4 | 3/6 |
| RT | L | 1/4 | 3/6 |
| RT | H | 1/4 | 0/6 |
| Temp | Warm | 3/4 | 1/6 |
| Temp | Cold | 1/4 | 5/6 |
| Wind | Light | 2/4 | 2/6 |
| Wind | Moderate | 2/4 | 2/6 |
| Wind | Gale | 0/4 | 2/6 |
| Sun | Some | 2/4 | 4/6 |
| Sun | None | 2/4 | 2/6 |

| 类 | 先验 × 似然 | 原始分 | 后验 |
| --- | --- | --- | --- |
| Yes | 4/10 × 2/4 × 2/4 × 3/4 × 2/4 × 2/4 | 0.01875 | 1 |
| No | 6/10 × 0/6 × 3/6 × 1/6 × 2/6 × 4/6 | 0 | 0 |

### T06　07 Naïve Bayes Q1 X2 · H/M/L 为雨量高/中/低

**预测 No · Yes / No 后验 0，1**

属性行的分母是该类样本数。仅取匹配查询的行相乘，带一次先验，再除以各类分数之和 0.00556。

| 属性 | 取值 | Yes | No |
| --- | --- | --- | --- |
| 先验 | — | 4/10 | 6/10 |
| RR | M | 2/4 | 3/6 |
| RR | L | 0/4 | 3/6 |
| RR | H | 2/4 | 0/6 |
| RT | M | 2/4 | 3/6 |
| RT | L | 1/4 | 3/6 |
| RT | H | 1/4 | 0/6 |
| Temp | Warm | 3/4 | 1/6 |
| Temp | Cold | 1/4 | 5/6 |
| Wind | Light | 2/4 | 2/6 |
| Wind | Moderate | 2/4 | 2/6 |
| Wind | Gale | 0/4 | 2/6 |
| Sun | Some | 2/4 | 4/6 |
| Sun | None | 2/4 | 2/6 |

| 类 | 先验 × 似然 | 原始分 | 后验 |
| --- | --- | --- | --- |
| Yes | 4/10 × 0/4 × 2/4 × 3/4 × 2/4 × 2/4 | 0 | 0 |
| No | 6/10 × 3/6 × 3/6 × 1/6 × 2/6 × 4/6 | 0.00556 | 1 |

### T07　07 Naïve Bayes Q2 · 晒伤

**预测 burn · burn / none 后验 0.93284，0.06716**

属性行的分母是该类样本数。仅取匹配查询的行相乘，带一次先验，再除以各类分数之和 0.05956。

| 属性 | 取值 | burn | none |
| --- | --- | --- | --- |
| 先验 | — | 3/8 | 5/8 |
| Hair | blonde | 2/3 | 1/5 |
| Hair | brown | 0/3 | 4/5 |
| Hair | red | 1/3 | 0/5 |
| Height | average | 2/3 | 1/5 |
| Height | tall | 0/3 | 2/5 |
| Height | short | 1/3 | 2/5 |
| Build | light | 1/3 | 1/5 |
| Build | average | 1/3 | 2/5 |
| Build | heavy | 1/3 | 2/5 |
| Lotion | no | 3/3 | 2/5 |
| Lotion | yes | 0/3 | 3/5 |

| 类 | 先验 × 似然 | 原始分 | 后验 |
| --- | --- | --- | --- |
| burn | 3/8 × 2/3 × 2/3 × 1/3 × 3/3 | 0.05556 | 0.93284 |
| none | 5/8 × 1/5 × 1/5 × 2/5 × 2/5 | 0.004 | 0.06716 |

### T08　07 Naïve Bayes Q3 · 贷款风险

**预测 medium · high / medium / low 后验 0.42857，0.57143，0**

属性行的分母是该类样本数。仅取匹配查询的行相乘，带一次先验，再除以各类分数之和 0.05556。

| 属性 | 取值 | high | medium | low |
| --- | --- | --- | --- | --- |
| 先验 | — | 6/14 | 3/14 | 5/14 |
| Credit | bad | 3/6 | 1/3 | 0/5 |
| Credit | unknown | 2/6 | 1/3 | 2/5 |
| Credit | good | 1/6 | 1/3 | 3/5 |
| Debt | low | 2/6 | 2/3 | 3/5 |
| Debt | high | 4/6 | 1/3 | 2/5 |
| Income | 0to30 | 4/6 | 0/3 | 0/5 |
| Income | 30to60 | 2/6 | 2/3 | 0/5 |
| Income | over60 | 0/6 | 1/3 | 5/5 |

| 类 | 先验 × 似然 | 原始分 | 后验 |
| --- | --- | --- | --- |
| high | 6/14 × 3/6 × 2/6 × 2/6 | 0.02381 | 0.42857 |
| medium | 3/14 × 1/3 × 2/3 × 2/3 | 0.03175 | 0.57143 |
| low | 5/14 × 0/5 × 3/5 × 0/5 | 0 | 0 |

### T09　20 Tutorial Q1 · 用原分组重新分配 x1

**分到 C1 · 原 SSE = 33.80583**

每一列单独求组内均值。新点与各中心相减后平方求和再开根，选最近。

| 簇 | 成员 | 各列合计 | 除以人数 | 质心 μ | 成员到 μ 的 d² | 簇 SSE |
| --- | --- | --- | --- | --- | --- | --- |
| C1 | x1 x3 x7 x8 | 22.8，12.9，12，3.2 | 4 | 5.7，3.225，3，0.8 | 3.01063，2.99563，5.55563，2.14562 | 13.7075 |
| C2 | x2 x4 x5 x6 x9 x10 | 35.2，18.5，21.1，6.1 | 6 | 5.86667，3.08333，3.51667，1.01667 | 6.76528，5.94528，2.84528，1.49861，1.88861，1.15528 | 20.09833 |

| 簇 | 新点各维差² | 求和 | 距离 |
| --- | --- | --- | --- |
| C1 | 0.36，0.33063，1.96，0.36 | 3.01063 | 1.73512 |
| C2 | 0.58778，0.51361，3.67361，0.66694 | 5.44194 | 2.3328 |

### T10　20 Tutorial Q1 · 用同一轮中心重新分配 x10

**分到 C2 · 原 SSE = 33.80583**

每一列单独求组内均值。新点与各中心相减后平方求和再开根，选最近。

| 簇 | 成员 | 各列合计 | 除以人数 | 质心 μ | 成员到 μ 的 d² | 簇 SSE |
| --- | --- | --- | --- | --- | --- | --- |
| C1 | x1 x3 x7 x8 | 22.8，12.9，12，3.2 | 4 | 5.7，3.225，3，0.8 | 3.01063，2.99563，5.55563，2.14562 | 13.7075 |
| C2 | x2 x4 x5 x6 x9 x10 | 35.2，18.5，21.1，6.1 | 6 | 5.86667，3.08333，3.51667，1.01667 | 6.76528，5.94528，2.84528，1.49861，1.88861，1.15528 | 20.09833 |

| 簇 | 新点各维差² | 求和 | 距离 |
| --- | --- | --- | --- |
| C1 | 7.889e-31，0.18062，2.25，0.25 | 2.68063 | 1.63726 |
| C2 | 0.02778，0.08028，0.96694，0.08028 | 1.15528 | 1.07484 |

### T11　03 Tutorial Q4 · 车况 Poor 至 Excellent 编为 1 至 4，Price 不参与

**最近类别 014**

类别的处理值已是与查询的差异指示。数值用 (x−min)/(max−min)，等级用 rank/总等级数。

| 样本 | 处理后各列 | 各列绝对差 | 总距离 |
| --- | --- | --- | --- |
| 查询 | 0，0，0.05，0，0.64646，1 | — | — |
| 014 | 1，1，0.4，1，0.36364，0.5 | 1，1，0.35，1，0.28283，0.5 | 4.13283 |

# 第五部分　选择题答案与逐项辨析

## 01　Learning from data

**01-01　B**　预测月租做哪种任务？

- A × Classification　这里没有预设租金档位。
- B ✓ Regression　金额有连续大小。
- C × Clustering　分组不会给具体金额。

> **详细解析**　判断任务类型先看目标变量（target）。月租是连续数值，可以比较大小、计算误差，所以是回归（regression）。分类（classification）的目标是事先定义好的离散类别，比如“贵/中/便宜”，题目没有给这种档位。聚类（clustering）是无监督学习，没有目标列，只能把相似的房子分到一组，不会输出具体金额。

**01-02　A**　监督学习靠什么信号？

- A ✓ Known targets　有答案才能比对预测。
- B × Unlabelled groups　这种分组没有给出答案。
- C × Feature scales　量纲只影响表示。

> **详细解析**　监督学习（supervised learning）的“监督”指每个训练样本都带已知答案（target/label）。模型拿预测和答案比对、计算误差，再据此调整。Unlabelled groups 是没有答案的数据，属于无监督学习。Feature scales（特征的量纲或范围）只影响数据怎么表示、要不要归一化，与是否有监督无关。

**01-03　A**　训练表一行是什么？

- A ✓ An example　一套房是一条记录。
- B × A feature　特征通常占一列。
- C × A decision boundary　边界是模型学出的规则。

> **详细解析**　训练表的标准结构：一行是一个 example（也叫 instance、sample），比如一套房；一列是一个 feature，比如面积；目标列单独存放。Feature 是列，不是行。Decision boundary 是模型训练后学出来的分类规则，不会出现在原始数据表里。考试中 N×D 矩阵就是 N 个样本、D 个特征。

**01-04　B**　哪个数字编码本质是无序类别？

- A × Floor area　面积差有定量意义。
- B ✓ Postal district ID　代码只指地区。
- C × Walking time　时长能比较差值。

> **详细解析**　Nominal（名义）特征的取值只是标签，没有顺序，也不能做加减。邮政区号虽然写成数字，D4 − D2 并没有意义，所以是 nominal。面积和步行时间都是真正的数值（numeric），差值有实际含义，比如“多 10 平米”“远 5 分钟”。计算距离时，nominal 特征要用 overlap（相同记 0，不同记 1），不能直接相减。

**01-05　C**　提前预测期末成绩不能用哪列？

- A × Earlier quiz scores　之前的测验已知。
- B × Prior attendance　过去的出勤可作线索。
- C ✓ The final grade itself　把答案放进输入会泄漏。

> **详细解析**　这是数据泄漏（data leakage）。要预测的目标本身，或者预测时还拿不到的信息，绝不能放进输入。把期末成绩当输入去预测期末成绩，训练和测试都会近乎满分，实际使用时却根本拿不到这一列。之前的测验分数和出勤记录在预测时已经知道，是合理的特征。

**01-06　C**　泛化看什么？

- A × Storage of training rows　记忆容量不能代表新题表现。
- B × Number of parameters　参数量是模型规模。
- C ✓ Performance on unseen examples　关键是新题表现。

> **详细解析**　泛化（generalisation）指模型在没见过的数据（unseen examples）上的表现，这是机器学习的最终目标。能存下多少训练数据，只说明记得住多少，不代表会做新题。参数数量描述模型复杂度，参数多可能泛化更好，也可能过拟合，二者不等价。评估泛化要用独立的测试集或交叉验证。

**01-07　B**　哪个是惰性学习？

- A × A fitted decision tree　分裂规则训练时已定。
- B ✓ kNN　预测时才找邻居。
- C × A trained feedforward network　权重事先学好。

> **详细解析**　Lazy learning（惰性学习）在训练时几乎什么都不做，只存下样本，到预测时才计算。kNN 就是这样：每来一个查询，才去计算它到所有训练点的距离。决策树训练时已经选好所有分裂规则，前馈网络训练时已经学好权重，它们都属于 eager learning（急切学习）：训练慢、预测快。

**01-08　A**　直线模型两边误差都大？

- A ✓ Underfitting　直线可能抓不住弯曲趋势。
- B × Memorisation of noise　背噪声通常训练误差小。
- C × Ideal generalisation　两个误差都大谈不上理想。

> **详细解析**　训练误差和验证误差都很高，说明模型连训练数据的规律都没抓住，是欠拟合（underfitting）。典型原因是模型太简单，比如用直线去拟合弯曲的趋势。背噪声（memorisation，即过拟合）的特征是训练误差很低、验证误差高，和题干不符。两边误差都大，谈不上理想泛化。解决办法是换更灵活的模型或者加特征。

**01-09　A**　深树背熟训练答案却做错新题？

- A ✓ Overfitting　训练和新题差距大。
- B × Underfitting　欠拟合往往连训练都差。
- C × Unsupervised learning　训练使用了标签。

> **详细解析**　训练集几乎全对、新数据表现差，训练误差和测试误差差距很大，是过拟合（overfitting）的典型信号。很深的树可以为每个训练样本单独长出分支，连噪声也一起记住了。欠拟合在训练集上就已经表现很差。题干明确说用了训练标签（labels），所以也不是无监督学习。补救办法：剪枝、限制深度、增加数据。

**01-10　A**　哪步限定可选的模型形状？

- A ✓ Representation　定义能表达哪些函数。
- B × Evaluation　评分衡量候选好坏。
- C × Optimisation　在候选里搜索。

> **详细解析**　学习的三要素：representation 决定模型“能表达哪些函数”，也就是假设空间（比如所有直线、所有决策树）；evaluation 给每个候选打分；optimisation 在假设空间里搜索得分最好的那个。“限定可选的模型形状”就是 representation。后两者都在已经确定的假设空间里工作。

**01-11　B**　哪一部分给候选模型打分？

- A × Representation　只定义能表示什么。
- B ✓ Evaluation　损失量化表现。
- C × Optimisation　依据评分调整参数。

> **详细解析**　Evaluation（评估）就是评分函数，比如误差平方和、准确率、似然，用来量化一个候选模型有多好。Representation 只定义候选的范围，不负责打分。Optimisation 会利用这个分数决定往哪个方向调参数，但它本身不是评分。记法：先定能选什么（R），再定怎么打分（E），最后去找最高分（O）。

**01-12　C**　梯度下降承担哪种角色？

- A × Labelling　不会替数据贴真值标签。
- B × Representation　模型形式已给定。
- C ✓ Optimisation　沿降损方向搜索。

> **详细解析**　梯度下降是在既定的模型形式里，沿着损失下降最快的方向迭代调整参数，所以属于 optimisation（优化）。它不改变模型能表达什么（representation 已经给定），也不负责给数据贴标签。同属 optimisation 的还有 ID3 的贪心建树、k-Means 的交替更新。

**01-13　B**　行动后靠奖励学习？

- A × Static clustering　只按相似性分组。
- B ✓ Reinforcement learning　用反馈调整策略。
- C × Ordinary labelled classification　没有逐步给出正确动作标签。

> **详细解析**　强化学习（reinforcement learning）的特点：agent 采取行动，环境返回奖励或惩罚，agent 据此调整策略。训练过程中没有人告诉它每一步的“正确动作”，这和监督分类不同。聚类只按相似度分组，不涉及行动和奖励。这一题来自 Big Ideas 讲座里对几种学习范式的比较。

**01-14　A**　遮住词让模型补全？

- A ✓ Self-supervised learning　目标由原文构造。
- B × External cluster validation　没有外部参照来评价簇。
- C × Manual annotation　目标无需人工逐个填写。

> **详细解析**　自监督学习（self-supervised learning）的训练目标是从数据本身构造出来的：把句子里的某个词遮住，让模型根据上下文预测它，原文就是答案，不需要人工标注。所以不是 manual annotation。External cluster validation 是用外部类别评价聚类结果，与这道题无关。大语言模型的预训练就是这种方式。

**01-15　B**　输出取消概率再判断是否取消？

- A × Continuous regression　概率是中间得分，目标为类别。
- B ✓ Binary classification　最终目标是两个类别。
- C × Clustering　取消标签有明确含义。

> **详细解析**　任务类型看最终目标，不看中间输出。模型先输出“取消的概率”（0 到 1 之间的连续数），但最后要判成 yes 或 no 两类，所以是二分类（binary classification）。概率只是中间分数，常配合阈值（比如 0.5）使用。逻辑回归名字里虽有“回归”，用途也是分类，这是常见陷阱。取消标签有明确含义，不是聚类。

## 02　Evaluation in ML

**02-01　B**　报正的里面有多少是真的？

- A × Recall　分母是真正例。
- B ✓ Precision　分母是 TP+FP。
- C × Specificity　看真负例中放过多少。

> **详细解析**　“在报正的样本里有多少是真的正类”就是 Precision = TP / (TP + FP)，分母是所有被预测为正的样本，也就是混淆矩阵中“预测为正”的那一列。Recall 的分母是所有实际为正的样本（TP + FN），看的是“行”。Specificity = TN / (TN + FP)，关注负类。口诀：Precision 看预测列，Recall 看真实行。

**02-02　B**　灵敏度是哪项？

- A × Precision　条件是预测正。
- B ✓ Recall　真阳性率就是召回率。
- C × Specificity　这是真阴性率。

> **详细解析**　Sensitivity（灵敏度）= TPR（真阳性率）= Recall = TP / (TP + FN)，三个名字指同一个量，即实际正类中被找出来的比例。Precision 的条件是“预测为正”，方向不同。Specificity 是负类的 recall（TNR）。医学文献常说 sensitivity/specificity，机器学习常说 recall/precision，考试两种叫法都可能出现。

**02-03　C**　实际正却判负？

- A × FP　负例错报才是 FP。
- B × TN　真实类别必须为负。
- C ✓ FN　正例被漏掉。

> **详细解析**　先看真实类别：实际为正；再看预测：判成负。这个正例被漏掉了，是假阴性 FN（False Negative）。命名规则：第二个字母（P/N）表示预测结果，第一个字母（T/F）表示预测对不对。FP 是实际为负却被判成正（误报）；TN 要求实际为负且判为负。漏报变多会让 Recall 下降。

**02-04　A**　误报率用哪批人作分母？

- A ✓ FP + TN　实际负例全集。
- B × TP + FP　预测正例全集。
- C × TP + FN　实际正例全集。

> **详细解析**　FPR = FP / (FP + TN)，分母是所有实际为负的样本，表示“负例中被误报为正的比例”。TP + FP 是预测为正的总数，是 Precision 的分母；TP + FN 是实际为正的总数，是 Recall 的分母。最常见的错误是把 FP / (TP + FP) 当成 FPR，那其实是 1 − Precision（false discovery rate）。FPR = 1 − Specificity。

**02-05　A**　哪个是查准和查全的调和平均？

- A ✓ F1-measure　同时惩罚两项不均衡。
- B × Accuracy　全体中猜对的比例。
- C × BAR　平均两类召回率。

> **详细解析**　F1 = 2PR / (P + R)，是 Precision 和 Recall 的调和平均。调和平均对较小的那一项更敏感：只要其中一项很低，F1 就低，所以能防止“只顾一头”。等价写法 F1 = 2TP / (2TP + FP + FN) 更方便计算。Accuracy 看整体猜对的比例；BAR 平均的是两类的 recall，不是 P 和 R。

**02-06　B**　一直猜大类会让什么看似很高？

- A × Minority recall　少数类全漏。
- B ✓ Overall accuracy　大类数量能撑高总分。
- C × Recall of both classes　只能照顾其中一类。

> **详细解析**　这是准确率陷阱（accuracy paradox）。比如 95% 的样本是负类，模型一律预测负类，accuracy 就有 95%，看上去很好，但少数类的 recall 是 0，一个正例都没找到。所以类别不平衡时，accuracy 会误导，要看各类 recall、F1 或 BAR。总是猜大类的模型不可能让两类 recall 都高。

**02-07　B**　平衡准确率平均哪两项？

- A × TPR and FPR　第二项是错误率。
- B ✓ TPR and TNR　正负类各一次召回。
- C × Precision and recall　这两项用于 F1。

> **详细解析**　BAR（Balanced Accuracy Rate）= (TPR + TNR) / 2，正类 recall 和负类 recall 各占一半权重，所以不受类别比例影响。一律猜多数类时 BAR 只有 0.5，能暴露准确率陷阱。TPR 和 FPR 是画 ROC 曲线用的两个轴；Precision 和 Recall 是算 F1 用的。BER = 1 − BAR。

**02-08　B**　ROC 横纵轴依次是什么？

- A × TPR, FPR　顺序反了。
- B ✓ FPR, TPR　先误报再召回。
- C × Recall, precision　这是另一类曲线。

> **详细解析**　ROC 曲线横轴是 FPR（误报率），纵轴是 TPR（召回率）。依次调整判正阈值，每个阈值得到一个 (FPR, TPR) 点，连起来就是曲线。把轴写反是常见丢分点。Recall 对 Precision 画出来的是另一种曲线（PR curve），在类别非常不平衡时常用。

**02-09　B**　下调判正门槛有什么变化？

- A × FPR must decrease　新纳入的负例可能使它升高。
- B ✓ TPR cannot decrease　原来报正的仍报正。
- C × Precision must increase　新纳入的可能多为误报。

> **详细解析**　降低判正阈值，原来判为正的样本仍然是正，还会新增一些样本被判成正。所以 TP 只增不减，TPR 不会下降；FP 也只增不减，FPR 也不会下降，说“FPR 一定下降”是错的。新增的正预测里如果误报居多，Precision 反而会下降，所以“Precision 一定上升”也错。这就是 ROC 曲线单调向右上方走的原因。

**02-10　C**　ROC 最理想的位置？

- A × Top right　也把负例全拦了。
- B × Bottom left　没有召回正例。
- C ✓ Top left　零误报且全召回。

> **详细解析**　ROC 平面的左上角 (0, 1) 表示 FPR = 0、TPR = 1：没有误报，正例全部找回，是完美分类器。右上角 (1, 1) 是把所有样本都判成正，正例全找到了，但负例也全被误报。左下角 (0, 0) 是全部判负。对角线代表随机猜测，AUC = 0.5。曲线越靠近左上角，AUC 越大。

**02-11　B**　为什么对多折取平均？

- A × No training is required　每一折都要重新训练。
- B ✓ Less dependence on one unlucky split　轮流测试使单次运气影响更小。
- C × All bias disappears　划分和数据偏差仍可能存在。

> **详细解析**　只划一次训练/测试集，结果可能碰巧落在一个特别容易或特别难的划分上，估计不稳定。k 折交叉验证让每份数据轮流当一次测试集，再对 k 次结果取平均，降低单次划分的运气影响。它每一折都要重新训练，所以“不需要训练”是错的。它也不能消除所有偏差，比如数据本身有偏，交叉验证无法纠正。

**02-12　A**　一遍标准交叉验证每行测试几次？

- A ✓ Once　每行只属于一个留出折。
- B × In every fold　其他轮它用于训练。
- C × Never　那就没有独立折来测。

> **详细解析**　标准 k 折交叉验证把数据分成互不重叠的 k 份。每一轮用其中一份测试、其余 k − 1 份训练。所以每行数据恰好在一次测试中出现，在另外 k − 1 轮里用于训练。“每一折都测试”与“训练和测试不重叠”矛盾；“从不测试”则无法评估。LOOCV 是 k = N 的特例。

**02-13　A**　三部分划分用哪个调参？

- A ✓ Validation set　专门比较候选参数。
- B × Final test set　反复挑选会污染评估。
- C × Training score alone　容易选到背答案的模型。

> **详细解析**　三分法：训练集用来拟合参数，验证集用来比较超参数（比如 k 值、树深）、选模型，测试集只在最后用一次，给出独立评估。如果用测试集挑参数，测试结果就被“偷看”过，会高估泛化能力。只看训练分数，会选到最复杂、最会背答案的模型。

**02-14　A**　交叉验证时何时拟合缩放范围？

- A ✓ Inside each training fold　留出数据不参与拟合。
- B × Before splitting all rows　提前看到了留出折。
- C × On each test fold alone　两边会用不同尺子。

> **详细解析**　归一化的 min/max、均值、方差都是从数据里“学”出来的，必须只用当前这一折的训练部分来计算，然后用同一把“尺子”去变换这一折的测试部分。如果在划分之前用全部数据计算，测试折的信息就泄漏进了训练过程。如果在测试折上单独计算，训练和测试用的尺子不同，数值不可比。特征选择、PCA 也遵循同样的规则。

**02-15　C**　第一类错误是什么？

- A × Failing to reject a false null　这是第二类错误。
- B × Rejecting a false null　这是正确检测。
- C ✓ Rejecting a true null　把不存在的差异报出来。

> **详细解析**　第一类错误（Type I）：原假设 H₀ 其实为真，却被拒绝了，相当于报了一个不存在的效应（假阳性），发生概率就是显著性水平 α。第二类错误（Type II）：H₀ 为假却没能拒绝，属于漏报。“拒绝一个错误的 H₀”是正确的判断，不是错误。记法：Type I 是“冤枉好人”，Type II 是“放走坏人”。

## 03　k-Nearest Neighbours

**03-01　A**　同尺度连续量的直线距离？

- A ✓ Euclidean distance　平方求和后开根。
- B × Sum of absolute differences　沿坐标轴累计。
- C × Overlap alone　只看相等会丢失大小。

> **详细解析**　欧氏距离 d = √Σ(qᵢ − pᵢ)² 就是空间中两点间的直线距离：逐维求差、平方、相加，最后开一次根号。各列单位相同、尺度可比时最常用（例如 Iris 的 4 个 cm 特征）。绝对差之和是曼哈顿距离，沿坐标轴走“城市街区”路线。Overlap 只看是否相等，用于类别特征，会丢掉数值大小的信息。

**03-02　A**　为什么先归一化？

- A ✓ To limit domination by large ranges　统一不同尺子的跨度。
- B × To remove all outliers　极端值仍在。
- C × To supply class labels　缩放不产生标签。

> **详细解析**　距离会把各列的差值直接相加。如果体重范围是 50–150、酒精量范围是 1–16，体重差会远大于酒精差，几乎决定整个距离。Min-max 归一化把每列缩放到 [0, 1]，让各特征的贡献可比。归一化不能去除离群值（极端值仍然极端），也不会产生类别标签。

**03-03　A**　不同颜色的重叠距离？

- A ✓ One　不相同记一次差异。
- B × Zero　相同才记零。
- C × Their alphabetical gap　字母顺序没有颜色距离意义。

> **详细解析**　Overlap 函数用于 nominal（类别）特征：取值相同，局部距离记 0；不同记 1。红和蓝不同，所以是 1。按字母顺序算差值毫无意义，因为颜色之间没有顺序和大小。全是类别特征时，把各列的 overlap 加起来就是 Hamming distance（不同特征的个数）。

**03-04　C**　餐量等级如何比较？

- A × Use the word lengths　文字长度不表示餐量。
- B × Treat names as real measurements　没有物理读数。
- C ✓ Compare ranked positions　顺序传达信息。

> **详细解析**　Ordinal（有序）特征的取值有顺序但没有物理单位，比如 None < Snack < Lunch < Full。做法是先排名次（1, 2, 3, 4），再算名次差，Tutorial 里还会除以等级数做归一化：|2 − 4| / 4 = 0.5。文字长度和餐量没有关系；把类别名当真实测量值也不对。

**03-05　B**　近邻的 k 指什么？

- A × Number of input features　特征数看列数。
- B ✓ Number of neighbours consulted　只让最近的这些样本投票。
- C × Number of possible classes　类别取决于标签。

> **详细解析**　kNN 里的 k 是参与投票的最近邻数量，只有离查询最近的 k 个训练样本会投票。特征数是数据的列数 D，类别数由标签决定，都与 k 无关。注意区分：k-Means 里的 k 是簇的个数，两个“k”含义不同，考试常拿来对比。

**03-06　A**　哪些记录能投票？

- A ✓ The k smallest distances　只看局部。
- B × The k largest distances　这些最不相似。
- C × Only correctly classified rows　事先不知道查询真值。

> **详细解析**　普通 kNN 计算查询到所有训练点的距离，按距离升序排列，只取距离最小的 k 个来投票。距离最大的点最不相似，不应该投票。“只让分类正确的行投票”不可行：预测时不知道查询的真实类别，也就无法判断谁“正确”。

**03-07　B**　错标点恰好最近，谁最危险？

- A × Voting over many clean neighbours　其他票可纠正。
- B ✓ 1-NN　只有它一票。
- C × A constant majority rule　不专门依赖最近点。

> **详细解析**　1-NN 只看最近的一个邻居，如果这个邻居恰好标错了，预测就跟着错，没有任何纠正机会。k 较大时，其他干净邻居的票可以压过这一个错误。始终预测多数类的规则根本不看最近的点，所以不受影响（虽然它本身很粗糙）。这说明 k 太小时方差大、对噪声敏感。

**03-08　B**　k 接近训练集大小会怎样？

- A × Predictions rely only on the nearest point　这是很小的 k。
- B ✓ Predictions favour the global majority　局部差异被淹没。
- C × The feature count increases　k 不改列数。

> **详细解析**　k 越大，投票范围越大，局部信息被稀释。k 接近训练集大小时，几乎所有样本都参与投票，预测会趋向全局多数类，对任何查询都给出相近的答案，属于高偏差、欠拟合。只依赖最近一个点是 k = 1 的情形。k 只影响投票的人数，不改变特征的列数。

**03-09　A**　正距离下怎样偏爱近邻？

- A ✓ 1/d　越近分母越小。
- B × d　远邻反而更重。
- C × A common constant　等于普通票。

> **详细解析**　加权 kNN 让近邻的票更重，常用权重 w = 1/d：距离越小，分母越小，权重越大。如果用 w = d，远邻的权重反而更大，方向反了。所有邻居用同一个常数权重，就退化成普通的不加权投票。Tutorial 里加权 4-NN 用 1/d 化解了 2 比 2 的平票。

**03-10　A**　遇到零距离先做什么？

- A ✓ Handle exact matches separately　倒数在零处无定义。
- B × Divide by zero as usual　算式没有有限值。
- C × Discard all exact matches　丢掉最相似的证据。

> **详细解析**　d = 0 时 1/d 没有定义（除以零）。标准做法是先单独处理精确匹配：直接采用该训练样本的类别；如果有多个距离为 0 的点，就在它们之间投票。直接除以零算不出有限值。把精确匹配丢掉更不对，因为它是最相似、最有力的证据。

**03-11　C**　奇数 k 可以避免什么？

- A × Equal feature distances　点仍可能等距。
- B × All weighted ties　权重总和可能相同。
- C ✓ Equal class vote counts　两类等票需要偶数总票。

> **详细解析**　二分类普通投票时，k 取奇数，两类票数之和是奇数，不可能出现“票数相等”的平局。但奇数 k 不能阻止两个点到查询的距离恰好相等（排名并列），也不能阻止加权投票的权重总和相同。多分类时，奇数 k 也可能平票，比如 k = 3、三类各一票。

**03-12　C**　怎样公平选择 k？

- A × Pick using final test accuracy　泄漏测试反馈。
- B × Always pick the smallest value　噪声可能使小 k 很差。
- C ✓ Compare candidates on the same validation folds　统一验证条件。

> **详细解析**　选 k 是调超参数，应该在相同的验证折上比较所有候选 k 的表现，选最优的，然后再用独立的测试集评估一次。用最终测试集的准确率来挑 k，会把测试信息泄漏到模型选择里。“总选最小的 k”不对：k = 1 对噪声最敏感。

**03-13　B**　哪种方案适合混合属性？

- A × Subtract arbitrary category codes　人为制造不存在的远近。
- B ✓ Sum suitable per-feature distances　每列按自身类型处理。
- C × Include the unknown label　预测前根本不知道标签。

> **详细解析**　混合特征（numeric + nominal + ordinal）要用异构距离（heterogeneous distance）：每列按自己的类型选局部距离，数值列用归一化后的绝对差，类别列用 overlap，有序列用名次差，再把局部距离加起来。把类别编码直接相减，会制造出不存在的远近关系。标签是要预测的东西，预测前不知道，不能参与距离计算。

**03-14　B**　常量列做极差缩放会怎样？

- A × Every value becomes one automatically　零除没有这个结果。
- B ✓ The denominator is zero　最大值等于最小值。
- C × The range grows　相同数据没有跨度。

> **详细解析**　Min-max 公式 z = (x − min) / (max − min)。如果某列所有值都相同，max = min，分母为 0，公式没有定义，不会自动得到 1，范围也不会变大。实际上这列对区分训练样本没有帮助，通常可以直接删掉，或者把它的局部距离统一记为 0。

**03-15　C**　惰性分类器把主要工作放哪？

- A × An offline tree-building phase　近邻不用长树。
- B × A backpropagation pass　没有网络权重需要反传。
- C ✓ Query time　收到问题才比较旧例。

> **详细解析**　惰性学习器把主要计算推迟到查询时：训练阶段只存数据，每来一个新样本，才计算距离、排序、投票。离线建树是决策树（eager）的做法，反向传播是神经网络（eager）的做法，kNN 都没有。代价是预测慢，每次都要扫描全部训练数据。

## 04　Decision Trees

**04-01　C**　树的内部节点放什么？

- A × Only a final class　通常由叶子输出。
- B × A nearest-neighbour list　这不是树的决策方式。
- C ✓ A feature test　根据属性决定分支。

> **详细解析**　决策树的内部节点存放一个特征测试（feature test），例如 “Hair = ?”，根据取值把样本送进不同分支。最终的类别结论只放在叶子（leaf）上。树做决策靠沿路径回答条件，不靠计算距离，所以不存近邻列表。根节点是第一个内部节点。

**04-02　A**　什么叫纯节点？

- A ✓ All examples share a label　没有类别不确定性。
- B × All features have distinct values　特征多样不代表同类。
- C × All classes are equally frequent　这会增加混乱。

> **详细解析**　纯节点（pure node）指节点里的所有样本类别相同，此时熵为 0，没有任何不确定性，建树在这里停止。特征取值多样和纯度无关。各类数量相等恰恰是最不纯的情况：二分类时熵为 1，达到最大。

**04-03　A**　哪种二分类分布熵最大？

- A ✓ Equal class proportions　下一例最难猜。
- B × A single class　已经确定。
- C × A strongly dominant class　比对半分更好猜。

> **详细解析**　熵衡量“下一个样本有多难猜”。二分类时 p = 0.5 的对半分布最难猜，熵达到最大值 1 bit。只有一个类别时结果完全确定，熵为 0。一类明显占多数（比如 0.9/0.1）时比较好猜，熵约 0.47，低于对半分。c 类均匀分布时的最大熵是 log₂c。

**04-04　A**　零概率项如何处理？

- A ✓ Use its limiting contribution of zero　按极限记零。
- B × Evaluate log of zero directly　对数在这里无定义。
- C × Add one bit　没出现的项不贡献信息。

> **详细解析**　某类比例 p = 0 时，log₂0 没有定义，但极限 lim(p→0) p·log₂p = 0，所以约定 0·log₂0 = 0，该项不贡献任何熵。直觉上，没出现的类别不带来不确定性。不能直接代入 log 0，也不存在“加 1 bit”的规则。纯节点的熵为 0 就是这样算出来的。

**04-05　B**　以 bit 计熵用什么底？

- A × Base ten　单位不再是 bit。
- B ✓ Base two　二进制信息量。
- C × Natural logarithm without conversion　自然对数直接得到 nat。

> **详细解析**　熵以 bit 为单位时用以 2 为底的对数：H = −Σ p log₂ p，对应二进制信息量。用自然对数 ln 得到的单位是 nat，用 log₁₀ 得到 hartley/dit。计算器没有 log₂ 键时，用换底公式 log₂p = ln p / ln 2。考试要求写 bit 时，底数用错就会丢分。

**04-06　B**　算增益要减什么？

- A × The largest child entropy　不能只看最乱的一组。
- B ✓ Weighted child entropy　按各组所占比例加权。
- C × Feature cardinality　取值个数不是条件熵。

> **详细解析**　信息增益 IG = H(父节点) − Σ (|Sᵥ|/|S|)·H(Sᵥ)。减去的是各子节点熵的加权平均，也叫条件熵。只减最乱那一组的熵是错的，因为每组的大小不同，必须加权。特征取值的个数（cardinality）不是熵，不能直接减。

**04-07　B**　条件熵的分支权重？

- A × Inverse branch size　会放大小组影响。
- B ✓ Branch size divided by parent size　这一支分到多少行。
- C × Its majority fraction　描述组内比例而非组的大小。

> **详细解析**　条件熵里每个分支的权重 = 该分支的样本数 / 父节点的样本数，即这一支分到的比例。比如 8 行中有 3 行 Hair = blonde，权重就是 3/8。用倒数会放大小分支的影响；某分支内多数类的比例描述的是组内混乱程度，不是组的大小。

**04-08　C**　ID3 如何选择分裂属性？

- A × Largest remaining entropy　那会留下最多混乱。
- B × Smallest parent entropy　同一节点父熵固定。
- C ✓ Largest information gain　切完不确定性降得最多。

> **详细解析**　ID3 在每个节点计算所有候选特征的 IG，选 IG 最大的特征分裂，也就是切完后不确定性下降最多的那个。在同一个节点，父节点熵对所有候选都一样，比较父熵没有意义。“选剩余熵最大”方向反了。等价说法：选条件熵（加权子熵）最小的特征。

**04-09　C**　每支类别比例都不变会怎样？

- A × The full parent entropy for a mixed parent　只有分到全纯才行。
- B × Strictly negative　分布不变就没有变化。
- C ✓ Zero　加权后还是原来的熵。

> **详细解析**　如果每个分支的类别比例都和父节点完全相同，那么每个子节点的熵都等于父节点的熵，加权平均后仍然等于父熵，IG = 0，这次分裂毫无信息量。IG 不会为负（条件熵不超过原熵）。只有把数据切成全纯的分支，IG 才会等于整个父熵。

**04-10　B**　唯一 ID 为什么可能高分？

- A × It generalises to unseen identifiers　新标识没有对应旧分支。
- B ✓ It produces pure singleton leaves　每人一堆让训练熵变零。
- C × It forces identical class proportions　单人堆只有一类。

> **详细解析**　唯一标识（如学号、ID）每个取值只对应一个样本，切分后每个分支只有一个人，必然是纯的，条件熵为 0，于是 IG 等于父熵，达到最大。但新样本的 ID 在训练集里不存在，对应不到任何分支，完全不能泛化。这就是 IG 偏爱多取值特征的问题，C4.5 用 Gain Ratio 来纠正。单人堆只有一个类，不存在“类别比例相同”。

**04-11　B**　进入金发分支后用哪些行？

- A × All original rows　混入走别处分支的人。
- B ✓ Only blonde examples　此时这部分才是父集合。
- C × Only previously misclassified rows　这是按错误再加权的思路。

> **详细解析**　ID3 是递归的：进入 Hair = blonde 分支后，这个子节点的“父集合”就只剩金发的样本（Tutorial 中是 Sarah、Dana、Annie 三人），后续的熵和 IG 都只用这几行计算。用全部原始数据，会混入走了其他分支的人。“只用之前分错的行”是 boosting 重新加权的思路，不是决策树。

**04-12　B**　特征用完仍有冲突怎么办？

- A × A new test on the target　用答案作输入会泄漏。
- B ✓ The local majority class　用当前叶内多数。
- C × A guaranteed pure split　已无可切特征。

> **详细解析**　停止条件之一：特征已经用完，但节点里仍有不同类别（数据冲突或有噪声）。这时叶子取节点内的多数类作为预测，平票时要说明处理规则。不能拿目标变量本身做测试（那是数据泄漏）。既然没有特征可用，也就不可能保证得到纯分裂。

**04-13　A**　为什么剪枝？

- A ✓ To reduce fitting of noise　删掉不稳定细节。
- B × To force every leaf to be pure　这常要继续长树。
- C × To maximise training depth　剪枝减少深度。

> **详细解析**　剪枝（pruning）删掉只在训练集上有用、在验证集上没有帮助的子树，减少树对噪声的拟合，降低方差、改善泛化。要让每片叶子都纯，通常得继续长树，和剪枝方向相反。剪枝会减少深度，不会增加。分为预剪枝（提前停止）和后剪枝（先长满再剪）。

**04-14　B**　C4.5 有什么改进？

- A × Requiring complete numeric data　它还能处理缺失。
- B ✓ Handling continuous attributes　可利用数值切分。
- C × Replacing splits with distance votes　仍然是树。

> **详细解析**　C4.5 相对 ID3 的改进：能处理连续数值特征（寻找最佳阈值做二分）、能处理缺失值、用 Gain Ratio 替代 IG、支持剪枝。所以它不要求数据完整，也仍然是树结构，没有用距离投票。Weka 中的实现叫 J48。

**04-15　B**　新样本怎样过树？

- A × Recompute all gains with its true label　预测时无真标签。
- B ✓ Follow feature tests to a leaf　沿条件走到结论。
- C × Average every leaf equally　只走匹配路径。

> **详细解析**　用训练好的树预测时，从根节点开始，按新样本的特征值回答每个节点的测试，沿对应分支一路走到叶子，叶子上的类别就是预测结果。预测时不知道真实标签，也不需要重新计算 IG。只走与样本匹配的那一条路径，不是把所有叶子平均。Tutorial 中 X = (blonde, …, Lotion = no) 走到 sunburned。

## 05　Naïve Bayes

**05-01　C**　哪个是类先验？

- A × P(c given x)　已看证据的后验。
- B × P(x given c)　固定类别看证据的似然。
- C ✓ P(c)　还没看特征的类别比例。

> **详细解析**　先验（prior）P(c) 是还没看到任何特征时各类别出现的比例，用该类样本数除以总数 N 估计。P(c|x) 是看到特征后的后验（posterior），是最终要比较的量。P(x|c) 是似然（likelihood）：已知属于类 c 时观察到 x 的概率。三者的关系：后验 ∝ 似然 × 先验。

**05-02　B**　朴素假设究竟是什么？

- A × All features are marginally independent　漏了给定类别这个条件。
- B ✓ Features are independent given the class　限定类别再拆乘积。
- C × All classes have equal priors　类占比可以不同。

> **详细解析**　朴素贝叶斯的“朴素”假设是条件独立：在给定类别的前提下，各特征相互独立，所以 P(x₁,…,xₙ|c) = Π P(xᵢ|c)。它并不要求特征在整体上（不看类别时）独立，“marginally independent”少了“给定类别”这个关键条件。各类先验可以不同，算法也不假设先验相等。

**05-03　B**　购买者中重型机占比分母是谁？

- A × Number of Heavy rows　这是反方向的条件。
- B ✓ Number of Yes rows　竖线后限定购买者。
- C × All laptops　这是联合频率的分母。

> **详细解析**　P(Heavy | Buy = Yes) 竖线后面是条件，表示只在购买者中统计。所以分母是 Buy = Yes 的行数，分子是其中 Heavy 的行数。用 Heavy 的行数当分母，算出来的是 P(Yes | Heavy)，方向反了。用全部笔记本当分母，算的是联合频率 P(Heavy, Yes)。条件概率的分母永远是竖线后面那个条件的计数。

**05-04　C**　固定查询怎样给每类评分？

- A × Sum of conditional likelihoods　联合概率在假设下要相乘。
- B × Prior alone　忽略了机器规格。
- C ✓ Prior times the product of conditional likelihoods　先验只乘一次。

> **详细解析**　对固定的查询，每一类的得分 score(c) = P(c) × Π P(xᵢ|c)：先验只乘一次，每个特征各乘一个条件概率。在独立假设下联合似然是乘积，不是求和。只看先验等于完全忽略这台机器的规格。比较各类得分取最大，就是 MAP 决策。

**05-05　A**　为什么比大小时可略掉证据概率？

- A ✓ It is common to all classes　同除一个正数不改名次。
- B × It always equals one　特定输入概率一般小于一。
- C × It depends only on the chosen class　查询没变，分母相同。

> **详细解析**　贝叶斯公式的分母 P(x) 是这个查询本身出现的概率，对所有候选类别都相同。所有得分同除一个相同的正数，不会改变它们的排名，所以比大小（argmax）时可以省略。P(x) 一般小于 1，并不等于 1；它只取决于查询，与选哪个类别无关。如果需要真正的后验概率，就用归一化补回来。

**05-06　C**　如何把原始分变为后验？

- A × Divide by the largest　只会让最大项等于一。
- B × Subtract the prior　相减不能归一化。
- C ✓ Divide each by their sum　使概率合计为一。

> **详细解析**　各类原始得分之和就是 P(x) 的估计。把每个得分除以所有得分的和，结果合计为 1，就是后验概率：P(c|x) = score(c) / Σ score。只除以最大值，最大那项变成 1，但总和不为 1。减去先验不是归一化操作。Tutorial 中 0.0556 / (0.0556 + 0.004) = 0.933 就是这样算的。

**05-07　A**　未平滑时一个因子为零会怎样？

- A ✓ It zeros that class score　连乘中零会传递。
- B × It zeros all other classes　别的类别有自己的计数。
- C × It is silently skipped　这会改变已指定的模型。

> **详细解析**　连乘中只要有一个因子为 0，整个乘积就是 0。所以某个特征值在类 c 中从未出现（P = 0）时，不管其他证据多有利，类 c 的得分都被一票否决。这只影响这一类，其他类有各自的计数。题目没要求平滑时不能悄悄跳过这一项。解决办法是 Laplace 平滑：(计数 + 1) / (类内总数 + 取值个数)。

**05-08　B**　所有类别原始分都为零？

- A × The first class has posterior one　顺序不提供概率。
- B ✓ Normalisation is undefined　分母也为零。
- C × Every posterior is zero　后验不能合计为零。

> **详细解析**　如果所有类的原始得分都是 0，归一化的分母 Σ score = 0，除以 0 没有定义，无法得到后验。不能因为某类排在前面就给它概率 1；后验概率之和必须是 1，也不可能全为 0。这种情况正说明需要平滑。考试中遇到时，应写明“无法归一化”并指出零频问题。

**05-09　B**　连续温度怎样处理？

- A × Treat the reading itself as a probability　温度可超过概率范围。
- B ✓ Discretise it into intervals　把区间当离散值。
- C × Use it as a new class label　目标变量没有变。

> **详细解析**　课件处理连续特征有两种方法：一是离散化（discretise），把温度分成若干区间，比如 cold/mild/hot，再像类别特征一样计数；二是假设每个类内服从正态分布。温度读数本身不是概率，可以超过 1，也可以为负。温度是输入特征，目标变量没有变，不能拿来当类别标签。

**05-10　B**　正态特征模型估什么？

- A × One shared class count only　人数不足以描述数值分布。
- B ✓ A mean and standard deviation per class　各类分布可以不同。
- C × Only the maximum temperature　极值不决定正态密度。

> **详细解析**　高斯朴素贝叶斯在每个类内分别估计该特征的均值 μ_c 和标准差 σ_c，再用正态密度函数计算 P(x|c)，比较各类密度的大小。不同类别的分布可以不同，这正是区分类别的依据。只知道类别计数，无法描述数值的分布；极大值也决定不了正态密度。

**05-11　C**　文本分类先验看什么？

- A × Fraction of all tokens in that class　长文会被额外加权。
- B × Number of distinct words alone　词表规模不等于文档比例。
- C ✓ Fraction of documents in that class　先验按文档数。

> **详细解析**　文本分类中的先验 P(c) = 该类文档数 / 文档总数，按文档计。按词数（token）计会让长文档权重过大。词表中不同词的个数是 vocabulary 的大小，和文档的类别比例无关。

**05-12　A**　词概率的分母是什么？

- A ✓ All token positions in the class　同一个词出现多次也要计数。
- B × All distinct words in the vocabulary　只计种类会漏掉重复。
- C × Documents containing the query　把词频混成文档频率。

> **详细解析**　课件的词袋模型中，P(w|c) = 词 w 在类 c 所有文档中出现的次数 / 类 c 的总词数（所有 token 位置）。同一个词出现多次，就计多次。只数不同的词，会漏掉重复次数。按“包含查询词的文档数”计算，算的是文档频率，不是词频。

**05-13　A**　课件如何对待词表外词？

- A ✓ Ignore them　只乘已在词表中的词。
- B × Create a new target class　词不是类别。
- C × Give the document posterior one　未知词不能证明类别。

> **详细解析**　按课件的规则，查询中出现训练词表里没有的词时直接忽略，只把词表内的词的概率乘进去。词不是类别，不会因此新建一个目标类。一个未知词也不能证明文档属于哪一类，更不可能让后验变成 1。

**05-14　B**　相关输入有什么隐患？

- A × They force identical priors　先验取决于类频数。
- B ✓ Related evidence may be counted twice　两个因素可能重复表达同一信息。
- C × They make prediction impossible in every case　假设不完美仍可能分对。

> **详细解析**　两个高度相关的特征其实在表达同一条信息，比如“下雨”和“地面湿”。朴素贝叶斯假设它们条件独立，会把这条证据乘两次，使后验过于自信。这不影响先验，先验只由类别频数决定。即使独立假设不完全成立，NB 往往仍能分对类，因为它只需要排名正确，不需要概率准确。

**05-15　C**　列联表什么范围内概率和为一？

- A × One query value across different classes　条件分母不同。
- B × All values of all features together　每个属性各自已有一份总量。
- C ✓ All values of one feature within a fixed class　同类下该属性完整互斥。

> **详细解析**　列联表里，固定一个类别后，同一个特征所有取值的条件概率之和为 1，例如 P(Hair = blonde|S) + P(brown|S) + P(red|S) = 1，因为它们互斥且覆盖了全部情况。同一个取值在不同类别下的概率分母不同，相加没有意义。把所有特征的所有取值加在一起，和等于特征的个数，不是 1。这条可以用来检查自己的表算对没有。

## 06　Regression & Gradient Descent

**06-01　B**　最小二乘最小化什么？

- A × Sum of signed residuals　正负误差会抵消。
- B ✓ Sum of squared vertical residuals　预测和真实的纵向差平方后相加。
- C × Largest horizontal gap　这里预测的是纵轴。

> **详细解析**　OLS（普通最小二乘）最小化残差平方和 SSE = Σ(yᵢ − ŷᵢ)²，残差是纵向的差（真实值减预测值）。如果只求残差之和，正负会相互抵消（带截距时恰好为 0），无法衡量好坏。回归预测的是纵轴 y，所以看纵向偏差，不是横向距离。平方还让大误差受到更重的惩罚。

**06-02　B**　简单回归斜率含义？

- A × Fitted y at zero x　那是截距。
- B ✓ Change in fitted y per unit x　每走一格预测变化多少。
- C × Average residual　描述误差而非斜率。

> **详细解析**　斜率 β₁ 表示 x 每增加 1 个单位，预测的 y 平均变化 β₁。例如 Hubble 数据中 β₁ = 454 km/s/Mpc，表示距离每远 1 Mpc，速度大约快 454 km/s。x = 0 时的预测值是截距 β₀。平均残差与误差有关；带截距的 OLS 平均残差为 0，和斜率无关。

**06-03　B**　含截距拟合线必过哪点？

- A × The origin　截距可能不为零。
- B ✓ The pair of sample means　由截距公式得到。
- C × The largest observation　极值不必在线上。

> **详细解析**　由截距公式 β₀ = ȳ − β₁x̄ 移项得 ȳ = β₀ + β₁x̄，所以带截距的 OLS 直线一定经过均值点 (x̄, ȳ)。这是检查计算结果的好方法。截距不一定是 0，直线未必过原点。最大的观测值不一定落在直线上。

**06-04　B**　通常残差怎样定义？

- A × Fitted minus the response mean　这是解释部分的偏差。
- B ✓ Observed minus fitted　点比线高就是正。
- C × Squared observed value　没有比较预测。

> **详细解析**　通常残差 eᵢ = yᵢ − ŷᵢ，等于观测值减拟合值：点在直线上方时残差为正，在下方时为负。ŷ − ȳ 是“回归解释部分”的偏差，用来算 SSR。只把观测值平方，并没有和预测值比较。考试中符号写反会影响后续计算。

**06-05　A**　拟合前绕均值的总变异？

- A ✓ SST　全部偏离均值的平方和。
- B × SSR　只计拟合解释的变异。
- C × SSE　只计没解释掉的部分。

> **详细解析**　SST = Σ(yᵢ − ȳ)² 是总平方和：拟合前，所有点相对均值的总波动，也就是“什么模型都不用、只猜均值”时的误差。SSR = Σ(ŷᵢ − ȳ)² 是被回归线解释的部分，SSE = Σ(yᵢ − ŷᵢ)² 是剩下没解释的部分。带截距的 OLS 有 SST = SSR + SSE。

**06-06　B**　决定系数是哪种比值？

- A × SSE divided by SST　这是未解释比例。
- B ✓ SSR divided by SST　解释量占总量。
- C × SSR divided by SSE　分母没有包含全部变异。

> **详细解析**　R² = SSR / SST = 1 − SSE / SST，表示模型解释的变异占总变异的比例，取值在 0 到 1 之间。SSE / SST 是未被解释的比例，等于 1 − R²。SSR / SSE 的分母只是剩余部分，不是总量。样卷 Q2(a)(iii) 就给了 SSE 和 SSR，要求算 R² = SSR / (SSR + SSE)。

**06-07　B**　很强的下降线性趋势？

- A × Negative R squared in the fitted OLS decomposition　平方丢掉负号。
- B ✓ Negative r and high R squared　r 有方向，平方后只看强度。
- C × Positive r and low R squared　方向与强度都不对。

> **详细解析**　下降趋势说明 x 和 y 负相关，r 为负；线性关系很强，|r| 接近 1，所以 R² = r² 接近 1。R² 是平方，丢掉了方向，在带截距的 OLS 中不会为负。“r 为正且 R² 很低”在方向和强度上都不对。记住：r 说明方向和强度，R² 只说明强度。

**06-08　A**　双尾斜率检验的原假设？

- A ✓ Population slope equals zero　检验有无线性关系。
- B × Intercept equals zero　考察的是另一个系数。
- C × Slope is positive　预先限定了方向。

> **详细解析**　双尾斜率检验的原假设 H₀ 是总体斜率 β₁ = 0（x 和 y 没有线性关系），备择假设 H₁ 是 β₁ ≠ 0。检验的是斜率，不是截距。“斜率为正”预先限定了方向，是单尾检验的备择假设，不能当原假设。假设写的是总体参数 β₁，不是估计值 β̂₁。

**06-09　C**　简单斜率检验的自由度？

- A × n minus one　只扣一个参数。
- B × n　没扣估计参数。
- C ✓ n minus two　估了截距与斜率。

> **详细解析**　简单线性回归估计了两个参数（截距和斜率），残差因此失去 2 个自由度，t 检验的自由度为 n − 2。n − 1 只扣了一个参数，那是单样本 t 检验的情况。Hubble 数据中 n = 24，df = 22，临界值 t₀.₀₂₅,₂₂ ≈ 2.074。

**06-10　A**　p 值大于显著性水平时怎么说？

- A ✓ Fail to reject the null　证据不足。
- B × Prove the null true　没拒绝不代表证明。
- C × Reject the null　判定方向反了。

> **详细解析**　p 值大于显著性水平 α，说明证据不足，只能说“fail to reject H₀”（不拒绝原假设），不能说“证明 H₀ 为真”，因为没拒绝也可能只是数据太少。p 值大时拒绝 H₀，判断方向就反了。考试用词要准确：reject 或 fail to reject，不要写 accept。

**06-11　C**　逻辑回归里什么量是线性的？

- A × Probability itself　概率经 S 形函数压缩。
- B × Squared error　损失不等于线性预测子。
- C ✓ Log odds　对优势取自然对数得到线性项。

> **详细解析**　逻辑回归中线性的是对数几率（log odds）：ln(p / (1 − p)) = β₀ + β₁x。概率 p 本身经过 sigmoid 压缩，与 x 是 S 形关系，不是线性的。平方误差是损失函数，与线性预测部分无关；逻辑回归通常用似然或交叉熵来拟合。

**06-12　C**　其他量固定，x 增一单位，优势怎样变？

- A × Add the coefficient to probability　概率变化依赖起点。
- B × Multiply by the intercept　截距决定基准。
- C ✓ Multiply by exp of its coefficient　对数加法变原尺度乘法。

> **详细解析**　由 ln(odds) = β₀ + β₁x，x 增加 1，log odds 增加 β₁，所以 odds 变为原来的 e^β₁ 倍：对数尺度上的加法，在原尺度上是乘法，e^β₁ 就是 odds ratio。概率的变化量取决于起点，不是固定加上 β₁。截距决定基准水平，与每单位的变化无关。

**06-13　C**　梯度下降往哪走？

- A × Positive gradient　局部上升方向。
- B × Always toward zero parameters　最优参数未必在原点。
- C ✓ Negative gradient　局部降低损失。

> **详细解析**　梯度指向函数上升最快的方向，所以梯度下降沿负梯度方向更新：β ← β − α∇J，在梯度非零且步长足够小时可降低损失。沿正梯度走是梯度上升，会让损失变大。最优参数不一定在 0 附近，所以“总是朝 0 走”没有道理。

**06-14　C**　整批更新特点？

- A × Only one row contributes each time　这是逐样本 SGD。
- B × Only test rows contribute　测试不能用于学习。
- C ✓ All training rows contribute before the step　先汇总再走一步。

> **详细解析**　Batch（批量）梯度下降先用全部训练样本计算平均梯度，再更新一次参数。每次只用一个样本更新的是随机梯度下降（SGD），每次用一小批的是 mini-batch。测试数据绝不能用于训练。Batch 方法稳定但每一步计算量大。

**06-15　C**　为何两个梯度先全算完？

- A × It removes the learning rate　仍需步长。
- B × It guarantees convergence for any step size　过大步长仍会发散。
- C ✓ Both refer to the same parameter point　一次沿同一点的方向走。

> **详细解析**　梯度是在当前参数点计算的。β₀ 和 β₁ 的梯度都必须基于同一组旧参数先算出来，再同时更新。如果先更新 β₀，再用新的 β₀ 去算 β₁ 的梯度，就不是在同一点沿梯度方向走了。同时更新并不能去掉学习率，也不能保证任何步长都收敛：步长太大仍会发散。

## 07　Neural Networks

**07-01　A**　激活函数吃进去什么？

- A ✓ Weighted input sum plus bias　先乘加再激活。
- B × Only the target label　预测时没有真值。
- C × An average of class names　类别名不能这样相加。

> **详细解析**　标准神经元先计算加权和再加偏置：z = Σwⱼxⱼ + b，然后把 z 送进激活函数，输出 f(z)。预测时没有真实标签，激活函数的输入只能是输入特征的加权组合。类别名是文字，不能拿来做加权平均。

**07-02　A**　偏置有什么用？

- A ✓ Shift the decision threshold　改变整体平移量。
- B × Force every weight positive　不限制权重符号。
- C × Compute the training loss　损失要比较输出和目标。

> **详细解析**　偏置 b 让决策边界可以平移，也就是调整阈值。没有偏置时，wᵀx = 0 这条边界必须经过原点。b 可以是任意实数，不限制权重的正负。训练损失要比较输出和目标，与偏置的作用无关。可以把 b 看成一个输入恒为 1 的额外权重。

**07-03　C**　二元感知机怎样输出？

- A × Find a nearest centroid　这是按距离分簇。
- B × Average training targets　不会利用当前输入的权重。
- C ✓ Threshold the weighted sum　过线与否给两类。

> **详细解析**　简单的二元感知机计算 z = wᵀx + b，然后用阶跃函数：z ≥ 0 输出 1，否则输出 0（等号归哪边要事先声明）。找最近的质心是 k-Means 或最近质心分类器的做法。对训练目标取平均，完全没用到当前输入的加权组合。

**07-04　A**　有限输入下哪种激活在零一之间且呈 S 形？

- A ✓ Sigmoid　可表达二分类概率。
- B × ReLU　正区间没有上限。
- C × Hyperbolic tangent　能输出负数。

> **详细解析**　Sigmoid σ(z) = 1 / (1 + e⁻ᶻ) 呈 S 形，对有限的 z，输出严格在 0 和 1 之间，σ(0) = 0.5，适合表示二分类概率。ReLU = max(0, z) 在正半轴没有上限。tanh 的输出在 −1 到 1 之间，可以为负。

**07-05　A**　负输入过 ReLU 怎样？

- A ✓ Return zero　取输入和零中较大者。
- B × Return its absolute value　负半轴没有折到正半轴。
- C × Return it unchanged　只对正输入如此。

> **详细解析**　ReLU(z) = max(0, z)：输入为负时输出 0，为正时原样输出。它不是绝对值函数，不会把负数翻成正数。“原样返回”只对正数成立。负区间梯度为 0，所以有“神经元死亡”的问题。

**07-06　C**　哪个有界且能输出负值？

- A × Sigmoid　标准 sigmoid 为正。
- B × ReLU　负数被截到零。
- C ✓ tanh　以零为中心。

> **详细解析**　tanh 的输出范围是 (−1, 1)，有界、以 0 为中心，可以输出负值。标准 sigmoid 的输出都为正，在 (0, 1) 之间。ReLU 把负数截成 0，并且在正方向无上界，所以既不是有界的，也不能输出负值。

**07-07　B**　为什么一个感知机解不了异或？

- A × There are too many output classes　只有两类。
- B ✓ The classes are not linearly separable　对角线的点不能一刀分开。
- C × The inputs must be continuous　感知机能接收二元输入。

> **详细解析**　单个阈值感知机的决策边界是一条直线（高维时是超平面）。XOR 的正例 (0,1)、(1,0) 和负例 (0,0)、(1,1) 分别位于两条对角线上，任何一条直线都无法把它们分开，即线性不可分。它只有两个类，与类别数无关；二元输入也完全可以送进感知机。解决办法是加隐藏层。

**07-08　B**　隐藏层全是仿射变换怎样？

- A × Depth alone creates nonlinear boundaries　缺少非线性激活。
- B ✓ Their composition is still affine　反复乘加可合并。
- C × The network must output a constant　仍可随输入线性变化。

> **详细解析**　仿射变换（Wx + b）的复合仍然是仿射变换：W₂(W₁x + b₁) + b₂ = (W₂W₁)x + (W₂b₁ + b₂)。所以隐藏层如果没有非线性激活，网络再深也等价于一层线性模型，只能画出线性边界。它不会退化成常数，输出仍随输入线性变化。非线性激活是深度网络表达能力的关键。

**07-09　C**　什么定义了前馈结构？

- A × No hidden layers allowed　可以有很多隐藏层。
- B × No backward gradient computation allowed　训练求导不改变前向拓扑。
- C ✓ No directed cycles in the forward graph　信息向输出流动。

> **详细解析**　前馈（feedforward）网络的连接图没有有向环，信息只从输入层经隐藏层流向输出层。它可以有很多隐藏层。训练时反向传播梯度只是求导的计算方式，不改变网络的前向拓扑。有环的网络是循环神经网络（RNN）。

**07-10　A**　多层感知机为什么属于 eager？

- A ✓ It fits parameters before receiving queries　预测前已经学好权重。
- B × It searches stored cases for each prediction　这是典型惰性近邻。
- C × It has a small learning rate　步长与学习时机无关。

> **详细解析**　训练好的多层感知机在收到查询之前，已经把权重全部学好，预测时只需做一次前向计算，所以属于 eager learning。在存储的样本里逐个查找是 kNN 那样的惰性学习。学习率只是步长大小，和“何时学习”无关。样卷 Q1(d) 就考这个区分。

**07-11　A**　课件推荐的二元概率损失？

- A ✓ Binary cross entropy　按真类概率的负对数计罚。
- B × Cluster SSE　它考察点到质心。
- C × Information gain　它评价树的分裂。

> **详细解析**　二元概率输出常用二元交叉熵（binary cross-entropy）：L = −[y ln p + (1 − y) ln(1 − p)]，等于对真实类别的预测概率取负对数。Cluster SSE 衡量点到质心的距离，是 k-Means 的目标函数。Information gain 用来评价决策树的分裂。

**07-12　C**　交叉熵最惩罚什么？

- A × High confidence in the correct class　真类概率接近一时损失小。
- B × Large training-set size by itself　取平均后样本数本身不决定损失。
- C ✓ Low probability assigned to the true class　真类概率接近零时负对数很大。

> **详细解析**　交叉熵对真实类别的概率 p 取负对数：p → 1 时损失接近 0；p → 0 时 −ln p 趋于无穷，所以“自信却错误”（给真实类别的概率极低）受到的惩罚最大。对真实类别很有把握时损失很小。损失一般按样本取平均，样本数本身不决定损失大小。

**07-13　A**　反向传播计算什么？

- A ✓ Gradients of loss with respect to parameters　链式法则向后传导。
- B × The optimal number of classes　类别由任务给定。
- C × The independent test labels　测试答案来自数据。

> **详细解析**　反向传播（backpropagation）用链式法则，从输出层往回逐层计算损失对每个权重和偏置的梯度，再交给梯度下降去更新参数。类别数由任务决定，不是算出来的。测试标签来自数据本身，反向传播不会产生它们。

**07-14　B**　学习率过大可能怎样？

- A × Guaranteed faster convergence　大步可能反而变差。
- B ✓ Oscillation or divergence　一步跨过谷底。
- C × Removal of all hidden units　学习率不改网络结构。

> **详细解析**　学习率太大时，每一步跨得太远，可能越过损失的谷底，在两侧来回震荡，甚至越走越高（发散）。所以“大学习率一定收敛更快”是错的。学习率只控制步长，不会删除隐藏单元。Tutorial 的 Q2 就让你在 Weka 里观察学习率对 MLP 的影响。

**07-15　B**　增加隐藏层如何判断是否有效？

- A × Assume deeper always wins　更深也会过拟合。
- B ✓ Compare validation performance　检查对新样本的收益。
- C × Inspect training loss alone　训练改善未必泛化。

> **详细解析**　加隐藏层会提高模型容量，但也可能过拟合、更难训练（例如梯度消失）。是否值得加，要看验证集上的表现有没有提升。“越深越好”不成立。只看训练损失，会偏向更复杂的模型，因为训练损失下降不代表泛化变好。

## 08　Ensembles

**08-01　C**　多个好模型为什么可能更强？

- A × They must all agree　完全一致无法互补。
- B × They always share all parameters　共享全部规则会限制差异。
- C ✓ Their mistakes may differ　别人能纠正某人的错。

> **详细解析**　集成学习有效的两个条件：成员各自比随机猜测好；成员犯的错误不完全相同（多样性）。这样一个成员的错误可以被其他成员的正确票纠正。如果所有成员总是意见一致，集成和单个模型没有区别。共享全部参数的成员实际上是同一个模型，没有多样性。

**08-02　B**　Bagging 抽什么？

- A × Feature names only　这是随机子空间。
- B ✓ Training rows with replacement　同一行可再出现。
- C × Held-out test labels　测试集不可训练。

> **详细解析**　Bagging（bootstrap aggregating）对训练集的行做有放回抽样，每次抽出和原数据集同样多的行，同一行可能被抽中多次，每个 bootstrap 样本训练一个成员。只抽特征（列）是 random subspace。测试集的标签绝不能用于训练。

**08-03　B**　抽满原数量为何有人没入选？

- A × Sampling is without replacement　不放回抽满反而全覆盖。
- B ✓ Repeated draws can select the same row　重复占了位置。
- C × All cases are deliberately removed once　遗漏是随机结果。

> **详细解析**　有放回地抽 n 次，某些行会被重复抽中，占掉名额，于是另一些行一次都没被抽到。某行从未被抽中的概率是 (1 − 1/n)ⁿ ≈ 36.8%，这些就是 OOB（out-of-bag）样本。不放回地抽满 n 次，必然覆盖所有行，所以“遗漏”来自有放回抽样的随机性，并不是刻意删除。

**08-04　B**　谁通常能从 Bagging 受益？

- A × A predictor that always returns the same constant　重复抽样不改变结果。
- B ✓ An unstable decision tree　样本变化造成的波动可被平均。
- C × A model that ignores training data　没有可平均的训练差异。

> **详细解析**　Bagging 对不稳定的学习器最有效，比如决策树：训练数据稍有变化，树的结构就可能大变（方差高），把多棵树的预测平均或投票，能抵消这种波动。总是输出同一个常数的预测器、或者根本不用训练数据的模型，对抽样变化没有反应，bagging 毫无作用。kNN 比较稳定，所以 bagging 对它提升不大。

**08-05　B**　Bagging 特别针对什么？

- A × The number of possible labels　标签集合照旧。
- B ✓ Variance　靠组合平滑不同训练结果。
- C × The available test size　抽的是训练行。

> **详细解析**　Bagging 主要降低方差（variance）：每个成员在不同的 bootstrap 样本上训练，预测各有波动，取平均或投票后更加平滑稳定。它不改变标签集合。它抽的是训练行，不会减少测试集。降低偏差主要靠 boosting。

**08-06　C**　随机子空间直接变什么？

- A × Ground-truth labels　标签不应随意改。
- B × The meaning of accuracy　评估规则应一致。
- C ✓ Available features　给各成员看不同列。

> **详细解析**　Random subspace 给每个成员随机分配一部分特征（列），让它们从不同角度看数据，以此制造多样性。真实标签不能改，评估标准也应该保持一致。它对 kNN 这类稳定的学习器尤其有效，因为改变特征会直接改变距离的计算。

**08-07　B**　子空间太小的风险？

- A × Every member sees all features　这是空间太大。
- B ✓ Important features may be missing　单个成员证据不足。
- C × Members necessarily become identical　不同小集合仍可多样。

> **详细解析**　子空间太小，关键特征可能不在某个成员的特征子集里，这个成员证据不足、准确率很低，拖累整体。“每个成员都看到全部特征”描述的是子空间太大的情况。不同的小子集仍然各不相同，成员不会因此完全一样。样卷 Q1(f) 就考子空间太小或太大的后果。

**08-08　C**　每人几乎看全部属性会怎样？

- A × All useful features disappear　保留很多列通常相反。
- B × Training becomes unsupervised　类标签还在。
- C ✓ Diversity may fall　特征子集高度重叠。

> **详细解析**　每个成员几乎看全部属性时，大家的特征子集高度重叠，训练出的模型很相似，多样性下降，集成的好处减弱。保留更多列，有用特征只会更多，不会消失。类标签仍在训练中使用，学习仍然是监督的。最好的子空间大小要在个体准确率和多样性之间折中，可以用验证集来选。

**08-09　A**　Boosting 后期关注谁？

- A ✓ Previously misclassified examples　增加难例影响。
- B × Only easy correct examples　方向反了。
- C × Unseen test cases　不应利用测试反馈。

> **详细解析**　Boosting 按轮依次训练。每一轮之后，提高被分错样本的权重，让下一个模型更关注这些难例，最后按各模型的表现加权投票。只关注容易样本，方向就反了。测试数据不能参与训练。

**08-10　A**　为什么 Boosting 怕错标？

- A ✓ Persistent mistakes attract repeated attention　噪声会被当成难题。
- B × It removes every hard example　通常提高其权重。
- C × All rounds are independent　后轮依赖前轮。

> **详细解析**　Boosting 会持续提高反复分错的样本的权重。如果某个样本是标签错误（噪声），它永远“分不对”，权重会越来越大，后面的模型就被迫去拟合噪声，导致过拟合。Boosting 是提高难例的权重，不会删掉它们。各轮之间相互依赖：后一轮依赖前一轮的错误，所以不能独立并行训练。

**08-11　C**　哪种训练天然容易并行？

- A × Successive boosting corrections　要等上一轮结果。
- B × A single chain of gradient updates　下一步需要旧参数。
- C ✓ Independent bootstrap fits　各份抽样可分别训练。

> **详细解析**　Bagging 的各个 bootstrap 样本相互独立，每个成员可以同时在不同机器上训练，天然适合并行。Boosting 下一轮要用上一轮的错误来调整权重，只能顺序进行。梯度下降的每一步依赖上一步的参数，也是串行的。

**08-12　A**　课件的模型票重看什么？

- A ✓ Individual accuracy　准确率再除以总和。
- B × Distance to the query　这是加权近邻的做法。
- C × Number of class names　类别个数不表示可靠性。

> **详细解析**　课件的加权投票中，模型 i 的票重 wᵢ = 准确率ᵢ / 所有准确率之和，同一类别的票重相加，取总和最大的类别。到查询的距离是加权 kNN 的权重来源，两者不要混淆。类别的个数不能说明模型可不可靠。

**08-13　C**　为什么集成准确率进入平台？

- A × The test labels become unavailable　与成员数没有必然关系。
- B × Every model becomes perfect　平台也可远低于满分。
- C ✓ Extra members repeat existing voting patterns　有效分歧不再增加。

> **详细解析**　成员数增加到一定程度后，新成员的投票模式和已有成员高度重复（彼此相关），带来的有效分歧越来越少，准确率就停在一个平台上，同时计算成本还在线性增长。平台期通常远低于 100%，不代表每个模型都已经完美。这正是 Ensembles Tutorial Q1(d) 的问题。

**08-14　A**　这里的方差描述什么？

- A ✓ Sensitivity to changes in training data　换批样本预测变化多大。
- B × Systematic miss across training sets　这是偏差。
- C × Count of input attributes　这是维数。

> **详细解析**　这里的方差（variance）指模型对训练数据变化的敏感程度：换一批训练样本，预测会变化多大。决策树方差高，所以适合用 bagging。“在不同训练集上都系统性地偏离真值”说的是偏差（bias）。输入属性的个数是维度，和方差无关。

**08-15　C**　理想多数票论证靠什么条件？

- A × Perfectly correlated errors　所有人一起错。
- B × Voters consistently worse than chance　票多会放大错误倾向。
- C ✓ Independent voters better than chance　正确倾向能累积。

> **详细解析**　Condorcet 陪审团定理：二分类中，如果各投票者相互独立、正确率都高于 0.5，那么人数越多，多数票正确的概率越高。如果错误完全相关，大家一起错，人多也没用。如果投票者比随机猜还差，人数越多，多数票反而越容易错。现实中成员的错误是相关的，所以效果会有上限。

## 09　Dimension Reduction

**09-01　C**　高维为什么可能伤害近邻？

- A × All examples become identical　稀疏不等于重合。
- B × Labels necessarily disappear　维数不决定标签。
- C ✓ Data become sparse relative to the space　局部相似性更难可靠估计。

> **详细解析**　维度灾难：样本数固定时，维度越高，数据在空间里越稀疏，每个点附近都很难找到真正相似的邻居。各点之间的距离也趋于接近，“最近”变得没有区分度，kNN 的局部投票就不可靠了。稀疏不等于所有样本都相同；维度多少也不决定标签是否存在。应对方法是特征选择或特征变换。

**09-02　B**　什么保留部分原列？

- A × PCA projection　构造新轴。
- B ✓ Feature selection　直接留或删。
- C × A general rotation of axes　旋转通常混合多列。

> **详细解析**　特征选择（feature selection）从原有列里挑出一个子集，列名和含义都保留，结果容易解释。PCA 构造的是新坐标轴（主成分），每个主成分都是原来多列的线性组合，属于特征变换。一般的坐标旋转也会把多列混在一起，不再是原来的列。

**09-03　B**　Filter 为什么不依赖分类器？

- A × It never uses class labels　IG 就需要目标标签。
- B ✓ It scores features without repeatedly fitting that classifier　按统计准则评分。
- C × It always learns a neural network　反而绑定模型。

> **详细解析**　Filter（过滤法）用统计准则（比如信息增益、相关系数）给每个特征打分，不需要反复训练目标分类器，所以与分类器无关，而且速度快。它并非不用标签：信息增益就需要类别标签来计算。总是训练神经网络，反而把方法绑定在某个特定模型上了。

**09-04　C**　逐列排名会漏什么？

- A × Individual scores　单列得分正是它计算的。
- B × The original feature names　仍然选择原列。
- C ✓ Feature interactions　单看不强，组合可能很强。

> **详细解析**　逐列（univariate）排名只看每个特征单独的得分，会漏掉特征之间的交互：有些特征单独看很弱，组合起来却很强（典型例子是 XOR）。它也看不出两个高分特征其实高度冗余。单列得分本来就是它算的东西，原特征名也仍然保留，所以另外两个选项都不对。

**09-05　A**　Wrapper 怎样评价子集？

- A ✓ Evaluate a chosen learner using those features　直接看该模型表现。
- B × Use only alphabetical order　名称不反映效果。
- C × Always use the largest eigenvalue　那是投影的方差线索。

> **详细解析**　Wrapper（包装法）把选定的学习器“包”进来：用候选特征子集训练这个模型，看它在验证数据上的表现，以此评价子集好坏。它直接衡量组合效果，但代价是需要反复训练、速度慢。按字母顺序挑特征毫无依据。最大特征值是 PCA 判断投影方向的依据，和 wrapper 无关。

**09-06　B**　换成树为何要重看近邻挑出的列？

- A × Trees require the same distance function　树按条件切分。
- B ✓ Learners have different inductive biases　两者利用特征的方式不同。
- C × Wrapper subsets are universally optimal　它绑定具体学习器和搜索。

> **详细解析**　Wrapper 选出的子集带着被包装学习器的归纳偏置。kNN 依赖距离，所有特征都会影响距离；决策树按条件逐个切分，会自己挑重要特征。两者利用特征的方式不同，对 kNN 最好的子集不一定对树最好，换学习器就要重新做选择。这正是 DR Tutorial Q2 的结论。树不使用距离函数；wrapper 的结果也不是普遍最优的。

**09-07　B**　前向选择从哪开始？

- A × All features　这是后向消除。
- B ✓ An empty feature set　逐列添加。
- C × All principal components　这不是原列搜索。

> **详细解析**　前向选择（forward selection）从空集出发，每一步加入一个让评分提升最多的特征，直到不再提升为止。从全部特征开始、逐个删除的是后向消除（backward elimination）。主成分不是原来的列，不属于这种子集搜索。

**09-08　C**　后向消除每步怎么办？

- A × Add one previously absent feature　这是向前加。
- B × Rotate every axis　这是变换思路。
- C ✓ Remove one feature from the current set　比较删一列后的结果。

> **详细解析**　后向消除从全部特征开始，每一步尝试删掉一列，比较删后的评分，保留最好的剩余集合，直到再删就会变差。“加入一个原本不在的特征”是前向选择的做法。旋转坐标轴是特征变换的思路。

**09-09　C**　贪心搜索为何结果不同？

- A × Both evaluate every subset necessarily　贪心只看邻近方案。
- B × A dataset has only one possible subset　每列都有留删选择。
- C ✓ Earlier choices constrain later candidates　路径不同可能陷入不同局部解。

> **详细解析**　前向选择和后向消除都是贪心搜索：每一步只看眼前最好的选择，选了就不回头。早期的选择限制了后面能走的路径，所以从不同起点出发，可能停在不同的局部最优。两者都不会评估所有子集；每列都可以选或不选，所以存在很多种子集。样卷 Q1(h) 考的就是这一点。

**09-10　A**　穷举为什么贵？

- A ✓ The subset count grows exponentially　每多一列选择组合就翻倍。
- B × Only the empty set is checked　穷举要访问所有子集。
- C × All features are averaged once　这无法比较不同组合。

> **详细解析**　每个特征都有“选”和“不选”两种状态，d 个特征一共 2ᵈ 个子集（包括空集），数量随 d 呈指数增长：13 个特征有 8192 个，30 个特征超过 10 亿个。所以穷举不可行，才需要贪心搜索。穷举必须检查所有子集，不是只检查空集；把特征平均一次也没法比较不同组合。

**09-11　C**　协方差 PCA 先做什么？

- A × Sort rows by target　不使用目标。
- B × Remove the observation with largest variance　没有这个必需步骤。
- C ✓ Subtract column means　把坐标原点移到数据中心。

> **详细解析**　协方差 PCA 的第一步是中心化：每列减去该列的均值（Y = X − x̄），把坐标原点移到数据中心，然后计算协方差矩阵 C = YᵀY / (n − 1)。PCA 是无监督方法，不用目标排序。删除方差最大的样本也不是必需的步骤。如果各列量纲差别很大，还应该再做标准化。

**09-12　B**　第一主轴取哪个方向？

- A × Minimum classification error　未使用类别监督。
- B ✓ Maximum projected variance　保留最多展开程度。
- C × Smallest eigenvalue　选到变化最少的方向。

> **详细解析**　第一主成分是让数据投影后方差最大的方向，也就是协方差矩阵最大特征值对应的特征向量，能保留最多的“展开程度”。PCA 不使用类别标签，所以不是“分类误差最小”的方向。最小特征值对应的方向，数据几乎不变化，通常是最先被舍弃的。

**09-13　C**　主方向怎样排序？

- A × By decreasing feature name length　名字没有统计意义。
- B × By row order　换行不改变协方差。
- C ✓ By decreasing eigenvalue　特征值给对应方差。

> **详细解析**　主成分按对应的特征值从大到小排序，特征值就是数据在该方向上的方差。PC1 方差最大，PC2 次之，依此类推。保留前 k 个，解释的方差比例 = 前 k 个特征值之和 / 全部特征值之和。特征名长度和行的顺序都不影响协方差矩阵。

**09-14　B**　标准 PCA 不同分量具有什么性质？

- A × They are necessarily independent　不相关不足以推出独立。
- B ✓ They are uncorrelated　协方差在主轴系对角化。
- C × They are always original columns　一般由多列线性组合。

> **详细解析**　在主成分坐标系里，协方差矩阵被对角化，不同主成分得分之间的协方差为 0，也就是互不相关。不相关不等于统计独立：只有在联合正态等特殊情况下两者才等价。主成分一般是多个原始列的线性组合，不是原来的某一列。

**09-15　A**　PCA 为什么可能丢掉有用预测信号？

- A ✓ A low-variance direction may separate classes　保方差不直接看标签。
- B × It maximises supervised accuracy　优化的是方差。
- C × It always keeps every direction　降维会舍弃部分方向。

> **详细解析**　PCA 只按方差挑方向，不看类别标签。真正能把两类分开的信息，可能恰好在一个方差很小的方向上，PCA 降维时会把它舍弃，分类效果反而变差。PCA 优化的是保留的方差，不是有监督的准确率。降维的本意就是舍弃部分方向，所以“总是保留所有方向”不对。

## 10　Clustering I · k-Means

**10-01　C**　聚类一般想要什么？

- A × Exact replication of supplied labels　训练时没有标准类别。
- B × Maximum within-group spread　会使组不紧凑。
- C ✓ High within-group similarity　同簇成员尽量像。

> **详细解析**　聚类的目标是让同一簇内的样本尽量相似（簇内紧凑），不同簇之间尽量不同（簇间分离）。聚类是无监督的，训练时没有标准类别，谈不上“复现给定标签”。“簇内差异最大”方向完全反了，那样的分组没有意义。

**10-02　A**　k-Means 的 k 是什么？

- A ✓ Number of clusters　要划分的组数。
- B × Number of neighbours voting　那是 kNN。
- C × Number of update rounds　迭代直到满足停止条件。

> **详细解析**　k-Means 的 k 是要划分的簇数，需要事先指定。参与投票的邻居数是 kNN 的 k，两个“k”经常被拿来对比考。迭代次数不是 k：算法一直重复，直到分配不再变化或者满足停止条件。

**10-03　B**　已有分组怎样求质心？

- A × Most frequent class label　聚类没有这种真值票。
- B ✓ Mean of each coordinate in the cluster　每列单独求组内均值。
- C × Farthest example　极端点不代表均值。

> **详细解析**　已知各簇成员时，质心 = 簇内所有点逐坐标（逐列）求平均。例如 Clustering Tutorial Q1 中，C1 = {x1, x3, x7, x8} 的 f1 均值是 (5.1 + 5.3 + 6.9 + 5.5) / 4 = 5.7。聚类没有类别标签，谈不上“最常见的类别”。最远的点是极端点，不能代表中心。

**10-04　C**　质心必须是原来的点吗？

- A × Yes, it must be the oldest point　均值不看到达顺序。
- B × Yes, it must be an outlier　离群值通常偏离中心。
- C ✓ No, it can lie between points　平均坐标可能从未出现。

> **详细解析**　质心是坐标的平均值，不一定和任何一个真实样本重合，可能落在几个点之间的空白位置。它与样本到达的先后顺序无关。离群点通常远离中心，不会是质心。如果要求中心必须是真实样本，那是 k-medoids 方法。

**10-05　C**　给了初始中心下一步是什么？

- A × Compute supervised accuracy　没有给标签。
- B × Choose a new k for every point　同一轮簇数固定。
- C ✓ Assign each point to its closest centre　先确定成员。

> **详细解析**　给定初始中心后，k-Means 的下一步是分配（assignment）：计算每个点到所有中心的距离，把它分给最近的中心。然后才是更新（update）：重新计算质心。没有给标签，无法计算有监督的准确率。同一轮里 k 是固定的，不会给每个点重新选 k。

**10-06　C**　一轮批量分配用哪套中心？

- A × A different randomly chosen set per point　破坏同一轮比较基础。
- B × Only the global mean　忽略各簇中心。
- C ✓ One fixed set for the whole pass　先统一分配再更新。

> **详细解析**　标准（批量）k-Means 的一轮分配中，所有点都和同一组固定的旧中心比较；等全部点都分配完，再统一更新中心。如果给每个点随机换一组中心，比较就失去了共同基础。只用全局均值会忽略各簇的中心。边分配边更新中心是另一种在线变体，不是标准做法。

**10-07　B**　只比最近时什么可以代替欧氏距离？

- A × Inverse distance minimised　会选最远。
- B ✓ Squared Euclidean distance　非负距离平方保序。
- C × Signed coordinate sum　正负可能抵消。

> **详细解析**　只需要判断“哪个中心最近”时，可以用欧氏距离的平方代替欧氏距离：距离非负，平方是单调递增的，排序结果不变，还省去开根号。最小化距离倒数，等于去找最远的中心。坐标的带符号求和会正负抵消，不能表示距离。

**10-08　A**　k-Means 目标由什么相加？

- A ✓ Squared distances to assigned centroids　只看自己所属中心。
- B × Distances to every other centre　把其他簇也算了进去。
- C × Absolute errors in class labels　没有监督标签。

> **详细解析**　k-Means 的目标函数 SSE = Σ_簇 Σ_点 ‖x − μ‖²：每个点只计算到自己所属簇质心的距离平方，再全部加起来。把到其他簇中心的距离也加进去，就不是这个目标了。聚类没有监督标签，也就没有“标签误差”。

**10-09　B**　为何多次重启？

- A × One run always finds the global optimum　没有这个保证。
- B ✓ Different local solutions may occur　不同起点可能收敛到不同分组。
- C × The feature count must change　只需换初始中心。

> **详细解析**　k-Means 只能保证收敛到局部最优，结果取决于初始中心：起点不同，可能停在不同的分组和 SSE。所以要用不同的随机种子多次运行，保留 SSE 最小的那次。单次运行不保证得到全局最优。重启只需要换初始中心，不用改特征数。Clustering Tutorial Q4 就是观察换种子后 SSE 的变化。

**10-10　B**　什么形状会让标准方法为难？

- A × Separated compact spherical groups　正适合中心距离。
- B ✓ Interlocking crescents　最近均值难沿弯曲边界分配。
- C × Tight groups far apart　相对容易区分。

> **详细解析**　k-Means 按“离哪个均值最近”来分配，边界是直线（Voronoi 划分），适合紧凑、近似球形、大小相近的簇。两个相互嵌套的弯月形，它沿直线切开，会把每个月牙劈成两半。彼此分开的紧凑球形簇正是它擅长处理的情况。

**10-11　C**　一个极端点为何能影响结果？

- A × It is ignored by definition　每个成员都参与均值。
- B × It switches the method to median updates　标准算法不自动切换。
- C ✓ It can shift the arithmetic mean　质心跟着偏移。

> **详细解析**　质心是算术平均，每个成员都参与计算。一个极端点会把均值明显拉向自己，导致质心偏移，进而影响其他点的分配。标准 k-Means 不会自动忽略离群点，也不会自动改用中位数（那是 k-medians）。

**10-12　C**　单位不一致为何要缩放？

- A × Scaling creates labels　不会产生监督答案。
- B × It guarantees a unique optimum　初始值仍有影响。
- C ✓ Large numeric ranges can dominate distance　平方差放大大尺度影响。

> **详细解析**　欧氏距离把各维差值平方后相加。如果一列以“元”为单位、另一列以“百分比”为单位，数值范围大的那一列会主导距离，其他特征几乎不起作用。所以聚类前要缩放特征。缩放不会产生标签；它也不能保证唯一的最优解，初始值仍然有影响。

**10-13　A**　什么时候可以自然停止？

- A ✓ Assignments no longer change　固定成员再求均值也稳定。
- B × Every point has a unique class label　根本没有类别真值。
- C × The objective must reach zero　一般数据有簇内差异。

> **详细解析**　自然的停止条件是分配不再改变：成员固定后，再求的均值也就不变，算法已经收敛。也可以设最大迭代次数，或者 SSE 的变化小于某个阈值。聚类根本没有真实类别。SSE 一般不可能降到 0，除非 k 等于点数，或者重复点恰好重合。

**10-14　A**　顺序首领法何时新建组？

- A ✓ Nearest leader is beyond the radius　所有已有组都太远。
- B × Nearest distance equals the radius　等号按课件加入旧组。
- C × A point matches an existing leader　应加入该组。

> **详细解析**　Sequential Leader 按顺序处理每个点：找到最近的 leader，如果距离不超过阈值 τ，就加入这一组；如果所有已有的 leader 都超过 τ，就让这个点自立为新 leader。按课件规则，距离恰好等于 τ 时加入旧组。和已有 leader 重合（距离为 0）的点，当然加入那一组。

**10-15　C**　为何不能只挑最小 SSE 的 k？

- A × SSE requires labelled examples　只需点和中心。
- B × SSE is identical for every k　可用中心数影响误差。
- C ✓ More groups can mechanically lower SSE　细分可让组内更紧。

> **详细解析**　k 越大，每个簇越小、越紧凑，SSE 会机械地下降，k = N 时 SSE = 0。所以“SSE 最小的 k”永远是最大的那个 k，没有参考意义。应该看 SSE 下降明显变缓的“肘部”，或者用轮廓系数比较不同的 k。SSE 只需要点和中心就能算，不需要标签；它也不是对所有 k 都相同。

## 11　Clustering II · Validation

**11-01　A**　凝聚法如何开始？

- A ✓ One cluster per item　从单人组向上合并。
- B × One cluster containing everything　这是分裂法起点。
- C × A labelled majority class　不需要标签。

> **详细解析**　凝聚式（agglomerative）层次聚类自底向上：开始时每个样本自成一簇，每一步合并距离最近的两个簇，直到只剩一个簇。从“所有样本一个簇”开始逐步拆分，是分裂式（divisive）。层次聚类是无监督的，不需要标签。

**11-02　B**　哪种是自上而下？

- A × Agglomerative clustering　从小组逐步合并。
- B ✓ Divisive clustering　从整体逐步拆分。
- C × Majority voting　不是构造层次树。

> **详细解析**　分裂式（divisive）聚类自顶向下：从包含所有样本的一个簇开始，逐步拆分，例如 bisecting k-Means 每次挑一个簇一分为二。凝聚式是自底向上地合并。多数投票是集成或 kNN 的决策方式，不用来构造层次树。

**11-03　B**　按距离凝聚下一步合哪两个？

- A × Largest off-diagonal distance　那是最远两簇。
- B ✓ Smallest off-diagonal cluster distance　对角是自己要跳过。
- C × Smallest diagonal entry　不能和自身合并。

> **详细解析**　凝聚式聚类每一步在距离矩阵里找最小的非对角元素，把对应的两个簇合并。对角线是簇到自身的距离（0），必须跳过，簇不能和自己合并。找最大值，就是去合并最远的两个簇，方向反了。考试画矩阵时，先圈出最小的非对角数。

**11-04　C**　单连接怎样定义？

- A × Maximum cross-cluster pair distance　这是完全连接。
- B × Distance between means　只看两个中心。
- C ✓ Minimum cross-cluster pair distance　看最靠近的一对。

> **详细解析**　单链接（single linkage）定义两簇之间的距离为跨簇点对中的最小距离，也就是最靠近的那一对点。最大距离是全链接（complete linkage）。两个簇均值之间的距离是质心法（centroid linkage）。Clustering Tutorial Q2 中，单链接距离 = min(1.204, 0.781) = 0.781。

**11-05　C**　完全连接怎样定义？

- A × Average pair distance　这是平均连接。
- B × Minimum pair distance　这是单连接。
- C ✓ Maximum cross-cluster pair distance　看最远一对。

> **详细解析**　全链接（complete linkage）定义两簇之间的距离为跨簇点对中的最大距离，也就是最远的一对点。平均距离是平均链接，最小距离是单链接。Tutorial Q2 中，全链接距离 = max(1.204, 0.781) = 1.204。

**11-06　C**　平均连接考虑哪些点对？

- A × Only within-cluster pairs　没有比较两个簇。
- B × Only the two nearest items　这退化成单连接。
- C ✓ Every pair with one member from each cluster　跨簇笛卡尔积。

> **详细解析**　平均链接（average linkage）取所有跨簇点对距离的平均：一个点来自簇 A、另一个来自簇 B，共 |A| × |B| 对。只看簇内的点对，根本没有比较两个簇。只看最近的两个点，就退化成了单链接。Tutorial Q2 中，平均链接距离 = (1.204 + 0.781) / 2 = 0.993。

**11-07　B**　哪种连接易链化？

- A × Complete　最远点抑制长链。
- B ✓ Single　一座近点桥就可拉到一起。
- C × Average　单个近点会被其他距离稀释。

> **详细解析**　单链接只要两簇之间有一对点很近，就判定两簇很近。一串彼此靠近的点像桥一样，可以把两个本来分开的大簇连成一条长链，这叫链化效应（chaining）。全链接看的是最远的一对点，会抑制长链。平均链接中，单独一对近点会被其他点对的距离平均掉。

**11-08　C**　课件强调哪种怕远端离群点？

- A × Single　取最近而非最远。
- B × Average　极端距离会被其余点对平均。
- C ✓ Complete　一个极远点就能决定最大值。

> **详细解析**　全链接取跨簇点对的最大距离，一个极远的离群点就能决定这个最大值，使包含它的簇看起来离所有簇都很远，从而影响合并顺序。单链接取最小值，不受远端点影响。平均链接中，极端距离会被其他点对平均稀释。

**11-09　C**　大小不同的簇合并后怎样更新均距？

- A × Give each group equal weight regardless of size　小组成员会被高估。
- B × Take their minimum　那是单连接更新。
- C ✓ Weight by group sizes　每个成员贡献同样多的跨簇点对。

> **详细解析**　两个大小不同的簇合并后，新簇到另一簇 K 的平均链接距离应按成员数加权：d(K, I∪J) = (|I|·d(K, I) + |J|·d(K, J)) / (|I| + |J|)，因为每个成员贡献的跨簇点对数量相同。两个旧距离直接平均，会高估小簇的影响。取两者最小值是单链接的更新规则。

**11-10　C**　横切树状图获得什么？

- A × A new training label for every feature　对象是样本而非列。
- B × The regression slope　树高度与回归无关。
- C ✓ A partition at that height　相交的树枝各代表一簇。

> **详细解析**　在距离树状图（dendrogram）的某个高度横切一刀，切线穿过几根竖枝就得到几个簇，每根竖枝下面的叶子组成一个簇。这样就得到该高度下的一种划分。它针对的是样本，不是特征，也不会产生训练标签。树的高度表示合并时的距离，与回归斜率无关。

**11-11　C**　轮廓系数的 a 是什么？

- A × Distance to the nearest outsider　看错了集合。
- B × Maximum distance to any point　不是极值。
- C ✓ Mean distance to other members of the same cluster　排除自己再平均。

> **详细解析**　对不是单点簇的样本 i，a(i) 是 i 到本簇其他所有成员的平均距离（不包括它自己），衡量它和本簇有多紧密。到最近外人的距离和 b(i) 有关，但 b 还要按簇求平均。最大距离不是平均值。单点簇的 a 没有定义，通常约定其 s = 0。

**11-12　C**　轮廓系数的 b 是什么？

- A × Smallest distance to an individual outsider　少了按簇平均。
- B × Mean over every outsider pooled together　丢掉了竞争簇边界。
- C ✓ Smallest mean distance to a competing cluster　先逐簇求均值再取最小。

> **详细解析**　b(i) 的算法：对每个其他簇，分别计算 i 到该簇所有成员的平均距离，然后取其中最小的那个，也就是“最近的竞争簇”的平均距离。只看到某一个外人的最小距离，少了按簇平均这一步。把所有外人混在一起求平均，就看不出 i 到底离哪个簇近。补充自测 S5 中，点 7 的 b = (6 + 5 + 3) / 3 = 4.667。

**11-13　C**　负的轮廓系数意味着什么？

- A × Perfect separation　这种情况应接近正一。
- B × All distances must be negative　距离非负，差可以为负。
- C ✓ A competing cluster is closer on average　b 小于 a，可能分错。

> **详细解析**　s(i) = (b − a) / max(a, b)。s 为负，说明 b < a：i 到某个其他簇的平均距离，比到本簇还近，它很可能被分错了簇。完美分离时 s 接近 +1。距离本身都是非负的，但 b − a 这个差可以为负。s 接近 0，表示样本处在两簇的边界上。

**11-14　B**　平均轮廓系数怎样选 k？

- A × Always minimise ASW　低值提示重叠或错分。
- B ✓ Look for a peak across candidates　兼顾簇内紧凑和簇间分离。
- C × Choose the largest k by definition　标准是指标表现。

> **详细解析**　平均轮廓系数 ASW 是所有样本 s(i) 的平均，兼顾簇内紧凑和簇间分离。对每个候选 k 分别聚类并计算 ASW，选 ASW 达到峰值的 k。最小化 ASW 是反方向：低值说明簇重叠或分错。“k 越大越好”不成立，判断标准是指标表现。和 SSE 不同，ASW 不会随 k 增大而机械上升。

**11-15　C**　什么属于外部验证依据？

- A × Within-cluster SSE　只用本次分组和坐标。
- B × Silhouette width alone　仅靠点间距离及分组。
- C ✓ Independent domain categories　来自分组之外的参照。

> **详细解析**　外部验证（external validation）用聚类结果之外的参照来评价，比如已知的类别标签或领域专家给的分组，看聚类和它们是否吻合。簇内 SSE 和轮廓系数只用这次的分组和点之间的距离，属于内部验证。样卷 Q1(e) 问的就是在什么情形下使用聚类验证指标。

<div style="break-before:page"></div>

# 考前一页速查

| 线索 | 马上写什么 |
| --- | --- |
| 读题 | outline 写定义和特点，explain 写原因与后果，compare 用相同维度，calculate 留代入和单位。 |
| 任务 | 有标签分类别 classification、猜数 regression。无标签找群 clustering。训练好新题差 overfitting，两边差警惕 underfitting。 |
| 评估 | 行真实、列预测时 P 看列、R 看行。F1=2TP/(2TP+FP+FN)，Acc=对角和/N，BAR=(TPR+TNR)/2。ROC 横 FPR 纵 TPR。验证调参，测试收尾。 |
| kNN | 训练范围缩放 → 距离升序 → 前 k 个 → 等票或 Σ1/d。零距离另判。k 小怕噪声，大偏多数。 |
| ID3 | H=−Σp log₂p，IG=父熵−Σ(子人数/父人数)子熵。取最大，防唯一 ID。 |
| NB | 给定类才独立。score=先验×各类内比例之积，各分数再除总和。先验只乘一次。 |
| OLS | b₁=Sxy/Sxx，b₀=ȳ−b₁x̄。SST=SSR+SSE，R²=SSR/SST。t=b₁/√[SSE/((n−2)Sxx)]，双尾比绝对值。 |
| GD / Logistic | δ=ŷ−y，半均方损失用平均 δ、平均 δx，同步减 α 倍梯度。log odds=z，p=σ(z)，OR=exp(b₁)。 |
| 网络 | z=Σwx+b，σ=1/(1+exp(−z))，ReLU=max(0,z)。前馈无环，反传求导。交叉熵取真类概率的负对数再平均。 |
| 集成 / 降维 | Bagging 抽行有放回，Subspace 抽列，Boosting 追错例。Filter 看统计，Wrapper 试模型，PCA 中心化后取大特征值方向。 |
| 聚类 | k-Means 逐列均值、最近分配、重复，SSE 加平方。Single 最小易链化，Complete 最大怕离群，Average 跨组全平均。外层总合最近簇。 |
| 验证 | a 排自己，b 取最小外簇均距。s=(b−a)/max(a,b)，ASW 看峰值。最后查正类、对数底、单位、题号。 |
