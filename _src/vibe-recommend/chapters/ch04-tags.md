# 第 4 章：利用用户标签数据

## Core Idea
推荐系统联系用户与物品有三条路径：物品相似（ItemCF）、用户相似（UserCF）、**特征**。标签是最直接的一种特征：用户 u 给物品 i 打标签 b，b 同时描述了 u 的兴趣和 i 的语义。UGC（User Generated Content）标签系统靠群体智能，为音乐、视频这类难以做内容分析的物品拿到准确的关键词描述。标签场景有两个推荐问题：**基于标签推荐物品**，以及**给用户推荐标签**（在用户打标签时推荐合适的词）。

## Frameworks Introduced
- **SimpleTagBased → TagBasedTFIDF → TagBasedTFIDF++（逐级改进链）**
  - When to use：只有 `(用户, 物品, 标签)` 三元组，要给用户推荐物品。
  - How：统计用户常用的标签和每个标签下的热门物品，沿 `用户→标签→物品` 路径累加打分。在此基础上，TFIDF 惩罚热门标签，TFIDF++ 再加上惩罚热门物品。
  - Why it works / failure mode：按次数加权会让热门标签、热门物品的权重过大，结果不够个性化；`log(1+流行度)` 分母把这部分权重压下来。TFIDF++ 只让多样性略降，其余指标都提升，说明**适当惩罚热门不会伤害离线精度**。
- **标签扩展（解决数据稀疏）**
  - When to use：新用户、新物品，或者 `B(u)∩B(i)` 太小、连不上物品。
  - How：标签相似度优先查同义词词典，没有词典就用同一物品上的标签共现算余弦（也可以用 topic model）。对打过的标签数少于 20 的用户，取其各标签的相关标签，聚合排序后取前 20 个。准确率和召回率上升，覆盖率和新颖度略降。
- **标签清理**：不是所有标签都能反映兴趣。情绪词（如"不好笑"）不能当兴趣，实体词（如"成龙"）可以。做法有三：去高频停止词；合并词根不同的同义词（recommender system / recommendation system）；合并分隔符不同的同义词（collaborative_filtering / collaborative-filtering）。还可以让用户反馈标签是否合适（MovieLens、Jinni 的做法）。**标签要拿来当推荐解释时，必须先清理。**
- **基于图的推荐（用户—物品—标签图）**：三类顶点。每条记录 `(u,i,b)` 让 u-i、u-b、i-b 三条边的权重各加 1，然后用 PersonalRank（ch02）算各物品相对当前用户的相关性，取前 N 个。**SimpleTagGraph** 只保留有向边 `u→b→i`、去掉 u-i 边，令 K=1 并设定边权，就等价于 SimpleTagBased，也就是 `P(i|u)=Σ_b P(i|b)P(b|u)`。
- **基于标签的推荐解释（豆瓣模式）**：标签云展示兴趣分布，点某个标签再看该标签下的推荐。可解释性被拆成两步（标签云有道理、标签→物品有道理），每一步都比直接解释"为什么推荐这本书"容易。用户长期兴趣广、当天兴趣窄，让用户自己选标签也提高了多样性。
- **标签推荐四法**：PopularTags（全站热门）、ItemPopularTags（物品上热门）、UserPopularTags（用户自己常用）、**HybridPopularTags**（后两者各自按最大值归一化后线性加权）。冷启动有两种补救：完全没有结果时，从物品内容抽关键词当标签（参见 3.4 节）；有结果但很少时（如只有一个 nosql），用标签扩展补出相关词。
- **基于图的标签推荐**：同一张三类顶点图跑 PersonalRank，但只给 v(u)、v(i) 非零启动概率：`r_v(u)=α`，`r_v(i)=1−α`，其余为 0；α 由离线实验确定。

