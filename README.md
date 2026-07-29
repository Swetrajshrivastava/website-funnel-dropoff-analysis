# Website/App User Funnel Drop-off Analysis

## Objective
Analyze user progression through a website signup funnel, calculate conversion rates, identify the biggest drop-off stage, and provide actionable business recommendations.

## Tools Used

- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## Dataset

The dataset contains event-level user interactions through the following funnel stages:

- Visited Site
- Signup Started
- Details Filled
- Email Verified
- Purchase Completed

## Methodology

1. Loaded the dataset using Pandas.
2. Counted unique users at each funnel stage.
3. Calculated stage-to-stage conversion rates.
4. Identified the biggest drop-off stage.
5. Visualized the funnel using a bar chart.
6. Calculated the overall conversion rate.
7. Provided business recommendations.

## Results

| Stage | Users | Conversion |
|-------|------:|-----------:|
| Visited Site | 200 | 100.00% |
| Signup Started | 150 | 75.00% |
| Details Filled | 96 | 64.00% |
| Email Verified | 52 | 54.17% |
| Purchase Completed | 44 | 84.62% |

### Biggest Drop-off

**Signup Started → Details Filled**

- Users Lost: 54
- Drop-off: 36%

### Overall Conversion

22%

## Business Recommendations

- Simplify the signup form.
- Reduce mandatory fields.
- Enable Google/Apple social login.
- Add a progress indicator.
- Perform A/B testing to improve conversion.

## Repository Structure

```
website-funnel-dropoff-analysis/
│
├── Website_Funnel_Dropoff_Analysis.ipynb
├── funnel_events_sample.csv
└── README.md
```

Here is a professional **Executive Summary** you can paste at the end of your notebook or in the **Approach Summary** section of the assessment.

---

# Executive Summary

This project analyzed user progression through a website signup and purchase funnel using event-level data. Unique users were counted at each stage, and stage-to-stage conversion rates were calculated to measure user retention throughout the funnel. The analysis identified the point with the highest user loss and highlighted areas where the user experience can be improved.

### Key Findings

* Total Visitors: 200
* Signup Started: 150 (75.00% conversion)
* Details Filled: 96 (64.00% conversion)
* Email Verified: 52 (54.17% conversion)
* Purchase Completed: 44 (84.62% conversion)
* Overall Conversion Rate: **22.00%**

### Biggest Drop-off

The largest user drop-off occurred between **Signup Started** and **Details Filled**, where **54 users** abandoned the process, resulting in a **36% drop-off** from the previous stage. This indicates that users are encountering friction while completing the signup form.

### Business Recommendations

* Simplify the registration form by reducing unnecessary fields.
* Introduce social login options (Google/Apple) to speed up signup.
* Add a progress indicator to improve the user experience.
* Enable autofill and inline validation to reduce user effort.
* Conduct A/B testing on different signup form designs to improve conversion rates.

### Conclusion

The funnel analysis successfully identified the primary bottleneck in the user journey. By optimizing the signup process, the business can improve user retention, increase completed purchases, and enhance the overall customer experience. The analysis also demonstrates how data-driven insights can guide product improvements and support informed business decisions.
