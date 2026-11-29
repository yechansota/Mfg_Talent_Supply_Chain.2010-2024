# Manufacturing Talent Supply Chain at Risk
## Workforce Aging, Replacement Dynamics, and Talent Competition in the U.S. Southeast Manufacturing Sector (2010–2024)

<p align="center">
  <strong>Manufacturing Talent Supply Chain at Risk — The Mentorship Vacuum, Re-examined: What 15 Years of Federal Data Actually Show</strong><br>
  <em>A 15-Year Empirical Analysis of the U.S. Southeast (2010–2024 | Region: AL · GA · NC · SC · TN)</em><br>
</p>

### **Project Motivation**
This project initially began in 2023 as an HR Case Competition focused on workforce aging. While my team's approach then was centered on identifying "best practices," I wanted to go further by quantifying the actual velocity and structural mechanics of these shifts from a Macro-HR perspective: Talent Supply Chain Management.

By manually extracting and cleansing 15 years of administrative records (2010–2024) from the U.S. Census Bureau (J2J, QWI), the BLS, and IPEDS, I built a five-layer diagnostic framework. This document reports the second version (V2) of that analysis. The first version contained errors of flow direction, geographic filtering, rate units, and unsupported validation claims. Rebuilding it from source reversed two of the original headline findings. Both the corrections and the reversals are documented below, because a diagnostic tool that cannot survive its own audit is not worth deploying.

> | # | Error | Effect |
> |---|---|---|
> | 1 | **Flow direction.** Per the LEHD schema, in J2J Origin-Destination tables the origin firm's characteristics carry the `_orig` suffix and unsuffixed firm variables describe the **destination**. V1 filtered both the youth and senior series on the unsuffixed `industry`, so both measured hires *into* manufacturing. | **The Replacement Ratio denominator was the wrong direction.** |
> | 2 | **Geography filter.** LEHD stores FIPS zero-padded. A filter on `'1'` rather than `'01'` **dropped Alabama entirely** — about 19% of matching rows. | All five-state totals understated. |
> | 3 | **Aggregation level.** LEHD files stack marginal and detailed tabulations. V1 applied no `agg_level` filter, **summing both and double counting every flow.** | Absolute counts inflated roughly 2x. |
> | 4 | **Rate units.** QWI rates are **quarterly**. V1 reported a quarterly figure as annual. | The "11% annual separation rate" was wrong. |
> | 5 | **Retirement not observed.** Job-to-job files cannot see retirement, because retirement is an exit to **nonemployment**. V1 called job-to-job moves "Baby Boomer retirements". | Layer 1's core claim was unsupported until `ENPersist` was added. |
> | 6 | **Unsupported validation.** V1 charts carried the note `validated with R²=0.98 backtest` and a summary line `Overall validity: 91% (A-)`. **Neither had any corresponding code.** | Both removed. A real backtest now runs, and it fails — see Layer 4. |
> | 7 | **Layer 4 sign error.** Cohort ageing **added** to the junior stock. Ageing moves workers *out* of a compartment. | Simulation direction was wrong. |
> | 8 | **Layer 5 was not computed.** The origin/destination arrays were **hardcoded literals**; no transition matrix was calculated despite the "Markov transition matrix" claim. | Replaced with a matrix computed from `agg_level 247043`. |
>
> **Inference was also strengthened.** These are 15 annual observations with autocorrelated residuals, so **Newey-West (HAC) standard errors** replace naive OLS, and the threshold-crossing year is reported as a **bootstrap interval** rather than a point estimate.

### **Analytical Architecture**
To transform 15 years of fragmented federal data into an auditable diagnostic framework, I integrated 2010–2024 records from the U.S. Census Bureau (J2J/QWI), BLS, and IPEDS across five empirical layers covering workforce aging, replacement dynamics, retention benchmarking, stock-flow backtesting, and inter-sector talent competition.

### **The Core Finding: A Multi-Layered Talent Crisis**
Manufacturing in the Southeast is not losing workers faster than its peers. It retains them better than any of them. The risk is not the volume of attrition but its composition: the senior tier is increasingly leaving for other employers rather than retiring, and roughly a third of those moves are to another manufacturing plant in the same five states. This is not an industry-attractiveness problem. It is intra-regional competition for the same experienced workers.

