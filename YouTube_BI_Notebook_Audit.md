# YouTube BI notebook — full audit

## Verdict

The notebook is a substantial, working BI notebook, but it does not yet meet every rule you gave. Its strongest parts are the overall structure, short code cells, visible raw-data investigations, simple functions, retention of all rows and original columns, and preservation of numeric missing values. The main remaining problems are unsupported interpretations, incomplete KPI definitions and visual coverage, missing measurements of KPI effects, two numerical issues in an earnings diagnostic, and several observations that overstate their outputs.

The appropriate next step is a targeted revision of Steps A–D. Adding many charts, more complex code, or AI preparation would not address the important issues.

This report reviews the existing notebook. The revised business requirements below are proposals for approval; they have not been applied to the notebook. The recommendation for earnings is to keep recorded zeros and use a literal all-zero flag. No exclusion policy has been approved.

## How this review was checked

I read all three pages of the professor's specification, all 216 notebook cells, every saved text output, and all four saved charts. I downloaded the CSV directly from the supplied Kaggle dataset and re-executed the 80 code cells in their original order in a separate working folder. All 80 completed without an error or warning; the main numerical outputs and both summary tables reproduced. A comparison with a fresh read also confirmed that `df_raw` remained unchanged.

References such as “cell 97” count every notebook cell, including Markdown, starting at one. They are not execution numbers: cell 97 is code execution 32.

| Item checked | Result |
|---|---|
| Notebook cells | 216: 80 code and 136 Markdown |
| Longest code cell | 9 lines; all satisfy the 12-line limit |
| Recorded execution sequence | Consecutive 1–80 |
| Code cells with saved output | 52 |
| Other code cells | 28 imports, definitions, applications or list-building cells where silence is expected |
| Cleaning and derived-field functions | 10; all work on a copy and return a dataframe |
| Raw data | 995 rows and 28 columns |
| Reproduced export | 995 rows and 35 columns |
| Source rows or columns deleted | None |
| First code cell | Imports only pandas |
| Second library | Matplotlib, imported at its first use after an explanation |
| Prohibited AI processing or cleaning calls | None found |
| Saved diagnostic figures | 4, all readable |
| Business requirements / KPI rows / planned visuals | 21 / 11 / 16 |

The fresh run used Python 3.12.16 and pandas 2.2.3; the notebook records Python 3.14.4. Three printed outputs differed in environment-dependent presentation: the UTF-8 error's byte position, string dtype labels, and datetime precision (`ns` versus `us`). These differences do not change the reviewed numerical results. Successful execution establishes reproducibility here, not the correctness of every business interpretation.

The CSV obtained from Kaggle has 200,279 bytes and SHA-256 `3dc30df259f358a41fcea2a24e3b9df4405dbe0788f5a8a75719bb7c15fd6a7e`. The original CSV was not separately attached, so byte identity with the author's original local file cannot be proved; its saved numerical findings reproduce on the downloaded source.

## Requirements assessment

| Requirement | Assessment | Evidence or change needed |
|---|---|---|
| Dataset permitted by the guide | Meets | Listed as catalog item 8. The 2,000-row minimum applies only to datasets outside the catalog. |
| First-cell project specification | Meets, with a small heading improvement | Cell 1 includes the requested components and distinguishes expectations from inspection. Use a plain subtitle instead of skipping from H1 to H3. |
| Step A before cleaning | Meets | Cell 2 precedes the raw audit and all functions. |
| At least 15 numbered requirements | Meets the count; wording needs revision | 21 questions, grouped by analytical axis. Approval is not established in this conversation. |
| At least 5 exact KPI definitions | Partly meets | 11 rows exist, but category aggregation, missing-input rules and earnings meanings are not exact enough. |
| At least 6 planned visuals | Meets the count; coverage needs revision | 16 rows exist, but some linked requirements are not answered by those charts. |
| Plain requirement-to-cleaning table without codes | Needs revision | A.5 uses B IDs, groups several questions together and precommits to unproved treatments. |
| Quantified raw audit before functions | Largely meets | Good coverage and real outputs; add KPI effects and a few short domain checks. |
| Missing data retained | Meets for source values | No numeric imputation or row removal. Some summaries omit missing groups and some derived flags hide unassessed comparisons. |
| Outliers retained | Meets | No removal, capping, normalization or log transformation. |
| Corrupted names preserved | Meets preservation rule | Detection labels and some interpretations are stronger than the test supports. |
| Undefined ratios remain missing | Partly meets | Exported views-per-upload is correct; diagnostic annual/monthly ratio retains 10 infinities. |
| Zero-earnings evidence and approval | Needs revision | Values remain zero, but flag and planned exclusions assume unreported earnings without proof or approval. |
| Short modular functions | Meets | All ten functions are short and work on copies. |
| Investigation, application and verification separated | Mostly meets | Step C is well separated. Cell 213 combines CSV writing and reread verification. |
| Interpretations: 2–4 sentences, first person | Partly meets | 18 investigation/verification observations exceed four sentences; a few lack first-person wording. |
| Before/after and simple assertions | Present, needs stronger evidence | Table and asserts exist, but some broad preservation claims exceed what the checks establish. |
| Cleaned CSV export | Reproduces successfully | Split writing from validation and check missing masks and key values after rereading. |
| Rejected-row CSV only if necessary | Meets | No whole row is unusable; no rejected-row file is warranted. |
| Only Steps A–D and conclusion | Meets | No unwanted Step E or KPI-preview section. |
| Short final conclusion | Needs revision | Cell 216 has ten sentences in three long paragraphs rather than 6–8 short lines. |

The PDF's Step A text mentions five visuals, while its deliverable list and grading rubric require six. Your stricter six-visual requirement is the appropriate one. The notebook already exceeds both counts.

## The changes that matter most

### Earnings: preserve what is known and name the flag literally

Cells 76–80 investigate zeros and very small earnings. Cells 168–174 preserve the numeric columns, which is correct. The problem is the name `earnings_not_reported`: the condition actually measured is that all four earnings fields equal zero. That condition does not prove that the figures were unavailable.

The same unproved meaning appears in B11, B14, the KPI definitions, V8 and V11. Excluding those records changes the average even if the original CSV values remain intact. Rename the flag `earnings_all_zero`, define it literally, and retain the recorded zeros in the default calculation. An alternative calculation can be shown as a labelled diagnostic scenario, not adopted silently.

The original evidence also compares different time windows. Lifetime views do not establish a channel's recent earnings. All 40 rows with a positive upper annual estimate below one have only 1–20 reported views in the last 30 days. For example, 5-Minute Crafts has about 26.24 billion lifetime views but only one reported recent view, an upper monthly estimate of zero, and an upper yearly estimate of 0.05. This does not validate every source number; it shows why the notebook's lifetime-view argument is insufficient.

Of the 79 all-zero earnings records, 74 have positive lifetime views and five have zero lifetime views. Also, 56 have missing recent views and 23 have reported positive recent views. These groups are useful investigation evidence, but none establishes zero equals unavailable.

Suggested two-sentence decision, subject to your approval:

> I found 79 channels whose four earnings estimates are all zero, but the file does not explain what those zeros mean. I will keep them as recorded and use the flag earnings_all_zero, without excluding them from the default averages.

### Measure the consequences for KPIs

The existing before/after table mainly counts rows, columns, missing cells and data types. Your rule also asks for the effect on business measures. These are the results of the independent audit:

