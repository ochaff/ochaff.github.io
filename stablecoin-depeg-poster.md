---
layout: default
title: Can Liquidity Dynamics Warn of a Stablecoin Depeg?
description: Research poster on how local liquidity helps warn of USDC–USDT depegs in Uniswap V3.
permalink: /stablecoin-depeg-poster/
---

<style>
  .poster-study.post {padding: 32px 0 56px}
  .poster-study .post-header {margin-bottom: 0; padding-bottom: 18px; border: 0}
  .poster-study .post-title {font-size:clamp(1.85rem,4vw,3.2rem);line-height:1.1;letter-spacing:-.04em;margin-bottom:14px}
  .poster-study .post-series {margin:0 0 10px}
  .poster-study .post-content {padding-top:18px}
  .poster-study .post-content figure {margin:1rem 0}
  .poster-study .hero-actions .button-primary {color:#fff}
  @media(max-width:600px){.poster-study.post {padding-top:20px}.poster-study .post-header p {font-size:.94rem}}
</style>
<article class="post poster-study" aria-labelledby="poster-title">
  <header class="post-header">
    <p class="post-series">Digital Money and the Future of the Payments System · Central Bank of Ireland, Dublin</p>
    <h1 id="poster-title" class="post-title">{{ page.title | escape }}</h1>
    <p>The USDC/USDT pool on Uniswap V3 held about $32.5 million. Use the slider to see how little liquidity stood between tick +13 and the depeg threshold near +15.</p>
    <div class="hero-actions" aria-label="Poster resources">
      <a class="button button-primary" href="{{ '/poster-onchain-insights/poster.pdf' | relative_url }}">Download A0 poster PDF</a>
      <a class="text-link" href="https://github.com/QuantLet/onchain-insights">Replication code</a>
    </div>
  </header>
  <depeg-history id="hourly"><p>At the start of the alert hour, moving from tick +12 to +13 would have taken about 763,000 USDT. The next two ticks together required only 73,000 USDT.</p></depeg-history>
  <script defer src="{{ '/poster-onchain-insights/february-depth.js' | relative_url }}"></script>
  <div class="post-content">
    <p>All six runs of the Sparse Covariate Quantile Forecaster flagged this depeg five hours ahead at a 10% cost ratio. Only one of the six matched runs without local curve shape did so. The comparison covers one event in the USDC/USDT pool on Uniswap V3.</p>
    <p>Across the five eligible holdout events, removing local curve shape while keeping aggregate liquidity measures reduced weighted warning value from 0.384 to 0.282.</p>
    <figure>
      <a href="{{ '/poster-onchain-insights/poster.pdf' | relative_url }}">
        <img src="{{ '/poster-onchain-insights/poster-preview.png' | relative_url }}" width="1680" height="1189" alt="Poster comparing USDC/USDT liquidity at 08:00, 12:00 and 16:00 UTC on 4 February 2026 with the five-hour depeg warning and holdout results.">
      </a>
    </figure>
    <p>Funded by the European Union under the Marie Skłodowska-Curie Actions, MSCA DIGITAL, grant 101119635.</p>
  </div>
</article>
