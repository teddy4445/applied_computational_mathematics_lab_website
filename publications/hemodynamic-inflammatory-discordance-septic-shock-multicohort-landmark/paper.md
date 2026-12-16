## Background

Sepsis is defined as life-threatening organ dysfunction caused by a dysregulated host response to infection; septic shock represents a high-risk subset characterized by vasopressor requirement and hyperlactatemia, with substantial mortality.<sup>1</sup>

The white blood cell count (WBC) is one of the most frequently measured inflammatory markers in septic shock, but single time-point values incompletely capture biological heterogeneity and treatment response.<sup>2-4</sup> Prior work suggests that dynamic leukocyte behavior may be more prognostically informative than baseline WBC alone, with adverse early WBC patterns associated with higher mortality in septic shock and broader sepsis cohorts.<sup>2-4</sup> Similarly, vasopressor dynamics may convey more clinically relevant information than a single static measurement.<sup>5,6</sup>

Despite these advances, few studies have systematically examined the relationship between early inflammatory and hemodynamic trajectories in septic shock. In routine care, declining WBC and declining norepinephrine requirement are both often interpreted as signs of recovery, yet these signals may not improve in parallel, and WBC normalization itself may be difficult to interpret in some patients, particularly when values overshoot into leukopenia.<sup>7</sup> Existing work has largely evaluated leukocyte kinetics<sup>2-4,7</sup> or vasopressor burden and response<sup>5,6</sup> separately, without explicitly testing whether concordant versus discordant early changes in these two domains identify distinct prognostic phenotypes.

Accordingly, in this study, we performed a multicohort landmark-based analysis of coupled Day 3-5 norepinephrine de-escalation and WBC improvement from peak, anchored to the first 48 h, to derive clinically interpretable phenotypes of recovery. We specifically sought to determine whether inflammatory–hemodynamic discordance carries prognostic information beyond single-axis trajectories and whether declining norepinephrine requirement is more informative than isolated WBC improvement when the two signals conflict.

## Methods

We performed a retrospective multicohort landmark analysis in three ICU databases. MIMIC-IV (2008-2019) was the primary cohort; eICU-CRD (2014-2015) was a supportive multicenter external assessment; and the Sheba Medical Center general ICU cohort (2012-2026) was an external cohort. We operationalized a physiology-anchored septic shock phenotype within cohort-specific sepsis ascertainment. Eligibility required early norepinephrine exposure within ±24 h of ICU admission and blood lactate ≥2.0 mmol/L during the first 24 h. All eligible stays were included; no formal sample-size calculation was performed.

In MIMIC-IV, sepsis was identified using Sepsis-3 criteria. Blood lactate eligibility was determined using exact laboratory labels reported in mmol/L. After applying the early norepinephrine, blood-lactate, and weight requirements, the final cohort comprised 6253 stays. In eICU-CRD, a pragmatic sepsis proxy based on sepsis/septic shock diagnosis labeling or text was followed by the same early norepinephrine and blood-lactate requirements, yielding 2875 stays. In Sheba, the institutional EHR extract identified sepsis/septic shock stays and applied the same physiologic requirements, yielding 1198 stays.

This design intentionally emphasizes early vasopressor-dependent shock with hyperlactatemia, which is central to septic shock pathophysiology and available across datasets, thereby reducing reliance on potentially heterogeneous sepsis coding practices between databases. Residual differences in sepsis ascertainment and source documentation may introduce cohort-specific misclassification and are treated as limitations rather than assumed to be nondifferential. Cohort derivation is shown in Figure 1. The lower three rows show complete-daily-WBC availability used only in sensitivity analyses, not eligibility exclusions.

### Landmark Design and Risk Sets

We used a landmark framework to classify early inflammatory–hemodynamic trajectories. Baseline (“0-48 h”) was used to define each patient’s peak NE dose and peak white blood cell count (WBC). We then evaluated three 24-h landmark windows: Day 3 (48-72 h), Day 4 (72-96 h), and Day 5 (96-120 h). For each landmark, we enforced a risk set by requiring patients to still be in the ICU at the start of the window. Analyses were conducted within each landmark-specific risk set. The primary analysis required valid baseline and landmark WBC values but did not require WBC measurement on every intervening day; complete daily WBC through each landmark was examined as a sensitivity analysis.

### NE and WBC Summary Measures

NE exposure was summarized as the baseline peak NE dose in the first 48 h and the median NE dose during each landmark window (using the time-resolved dosing records available in each cohort). WBC was summarized as the baseline peak WBC in the first 48 h and the median WBC during each landmark window. In eICU, percentage NE decline was estimated from either normalized dose or a stable within-patient raw mL/h scale; absolute rates from these documentation methods were not pooled.

**Drop (Improvement) Calculations.** For each landmark window [a, b] hours from ICU admission, we calculated percentage declines in norepinephrine (NE) dose and WBC as follows.

**NE Drop (%).**

<div class="equation" id="eq-1"><img src="figures/eq-1.webp" width="202" height="43" alt="NE drop for window a–b (%) = 100 × (peak NE dose in 0–48 h − median NE dose in window a–b) / peak NE dose in 0–48 h" loading="lazy" decoding="async"></div>

where P<sup>ne</sup><sub>0−48</sub> is the peak norepinephrine dose during the first 48 h after ICU admission, and M<sup>ne</sup><sub>a−b</sub> is the median norepinephrine dose within the landmark window [a, b]. If P<sup>ne</sup><sub>0−48</sub> ≤ 0 or missing, D<sup>ne</sup><sub>a−b</sub> is undefined and the phenotype for that landmark was classified as non-classifiable.

**WBC Drop (%) Relative to Leukocytosis Amplitude Above the Upper Limit of Normal (ULN = 10 × 10<sup>9</sup>/L).**

