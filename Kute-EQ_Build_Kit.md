---
title: "Kute-EQ Build Kit"
subtitle: "Ultimate Audiophile Internet Radio Studio | Rust-First Android Edition"
lang: en-US
---

# Contents

- Build-kit instructions and verified KUTE-FM starter-station details.
- Complete master build prompt for Google AI Studio.
- Rust-first Android architecture and radio-streaming requirements.
- Ultimate 31-band graphic EQ, 10-band parametric EQ, and professional DSP suite.
- Advanced Pitch Studio with separate pitch, playback speed, tempo, and time-stretch behavior.
- Five futuristic studio environments and complete UI/UX direction.
- Diagnostics, performance, privacy, testing, and release acceptance gates.
- Six focused phase prompts and a targeted defect-repair prompt.

# How to use this build kit


**Product:** Kute-EQ  
**Target:** Android internet radio and audiophile audio-processing studio  
**Architecture:** Rust-first native audio engine with a native Android interface and only the platform bridge code needed for Android integration  
**Visual direction:** Obsidian Cybernetic Audio — obsidian black, deep navy, electric cyan, and restrained neon-violet accents

## What's included

- `00_MASTER_BUILD_PROMPT.md` — the complete, consolidated Google AI Studio agent prompt. This combines the product specification, Rust architecture, radio player, Ultimate EQ/DSP, Pitch Studio, futuristic UI/UX, diagnostics, testing, and completion requirements.
- `01_PHASE_PROMPTS.md` — focused prompts to use in sequence when building or upgrading the project in manageable stages.
- `assets/V6AI-KUTE-FM.m3u8` — an exact copy of the playlist you uploaded, included as the initial station source.
- `Kute-EQ_Build_Kit.docx` — a formatted reading copy of the master specification and all phase prompts.

## Recommended use in Google AI Studio

1. Start a new Android project or open the existing Kute-EQ project in your agent workspace.
2. Give the agent `00_MASTER_BUILD_PROMPT.md` first. Treat it as the product's source of truth.
3. Provide the included `assets/V6AI-KUTE-FM.m3u8` file to the agent as a project asset. Do not rely on the agent to reconstruct the playlist from memory.
4. Ask the agent to implement the product, not merely produce a plan or a mockup.
5. Use the phase prompts in `01_PHASE_PROMPTS.md` one at a time to complete, audit, or improve individual areas.
6. Finish with the final release-audit prompt. Require actual build and test results, and distinguish automated tests, emulator tests, and physical-device validation.

## Important implementation boundaries

- Rust owns the real-time audio engine and DSP. Android platform integration may use Kotlin/JVM and native Android APIs where required. This is still a Rust-first architecture; it is not a requirement to force every Android function into Rust.
- The app must not advertise any processor as functional until it processes real audio and passes relevant tests.
- Live radio pitch/speed manipulation can introduce buffering and latency. Expose this trade-off honestly and test stream continuity.
- The uploaded M3U8 entry is named `V6AI-KUTE`; the requested in-app station label is `KUTE-FM`. Preserve the original playlist metadata and URL while presenting `KUTE-FM` as the user-facing station name.
- The playlist file does not prove that the stream is currently online. Verify connectivity at runtime and report the actual state.

## Starter station data

- In-app display name: `KUTE-FM`
- Original playlist title: `V6AI-KUTE`
- Playlist file: `V6AI-KUTE-FM.m3u8`
- Stream URL: `https://fpsnew1.listen2myradio.com:2199/listen.php?ip=82.145.63.6&port=6284&type=s1`

The supplied playlist file is the source of truth for the station entry.


\newpage

# KUTE-EQ — COMPLETE MASTER BUILD PROMPT
## Ultimate Audiophile Internet Radio Studio | Rust-First Android Edition

**Application name:** Kute-EQ  
**Platform:** Android  
**Architecture:** Rust-first native audio engine, integrated with Android platform functionality through a minimal, maintainable Kotlin/JVM bridge where needed  
**Product category:** Internet radio, professional audio processing, and real-time audio analysis  
**Visual identity:** Obsidian Cybernetic Audio  
**Tagline:** *Enter a New Dimension of Sound.*

