# Zellner-Hong Panel VAR (`ZellnerHongPanel`)

## Overview

The Zellner-Hong Panel VAR implements the panel VAR approach developed by Zellner and Hong, which provides a specific framework for information sharing across units while maintaining unit-specific dynamics. This estimator uses a particular hierarchical structure that balances the benefits of pooling information across units with the need to accommodate unit-specific heterogeneity in VAR relationships.

## Methodology

The Zellner-Hong Panel VAR specification features:
- Unit-specific VAR coefficients with structured information sharing
- Zellner-Hong hierarchical framework for parameter pooling
- Minnesota-type priors applied to the hierarchical structure
- Efficient information aggregation across panel units
- Balanced approach to unit heterogeneity and common patterns

This approach provides a specific method for leveraging information across units while respecting individual unit characteristics through the Zellner-Hong hierarchical framework.

## Parameters

### Minnesota-Style Prior Parameters
- **Autoregression**: Prior on first-order autoregression
  - Range: [0, 1]
  - Default: 0.8
  - Controls the belief in random walk behavior for own lags

- **Lambda1**: Overall tightness of priors
  - Range: (0, ∞)
  - Default: 0.1
  - Smaller values impose tighter priors (more shrinkage)

- **Lambda2**: Variable weighting
  - Range: (0, ∞)
  - Default: 0.5
  - Controls relative weights between own-variable and cross-variable lags

- **Lambda3**: Lag decay
  - Range: (0, ∞)
  - Default: 1
  - Controls how quickly prior importance decays with lag length

- **Lambda4**: Exogenous variable tightness
  - Range: (0, ∞)
  - Default: 100
  - Controls prior tightness on exogenous variable coefficients

- **Lambda5**: Block exogeneity shrinkage
  - Range: (0, ∞)
  - Default: 0.001
  - Controls shrinkage when block exogeneity is imposed

### Advanced Options
- **Exogenous**: Priors on exogenous variables flag
  - Default: false
  - Enables specialized priors for exogenous variables

- **BlockExogenous**: Block exogeneity flag
  - Default: false
  - Imposes block exogeneity restrictions

### MCMC Settings
- **Burnin**: Number of burn-in draws
  - Range: [0, ∞)
  - Default: 0
  - Recommended: Several thousand for proper convergence

- **StabilityThreshold**: Threshold for maximum eigenvalue magnitude
  - Range: (0, ∞)
  - Default: null (no stability check)
  - Ensures VAR stability for each unit

- **MaxNumUnstableAttempts**: Maximum number of unstable sampling attempts
  - Range: [1, ∞)
  - Default: 1000
  - Maximum attempts to find stable draw before stopping

## Usage Guidelines

### When to Use
- **Structured information sharing**: When the Zellner-Hong framework fits the application
- **Moderate panel heterogeneity**: When units are similar but not identical
- **Established methodology**: When using a well-tested panel VAR approach
- **Academic applications**: When comparing with Zellner-Hong literature

### When Not to Use
- **High unit heterogeneity**: When units are fundamentally different
- **Complex cross-unit dependencies**: When sophisticated spillover modeling is needed
- **Very small panels**: When individual unit estimation is preferred
- **Non-standard panel structures**: When the Zellner-Hong assumptions don't fit

### Practical Considerations
- Requires understanding of Zellner-Hong hierarchical framework
- Monitor whether information sharing improves individual unit estimates
- Consider economic interpretation of pooled vs. unit-specific parameters
- Assess computational efficiency vs. alternative panel approaches

## Model Specification

### Zellner-Hong Framework
For unit i:
```
y_{i,t} = X_{i,t} β_i + ε_{i,t}
```

### Hierarchical Structure
Following Zellner-Hong specification:
```
β_i = Γ z_i + δ_i
```
where:
- Γ represents common coefficient matrix
- z_i are unit-specific characteristics
- δ_i are unit-specific deviations

### Prior Specification
Minnesota-style priors applied to the Γ matrix:
```
Γ ~ N(M_Γ, V_Γ)
```
with M_Γ and V_Γ following Minnesota restrictions.

## Computational Characteristics

### Performance
- **Speed**: Moderate speed depending on panel size
- **Memory**: Scales with number of units and parameters
- **Convergence**: Generally good convergence properties
- **Efficiency**: Efficient within the Zellner-Hong framework

### Implementation Features
- Structured hierarchical sampling
- Efficient information pooling mechanisms
- Standard MCMC algorithms adapted for panel structure
- Good numerical stability

## Theoretical Framework

### Zellner-Hong Approach
- Systematic method for incorporating unit characteristics
- Principled approach to information sharing
- Well-established theoretical foundation
- Connection to seemingly unrelated regression (SUR) methods

### Information Sharing Mechanism
- Common parameters capture shared characteristics
- Unit-specific deviations allow for heterogeneity
- Structured approach to borrowing strength across units
- Natural framework for incorporating unit covariates

## Comparison with Alternative Panel Approaches

### vs. Mean OLS Panel
- **Structure**: More structured information sharing approach
- **Flexibility**: Different flexibility in how information is shared
- **Theoretical foundation**: More explicit theoretical framework
- **Implementation**: Different computational approach

### vs. Hierarchical Panel
- **Specification**: Specific hierarchical structure vs. general hierarchy
- **Complexity**: Moderate complexity with clear structure
- **Information sharing**: Structured approach vs. flexible hierarchy
- **Literature**: Well-established methodology in econometrics

### vs. Normal-Wishart Panel
- **Prior structure**: Different hierarchical vs. conjugate approach
- **Computation**: Different computational characteristics
- **Flexibility**: Different trade-offs between efficiency and flexibility
- **Applications**: Different suitability for various panel contexts

## Implementation Considerations

### Unit Characteristics
- Identify relevant unit-specific characteristics (z_i)
- Consider which parameters should be common vs. unit-specific
- Assess appropriateness of Zellner-Hong structure for your application
- Plan for potential unbalanced panel issues

### Prior Specification
- Apply Minnesota priors to common coefficient matrix
- Consider unit-specific vs. common error variances
- Monitor sensitivity to hyperparameter choices
- Balance information sharing with unit heterogeneity

## Model Assessment

### Parameter Evaluation
- Compare common coefficients with unit-specific deviations
- Assess economic plausibility of shared vs. individual patterns
- Evaluate significance of unit characteristics in explaining heterogeneity
- Check for systematic patterns in unit-specific deviations

### Performance Metrics
- Compare forecasting performance with individual unit models
- Assess improvement from information sharing
- Evaluate computational efficiency vs. performance trade-offs
- Cross-validate across units and time periods

## Economic Applications

### Suitable Contexts
- Multi-country macroeconomic analysis
- Regional economic modeling
- Firm-level panel analysis with industry effects
- Policy evaluation across similar jurisdictions

### Research Applications
- International business cycle transmission
- Monetary policy effectiveness across regions
- Fiscal multiplier analysis in panel settings
- Cross-country growth dynamics

## References

- Zellner, A. and C. Hong (1989). "Forecasting International Growth Rates Using Bayesian Shrinkage and Other Procedures"
- Canova, F. and M. Ciccarelli (2009). "Estimating Multi-Country VAR Models"
- Koop, G. and D. Korobilis (2016). "Model Uncertainty in Panel Vector Autoregressive Models"
- Pesaran, M.H., T. Schuermann, and S.M. Weiner (2004). "Modeling Regional Interdependencies using a Global Error-Correcting Macroeconometric Model"