<div class="equation" id="eq-2"><img src="figures/eq-2.webp" width="194" height="44" alt="WBC drop for window a–b (%) = 100 × (peak WBC in 0–48 h − median WBC in window a–b) / (peak WBC in 0–48 h − 10)" loading="lazy" decoding="async"></div>

where P<sup>WBC</sup><sub>0−48</sub> is the peak WBC during the first 48 h after ICU admission and M<sup>WBC</sup><sub>a−b</sub> is the median WBC within the landmark window [a, b]. If P<sup>WBC</sup><sub>0−48</sub> ≤ 10, the denominator is non-positive and D<sup>WBC</sup><sub>a−b</sub> is undefined; in this case, the phenotype for that landmark was classified as non-classifiable. To avoid labeling leukopenia as “improvement”, a patient could meet the WBC drop threshold only if M<sup>WBC</sup><sub>a−b</sub> ≥ 4 × 10<sup>9</sup>/L (lower limit of normal, LLN = 4).

<figure id="fig-1">
<img src="figures/fig-1.webp" width="486" height="640" alt="Cohort flow chart" loading="lazy" decoding="async">
<figcaption><strong>Figure 1.</strong> Cohort flow chart. The lower three rows show complete-daily-WBC availability used only in sensitivity analyses, not eligibility exclusions.</figcaption>
</figure>

### Phenotype Definitions

At each landmark, patients were classified into four trajectory phenotypes based on prespecified improvement thresholds (default: WBC drop ≥ 30% and NE drop ≥ 40%): Both improved (met both thresholds), NE improved only (met NE threshold only), WBC improved only (met WBC threshold only), and Neither improved (met neither threshold). Patients were classified as having a non-classifiable phenotype for a given landmark if either improvement status could not be computed because of insufficient data (eg, missing peak or landmark measurements) or because the WBC-based definition was not applicable (WBC peak<sub>0-48</sub> ≤ 10 × 10<sup>9</sup>/L, yielding a non-positive denominator for the WBC drop %). To distinguish these mechanisms, we report landmark-specific counts of (i) non-applicable WBC trajectories (no leukocytosis amplitude above ULN) and (ii) data-missing trajectories (insufficient measurements), alongside the phenotype-evaluable denominator.

### Outcome

The primary outcome was in-hospital mortality, defined as death occurring before hospital discharge. We selected in-hospital mortality to harmonize outcome ascertainment across cohorts, because reliable post-discharge vital status is not uniformly available across all datasets.

### Statistical Analysis and Sensitivity Analyses

Adjusted discordant-only models (NE improved only vs WBC improved only) used logistic regression restricted to discordant patients. Covariates included baseline severity (SOFA in MIMIC-IV and Sheba; APACHE score in eICU), hematologic malignancy, baseline peak norepinephrine dose, maximum lactate during 0-24 h, and indicators for the four most common infection sources in each cohort.<sup>8,9</sup> Landmark-aligned systemic corticosteroid exposure was included in the primary model.

Missing NE or WBC measurements required to define trajectory phenotypes were not imputed and resulted in phenotype nonclassifiability; biological non-applicability of the WBC definition was reported separately from unavailable measurements. Adjustment covariates and in-hospital mortality were complete in the final MIMIC-IV cohort. In eICU, missing APACHE scores were median-imputed with an accompanying missingness indicator, while sporadically missing continuous Sheba covariates were median-imputed within each model. Observations with unavailable in-hospital mortality outcomes were excluded from the corresponding outcome analysis. Sensitivity analyses omitted the steroid term, stratified by exposure where estimable, incorporated cumulative hydrocortisone-equivalent dose where recoverable, varied both improvement thresholds from 20% to 50%, required complete daily WBC, adjusted for concomitant vasoactive therapy, examined eICU documentation method and hospital effects, excluded implausible Sheba weights, and restricted Sheba to the pre-2020 period. Analyses were performed in Python 3.11 using pandas, NumPy, SciPy, statsmodels, Matplotlib, and Streamlit. Reporting follows the STROBE statement for observational studies. A sensitivity analysis winsorized MIMIC-IV baseline peak NE at the 99th percentile.

### Additional Phenotype-Reference Models

To complement the discordant-only analysis, we fit separate adjusted logistic regression models within each cohort and landmark comparing each non-reference phenotype (“NE improved only,” “WBC improved only,” and “Neither improved”) against the reference phenotype “Both improved.” These models used the same covariate set as the discordant-only models and were estimated within the phenotype-evaluable population for each landmark.

### Meta-Analysis

To summarize consistency across cohorts, cohort-specific adjusted discordant estimates were pooled separately for Day 3, Day 4, and Day 5 on the log-OR scale. We used inverse-variance fixed-effect models and DerSimonian–Laird random-effects models as sensitivity analyses. Pooled ORs, 95% CIs, Cochran Q, and I<sup>2</sup> are reported. Cohorts without an estimable adjusted discordant model were excluded from pooling at that landmark.

## Results

### Cohort Assembly and Landmark Risk Sets

In MIMIC-IV, 94,458 ICU stays were screened; 41 296 met Sepsis-3; 10 504 additionally had early norepinephrine exposure; 9540 had an eligible blood-lactate measurement in the first 24 h; and 6340 had blood lactate ≥2 mmol/L. After excluding 87 stays without usable weight, the final cohort was 6253. Landmark ICU risk-set sizes were 4864 (Day 3), 4029 (Day 4), and 3344 (Day 5); 3,709, 3,052, and 2,539, respectively, were phenotype-evaluable.