---

# INSTRUCTIONS TO THE GOOGLE AI STUDIO AGENT

Build the complete Kute-EQ Android application described in this specification. This is a product and delivery brief: implement the described user-facing capabilities and working behavior, not just a plan, wireframe, or collection of placeholder screens.

Treat this prompt as the single source of truth for product scope. Preserve the requirements throughout implementation. Make sensible engineering decisions where details are open, but do not silently remove features or replace them with simulations.

The primary product priority is genuine audio quality and real-time reliability. The flagship functionality must operate on actual radio audio through a real Rust DSP pipeline. Every visible control must work, accurately reflect its state, and have appropriate parameter limits and error handling.

If a requested capability is constrained by Android, live-stream behavior, the audio output device, or hardware performance, implement the best reliable supported behavior, explain the limitation in the UI or documentation, and do not claim unsupported behavior.

# 1. PRODUCT VISION

Kute-EQ is a premium Android internet radio and audiophile audio-processing studio. It combines dependable live radio playback with an advanced Rust-powered audio engine, Ultimate EQ, professional dynamics and effects, real-time pitch manipulation, and an Audio Intelligence Lab.

It must feel like a next-generation professional audio command center rather than a conventional radio player with a basic equalizer. The visual experience should be futuristic and immersive, but usability, readability, accessibility, battery efficiency, and playback stability must remain excellent.

The product has five connected studio environments:

1. **Radio Universe** — station playback, metadata, connection state, and listening controls.
2. **Quantum EQ Studio** — 31-band graphic EQ, 10-band parametric EQ, dynamic EQ, and frequency shaping.
3. **Pitch Dimension** — pitch shifting, independent speed/tempo control, time stretching, and formant controls.
4. **DSP Command Center** — configurable processing chain, dynamics, enhancement, and stereo tools.
5. **Audio Intelligence Lab** — live spectrum, spectrogram, waveform, stereo analysis, loudness, and diagnostics.

The user must be able to move between these areas without unintentionally interrupting radio playback.

# 2. ARCHITECTURE AND PLATFORM REQUIREMENTS

## Rust-first audio architecture

Rust is the core technology for the audio engine. The Rust layer must own the critical signal-processing responsibilities:

- Audio-frame and buffer processing.
- DSP algorithms and processing-chain execution.
- Graphic and parametric equalization.
- Dynamic processing and effects.
- Pitch shifting and time stretching.
- FFT and signal analysis data generation.
- Peak, RMS, loudness, and gain-reduction measurements.
- Audio-engine state, parameter validation, and processing diagnostics.

Use Android-native integration where required for application lifecycle, audio routing, foreground playback service, media session, notification and lock-screen controls, permissions, audio focus, Bluetooth/device changes, and UI presentation. A Kotlin/JVM bridge is acceptable for these Android responsibilities. Keep the bridge narrow, documented, and stable; do not move the DSP into Kotlin merely for convenience.

The interface should use a polished native Android UI. A native Android UI framework such as Jetpack Compose is appropriate. The exact implementation choices are open, provided the resulting application is maintainable, performant, and compatible with the target Android versions.

## Real-time audio safety

- Keep audio processing off the UI thread.
- Do not perform network access, disk I/O, blocking locks, or unpredictable allocations inside a real-time audio callback.
- Use safe parameter handoff and smoothing so changes do not cause clicks, pops, or crashes.
- Keep visualization work separate from the critical audio path.
- Detect and report underruns, callback timing problems, stream failures, and processing overload.
- Adapt processing quality to available device capability without silently disabling requested effects.
- Do not promise a universal latency, sample rate, or bit-perfect path; report actual device and pipeline behavior.

# 3. INTERNET RADIO PLAYER

Build a complete and dependable internet radio player with:

