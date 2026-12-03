# SIR modelling with conmat

## Introduction: What is an SIR model?

SIR (Susceptible, Infected, Recovered) models, sometimes known as
[compartmental
models](https://en.wikipedia.org/wiki/Compartmental_models_in_epidemiology),
are a mathematical modelling technique used to understand facets of an
epidemic. They can help answer questions like:

- What is the duration of an epidemic?
- What is the total number of infected people?
- How does the disease spread?
- What is the reproductive number?
- What is the impact of a public health intervention?

The **SIR** refers to the number of:

- S: *s*usceptible
- I: *i*nfected
- R: *r*ecovered / *r*emoved

people at a given time point. We can model how these numbers change at
each time step, based on initial population numbers, and other
parameters like how infection spreads (is it more likely to infect
younger or older people?),

## An SIR Model with homogenous mixing

We start with a complicated version of a relatively simple model: an
age-stratified SIR Model, but with all age groups acting exactly the
same.

We will use five age groups, each in 15 year age bands with a final 60+
group, and turn these into a `conmat_population` object. This is an
object that knows which columns represent age and population, which is
used by other functions within `conmat`.

``` r

homogeneous_population <- data.frame(
  age = seq(0, 60, by = 15),
  population = rep(100, times = 5)
) |>
  as_conmat_population(
    age = age,
    population = population
  )

homogeneous_population
#> # A tibble: 5 × 2 (conmat_population)
#>  - age: age
#>  - population: population
#>     age population
#>   <dbl>      <dbl>
#> 1     0        100
#> 2    15        100
#> 3    30        100
#> 4    45        100
#> 5    60        100
```

Then, we extrapolate these into a set of contact matrices, which we can
construct using `setting_prediction_matrix`. We set these as matrices of
1 - the contact rate is homogenous and exactly the same.

``` r

age_breaks <- c(seq(0, 60, by = 15), Inf)
n_age_groups <- length(age_breaks) - 1
mat_ones <- matrix(1, nrow = n_age_groups, ncol = n_age_groups)

# Relative number of contacts between individuals in 2 age categories
# Think of as P(contact)
homogeneous_contact <- setting_prediction_matrix(
  home = mat_ones,
  work = mat_ones,
  school = mat_ones,
  other = mat_ones,
  age_breaks = age_breaks
)

homogeneous_contact
#> 
#> ── Setting Prediction Matrices ─────────────────────────────────────────────────
#> A list of matrices containing the model predicted contact rate between ages in
#> each setting.
#> There are 5 age breaks, ranging 0-60+ years, with a regular 15 year interval
#> • home: a 5x5 <matrix>
#> • work: a 5x5 <matrix>
#> • school: a 5x5 <matrix>
#> • other: a 5x5 <matrix>
#> • all: a 5x5 <matrix>
#> ℹ Access each <matrix> with `x$name`
#> ℹ e.g., `x$home`
```

Similarly, we construct a set of transmission matrices, which provide
the probability of transmission for each age group, using
`transmission_probability_matrix`. These all have the same transmission
probability. We use 0.09 so that, with five groups and four settings,
the stratified model has the same transmission parameter
($`\beta = 1.8`$) as the non-stratified model below.

``` r

mat_09 <- matrix(0.09, nrow = n_age_groups, ncol = n_age_groups)
transmission_matrix <- transmission_probability_matrix(
  home = mat_09,
  work = mat_09,
  school = mat_09,
  other = mat_09,
  age_breaks = age_breaks
)

transmission_matrix
#> 
#> ── Transmission Probability Matrices ───────────────────────────────────────────
#> A list of matrices, each <matrix> containing the relative probability of
#> individuals in a given age group infecting an individual in another age group,
#> for that setting.
#> There are 5 age breaks, ranging 0-60+ years, with a regular 15 year interval
#> • home: a 5x5 <matrix>
#> • work: a 5x5 <matrix>
#> • school: a 5x5 <matrix>
#> • other: a 5x5 <matrix>
#> ℹ Access each <matrix> with `x$name`
#> ℹ e.g., `x$home`
```

We also need to set up our population structures. We’ll have all the S
states, then I, then R. Since we’re using `deSolve` to solve this
system, we need to make sure this order stays the same throughout!

``` r

S0 <- rep(999, times = n_age_groups)
I0 <- rep(1, times = n_age_groups)
R0 <- rep(0, times = n_age_groups)
initial_condition <- c(S0, I0, R0)
names(initial_condition) <- paste(
  rep(c("S0", "I0", "R0"), each = n_age_groups),
  age_breaks[1:n_age_groups],
  sep = "_"
)

initial_condition
#>  S0_0 S0_15 S0_30 S0_45 S0_60  I0_0 I0_15 I0_30 I0_45 I0_60  R0_0 R0_15 R0_30 
#>   999   999   999   999   999     1     1     1     1     1     0     0     0 
#> R0_45 R0_60 
#>     0     0
```

For an SIR model, we need to compute the *force of infection*, which is
``` math
\lambda(t) = \beta I(t).
```
The $`\beta`$ term is the product of the probability of infection given
contact, and the probability of contact, for which we can use the
matrices we have just defined:

``` r

parameters <- list(
  "transmission_matrix" = transmission_matrix,
  "homogeneous_contact" = homogeneous_contact,
  "gamma" = 1,
  "s_indexes" = 1:n_age_groups,
  "i_indexes" = (n_age_groups + 1):(2 * n_age_groups),
  "r_indexes" = (2 * n_age_groups + 1):(3 * n_age_groups)
)

parameters
#> $transmission_matrix
#> 
#> ── Transmission Probability Matrices ───────────────────────────────────────────
#> A list of matrices, each <matrix> containing the relative probability of
#> individuals in a given age group infecting an individual in another age group,
#> for that setting.
#> There are 5 age breaks, ranging 0-60+ years, with a regular 15 year interval
#> • home: a 5x5 <matrix>
#> • work: a 5x5 <matrix>
#> • school: a 5x5 <matrix>
#> • other: a 5x5 <matrix>
#> ℹ Access each <matrix> with `x$name`
#> ℹ e.g., `x$home`
#> 
#> $homogeneous_contact
#> 
#> ── Setting Prediction Matrices ─────────────────────────────────────────────────
#> A list of matrices containing the model predicted contact rate between ages in
#> each setting.
#> There are 5 age breaks, ranging 0-60+ years, with a regular 15 year interval
#> • home: a 5x5 <matrix>
#> • work: a 5x5 <matrix>
#> • school: a 5x5 <matrix>
#> • other: a 5x5 <matrix>
#> • all: a 5x5 <matrix>
#> ℹ Access each <matrix> with `x$name`
#> ℹ e.g., `x$home`
#> 
#> $gamma
#> [1] 1
#> 
#> $s_indexes
#> [1] 1 2 3 4 5
#> 
#> $i_indexes
#> [1]  6  7  8  9 10
#> 
#> $r_indexes
#> [1] 11 12 13 14 15
```

Now we construct a function for the age structured SIR model, to pass to
deSolve. This calculates the force of infection for each setting.

``` r

age_structured_sir <- function(time, state, parameters) {
  # Calculate the force of infection for each setting:
  # unstructured SIR beta is age_group_n / pop_n

  N_by_age <- map_dbl(
    .x = parameters$s_indexes,
    .f = function(i) {
      current_indexes_to_sum <- c(
        parameters$s_indexes[i],
        parameters$i_indexes[i],
        parameters$r_indexes[i]
      )
      sum(state[current_indexes_to_sum])
    }
  )

  # normalise by the age population
  N_infected_by_age <- state[parameters$i_indexes] / N_by_age

  # functional method for takign the product of two matrices
  product <- function(transmission, contact) {
    map2(transmission, contact, `*`)
  }

  age_normalise <- function(beta) {
    # matrix multiply by infected and normalise by age population
    map(beta, function(beta) {
      beta %*% N_infected_by_age
    })
  }

  lambdas <- tibble(
    setting = names(parameters$transmission_matrix),
    transmission_matrix = parameters$transmission_matrix,
    homogeneous_contact = parameters$homogeneous_contact[1:4]
  ) %>%
    mutate(
      beta = product(transmission_matrix, homogeneous_contact),
      lambda = age_normalise(beta)
    )

  # Combine them all into one term for ease of computation
  lambda_total <- Reduce("+", lambdas$lambda)

  # Don't forget to normalise your infection rate by the population!
  dSdt <- -lambda_total * state[parameters$s_indexes]

  dIdt <- lambda_total * state[parameters$s_indexes] -
    parameters$gamma * state[parameters$i_indexes]

  dRdt <- parameters$gamma * state[parameters$i_indexes]

  return(
    list(
      c(
        dSdt,
        dIdt,
        dRdt
      )
    )
  )
}
```

Then we solve the ODE like so:

``` r

times <- seq(0, 20, by = 0.1)
homogeneous_soln <- ode(
  y = initial_condition,
  times = times,
  func = age_structured_sir,
  parms = parameters
)

# Have to convert ode output to a data frame to do any plotting
homogeneous_soln <- as.data.frame(homogeneous_soln) %>% as_tibble()
```

Now, let’s compare this to an SIR model with no stratification - as in,
no age groups:

``` r

parameters_sir <- c("beta" = 1.8, "gamma" = 1)
initial_condition_sir <- c("S" = 4995, "I" = 5, "R" = 0)

sir <- function(time, state, parameters) {
  N <- sum(state)
  lambda_total <- parameters["beta"] * state["I"]
  dSdt <- -lambda_total / N * state["S"]
  dIdt <- parameters["beta"] / N * state["S"] * state["I"] - parameters["gamma"] * state["I"]
  dRdt <- parameters["gamma"] * state["I"]

  return(list(c(dSdt, dIdt, dRdt)))
}

sir_soln <- ode(
  y = initial_condition_sir,
  times = times,
  func = sir,
  parms = parameters_sir
)

sir_soln <- as_tibble(as.data.frame(sir_soln))
```

``` r

ungrouped_structure <- sir_soln %>%
  pivot_longer(cols = -time)

# we are going to tidy up ODE output a few times, so wrap it into a function:
tidy_ode <- function(ode_soln) {
  ode_soln %>%
    pivot_longer(cols = -time) %>%
    mutate(parent_state = substr(name, 1, 1)) %>%
    group_by(time, parent_state) %>%
    summarise(value = sum(value)) %>%
    ungroup() %>%
    rename(name = parent_state)
}

# For the stratified model, we have to add up all the age categories together for a fair comparison.
grouped_structure <- tidy_ode(homogeneous_soln)
#> `summarise()` has regrouped the output.
#> ℹ Summaries were computed grouped by time and parent_state.
#> ℹ Output is grouped by time.
#> ℹ Use `summarise(.groups = "drop_last")` to silence this message.
#> ℹ Use `summarise(.by = c(time, parent_state))` for per-operation grouping
#>   (`?dplyr::dplyr_by`) instead.

combined_solutions <- bind_rows(
  "non_structured" = ungrouped_structure,
  "age_structured" = grouped_structure,
  .id = "type"
) %>%
  mutate(
    name = factor(name, levels = c("S", "I", "R"))
  )

combined_solutions
#> # A tibble: 1,206 × 4
#>    type            time name     value
#>    <chr>          <dbl> <fct>    <dbl>
#>  1 non_structured   0   S     4995    
#>  2 non_structured   0   I        5    
#>  3 non_structured   0   R        0    
#>  4 non_structured   0.1 S     4994.   
#>  5 non_structured   0.1 I        5.42 
#>  6 non_structured   0.1 R        0.520
#>  7 non_structured   0.2 S     4993.   
#>  8 non_structured   0.2 I        5.87 
#>  9 non_structured   0.2 R        1.08 
#> 10 non_structured   0.3 S     4992.   
#> # ℹ 1,196 more rows
```

Now let’s plot these two models approaches - the age structure and the
non age structured:

``` r

gg_combined_solutions <- ggplot(
  combined_solutions,
  aes(x = time, y = value, colour = name, linetype = type)
) +
  geom_line() +
  labs(x = "Time", y = "Value", colour = "State", linetype = "Model")

gg_combined_solutions
```

![](sir-model_files/figure-html/plot-both-models-1.png)

Voila! These lines are the same! We can double check this by plotting
them as facets:

``` r

gg_combined_solutions + facet_wrap(~type)
```

![](sir-model_files/figure-html/facetted-sir-1.png)

So, we have successfully collapsed our stratified model down to the
non-stratified model, which is a great sense check for every time you
write out a complicated model.

## Comparison to other age matrices

Now that we’ve established an age-structured SIR model, we can repeat
the process with `conmat` matrices. This process is the same as in the
vignette, “Data Sources”.

``` r

world_data <- socialmixr::wpp_age() %>%
  mutate(
    new_lower_age = if_else(lower.age.limit >= 75, 75L, lower.age.limit)
  ) %>%
  group_by(new_lower_age, country, year) %>%
  summarise(
    population = sum(population)
  )
#> Warning: `wpp_age()` was deprecated in socialmixr 0.6.0.
#> Pass population data directly via the {.arg survey_pop} argument instead.
#> ℹ The underlying {.pkg wpp2017} data is also outdated; use {.pkg wpp2024} from
#>   GitHub for more recent data.
#> This warning is displayed once per session.
#> Call `lifecycle::last_lifecycle_warnings()` to see where this warning was
#> generated.
#> `summarise()` has regrouped the output.
#> ℹ Summaries were computed grouped by new_lower_age, country, and year.
#> ℹ Output is grouped by new_lower_age and country.
#> ℹ Use `summarise(.groups = "drop_last")` to silence this message.
#> ℹ Use `summarise(.by = c(new_lower_age, country, year))` for per-operation
#>   grouping (`?dplyr::dplyr_by`) instead.
germany_2015 <- age_population(
  data = world_data,
  location_col = country,
  location = "Germany",
  age_col = new_lower_age,
  year_col = year,
  year = 2015
)

germany_2015
#> # A tibble: 16 × 6 (conmat_population)
#>  - age: lower.age.limit
#>  - population: population
#>    new_lower_age country  year population lower.age.limit upper.age.limit
#>            <int> <chr>   <int>      <dbl>           <dbl>           <dbl>
#>  1             0 Germany  2015    3517800               0               4
#>  2             5 Germany  2015    3507779               5               9
#>  3            10 Germany  2015    3693474              10              14
#>  4            15 Germany  2015    4101901              15              19
#>  5            20 Germany  2015    4571184              20              24
#>  6            25 Germany  2015    5213301              25              29
#>  7            30 Germany  2015    5058402              30              34
#>  8            35 Germany  2015    4782027              35              39
#>  9            40 Germany  2015    5190881              40              44
#> 10            45 Germany  2015    6805444              45              49
#> 11            50 Germany  2015    6920702              50              54
#> 12            55 Germany  2015    5998415              55              59
#> 13            60 Germany  2015    5091795              60              64
#> 14            65 Germany  2015    4216896              65              69
#> 15            70 Germany  2015    4225748              70              74
#> 16            75 Germany  2015    8812050              75              79
```

Now let’s construct a non-homogenous contact matrix, and transmission
probability matrix from the data we have on Germany.

``` r

age_breaks_socialmixr <- c(seq(0, 60, by = 15), Inf)

germany_contacts <- extrapolate_polymod(
  population = germany_2015,
  age_breaks = age_breaks_socialmixr
)

n_finite_states <- length(age_breaks_socialmixr) - 1
socialmixr_matrix <- matrix(0.1761765,
  nrow = n_finite_states,
  ncol = n_finite_states
)

transmission_matrix <- transmission_probability_matrix(
  home = socialmixr_matrix,
  work = socialmixr_matrix,
  school = socialmixr_matrix,
  other = socialmixr_matrix,
  age_breaks = age_breaks_socialmixr
)

parameters <- list(
  "transmission_matrix" = transmission_matrix,
  "homogeneous_contact" = germany_contacts,
  "gamma" = 1,
  "s_indexes" = 1:n_finite_states,
  "i_indexes" = (n_finite_states + 1):(2 * n_finite_states),
  "r_indexes" = (2 * n_finite_states + 1):(3 * n_finite_states)
)

S0 <- germany_2015 %>%
  mutate(
    age_group = cut(lower.age.limit,
      breaks = age_breaks_socialmixr,
      right = FALSE
    )
  ) %>%
  group_by(age_group) %>%
  summarise(population = sum(population), .groups = "drop") %>%
  pull(population)
I0 <- rep(1, times = n_finite_states)
R0 <- rep(0, times = n_finite_states)
initial_condition <- c(S0, I0, R0)
names(initial_condition) <- paste(
  rep(c("S0", "I0", "R0"), each = n_finite_states),
  age_breaks_socialmixr[1:n_finite_states],
  sep = "_"
)
```

Then, similar to above, we solve the ODE

``` r

times <- seq(0, 100, by = 0.1)
germany_soln <- ode(
  y = initial_condition,
  times = times,
  func = age_structured_sir,
  parms = parameters
)

# Have to convert ode output to a data frame to do any plotting
germany_soln <- as_tibble(as.data.frame(germany_soln))

head(germany_soln)
#> # A tibble: 6 × 16
#>    time     S0_0  S0_15  S0_30  S0_45  S0_60  I0_0 I0_15 I0_30 I0_45 I0_60  R0_0
#>   <dbl>    <dbl>  <dbl>  <dbl>  <dbl>  <dbl> <dbl> <dbl> <dbl> <dbl> <dbl> <dbl>
#> 1   0     1.07e7 1.39e7 1.50e7 1.97e7 2.23e7  1     1     1     1     1    0    
#> 2   0.1   1.07e7 1.39e7 1.50e7 1.97e7 2.23e7  1.10  1.17  1.19  1.27  1.10 0.105
#> 3   0.2   1.07e7 1.39e7 1.50e7 1.97e7 2.23e7  1.22  1.36  1.40  1.58  1.23 0.221
#> 4   0.3   1.07e7 1.39e7 1.50e7 1.97e7 2.23e7  1.36  1.59  1.65  1.94  1.38 0.350
#> 5   0.4   1.07e7 1.39e7 1.50e7 1.97e7 2.23e7  1.51  1.85  1.94  2.35  1.56 0.493
#> 6   0.5   1.07e7 1.39e7 1.50e7 1.97e7 2.23e7  1.70  2.16  2.27  2.82  1.77 0.653
#> # ℹ 4 more variables: R0_15 <dbl>, R0_30 <dbl>, R0_45 <dbl>, R0_60 <dbl>
tail(germany_soln)
#> # A tibble: 6 × 16
#>    time     S0_0  S0_15  S0_30  S0_45  S0_60     I0_0    I0_15    I0_30    I0_45
#>   <dbl>    <dbl>  <dbl>  <dbl>  <dbl>  <dbl>    <dbl>    <dbl>    <dbl>    <dbl>
#> 1  99.5 1527945. 1.31e6 1.41e6 1.66e6 6.64e6 1.19e-20 9.76e-21 1.19e-20 1.44e-20
#> 2  99.6 1527945. 1.31e6 1.41e6 1.66e6 6.64e6 1.11e-20 9.11e-21 1.11e-20 1.35e-20
#> 3  99.7 1527945. 1.31e6 1.41e6 1.66e6 6.64e6 1.04e-20 8.51e-21 1.03e-20 1.26e-20
#> 4  99.8 1527945. 1.31e6 1.41e6 1.66e6 6.64e6 9.67e-21 7.94e-21 9.65e-21 1.17e-20
#> 5  99.9 1527945. 1.31e6 1.41e6 1.66e6 6.64e6 9.03e-21 7.42e-21 9.01e-21 1.10e-20
#> 6 100   1527945. 1.31e6 1.41e6 1.66e6 6.64e6 8.43e-21 6.93e-21 8.41e-21 1.02e-20
#> # ℹ 6 more variables: I0_60 <dbl>, R0_0 <dbl>, R0_15 <dbl>, R0_30 <dbl>,
#> #   R0_45 <dbl>, R0_60 <dbl>

germany_soln_long <- germany_soln %>%
  tidy_ode() %>%
  mutate(type = "age_structured")
#> `summarise()` has regrouped the output.
#> ℹ Summaries were computed grouped by time and parent_state.
#> ℹ Output is grouped by time.
#> ℹ Use `summarise(.groups = "drop_last")` to silence this message.
#> ℹ Use `summarise(.by = c(time, parent_state))` for per-operation grouping
#>   (`?dplyr::dplyr_by`) instead.

germany_soln_long
#> # A tibble: 3,003 × 4
#>     time name         value type          
#>    <dbl> <chr>        <dbl> <chr>         
#>  1   0   I            5     age_structured
#>  2   0   R            0     age_structured
#>  3   0   S     81707799     age_structured
#>  4   0.1 I            5.83  age_structured
#>  5   0.1 R            0.540 age_structured
#>  6   0.1 S     81707798.    age_structured
#>  7   0.2 I            6.79  age_structured
#>  8   0.2 R            1.17  age_structured
#>  9   0.2 S     81707796.    age_structured
#> 10   0.3 I            7.91  age_structured
#> # ℹ 2,993 more rows
```

``` r

gg_germany_sir <- ggplot(
  germany_soln_long,
  aes(x = time, y = value / sum(initial_condition), colour = name)
) +
  geom_line() +
  labs(x = "Time", y = "Proportion")

gg_germany_sir
```

![](sir-model_files/figure-html/germany-sir-plot-1.png)

Let’s compare to the Prem matrices. The source data has 16 five-year age
classes. To keep this vignette quick, we aggregate it to the same five
age classes used for the `conmat` matrix. Contacts with people in each
broader age group are summed, while the contact rates of participants in
that group are averaged using the German population as weights.

``` r

collapse_contact_matrix <- function(contact_matrix, population, age_breaks) {
  source_ages <- seq(0, 75, by = 5)
  broad_group <- cut(source_ages,
    breaks = age_breaks,
    labels = FALSE,
    right = FALSE
  )

  # Rows are contact ages: total the contacts received by each broad group.
  contacts_by_age_to <- rowsum(contact_matrix, broad_group, reorder = FALSE)

  # Columns are participant ages: take a population-weighted mean.
  vapply(
    seq_len(max(broad_group)),
    function(group) {
      in_group <- broad_group == group
      drop(contacts_by_age_to[, in_group, drop = FALSE] %*%
        population[in_group] / sum(population[in_group]))
    },
    numeric(nrow(contacts_by_age_to))
  )
}

prem_germany_contact_matrices <- lapply(
  prem_germany_contact_matrices,
  collapse_contact_matrix,
  population = germany_2015$population,
  age_breaks = age_breaks_socialmixr
)

prem_germany_contact_matrices <- as_setting_prediction_matrix(
  prem_germany_contact_matrices,
  age_breaks = age_breaks_socialmixr
)

prem_germany_contact_matrices
#> 
#> ── Setting Prediction Matrices ─────────────────────────────────────────────────
#> A list of matrices containing the model predicted contact rate between ages in
#> each setting.
#> There are 5 age breaks, ranging 0-60+ years, with a regular 15 year interval
#> • home: a 5x5 <matrix>
#> • work: a 5x5 <matrix>
#> • school: a 5x5 <matrix>
#> • other: a 5x5 <matrix>
#> • all: a 5x5 <matrix>
#> ℹ Access each <matrix> with `x$name`
#> ℹ e.g., `x$home`
```

So we go through a similar process, setting up parameters, and solving
the ODE

``` r

parameters_prem <- list(
  "transmission_matrix" = transmission_matrix,
  "homogeneous_contact" = prem_germany_contact_matrices,
  "gamma" = 1,
  "s_indexes" = 1:n_finite_states,
  "i_indexes" = (n_finite_states + 1):(2 * n_finite_states),
  "r_indexes" = (2 * n_finite_states + 1):(3 * n_finite_states)
)

prem_soln <- ode(
  y = initial_condition,
  times = times,
  func = age_structured_sir,
  parms = parameters_prem
)

# Have to convert ode output to a data frame to do any plotting
prem_soln <- as_tibble(as.data.frame(prem_soln))

tail(prem_soln)
#> # A tibble: 6 × 16
#>    time     S0_0    S0_15    S0_30  S0_45  S0_60    I0_0   I0_15   I0_30   I0_45
#>   <dbl>    <dbl>    <dbl>    <dbl>  <dbl>  <dbl>   <dbl>   <dbl>   <dbl>   <dbl>
#> 1  99.5 7073463. 5157173. 5888990. 1.07e7 1.93e7 2.05e-4 3.00e-4 3.47e-4 4.17e-4
#> 2  99.6 7073463. 5157173. 5888990. 1.07e7 1.93e7 1.98e-4 2.90e-4 3.35e-4 4.03e-4
#> 3  99.7 7073463. 5157173. 5888990. 1.07e7 1.93e7 1.92e-4 2.81e-4 3.24e-4 3.89e-4
#> 4  99.8 7073463. 5157173. 5888990. 1.07e7 1.93e7 1.85e-4 2.71e-4 3.13e-4 3.76e-4
#> 5  99.9 7073463. 5157173. 5888990. 1.07e7 1.93e7 1.79e-4 2.62e-4 3.03e-4 3.64e-4
#> 6 100   7073463. 5157173. 5888990. 1.07e7 1.93e7 1.73e-4 2.53e-4 2.92e-4 3.52e-4
#> # ℹ 6 more variables: I0_60 <dbl>, R0_0 <dbl>, R0_15 <dbl>, R0_30 <dbl>,
#> #   R0_45 <dbl>, R0_60 <dbl>
```

``` r

germany_aggregated <- tidy_ode(germany_soln)
#> `summarise()` has regrouped the output.
#> ℹ Summaries were computed grouped by time and parent_state.
#> ℹ Output is grouped by time.
#> ℹ Use `summarise(.groups = "drop_last")` to silence this message.
#> ℹ Use `summarise(.by = c(time, parent_state))` for per-operation grouping
#>   (`?dplyr::dplyr_by`) instead.

# For the stratified model, we have to add up all the age categories together for a fair comparison.
prem_aggregated <- tidy_ode(prem_soln)
#> `summarise()` has regrouped the output.
#> ℹ Summaries were computed grouped by time and parent_state.
#> ℹ Output is grouped by time.
#> ℹ Use `summarise(.groups = "drop_last")` to silence this message.
#> ℹ Use `summarise(.by = c(time, parent_state))` for per-operation grouping
#>   (`?dplyr::dplyr_by`) instead.

conmat_prem_soln <- bind_rows(
  conmat = germany_aggregated,
  prem = prem_aggregated,
  .id = "type"
) %>%
  mutate(name = factor(name, levels = c("S", "I", "R")))

head(conmat_prem_soln)
#> # A tibble: 6 × 4
#>   type    time name         value
#>   <chr>  <dbl> <fct>        <dbl>
#> 1 conmat   0   I            5    
#> 2 conmat   0   R            0    
#> 3 conmat   0   S     81707799    
#> 4 conmat   0.1 I            5.83 
#> 5 conmat   0.1 R            0.540
#> 6 conmat   0.1 S     81707798.
tail(conmat_prem_soln)
#> # A tibble: 6 × 4
#>   type   time name    value
#>   <chr> <dbl> <fct>   <dbl>
#> 1 prem   99.9 I     1.29e-3
#> 2 prem   99.9 R     3.36e+7
#> 3 prem   99.9 S     4.81e+7
#> 4 prem  100   I     1.25e-3
#> 5 prem  100   R     3.36e+7
#> 6 prem  100   S     4.81e+7
```

``` r

ggplot(conmat_prem_soln, aes(x = time, y = value, colour = type)) +
  geom_line() +
  labs(x = "Time", y = "Value", colour = "Model") +
  facet_wrap(~name, nrow = 1)
```

![](sir-model_files/figure-html/plot-conmat-prem-1.png)

These are really different, but we have to be careful about why. The
contact matrices might refer to the same quantity, but if we dive a
little deeper, we find out that might not be the case…

### Calculating reproductive number - R0

To fairly compare a dynamic disease model that differs *only* by it’s
contact matrices, it’s important to remember that the $`(i,j)`$th
element of one of these matrices is the *relative* number of contacts
between individuals of age $`i`$ and age $`j`$. But, what the number is
relative to might be different, and this will lead to different basic
reproduction numbers, which will give misleading model conclusions.

At this point, it is important to point out the two definitions of a
next generation matrix.

1.  The next generation of the offspring distribution assuming infinite
    lifetime, which probabilists will be used to, and
2.  The number of newly infected individuals over the course of one
    generation of infections, which infectious diseases modellers will
    be used to.

`conmat` calculates the first of these in it’s functions (such as
`generate_ngm`), hence why the arguments to these functions have no
concept of an infectious period (which is analogous to ‘death’ in a
branching process).

Following the approach of Diekmann, Heesterbrook and Roberts (2009), one
can think of the NGM generated by `conmat` as only the transmissions
term of Equation 2.9. So, to ensure both models have the same value of
$`R_0`$, we can multiply each matrix by a scaling factor to give a
target $`R_0`$.

To target $`R_0=1.5`$ for example,

``` r

calculate_R0 <- function(multiplier, transmission_matrices, contact_matrices) {
  total_matrix <- transmission_matrices$home * contact_matrices$home +
    transmission_matrices$work * contact_matrices$work +
    transmission_matrices$school * contact_matrices$school +
    transmission_matrices$other * contact_matrices$other

  abs(Re(eigen(total_matrix * multiplier)$values[1]) - 1.5)
}

scaling_factor <- function(contact_matrix) {
  optimize(
    f = calculate_R0,
    interval = c(0.001, 5),
    transmission_matrices = transmission_matrix,
    contact_matrices = contact_matrix
  )
}

scaling_factor_prem <- scaling_factor(prem_germany_contact_matrices)
scaling_factor_socialmixr <- scaling_factor(germany_contacts)

scaling_factor_prem$minimum
#> [1] 1.024195
scaling_factor_socialmixr$minimum
#> [1] 0.6039029
```

We can adjust our contact matrices with these factors, and then our R0s
will be the same, meaning that the only difference between the two
models should be differences in the contact matrices.

``` r

prem_germany_contact_matrices <- lapply(prem_germany_contact_matrices, `*`, scaling_factor_prem$minimum)
germany_contacts <- lapply(germany_contacts, `*`, scaling_factor_socialmixr$minimum)

parameters$homogeneous_contact <- germany_contacts
germany_soln <- ode(
  y = initial_condition,
  times = times,
  func = age_structured_sir,
  parms = parameters
)

parameters$homogeneous_contact <- prem_germany_contact_matrices
prem_soln <- ode(
  y = initial_condition,
  times = times,
  func = age_structured_sir,
  parms = parameters
)

germany_aggregated <- tidy_ode(as_tibble(as.data.frame(germany_soln)))
#> `summarise()` has regrouped the output.
#> ℹ Summaries were computed grouped by time and parent_state.
#> ℹ Output is grouped by time.
#> ℹ Use `summarise(.groups = "drop_last")` to silence this message.
#> ℹ Use `summarise(.by = c(time, parent_state))` for per-operation grouping
#>   (`?dplyr::dplyr_by`) instead.
prem_aggregated <- tidy_ode(as_tibble(as.data.frame(prem_soln)))
#> `summarise()` has regrouped the output.
#> ℹ Summaries were computed grouped by time and parent_state.
#> ℹ Output is grouped by time.
#> ℹ Use `summarise(.groups = "drop_last")` to silence this message.
#> ℹ Use `summarise(.by = c(time, parent_state))` for per-operation grouping
#>   (`?dplyr::dplyr_by`) instead.

conmat_prem_soln <- bind_rows(
  conmat = germany_aggregated,
  prem = prem_aggregated,
  .id = "type"
) %>%
  mutate(name = factor(name, levels = c("S", "I", "R")))
```

``` r

library(scales)
#> 
#> Attaching package: 'scales'
#> The following object is masked from 'package:purrr':
#> 
#>     discard
conmat_prem_soln %>%
  filter(time <= 50) %>%
  ggplot(aes(x = time, y = value, colour = type)) +
  geom_line() +
  facet_wrap(~name,
    ncol = 1,
    scales = "free_y",
    labeller = labeller(
      name = c(
        S = "Susceptible",
        I = "Infected",
        R = "Recovered"
      )
    )
  ) +
  scale_y_continuous(
    labels = label_number(scale_cut = cut_si("")),
    n.breaks = 3
  ) +
  scale_colour_brewer(palette = "Dark2") +
  labs(x = "Time", y = "Population", colour = "Model") +
  theme_minimal()
```

![](sir-model_files/figure-html/unnamed-chunk-2-1.png)

So now we have as fair of a comparison of the two matrices as we will
get, and yet, there are significant differences in the dynamics of the
two models.
