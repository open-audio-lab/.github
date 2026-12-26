<div align="center">
  <img src="https://raw.githubusercontent.com/open-audio-lab/.github/main/profile/assets/oal-logo.png" alt="Open Audio Lab (OAL) logo" width="220">

  # Open Audio Lab (OAL)

  **Explore. Analyse. Synthesize.**

  Open-source digital signal processing, audio analysis, synthesis and inverse signal reconstruction.
</div>

## About

Open Audio Lab is an open-source initiative developing a modular toolkit for understanding, generating and transforming audio signals. Our goal is to make DSP algorithms reusable, transparent, testable and accessible to developers, researchers and audio practitioners.

OAL combines classical signal processing with model-based analysis and adaptive optimisation. Instead of merely detecting characteristics of a signal, the project aims to reconstruct plausible explanations for what is heard and use the resulting models to refine the analysis.

> **Project status:** Planning and specification. The initial requirements specification is version **0.1.0 Draft**. The components below are planned capabilities, not currently available releases.

## Planned DSP components

| Component | Planned capabilities |
| --- | --- |
| DSP Core | FFT, STFT, CQT, wavelets, correlation, convolution, resampling, filter banks and signal routing |
| Audio Analyser | Polyphonic pitch detection, transcription, onset detection, source separation, spectral features and effect recognition |
| Modular Synthesizer | Virtual analogue and digital synthesis: additive, subtractive, AM, FM, PM, wavetable, granular, sampling and physical modelling |
| Filters & Effects | FIR/IIR, virtual analogue filters, EQ, chorus, flanger, phaser, delay, reverb, distortion and dynamics processing |
| Inverse DSP | Analysis-by-Synthesis, iterative residual analysis, parameter estimation, effect-chain hypotheses and controlled effect removal |
| Adaptive Optimisation | Bounded parameter search, adaptive filtering, competing models, uncertainty estimation and reproducible optimisation |
| Spatial Audio | Room impulse responses, reverberation analysis, stereo/Mid-Side processing, HRTF, binaural audio, Ambisonics and beamforming |
| Musical Analysis | Tempo, beat tracking, meter, groove, key, modes, harmonic analysis and musical structure |
| Audio Transformation | Time stretching, pitch and formant shifting, vocoding and spectral morphing |
| Restoration & Quality | Noise and hum reduction, click and clipping repair, loudness, distortion, spectral and perceptual metrics |
| Audio I/O | Audio file and PCM stream interfaces, MIDI, structured analysis results and machine-readable exports |
| Virtual DSP Test Lab | Independent reference signals, deterministic test fixtures, model validation, benchmarks and regression tests |

## Analysis-by-Synthesis

A central research and engineering direction is an iterative reconstruction loop:

1. Analyse the input and propose candidate source and effect models.
2. Synthesize a signal from those models.
3. Compute a residual by subtracting the aligned reconstruction from the unchanged input.
4. Evaluate waveform, spectral and perceptual errors and model plausibility.
5. Update the parameters or candidate structure within a defined optimisation budget.
6. Retain improved candidates and report the remaining residual, assumptions and uncertainty.

The aim is not to guarantee recovery of the original sources, exact synthesizer patches or historical effect chains. Multiple models can explain the same recording, and lossy processes may destroy information. OAL will distinguish measured evidence from inferred or reconstructed content.

## Engineering principles

- Modular, composable DSP components with documented interfaces
- Go-first implementation, including a pure-Go core where specified
- Linux-first development and reproducible Docker builds
- Offline processing and streaming profiles, with explicit latency and resource limits
- Numerical stability, sample-aligned processing and predictable behaviour
- Independent reference data, measurable acceptance criteria and automated regression tests
- Explicit uncertainty, model assumptions and non-invertibility
- Local processing and preservation of original audio data

## Roadmap

The roadmap is indicative; the order and repository boundaries will be refined during architecture design.

- **Specification:** maintain requirements, priorities, acceptance criteria and technical decisions.
- **Foundation:** data contracts, PCM I/O, DSP primitives, module interfaces and a reference test lab.
- **Analysis and synthesis:** deliver core detectors, filter/effect models and modular sound generation.
- **Inverse processing:** integrate resynthesis, residual analysis, adaptive optimisation and hypothesis evaluation.
- **Extended capabilities:** expand spatial processing, musical intelligence, restoration and quality assessment according to the agreed priorities.

## Get involved

Open Audio Lab is intended as a collaborative engineering project. Feedback on DSP methods, reference profiles, numerical accuracy, test strategies and Go implementations is welcome.

Contribution guidelines, licensing choices and release processes will be published as the project develops. Until then, follow the organisation for updates.

---

<div align="center">
  <strong>Open Audio Lab</strong><br>
  <a href="https://github.com/open-audio-lab">github.com/open-audio-lab</a>
</div>
