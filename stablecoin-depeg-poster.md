---
layout: default
title: Can Liquidity Dynamics Warn of a Stablecoin Depeg?
description: Research poster on how local liquidity helps warn of USDC–USDT depegs in Uniswap V3.
permalink: /stablecoin-depeg-poster/
---

<article class="post" aria-labelledby="poster-title">
  <header class="post-header">
    <p class="post-series">Research poster</p>
    <h1 id="poster-title" class="post-title">{{ page.title | escape }}</h1>
    <p>Price impact depends on the liquidity available in the direction of a trade. In one USDC–USDT Uniswap V3 snapshot, a one-tick move took about 0.74 million tokens downward and 4.22 million upward.</p>
    <div class="hero-actions" aria-label="Poster resources">
      <a class="button button-primary" href="{{ '/poster-onchain-insights/poster.pdf' | relative_url }}">Download A0 poster PDF</a>
      <a class="text-link" href="https://github.com/QuantLet/onchain-insights">Replication code</a>
    </div>
  </header>
  <div class="post-content">
    <p>The Sparse Covariate Quantile Forecaster selects a small set of inputs at each forecast, including measures of liquidity shape around parity. It forecasts the distribution of peg deviations by hour. The warning score is the largest probability of a deviation of 15 basis points or more in either direction over the next 2 to 24 hours.</p>
    <figure>
      <a href="{{ '/poster-onchain-insights/poster.pdf' | relative_url }}">
        <img src="{{ '/poster-onchain-insights/poster-preview.png' | relative_url }}" width="1680" height="1189" alt="Research poster showing directional tick depth, the SCQF warning model and holdout results from removing local liquidity-shape features.">
      </a>
    </figure>
    <p>Removing local liquidity-shape features reduced weighted warning value from 0.384 to 0.282 on the holdout while retaining aggregate liquidity measures. The holdout covers five eligible onsets in one pool.</p>
  </div>
</article>
