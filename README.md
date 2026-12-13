# Kute-EQ Build Kit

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
