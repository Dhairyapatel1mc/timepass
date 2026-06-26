# timepass<div align="center">

<!-- Animated typing title - renders as a live animation on GitHub -->
<img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&size=32&pause=1000&color=4FC3F7&center=true&vCenter=true&width=700&lines=%F0%9F%93%8A+Spread+Locator;Statistical+Distribution+Analysis;Theory+%2B+Practical+%F0%9F%93%96" alt="Typing SVG" />

<br/>

<!-- Status badges -->
![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

<br/>

<!-- Animated wave divider -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=4FC3F7&height=120&section=header" width="100%"/>

</div>

# 📊 Spread Locator — A Statistical Distribution Analysis Model

> 🛍️ **Scenario:** You're a data analyst at an e-commerce platform, digging into daily
> customer transactions to uncover which statistical distributions explain real
> purchase behavior — and what that means for fraud thresholds, segmentation, and
> pricing decisions. 💡

---

## 🗂️ What's Inside

| 📁 File | 📝 Description |
|---|---|
| `spread_locator_Part_A.ipynb` | 📖 **Theory notebook** — 11 short-answer Q&As on distributions, each with a supporting diagram |
| `spread_locator_Part_B.ipynb` | 🧮 **Practical notebook** — 8 hands-on tasks fitting real distributions to 220 transactions |
| `spread_locator_dataset.csv` | 💳 The transaction dataset used in Part B |

---

## 📖 Part A — Theoretical Foundation

A markdown-only notebook covering the core building blocks of distribution theory:

- ❓ What is a Statistical Distribution?
- 📐 What is a Q-Q Plot and why is it used?
- 🔢 Discrete vs Continuous Distributions
- 🎲 Bernoulli Distribution
- 🎯 Binomial Distribution
- 📈 Log-Normal Distribution
- ⚡ Power Law Distribution
- 🔁 Box-Cox Transform
- 📬 Poisson Distribution
- 📏 Z-score Probability
- 🌊 PDF vs CDF

Every question gets a plain-language answer, a formula block, a comparison table, and a rendered diagram. 🖼️

---

## 🧮 Part B — Data Analysis & Testing Tasks

Run on **220 real e-commerce transactions** 💰 — here's the workflow:

```
Task 1  🎲  Fit Bernoulli & Binomial → transaction status & weekly count
Task 2  📬  Fit Poisson → transactions per day
Task 3  📈⚡ Compare Log-Normal vs Power Law → transaction amount
Task 4  📐  Q-Q Plot → test for Normality
Task 5  🔁  Box-Cox Transform → fix the skew
Task 6  📏  Z-scores → P(amount > ₹5000)
Task 7  🌊  PDF & CDF → visualize the fitted curves
Task 8  🏁  Summary table + business conclusion
```

### 🏆 Key Finding

> **Log-Normal wins.** KS test p-value ≈ **0.90** (can't reject it) vs Power Law's
> p-value ≈ **0.000...** (firmly rejected). Transaction amounts are right-skewed but
> *not* dominated by a handful of extreme "whale" spenders. 🐋❌

---

## 🚀 How to Run

```bash
# 1. Clone this repo
git clone https://github.com/your-username/spread-locator.git
cd spread-locator

# 2. Install dependencies
pip install numpy pandas matplotlib seaborn scipy

# 3. Open the notebooks
jupyter notebook spread_locator_Part_A.ipynb
jupyter notebook spread_locator_Part_B.ipynb
```

---

## 🛠️ Tech Stack

![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=plotly&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-444876?style=for-the-badge)

---

## 👤 Connect With Me

<div align="center">

<!-- ⚠️ Replace "your-username" / "your-handle" below with your actual profile names -->

<a href="https://github.com/your-username" target="_blank">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</a>
<a href="https://www.linkedin.com/in/your-handle" target="_blank">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
<a href="https://www.instagram.com/your-handle" target="_blank">
  <img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"/>
</a>

</div>

---

<div align="center">

### ⭐ If this project helped you understand distributions better, consider giving it a star!

<img src="https://capsule-render.vercel.app/api?type=waving&color=4FC3F7&height=100&section=footer" width="100%"/>

</div>