- HTTP and HTTPS radio-stream support.
- M3U and M3U8 playlist import and parsing.
- Common compatible streaming audio formats, including MP3 and AAC where supported by the decoder pipeline.
- Support for relevant Icecast/Shoutcast-style stream behavior and ICY metadata where available.
- Custom station URL entry and station editing.
- Multiple station management, favorites, and recently played stations.
- Station name, artwork, and metadata display when provided.
- Accurate connection states: idle, connecting, buffering, playing, reconnecting, offline, and error.
- Configurable buffering and reconnection behavior.
- Safe timeout, malformed URL, unsupported-format, and decoder error handling.
- Background playback with Android foreground-service behavior as required.
- Media notification, lock-screen controls, and Android media-session integration.
- Audio focus handling for calls, navigation prompts, and other interruptions.
- Bluetooth, wired, USB, and built-in output routing where supported.
- Playback history, sleep timer, and persistent station data.

The app must never show “Live” or “Online” solely because a station exists in the playlist. Connection state must reflect the actual runtime stream state. If metadata is unavailable, show a neutral “Station metadata unavailable” state rather than inventing a song or artist.

# 4. INITIAL STATION — KUTE-FM

Use the uploaded file `V6AI-KUTE-FM.m3u8` as the source asset for the initial station. The exact uploaded playlist content is:

```m3u
#EXTM3U
#EXTINF:-1,V6AI-KUTE
https://fpsnew1.listen2myradio.com:2199/listen.php?ip=82.145.63.6&port=6284&type=s1
```

Required behavior:

- Include this exact station entry in the app's initial station library.
- Use **KUTE-FM** as the default user-facing station name.
- Preserve **V6AI-KUTE** as the original playlist title/metadata, for example as the source title or editable imported name.
- Preserve the exact URL without truncating, rewriting, or substituting it.
- Make the station available automatically on first launch; do not require the user to import it manually.
- Persist station data after restart.
- Allow editing the display name, adding stations, and importing more M3U/M3U8 playlists.
- Do not replace this stream with a demo stream or fictional endpoint.
- Verify actual connectivity when possible and report the real result. Do not assume that the playlist entry proves that the stream is online.

The build kit also includes the original playlist file at `assets/V6AI-KUTE-FM.m3u8`. Use that file as the source of truth.

# 5. ULTIMATE EQ STUDIO

The Ultimate EQ system is the flagship feature. Every control must be connected to real DSP processing.

## A. 31-band graphic equalizer

- Thirty-one independently adjustable bands spanning approximately 20 Hz to 20 kHz.
- Individual gain controls with clear frequency labels.
- Independent preamp/input trim and output trim.
- Appropriate gain range and safe parameter limits.
- Smooth parameter transitions.
- Interactive frequency-response curve and spectrum overlay.
- Band enable/bypass, reset, and global bypass.
- Save, rename, duplicate, delete, and load user presets.

## B. 10-band parametric equalizer

Each band must offer:

- Frequency adjustment.
- Gain adjustment.
- Q-factor/bandwidth adjustment.
- Enable/bypass.
- Filter-type selection where applicable.
- Live response-curve display.

Support bell/peaking, low shelf, high shelf, high-pass, low-pass, notch, and band-pass filter types where appropriate. Provide stable parameter ranges and prevent invalid or unstable coefficient values.

The graphic and parametric EQ must have clear routing and mode behavior. Do not unintentionally apply both full EQ stages twice. Let the user select, combine, or bypass them intentionally, and make the active signal path visible.

## C. Dynamic EQ

Provide frequency-dependent dynamic equalization driven by the actual incoming audio signal. Include adjustable frequency, threshold, attack, release, range/depth, and relevant band parameters. Show gain-reduction or activity feedback. A static filter must not be presented as dynamic EQ.

## D. Dynamics and enhancement processors

Implement working versions of:

- Full-band compressor.
- Multi-band compressor.
- Limiter with threshold, release, and appropriate ceiling behavior.
- Automatic gain control with user control and safe limits.
- Loudness compensation.
- Noise gate/expander.
- Transient shaper.
- Harmonic exciter.
- Bass enhancement.
- Treble enhancement.
- Stereo width and imaging.
- Left/right balance and channel controls.
- Soft clipping where appropriate.
- Peak protection and output gain management.

Each processor needs a true bypass, sensible defaults, safe parameter ranges, clear parameter labels, and visual feedback where relevant. Clearly distinguish input trim, processor makeup gain, and output gain.

## E. Processing chain