## Key Concepts
- **UGC 标签**：普通用户（而非作者或专家）给物品打的标签，是一种无层次结构、描述语义的关键词。
- **三元组 (u, i, b)**：一次打标签行为，本章算法的唯一输入。
- **标签流行度**：一个标签被一个用户用在一个物品上，流行度加 1；其分布是长尾（Power Law），双对数坐标下近似直线。
- **n_b^(u)**：标签 b 被多少个不同用户使用过。TF-IDF 惩罚项里用的是这个数，而不是标签被使用的次数。
- **tag preference / tag relevance**：Jesse Vig 把用户—物品关系拆成两个因素，用户对标签的兴趣和标签与物品的相关度。
- **标签类型**（Golder）：物品是什么、物品种类、谁拥有物品、用户观点、用户相关（my favorite）、用户任务（to read）。打标签的动机（Morgan Ames）分两个维度：给自己用还是给他人用，组织内容还是传达信息。

## Mental Models
- **把标签看作用户与物品之间的中间节点**：用户→标签→物品，任何基于标签的打分都是对这条路径加权求和，也就是图上的一步游走。
- **在标签数据上沿用 ItemCF/UserCF 的经验：热门要惩罚**，统一除以 `log(1+流行度)`。
- **给用户推荐标签时，物品信号比用户信号可靠**：用户兴趣很广，给武侠小说打标签时不会去参考自己给编程书打过的标签。所以 Item > User，再把两者融合会更好。
- **在要把标签展示给用户时用客观事实类标签**：问卷显示客观类标签（sci-fi、world war ii）在各项上都优于主观感受类标签（funny、dark）。

## Anti-patterns
- 把情绪类或评价类标签当作兴趣，据此推荐同标签物品（用户打了"不好笑"，就去推更多"不好笑"的视频）。
- 不清理就把标签当推荐解释：停止词、情绪词、一组同义词同时出现在解释里。
- HybridPopularTags 不做归一化就相加：热门物品会淹没用户信号，活跃用户也会淹没物品信号。
- 标签推荐实验仍按 (user,item) 切分：物品推荐实验以 (user,item) 为键切分，同一用户—物品对的所有标签要么都在训练集、要么都在测试集；标签推荐实验要改成以 (user,item,tag) 为键切分。
- 在生产系统里直接上张量分解、LDA 这类重型方法：作者认为它们复杂度高，落地困难很多。

## Formulas & Code Examples
```text
长尾：  log n(k) = α·log k + β   ⇔   n(k) = e^β · k^α      (k=流行度, n(k)=流行度为k的标签数, α<0)

物品推荐评测（R(u)=给u的TopN列表, T(u)=测试集中u打过标签的物品）：准确率/召回率/覆盖率同 ch01，另有
  Diversity(R(u)) = 1 − Σ_{i,j∈R(u),i≠j} Sim(item_tags[i], item_tags[j]) / (½|R(u)|(|R(u)|−1))
       (Sim 为物品标签向量余弦；系统多样性 = 各用户列表多样性的平均)
  AveragePopularity = Σ_u Σ_{i∈R(u)} log(1+item_pop(i)) / Σ_u Σ_{i∈R(u)} 1
       (item_pop(i) = 给 i 打过标签的用户数；值越小越新颖)

打分（n_{u,b}=u用b的次数, n_{b,i}=i被打b的次数, n_b^(u)=用过b的用户数, n_i^(u)=给i打过标签的用户数）：
  SimpleTagBased   p(u,i) = Σ_b n_{u,b} · n_{b,i}
  TagBasedTFIDF    p(u,i) = Σ_b n_{u,b}/log(1+n_b^(u)) · n_{b,i}
  TagBasedTFIDF++  p(u,i) = Σ_b n_{u,b}/log(1+n_b^(u)) · n_{b,i}/log(1+n_i^(u))

标签相似度（N(b)=有标签b的物品集合, n_{b,i}=给i打b的用户数）：
  sim(b,b') = Σ_{i∈N(b)∩N(b')} n_{b,i}·n_{b',i} / sqrt( Σ_{i∈N(b)} n_{b,i}² · Σ_{i∈N(b')} n_{b',i}² )

标签推荐评测：把 R(u)/T(u) 换成 (u,i) 对上的推荐标签集 R(u,i) 与实际标签集 T(u,i)，求和后计算准确率和召回率
HybridPopularTags：score(b) = (1−α)·n_{u,b}/max_b n_{u,b} + α·n_{i,b}/max_b n_{i,b}
```

