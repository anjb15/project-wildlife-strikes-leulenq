What Makes a Bird Strike Damaging?
================
Anjali Bhusal

## Project Overview

This project examines whether aircraft speed or altitude is a better
predictor of aircraft damage caused by bird strikes. The cleaned dataset
contains 52,654 reported wildlife strikes from 1990 to 2018.

This project is adapted from the original wildlife strike project by
Leul Enquanhone.

**Dataset:** FAA Wildlife Strike Database

**Data source:** [TidyTuesday Wildlife
Strikes](https://github.com/rfordatascience/tidytuesday/tree/master/data/2019/2019-07-23)

## File Organization

- `README.Rmd` and `README.md`: Project overview and knitted Markdown
  output.
- `data/`: Original dataset, cleaned dataset, and data dictionary.
- `proposal/`: Project proposal and data analysis plan.
- `R/`: Data-cleaning script.
- `analysis/eda.Rmd`: Exploratory data analysis.
- `analysis/model.Rmd`: Logistic regression analysis.
- `analysis/extra_credit.Rmd`: ROC and AUC analysis.
- `analysis/extra_credit.pdf`: Extra-credit analysis results and graphs.
- `presentation.Rmd` and `presentation.pdf`: Project presentation source
  and slides.
- `presentation.pptx`: PowerPoint presentation.

## Research Question

Does aircraft speed or altitude have a stronger relationship with the
likelihood of aircraft damage from a bird strike?

## Extra Credit: New Statistical Method

I introduced Receiver Operating Characteristic (ROC) curves and Area
Under the Curve (AUC) to compare the predictive performance of three
logistic regression models.

The models were trained using 80% of the complete-case dataset and
evaluated using the remaining 20%.

| Model              |   AUC |
|--------------------|------:|
| Speed Only         | 0.586 |
| Altitude Only      | 0.563 |
| Speed and Altitude | 0.586 |

The results suggest that speed is a better predictor of aircraft damage
than altitude. Adding altitude does not noticeably improve predictive
performance. However, all three models have limited predictive ability.

The complete analysis is available in [Extra Credit
Analysis](analysis/extra_credit.pdf).
