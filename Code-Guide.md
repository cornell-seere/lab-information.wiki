The primary goal of your coding style should be **clarity**. We want other people and your future self to be able to easily understand what you wrote.

LJ Ristovska wrote a nice [language-agnostic programming guide](https://rawcdn.githack.com/cornell-seere/lab-information/522ad77d4dbd28959b4a17f3df55014f987bd427/files/coding-for-economists.pdf).

### Language-specific style
- Stata
    - We generally should follow the [Gentzkow and Shapiro Stata style guide](https://github.com/gslab-econ/ra-manual/wiki/Stata), with the following exceptions:
    * We do not use their `save_data` or `mmerge` commands.
- Julia
    - We follow the [JuliaPraxis style guide](https://github.com/JuliaPraxis) and [QuantEcon style guide](https://github.com/QuantEcon/lecture-source-jl/blob/master/style.md).

### General naming convention


#### Variables
- Variable names should be lowercase:
    - :ok: county_fips
    - :x: County_FIPS, CountyFIPS, CountyFips, countyFIPS
- Variable names should be descriptive: 
    - :ok: state_fips, gas_flare_rate
    - :x: sfps, gf_rate
- Variable names should be underscore separated unless they are short and it is clear:
    - :ok: unemployment_rate_over_65, aqilevel, aqi_level
    - :x: unemploymentrateover65
- Prefer clarity to brevity
    - :ok: state_fips
    - :x: s_fips
- Prefer specificity to generality
    - :ok: nightlights_luminosity
    - :x: nightlights
- Be consistent
    - :ok: county_fips, state_fips
    - :x: county_fips, fips_state

#### Functions/programs (Stata name for a function)
- Function and program names should be verbs describing what they do
    - :ok: clean_birds
    - :x: bird_cleaning, bird_cleaner
- Function names should be lowercase:
    - :ok: clean_birds_data
    - :x: CleanBirdsData, Clean_Birds_Data, cleanBirdsData
- Function names should be underscore separated unless they are short and it is clear:
    - :ok: analyze_nightlights_birds, cleanbirds
    - :x: analyze_nightlights_birds
- Prefer clarity to brevity
    - :ok: clean_birds
    - :x: cln_brds
- Prefer specificity to generality
    - :ok: analyze_nightlights_birds
    - :x: analyze_data
- Be consistent
    - :ok: clean_nightlights_data, clean_birds_data
    - :x: clean_data_birds, clean_nightlights_data

#### Spacing

- Use one space before and after a single binary operator or a comparator.
    - :ok: `this + that`, `this | that`, `a >= 0`
    - :x: `this +that`, `this|that`, `a>=0`
    - Spacing around `^`, `/`, or `*` is optional.
  
- Use a space after a comma
    - :ok: run_regressions(data, fixed_effects)
    - :x: run_regressions(data,fixed_effects)
  
- Do not use a space after a unary operator or `%` when used to force a type.
    - :ok: `negative_id = -id`
    - :x: `negative_id = - id`

- If you are going to align vertically, prefer to align on the `=`.
- If the left-hand-side name lengths vary greatly in subgroups, align subgroups on the `=`.
- Prefer to split a long line after `=`, `,`, `||`, `&&`. or `(`.