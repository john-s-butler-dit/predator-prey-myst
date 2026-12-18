# Putting predator and prey together

## Predicting future hare populations with lynx

The hares need one more term: some of them are eaten by the lynx. The more lynx there are, and the more hares there are for them to find, the more hares are eaten.

$$
H_{\text{future}} = H + r_{\text{birth}}\, H - r_{\text{eat}}\, L\, H
$$

## Predicting future lynx populations with hares

The lynx also gain a term: they are fed by the hares they catch.

$$
L_{\text{future}} = L - r_{\text{death}}\, L + r_{\text{food}}\, L\, H
$$

## Predicting many years in the future, a year at a time

Putting both together, each year's populations come from the previous year's:

$$
\begin{aligned}
H_{\text{future}} &= H + \left(r_{\text{birth}}\, H - r_{\text{eat}}\, H\, L\right) \\
L_{\text{future}} &= L + \left(-r_{\text{death}}\, L + r_{\text{food}}\, H\, L\right)
\end{aligned}
$$

The same model as a directed graph. A normal arrow means "helps", an arrow ending in a circle means "reduces", and a loop is a rate acting on a species itself.

```{mermaid}
flowchart LR
    H((Hare)) -->|"birth rate"| H
    H -->|"food rate"| L((Lynx))
    L --o|"eat rate"| H
    L -->|"death rate"| L
```

:::{note}
I redrew this graph from slides 39 and 40. The labels follow the "Label the graph" exercise below, but check the arrow directions against the original deck.
:::

:::{admonition} Exercise 7: Label the graph
:class: tip
The graph has four arrows and four labels: **birth rate**, **death rate**, **food rate** and **eat rate**. Match each label to an arrow.
:::

:::{admonition} Solution
:class: dropdown
- **Birth rate**: the loop on *Hare*.
- **Death rate**: the loop on *Lynx*.
- **Food rate**: the arrow from *Hare* to *Lynx*. Hares feed the lynx.
- **Eat rate**: the arrow ending in a circle, from *Lynx* to *Hare*. Lynx eating hares reduces the hare population.
:::

## The predator and prey equations

:::{figure} images/hare-equation-diagram-full.png
:alt: Annotated diagram of the hare population equation, with a growth term and an eat term.
:width: 70%

The hare equation, with the eaten-by-lynx term.
:::

:::{figure} images/lynx-equation-diagram-full.png
:alt: Annotated diagram of the lynx population equation, with a death term and a food term.
:width: 70%

The lynx equation, with the fed-by-hares term.
:::

With numbers (birth rate $0.2$, eat rate $0.005$, death rate $0.1$, food rate $0.002$):

$$
\begin{aligned}
H_{\text{future}} &= H + 0.2\,H - 0.005\,H\,L \\
L_{\text{future}} &= L - 0.1\,L + 0.002\,L\,H
\end{aligned}
$$

## Exercise 8: Predicting three years

:::{admonition} Exercise 8: Predicting three years
:class: tip
Starting from 60 hares and 30 lynx, work out one year at a time. Remember to use the *current* values of both populations in each step.

| Year | Hare population | Lynx population |
|:---:|:---:|:---:|
| 0 | 60 | 30 |
| 1 | | |
| 2 | | |
| 3 | | |
:::

:::{admonition} Solution
:class: dropdown
| Year | Hare population | Lynx population |
|:---:|:---|:---|
| 0 | 60 | 30 |
| 1 | $60+0.2(60)-0.005(60)(30)=63$ | $30-0.1(30)+0.002(30)(60)=30.6$ |
| 2 | $63+0.2(63)-0.005(63)(30.6)=65.9$ | $30.6-0.1(30.6)+0.002(30.6)(63)=31.3$ |
| 3 | $65.9+0.2(65.9)-0.005(65.9)(31.3)=68.8$ | $31.3-0.1(31.3)+0.002(31.3)(65.9)=32.4$ |

The slides round by hand to one decimal place, so some values differ from an exact calculation by about 0.1. For example, Year 2 works out at 65.96 hares and 31.40 lynx.
:::

## Exercise 9: Plotting three years

:::{admonition} Exercise 9: Plotting three years
:class: tip
Plot both populations from Exercise 8 against the year.
:::

::::{admonition} Solution
:class: dropdown
:::{figure} images/predator-prey-plot-3-years.png
:alt: A graph with hares in green rising slowly from 60 and lynx in red rising slowly from 30 over years 0 to 3.
:width: 60%

Hares (green) and lynx (red) for years 0 to 3.
:::

::::

## Exercise 10: Plotting hares against lynx

:::{admonition} Exercise 10: Plotting hares and lynx
:class: tip
Plot each year's lynx population against that year's hare population, so that each year becomes one point.
:::

::::{admonition} Solution
:class: dropdown
:::{figure} images/phase-plot-3-years.png
:alt: A graph of lynx population against hare population with four points close together moving up and to the right.
:width: 50%

Lynx against hares for years 0 to 3. The cross marks the point where the two populations balance.
:::

::::

## Predator and prey over 100 years

Running the model for 100 years gives repeating cycles. The hare population peaks first and the lynx peak follows it.

:::{figure} images/populations-100-years.png
:alt: A graph of lynx in red and hares in green over 100 years, both oscillating with growing swings.
:width: 70%

Hares and lynx over 100 years.
:::

Plotted as lynx against hares, the cycles trace a spiral around the balance point:

:::{figure} images/phase-plot-100-years.png
:alt: A spiral of black dots of lynx population against hare population, circling a cross in the middle.
:width: 55%

Lynx against hares over 100 years.
:::

The animation below steps through the real 1895 to 1935 data, with the two time series on the left and the hare and lynx populations plotted against each other on the right.

:::{figure} images/hare-lynx-orbit.gif
:alt: Animation of hare and lynx populations over time, with the two population curves on the left and a path of lynx against hares on the right.
:width: 70%

Hare and lynx populations, 1895 to 1935, plotted over time and against each other.
:::