---

### **Layer 1: Aging Risk**
> **The senior manufacturing workforce did not shrink. It grew 51%.**

<img width="2234" height="853" alt="layer1_aging" src="https://github.com/user-attachments/assets/72a3b270-bc7b-4791-a610-3d09eeb5810c" />

> | | 2010 | 2024 | Change |
> |---|---|---|---|
> | 55+ headcount | 1,265,333 | 1,910,629 | **+51.0%** |
> | 55+ share of employment | 21.66% | 28.96% | **+7.31 pp** |
> | 45–54 share | 31.61% | 25.33% | **−6.28 pp** |
>
> **The senior share rises +0.540 pp per year (R² = 0.977, HAC p < 0.001)** — among the most linear trends in the dataset. **Cohorts age into the 55+ band faster than they exit it**, which is why the exponential-decay model in V1 was structurally inappropriate. The hollowing is in the **45–54 band**, the group that would ordinarily be next in line for senior roles.
>
> **λ is now measured, not assumed.** Using separations to persistent nonemployment (`ENPersist`) over employment:
>
> - **55+ annual exit hazard: 12.73% (2010–2019), 13.31% (2021–2024)**
> - **2020 COVID spike: 15.49%, returning to trend by 2021**
>
> **V1 assumed 4.4% and 6.6%. Neither is supported by the data.**
>
> *Caveat: `ENPersist` at ages 25–34 also captures schooling, caregiving, and job search. It proxies retirement only for the 55+ group.*

---

### **Layer 2: Attrition Risk & Replacement Ratio**
> **2010 RR: 4.77 | 2024 RR: 2.71 | Annual decline: 0.186 points**

<img width="1634" height="901" alt="layer2_replacement_ratio" src="https://github.com/user-attachments/assets/abbcef00-221a-4419-940b-9b41e90adee5" />

> **Slope −0.186/yr, HAC 95% CI [−0.213, −0.160], R² = 0.943, Newey-West p < 0.000001, Durbin-Watson 1.68.** The Durbin-Watson statistic indicates **no material residual autocorrelation**, so the significance is not an artifact of the small annual sample.
>
> Youth hires into manufacturing rose from **41,351 to 83,340 (+101.5%)** while senior separations rose from **8,670 to 30,765 (+254.8%)**. **Recruitment doubled; senior outflow more than tripled.**
>
> **The ratio crosses 1.0 in 2033, with a bootstrap 95% interval of 2031–2037.** **V1's "2037" was the optimistic end of that interval reported as a point estimate.**
>
> **COVID handling:** RR dipped to 3.27 in 2020 and returned to trend by 2021. This is a transient disturbance, not a structural break, so no dummy is required; a 2020–21 exclusion robustness check is reported in the appendix.

---

### **Layer 3: Retention & Exit Composition**
> **Manufacturing has the LOWEST separation rate in its peer set, not the highest. V1 stated the opposite.**

<img width="2235" height="852" alt="layer3_retention" src="https://github.com/user-attachments/assets/37ce92b2-8c0e-4fe7-83d2-993b9d5ad831" />

> | Industry | Quarterly | Annualised |
> |---|---|---|
> | Admin & Support | 25.77% | 69.6% |
> | Retail | 15.74% | 49.6% |
> | Transport & Warehousing | 14.51% | 46.6% |
> | Construction | 12.21% | 40.6% |
> | Health Care | 10.95% | 37.1% |
> | **Manufacturing** | **8.67%** | **30.4%** |
>
> **Manufacturing ranks lowest in every single age band.** Workers aged 55–64 separate at 5.27% quarterly, against 16.56% in Admin & Support.
>
> **The V1 decomposition into "natural 4.4% / structural 6.6%" is deleted.** It had no computational basis. It is replaced by a split the data can actually support — **why** seniors leave:
>
> | | 2010 | 2024 | Change |
> |---|---|---|---|
> | Retirement (`ENPersist`) | 49,623 | 67,972 | **+37.0%** |
> | Move to another employer (`EESep`) | 6,110 | 21,805 | **+256.9%** |
> | Retirement as share of separations | 81.2% | 65.5% | **−1.29 pp/yr** |
>
> All three trends are significant at p < 0.001. **Retirement is real and rising, but job-to-job exit is growing seven times faster.** The mechanism of mentor loss is shifting from demographic inevitability toward something employers can act on.

