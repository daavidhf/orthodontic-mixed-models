# Regression and mixed models on orthodontic measurements in children

Case study in R on 27 children (16 boys and 11 girls) measured every two years between the ages of 8 and 14, which gives
108 observations with no missing values. The main measurement is the distance from the pituitary to the pterygomaxillary
fissure, taken from X-ray images. The data also include five other facial measurements, dental center, oral hygiene,
cavities and dentist visits.

I did it individually for the **Advanced Health Data Analysis** course of the MSc in Health Data Science (URV).
The full analysis is in [`CaseStudy_ARA.qmd`](CaseStudy_ARA.qmd), as I submitted it.

![Distance by age, overall and by sex](figures/distance_by_age.png)

## Models and results

| Outcome | Model | Main results |
|---|---|---|
| Current cavities (yes/no) | Logistic regression | Lower odds with age (OR 0.74 per year, p = 0.023) |
| Dentist visits (count) | Poisson regression | More visits with past cavities (rate ratio 1.53, p = 0.006) and current cavities (1.42, p = 0.026) |
| Hygiene level (ordinal) | Proportional odds model | Lower odds of better hygiene with a current cavity (OR 0.20, 95% CI 0.06–0.60) |
| Distance (mm) | Linear mixed-effects models | Longer distance with larger Pronasale (0.154 mm per mm, p < 0.001) and Labrale (0.037 mm per mm, p = 0.004) |

Variables were selected with `stepAIC` in the first three models and with `lmerTest::step` in the mixed models.

The mixed models group the observations by dental center. I compared a random intercept with random slopes for Sulcus
and Subnasale, and the second had the lower AIC (243.1 vs. 274.8). The table shows its fixed effects.

## Missing data

I removed 10% of the values at random and ran Little's test, which found no evidence against MCAR (p = 0.354). Then I
imputed the data with `mice` (predictive mean matching, 5 data sets) and pooled the logistic model for cavities. The
coefficients kept their direction, but only age was still significant (p = 0.017). With the complete data, Sulcus and
Subnasale were significant too.

## Limitations

- No model includes an effect for the child, so the repeated measurements of the same child are treated as independent.
  The p-values are probably too optimistic.
- In this data set the centers follow the order of the outcome: center 1 has the 18 shortest distances and center 6 the 18
  longest. The variation between centers in the mixed models should not be read as a real difference between clinics.
- The random-slope model has a singular fit, so its random effects are not reliable with only 6 centers.
- Variables were chosen stepwise on the same data, and the results were not validated on other children.

## Running the code

The data set was provided for the course and is not included here. With `orthchildren.csv` in `data/`, render the report
with [Quarto](https://quarto.org):

```bash
quarto render CaseStudy_ARA.qmd
```

R packages: `tidyverse`, `GGally`, `rlang`, `patchwork`, `MASS`, `car`, `effects`, `lme4`, `lmerTest`, `VIM`, `naniar`,
`mice`, `missForest`.
