---
layout: post
title: Mathematical Research and AI
date: 2026-11-29 00:00:00+0200
description:
tags: []
categories: []
giscus_comments: false
related_posts: false
---

<p class="ai-note">(Claude helped with the production of the figures, text is 100% human)</p>

The recent developments in the field of mathematical research have naturally prompted a huge discussion into the nature of research and the nature of what it means to do human-level mathematical research.

AI systems have now proposed solutions to the Navier-Stokes and the Riemann hypothesis, problems that were previously considered beyond the grasp of the current mathematical tools by most humans (although we now know that there indeed were those who were tackling these problems). These are nothing short of mathematical holy-grails: open problems whose solutions we would expect to be huge news stories for weeks. Instead, in the way that they have been solved (and announced) it seems that the entire community is desensitized to these solutions. Indeed, the main topic of discussion instead seems to have become much more confrontational than anything pertaining to what we have actually learned from these solutions. Of course, there are many experts which have quickly worked to verify what can be verified and discuss the method, as much as possible. However, it does feel like the lack of due-process has created an environment where these results are not actually exciting or even happy occasions anymore. Occasions that used to be about celebrating science, the human curiosity, perseverence and collobaration. This seems to have been lost currently...

I'd argue that perhaps this is the most important aspect of actually understanding the human - AI collaboration process. Think of the process using the schematic below.

<div class="row mt-4 mb-4">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/writings/ai-math/idea-tree.png" class="img-fluid rounded z-depth-1" zoomable=true alt="AI explores a research question: a valid idea leads to useful discoveries, a wrong assumption leads to compounding errors." %}
  </div>
</div>

So, let's say I have an interesting idea and I can explore that idea in one of two ways. Either I have a well-educated direction of what I should do, in which case AI can help me explore and curate many different branches of that idea and possibly even find the best one. On the other hand, if I don't know what I want to do, then what happens? AI can compound the bad ideas just like it compounds the good. I can reach a situation in which I have now, instead of just one idea which I didn't know how to pursue, 100 different bad ideas which I don't know how to reject.

I believe that this knowledge of knowing where the limit is, when and where to use the acceleration of AI, is of paramount importance, and precisely where the experience of the mathematician/expert comes into play. Naturally, this experience is also needed counteract bad recommendations by an AI system. The Dunning-Kruger effect comes into mind: without the proper knowledge AI can be extremely pursuasive and lead to extravagant combinations of methods and topics that seem extremely sophisticated. Taming it with the required knowledge and critical thinking leads to much more modest, yet still useful, results. Finally, in some cases and with the necessary time, effort and knoweldge, we can obtain a truly better understanding of the topic.

<div class="dk" role="figure" aria-label="Dunning-Kruger curve of confidence against knowledge and expertise: a sharp early peak labelled Oh my god genius, a valley labelled This makes no sense, and a slow rise labelled I get it, that's really good!">
  <svg viewBox="0 0 600 410" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
    <defs>
      <linearGradient id="dk-grad" x1="60" y1="0" x2="580" y2="0" gradientUnits="userSpaceOnUse">
        <stop offset="0" stop-color="#c4744f" />
        <stop offset="0.42" stop-color="#c4744f" />
        <stop offset="0.75" stop-color="#3a8f86" />
        <stop offset="1" stop-color="#3a8f86" />
      </linearGradient>
    </defs>
    <path class="dk-area" d="M60,366 C85,360 98,75 119,75 C144,75 186,318 278,318 C387,318 471,170 580,60 L580,370 L60,370 Z" />
    <path class="dk-axis" d="M60,370 L60,22 M60,370 L588,370" />
    <path class="dk-arrow" d="M60,14 L54,26 L66,26 Z M596,370 L584,364 L584,376 Z" />
    <path class="dk-curve" d="M60,366 C85,360 98,75 119,75 C144,75 186,318 278,318 C387,318 471,170 580,60" />
    <circle class="dk-dot peak" cx="119" cy="75" r="6" />
    <circle class="dk-dot valley" cx="278" cy="318" r="6" />
    <circle class="dk-dot expert" cx="580" cy="60" r="6" />
    <text class="dk-lbl peak" x="134" y="54">Oh my god genius</text>
    <text class="dk-lbl valley" x="278" y="352" text-anchor="middle">This makes no sense</text>
    <text class="dk-lbl expert" x="562" y="34" text-anchor="end">I get it,</text>
    <text class="dk-lbl expert" x="562" y="58" text-anchor="end">that's really good!</text>
    <text class="dk-axis-lbl" x="320" y="400" text-anchor="middle">Knowledge &amp; expertise</text>
    <text class="dk-axis-lbl" x="0" y="0" text-anchor="middle" transform="translate(34 196) rotate(-90)">Confidence</text>
  </svg>
</div>

We can disuss this using some mathematical intuition. When we use neural networks and other such models, we know that they have been developed using a specific distribution of input data, which also creates a corresponding distribution of output data. Hence, we know and expect that when we give some data which is out of the distribution, the model does not necessarily have the capability of producing a verifiable or trustworthy result based on that input, exactly because it outside the training sample. This is something that we know for all models, from a simple regression all the way to deep neural networks.