In eICU, 200 857 ICU stays were screened; 26 815 met the sepsis proxy; 6680 additionally had early norepinephrine exposure; and 2895 had blood lactate ≥2 mmol/L within the first 24 h. After excluding 20 stays without usable weight, the final cohort was 2875. ICU risk-set sizes were 1940 (Day 3), 1559 (Day 4), and 1243 (Day 5); 1,239, 951, and 781, respectively, were phenotype-evaluable.

In Sheba, the final cohort included 1198 ICU stays. Risk-set sizes were 1033 (Day 3), 929 (Day 4), and 848 (Day 5); phenotype-evaluable counts were 747, 669, and 612, respectively. Day-3 cohort characteristics are summarized in Table 1. Additional physiologic and treatment descriptors are reported in Supplementary Table S5; admission origin, mortality timing, and landmark attrition in Supplementary Table S6; complete-daily-WBC and corticosteroid-dose sensitivities in Supplementary Table S7; and database-specific robustness analyses in Supplementary Table S8.

Admission origin was available as categorical data in MIMIC-IV and eICU; in Sheba, only hospital-arrival-to-ICU timing was available, and this measure was not interpreted as ward-transfer status (Supplementary Table S6).

Deaths occurring within the first 5 days and after Day 5 were, respectively, 1378 and 988 in MIMIC-IV, 858 and 351 in eICU, and 195 and 444 in Sheba (Supplementary Table S6).

### Phenotype Non-Classifiability Rates

Phenotype non-classifiability varied by cohort. In MIMIC-IV, it affected 23.7% at Day 3 (1155/4864), 24.2% at Day 4 (977/4029), and 24.1% at Day 5 (805/3344). The dominant reason was a baseline WBC peak not exceeding the ULN; missing landmark WBC was less common but carried higher mortality. Landmark-specific denominators and reasons are detailed in Supplementary Table S1.

In Sheba, phenotype non-classifiability was 27.7% at Day 3 (286/1033), 28.0% at Day 4 (260/929), and 27.8% at Day 5 (236/848). Most cases reflected non-applicability of the WBC amplitude definition, followed by unavailable WBC data; NE-related non-classifiability was rare.

In eICU, phenotype non-classifiability was 36.1% at Day 3 (701/1940), 39.0% at Day 4 (608/1559), and 37.2% at Day 5 (462/1243). At Day 3, 256 patients had a non-applicable WBC definition, 150 lacked WBC data, 270 lacked a usable NE trajectory, and 25 had multiple limitations.

### Mortality by Phenotype Shows a Consistent Severity Gradient

Across cohorts and landmarks, “Both improved” consistently had the lowest in-hospital mortality, “NE improved only” was intermediate, and the WBC-discordant phenotypes clustered at the highest risk (with WBC-only sometimes matching or exceeding “Neither improved” in Sheba) (Figure 2).

For MIMIC-IV, at Day 3, mortality was 21.5% (Both improved, n = 2321), 34.9% (NE improved only, n = 1021), 54.2% (WBC improved only, n = 144), and 67.3% (Neither improved, n = 223). The corresponding Day-4 values were 22.5%, 37.2%, 57.3%, and 70.5%, and the Day-5 values were 22.6%, 38.8%, 70.3%, and 72.4%.

