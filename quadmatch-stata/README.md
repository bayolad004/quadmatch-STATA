# quadmatch (Stata)

**Quadratic-match temporal disaggregation for Stata**

`quadmatch` converts lower-frequency time-series data into higher-frequency
series using a quadratic-match temporal disaggregation procedure. It supports
sum and average aggregation constraints.

This is the Stata implementation of the Python package
[`quadmatch`](https://github.com/bayolad004/quadmatch).

## Availability

The Stata command is published through the Statistical Software Components
(SSC) archive.

Install the SSC version from within Stata:

```stata
ssc install quadmatch
help quadmatch
```

Alternatively, install the GitHub-hosted version:

```stata
net install quadmatch, ///
    from("https://raw.githubusercontent.com/bayolad004/quadmatch-stata/main")
```

The GitHub installation command assumes that the repository's default branch
is named `main`.

## Supported conversions

| Input frequency | Supported output frequencies |
|---|---|
| Annual | Quarterly, monthly, weekly |
| Quarterly | Monthly, weekly |
| Monthly | Weekly |

## Aggregation methods

- `method(sum)` preserves the low-frequency total across the generated
  high-frequency observations. This is suitable for flow variables.
- `method(average)` preserves the low-frequency average. This is suitable
  for rates, ratios and index levels.

The default is `method(sum)`.

## Examples

Annual to quarterly:

```stata
import excel "my_data.xlsx", firstrow clear
quadmatch fdi gdp, datevar(year) to(quarterly) method(sum) clear
```

Annual to monthly:

```stata
quadmatch fdi gdp, datevar(year) to(monthly) method(average) clear
```

Annual to weekly, using Sundays:

```stata
quadmatch fdi gdp, datevar(year) to(weekly) weekday(SUN) clear
```

Quarterly to monthly:

```stata
quadmatch x, datevar(qdate) from(quarterly) to(monthly) clear
```

Monthly to weekly:

```stata
quadmatch x, datevar(mdate) from(monthly) to(weekly) clear
```

## Options

| Option | Description |
|---|---|
| `datevar(varname)` | Numeric variable containing the source-period dates. |
| `to(frequency)` | Output frequency: `quarterly`, `monthly` or `weekly`. |
| `from(frequency)` | Input frequency: `annual` (default), `quarterly` or `monthly`. |
| `method(string)` | Aggregation constraint: `sum` (default) or `average`. `avg` and `mean` are accepted aliases for `average`. |
| `weekday(string)` | Weekday for weekly output, e.g. `SUN`, `MON` or `WED`. |
| `newdate(name)` | Name of the generated date variable. Defaults to `date`. |
| `clear` | Allows replacement of data in memory when Stata detects unsaved changes. |

## Data requirements and notes

- Requires Stata 17 or later.
- The date variable must be numeric and correspond to the specified input
  frequency. Annual data should use calendar years; quarterly and monthly
  dates should use Stata `%tq` and `%tm` dates. Daily `%td` dates are also
  accepted and converted to the requested source frequency.
- Source periods must be consecutive, with no gaps or repeated dates.
- At least three source observations are required.
- Missing values in the series being disaggregated are not permitted.
- The command replaces the dataset in memory with the disaggregated data.
  Save the original data first if you need to retain it.
- Weekly output counts vary with the calendar and selected weekday.

## Author

**Muili Hamid Adebayo**

## License

MIT License. See [LICENSE](LICENSE).

## Related implementation

Python implementation: <https://github.com/bayolad004/quadmatch>

## Citation and distribution

The Stata implementation is distributed through SSC. The GitHub repository
provides the source files, documentation and release history. Please cite
and acknowledge the software when using it in research.
