# Metamaterials, Transformation Optics and Metasurfaces: engineered structural material parameters, negative refraction, coordinate-transform optics and phase-discontinuity flat optics

- Date: 2026-12-07 06:09 (Asia/Shanghai)
- Field: Physics
- Status: Open — formal statement, NOT proved

## Background

The electromagnetic response of natural materials is governed by the permittivity epsilon and permeability mu, whose available ranges are limited by naturally occurring substances. Metamaterials are artificial composites built from subwavelength meta-atoms arranged periodically or aperiodically, realizing effective epsilon and mu tensors unavailable in natural matter (including cases where both are negative), so that electromagnetic waves can be controlled at subwavelength scales.

The early theory traces back to the 1968 theoretical analysis of a negative-refractive-index slab by Soviet physicist Victor Veselago. From the late 1990s to the early 2000s, John B. Pendry (Chair in Theoretical Solid State Physics, Imperial College London) proposed wire-grid structures for a negative effective permittivity (1996) and split-ring resonators (SRRs) for a negative effective permeability (1999), and in 2000 put forward the perfect-lens / superlens concept for a negative-refraction slab. David R. Smith (Duke University) and collaborators fabricated a composite medium with simultaneously negative permeability and permittivity in the microwave regime (Smith, Padilla, Vier, Nemat-Nasser, Schultz, Phys. Rev. Lett. 84:4184-4187, 2000); negative refraction was then observed experimentally by Shelby, Schultz and Smith in 2001.

In 2006, Pendry, Schurig and Smith published Controlling Electromagnetic Fields in Science 312:1780-1782, establishing transformation optics from the form invariance of Maxwell equations under coordinate transformation: a desired field-line geometry is mapped to a spatially distributed material-parameter tensor. Independently, Ulf Leonhardt presented a conformal-mapping geometric-optics correspondence in Science 312:1777-1780 (2006). The Smith group then demonstrated a microwave invisibility cloak (Schurig, Mock, Justice et al., Science 314:977-980, 2006).

On the two-dimensional side, the group of Federico Capasso (Robert L. Wallace Professor of Applied Physics, Harvard SEAS) published Light Propagation with Phase Discontinuities: Generalized Laws of Reflection and Refraction in Science 334(6054):333-337 (2011). V-shaped optical antenna arrays imprint an abrupt phase at the interface, yielding generalized laws of reflection and refraction and founding the metasurface field; aberration-free ultrathin flat lenses and axicons followed.

Recognitions listed only where verified: Pendry received the 2014 Kavli Prize in Nanoscience, the 2024 Kyoto Prize in Advanced Technology and the 2025 Royal Society Copley Medal; Pendry, Schultz and Smith were named 2023 Clarivate Citation Laureates in Physics for the prediction and discovery of negative refraction. This direction has long been listed among high-impact candidates by Nobel observers, but has not yet received a Nobel Prize as of this repository.

## Proposition

The core open question: under a given target coordinate transformation (or target wavefront / field-line geometry) and subwavelength structural constraints, how can one decide whether the required effective dielectric and permeability tensors are realizable by actual structures, and realize them over a broad band at low loss and with manufacturable fabrication.

Plain-language statement:

- Transformation optics translates the form invariance of Maxwell equations under a coordinate transformation x to x-prime into spatially varying material parameters epsilon(r) and mu(r).
- For a metasurface, the phase gradient along the interface, grad Phi(r_s), replaces the gradual phase accumulated in a bulk material and enters the generalized Snell law, determining anomalous reflection and refraction directions.
- Propositions to formalize include the realizability domain of a target tensor within a chosen meta-atom family, the boundary conditions for broadband and low-loss realization, and the reachable range of phase, amplitude and polarization control when planar metasurfaces replace three-dimensional metamaterials.

The Lean 4 file in this repository provides only an open-problem stub (candidateStatement : Prop := True); theorem candidate is marked with sorry as an unfinished proof and does not represent a proved proposition.

## Expected Contribution

If the realization conditions and realizability domains are systematically characterized, the expected value includes:

