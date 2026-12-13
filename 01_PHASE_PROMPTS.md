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
