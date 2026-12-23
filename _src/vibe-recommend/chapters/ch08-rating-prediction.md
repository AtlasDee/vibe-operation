# 第 8 章：评分预测问题

## Core Idea
评分预测是把稀疏评分矩阵"填空"：用已知的三元组 (u, i, r) 预测缺失的 r_ui，用测试集 RMSE 衡量好坏。解法按复杂度逐层叠加：平均值（全局、用户、物品、类类平均值）→ 基于邻域的方法 → 隐语义模型/矩阵分解（Funk-SVD/LFM → BiasSVD → SVD++ → 加入时间信息的 TSVD/TimeSVD++）→ 模型融合。Netflix Prize 的经验是：精度上限靠很多模型融合起来才能逼近，单个模型做不到。TopN 推荐更贴近真实产品；评分预测是学术界的主战场，最有用的产出是一套可复用的建模思路：把偏置拆开、把邻域做成可学习参数、把时间当作新的一维来分解、把模型残差逐级拟合。

## Frameworks Introduced
- **离线实验方法（RMSE）**：先切分训练集/测试集，在训练集上建模，在测试集上算 RMSE。
  - When to use：评分预测类任务的一切算法对比。
  - How：与时间无关的任务，对每个用户均匀随机抽一部分评分作测试集；与时间相关的任务，用旧行为训练、新行为测试（Netflix 的做法：每个用户的评分按时间排序，最后 10% 作测试集，前 90% 作训练集）。
- **类类平均值**：同类用户对同类物品的平均分，用两个分类函数 φ(u)、ψ(i) 定义"类"。
  - When to use：要一个计算便宜的基线，或作为级联融合的基础预测器。
  - How：全局平均值、用户评分平均值、物品评分平均值都是它的特例（φ、ψ 取常数 0 或取 ID 本身）。其他分组方式：按平均分分组（UserVoteCluster/ItemVoteCluster，取 int(平均分×2)）、按用户活跃度/物品流行度排序后等分成 N 类。
- **隐语义模型（LFM / Funk-SVD）及其改进链**：R̂ = PᵀQ，只在观测到的评分上最小化带正则的平方误差，用随机梯度下降求解。
  - When to use：大规模稀疏评分矩阵，传统 SVD 跑不动的时候。
  - How：LFM →（加 μ、b_u、b_i）BiasSVD →（加用户历史评过分的物品的隐式向量）SVD++ →（让偏置和用户向量随时间变化）TimeSVD++。
  - Why it works / failure mode：只拟合观测值，不补全稠密矩阵，存储和计算都和评分数成正比。不加正则会过拟合；学习速率不衰减会不收敛。
- **模型融合**：级联融合（下一个预测器去拟合上一个的残差）和加权融合（K 个预测器做线性加权）。
  - When to use：已经有多个预测器，还想再降误差。Netflix Prize 冠军融合了上百个模型。
  - How：级联融合适合简单预测器（如平均值）逐级叠加。加权融合必须在一个"仿测试集"的留出集上求权重，见下面的三步法。
  - Why it works / failure mode：不同模型的误差不完全相关，融合后能互相抵消。如果在训练集上直接求融合权重，结果会过拟合。

## Key Concepts
- **RMSE**：测试集上 (r_ui − r̂_ui)² 的均值再开方，评分预测的目标就是让它最小。
- **缺失值（missing value）**：评分矩阵里没有评分的格子，通常占 95% 以上；评分预测就是填这些格子。
- **类类平均值**：用训练集里 φ(u) 类用户对 ψ(i) 类物品的评分均值作为预测。
- **修正的余弦相似度（adjust cosine similarity）**：计算物品相似度前，先让每个评分减去该用户的平均分。Sarwar 在 MovieLens 上测得它的 MAE 优于普通余弦相似度和皮尔逊系数（单个数据集的结论）。
- **用户偏置 b_u / 物品偏置 b_i**：评分里只跟用户（严苛还是宽容）或只跟物品（质量高低）有关的那部分。μ 则反映网站整体的打分倾向。
- **SVD++**：在 BiasSVD 的基础上，用户向量再加上他评过分的物品的隐式向量 y_j 的归一化和，相当于把可学习的 ItemCF 并进了 LFM。
- **级联融合**：每个新预测器都用全部样本去拟合旧模型的残差，再加到旧模型上（类似 Adaboost，但不对样本重新采样）。
- **TSVD**：把"用户-物品-时间"三维矩阵按零维、一维、二维、三维逐层分解。