<figure class="table-figure" id="table-1">
<figcaption><strong>Table 1.</strong> (Landmark Day 3): Baseline Characteristics, WBC Availability, Phenotype Distribution, and Reasons for Phenotype Non-Classifiability.</figcaption>
<div class="table-scroll"><table><tr><th>Characteristic</th><th>MIMIC-IV</th><th>eICU</th><th>Sheba</th></tr><tr><td>Final cohort (post weight filter), n</td><td>6253</td><td>2875</td><td>1198</td></tr><tr><td>At risk in ICU at Day 3 (48 h), n</td><td>4864</td><td>1940</td><td>1033</td></tr><tr><td>Non-classifiable phenotype at Day 3 (WBC/NE not classifiable), n (%) of at-risk</td><td>1155 (23.7%)</td><td>701 (36.1%)</td><td>286 (27.7%)</td></tr><tr><td>Phenotype-evaluable at Day 3 (at-risk minus non-classifiable phenotype), n</td><td>3709</td><td>1239</td><td>747‡</td></tr><tr class="row-group"><td>Primary reasons for phenotype non-classifiability at Day 3 (n (%) of at-risk)</td><td></td><td></td><td></td></tr><tr><td>WBC peak ≤ULN → drop undefined</td><td>879 (18.1%)</td><td>256 (13.2%)</td><td>212 (20.5%)</td></tr><tr><td>WBC data unavailable</td><td>275 (5.7%)</td><td>150 (7.7%)</td><td>73 (7.1%)</td></tr><tr><td>NE dose unavailable or undefined</td><td>1 (0.0%)</td><td>270 (13.9%)</td><td>1 (0.1%)</td></tr><tr><td>Multiple/other limitations</td><td>0</td><td>25 (1.3%)</td><td>0</td></tr><tr class="row-group"><td>Baseline characteristics (final cohort)</td><td></td><td></td><td></td></tr><tr><td>Age, years, median [IQR]</td><td>68.0 [57.0-78.0]</td><td>67.0 [57.0-77.0]</td><td>65.9 [55.1-72.8]</td></tr><tr><td>Male sex, n (%)</td><td>3733 (59.7%)</td><td>1525 (53.0%)</td><td>719 (60.0%)</td></tr><tr><td>Weight, kg, median [IQR]</td><td>80.2 [68.0-96.4]</td><td>78.5 [64.6-95.3]</td><td>80.0 [68.0-90.0]</td></tr><tr><td>Maximum blood lactate during first 24 h, mmol/L, median [IQR] ¶</td><td>3.9 [2.7-6.6]</td><td>3.8 [2.7-6.1]</td><td>4.22 [2.61-8.22]</td></tr><tr><td>Baseline peak NE dose (0-48 h), median [IQR]†</td><td>0.251 [0.120-0.496] µg/kg/min</td><td>Normalized: 0.243 [0.130-0.417] µg/kg/min<br/>Stable raw scale: 56.3 [28.0-99.95] mL/h</td><td>0.267 [0.153-0.489] µg/kg/min</td></tr><tr><td>Baseline peak WBC (0-48 h), ×10<sup>9</sup>/L, median [IQR] §</td><td>15.65 [11.05-21.55]</td><td>17.3 [11.9-24.2]</td><td>16.58 [9.63-24.38]</td></tr><tr><td>SOFA (first 24 h), median [IQR] ||</td><td>11.0 [8.0-14.0]</td><td>7.0 [5.0-9.0]</td><td>14.0 [11.0-16.0]</td></tr><tr><td>Mechanical ventilation (baseline), n (%)</td><td>6151 (98.4%)</td><td>1942 (67.5%)</td><td>853 (71.2%)</td></tr><tr><td>AKI, n (%)</td><td>5652 (90.4%)</td><td>1280 (44.5%)</td><td>219 (18.3%)</td></tr><tr class="row-group"><td>Infection source (final cohort)</td><td></td><td></td><td></td></tr><tr><td>Respiratory, n (%)</td><td>4514 (72.2%)</td><td>747 (26.0%)</td><td>94 (7.8%)</td></tr><tr><td>Urinary, n (%)</td><td>692 (11.1%)</td><td>228 (7.9%)</td><td>340 (28.4%)</td></tr><tr><td>Abdominal, n (%)</td><td>262 (4.2%)</td><td>898 (31.2%)</td><td>296 (24.7%)</td></tr><tr><td>Bloodstream, n (%)</td><td>190 (3.0%)</td><td>234 (8.1%)</td><td>97 (8.1%)</td></tr><tr class="row-group"><td>Comorbidities (final cohort)</td><td></td><td></td><td></td></tr><tr><td>Diabetes mellitus, n (%)</td><td>2148 (34.4%)</td><td>994 (34.6%)</td><td>364 (30.4%)</td></tr><tr><td>Hypertension, n (%)</td><td>3966 (63.4%)</td><td>1400 (48.7%)</td><td>576 (48.1%)</td></tr><tr><td>COPD, n (%)</td><td>975 (15.6%)</td><td>481 (16.7%)</td><td>131 (10.9%)</td></tr><tr><td>Chronic kidney disease, n (%)</td><td>1764 (28.2%)</td><td>509 (17.7%)</td><td>224 (18.7%)</td></tr><tr><td>Ischemic heart disease/CAD, n (%)</td><td>2595 (41.5%)</td><td>657 (22.9%)</td><td>249 (20.8%)</td></tr><tr><td>Chronic liver disease/cirrhosis, n (%)</td><td>1700 (27.2%)</td><td>263 (9.1%)</td><td>104 (8.7%)</td></tr><tr><td>Hematologic malignancy, n (%)</td><td>302 (4.8%)</td><td>72 (2.5%)</td><td>189 (15.8%)</td></tr><tr class="row-group"><td>WBC availability (final cohort)</td><td></td><td></td><td></td></tr><tr><td>WBC available on ICU day 1, n (%)</td><td>6231 (99.6%)</td><td>2723 (94.7%)</td><td>1193 (99.6%)</td></tr><tr><td>WBC available on ICU day 2, n (%)</td><td>5476 (87.6%)</td><td>2159 (75.1%)</td><td>1069 (89.2%)</td></tr><tr><td>WBC available on ICU day 3, n (%)</td><td>5086 (81.3%)</td><td>1893 (65.8%)</td><td>961 (80.2%)</td></tr><tr><td>WBC available on all ICU days 1-3, n (%)</td><td>5003 (80.0%)</td><td>1776 (61.8%)</td><td>956 (79.8%)</td></tr><tr class="row-group"><td>Landmark Day 3 phenotype distribution (among phenotype-evaluable at Day 3)</td><td></td><td></td><td></td></tr><tr><td>Both improved, n (%)</td><td>2321 (62.6%)</td><td>757 (61.1%)</td><td>340 (45.5%)</td></tr><tr><td>WBC improved only, n (%)</td><td>144 (3.9%)</td><td>34 (2.7%)</td><td>54 (7.2%)</td></tr><tr><td>NE improved only, n (%)</td><td>1021 (27.5%)</td><td>403 (32.5%)</td><td>246 (32.9%)</td></tr><tr><td>Neither improved, n (%)</td><td>223 (6.0%)</td><td>45 (3.6%)</td><td>106 (14.2%)</td></tr></table></div>
<p class="table-note">† Baseline peak NE is presented as median [IQR]. Robust ranges (first–99th percentiles) and cohort-specific documentation units are reported in Supplementary Table S5. In eICU, normalized µg/kg/min and stable raw mL/h scales were not pooled. ‡ One phenotype-evaluable Sheba stay had an indeterminate in-hospital outcome because of a missing discharge record and was omitted from the Day-3 phenotype distribution; the four phenotype groups therefore sum to 746. § The eICU baseline peak WBC value refers to the Day-3 ICU risk set. ¶ Sheba eligibility was based on the validated admission-lactate field in the source cohort (&gt;18 mg/dL, approximately 2 mmol/L). The separate serial-laboratory extract used for descriptive summaries did not consistently include that qualifying measurement; therefore, the reported first-24-h lactate range should not be used to reconstruct eligibility. || SOFA is shown descriptively across cohorts. Baseline severity was modeled using SOFA in MIMIC-IV and Sheba and APACHE score in eICU.</p>
</figure>

