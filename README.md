# A practical guide to statistical calculators

This guide helps students, researchers, and analysts choose a calculator that matches their data and research question. A calculator can check arithmetic and show a result; it cannot decide whether the study design, assumptions, or interpretation are appropriate. Read the cautions before reporting any result.

## Quick guide

| Question or task | Calculator | Main check |
| --- | --- | --- |
| Summarise outcomes with known probabilities | [Probability distribution](https://statssy.com/calculator/probability-distribution-calculator/) | The listed probabilities should total 1. |
| Find probabilities or values for a normal variable | [Normal distribution](https://statssy.com/calculator/normal-distribution-calculator/) | The normal model should be reasonable for the variable or sampling distribution. |
| Compare relative spread across measurements | [Coefficient of variation](https://statssy.com/calculator/coefficient-of-variation-calculator/) | The mean must be meaningfully above zero; units and scale must support ratio comparisons. |
| Compare binary classifier scores across thresholds | [ROC/AUC](https://statssy.com/calculator/roc-auc-calculator/) | Use observed binary outcomes and prediction scores; AUC does not assess calibration. |
| Model a binary outcome with predictors | [Logistic regression](https://statssy.com/calculator/logistic-regression-calculator/) | Check outcome coding, model fit, separation, and predictor structure. |
| Compare outcome risks in two groups | [Risk ratio](https://statssy.com/calculator/risk-ratio-calculator/) | Define the exposed and reference groups and calculate risks from valid denominators. |
| Compare outcome odds in two groups | [Odds ratio](https://statssy.com/calculator/odds-ratio-calculator/) | Keep the reference group clear; an odds ratio is not generally a risk ratio. |
| Flag potentially influential regression observations | [Cook's distance](https://statssy.com/calculator/cooks-distance-calculator/) | Investigate flagged cases; do not remove them automatically. |
| Test for non-constant regression error variance | [Breusch–Pagan test](https://statssy.com/calculator/breusch-pagan-test-calculator/) | A small p-value is evidence against constant variance, not a correction. |
| Check first-order residual autocorrelation | [Durbin–Watson](https://statssy.com/calculator/durbin-watson-calculator/) | Residuals must be in meaningful sequential order. |

## 1. Probability distribution calculator

A discrete probability distribution lists possible numeric outcomes and the probability of each outcome. Expected value is the probability-weighted mean: E(X) = ΣxP(x). Variance is Σ(x − μ)²P(x), and the standard deviation is the square root of the variance.

Use this for a finite set of outcomes, such as a weighted die, a payoff table, or a discrete response distribution. Check that each probability is between 0 and 1 and that the total is 1. It is not a substitute for a continuous distribution model.

[Open the probability distribution calculator](https://statssy.com/calculator/probability-distribution-calculator/)

## 2. Normal distribution calculator

For a normally distributed variable X with mean μ and standard deviation σ, standardise a value using z = (x − μ)/σ. The standard normal cumulative distribution function then gives probabilities below, above, or between specified values. In inverse mode, a probability can be converted to a value or critical cutoff.

Use it when a normal model is justified or as part of a method that relies on an approximately normal sampling distribution. Confirm whether the inputs describe a population distribution or a sampling distribution, and use the correct tail or interval.

[Open the normal distribution calculator](https://statssy.com/calculator/normal-distribution-calculator/)

## 3. Coefficient of variation calculator

The coefficient of variation expresses standard deviation relative to the mean: CV = standard deviation ÷ mean × 100%. Because it is unit-free, it can help compare relative dispersion across measurements expressed in different units.

Use it only when the scale has a meaningful zero and the mean is positive and sufficiently far from zero. The CV can be misleading for means near zero or negative values, and it is not a general-purpose measure for comparing every kind of data.

[Open the coefficient of variation calculator](https://statssy.com/calculator/coefficient-of-variation-calculator/)

## 4. ROC curve and AUC calculator

A receiver operating characteristic (ROC) curve plots sensitivity against the false-positive rate across classification thresholds. The area under the curve (AUC) summarises how well a model ranks positive cases above negative cases across those thresholds.

Use it to compare discrimination for a binary classifier when you have observed outcomes and model scores or probabilities. AUC does not show whether predicted probabilities are calibrated, whether a threshold is useful in practice, or what the costs of false positives and false negatives are. Choose an operating threshold using the intended context.

[Open the ROC/AUC calculator](https://statssy.com/calculator/roc-auc-calculator/)

## 5. Logistic regression calculator

Binary logistic regression models the log odds of an outcome as a function of predictors: log[p/(1 − p)] = β₀ + β₁X₁ + … + βₖXₖ. Exponentiating a coefficient gives an odds ratio for a one-unit increase in that predictor, holding the other model terms constant.

Use it when the outcome has two categories and you want to estimate associations or predicted probabilities. Verify how the outcome is coded, whether continuous predictors have an approximately linear relationship with the log odds, whether there is complete or near-complete separation, and whether the model has been assessed for fit and prediction quality. An association in an observational model does not establish causation.

[Open the logistic regression calculator](https://statssy.com/calculator/logistic-regression-calculator/)

## 6. Risk ratio calculator

The risk ratio (RR) compares the probability of an outcome in one group with the probability in a reference group. For a two-by-two table, RR = [a/(a+b)] ÷ [c/(c+d)], where a and b are outcome and no-outcome counts in the first group, and c and d are the corresponding counts in the reference group.

An RR of 1 indicates equal observed risks; above 1 indicates higher risk in the numerator group, and below 1 indicates lower risk. Use it when risks can be estimated from the study design and follow-up. Clearly label the numerator and reference groups, and report uncertainty alongside the point estimate when required.

[Open the risk ratio calculator](https://statssy.com/calculator/risk-ratio-calculator/)

## 7. Odds ratio calculator

The odds ratio compares outcome odds between two groups. For a two-by-two table with the counts arranged as above, OR = ad/bc. An OR of 1 indicates equal odds; values above or below 1 indicate higher or lower odds in the numerator group.

Odds and risks are different quantities. When an outcome is common, an odds ratio can be much farther from 1 than the corresponding risk ratio. Use the measure appropriate to the design and research question, and state which group is the reference.

[Open the odds ratio calculator](https://statssy.com/calculator/odds-ratio-calculator/)

## 8. Cook's distance calculator

Cook's distance combines information about a regression observation's residual and leverage to show how much the fitted model may change when that observation is removed. Larger values can flag cases for closer inspection.

Use it as a diagnostic, alongside residual plots, leverage, data checks, and subject-matter knowledge. A flagged case may be a valid but unusual observation. Check for data-entry errors and report sensitivity analyses where appropriate; do not delete observations solely because a diagnostic is large.

[Open the Cook's distance calculator](https://statssy.com/calculator/cooks-distance-calculator/)

## 9. Breusch–Pagan test calculator

The Breusch–Pagan test assesses whether regression error variance is related to one or more predictors. Its null hypothesis is constant error variance (homoscedasticity). A small p-value provides evidence against that assumption under the test's conditions.

Use it with a fitted regression and inspect residual plots as well. Heteroscedasticity does not automatically bias ordinary least squares coefficients, but it can make conventional standard errors and tests unreliable. Consider an appropriate robust variance estimator or model revision, and explain the choice.

[Open the Breusch–Pagan test calculator](https://statssy.com/calculator/breusch-pagan-test-calculator/)

## 10. Durbin–Watson calculator

The Durbin–Watson statistic compares adjacent regression residuals: d = Σ(eₜ − eₜ₋₁)² / Σeₜ². Its approximate range is 0 to 4. Values near 2 are consistent with little first-order autocorrelation; lower values suggest positive autocorrelation and higher values suggest negative autocorrelation.

Use it when observations have a meaningful sequence, often in time-series regression. The statistic does not test every form of dependence, and its interpretation depends on the model and data ordering. Do not rearrange rows arbitrarily before calculating it.

[Open the Durbin–Watson calculator](https://statssy.com/calculator/durbin-watson-calculator/)

## Before you report a calculator result

1. Confirm that the calculator matches the outcome type, study design, and question.
2. Check the data coding, denominator, units, missing values, and any required assumptions.
3. Keep the working and record which inputs were used.
4. Interpret the estimate in context; do not rely on a p-value or cutoff alone.
5. Report uncertainty and limitations where the analysis requires them.
6. Use the calculator output as a verification aid, and cross-check important results with your statistical software or course method.

## Statssy calculator directory

Browse Statssy's [statistics calculator directory](https://statssy.com/calculator/) to find these and other learning tools. Each linked calculator has its own inputs and notes; read its instructions before using it for coursework or research.