## Mental Models
- 把各种平均值看作同一个公式取不同的分类函数：要试新基线，只需写一个新的 GetGroup。
- 把 BiasSVD 看作分阶分解：μ 是零维，b_u、b_i 是一维，p_uᵀq_i 是二维。要加时间维时，就在每一阶上补上和 t 相关的项。
- 训练集 RMSE 低而测试集 RMSE 高，就是过拟合信号：表 8-2 中 IdCluster×ItemVoteCluster 的训练误差 0.9055 是全表最低，但测试误差只有 0.9449。要按测试集选模型。
- 在用户规模巨大时，邻域方法用物品而不用用户（Netflix 上用户相似度矩阵存不下）。邻域参数太多时就分解它（w_ij = x_iᵀy_j）。

## Anti-patterns
- 用传统 SVD 做生产系统：要先把稀疏矩阵补成稠密矩阵，存储爆炸；而且 SVD 在 1000 维以上就很慢。这类论文的实验通常只有几百个用户、几百个物品。
- 和时间相关的任务用随机切分：会让模型用未来的行为预测过去，离线结果虚高。
- 在训练集上直接求加权融合系数：系数会过拟合。
- 把 ItemCF 的 w_ij 直接当 n² 个自由参数去学：矩阵稠密、参数太多、容易过拟合。应改成分解形式，参数降到 2·n·F 个。
- 把一个数据集上的实验结论当定论（比如哪种相似度最好）：换个数据集可能完全相反，要在自己的数据上重做实验。

## Formulas & Code Examples
```text
符号：r_ui 真实评分；r̂_ui 预测评分；N(u) 用户 u 评过分的物品集合；N(i) 给物品 i 评过分的用户集合；
     μ 全局平均值；r̄_u / r̄_i 用户 / 物品评分平均值；F 隐类个数；α 学习速率；λ 正则化参数

RMSE = sqrt( Σ_{(u,i)∈Test} (r_ui − r̂_ui)² / |Test| )

类类平均值：r̂_ui = 训练集中满足 φ(v)=φ(u)、ψ(j)=ψ(i) 的所有 r_vj 的平均
  φ≡0, ψ≡0 → 全局平均值；φ(u)=u, ψ≡0 → 用户评分平均值；φ≡0, ψ(i)=i → 物品评分平均值

UserCF：r̂_ui = r̄_u + Σ_{v∈S(u,K)∩N(i)} w_uv (r_vi − r̄_v) / Σ |w_uv|     （w_uv 用皮尔逊系数）
ItemCF：r̂_ui = r̄_i + Σ_{j∈S(i,K)∩N(u)} w_ij (r_uj − r̄_i) / Σ |w_ij|
  修正的余弦相似度：w_ij = Σ_u (r_ui − r̄_u)(r_uj − r̄_u) / sqrt(Σ_u (r_ui − r̄_u)² · Σ_u (r_uj − r̄_u)²)

传统 SVD：先用平均值补全得到 R'，R' = Uᵀ S V；只保留最大的 f 个奇异值 → R_f = U_fᵀ S_f V_f

LFM / Funk-SVD：r̂_ui = Σ_f p_uf q_if = p_uᵀ q_i
  C = Σ_{(u,i)∈Train} (r_ui − p_uᵀq_i)² + λ(‖p_u‖² + ‖q_i‖²)
  e_ui = r_ui − r̂_ui
  p_uf ← p_uf + α(e_ui·q_if − λ·p_uf)
  q_if ← q_if + α(e_ui·p_uf − λ·q_if)
  每轮迭代后 α ← 0.9α；P、Q 初始化为与 1/sqrt(F) 成正比的随机数

BiasSVD：r̂_ui = μ + b_u + b_i + p_uᵀ q_i     （μ 直接统计；b_u、b_i 初始化为 0，再学习）
  b_u ← b_u + α(e_ui − λ·b_u)；b_i ← b_i + α(e_ui − λ·b_i)

可学习的 ItemCF：r̂_ui = |N(u)|^(-1/2) Σ_{j∈N(u)} w_ij r_uj，损失加 λ w_ij²（n² 个参数）
  分解：w_ij → x_iᵀ y_j（2nF 个参数）
SVD++（令 x = q）：r̂_ui = μ + b_u + b_i + q_iᵀ ( p_u + |N(u)|^(-1/2) Σ_{j∈N(u)} y_j )

TItemCF（BigChaos）：r̂_uit = Σ_{j∈N(u)∩S(i,K)} f(w_ij, Δt) r_uj / Σ f(w_ij, Δt)，Δt = t_ui − t_uj
  f(w_ij, Δt) = σ( δ · w_ij · exp(−|Δt| / β) )，σ(x) = 1/(1+e^(−x))     （|Δt| 越大权重越小）
TSVD：r̂_uit = μ + b_u + b_i + b_t + p_uᵀq_i + x_uᵀy_t + s_iᵀz_t + Σ_f g_uf h_if l_tf
  b_t 整体均分随时间的变化；x_uᵀy_t 用户均分随时间的变化；s_iᵀz_t 物品均分随时间的变化；最后一项是用户兴趣随时间的变化
TimeSVD++：r̂_uit = μ + b_u(t) + b_i(t) + q_iᵀ( p_u(t) + |N(u)|^(-1/2) Σ y_j )
  b_u(t) = b_u + α_u·dev_u(t) + b_ut + b_{u,period(t)}，dev_u(t) = sign(t − t_u)·|t − t_u|^β
  b_i(t) = b_i + b_it + b_{i,period(t)}；p_uf(t) = p_uf + p_utf
  t_u 是用户 u 所有评分的平均时间；period(t) 表示季节效应，如 t 所在的月份

级联融合：C = Σ_{(u,i)∈Train} ( r_ui − r̂_ui^(k) − r̂_ui^(k+1) )²
加权融合：r̂ = Σ_{k=1..K} α_k r̂^(k)，α_k 在留出集 A2 上用最小二乘法求解
```

