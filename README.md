<div align="center">

# Social Media Advertising Analytics

**A Python notebook and Power BI report for exploring campaign, channel, audience, and conversion performance.**

![Power BI](https://img.shields.io/badge/Power%20BI-Report-F2C811?style=for-the-badge&logo=powerbi&logoColor=111111)
![Python](https://img.shields.io/badge/Python-EDA-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Preparation-150458?style=for-the-badge&logo=pandas&logoColor=white)
![License](https://img.shields.io/github/license/Sohila-Khaled-Abbas/Social-Media-Advertising-Dashboard?style=for-the-badge)

[Power BI report](PowerBI/Social_Media_Advertising.pbix) · [Python notebook](PythonScripts/Data_Cleaning_and_Exploration.ipynb) · [Screenshots](Screenshots/)

</div>

---

## Project overview

This project explores a social-media advertising dataset through an initial Python data-preparation notebook and a Power BI report. The analytical focus is campaign performance, channel comparisons, audience segments, conversion rate, and return on investment.

## Report views

| View | Analytical focus |
| --- | --- |
| Campaign overview | Summary of the campaign records and headline measures |
| Campaign performance | Compare campaign-level metrics |
| Channel performance | Explore differences across advertising channels |
| Audience segmentation | Review audience and demographic patterns |

## Python workflow

The notebook currently performs the following steps:

1. Load a local CSV file named Social_Media_Advertising.csv.
2. Inspect rows, column types, and missing values.
3. Convert the acquisition-cost field from formatted currency text to numeric.
4. Parse the campaign date and convert ROI to a numeric value.
5. Create an additional Total_Spend field for exploration.
6. Plot ROI distributions, campaign counts, and conversion-rate comparisons.
7. Export a cleaned CSV for use in the report workflow.

**Metric definition check:** the notebook derives Total_Spend by multiplying Acquisition_Cost by Clicks. Confirm what Acquisition_Cost represents in the original dataset before interpreting this derived column as actual advertising spend. It should not be treated as a validated financial measure without that definition check.

## Repository contents

| Path | Description |
| --- | --- |
| PowerBI/Social_Media_Advertising.pbix | Power BI report |
| PythonScripts/Data_Cleaning_and_Exploration.ipynb | Data inspection and preparation notebook |
| Screenshots/ | Dashboard screenshots |
| README.md | Project documentation |

## Dataset setup

The source CSV is not committed in this repository. Place the dataset file in the repository root using the exact name Social_Media_Advertising.csv before running the notebook.

The notebook was prepared against a campaign dataset described as covering 2022. Confirm the dataset version and its field definitions before comparing results with other sources.

## Run the notebook

Install the notebook dependencies in a Python environment:

    python -m pip install pandas numpy matplotlib seaborn jupyter

Launch Jupyter from the repository root and open the notebook in PythonScripts. The relative CSV path will then resolve to the root-level dataset file.

## Open the Power BI report

Open PowerBI/Social_Media_Advertising.pbix in Power BI Desktop. Refresh or reconfigure the source connection if the report requests a data file path.

## Interpretation notes

This is a portfolio analytics exercise. The metrics describe the selected dataset and the calculations implemented in the notebook/report; they do not represent verified performance for a real advertiser. Validate the source schema, currency, attribution window, and definitions of acquisition cost, spend, ROI, and conversion before using results for business decisions.

## License

See the LICENSE file for the repository's license terms.