The same is true for LLMs. LLMs have been trained on a huge corpus of human knowledge. However, even this human knowledge, no matter how big, has a deterministic distribution.

<div class="cmp" role="figure" aria-label="Neural networks (and similar models) compared with agents and LLMs">
  <div class="cmp-grid">
    <div class="cmp-card nn">
      <h4>Neural Networks (and similar models)</h4>
      <ul>
        <li>Are built from data points from a <strong>specific distribution</strong> \(\mu_{in}(data) \in \mathbb{R}^d\) and predict results from a specific distribution \(\mu_{out}(data) \in \mathbb{R}^d\).</li>
        <li>Extrapolation / Generalization, i.e., <strong>handling out-of-distribution inputs and/or output \(\nu \neq \mu_{in}, \mu_{out}\) is hard and incurs large errors!</strong></li>
        <li>We <strong>know</strong> not to use the models for such data and <strong>we don’t trust the results</strong>. This is why we recalibrate, do population analysis, stability analysis, etc.</li>
      </ul>
    </div>
    <div class="cmp-vs">VS.</div>
    <div class="cmp-card llm">
      <h4>Agents / LLMs</h4>
      <ul>
        <li>Are built from data points from a <strong>specific distribution from books, internet,</strong> \(\mu_{in}(data) \in \mathbb{R}^d\) and predict results from a specific distribution \(\mu_{out}(data) \in \mathbb{R}^d\), of word sequences.</li>
        <li>Extrapolation / Generalization, i.e., <strong>handling out-of-distribution inputs and/or output \(\nu \neq \mu_{in}, \mu_{out}\) is hard and incurs large errors!</strong></li>
        <li class="cmp-warn">Thus, we shouldn’t always trust the models just because they talk nicely and sound “smart”!</li>
      </ul>
    </div>
  </div>
  <div class="cmp-arrow" aria-hidden="true"></div>
  <div class="cmp-takeaway">This understanding is exactly what motivates research into new ways of training, communicating and structuring for Agents.</div>
</div>

Indeed, it is precisely the understanding of these distributions, the training process and their limitations that can allow us to expand our understanding and even motivate new ways of research into training and structuring AI and agents to assist with our research. This should always be the goal. When we stop critiquing, we stop understanding and therefore cannot further improve.

I'm reminded quite vividly of Plato's cave from these thoughts about AI and its use in research. When we see an AI-generated "amazing" new proof or result, whether it is a millenium problem, or a more "everyday" type of research project, the pace and confidence with which it has been produced makes it look (and perhaps feel) completely new and unthought of. However, that does not mean that this is the only or the optimal solution. Indeed, maybe the result is an extremely complicated combination of many ideas which do in fact produce a solution. But, if we forfeit our need for understanding these solutions, we essentially confine ourselves to the shade of what is truly possible and perhaps don't even allow ourselves the freedom to explore beyond the cave, to unveil and understand new mathematical connections and new mathematical fields.

