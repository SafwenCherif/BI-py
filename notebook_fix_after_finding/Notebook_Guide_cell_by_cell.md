# Notebook guide: Global YouTube Statistics 2023, BI preprocessing

A cell-by-cell explanation of `YouTube_Business_Intelligence_fix_after_finding.ipynb`.

This guide explains every code cell of the notebook: **what** it does, **how** the code works, **why** it is there, what the output says, and **which fix answers which problem**.

**How the cells are numbered.** `Cell [n]` is the number that VS Code and Jupyter show in front of a code cell: `[1]` to `[86]`, in the order the cells run. The notebook has 202 cells in total: 86 code cells and 116 markdown cells. The markdown cells have no number. The markdown cell that follows a code cell is its "note" (what I observed and decided), and the markdown cell that starts a section or a fix is its "goal". So when this guide says "the note under cell [10]", it means the markdown cell right after the code cell numbered `[10]`.

---

## Part 0. The big picture (read this first)

### 0.1 What the project is
The project is the Python half of a Business Intelligence (BI) project. I take a raw Kaggle file about the top 995 YouTube channels, I find its quality problems, I correct only what can be corrected with a clear rule, and I export a clean CSV that Power BI will load. The Power BI dashboard is a separate deliverable and is not in this notebook.

### 0.2 BI cleaning is not AI cleaning
This is the most important idea for the defence. In machine learning, you prepare data for an algorithm: you fill missing values, encode categories as numbers, scale columns, remove outliers. The algorithm needs complete numeric input.

In BI, the data is prepared for **people who read charts and take decisions**. So the rules are the opposite:

| AI preparation | BI preparation (what I did) |
|---|---|
| Fill missing values with the mean, median or 0 | A missing value stays missing, or becomes a visible label like Unknown |
| Delete rows with problems | Never delete a row; keep every channel |
| Remove or cap outliers | Keep them; a big channel is real; at most add a True/False flag |
| Encode categories as numbers, scale, normalise, log transform | Never; Power BI needs the real labels and real values |
| Correlation matrix, heatmap | Not used; counts, group summaries and scatter plots instead |
| Change a value when it "looks wrong" | Change it only when the rule fits in one sentence; otherwise flag it |

Why: if I fill a missing population with the mean, a chart will show a fake population. If I delete channels with missing countries, the total of subscribers in the dashboard becomes wrong. A BI dashboard must show the truth of the file, with its holes visible.

### 0.3 The three tables in the notebook

| Name | Created in | What it is | Ever modified? |
|---|---|---|---|
| `df_raw` | cell [3] | The file as loaded, with the cp1252 encoding | Never. All investigations read it. |
| `df_text` | cell [9] | The file read a second time, every cell as raw text | Never. Only used to see how empty cells are written. |
| `df_clean` | cell [4] | A copy of `df_raw` that receives the fixes one after the other | Yes, reassigned after each fix |

Every cleaning function follows the same pattern:

```python
def some_fix(df):
    """One-line description."""
    new_df = df.copy()        # work on a copy, never on the input
    ...                        # change new_df
    return new_df              # give back a new table

df_clean = some_fix(df_clean)  # apply it in its own cell
```

Why a copy: if the function changed the table it receives, applying it to `df_raw` by mistake would destroy the raw data. With `.copy()`, the input is never touched. This is how I can still compare before and after at the end (Step D).

### 0.4 The flow of this notebook
For every anomaly the order is the same:

1. **Problem cells**: one or more cells that find the anomaly and measure it (counts, examples, effect on a KPI).
2. **Decision note**: a markdown cell that reads the output and says what I decide: "I fix it in the next cells" or "No action, because…".
3. **Fix**: a `### Fix:` markdown that recalls the problem, then three code cells: define the function, apply it, check it.
4. **Check note**: a markdown that reads the check output.

There are two kinds of fix:
- A **correction** changes a value: the 1970 date becomes missing, an empty label becomes Unknown, a column type changes.
- A **flag** adds a True/False column and changes nothing: corrupted names, views conflict, all-zero earnings, classification difference.

I use a flag when I see the problem but **cannot prove what the right value is**.

### 0.5 Map of every problem and its fix

| Problem | Found in (cell [n]) | Decision | Fix (cell [n]) | New column |
|---|---|---|---|---|
| File is not UTF-8 | [2] | Load with cp1252 | [3] | none |
| Empty category, channel type, country, abbreviation | [8], [11], [12] | Label Unknown | [13]–[15] | none (values changed) |
| Empty numbers (country statistics, 30-day values, ranks) | [8], [11], [16] | No action, stay missing | none | none |
| Repeated titles | [18], [19] | No action, not duplicates | none | none |
| 99 corrupted channel names | [20], [21] | Keep the names, flag them | [22]–[24] | `name_corrupted` |
| Spaces, case variants | [25]–[28] | None found, no action | none | none |
| Very large subscriber counts | [29], [30] | No action, real values | none | none |
| Creation year 1970 | [31], [32] | Set the date to missing | [33]–[35] | none (values changed) |
| Date split in 3 columns, month as text | [36] | Build one date column | [37]–[39] | `created_at` |
| (new column for B19) | none | Age in 2023 | [40]–[42] | `channel_age` |
| 43 channels with 0 uploads | [43], [44] | Ratio left empty | [45]–[47] | `views_per_upload` |
| 7 channels with 30-day views above total | [48], [49] | Keep both values, flag | [50]–[52] | `views_conflict` |
| 79 channels with all earnings at 0 | [53], [54], [55] | Keep the zeros, flag | [56]–[58] | `earnings_all_zero` |
| 40 channels with tiny earnings | [59] | No action, limit | none | none |
| Yearly not about 12 × monthly (9 channels) | [60], [61] | No action, pattern not rule | none | none |
| Category and channel type differ (495 rows) | [62], [63] | Flag, using my list of equivalent names | [64]–[67] | `type_disagrees` |
| Country statistics consistency, rank columns | [68], [69] | No action needed | none | none |
| Whole numbers stored as decimals (10 columns) | [70] | Store as Int64 | [71]–[73] | none (types changed) |

Result: **995 rows → 995 rows**, **28 columns → 35 columns** (7 added), and no number is invented.

---

## Part 1. First cell: project specification (markdown, no number)

**What:** the title, then 7 headings: context, problem statement, general objective, specific objectives, dataset description, source, tools.

**Why it is written this way:**
- The professor asked for this first cell "like my friend's first cell".
- **Dataset description** is split in two: what I *expect* before opening the file, and what I *will verify* in Step B. I do not write "995 rows" here, because I have not loaded the file yet in the notebook. A number written before it is measured would look invented.
- **No licence is written.** The brief says to give it only if the Kaggle page states it clearly. The Kaggle metadata says "Other (specified in description)", which is not a named licence.
- **Specific objective 3** says each defect is fixed right after the cells that find it. That is the flow of this notebook.
- **"Top channels only"** is written from the start: the file is not a sample of all YouTube, so no result can be generalised to all of YouTube.

---

## Part 2. Second cell: Step A, business specifications (markdown, no number)

