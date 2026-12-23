# Chapter 1: introduction to causal inference

## Summary

this chapter introduces causal inference as a sciece of interring cause-and-effect relationships from data, answering "what if" questions. The chapter does a good job on focusing on the distinction with machine learning, which is good for prediction scenarios but not for answering questions about interventions. it gives a good foundation of the core concepts and metrics that will be used through the whole book like
 * potential outcome framework
 * main causal quantities definition (ITE, ATE, ATT, CATE)
 * why association is not causation
 * what is bias and why is so important to remove it from a causal analysis
 * how randomization helps removing bias

## Key Concepts
- **association**: is when two quantities move together, whereas causality is when change in one variable causes change in another
- **causal inference**: the science of infering causation from association and understanding when and why they differ
- **prediction vs. intervention:** ML learns `E[Y|X]` and works well when the future looks like the past; causal questions involve changing the system (e.g. setting a price), which breaks the patterns ML relies on.
- **treatment (T):** the intervention whose effect we want to know (e.g. putting a product on sale). Often binary: `T = 1` treated, `T = 0` untreated.
- **outcome (Y):** the variable we want to influence (e.g. units sold).
- **potential outcomes / counterfactual**: `Y_1i` is unit *i*'s outcome if treated, `Y_0i` if untreated. Counterfactual because it cannot be observed
- **Fundamental problem of causal inference:** we can _never_ observe both potential outcomes for the same unit at the same time, so individual effects are not directly observable.
- **Individual treatment effect (ITE):** the difference between a unit's two potential outcomes, `τ_i = Y_1i - Y_0i`. It is the most granular causal effect, but it can never be computed directly because only one of the two outcomes is observed.
- **SUTVA / no interference:** one unit's treatment does not affect another unit's outcome, and there is a single version of the treatment.
- - **Bias:** the difference between treated and untreated groups that would exist even without the treatment (`E[Y_0|T=1] - E[Y_0|T=0]`). For example, the treatment of cutting prices for a holiday week for a bigger company will be easier than for a small company.
- **Identification:** the step you express a causal quantity of interest in terms of observable data under some assumptions
- **Estimation:** using the data to actually compute the identified causal quantity (e.g. a difference in means or a regression). Identification comes first: it tells us *what* to compute, and estimation is *how* we compute it from a finite sample.
- 

## Key formulas

Individual treatment effect:

$$
\tau_i = Y_{1i} - Y_{0i}
$$

Average treatment effect (ATE):

$$
ATE = E[Y_1 - Y_0]
$$

interpretation: the impact of the treametn T would have on average

Average treatment effect on the treated (ATT):

$$
ATT = E[Y_1 - Y_0 \mid T = 1]
$$

interpretation: the impact the treatment T had on average, only among the units that actually received it

Conditional average treatment effect (CATE):

$$
CATE = E[Y_1 - Y_0 \mid X = x]
$$

interpretation: the impact the treatment T would have on average for the subgroup of units with characteristics X = x

Association decomposes into effect plus bias:

$$
E[Y \mid T=1] - E[Y \mid T=0] = \underbrace{E[Y_1 - Y_0 \mid T=1]}_{ATT} + \underbrace{E[Y_0 \mid T=1] - E[Y_0 \mid T=0]}_{BIAS}
$$

interpretation: the naive difference in means between treated and untreated is the true effect on the treated plus a bias term, which measures how different the groups would be even without the treatment

Independence assumption (guaranteed by randomization):

$$
(Y_0, Y_1) \perp T \implies E[Y \mid T=1] - E[Y \mid T=0] = ATE
$$

interpretation: if treatment is assigned independently of the potential outcomes (e.g. randomly), the groups are comparable, the bias is zero, and the simple difference in means equals the ATE

## Examples & Use Cases

- **Book example — sales and price cuts:** an online marketplace wants to know if small businesses that put products on sale sell more. Businesses on sale do sell more, but bigger businesses are also more likely to run sales (and would sell more anyway), so the naive difference is biased upward.
- **Work application:** evaluating whether a product feature or intervention improves a metric — a raw before/after or opted-in vs. not comparison is likely biased; an A/B test (randomization) gives an unbiased ATE.

## Open Questions
- [ ] What can be done when randomization is not possible? (covered in later chapters)

## My Comments
I think that this chapter has like a very good introduction to causal inference. It contains the foundations that will be used for the next chapters and it also has a very nice didactic in the way to explain with a very easy to follow examples. So for me this was a very good chapter ,easy to read and it contains a lot of easy equations that becomes more complex depending on your knowledge but it also exemplify each of the formulas which gives the reader this very becomes very simple and easy to follow. And I think it was a great introduction and a clear explanation of the concept from the author. So yeah, very nice.

what is interesting to see is that the author puts a very emphasis on describing the importance of causal inference and differentiating from machine learning perspective, which gives me the sense that he knows a lot of machine learning, but also understand that machine learning is not a panacea, meaning that it cannot solve all the problems from the data science perspective. So this initial chapter really gives the, gives the impression that there are different kind of problems that doesn't fit a machine learning background that needs to be pushed for causal inference. So you need to go further to solve these type of problems
## Key Takeaways

1. Causal questions are about interventions ("what if"), which prediction alone cannot answer.
2. We never observe both potential outcomes for a unit, so causal inference is about estimating counterfactuals.
3. Association equals causation only when bias is zero, and randomization is the most reliable way to get there.
