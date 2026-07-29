# An Enstrophy-Weighted Directional Fisher Information Regularity Criterion for the 3D Navier-Stokes Equations

**Author:** David Kogan  
**Date:** May 2026  
**Contact:** davidkny22@gmail.com

## Abstract

We introduce the enstrophy-weighted directional Fisher information D_2(t) = int |omega|^2 |nabla xi|^2 dx, where omega is the vorticity and xi = omega/|omega| its direction, and prove the conditional regularity criterion:

> If int_0^T D_2(t)^{2/3} dt < infinity, then the solution remains regular on [0,T].

The exponent 2/3 is exactly scale-critical. The proof exploits an algebraic identity: the divergence-free condition eliminates all derivatives of the vorticity magnitude from the vortex stretching integral, leaving an estimate in terms of angular variation weighted by enstrophy.

The result provides a scale-critical continuation criterion related to the geometric program of Constantin-Fefferman (1993) and Beirao da Veiga-Berselli (2002), replacing pointwise or unweighted alignment hypotheses with a single enstrophy-weighted integral quantity.

## Files

- `paper/navier-stokes-regularity-criterion.tex` - Journal version (14 pages)
- `paper/navier-stokes-regularity-criterion.pdf` - Journal version (compiled)
- `paper/navier-stokes-regularity-criterion-extended.tex` - Extended version with research methodology (16 pages)
- `paper/navier-stokes-regularity-criterion-extended.pdf` - Extended version (compiled)

## Novelty

A systematic literature review covering 913 sources, carried out with model assistance across arXiv, Springer, and other repositories, found no prior work using the quadratic-vorticity-weighted functional D_2 as a Navier-Stokes regularity criterion. The nearest predecessor located was Constantin (1990), which carries a single power of |omega|. Related geometric criteria are scattered across the literature under varied terminology, so expert review would be needed to settle the question definitively.

## Provenance

All commits are GPG-signed. OpenTimestamps proof (.ots) files are included for cryptographic timestamping of the paper files.

## Copyright

Copyright (c) 2026 David Kogan. All rights reserved. No part of this work may be reproduced, distributed, or transmitted in any form without the prior written permission of the author.

## Development and verification

The idea behind this paper started with a framework I developed for how order and disorder compete in physical systems. That framework suggested treating blow-up as a form of disorder, and the alignment of the vorticity direction field as the structure that holds it back.

I then examined a range of Navier-Stokes scenarios through that lens, moving back and forth between physical reasoning and mathematical attack until the idea had a workable mathematical foundation. That work was done with the assistance of large language models, Claude (Anthropic) and GPT-5.5 Pro (OpenAI), whose role was to turn my physical reasoning into formal mathematics. The work ran across many separate sessions, with conceptual directions, candidate functionals, lemmas, dead ends, and abandoned branches carried from one session to the next, both so that dead ends were not repeated and so that they could be examined for where they converged, which constraints kept reappearing, and how those constraints narrowed what could still work.

I chose the problem, selected and rejected the candidate functionals, and decided to work inside the enstrophy equation rather than the spectral transfer. The mathematical derivations, including the angular identity and the main estimates, were produced by the models under my direction. They were then reviewed many times over by those same models, with each round asked to find errors, until nothing further could be found beyond wording.

The manuscript itself was written the same way. A first draft was produced by the models from a written record of the mathematical results, and I then revised it across several versions, directing its structure, framing, and wording.

I checked the citations myself. The literature search and the check for novelty were also done with model assistance.

**The proof has not been checked by an independent human expert.**

I take full responsibility for the contents of this work.