Step A comes **before any code**. A BI project starts from the business questions, not from the data. If you clean without knowing the questions, you cannot say which problems matter.

### A.1 Context and business problem
- **Decision-maker:** a marketing agency that chooses channels, categories and countries to work with.
- **Earnings unit:** "currency units". The dataset does not say which currency, so I don't write dollars.
- **Reference year 2023:** the channel age is computed against 2023, the year in the name of the dataset. Using today's date would make the age change every time the notebook is run, and would be wrong for a 2023 snapshot.

### A.2 The 21 requirements (B01–B21), in 7 axes
Each one is a question that a number, a ranking or a count can answer:

- **Audience:** B01 top 10 by subscribers; B02 subscribers per category; B03 average subscribers per channel by category.
- **Content:** B04 channels per category; B05 views per category; B06 views per upload by category; B07 where category and channel type disagree.
- **Geography:** B08 top 10 countries by number of channels; B09 subscribers per country; B10 population compared with the number of channels.
- **Monetisation:** B11 average yearly earnings by category, zeros kept; B12 top 10 by earnings; B13 the gap between the highest and lowest yearly estimate; B14 the percentage of channels with all four earnings at 0.
- **Activity and growth:** B15 top 10 by subscribers gained in 30 days; B16 30-day views by category; B17 uploads compared with subscribers.
- **Channel age:** B18 channels created per year; B19 age compared with subscribers.
- **Data quality:** B20 channels without a country and their subscribers; B21 the number of corrupted names.

Note on B13: earlier it was "earnings per 1,000 views". The audit showed this ratio is about 4.00 for almost every channel. That means the earnings are probably calculated from the views by a formula, so the ratio says nothing about the business. It was replaced by the gap between the two estimates.

### A.3 The 11 KPIs
Each KPI has an exact formula, a unit and the requirements it answers. Points to know:
- **Total subscribers** is a sum of channel counts, not of unique people. One person can follow several channels.
- **Views per upload** is empty when uploads are 0. A category value is the average of the channel values that exist.
- **Average yearly earnings** includes the zeros, as decided in the note under cell [55] (the earnings effect).
- **Subscribers gained in 30 days** is summed over the known values, with the count of missing values shown next to it.
- **Channel age** is approximate: 2023 − year, without the month and the day.

### A.4 The 16 planned Power BI visuals (V1–V16)
Each visual names a chart type, its axes and measures, and the requirements it covers. The brief asked for at least 6. Some visuals add a **card** (one big number) for a data-quality measure, for example V1 "number of corrupted names", V6 "subscribers of the Unknown country", and V15 "channels with an unknown year". The point is to keep the data problems **visible** in the dashboard.

### A.5 Requirement → cleaning step
This table says which cleaning step each question needs. For example, B18 and B19 need a believable creation date, so the creation years are checked, the impossible one is set to missing, and the age is computed. This is the link between the business side (Step A) and the technical side (Steps B and C).

---

## Part 3. Third cell: intro of Steps B and C (markdown, no number)

It announces the flow: the cells that find each anomaly, then a decision, then the function → apply → check. It repeats the two promises: `df_raw` never changes, and no row is deleted and no number is filled.

---

## Part 4. B.1 Loading the file (cells [1]–[7])

### Cell [1]: `import pandas as pd`
- **What:** imports pandas, the table library.
- **Why here:** the brief says to import each library in the cell where it is first needed. The first code cell imports only pandas. matplotlib is imported later (cell [17]), at the first chart.
- **Output:** none, which is normal for an import.

### Cell [2]: test reading with UTF-8 (problem cell)
```python
file_name = "Global YouTube Statistics.csv"
try:
    pd.read_csv(file_name)
except UnicodeDecodeError as error:
    print("Default reading failed:", error)
```
- **What:** tries the default reading. `read_csv` assumes UTF-8.
- **How:** the `try / except` catches the error and prints it. Without it, the notebook would stop with a red error and could not run top to bottom.
- **Output:** `'utf-8' codec can't decode byte 0xfd ... invalid start byte`.
- **Meaning:** the byte `0xfd` is not valid at that place in UTF-8, so the file was not saved in UTF-8. In the Windows encoding cp1252, `0xfd` is the letter `ý`, and we see that letter in the corrupted names later.
- **Problem found:** wrong encoding. **Fix:** the next code cell.

### Cell [3]: load with cp1252 (fix cell)
```python
df_raw = pd.read_csv(file_name, encoding="cp1252")
df_raw.shape
```
- **How:** `encoding="cp1252"` tells pandas how to turn bytes into letters. `.shape` gives (rows, columns).
- **Output:** `(995, 28)`.
- **Why cp1252:** it is the usual Windows encoding for western text, and every byte has a meaning in it, so the file loads. It does **not** repair the names that were already broken before the file was saved (see B.4).
- **The 2,000-row minimum** in the brief applies only to datasets outside the professor's catalog. This dataset is in the catalog, so 995 rows is allowed.

### Cell [4]: `df_clean = df_raw.copy()`
- **What:** creates the working table that receives every fix.
- **Why `.copy()`:** without it, `df_clean` would be a second name for the same object in memory, so changing `df_clean` would also change `df_raw`. With `.copy()`, the two are independent.

### Cell [5]: column names
- **Output:** 28 names, for example `rank`, `Youtuber`, `subscribers`, `video views`, …, `Latitude`, `Longitude`.
- **Observation:** the names are not in one style. `video views` has a space, while `video_views_rank` uses underscores.
- **Decision:** no action. Power BI reads these names fine, and renaming would only make the comparison with the raw file harder.

### Cell [6]: `df_raw.head(3).T`
- **How:** `head(3)` takes the first 3 rows, and `.T` transposes them. The 28 columns become 28 lines, which are easier to read.
- **Observation:** YouTube Movies has 0 video views, earnings close to 0, category "Film & Animation" and channel type "Games". These two clues are followed up in B.8 (zeros) and B.11 (classification).

### Cell [7]: data types
- **How:** `df_raw.dtypes` lists the type of each column. `.to_string()` prints them all without cutting the list.
- **Output:** most counts are `float64` (decimals), even views and ranks. `created_month` is text.
- **Why it matters:** a count like "number of views" should be a whole number. In pandas, a plain integer column (`int64`) cannot hold a missing value, so a column with empty cells is often loaded as float. That explains many columns, but **not `video views`, which has no empty cell**. So I don't claim one single cause. I only check later whether these columns contain real decimals (B.13).

---

## Part 5. B.2 Missing values and placeholders (cells [8]–[17])

### Cell [8]: count the empty cells (problem cell)
```python
missing = df_raw.isnull().sum()
print(missing[missing > 0])
print((missing[missing > 0] / len(df_raw) * 100).round(1))
```
- **How:** `isnull()` gives True where a cell is empty. `.sum()` counts the True values per column, because True counts as 1. `missing > 0` keeps only the columns that have empty cells. Dividing by `len(df_raw)` and multiplying by 100 gives a percentage.
- **Output:** 18 columns have empty cells:

