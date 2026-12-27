[![View on DataHub](https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25)](https://datahub.io/core/euribor)

For seven years, until 2022, European banks that lent to each other got back less than they lent. The three-month Euribor, the rate behind many euro-area mortgages and loans, was below zero, then rose to about 4% by the end of 2023. Monthly Euribor rates, what big European banks pay to borrow euros without collateral, for terms from one week to a year, since 1999, from the European Money Markets Institute.

## Data

Data is taken from [euribor-rates.eu](https://www.euribor-rates.eu/en/euribor-rates-by-year/), which republishes the rates set by the European Money Markets Institute (EMMI).

EMMI [defines Euribor](https://www.emmi-benchmarks.eu/benchmarks/euribor/) as the rate at which banks in current and former EU and European Free Trade Association countries could borrow wholesale funds in euros without collateral. It now works the rate out from banks' actual deals where there are enough of them. The text below, from euribor-rates.eu, describes the older one, an average of banks' quotes:

> Euribor is short for Euro Interbank Offered Rate. The Euribor rates are based on the interest rates at which a a panel of European banks borrow funds from one another. In the calculation, the highest and lowest 15% of all the quotes collected are eliminated. The remaining rates will be averaged and rounded to three decimal places. Euribor is determined and published at about 11:00 am each day, Central European Time.
> When Euribor is being mentioned it is often referred to as THE Euribor, like there’s only 1 Euribor interest rate. This is not correct, since there are in fact 5 different Euribor rates, all with different maturities (until november 1st 2013, there were 15 maturities).

### Data folder

All files in directory `data` are using the following naming convention pattern:

```text
euribor-{maturity}-{granularity}.csv
```

For instance, you can have

```text
euribor-1w-weekly.csv
euribor-1m-monthly.csv
euribor-10m-monthly.csv
...
```

`w` means `week(s)` and `m` means `months` for the maturity section

The columns are the same for all csv files.

There are four of them:

- `date` is the date for the rate value. It follows by convention ISO 8601 formatting and is the first working day of the month
- `rate` is the Euribor Benchmark rate. It uses percentage (%)
- `granularity` repeats the last part of the file name. Every file, including those marked `weekly`, holds one rate a month: `weekly` there means only that the loan's term is counted in weeks.
- `maturity_level` express the same information you have in file naming convention. Until November 2013 there were 15 maturities, then 8, and since December 2018 only 5: 1 week and 1, 3, 6 and 12 months. The files for the other maturities stop at those dates.

The oldest data are from January 1999; the two-week and three-week rates start on 15 October 2001, so October 2001 has two rows in every file, and their rows before that are blank.

## Preparation

This package includes a python script `scripts/scrap_euribor.py` that executes the process of creating the euribor data at `data/` folder, also `scripts/` folder contains `requirements.txt` file, and workflow looks like this:

```bash
pip install -r scripts/requirements.txt
python scripts/scrap_euribor.py
```

## Automation

Up-to-date (auto-updates every month) euribor dataset could be found on the datahub.io: https://datahub.io/core/euribor

## License

This Data Package is licensed by its maintainers under the [Public Domain Dedication and License PDDL](http://opendatacommons.org/licenses/pddl/1.0).

Refer to the [terms of use](https://www.euribor-rates.eu/en/disclaimer/) of the source dataset for any specific restrictions on using these data in a public or commercial product. You should also be aware that this data comes indirectly from [http://www.emmi-benchmarks.eu/euribor-org/euribor-rates.html](http://www.emmi-benchmarks.eu/euribor-org/euribor-rates.html).
The source's terms say that republishing or commercial use beyond personal use needs written permission from its owner, MetaQuotes Ltd, and from the rights holders where that applies.