```python
import math
from operator import itemgetter

def recommend_tfidf_pp(user, user_tags, tag_items, user_items,
                       tag_users, item_users, N=10):
    """TagBasedTFIDF++：标签权重除以 log(1+用过该标签的用户数)，物品权重除以 log(1+给该物品打标签的用户数)"""
    tagged = user_items.get(user, {})
    scores = {}
    for tag, n_ub in user_tags[user].items():
        w_ub = n_ub / math.log(1 + len(tag_users[tag]))
        for item, n_bi in tag_items[tag].items():
            if item in tagged:          # 已打过标签的物品不再推荐
                continue
            w_bi = n_bi / math.log(1 + len(item_users[item]))
            scores[item] = scores.get(item, 0) + w_ub * w_bi
    return sorted(scores.items(), key=itemgetter(1), reverse=True)[:N]
# 去掉 w_bi 的分母 = TagBasedTFIDF；两个分母都去掉 = SimpleTagBased
```

## Reference Tables
数据集：Delicious（只取 Wordpress/BlogSpot/TechCrunch 博客网页）和 CiteULike（取稠密部分），各约 1.2 万用户、40 万条记录。按 (user,item) 随机分 10 份，9:1 做 10 次交叉验证。

**表 A：基于标签的物品推荐（召回率 / 准确率 / 覆盖率 / 多样性 / 平均热门度↓）**

| 算法 | CiteULike | Delicious |
|---|---|---|
| SimpleTagBased | 7.45% / 2.25% / 49.79% / 0.7088 / 3.33 | 7.19% / 1.24% / 19.05% / 0.6073 / 5.22 |
| TagBasedTFIDF | 11.02% / 3.32% / 63.92% / 0.7469 / 3.20 | 8.33% / 1.43% / 23.95% / 0.6455 / 5.08 |
| TagBasedTFIDF++ | 11.79% / 3.56% / 75.68% / 0.7346 / 2.83 | 8.88% / 1.53% / 36.98% / 0.6338 / 4.83 |
| ＋标签扩展 | 12.38% / 3.74% / 74.60% / 0.7133 / 2.92 | 9.04% / 1.55% / 37.09% / 0.6261 / 4.85 |

结论：TFIDF 相对 Simple 全指标提升。TFIDF++ 相对 TFIDF 除多样性略降外全部提升。标签扩展进一步提高了准确率和召回率，覆盖率和新颖度略有回落。

**表 B：标签推荐，N=10（准确率 / 召回率）**

| 算法 | Delicious | CiteULike |
|---|---|---|
| PopularTags | 7.32% / 19.88% | 2.21% / 7.75% |
| UserPopularTags | 11.84% / 32.16% | 10.85% / 38.00% |
| ItemPopularTags | 23.80% / 64.63% | 12.94% / 45.33% |

**表 C：HybridPopularTags 融合系数 α（α=0 等于 UserPopularTags，α=1 等于 ItemPopularTags）**

| α | Del 准确率 | Del 召回率 | Cite 准确率 | Cite 召回率 |
|---|---|---|---|---|
| 0.0 | 11.84% | 32.16% | 10.85% | 38.00% |
| 0.6 | 23.99% | 65.15% | **16.24%** | **56.90%** |
| 0.8 | **25.15%** | **68.30%** | 15.45% | 54.12% |
| 1.0 | 23.80% | 64.63% | 12.94% | 45.33% |

结论：两个数据集上，融合后的最优精度都高于单独使用任一算法的精度。Delicious 的最优点在 α≈0.8，CiteULike 在 α≈0.6；最优值偏向物品一侧。