| Column(s) | Empty cells |
|---|---|
| `subscribers_for_last_30_days` | 337 (33.9%) |
| the 6 country statistics | 123 each |
| `Country`, `Abbreviation` | 122 each |
| `country_rank` | 116 |
| `video_views_for_the_last_30_days` | 56 |
| `category` | 46 |
| `channel_type_rank` | 33 |
| `channel_type` | 30 |
| the 3 date columns | 5 each |
| `video_views_rank` | 1 |

- **Decision:** numbers are never filled. Before deciding for the text columns, I look at how the empty cells are written in the file.

### Cell [9]: how is "missing" written in the file?
```python
df_text = pd.read_csv(file_name, encoding="cp1252", keep_default_na=False, dtype=str)
nan_text = (df_text == "nan").sum()
```
- **How:** by default pandas turns some words ("nan", "NA", empty) into missing values while it reads. `keep_default_na=False` turns this off, and `dtype=str` keeps every cell as text. So `df_text` shows what is really written in the file.
- **Output:** the text `nan` appears in 17 columns, with the same counts as in cell [8].
- **Meaning:** the file writes the word "nan" for missing values, and pandas converted it automatically. The only column absent from this list is `video_views_rank`.

### Cell [10]: real empty cells and other placeholders
- **How:** `(df_text == "")` finds truly empty cells. `df_text.isin(others)` looks for common placeholders such as N/A, Unknown, None, null, "-" and "?".
- **Output:** 1 truly empty cell (in `video_views_rank`), and 0 other placeholders.
- **Meaning:** only two forms of "missing" exist: the text nan and one empty cell. Pandas already reads both as missing, so no action is needed. Also, **the word Unknown does not exist in the raw file**, so when I write Unknown later it can only come from my fix.

### Cell [11]: are the country columns empty in the same rows?
- **How:** `isnull().all(axis=1)` is True when **all** 8 country columns of a row are empty. `.any(axis=1)` is True when **at least one** is empty. `axis=1` means "across the columns of each row".
- **Output:** 122 rows have all 8 empty, and 123 have at least one empty. The extra row is **Musas (Andorra)**: it has a country name and an abbreviation, but no statistics.
- **Meaning:** the country information is missing as a whole block. There is no source to rebuild the statistics, so they stay empty. This is also why the summary keeps two lines: "Country name empty" (122) and "At least one country column empty" (123).

### Cell [12]: effect on a KPI (subscribers without country)
```python
no_country = df_raw["Country"].isnull()
share = df_raw.loc[no_country, "subscribers"].sum() / df_raw["subscribers"].sum() * 100
```
- **How:** `df.loc[mask, column]` selects the rows where the mask is True. I divide their subscribers by the total.
- **Output:** 2,922,200,000 subscribers, which is **12.8%** of all subscribers.
- **Why this cell exists:** the professor's rule is "measure the effect on the KPIs". It also answers B20 directly.
- **Decision:** these channels must stay visible. If their country were left blank, Power BI would show an empty label or lose them in country visuals. So the fix comes next.

### Cells [13]–[15]: Fix, label Unknown (fix cells)
```python
def clean_text_labels(df):
    """Write the label Unknown where category, channel_type, Country or Abbreviation is missing."""
    new_df = df.copy()
    for col in ["category", "channel_type", "Country", "Abbreviation"]:
        is_missing = new_df[col].isnull()
        new_df.loc[is_missing, col] = "Unknown"
    return new_df
```
- **Problem it answers:** cells [8], [11] and [12], which found empty text labels: 46 categories, 30 channel types, 122 countries and 122 abbreviations.
- **How:** for each of the 4 text columns, it finds the empty cells and writes "Unknown" in them, and only in them.
- **Why this is allowed and not "filling":** the brief allows a missing value to "become a visible label such as Unknown". Unknown does not pretend to be a real category or country; it says "I don't know". Filling would mean writing a guessed value, like the most frequent country, and that is forbidden.
- **Why only text:** a number cannot be "Unknown". An empty population stays empty, and Power BI ignores it in averages.
- **Cell [14]** applies the function: `df_clean = clean_text_labels(df_clean)`.
- **Cell [15], the check:** for each column it prints the number of Unknown, the number of empty cells left, and whether the values that were already filled are unchanged. It also checks that the population is empty in exactly the same rows as before. `(a.isnull() == b.isnull()).all()` compares the two "missing" masks row by row.
- **Output:** Unknown 46 / 30 / 122 / 122, empty 0, known values unchanged True, population mask True.
- **Conclusion:** only the empty text cells got a label. Nothing else moved.

### Cell [16]: creation date and 30-day columns
- **What:** checks whether the 3 date columns (`trio`) are empty together, and whether the two 30-day columns are empty together.
- **Output:** the 3 date columns are all empty in the same 5 rows, so no half date exists. Both 30-day columns are empty in 40 rows.
- **Decision:** no action. They stay missing, and the date will be built only where all 3 parts exist (cell [37]).
- `trio` is reused later, in the check of the 1970 fix (cell [35]) and in the summary.

### Cell [17]: chart of the empty cells
- **What:** imports matplotlib (the first chart, so the first time it is needed) and draws a horizontal bar per column with empty cells.
- **How:** `missing[missing > 0].sort_values()` reuses the counts from cell [8], sorted, and `.plot(kind="barh")` draws horizontal bars.
- **Observation:** `subscribers_for_last_30_days` has the longest bar, and the 8 country columns have almost equal bars. That matches cell [11] (same rows).
- **Decision:** no action. The numbers stay empty, and the text was already labelled.

---

## Part 6. B.3 Duplicates (cells [18]–[19])

### Cell [18]: duplicate counts
- **How:** `df.duplicated()` is True for a row that is an exact copy of an earlier row. On one column, `.duplicated()` finds repeated values.
- **Output:** 0 duplicated rows, 0 repeated names, 0 repeated ranks, 3 repeated titles.
- **Why it matters:** a duplicated channel would be counted twice in every total of the dashboard.

### Cell [19]: show the rows that share a title
- **How:** `duplicated(keep=False)` marks **all** copies, not only the second one, so I can see both rows of each pair.
- **Output:** 6 rows. Like Nastya / Like Nastya Vlog, Preston / PrestonPlayz, and #Refugio Mental with a corrupted name.
- **Decision:** no action. They have different names, ranks and subscriber counts, so they are not duplicated rows. Without a channel ID I cannot be 100% sure they are different channels, so I say that honestly in the note.

---

## Part 7. B.4 Corrupted channel names (cells [20]–[24])

### Cell [20]: count the corrupted names (problem cell)
```python
bad_names = df_raw["Youtuber"].str.contains("ý|ï¿", na=False)
no_letter = ~df_raw["Youtuber"].str.contains("[A-Za-z0-9]", na=False)
```
- **How:**
  - `.str.contains("ý|ï¿")` is True when the name contains `ý` **or** `ï¿`. The `|` means "or" in a regular expression.
  - `na=False` makes an empty name count as False, not as an error.
  - `[A-Za-z0-9]` means "any Latin letter or digit". The `~` inverts the result, so `no_letter` is True when the name has no Latin letter and no digit at all.