| Diagnostic | Verified result | What it means |
|---|---|---|
| Mean upper annual earnings estimate, all 995 recorded rows | 7,081,813.92 currency units | Baseline with recorded zeros retained. |
| Same mean, hypothetical exclusion of the 79 all-zero rows | 7,692,581.71 currency units | An increase of 610,767.79, or 8.6245%; this is a scenario, not an approved treatment. |
| Seven recent-view conflicts | 15,786,789,029 recent views out of 164,898,057,422 observed recent views | 9.5737% of the observed total depends on those seven flagged records. |
| 122 rows with missing country | 2,922,200,000 summed channel subscriber counts | 12.7788% of all recorded subscriber counts would be absent from an analysis restricted to known countries. |
| Views-per-upload coverage | 952 defined ratios out of 995 rows | 95.6784% coverage; 43 zero-upload rows correctly remain undefined. |
| Approximate age before removing the impossible date from that calculation | Mean 10.3697 years, maximum 53, 990 known years | The impossible 1970 date affects age statistics. |
| Approximate age after that date becomes missing | Mean 10.3266 years, maximum 18, 989 known years | The correction removes an impossible age without deleting the channel. |

Place these short investigations near the relevant issues in Step B, before the final audit-summary table and before any function. They belong to quality analysis; no extra KPI-preview section is needed. Totals over available recent data must be labelled as observed totals, with the missing-record count kept visible.

### Fix the two earnings-ratio issues

Cell 94 calculates yearly divided by monthly earnings for all rows, then filters the displayed summary. The stored ratio still contains 10 infinities because some monthly denominators are zero. Create a missing ratio first, then calculate it only where the denominator is known and positive. A missing numerator will remain missing through the division.

```python
monthly = df_raw["highest_monthly_earnings"]
yearly = df_raw["highest_yearly_earnings"]
ratio = pd.Series(index=df_raw.index, dtype="float64")
valid_month = monthly.notnull() & (monthly > 0)
ratio.loc[valid_month] = yearly.loc[valid_month] / monthly.loc[valid_month]
```

Cell 97 prints 13 ratios below 10 or above 14. Four are mathematically equal to 14, but `0.14 / 0.01` is represented as `14.000000000000002` in the calculation. Comparing the source values against multiplied bounds gives nine strict cases for this dataset:

```python
outside = valid_month & ((yearly < 10 * monthly) | (yearly > 14 * monthly))
print("Ratio under 10 or above 14:", outside.sum())
```

This is a diagnostic comparison, not a change to the earnings. The 10–14 interval is an investigation choice, not a documented rule that every row must satisfy. Annual estimates are also not established as an exact 12-times formula: cell 98 cannot explain every deviation through two-decimal rounding, especially the displayed SCTV values of 1.00 monthly and 16.00 yearly.

### Do not turn classification differences into established errors

Cells 88–92 find 922 rows with both labels present: 427 identical labels and 495 different labels. The mapping in cells 176–178 reduces the count to 290. That number is a result under the proposed mapping, not evidence of 290 incorrect classifications.

The columns have different label sets. Related words can be useful for a declared analytical comparison, but their co-occurrence is not proof of a definitive equivalence. Several mappings were also not shown in the displayed top-twelve pair table, despite cell 177 saying the pairs came from that table.

The simplest defensible revision is to keep both columns, count different recorded labels among rows where both are present, and label the other 73 rows as not assessed. If you prefer a semantic mapping, document it as a comparison assumption and examine its full counts in Step B before writing the function.

### Keep “not assessed” distinct from “checked and no conflict”

The current `views_conflict` is False when recent views are missing. The current `type_disagrees` is False when one classification is missing. These operations do not overwrite the source numeric missing values, but a False flag can be misread as a successful comparison.

Use a nullable comparison result or a separate, explicitly described comparison-available field. There are 56 rows without a recent-view comparison and 73 without a two-label comparison. In a percentage, define whether the denominator is all channels or only assessed channels.

### Strengthen verification without making it complicated

The existing functions preserve the data in the fresh run. However, the notebook's checks do not justify all its prose:

- Equal total views does not prove every row's views are unchanged.
- An equal count of missing populations does not prove the missing positions or the known values are unchanged.
- Equal counts of missing dates and years do not prove they occur in the same rows.
- A raw minimum year of 1970 does not establish that every raw value stayed unchanged.

Add short, direct equality and missing-mask assertions for the fields affected by each function. Check that the names are unchanged, all original columns and row identifiers remain, numeric source values are preserved except for the explicitly invalid date components, and every derived ratio is missing where an input or valid denominator is unavailable. Use separate small cells if needed. Keep each claim limited to the checks actually performed.

Split cell 213 into CSV export, rereading, and a short verification cell. A CSV stores values and text, not pandas' nullable dtypes, so a reread showing a year as a float does not mean the exported value changed. Validate the values, missingness and date text separately.

## Step A: business definitions and visual coverage

### KPI definitions to tighten

| Existing definition | Required clarification |
|---|---|
| Total subscribers | A sum of channel subscriber counts, not unique people or unduplicated audience reach. |
| Average yearly earnings | The current formula uses the upper estimate. Call it mean upper annual earnings estimate; retain recorded zeros unless another policy is approved. |
| Views per upload by category | Choose the mean of valid channel ratios or a ratio of sums. The original wording asks for the former; also show contributing-channel count. |
| Ratio missing-input rule | A zero or missing denominator leaves the ratio missing; a missing numerator also leaves it missing. A genuine zero numerator with a positive denominator may correctly produce zero. |
| Earnings per 1,000 views | An estimate-derived ratio, not observed RPM. Comparable time windows are not established. Consider replacing it with annual estimate range width. |
| Earnings missingness | All-zero estimates are observable; unreported earnings are not established. |
| Channel age | `2023 - created_year` is an approximate calendar-year age, not exact elapsed age on a known snapshot date. |
| Recent-view or subscriber totals | Sum available observations, state coverage, and leave a completely unobserved group missing rather than presenting a zero. |
| Population by country | Use one consistent population value per country; never add the repeated country population once for every channel. |

The aggregation choice is substantial. Across the whole file, the mean of the 952 valid channel views-per-upload ratios is 433,434,990.01. The ratio of total views to total uploads over those same eligible channels is 1,167,060.09. Neither should be silently substituted for the other; they answer different questions and weight channels differently.

An observed warning for the earnings-per-1,000-views proposal is that the middle half of available ratios is approximately 3.9991–4.0007, with a median of 4. This concentration suggests the fields may reflect an estimation rule. It does not establish the source algorithm, the currency, or real monetisation performance.

The category Travel & Events has one channel and no observed last-30-day subscriber value. This is a concrete case where a future grouped sum must not turn complete missingness into zero. Pandas supports `sum(min_count=1)` for this purpose; pair observed totals with coverage counts.

### Planned visuals that do not answer their assigned questions

| Existing planned visual | Gap | Revision |
|---|---|---|
| V2: category subscribers and channel count | B03 asks for an average, which is absent. The two displayed measures also have very different units and scales. | Add an explicit average measure; use separate charts or a compact matrix with distinct columns. |
| V6: subscriber map | Does not rank countries by channel count for B08. Cannot display the missing-country population for B20. | Add a ranked country-count chart and a visible Unknown-country summary. Keep the map only if useful. |
| V1: top-ten subscriber bar | Does not count all damaged-name matches for B21. | Add a separate count/share card or summary for the full sample. Keep flagged channels in their true ranking. |
| V8 and V11: reported/not-reported earnings | Relies on an unproved zero interpretation. | Use recorded estimates and a clearly labelled all-zero condition. |
| V15: creation-year line | Can be mistaken for YouTube's historical channel-growth time series. | Use creation-cohort columns and show the unknown-year count. |

A map also omits the Andorra record because its coordinates are missing, even though its country name is known. Coordinate availability and country-name availability are not the same measure.

The existing count of 16 planned visuals is sufficient. Correct their coverage and measures; do not add visuals merely to increase that number.

### Requirement-to-cleaning table

Rewrite A.5 with ordinary requirement descriptions instead of B IDs, as requested. One row per requirement would make the relationships easier to check. Describe planned checks conditionally in Step A; reserve data-specific findings and chosen corrections for Steps B and C.

