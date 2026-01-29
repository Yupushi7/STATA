* Multivariate Linear Regression (Comprehensive Stata Template)
* ------------------------------------------------------------
* This do-file provides a comprehensive workflow for running
* multiple linear regression in Stata, including diagnostics
* and reporting. Replace variable names and options as needed.

* 1. Load data
* ------------------------------------------------------------
* Use one of the following methods to load your dataset:
* - use "path/to/yourdata.dta", clear
* - import excel "path/to/yourdata.xlsx", firstrow clear
* - import delimited "path/to/yourdata.csv", clear

* Example:
* use "yourdata.dta", clear

* 2. Data overview and preparation
* ------------------------------------------------------------
* Describe the dataset and check variable types
* describe
* summarize

* Handle missing values (example: drop observations with missing data)
* drop if missing(y, x1, x2, x3)

* Create transformed variables (if needed)
* gen lny = ln(y)
* gen x1_sq = x1^2

* 3. Check correlations and multicollinearity
* ------------------------------------------------------------
* Pairwise correlations
* pwcorr y x1 x2 x3, sig

* Variance Inflation Factor (VIF)
* Note: VIF is available after an OLS regression
* regress y x1 x2 x3
* estat vif

* 4. Fit the multivariate linear regression model
* ------------------------------------------------------------
* Base OLS regression
* regress y x1 x2 x3

* Add robust standard errors (if heteroskedasticity is suspected)
* regress y x1 x2 x3, vce(robust)

* Include categorical variables with factor notation (example)
* regress y x1 x2 i.gender i.region

* Interaction terms (example)
* regress y x1##x2 i.gender

* 5. Model diagnostics
* ------------------------------------------------------------
* Residuals and fitted values
* predict yhat, xb
* predict resid, resid

* Plot residuals vs fitted values
* scatter resid yhat, yline(0)

* Test for heteroskedasticity (Breusch-Pagan / Cook-Weisberg test)
* estat hettest

* Test for normality of residuals
* swilk resid
* histogram resid, normal

* Check influential observations
* predict cooksd, cooksd
* scatter cooksd yhat

* 6. Model specification tests
* ------------------------------------------------------------
* Ramsey RESET test (requires estat ovtest)
* estat ovtest

* 7. Export results
* ------------------------------------------------------------
* If you have esttab installed (ssc install estout), use:
* esttab using "regression_results.rtf", replace se r2 ar2

* Alternative: outreg2 (ssc install outreg2)
* outreg2 using "regression_results.doc", replace

* 8. Save outputs
* ------------------------------------------------------------
* Save dataset with predictions
* save "yourdata_with_predictions.dta", replace

* End of do-file