Provide a configurable signal-processing chain. Users must be able to enable/bypass modules, adjust parameters, and reorder supported stages. Show the signal flow and current module state. Support saving and restoring complete processing-chain presets.

Prevent runaway gain combinations, unexpected feedback, unstable parameter values, and accidental clipping. Provide an easy way to return to a neutral, unprocessed signal.

# 6. PITCH DIMENSION — ADVANCED PITCH STUDIO

Add a fully functional pitch-processing studio powered by the Rust engine. Pitch shifting must alter real audio samples, not merely change a displayed value.

## Pitch controls

- Pitch shift from -24 to +24 semitones, subject to sensible quality limits.
- Fine adjustment from -100 to +100 cents.
- Octave shifts and quick reset to original pitch.
- Clearly displayed current shift in semitones and cents.
- Smooth changes and bypass/original comparison.
- Stereo-linked processing to preserve image stability.

## Independent pitch, speed, tempo, and time stretch

Clearly distinguish these controls:

- **Pitch shift:** changes musical pitch while preserving program duration/tempo as closely as the algorithm allows.
- **Playback rate/speed:** changes read/playback rate; unless compensated, it changes both pitch and tempo.
- **Time stretch/tempo:** changes duration or tempo while aiming to preserve pitch.
- **Formant shift/preservation:** adjusts or preserves spectral-envelope characteristics when supported by the selected algorithm.

Provide independent pitch and tempo controls. Include playback speed control and explain its relationship to pitch when the user disables pitch compensation.

Use suitable high-quality approaches such as phase-vocoder processing and/or WSOLA or another appropriate time-domain method. Preserve transients where practical, avoid obvious warbling and metallic artifacts, and provide adjustable processing-quality modes such as Draft, Balanced, and High. Formant features must be honestly described and tested; do not display a working formant control if the selected algorithm does not support it.

## Live-radio constraints

Pitch and time-stretch processing on a live internet stream may require additional buffering and introduce latency. Implement bounded buffering and robust stream continuity. Expose the current live delay/buffer state when relevant. Prevent slower-than-live playback from silently exhausting the buffer; constrain the control, offer a clearly explained behavior, or provide a supported time-shift mode. Do not imply that a live broadcast can be slowed indefinitely without buffering consequences.

Pitch processing must have a bypass, original/processed comparison, smooth control changes, and safe recovery when CPU or buffer limits are reached.

# 7. AUDIO INTELLIGENCE LAB

Build a professional analysis environment using measurements from the real audio pipeline:

- Real-time FFT spectrum analyzer.
- 31-band spectrum view.
- Scrolling spectrogram and waterfall.
- Waveform monitor.
- Stereo vectorscope/goniometer.
- Stereo correlation meter.
- Input and output peak meters.
- RMS meters.
- LUFS loudness monitoring where correctly implemented.
- Gain-reduction meters for dynamics processors.
- Clipping and overload indicators.
- Frequency-response visualization.

Users should be able to select useful layouts and adjust visualization intensity or display preferences. Analysis and animation must not interfere with playback stability. Do not use fabricated spectrum values when actual audio measurements are available. If a visualization is unavailable in a given state, label that state clearly.

# 8. RADIO UNIVERSE EXPERIENCE

Create the main listening environment with:

- Station identity and artwork area.
- KUTE-FM display name.
- Current stream status and connection quality information when measurable.
- Play/pause and volume controls.
- Now-playing metadata when available.
- Live frequency visualizer.
- Favorite control.
- Sleep timer.
- Quick links to EQ Studio, Pitch Dimension, DSP Command Center, and Audio Lab.
- Output-device indication when available.

Playback must continue when moving between studio areas and when the display turns off, subject to Android lifecycle and service rules.

# 9. FUTURISTIC UI/UX — OBSIDIAN CYBERNETIC AUDIO

Create a distinctive, premium, futuristic audio command-center interface. Avoid generic template layouts and ordinary music-player styling.

## Visual language

- Obsidian black and deep midnight navy foundations.
- Electric cyan as the primary active accent.
- Restrained neon violet and blue secondary accents.
- Refined glass-like panels and translucent surfaces.
- Subtle holographic depth, ambient lighting, and dimensional layers.
- Precision instrumentation and readable technical typography.
- Strong contrast and clear control hierarchy.
- Consistent spacing, alignment, iconography, and component behavior.

