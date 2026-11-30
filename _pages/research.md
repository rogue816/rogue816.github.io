---
layout: archive
title: "Research"
permalink: /research/
author_profile: true
---

{% include base_path %}

<p class="py-lead">My research asks how models behave where data is scarce but decisions matter most, and builds methods that measure and improve reliability there, with applications in healthcare, climate, and finance.</p>

<h2 class="py-sec">The Problem: Rare Regions</h2>

Models are typically fitted assuming that they are trained on a proportional data distribution. Such a model allocates its accuracy to the regions where observations are dense, and a performance metric then aggregates that accuracy across the sample as a whole. However, in critical domains such as healthcare and climate finance, what a decision costs does not follow this proportional distribution. It concentrates in the rare regions, which the model has least reason to learn.

<div class="py-duo">
<div><span class="py-duo-k">Label space</span><span class="py-duo-t">The minority class</span><span class="py-duo-d">of an imbalanced classification problem.</span></div>
<div><span class="py-duo-k">Value space</span><span class="py-duo-t">The extreme tail</span><span class="py-duo-d">of a continuous distribution.</span></div>
</div>

These two forms of rare region are usually treated as separate problems with separate methods, yet they present the same difficulty. A model's reliability in a rare region is usually taken as a by-product of its aggregate performance, rather than measured in its own right. The reported figure describes the dense region, while the decision is taken in the rare one. This gap raises four open questions.

<h2 class="py-sec">Open Questions</h2>
<div class="py-parts">
<div class="py-part">
<span class="py-part-n">01 · Generation</span>
<h4>Can synthetic minority samples be trusted?</h4>
<p class="py-gap">Oversampling methods assume that the synthetic instances they create are safe, rather than computing it.</p>
<p><b>Approach:</b> interpolation oversampling with a per-instance certified clearance guarantee and a provably monotone safety parameter.</p>
<a href="{{ base_path }}/publication/2026-ciso-oversampling">Preprint: Certified Interpolation Oversampling →</a>
</div>
<div class="py-part">
<span class="py-part-n">02 · Diagnosis</span>
<h4>Do flexible architectures get enough data where it is rare?</h4>
<p class="py-gap">Architectural studies rarely ask whether local functions received the observations they need.</p>
<p><b>Approach:</b> parameter-matched comparisons of Kolmogorov–Arnold Networks, MLPs, and XGBoost under class imbalance.</p>
<a href="{{ base_path }}/publication/2026-kans-imbalance">IEEE TETCI 2026 →</a>
</div>
<div class="py-part">
<span class="py-part-n">03 · Admissibility</span>
<h4>Does a usable decision rule exist at all?</h4>
<p class="py-gap">Clinical pipelines report discrimination without asking whether an admissible decision threshold exists.</p>
<p><b>Approach:</b> cost-aware decision thresholds for clinical care settings, with a metric that tests whether a dataset is suitable in the first place.</p>
</div>
<div class="py-part">
<span class="py-part-n">04 · Transfer</span>
<h4>Is a forecast reliable where the decision triggers?</h4>
<p class="py-gap">Distributional forecasts report pooled coverage without checking the regime in which contracts trigger.</p>
<p><b>Approach:</b> quantile–gamma models for weather-derivative triggers, evaluated separately across drought and flood regimes.</p>
<a href="{{ base_path }}/publication/2026-rainfall-hedging">Journal of Climate Finance 2026 →</a>
</div>
</div>

<h2 class="py-sec">Ongoing &amp; Future Directions</h2>
<div class="py-dirs">
<div class="py-dir">
<i class="fa-solid fa-wand-magic-sparkles" aria-hidden="true"></i>
<h4>Generative AI for Interpretable and Explainable Learning</h4>
<p>Exploring generative adversarial networks (GANs), autoencoders, diffusion models, and natural language processing (NLP) with an emphasis on interpretability and explainability, and connecting them to world models.</p>
</div>
<div class="py-dir">
<i class="fa-solid fa-chart-area" aria-hidden="true"></i>
<h4>Extreme Value Theory and Its Applications</h4>
<p>A strong interest in extreme value theory and its downstream applications, mainly in climate and finance, where the rarest events carry the highest costs.</p>
</div>
</div>

<div class="py-research-foot">
<a href="{{ base_path }}/publications/">All publications</a>
<a href="{{ base_path }}/cv/">Curriculum Vitae</a>
<a href="mailto:yadav.58@iitj.ac.in">Collaborate with me</a>
</div>