- **Output:** 99 names with `ý` or `ï¿`. 16 names have no Latin letter or digit. Examples: `ýýý Kids Diana Show`, `Vocï¿½ï¿½ï¿½`.
- **Meaning:** these characters take the place of real letters (Kids Diana Show is a known channel). The original letters, for example Arabic, Thai or Korean, were lost when the file was written. `ï¿½` is the mark of a replacement character, the symbol programs use when a letter could not be stored. It looks like this because it was decoded with the wrong encoding.
- **Rule from the professor:** a corrupted name cannot be repaired, and I must not guess the real name.

### Cell [21]: is my rule complete?
- **How:** `[^\x00-\x7f]` means "any character outside basic ASCII", so it finds every name with a special character. Then I count those that my rule did **not** catch.
- **Output:** 99 non-ASCII names, 0 missed, and an empty list.
- **Meaning:** in this file the rule catches every name with a special character. There are no normal accents like é in the names. The rule could, in theory, catch a name where ý is a real letter (Czech uses it), but no such case exists here.

### Cells [22]–[24]: Fix, flag the corrupted names
```python
def clean_channel_names(df):
    """Add a True/False column that marks the corrupted channel names. The names are kept."""
    new_df = df.copy()
    new_df["name_corrupted"] = new_df["Youtuber"].str.contains("ý|ï¿", na=False)
    return new_df
```
- **Problem it answers:** cells [20] and [21], which found 99 corrupted names.
- **Why a flag and not a correction:** the true names are lost, so there is nothing to correct. A flag lets Power BI count them (B21) and lets a reader know why a name looks strange.
- **Why not hide or delete them:** they are real channels with real subscribers. Removing them would change every total and ranking.
- **Cell [24], the check:** 99 marked, the same as `bad_names` from the audit, and `(df_clean["Youtuber"] == df_raw["Youtuber"]).all()` is True, so every name is unchanged.

---

## Part 8. B.5 Text values (cells [25]–[28])

### Cell [25]: spaces and capital-letter variants
- **How:**
  - `s != s.str.strip()` is True when a value has spaces at the start or the end.
  - `s.nunique(dropna=False)` counts distinct values and counts "missing" as one value.
  - `s.str.lower().nunique(dropna=False)` counts distinct values after putting everything in small letters. If "Music" and "music" both existed, the second count would be smaller.
- **Output:** 0 spaces everywhere, and the two counts are equal for every column (category 19, channel_type 15, Country 50).
- **Meaning:** there are no space or capital-letter variants. Since the counts include missing as one value, there are 18 real categories, 14 channel types and 49 countries.
- **Why `dropna=False`:** this is the only accepted use of the word dropna. It **keeps** the missing values visible in the count.

### Cells [26], [27], [28]: the values themselves
- **Category (69):** Entertainment 241, Music 202, and 46 empty (already Unknown in `df_clean`). Travel & Events has 1 channel. No two spellings of the same category. Small categories are kept because they are real.
- **Channel type (72):** 14 values and 30 empty. The names are shorter than the categories (Games versus Gaming, Film versus Film & Animation). This leads to B.11.
- **Country (75):** United States 313, India 168, 122 empty. No variants in the top 12. The data is concentrated in a few countries. That is written as a limit, not corrected: it is the real composition of the top-channels list.

---

## Part 9. B.6 Very large values (cells [29]–[30])

### Cell [29]: summary statistics
- **How:** `describe()` gives count, mean, std, min, quartiles and max. `.T` transposes, `.round(0)` rounds, and `.astype("int64")` removes the decimals for display only. The data is not changed.
- **Output:** subscribers have a mean of about 23 million and a max of 245 million (T-Series). The minimum of video views and of uploads is 0.
- **Meaning:** a few channels are far above the rest. In a top-995 list that is normal.

### Cell [30]: histogram of subscribers
- **How:** I divide by 1,000,000 so the axis reads in millions. That is a display unit, not a normalisation, because the data is not changed. `bins=30` gives 30 bars. `.skew()` measures how one-sided the distribution is.
- **Output:** most channels have 12 to 25 million subscribers, and the skewness is 5.51, so there is a long tail to the right.
- **Decision:** no action. The professor said "a very large subscriber count is not an error here". Outliers are never deleted, capped or log-transformed.

---

## Part 10. B.7 Creation date (cells [31]–[42])

### Cell [31]: bar chart of creation years (problem evidence)
- **How:** `value_counts()` counts channels per year, and `.sort_index()` orders them by year. `astype(int)` turns 2006.0 into 2006 for the axis labels. The number of missing years is written in the title, because a missing year cannot be drawn as a bar.
- **Observation:** the years run from 2005 to 2022, with peaks in 2006 (91) and around 2014, and 5 years are missing. There is one bar at **1970**. The bars are placed side by side, so 1970 is drawn next to 2005 even though 35 years separate them.

### Cell [32]: the earliest years and the rows before 2005 (problem cell)
- **How:** `value_counts(dropna=False)` includes the missing years, which show as NaN at the end. `head(4)` shows the first years and `tail(1)` shows the missing count. The filter `created_year < 2005` lists the impossible rows.
- **Output:** 1970 → 1 channel, 2005 → 24, … NaN → 5. The 1970 row is the channel **YouTube**, created 1970-Jan-1.
- **Why it is impossible:** YouTube started in 2005, so no channel can be created before. 1970-01-01 is also the "zero date" of many computer systems, so it looks like a default value, but the reason I give is only the 2005 rule.
- **Decision:** this rule fits in one sentence, so it is a correction, not a flag.

### Cells [33]–[35]: Fix, creation year before 2005
```python
def clean_created_year(df):
    """Set the creation date to missing when the year is before 2005, the year YouTube started."""
    new_df = df.copy()
    too_early = new_df["created_year"] < 2005
    new_df.loc[too_early, ["created_year", "created_month", "created_date"]] = None
    return new_df
```
- **Problem it answers:** cell [32], one impossible date.
- **How:** `too_early` is a True/False mask. `.loc[mask, [three columns]] = None` empties the three date parts of those rows only.
- **Why all 3 parts:** "Jan 1" belongs to the same impossible date. Keeping month and day without a year makes no sense.
- **Why missing and not another date:** I don't know the real creation date. Writing 2005 would be inventing.
- **Cell [35], the check:** the earliest year is now 2005, and the missing years went from 5 to 6. The YouTube row is still there, with its 3 date parts empty. **The row was not deleted.**

### Cell [36]: the month column (problem cell)
- **Output:** 12 three-letter English month names, written consistently, and 5 missing (the same rows as cell [16]).
- **Problem:** the date is split into three columns and the month is text. Power BI needs one real date column for a time axis.