Correct the misleading links: uploads-versus-subscribers does not require views-per-upload; a views-conflict flag does not validate subscriber gains; population analysis requires one population per country; and a plan to remove zeros must not be justified by wanting to prevent an average from falling.

### Proposed requirements for approval

The following keeps the original 21 questions and axes as closely as possible. B13 is deliberately changed to a same-period estimate-range question, avoiding an unsupported interpretation of the earnings-per-view ratio.

#### Audience

- B01: Which ten channels have the largest recorded subscriber counts, and what is each count?
- B02: What is the total recorded subscriber count for each category, including Unknown?
- B03: What is the average subscriber count per channel in each category?

#### Content and classification

- B04: How many channels belong to each category, including Unknown?
- B05: What is the total recorded lifetime view count for each category?
- B06: What is the average of valid channel-level views-per-upload ratios in each category, and how many channels contribute?
- B07: Among channels with both labels present, how many have different recorded category and channel-type labels, and how does this count vary by category?

#### Geography

- B08: Which ten known countries contain the most listed channels, and how many channels have an Unknown country?
- B09: What is the total recorded subscriber count for each country, including Unknown?
- B10: How does the number of listed channels compare with population across countries with a known population value?

#### Earnings estimates

- B11: What is the average upper yearly earnings estimate for each category, using the recorded values and keeping zeros?
- B12: Which ten channels have the highest upper yearly earnings estimates?
- B13: What is the average difference between the upper and lower yearly earnings estimates in each category?
- B14: What percentage of channels have zero in all four earnings-estimate fields?

#### Activity and growth

- B15: Which ten channels have the largest recorded subscriber gains in the last 30 days, and how many channels have this value missing?
- B16: What is the total observed last-30-day view count for each category, how many values are missing, and how much of the observed total comes from flagged view conflicts?
- B17: How do subscribers vary with uploads across the listed channels in a scatter plot?

#### Channel age

- B18: How many listed channels were created in each valid year, and how many have an Unknown creation year?
- B19: How do subscribers vary with approximate channel age in 2023?

#### Data quality

- B20: How many channels have an Unknown country, and what subscriber total and share do they represent?
- B21: How many channel names match the stated suspicious-character rule, and what percentage of all channels is this?

This proposed list needs your approval because you explicitly requested approval of the requirements before revision. A different interpretation or exclusion of earnings zeros would require a separate, explicit decision.

## Step B: specific audit improvements

The raw-data audit is already substantial. These small additions resolve actual gaps:

| Check | Independent result or reason |
|---|---|
| Negative subscriber, view and upload counts, and negative earnings | None in the checked fields. Printing zero is still useful evidence. |
| Creation years after 2023 | None. |
| Complete date components that fail calendar parsing | None; the five raw missing dates correspond to missing components. Audit before using coercion. |
| Latitude outside -90 to 90 and longitude outside -180 to 180 | None. |
| Country and abbreviation mapping in both directions | No conflicting known mappings. This does not provide country information for the 122 missing-country rows. |
| Suspicious-character patterns in Title | 104 values match, compared with 99 in Youtuber. Preserve both columns. |
| Missing comparisons | 56 recent-view comparisons and 73 classification comparisons cannot be assessed. |
| Effects of anomalies on KPIs | Use the measured diagnostic table above. |

Do not invent a rule that all percentages must be at most 100. The maximum gross tertiary enrollment value is 113.1; a gross enrollment ratio counts students of all ages relative to a specified age-group population and can exceed 100. The meaning of a measure must determine its validity limits.

Use `value_counts(dropna=False)` where missing groups must be visible. Cells 70 and 115 currently omit five missing creation years. In the chart, simply adding that argument is insufficient because the next line casts its index to integer. Use a visible Unknown label in a display-only copy, or print and clearly annotate the missing count beside the known-year chart.

For cell 100, the existing result establishes no conflicting nonmissing statistics among known countries. It does not establish complete validity. If missingness is part of the uniqueness check, use `nunique(dropna=False)` and account separately for missing-country rows. The classification groupings in cells 91 and 182 already operate on rows with both labels present, which is a deliberate comparison subset rather than deletion from the source data.

The summary should label the 123 affected country rows as “at least one country field missing,” or separate 122 missing country names from 123 missing statistics. It should also mention the 56 missing recent-view values and the smaller missing rank fields if it claims to list every detected problem. Treat dtype selection as a storage improvement, not proof that 995 records contain incorrect numbers. Counts for different problems overlap and must not be added as a unique affected-row total.

## Step C: function-by-function review

| Function cells | Function | Assessment |
|---|---|---|
| 127–132 | clean_channel_names | Simple and preserves strings. Rename the flag to describe the matched pattern, verify names directly, and do not hide these records from rankings. |
| 134–139 | clean_created_year | Clearing the pre-2005 date is defensible. Cite YouTube's 2005 origin, avoid claiming a known corruption mechanism, and show age effects in Step B. |
| 141–146 | add_created_at | Exact construction from available components is appropriate. Audit parse failures first and compare missing masks, not only counts. |
| 148–153 | add_channel_age | Correct calendar-year subtraction; call it approximate age in 2023. |
| 155–160 | add_views_per_upload | Final values satisfy the rule: all 43 zero denominators yield missing and valid zero numerators can yield zero. Prefer calculating only with valid inputs; explicitly mention missing denominators. |
| 162–167 | flag_views_conflict | Retains values and reproduces seven matches. Define the condition as a comparison flag, quantify its effect, and keep unassessed rows distinct. |
| 169–174 | clean_earnings | Numeric preservation is correct. The name and planned KPI exclusions require revision and the requested approval. |
| 176–183 | mapping plus flag_type_disagreement | No numeric category encoding occurs, but equivalence is assumed. Prefer literal differences or document the analytical assumption without calling differences errors. |
| 185–190 | clean_text_labels | Allowed visible labels, with correct counts. Verify original nonmissing labels and numeric values directly if making broad preservation claims. |
| 192–197 | fix_whole_numbers | Nullable integer conversion is supported by the no-fractional-values audit. It is a type choice; the earlier functions do not inherently require floating-point years or views. |

Every function is under the 12-line limit, takes a dataframe, makes a copy, and returns a new dataframe. Definition, application and verification are separated. A problem whose true value is unknown does not need a fabricated cleaning operation: retaining it with a factual flag and an explanation is a valid outcome.

## Observations and notebook voice

The notebook already uses plain student English and avoids the vocabulary you prohibited. The important writing changes are about evidence and brevity.

The 18 interpretation cells that exceed four sentences are 20, 23, 32, 35, 44, 47, 65, 68, 77, 80, 83, 86, 89, 104, 110, 125, 197 and 206. Many combine an observation with a repeated subsection conclusion. Shorten them rather than adding more repetitive cells. Cells 101 and 214 should also use first-person wording.

