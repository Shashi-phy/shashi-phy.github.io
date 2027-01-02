---
layout: home
title: "Research"
permalink: /research/
author_profile: false
---

<section class="home__header" aria-label="Research identity">
  <h1 class="home__name">Research</h1>
  <p class="home__role">
    Theoretical condensed matter physics &middot; first-principles simulation &middot; high-performance computing for quantum materials.
  </p>
</section>

<section class="home__about" aria-labelledby="research-intro">
  <h2 id="research-intro">Overview</h2>
  <p>
    I study how electrons, phonons, and light interact in real materials — and what those interactions can be tuned to do. My work combines density-functional and many-body perturbation theory with large-scale electron–phonon calculations (through the EPW code) to predict superconducting transition temperatures, transport coefficients, and optical responses from first principles, and I increasingly use machine learning to accelerate the search for promising materials.
  </p>
</section>

<section aria-labelledby="projects-heading">
  <h2 id="projects-heading">Current projects</h2>
  <div class="projects">

    <article class="projects__item">
      <h3>Superconductivity</h3>
      <p>
        I study conventional phonon-mediated superconductors on two fronts. In high-pressure hydrides such as H<sub>3</sub>S and D<sub>3</sub>S, the Migdal approximation — the textbook decoupling of electron and phonon propagators — is no longer safe: electrons and phonons share comparable energy scales. I compute electron–phonon vertex corrections, non-adiabatic effects, and anharmonic phonon contributions from first principles and measure their impact on the predicted T<sub>c</sub>.
      </p>
      <p>
        For conventional superconductors that remain well within the Migdal regime — such as Na-intercalated graphite — I combine stability searches with full Eliashberg-level electron–phonon calculations to chart a stability-superconductivity map that guides experimental synthesis.
      </p>
      <p>
        Most recently, I tested these corrections side by side across seven hydrides, from H<sub>3</sub>S, YH<sub>6</sub>, and YH<sub>9</sub> at megabar pressures to ambient-pressure PdH/D/T, and introduced two diagnostics, the anharmonic renormalization <em>A</em><sub>&lambda;</sub> and the vertex ratio <em>R</em><sub>V</sub>, that identify which approximation limits a given T<sub>c</sub> prediction. The same corrections matter beyond hydrides: in the noncentrosymmetric superconductor NbReSi, anharmonicity and vertex corrections together bring T<sub>c</sub> and the gap into agreement with experiment. I also study two-dimensional superconductors: MXenes, with predicted T<sub>c</sub> up to 52 K, and MBenes, where phonon-mediated pairing coexists with nontrivial band topology.
      </p>
      <ul class="projects__refs">
        <li><a href="https://arxiv.org/abs/2608.14949" target="_blank" rel="noopener">Anharmonicity and nonadiabaticity in hydride superconductors</a> &middot; <em>arXiv</em>:2608.14949 (2026).</li>
        <li><a href="https://arxiv.org/abs/2609.30564" target="_blank" rel="noopener">Superconductivity in noncentrosymmetric NbReSi: beyond harmonic and adiabatic limits</a> &middot; <em>arXiv</em>:2609.30564 (2026).</li>
        <li><a href="https://doi.org/10.1038/s41524-026-02245-0" target="_blank" rel="noopener">High-<em>T</em><sub>c</sub> superconductivity in functionalized out-of-plane ordered double transition metal MXenes</a> &middot; <em>npj Comput. Mater.</em> <strong>12</strong>, 382 (2026).</li>
        <li><a href="https://doi.org/10.1039/d6tc02460b" target="_blank" rel="noopener">Superconductivity and band topology in functionalized 2D hexagonal MBenes</a> &middot; <em>J. Mater. Chem. C</em> <strong>14</strong>, 20259 (2026).</li>
        <li><a href="https://doi.org/10.1038/s41524-025-01818-9" target="_blank" rel="noopener">Electron-phonon vertex correction effect in superconducting H<sub>3</sub>S</a> &middot; <em>npj Comput. Mater.</em> <strong>11</strong>, 342 (2025).</li>
        <li><a href="https://doi.org/10.1002/andp.202500553" target="_blank" rel="noopener">Nonadiabatic and anharmonic effects in high-pressure H<sub>3</sub>S and D<sub>3</sub>S</a> &middot; <em>Ann. Phys.</em> <strong>538</strong>, e00553 (2026).</li>
        <li><a href="https://doi.org/10.1103/PhysRevB.110.174508" target="_blank" rel="noopener">Stability-superconductivity map for compressed Na-intercalated graphite</a> &middot; <em>Phys. Rev. B</em> <strong>110</strong>, 174508 (2024).</li>
      </ul>
    </article>

    <article class="projects__item">
      <h3>Transport in topological semimetals</h3>
      <p>
        Weyl and Dirac semimetals host anomalous responses that descend from their Berry-curvature textures. We compute phonon-limited conductivity, mobility, and related transport coefficients for realistic materials at the Wannier-interpolated level, and we are developing data-driven models that extrapolate these properties across a family of candidates.
      </p>
      <p>
        Crystal symmetry often decides where these signatures come from. In hexagonal TiAs, nonsymmorphic symmetry enforces fourfold band degeneracies and a strong topological index, and a Van Hove saddle point near the Fermi level shapes the anisotropic Fermi surface seen in angle-dependent magnetoresistance.
      </p>
      <ul class="projects__refs">
        <li><a href="https://arxiv.org/abs/2610.12925" target="_blank" rel="noopener">Symmetry-enforced topology and Van Hove saddle points in hexagonal TiAs</a> &middot; <em>arXiv</em>:2610.12925 (2026).</li>
        <li><a href="https://doi.org/10.1103/d9np-11j1" target="_blank" rel="noopener">Comparative study of phonon-limited carrier transport in the Weyl semimetal TaAs family</a> &middot; <em>Phys. Rev. B</em> <strong>113</strong>, 045202 (2026).</li>
        <li><a href="https://doi.org/10.1103/x8zl-w5x3" target="_blank" rel="noopener">Phonon-limited carrier transport in the Weyl semimetal TaAs</a> &middot; <em>Phys. Rev. B</em> <strong>112</strong>, 104311 (2025).</li>
        <li><a href="https://doi.org/10.1063/5.0079032" target="_blank" rel="noopener">Work function of van der Waals topological semimetals</a> &middot; <em>Appl. Phys. Lett.</em> <strong>120</strong>, 093101 (2022).</li>
      </ul>
    </article>

    <article class="projects__item">
      <h3>Light–matter interaction and ultrafast magnetism</h3>
      <p>
        Circularly polarized light can drive magnetization in metals through the inverse Faraday effect. We developed a gauge-invariant first-principles framework for this response and traced its systematic trends across the 3<em>d</em>, 4<em>d</em>, and 5<em>d</em> transition metals — setting the stage for practical ultrafast, all-optical magnetic control.
      </p>
      <ul class="projects__refs">
        <li><a href="https://arxiv.org/abs/2608.22700" target="_blank" rel="noopener">Chiral phonons and giant anisotropic photoresponse in quasi-1D ZrSnS<sub>3</sub></a> &middot; <em>arXiv</em>:2608.22700 (2026).</li>
        <li><a href="https://arxiv.org/abs/2612.49631" target="_blank" rel="noopener">Light-induced orbital magnetization and Kerr response of metals</a> &middot; <em>arXiv</em>:2612.49631 (2026).</li>
        <li><a href="https://arxiv.org/abs/2612.00635" target="_blank" rel="noopener">Orbital contribution to the inverse Faraday effect of metals from the modern theory of orbital magnetization</a> &middot; <em>arXiv</em>:2612.00635 (2026).</li>
        <li><a href="https://doi.org/10.1103/PhysRevB.111.174413" target="_blank" rel="noopener">Inverse Faraday effect in 3<em>d</em>, 4<em>d</em>, and 5<em>d</em> transition metals</a> &middot; <em>Phys. Rev. B</em> <strong>111</strong>, 174413 (2025).</li>
        <li><a href="https://doi.org/10.1103/PhysRevMaterials.7.125202" target="_blank" rel="noopener">Transient ellipsometry of the specular inverse Faraday effect</a> &middot; <em>Phys. Rev. Mater.</em> <strong>7</strong>, 125202 (2023).</li>
        <li><a href="https://doi.org/10.1103/PhysRevB.107.214432" target="_blank" rel="noopener">Spin contribution to the inverse Faraday effect of nonmagnetic metals</a> &middot; <em>Phys. Rev. B</em> <strong>107</strong>, 214432 (2023).</li>
      </ul>
    </article>

    <article class="projects__item">
      <h3>Energy materials and catalysis</h3>
      <p>
        Parallel to the quantum-materials program, we design two-dimensional anodes and cathodes for next-generation batteries (Si<sub>2</sub>BN, graphyne, graphdiyne) and model catalytic processes on oxide surfaces and heterointerfaces. The goal is an atomistic account of capacity, diffusion, and surface reactivity that experiment can act on. Recent work covers photo-excited defects in CeO<sub>2</sub> for CO<sub>2</sub> photoreduction, CeO<sub>2</sub>/g-C<sub>3</sub>N<sub>4</sub> heterojunctions for photocatalytic hydrogen evolution, and halogen-doped ZnO nanorods for photoelectrochemical water oxidation.
      </p>
      <ul class="projects__refs">
        <li><a href="https://doi.org/10.1002/adfm.202513933" target="_blank" rel="noopener">Defects dynamics in photo-excited CeO<sub>2</sub> and their influence on CO<sub>2</sub> photoreduction</a> &middot; <em>Adv. Funct. Mater.</em> <strong>36</strong>, e13933 (2026).</li>
        <li><a href="https://doi.org/10.1021/acsami.5c10272" target="_blank" rel="noopener">Electrostatic self-assembly driven heterojunction of CeO<sub>2</sub>/g-C<sub>3</sub>N<sub>4</sub> nanosheets for efficient photocatalytic hydrogen evolution</a> &middot; <em>ACS Appl. Mater. Interfaces</em> <strong>17</strong>, 48941 (2025).</li>
        <li><a href="https://doi.org/10.1021/acs.jpcc.4c03718" target="_blank" rel="noopener">Hydrothermally grown halogen-doped ZnO nanorods for photoelectrochemical water oxidation: experimental and DFT insights</a> &middot; <em>J. Phys. Chem. C</em> <strong>128</strong>, 18711 (2024).</li>
        <li><a href="https://doi.org/10.1021/acsaem.1c01164" target="_blank" rel="noopener">Graphdiyne — a promising cathode material for aluminium dual-ion batteries</a> &middot; <em>ACS Appl. Energy Mater.</em> <strong>4</strong>, 7786 (2021).</li>
        <li><a href="https://doi.org/10.1021/acsanm.0c01747" target="_blank" rel="noopener">Si<sub>2</sub>BN nanosheets as anode materials for magnesium-ion batteries</a> &middot; <em>ACS Appl. Nano Mater.</em> <strong>3</strong>, 9055 (2020).</li>
        <li><a href="https://doi.org/10.1016/j.apsusc.2020.147330" target="_blank" rel="noopener">Facet-dependent catalytic activity of anatase TiO<sub>2</sub> for CO<sub>2</sub></a> &middot; <em>Appl. Surf. Sci.</em> <strong>531</strong>, 147330 (2020).</li>
      </ul>
    </article>

  </div>
