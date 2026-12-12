[readme (1).md](https://github.com/user-attachments/files/36263571/readme.1.md)
&lt;div align=&quot;center&quot;&gt;

# E20 Fuel Market Impact Analytics

### Predicting Two-Wheeler Rider Vulnerability & Behavioral Shift Using IBM SPSS Modeler

&lt;p&gt;
  &lt;img src=&quot;https://img.shields.io/badge/IBM_SPSS_Modeler-Predictive_Analytics-581022?style=for-the-badge&quot; alt=&quot;IBM SPSS Modeler&quot; /&gt;
  &lt;img src=&quot;https://img.shields.io/badge/Dataset-40%2C000_Riders-f55a3d?style=for-the-badge&quot; alt=&quot;40,000 Riders&quot; /&gt;
  &lt;img src=&quot;https://img.shields.io/badge/MLP_Accuracy-85.78%25-581022?style=for-the-badge&quot; alt=&quot;MLP Accuracy 85.78%&quot; /&gt;
  &lt;img src=&quot;https://img.shields.io/badge/Model_Agreement-95.98%25-f55a3d?style=for-the-badge&quot; alt=&quot;Model Agreement 95.98%&quot; /&gt;
  &lt;img src=&quot;https://img.shields.io/badge/Affected_Quit_Rate-21.81%25-581022?style=for-the-badge&quot; alt=&quot;Affected Quit Rate 21.81%&quot; /&gt;
&lt;/p&gt;

&lt;p&gt;
  &lt;a href=&quot;#the-core-problem&quot;&gt;Overview&lt;/a&gt; &amp;bull;
  &lt;a href=&quot;#key-findings&quot;&gt;Key Findings&lt;/a&gt; &amp;bull;
  &lt;a href=&quot;#end-to-end-spss-modeler-architecture&quot;&gt;Architecture&lt;/a&gt; &amp;bull;
  &lt;a href=&quot;#dataset--feature-engineering&quot;&gt;Dataset &amp;amp; CLEM&lt;/a&gt; &amp;bull;
  &lt;a href=&quot;#model-performance--segmentation&quot;&gt;Models&lt;/a&gt; &amp;bull;
  &lt;a href=&quot;#project-deliverables&quot;&gt;Deliverables&lt;/a&gt; &amp;bull;
  &lt;a href=&quot;#credits&quot;&gt;Credits&lt;/a&gt;
&lt;/p&gt;

&lt;/div&gt;

---

## Snapshot

| Metric | Verified Result | Context |
| :--- | :---: | :--- |
| **Total Fleet Records** | **40,000** | 30,000 modeling rows + 10,000 testing rows |
| **Data Completeness** | **100%** | 29 audited fields across 30,000 rows, **0 missing values** |
| **Top Classifier (MLP)** | **85.78%** | 7-neuron Multilayer Perceptron (`25,733 / 30,000` correct) |
| **CHAID Decision Tree** | **85.33%** | Primary split on `emission_norm` (`25,599 / 30,000` correct) |
| **Inter-Model Agreement** | **95.98%** | `28,794 / 30,000` consensus rows (**87.04%** accuracy) |
| **Rider Drop-Off Rate** | **21.81%** | **964** of **4,419** affected testing riders stopped riding |

---

## The Core Problem

India's rapid transition to **E20 ethanol-blended petrol** is reshaping daily two-wheeler mobility. While higher ethanol blending cuts fossil-fuel reliance, millions of riders on older **BS4** and **carburetor-based** motorcycles and scooters are absorbing sudden mileage drops, steeper per-kilometer running costs, and higher annual maintenance bills.

Raw market records—pump prices, brand shares, income brackets, and riding days—do not expose this stress in isolation. Without linking vehicle-compatibility risk to household fuel pressure, commuters quietly cut back weekly trips or abandon two-wheeler riding altogether.

This project solves that visibility gap with a complete **IBM SPSS Modeler** pipeline that engineers economic and behavioral predictors, validates dual supervised classifiers, segments the rider base with unsupervised clustering, and exports an actionable target list of affected riders.

---

## Key Findings

> **1. Emission Norm Is the Structural Fault Line**
> The **CHAID Decision Tree** splits first on `emission_norm`: **BS4** riders route directly into the *Affected* branch, while **BS6 Phase 1** and **BS6 Phase 2** riders route to *Not Affected*.

> **2. Per-Kilometer Cost & Monthly Fuel Shock Drive the Neural Network**
> The **7-neuron MLP Neural Network** achieves **85.78%** overall accuracy (**83.9%** on *Affected*, **87.9%** on *Not Affected*), ranking `monthly fuel cost increase` and `cost per km e20` as its strongest predictors.

> **3. Dual-Model Consensus Sharpens Prediction Confidence**
> CHAID and MLP agree on **95.98%** of all modeling records (`28,794 / 30,000`), lifting accuracy on consensus predictions to **87.04%** (`25,063` correct).

> **4. More Than One in Five Affected Riders Quit Completely**
> Filtering the 10,000-row testing cohort isolates **4,419 affected riders** across 28 fields—revealing that **21.81% (964 riders)** have already dropped to zero weekly riding days (`left riding = True`), while **78.19% (3,455 riders)** continue riding under strain.

---

## End-to-End SPSS Modeler Architecture

```mermaid
flowchart LR
    A["E20_Market_M.xlsx<br/>30,000 Modeling Rows<br/>20 Base Fields"] --> B["6 Chained CLEM<br/>Derive Nodes"]
    B --> C["Data Audit<br/>29 Fields | 0 Missing"]
    C --> D["CHAID Decision Tree<br/>85.33% Accuracy"]
    C --> E["MLP Neural Network<br/>1 Hidden Layer | 7 Neurons<br/>85.78% Accuracy"]
    D --> F["Analysis Node<br/>95.98% Agreement<br/>87.04% Consensus Accuracy"]
    E --> F

    G["E20_Market_T.xlsx<br/>10,000 Testing Rows<br/>20 Base Fields"] --> H["Unsupervised Clustering<br/>TwoStep (4 Clusters)<br/>K-Means (5 Clusters)"]
    G --> I["Select Node<br/>4,419 Affected Riders<br/>28 Fields"]
    I --> J["Distribution Node<br/>left riding = True: 21.81% (964)<br/>left riding = False: 78.19% (3,455)"]
    I --> K["Excel Export<br/>Final result .xlsx<br/>Sheet1!A1"]
```

---

## Dataset & Feature Engineering

### Source Workbooks & Coverage

| Attribute | Details |
| :--- | :--- |
| **Modeling Dataset** | `E20_Market_M.xlsx` — **30,000 rows**, 20 base fields |
| **Testing Dataset** | `E20_Market_T.xlsx` — **10,000 rows**, 20 base fields |
| **Exported Output** | `Final result .xlsx` (`Sheet1`, cell `A1`) — validated affected-rider target list |
| **Regions (5)** | Central, East, North, South, West |
| **OEM Brands (3)** | **Hero MotoCorp** (`39.20%` / 11,760), **Honda** (`34.78%` / 10,434), **Bajaj** (`26.02%` / 7,806) |
| **Emission Norms (3)** | `BS4`, `BS6 Phase 1`, `BS6 Phase 2` |
| **Fuel Systems (2)** | `Carburetor`, `Fuel Injection` |
| **Commute Profiles (4)** | `Daily Office`, `Student`, `Delivery/Gig`, `Occasional` |
| **Manufacturing Year** | `2016–2026` (mean: **2020.903**) |
| **Monthly Income** | `₹10,000–₹120,000` (mean: **₹34,453.70**) |
| **Monthly Distance** | `120–2,600 km` (mean: **823.35 km**) |

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;View Full 15-Model Two-Wheeler Fleet Inventory&lt;/strong&gt;&lt;/summary&gt;

&lt;br /&gt;

| # | Model | # | Model | # | Model |
| :-: | :--- | :-: | :--- | :-: | :--- |
| 1 | Activa 6G | 6 | Platina 110 | 11 | SP 125 |
| 2 | Dominar 400 | 7 | Pulsar 150 | 12 | Splendor Plus |
| 3 | Glamour | 8 | Pulsar 220F | 13 | Unicorn |
| 4 | HF Deluxe | 9 | Pulsar NS200 | 14 | Xpulse 200 4V |
| 5 | Hornet 2.0 | 10 | Shine 125 | 15 | Xtreme 160R |

&lt;/details&gt;

### 6 Chained CLEM Derive Nodes

Raw inputs are transformed into six domain-engineered economic and behavioral predictors prior to modeling, validated via **Data Audit** across **29 fields** with **zero missing values**:

| Step | Derived Field | Type | Analytical Purpose |
| :-: | :--- | :--- | :--- |
| 1 | `cost per km pre e20` | Continuous | Baseline fuel expenditure per kilometer before E20 |
| 2 | `cost per km e20` | Continuous | Post-E20 fuel expenditure per kilometer |
| 3 | `monthly fuel cost increase` | Continuous | Direct monthly budget jump absorbed by the rider |
| 4 | `fuel burden percapita income` | Continuous | Monthly fuel cost pressure scaled against rider income |
| 5 | `left riding` | Flag | `weekly_riding_days_now = 0` — flags complete riding cessation |
| 6 | `riding days dropped` | Continuous | `weekly_riding_days_pre_e20 - weekly_riding_days_now` — quantifies weekly pullback |

---

## Model Performance & Segmentation

### Supervised Classification (`Target: e20_impact_status`)

| Model / Evaluation | Accuracy | Correct | Incorrect | Key Configuration & Insight |
| :--- | :---: | :---: | :---: | :--- |
| **CHAID Decision Tree** (`$R-e20_impact_status`) | **85.33%** | 25,599 | 4,401 | Top split on `emission_norm` (`BS4` vs. `BS6 Phase 1/2`) |
| **MLP Neural Network** (`$N-e20_impact_status`) | **85.78%** | 25,733 | 4,267 | 1 hidden layer, 7 neurons; **83.9%** Affected / **87.9%** Not Affected |
| **CHAID–MLP Consensus** (`Analysis Node`) | **87.04%** | 25,063 | 3,731 | Evaluated on **95.98%** (`28,794 / 30,000`) agreement records |

### Unsupervised Rider Segmentation (`10,000 Testing Rows | 19 Inputs`)

| Algorithm | Clusters | Cluster Distribution | Smallest | Largest | Size Ratio |
| :--- | :---: | :--- | :---: | :---: | :---: |
| **TwoStep** *(Log-likelihood, BIC)* | **4** | `37.7%` · `25.8%` · `22.5%` · `13.9%` | 1,391 | 3,773 | **2.71** |
| **K-Means** | **5** | `32.7%` · `21.6%` · `21.1%` · `13.6%` · `11.0%` | 1,096 | 3,269 | **2.98** |

### Testing Cohort Behavioral Drop-Off (`Select Node -> Distribution`)

```text
Filtered Affected Cohort (Select Node): 4,419 riders across 28 fields
├── left riding = True  (Stopped Riding)   :   964 riders  [21.81%]  █████░░░░░░░░░░░░░░░
└── left riding = False (Continued Riding) : 3,455 riders  [78.19%]  ████████████████░░░░
```

---

## Project Deliverables

```text
├── README.md                                                     # Project overview & technical documentation
├── E20_Market_Impact_Problem_Statement_Ritabrata_Bera.pdf        # 1-page executive Problem Statement
├── E20_Market_Impact_Documentation_Ritabrata_Bera.pdf            # 16-page step-by-step IBM SPSS Modeler guide
├── E20_Market_M.xlsx                                             # Modeling dataset (30,000 records)
├── E20_Market_T.xlsx                                             # Testing dataset (10,000 records)
└── Final result .xlsx                                            # Exported affected-rider target list (Sheet1!A1)
```

---

## Strategic Takeaways

- **OEMs & Dealerships:** Prioritize BS4 and carburetor-model owners with targeted trade-in incentives, E20-compatible conversion kits, and preventive maintenance packages before weekly riding days hit zero.
- **Service Networks:** Use the `monthly fuel cost increase` and `cost per km e20` thresholds to flag high-risk commuter segments early rather than reacting after customer churn.
- **Energy & Mobility Planners:** Pair ethanol-blending rollouts with transitional fuel availability and rider awareness in regions with dense legacy BS4 fleets.

---

## Credits

| Role | Details |
| :--- | :--- |
| **Author** | **Ritabrata Bera** — Bachelor of Business Administration (BBA) |
| **Faculty Mentor** | **Mr. Robin Tyagi** — Faculty, Predictive Analytics |
| **Institution** | **Bhawanipur Global Campus**, Kolkata |
| **Tools Used** | IBM SPSS Modeler · Microsoft Excel |

&lt;div align=&quot;center&quot;&gt;
  &lt;sub&gt;Built as part of the Semester 3 Predictive Analytics Capstone at Bhawanipur Global Campus.&lt;/sub&gt;
&lt;/div&gt;
