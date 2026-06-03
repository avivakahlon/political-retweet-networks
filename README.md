# Ideological Homophily and Structural Processes in Political Retweet Networks

**Aviva Kahlon | DACSS 790N: Network Inference | University of Massachusetts Amherst | May 2026**

## Overview

This project investigates the structural and ideological factors that shape retweet behavior in political social networks using Exponential Random Graph Models (ERGMs) and a Separable Temporal ERGM (STERGM). Data come from a political retweet network collected around the 2010 U.S. midterm elections.

## Key Finding

Same-ideology users are approximately **45x more likely** to retweet one another than cross-ideology pairs, holding structural factors constant. 98% of all retweets occur within ideology groups.

## Data

Publicly available from the [Network Data Repository](http://networkrepository.com) (Rossi & Ahmed, 2015). The dataset contains 18,470 Twitter users and 61,157 directed retweet interactions collected September 14 to November 1, 2010. Node ideology labels are derived from retweet behavior toward known political actors (Conover et al., 2011).

To reproduce: download `soc-political-retweet.edges` and `soc-political-retweet.node_labels` from the Network Data Repository and place them in the project directory before rendering the `.qmd` file.

## Methods

- Nested ERGMs built stepwise (null → reciprocity → homophily → popularity → triadic closure)
- STERGM separating tie formation from tie persistence across two time periods
- Analysis subnetwork: users with 10+ interactions (2,163 nodes, 21,998 edges)
- Tools: R (`ergm`, `tergm`, `igraph`, `ggplot2`)

## Results Summary

| Hypothesis | Term | Estimate | Result |
|---|---|---|---|
| H1: Ideological Homophily | Nodematch (Ideology) | 3.82*** | Supported |
| H2: Reciprocity | Mutual | 0.99*** | Supported |
| H3: Triadic Closure | GWESP | 0.75*** | Supported |
| H4: Popularity | GW Degree | -3.83*** | Counter to expectations |

## Visualizations

**Political Retweet Network**
![Network Plot](network_plot.png)

**Model Fit Improvement (AIC)**
![AIC Plot](aic_plot.png)

**ERGM Coefficient Plot (Full Model)**
![Coefficient Plot](coef_plot.png)

**Degree Distribution**
![Degree Distribution](degree_dist.png)

## References

Conover, M.D., Gonçalves, B., Flammini, A., and Menczer, F. (2011). Political polarization on Twitter. *Proceedings of the International AAAI Conference on Web and Social Media.*

Rossi, R.A. and Ahmed, N.K. (2015). The Network Data Repository with Interactive Graph Analytics and Visualization. AAAI. http://networkrepository.com

