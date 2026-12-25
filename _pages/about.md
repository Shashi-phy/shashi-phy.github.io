---
layout: home
permalink: /
title: "Shashi B. Mishra"
excerpt: "Theoretical condensed matter physicist and computational materials scientist"
author_profile: false
redirect_from:
  - /about/
  - /about.html
---

<section class="home__header home__header--with-photo" aria-label="Identity">
  <figure class="home__portrait">
    <img src="{{ site.baseurl }}/images/profile.png" alt="Portrait of Shashi B. Mishra" />
  </figure>
  <div class="home__header-text">
    <h1 class="home__name">Shashi B. Mishra</h1>
    <p class="home__role">
      <em>Assistant Research Scientist</em>,
      Department of Electrical &amp; Computer Engineering,<br>
      University of Maryland, College Park
    </p>
    <ul class="home__links">
      <li><a href="https://scholar.google.com/citations?user=yLSyEkoAAAAJ&amp;hl=en" target="_blank" rel="noopener">Google&nbsp;Scholar</a></li>
      <li><a href="https://orcid.org/0000-0002-6361-3379" target="_blank" rel="noopener">ORCID</a></li>
      <li><a href="https://gitlab.com/Shashi-phy" target="_blank" rel="noopener">GitLab</a></li>
    </ul>
  </div>
</section>

<section class="home__about" aria-labelledby="about-heading">
  <h2 id="about-heading">About</h2>
  <p>
    I am a theoretical condensed matter physicist working at the intersection of first-principles simulations, many-body theory, and high-performance computing. My research explores how microscopic interactions give rise to emergent phenomena in quantum materials, with a particular focus on superconductivity beyond the Migdal approximation, transport in topological semimetals, and light-induced magnetism in metals. I am also interested in unconventional superconductivity in high-<em>T</em><sub>c</sub> and noncentrosymmetric superconductors. I contribute to the development of the open-source EPW code, where I have implemented electron–phonon vertex corrections and efficient two-level MPI parallelization for superconductivity calculations.
  </p>
</section>

