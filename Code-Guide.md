The primary goal of your coding style should be **clarity**. We want other people and your future self to be able to easily understand what you wrote.

LJ Ristovska wrote a nice [language-agnostic programming guide](https://rawcdn.githack.com/cornell-seere/lab-information/522ad77d4dbd28959b4a17f3df55014f987bd427/files/coding-for-economists.pdf).

### Language-specific style
- Stata
    - We generally should follow the [Gentzkow and Shapiro Stata style guide](https://github.com/gslab-econ/ra-manual/wiki/Stata), with the following exceptions:
    * We do not use their `save_data` or `mmerge` commands.
- Julia
    - We follow the [JuliaPraxis style guide](https://github.com/JuliaPraxis) and [QuantEcon style guide](https://github.com/QuantEcon/lecture-source-jl/blob/master/style.md).

### General naming convention
- Variables and functions/programs should be underscore separated: `clean_birds` not `cleanBirds` nor `CleanBirds`

#### Variables
- Variable names should be descriptive: `state_fips` not `sfps`, `gas_flare_rate` not `gf_rate`

#### Functions/programs (Stata name for a function)
- Function and program names should be verbs describing what they do: `clean_birds` not `bird_cleaning` nor `bird_cleaner`