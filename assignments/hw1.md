# HW1: Problem Formulation

## Identifying Climate-Resilient Coral Reefs: What Predicts Bleaching Severity Under Heat Stress?

### The Problem

Coral reefs support roughly 25% of all marine species and provide food, coastal protection, and livelihoods for hundreds of millions of people. They are also dying. Mass bleaching events — in which corals expel the symbiotic algae that provide their energy and color — have become increasingly frequent and severe as ocean temperatures rise. The 2023–2025 global bleaching event is the worst on record, affecting over 80% of the world's reefs.

But not all reefs bleach equally. Under the same thermal stress, some reefs bleach catastrophically while others remain largely intact. Understanding *why* — which environmental, geographic, and oceanographic factors predict resilience — is one of the most urgent questions in marine conservation. If we can identify what makes a reef resistant to bleaching, we can prioritize protection of those reefs and potentially manage conditions (e.g., reducing local stressors like pollution and overfishing) to promote resilience elsewhere.

### The Subject-Matter Paper

Sully, Burkepile, Donovan, Hodgson, and van Woesik (2019). "A global analysis of coral bleaching over the past two decades." *Nature Communications*, 10, 1264. ([link](https://www.nature.com/articles/s41467-019-09238-2))

This paper analyzes a global dataset of coral bleaching surveys spanning 1998–2017 across 14,405 sites in 93 countries. The authors find that bleaching severity depends not just on absolute temperature, but on the rate of sea surface temperature (SST) change, local turbidity, cyclone frequency, and historical thermal conditions. Some of their key findings:

- Reefs that experienced a high *rate* of SST warming were more likely to bleach than reefs at the same absolute temperature but with slower warming.
- Turbid-water reefs (higher sediment levels) bleached less than clear-water reefs, possibly because suspended particles reduce light stress.
- Reefs exposed to more frequent tropical cyclones had lower bleaching severity, likely due to wave-driven cooling.
- Latitude, depth, and distance from shore also mattered.

The paper uses a hierarchical Bayesian model (implemented in JAGS) with site-level random effects nested within ecoregion-level random effects. This is a natural starting point for a more sophisticated Bayesian analysis.

### The Data

The Global Coral-Bleaching Database is freely available:

- **Primary dataset**: `global_bleaching_environmental.csv` (~34,000 survey records, 62 columns, 16 MB CSV). Downloadable from BCO-DMO: https://www.bco-dmo.org/dataset/773466
- **Extended database (1998–2020)**: Available on Figshare: https://springernature.figshare.com/collections/A_Global_Coral-Bleaching_Database_GCBD_1998_2020/5314466
- **Original analysis code**: https://github.com/InstituteForGlobalEcology/Coral-bleaching-a-global-analysis-of-the-past-two-decades

Key variables include:
- **Response**: Bleaching severity (percentage of coral cover bleached, 0–100%)
- **Thermal stress**: SST mean, SST max, SST anomaly, degree heating weeks (DHW), annual rate of SST change
- **Local environment**: Depth, turbidity, distance to land, exposure, cyclone frequency
- **Geography**: Latitude, longitude, ecoregion, ocean basin
- **Survey metadata**: Year, date, survey methodology

The data is a single CSV file, easily loaded with `pandas`. No API access, authentication, or special tools required.

### Why Statistics — and Specifically Bayesian Methods — Can Be Brought to Bear

This problem has several features that make it a natural fit for Bayesian probabilistic modeling:

1. **Rich hierarchical structure.** Survey sites are nested within ecoregions, which are nested within ocean basins. A hierarchical model with partial pooling can borrow strength across sites within the same region while allowing site-level variation. This is essential because many sites have only a handful of survey observations, making site-level estimates very noisy without borrowing information from neighbors.

2. **Uncertainty quantification matters for the applied question.** The conservation-relevant question is: which reefs are *significantly* more resilient than expected? This requires posterior credible intervals on site-level random effects, not just point estimates. A reef that appears resilient based on a single survey is very different from a reef that is consistently resilient across multiple years with tight uncertainty bounds. Bayesian methods produce exactly these kinds of calibrated uncertainty statements.

3. **Non-standard response distribution.** Bleaching severity is a proportion bounded between 0 and 1 (or 0% and 100%) with heavy concentration at both extremes — many reefs have 0% bleaching (no stress) or near-total bleaching. This calls for something more thoughtful than a linear regression: a beta-regression, a zero-inflated beta model, or a binomial/beta-binomial model. Bayesian inference handles these non-standard likelihoods naturally through MCMC.

4. **Spatial correlation.** Nearby reefs share oceanographic conditions (currents, upwelling, nutrient inputs) that are not fully captured by the measured covariates. A spatial random effects component (e.g., a Gaussian process or CAR model over reef locations) can capture this residual spatial structure and improve predictions for under-surveyed regions.

5. **Missing data and measurement heterogeneity.** Survey effort varies enormously across sites and years. Some sites have been surveyed annually for decades; others appear once. Bayesian models handle unbalanced designs and missing data gracefully through the generative model.

6. **Benchmarking is meaningful.** A key question is whether the hierarchical Bayesian model actually outperforms simpler alternatives. Could a plain logistic regression on SST anomaly predict bleaching just as well? Does the spatial component add anything? Does uncertainty quantification via the posterior change which reefs we'd prioritize for conservation, compared to a simple ranking by average bleaching rate? These are exactly the kinds of benchmarking questions the course asks us to engage with.

### Proposed Modeling Plan

- **Baseline**: Logistic/linear regression of bleaching severity on thermal stress covariates (SST anomaly, DHW).
- **Hierarchical Bayesian model**: Beta-regression (or zero-inflated beta) with site and ecoregion random intercepts, implemented in NumPyro or PyMC. This extends the Sully et al. JAGS model into a modern probabilistic programming framework.
- **Extensions to explore**: Spatial random effects (Gaussian process or nearest-neighbor GP for scalability), temporal dynamics across survey years, nonlinear temperature thresholds.
- **Inference**: MCMC (NUTS via NumPyro), with potential comparison to variational inference.
- **Model criticism**: Posterior predictive checks, comparison to the logistic regression baseline, sensitivity analysis on prior choices.

---

## Responsible Agent Use

This homework was completed with the assistance of Claude Code (Anthropic's CLI agent). Here is how the agent was used and what sanity checks were applied:

**How the agent was used:**
- The agent searched the web for candidate problems, looking for subject-matter papers with publicly accessible datasets where Bayesian methods would be a natural fit.
- The agent evaluated multiple candidates (coral bleaching, North American bird surveys, opioid mortality, educational achievement gaps) and recommended coral bleaching based on data accessibility, hierarchical structure, and scientific urgency.
- The agent drafted the problem formulation, which I reviewed and edited.

**Sanity checks and verification:**
- I verified that the data source (BCO-DMO dataset 773466) exists and is freely downloadable as a CSV file.
- I confirmed the Sully et al. (2019) paper exists in *Nature Communications* and that its key findings match what the agent described.
- I checked that the GitHub repository with the original analysis code is publicly accessible.
- I assessed the agent's claim that Bayesian methods are well-suited here by considering whether the hierarchical structure, non-standard response distribution, and uncertainty quantification needs are genuine features of the data — they are. Coral bleaching surveys have exactly the nested, unbalanced, bounded-proportion structure that motivates hierarchical Bayesian models.
- I critically evaluated whether simpler methods might suffice. A standard logistic regression on SST anomaly would be a reasonable starting point, and part of the project will be honestly assessing whether the added complexity of the Bayesian hierarchical model is justified by improved predictions or more useful uncertainty estimates.