Currently, AI can be an incredible accelerator of our ideas, curiosity and need to understand new results and new methodologies. However, truly understanding what new connections between fields and what new underlying understanding of the world can be unveiled is still an intensely human endeavor in the current state. (Of course, this may change in about a week or so, but that's my thought for now.)

<div class="cave" role="figure" aria-label="Plato's cave: finding a solution is not the same as finding a unique, optimal or elegant solution">
  <div class="cave-grid">
    <img class="cave-img" src="{{ '/assets/img/writings/ai-math/plato-cave-illustration.webp' | relative_url }}" alt="Illustration of Plato's allegory of the cave: prisoners watch shadows on the cave wall while others have climbed out into the sunlight." loading="lazy" data-zoomable>
    <div class="cave-text">
      <div class="cave-neq">
        <div class="cave-pill">Finding <strong>a</strong> solution</div>
        <div class="cave-sym" aria-label="is not equal to">≠</div>
        <div class="cave-pill">Finding a unique, “optimal” or elegant solution</div>
      </div>
      <p class="cave-quote">Accepting a solution without understanding is accepting the “shadow” of what can truly be discovered.</p>
    </div>
  </div>
  <div class="cmp-takeaway">The tool is new, but the <em>mathematical</em> way of using and critiquing it stays the same.</div>
</div>

<!-- Figure styling. The article text is above; nothing below here shows as text. -->

<style>
  .post-header .post-meta,
  .post-header .post-tags {
    display: none;
  }
  .ai-note {
    margin-top: -0.5rem;
    font-size: 0.9rem;
    font-style: italic;
    color: var(--global-text-color-light);
  }
  .cmp {
    margin: 2.25rem 0;
  }
  .cmp-grid {
    display: grid;
    grid-template-columns: 1fr auto 1fr;
    gap: 1rem;
    align-items: stretch;
  }
  .cmp-card {
    border: 1px solid var(--global-divider-color);
    border-top: 3px solid var(--cmp-accent);
    border-radius: 10px;
    padding: 1.25rem 1.35rem 0.6rem;
    background: var(--global-card-bg-color);
  }
  .cmp-card.nn {
    --cmp-accent: #3a8f86;
  }
  .cmp-card.llm {
    --cmp-accent: #c4744f;
  }
  .cmp-card h4 {
    margin: 0 0 0.9rem;
    font-size: 1.1rem;
    font-weight: 600;
    color: var(--cmp-accent);
  }
  .cmp-card ul {
    margin: 0;
    padding-left: 1.1rem;
  }
  .cmp-card li {
    margin-bottom: 0.75rem;
    font-size: 0.95rem;
    line-height: 1.55;
  }
  .cmp-card li::marker {
    color: var(--cmp-accent);
  }
  .cmp-warn {
    color: #c0392b;
    font-weight: 600;
  }
  html[data-theme="dark"] .cmp-warn {
    color: #ff8a80;
  }
  .cmp-vs {
    align-self: center;
    padding: 0.35rem 0.75rem;
    border: 1px solid var(--global-divider-color);
    border-radius: 999px;
    font-size: 0.8rem;
    font-weight: 600;
    letter-spacing: 0.08em;
    color: var(--global-text-color-light);
  }
  .cmp-arrow {
    width: 2px;
    height: 2rem;
    margin: 0.5rem auto;
    background: var(--global-divider-color);
    position: relative;
  }
  .cmp-arrow::after {
    content: "";
    position: absolute;
    left: -5px;
    bottom: -2px;
    border: 6px solid transparent;
    border-top-color: var(--global-divider-color);
    border-bottom: 0;
  }
  .cmp-takeaway {
    max-width: 36rem;
    margin: 0.25rem auto 0;
    padding: 1rem 1.4rem;
    border: 1px solid var(--global-divider-color);
    border-left: 4px solid var(--global-theme-color);
    border-radius: 10px;
    background: var(--global-card-bg-color);
    text-align: center;
    font-weight: 500;
    line-height: 1.55;
  }
  @media (max-width: 768px) {
    .cmp-grid {
      grid-template-columns: 1fr;
    }
    .cmp-vs {
      justify-self: center;
    }
  }
  .cave {
    margin: 2.25rem 0;
  }
  .cave-grid {
    display: grid;
    grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
    gap: 1.75rem;
    align-items: center;
  }
  .cave-img {
    width: 100%;
    height: auto;
    border-radius: 10px;
    border: 1px solid var(--global-divider-color);
  }
  .cave-neq {
    display: grid;
    grid-template-columns: minmax(0, 1fr) auto minmax(0, 1fr);
    gap: 0.75rem;
    align-items: center;
  }
  .cave-pill {
    padding: 0.85rem 1rem;
    border: 1px solid var(--global-divider-color);
    border-radius: 10px;
    background: var(--global-card-bg-color);
    text-align: center;
    font-size: 1rem;
    line-height: 1.45;
  }
  .cave-pill strong {
    font-size: 1.1em;
  }
  .cave-sym {
    font-size: 2rem;
    line-height: 1;
    color: var(--global-theme-color);
  }
  .cave-quote {
    margin: 1.4rem 0 0;
    padding-left: 1rem;
    border-left: 3px solid var(--global-divider-color);
    font-size: 1.1rem;
    line-height: 1.6;
  }
  .cave .cmp-takeaway {
    margin-top: 1.75rem;
  }
  @media (max-width: 768px) {
    .cave-grid {
      grid-template-columns: 1fr;
    }
  }
  .dk {
    max-width: 640px;
    margin: 2.25rem auto;
    padding: 1rem 1.25rem 0.5rem;
    border: 1px solid var(--global-divider-color);
    border-radius: 10px;
    background: var(--global-card-bg-color);
  }
  .dk svg {
    display: block;
    width: 100%;
    height: auto;
    font-family: inherit;
  }
  .dk-area {
    fill: var(--global-divider-color);
    opacity: 0.35;
  }
  .dk-axis {
    fill: none;
    stroke: var(--global-text-color-light);
    stroke-width: 1.5;
  }
  .dk-arrow {
    fill: var(--global-text-color-light);
  }
  .dk-curve {
    fill: none;
    stroke: url(#dk-grad);
    stroke-width: 3.5;
    stroke-linecap: round;
  }
  .dk-dot {
    stroke: var(--global-card-bg-color);
    stroke-width: 2.5;
  }
  .dk-lbl {
    font-size: 20px;
    font-weight: 600;
  }
  .dk-dot.peak,
  .dk-lbl.peak {
    fill: #c4744f;
  }
  .dk-dot.valley {
    fill: var(--global-text-color-light);
  }
  .dk-lbl.valley {
    fill: var(--global-text-color);
  }
  .dk-dot.expert,
  .dk-lbl.expert {
    fill: #3a8f86;
  }
  .dk-axis-lbl {
    font-size: 16px;
    fill: var(--global-text-color-light);
  }
  @media (max-width: 576px) {
    .dk {
      padding: 0.5rem 0.4rem 0.25rem;
    }
    .dk-lbl {
      font-size: 23px;
    }
    .dk-axis-lbl {
      font-size: 21px;
    }
  }
</style>