**表 D：Tagsplanations 四种解释界面（Jesse Vig，MovieLens 问卷）**

| 问题 | 排序 |
|---|---|
| 帮我理解为什么推荐 | RelSort > PrefOnly ≥ PrefSort > RelOnly |
| 帮我判断是否喜欢 | RelSort > PrefSort > PrefOnly > RelOnly |
| 帮我判断是否符合当前兴趣 | RelSort > PrefSort > RelOnly > PrefOnly |
| 总体满意度 | PrefOnly > RelSort > PrefSort > RelOnly |

Rel/Pref 表示标签按物品相关度还是按用户兴趣排序；Sort 表示两种值都展示，Only 表示只展示排序所用的那一种。作者的结论：tag preference 更有助于理解推荐原因，tag relevance 更有助于判断是否符合当前兴趣，客观类标签优于主观类标签。

**标签系统的作用**（Shilad Sen 问卷，同意比例）：表达 30%、学习 27%、组织 23%、发现 19%、决策 14%。

## Worked Example
下面用书中豆瓣《MongoDB 权威指南》的案例走一遍 HybridPopularTags，计数为示意。
- 用户常用标签 `user_tags[u] = {历史:8, 传记:4, 数据库:2}`，最大值 8，归一化后为 历史 1.0、传记 0.5、数据库 0.25。
- 物品常用标签 `item_tags[i] = {nosql:30, 数据库:15, MongoDB:10}`，最大值 30，归一化后为 nosql 1.0、数据库 0.5、MongoDB 0.33。
- 取 α=0.8，按 `score = 0.2·用户归一化 + 0.8·物品归一化` 计算：nosql 0.80、数据库 0.05+0.40=**0.45**、MongoDB 0.27、历史 0.20、传记 0.10。
- 排序后，与本书无关的"历史/传记"沉到后面，用户与物品都出现过的"数据库"被提前。如果不做归一化，物品上的计数 30 会把用户信号完全淹没。
- 融合精度已接近 70%，所以豆瓣直接把"我的标签"和"常用标签"分两栏展示。

## Key Takeaways
1. 标签是用户—物品之间的语义桥梁，物品打分可以统一写成 `Σ_b w(u,b)·w(b,i)`。
2. 先上 TagBasedTFIDF++：同时用 `log(1+用户数)` 惩罚热门标签和热门物品，精度、覆盖率、新颖度一起提升。
3. 稀疏时做标签扩展（以共现余弦为标签相似度，打过的标签少于 20 个的用户补到 20 个），以少量覆盖率和新颖度换精度。
4. 标签在建模前和展示前都要清理，展示时优先用客观事实类标签。
5. 给用户推荐标签时，物品热门标签远强于用户常用标签，归一化后线性融合（α≈0.6–0.8）效果最好。
6. 图模型（三类顶点 + PersonalRank）统一了物品推荐和标签推荐，两者只差启动概率的设定。
7. 用标签云组织推荐结果，能同时拿到多样性和可解释性。

## Connects To
- **ch01 评测指标**：本章的准确率、召回率、覆盖率、多样性（基于标签向量余弦）、新颖度（平均热门度）都沿用第 1 章的定义。
- **ch02 用户行为/协同过滤**：长尾分布、惩罚热门的思路与 ItemCF/UserCF 一致；PersonalRank 直接复用。
- **ch03 冷启动**：标签推荐的冷启动靠从内容抽关键词（3.4 节关键词向量），物品推荐的冷启动靠标签扩展。
- **ch05 上下文**：本章不考虑打标签时间，时间上下文可以叠加进来。**ch06 社交网络**：图上可以再并入社交边。
- **ch07 系统架构**："用户→特征→物品"在第 7 章被泛化为通用架构，标签是其中一种特征。**ch08 评分预测**：隐语义向量是与标签并列的另一种特征表示。