### Cells [37]–[39]: Fix, one creation date
```python
def add_created_at(df):
    """Build the column created_at from the year, the month and the day."""
    new_df = df.copy()
    year = new_df["created_year"].astype("Int64").astype(str)
    day = new_df["created_date"].astype("Int64").astype(str)
    text = year + "-" + new_df["created_month"] + "-" + day
    new_df["created_at"] = pd.to_datetime(text, format="%Y-%b-%d", errors="coerce")
    return new_df
```
- **How, step by step:**
  1. The year is a float, like `2006.0`. `astype("Int64")` makes it `2006`, then `astype(str)` makes it the text `"2006"`. Without `Int64`, the text would be "2006.0" and the date format would fail.
  2. The same for the day: 13.0 → "13".
  3. Join the parts: `"2006" + "-" + "Mar" + "-" + "13"` gives `"2006-Mar-13"`.
  4. `pd.to_datetime(..., format="%Y-%b-%d")` reads it. `%Y` is a 4-digit year, `%b` a short month name, and `%d` the day.
  5. `errors="coerce"` turns a text that cannot be read into an empty date (NaT). A row with a missing part has no valid text, so its date stays missing. In pandas 3 the missing part stays NaN, and in pandas 2 it becomes the text "<NA>". Both end up as an empty date.
- **Why it runs after the 1970 fix:** otherwise the impossible 1970 date would be built into `created_at`.
- **Risk of `errors="coerce"`:** it could hide a real date that failed to read. The check covers this.
- **Cell [39], the check:** the type is a datetime, and 6 dates are missing. `(created_at.isnull() == created_year.isnull()).all()` is True, so the missing dates are **exactly** the rows without a year. No other date failed. Example: T-Series → 2006-03-13. The 3 original columns are kept.

### Cells [40]–[42]: New column, age of the channel
```python
def add_channel_age(df):
    new_df = df.copy()
    reference_year = 2023
    new_df["channel_age"] = reference_year - new_df["created_year"]
    return new_df
```
- **Not an anomaly fix:** it is a column that B19 needs.
- **How:** 2023 minus the year. If the year is missing, the result is missing automatically, because NaN minus a number is NaN. No extra code is needed.
- **Why 2023:** it is the year of the snapshot, not today's date (see A.1). It is approximate because the month and day are ignored.
- **Cell [42], the check:** 989 ages, from 1 to 18, with a mean of 10.3. Without the 1970 fix, the YouTube channel would have an age of 53 and would push the maximum and the mean up. **This shows the effect of the correction on a KPI.** T-Series: 2023 − 2006 = 17.

---

## Part 11. B.8 Zero views and zero uploads (cells [43]–[47])

### Cell [43]: count zeros
- **Output:** video views = 0 in 8 rows, uploads = 0 in 43 rows. The earnings columns have 118, 89, 89 and 79 zeros. The earnings are handled in B.10.

### Cell [44]: 0 uploads, and channels with 0 views (problem cell)
- **Output:** 38 channels have 0 uploads but some views. The 8 channels with 0 views include YouTube Movies, Music, Gaming, Sports, News and Live. These look like channels run by YouTube itself, which collect other people's videos, but that is only an impression and the note says so.
- **Decision:** no change to the values, all are kept. But B06 needs views ÷ uploads, and dividing by 0 has no meaning.

### Cells [45]–[47]: Fix, views per upload left empty when there is no upload
```python
def add_views_per_upload(df):
    new_df = df.copy()
    new_df["views_per_upload"] = new_df["video views"] / new_df["uploads"]
    new_df.loc[new_df["uploads"] == 0, "views_per_upload"] = None
    return new_df
```
- **Problem it answers:** cell [44], which found 43 channels with 0 uploads.
- **How:** first divide every row. A positive number ÷ 0 gives `inf` (infinite), and 0 ÷ 0 gives NaN. Then empty the result wherever uploads = 0. A missing view or upload count would also give an empty result automatically.
- **Professor's rule:** "a ratio is left missing when the denominator is 0 or missing. Never replace it with 0." Writing 0 would say "this channel gets 0 views per upload", which is false; the truth is "it cannot be computed".
- **Important exception:** YouTube Movies has 0 views and 1 upload, so 0 ÷ 1 = 0. That 0 is **the real result** and is kept.
- **Cell [47], the check:** 43 channels with 0 uploads, all 43 with an empty ratio, and 952 channels with a ratio. T-Series: 228 billion ÷ 20,082 ≈ 11.35 million.

---

## Part 12. B.9 30-day views larger than total views (cells [48]–[52])

### Cell [48]: find the conflict (problem cell)
- **How:** compare `video_views_for_the_last_30_days > video views` row by row.
- **Logic:** if both columns describe the same moment, the views of the last month are part of all-time views, so they cannot be bigger.
- **Output:** 7 channels. Example: Happy Lives has 2,634 total views but 6.589 billion in 30 days.
- **Why not correct it:** I don't know which of the two numbers is wrong, or whether the two were measured on different dates. Any correction would be a guess.

### Cell [49]: effect on a KPI
- **Output:** the 7 channels hold 15.8 billion 30-day views, which is **9.6%** of all known 30-day views. 56 channels have no 30-day views at all.
- **Meaning:** B16 sums this column, and 7 doubtful rows move that total by about a tenth. That is why the dashboard needs to be able to see them.

### Cells [50]–[52]: Fix, flag the conflict
```python
new_df["views_conflict"] = new_df["video_views_for_the_last_30_days"] > new_df["video views"]
```
- **Problem it answers:** cells [48] and [49].
- **How:** stores the True/False result of the comparison. No view is changed.
- **Subtle point to know:** when the 30-day views are missing (56 channels), comparing with NaN gives False. So False means "not marked". It does **not** mean "checked and fine". The markdown says this explicitly.
- **Cell [52], the check:** 7 marked, the same as the audit. In Power BI, a filter on `views_conflict` shows the B16 total with and without them.

---

## Part 13. B.10 Earnings (cells [53]–[61])

The earnings were the most important decision, and the brief requires: "investigate with evidence first, explain the decision in two sentences, and ask me before applying it". I asked, and the answer was: **keep the zeros, do not replace them, flag only**.

### Cell [53]: channels with all four earnings at 0 (problem cell)
```python
all_zero = (df_raw[earn_cols] == 0).all(axis=1)
recent_missing = df_raw["video_views_for_the_last_30_days"].isnull()
```
- **Output:**
  - 79 channels have all 4 earnings at 0. Of them, 74 have views above 0 and 5 have 0 views.
  - **56 of the 79 have no 30-day views.**
  - **0 channels with earnings above 0 are missing their 30-day views.**
- **Meaning:** every channel without 30-day views has zero earnings, and no channel with earnings lacks 30-day views. So the earnings seem to be **estimated from the 30-day views**: no 30-day views means nothing to estimate from, which gives 0. This is evidence, not proof.

### Cell [54]: scatter of 30-day views against monthly earnings
- **Output:** almost every dot lies on **one straight line**, so earnings are proportional to the 30-day views (about 4 currency units per 1,000 views). One channel is clearly above the line. The three dots at 0 earnings with more than 2 billion 30-day views are Happy Lives, Dan-Sa / Daniel Saboya and Calon Sarjana, which are 3 of the 7 views-conflict channels from B.9.
- **Meaning:** the earnings are model estimates, not reported earnings. That changes how the dashboard should present them ("estimated earnings").
- **Why a scatter and not a correlation matrix:** correlation matrices and heatmaps are banned. A scatter shows the relation and each individual channel.

