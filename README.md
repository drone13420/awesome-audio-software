# Awesome Audio Software [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome audio software, DAWs, synthesizers, plugins, DSP libraries, utilities, and resources.

A collection of notable open-source and cross-platform audio software—spanning music production, sound design, live coding, audio editing, digital signal processing, and scriptable/headless engines suitable for building custom DAWs and AI-assisted music workflows.

## Contents

- [Digital Audio Workstations (DAWs)](#digital-audio-workstations-daws)
- [Synthesizers and Virtual Instruments](#synthesizers-and-virtual-instruments)
- [Audio Effects and Plugins](#audio-effects-and-plugins)
- [Live Coding and Algorithmic Composition](#live-coding-and-algorithmic-composition)
- [Audio Editors and Mastering](#audio-editors-and-mastering)
- [DJ and Live Performance](#dj-and-live-performance)
- [DSP Libraries and Frameworks](#dsp-libraries-and-frameworks)
- [CLI and Audio Utilities](#cli-and-audio-utilities)
- [AI Audio, Voice, and Music Generation](#ai-audio-voice-and-music-generation)
- [MCP and AI Agent Audio Tools](#mcp-and-ai-agent-audio-tools)
- [Suggested Pipelines](#suggested-pipelines)
- [Learning and Resources](#learning-and-resources)
- [Communities](#communities)
- [Contributing](#contributing)
- [License](#license)

<details open>
<summary><h2 id="digital-audio-workstations-daws">Digital Audio Workstations (DAWs)</h2></summary>

_Full-featured environments for recording, arranging, mixing, and producing music._

- [Ardour](https://github.com/Ardour/ardour) - Cross-platform open-source DAW for recording, editing, and mixing with `Lua` scripting, `OSC` control, and `JACK`/`PipeWire`/`LV2`/`VST3` support.
- [Bespoke Synth](https://github.com/BespokeSynth/BespokeSynth) - Modular node-based DAW and live-coding environment with built-in Python scripting, `OSC`, and `VST`/`LV2` hosting.
- [LMMS](https://github.com/LMMS/lmms) - Cross-platform open-source DAW and beatmaker featuring built-in synthesizers, piano roll, sample tracks, and MIDI sequencing.
- [MuseScore Studio](https://github.com/musescore/MuseScore) - Open-source music notation and playback studio with CLI export to `WAV`, `MP3`, `MIDI`, and `MusicXML`.
- [Qtractor](https://github.com/rncbc/qtractor) - Lightweight Qt-based Linux multi-track audio and MIDI sequencer supporting `JACK`, `LV2`, `VST3`, and `CLAP` plugins.
- [Radium](https://github.com/kmatheussen/radium) - Open-source tracker-hybrid DAW combining tracker sequencing with piano-roll editing, automation curves, and embedded `Pure Data` and `Faust` support.
- [Zrythm](https://github.com/zrythm/zrythm) - Modern open-source DAW with full automation, chord pads, and `LV2`/`CLAP`/`VST3` plugin hosting.

</details>

<details open>
<summary><h2 id="synthesizers-and-virtual-instruments">Synthesizers and Virtual Instruments</h2></summary>

_Software synthesizers, samplers, drum machines, grooveboxes, and virtual instruments._

- [ADLplug](https://github.com/jpcima/ADLplug) - Open-source FM chip synthesizers emulating Yamaha OPL3 (`ADLplug`) and OPN2 (`OPNplug`) in `VST`, `LV2`, and standalone formats (`BSL-1.0`).
- [amsynth](https://github.com/amsynth/amsynth) - Classic open-source analog-modeling subtractive synthesizer for Linux supporting `LV2`, `VST2`, `DSSI`, and standalone modes (`GPL-2.0`).
- [Canvas](https://github.com/nhthn/canvas) - Open-source cross-platform visual additive and spectrogram synthesizer inspired by `MetaSynth` and `Virtual ANS`, turning painted images into 239-oscillator stereo audio (`Apache-2.0`).
- [Cardinal](https://github.com/DISTRHO/Cardinal) - Open-source virtual modular synthesizer plugin (`VST2`/`VST3`, `CLAP`, `LV2`, `AU`, `JACK`) based on `VCV Rack` with 1,000+ bundled modules (`GPL-3.0`).
- [ChowKick](https://github.com/Chowdhury-DSP/ChowKick) - Physical-modeling kick drum synthesizer inspired by classic analog drum-machine circuits (`VST3`, `AU`, `LV2`, `CLAP`; `BSD-3-Clause`).
- [Dexed](https://github.com/asb2m10/dexed) - Multi-platform 6-operator FM synthesizer closely modeled on the Yamaha DX7 (`VST3`, `AU`, `CLAP`, `LV2`, standalone; `GPL-3.0`).
- [Dussek](https://github.com/ccoors/dussek) - Physically modeled piano, harpsichord, harp, and percussion instrument built with a Rust DSP engine (`LV2`, `CLAP`, `VST3`, standalone; `AGPL-3.0`).
- [Gearmulator](https://github.com/dsp56300/gearmulator) - Low-level DSP56300 IC emulator running classic 1990s/2000s virtual analog synth firmware (Access Virus, Waldorf MicroQ/Microwave II, Nord Lead 2X) in `VST2`/`VST3`, `CLAP`, `AU`, and `LV2` (`GPL-3.0`).
- [Geonkick](https://github.com/quamplex/geonkick) - Open-source percussive synthesizer for designing kicks, snares, claps, hi-hats, and sound effects (`LV2`, `VST3`, standalone; `GPL-3.0`).
- [Helm](https://github.com/mtytel/helm) - Cross-platform polyphonic subtractive synthesizer with visual modulation routing (archived; `GPL-3.0`).
- [Hydrogen](https://github.com/hydrogen-music/hydrogen) - Open-source pattern-based drum machine and sampler for Linux, macOS, and Windows (`GPL-2.0`).
- [Image-In](https://github.com/odoare/Image-In) - Polyphonic wave-terrain synthesizer plugin (`VST3`, `CLAP`, `AU`) that generates audio by scanning PNG and JPEG images (`LGPL-3.0`).
- [JC303](https://github.com/midilab/jc303) - Open-source Roland TB-303 acid bassline synthesizer with built-in 16-step sequencer and neural overdrive (`VST2`/`VST3`, `LV2`, `CLAP`, `AU`; `GPL-3.0`).
- [jsfxr](https://github.com/chr15m/jsfxr) - Open-source browser-based procedural sound-effect synthesizer for retro, UI, and game SFX (`Unlicense`; [web app](https://sfxr.me/)).
- [MechanOdd](https://github.com/odoare/Mechanodd) - Polyphonic physical-modeling synthesizer exciting simulated mechanical resonators (strings, plates, membranes, and beams) with a feedback matrix and FX (`VST3`, `CLAP`, `AU`; `AGPL-3.0`).
- [MiniDexed](https://github.com/probonopd/MiniDexed) - Bare-metal Raspberry Pi 8-instance DX7 FM synthesizer (`TX816`/`TX802`-style) running without an operating system (`GPL-3.0`).
- [Monique](https://github.com/surge-synthesizer/monique-monosynth) - Continuous-morphing monophonic bass and lead synthesizer maintained by the Surge Synth Team (`CLAP`, `VST3`, `AU`, `LV2`, standalone; `GPL-3.0`/`MIT`).
- [OB-Xd](https://github.com/reales/OB-Xd) - Virtual analog synthesizer inspired by the Oberheim OB-X, OB-Xa, and OB-8 (`VST3`, `AU`, `LV2`).
- [OB-Xf](https://github.com/surge-synthesizer/OB-Xf) - Modernized open-source continuation of `OB-Xd` by the Surge Synth Team inspired by the Oberheim OB-X (`CLAP`, `VST3`, `AU`, `LV2`; `GPL-3.0`).
- [Odin 2](https://github.com/TheWaveWarden/odin2) - 24-voice polyphonic semi-modular synthesizer with analog-modeled filters, wavetable/FM/chiptune oscillators, and built-in FX (`VST3`, `AU`, `CLAP`, `LV2`).
- [OTTO](https://github.com/OTTO-project/OTTO) - Open-source C++ sampler, sequencer, multi-engine synthesizer, and effects groovebox engine designed for compact embedded displays and rotary encoders (WIP / inactive).
- [plugdata](https://github.com/plugdata-team/plugdata) - Cross-platform visual patching environment and instrument/FX plugin (`VST3`, `CLAP`, `LV2`, `AU`, standalone) powered by `Pure Data` (`GPL-3.0`).
- [Resonarium](https://github.com/gabrielsoule/resonarium) - Expressive semi-modular coupled-string waveguide physical-modeling synthesizer (`GPL-3.0`).
- [RipplerX](https://github.com/tiagolr/ripplerx) - Physically modeled acoustic and modal synthesizer (`VST3`, `AU`, `LV2`) for bells, mallets, strings, and bowed textures (`GPL-3.0`).
- [Samplebrain](https://gitlab.com/then-try-this/samplebrain) - Open-source sample-mashing and concatenative synthesis engine co-designed by Aphex Twin and Then Try This, chopping samples into interconnected "brain" blocks to reconstruct target audio in real time (`GPL-3.0`).
- [setBfree](https://github.com/pantherb/setBfree) - Open-source DSP tonewheel organ (Hammond B3) and Leslie rotary speaker emulator (`LV2`, `JACK`, standalone; `GPL-2.0`).
- [sfizz](https://github.com/sfztools/sfizz) - Open-source `SFZ` sample-playback engine and `LV2`/`VST3`/`AU`/`JACK` virtual instrument library (`BSD-2-Clause`).
- [Shortcircuit XT](https://github.com/surge-synthesizer/shortcircuit-xt) - Open-source multi-sample instrument and creative sampler by the Surge Synth Team (`CLAP`, `VST3`, `AU`; `MIT`).
- [Six Sines](https://github.com/baconpaul/six-sines) - Open-source 6-operator FM and additive synthesizer with flexible modulation routing (`CLAP`, `VST3`, `AU`, standalone; `MIT`).
- [String Machine](https://github.com/jpcima/string-machine) - Digital model of classic 1970s analog string ensemble synthesizers (`LV2`, `VST`, `AU`; `BSL-1.0`).
- [Surge XT](https://github.com/surge-synthesizer/surge) - Open-source hybrid synthesizer featuring wavetable, FM, classic, and modern oscillators, dual filters, FX, and microtuning (`CLAP`, `VST3`, `AU`, `LV2`, standalone; `GPL-3.0`).
- [synthv1](https://github.com/rncbc/synthv1) - Old-school 4-oscillator polyphonic subtractive synthesizer with chorus, flanger, phaser, delay, and reverb (`LV2`, `JACK`; `GPL-2.0`).
- [Vaporizer2](https://github.com/VASTDynamics/Vaporizer2) - Open-source hybrid wavetable, additive, subtractive, and sampler workstation plugin (`VST3`, `AU`, `AAX`, standalone; `GPL-3.0`).
- [VCV Rack](https://github.com/VCVRack/Rack) - Cross-platform virtual Eurorack modular synthesizer studio and plugin ecosystem ([official site](https://vcvrack.com/)).
- [Vital](https://github.com/mtytel/vital) - Open-source spectral-warping wavetable synthesizer with drag-and-drop modulation and custom wavetable editing (`VST3`, `AU`, `LV2`, standalone; `GPL-3.0`).
- [Yoshimi](https://github.com/Yoshimi/yoshimi) - Actively maintained Linux software synthesizer forked from `ZynAddSubFX` with microtonality and `LV2`/`JACK` support.
- [zicBox](https://github.com/apiel/zicBox) - Open-source Linux/Raspberry Pi groovebox and portable modular synthesizer and sequencer engine with touchscreen and encoder UI (`GPL-3.0`).
- [ZynAddSubFX](https://github.com/zynaddsubfx/zynaddsubfx) - Classic open-source additive, subtractive, and `PADsynth` software synthesizer (`LV2`, `VST`, `JACK`; `GPL-2.0`).
- [Zynthian](https://github.com/zynthian/zynthian-sys) - Open-source Linux/Raspberry Pi multi-engine synthesizer, sampler, sequencer, and multi-effects platform with MIDI and audio I/O (`GPL-3.0`).

</details>

<details open>
<summary><h2 id="audio-effects-and-plugins">Audio Effects and Plugins</h2></summary>

_VST, LV2, LADSPA, CLAP, AU, and standalone audio processing plugins and plugin hosts._

- [AIDA-X](https://github.com/AidaDSP/AIDA-X) - Open-source AI-powered guitar amplifier and pedal model player (`LV2`, `VST3`, `CLAP`, `AU`; `GPL-3.0`).
- [Airwindows](https://github.com/airwindows/airwindows) - `MIT`-licensed open-source collection of C++ studio DSP plugins and algorithms covering analog tape emulation, saturation, bitcrushing, dynamics, and ambient reverbs.
- [BYOD](https://github.com/Chowdhury-DSP/BYOD) - Modular "Build Your Own Distortion" guitar and audio effects plugin with swappable drive, tone, and cabinet stages (`VST3`, `AU`, `LV2`, `CLAP`; `GPL-3.0`).
- [ChowMatrix](https://github.com/Chowdhury-DSP/ChowMatrix) - Infinitely growable tree-structured modular delay effect with per-node feedback, filtering, and modulation (`VST3`, `AU`, `LV2`, `CLAP`; `BSD-3-Clause`).
- [ChowTapeModel](https://github.com/jatinchowdhury18/AnalogTapeModel) - Open-source physical-modeling analog tape emulation plugin and DSP engine featuring magnetic hysteresis saturation, wow and flutter, tape loss, and degradation (`GPL-3.0`).
- [DPF-Plugins](https://github.com/DISTRHO/DPF-Plugins) - Open-source collection of `LADSPA`, `LV2`, `VST2`/`VST3`, and `CLAP` audio effects and visualizers built with the DISTRHO Plugin Framework (including `MVerb`, `Kars`, and `Nekobi`).
- [Dragonfly Reverb](https://github.com/michaelwillis/dragonfly-reverb) - Open-source concert hall, room, plate, and early-reflection algorithmic reverb suite (`LV2`, `VST2`/`VST3`, `CLAP`, `AU`; `GPL-3.0`).
- [EasyEffects](https://github.com/wwmm/easyeffects) - System-wide `PipeWire` audio effects processor hosting `LSP`, `Calf`, `ZAM`, `MDA`, and `RNNoise` limiters, EQs, convolvers, and compressors (`GPL-3.0`).
- [Guitarix](https://github.com/brummer10/guitarix) - Open-source Linux virtual guitar amplifier, cabinet simulator, and modular `LV2`/`LADSPA`/`JACK` rack effects suite.
- [MODEP](https://blokas.io/modep/) - Virtual `LV2` audio-plugin host and pedalboard (`MOD-UI` / `MOD-HOST` emulator) for Linux and Raspberry Pi (see also [archived image builder](https://github.com/BlokasLabs/modep), `BSD-3-Clause`).
- [Neural Amp Modeler (NAM)](https://github.com/sdatkinson/NeuralAmpModelerPlugin) - Open-source deep-learning guitar amplifier and pedal modeling plugin in `VST3`, `AU`, and standalone formats (`MIT`).
- [NeuralPi](https://github.com/GuitarML/NeuralPi) - Real-time neural-network amplifier and audio effects emulator built for Linux and Raspberry Pi (`GPL-3.0`).
- [Neutone SDK](https://github.com/Neutone/neutone_sdk) - Open-source PyTorch SDK for wrapping and running real-time neural audio and voice-processing models inside DAWs via the `Neutone` `VST3`/`AU` plugin (`LGPL-2.1`).
- [Noise Repellent](https://github.com/lucianodato/noise-repellent) - Open-source broadband audio noise reduction plugin built with `JUCE` (`VST3`, `AU`, `LV2`).
- [PaulXStretch](https://github.com/essej/paulxstretch) - Cross-platform extreme spectral time-stretching plugin and standalone app based on `PaulStretch` (`VST3`, `AU`, `AUv3`).
- [pi-Stomp](https://github.com/TreeFallSound/pi-stomp) - Open-source Linux/Raspberry Pi multi-effects platform running 600+ `LV2` effects, Neural Amp Models (`NAM`), and synth plugins with web-based pedalboard routing (`AGPL-3.0`, [manual](https://treefallsound.github.io/pistomp-manual/home/)).
- [QDelay](https://github.com/tiagolr/qdelay) - Open-source modern dual, ping-pong, and tape delay plugin with ducking, pitch shifting, and modulation (`VST3`, `AU`, `LV2`, `CLAP`; `GPL-3.0`).
- [Ratatouille.lv2](https://github.com/brummer10/Ratatouille.lv2) - Open-source neural amp/pedal model loader (`NAM`, `AIDA-X`, `RTNeural`) and dual IR convolver (`LV2`, `CLAP`, `VST2`; `BSD-3-Clause`).
- [Rubber Band](https://github.com/breakfastquay/rubberband) - High-quality open-source audio time-stretching and pitch-shifting library, CLI, and `LADSPA`/`LV2` plugin (`GPL-2.0`).
- [SWH Plugins](https://github.com/swh/ladspa) - Steve Harris's classic collection of 90+ `LADSPA` audio effects covering dynamics, EQs, filters, reverbs, ring modulators, and distortion (`GPL-2.0`; see also the `LV2` port [swh/lv2](https://github.com/swh/lv2), `GPL-3.0`).
- [VoxSync](https://github.com/liamhiggins2011/voxsync) - Open-source vocal alignment plugin lining up a dub or sample vocal's timing, pitch, and level to a guide track (`VST3`, `CLAP`, standalone; `GPL-3.0`).
- [Wolf Shaper](https://github.com/wolf-plugins/wolf-shaper) - Open-source waveshaper distortion plugin with a spline-based graph editor (`LV2`, `VST`, `CLAP`, `JACK`; `GPL-3.0`).
- [x42-autotune (fat1.lv2)](https://github.com/x42/fat1.lv2) - Real-time vocal auto-tuner and pitch-correction `LV2` plugin based on Fons Adriaensen's `AT1` (`GPL-2.0`).
- [x42-plugins](https://github.com/x42/x42-plugins) - Comprehensive open-source `LV2` audio plugins suite by Robin Gareus including parametric EQs, convolution reverb, rotary speaker, meters, and tuners.
- [ZamAudio (zam-plugins)](https://github.com/zamaudio/zam-plugins) - Open-source `LADSPA`, `LV2`, `VST`, `CLAP`, and `JACK` studio audio effects suite including compressors, EQs, tube saturators, and maximizers (`GPL-2.0`).
- [ZL Equalizer](https://github.com/ZL-Audio/ZLEqualizer) - Open-source 16-band dynamic parametric equalizer plugin with spectrum analyzer and flexible routing (`VST3`, `AU`, `LV2`, `CLAP`; `AGPL-3.0`).

</details>

<details open>
<summary><h2 id="live-coding-and-algorithmic-composition">Live Coding and Algorithmic Composition</h2></summary>

_Languages, scriptable sound engines, and trackers for programmatic music generation and live coding._

- [ChucK](https://github.com/ccrma/chuck) - Strongly-timed, concurrent audio programming language for real-time synthesis, algorithmic composition, and live coding.
- [Csound](https://github.com/csound/csound) - Programmable sound and music computing system with CLI, C, and Python APIs, hundreds of DSP opcodes, and headless offline rendering.
- [Furnace](https://github.com/tildearrow/furnace) - Cross-platform open-source multi-system chiptune and FM tracker supporting 60+ classic sound chips (`YM2612`, `OPL`, `SID`, `NES`, `Game Boy`, and more).
- [MilkyTracker](https://github.com/milkytracker/MilkyTracker) - Cross-platform open-source Fasttracker II-compatible sample tracker for composing `.MOD` and `.XM` modules.
- [monome norns](https://github.com/monome/norns) - Open-source Linux/Raspberry Pi sound computer running `Lua` and `SuperCollider` scripts as programmable synthesizers, loopers, sequencers, and field-processing instruments (`GPL-3.0`).
- [OpenMPT](https://github.com/OpenMPT/openmpt) - Open-source tracker DAW supporting `VST` plugins, sample slicing, and `.IT`/`.XM`/`.S3M`/`.MOD` editing (`BSD-3-Clause`).
- [ORCA](https://github.com/hundredrabbits/Orca) - Esoteric two-dimensional live-coding sequencer that generates and routes `MIDI`, `OSC`, and `UDP` events in real time.
- [Pure Data (Pd)](https://github.com/pure-data/pure-data) - Open-source visual dataflow audio programming language with headless CLI execution (`pd -nogui`), `OSC`, and the embeddable `libpd` engine.
- [Schism Tracker](https://github.com/schismtracker/schismtracker) - Cross-platform open-source reimplementation of Impulse Tracker for rapid sample-based breakbeat and electronic composition (`GPL-2.0`).
- [Sonic Pi](https://github.com/sonic-pi-net/sonic-pi) - Ruby-based live-coding synthesizer and sequencer backed by `SuperCollider` with `OSC` and `MIDI` control.
- [Stochas](https://github.com/surge-synthesizer/stochas) - Open-source probabilistic polyrhythmic MIDI step sequencer plugin (`VST3`, `AU`, `CLAP`) by the Surge Synth Team (`GPL-3.0`).
- [Strudel](https://codeberg.org/uzu/strudel) - JavaScript and Web Audio port of `TidalCycles` for browser-based algorithmic pattern composition and live coding ([REPL](https://strudel.cc/)).
- [SuperCollider](https://github.com/supercollider/supercollider) - Real-time audio synthesis server (`scsynth`/`supernova`) controllable over `OSC` and paired with `sclang`, well suited as a headless backend for agent-driven music generation.
- [TidalCycles](https://tidalcycles.org/) - Functional live-coding pattern language driving `SuperDirt` and `SuperCollider` over `OSC`.

</details>

<details open>
<summary><h2 id="audio-editors-and-mastering">Audio Editors and Mastering</h2></summary>

_Waveform editors, spectral processors, restoration tools, and mastering suites._

- [Audacity](https://github.com/audacity/audacity) - Cross-platform multi-track audio editor and recorder with `Nyquist` scripting, `mod-script-pipe` IPC automation, and `LV2`/`VST3` plugin support.
- [Calf Studio Gear](https://github.com/calf-studio-gear/calf) - Open-source `LV2` and `JACK` mixing and mastering suite including equalizers, multiband compressors, limiters, analyzers, and reverbs.
- [LSP Plugins](https://github.com/lsp-plugins/lsp-plugins) - Comprehensive Linux Studio Plugins collection of open-source mixing and mastering processors (EQs, compressors, limiters, impulse responses, and spectrum analyzers) in `LV2`, `VST3`, `CLAP`, and `JACK`.
- [Sonic Visualiser](https://github.com/sonic-visualiser/sonic-visualiser) - Cross-platform audio inspection, spectrogram, and `Vamp` analysis plugin host for studying waveforms, pitch, tempo, and beat alignment.
- [Tenacity](https://tenacityaudio.org/) - Community-maintained cross-platform fork of Audacity focused on privacy, multi-track editing, and `Nyquist` or Python named-pipe scripting.

</details>

<details open>
<summary><h2 id="dj-and-live-performance">DJ and Live Performance</h2></summary>

_Software for DJing, live looping, backing tracks, audio-reactive visuals, and stage performance._

- [EYESY OS](https://github.com/critterandguitari/EYESY_OS) - Open-source Python/`Pygame` audio-reactive video synthesizer OS for live music visuals (see also community Pi port [EYESY_OS_for_RasPi](https://github.com/okyeron/EYESY_OS_for_RasPi)).
- [Magnéto](https://github.com/filliformes/magneto-move) - `MIT`-licensed C++ stereo cassette and tape looper/recorder with declicked seams, varispeed, reverse, tape-stop, stutter/jump, wow and flutter, hiss, and saturation.
- [SooperLooper](https://github.com/essej/sooperlooper) - Open-source live looping sampler supporting sound-on-sound, replace, undo, rate/reverse manipulation, `JACK` audio, and full `OSC` remote control.

</details>

<details open>
<summary><h2 id="dsp-libraries-and-frameworks">DSP Libraries and Frameworks</h2></summary>

_SDKs, plugin frameworks, and real-time digital signal processing platforms for audio developers._

- [aubio](https://github.com/aubio/aubio) - C and Python audio analysis library for onset detection, beat/tempo tracking, pitch tracking, and note segmentation (`GPL-3.0`).
- [Bela](https://github.com/BelaPlatform/Bela) - Ultra-low-latency embedded audio and sensor computing platform (core engine and browser IDE) supporting C++, Pure Data, SuperCollider, Faust, and Csound for real-time DSP and custom instruments.
- [Bungee](https://github.com/bungee-audio-stretch/bungee) - Modern C++ library for high-quality real-time and offline audio time-stretching and pitch-shifting (`MPL-2.0`).
- [CLAP (CLever Audio Plugin)](https://github.com/free-audio/clap) - Modern, MIT-licensed audio plugin ABI supporting polyphonic modulation, thread pools, and extensible host-plugin communication.
- [CPAL](https://github.com/RustAudio/cpal) - Low-level cross-platform Rust library for real-time audio I/O across `ALSA`, `JACK`, `CoreAudio`, `WASAPI`, and `WebAudio`.
- [DaisySP](https://github.com/daisyaudio/DaisySP) - Open-source C++ audio DSP library powering the Electro-Smith Daisy platform, including oscillators, filters, loopers, reverbs, delays, and distortion modules (`MIT`).
- [DawDreamer](https://github.com/DBraun/DawDreamer) - Python audio-processing framework built on `JUCE` supporting `VST`/`AU` plugins, `Faust` DSP, parameter automation, and headless offline DAW rendering.
- [Essentia](https://github.com/MTG/essentia) - Open-source C++ and Python library for audio analysis and music information retrieval including BPM, beatgrid, key, chord, and spectral descriptors (`AGPL-3.0`).
- [Faust](https://github.com/grame-cncm/faust) - Functional programming language for real-time audio DSP that compiles to C++, Rust, WebAssembly, `LV2`, `VST`, `CLAP`, `SuperCollider`, and `Pure Data`.
- [FluCoMa](https://github.com/flucoma/flucoma-core) - Fluid Corpus Manipulation toolkit for concatenative synthesis, spectral decomposition, and timbre-based sample mashing across `SuperCollider`, `Pure Data`, `Max`, and CLI (`BSD-3-Clause`).
- [Fundsp](https://github.com/SamiPerttu/fundsp) - Rust audio DSP and synthesis library for composable, zero-allocation real-time signal processing graphs.
- [JUCE](https://github.com/juce-framework/JUCE) - Widely used C++ framework for building cross-platform DAWs, audio engines, and `VST3`/`AU`/`LV2` plugins.
- [libKeyFinder](https://github.com/mixxxdj/libkeyfinder) - Open-source C++ library for estimating the musical key of digital audio tracks for harmonic matching (`GPL-3.0`).
- [librosa](https://github.com/librosa/librosa) - Standard Python library for music and audio analysis covering beat tracking, chroma/key estimation, pitch shifting, and phase-vocoder time stretching (`ISC`).
- [madmom](https://github.com/CPJKU/madmom) - Python audio and music signal-processing library specializing in neural onset, beat, downbeat, and tempo tracking.
- [MTS-ESP](https://github.com/ODDSound/MTS-ESP) - Open-source C/C++ microtuning library developed by ODDSound in collaboration with Aphex Twin for dynamic real-time microtonal tuning across DAWs and plugins (`0BSD`).
- [Mutable Instruments (eurorack)](https://github.com/pichenettes/eurorack) - Open-source C++ DSP firmware and schematics for Mutable Instruments Eurorack synthesizer and effects modules (`Braids`, `Plaits`, `Rings`, `Clouds`, `Elements`, and more).
- [NIH-plug](https://github.com/robbert-vdh/nih-plug) - Rust audio plugin framework for building `VST3` and `CLAP` instruments and effects with minimal boilerplate.
- [Parselmouth](https://github.com/YannickJadoul/Parselmouth) - Python library wrapping `Praat` for programmatic formant extraction, pitch contour editing, duration warping, and vocal manipulation (`GPL-3.0`).
- [Pedalboard](https://github.com/spotify/pedalboard) - Fast Python library by Spotify for studio-quality audio processing, streaming I/O, and headless `VST3` and `Audio Unit` plugin hosting.
- [Signalsmith DSP](https://github.com/Signalsmith-Audio/dsp) - Header-only C++ audio DSP library providing fractional delay lines, FFTs, filters, pitch shifting, and reverb building blocks (`MIT`).
- [Signalsmith Stretch](https://github.com/Signalsmith-Audio/signalsmith-stretch) - Header-only C++11 polyphonic pitch-shifting and time-stretching library designed for real-time and offline audio (`MIT`).
- [Tracktion Engine](https://github.com/Tracktion/tracktion_engine) - Open-source C++ DAW engine built on `JUCE` providing timelines, tracks, clips, MIDI, automation, and plugin hosting for custom DAWs.
- [WORLD Vocoder](https://github.com/mmorise/World) - High-quality speech analysis, manipulation, and resynthesis vocoder separating F0, spectral envelope (formants), and aperiodicity (see also Python wrapper [pyworld](https://github.com/JeremyCCHsu/Python-Wrapper-for-World-Vocoder), `MIT`).

</details>

<details open>
<summary><h2 id="cli-and-audio-utilities">CLI and Audio Utilities</h2></summary>

_Command-line converters, voice/speech engines, plugin hosts, routing tools, and audio servers._

- [Carla](https://github.com/falkTX/Carla) - Modular audio plugin host supporting `LV2`, `VST2`/`VST3`, `CLAP`, `AU`, and `SF2`/`SFZ` with headless CLI mode and `OSC` control.
- [Faster-Whisper](https://github.com/SYSTRAN/faster-whisper) - Fast `CTranslate2`-accelerated implementation of OpenAI Whisper speech-to-text for local vocal transcription (`MIT`).
- [FFmpeg](https://github.com/FFmpeg/FFmpeg) - Universal command-line multimedia framework for audio decoding, encoding, filtering, mixing, and format conversion.
- [FluidSynth](https://github.com/FluidSynth/fluidsynth) - Real-time software synthesizer and CLI/library renderer for `SoundFont` (`.sf2`/`.sf3`) instruments from MIDI files or live MIDI streams.
- [JACK Audio Connection Kit](https://github.com/jackaudio/jack2) - Low-latency professional audio and MIDI routing server for interconnecting DAWs, synths, and headless engines.
- [Montreal Forced Aligner (MFA)](https://github.com/MontrealCorpusTools/Montreal-Forced-Aligner) - `Kaldi`-based command-line forced aligner producing word- and phoneme-level timestamps from audio and transcripts (`MIT`).
- [PaulStretch](https://github.com/paulnasca/paulstretch_cpp) - Extreme audio time-stretching tool for turning short samples and vocal clips into ambient textures (`GPL-2.0`).
- [Piper](https://github.com/rhasspy/piper) - Fast, local neural text-to-speech (`TTS`) engine suitable for offline voice synthesis and vocal sample generation on CPUs and ARM boards (archived; `MIT`).
- [PipeWire](https://pipewire.org/) - Modern Linux low-latency multimedia server providing drop-in `JACK`, `PulseAudio`, and `ALSA` compatibility with graph-based routing.
- [Praat](https://github.com/praat/praat.github.io) - Open-source phonetics and speech-analysis workstation for inspecting and manipulating formants, pitch contours, intensity, and duration.
- [whisper.cpp](https://github.com/ggml-org/whisper.cpp) - High-efficiency C/C++ port of OpenAI's Whisper speech-to-text model for local audio transcription and timing alignment (`MIT`).
- [WhisperX](https://github.com/m-bain/whisperX) - Batched Whisper speech-to-text pipeline with `wav2vec2` forced alignment for accurate word-level timestamps and speaker diarization (`BSD-2-Clause`).

</details>

<details open>
<summary><h2 id="ai-audio-voice-and-music-generation">AI Audio, Voice, and Music Generation</h2></summary>

_Neural singing voice synthesis, vocal conversion, speech synthesis, stem separation, denoising, audio-to-MIDI, and AI music generation tools._

### Vocal Generation and Singing Voice Synthesis

- [Applio](https://github.com/IAHispano/Applio) - Modern open-source voice conversion and training platform built around `RVC` with a web UI, plugin system, and TTS integration (`MIT`).
- [DDSP-SVC](https://github.com/yxlllc/DDSP-SVC) - Real-time end-to-end singing voice conversion (`SVC`) system based on Differentiable Digital Signal Processing (`DDSP`) with fast training and low hardware requirements (`MIT`).
- [DiffSinger (OpenVPI)](https://github.com/openvpi/DiffSinger) - Actively maintained shallow-diffusion singing voice synthesis (`SVS`) engine supporting expressive pitch, variance, and acoustic modeling for custom neural voicebanks (`Apache-2.0`; based on [MoonInTheRiver/DiffSinger](https://github.com/MoonInTheRiver/DiffSinger), `MIT`).
- [Fish Diffusion](https://github.com/fishaudio/fish-diffusion) - Modular open-source PyTorch training and inference framework for singing voice conversion (`SVC`), singing voice synthesis (`SVS`), and TTS (`MIT`).
- [kNN-VC](https://github.com/bshall/knn-vc) - Simple, high-intelligibility any-to-any voice conversion using k-nearest neighbors over self-supervised `WavLM` speech representations.
- [MakeDiffSinger](https://github.com/openvpi/MakeDiffSinger) - Dataset preparation pipelines and alignment tools for building custom `DiffSinger` singing voicebanks from vocal recordings (`BSD-3-Clause`).
- [NNSVS](https://github.com/nnsvs/nnsvs) - Neural network-based singing voice synthesis library powering `ENUNU` AI singers in `OpenUtau` and `UTAU` (`MIT`).
- [OpenUtau](https://github.com/openutau/OpenUtau) - Cross-platform open-source singing synthesis workstation and piano-roll vocal editor supporting `DiffSinger` neural voicebanks, `ENUNU`, and `UTAU` resamplers (`MIT`).
- [Realtime Voice Changer (w-okada)](https://github.com/w-okada/voice-changer) - Cross-platform real-time AI voice changer supporting `RVC` and other neural voice conversion models with low-latency audio routing.
- [RVC (Retrieval-based Voice Conversion)](https://github.com/RVC-Project/Retrieval-based-Voice-Conversion-WebUI) - Open-source VITS-based voice conversion WebUI and training framework capable of training custom singing and speaking voice models from under 10 minutes of audio (`MIT`).
- [Seed-VC](https://github.com/Plachtaa/seed-vc) - Zero-shot speech and singing voice conversion (`SVC`) framework with real-time inference support (archived; `GPL-3.0`).
- [So-VITS-SVC](https://github.com/svc-develop-team/so-vits-svc) - SoftVC VITS singing voice conversion (`SVC`) framework for neural vocal timbre transfer (archived; `AGPL-3.0`).
- [SoulX-Singer](https://github.com/Soul-AILab/SoulX-Singer) - High-fidelity zero-shot singing voice synthesis (`SVS`) and singing voice conversion model generating realistic vocals from lyrics, MIDI, or reference singing (`Apache-2.0`).
- [TCSinger 2](https://github.com/AaronZ345/TCSinger2) - Customizable multilingual zero-shot singing voice synthesis (`SVS`) model supporting vocal style transfer and audio or text prompt control (`MIT`).
- [TuneLab](https://github.com/LiuYunPlayer/TuneLab) - Extensible open-source singing voice synthesis editor supporting multiple synthesis engines, project formats, effects, scripting, and built-in AI assistance (`MIT`).
- [UtaFormatix3](https://github.com/sdercolin/utaformatix3) - Cross-platform utility for converting vocal synthesizer projects across `VSQX`, `UST`, `SVP`, `MusicXML`, `MIDI`, and `OpenUtau` formats.
- [VISinger 2](https://github.com/zhangyongmao/VISinger2) - End-to-end neural singing voice synthesis (`SVS`) model pairing a variational autoencoder with a DSP-enhanced synthesizer.
- [VOICEVOX](https://github.com/VOICEVOX/voicevox) - Open-source Japanese speech and singing voice synthesis (`Song` / `Humming`) workstation with a built-in piano-roll vocal editor.
- [YingMusic-Singer-Plus](https://github.com/ASLP-lab/YingMusic-Singer-Plus) - Controllable zero-shot singing voice synthesis and lyric-editing model with annotation-free melody guidance.
- [YingMusic-SVC](https://github.com/GiantAILab/YingMusic-SVC) - Zero-shot singing voice conversion model designed for robust vocal timbre transfer in music production (`MIT`).

### Speech Synthesis and Voice Studios

- [Bark](https://github.com/suno-ai/bark) - Transformer-based text-to-audio model capable of generating multilingual speech, singing, music, and non-verbal vocalizations (`MIT`).
- [Coqui TTS (Idiap)](https://github.com/idiap/coqui-ai-TTS) - Community-maintained fork of Coqui TTS providing multilingual neural speech synthesis and zero-shot voice cloning via `XTTS-v2` (`MPL-2.0`).
- [CosyVoice](https://github.com/QwenAudio/CosyVoice) - Multilingual large voice generation model supporting zero-shot cloning, cross-lingual synthesis, and low-latency streaming inference (`Apache-2.0`).
- [Dia](https://github.com/nari-labs/dia) - Open-source dialogue and vocal generation model supporting multi-speaker turns and non-verbal expressions such as laughter and sighs (`Apache-2.0`).
- [F5-TTS](https://github.com/SWivid/F5-TTS) - Flow-matching zero-shot text-to-speech and voice-cloning engine with CLI, Gradio UI, and multi-style speech synthesis (`MIT`).
- [Fish Speech](https://github.com/fishaudio/fish-speech) - Open-source multilingual text-to-speech and zero-shot voice cloning framework with web UI and API server.
- [IndexTTS](https://github.com/index-tts/index-tts) - Controllable zero-shot text-to-speech and expressive vocal synthesis system with emotion and duration control.
- [Kokoro](https://github.com/hexgrad/kokoro) - Lightweight 82M-parameter neural text-to-speech engine delivering fast, natural local speech synthesis (`Apache-2.0`).
- [Orpheus-TTS](https://github.com/canopyai/Orpheus-TTS) - Llama-based open-source expressive speech and vocal synthesis model supporting inline emotion and vocal cue tags (`Apache-2.0`).
- [Voicebox](https://github.com/jamiepine/voicebox) - Open-source local AI voice studio supporting zero-shot voice cloning, dictation, and multi-engine speech synthesis (`MIT`).
- [VoxCPM](https://github.com/OpenBMB/VoxCPM) - Tokenizer-free multilingual text-to-speech model for creative voice design and zero-shot voice cloning (`Apache-2.0`).

### AI Music and Audio Generation

- [ACE-Step 1.5](https://github.com/ACE-Music/ACE-Step-1.5) - Open-source local music generation foundation model supporting full songs with lyrics and cross-platform GPU acceleration (`CUDA`, `ROCm`, `Apple Silicon`, `Intel`; `MIT`).
- [Amphion](https://github.com/open-mmlab/Amphion) - Open-source PyTorch toolkit for audio, music, and speech generation featuring singing voice conversion (`SVC`), singing voice synthesis (`SVS`), zero-shot TTS, and neural vocoders (`MIT`).
- [AudioCraft](https://github.com/facebookresearch/audiocraft) - Meta's PyTorch library for deep-learning audio generation and compression, featuring `MusicGen`, `AudioGen`, and `EnCodec` (`MIT`).
- [DiffRhythm](https://github.com/ASLP-lab/DiffRhythm) - Fast end-to-end latent-diffusion model for generating full-length songs with vocals and accompaniment (`Apache-2.0`).
- [HunyuanVideo-Foley](https://github.com/Tencent-Hunyuan/HunyuanVideo-Foley) - Open-source multimodal text-and-video-to-audio framework synthesizing 48 kHz foley synchronized with video motion.
- [MMAudio](https://github.com/hkchengrex/MMAudio) - Open-source multimodal video-to-audio and text-to-audio synthesis model generating frame-synchronized foley and ambient sound (`MIT`).
- [Stable Audio Tools](https://github.com/Stability-AI/stable-audio-tools) - Open-source generative audio toolkit and inference/training framework powering `Stable Audio Open` for text-to-audio and sound design (`MIT`).
- [YuE](https://github.com/multimodal-art-projection/YuE) - Open full-song music generation model supporting lyrics-to-song synthesis, zero-shot covers, and multi-genre arrangement (`Apache-2.0`).

### Stem Separation, Restoration, and Transcription

- [Apollo](https://github.com/JusperLee/Apollo) - Deep-learning music restoration model for repairing lossy compressed audio (`MP3`) back toward lossless fidelity.
- [audio-separator](https://github.com/nomadkaraoke/python-audio-separator) - CLI tool and Python package for vocal and instrument stem separation using `UVR`, `MDX-Net`, `Roformer`, and `Demucs` models (`MIT`).
- [AudioSep](https://github.com/Audio-AGI/AudioSep) - Open-domain audio separation foundation model driven by natural-language text queries (`MIT`).
- [Basic Pitch](https://github.com/spotify/basic-pitch) - Lightweight neural audio-to-MIDI converter by Spotify supporting polyphonic transcription and pitch-bend detection (`Apache-2.0`).
- [beat_this](https://github.com/CPJKU/beat_this) - Accurate, generalizable neural beat and downbeat tracker for tempo-syncing clips and building beatgrids (`MIT`).
- [BS-RoFormer](https://github.com/lucidrains/BS-RoFormer) - Band-Split and Mel-Band Rotary Transformer (`RoFormer`) neural network architecture for high-accuracy music source separation (`MIT`).
- [BSRoformer.cpp](https://github.com/chenmozhijin/BSRoformer.cpp) - Pure C++ `GGML`-based inference engine for running `BS-RoFormer` and `Mel-Band RoFormer` vocal separation models without Python (`MIT`).
- [ClearerVoice-Studio](https://github.com/modelscope/ClearerVoice-Studio) - Open-source AI speech processing toolkit with pretrained `FRCRN` and `MossFormer` models for speech separation, enhancement, super-resolution, and target speaker extraction (`Apache-2.0`).
- [CREPE](https://github.com/marl/crepe) - Convolutional neural network monophonic pitch (F0) tracker operating directly on raw waveforms (`MIT`; see also PyTorch port [torchcrepe](https://github.com/maxrmorrison/torchcrepe), `MIT`).
- [DeepFilterNet](https://github.com/Rikorose/DeepFilterNet) - Low-complexity Rust and Python deep-learning speech enhancement and noise suppression framework with a real-time `LADSPA` plugin.
- [DeFormer](https://github.com/facebookresearch/DeFormer) - Meta FAIR latent-based music source separation model decomposing stereo mixes into 12 instrument-group stems beyond the standard 4-stem split ([project page](https://facebookresearch.github.io/DeFormer/)).
- [Demucs](https://github.com/facebookresearch/demucs) - Deep-learning music source separation framework splitting mixed audio into vocals, drums, bass, and other stems (archived; `MIT`).
- [MIMO Audio Separation](https://github.com/SonyResearch/mimo-audio-separation) - Sony Research's iterative audio separation framework with mixture consistency supporting `BS-RoFormer`, `Mel-RoFormer`, and `SCNet` backbones (`MIT`).
- [Music-Source-Separation-Training (MSST)](https://github.com/ZFTurbo/Music-Source-Separation-Training) - Unified PyTorch training and inference framework for `BS-RoFormer`, `Mel-Band RoFormer`, `SCNet`, `HTDemucs`, and multi-stem separation models (`MIT`).
- [Open-Unmix](https://github.com/sigsep/open-unmix-pytorch) - Reference PyTorch music source separation model and training pipeline for vocals, drums, bass, and other stems (`MIT`).
- [PENN](https://github.com/interactiveaudiolab/penn) - Pitch Estimating Neural Networks library for fast, accurate monophonic F0 pitch tracking (`MIT`).
- [RMVPE](https://github.com/Dream-High/RMVPE) - Robust neural vocal pitch (F0) estimator designed to track singing melodies inside noisy and polyphonic music mixes (`Apache-2.0`).
- [SAM Audio](https://github.com/facebookresearch/sam-audio) - Meta AI's Segment Anything for Audio model isolating target sounds and residuals using text, visual-mask, and time-span prompts.
- [SCNet](https://github.com/starrytong/SCNet) - Sparse Compression Network for low-complexity, high-accuracy 4-stem music source separation (`MIT`).
- [Spleeter](https://github.com/deezer/spleeter) - Deezer's fast 2-, 4-, and 5-stem audio source separation library and CLI (`MIT`).
- [STARS](https://github.com/gwx314/STARS) - Unified PyTorch framework for singing voice transcription, forced alignment, and vocal style annotation (`MIT`).
- [Stem Fission](https://github.com/facebookresearch/stem-fission) - Meta AI Research's open-source music source separation model splitting songs into vocals, bass, drums, and other instruments (`MIT`).
- [SwiftF0](https://github.com/lars76/swift-f0) - Fast, lightweight CNN fundamental-frequency (F0) pitch detector with ONNX support (`MIT`).
- [Ultimate Vocal Remover (UVR)](https://github.com/Anjok07/ultimatevocalremovergui) - Cross-platform open-source desktop GUI for isolating vocals, instrumentals, and multi-track stems using deep neural networks (`MDX-Net`, `VR`, `Demucs`).

</details>

<details open>
<summary><h2 id="mcp-and-ai-agent-audio-tools">MCP and AI Agent Audio Tools</h2></summary>

_Model Context Protocol (MCP) servers, headless DAWs, and agent-controllable DSP engines for AI-assisted music creation._

- [ableton-mcp-extended](https://github.com/uisato/ableton-mcp-extended) - Extended Ableton Live MCP server enabling AI assistants to inspect and control Live sessions, tracks, clips, and devices.
- [ai-daw](https://github.com/heshengtao/ai-daw) - AI-native digital audio workstation designed around MCP and Agent Skills for programmatic song composition.
- [faust-mcp](https://github.com/sletz/faust-mcp) - Faust LLM/MCP servers backed by `DawDreamer` for headless Python rendering or `node-web-audio-api` with Faust WebAssembly.
- [faustbrowser-mcp](https://github.com/grame-cncm/faustbrowser-mcp) - Official GRAME browser-first MCP server for `Faust` DSP pairing a lightweight Python proxy with a Web Audio/WASM runtime.
- [headless-daw](https://github.com/hackpro8000/headless-daw) - Lightweight Python headless DAW MCP server that composes tracks using free `SFZ` sample libraries and renders audio without a GUI.
- [Infinite](https://github.com/n1m21n/Infinite) - Open-source node-based audiovisual workstation featuring a modular synth rack, looper, `VST3`/`AU` hosting, headless CLI mode, and a built-in MCP server.
- [live-coding-music-mcp](https://github.com/williamzujkowski/live-coding-music-mcp) - MCP server providing 28 tools for `Strudel` live-coding pattern editing, audio analysis, and headed or headless `WAV` rendering.
- [muser](https://github.com/muser-audio/muser) - Rust headless music-arrangement and production engine built for AI agents with `LV2`, `VST3`, `SFZ`, and MCP support.
- [musmcp](https://github.com/erno-szabados/musmcp) - Stateless `Csound` MCP server for headless sample and audio synthesis.
- [opendaw-mcp](https://pypi.org/project/opendaw-mcp/) - Comprehensive MCP server exposing 543 tools for headless, agent-native control of the browser-based `openDAW` engine.
- [Pd-MCP-Server](https://github.com/nikmaniatis/Pd-MCP-Server) - MCP server for remote DSP control, patching, and parameter manipulation in `Pure Data`.
- [reaper-mcp (bonfire-systems)](https://github.com/bonfire-systems/reaper-mcp) - REAPER DAW MCP server exposing 61 tools for project management, tracks, MIDI, FX, mixing, mastering, rendering, and audio analysis.
- [Reaper-MCP (xDarkzx)](https://github.com/xDarkzx/Reaper-MCP) - Local REAPER MCP server with 181 production tools covering composition, genre-aware mixing/mastering profiles, and post-production QC.
- [total-reaper-mcp](https://github.com/shiehn/total-reaper-mcp) - REAPER DAW MCP server targeting full `ReaScript` API coverage for deep programmatic control.

</details>

<details open>
<summary><h2 id="suggested-pipelines">Suggested Pipelines</h2></summary>

_End-to-end workflows combining tools from this list for common music production, sampling, and audio-engineering tasks._

### Vocal Clip Matching and Integration

_Adapt an external vocal clip, speech sample, or acapella to fit into a target song with a different tempo, key, and sonic character._

1. **Isolate & Analyze the Target Song** - Split the target track into stems with `DeFormer`, `Stem Fission`, `BS-RoFormer`, or `Ultimate Vocal Remover (UVR)`. Detect the target **BPM and beatgrid** (`beat_this`, `madmom`, `Essentia`, `aubio`) and **musical key** (`libKeyFinder`, `Essentia`, `librosa`).
2. **Clean & Isolate the Source Clip** - Remove background music or noise from the vocal clip using `audio-separator`, `DeepFilterNet`, or `Noise Repellent` so stretching and pitch tracking operate on a clean monophonic voice.
3. **Transcribe & Force-Align Words/Syllables** - Generate word- or phoneme-level timestamps with `WhisperX`, `Faster-Whisper`, `Montreal Forced Aligner (MFA)`, or `STARS` so syllables and phrasing can be chopped or snapped onto the target beatgrid.
4. **Time-Stretch to the Target Tempo** - Use `Signalsmith Stretch`, `Bungee`, or `Rubber Band` for transparent tempo matching (avoiding chipmunk artifacts), `VoxSync` to align timing, pitch, and level to a guide vocal, or `PaulStretch` / `PaulXStretch` for extreme ambient textures.
5. **Track Pitch (F0) & Preserve/Shift Formants** - Extract the vocal pitch curve with `RMVPE` (robust on polyphonic/noisy clips), `SwiftF0`, `PENN`, or `CREPE` (`torchcrepe`). Analyze and adjust formants independently of pitch using `Praat`, `Parselmouth`, or `WORLD Vocoder` (`pyworld`).
6. **Retune, Convert, & Blend into the Mix** - Snap notes to the target scale with `x42-autotune (fat1.lv2)` or re-sing/transfer timbre with `RVC`, `Applio`, or `DDSP-SVC`. Match tonal balance and space using `ZL Equalizer`, `LSP Plugins`, `Dragonfly Reverb`, and `QDelay` inside a DAW such as `Ardour` or `REAPER` (or automate via `Pedalboard` / `DawDreamer`).

</details>

<details open>
<summary><h2 id="learning-and-resources">Learning and Resources</h2></summary>

_Books, tutorials, DSP references, and free sound-effect, sample, and stem libraries._

### Books, DSP Guides, and References

- [DSP Guide](https://www.dspguide.com/) - Complete free online edition of *The Scientist and Engineer's Guide to Digital Signal Processing* covering convolution, FFTs, digital filters, and audio signal processing.
- [Introduction to Digital Filters](https://www.dsprelated.com/freebooks/filters/) - Free online textbook by Julius O. Smith III (Stanford CCRMA) covering digital filter theory and audio applications.
- [MusicDSP.org](https://www.musicdsp.org/) - Community archive of open-source audio DSP algorithms, oscillators, filters, effects, and synthesis snippets.
- [Physical Audio Signal Processing](https://www.dsprelated.com/freebooks/pasp/) - Free online textbook by Julius O. Smith III on digital waveguide synthesis, virtual musical instruments, and acoustic modeling.
- [Red Bull Music Academy: The Mirror](https://archive.org/details/redbullacademy) - Internet Archive mirror of 880+ Red Bull Music Academy artist lectures, studio interviews, and music-production talks.
- [Web Audio API (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) - Comprehensive reference and guides for building browser-based synthesizers, sequencers, and DAWs with `AudioWorklet`.

### Sound Effects, Samples, and Stems

- [99Sounds](https://99sounds.org/free-sound-effects/) - Free royalty-free sound effects, foley, and sample packs created by sound designers.
- [BBC Sound Effects](https://sound-effects.bbcrewind.co.uk/) - Archive of 33,000+ real-world sound effects available for personal, educational, and research use under the RemArc license.
- [ccMixter](https://dig.ccmixter.org/) - Creative Commons music remix community sharing acapellas, vocal stems, and instrument samples.
- [Cratediggers (Internet Archive)](https://archive.org/details/cratediggers) - Large Internet Archive collection of rare vinyl rips and obscure recordings curated for sample digging.
- [Folksoundomy (Internet Archive)](https://archive.org/details/folksoundomy) - Volunteer-curated, collaboratively tagged Internet Archive collection of sounds, field recordings, music, and spoken-word audio.
- [Folksoundomy: Sound Effects and Recorded Ambience](https://archive.org/details/folksoundomy_effects) - Curated Folksoundomy subcollection of sound-effect libraries and field-recorded ambiences.
- [Free Music Archive](https://freemusicarchive.org/home) - Open archive of Creative Commons and royalty-free music tracks.
- [Freesound](https://freesound.org/browse/) - Collaborative database of Creative Commons–licensed audio samples, field recordings, and sound effects.
- [GameAudioGDC](https://sonniss.com/gameaudiogdc/) - Annual royalty-free, commercially usable sound-effects archive released by Sonniss for the Game Developers Conference.
- [Internet Archive Prank Call Archive](https://archive.org/details/prankcallarchive) - Archival collection of spoken-word and telephone prank-call recordings for vocal sampling, skits, and sound-collage projects.
- [Internet Archive Stems](https://archive.org/details/stems) - Free collection of studio multitracks and isolated audio stems for mixing, mastering, remixing, and audio-processing practice.
- [Kenney Audio](https://kenney.nl/assets/category:Audio) - `CC0` game, UI, and interface sound-effect packs ready for music, games, and interactive audio.
- [Musopen](https://musopen.org/music/) - Public-domain and Creative Commons library of classical music recordings and sheet music.
- [Netfocus Universal Sound Library](https://archive.org/details/netfocusuniversal) - Internet Archive collection of 1,400+ categorized production sound effects and sound-design clips.
- [OpenGameArt Sound](https://opengameart.org/art-search-advanced?field_art_type_tid%5B%5D=13) - Community-curated repository of open-licensed sound effects and audio assets.
- [Promotions, Jingles and PSAs on the Radio](https://archive.org/details/radio-promos) - Internet Archive collection of vintage radio bumpers, jingles, and spoken-word PSAs useful for sampling and skits.
- [Rave Archive (Internet Archive)](https://archive.org/details/ravearchive) - Archival collection of 1990s rave, jungle, and electronic live sets and recordings.
- [Sample and Sample-Patch CDs (Internet Archive)](https://archive.org/details/samplecds) - Archive of 700+ classic 1990s and 2000s sample CDs and hardware sampler patch discs.
- [Television Tunes (Internet Archive)](https://archive.org/details/tvtunes) - Large archive of television theme songs and broadcast audio snippets.
- [The Lost Acidplanet (Internet Archive)](https://archive.org/details/acidplanet) - Archive of 74,000+ early-2000s loop-based electronic tracks and remixes from Acidplanet.
- [The Rave Tapes (Internet Archive)](https://archive.org/details/ravetapes) - Digitized cassette rips of 1990s rave, breakbeat, and hardcore sets.
- [USC Optical Sound Effects Library](https://archive.org/details/usc-sound-effect-archive) - Archive of 180+ vintage optical-film sound-effect reels from USC.

</details>

<details open>
<summary><h2 id="communities">Communities</h2></summary>

_Forums, chat groups, and hubs for audio software users and developers._

- [r/diyaudio](https://www.reddit.com/r/diyaudio/) - DIY audio amplifiers, DACs, DSP crossovers, circuit schematics, and compact speaker builds.
- [r/modular](https://www.reddit.com/r/modular/) - Modular synthesizer hardware, Eurorack systems, and patchable control interfaces.
- [r/synthdiy](https://www.reddit.com/r/synthdiy/) - DIY analog and digital synthesizers, Eurorack modules, and audio DSP circuits.

</details>

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) before submitting a pull request.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the author has waived all copyright and related or neighboring rights to this work under [CC0 1.0 Universal](LICENSE).
