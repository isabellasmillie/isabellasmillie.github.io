---
layout: default
title: "Hydra Learning: evaluating ensemble function and adaptation to repeated stimuli"
permalink: /research/hydra-learning/
---

<p class="tab-label tab-label--research">Research</p>
<h1><em>Hydra</em> Learning: evaluating ensemble function and adaptation to repeated stimuli</h1>

<h2>What are <em>Hydra</em>?</h2>

<div class="hydra-gallery hydra-gallery--intro">
  <figure>
    <img src="{{ '/assets/images/WThydra1.jpeg' | relative_url }}" alt="Hydra in a dish" loading="lazy">
  </figure>
  <figure>
    <img src="{{ '/assets/images/WThydra2.jpeg' | relative_url }}" alt="Hydra closeup" loading="lazy">
  </figure>
</div>

<p class="hydra-caption"><em>Hydra</em> are part of the phylum Cnidaria, close cousins of jellyfish and sea anemones. They can be found in freshwater bodies across the world, and are known for taking up residence in many a fish tank.</p>

<h2>How do <em>Hydra</em> behave?</h2>

<div class="hydra-gallery hydra-gallery--media">
  <figure>
    <video controls muted loop playsinline autoplay preload="metadata">
      <source src="{{ '/assets/videos/research/oscillation_example.mp4' | relative_url }}" type="video/mp4">
    </video>
  </figure>
  <figure>
    <video controls muted loop playsinline autoplay preload="metadata">
      <source src="{{ '/assets/videos/research/hydracontractionfluo.mp4' | relative_url }}" type="video/mp4">
    </video>
  </figure>
</div>

<p class="hydra-caption"><em>Hydra</em> behavior includes oscillation between slow elongation and spontaneous rapid contraction, occasionally interrupted by somersaulting or tentacle manipulation during feeding behavior.</p>

<h2>Measuring <em>Hydra</em> behavior</h2>

<p class="hydra-caption">SLEAP pose estimation software enables extraction of <em>Hydra</em> body length over time. Imaging a stimulus chamber with multiple individuals inside, we can quickly collect many responses to one stimulus.</p>

<div class="hydra-gallery hydra-gallery--behavior-pair">
  <figure>
    <a href="{{ '/assets/images/HydraBehavChamber.jpeg' | relative_url }}" target="_blank" rel="noopener" aria-label="Open full-size Hydra behavior chamber image">
      <img src="{{ '/assets/images/HydraBehavChamber.jpeg' | relative_url }}" alt="Stimulus chamber for observing Hydra behavior" loading="lazy">
    </a>
  </figure>
  <figure>
    <video autoplay muted loop playsinline preload="auto">
      <source src="{{ '/assets/videos/research/HydraSLEAP.mp4' | relative_url }}" type="video/mp4">
      Your browser does not support this MP4 video.
    </video>
  </figure>
</div>

<h2>GCaMP <em>Hydra</em></h2>

<p class="hydra-caption">Using transgenic GCaMP6s <em>Hydra</em>, we can visualize nervous activity in their distributed nervous systems by measuring fluorescence in each neuron. One flash = one action potential.</p>

<p class="hydra-interactive-caption">Click and drag on the video to draw a region of interest, then watch the mean brightness change as <em>Hydra</em> contracts and elongates.</p>

<iframe class="hydra-interactive-frame" src="{{ '/assets/interactives/roi-brightness.html' | relative_url }}?v=5"
  title="Interactive Hydra fluorescence ROI tracker" loading="lazy"></iframe>
<script>
  (() => {
    const frame = document.querySelector(".hydra-interactive-frame");
    if (!frame) return;

    const resizeFrame = () => {
      const frameDocument = frame.contentDocument;
      if (!frameDocument) return;
      const app = frameDocument.querySelector(".app");
      if (!app) return;
      frame.style.height = `${Math.ceil(app.getBoundingClientRect().height) + 2}px`;
    };

    let resizeObserver;
    frame.addEventListener("load", () => {
      const frameDocument = frame.contentDocument;
      if (!frameDocument) return;
      const app = frameDocument.querySelector(".app");
      if (!app) return;
      resizeObserver = new ResizeObserver(resizeFrame);
      resizeObserver.observe(app);
      resizeFrame();
    });
    window.addEventListener("resize", resizeFrame);
  })();
</script>

<h2>Measuring <em>Hydra</em> neural activity</h2>

<p class="hydra-caption">Using Fiji and the mean fluorescence measurement outlined above, we can perform background-subtracted peak extraction and classification. Changes in ensemble activity evoked by single or repeated stimuli can be evaluated using peak frequency, latency, and amplitude (neuron recruitment).</p>