</section>

<section aria-labelledby="code-heading">
  <h2 id="code-heading">Code development</h2>
  <div class="themes">
    <div class="themes__tile">
      <h3>EPW — Electron-Phonon Wannier</h3>
      <p>Contributed the electron-phonon vertex correction implementation, a Berry curvature implementation for topological transport, and a two-level MPI parallelization that scales superconductivity calculations to dense <strong>k</strong>/<strong>q</strong>-grids.</p>
    </div>
    <div class="themes__tile">
      <h3>WannierBerri</h3>
      <p>Contributed the inverse Faraday effect (IFE) implementation, enabling first-principles calculation of light-driven magnetization in metallic systems directly from Wannier-interpolated band structures.</p>
    </div>
    <div class="themes__tile">
      <h3>EPWpy</h3>
      <p>Python workflow automation layer over EPW and Quantum ESPRESSO, built with collaborators at the Oden Institute, UT Austin.</p>
    </div>
  </div>
</section>

<section aria-labelledby="collab-heading">
  <h2 id="collab-heading">Collaborations</h2>
  <ul class="cv-list">
    <li><strong>University of Maryland (Prof. Thomas E. Murphy, Prof. Pratibha Dev)</strong> — ultrafast optics and light-driven magnetism; defects in quantum materials.</li>
    <li><strong>SUNY Binghamton (Prof. E. R. Margine)</strong> — beyond-Migdal electron-phonon theory, transport in topological semimetals.</li>
    <li><strong>Tohoku University (Dr. Hitoshi Mori)</strong> — non-adiabatic and vertex-correction effects in hydride superconductors.</li>
    <li><strong>UC Riverside (Prof. Sinisa Coh, Prof. R. B. Wilson)</strong> — inverse Faraday effect and ultrafast optical experiments.</li>
    <li><strong>UT Austin (Prof. Feliciano Giustino)</strong> — EPW and EPWpy ecosystem, high-throughput many-body workflows.</li>
    <li><strong>IIT Madras (Prof. B. R. K. Nanda, Prof. Somnath Roy)</strong> — 2D materials, energy storage, catalysis, and oxide surface chemistry.</li>
    <li><strong>University of Michigan (Prof. Emmanouil Kioupakis)</strong> — first-principles transport in wide-bandgap and metastable phases.</li>
    <li>
      <strong>Other collaborators</strong> — Prof. Ryosuke Akashi (Japan), Dr. Abinash Das, Dr. Y. Rambabu.
    </li>
  </ul>
</section>
