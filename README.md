# 🏦 Bank Term-Deposit Campaign Targeting

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

Scores bank customers by their likelihood of opening a term deposit, so a call center can phone the high-potential customers first instead of dialing at random.

**Topics:** classification · leakage prevention · lift / gain analysis · marketing analytics

> 🇹🇷 Türkçe açıklama için [aşağıya bakın](#-türkçe).

## 📊 Results

| Model | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|
| **Gradient Boosting** | **0.78** | 0.64 | **0.70** | **0.80** |
| Random Forest (selected by CV) | 0.77 | 0.64 | 0.70 | 0.79 |
| Logistic Regression | 0.69 | 0.65 | 0.67 | 0.75 |
| Decision Tree | 0.71 | 0.61 | 0.66 | 0.75 |

## ✨ Highlights

- `duration` (call length) is **excluded** — it is only known after the call and would leak the answer.
- Calling only the **top 30%** of scored customers reaches **52% of all subscribers** with **83% conversion** vs 47% for random calling (≈1.8× lift).
- Priority profile: previous-campaign responders (91% yes), students & retirees, no housing loan, higher balances, cellular contact.
- Precision / recall / F1 and a cumulative gain curve instead of plain accuracy.

<p align="center"><img src="figures/05_gain_curve.png" width="850" alt="Cumulative gain curve"><br><em>Cumulative gain curve</em></p>

<p align="center"><img src="figures/02_subscription_rates.png" width="850" alt="Subscription rate by segment"><br><em>Subscription rate by segment</em></p>

## 🔍 Approach

EDA (class balance, subscription rates by segment) → remove leakage column, encode categoricals, flag never-contacted customers → 4 models tuned on F1 with stratified CV → precision/recall/F1, PR curves, cumulative gain → permutation importance and top-20% customer profile → campaign recommendations.

The notebook is organized in five sections: **1. Data loading & EDA → 2. Preprocessing → 3. Modeling → 4. Evaluation → 5. Conclusions & recommendations**, with every step explained in English and Turkish.

## 📁 Project structure

```
bank-marketing-deposit-prediction/
├── bank_marketing_deposit_prediction.ipynb       # full analysis (executed, with outputs)
├── data/bank.csv                                 # dataset
├── figures/                                      # charts exported by the notebook
├── requirements.txt
└── LICENSE
```

## 🚀 How to run

```bash
git clone https://github.com/Efxyz/bank-marketing-deposit-prediction.git
cd bank-marketing-deposit-prediction
python -m venv .venv
# Windows: .venv\Scripts\activate   |   macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook bank_marketing_deposit_prediction.ipynb
```

## 📦 Dataset

Bank Marketing — 11,162 customers × 17 columns. Source: [Kaggle](https://www.kaggle.com/datasets/janiobachmann/bank-marketing-dataset). The data belongs to its original authors and is included here for reproducibility.

---

## 🇹🇷 Türkçe

### Bank Term-Deposit Campaign Targeting

Müşterilerin vadeli mevduat açma olasılığını puanlayarak çağrı merkezinin önce yüksek potansiyelli müşterileri aramasını sağlayan proje.
- Görüşme süresi (`duration`) ancak arama sonrası bilindiği için **çıkarıldı** (veri sızıntısını önlemek için).
- En yüksek skorlu **%30** aranırsa kabul edenlerin **%52'sine**, **%83** dönüşüm oranıyla ulaşılıyor (rastgele arama: %47).
- Öncelikli profil: önceki kampanyada evet diyenler, öğrenciler ve emekliler, konut kredisi olmayanlar, bakiyesi yüksek müşteriler.

**Çalıştırmak için:** `pip install -r requirements.txt` ardından `jupyter notebook bank_marketing_deposit_prediction.ipynb`.

---

👤 **Efe Işık** · [GitHub @Efxyz](https://github.com/Efxyz)
