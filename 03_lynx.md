# Modelling the lynx

## Lynx population simulation

To make a mathematical model of a lynx population, we make one assumption:

1. Lynx have no food.

We can now move from the real world to the simulation.

## Predicting one year in the future

To predict the future lynx population from the current one we need a **death rate**, the amount the lynx population will decrease per year. The formula is:

> current population minus the death rate times current population

$$
L_{\text{future}} = L - r_{\text{death}}\, L
$$

The slides use a death rate of $0.1$:

$$
L_{\text{future}} = L - 0.1\,L
$$

:::{figure} images/lynx-equation-diagram.png
:alt: Annotated diagram of the lynx population equation: future lynx population equals current lynx population minus death rate times lynx population.
:width: 70%

The lynx population equation, annotated.
:::

Panel B of the handwritten notes (see [](02_hares.md)) gives the same model in symbols, where $L_c$ is the current and $L_F$ the future lynx population:

$$
r_{\text{death}} = \text{deaths} - \text{births},\qquad
\text{change} = r_{\text{death}}\, L_c,\qquad
L_F = L_c - \text{change}
$$

## Exercise 4: Predicting three years

:::{admonition} Exercise 4: Predicting three years
:class: tip
The lynx population in Year 0 is 30. Apply the formula three times.

$$
L_{\text{future}} = L - 0.1\,L
$$

| Year | Lynx population |
|:---:|:---:|
| 0 | 30 |
| 1 | |
| 2 | |
| 3 | |
:::

:::{admonition} Solution
:class: dropdown
| Year | Lynx population |
|:---:|:---|
| 0 | 30 |
| 1 | $30 - 0.1(30) = 27$ |
| 2 | $27 - 0.1(27) = 24$ |
| 3 | $24 - 0.1(24) = 22$ |

The slides round each answer to a whole number of lynx.
:::

## Exercise 5: Plotting three years

:::{admonition} Exercise 5: Plotting three years
:class: tip
Plot the four populations from Exercise 4 against the year.
:::

::::{admonition} Solution
:class: dropdown
:::{figure} images/lynx-plot-3-years.png
:alt: A graph of lynx population against year with points at 30, 27, 24 and 22 for years 0 to 3, declining slowly.
:width: 60%

Lynx population for years 0 to 3.
:::

::::

## Exercise 6: Predicting 100 years

:::{admonition} Exercise 6: Predicting 100 years
:class: tip
Keep applying the formula out to Year 100.
:::

:::{admonition} Solution
:class: dropdown
The population falls by the same percentage every year, which is exponential decay. The slide marks Year 100 as "All gone".

Without rounding, $30\times 0.9^{100}\approx 0.0008$, which is less than one lynx. The lynx die out because the model gives them nothing to eat.
:::

