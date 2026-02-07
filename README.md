# Sam Harmony AI — Product Design Blueprint

## Vision
Sam Harmony AI is an AI-powered song composition app that helps anyone create fully customized songs—from mainstream genres to faith-centered music like gospel and contemporary worship. The platform behaves like a creative co-writer and producer: users shape lyrics, tone, structure, and instrumentation while AI generates and updates lyrics, melodies, harmony, arrangement, and playback in real time.

---

## Core User Experience

### 1. Start With a Creative Brief
Users begin by defining:
- **Genre**: pop, hip-hop, rock, classical, folk, gospel, contemporary worship.
- **Mood**: joyful, reflective, triumphant, intimate, hopeful, energetic, solemn.
- **Tempo**: BPM slider + descriptors (slow / mid / uptempo).
- **Style references**: “modern worship ballad,” “choir-driven gospel anthem,” “acoustic folk prayer song.”
- **Instruments**: piano, organ, guitar, bass, drums, strings, synths, choir, pads, brass, etc.
- **Theme**: faith, hope, praise, gratitude, testimony, healing, devotion.

### 2. Co-Write Lyrics With AI
The lyric editor supports guided songwriting with:
- **Verse–chorus–bridge structuring** templates.
- **Rhyme and near-rhyme suggestions** by line.
- **Syllable and meter guidance** for singable phrasing.
- **Theme anchoring** to keep lyrics aligned to chosen message (e.g., faith and hope).
- **Tone sliders** (poetic ↔ direct, modern ↔ traditional, simple ↔ rich imagery).
- **Content safeguards** and optional faith-sensitive language filters.

### 3. Generate Music That Matches the Lyrics
As lyrics and settings evolve, AI produces:
- **Melodies** aligned with lyric cadence.
- **Chord progressions** tuned by genre and emotion.
- **Song form transitions** (verse lift, pre-chorus tension, chorus release, bridge variation).
- **Instrumental arrangement** per selected style and instrumentation.
- **Multiple take options** (“more soulful,” “more anthemic,” “simpler harmony”).

### 4. Instant Playback and Iteration
Users can immediately audition drafts with:
- **Line-level regeneration** (lyrics only, melody only, harmony only).
- **Section-level variation** (alternate chorus, bridge rewrite, key change).
- **A/B comparison** between versions.
- **Real-time adaptation** whenever users edit words, BPM, mood, or key.

---

## UI/UX Design

### Main Workspace Layout
1. **Left Panel – Song Blueprint**
   - Genre, mood, tempo, key, time signature.
   - Theme chips (faith, hope, praise, gratitude).
   - Arrangement controls (intro / verse / pre / chorus / bridge / outro).

2. **Center Panel – Lyric Editor**
   - Structured sections with drag-and-drop ordering.
   - Inline rhyme suggestions and syllable count.
   - AI prompts (“tighten this line,” “make chorus more worshipful,” “add scripture-inspired imagery”).

3. **Right Panel – Music Controls**
   - Chord progression presets + editable progression lane.
   - Melody style intensity and contour controls.
   - Instrument stack with mute/solo and energy automation.

4. **Bottom Panel – Transport & Playback**
   - Play/pause, loop section, tempo, metronome.
   - Waveform/MIDI lanes for generated parts.
   - Version history snapshots.

### Design Principles
- **Intuitive for beginners, deep for creators**.
- **Creative momentum first**: fast generation + one-click refinements.
- **Worship/gospel-friendly language and presets** without restricting other genres.
- **Accessible UI**: keyboard shortcuts, readable typography, high-contrast mode.

---

## AI System Architecture

### A. Lyric Intelligence Engine
- LLM-driven lyric generation with controllable attributes:
  - theme, diction, formality, theological tone.
- Constraint-aware decoding for:
  - rhyme scheme (AABB, ABAB, free),
  - meter targets,
  - syllable bands per line.
- Rewrite modes:
  - simplify, intensify, scripture-inspired, congregational-friendly.

### B. Music Generation Engine
- **Melody model**: maps lyric stress patterns to melodic contour.
- **Harmony model**: generates chord progressions conditioned on genre + mood.
- **Arrangement model**: orchestrates parts (drums, bass, keys, choir, strings).
- **Style adapters**:
  - gospel (rich harmonic movement, choir support),
  - worship (dynamic builds, pad layers, singable chorus hooks),
  - pop/hip-hop/rock/classical/folk signatures.

### C. Real-Time Co-Creation Loop
- Event-driven pipeline:
  1. user edit event,
  2. dependency detection (lyrics impact melody/harmony),
  3. selective regeneration,
  4. low-latency audio preview update.
- Partial recomposition avoids rewriting the full song on every change.

### D. Audio Rendering Layer
- Hybrid rendering:
  - symbolic MIDI generation,
  - virtual instrument playback,
  - optional stem export.
- Exports:
  - MP3/WAV mixdown,
  - MIDI,
  - lyric sheet + chord chart (PDF/text).

---

## Feature Set (MVP → Advanced)

### MVP
- Guided song brief setup.
- Structured lyric editor with rhyme suggestions.
- AI-generated melody + chords for verse/chorus/bridge.
- Genre + mood + tempo + instrument controls.
- Instant playback of generated arrangements.
- Save/load song projects.

### Phase 2
- Real-time sectional regeneration and A/B versions.
- Faith-themed prompt packs (praise, gratitude, testimony).
- Vocal guide melody with lyric highlighting.
- Collaboration mode (co-write with team).

### Phase 3
- Advanced arrangement timeline.
- Multi-language lyrics + transliteration support.
- Live performance mode (chord + lyric teleprompter).
- Distribution integrations (streaming/social preview clips).

---

## Example User Flows

### Flow 1: Contemporary Worship Song
1. User picks **Contemporary Worship**, mood **Hopeful**, theme **Faith + Gratitude**.
2. AI proposes verse/chorus structure and a worship-friendly 72 BPM progression.
3. User rewrites chorus line; AI updates melody contour and pad/choir dynamics.
4. User exports chord chart and demo MP3 for rehearsal.

### Flow 2: Gospel Praise Anthem
1. User selects **Gospel**, mood **Triumphant**, adds organ + choir + brass.
2. AI drafts call-and-response chorus with energetic groove.
3. User asks for “more dynamic bridge buildup”; AI adds harmonic lift and modulation option.
4. User compares two versions and publishes final mix.

---

## Suggested Technical Stack
- **Frontend**: React + TypeScript + Tailwind + WebAudio UI components.
- **Backend API**: Python (FastAPI) or Node.js (NestJS) for orchestration.
- **AI Services**:
  - LLM for lyrics + rewriting,
  - music models for melody/chords/arrangement,
  - ranking model for best candidate selection.
- **Data**: PostgreSQL (projects/versions), Redis (real-time jobs/caching), object storage (audio assets).
- **Infra**: async job workers, GPU inference service, CDN for playback assets.

---

## Responsible AI and Content Quality
- Copyright-aware generation policies.
- Style guidance without direct artist cloning.
- Configurable spiritual language sensitivity for worship contexts.
- Safety moderation and transparent edit provenance (“AI suggested / user edited”).

---

## Success Metrics
- Time-to-first-playable-song.
- Average number of user edits before satisfaction.
- Export completion rate.
- Retention of faith-based creators and general creators.
- Collaboration and reuse of saved templates.

---

## North Star Outcome
A creator can move from inspiration to a personalized, emotionally resonant, fully arranged song in minutes—while feeling empowered, not replaced, by AI.