Futuristic must mean refined and forward-looking, not cluttered. Avoid excessive glow, constant movement, tiny labels, and decorative elements that reduce readability.

## Five studio environments

### 1. Radio Universe

An immersive listening dashboard with station identity, playback controls, live connection state, metadata, and an audio-reactive visualizer.

### 2. Quantum EQ Studio

An interactive 31-band graphic EQ, 10-band parametric EQ, dynamic response graph, spectrum overlay, and precision numerical controls. Support touch gestures on the graph and provide accessible alternatives to gesture-only controls.

### 3. Pitch Dimension

A dedicated pitch interface with a prominent semitone/cents control, independent speed and tempo, time-stretch behavior, formant options, and original/processed comparison.

### 4. DSP Command Center

A modular processing environment showing the active signal path, processor order, bypass states, and relevant meters. Expand modules for detailed settings.

### 5. Audio Intelligence Lab

A technical monitoring environment for FFT, spectrogram, waveform, vectorscope, correlation, loudness, peak, RMS, and gain reduction.

## Navigation and interaction

- Clear, persistent navigation among the five studio environments.
- Persistent mini-player/playback console where it improves usability.
- Smooth screen transitions without interrupting audio.
- Expandable modules and contextual controls.
- Precision sliders and numeric entry for important parameters.
- Gesture interaction with accessible alternatives.
- Optional haptic feedback for meaningful actions.
- Portrait and landscape layouts.
- Responsive layout for different Android screen sizes.
- Customizable accent color, visualization style, display density, and animation intensity.
- Reduced-motion and high-contrast accessibility settings.

## Animation and performance

Aim for smooth 60 FPS or higher where the display and device support it. Animate spectrum and other visuals from real engine measurements. Use fluid but restrained transitions and avoid continuous full-screen effects that waste battery. UI animation must never block or destabilize the audio pipeline.

All interactive elements must be functional. Do not create placeholder buttons, decorative sliders, or simulated processor states.

# 10. YAP ISLAND CLOCK

Include a small, functional, continuously updating 12-hour AM/PM clock showing Yap local time. Use the correct time-zone rules for Yap rather than a manually hard-coded offset. Keep this as a subtle utility element; do not create a Yap Island visual theme.

# 11. PRESETS AND PERSONALIZATION

Provide useful starting presets such as:

- Flat / Reference.
- Deep Bass / Sub Bass / Bass Boost.
- Warm / Smooth / Bright.
- Vocal Clarity / Speech / Podcast.
- Classical / Jazz / Rock / Electronic / Hip-Hop / Acoustic / Cinematic.
- Loudness.
- Custom.

Presets must load actual, documented DSP parameters. Keep Flat/Reference neutral and provide a one-action reset. Avoid unsafe or extreme preset gain that produces sustained clipping.

Users must be able to create, rename, duplicate, delete, and select their own EQ and processing-chain profiles. Support station-specific profiles and optional output-device/headphone profiles. Do not apply a headphone profile to unrelated output devices without the user's consent.

Persist station library, playlists, favorites, EQ profiles, DSP settings, processor order, pitch preferences, output preferences, visualization preferences, application settings, and playback history across restarts.

# 12. OUTPUT DEVICES AND ANDROID INTEGRATION

Support built-in speakers, wired headphones, Bluetooth, and USB audio where supported by the Android device and output route. Detect route changes and handle disconnections safely. Use Android audio focus appropriately and recover after interruptions.

Report the actual output route and available format information where obtainable. Be truthful about Bluetooth codec behavior, OS mixing, resampling, and other constraints. Do not claim bit-perfect output unless the full active path demonstrably supports it.

# 13. DIAGNOSTICS AND ADVANCED LOGGER

Provide an in-app diagnostics center with:

- Audio engine initialization and health.
- Stream connection and reconnection events.
- Decoder and format status.
- Buffer level, underrun, and overrun information.
- Audio callback timing and processing load where measurable.
- DSP initialization and processor status.
- Output device and route changes.
- Peak/clipping events.
- CPU and memory observations.
- Pitch/time-stretch processing status and latency where measurable.
- Error and warning history.