<figure id="fig-2">
<img src="figures/fig-2.webp" width="755" height="222" alt="In-hospital mortality by hemodynamic–inflammatory trajectory phenotype across Day 3–5 landmarks in three ICU cohorts" loading="lazy" decoding="async">
<figcaption><strong>Figure 2.</strong> In-hospital mortality by hemodynamic–inflammatory trajectory phenotype across Day 3–5 landmarks in three ICU cohorts. Bar plots show in-hospital mortality (%) by four landmark phenotypes at Day 3 (48-72 h), Day 4 (72-96 h), and Day 5 (96-120 h) after ICU admission in MIMIC-IV (blue), eICU-CRD (orange), and Sheba Medical Center (green). Phenotypes were defined using prespecified improvement thresholds (default: WBC_drop ≥30% and NE_drop ≥40%): Both improved, NE improved only, WBC improved only, and Neither improved. Numbers above bars indicate the phenotype-specific sample size (n) contributing to each mortality estimate (outcome-available, phenotype-evaluable patients at that landmark).</figcaption>
</figure>

For Sheba, mortality was higher overall while the ordering remained similar. At Day 3, mortality was 39.1% (Both improved, n = 340), 49.6% (NE improved only, n = 246), 74.1% (WBC improved only, n = 54), and 74.5% (Neither improved, n = 106). At Day 4, mortality was 39.9%, 57.8%, 81.3%, and 74.2%, and at Day 5 it was 42.7%, 54.7%, 83.8%, and 77.8%, respectively. One phenotype-evaluable Sheba stay lacked an ascertainable in-hospital mortality outcome at Day 3 and was excluded from phenotype-specific mortality denominators.

For eICU, at Day 3, mortality was 20.7% (Both improved, n = 757), 38.0% (NE improved only, n = 403), 52.9% (WBC improved only, n = 34), and 73.3% (Neither improved, n = 45). At later landmarks, the WBC-only group became very small (Day 4: n = 13; Day 5: n = 3), and adjusted discordant inference was therefore not performed. Complete phenotype counts and mortality estimates are provided in Supplementary Table S2.

### Discordant Phenotypes: Hemodynamic Improvement was Consistently More Prognostic Than Inflammatory Improvement

Using the default thresholds (WBC drop ≥30% and NE drop ≥40%), the discordant comparison consistently showed lower mortality when NE improved despite no WBC improvement (NE-only) than when WBC improved despite persistent NE requirement (WBC-only), most clearly in MIMIC-IV and Sheba.

In MIMIC-IV, WBC improved only had higher mortality than NE improved only by 19.3 percentage points at Day 3 (54.2% vs 34.9%; n = 144 vs 1021), 20.1 points at Day 4 (57.3% vs 37.2%; n = 103 vs 723), and 31.5 points at Day 5 (70.3% vs 38.8%; n = 64 vs 569). Adjusted ORs for in-hospital death (NE-only vs WBC-only) were 0.60 at Day 3 (95% CI 0.41-0.88), 0.50 at Day 4 (0.32-0.77), and 0.33 at Day 5 (0.18-0.59) (Figure 3).

In Sheba, adjusted discordant-only ORs were 0.27 at Day 3 (95% CI 0.12-0.58), 0.28 at Day 4 (0.12-0.65), and 0.23 at Day 5 (0.09-0.61).

In eICU, the Day-3 adjusted OR was 0.50 (95% CI 0.24-1.04). The hospital-clustered estimate was 0.50 (0.19-1.26), and the adjusted hospital-conditional estimate was 0.43 (0.19-0.98). Days 4-5 did not meet the prespecified discordant-group size criterion.

### Meta-Analysis

In meta-analysis of the discordant comparison, the Day-3 fixed-effect pooled OR was 0.51 (95% CI 0.38-0.70); the random-effects estimate was 0.47 (0.30-0.74; I<sup>2</sup>=42%). At Day 4, pooling MIMIC-IV and Sheba yielded fixed- and random-effects ORs of 0.44 (0.30-0.65) and 0.42 (0.25-0.71; I<sup>2</sup>=30%). At Day 5, both estimates were 0.30 (0.18-0.49; I<sup>2</sup>=0%) (Figure 4a).

Pooled absolute mortality demonstrated the same gradient (Figure 4b). At Day 3, pooled mortality was 23.1% for Both improved, 37.8% for NE improved only, 58.6% for WBC improved only, and 70.1% for Neither improved; corresponding values at Day 4 were 24.4%, 40.7%, 62.2%, and 71.8%, and at Day 5 were 24.7%, 42.2%, 73.1%, and 76.3%.

Sensitivity analyses supported the primary findings. All 48 MIMIC-IV threshold combinations and all adequately sized Sheba combinations yielded ORs below 1; all 11 estimable eICU Day-3 combinations were also below 1. Complete-daily-WBC, corticosteroid-dose, concomitant-vasoactive, eICU hospital-level, invalid-weight, and pre-2020 Sheba analyses were directionally consistent where estimable. Steroid analyses are detailed in Supplementary Table S3; threshold analyses in Supplementary Table S4 and Figure S1; and database-specific robustness analyses in Supplementary Table S8. MIMIC-IV estimates were materially unchanged after 99th-percentile winsorization of baseline peak NE (ORs 0.59, 0.49, and 0.33 at Days 3-5; Supplementary Table S8).