| Cells | Observation to correct |
|---|---|
| 20, 44, 191 | Missing values are a possible reason for float storage, not the explanation for every float column: lifetime views has no missing values. |
| 41 | Different ranks, names and counts do not prove distinct real-world channel identities. There are no exact duplicate rows; repeated titles remain ambiguous without channel IDs. |
| 48–53 | `[A-Za-z0-9]` detects ASCII letters and digits, not every writing system. A flag match does not prove that the entire name is unreadable or that every accent is corrupted. |
| 56, 65 | No leading/trailing spaces or case-only collisions were found. That does not rule out every spelling variant. Distinguish 18/14/49 known values from 19/15/50 values including missing. |
| 71, 133 | 1970-01-01 is associated with the Unix epoch, not a universal default date for computers. Its cause here is unproved; the pre-platform date rule is enough. |
| 84–86 | Recent views above lifetime views are suspicious if the definitions and snapshots are comparable. Preserve both fields without claiming the audit identified which value is wrong. |
| 98 | Rounding may explain some annual/monthly differences, not every displayed case. Correct the 13-versus-9 threshold issue first. |
| 101, 104 | Limited within-file consistency checks do not prove the country statistics or earnings are fully valid. |
| 113 | A chart cannot prove that zero earnings are unavailable or that every distant point is correct. Exact zeros and tiny positives are visually compressed together. |
| 116 | The bar chart uses categorical spacing: 1970 is adjacent to 2005. The date is invalid because it predates the platform, not because of a proportional visual gap. |
| 168 | The zero-earnings group has 79 rows, but five have zero lifetime views. Do not say all 79 have billions of views. |
| 177 | Several dictionary pairs are not in the displayed table claimed as their source. |
| 183 | The 290 flags are differences under the proposed mapping, not established classification errors. |
| 193 | The earlier functions do not require decimal versions of the date or views fields. |
| 197, 209, 211 | State exactly what the checks confirm; do not claim they prove that every value is unchanged. The invalid date was intentionally changed. |
| 206 | The channel remains; its invalid date became missing. Do not write that the channel is gone. |

Two example observations, based on actual outputs:

> I noticed that 79 channels have zero in all four earnings columns, and five of them also have zero lifetime views. I cannot tell whether the earnings zeros mean no earnings or unavailable information. I decided to keep the recorded values and describe the flag only as all four earnings being zero.

> I kept all 995 channels. The invalid 1970 date became missing, so six channels now have no usable creation date. The country statistics and recorded earnings values remain unchanged.

## Do more visuals need to be added?

Four quality-oriented figures already satisfy “a few simple charts.” The priority is to improve their meaning and visibility of missing data.

| Cell | Current figure | Recommendation |
|---|---|---|
| 106 | Subscriber histogram | Keep. Raw extreme values remain visible. Millions are display units, not normalization. |
| 109 | Missing-values bars | Keep. Cite the same-row check from cell 31 when discussing jointly missing fields. |
| 112 | Lifetime views versus upper annual earnings estimate | Replace with a plot tied directly to a measured quality issue, such as lifetime versus recent views, with the seven comparison flags identified. Do not use the current plot as proof of unavailable earnings. |
| 115 | Creation-year bars | Keep the impossible year visible in the raw audit and show the five unknown years. Correct the categorical-spacing observation. |

If the earnings scatter is retained, describe it as a descriptive cross-period plot, distinguish exact zeros, and keep uncertainty. A monthly-estimate versus recent-view plot is closer in period, but comparable measurement windows still must not be claimed without source evidence.

No correlation matrix, heatmap, log scale, clipping, normalization or outlier deletion is needed.

## Recommended cell order

Keep the current major structure:

1. First-cell project specification, with expectations only.
2. Step A: context, approved requirements, exact KPI table, planned visual table and plain requirement-to-cleaning table. Separate A.1–A.5 into their own Markdown cells for one purpose per cell.
3. Step B: raw file loading and investigation, missingness, duplicates, types, text, suspicious values, consistency, distributions and one final quality summary. Add the short KPI-effect investigations beside the relevant issues. Follow each investigation with its own 2–4-sentence interpretation.
4. Step C: one problem at a time; definition, application and verification in separate code cells. Only apply evidence-based decisions and any policy you approve.
5. Step D: before/after, concise assertions, CSV writing, separate reread verification.
6. A 6–8-line conclusion.

No Step E, handoff section, data dictionary or extra KPI-preview section is necessary. No new cleaning functions should be invented merely to increase the function count.

### Example of a shorter conclusion after the approved revision

I inspected 995 channel records and kept every row and original column.  
I kept the 99 channel names matching the stated suspicious-character rule without guessing their real spelling.  
I replaced missing text labels with Unknown and kept missing numeric values missing.  
I made the impossible 1970 creation date missing, leaving six channels without a usable creation date.  
I left views per upload missing for the 43 channels with zero uploads and kept suspicious source values with factual flags.  
I kept recorded earnings zeros because their meaning is not explained, and the figures remain estimates.  
The results describe the listed top channels, and missing values and unverified source fields still limit comparisons.

## Limits of this review and final submission

The notebook and guide can be assessed directly. No Power BI file, dashboard screenshots or submission archive were attached, so this report does not establish whether those separate deliverables are complete. The specification requires the executed notebook, raw data or the permitted source link, cleaned data, the `.pbix`, and a PDF export or high-resolution screenshots of each dashboard page in the prescribed ZIP.

The lack of a rejected-row CSV is appropriate here. A row with a missing field, an unreadable name or a retained suspicious value is not automatically an unusable channel record.

## Sources

