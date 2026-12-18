Pull requests I've had merged into open-source projects, by area.

#### Numerical computing and machine learning

- **Boost.Math**: fixed `gamma_p`, `gamma_q` and their logs, which lost accuracy for large `a` with `x` close to `a` and threw an error from `a` ≈ 2·10¹⁰ ([#1700](https://github.com/boostorg/math/pull/1700))
- **dit**: fixed the Rényi, Tsallis and Hellinger measures, which returned infinity or nan at large orders and lost most of their digits near order 1 ([#375](https://github.com/dit/dit/pull/375))
- **lineax**: added `RandomisedHEVD` and `RandomisedSVD`, solvers for low-rank linear systems in JAX that use matrix-vector products only ([#294](https://github.com/patrick-kidger/lineax/pull/294), [#295](https://github.com/patrick-kidger/lineax/pull/295))
- **scikit-rmt**: made the package import and pass its tests on SciPy 1.15+, NumPy 2 and Python 3.13 ([#38](https://github.com/AlejandroSantorum/scikit-rmt/pull/38))
- **pytorch_optimizer**: fixed `maximize=True` in Adan and DAdaptAdan, which took their first gradient difference from the gradient before negating it ([#675](https://github.com/kozistr/pytorch_optimizer/pull/675))

#### String matching

- **RapidFuzz**: added a Smith-Waterman local alignment metric, in C++ ([rapidfuzz-cpp #143](https://github.com/rapidfuzz/rapidfuzz-cpp/pull/143), [#145](https://github.com/rapidfuzz/rapidfuzz-cpp/pull/145)) and Python ([RapidFuzz #534](https://github.com/rapidfuzz/RapidFuzz/pull/534))

#### Digital forensics

- **Expanded Entropy**: an Autopsy module I wrote that flags possibly encrypted files by Min entropy instead of Shannon entropy, then tells compressed data from ciphertext. It's listed in Sleuth Kit's official add-on repository ([repo](https://github.com/david-gary/expanded_entropy), [#36](https://github.com/sleuthkit/autopsy_addon_modules/pull/36))
- **bulk_extractor**: fixed a search that skipped the byte after a failed candidate, so eight scanners missed some features ([#701](https://github.com/simsong/bulk_extractor/pull/701)), and two bugs in the path printer ([#702](https://github.com/simsong/bulk_extractor/pull/702), [#703](https://github.com/simsong/bulk_extractor/pull/703))

**In review:** R2D2 and R2D2M2 priors for bambi ([#1150](https://github.com/bambinos/bambi/pull/1150)), a `target_rank` option for lineax's randomized solvers ([#302](https://github.com/patrick-kidger/lineax/pull/302)), LZFSE and LZVN decoding for bulk_extractor ([#704](https://github.com/simsong/bulk_extractor/pull/704)), and Drive Composition Sampler, a second Autopsy module ([#42](https://github.com/sleuthkit/autopsy_addon_modules/pull/42))
