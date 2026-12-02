# Multivariate Analysis with Python
**Graduate coursework portfolio | National Yang Ming Chiao Tung University (NYCU)**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Statistics](https://img.shields.io/badge/Statistics-6366F1?style=flat-square)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-16A34A?style=flat-square)
![Sustainable Mobility](https://img.shields.io/badge/Sustainable_Mobility-0891B2?style=flat-square)

[English](#introduction) | [繁體中文](#traditional-chinese)

## Introduction

### About this portfolio

Four graduate-level case studies demonstrating applied statistics, machine learning and analytical problem-solving with Python. The featured group project investigates cycling behavior in Greater Taipei in the context of sustainable mobility and net-zero policy.

The portfolio connects data preparation, hypothesis testing, feature engineering, segmentation, model evaluation and decision support. These skills are transferable to transportation planning, operations, supply chain and sustainability analytics.

### Project index

| Case study | Methods | Selected evidence |
| --- | --- | --- |
| [01 · Academic achievement — MANOVA](01-manova/manova_anova.ipynb) | Factorial MANOVA, ANOVA, assumption checks, Scheffé comparisons | Saved Wilks' λ = 0.9288, p = 0.0080 for ethnicity |
| [02 · Event classification — Discriminant analysis](02-discriminant-analysis/MA_HW3.ipynb) | Missing-data handling, class balancing, LDA, random forest feature importance | 232 balanced observations; four-feature LDA in-sample accuracy 59.5% |
| [03 · Regional indicator analysis — PCA](03-principal-component-analysis/MA_HW4%28PCA%29.ipynb) | Data cleaning, scaling, correlation analysis, PCA of 13 indicators | First two components explain 83.1% of variance |
| [04 · Cycling to work — Featured project](04-bike-commuting-project/MA%20Final_Project.ipynb) | K-means, Welch ANOVA, Games–Howell, PCA, MANOVA, LDA and RF | Silhouette = 0.526 (report); four PCs explain 64.4% of variance |

Values are from the coursework report or saved notebook outputs; they are not independently rerun benchmarks.

### Featured project: Cycling to Work — Commuting Behavior and Sustainable Mobility

[View notebook](04-bike-commuting-project/MA%20Final_Project.ipynb) · [Project folder](04-bike-commuting-project/) · [Analysis dataset](04-bike-commuting-project/Bike_data.xlsx)

**Context and objective.** Cycling can support low-carbon urban mobility. Using a course-provided survey, this collaborative final project explores the relationship between commute distance, travel time, cycling-environment perceptions and willingness to cycle. The goal is to identify commuter profiles and inform potential mobility interventions, rather than estimate actual carbon reductions.

**Data.** The report's methods section states 267 samples and 29 variables; the saved notebook and classification counts contain 268 observations (72 long-distance and 196 short-distance commuters). PCA uses 27 survey indicators. The count discrepancy is retained for verification.

#### Analysis workflow

```mermaid
flowchart TD
    A[Course survey data] --> B[K-means: distance and time]
    B --> C[Commuter profiles]
    C --> D[Welch ANOVA and Games-Howell]
    A --> E[PCA: 27 survey indicators]
    E --> F[Four principal components]
    C --> G[Exploratory MANOVA and LDA]
    F --> G
    A --> H[Random forest feature importance]
    H --> I[Selected-feature LDA]
    C --> I
    D --> J[Mobility insights and limitations]
    G --> J
    I --> J
```

#### 1. Commuter segmentation

![Commuter segmentation: sample counts, proportions and group means](04-bike-commuting-project/assets/commuter-segmentation.svg)

The final report identifies two clusters (k = 2) with a silhouette score of **0.526**, the highest among k = 2–5 tested. Figures 2–3 show the silhouette comparison and distance–time clusters.

| Metric | Longer commute | Shorter commute |
| --- | ---: | ---: |
| Observations (saved notebook) | 72 | 196 |
| Mean distance (km) | 20.58 | 7.89 |
| Mean duration (min) | 59.72 | 24.72 |

Welch ANOVA and Games–Howell comparisons show substantial differences in distance (12.70 km, Hedges' g = 1.83) and time (35.00 min, g = 2.94), both reported at p < 0.0001. Because these are the clustering inputs, the comparisons describe cluster separation rather than independently validate it.

#### 2. Cycling willingness

Welch ANOVA indicates a difference in stated cycling willingness (F = 5.012, p = 0.0269, partial η² = 0.0187). The longer-commute group has a higher mean response (3.139 vs. 2.811); the report interprets this as greater willingness, but the effect is small (Hedges' g = 0.309) and scale coding should be verified. This does not demonstrate a causal effect of commute length.

#### 3. Principal component analysis

![PCA explained variance: 27 indicators reduced to four components](04-bike-commuting-project/assets/pca-explained-variance.svg)

The 27 survey indicators are reduced to four components, retaining **64.4% of total variance** (KMO = 0.913). The labels below follow the group's interpretation in the final report.

| Component | Interpretation | Explained variance |
| --- | --- | ---: |
| PC1 | Transportation service quality | 42.2% |
| PC2 | Health and quality of life | 12.3% |
| PC3 | Spatial adaptability and place quality | 6.1% |
| PC4 | Bicycle-carrying convenience and personal preferences | 3.8% |
| **Total** | | **64.4%** |

These are exploratory component labels, not validated latent constructs.

#### 4. Feature selection and model evaluation

![Random forest feature importance: seven selected features](04-bike-commuting-project/assets/random-forest-feature-importance.svg)

Random forest impurity-based feature importance highlights road quality, safety, paid/free bicycle carriage on public transit, energy/carbon saving, employer encouragement and affordability. These seven features are explored in a subsequent LDA experiment.

| Historical experiment | In-sample accuracy | Interpretation |
| --- | ---: | --- |
| Majority-class baseline | 73.13% | Always predict the shorter-commute group |
| PCA-based LDA | 73.13% | Invalid survey-based evaluation; component scores use random example data |
| RF-selected-feature LDA | 72.76% | 3/72 longer and 192/196 shorter commuters correctly classified |

The selected-feature LDA does not outperform the majority baseline. Random forest importance is a feature-exploration tool here, not evidence of a validated random forest classifier or causal drivers.

#### Practical implications

- Investigate cycling safety, road conditions, cost and public-transit integration as potential topics for sustainable mobility policy.
- Consider mode choice, route accessibility and commuting costs in future model development, as recommended by the final report.
- Extend the analytical workflow to employee commuting surveys and low-carbon transportation strategies. Actual emissions, mode shifts and intervention effectiveness were not measured.

#### Reproducibility and next steps

The report and notebook contain discrepancies that must be resolved before using these results for policy or prediction:

- The notebook generates downstream PCA scores with `np.random.rand` rather than actual survey observations. The reported MANOVA (Wilks' λ = 0.9797, p = 0.2473) and PCA-based LDA cannot be interpreted as valid survey-based results. Recompute scores using the fitted PCA transform on the original standardized survey data.
- The final K-means fit uses unscaled distance/time despite an earlier scaling step. Check cluster stability and compare consistent scaled and unscaled workflows.
- The notebook's SciPy Bartlett test checks equal variances, not sphericity. Recalculate the intended diagnostic. Reconcile the sample count and the report's Figure 6 confusion matrix with its narrative.
- Use stratified held-out evaluation, training-only feature selection and class-sensitive metrics such as balanced accuracy and per-class recall. The current LDA results are in-sample only.

### Technical skills

| Competency | Tools and techniques |
| --- | --- |
| Data preparation | Python, pandas, NumPy; CSV/Excel ingestion, cleaning, encoding, scaling and class balancing |
| Statistical inference | SciPy, statsmodels, pingouin, scikit-posthocs; MANOVA, ANOVA, Welch ANOVA, post-hoc comparisons |
| Machine learning | scikit-learn, Yellowbrick, factor-analyzer; K-means, PCA, LDA, random forest |
| Visualization | Matplotlib, seaborn; heatmaps, scree plots, group means, cluster plots and confusion matrices |
| Development | Jupyter Notebook, Google Colab, VS Code, Git/GitHub |

### Run locally

```bash
git clone https://github.com/JohnWu777/multivariate-analysis.git
cd multivariate-analysis
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter notebook
```

Open notebooks with their own project folders as working directories. Each folder contains its supporting dataset(s); [archive](archive/) preserves earlier coursework. For Colab, upload the notebook and data together; historical Colab badges may reference the older repository. Dependencies are not pinned and a clean end-to-end rerun has not been completed.

### Academic context and scope

This portfolio documents graduate coursework, including collaborative work. The featured project is based on the group report *Multivariate Analysis and Applications — Final Report* (sections 1–4, Tables 1–8 and Figures 1–8). The report itself is not included in this repository.

Other cases also retain original exploratory cells: the MANOVA normality checks require review, the discriminant-analysis speed-only experiment references a preceding dataset, and the standalone PCA's Bartlett/loading diagnostics need correction. Results are educational, not production-ready or externally validated. Course data are subject to their original usage and redistribution conditions.

---

<a id="traditional-chinese"></a>

## 專案介紹

本作品集收錄國立陽明交通大學研究所多變量分析與應用課程的四個分析案例，使用 Python 進行統計推論、機器學習及資料視覺化，展示從資料前處理、研究問題設定、方法選擇到結果解讀的分析能力。

以「自行車通勤行為與永續交通」為核心專題，連結運輸規劃、淨零減碳與資料驅動決策；相關方法亦可延伸至供應鏈管理、營運績效與永續指標分析。

### 📊 Interactive Dashboard — 自行車通勤分析

[**View Interactive Dashboard｜開啟互動式分析儀表板**](https://johnwu777.github.io/multivariate-analysis/)

![Dashboard Preview](docs/dashboard.png)

### 作品導覽

| 作品 | 主要分析方法 | 代表成果 |
| --- | --- | --- |
| [01 · 學業表現差異分析](01-manova/manova_anova.ipynb) | MANOVA、ANOVA、假設檢定、Scheffé | Notebook 族群 Wilks' λ = 0.9288，p = 0.0080 |
| [02 · 事件分類與判別分析](02-discriminant-analysis/MA_HW3.ipynb) | 缺失值處理、類別平衡、LDA、隨機森林 | 四特徵實驗共 232 筆平衡資料，樣本內 LDA 準確率 59.5% |
| [03 · 區域指標與主成分分析](03-principal-component-analysis/MA_HW4%28PCA%29.ipynb) | 資料清理、標準化、相關分析、PCA | 13 項指標降維，前兩主成分解釋 83.1% 變異 |
| [04 · 自行車通勤行為與永續交通](04-bike-commuting-project/MA%20Final_Project.ipynb) | K-means、Welch ANOVA、PCA、MANOVA、LDA、RF | 輪廓係數 0.526（報告）；四主成分解釋 64.4% 變異 |

以上數值來自原始作業報告或 Notebook 保存輸出，尚未重新執行驗證。

### 代表作品：自行車通勤行為與永續交通分析

[查看 Notebook](04-bike-commuting-project/MA%20Final_Project.ipynb) · [專題資料夾](04-bike-commuting-project/) · [分析資料](04-bike-commuting-project/Bike_data.xlsx)

**研究背景與目的：** 因應淨零碳排及低碳運輸需求，運用課程提供的大台北地區自行車問卷，探討通勤距離、通勤時間、騎乘環境評價與自行車使用意願之關聯，提供交通規劃及永續移動方案的探索性參考。

本專題為小組期末研究。報告方法章記載 267 筆樣本、29 個變數；現有程式與分類統計顯示 268 筆（長通勤 72 筆、短通勤 196 筆），樣本數待核對。PCA 使用 27 項問卷指標。

**研究流程：** 問卷資料整理 → K-means 分群 → Welch ANOVA／Games–Howell 差異比較 → PCA 降維 → MANOVA／LDA 探索 → 隨機森林特徵選擇與判別分析 → 實務建議。

#### 1. 通勤者分群與差異分析

![通勤者分群：樣本數、比例及群組平均值](04-bike-commuting-project/assets/commuter-segmentation.svg)

以通勤距離及時間進行 K-means，報告比較 k = 2–5，最佳分群數為 2，Silhouette Score = **0.526**。

| 指標 | 長通勤者 | 短通勤者 |
| --- | ---: | ---: |
| 樣本數（Notebook） | 72 | 196 |
| 平均距離（公里） | 20.58 | 7.89 |
| 平均時間（分鐘） | 59.72 | 24.72 |

Welch ANOVA 與 Games–Howell 顯示距離及時間差異分別為 12.70 公里與 35 分鐘，Hedges' g 分別為 1.83、2.94（p < 0.0001）。由於兩者本身就是分群變數，這些結果僅描述群組區隔，並非獨立驗證分群有效性。

#### 2. 自行車騎乘意願

Welch ANOVA 結果為 F = 5.012、p = 0.0269、partial η² = 0.0187。長通勤者的平均意願分數為 3.139，短通勤者為 2.811。依報告解讀，長通勤者意願較高，但效果量小（Hedges' g = 0.309），仍須確認問卷編碼，不能推論因果關係。

#### 3. 主成分分析與關鍵構面

![主成分分析：四個主成分的解釋變異](04-bike-commuting-project/assets/pca-explained-variance.svg)

將 27 項問卷指標萃取為四個主成分，KMO = 0.913，累積解釋變異為 **64.4%**。以下保留原報告的構面命名。

| 主成分 | 構面名稱 | 解釋變異 |
| --- | --- | ---: |
| PC1 | 交通服務品質 | 42.2% |
| PC2 | 健康與生活品質 | 12.3% |
| PC3 | 空間適應與場所品質指標 | 6.1% |
| PC4 | 攜帶便利性與個人偏好 | 3.8% |
| **合計** | | **64.4%** |

上述構面為探索性解讀，尚非經驗證的量測模型。

#### 4. 隨機森林特徵選擇與分類

![隨機森林特徵重要性：七項選取特徵](04-bike-commuting-project/assets/random-forest-feature-importance.svg)

原始報告及程式探索道路品質、安全性、自行車付費／免費攜帶上公共運輸、節能減碳、主管鼓勵、價格可負擔性等七項特徵。

| 分類實驗 | 樣本內準確率 | 解讀 |
| --- | ---: | --- |
| 多數類別基準 | 73.13% | 全數預測為短通勤者 |
| PCA + LDA | 73.13% | 後續 PC 分數使用隨機資料，不能視為有效結果 |
| RF 特徵選擇 + LDA | 72.76% | 長通勤 3/72、短通勤 192/196 正確 |

特徵選擇後的 LDA 整體表現未超越多數類別基準，不能宣稱已提升整體準確率；隨機森林重要性亦不代表因果效果或統計顯著性。

#### 5. 實務價值與研究限制

研究可作為自行車道安全、道路品質、交通運具整合及通勤成本等永續移動議題的探索起點。依報告建議，未來可加入運具選擇、路徑可達性及通勤成本等變數；亦可延伸至企業員工通勤調查與低碳交通方案，但本專題未直接計算碳排放量、運具移轉成效或政策效益。

**重現性與改善方向：** 現有 Notebook 的 MANOVA 與 PCA-LDA 使用隨機示例資料計算後續主成分分數，因此報告所載 MANOVA p = 0.2473 尚不能視為實際問卷的檢定結果。應使用原始標準化問卷重新計算分數，並統一 K-means 特徵尺度、修正 Bartlett 球形檢定、核對樣本數及報告圖 6 的分類矩陣與文字，建立訓練內特徵選擇、分層驗證與各類別召回率的模型評估流程。

### 核心技術能力

| 能力 | 工具與方法 |
| --- | --- |
| 資料處理 | Python、pandas、NumPy；CSV／Excel、資料清理、編碼、標準化、類別平衡 |
| 統計分析 | SciPy、statsmodels、pingouin、scikit-posthocs；假設檢定、MANOVA、ANOVA、事後比較 |
| 機器學習 | scikit-learn、Yellowbrick、factor-analyzer；分群、降維、判別分析、特徵重要性 |
| 視覺化 | Matplotlib、seaborn；相關熱圖、陡坡圖、群組平均圖、分群圖、混淆矩陣 |
| 開發環境 | Jupyter Notebook、Google Colab、VS Code、Git/GitHub |

### 專案結構與執行方式

```text
multivariate-analysis/
├── 01-manova/
├── 02-discriminant-analysis/
├── 03-principal-component-analysis/
├── 04-bike-commuting-project/
│   └── assets/  # Portfolio figures
├── archive/
├── requirements.txt
└── README.md
```

依上方英文區的安裝指令建立 Python 虛擬環境、安裝 [requirements.txt](requirements.txt)，並在 Jupyter 或 VS Code 中開啟 Notebook。請使用各專題資料夾作為工作目錄；若使用 Colab，需一併上傳資料。原始程式尚未完整重跑，套件版本亦未鎖定。

### 課程來源與使用聲明

本作品集為研究所課程學習成果，包含小組合作。自行車專題依《多變量分析與應用期末報告》整理（第 1–4 章、表 1–8、圖 1–8）；原始報告未上傳至本 Repository。其他案例的 MANOVA 常態性、判別分析資料集引用及 PCA 診斷亦有待確認。所有結果皆屬課程探索性分析，並非已驗證的商業或政策模型。資料公開與再散布須遵循原始課程規範。
