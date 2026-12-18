# quadmatch (Stata)
# quadmatch (Stata)

[![SSC Published](https://img.shields.io/badge/SSC-Published-success)](https://ideas.repec.org/c/boc/bocode/q.html)
[![Stata](https://img.shields.io/badge/Stata-17%2B-blue)](https://www.stata.com/)
[![Version](https://img.shields.io/badge/version-0.2.2-orange)]
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![GitHub Downloads](https://img.shields.io/github/downloads/bayolad004/quadmatch-STATA/v0.2.2/quadmatch-stata-github-ready.zip?label=Downloads&logo=github)](https://github.com/bayolad004/quadmatch-STATA/releases/tag/v0.2.2)
[![GitHub Stars](https://img.shields.io/github/stars/bayolad004/quadmatch-STATA?style=social)](https://github.com/bayolad004/quadmatch-STATA/stargazers)
[![GitHub Release](https://img.shields.io/github/v/release/bayolad004/quadmatch-STATA)](https://github.com/bayolad004/quadmatch-STATA/releases)
**Quadratic-match temporal disaggregation for Stata**

`quadmatch` converts lower-frequency time-series data into higher-frequency series using a quadratic-match temporal disaggregation procedure. It supports both **sum and average aggregation constraints**, making it useful for transforming economic, financial and other time-series data.

This is the Stata implementation of the [`quadmatch` Python package](https://github.com/bayolad004/quadmatch).

## Availability

The Stata command is published through the **Statistical Software Components (SSC)** archive.

### Installation from SSC

Install directly within Stata:

```stata
ssc install quadmatch
help quadmatch
```

### Installation from GitHub

Alternatively, install the GitHub-hosted version:

```stata
net install quadmatch, ///
    from("https://raw.githubusercontent.com/bayolad004/quadmatch-STATA/main/quadmatch-stata")
```

The GitHub installation command assumes that the repository's default branch is `main`.

## Supported conversions

| Input frequency | Supported output frequencies |
|---|---|
| Annual | Quarterly, monthly, weekly |
| Quarterly | Monthly, weekly |
| Monthly | Weekly |

## Aggregation methods

`quadmatch` supports two aggregation constraints:

- **`method(sum)`**: Preserves the low-frequency total across the generated high-frequency observations. Suitable for flow variables such as expenditure, investment and trade flows.
- **`method(average)`**: Preserves the low-frequency average. Suitable for rates, ratios, index levels and other variables where average preservation is appropriate.

The default aggregation method is `sum`.

The command also accepts `avg` and `mean` as aliases for `average`.

## Examples

### 1. Annual to quarterly

```stata
import excel "my_data.xlsx", firstrow clear

quadmatch fdi gdp, ///
    datevar(year) ///
    to(quarterly) ///
    method(sum) clear
```

### 2. Annual to monthly

```stata
quadmatch fdi gdp, ///
    datevar(year) ///
    to(monthly) ///
    method(average) clear
```

### 3. Annual to weekly, using Sundays

```stata
quadmatch fdi gdp, ///
    datevar(year) ///
    to(weekly) ///
    weekday(SUN) clear
```

### 4. Quarterly to monthly

```stata
quadmatch x, ///
    datevar(qdate) ///
    from(quarterly) ///
    to(monthly) clear
```

### 5. Monthly to weekly

```stata
quadmatch x, ///
    datevar(mdate) ///
    from(monthly) ///
    to(weekly) clear
```

## Command syntax

```stata
quadmatch varlist [if] [in], ///
    datevar(varname) ///
    to(frequency) ///
    [from(frequency) method(string) weekday(string) ///
    newdate(name) clear]
```

## Options

| Option | Description |
|---|---|
| `datevar(varname)` | Numeric variable containing the source-period dates. |
| `to(frequency)` | Output frequency: `quarterly`, `monthly` or `weekly`. |
| `from(frequency)` | Input frequency: `annual` (default), `quarterly` or `monthly`. |
| `method(string)` | Aggregation constraint: `sum` (default) or `average`. `avg` and `mean` are accepted aliases. |
| `weekday(string)` | Weekday for weekly output, e.g. `SUN`, `MON` or `WED`. |
| `newdate(name)` | Name of the generated date variable. Defaults to `date`. |
| `clear` | Allows replacement of data in memory when Stata detects unsaved changes. |

## Data requirements and notes

- Requires **Stata 17 or later**.
- The date variable must be numeric and correspond to the specified input frequency.
- Annual data should use calendar years.
- Quarterly and monthly dates should use Stata `%tq` and `%tm` date formats, respectively.
- Daily `%td` dates are also accepted and converted to the requested source frequency.
- Source periods must be consecutive, with no gaps or repeated dates.
- At least three source observations are required.
- Missing values in the series being disaggregated are not permitted.
- The command replaces the dataset in memory with the disaggregated data. Save the original data first if you need to retain it.
- Weekly output counts vary with the calendar and selected weekday.

## Citation and distribution

If you use `quadmatch` in academic research, please acknowledge the software and cite the package as follows:

**Muili, H. A. (2026).** *quadmatch: Quadratic-match temporal disaggregation for Stata*. Statistical Software Components (SSC), Boston College.

The package is distributed through:

- **SSC Archive:** Install using `ssc install quadmatch`.
- **GitHub:** [bayolad004/quadmatch-STATA](https://github.com/bayolad004/quadmatch-STATA).
- **Python implementation:** [bayolad004/quadmatch](https://github.com/bayolad004/quadmatch).

## Download and repository statistics

Repository activity and download statistics can be monitored through GitHub.

To view repository traffic:

1. Open the [quadmatch-STATA repository](https://github.com/bayolad004/quadmatch-STATA).
2. Select **Insights**.
3. Open **Traffic**.
4. Review repository views, unique visitors, clones and unique cloners.

GitHub provides aggregate statistics rather than the identities of individual visitors or downloaders. If downloadable release assets are published, GitHub also displays the number of downloads for each asset.

SSC distribution is separate from GitHub. GitHub traffic statistics should not be interpreted as total SSC downloads.

## Author

**Muili Hamid Adebayo**  
Independent Researcher

## License

MIT License. See [LICENSE](LICENSE) for details.