- Uploaded notebook: `YouTube_Business_Intelligence.ipynb`; all cell references in this report refer to that unchanged file.
- Uploaded specification: `Project_Specifications_BI_clean.pdf`; catalog on page 1, required work and submission details on page 2, rubric on page 3.
- [Kaggle dataset](https://www.kaggle.com/datasets/nelgiriyewithana/global-youtube-statistics-2023), directly downloaded for reproduction. Its dataset metadata labels the license “Other (specified in description)” and does not establish a named license or currency for this review. Do not use a Kaggle notebook's software license as the dataset license.
- [YouTube's account of its 2005 registration](https://blog.youtube/news-and-events/youtube-at-15-my-personal-journey/), supporting the pre-2005 date check.
- [pandas Series.sum documentation](https://pandas.pydata.org/docs/reference/api/pandas.Series.sum.html), including all-missing sums and `min_count`.
- [pandas Series.value_counts documentation](https://pandas.pydata.org/docs/reference/api/pandas.Series.value_counts.html), including missing-value inclusion.
- [UNESCO definition of gross tertiary enrollment ratio](https://databrowser.uis.unesco.org/resources/glossary/3184), explaining its numerator and age-group denominator.

## Cell-by-cell review

The table below covers every cell. “Pass” means the cell is suitable for its immediate purpose; it does not certify that every connected business decision is correct. “Improve” identifies a narrower interpretation, a stronger check or a clearer presentation. “Needs revision” identifies a direct rule issue, incorrect claim, numerical problem or material analytical assumption. All 80 code cells completed in the fresh run.

| Cell | Type | Code lines | Execution | Assessment | Review |
|---:|---|---:|---:|---|---|
| 1 | markdown | — | — | Improve | Contains the requested title, context, problem, objectives, expected dataset description, Kaggle URL and tools; does not invent inspected dimensions or a license. Subtitle skips from H1 to H3; use a plain subtitle or H2 for strict heading hierarchy. |
| 2 | markdown | — | — | Needs revision | 21 numbered requirements, 11 KPIs and 16 planned visuals meet counts. No recorded approval of requirements. KPI definitions and visual coverage have gaps; the requirement-to-cleaning table uses B IDs despite the requested plain wording and preselects treatments for zeros and 1970 before investigation. Split A.1–A.5 into separate Markdown cells. Revise B13 to annual estimate-range width if approved; make category aggregations, observed-data coverage and default zero treatment explicit. |
| 3 | markdown | — | — | Pass | Introduces Step B and explains pandas before its first use. |
| 4 | code | 1 | 1 | Pass | First code cell imports only pandas; no output is expected. |
| 5 | markdown | — | — | Pass | Accurately explains why the import has no output; this is not an investigation requiring a numerical interpretation. |
| 6 | markdown | — | — | Pass | Explains the UTF-8 loading test without changing raw data. |
| 7 | code | 6 | 2 | Pass | Catches and displays a decoding error, so the expected failed UTF-8 test does not halt execution. |
| 8 | markdown | — | — | Improve | Saved output proves UTF-8 decoding failed. Trying cp1252 is justified as a test; successful decoding alone does not prove the source encoding or repair name corruption. |
| 9 | markdown | — | — | Pass | States that df_raw will be preserved. |
| 10 | code | 2 | 3 | Pass | Loads with cp1252 and displays the observed shape (995, 28). |
| 11 | markdown | — | — | Pass | Four sentences match the saved dimensions; the PDF catalog includes this dataset, so its 995 rows do not violate the outside-catalog minimum. |
| 12 | markdown | — | — | Pass | Introduces inspection of column names. |
| 13 | code | 1 | 4 | Pass | Prints all 28 source column names. |
| 14 | markdown | — | — | Pass | Four sentences accurately describe the names; retaining all columns is consistent with the BI rules. |
| 15 | markdown | — | — | Pass | Explains why the first three rows are transposed. |
| 16 | code | 1 | 5 | Pass | Displays all 28 fields for the first three rows; useful raw evidence. |
| 17 | markdown | — | — | Pass | Four sentences match the displayed zero views and category/type difference without changing them. |
| 18 | markdown | — | — | Pass | Introduces the data-type check. |
| 19 | code | 1 | 6 | Pass | Prints data types for all source columns. |
| 20 | markdown | — | — | Needs revision | Seven sentences exceed the 2-4 sentence interpretation rule. Floats do not prove missingness caused the dtype: video views has no missing values. Retain the distinction between a storage type and a data error. |
| 21 | markdown | — | — | Pass | Introduces missing-value and placeholder audit and states the no-imputation rule. |
| 22 | code | 4 | 7 | Pass | Prints missing counts and percentages for all 18 affected columns. |
| 23 | markdown | — | — | Needs revision | Counts and percentages match output, but the interpretation is five sentences. The decision to preserve missing numbers is sound. |
| 24 | markdown | — | — | Pass | Explains the exact-text read used to investigate source placeholders. |
| 25 | code | 3 | 8 | Pass | Separately reads text without default NA conversion and prints literal nan counts; df_raw stays unchanged. |
| 26 | markdown | — | — | Pass | Four sentences correctly connect 17 literal-nan columns with the one other missing-field encoding. |
| 27 | markdown | — | — | Pass | Introduces an explicit list of other placeholders. |
| 28 | code | 5 | 9 | Pass | Prints one truly empty video_views_rank field and zero matches for the tested alternative placeholders. |
| 29 | markdown | — | — | Improve | The four-sentence interpretation matches the tested tokens. Say no other tested placeholders were found, rather than proving no other possible placeholder exists. |
| 30 | markdown | — | — | Pass | Introduces checking whether country missingness occurs in the same rows. |
| 31 | code | 7 | 10 | Pass | Quantifies 122 fully missing country blocks, 123 with any missingness, and shows the Andorra exception. |
| 32 | markdown | — | — | Needs revision | Numbers match output, but five sentences exceed the limit. Distinguish 122 missing country names from 123 missing country-statistics rows. |
| 33 | markdown | — | — | Pass | Introduces date-part and 30-day missingness patterns. |
| 34 | code | 5 | 11 | Pass | Prints five fully missing dates and forty rows with both 30-day columns missing. |
| 35 | markdown | — | — | Needs revision | Six sentences across the observation and subsection conclusion exceed the limit; the printed missingness counts are interpreted correctly. |
| 36 | markdown | — | — | Pass | Introduces full-row and candidate-identifier duplicate checks. |
| 37 | code | 4 | 12 | Pass | Prints no full-row, name or rank duplicates and three repeated Title entries. |
| 38 | markdown | — | — | Pass | Three sentences correctly motivate inspecting the repeated titles. |
| 39 | markdown | — | — | Pass | Introduces displaying all records sharing a title. |
| 40 | code | 1 | 13 | Pass | Displays all six rows involved in the three duplicated titles. |
| 41 | markdown | — | — | Needs revision | Keeping all six rows is correct, but different subscriber totals and ranks do not prove distinct real-world channels. Say no exact duplicates were found and identity cannot be settled without a stable channel ID. |
| 42 | markdown | — | — | Pass | Introduces checking fractional values before nullable-integer conversion. |
| 43 | code | 4 | 14 | Pass | Quantifies fractional-value counts for all 18 float columns without modifying them. |
| 44 | markdown | — | — | Needs revision | Five sentences exceed the limit. The ten whole-number float columns are identified correctly, but missingness does not explain every float column: total video views has no missing values. |
| 45 | markdown | — | — | Pass | Introduces the month-token check. |
| 46 | code | 1 | 15 | Pass | Uses value_counts(dropna=False), retaining the five missing months. |
| 47 | markdown | — | — | Needs revision | Month values and the ten whole-number float columns agree with outputs, but five sentences exceed the interpretation limit. |
| 48 | markdown | — | — | Needs revision | The intended corruption audit is valid, but [A-Za-z0-9] tests ASCII letters/digits, not all languages. Do not equate non-ASCII names with unreadability. |
| 49 | code | 5 | 16 | Improve | Prints 99 names matching the pattern and 16 without ASCII letters or digits. The pattern is evidence of suspicious strings, not proof that each name is entirely unreadable. |
| 50 | markdown | — | — | Needs revision | The two counts match output, but no ASCII letters/digits does not prove complete unreadability or establish how corruption occurred. Keep original names and describe the detection rule accurately. |
| 51 | markdown | — | — | Pass | Introduces testing the pattern coverage among non-ASCII names. |
| 52 | code | 4 | 17 | Pass | Prints 99 non-ASCII names and zero additional names outside the chosen pattern; does not modify names. |
| 53 | markdown | — | — | Needs revision | Zero non-ASCII names outside the pattern does not prove there are no legitimate accents within the flagged names. Narrow the claim to coverage of this pattern in this file. |
| 54 | markdown | — | — | Pass | Introduces leading/trailing whitespace and case-variant checks. |
| 55 | code | 6 | 18 | Pass | Counts whitespace and case-only distinct-value differences, explicitly retaining missing values in nunique. The output is 19 category, 15 channel-type and 50 country values including the missing bucket. |
| 56 | markdown | — | — | Needs revision | The output rules out leading/trailing whitespace and case-only collisions, not all spelling variants. Counts of 18 categories, 14 types and 49 countries are supported. Write 18 known categories plus missing, 14 known types plus missing, and 49 known countries plus missing; the missing-inclusive figures printed in cell 55 are 19, 15 and 50. |
| 57 | markdown | — | — | Pass | Introduces the full category count. |
| 58 | code | 1 | 19 | Pass | Displays all categories and includes the 46 missing categories. |
| 59 | markdown | — | — | Pass | Four sentences accurately identify category sizes and retain small categories. |
| 60 | markdown | — | — | Pass | Introduces the channel-type count. |
| 61 | code | 1 | 20 | Pass | Displays all channel types and includes the 30 missing values. |
| 62 | markdown | — | — | Pass | Three sentences accurately describe 14 known types and label differences. |
| 63 | markdown | — | — | Pass | Explicitly states that the next table is limited to the twelve most frequent countries. |
| 64 | code | 1 | 21 | Pass | Includes missing countries in the top-twelve frequency output. |
| 65 | markdown | — | — | Needs revision | Five sentences exceed the limit. Top-twelve country names support only a limited spelling review; the claim of no spelling variants is too broad. |
| 66 | markdown | — | — | Pass | Introduces numeric distributions and separates suspicious values from proven errors. |
| 67 | code | 3 | 22 | Pass | Displays raw descriptive statistics; rounding is presentation only and does not transform source values. |
| 68 | markdown | — | — | Needs revision | The saved range and average match, and retaining large channels is correct; five sentences exceed the limit. |
| 69 | markdown | — | — | Improve | The 2005 platform start supports the date-domain rule, but cite a primary source instead of leaving this external factual premise unsupported. |
| 70 | code | 2 | 23 | Needs revision | The earliest-year count uses value_counts() without dropna=False, omitting five missing years. The displayed 1970-01-01 row is genuine evidence of an impossible pre-platform date. |
| 71 | markdown | — | — | Needs revision | Four sentences match the date evidence, but 1970-01-01 is the Unix epoch, not a universal default date; its exact origin here is unproven. |
| 72 | markdown | — | — | Pass | Introduces zero counts without making a meaning assumption. |
| 73 | code | 4 | 24 | Pass | Prints zero counts for views, uploads and all four earnings fields. |
| 74 | markdown | — | — | Pass | Four sentences correctly distinguish observed zeros from their unresolved meaning. |
| 75 | markdown | — | — | Needs revision | The claim that many lifetime views should imply present estimated earnings is unsupported; monetisation and measurement windows may differ. |
| 76 | code | 7 | 25 | Pass | Prints 79 all-zero-earnings rows, 74 with positive lifetime views, and descriptive statistics for those rows; dividing for billions is display units, not normalization. Additional period-aligned evidence: 56 of these 79 records have missing recent views, and 23 have reported positive recent views. Include the 8.6245% hypothetical mean-estimate effect in the raw audit. |
| 77 | markdown | — | — | Needs revision | Five sentences exceed the limit. Preserve the 79/74 evidence but avoid treating lifetime views as proof of unreported earnings; an unapproved interpretation is not established by these counts. |
| 78 | markdown | — | — | Pass | Introduces a precisely defined small-positive-earnings group. |
| 79 | code | 3 | 26 | Pass | Quantifies forty upper yearly earnings between zero and one, and displays eight examples. Additional raw-data check: all 40 selected records have only 1–20 recent views. Investigate that field before interpreting tiny estimates from lifetime views. |
| 80 | markdown | — | — | Needs revision | Five sentences exceed the limit; small estimates are correctly retained, but lifetime views alone do not make a recent/yearly estimate impossible. |
| 81 | markdown | — | — | Pass | Introduces investigation of zero uploads and views. |
| 82 | code | 2 | 27 | Pass | Shows 38 positive-view rows with zero uploads and all eight zero-view rows. |
| 83 | markdown | — | — | Needs revision | Six sentences exceed the limit. Retaining all channels and leaving zero-denominator ratios missing is correct; the platform-owned-channel explanation is explicitly only an impression. |
| 84 | markdown | — | — | Improve | Qualify the proposed relation: recent views should not exceed lifetime views only when both fields have compatible definitions and snapshot dates. |
| 85 | code | 3 | 28 | Pass | Prints all seven records with recent views above lifetime views, with no correction. The seven flagged records contribute 15,786,789,029 observed recent views, or 9.5737% of the observed total; this effect should be measured before the cleaning functions. |
| 86 | markdown | — | — | Needs revision | Five sentences exceed the limit. The counts and Happy Lives example match, but declaring one field wrong overstates what mismatched snapshots/definitions allow. Keep the flag and quantify its KPI effect. |
| 87 | markdown | — | — | Improve | Category and channel_type are different classification fields; similar names do not establish that they are the same taxonomy. |
| 88 | code | 6 | 29 | Pass | Prints 922 rows with both labels, 427 exact matches, 495 differences and 43 missing categories with a type present. There are also 73 rows where the two-label comparison is unavailable. Keep this count visible instead of conflating it with agreement. |
| 89 | markdown | — | — | Needs revision | Five sentences exceed the limit. Counts match, and refusing an unverified cross-column replacement is appropriate. |
| 90 | markdown | — | — | Pass | Introduces the most frequent category/type pairs. |
| 91 | code | 3 | 30 | Pass | Groups only rows already known to have both labels, so default groupby missing-key exclusion loses no selected rows; shows the top twelve pairs. |
| 92 | markdown | — | — | Needs revision | Observed label pairs do not prove an authoritative equivalence map or genuine errors between distinct taxonomies. Describe matches as an analytical assumption and differences as differences. |
| 93 | markdown | — | — | Improve | Lower <= upper is a firm consistency rule; annual approximately 12 times monthly is only a comparison assumption, not an exact identity. |
| 94 | code | 5 | 31 | Needs revision | Computes the annual/monthly ratio before masking zero denominators, leaving 10 infinities in the persistent ratio series (fresh rerun confirmed). Build the ratio only where the denominator is positive; the displayed valid-row statistics themselves match the interpretation. The final views-per-upload export is safe; this defect concerns the separate annual/monthly diagnostic Series. |
| 95 | markdown | — | — | Pass | Three sentences accurately report the two zero violation counts and valid-ratio median/mean/range. |
| 96 | markdown | — | — | Improve | State that 10 and 14 are descriptive investigation thresholds, not established data-validity limits. |
| 97 | code | 3 | 32 | Needs revision | Saved count is 13, but the fresh audit found four mathematically exact ratios of 14 admitted by floating-point representation. The mathematical strict outside-10-to-14 count is 9. Use a declared comparison precision and show both source values and the ratio for all selected rows. A valid-denominator cross-product test gives 9 strict cases for this dataset. The false boundary cases have monthly 0.01 and yearly 0.14; no earnings value needs to change. |
| 98 | markdown | — | — | Needs revision | Rounding might explain some ratios, but the output shows SCTV at monthly 1.00/yearly 16.00, which is not explained by two-decimal rounding of a strict 12x relation. Do not declare all thirteen consistent without testing the hypothesis. |
| 99 | markdown | — | — | Pass | Introduces within-country consistency and urban-versus-total-population checks. |
| 100 | code | 5 | 33 | Needs revision | groupby omits missing Country groups, and nunique() omits missing statistic values. Use nunique(dropna=False) for the intended missing-visible check and account for the 122 unnamed-country rows separately. Additional audit checks find no coordinate-range violations and no conflicting known country–abbreviation mappings. These can be printed as short, separate checks. |
| 101 | markdown | — | — | Needs revision | Observation is three sentences but not first person. Zero conflicting nonmissing values supports only that test; it does not prove all country statistics valid or that missingness is their only problem. |
| 102 | markdown | — | — | Pass | Introduces inspection of the rank ranges. |
| 103 | code | 3 | 34 | Pass | Prints maxima and counts above the file size for all four rank fields. |
| 104 | markdown | — | — | Needs revision | Seven sentences exceed the limit. Keeping external rank fields is correct, but the section conclusion overstates earnings/country consistency and calls classification differences real disagreements without proof. |
| 105 | markdown | — | — | Pass | Explains why matplotlib is first imported in the next code cell. |
| 106 | code | 8 | 35 | Pass | First matplotlib import is at first use; linear histogram is legible, labels millions clearly, and prints skewness 5.51. Display-unit conversion does not alter subscribers. |
| 107 | markdown | — | — | Improve | Four sentences fit the format and describe the histogram. Say large counts are plausible for the selected top-channel sample rather than proving all large records are real. |
| 108 | markdown | — | — | Pass | Introduces a chart built from previously printed missing counts. |
| 109 | code | 5 | 36 | Pass | Saved horizontal bar chart is readable and includes all 18 columns with missing values. |
| 110 | markdown | — | — | Needs revision | Five sentences exceed the limit. Similar bar heights alone cannot prove same-row missingness; that interpretation is supported by cell 31 and should refer to it explicitly. |
| 111 | markdown | — | — | Improve | The chosen scatter compares lifetime views with a yearly upper estimate; a comparable-window scatter would better diagnose the earnings fields. |
| 112 | code | 5 | 37 | Improve | Saved scatter is legible with explicit display units, but aggregates unlike time windows. Color all-zero earnings distinctly if retaining it, and avoid inferring unavailable earnings from the picture. |
| 113 | markdown | — | — | Needs revision | Four sentences fit, but the plot cannot distinguish exact zero from tiny positive values at this scale or prove earnings unavailable. A high yearly-estimate outlier near 30 billion lifetime views also undermines the claim that distant dots simply have very high views. |
| 114 | markdown | — | — | Pass | Introduces the creation-year distribution chart. |
| 115 | code | 7 | 38 | Needs revision | value_counts() omits five missing years; changing its index to int also prevents simply adding dropna=False. Keep a visible Unknown bar or state and display missing dates separately; the current chart has no missing category. |
| 116 | markdown | — | — | Needs revision | The saved bar chart uses categorical spacing: 1970 and 2005 are adjacent, so the claim that 1970 is far from 2005 is not visually true. Use the platform-start rule for invalidity. 2006 has 91 rows and 2014 is the visible maximum; the recent-channel explanation is properly marked unproven. |
| 117 | markdown | — | — | Pass | Introduces a concise pre-cleaning summary built from observed numbers. |
| 118 | code | 6 | 39 | Pass | Defines the fourteen problem descriptions in a small code cell. |
| 119 | markdown | — | — | Pass | Explains that the list construction intentionally has no output. |
| 120 | code | 5 | 40 | Improve | The country summary label Country and 7 other columns is too broad for 123 rows: only 122 have all eight absent, while one lacks six statistics. |
| 121 | markdown | — | — | Pass | Explains alignment of the summary lists. |
| 122 | code | 5 | 41 | Pass | Uses existing measured masks/counts rather than inventing summary numbers. |
| 123 | markdown | — | — | Improve | The datatype issue is at column level; saying all 995 rows are affected is acceptable as storage scope but must not imply all 995 contain wrong numeric values. |
| 124 | code | 2 | 42 | Improve | Summary is generated before the first cleaning function, but label the country row Any missing country field, and distinguish suspicious records/dtype choices from proven errors. Some raw missing metrics are absent from the summary. Include missing recent views (56) and any omitted rank missingness if calling the summary exhaustive. Problem counts overlap; do not add them as a unique affected-record total. |
| 125 | markdown | — | — | Needs revision | Six sentences exceed the limit. Claims 337/495/123 are the largest rows but the table also has 995 datatype-affected rows; describe substantive value issues separately from dtype. |
| 126 | markdown | — | — | Pass | Step C follows the completed raw audit and describes separate function, application, and verification cells. Keeping names unchanged is correct. |
| 127 | code | 5 | 43 | Improve | Simple copied-dataframe function meets style; name_unreadable overstates a pattern match. A name_corruption_flag label is more accurate; keep original strings. |
| 128 | markdown | — | — | Pass | Accurately explains the function and lack of output; no unnecessary requirement that a definition print results. |
| 129 | code | 1 | 44 | Pass | Applies the function in its own cell to create df_clean; df_raw is not modified. |
| 130 | markdown | — | — | Pass | Explains the new working copy and the next verification. |
| 131 | code | 3 | 45 | Improve | Checks the flagged count and examples. Add direct name equality if claiming all original names are unchanged; count agreement alone is not that proof. |
| 132 | markdown | — | — | Needs revision | Saved count matches 99. Hiding corrupted names in a top ten would hide genuine channels and alter the business ranking; retain their original names and rank/identifier for display. |
| 133 | markdown | — | — | Improve | Pre-2005 dates are invalid for YouTube; retain that justification, avoid asserting the mechanism of 1970-01-01, and measure its effect on age/year KPIs. Measured approximate-age impact: maximum 53 to 18; mean 10.3697 over 990 known years to 10.3266 over 989 usable years. The channel remains. |
| 134 | code | 6 | 46 | Pass | Function works on a copy and invalidates all parts of the one impossible pre-2005 date without inventing a replacement. |
| 135 | markdown | — | — | Pass | Explains the exact correction; original components remain available in df_raw. |
| 136 | code | 1 | 47 | Pass | Applies date correction in its own cell. |
| 137 | markdown | — | — | Pass | Introduces the separate verification. |
| 138 | code | 3 | 48 | Pass | Prints the new minimum year, six missing years, and the corrected YouTube row. |
| 139 | markdown | — | — | Improve | Numbers match. Do not conclude all dates are correct merely because the earliest year was fixed; calendar validity and future-date checks are separate. |
| 140 | markdown | — | — | Pass | Explains the exact reconstruction of a date from its three existing parts. |
| 141 | code | 8 | 49 | Improve | Simple function creates a date on a copy, but errors=coerce can silently hide other invalid dates; the audit should first count parse failures with complete source components. |
| 142 | markdown | — | — | Pass | Accurately describes date assembly and correction order; absence of components becomes an unavailable datetime. |
| 143 | code | 1 | 50 | Pass | Applies date construction in its own cell. |
| 144 | markdown | — | — | Pass | Introduces the separate date check. |
| 145 | code | 3 | 51 | Pass | Prints datetime type, six missing dates, and correct reconstructed examples. |
| 146 | markdown | — | — | Improve | Four sentences fit. Equal counts of missing dates and missing years do not prove the exact same row mask; compare masks before claiming the same six channels. |
| 147 | markdown | — | — | Improve | 2023 minus year is a year-based age approximation, not exact elapsed age; name the KPI accordingly because the snapshot day is not established. |
| 148 | code | 6 | 52 | Pass | Simple copied-dataframe function computes year-based age and preserves missing years. |
| 149 | markdown | — | — | Pass | Accurately explains arithmetic missingness propagation. |
| 150 | code | 1 | 53 | Pass | Applies age derivation in its own cell. |
| 151 | markdown | — | — | Pass | Introduces the separate age check. |
| 152 | code | 2 | 54 | Pass | Prints 989 known ages, mean 10.3 and range 1-18, plus examples. |
| 153 | markdown | — | — | Improve | Four sentences match the saved output; describe T-Series as 17 by calendar-year subtraction, not necessarily exactly 17 elapsed years. |
| 154 | markdown | — | — | Improve | Explains denominator-zero handling correctly; B17 is uploads versus subscribers and does not actually require views per upload. Add missing-denominator wording. |
| 155 | code | 6 | 55 | Pass | Leaves final views_per_upload missing for zero uploads and naturally propagates missing denominators; works on a copy. Computing only eligible rows would avoid temporary infinities. |
| 156 | markdown | — | — | Improve | 0 divided by 0 yields missing, while positive/0 yields infinity. Revise the blanket division-by-zero explanation; the final missing-ratio rule is correct. |
| 157 | code | 1 | 56 | Pass | Applies the ratio function in its own cell. |
| 158 | markdown | — | — | Pass | Introduces verification of the 43 zero-upload rows. |
| 159 | code | 4 | 57 | Pass | Confirms all 43 ratios are missing and displays valid divisions, including legitimate 0/1=0. |
| 160 | markdown | — | — | Pass | Four sentences match the outputs and correctly distinguish genuine zero ratios from denominator-zero replacements. |
| 161 | markdown | — | — | Improve | Keeps both values and proposes a flag, which is appropriate; avoid saying one source value must be wrong without shared timestamp definitions. |
| 162 | code | 5 | 58 | Pass | Simple copied-dataframe Boolean observation; no views are changed. The raw dataset has 56 unavailable recent-view comparisons. Prefer a nullable result or explicit comparison-available field. |
| 163 | markdown | — | — | Improve | False for unavailable 30-day data means no detected conflict, not a confirmed valid comparison. State that the comparison is unassessed for missing data; no numeric missing data is filled by this flag. |
| 164 | code | 1 | 59 | Pass | Applies the flag in its own cell. |
| 165 | markdown | — | — | Pass | Introduces the separate check. |
| 166 | code | 3 | 60 | Pass | Confirms seven flags, matching the audit, with three examples. |
| 167 | markdown | — | — | Pass | Three sentences accurately interpret the flag count and displayed examples. |
| 168 | markdown | — | — | Needs revision | Says all 79 have billions of views, but cell 76 shows five have zero views. The missing-earnings interpretation and proposed exclusion need the requested two-sentence decision plus user approval; preserving numeric zeros alone does not validate the meaning. |
| 169 | code | 7 | 61 | Needs revision | Code measures exactly four zero earnings values, but names the result earnings_not_reported without evidence or approval. Use a neutral all_earnings_zero flag pending approval. |
| 170 | markdown | — | — | Needs revision | Function description correctly says values are retained but carries the unsupported earnings_not_reported semantics. |
| 171 | code | 1 | 62 | Needs revision | Applies the unsupported semantic earnings flag before the requested approval; neutral observation-only flag is acceptable. |
| 172 | markdown | — | — | Pass | Introduces numeric preservation and count checks. |
| 173 | code | 3 | 63 | Pass | Confirms 79 flagged rows and unchanged earnings values for this dataset, whose earnings columns have no missing values. |
| 174 | markdown | — | — | Needs revision | Numeric preservation is demonstrated, but excluding flagged rows from Power BI earnings averages is an analytical decision that changes KPIs and still needs evidence and approval. |
| 175 | markdown | — | — | Needs revision | Similar words are not proof of equivalent taxonomies. The proposed equivalence list needs an explicit assumption/source; do not call all remaining differences errors. |
| 176 | code | 4 | 64 | Needs revision | The dictionary is simple and does not numerically encode categories, but several mappings were not printed in B.7, and observed co-occurrence alone does not justify semantic equivalence. |
| 177 | markdown | — | — | Needs revision | Claims all pairs came from the B.7 table, but that top-twelve table does not show Movies/Film, Autos/Autos, Pets/Animals or Nonprofits/Nonprofit. Avoid unsupported provenance. |
| 178 | code | 7 | 65 | Improve | Function copies data and preserves both columns; it flags disagreement under the chosen mapping, not proven classification errors. Missing rows become False only as not flagged, not assessed agreement. The raw dataset has 73 unavailable two-label comparisons. If the semantic mapping is retained, the output is an assumed-rule difference, not a confirmed data error. |
| 179 | markdown | — | — | Improve | Accurately describes the code but should state False includes rows not compared because data was unavailable. |
| 180 | code | 1 | 66 | Improve | Application is structurally separate and is deliberately before Unknown labels; semantic mapping requires revision. |
| 181 | markdown | — | — | Pass | Correctly explains why comparison precedes replacing missing labels with Unknown. |
| 182 | code | 3 | 67 | Pass | Prints 290 mapped differences and top pairs; selected rows already have both original labels, so this groupby loses no selected missing groups. |
| 183 | markdown | — | — | Needs revision | Counts and top pairs match, but real disagreements is too strong for two taxonomies without an authoritative mapping. Preserve and describe observed differences. |
| 184 | markdown | — | — | Pass | States the allowed Unknown-label policy and preserves missing numeric statistics. |
| 185 | code | 7 | 68 | Pass | Simple copied-dataframe function labels only missing category, type, country and abbreviation; no banned fill method. |
| 186 | markdown | — | — | Pass | Accurately explains the four-column label treatment. |
| 187 | code | 1 | 69 | Pass | Applies the allowed missing-label treatment in its own cell. |
| 188 | markdown | — | — | Improve | Promises checking that numeric columns did not change, but the next cell checks only the number of missing Population values; either narrow the wording or strengthen checks. |
| 189 | code | 3 | 70 | Pass | Confirms Unknown counts 46/30/122/122 and no missing text labels; Population missing count remains 123. |
| 190 | markdown | — | — | Improve | Counts match, but unchanged Population missing count alone cannot prove all numeric values stayed unchanged. |
| 191 | markdown | — | — | Improve | Whole-number conversion is supported by B.4. Not every float column is a float because it has missing data; present this as dtype selection, not a value defect. |
| 192 | code | 9 | 71 | Pass | Simple copied-dataframe function converts ten original whole-number float columns plus derived age to nullable Int64, preserving missingness. |
| 193 | markdown | — | — | Needs revision | Earlier functions do not fundamentally require decimal years/views; date conversion itself uses Int64. Explain chosen order without claiming a technical necessity that does not exist. |
| 194 | code | 1 | 72 | Pass | Applies nullable-integer conversion in its own cell. |
| 195 | markdown | — | — | Improve | The next check does not demonstrate every value is unchanged; promise only what is actually verified or add row-level checks. |
| 196 | code | 3 | 73 | Improve | Shows four resulting dtypes, equal total views, and equal missing country-rank counts. Totals and missing counts are weaker than checking row-level values and missing masks. |
| 197 | markdown | — | — | Needs revision | Five sentences exceed the limit. The checks do not prove no values were lost/invented across all fields, and original numbers are still the same conflicts with intentional date-component nulling unless explicitly qualified. |
| 198 | markdown | — | — | Pass | Introduces Step D and a compact before/after table. |
| 199 | code | 3 | 74 | Pass | Builds the eleven comparison labels in a small code cell. |
| 200 | markdown | — | — | Pass | Explains why list construction has no output. |
| 201 | code | 5 | 75 | Pass | Builds before values from df_raw in a separate small cell. |
| 202 | markdown | — | — | Pass | Explains the before-values list without inventing unseen new statistics. |
| 203 | code | 5 | 76 | Pass | Builds the matching after values in a separate small cell. |
| 204 | markdown | — | — | Pass | Explains that the next cell will display the assembled table. |
| 205 | code | 2 | 77 | Improve | Outputs a correct 995/995 row and 28/35 column comparison. Add KPI-effect measurements and stronger problem/flag coverage; float-column counts alone are not a quality score. Missing-country rows represent 2,922,200,000 summed subscriber counts (12.7788% of the total), and views-per-upload coverage is 952/995. These effect measures belong in the raw audit and can be referenced here. |
| 206 | markdown | — | — | Needs revision | Five sentences exceed the limit. The channel created before 2005 is gone wrongly suggests deleting a row; say its invalid date was set to missing while the channel stayed. |
| 207 | markdown | — | — | Pass | Introduces simple assertions in two short groups. |
| 208 | code | 9 | 78 | Improve | Useful simple assertions pass in saved output, but totals and null counts are not row-level preservation proofs; a minimum raw year of 1970 is not full evidence df_raw remained unchanged. |
| 209 | markdown | — | — | Needs revision | Three sentences meet format, but the phrase proves I did not lose or invent data overstates the limited assertions. |
| 210 | code | 7 | 79 | Improve | Useful corrections checks pass. Add missing-denominator coverage, same-row date missingness, all four labeled columns, preserved views values, and comparison flags where relevant. |
| 211 | markdown | — | — | Needs revision | Three sentences fit but did what I wanted and nothing more is broader than the assertions prove. Equal missing-date/year counts are not proof of matching rows. |
| 212 | markdown | — | — | Pass | Explains export and correctly omits rejected-row CSV because no rows are unusable; missing values alone do not justify rejection. |
| 213 | code | 4 | 80 | Needs revision | Combines export and export verification in one code cell, contrary to one purpose and separate correction/verification. Split writing and rereading/checking. CSV does not preserve pandas nullable dtypes automatically. |
| 214 | markdown | — | — | Improve | Four sentences correctly describe shape, date text and legitimate zero ratio, but no first-person wording. CSV does not preserve pandas nullable dtypes; import types still need attention. The independent rerun completed all 80 code cells without errors or warnings. The rerun reproduces 995 rows and 35 columns. All original earnings and name strings remain unchanged; separate export writing from validation. |
| 215 | markdown | — | — | Pass | Contains the final conclusion heading with no extra Step E or handoff section. |
| 216 | markdown | — | — | Needs revision | Conclusion has ten sentences in three long paragraphs rather than the requested six-to-eight short lines. Preserve main findings/limits but distinguish 122 missing country names from 123 missing statistics and avoid asserting unproven earnings semantics. |
