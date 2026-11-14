# James N. Jean IV

I work with research data: joining records that do not agree, building statistical analyses, and explaining what the results mean. My background combines neuroscience and psychology with more than five years of research and data-analysis experience at the University of Minnesota.

**R · Python · SQL · Statistical modeling · Research data quality**

- Analyzed clinical and sensor datasets containing millions of rows.
- Personally analyzed a published epilepsy-surgery utilization study involving 6,552 patients.
- Coauthor of **8 peer-reviewed publications**: 7 journal articles and 1 conference paper, plus **1 preprint**. See the [complete bibliography](PUBLICATIONS.md).
- M.S. in Data Science at Boston University, in progress, expected May 2027.

## Featured study: Doppler geolocation

**From a passing aircraft's sound to constraints on the recording location.** I connected 62 measured harmonic-spacing observations with public flight trajectories and a three-dimensional acoustic propagation model in an independent, AI-assisted study.

The supplied aircraft ranked **1st of 358 refined candidates** by curve RMS under both source models. The two curve-optimal observer estimates were **56.5 m and 79.1 m** from an approximate reference point.

[Explore the visual case study](https://james-jean-data-science.s3r3bii.chatgpt.site/assets/aircraft-doppler/index.html) · [Read the manuscript](https://github.com/S3R3Bii/project-portfolio/blob/main/projects/aircraft-doppler-geolocation/Audio_Location_Public.pdf) · [Open the executed Python notebook](https://github.com/S3R3Bii/project-portfolio/blob/main/projects/aircraft-doppler-geolocation/notebooks/Aircraft_Audio_Geolocation.ipynb) · [Inspect methods and code](https://github.com/S3R3Bii/project-portfolio/blob/main/aircraft-audio-geolocation.md)

**Candidate-match scatterplot**

<a href="https://raw.githubusercontent.com/S3R3Bii/project-portfolio/main/projects/aircraft-doppler-geolocation/figures/score_scatter.png"><img src="https://raw.githubusercontent.com/S3R3Bii/project-portfolio/main/projects/aircraft-doppler-geolocation/figures/score_scatter.png" width="760" alt="Candidate-match scatterplot for 358 ranked aircraft under two source models: curve RMS error versus spectral contrast; a star marks reference aircraft A-27."></a>

Lower curve error and higher spectral contrast are better. The star marks the supplied reference aircraft, ranked first by curve RMS under both source models. Open the figure for full-size detail.

**Search and filtering funnel**

<a href="https://raw.githubusercontent.com/S3R3Bii/project-portfolio/main/projects/aircraft-doppler-geolocation/figures/flow_counts.png"><img src="https://raw.githubusercontent.com/S3R3Bii/project-portfolio/main/projects/aircraft-doppler-geolocation/figures/flow_counts.png" width="760" alt="Search and filtering funnel from 75,222 daily aircraft trajectories through source-time and coverage filters to 358 ranked aircraft per source model; spatial search grids are schematic."></a>

The funnel shows the screening and refinement stages; the spatial grids are schematic, not confidence regions. Open the figure for full-size detail.

*One retrospective event; identity and approximate location were disclosed before analysis but excluded from fitting inputs. This is not blind identification, a unique-location result or a validated accuracy guarantee. The notebook reproduces retained-data figures and synthetic physics checks; the original private audio extraction and full trajectory/environment search are outside its scope.*

## Work to explore

| Project | Evidence to inspect |
|---|---|
| [Complaint capacity forecasting](https://github.com/S3R3Bii/complaint-capacity-forecasting) | SQL lineage, 102 aggregate source snapshots, 15-model comparison, forward validation and asymmetric decision costs |
| [Acceleration reconstruction across roads](https://github.com/S3R3Bii/brake-signal-transfer) | SQL trajectory lineage, an 18-candidate model search, separate road holdouts and independently recomputed MSE, RMSE, precision and recall |
| [Funding-alert burden](https://github.com/S3R3Bii/funding-alert-burden) | Reconciled public-rate SQL joins, forward-only robust monitoring, complete parameter trials and independent later-period checks |
| [Maintenance inspection capture](https://github.com/S3R3Bii/maintenance-warning-horizons) | Engine-separated model selection, trajectory calibration, inspection-budget tradeoffs and a corrected retrospective evaluation with clean Linux replay |
| [Auction-demand transfer](https://github.com/S3R3Bii/auction-demand-transfer) | SQL feature lineage, fourteen candidate trials, transparent baseline selection and independently recomputed quarter-block uncertainty |
| [Decision-changing pipeline faults](https://github.com/S3R3Bii/decision-changing-pipeline-faults) | Decision-weighted integrity checks, held synthetic mechanisms and a quantified detection-review tradeoff |
| [Tuning-budget transfer](https://github.com/S3R3Bii/tuning-budget-transfer) | Matched iteration ledgers, late-winning configuration audits and independently checked paired test losses |
| [Prior-shift calibration](https://github.com/S3R3Bii/prior-shift-recalibration) | Independently certified probability adaptation, retained numerical corrections and explicit alert-cost failures |
| [Sensor-loss abstention](https://github.com/S3R3Bii/sensor-loss-abstention) | Participant-held evaluation, complete threshold/model trials, independent Newton convergence checks and a quantified confident-error failure |
| [Demand explanation stability](https://github.com/S3R3Bii/demand-explanation-stability) | Independently checked model tuning and a measured accuracy-versus-explanation tradeoff under historical training-week perturbations |
| [Cross-language forecast transfer](https://github.com/S3R3Bii/cross-language-attention) | Independent SQL/source and ridge certificates, all retained comparisons, and measured limits on parameter-selection transfer |
| [Manufacturing energy accounting](https://github.com/S3R3Bii/manufacturing-energy-exposure) | Matched-price denominators, independently reconstructed LMDI and the limits of aggregate energy-intensity screens |
| [Storm-damage ranking sensitivity](https://github.com/S3R3Bii/storm-damage-ranking) | Independent SQL/rational accounting, protected scenario calibration and dependence-aware limits on recorded-damage rankings |
| [Recall counting granularity](https://github.com/S3R3Bii/recall-count-granularity) | Exact FDA identifier grains, independent SQL/rational checks and fair threshold comparisons with explicit snapshot and use limits |
| [State fatality denominator sensitivity](https://github.com/S3R3Bii/road-safety-denominators) | Two-engine source verification, exact SQL/rational comparisons and explicit limits on rounded shares, report vintages and traveler exposure |
| [Closure-time summaries with unfinished requests](https://github.com/S3R3Bii/closure-time-censoring) | Aggregate-only source provenance, exact survival arithmetic, independent SQL/decimal checks and qualified captured-record interpretation |
| [Monthly means and reported temperature extremes](https://github.com/S3R3Bii/weather-aggregation-extremes) | Complete NOAA source/locator reconciliation, exact SQL/run/tail/bootstrap checks and explicit limits on missing temperatures, observation quality and physical exposure |
| [Freight entry-state substitution](https://github.com/S3R3Bii/freight-substitution-stress) | Official aggregate-source reconciliation, independently reconstructed optimality witnesses and a clear boundary between hypothetical allocation and operational capacity |
| [Airport pickup capacity](https://github.com/S3R3Bii/airport-pickup-capacity) | Independent SQL history reconstruction, exact scenario math and a clear boundary between published pickup counts and real dispatch outcomes |
| [Transit reporting gaps](https://github.com/S3R3Bii/transit-reporting-missingness) | Independent SQL panel/mask reconstruction, exact interval arithmetic and a clear distinction between benchmark containment and valid assumptions |
| [Station count transfer](https://github.com/S3R3Bii/station-geography-transfer) | Independent source parsing, SQL histories and geographic/exact-loss verification with explicit retrospective availability limits |
| [Cancellation-aware reliability](https://github.com/S3R3Bii/cancellation-aware-reliability) | Independent SQL and rational count reconstruction with a clear distinction between constructed conditional metrics and official scheduled denominators |
| [Establishment growth signals](https://github.com/S3R3Bii/establishment-growth-signals) | Independent SQL donor/lag reconstruction, rational decimal-representation scores and clear separation of establishment job flows from worker hires |
| [Paper trail recommendation engine](https://github.com/S3R3Bii/research-paper-recommender) | Inspectable recommendation product, learner/reference ranker exercise, API boundary tests and honest proxy-label/coverage limits |
| [Choose buildings for an energy review](https://github.com/S3R3Bii/building-energy-review) | A practical building review shortlist tool, with source screening, reproducible comparisons and clear limits on engineering and savings claims |
| [Know where inspection labels are missing](https://github.com/S3R3Bii/inspection-label-coverage) | Inspection label-quality audit with complete denominators, source reconciliation and independent SQL reconstruction before risk-model claims |
| [Evaluate GDP forecasts with the data available then](https://github.com/S3R3Bii/gdp-vintage-forecast-audit) | A reproducible GDP forecast audit showing how input and target vintages affect scores, including a simple baseline that beats the development choice |
| [Budget a buffer for day-ahead wind shortfalls](https://github.com/S3R3Bii/wind-shortfall-buffer) | A practical wind forecast review that separates point accuracy, shortfall coverage and explicit buffer-cost assumptions |
| [Check a modeled retrofit choice against another weather case](https://github.com/S3R3Bii/retrofit-weather-choice) | Transparent retrofit screening that keeps modeled choice changes, missing scenarios and investment evidence separate |
| [Check a solar-resource shortlist](https://github.com/S3R3Bii/solar-resource-shortlist) | Reproducible solar screening that keeps gridded resource, missing-day sensitivity and actual project feasibility distinct |
| [Keep cotton quality in price alerts](https://github.com/S3R3Bii/cotton-grade-price-alerts) | Cotton quote ingestion, exact SQL/source reconciliation and a controlled implementation exercise with complete case exports |
| [Compare employment on a consistent population base](https://github.com/S3R3Bii/japan-employment-vintages) | Regional employment measurement, source/version reconciliation and a practical comparison guard with exact reproducible evidence |
| [Check the denominator before claiming coverage gains](https://github.com/S3R3Bii/broadband-map-denominators) | Broadband source reconciliation and denominator accounting, with independently reproduced calculations and a practical comparison exercise |
| [Test false rejections before using an ECG quality gate](https://github.com/S3R3Bii/ecg-quality-gate-transfer) | Signal processing, source reconciliation and constrained quality-gate evaluation with a transparent negative result and independent checks |
| [A better cadence score can still leave the review queue empty](https://github.com/S3R3Bii/release-cadence-review) | Temporal data quality, probability evaluation and independent SQL/arithmetic evidence, with an explicit failed operating policy |
| [Check the evidence before reporting a research-data link as broken](https://github.com/S3R3Bii/research-data-link-triage) | Metadata reconciliation, bounded HTTP capture and independently checked triage evidence without overstating file availability |
| [A traffic filter changes counts without changing these alerts](https://github.com/S3R3Bii/download-spike-context) | SQL data-quality checks, chronological time-series accounting and independent arithmetic, with explicit limits on adoption and alert-reduction claims |
| [Check a simple baseline before refitting a cache forecast](https://github.com/S3R3Bii/cache-change-forecast-audit) | Trace engineering, stateful simulation and independent SQL/numerical evidence, with clear conditional and operational limits |
| [Keep flight replay timing accurate when reducing trajectory storage](https://github.com/S3R3Bii/flight-compression-query-audit) | Trajectory engineering and independent numerical/SQL checks with aircraft-separated evaluation and a practical offline guard |
| [Test what a second river gauge adds before changing monitoring](https://github.com/S3R3Bii/gauge-information-budget) | Environmental time-series engineering, train-only regression, independent SQL/SVD evidence and honest metric/availability limits |
| [Read reported heat-rate change before making efficiency claims](https://github.com/S3R3Bii/heat-rate-composition) | Exact energy-data arithmetic, native workbook/SQL verification and clear reported-data versus engineering limits |
| [Check forecast publication deadlines before scoring scheduling errors](https://github.com/S3R3Bii/load-forecast-deadline-audit) | Time-aware source engineering, independent exact arithmetic and a practical deadline guard with explicit archive limits |
| [Audit recall notification dates before building a remedy-time model](https://github.com/S3R3Bii/recall-date-role-audit) | Document provenance, independent SQL/calendar checks and a practical guard against unsupported event conversions |
| [Check disaster snapshots before publishing county comparisons](https://github.com/S3R3Bii/disaster-snapshot-audit) | Source provenance, exact SQL/calendar checks and a practical guard against unsupported historical funding comparisons |
| [Contract action counts and net obligations](https://github.com/S3R3Bii/contract-action-accounting) | Exact obligation accounting, independent SQL/calendar checks and a practical boundary between source records and staffing claims |
| [Arrival-delay labels at the minute boundary](https://github.com/S3R3Bii/arrival-label-boundaries) | Source reconciliation, exact rates, independent SQL checks and a runnable label-contract exercise |
| [Reported injury rates depend on exposure](https://github.com/S3R3Bii/injury-rate-denominators) | Independent native and SQL checks,complete sensitivity exports and a practical exposure-quality audit |
| [Financial facts need their full context](https://github.com/S3R3Bii/financial-fact-contexts) | Independent native and SQL checks, complete key comparisons and a practical full-context fact lookup |
| [Fiscal labels do not guarantee a better revenue forecast](https://github.com/S3R3Bii/revenue-reporting-calendars) | Explicit filing-day origins, company/time protection, complete candidates and independent exact forecasts |
| [Return a range when supplier data are incomplete](https://github.com/S3R3Bii/wheat-supplier-stress) | Exact feasible-flow and cut proofs,complete scenario grid and a practical interval/abstention contract |
| [PostgreSQL data integrity](https://github.com/S3R3Bii/postgresql-data-integrity) | Transactional loading, replay idempotency, CTEs and window queries; 11 SQL assertions checked against an independent Python calculation |
| [Universal EDA](https://github.com/S3R3Bii/universal-eda) | Configurable Python diagnostics, preprocessing and report generation, with a reproducible usage guide |
| [Visual project gallery](https://github.com/S3R3Bii/project-portfolio) | Research, analytical applications and product interfaces, including PikiVu screenshots and the 50-study research register |

The forecasting study asks whether a lower prediction error leads to a better capacity decision. In its corrected retrospective evaluation, ridge reduced normalized error by 16.8% against the selected simple baseline, while capacity-policy comparisons remained uncertain and a trailing mean achieved lower raw RMSE. The repository retains every candidate, independent MAE/MSE/RMSE checks and the corrections to source-date and training-label availability errors.

Read the [research manuscripts](https://github.com/S3R3Bii/project-portfolio/blob/main/research-program/RESEARCH_PAPERS.md) for the methods, findings and limitations behind the released studies.

These repositories distinguish professional research from independent, AI-assisted work. The [interactive portfolio](https://james-jean-data-science.s3r3bii.chatgpt.site) provides additional context and visual demonstrations.

I am pursuing quantitative research and analytics roles where I can investigate difficult data problems and develop useful models with a research team.

[Portfolio](https://james-jean-data-science.s3r3bii.chatgpt.site) · [Complete CV](https://james-jean-data-science.s3r3bii.chatgpt.site/James_Jean_CV_Expanded_2026.pdf) · [LinkedIn](https://www.linkedin.com/in/james-jean/) · [ORCID](https://orcid.org/0000-0001-5269-2633)