<div class="hydra-gallery hydra-gallery--neural-pair">
  <figure>
    <a href="{{ '/assets/images/HydraCalChamber.jpeg' | relative_url }}" target="_blank" rel="noopener" aria-label="Open full-size Hydra calcium imaging chamber image">
      <img src="{{ '/assets/images/HydraCalChamber.jpeg' | relative_url }}" alt="Chamber for Hydra calcium imaging" loading="lazy">
    </a>
  </figure>
  <figure>
    <video controls autoplay muted loop playsinline preload="auto">
      <source src="{{ '/assets/videos/research/HydraQuadShock.mp4' | relative_url }}" type="video/mp4">
      Your browser does not support this MP4 video.
    </video>
  </figure>
</div>

<h2>Single stimulus</h2>

<h3>Behavioral response</h3>
<p class="hydra-caption">First, I characterized body elongation in response to light stimulus (LS) and body contraction response to electrical stimulus (ES).</p>

<div class="hydra-gallery hydra-gallery--learning-figures hydra-gallery--behavioral-figures">
  <figure>
    <a href="{{ '/assets/images/Fig1.jpeg' | relative_url }}" target="_blank" rel="noopener" aria-label="Open full-size Fig1 image">
      <img src="{{ '/assets/images/Fig1.jpeg' | relative_url }}" alt="Behavioral response figure 1" loading="lazy">
    </a>
  </figure>
  <figure>
    <a href="{{ '/assets/images/Fig4.jpeg' | relative_url }}" target="_blank" rel="noopener" aria-label="Open full-size Fig4 image">
      <img src="{{ '/assets/images/Fig4.jpeg' | relative_url }}" alt="Behavioral response figure 4" loading="lazy">
    </a>
  </figure>
</div>

<h3>Ensemble response</h3>
<p class="hydra-caption">I then defined an increase in RP1 ensemble frequency following light stimulus (LS) and CB ensemble frequency following electrical stimulus (ES).</p>

<div class="hydra-gallery hydra-gallery--learning-figures hydra-gallery--ensemble-figures">
  <figure>
    <a href="{{ '/assets/images/Fig2.jpeg' | relative_url }}" target="_blank" rel="noopener" aria-label="Open full-size Fig2 image">
      <img src="{{ '/assets/images/Fig2.jpeg' | relative_url }}" alt="Ensemble response figure 2" loading="lazy">
    </a>
  </figure>
  <figure>
    <a href="{{ '/assets/images/Fig5.jpeg' | relative_url }}" target="_blank" rel="noopener" aria-label="Open full-size Fig5 image">
      <img src="{{ '/assets/images/Fig5.jpeg' | relative_url }}" alt="Ensemble response figure 5" loading="lazy">
    </a>
  </figure>
</div>

<p class="hydra-citation"><em>Smillie &amp; Yuste, 2026 unpublished</em></p>

<div class="project-row">
  <div class="project-row__photo">
    <img src="{{ '/assets/images/CnidofestPosterClip.jpeg' | relative_url }}" alt="Preview image of the Cnidofest 2026 poster">
  </div>
  <div>
    <h3><a href="{{ '/research/cnidofest-2026-poster/' | relative_url }}">Cnidofest 2026 @ MBL - Poster</a></h3>
    <p class="project-description">I presented early progress on this work orally and as a poster.</p>
  </div>
</div>

<div class="hydra-repeated">
  <h2>Repeated stimuli</h2>
  <figure class="hydra-repeated__model">
    <a href="{{ '/assets/images/ProposedModel.png' | relative_url }}" target="_blank" rel="noopener" aria-label="Open full-size proposed model image">
      <img src="{{ '/assets/images/ProposedModel.png' | relative_url }}" alt="Proposed model of Hydra repeated-stimulus learning" loading="lazy">
    </a>
  </figure>
  <p class="hydra-caption">I designed learning paradigms harnessing these opposing responses to evaluate habituation, sensitization, and associative learning. The results of these experiments led us to elaborate on the working model of cross-inhibition between RP1 and CB ensembles, outlining habituation-induced dissociable changes in spike characteristics of BOTH ensembles, driven by distinct stimuli. We also propose RP1 is the dominant ensemble, quantifying <a href="https://www.nature.com/articles/1991174a0" target="_blank" rel="noopener">past hypotheses</a>.</p>
</div>

<h2>Model and simulation of <em>Hydra</em>'s learning</h2>
<p class="hydra-caption">Based on results from the above experiments, we built a model of an asymmetrical half-center circuit anchored to measured changes in ensemble activity and behavior following habituation to electrical stimulus and light stimulus.</p>
<p class="hydra-interactive-caption">Explore <em>Hydra</em>'s learning in the simulation below.</p>

<div class="project-row">
  <div class="project-row__photo">
    <video autoplay muted loop playsinline preload="auto" class="project-row__video">
      <source src="{{ '/assets/videos/research/VirtualHydra.mp4' | relative_url }}" type="video/mp4">
      Your browser does not support the video tag.
    </video>
  </div>
  <div>
    <h3><a href="https://isabellasmillie.github.io/VirtualHydra/">Virtual <em>Hydra</em></a></h3>
    <p class="project-description">Based on our asymmetric half-center circuit model of <em>Hydra</em>'s RP1 &amp; CB ensembles</p>
  </div>
</div>