BiasSVD 的 SGD 训练（在原书代码基础上修正了 k/f 下标混用，lambda 改名为 lam）：
```python
def train_bias_lfm(train, F, n, alpha, lam):
    mu = sum(r for _, _, r in train) / len(train)
    bu, bi, p, q = {}, {}, {}, {}
    for u, i, _ in train:
        bu.setdefault(u, 0.0); bi.setdefault(i, 0.0)
        p.setdefault(u, [random.random() / math.sqrt(F) for _ in range(F)])
        q.setdefault(i, [random.random() / math.sqrt(F) for _ in range(F)])
    for _ in range(n):
        for u, i, rui in train:
            eui = rui - predict(u, i, mu, bu, bi, p, q)
            bu[u] += alpha * (eui - lam * bu[u])
            bi[i] += alpha * (eui - lam * bi[i])
            for f in range(F):
                puf, qif = p[u][f], q[i][f]
                p[u][f] += alpha * (eui * qif - lam * puf)
                q[i][f] += alpha * (eui * puf - lam * qif)
        alpha *= 0.9                      # 学习速率逐轮衰减，帮助收敛
    return mu, bu, bi, p, q

def predict(u, i, mu, bu, bi, p, q):
    return mu + bu[u] + bi[i] + sum(a * b for a, b in zip(p[u], q[i]))
```
类类平均值的书中实现在分母上加了平滑项：`total / (count + 1.0)`；级联版本用 `+ alpha`，而且累加的是残差 `vote − predict`。

## Reference Tables
**MovieLens 上的平均值方法（Test RMSE）**：单独使用（表 8-2）与按行顺序做级联融合后（表 8-3）

| UserGroup | ItemGroup | 单独使用 | 级联累加后 |
|---|---|---|---|
| Cluster | Cluster（全局平均值） | 1.1167 | 1.1167 |
| IdCluster | Cluster（用户评分平均值） | 1.0351 | 1.0344 |
| Cluster | IdCluster（物品评分平均值） | 0.9779 | 0.9274 |
| UserActivityCluster | Cluster | 1.1093 | 0.9254 |
| Cluster | ItemPopularityCluster | 1.0891 | 0.9253 |
| UserVoteCluster | Cluster | 1.0425 | 0.9222 |
| Cluster | ItemVoteCluster | 0.9864 | 0.9221 |
| UserVoteCluster | ItemVoteCluster | **0.9342**（单个最优） | 0.9205 |
| UserActivityCluster | ItemPopularityCluster | 1.0847 | **0.9202** |

