
# Project Overview: Predictive Coupon Conversion Analysis

This project investigates the driving, behavioral, and demographic variables that dictate whether a motorist will accept a real-time mobile coupon detour while driving. Utilizing survey data from the UCI Machine Learning repository, we mapped out localized customer profiles to distinguish between those who embrace promotional detours ($Y=1$) and those who disregard them ($Y=0$).

# Core Findings: Who Pulls Over?

Our exploratory analysis reveals that coupon acceptance is rarely random; instead, it is highly predictable based on a combination of entrenched habits, social environment, and temporal context.

1. The Power of Routine (Habitual Biases)
Prior consumer behavior is the single strongest indicator of a coupon’s conversion rate.

Bar Coupons: Regular bar patrons (visiting >3 times a month) convert at an astonishing 76%, compared to just 37% for casual or non-frequent patrons.

Coffee House Coupons: Habitual coffee consumers accept coupons at a peak rate of ~71%. However, even non-coffee drinkers accept coupons roughly 46% of the time, revealing a low barrier to entry for beverage promotions.

2. Vehicle Cohorts & Environmental Barriers
The social makeup inside the vehicle plays a strong regulatory role.

The Children Constraint: The presence of child passengers causes bar coupon acceptance to plummet. Conversely, driving completely alone or with friends removes social friction, lifting targeted bar acceptance to 71%.

The Friendship Multiplier: Coffee House coupons experience a massive surge to 71.59% when drivers are traveling with friends, indicating that coffee pit-stops are largely treated as spontaneous, social activities.

3. Timing and Temporal Slices
The timing of delivery must align with psychological or physiological utility.

Coffee coupons perform exceptionally well during morning rush hours (7 AM – 10 AM), but experience almost total conversion failure late at night (10 PM), where bar coupons conversely thrive.

4. Actionable Business Recommendations
To close out your portfolio project, translate your statistical insights into concrete, strategic business recommendations.

Segmented Contextual Ad Delivery: Cease broad, proximity-only push notifications. Instead, implement multi-conditional triggers. For example, configure the mobile ad server to push a Bar coupon only if the driver is driving without children, is under 30 or a frequent bar-goer, and it is after 4 PM.

The Group Incentive Loop: For daytime venues like Coffee Houses, create "Friend Group" bundles (e.g., "Buy 2, Get 1 Free"). Because coffee house acceptance spikes to over 71% when traveling with friends, marketing directly to peer groups optimizes conversion rates.

Behavioral Customer Acquisition: Allocate a specific portion of the marketing budget to target low-frequency users with Coffee House coupons. Because almost half of non-frequent coffee drinkers accept the coupon, it serves as an excellent low-cost vehicle for new customer acquisition.


## How to Run the Analysis
1. Clone this repository: `git clone https://github.com/yourusername/project.git`
2. Install dependencies: `pip install -r requirements.txt`
3. Launch the notebook: `jupyter notebook notebooks/analysis.ipynb`