<figure id="fig-3">
<img src="figures/fig-3.webp" width="755" height="230" alt="Adjusted odds of in-hospital death by trajectory phenotype across Day 3–5 landmarks in three ICU cohorts" loading="lazy" decoding="async">
<figcaption><strong>Figure 3.</strong> Adjusted odds of in-hospital death by trajectory phenotype across Day 3–5 landmarks in three ICU cohorts. Forest plots show adjusted odds ratios (ORs) for in-hospital mortality comparing each phenotype to the reference group “Both improved” within MIMIC-IV, eICU-CRD, and Sheba Medical Center (separate panels). Points indicate ORs and horizontal lines indicate 95% confidence intervals on a log scale. Colors denote landmark windows (Day 3, Day 4, Day 5), and marker shapes denote phenotypes (NE improved only, WBC improved only, Neither improved). The vertical dashed line marks OR = 1.0 (no difference vs the reference).</figcaption>
</figure>

## Discussion

In this multicohort landmark analysis of vasopressor-dependent septic shock with hyperlactatemia, we observed a consistent mortality gradient across early hemodynamic–inflammatory trajectory phenotypes. Among discordant patients with evaluable leukocytosis-based trajectories, naturally declining norepinephrine requirement was associated with lower mortality than isolated WBC improvement. This association was robust in the MIMIC-IV and Sheba analyses and directionally supported at eICU Day 3; later eICU landmarks were not informative because the WBC-only phenotype became rare.

At Day 3, the discordant comparison was directionally consistent in all cohorts. In MIMIC-IV, in-hospital mortality was 34.9% in NE improved only versus 54.2% in WBC improved only, with an adjusted OR of 0.60 (95% CI 0.41-0.88). In Sheba, adjusted ORs remained below 0.30 at all landmarks. In eICU, the Day-3 point estimate was similar but imprecise, while hospital-stratified analysis was supportive. These results indicate prognostic association, not a treatment effect.

This interpretation is biologically plausible. Continued norepinephrine requirement during ICU Days 3-5 likely reflects unresolved shock physiology, including persistent vasoplegia,<sup>10,11</sup> ongoing infection or inadequate source control,<sup>12,13</sup> combined myocardial dysfunction,<sup>14</sup> evolving multiorgan failure,<sup>15</sup> or treatment limitation in the sickest patients. Any of these processes may dominate near-term mortality risk despite apparent improvement in leukocyte counts. By contrast, WBC trajectories are biologically heterogeneous and clinically harder to interpret in isolation. A falling WBC may indicate improving infection control, but it may also reflect corticosteroid effects,<sup>16</sup> critical illness–associated immune dysregulation, bone marrow suppression, consumption, dilution, or leukopenic overshoot rather than true physiologic recovery.<sup>7,17-19</sup> The lower-limit safeguard used in this study, whereby WBC values below 4×10<sup>9</sup>/L were not counted as “improved,” reduces one important source of misclassification, but does not eliminate the broader interpretive limitations of WBC decline alone.

These inferences were supported by supplementary threshold-grid and steroid-aligned sensitivity analyses, although several stratified eICU and Sheba comparisons were limited by sparse discordant subgroup counts. Accordingly, the phenotype should not be used as a target for protocolized norepinephrine reduction; vasopressor dosing must remain guided by perfusion and hemodynamic adequacy.

The meta-analytic results were consistent with the cohort-level findings. Pooled fixed-effect estimates for the discordant comparison were 0.51 at Day 3, 0.44 at Day 4, and 0.30 at Day 5, with low-to-moderate heterogeneity. We view these pooled estimates as a summary of cohort-level direction rather than the primary basis for inference.

An additional practical finding was the substantial rate and heterogeneous mechanisms of phenotype non-classifiability. Lack of baseline leukocytosis was a biologic boundary of the WBC-amplitude construct, whereas unavailable WBC or NE data represented measurement limitations and often identified patients with different mortality risk. These categories should therefore be reported separately.

These findings have several implications. First, WBC-based trajectory phenotyping should not be treated as universally applicable in septic shock. Its use is most defensible in patients with early leukocytosis and sufficient laboratory follow-up to support landmark classification. Second, prognostic frameworks that incorporate WBC “improvement” should explicitly distinguish true data unavailability from biologic non-applicability, rather than grouping both under a generic missingness label. Third, when early inflammatory and hemodynamic signals conflict, persistent vasopressor dependence appears to carry greater prognostic information than isolated WBC improvement. The observed NE trajectory is a prognostic marker and should not prompt deliberate reduction of vasopressor support.

<figure id="fig-4">
<img src="figures/fig-4.webp" width="755" height="745" alt="Cross-cohort meta-analysis of discordant trajectory phenotypes and pooled in-hospital mortality gradients across Day 3–5 landmarks" loading="lazy" decoding="async">
<figcaption><strong>Figure 4.</strong> Cross-cohort meta-analysis of discordant trajectory phenotypes and pooled in-hospital mortality gradients across Day 3–5 landmarks. Meta-analysis and pooled phenotype mortality across landmarks. (a) Forest plot of adjusted odds ratios for in-hospital death comparing discordant phenotypes (NE improved only vs WBC improved only) at Days 3-5, with cohort-specific and pooled estimates. (b) Pooled absolute in-hospital mortality by phenotype (both improved, NE improved only, WBC improved only, Neither improved) at Days 3-5.</figcaption>
</figure>

Sheba spanned pre-COVID and COVID/post-COVID periods, unlike MIMIC-IV and eICU. Restricting Sheba to admissions before January 1, 2020 yielded similar discordant estimates at Days 3-5 (ORs 0.28, 0.34, and 0.20; Supplementary Table S8), suggesting that inclusion of later years did not create the observed association. However, the phenotype-by-era interaction coefficient was not estimable, and residual calendar-time changes in case mix and treatment cannot be excluded.

