I'm a machine learning engineer. I work on both research and production systems, and usually just try to figure out where things are wrong. My day job is mostly document AI, so I focus on finding structure in messy data sources and making the models and pipelines robust and reliable.

Outside of work it's the same instinct. In research I mostly care about whether the numbers hold up, whether a change actually helps, and how far a model can shrink before it gets worse. In open source, a lot of what I do is fixing libraries that give wrong answers, like math functions that lose digits or blow up at extreme inputs. I also bring methods from papers into libraries people already use, and build forensics tools on the side for spotting encrypted data.

When I'm not at a keyboard, I'm probably out rock climbing, canyoneering, building something in my garage, or safely doing something slightly reckless outdoors.

#### Selected open-source work

- **lineax**: added `RandomisedHEVD` and `RandomisedSVD`, solvers for low-rank linear systems in JAX that use matrix-vector products only ([#294](https://github.com/patrick-kidger/lineax/pull/294), [#295](https://github.com/patrick-kidger/lineax/pull/295))
- **RapidFuzz**: added a Smith-Waterman local alignment metric, in C++ ([rapidfuzz-cpp #143](https://github.com/rapidfuzz/rapidfuzz-cpp/pull/143), [#145](https://github.com/rapidfuzz/rapidfuzz-cpp/pull/145)) and Python ([RapidFuzz #534](https://github.com/rapidfuzz/RapidFuzz/pull/534))
- **Boost.Math**: fixed `gamma_p`, `gamma_q` and their logs, which lost accuracy for large `a` with `x` close to `a` and threw an error from `a` ≈ 2·10¹⁰ ([#1700](https://github.com/boostorg/math/pull/1700))
- **dit**: fixed the Rényi, Tsallis and Hellinger measures, which returned infinity or nan at large orders and lost most of their digits near order 1 ([#375](https://github.com/dit/dit/pull/375))
- **Expanded Entropy**: an Autopsy module I wrote that flags possibly encrypted files by Min entropy instead of Shannon entropy, then tells compressed data from ciphertext. It's listed in Sleuth Kit's official add-on repository ([repo](https://github.com/david-gary/expanded_entropy), [#36](https://github.com/sleuthkit/autopsy_addon_modules/pull/36))