- Theory: unifying the transformation-optics coordinate-to-material correspondence and the metasurface phase-discontinuity model within a common effective-medium and wavefront-design framework.
- Devices and manufacturing: supporting manufacturable planar metalenses, ultrathin polarization components, planar beam shaping and wavefront-control devices toward consumer imaging, communications and sensing.
- Cross-disciplinary extension: the metamaterial concept has extended to acoustic, elastic-wave and thermal-transport wave physics.

## Limits and Risks

- Evidence boundary: negative refraction, the microwave cloak and the metasurface generalized refraction laws have experimental verification, but low-loss, broadband, large-aperture devices in the visible remain engineering and materials challenges; superlens subwavelength imaging is limited by real loss and fabrication precision.
- Open disputes and difficulties: intrinsic optical-band loss, structural complexity and semiconductor-process compatibility of three-dimensional metamaterials; inverse design from a transformation-optics target to manufacturable meta-atoms still relies heavily on numerical optimization.
- Selection nature: the possible-award framing is a selection judgment based on public research热度, citation impact and existing milestones and honors; it is not an award prediction and does not claim an original research result from this repository. (Note: the prior sentence in the Chinese original refers to public research visibility; this English version keeps the same scope.)
- Adjacent boundaries: this repository focuses on engineered structural material parameters, negative refraction, coordinate-transform optics and two-dimensional metasurfaces. The separately catalogued topological photonics topic concerns topological bands and edge states in photonic crystals and coupled resonators; the two main lines differ. This direction does not overlap with already-awarded areas such as giant magnetoresistance (2007) or graphene (2010).

## References

1. Pendry J. B., Schurig D., Smith D. R., Controlling Electromagnetic Fields, Science 312:1780-1782 (2006). https://www.science.org/doi/10.1126/science.1125907
2. Yu N., Genevet P., Kats M. A., Aieta F., Tetienne J.-P., Capasso F., Gaburro Z., Light Propagation with Phase Discontinuities: Generalized Laws of Reflection and Refraction, Science 334(6054):333-337 (2011). https://www.science.org/doi/10.1126/science.1210713
3. Capasso Group publication page (2011 generalized refraction/reflection-law paper). https://capasso.seas.harvard.edu/publications/light-propagation-phase-discontinuities-generalized-laws-reflection-and
4. Advances and Frontiers in Metamaterials, Frontiers in Materials (2021), including the Smith-group 2000 composite medium and negative-refraction review. https://www.frontiersin.org/articles/10.3389/fmats.2021.685025/full
5. Bending the laws of optics with metamaterials: an interview with John Pendry, National Science Review 5(2):200 (2017). https://academic.oup.com/nsr/article/5/2/200/4209243
6. Royal Society, 2025 Medals and Awards Recipients (Pendry, 2025 Copley Medal). https://www.royalsociety.org/news/2025/08/medals-and-awards-recipients-2025/
7. Metamaterials: From fundamental physics to intelligent design, Interdisciplinary Materials (2022), metasurface and metalens review. https://onlinelibrary.wiley.com/doi/10.1002/idm2.12049

## Repository Structure

- README.md: Chinese summary (this document is the English counterpart)
- README.en.md: English summary aligned section by section with the Chinese version
- Topic.lean: Lean 4 open-problem stub (namespace NobelDaily; sorry marks an unfinished proof)
- lakefile.toml: Lake project configuration; default target and lean_lib are named NobelDaily
- lean-toolchain: pinned Lean 4 toolchain version
- .gitignore: ignores build artifacts and manifest files
- CHANGELOG.md: bilingual version changelog

## License

Code and documentation in this repository are released under the Apache-2.0 license. Third-party literature listed in References remains copyrighted by its original publishers; this repository provides academic citation and links only.

## Honesty Boundary and Unverified Statement

- This repository does not store or commit any credentials, tokens or passwords.
- The cloud runtime has no Lean toolchain or Mathlib cache; lake build is not guaranteed to pass. The sorry in Topic.lean does not mean a completed proof, and the file has not been compiled and verified in the cloud.
- The possible-award framing is a selection judgment based on public visibility and influence only; it is not an award prediction for any institution or individual and does not represent original research. Factual statements are traceable to the References above.
