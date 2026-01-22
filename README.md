# Graph-Based Portfolio Construction with Community Dynamics

## Table of Contents
- [Overview](#overview)
- [Data](#data)
- [Methodology](#methodology)
  - [1. Network Construction](#1-network-construction)
  - [2. Community Detection](#2-community-detection)
  - [3. Portfolio Construction](#3-portfolio-construction)
  - [4. Rolling Rebalancing](#4-rolling-rebalancing)
- [Community Analytics](#community-analytics)
  - [Pairwise Stability Analysis](#pairwise-stability-analysis)
  - [Regime Shift Analysis](#regime-shift-analysis)
  - [Community Complexity](#community-complexity)
- [Stress Testing](#stress-testing)
- [Threshold Selection](#threshold-selection)
- [Key Results](#key-results)
- [Limitations](#limitations)
- [Future Extensions](#future-extensions)
- [References](#references)

---

## Overview
This project applies **graph theory and community detection** to portfolio construction and risk analysis.  
Assets are modeled as nodes in a financial network, where edges represent correlation-based dependencies.  
By combining **Minimum Spanning Trees (MST)**, **threshold networks**, and **rolling community analysis**, the project studies how **network structure, regime shifts, and clustering stability** affect portfolio performance and drawdowns.

The primary objective is to:
- Capture **cross-asset dependence** beyond pairwise correlations
- Translate **network communities into portfolio allocations**
- Link **community dynamics to market stress and tail risk**

---

## Data
- Multi-asset universe including:
  - Equities (US, global, sector ETFs)
  - Fixed income
  - Commodities
  - Real estate
- Daily returns aligned across assets
- Rolling-window estimation to avoid look-ahead bias

---

## Methodology

### 1. Network Construction
- Compute rolling correlation matrices from asset returns
- Transform correlations into distances:

  $$
  d_{ij} = \sqrt{2(1 - \rho_{ij})}
  $$

- Construct two network types:
  - **Minimum Spanning Tree (MST)**
    - Preserves the strongest dependencies
    - Ensures a connected and interpretable structure with \(N-1\) edges
  - **Threshold Network**
    - Retains edges with correlation above a fixed threshold
    - Allows analysis of denser and regime-sensitive structures

---

### 2. Community Detection
- Apply **Louvain modularity maximization** to each network
- Communities represent groups of assets with stronger internal co-movement
- Fixed random seed used to ensure reproducibility

---

### 3. Portfolio Construction
Three portfolios are constructed and compared:

- **Cluster-Based Portfolio**
  - Equal risk allocation across communities
  - Inverse-volatility weighting within each cluster
- **Equal-Weight Portfolio**
  - Benchmark strategy
- **Graph-Based Portfolio**
  - Inverse-degree weighting derived from MST centrality

---

### 4. Rolling Rebalancing
- Lookback window: **252 trading days**
- Rebalance frequency: **monthly (21 days)**
- At each rebalance:
  - Re-estimate the network and communities
  - Recompute portfolio weights
  - Store rolling community partitions for later analysis

---

## Community Analytics

### Pairwise Stability Analysis
- Compute **co-clustering frequency** for each asset pair across rolling windows
- Construct a **stability matrix** representing long-run community persistence
- Build a stability-based network to analyze:
  - Node degree (stability strength)
  - Long-run community structure
  - Community-aware network visualizations

<p align="center">
  <img src="images/pic_community.png" width="700">
</p>

---

### Regime Shift Analysis
- Measure similarity between rolling partitions using **Normalized Mutual Information (NMI)**
- Use changes in NMI as a **regime shift indicator**
- Analyze the relationship between:
  - Community instability
  - Portfolio maximum drawdowns

---

### Community Complexity
- Track the **number of detected communities over time**
- Examine how increasing network fragmentation correlates with:
  - Market stress
  - Portfolio drawdowns

---

## Stress Testing
- Evaluate portfolio performance during stressed market regimes (e.g. COVID, inflationary periods)
- Tail-risk-focused analysis including:
  - CVaR at multiple quantiles
  - Worst daily loss
  - Tail volatility
- Benchmark tail behavior against **equal-weight portfolio quantiles**

---

## Threshold Selection
- Construct cluster-based portfolios using correlation thresholds from **0.5 to 0.8**
- Compare performance metrics such as Sharpe ratio and drawdown
- Select thresholds that balance:
  - Network connectivity
  - Portfolio robustness

---

## Key Results

- Portfolio Performance (Static Allocation)

| Strategy          | Annual Return | Annual Volatility | Sharpe Ratio | Max Drawdown |
| ----------------- | ------------- | ----------------- | ------------ | ------------ |
| Cluster Portfolio | 6.71%         | **12.88%**        | **0.52**     | **-27.2%**   |
| Equal Weight      | 6.84%         | 13.80%            | 0.50         | -31.7%       |
| MST Centrality    | 6.48%         | 13.23%            | 0.49         | -31.5%       |

Observation:
The cluster-based portfolio achieves comparable returns with lower volatility and materially smaller drawdowns, resulting in the highest risk-adjusted performance among the static strategies.

- Rolling Rebalanced Performance

| Strategy                  | Annual Return | Annual Volatility | Sharpe Ratio | Max Drawdown |
| ------------------------- | ------------- | ----------------- | ------------ | ------------ |
| Rolling Cluster Portfolio | 7.75%         | **12.53%**        | **0.62**     | **-26.9%**   |
| Rolling Equal Weight      | 8.14%         | 13.98%            | 0.58         | -31.7%       |

Observation:
Under monthly rebalancing, the cluster-based strategy delivers lower volatility and drawdown with a higher Sharpe ratio, highlighting its effectiveness as a risk-managed allocation approach rather than a return-maximizing strategy.

- Community Dynamics and Regime Behavior
    - Community stability (measured via NMI) declines significantly during large portfolio drawdowns.

    <p align="center">
    <img src="images/pic_nmi_dd.png" width="700">
    </p>

    - The number of detected communities decreases during crisis periods, indicating correlation convergence and diversification breakdown.
    
    <p align="center">
    <img src="images/pic_countc_dd.png" width="700">
    </p>

    - Structural changes in the correlation network align closely with known market stress events.

- Stress and Tail Risk Analysis
    - During stressed periods (e.g. COVID crash, inflation shock), the cluster portfolio exhibits:
        - Smaller worst daily losses
        - Lower tail volatility
        - Improved conditional risk metrics compared to equal-weight benchmarks
---

## Limitations
- Louvain community detection is stochastic and may yield multiple near-optimal partitions
- Threshold-based networks are sensitive to parameter choice
- Correlation-based networks may not capture nonlinear dependencies

---

## Future Extensions
- Consensus clustering across multiple Louvain runs
- Alternative dependence measures (e.g. partial correlations, copulas)
- Integration with macroeconomic regime indicators

---

## References
- Mantegna (1999), *Hierarchical Structure in Financial Markets*
- Tumminello et al. (2010), *Correlation-Based Networks*
- Blondel et al. (2008), *Fast Unfolding of Communities in Large Networks*
