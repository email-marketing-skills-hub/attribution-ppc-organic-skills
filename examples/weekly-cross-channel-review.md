# Worked example: paid and organic attribution

Fictional data, mature period with aligned scope: $1,200 search advertising spend, 38 Google Ads attributed purchases, 25 GA4 paid search attributed purchases, 19 GA4 organic search attributed purchases. GA4 attribution rows are modeled credit within a single report. A separate backend report shows 50 distinct verified purchases from a matched combined paid/organic search acquisition cohort.

Do not add Google Ads 38 to GA4 25 and 19. Google Ads uses a different reporting model and definitions, so the same purchase may be credited by both products. GA4 paid and organic rows can total 44 attributed credits within the eligible report but are not automatically 44 unique orders and do not prove 44 incremental purchases. Backend distinct purchases are independently measured.

Paid search attributed CPA in Google Ads is $1,200 / 38 = $31.58. A combined paid-plus-organic business cohort media spend per verified purchase is $1,200 / 50 = $24.00; this excludes organic investment and must not be mislabeled as paid search campaign CPA or comprehensive acquisition cost.

Before reallocating spend, compare event mapping, lookback, model, date basis, and consent effects; propose a bounded brand-search holdout with mature backend outcomes, approved spend ceiling and review date. No changes made.
