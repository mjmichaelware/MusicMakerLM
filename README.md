# MusicMakerLM

A section of eight violins does not sound alive because they play in perfect unison. It sounds alive because they are slightly off — in timing, in vibrato, in attack — in ways that feel human.

MusicMakerLM is a symbolic music system built to model that intentional imperfection on purpose. It treats expressive performance as a first-class parameter, not an afterthought. Harmony, form, tension, and micro-timing sit in the same representation. The system can explain its choices at multiple levels of theory and can keep the symbolic result editable in any DAW.

It is not another text-to-audio generator. It is a research-backed environment for writing music that still has a pulse.

![MusicMakerLM](assets/music-hero.jpg)

## What it models

- Full symbolic hypergraph (Piece → Part → Measure → Note/Event)
- Deterministic analysis: key, Roman numerals, form, motif, tension, voice leading
- Style-specific humanization (Baroque evenness vs. Romantic rubato)
- Emotional mechanisms (tension curves, surprise, narrative arc)
- Ensemble variation and embodiment parameters
- Lossless MIDI / MusicXML round-trip

## Stack

Built as a domain application on the ATROPOS + SpecGraph foundation. SpecGraph turns musical intent into a verified plan. ATROPOS executes and retains the receipts. MusicMakerLM holds the symbolic and expressive layer.

## Status

Active research and early implementation. Local-first. No cloud dependency for the core. Public-domain grounding where possible.

Python. Open source.
