# Three species: plants, deer and wolves

:::{figure} images/deer.jpg
:alt: A stag with antlers standing in a wooded area.
:width: 40%

Deer.
:::

:::{figure} images/deer-2.jpg
:alt: A deer standing among trees.
:width: 40%

A deer in the woods.
:::

:::{figure} images/wolf.jpg
:alt: Close-up of a grey wolf looking at the camera.
:width: 40%

Wolf.
:::

The same ideas work for plants, deer and wolves. First, plants and deer, with $i = 0, 1, 2, \dots, N-1$:

$$
\begin{aligned}
P[i+1] &= P[i] + 0.9\,P[i] - 0.02\,P[i]\,D[i] \\
D[i+1] &= D[i] - 0.075\,D[i] + 0.002\,P[i]\,D[i]
\end{aligned}
$$

Here $P$ is the plant population and $D$ the deer population. The first line has the same shape as the hare equation: plants grow, and deer eating them reduces the total. The second line has the same shape as the lynx equation: deer die off, and eating plants feeds them.

:::{note}
The plants equation on the slide has a stray closing bracket after $P[i]*D[i]$. I've left it out here.
:::

```{mermaid}
flowchart LR
    P((Plant)) -->|"growth"| P
    P -->|"food for deer"| D((Deer))
    D --o|"deer eat plants"| P
    D -->|"death rate"| D
```

## Plants and deer

:::{figure} images/plants-deer-time.png
:alt: A graph of plants in green and deer in blue against time from about 1950 to 2100, both oscillating with regular cycles.

Plants (green) and deer (blue) over time, in hundreds.
:::

:::{figure} images/plants-deer-phase.png
:alt: A closed loop of black dots of deer against plants circling a point in the middle.
:width: 50%

Deer against plants. The populations settle into a closed loop.
:::

## Adding the wolves

Wolves are added to the model part-way through the simulation, at around 2020 on the time axis.

:::{figure} images/wolves-time.png
:alt: A graph of the wolf population in red, zero until about 2020, then jumping to about 5 hundred and slowly growing.

The wolf population, in hundreds.
:::

:::{figure} images/wolves-deer-time.png
:alt: A graph of deer in blue and wolves in red. The deer cycles change after the wolves arrive.

Wolves and deer.
:::

:::{figure} images/three-species-time.png
:alt: A graph of plants in green, deer in blue and wolves in red. The plant swings get larger after the wolves arrive.

Wolves, deer and plants together.
:::

## Directed graph

:::{figure} images/graph-plant-deer-wolf-start.png
:alt: A directed graph with circles for Plant, Deer and Wolf. Plant and Deer are joined by arrows and each has a loop.
:width: 50%

Plants and deer so far. The wolf has no arrows yet.
:::

:::{admonition} Exercise 11: Label the graph
:class: tip
The graph has arrows linking wolves to the other species. Match each of these labels to an arrow: **more plants grow**, **food for deer**, **deer eat plants**, **death rate of deer** and **death rate of wolves**.
:::

::::{admonition} Solution
:class: dropdown
:::{figure} images/graph-plant-deer-wolf.png
:alt: A directed graph of Plant, Deer and Wolf with loops on each and arrows between them.
:width: 50%

The completed graph.
:::

- **More plants grow**: the loop on *Plant*.
- **Food for deer**: the arrow from *Plant* to *Deer*.
- **Deer eat plants**: the arrow ending in a circle, from *Deer* to *Plant*.
- **Death rate of deer**: the loop on *Deer*.
- **Death rate of wolves**: the loop on *Wolf*.
::::

## Three animals

The video below, *How Wolves Change Rivers*, is shown at this point in the talk.

:::{iframe} https://www.youtube.com/embed/ysa5OBhXz-Q
:width: 100%
:::

*How Wolves Change Rivers.*

:::{admonition} Exercise 12: Describe what is happening
:class: tip
Look at the graphs of plants, deer and wolves over time, and the plot of deer against plants. Describe what is happening, and what changes when the wolves arrive.
:::

::::{admonition} Solution
:class: dropdown
:::{figure} images/three-species-time-ex12.png
:alt: A graph of plants in green, deer in blue and wolves in red over time. The plant swings grow larger after the wolves arrive.

Plants, deer and wolves over time.
:::
:::{figure} images/three-species-phase-ex12.png
:alt: A set of nested loops of deer against plants.
:width: 45%

Deer against plants. The loops drift once the wolves arrive.
:::

Before the wolves arrive, plants and deer cycle in a regular loop. After the wolves arrive, the deer population is held down, the plants rise higher between dips, and the loop of deer against plants moves and widens.
::::

## Do we have enough wolves?

The slide compares two runs of the simulation, each shown as populations over time and as a plot of deer against plants.

:::{figure} images/wolves-scenario-a.png
:alt: A time series of plants, deer and wolves next to a small closed loop of deer against plants.

First scenario: time series and deer against plants.
:::

:::{figure} images/wolves-scenario-b.png
:alt: A time series of plants, deer and wolves with growing swings, next to a loop of deer against plants that spirals outward.

Second scenario: the swings grow much larger.
:::