The study should also be interpreted in light of important limitations. This was a retrospective observational analysis, and residual confounding cannot be eliminated. Cohort definitions differed by necessity, particularly for sepsis ascertainment and data structure, so the findings should be viewed as replication of a physiology-anchored trajectory framework across heterogeneous datasets rather than as validation under perfectly harmonized conditions. Later-landmark discordant analyses in eICU were limited by small WBC-only subgroup sizes. In-hospital mortality was selected to harmonize outcome ascertainment across cohorts, but may still be influenced by differences in discharge practices across health systems. Finally, the landmark design necessarily conditions on survival and ICU retention up to each landmark, which may limit generalizability at later timepoints. eICU NE documentation was hospital-dependent and included normalized and stable raw mL/h scales; the latter was used only for within-patient percentage change under a stable-scale assumption. The Sheba vasoactive linkage covered 90.4% of stays, and its phenotype-by-era interaction coefficient was not estimable.

Overall, when early hemodynamic and inflammatory signals conflicted, naturally declining vasopressor requirement was a stronger prognostic marker than isolated WBC improvement. The substantial proportion of non-classifiable patients indicates that WBC-based trajectory phenotyping is not universally applicable.

## Conclusions

In three ICU cohorts with vasopressor-dependent septic shock and hyperlactatemia, early norepinephrine and WBC trajectories identified reproducible mortality gradients. Among patients with evaluable leukocytosis-based trajectories, naturally declining norepinephrine requirement was a stronger prognostic marker than isolated WBC improvement when the signals were discordant. This association should inform prognostic interpretation, not protocolized vasopressor reduction. Prospective studies are needed before using such phenotypes to guide management.

## List of Abbreviations

<figure class="table-figure" id="table-x2">
<div class="table-scroll"><table><tr><th>AKI</th><th>Acute kidney injury</th></tr><tr><td>APACHE</td><td>Acute Physiology and Chronic Health Evaluation</td></tr><tr><td>CAD</td><td>Coronary artery disease</td></tr><tr><td>CI</td><td>Confidence interval</td></tr><tr><td>COPD</td><td>Chronic obstructive pulmonary disease</td></tr><tr><td>EHR</td><td>Electronic health record</td></tr><tr><td>eICU-CRD</td><td>eICU Collaborative Research Database</td></tr><tr><td>ICU</td><td>Intensive care unit</td></tr><tr><td>IQR</td><td>Interquartile range</td></tr><tr><td>LLN</td><td>Lower limit of normal</td></tr><tr><td>MIMIC-IV</td><td>Medical Information Mart for Intensive Care IV</td></tr><tr><td>NE</td><td>Norepinephrine</td></tr><tr><td>OR</td><td>Odds ratio</td></tr><tr><td>SOFA</td><td>Sequential Organ Failure Assessment</td></tr><tr><td>ULN</td><td>Upper limit of normal</td></tr><tr><td>WBC</td><td>White blood cell count</td></tr></table></div>

</figure>

### Acknowledgments

We thank the MIMIC-IV and eICU Collaborative Research Database resources, which made this multicohort study possible.

### ORCID iDs