Include searchable logs, severity filters, copy diagnostics, report export, and clear logs. Never log credentials or sensitive information. Diagnostics must be useful without overwhelming the ordinary listening screen.

# 14. PRIVACY, SECURITY, AND IMPORT SAFETY

- Request only the Android permissions required for the chosen features.
- Explain network use clearly.
- Prefer secure network transport where available.
- Validate imported playlist content and URLs.
- Treat playlist data as untrusted input; never execute playlist content.
- Handle redirects and unsupported or malformed URLs safely.
- Avoid unnecessary personal-data collection.
- Protect local app data appropriately.
- Never expose secrets or sensitive values in diagnostics.

# 15. PERFORMANCE, ROBUSTNESS, AND FAILURE HANDLING

- No DSP work on the UI thread.
- No blocking network, file, or database operations in the real-time audio callback.
- Avoid real-time heap allocation and unpredictable locks in critical audio paths.
- Use smooth parameter transitions to avoid clicks and pops.
- Keep visualizations isolated from critical audio scheduling.
- Handle slow networks, stream timeouts, malformed playlists, decoder errors, and station outages.
- Handle Android process lifecycle, background playback restrictions, audio focus, route changes, and service restarts.
- Protect against invalid values, NaN/infinity propagation, runaway gain, clipping, and unstable filters.
- Degrade gracefully when hardware cannot sustain the highest DSP quality.
- Provide clear errors and recovery behavior rather than silent failure.

# 16. TESTING AND ACCEPTANCE CRITERIA

Include automated Rust tests, Android integration tests, and relevant end-to-end tests. Use generated test signals where appropriate, including silence, impulse, sine waves, multi-tone signals, and test noise.

Test at minimum:

## DSP and EQ
- 31-band frequency/gain response.
- 10-band parametric filter response.
- Frequency and Q-factor behavior.
- Filter stability and parameter validation.
- Graphic/parametric routing and bypass.
- Dynamic EQ response to level changes.
- Compressor and multi-band compressor behavior.
- Limiter ceiling and peak protection.
- Gate, transient, exciter, bass, treble, and stereo behavior.
- Gain staging, clipping detection, and numerical stability.

## Pitch and time processing
- Semitone and cents accuracy.
- Correct frequency shift for known tones.
- Pitch preservation during time stretching within documented tolerances.
- Speed and tempo behavior.
- Formant processing behavior when supported.
- Stereo synchronization.
- Transient handling and artifact checks where practical.
- Buffer limits, latency reporting, and stream continuity.

## Radio and Android
- M3U/M3U8 parsing using the supplied playlist.
- Exact initial station name mapping and URL preservation.
- Stream connection and truthful connection status.
- Metadata handling and missing-metadata behavior.
- Buffering, timeout, reconnection, and decoder errors.
- Background playback and media notification controls.
- Audio focus and route changes.
- Settings and station persistence.
- App lifecycle and process recovery.

## UI and performance
- All visible controls perform their advertised functions.
- Navigation does not unexpectedly stop playback.
- Responsive portrait and landscape layouts.
- Accessibility and reduced-motion behavior.
- Visualization responsiveness under DSP load.
- CPU, memory, battery, and callback-load observations on available targets.

Do not claim a test passed unless it was actually executed. Label each result as unit test, integration test, emulator test, or physical-device test. A successful compilation is not proof that live playback or DSP behavior works on a physical device.

# 17. DELIVERY AND COMPLETION GATES

The application is not complete merely because it compiles or displays all five studio screens.

A complete delivery must include:

1. Installable Android debug APK.
2. Rust audio engine integrated and operational.
3. KUTE-FM supplied as the initial station, with the exact uploaded URL and original playlist metadata preserved.
4. Functional radio playback and background controls.
5. Working 31-band graphic EQ and 10-band parametric EQ.
6. Working dynamic EQ and the advertised DSP processors.
7. Functional Pitch Dimension with real audio pitch processing.
8. Independent pitch and speed/time-stretch behavior, with documented live-stream limitations.
9. Audio Intelligence Lab driven by actual signal measurements.
10. Futuristic, accessible, responsive UI across all five environments.
11. Persistent settings and station data.
12. Diagnostics and exportable reports.
13. Automated test results and build results.
14. A list of remaining issues and known hardware/platform limitations.