### Cell [55]: effect of the zeros on the KPI
- **Output:** the average highest yearly earnings is 7,081,814 with the zeros and 7,692,582 without them, so **+8.6%** without them.
- **Decision (the two sentences):** "I cannot prove what these zeros mean. I keep them as they are and in the averages, and I only add a True/False column that says the four earnings are 0."
- **Why keep them in the average:** removing them is an analysis choice that raises the KPI by 8.6% without proof. Keeping them is the faithful reading of the file, and the flag lets the reader of the dashboard see the alternative.

### Cells [56]–[58]: Fix, flag all earnings at 0
```python
new_df["earnings_all_zero"] = (new_df[earn_cols] == 0).all(axis=1)
```
- **How:** True when the 4 earnings columns are all equal to 0. `.all(axis=1)` checks across the columns of each row.
- **Why this name:** it describes **exactly what was measured**, all zero. An earlier name, "earnings_not_reported", claimed something that was not proven, so it was renamed.
- **Cell [58], the check:** 79 marked, and `(df_clean[earn_cols] == df_raw[earn_cols]).all().all()` is True, so every earnings value is identical to the raw value. The first `.all()` works per column and the second combines them into one answer.

### Cell [59]: tiny earnings
- **Output:** 40 channels earn above 0 but under 1 per year, and all of them have **only 1 to 20 views in the last 30 days**. Example: 5-Minute Crafts has 26 billion total views, 1 view in 30 days, and 0.05 per year.
- **Meaning:** the tiny earnings match the tiny 30-day views (the formula again). The strange number is more likely the 30-day views, but that cannot be proven.
- **Decision:** no action, and it is written as a limit in the conclusion. There is no clean rule to separate "too small" from "small".

### Cell [60]: internal consistency of the earnings
- **How:** check that lowest ≤ highest for monthly and yearly. Then compute yearly ÷ monthly only for the 906 channels with monthly > 0, so there is no division by 0.
- **Output:** lowest > highest in 0 rows. The ratio has a median of 12.00, with a minimum of 8.33 and a maximum of 16.
- **Meaning:** yearly ≈ 12 × monthly, as expected.

### Cell [61]: channels outside 10× to 14×
- **How:** `yearly < 10 * monthly` or `yearly > 14 * monthly`. Multiplying avoids division rounding: for example 0.14 / 0.01 gives 14.000000000000002 in a computer, which would wrongly be counted as "above 14".
- **Output:** 9 channels, all with a monthly earning of 2 or less. Rounding to 2 decimals explains most of them (0.02 monthly, 0.19 yearly), but not SCTV (1.00 → 16.00).
- **Decision:** no action. "12×" is a pattern I observed, not a rule written in the file, so I cannot use it to correct values.

---

## Part 14. B.11 Category and channel type (cells [62]–[67])

### Cell [62]: compare the two columns (problem cell)
- **Output:**
  - Both columns are filled in 922 rows, so 73 rows cannot be compared.
  - 427 rows have exactly the same text, and **495 rows differ**.
  - 43 rows have no category but do have a channel type.
- **Why not copy the channel type into the empty category:** the two columns use different word lists. Copying "Games" into category would create a value that does not exist in category. That is a lookup with conflicts, which the rules forbid.

### Cell [63]: most frequent different pairs
- **How:** `groupby(["category", "channel_type"]).size()` counts each pair. Sort, then take the top 12.
- **Output:** Gaming/Games 63, People & Blogs/People 58, People & Blogs/Entertainment 26, Howto & Style/Howto 26, Entertainment/Music 22, News & Politics/News 22, …
- **Meaning:** some pairs are the same idea with two names (Gaming and Games). Others are really different (Entertainment and Music).

### Cells [64]–[67]: Fix, flag classification differences
**Cell [64], the dictionary `same_meaning`:** category name → the channel type name I consider equivalent. 6 pairs come from the table above. I added 4 where the channel type is clearly a short form (Movies→Film, Autos & Vehicles→Autos, Pets & Animals→Animals, Nonprofits & Activism→Nonprofit). They concern only 7 rows. **This list is my assumption**, and the notebook says so.

**Cell [65], the function:**
```python
expected_type = new_df["category"].replace(same_meaning)
both_known = (new_df["category"] != "Unknown") & (new_df["channel_type"] != "Unknown")
new_df["type_disagrees"] = both_known & (expected_type != new_df["channel_type"])
```
- **How:** `.replace(same_meaning)` translates "Gaming" into "Games" and so on, and names not in the dictionary stay as they are. The function then compares the translation with the channel type. True means both are known and they still differ.
- **Why `!= "Unknown"`:** in this notebook the Unknown labels were added earlier (B.2). Comparing "Unknown" with "Music" would create a false disagreement, so those rows are excluded and get False, which means "not compared". Cell [10] showed that Unknown never appears in the raw file, so the test only excludes rows that were empty.
- **Cell [67], the check:** **290** channels are marked, against 495 different texts. Top: People & Blogs/Entertainment 26, Entertainment/Music 22. These are **differences under my list**, not proven errors, so both columns are kept.
- **Note:** no category is encoded as a number. Both columns stay as text.

---

## Part 15. B.12 Country statistics and ranks (cells [68]–[69])

### Cell [68]: does a country always have the same statistics?
- **How:** `groupby("Country")[stat_cols].nunique(dropna=False)` counts, for each country, how many different values each statistic has. If any count is above 1, the same country has two different populations, for example. I also check urban population ≤ population.
- **Output:** 0 countries with two values, and 0 rows with urban population above population.
- **Meaning:** I can use one population per country for B10. In Power BI the population must not be summed per channel, because the US population would then be counted 313 times.
- **Decision:** no action needed.

### Cell [69]: rank columns
- **Output:** `rank` goes from 1 to 995. `video_views_rank` goes up to 4,057,944 (480 values above 995), and `country_rank` and `channel_type_rank` go up to 7,741.
- **Meaning:** these ranks come from a bigger list outside the file. I don't know which, so I don't use them.
- **Decision:** no action. The columns are kept, because dropping columns that "look useless" is forbidden.

---

## Part 16. B.13 Whole numbers stored as decimals (cells [70]–[73])

### Cell [70]: do float columns really contain decimals? (problem cell)
```python
has_decimals = (df_raw[col] % 1 != 0) & df_raw[col].notnull()
```
- **How:** `% 1` is the remainder after dividing by 1, which is the decimal part. 2006.0 % 1 = 0, and 5.36 % 1 = 0.36. The `& notnull()` part ignores empty cells.
- **Output:**
  - **10 columns have 0 decimals:** views, the 3 ranks, the 2 30-day counts, year, day, population and urban population.
  - The earnings, unemployment rate, tertiary enrollment and coordinates do have decimals.

### Cells [71]–[73]: Fix, whole numbers as whole numbers
```python
for col in whole_cols:
    new_df[col] = new_df[col].astype("Int64")
```
- **Problem it answers:** cell [70], which found 10 columns stored as decimals, plus `channel_age`.
- **Why `Int64` with a capital I:** it is pandas' **nullable** integer type. It stores whole numbers *and* missing values (`<NA>`). The plain `int64` cannot hold a missing value, so it would crash or force a fill, and filling is forbidden.
- **Why it is the last fix:** it is only a change of type, not of values. Doing it last avoids mixing nullable types into the earlier calculations.
- **Cell [73], the check:** the types are Int64. Video views are equal in every row, the known populations are equal, and the empty country ranks are in the same rows. So the type changed and the values did not.

