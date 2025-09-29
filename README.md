# Bayesian Logistic Regression with JAGS – Advertising Dataset

This project applies **Bayesian Logistic Regression** using **JAGS** (`rjags` in R) to predict whether a user clicked on an advertisement (`Clicked.on.Ad`) based on user demographics and online behavior.

The analysis covers preprocessing, Bayesian model specification, MCMC sampling, diagnostics, model evaluation (**DIC & WAIC**), and **Posterior Predictive Checks (PPC)**.

---

## 📂 Dataset

* Source: [Advertising Dataset](https://www.kaggle.com/datasets/fayomi/advertising)
* Variables used (numerical only):

  * Daily.Time.Spent.on.Site
  * Age
  * Area.Income
  * Daily.Internet.Usage
  * Male
  * Response: **Clicked.on.Ad** (0 = No, 1 = Yes)

---

## ⚙️ Methodology

1. **Data Preprocessing**

   * Dropped non-numeric columns: `Ad.Topic.Line`, `City`, `Timestamp`, `Country`.
   * Scaled predictors (`X`).
   * Encoded response `Clicked.on.Ad` as binary outcome (`Y`).

2. **Bayesian Model in JAGS**

   [
   Y_i \sim \text{Bernoulli}(\pi_i)
   ]

   [
   \text{logit}(\pi_i) = \beta_0 + X_i \cdot \beta
   ]

   * Priors:

     * (\beta_0 \sim \mathcal{N}(0, 10^6))
     * (\beta_j \sim \mathcal{N}(0, 10^6))

   * Likelihood contributions stored for **WAIC** computation.

3. **MCMC Sampling**

   * 2 chains
   * 1000 burn-in iterations
   * 1000 posterior samples

4. **Model Diagnostics**

   * **Trace plots** (mixing & convergence)
   * **Geweke diagnostic**
   * **Gelman-Rubin statistic (R-hat)**
   * **Effective Sample Size (ESS)**

5. **Model Evaluation**

   * **Deviance Information Criterion (DIC)**
   * **Watanabe-Akaike Information Criterion (WAIC)**

6. **Posterior Predictive Checks**

   * Generated replicated outcomes from posterior predictive distribution.
   * Compared observed mean clicks with simulated means.
   * Computed Bayesian posterior predictive p-value (PPP).

---

## 📊 Key Results

* The logistic regression model converged well (R-hat ≈ 1).
* Significant predictors included **Daily Internet Usage** and **Age**.
* Posterior Predictive Checks showed reasonable calibration between observed and predicted click-through rates.
* WAIC and DIC were computed to assess model fit.

---

## 🛠️ Tech Stack

* **R**

  * `rjags` – Bayesian inference with JAGS
  * `coda` – MCMC diagnostics
  * `tidyverse` – data wrangling & visualization

---

## ▶️ How to Run

1. Clone this repository.
2. Place `advertising.csv` in the working directory.
3. Open the `.Rmd` file in **RStudio**.
4. Knit to HTML or run code chunks interactively.

---

## 📈 Example Output

* **Trace plots** confirming convergence.
* **Posterior summaries** of coefficients with uncertainty intervals.
* **Posterior Predictive p-value** for click-through predictions.

---

## ✍️ Author

Prepared by **Gervasius Russell**
🎓 Data Science Student – BINUS University