The final implementation report must clearly separate completed, partially completed, not implemented, and blocked items. Include exact test totals and failures. Distinguish tests run in the cloud/build environment from emulator and physical-device validation.

# FINAL PRODUCT STANDARD

Deliver Kute-EQ as a genuine Rust-powered Android internet radio and professional audio-processing studio. Prioritize audio quality, DSP correctness, real-time stability, streaming reliability, truthful functionality, and a distinctive futuristic user experience.

**KUTE-EQ — Enter a New Dimension of Sound.**


\newpage

# Kute-EQ — Focused Agent Phase Prompts

Use these prompts after submitting `00_MASTER_BUILD_PROMPT.md`. They are follow-up instructions for a single project workspace. Give them one at a time and require the agent to preserve already completed functionality.

---

## PHASE 1 — Rust Audio Foundation and KUTE-FM Radio

Implement and validate the core Rust-powered audio foundation and complete radio experience specified in the Kute-EQ master prompt.

Deliver a working Android application with:

- A Rust-owned audio processing pipeline integrated with Android audio output.
- Reliable HTTP/HTTPS internet radio playback and supported MP3/AAC stream decoding.
- M3U/M3U8 parsing and station management.
- The exact supplied `V6AI-KUTE-FM.m3u8` entry available automatically on first launch.
- `KUTE-FM` as the in-app station display name, while retaining the original `V6AI-KUTE` playlist title and exact URL.
- Accurate connecting, buffering, playing, reconnecting, offline, and error states.
- ICY/stream metadata when available, with truthful empty states when unavailable.
- Favorites, history, custom stations, sleep timer, and persistent station settings.
- Background playback, Android media notification, lock-screen controls, audio focus, and output-route handling.

Prioritize stream reliability, safe buffer handling, lifecycle correctness, and clear diagnostics. Do not use a demonstration URL in place of the supplied station. Do not mark a station online unless a real connection has been established.

Report which stream and device tests actually ran, the build status, and any limitations. Preserve the Rust-first architecture and do not move DSP responsibilities into the UI layer.

---

## PHASE 2 — Ultimate EQ and DSP Engine

Implement the full Ultimate EQ and DSP functionality from the Kute-EQ master prompt. This phase is about actual audio processing, not visual mockups.

Deliver:

- A functional 31-band graphic EQ.
- A functional 10-band parametric EQ with frequency, gain, Q, and supported filter types.
- Correct and visible routing between graphic and parametric EQ so they are not accidentally double-applied.
- Dynamic EQ that responds to the real signal level.
- Full-band and multi-band compression.
- Limiter and peak protection.
- Automatic gain control and loudness compensation.
- Noise gate/expander.
- Transient shaping.
- Harmonic excitation.
- Bass and treble enhancement.
- Stereo width, imaging, and balance.
- Soft clipping where appropriate.
- A configurable, reorderable processing chain with true bypass.
- Presets that load real parameters and a neutral Flat/Reference mode.

All processors must operate in the Rust audio path, provide safe defaults and parameter validation, and avoid clicks/pops during updates. Include automated response and signal tests. Show actual analyzer or gain-reduction data where claimed. Do not expose unfinished processors as working features.

---

## PHASE 3 — Pitch Dimension

Implement the complete Advanced Pitch Studio from the Kute-EQ master prompt as a real-time Rust audio-processing module.

Deliver:

- Pitch shift from -24 to +24 semitones, with fine tuning from -100 to +100 cents.
- Accurate semitone/cents readout and reset/bypass.
- Independent pitch shift and tempo/time-stretch controls.
- Playback-speed behavior with a clear explanation of whether pitch compensation is active.
- Formant preservation/shift only where the selected algorithm genuinely supports it.
- Suitable high-quality phase-vocoder and/or WSOLA/time-domain processing.
- Transient-aware processing and stereo-linked operation.
- Draft, Balanced, and High quality modes with clear CPU/latency trade-offs.
- Original/processed comparison and smooth parameter changes.
- Bounded buffering and honest live-stream delay/continuity behavior.

