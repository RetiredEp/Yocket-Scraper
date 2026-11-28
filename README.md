# Yocket admissions profile scraper

A Python data-collection prototype built for a graduate admissions project. Selenium opens Yocket in Chrome, applies a set of admissions filters and reads profile cards. pandas writes the collected rows to CSV. The selectors target a particular version of Yocket's interface.

## Data and output

The script records name, intake year and semester, university, course, GRE, IELTS and TOEFL. Missing test scores start at `-1`. Cleanup closes the browser and writes `yocket_profiles_new.csv` in the working directory, including partial results collected before an error. Running it again can overwrite that file.

The checked-in `yocket_profiles_admits.csv` also has a `Status` column. The current script does not write that column. Its export has a different schema from the seven-feature training CSV used by the [admission predictor](https://github.com/RetiredEp/graduate_admission_predictor).

## Local setup

Use Python 3.11+ with a compatible Chrome and ChromeDriver. In a virtual environment, run:

```sh
python -m pip install -r requirements.txt
```

In [the scraper](yocket_profiles_scraping.py), replace the machine-specific ChromeDriver path and read your own authorized login number from private configuration. The script contains a literal phone number. It prompts for an OTP in the terminal, but the automated OTP submission is commented out. Complete verification in the visible browser during the pause.

With permission to collect the intended data, run `python yocket_profiles_scraping.py` from the directory where you want the CSV. The original filter sequence targets admitted US computer-science applicants for the 2025 intake. Fixed-position selectors and fixed load-more counts can stop early when the page or available results change.

Use synthetic or de-identified examples for sharing. The repository's sample export contains names alongside admissions information.
