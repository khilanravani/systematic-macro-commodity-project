# systematic-macro-commodity-project
The top-level problem I set out to solve was: Can we systematically capture medium-term dislocations in commodity markets by combining macroeconomic drivers with market microstructure signals, while maintaining robustness across different regimes? I wanted to move beyond pure price-action strategies and explicitly incorporate cause-and-effect relationships: mirroring how macro shocks ripple into commodity prices.

I led the project end-to-end: defining the hypothesis, sourcing and cleaning data, building the research and execution framework in Python, and validating results with stress tests. The core thesis was that certain macro variables, such as inventory levels, term structure slopes, interest rate shifts, and geopolitical risk indices, carry predictive power for directional commodity moves, but only in specific volatility and liquidity regimes.

The first major obstacle was balancing predictive power with robustness. My early prototypes used a wide set of features, from central bank policy shocks to cross-asset correlations with FX and rates. These delivered strong in-sample results but broke down in out-of-sample tests. This created a clear trade-off:

Keep the richer feature set and risk overfitting, or

Reduce complexity, sacrifice some headline returns, but improve stability.

I approached this by running rolling-window out-of-sample tests, Monte Carlo resampling, jack-knife stability checks, and regime-based sub-sample analysis. These made it clear that the most stable features were a small subset with consistent predictive power across time and conditions. I chose parsimony: accepting slightly lower simulated returns for a model that was measurably more robust.

The second challenge was data latency and alignment. Macro data (e.g., inventory reports) is low-frequency, while market microstructure data is high-frequency and noisy. A naïve merge would introduce look-ahead bias or distort signal timing. My solution was a hierarchical framework: macro variables set the strategic bias (long/short tilt), while higher-frequency order flow imbalance and volatility-adjusted momentum determined tactical entry and exit. This layered approach respected the natural cadence of each data type while keeping the system cohesive. For example, during the early stages of the Russia-Ukraine conflict, the composite macro regime score flipped to a strong long bias in energy while signaling caution in base metals: a divergence that aligned with inventory shocks and geopolitical supply risks.

On the execution side, I needed to ensure the strategy could be realistically traded at scale. I built an execution-aware backtester that modeled slippage, order book depth, and varying liquidity conditions. I also implemented a “liquidity filter” to avoid entering during thin or stressed markets, even if the model signaled a trade. This introduced a trade-off between signal purity and execution feasibility. I chose execution realism, because a theoretically perfect signal is useless if it can’t be implemented in live markets.

Throughout, I kept a version-controlled research log: documenting every iteration, rationale for parameter changes, and stress test results. This ensured decisions were transparent and reversible, and helped me revisit discarded ideas when new evidence emerged.

During testing, there were moments when results conflicted with my initial hypothesis. For example, certain macro features I expected to be strong predictors (like specific seasonal inventory patterns) added noise in volatile, high-interest-rate environments. Rather than forcing them to fit, I treated these as learning opportunities, revisiting assumptions and running controlled experiments to understand why they failed under certain conditions. This process not only improved the model’s resilience but also reinforced the habit of letting evidence, not preference, drive the system’s evolution.

The final system was a diversified long-short model across energy, base metals, and agriculture, with position sizes adapting to both volatility and macro regime scores. Backtests spanned 15 years of data, covering crises such as 2008, 2014, and 2020, and forward simulations over two years delivered a Sharpe ratio above 1.5, including periods of commodity price whipsaws.

This project reinforced that the best strategies are engineered systems: starting from a sound conceptual foundation, translated into explicit rules, stress-tested for robustness, and continuously refined. It also taught me that the decision to simplify, prioritize execution realism, and build for adaptability often outperforms chasing theoretical optimality.