Test known generated tones for pitch accuracy, time-stretch behavior, stereo synchronization, clipping, and stability. Report processing latency and hardware limitations where measurable. Do not imply that a live stream can be slowed indefinitely without a time-shift buffer.

---

## PHASE 4 — Futuristic UI/UX: Obsidian Cybernetic Audio

Upgrade the entire Kute-EQ user experience to the premium futuristic visual identity in the master prompt.

Create five fully connected environments:

1. Radio Universe.
2. Quantum EQ Studio.
3. Pitch Dimension.
4. DSP Command Center.
5. Audio Intelligence Lab.

Use obsidian black, deep midnight navy, electric cyan, and restrained violet accents. Use refined glass-like layers, ambient depth, precision instrumentation, and readable technical typography. Avoid generic Android music-player templates, overdone neon, tiny text, and visual clutter.

Provide clear persistent navigation, a useful mini-player, responsive portrait/landscape layouts, smooth transitions that do not interrupt playback, accessible numeric controls, gesture alternatives, optional haptics, reduced-motion settings, and high-contrast support.

All visualizations must use actual audio-engine measurements. Every visible button, slider, graph gesture, toggle, and menu must work. Aim for smooth 60 FPS or higher where supported, without allowing animations to compromise the audio engine.

---

## PHASE 5 — Audio Intelligence, Diagnostics, and Reliability

Complete the Audio Intelligence Lab and advanced diagnostics system.

Deliver actual-data visualizations for FFT, 31-band spectrum, spectrogram/waterfall, waveform, stereo vectorscope, correlation, peak, RMS, LUFS where correctly implemented, gain reduction, clipping, and frequency response.

Complete diagnostics for audio-engine health, stream/decoder events, buffer underruns, callback timing, processing load, DSP initialization, output-route changes, and pitch/time-stretch state. Include searchable logs, severity filters, copy, export, and clear actions. Protect sensitive data.

Audit lifecycle behavior, background playback, audio focus, Bluetooth/wired/USB route changes where supported, malformed playlists, network timeouts, decoder failures, parameter changes under load, and navigation during playback.

Address defects found in testing without removing completed features. Provide reproducible test results and a clear known-issues list.

---

## PHASE 6 — Complete Integration and Final Release Audit

Perform a full end-to-end quality audit of the Kute-EQ project against `00_MASTER_BUILD_PROMPT.md`.

Do not limit this audit to whether the app compiles. Verify the actual behavior and status of every flagship capability:

- Rust audio engine integration.
- Supplied KUTE-FM initial station and exact playlist URL.
- Live radio playback and truthful connection states.
- Background playback and Android media controls.
- 31-band graphic EQ.
- 10-band parametric EQ.
- Dynamic EQ and advertised DSP effects.
- Pitch shifting and independent time-stretch/speed behavior.
- Actual-data visualizations.
- Five futuristic studio environments.
- Preset and settings persistence.
- Diagnostics and report export.
- Android lifecycle, audio focus, and output-device handling.

Run the relevant automated tests and build the installable debug APK. Where possible, run emulator and physical-device checks, and label each test by its actual environment.

Return a final implementation report with:

1. Completed features.
2. Partially completed or unavailable features.
3. Build result and APK location.
4. Exact test counts, pass/fail totals, and failed test details.
5. Emulator results.
6. Physical-device results, if actually performed.
7. Audio-quality and latency observations where measured.
8. Known bugs and platform/hardware limitations.
9. Any remaining work required before release.

Do not fabricate test results, physical-device validation, stream availability, or audio-quality measurements. Do not claim full completion while flagship functionality is represented by placeholders or simulations.

---

## OPTIONAL — Targeted Defect Repair Prompt

Investigate the reported Kute-EQ defect, identify its root cause, and repair it without regressing working radio playback, Rust DSP, pitch processing, visualizations, persistence, or Android lifecycle behavior. Add or update a regression test that would have caught the defect. Re-run the relevant tests and build. Report the exact files/areas changed, the root cause, test results, and any remaining uncertainty. Do not claim a repair succeeded unless the relevant test or runtime check passed.