---

## Part 17. B.14 Summary table (cells [74]–[78])

Cells [74]–[77] build 4 lists, and cell [78] joins them into a DataFrame with 4 columns: Problem, Column, Rows affected, What I did.

- **Why build it in 5 cells:** each code cell must be at most 12 lines.
- **Why "Rows affected" uses variables** (`bad_names.sum()`, `all_zero.sum()`, …) **and not typed numbers:** every number comes from a cell above, so nothing is typed by hand.
- **The 16 rows:**

| Problem | Rows affected | What I did |
|---|---|---|
| Corrupted channel name | 99 | flagged in B.4 |
| Category empty | 46 | Unknown, B.2 |
| Channel type empty | 30 | Unknown, B.2 |
| Country name empty | 122 | Unknown, B.2 |
| At least one country column empty | 123 | statistics kept missing |
| Creation date empty | 5 | kept missing |
| Year before 2005 | 1 | date set to missing, B.7 |
| All earnings at 0 | 79 | flagged in B.10 |
| Earnings above 0 but under 1 | 40 | limit |
| Uploads 0 | 43 | ratio empty, B.8 |
| Video views 0 | 8 | kept |
| 30-day views above total | 7 | flagged in B.9 |
| 30-day views empty | 56 | kept missing |
| Category and type differ | 495 | flagged in B.11 |
| 30-day subscribers empty | 337 | kept missing |
| Whole numbers as decimals | 995 | Int64, B.13 |

- **Do not add the rows together:** a channel can have several problems. "995" in the last row is a property of the column type, not 995 wrong values.

---

## Part 18. Step D: before/after, checks, export (cells [79]–[86])

### D.1 Before and after (cells [79]–[82])
Three lists (`check`, `before` computed on `df_raw`, `after` computed on `df_clean`) and one table:

| Measure | Before | After | Why |
|---|---|---|---|
| Rows | 995 | 995 | no row deleted |
| Columns | 28 | 35 | 7 new columns |
| Created before 2005 | 1 | 0 | the 1970 fix |
| Category empty / Unknown | 46 / 0 | 0 / 46 | the Unknown fix |
| Country empty / Unknown | 122 / 0 | 0 / 122 | the Unknown fix |
| Creation year empty | 5 | 6 | +1 from the 1970 date |
| Float columns | 18 | 9 | 10 to Int64, +1 new float column (`views_per_upload`) |
| Population empty | 123 | 123 | not filled |
| Earnings all 0 | 79 | 79 | zeros kept |
| Average highest yearly earnings | 7,081,814 | 7,081,814 | the KPI is not changed |

Float columns: 18 − 10 = 8, plus `views_per_upload` = 9. `channel_age` became Int64 too.

### D.2 Quality checks (cells [83] and [84])
An `assert` stops the notebook with an error if its condition is false. If the cell prints "passed", every line was true.

**Group 1, the original data is preserved (cell [83]):**
- Same number of rows, and the 28 original columns in the same order.
- Names, subscribers, video views and the 4 earnings columns are equal **in every row**.
- Missing population and missing 30-day subscribers are in **the same rows**.
- `df_raw` still contains 1970, which proves that no function modified `df_raw`.

**Group 2, the corrections (cell [84]):**
- No year before 2005, and missing dates are exactly the missing years.
- The 4 text columns have no empty cell.
- The ratio is empty for the 0-upload channels, and exactly 952 ratios exist.
- The 3 flags have the same counts as the audit (99, 79, 7).

### D.3 Export (cells [85] and [86])
- **Cell [85]:** `df_clean.to_csv("youtube_clean.csv", index=False, date_format="%Y-%m-%d")`. `index=False` leaves out the pandas row numbers, and `date_format` writes dates as 2006-03-13, which Power BI reads directly.
- **No rejected-rows file:** the brief allows one only if some rows really cannot be used. A channel with a missing value is still a real channel, so no row is rejected.
- **Cell [86]:** reads the file back. It has 995 × 35, 43 empty ratios, and the same names. The years come back as decimals (2006.0) because **a CSV stores text, not column types**. In Power BI, set the type of each column when loading.

### Conclusion (the last cell, markdown, no number)
Three short paragraphs: what was found, what was corrected (only rules that fit in one sentence) versus flagged, and the limits. The limits are: top channels only, earnings are estimates in unknown currency units and seem to come from the 30-day views, the zeros and tiny values are unexplained, 123 channels miss country statistics, and 6 miss a creation date.

---

## Part 19. The 7 new columns (what goes to Power BI)

| Column | Type | Rule | True / non-empty | Used for |
|---|---|---|---|---|
| `name_corrupted` | True/False | name contains ý or ï¿ | 99 | B21, V1 card |
| `created_at` | date | year-month-day, empty if a part is missing | 989 dates, 6 empty | B18, V15 |
| `channel_age` | whole number | 2023 − year | 989, 6 empty | B19, V16 |
| `views_per_upload` | decimal | views ÷ uploads, empty if uploads = 0 | 952, 43 empty | B06, V4 |
| `views_conflict` | True/False | 30-day views > total views | 7 | B16 filter |
| `earnings_all_zero` | True/False | 4 earnings columns = 0 | 79 | B14, V11 |
| `type_disagrees` | True/False | differ after my list of equivalent names, both known | 290 | B07, V5 |

Values changed in the original 28 columns: only the 320 Unknown labels (46 + 30 + 122 + 122) and the 3 date parts of the YouTube row. Everything else is identical to the raw file.

---

## Part 20. Pandas ideas you must be able to explain

- **NaN / missing value:** an empty cell. `isnull()` finds it. Sums and averages skip it automatically, so a missing value does not count as 0.
- **Boolean mask:** a column of True/False, used to select rows with `df.loc[mask, ...]` or counted with `.sum()`.
- **`axis=1`:** apply across the columns of each row (row-wise). The default `axis=0` works per column.
- **`.copy()`:** an independent table, so changes do not leak back to the original.
- **`value_counts(dropna=False)` / `nunique(dropna=False)`:** count values and **keep** missing ones visible. This is the only allowed use of the word dropna.
- **`keep_default_na=False, dtype=str`:** read the file exactly as written, with no conversion.
- **`errors="coerce"`:** a value that cannot be read becomes missing instead of crashing.
- **`Int64` versus `int64`:** the capital-I version accepts missing values.
- **`inf`:** the result of a positive number ÷ 0, which is why the ratio is emptied where uploads are 0.
- **`assert condition`:** stops with an error if the condition is false. It is a test written in the notebook.

---

## Part 21. Questions the professor may ask, with answers

**1. Why didn't you fill the missing values?**
Filling invents data. In BI the dashboard must show the real file. A filled population would show a fake number, and a mean-filled earning would change the KPIs. Numeric missing values stay missing, so Power BI ignores them in averages. Text labels get "Unknown", which is visible and honest.

