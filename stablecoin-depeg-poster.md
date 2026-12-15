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
  .poster-study .post-content {padding-top:0}
  .poster-study .post-content figure {margin:1rem 0}
  .poster-study .hero-actions .button-primary {color:#fff}
  @media(max-width:600px){.poster-study .hero-actions .button-primary{width:100%;justify-content:center}.poster-study.post {padding-top:20px}.poster-study .post-header p {font-size:.94rem}}
  .case-study {margin:18px 0 25px;color:#102744}
  .case-study>summary {cursor:pointer;color:#185da9;font-size:1.04rem;font-weight:550;line-height:1.35}
  .case-study>summary:focus-visible {outline:3px solid #478ce0;outline-offset:3px}
  .case-study[open]>summary {margin-bottom:16px}
  .case-study[open] {margin-bottom:18px}
  .poster-study figure img {display:block;width:100%;height:auto;border:1px solid #d5dfeb}
</style>
<article class="post poster-study" aria-labelledby="poster-title">
  <header class="post-header">
    <p class="post-series">Digital Money and the Future of the Payments System · Central Bank of Ireland, Dublin</p>
    <h1 id="poster-title" class="post-title">{{ page.title | escape }}</h1>
    <p>A 1:1 quote can hide large differences in how much a payment moves the price. Across 38,045 hours on Uniswap V3, local liquidity helped our model forecast USDC/USDT deviations. Its warnings outperformed six direct depeg classifiers on weighted value.</p>
    <div class="hero-actions" aria-label="Poster resources">
      <a class="button button-primary" href="{{ '/poster-onchain-insights/poster.pdf' | relative_url }}">Download A0 poster PDF</a>
      <a class="text-link" href="https://github.com/QuantLet/onchain-insights">Replication code</a>
      <a class="text-link" href="https://doi.org/10.5281/zenodo.18339067">Study data</a>
    </div>
  </header>
  <study-results><p>At 15 basis points, SCQF ranked first in both 2024 validation and the 2025 to 2026 holdout. Removing local liquidity shape reduced weighted warning value by 11% and 26.5%, respectively.</p></study-results>
  <script defer src="{{ '/poster-onchain-insights/study-results.js' | relative_url }}"></script>
  <details class="case-study">
    <summary>Case study · One depeg hour by hour</summary>
    <depeg-history id="hourly"><p>At the start of the alert hour, moving from tick +12 to +13 would have taken about 763,000 USDT. The next two ticks together required only 73,000 USDT.</p></depeg-history>
    <script defer src="{{ '/poster-onchain-insights/february-depth.js' | relative_url }}"></script>
  </details>
  <div class="post-content">
    <figure>
      <a href="{{ '/poster-onchain-insights/poster.pdf' | relative_url }}">
        <img src="{{ '/poster-onchain-insights/poster-preview.png' | relative_url }}" width="1680" height="1189" alt="Study poster showing weekly USDC/USDT liquidity from 2022 to 2026, forecast accuracy, the value of warnings, and the contribution of local liquidity across two evaluation periods.">
      </a>
    </figure>
    <p>Funded by the European Union under the Marie Skłodowska-Curie Actions, MSCA DIGITAL, grant 101119635.</p>
  </div>
</article>