<section class="home__featured" aria-labelledby="featured-heading">
  <h2 id="featured-heading">Featured research</h2>

  <div class="slider" aria-label="Research highlights carousel">
    <button type="button" class="slider__btn slider__btn--prev" data-slider-prev aria-label="Previous highlights">&lsaquo;</button>
    <div class="slider__track" data-slider-track role="list">

    <article class="highlights__card" role="listitem">
      <figure class="highlights__figure">
        <img src="{{ site.baseurl }}/images/featured/orbital-ife-schematic.png"
             alt="Schematic of the self-rotation and itinerant contributions to light-induced orbital magnetization in a metal." />
      </figure>
      <h3 class="highlights__title">Orbital inverse Faraday effect in metals</h3>
      <p class="highlights__venue"><a href="https://arxiv.org/abs/2612.00635" target="_blank" rel="noopener"><em>arXiv</em>:2612.00635 (2026)</a></p>
      <p class="highlights__summary">
        A gauge-covariant theory of light-induced orbital magnetization, built on the modern theory of orbital magnetization and applied to 29 nonmagnetic transition-metal phases &mdash; the orbital response can exceed the spin response by up to three orders of magnitude, with the itinerant contribution dominating in most phases.
      </p>
      <a class="highlights__doi"
         href="https://arxiv.org/abs/2612.00635"
         target="_blank" rel="noopener">
        Read the paper &rarr;
      </a>
    </article>

    <article class="highlights__card" role="listitem">
      <figure class="highlights__figure">
        <img src="{{ site.baseurl }}/images/featured/hydride-anharmonic-vertex.png"
             alt="Superconducting Tc of seven hydrides at harmonic, anharmonic, and vertex-corrected levels of theory compared with experiment." />
      </figure>
      <h3 class="highlights__title">Anharmonicity &amp; nonadiabaticity in hydrides</h3>
      <p class="highlights__venue"><a href="https://arxiv.org/abs/2608.14949" target="_blank" rel="noopener"><em>arXiv</em>:2608.14949 (2026)</a></p>
      <p class="highlights__summary">
        Anharmonic phonons from machine-learned SSCHA combined with vertex-corrected full-bandwidth Eliashberg theory across H<sub>3</sub>S, YH<sub>6</sub>, YH<sub>9</sub>, LaBeH<sub>8</sub>, and PdH/D/T — with two diagnostics, <em>A</em><sub>&lambda;</sub> and <em>R</em><sub>V</sub>, that tell which approximation limits a given T<sub>c</sub> prediction.
      </p>
      <a class="highlights__doi"
         href="https://arxiv.org/abs/2608.14949"
         target="_blank" rel="noopener">
        Read the paper &rarr;
      </a>
    </article>

    <article class="highlights__card" role="listitem">
      <figure class="highlights__figure">
        <img src="{{ site.baseurl }}/images/featured/nbresi-gap-anharmonic.png"
             alt="Superconducting gap of NbReSi versus temperature with harmonic and anharmonic phonons, with and without vertex corrections." />
      </figure>
      <h3 class="highlights__title">Noncentrosymmetric NbReSi beyond Migdal&ndash;Eliashberg</h3>
      <p class="highlights__venue"><a href="https://arxiv.org/abs/2609.30564" target="_blank" rel="noopener"><em>arXiv</em>:2609.30564 (2026)</a></p>
      <p class="highlights__summary">
        Re-dominated breathing modes of the heavy-metal framework carry over 95% of the electron&ndash;phonon coupling; zero-point anharmonic hardening and the leading vertex correction together bring the calculated T<sub>c</sub> and gap of NbReSi into agreement with experiment, where harmonic theory overshoots by more than 60%.
      </p>
      <a class="highlights__doi"
         href="https://arxiv.org/abs/2609.30564"
         target="_blank" rel="noopener">
        Read the paper &rarr;
      </a>
    </article>

    <article class="highlights__card" role="listitem">
      <figure class="highlights__figure">
        <img src="{{ site.baseurl }}/images/featured/mxene-mbene-gap.png"
             alt="Superconducting gap of the MXene Mo2ScN2O2 versus temperature with harmonic and anharmonic phonons, its Fermi-surface distribution, and quasiparticle density of states." />
      </figure>
      <h3 class="highlights__title">2D superconductors: MXenes &amp; MBenes</h3>
      <p class="highlights__venue">
        <a href="https://doi.org/10.1038/s41524-026-02245-0" target="_blank" rel="noopener"><em>npj Comput. Mater.</em> <strong>12</strong>, 382 (2026)</a> &middot;
        <a href="https://doi.org/10.1039/d6tc02460b" target="_blank" rel="noopener"><em>J. Mater. Chem. C</em> <strong>14</strong>, 20259 (2026)</a>
      </p>
      <p class="highlights__summary">
        First-principles screening of surface-functionalized 2D materials: among 128 ordered double-metal MXenes, Mo<sub>2</sub>ScN<sub>2</sub>O<sub>2</sub> is predicted to be a two-gap superconductor with T<sub>c</sub> up to 52 K; among 36 hexagonal MBenes, 20 superconduct, led by Ti<sub>2</sub>B<sub>2</sub>O<sub>2</sub> (T<sub>c</sub> &asymp; 32 K), and several also host nontrivial band topology.
      </p>
      <a class="highlights__doi"
         href="https://doi.org/10.1038/s41524-026-02245-0"
         target="_blank" rel="noopener">
        Read the paper &rarr;
      </a>
    </article>

    <article class="highlights__card" role="listitem">
      <figure class="highlights__figure">
        <img src="{{ site.baseurl }}/images/featured/tias-symmetry-topology.png"
             alt="Orbital-resolved band structure of hexagonal TiAs and the symmetry-enforced degeneracy at the A point." />
      </figure>
      <h3 class="highlights__title">Symmetry-enforced topology in TiAs</h3>
      <p class="highlights__venue"><a href="https://arxiv.org/abs/2610.12925" target="_blank" rel="noopener"><em>arXiv</em>:2610.12925 (2026)</a></p>
      <p class="highlights__summary">
        In hexagonal TiAs, nonsymmorphic <em>P</em>6<sub>3</sub>/<em>mmc</em> symmetry enforces fourfold band degeneracies at the zone boundary and a strong topological index (&#8484;<sub>4</sub> = 2), while a Van Hove saddle point and Lifshitz transition shape the anisotropic Fermi surface behind the measured twofold angular magnetoresistance.
      </p>
      <a class="highlights__doi"
         href="https://arxiv.org/abs/2610.12925"
         target="_blank" rel="noopener">
        Read the paper &rarr;
      </a>
    </article>

    <article class="highlights__card" role="listitem">
      <figure class="highlights__figure">
        <img src="{{ site.baseurl }}/images/featured/zrsns3-raman-theory.png"
             alt="Measured and first-principles Raman spectra of ZrSnS3 with symmetry-labelled phonon modes." />
      </figure>
      <h3 class="highlights__title">Chiral phonons in quasi-1D ZrSnS<sub>3</sub></h3>
      <p class="highlights__venue"><a href="https://arxiv.org/abs/2608.22700" target="_blank" rel="noopener"><em>arXiv</em>:2608.22700 (2026)</a></p>
      <p class="highlights__summary">
        First-principles Raman spectra reproduce the measured modes of ZrSnS<sub>3</sub> within a few cm<sup>&minus;1</sup>, and phonon angular-momentum textures near avoided crossings explain the helicity-dependent Raman signatures of chiral phonons in this anisotropic photodetector material.
      </p>
      <a class="highlights__doi"
         href="https://arxiv.org/abs/2608.22700"
         target="_blank" rel="noopener">
        Read the paper &rarr;
      </a>
    </article>

    <article class="highlights__card" role="listitem">
      <figure class="highlights__figure">
        <img src="{{ site.baseurl }}/images/featured/h3s-vertex-correction.png"
             alt="Vertex corrections to the electron-phonon interaction in H3S and Pb, from DFT." />
      </figure>
      <h3 class="highlights__title">Vertex corrections in H<sub>3</sub>S</h3>
      <p class="highlights__venue"><a href="https://doi.org/10.1038/s41524-025-01818-9" target="_blank" rel="noopener"><em>npj Comput. Mater.</em> <strong>11</strong>, 342 (2025)</a></p>
      <p class="highlights__summary">
        First-principles electron-phonon vertex corrections reduce the predicted T<sub>c</sub> of H<sub>3</sub>S by roughly a quarter, while leaving conventional superconductors like Pb essentially untouched — refining the Migdal framework for high-pressure hydrides.
      </p>
      <a class="highlights__doi"
         href="https://doi.org/10.1038/s41524-025-01818-9"
         target="_blank" rel="noopener">
        Read the paper &rarr;
      </a>
    </article>

    <article class="highlights__card" role="listitem">
      <figure class="highlights__figure">
        <img src="{{ site.baseurl }}/images/featured/topological-transport.png"
             alt="Electrical conductivity of the Weyl semimetal TaAs family from first principles." />
      </figure>
      <h3 class="highlights__title">Transport in topological materials</h3>
      <p class="highlights__venue">
        <a href="https://doi.org/10.1103/d9np-11j1" target="_blank" rel="noopener"><em>Phys. Rev. B</em> <strong>113</strong>, 045202 (2026)</a> &middot;
        <a href="https://doi.org/10.1103/x8zl-w5x3" target="_blank" rel="noopener"><em>Phys. Rev. B</em> <strong>112</strong>, 104311 (2025)</a>
      </p>
      <p class="highlights__summary">
        Phonon-limited carrier transport in Weyl semimetals — established first for TaAs (2025) and then traced systematically across the TaAs family (2026) — resolving how Berry-curvature-rich bands and electron–phonon scattering jointly shape conductivity.
      </p>
      <a class="highlights__doi"
         href="https://doi.org/10.1103/d9np-11j1"
         target="_blank" rel="noopener">
        Read the paper &rarr;
      </a>
    </article>

    <article class="highlights__card" role="listitem">
      <figure class="highlights__figure">
        <img src="{{ site.baseurl }}/images/featured/na-graphite.png"
             alt="Emergent quantum phenomena in DFT-predicted Na-intercalated graphite compounds." />
      </figure>
      <h3 class="highlights__title">Na-intercalated graphite superconductors</h3>
      <p class="highlights__venue"><a href="https://doi.org/10.1103/PhysRevB.110.174508" target="_blank" rel="noopener"><em>Phys. Rev. B</em> <strong>110</strong>, 174508 (2024)</a></p>
      <p class="highlights__summary">
        A stability–superconductivity map for compressed Na-intercalated graphite — charting the stoichiometries and pressures that maximize phonon-mediated T<sub>c</sub> within the Migdal regime to guide experimental synthesis.
      </p>
      <a class="highlights__doi"
         href="https://doi.org/10.1103/PhysRevB.110.174508"
         target="_blank" rel="noopener">
        Read the paper &rarr;
      </a>
    </article>

    <article class="highlights__card" role="listitem">
      <figure class="highlights__figure">
        <img src="{{ site.baseurl }}/images/featured/h3s-isotope.png"
             alt="Isotope effect and anharmonic phonons in H3S versus D3S superconductors." />
      </figure>
      <h3 class="highlights__title">Non-adiabatic &amp; anharmonic H<sub>3</sub>S / D<sub>3</sub>S</h3>
      <p class="highlights__venue"><a href="https://doi.org/10.1002/andp.202500553" target="_blank" rel="noopener"><em>Annalen der Physik</em> <strong>538</strong>, e00553 (2026)</a></p>
      <p class="highlights__summary">
        Full-bandwidth ab initio Eliashberg calculations that quantify how non-adiabatic electron-phonon coupling and phonon anharmonicity jointly reshape the isotope effect and T<sub>c</sub> in H<sub>3</sub>S and D<sub>3</sub>S.
      </p>
      <a class="highlights__doi"
         href="https://doi.org/10.1002/andp.202500553"
         target="_blank" rel="noopener">
        Read the paper &rarr;
      </a>
    </article>

    <article class="highlights__card" role="listitem">
      <figure class="highlights__figure">
        <img src="{{ site.baseurl }}/images/featured/ife-light-matter.png"
             alt="First-principles inverse Faraday response across the 3d, 4d, and 5d transition metal series." />
      </figure>
      <h3 class="highlights__title">Inverse Faraday effect in metals</h3>
      <p class="highlights__venue">
        <a href="https://doi.org/10.1103/PhysRevB.111.174413" target="_blank" rel="noopener"><em>Phys. Rev. B</em> <strong>111</strong>, 174413 (2025)</a> &middot;
        <a href="https://doi.org/10.1103/PhysRevB.107.214432" target="_blank" rel="noopener"><em>Phys. Rev. B</em> <strong>107</strong>, 214432 (2023)</a> &middot;
        <a href="https://doi.org/10.1103/PhysRevMaterials.7.125202" target="_blank" rel="noopener"><em>Phys. Rev. Mater.</em> <strong>7</strong>, 125202 (2023)</a>
      </p>
      <p class="highlights__summary">
        A gauge-invariant first-principles theory of light-induced magnetization — formulated for non-magnetic metals using degenerate perturbation theory with Wannier interpolation (2023), validated by transient-ellipsometry measurements (2023), and traced systematically across the 3<em>d</em>, 4<em>d</em>, and 5<em>d</em> series (2025) to enable ultrafast optical control of magnetism.
      </p>
      <a class="highlights__doi"
         href="https://doi.org/10.1103/PhysRevB.111.174413"
         target="_blank" rel="noopener">
        Read the paper &rarr;
      </a>
    </article>

    <article class="highlights__card" role="listitem">
      <figure class="highlights__figure">
        <img src="{{ site.baseurl }}/images/featured/energy-materials.png"
             alt="Two-dimensional framework materials for next-generation battery anodes and cathodes." />
      </figure>
      <h3 class="highlights__title">Energy materials by design</h3>
      <p class="highlights__venue"><a href="https://doi.org/10.1021/acsaem.1c01164" target="_blank" rel="noopener"><em>ACS Appl. Energy Mater.</em> <strong>4</strong>, 7786 (2021)</a></p>
      <p class="highlights__summary">
        First-principles design of two-dimensional anodes and cathodes — Si<sub>2</sub>BN, graphyne, graphdiyne — for next-generation Al- and Mg-ion batteries, balancing capacity, diffusivity, and structural stability.
      </p>
      <a class="highlights__doi"
         href="https://doi.org/10.1021/acsaem.1c01164"
         target="_blank" rel="noopener">
        Read the paper &rarr;
      </a>
    </article>

    <article class="highlights__card" role="listitem">
      <figure class="highlights__figure">
        <img src="{{ site.baseurl }}/images/publications/si2bn-battery-fig.png"
             alt="Si2BN 2D nanosheet as an anode for Mg- and Al-ion batteries." />
      </figure>
      <h3 class="highlights__title">Si<sub>2</sub>BN for energy storage devices</h3>
      <p class="highlights__venue">
        <a href="https://doi.org/10.1021/acsanm.0c01747" target="_blank" rel="noopener"><em>ACS Appl. Nano Mater.</em> <strong>3</strong>, 9055 (2020)</a> &middot;
        <a href="https://doi.org/10.1016/j.est.2023.109913" target="_blank" rel="noopener"><em>J. Energy Storage</em> <strong>77</strong>, 109913 (2024)</a>
      </p>
      <p class="highlights__summary">
        The unique 2D Si<sub>2</sub>BN sheet is exploited as an anode for Mg-ion (2020) and high-capacity Al-ion (2024) batteries — its semimetallic electronic structure, low Mg/Al migration barrier, and high theoretical capacity enable fast charge/discharge cycles suitable for high-performance anodes.
      </p>
      <a class="highlights__doi"
         href="https://doi.org/10.1021/acsanm.0c01747"
         target="_blank" rel="noopener">
        Read the paper &rarr;
      </a>
    </article>

    <article class="highlights__card" role="listitem">
      <figure class="highlights__figure">
        <img src="{{ site.baseurl }}/images/featured/rs-fluorine-graphene.jpg"
             alt="Fluorine intercalation between graphene layers forming a dimerized spin lattice." />
      </figure>
      <h3 class="highlights__title">Suspended spin lattice in fluorine–graphene</h3>
      <p class="highlights__venue"><a href="https://doi.org/10.1103/PhysRevMaterials.4.074411" target="_blank" rel="noopener"><em>Phys. Rev. Mater.</em> <strong>4</strong>, 074411 (2020)</a></p>
      <p class="highlights__summary">
        Fluorine intercalated between graphene layers is pseudoatomized through bond stretching and charge transfer, stabilizing a spin-polarized ground state with long-range magnetic order — an artificial van der Waals spin lattice with the graphene host retaining its pristine bands.
      </p>
      <a class="highlights__doi"
         href="https://doi.org/10.1103/PhysRevMaterials.4.074411"
         target="_blank" rel="noopener">
        Read the paper &rarr;
      </a>
    </article>

    <article class="highlights__card" role="listitem">
      <figure class="highlights__figure">
        <img src="{{ site.baseurl }}/images/publications/CeO2-defect-fig.png"
             alt="Defect dynamics and CeO2/g-C3N4 heterojunction for photocatalysis." />
      </figure>
      <h3 class="highlights__title">Catalytic activities of defect / heterostructure CeO<sub>2</sub></h3>
      <p class="highlights__venue">
        <a href="https://doi.org/10.1002/adfm.202513933" target="_blank" rel="noopener"><em>Adv. Funct. Mater.</em> <strong>36</strong>, e13933 (2026)</a> &middot;
        <a href="https://doi.org/10.1021/acsami.5c10272" target="_blank" rel="noopener"><em>ACS Appl. Mater. Interfaces</em> <strong>17</strong>, 48941 (2025)</a>
      </p>
      <p class="highlights__summary">
        First-principles analysis of photo-excited defect dynamics in CeO<sub>2</sub> and of the electrostatic-self-assembled CeO<sub>2</sub>/g-C<sub>3</sub>N<sub>4</sub> heterojunction — two routes that respectively enhance CO<sub>2</sub> photoreduction and photocatalytic hydrogen evolution on ceria surfaces.
      </p>
      <a class="highlights__doi"
         href="https://doi.org/10.1002/adfm.202513933"
         target="_blank" rel="noopener">
        Read the paper &rarr;
      </a>
    </article>

    <article class="highlights__card" role="listitem">
      <figure class="highlights__figure">
        <img src="{{ site.baseurl }}/images/publications/tio2-nanorod-fig.jpg"
             alt="Swift heavy-ion irradiation modifying TiO2 nanorods." />
      </figure>
      <h3 class="highlights__title">Irradiation-induced activity in TiO<sub>2</sub></h3>
      <p class="highlights__venue">
        <a href="https://doi.org/10.1016/j.mseb.2026.119210" target="_blank" rel="noopener"><em>Mater. Sci. Eng. B</em> <strong>326</strong>, 119210 (2026)</a> &middot;
        <a href="https://doi.org/10.1039/D1NA00666E" target="_blank" rel="noopener"><em>Nanoscale Adv.</em> <strong>4</strong>, 241 (2022)</a>
      </p>
      <p class="highlights__summary">
        Swift heavy-ion irradiation tailors the crystallinity, morphology, and electronic structure of TiO<sub>2</sub> nanorods via a thermal-spike mechanism — unlocking anomalous gas-sensing characteristics and modified catalytic activity beyond what pristine growth can deliver.
      </p>
      <a class="highlights__doi"
         href="https://doi.org/10.1016/j.mseb.2026.119210"
         target="_blank" rel="noopener">
        Read the paper &rarr;
      </a>
    </article>

    <article class="highlights__card" role="listitem">
      <figure class="highlights__figure">
        <img src="{{ site.baseurl }}/images/featured/rs-ba2mnteo6.jpg"
             alt="Triangular lattice of Mn2+ spins in the double perovskite Ba2MnTeO6." />
      </figure>
      <h3 class="highlights__title">Magnetic order in Ba<sub>2</sub>MnTeO<sub>6</sub></h3>
      <p class="highlights__venue"><a href="https://doi.org/10.1038/s41598-021-84876-5" target="_blank" rel="noopener"><em>Sci. Rep.</em> <strong>11</strong>, 6959 (2021)</a></p>
      <p class="highlights__summary">
        Experiment and DFT+U together resolve competing intra- and inter-layer AFM exchanges on the Mn<sup>2+</sup> triangular lattice of Ba<sub>2</sub>MnTeO<sub>6</sub>, stabilizing a 3D long-range magnetic ordering that matches the measured Curie–Weiss temperature at <em>U</em> = 5.75 eV.
      </p>
      <a class="highlights__doi"
         href="https://doi.org/10.1038/s41598-021-84876-5"
         target="_blank" rel="noopener">
        Read the paper &rarr;
      </a>
    </article>

    <article class="highlights__card" role="listitem">
      <figure class="highlights__figure">
        <img src="{{ site.baseurl }}/images/featured/rs-graphene-tio2.jpg"
             alt="Low-strain commensurate graphene/TiO2 interface with Dirac-cone preservation." />
      </figure>
      <h3 class="highlights__title">Graphene / TiO<sub>2</sub> interface</h3>
      <p class="highlights__venue"><a href="https://doi.org/10.1016/j.apsusc.2020.148709" target="_blank" rel="noopener"><em>Appl. Surf. Sci.</em> <strong>542</strong>, 148709 (2021)</a></p>
      <p class="highlights__summary">
        A low-strain commensurate graphene/TiO<sub>2</sub> interface preserves graphene's gapless Dirac bands under strain; in the AB-stacked bilayer, interfacial charge transfer opens a narrow bandgap — enabling visible-light-sensitized photocatalysis.
      </p>
      <a class="highlights__doi"
         href="https://doi.org/10.1016/j.apsusc.2020.148709"
         target="_blank" rel="noopener">
        Read the paper &rarr;
      </a>
    </article>

    <article class="highlights__card" role="listitem">
      <figure class="highlights__figure">
        <img src="{{ site.baseurl }}/images/featured/rs-sp2deg.jpg"
             alt="Double-perovskite heterostructure hosting a spin-polarized two-dimensional electron gas." />
      </figure>
      <h3 class="highlights__title">Spin-polarized 2DEG in oxide heterostructures</h3>
      <p class="highlights__venue"><a href="https://doi.org/10.1103/PhysRevB.98.115155" target="_blank" rel="noopener"><em>Phys. Rev. B</em> <strong>98</strong>, 115155 (2018)</a></p>
      <p class="highlights__summary">
        A non-polar oxide heterostructure Sr<sub>2</sub>FeMoO<sub>6</sub>/La<sub>2</sub>CoMnO<sub>6</sub> realizes a spin-polarized two-dimensional electron gas through quantum confinement and orbital manipulation — a route distinct from LaAlO<sub>3</sub>/SrTiO<sub>3</sub>-like polar interfaces.
      </p>
      <a class="highlights__doi"
         href="https://doi.org/10.1103/PhysRevB.98.115155"
         target="_blank" rel="noopener">
        Read the paper &rarr;
      </a>
    </article>

    <article class="highlights__card" role="listitem">
      <figure class="highlights__figure">
        <img src="{{ site.baseurl }}/images/featured/rs-co2-tio2.jpg"
             alt="Three-state model for CO2 adsorption on anatase TiO2(001) surface." />
      </figure>
      <h3 class="highlights__title">Three-state model of CO<sub>2</sub> on TiO<sub>2</sub>(001)</h3>
      <p class="highlights__venue"><a href="https://doi.org/10.1103/PhysRevMaterials.2.115801" target="_blank" rel="noopener"><em>Phys. Rev. Mater.</em> <strong>2</strong>, 115801 (2018)</a></p>
      <p class="highlights__summary">
        A three-state model couples surface deformation, charge transfer, and molecular-orbital bonding to explain CO<sub>2</sub> adsorption on anatase TiO<sub>2</sub>(001) — predicting uniaxial, long-ranged interactions and strong binding-energy anisotropy confirmed by density-of-states analysis.
      </p>
      <a class="highlights__doi"
         href="https://doi.org/10.1103/PhysRevMaterials.2.115801"
         target="_blank" rel="noopener">
        Read the paper &rarr;
      </a>
    </article>

    <article class="highlights__card" role="listitem">
      <figure class="highlights__figure">
        <img src="{{ site.baseurl }}/images/featured/rs-facet-tio2.jpg"
             alt="Reactivity order across anatase TiO2 facets for CO2 and H2O co-adsorption." />
      </figure>
      <h3 class="highlights__title">Facet-dependent CO<sub>2</sub> catalysis on TiO<sub>2</sub></h3>
      <p class="highlights__venue"><a href="https://doi.org/10.1016/j.apsusc.2020.147330" target="_blank" rel="noopener"><em>Appl. Surf. Sci.</em> <strong>531</strong>, 147330 (2020)</a></p>
      <p class="highlights__summary">
        Ranking CO<sub>2</sub>, H<sub>2</sub>O, and co-adsorption-driven bicarbonate formation across low-index anatase TiO<sub>2</sub> facets — including the reconstructed (1×4)-(001) — with the change in exchange–correlation energy serving as a quantitative bond-strength indicator.
      </p>
      <a class="highlights__doi"
         href="https://doi.org/10.1016/j.apsusc.2020.147330"
         target="_blank" rel="noopener">
        Read the paper &rarr;
      </a>
    </article>

    <article class="highlights__card" role="listitem">
      <figure class="highlights__figure">
        <img src="{{ site.baseurl }}/images/featured/rs-no2-tio2.jpg"
             alt="Reaction pathway for NO2 dissociation on rutile TiO2(110) surface." />
      </figure>
      <h3 class="highlights__title">NO<sub>2</sub> dissociation on rutile TiO<sub>2</sub>(110)</h3>
      <p class="highlights__venue"><a href="https://doi.org/10.1021/acs.jpcc.0c00525" target="_blank" rel="noopener"><em>J. Phys. Chem. C</em> <strong>124</strong>, 8786 (2020)</a></p>
      <p class="highlights__summary">
        DFT reaction-pathway analysis for NO<sub>2</sub> on rutile TiO<sub>2</sub>(110): NO<sub>2</sub> dimerizes into a short-lived N<sub>2</sub>O<sub>4</sub> that dissociates to ionic species and, with H<sub>2</sub>O present, converts to HONO and HNO<sub>3</sub> — a roadmap for toxic-gas conversion on oxide surfaces.
      </p>
      <a class="highlights__doi"
         href="https://doi.org/10.1021/acs.jpcc.0c00525"
         target="_blank" rel="noopener">
        Read the paper &rarr;
      </a>
    </article>

    </div>
    <button type="button" class="slider__btn slider__btn--next" data-slider-next aria-label="Next highlights">&rsaquo;</button>
  </div>
  <script>
    (function(){
      var track = document.querySelector('[data-slider-track]');
      var prev  = document.querySelector('[data-slider-prev]');
      var next  = document.querySelector('[data-slider-next]');
      if (!track || !prev || !next) return;
      function step(){ return Math.max(200, track.clientWidth * 0.85); }
      prev.addEventListener('click', function(){ track.scrollBy({left: -step(), behavior: 'smooth'}); });
      next.addEventListener('click', function(){ track.scrollBy({left:  step(), behavior: 'smooth'}); });
    })();
  </script>
</section>

<section class="home__themes" aria-labelledby="themes-heading">
  <h2 id="themes-heading">Research themes</h2>
  <div class="themes">
    <div class="themes__tile">
      <h3>Superconductivity &amp; electron-phonon coupling</h3>
      <p>Phonon-mediated pairing beyond Migdal, vertex corrections, anharmonicity, and first-principles design of ambient-pressure superconductors.</p>
    </div>
    <div class="themes__tile">
      <h3>Topological transport &amp; Berry curvature</h3>
      <p>Phonon-limited carrier transport in Weyl and Dirac semimetals; Berry-curvature-driven anomalous responses from first principles.</p>
    </div>
    <div class="themes__tile">
      <h3>Light–matter interaction</h3>
      <p>Inverse Faraday effect across 3<em>d</em>–5<em>d</em> metals, non-thermal phase transitions, and ultrafast optical control of magnetism.</p>
    </div>
    <div class="themes__tile">
      <h3>Energy materials &amp; catalysis</h3>
      <p>Design of two-dimensional battery anodes (Si<sub>2</sub>BN, graphdiyne, graphyne) and catalytically active oxide surfaces and interfaces.</p>
    </div>
  </div>
</section>

<section class="home__pubs" aria-labelledby="pubs-heading">
  <h2 id="pubs-heading">Selected publications</h2>
  <ol class="pubs">
    <li>
      <span class="pubs__authors"><strong>S.&nbsp;B.&nbsp;Mishra</strong>, Z.&nbsp;Liu, S.&nbsp;Tiwari, F.&nbsp;Giustino, E.&nbsp;R.&nbsp;Margine.</span>
      <a class="pubs__title" href="https://doi.org/10.1103/d9np-11j1" target="_blank" rel="noopener">Comparative study of phonon-limited carrier transport in the Weyl semimetal TaAs family.</a>
      <span class="pubs__venue">Phys. Rev. B <strong>113</strong>, 045202 (2026).</span>
    </li>
    <li>
      <span class="pubs__authors"><strong>S.&nbsp;B.&nbsp;Mishra</strong>, E.&nbsp;R.&nbsp;Margine.</span>
      <a class="pubs__title" href="https://doi.org/10.1002/andp.202500553" target="_blank" rel="noopener">Nonadiabatic and anharmonic effects in high-pressure H<sub>3</sub>S and D<sub>3</sub>S superconductors.</a>
      <span class="pubs__venue">Annalen der Physik <strong>538</strong>, e00553 (2026).</span>
    </li>
    <li>
      <span class="pubs__authors"><strong>S.&nbsp;B.&nbsp;Mishra</strong>, H.&nbsp;Mori, E.&nbsp;R.&nbsp;Margine.</span>
      <a class="pubs__title" href="https://doi.org/10.1038/s41524-025-01818-9" target="_blank" rel="noopener">Electron-phonon vertex correction effect in superconducting H<sub>3</sub>S.</a>
      <span class="pubs__venue">npj Computational Materials <strong>11</strong>, 342 (2025).</span>
    </li>
    <li>
      <span class="pubs__authors"><strong>S.&nbsp;B.&nbsp;Mishra</strong>.</span>
      <a class="pubs__title" href="https://doi.org/10.1103/PhysRevB.111.174413" target="_blank" rel="noopener">Inverse Faraday effect in 3<em>d</em>, 4<em>d</em>, and 5<em>d</em> transition metals.</a>
      <span class="pubs__venue">Phys. Rev. B <strong>111</strong>, 174413 (2025).</span>
    </li>
    <li>
      <span class="pubs__authors">Z.&nbsp;Liu, <strong>S.&nbsp;B.&nbsp;Mishra</strong>, J.-M.&nbsp;Lihm, S.&nbsp;Poncé, E.&nbsp;R.&nbsp;Margine.</span>
      <a class="pubs__title" href="https://doi.org/10.1103/x8zl-w5x3" target="_blank" rel="noopener">Phonon-limited carrier transport in the Weyl semimetal TaAs.</a>
      <span class="pubs__venue">Phys. Rev. B <strong>112</strong>, 104311 (2025).</span>
    </li>
    <li>
      <span class="pubs__authors">X.&nbsp;Zhang, <strong>S.&nbsp;B.&nbsp;Mishra</strong>, E.&nbsp;R.&nbsp;Margine, E.&nbsp;Kioupakis.</span>
      <a class="pubs__title" href="https://doi.org/10.1103/wx8d-6trp" target="_blank" rel="noopener">Cubic BeB<sub>2</sub>: a metastable <em>p</em>-type conductive material from first principles.</a>
      <span class="pubs__venue">Phys. Rev. B <strong>112</strong>, 155206 (2025).</span>
    </li>
    <li>
      <span class="pubs__authors"><strong>S.&nbsp;B.&nbsp;Mishra</strong>, E.&nbsp;T.&nbsp;Marcial, S.&nbsp;Debata, A.&nbsp;N.&nbsp;Kolmogorov, E.&nbsp;R.&nbsp;Margine.</span>
      <a class="pubs__title" href="https://doi.org/10.1103/PhysRevB.110.174508" target="_blank" rel="noopener">Stability–superconductivity map for compressed Na-intercalated graphite.</a>
      <span class="pubs__venue">Phys. Rev. B <strong>110</strong>, 174508 (2024).</span>
    </li>
    <li>
      <span class="pubs__authors"><strong>S.&nbsp;B.&nbsp;Mishra</strong>, S.&nbsp;Coh.</span>
      <a class="pubs__title" href="https://doi.org/10.1103/PhysRevB.107.214432" target="_blank" rel="noopener">Spin contribution to the inverse Faraday effect of nonmagnetic metals.</a>
      <span class="pubs__venue">Phys. Rev. B <strong>107</strong>, 214432 (2023).</span>
    </li>
    <li>
      <span class="pubs__authors"><strong>S.&nbsp;B.&nbsp;Mishra</strong>, Abhijitha V.&nbsp;G., S.&nbsp;Ramaprabhu, B.&nbsp;R.&nbsp;K.&nbsp;Nanda.</span>
      <a class="pubs__title" href="https://doi.org/10.1021/acsaem.1c01164" target="_blank" rel="noopener">Graphdiyne — a promising cathode material for aluminium dual-ion batteries.</a>
      <span class="pubs__venue">ACS Appl. Energy Mater. <strong>4</strong>, 7786 (2021).</span>
    </li>
    <li>
      <span class="pubs__authors">P.&nbsp;Panigrahi, <strong>S.&nbsp;B.&nbsp;Mishra</strong>, T.&nbsp;Hussain, B.&nbsp;R.&nbsp;K.&nbsp;Nanda, R.&nbsp;Ahuja.</span>
      <a class="pubs__title" href="https://doi.org/10.1021/acsanm.0c01747" target="_blank" rel="noopener">Si<sub>2</sub>BN nanosheets as anode materials for magnesium-ion batteries.</a>
      <span class="pubs__venue">ACS Appl. Nano Mater. <strong>3</strong>, 9055 (2020).</span>
    </li>
  </ol>
  <p style="margin-top:1.25rem;font-size:14px;color:#6b6b6b;">
    See the <a href="{{ site.baseurl }}/publications/">full publication list</a> for all work.
  </p>
</section>

<section class="home__cv" aria-labelledby="cv-heading">
  <h2 id="cv-heading">Curriculum vitae</h2>
  <p>
    <a class="cv-link"
       href="{{ site.baseurl }}/cv/">
      View full CV &rarr;
    </a>
  </p>
</section>

<section id="contact" class="home__contact contact" aria-labelledby="contact-heading">
  <h2 id="contact-heading">Contact</h2>
  <p>Department of Electrical &amp; Computer Engineering<br>
  University of Maryland, College Park, MD 20742</p>
</section>
