# Survival Analysis of Burn Patients

## Research Question
Does the body cleansing treatment type influence the time until a Staphylococcus aureus infection?

## Methods
- Survival analysis using Kaplan-Meier estimates and Cox proportional hazards models
- Model checking techniques including log(-log) plots and cox zph tests
- Utilized AIC to find the best-performing model
- Implemented a time-varying covariate model to account for the timing of excision and antibiotic treatments

## Tools
- R
- Packages: KMsurv, survival, survminer, ggplot2, dplyr, purrr

## Overall Findings
- Through both simple and complex Cox proportional hazards models, we found that treatment type, race, and excision status significantly influence infection risk.
- When using a time-varying covariate approach interactions between treatment and time-varying covariates (excision and antibiotics) were not statistically significant. This suggests that the treatment effect does not depend on the timing of other medical interventions.
- Overall, the analysis indicates that body cleansing treatment may contribute to a lower risk of infection
among burn patients.
