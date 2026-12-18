# Data Scraping

This project uses Python, Selenium, and pandas to scrape country population data from [Worldometer](https://www.worldometers.info/world-population/population-by-country/).

The scraped results are stored in `Population_by_country.csv`, containing 234 countries and territories.

## Repository contents

- `enock_msuya.ipynb` - Jupyter notebook containing the scraping workflow.
- `Population_by_country.csv` - Population data extracted by the notebook.

## Dataset

The CSV file has the following columns:

| Column | Description |
| --- | --- |
| `Country name` | Country or territory name |
| `Population` | Population value from Worldometer |

Example:

```csv
Country name,Population
India,"1,428,627,663"
China,"1,425,671,352"
United States,"339,996,563"
```

Population values are text strings containing thousands separators and should be cleaned and converted to numeric values before numerical analysis.

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- Google Chrome
- ChromeDriver compatible with the installed Chrome version
- Python packages:
  - `selenium`
  - `pandas`

Install the Python packages with:

```bash
pip install selenium pandas jupyter
```

## Usage

1. Install Chrome and download the matching ChromeDriver.
2. Open `enock_msuya.ipynb` in Jupyter.
3. Update `chrome_path` in the notebook to the ChromeDriver location on your machine.
4. Run the notebook cells to scrape the page and export the data.

The data export step creates `Population_by_country.csv` in the notebook's current directory.

## Notes

- The source website and its page structure may change, so XPath selectors may need updating.
- The notebook uses the current population data available on the source at the time it is run.
- Scraped data should be checked against the source for accuracy and reuse restrictions before publication or production use.
