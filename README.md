# LinkedIn job postings, November 2026: 10,000-job sample and statistics for 41 countries

A random sample of 10,000 public LinkedIn job postings published in November 2026, with country, seniority, industry, salary (where listed) and the technologies each description names. It comes with six summary tables computed from all 8.1 million postings [LinkFetch](https://linkfetch.io/?utm_source=github&utm_medium=dataset&utm_campaign=jobs-sample-2026-11) collected for that month: postings, salaries, top hiring companies, industries, cities and job titles in 41 countries.

Most public LinkedIn jobs datasets date from 2023 or 2024. This one is recent, and the method and limits are written down below.

## Files

| File | Rows | What it holds |
|---|---|---|
| `data/linkedin_jobs_sample.csv` | 10,000 | One row per job posting |
| `data/country_summary.csv` | 41 | Postings, distinct roles, companies, share of postings with a salary |
| `data/country_salaries.csv` | 51 | 25th percentile, median and 75th percentile of listed pay, by country, currency and period |
| `data/country_top_companies.csv` | 615 | Top 15 hiring companies per country |
| `data/country_top_industries.csv` | 410 | Top 10 industries per country |
| `data/country_top_cities.csv` | 410 | Top 10 cities per country |
| `data/country_top_job_titles.csv` | 492 | Top 12 job titles per country |

## Columns in `linkedin_jobs_sample.csv`

| Column | Filled | Notes |
|---|---|---|
| `job_id`, `job_url` | 100% | LinkedIn job id and public link (a posting may have closed since) |
| `title`, `company_name`, `location` | 100% | As written on the posting |
| `company_id` | 98% | LinkedIn company id |
| `data/country_code` | 100% | ISO 3166-1 alpha-2 |
| `seniority` | 100% | Often `not_applicable`: that is what LinkedIn shows |
| `employment_type` | 100% | full_time, part_time, contract, internship, temporary, volunteer, other |
| `industries` | 99% | LinkedIn industry names |
| `posted_date` | 100% | UTC |
| `salary_min`, `salary_max`, `salary_currency`, `salary_period` | 13% | Only when the posting lists pay |
| `applicant_count` | 6% | One snapshot, at the time we read the page. `applicant_count_capped` is true when LinkedIn showed a cap such as "over 200" |
| `first_seen_date` | 100% | When LinkFetch first saw the job |
| `technologies` | 15% | Which of 30 named technologies the description mentions, separated by `; ` |
| `description_chars` | 100% | Length of the description in characters |

Full descriptions are left out on purpose: they are the employers' text and can hold recruiters' contact details.

## Method and limits

- **Sample:** chosen at random by a hash of the job id, from postings with a LinkedIn post date in November 2026 (UTC). Known job boards and reposters are excluded.
- **Summary tables:** every posting collected for November 2026, as of 13 December 2026, with the same job boards excluded. Company rankings also leave out staffing firms. Only countries with at least 15,000 postings are included.
- These are postings LinkFetch collected, not LinkedIn's own total.
- A multi-city or reposted role counts once per posting. Use `distinct_roles` when you want roles.
- Salaries are as the employer entered them. A few are clearly wrong (16 or 10,000,000 a year), so filter before averaging.
- `technologies` is a word match on the description. It means the posting names the tool, not that the company runs it. SAP can appear in non-technical roles.
- The sample is one month, so it can't show a trend.

## Ideas

- Predict salary from title, location, seniority and industry
- Compare which technologies are asked for together
- Normalize messy job titles, or classify them into job families
- Compare pay transparency between countries

## Corrections

- **18 December 2026:** some salary currencies were labelled wrong and are now fixed. Chinese pay was marked JPY instead of CNY, and Brazilian, Mexican and New Zealand pay in local currency was marked USD. The amounts did not change. 193 of the 10,000 sample rows and the Brazil, China, Mexico, Philippines and United States rows of `country_salaries.csv` are affected. If you downloaded the files before this date, download them again.

## Licence

The six `country_*.csv` tables are LinkFetch's own statistics, licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): use them anywhere, with a link to [linkfetch.io](https://linkfetch.io/linkedin-job-statistics?utm_source=github&utm_medium=dataset&utm_campaign=jobs-sample-2026-11). The rows in `linkedin_jobs_sample.csv` describe public postings that belong to their publishers; they are shared for research and education, and CC BY does not cover them. Want a row removed? Write to info@linkfetch.io.

Not affiliated with, endorsed by or sponsored by LinkedIn.

## Need more than a sample?

- [The same dataset on Kaggle](https://www.kaggle.com/datasets/fuatfc/linkedin-job-postings-2026-41-countries), ready for notebooks
- [The same dataset on Hugging Face](https://huggingface.co/datasets/fuatfc/linkedin-job-postings-2026), for `datasets.load_dataset`
- [linkfetch-sdk](https://github.com/ffucucuoglu/linkfetch-sdk): search live postings from TypeScript or Node.js
- [linkfetch-sdk for Python](https://github.com/ffucucuoglu/linkfetch-python): the same from Python and pandas
- [LinkedIn jobs dataset](https://linkfetch.io/linkedin-jobs-dataset?utm_source=github&utm_medium=dataset&utm_campaign=jobs-sample-2026-11): daily Parquet or CSV files, with descriptions
- [LinkedIn job statistics by country](https://linkfetch.io/linkedin-job-statistics?utm_source=github&utm_medium=dataset&utm_campaign=jobs-sample-2026-11): updated monthly, free to read
- [LinkedIn MCP server](https://linkfetch.io/mcp/claude?utm_source=github&utm_medium=dataset&utm_campaign=jobs-sample-2026-11): query the same jobs from Claude, Cursor or any AI agent

**Cite as:** LinkFetch (2026). *LinkedIn job postings, November 2026.* https://linkfetch.io/linkedin-jobs-dataset

## Quick start

```python
import pandas as pd

jobs = pd.read_csv('https://raw.githubusercontent.com/ffucucuoglu/linkedin-jobs-dataset/main/data/linkedin_jobs_sample.csv')
jobs.technologies.dropna().str.split('; ').explode().value_counts().head(10)
```

A worked example is in [`starter.ipynb`](starter.ipynb).