另有单独使用的组合：UserVoteCluster×IdCluster 0.9441，IdCluster×ItemVoteCluster 0.9449。最简单的平均值预测器做级联融合，也能把 RMSE 从 0.9342 降到 0.9202。

**Netflix Prize 上著名算法的 RMSE（表 8-4）**

| 方法 | 参数 | RMSE |
|---|---|---|
| Global Average | — | 1.1296 |
| Item Average | — | 1.0526 |
| ItemCF | K = 25 | 0.9496 |
| RSVD | F = 96 | 0.9094 |
| Bias-RSVD | F = 96 | 0.9039 |
| SVD++ | F = 50 | 0.8952 |
| TimeSVD++ | F = 50 | 0.8824 |

## Worked Example
用表 8-1 的 5 个用户 × 6 部电影（17 条评分）预测用户 A 对《变形金刚》和《黑客帝国》的评分：

```text
全局平均值 μ = 66 / 17 ≈ 3.88
用户评分平均值 r̄_A = (1+5+4+5)/4 = 3.75          → b_A ≈ 3.75 − 3.88 = −0.13
物品评分平均值 r̄_变形金刚 = (2+4+5)/3 ≈ 3.67      → b_i ≈ −0.22
物品评分平均值 r̄_黑客帝国 = (5+5+4)/3 ≈ 4.67      → b_i ≈ +0.78

只用平均值：变形金刚 ≈ 3.88 / 3.75 / 3.67（全局 / 用户 / 物品）
偏置基线 μ + b_u + b_i（即 BiasSVD 去掉 p_uᵀq_i）：
  变形金刚 ≈ 3.88 − 0.13 − 0.22 = 3.53
  黑客帝国 ≈ 3.88 − 0.13 + 0.78 = 4.53
```
这里的 b_u、b_i 是直接用"平均值 − μ"估计的；实际训练中它们由 SGD 学出，再由 p_uᵀq_i 拟合剩下的个性化残差。这个分层顺序就是从平均值到 BiasSVD 再到级联融合的思路。

## Key Takeaways
- 先用平均值基线把 RMSE 的下限定住（全局平均值 1.12 → 类类平均值 0.93），复杂模型的收益要相对这个基线来衡量。
- 生产环境用 Funk-SVD/LFM，不用传统 SVD。默认加上偏置项（BiasSVD）；有用户历史行为就上 SVD++；有时间戳就让偏置和用户向量随 t 变化。
- SGD 的默认做法：P、Q 用约 1/sqrt(F) 量级的随机数初始化，b_u、b_i 初始化为 0，α 每轮乘 0.9，λ 正则不能省。
- 融合是最后的精度来源：简单模型用级联融合；多个异构模型用加权融合，权重在 A1/A2 留出集上用最小二乘法求。融合本质上是回归问题，任何回归算法都能用。

## Connects To
- **ch01 评测指标**：RMSE/MAE 属于预测准确度；本章的离线实验切分方法和第 1 章的离线评测流程是一致的。
- **ch02 用户行为/协同过滤**：UserCF/ItemCF 从 TopN 推荐迁移到评分预测时，要用"减去均值的加权平均"并改用皮尔逊/修正余弦相似度；LFM 在第 2/3 章用于 TopN，这里用于显式评分。
- **ch03 冷启动**：新用户、新物品没有 p_u、q_i 时，GetGroup 返回 −1，只能退回全局平均值或物品评分平均值。
- **ch05 上下文**：时间衰减（TItemCF 的 exp(−|Δt|/β)）、季节效应 period(t) 与第 5 章的时间上下文建模一脉相承。
- **ch06 社交网络**：后记的经验之一是"不必花时间计算相似兴趣的用户，可以直接用社会网络数据"。
- **ch07 系统架构**：多模型融合对应第 7 章中多个推荐引擎的结果合并与排序。
