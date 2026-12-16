# James N. Jean IV

I work in clinical research and data analysis at the University of Minnesota, where I’ve spent more than five years working with clinical records and sensor data. My background is in neuroscience and psychology. I’m completing an M.S. in Data Science at Boston University, expected May 2027.

I’m interested in data science and advanced analytics roles in the Twin Cities or remote. The projects below ask when a better model changes a decision, from assigning trial groups to scheduling a production shift.

[Portfolio](https://james-jean-data-science.s3r3bii.chatgpt.site) · [Complete CV](https://james-jean-data-science.s3r3bii.chatgpt.site/James_Jean_CV_Expanded_2026.pdf) · [LinkedIn](https://www.linkedin.com/in/james-jean/) · [ORCID](https://orcid.org/0000-0001-5269-2633)

## Selected work

### [ALS trial design](https://github.com/S3R3Bii/als-survival-lasso)

Adding two blood markers improved risk ranking on 74 held-out participants. For a different task, estimating the probability of an event by 12 months, the training cohort average had the smallest error. [Compare the survival models](https://james-jean-data-science.s3r3bii.chatgpt.site/#als-survival-lasso)

### [Banking support requests](https://james-jean-data-science.s3r3bii.chatgpt.site/assets/banking-intent-atlas/index.html)

A classifier assigned an intent to 89.4% of test requests and referred the rest for review. It mislabeled 3.5% of the requests it accepted. The difficult cases included questions outside banking. [Review the routing policy and code](https://github.com/S3R3Bii/project-portfolio/tree/main/projects/banking-intent-atlas)

### [Parcel loading and fleet planning](https://github.com/S3R3Bii/parcel-load-planner)

A mixed fleet cost 8.4% less in simulation than choosing one truck type per station. The plan still sent 220 entire routes to contractors. [See how shelf dimensions changed vehicle fit](https://github.com/S3R3Bii/parcel-load-planner/blob/main/parcel-loading-report.pdf)

### [Agricultural Intelligence](https://james-jean-data-science.s3r3bii.chatgpt.site/agricultural-intelligence/)

A random forest made smaller three-month forecast errors but gave up $25,585 more per month in simulated contribution. The difference was uncertain. [Try the extra-shift decision](https://james-jean-data-science.s3r3bii.chatgpt.site/agricultural-intelligence/app/index.html) · [Reproduce the analysis](https://github.com/S3R3Bii/project-portfolio/tree/main/projects/agricultural-intelligence)

### [Finance variance analysis](https://james-jean-data-science.s3r3bii.chatgpt.site/assets/finance-variance-20261007/dashboard/dist/index.html)

Industrial materials accounted for $55,177 of a $68,092 shortfall in a synthetic budget. The SQL reconciles corrected journal lines to the original plan without counting the budget twice. [Trace the variance](https://github.com/S3R3Bii/project-portfolio/tree/main/projects/finance-variance)

### [TrialOps handoffs](https://james-jean-data-science.s3r3bii.chatgpt.site/#trialops)

A rule flagged 16 of 23 synthetic tickets that needed review and sent 21 others unnecessarily. The missed handoffs make a case for retaining human review. [Check the counts](https://github.com/S3R3Bii/project-portfolio/tree/main/projects/trialops-handoffs) · [Open the app](https://trialops-jjean.streamlit.app/)

## [Homebase](https://github.com/S3R3Bii/homebase-portfolio)

A shorter commute puts Alder Cottage first. Give living space more weight and Birch House moves ahead. Lower the budget and only Spruce Bungalow still qualifies. [Try the same choices in the ranking demo](https://s3r3bii.github.io/homebase-portfolio/).

[![Homebase map animation. Changing the priority reorders the shortlist. Reducing the budget removes two price pins.](assets/homebase/homebase-map.gif)](https://s3r3bii.github.io/homebase-portfolio/)

*The animation uses fictional homes and illustrative drive times. The public demo lets you change the rankings. Map © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).*

<details>
<summary>See the original house-search interface</summary>

[![The original Homebase interface showing three fictional homes around a sample workplace on an OpenStreetMap basemap.](assets/homebase/search-map.png)](https://james-jean-data-science.s3r3bii.chatgpt.site/#homebase)

The original search combined 455 records into 451 distinct homes across Minnesota and Wisconsin. This screenshot uses the example properties to show how the commute filter works. [Read the case study](https://james-jean-data-science.s3r3bii.chatgpt.site/#homebase).

</details>

[Homebase repository](https://github.com/S3R3Bii/homebase-portfolio) · [Try the ranking demo](https://s3r3bii.github.io/homebase-portfolio/)

## Research experience and publications

I’ve analyzed clinical and sensor datasets with millions of rows using R, Python and SQL. In a [University of Minnesota epilepsy study](https://github.com/S3R3Bii/project-portfolio/tree/main/projects/epilepsy-access) involving 6,552 patients, I cleaned records, built statistical models and mapped geographic patterns as part of the research team.

I’m a coauthor of **8 peer-reviewed publications** (7 journal articles and 1 conference paper), plus **1 preprint**. See the [complete bibliography](PUBLICATIONS.md). The independent portfolio projects include AI-assisted work and are separate from my professional research.

<a id="featured-study-doppler-geolocation"></a>

## Can a recording help narrow down a flight path?

I compared 62 measurements of harmonic spacing with public flight trajectories using a three-dimensional model of sound propagation. The supplied aircraft ranked first among 358 refined candidates by root mean square curve error under both source models. The two location estimates were 56.5 m and 79.1 m from the approximate reference.

The participant supplied the aircraft identity and approximate location before this retrospective analysis. Both were excluded from fitting. One event cannot establish unique identification or expected accuracy on a new recording.

[Explore the visual case study](https://james-jean-data-science.s3r3bii.chatgpt.site/assets/aircraft-doppler/index.html) · [Read the manuscript](https://github.com/S3R3Bii/project-portfolio/blob/main/projects/aircraft-doppler-geolocation/Audio_Location_Public.pdf) · [Open the executed Python notebook](https://github.com/S3R3Bii/project-portfolio/blob/main/projects/aircraft-doppler-geolocation/notebooks/Aircraft_Audio_Geolocation.ipynb) · [Inspect methods and code](https://github.com/S3R3Bii/project-portfolio/blob/main/aircraft-audio-geolocation.md)

<details>
<summary>Compare the candidate scores and screening process</summary>

<a href="https://raw.githubusercontent.com/S3R3Bii/project-portfolio/main/projects/aircraft-doppler-geolocation/figures/score_scatter.png"><img src="https://raw.githubusercontent.com/S3R3Bii/project-portfolio/main/projects/aircraft-doppler-geolocation/figures/score_scatter.png" width="760" alt="Candidate-match scatterplot for 358 ranked aircraft under two source models: curve RMS error versus spectral contrast; a star marks reference aircraft A-27."></a>

*Lower curve error and higher spectral contrast are better. The star marks the supplied reference aircraft.*

<a href="https://raw.githubusercontent.com/S3R3Bii/project-portfolio/main/projects/aircraft-doppler-geolocation/figures/flow_counts.png"><img src="https://raw.githubusercontent.com/S3R3Bii/project-portfolio/main/projects/aircraft-doppler-geolocation/figures/flow_counts.png" width="760" alt="Search and filtering funnel from 75,222 daily aircraft trajectories through source-time and coverage filters to 358 ranked aircraft per source model; spatial search grids are schematic."></a>

*The funnel shows the screening stages. The grids illustrate the search area and have no statistical confidence interpretation.*

The notebook reproduces the retained-data figures and synthetic physics checks. The original private audio extraction and full trajectory search with environmental inputs remain outside its scope.

</details>

## Work to explore

The [Visual project gallery](https://github.com/S3R3Bii/project-portfolio) includes analytical tools, product screenshots including PikiVu, and the 50-study research register. The [research manuscripts](https://github.com/S3R3Bii/project-portfolio/blob/main/research-program/RESEARCH_PAPERS.md) describe the methods and limitations.

<details>
<summary>Browse the 50 studies by the question they address</summary>

### Forecasts and operating capacity

- [Complaint capacity forecasting](https://github.com/S3R3Bii/complaint-capacity-forecasting)
- [Auction-demand transfer](https://github.com/S3R3Bii/auction-demand-transfer)
- [Freight entry-state substitution](https://github.com/S3R3Bii/freight-substitution-stress)
- [Airport pickup capacity](https://github.com/S3R3Bii/airport-pickup-capacity)
- [Station count transfer](https://github.com/S3R3Bii/station-geography-transfer)
- [Cancellation-aware reliability](https://github.com/S3R3Bii/cancellation-aware-reliability)
- [Establishment growth signals](https://github.com/S3R3Bii/establishment-growth-signals)
- [Evaluate GDP forecasts with the data available then](https://github.com/S3R3Bii/gdp-vintage-forecast-audit)
- [Budget a buffer for day-ahead wind shortfalls](https://github.com/S3R3Bii/wind-shortfall-buffer)
- [Check a simple baseline before refitting a cache forecast](https://github.com/S3R3Bii/cache-change-forecast-audit)
- [Test what a second river gauge adds before changing monitoring](https://github.com/S3R3Bii/gauge-information-budget)
- [Check forecast publication deadlines before scoring scheduling errors](https://github.com/S3R3Bii/load-forecast-deadline-audit)
- [Fiscal labels do not guarantee a better revenue forecast](https://github.com/S3R3Bii/revenue-reporting-calendars)
- [Return a range when supplier data are incomplete](https://github.com/S3R3Bii/wheat-supplier-stress)

### Model selection and review queues

- [Acceleration reconstruction across roads](https://github.com/S3R3Bii/brake-signal-transfer)
- [Funding-alert burden](https://github.com/S3R3Bii/funding-alert-burden)
- [Maintenance inspection capture](https://github.com/S3R3Bii/maintenance-warning-horizons)
- [Decision-changing pipeline faults](https://github.com/S3R3Bii/decision-changing-pipeline-faults)
- [Tuning-budget transfer](https://github.com/S3R3Bii/tuning-budget-transfer)
- [Prior-shift calibration](https://github.com/S3R3Bii/prior-shift-recalibration)
- [Sensor-loss abstention](https://github.com/S3R3Bii/sensor-loss-abstention)
- [Demand explanation stability](https://github.com/S3R3Bii/demand-explanation-stability)
- [Cross-language forecast transfer](https://github.com/S3R3Bii/cross-language-attention)
- [Storm-damage ranking sensitivity](https://github.com/S3R3Bii/storm-damage-ranking)
- [Paper trail recommendation engine](https://github.com/S3R3Bii/research-paper-recommender)
- [Choose buildings for an energy review](https://github.com/S3R3Bii/building-energy-review)
- [Know where inspection labels are missing](https://github.com/S3R3Bii/inspection-label-coverage)
- [Test false rejections before using an ECG quality gate](https://github.com/S3R3Bii/ecg-quality-gate-transfer)
- [A better cadence score can still leave the review queue empty](https://github.com/S3R3Bii/release-cadence-review)

### Energy, weather and market comparisons

- [Manufacturing energy accounting](https://github.com/S3R3Bii/manufacturing-energy-exposure)
- [Monthly means and reported temperature extremes](https://github.com/S3R3Bii/weather-aggregation-extremes)
- [Check a modeled retrofit choice against another weather case](https://github.com/S3R3Bii/retrofit-weather-choice)
- [Check a solar-resource shortlist](https://github.com/S3R3Bii/solar-resource-shortlist)
- [Keep cotton quality in price alerts](https://github.com/S3R3Bii/cotton-grade-price-alerts)
- [Compare employment on a consistent population base](https://github.com/S3R3Bii/japan-employment-vintages)
- [Check the denominator before claiming coverage gains](https://github.com/S3R3Bii/broadband-map-denominators)
- [Read reported heat-rate change before making efficiency claims](https://github.com/S3R3Bii/heat-rate-composition)
- [Check disaster snapshots before publishing county comparisons](https://github.com/S3R3Bii/disaster-snapshot-audit)

### Measurement, records and reporting

- [Recall counting granularity](https://github.com/S3R3Bii/recall-count-granularity)
- [State fatality denominator sensitivity](https://github.com/S3R3Bii/road-safety-denominators)
- [Closure-time summaries with unfinished requests](https://github.com/S3R3Bii/closure-time-censoring)
- [Transit reporting gaps](https://github.com/S3R3Bii/transit-reporting-missingness)
- [Check the evidence before reporting a research-data link as broken](https://github.com/S3R3Bii/research-data-link-triage)
- [A traffic filter changes counts without changing these alerts](https://github.com/S3R3Bii/download-spike-context)
- [Keep flight replay timing accurate when reducing trajectory storage](https://github.com/S3R3Bii/flight-compression-query-audit)
- [Audit recall notification dates before building a remedy-time model](https://github.com/S3R3Bii/recall-date-role-audit)
- [Contract action counts and net obligations](https://github.com/S3R3Bii/contract-action-accounting)
- [Arrival-delay labels at the minute boundary](https://github.com/S3R3Bii/arrival-label-boundaries)
- [Reported injury rates depend on exposure](https://github.com/S3R3Bii/injury-rate-denominators)
- [Financial facts need their full context](https://github.com/S3R3Bii/financial-fact-contexts)

The complaint capacity study compares 15 models using 102 aggregate snapshots. After correcting source dates and training-label availability, ridge reduced normalized error by 16.8% against the selected simple baseline. A trailing mean had lower raw root mean squared error and the capacity decision remained uncertain. The study retains the alternatives and checks for absolute and squared errors.

The road reconstruction study compared 18 candidates on separate road holdouts. It reports independently recalculated error, precision and recall.

</details>

<details>
<summary>SQL and exploratory analysis tools</summary>

- [PostgreSQL data integrity](https://github.com/S3R3Bii/postgresql-data-integrity) checks transaction handling and repeated imports with 11 SQL assertions and a separate Python calculation.
- [Universal EDA](https://github.com/S3R3Bii/universal-eda) provides configurable Python diagnostics, preprocessing and report generation.

</details>

[Browse the interactive portfolio](https://james-jean-data-science.s3r3bii.chatgpt.site)