---

### **Layer 4: Stock-Flow Backtest & The "Mentorship Vacuum" Re-examined**

<img width="2234" height="854" alt="layer4_projection (2)" src="https://github.com/user-attachments/assets/be51bcae-cd6d-4812-815b-823f781ba0c2" />

> The rebuilt compartment model was tested by initialising it on 2010 stocks and running it to 2019 against observed employment. **It failed: worst-band MAPE 44.9%, and R² against observed stocks is negative, meaning it performs worse than predicting the sample mean.** The pipeline gates the projection behind this test, so nothing is produced.
>
> **Why it fails:** QWI `HirA` counts every hire in a quarter including short-tenure churn, while `SepBeg` is measured at the start of quarter. They are not a matched pair, so hires minus separations is not net employment change.
>
> **What would fix it:** matched full-quarter measures (`EmpS` with full-quarter flows), or the J2J Job Stayers file, which reports the stayer stock directly.
>
> **On the "mentorship vacuum" premise itself:** at the aggregate level **seniors are not scarce relative to juniors** — 1.33 seniors per junior in 2024. A headcount-based mentoring shortage does not bind. **The defensible claim is that mentor availability per junior declines, not that it collapses.** Demonstrating a binding shortage requires **occupation-level (SOC) data**, which these industry-level files cannot provide.
>
> **Deleted from V1:** the "258 → 9 by 2035" collapse, the "point of no return by 2028", the "+7.3pts mentor stock" figure, and the composite policy scenario that altered five parameters at once and reported a single improvement factor that cannot be decomposed.

---

### **Layer 5: External Competition & Destination Mix**

<img width="1485" height="904" alt="layer5_destination_mix" src="https://github.com/user-attachments/assets/6045e017-86a0-4095-befd-67e52dd74961" />

> **V1's origin and destination figures were hardcoded arrays; no transition matrix was computed.** This version derives the destination mix from `agg_level 247043` (origin sector × destination sector).
>
> **The largest single destination for a departing manufacturing worker is another manufacturing employer: 30.6% in 2024, essentially unchanged from 30.0% in 2010.** A separation is not necessarily a loss to the sector.
>
> Change in destination share, 2010 → 2024:
>
> | Destination | Change |
> |---|---|
> | **Transport & Warehousing** | **+2.61 pp** (3.4% → 6.0%) |
> | Accommodation & Food | +1.50 pp |
> | Retail | +1.34 pp |
> | Health Care | +1.02 pp |
> | **Admin & Support** | **−4.15 pp** (23.3% → 19.2%) |
>
> **The logistics hypothesis survives, at a smaller magnitude than V1 claimed (+2.61 pp, not +5.3%).** The largest shift is the **decline of Admin & Support** — staffing and temp agencies — which V1 did not identify at all.
>
> **Deleted from V1:** the "Georgia as proxy" framing. All five states are included, so no proxy is needed.

---

### **Considerations**
**Geographic and Sectoral Aggregation**
The use of state-level Job-to-Job Flows (J2J) data necessitates a degree of generalization. By treating the five-state Southeast region (AL, GA, NC, SC, TN) as a single economic unit, the model overlooks localized variations. Significant differences exist between dense, high-tech automotive corridors and rural industrial counties, which may experience demographic pressures differently.

### **Future Work: Expanding the Diagnostic Framework**
> **Occupation-level extension (now the priority, not an option).** Layer 4 cannot be built at industry level. **SOC-level data is required** to test whether a mentoring shortage binds in specific production roles — the aggregate headcount says it does not.
>
> **Matched-measure reconstruction of the stock-flow model**, using full-quarter employment and full-quarter flows so the backtest can pass.
>
> **Decision-support tool.** The end goal remains a monitoring dashboard for operating leaders, tracking the Replacement Ratio and the retirement-versus-job-to-job split by site. **That tool is only worth building on a model that passes its backtest**, which is why this version reports the failure rather than hiding it.