Yonatan Gargi [https://orcid.org/0009-0009-5498-8513](https://orcid.org/0009-0009-5498-8513)<br/>Teddy Lazebnik [https://orcid.org/0000-0002-7851-8147](https://orcid.org/0000-0002-7851-8147)<br/>Hamutal S. Taube [https://orcid.org/0000-0002-1496-480X](https://orcid.org/0000-0002-1496-480X)<br/>Liran Statlender [https://orcid.org/0000-0001-8980-7860](https://orcid.org/0000-0001-8980-7860)

### Ethics Approval and Consent to Participate

The institutional Sheba Medical Center cohort was approved by the Institutional Helsinki Committee of Sheba Medical Center (file number: 3085-26-SMC-D), which waived the requirement for informed consent because the study was retrospective and used anonymized data. The MIMIC-IV and eICU Collaborative Research Database analyses used deidentified, publicly available critical care databases accessed by credentialed users through PhysioNet under data use agreements and required human-subjects training. For MIMIC-IV, the collection of patient information and creation of the research resource were reviewed by the Institutional Review Board at Beth Israel Deaconess Medical Center, which granted a waiver of informed consent and approved the data-sharing initiative. The eICU Collaborative Research Database is a deidentified multicenter database that meets HIPAA Safe Harbor standards.

### Consent for Publication

Not applicable

### Authors’ Contributions

**YG** conceived and designed the study, performed substantial data analysis and interpretation, and drafted the manuscript.

**TL** contributed to study methodology, data analysis strategy, and critical revision of the manuscript.

**AC, OL, DS, DC, JV, HST, LS, MG** and **ES** contributed to study design, clinical interpretation of the data, and critical revision of the manuscript.

All authors read and approved the final manuscript.

### Funding

The authors disclosed receipt of the following financial support for the research, authorship, and/or publication of this article: This study was supported by the Sheba Hospital Research Fund. The funding body had no role in the design of the study, data collection, analysis, interpretation of data, or writing of the manuscript.

### Declaration of Conflicting Interests

The authors declared no potential conflicts of interest with respect to the research, authorship, and/or publication of this article.

### Availability of Data and Materials

The MIMIC-IV and eICU Collaborative Research Database datasets analyzed during the current study are available to credentialed users through PhysioNet, subject to completion of the required human-subjects training and data use agreements. The Sheba Medical Center dataset is not publicly available because it contains institutional patient data and is subject to privacy and regulatory restrictions, but deidentified data may be available from the corresponding author on reasonable request and subject to institutional approval.

### Supplemental Material

Supplemental material for this article is available online.

## References

1. Singer M, Deutschman CS, Seymour CW, et al. The third international consensus definitions for sepsis and septic shock (sepsis-3). JAMA. 2016;315(8):801-810. [doi:10.1001/jama.2016.0287](https://doi.org/10.1001/jama.2016.0287)
2. Goldberg I, Shalmon D, Shteinvil R, et al. The superiority of 72-h leukocyte descent over C-reactive protein for mortality prediction in patients with sepsis. Clin Chim Acta. 2021;514:34-39. [doi:10.1016/j.cca.2020.12.015](https://doi.org/10.1016/j.cca.2020.12.015)
3. Rimmer E, Garland A, Kumar A, et al. White blood cell count trajectory and mortality in septic shock: A historical cohort study. Can J Anaesth. 2022;69(10):1230-1239. [doi:10.1007/s12630-022-02282-5](https://doi.org/10.1007/s12630-022-02282-5)
4. Li Q, Xie J, Huang Y, et al. Leukocyte kinetics during the early stage acts as a prognostic marker in patients with septic shock in the intensive care unit. Medicine (Baltimore). 2021;100(23):e26288. [doi:10.1097/MD.0000000000026288](https://doi.org/10.1097/MD.0000000000026288)
5. Sato R, Duggal A, Sacha GL, et al. The relationship between norepinephrine-equivalent vasopressor dose within 24 h of septic shock onset and in-hospital mortality. Chest. 2023;163(1):148-151. [doi:10.1016/j.chest.2022.07.018](https://doi.org/10.1016/j.chest.2022.07.018)
6. Bauer SR, Sacha GL, Siuba MT, et al. Vasopressin response and clinical trajectory in septic shock patients. J Intensive Care Med. 2023;38(3):273-279. [doi:10.1177/08850666221118282](https://doi.org/10.1177/08850666221118282)
7. Belok SH, Bosch NA, Klings ES, Walkey AJ. Evaluation of leukopenia during sepsis as a marker of sepsis-defining organ dysfunction. PLoS One. 2021;16(6):e0252206. [doi:10.1371/journal.pone.0252206](https://doi.org/10.1371/journal.pone.0252206)
8. Peters-Sengers H, Butler JM, Uhel F, et al. Source-specific host response and outcomes in critically ill patients with sepsis: A prospective cohort study. Intensive Care Med. 2022;48(1):92-102. [doi:10.1007/s00134-021-06574-0](https://doi.org/10.1007/s00134-021-06574-0)
9. Klastrup V, Hvass AM, Mackenhauer J, et al. Site of infection and mortality in patients with severe sepsis or septic shock: A cohort study of patients admitted to a Danish general intensive care unit. Infect Dis (Lond). 2016;48(10):726-731. [doi:10.3109/23744235.2016.1168938](https://doi.org/10.3109/23744235.2016.1168938)
10. Schupp T, Weidner K, Rusnak J, et al. Norepinephrine dose, lactate, or heart rate: What affects prognosis in sepsis and septic shock? Results from a prospective monocentric registry. Curr Med Res Opin. 2023;39(5):647-659. [doi:10.1080/03007995.2023.2194777](https://doi.org/10.1080/03007995.2023.2194777)
11. Chotalia M, Matthews T, Arunkumar S, Bangash MN, Parekh D, Patel JM. A time-sensitive analysis of the prognostic utility of vasopressor dose in septic shock. Anaesthesia. 2021;76(10):1358-1366. [doi:10.1111/anae.15453](https://doi.org/10.1111/anae.15453)
12. Reitz KM, Kennedy J, Li SR, et al. Association between time to source control in sepsis and 90-day mortality. JAMA Surg. 2022;157(9):817-826. [doi:10.1001/jamasurg.2022.2761](https://doi.org/10.1001/jamasurg.2022.2761)
13. Rüddel H, Thomas-Rüddel DO, Reinhart K, et al. Adverse effects of delayed antimicrobial treatment and surgical source control in adults with sepsis: Secondary analysis of a cluster-randomized trial. Crit Care. 2022;26(1):51. [doi:10.1186/s13054-022-03901-9](https://doi.org/10.1186/s13054-022-03901-9)
14. Jentzer JC, Berg DD, Chonde MD, et al. Mixed cardiogenic-vasodilatory shock: Current insights and future directions. JACC Adv. 2025;4(1):101432. [doi:10.1016/j.jacadv.2024.101432](https://doi.org/10.1016/j.jacadv.2024.101432)
15. Cook R, Cook D, Tilley J, Lee K. Marshall J; Canadian critical care trials group. Multiple organ dysfunction: Baseline and serial component scores. Crit Care Med. 2001;29(11):2046-2050. [doi:10.1097/00003246-200111000-00002](https://doi.org/10.1097/00003246-200111000-00002)
16. Frenkel A, Kachko E, Cohen K, Novack V, Maimon N. Estimation of steroid-induced leukocytosis in patients with acute infections. Am J Emerg Med. 2018;36(5):749-753. [doi:10.1016/j.ajem.2017.10.003](https://doi.org/10.1016/j.ajem.2017.10.003)
17. Skirecki T, Drechsler S, Jeznach A, et al. Early myelosuppression in acute mouse sepsis is partly outcome-dependent. Front Immunol. 2021;12:708670. [doi:10.3389/fimmu.2021.708670](https://doi.org/10.3389/fimmu.2021.708670)
18. Güell E, Martín-Fernandez M, De la Torre MC, et al. Impact of lymphocyte and neutrophil counts on mortality risk in severe community-acquired pneumonia with or without septic shock. J Clin Med. 2019;8(5):754. [doi:10.3390/jcm8050754](https://doi.org/10.3390/jcm8050754)
19. Crabtree TD, Pelletier SJ, Antevil JL, Gleason TG, Pruett TL, Sawyer RG. Cohort study of fever and leukocytosis as diagnostic and prognostic indicators in infected surgical patients. World J Surg. 2001;25(6):739-744. [doi:10.1007/s00268-001-0025-4](https://doi.org/10.1007/s00268-001-0025-4)