**2. Isn't "Unknown" a kind of filling?**
No. Filling means writing a value that pretends to be real, like the most frequent country. Unknown is a label that says "no information", and the brief allows it. It keeps the 122 channels (12.8% of subscribers) visible in country charts.

**3. Why didn't you delete the rows with missing values?**
Each row is a real channel. Deleting the 122 rows without a country would remove 2.92 billion subscribers from every total. The brief says: never delete rows because of missing values.

**4. Why only one correction of a value (1970)?**
The rule is: correct only when the logic fits in one sentence. "YouTube started in 2005, so a channel cannot be created in 1970" fits. For the other problems I cannot prove the right value, so I flag them.

**5. Why set 1970 to missing instead of 2005?**
I don't know the real date. 2005 would be a guess, and so would any other year.

**6. How do you know the earnings zeros are not real zeros?**
I don't know it, and that is why I kept them. The evidence: 56 of the 79 have no 30-day views, no channel with earnings lacks 30-day views, and the scatter shows earnings in proportion to 30-day views. So a 0 probably means "nothing to estimate from", but that is not proven. Removing them would raise the average by 8.6%. I keep them in the KPI and add `earnings_all_zero` so the reader can see them.

**7. Why is the flag called `earnings_all_zero` and not "not reported"?**
A name must describe what was measured: the four columns equal 0. "Not reported" is an interpretation I cannot prove.

**8. Why is views per upload empty and not 0 for 43 channels?**
Dividing by 0 has no meaning (it gives infinity). 0 would say "0 views per upload", which is false. The brief says a ratio stays missing when the denominator is 0.

**9. YouTube Movies has views per upload = 0. Isn't that a replacement?**
No. It has 0 views and 1 upload, and 0 ÷ 1 = 0 is the real result. Only the rows with 0 uploads are emptied.

**10. Why didn't you remove the outliers like T-Series?**
They are real channels; the file is a top-995 list, so huge values are expected. Outliers are never deleted, capped or log-transformed in BI. The histogram and the skewness (5.51) document them.

**11. Why no correlation matrix or heatmap?**
They are banned by the brief, and they summarise relations into one coefficient. I used a scatter plot (30-day views versus earnings), which shows every channel and revealed the straight-line pattern.

**12. Why no encoding of categories?**
Encoding (one-hot or label encoding) is for algorithms. Power BI needs the text labels to show them on axes and in filters.

**13. How did you detect corrupted names, and why not fix them?**
The rule is "contains ý or ï¿". I checked it catches all 99 non-ASCII names and misses none. The original letters were lost when the file was saved, so any repair would be guessing a name, which is forbidden.

**14. Why does the file not load in UTF-8? What is cp1252?**
The file contains byte 0xfd, which is invalid at that place in UTF-8. cp1252 is a Windows encoding where 0xfd is ý, and it loads the file. It does not repair names that were already broken.

**15. 30-day views above total views: which one is wrong?**
I can't tell, because I don't know when each column was measured. So both values are kept and the 7 channels are flagged. They weigh 9.6% of the 30-day total, so Power BI can show B16 with and without them.

**16. Why do 495 differences become 290?**
Many differences are the same idea with two names (Gaming and Games). My `same_meaning` dictionary treats those as equal, so 290 real differences remain. The dictionary is my assumption, and the notebook says so.

**17. Why not copy the channel type into the 46 empty categories?**
The columns use different vocabularies, so the copy would create category values that don't exist. A lookup is only allowed when it has no conflicts.

**18. What does `Int64` change? Did it change the values?**
Only the type: the columns become whole numbers that accept missing values. The check compares views row by row (identical), the known populations (identical) and the missing positions (identical).

**19. Why is your age approximate?**
It is 2023 − year, without the month and the day. A channel created in December 2006 is counted as 17 in 2023, even though it was 16 for most of the year.

**20. Why 2023 and not today?**
The data is a 2023 snapshot. Using today would make the age change every time the notebook runs and would not match the data.

**21. What does `errors="coerce"` hide?**
It turns any unreadable date into missing. To be sure it hid nothing, the check proves the 6 missing dates are exactly the 6 rows without a year.

**22. Why is the population not summed?**
It is a country statistic repeated on every channel row, so summing it would count the US population 313 times. Cell [68] showed each country has one consistent value, so use one value per country.

**23. Why did you keep the rank columns you don't use?**
Dropping columns because they look useless is forbidden. They are not wrong, they just come from a bigger external list.

**24. Why no rejected-rows CSV?**
No row is unusable. A missing value or a flag does not make a channel unusable.

**25. How do you prove df_raw was never modified?**
Every function works on `.copy()`. The D.2 assert `df_raw["created_year"].min() == 1970` passes, so the raw table still has the 1970 value that `df_clean` removed.

**26. Why does the CSV show years as 2006.0?**
CSV is text and does not store pandas types. When the file is read back, pandas guesses float because of the empty cells. In Power BI, set the column type to whole number.

**27. Why does this notebook fix each problem right after finding it, when the specification says Step B then Step C?**
This version is built so the link between each problem and its fix is direct: the problem cell, then the decision, then the fix in the next cells. The companion notebook (`notebook/YouTube_Business_Intelligence.ipynb`) follows the specification's order exactly: the whole audit first, then all the functions. The cleaning functions, the decisions and the final CSV are identical in both.

**28. Can the results be generalised to all YouTube channels?**
No. The file contains only the top 995 channels, which is a selected group and not a random sample.

**29. What are the limits of your data?**
- Top channels only.
- Earnings are estimates in unknown units and seem calculated from the 30-day views.
- Unexplained zeros (79) and tiny earnings (40).
- 30-day subscribers missing for 337 channels.
- Country statistics missing for 123.
- 7 view conflicts.
- 99 unreadable names.

**30. What is the difference between a correction and a flag?**
A correction changes a value because a one-sentence rule proves it is impossible (1970), or changes a label or type without changing meaning (Unknown, Int64). A flag adds a True/False column and changes nothing, because I see the problem but cannot prove the right value.

---

## Part 22. Numbers to remember

| Fact | Value |
|---|---|
| Rows / raw columns / clean columns | 995 / 28 / 35 |
| Corrupted names | 99 (16 fully unreadable) |
| Empty category / channel type / country | 46 / 30 / 122 |
| Rows with any country column empty | 123 (Musas, Andorra, is the extra one) |
| Subscribers without country | 2.92 billion, 12.8% |
| Impossible year | 1 (YouTube, 1970) → 6 missing dates after the fix |
| Channels with 0 uploads / 0 views | 43 / 8 |
| Views per upload computed | 952 |
| 30-day views above total | 7, 9.6% of the 30-day total |
| 30-day views missing | 56 |
| All earnings at 0 | 79 (56 without 30-day views, 5 with 0 views) |
| Effect of removing them on average earnings | +8.6% |
| Tiny earnings (0 < yearly < 1) | 40, with 1–20 views in 30 days |
| Yearly/monthly median ratio | 12.00; 9 channels outside 10–14 |
| Category vs channel type | 922 comparable, 495 differ, 290 after my list |
| Whole-number columns stored as float | 10 |
| Channel age | 1 to 18 years, mean 10.3 (53 without the 1970 fix) |
| Subscriber skewness | 5.51 |
