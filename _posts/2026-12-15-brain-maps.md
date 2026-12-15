---
layout: post
title: "Interactive Brain Maps."
date: 2026-12-15
categories: "DearDiary"
---

<style>
.brain-heading {
  margin: 0 !important;
  border-bottom: none !important;
  padding-bottom: 0 !important;
  background-image: none !important;
}

.brain-heading::before,
.brain-heading::after {
  display: none !important;
}
</style>

<div style="display:flex;align-items:center;gap:12px;">
  <h3>Neurosynth</h2>
  <button type="button" class="chip" style="cursor:pointer"
          onclick="window.open('https://www.neurosynth.org/studies/', '_blank', 'noopener,noreferrer')">
    Explore ↗
  </button>
</div>

<iframe title="Neurosynth" 
src="https://www.neurosynth.org/studies/" 
width="100%" height="580" style="border:0;display:block;margin-top:1em;border-radius:12px" loading="lazy" allowfullscreen></iframe>

<div style="display:flex;align-items:center;gap:12px;">
  <h3>Sensorimotor Map</h2>
  <button type="button" class="chip" style="cursor:pointer"
          onclick="window.open('https://amyleesterling.github.io/human-brain/somatotopy.html?area=4&hemi=L&conn=1', '_blank', 'noopener,noreferrer')">
    Explore ↗
  </button>
</div>

<iframe title="Cortex Map by Amy Sterling" src="https://amyleesterling.github.io/human-brain/somatotopy.html?area=4&amp;hemi=L&amp;conn=1" 
width="100%" height="580" style="border:0;display:block;margin-top:1em;border-radius:12px" loading="lazy" allowfullscreen></iframe>

<div style="display:flex;align-items:center;gap:12px;">
  <h3>Allen Brain Atlas</h2>
  <button type="button" class="chip" style="cursor:pointer"
          onclick="window.open('https://atlas.brain-map.org/atlas?atlas=265297126#atlas=265297126&plate=112360861&structure=10228&x=41666.692708333336&y=48957.532552083336&zoom=-7&resolution=206.60&z=3', '_blank', 'noopener,noreferrer')">
    Explore ↗
  </button>
</div>

<iframe
  title="Allen Human Brain Atlas"
  src="https://atlas.brain-map.org/atlas?atlas=265297126#atlas=265297126&amp;plate=112360861&amp;structure=10228&amp;x=41666.692708333336&amp;y=48957.532552083336&amp;zoom=-7&amp;resolution=206.60&amp;z=3"
  width="100%"
  height="680"
  style="border:0;display:block;margin-top:1em;border-radius:12px;"
  loading="lazy"
  allowfullscreen>
</iframe>

<form action="https://neuroquery.org/query"
      method="get" target="_blank" rel="noopener"
      style="display:flex;gap:10px;margin:20px 0;flex-wrap:wrap;">

<input type="text"
       name="text"
       value="language disorder"
       aria-label="NeuroQuery search"
       placeholder="e.g. working memory, autism, language..."
       required
       style="padding:.25rem .875rem;
              font-family:'DM Sans',sans-serif;
              font-size:.75rem;
              font-weight:500;
              border:1px solid var(--accent);
              border-radius:0;
              background:transparent;
              color:var(--text-primary);">

<button type="submit" class="chip" style="cursor:pointer">
  Explore ↗
</button>

</form>

<div style="display:flex;align-items:center;gap:12px;">
  <h3 class="brain-heading">BrainFacts 3D Brain</h3>
  <button type="button" class="chip" style="cursor:pointer"
          onclick="window.open('https://www.brainfacts.org/3d-brain#intro=false&focus=Brain-corpus_callosum&zoom=false', '_blank', 'noopener,noreferrer')">
    Explore ↗
  </button>
</div>
