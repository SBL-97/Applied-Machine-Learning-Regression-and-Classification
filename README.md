# Applied machine learning in R

Three coursework analyses use different outcomes and evaluation criteria. The [written report](reports/coursework.pdf) interprets the findings, and the [R Markdown source](ST3189_190526753.Rmd) contains the data preparation and models.

| Question | Data supplied | Analysis |
| --- | --- | --- |
| Which survey responses describe similar aspects of life and work satisfaction? | EWCS 2016, 7,813 rows | Treat `-999` as missing, retain complete cases and inspect loadings from standardised principal component analysis. |
| How well do student characteristics explain final grades? | Mathematics, 395 rows, and Portuguese, 649 rows | Compare linear regression, lasso and random forests. The response is the final grade, `G3`. |
| Which bank customers subscribe to a term deposit? | Bank marketing, 4,521 rows | Compare logistic regression and random forests under class imbalance. Call duration is excluded because it is only known after the call. |

## Reading the results

For bank marketing, the report gives a sensitivity of **63% for logistic regression and 35% for random forest** after combining under- and oversampling. Sensitivity measures how many actual subscribers the classifier identified. This matters here because only about 12% of the training examples were subscribers.

For student grades, the linear-regression validation section fits a second `lm()` on the validation rows and calculates its residual error. Those values describe the fit to that subset. Estimating out-of-sample error would require using the training fit to predict the validation grades.

## Working with the files

- Open the [PDF](reports/coursework.pdf) for the narrative or download the [rendered HTML](reports/coursework.html) to inspect the original output in a browser.
- The [input folder](data%20files/) contains all four CSV files and the three original dataset descriptions. The source reads each file from that folder, including the semicolon-delimited student and bank tables.
- To work through the analysis, open the R Markdown file in RStudio from the repository root. Use the package calls at the start of each part, plus `yardstick` for the random-forest RMSE calculations. The [report folder](reports/) also contains the original Word report and R script listing.
