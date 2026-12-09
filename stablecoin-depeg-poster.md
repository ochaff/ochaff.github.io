---
layout: default
title: Onchain Monitoring of Stablecoin Depeg Risk
description: Research poster on liquidity around parity and early warnings in the USDC–USDT Uniswap V3 pool.
permalink: /stablecoin-depeg-poster/
---

<article class="post" aria-labelledby="poster-title">
  <header class="post-header">
    <p class="post-series">Research poster</p>
    <h1 id="poster-title" class="post-title">{{ page.title | escape }}</h1>
    <p>Two venues can quote nearly the same exchange rate while holding very different inventories. This study asks what executable liquidity around parity can tell us about local depeg risk in the USDC–USDT Uniswap V3 pool.</p>
    <div class="hero-actions" aria-label="Poster resources">
      <a class="button button-primary" href="{{ '/poster-onchain-insights/' | relative_url }}">Open AR poster</a>
      <a class="button button-secondary" href="{{ '/poster-onchain-insights/poster.pdf' | relative_url }}">Download poster PDF</a>
      <a class="text-link" href="https://github.com/QuantLet/onchain-insights">Replication code</a>
    </div>
  </header>
  <div class="post-content">
    <p>On a phone, open the AR poster, tap <strong>Start camera</strong>, and point at the QR in the lower-right corner of the printed poster or a second screen. <strong>Show sample</strong> lets you try the overlay without a camera.</p>
    <figure>
      <a href="{{ '/poster-onchain-insights/poster.pdf' | relative_url }}">
        <img src="{{ '/poster-onchain-insights/poster-preview.png' | relative_url }}" width="1680" height="1189" alt="Preview of the research poster showing liquidity around parity, forecast comparisons, and the holdout warning decision curves.">
      </a>
    </figure>
    <p>The holdout covers five eligible depeg events in one pool. At a cost–loss ratio of 0.10, the warnings detected three events with 0.51 false-alert episodes per month.</p>
  </div>
</article>
