# CS2310 Group 11 — LuxAnalytics: Luxury Clienteling & RFM Analytics Engine

**GitHub Repository:** [https://github.com/subyslair/LuxAnalytics](https://github.com/subyslair/LuxAnalytics)

---

## 1. Project Overview & Motivation
**LuxAnalytics** is a zero-dependency C++17 command-line analytics engine built for luxury retail clienteling. Standard retail analytics do not work well for luxury fashion, fine jewelry, and haute horlogerie because:
* **Extreme Spend Skew:** Receipt values range from $450 accessories to $50,000+ timepieces, which distorts simple average-spend metrics.
* **Long Purchase Cycles & Quiet Churn:** Luxury clients shop infrequently. High-value patrons who stop visiting need to be flagged early before they switch to another house.
* **Targeted Clienteling Over Discounts:** Luxury boutiques do not send mass discount coupons—advisors need specific outreach actions (e.g., private salon invitations, limited-edition viewings, or senior stylist outreach).

## 2. Core Innovation
Instead of hardcoded spend brackets or external Python/BI libraries, LuxAnalytics runs end-to-end in standalone C++17:
* **From-Scratch 3D K-Means Clustering (`KMeansCluster`):** Normalizes each customer's `(Recency, Frequency, Monetary)` vector and groups shoppers into behavioral clusters dynamically, with input validation against invalid or non-finite values.
* **Configurable RFM Weighting (`RFMCalculator`):** Uses log-transformed normalization to handle extreme luxury spend tails while letting users tune `R, F, M` weights directly from the CLI.
* **End-to-End Speed:** Processes 5,000 boutique transactions across 1,085 unique clients and exports a formatted clienteling report in milliseconds.

## 3. System Architecture & Team Contributions
The codebase is split into modular header contracts (`include/`) and implementations (`src/`), developed across feature branches and Pull Requests by all 6 members:

| Member | Role & Module | Key Deliverables |
| :--- | :--- | :--- |
| **Suhaib Faisal Khan** (Lead) | CLI, Models & Integration | `include/Models.h`, `src/main.cpp`, `Makefile`, repo & PR integration |
| **Ka Kin Du** | CSV Ingestion | `src/CSVParser.cpp` (receipt parsing & date math) |
| **Lan Ka Sen** | RFM Scoring Engine | `src/RFMCalculator.cpp` (log normalization & weighted RFM scoring) |
| **Lee Shing Yu** | 3D K-Means Clustering | `src/KMeansCluster.cpp` (custom 3D K-Means algorithm) |
| **Terry Hang** | Tier Mapping & Export | `src/TierMapper.cpp` (tier rules, churn alerts, summary table & CSV export) |
| **Toby Yu** | Dataset & QA Testing | `data/luxury_5k.csv` (5,000 rows), `tests/test_runner.cpp` & pipeline QA |

## 4. Setup & Live Demo Commands

### Build
```bash
git clone https://github.com/subyslair/LuxAnalytics.git
cd LuxAnalytics
make
```

### Run (Default Settings)
```bash
./lux_engine --input data/luxury_5k.csv
```

### Run (Custom Luxury House Weights & 4 Clusters)
```bash
./lux_engine --input data/luxury_5k.csv --weights 0.25,0.15,0.60 --clusters 4 --output data/vip_report.csv
```

### Run Automated Unit & Integration Tests
```bash
make -f Makefile.integration check
```

## 5. Verified Sample Output (`data/luxury_5k.csv`)
Running the engine on our 5,000-receipt dataset segments **1,085 unique clients** into four actionable tiers:
* **Ultra-VIC:** 214 clients
* **VIC:** 291 clients
* **At-Risk Patron:** 196 clients
* **Entry Client:** 384 clients

### Example Client Recommendations
| Customer ID | Recency (Days) | Frequency | Monetary ($) | RFM Score | Cluster | Luxury Tier | Recommended Action |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| `Peter` | 14 | 2 | 67,000.00 | 0.68 | 1 | **Ultra-VIC** | Invite to private salon preview and limited-edition viewing |
| `Jenny` | 314 | 2 | 30,500.00 | 0.41 | 2 | **At-Risk Patron** | Assign senior stylist for personal outreach |
| `Marcus` | 12 | 1 | 450.00 | 0.30 | 1 | **Entry Client** | Offer seasonal digital lookbook with appropriate consent |