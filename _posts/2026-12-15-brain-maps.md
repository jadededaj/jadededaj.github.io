---
layout: post
title: "Interactive Brain Maps."
date: 2026-12-15
categories: "DearDiary"
---

<style>
.brain-header {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 12px;
  margin: 32px 0 16px;
}

.brain-header h3 {
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background-image: none !important;
  text-decoration: none !important;
}

.brain-header h3::before,
.brain-header h3::after {
  content: none !important;
  display: none !important;
}

.brain-header .chip {
  cursor: pointer;
  flex-shrink: 0;
  white-space: nowrap;
  position: relative;
  top: 3px;
}

.brain-frame {
  width: 100%;
  border: 0;
  display: block;
  border-radius: 12px;
}

.brain-search {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 10px;
  margin: 0;
}

.brain-search input {
  padding: .25rem .875rem;
  font-family: 'DM Sans', sans-serif;
  font-size: .75rem;
  font-weight: 500;
  border: 1px solid var(--accent);
  border-radius: 0;
  background: transparent;
  color: var(--text-primary);
  box-sizing: border-box;
}
</style>

<!-- Neurosynth -->

<div class="brain-header">
  <h3>Neurosynth</h3>
  <button type="button" class="chip"
          onclick="window.open('https://www.neurosynth.org/studies/', '_blank', 'noopener,noreferrer')">
    Explore ↗
  </button>
</div>

<iframe
  class="brain-frame"
  title="Neurosynth"
  src="https://www.neurosynth.org/studies/"
  height="580"
  loading="lazy"
  allowfullscreen>
</iframe>

<!-- Sensorimotor Map -->

<div class="brain-header">
  <h3>Sensorimotor Map</h3>
  <button type="button" class="chip"
          onclick="window.open('https://amyleesterling.github.io/human-brain/somatotopy.html?area=4&amp;hemi=L&amp;conn=1', '_blank', 'noopener,noreferrer')">
    Explore ↗
  </button>
</div>

<iframe
  class="brain-frame"
  title="Cortex Map by Amy Sterling"
  src="https://amyleesterling.github.io/human-brain/somatotopy.html?area=4&amp;hemi=L&amp;conn=1"
  height="580"
  loading="lazy"
  allowfullscreen>
</iframe>

<!-- Allen Brain Atlas -->

<div class="brain-header">
  <h3>Allen Brain Atlas</h3>
  <button type="button" class="chip"
          onclick="window.open('https://atlas.brain-map.org/atlas?atlas=265297126#atlas=265297126&amp;plate=112360861&amp;structure=10228&amp;x=41666.692708333336&amp;y=48957.532552083336&amp;zoom=-7&amp;resolution=206.60&amp;z=3', '_blank', 'noopener,noreferrer')">
    Explore ↗
  </button>
</div>

<iframe
  class="brain-frame"
  title="Allen Human Brain Atlas"
  src="https://atlas.brain-map.org/atlas?atlas=265297126#atlas=265297126&amp;plate=112360861&amp;structure=10228&amp;x=41666.692708333336&amp;y=48957.532552083336&amp;zoom=-7&amp;resolution=206.60&amp;z=3"
  height="680"
  loading="lazy"
  allowfullscreen>
</iframe>

<!-- NeuroQuery -->

### NeuroQuery

<form action="https://neuroquery.org/query"
      method="get" target="_blank" rel="noopener noreferrer"
      style="display:flex;align-items:center;gap:10px;margin:16px 0;flex-wrap:wrap;">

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

<!-- BrainFacts -->

<div class="brain-header">
  <h3>BrainFacts 3D Brain</h3>
  <button type="button" class="chip"
          onclick="window.open('https://www.brainfacts.org/3d-brain#intro=false&amp;focus=Brain-corpus_callosum&amp;zoom=false', '_blank', 'noopener,noreferrer')">
    Explore ↗
  </button>
</div>
