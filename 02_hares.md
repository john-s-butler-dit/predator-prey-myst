# Mathematics: modelling the hares

## Hare population simulation

To make a computational model of a hare population, some assumptions and simplifications must be made. Here we make two:

1. Hares have no predators.
2. Hares have unlimited food.

We can now move from the real world to the simulation.

## Predicting one year in the future

To predict the future hare population from the current one we need a **birth rate**, the amount the hare population will increase per year. A simple formula using multiplication and addition then gives:

> current population plus the birth rate times current population

$$
H_{\text{future}} = H + r_{\text{birth}}\, H
$$

The slides use a birth rate of $0.2$:

$$
H_{\text{future}} = H + 0.2\,H
$$

:::{figure} images/hare-equation-diagram.png
:alt: Annotated diagram of the hare population equation: future hare population equals current hare population plus growth rate times hare population.
:width: 70%

The hare population equation, annotated.
:::

:::{figure} images/handwritten-notes.png
:alt: Handwritten notes with three panels: A hare population, B lynx population and C hare-lynx interaction, each with equations and a sketch graph.

Summary notes for the whole model. Panel A covers the hares, panel B the lynx and panel C the interaction between them.
:::

Panel A of the notes, in symbols, where $H_c$ is the current and $H_F$ the future hare population:

$$
r_{\text{growth}} = \text{births} - \text{deaths},\qquad
\text{change} = r_{\text{growth}}\, H_c,\qquad
H_F = H_c + \text{change}
$$

## Exercise 1: Predicting three years

:::{admonition} Exercise 1: Predicting three years
:class: tip
The hare population in Year 0 is 60. Apply the formula three times to get the population in Year 3.

$$
H_{\text{future}} = H + 0.2\,H
$$

| Year | Hare population |
|:---:|:---:|
| 0 | 60 |
| 1 | |
| 2 | |
| 3 | |
:::

:::{admonition} Solution
:class: dropdown
| Year | Hare population |
|:---:|:---|
| 0 | 60 |
| 1 | $60 + 0.2(60) = 72$ |
| 2 | $72 + 0.2(72) = 86$ |
| 3 | $86 + 0.2(86) = 103$ |

The slides round each answer to a whole number of hares.
:::

## Exercise 2: Plotting three years

:::{admonition} Exercise 2: Plotting three years
:class: tip
Plot the four populations from Exercise 1 against the year.
:::

::::{admonition} Solution
:class: dropdown
:::{figure} images/hare-plot-3-years.png
:alt: A graph of hare population against year with points at 60, 72, 86 and 103 for years 0 to 3.
:width: 60%

Hare population for years 0 to 3.
:::

::::

## Exercise 3: Predicting 100 years

:::{admonition} Exercise 3: Predicting 100 years
:class: tip
The axis of the graph runs to Year 100. Keep applying the formula and see where the population ends up.
:::

:::{admonition} Solution
:class: dropdown
The population grows by the same percentage every year, so it grows exponentially. The slide marks the Year 100 population as about **4 billion** hares.

Applying the formula 100 times without rounding gives $60\times 1.2^{100}\approx 5.0\times 10^9$, about 5 billion. Either way, the number is far larger than any real hare population could be, because the model assumes unlimited food and no predators.
:::

