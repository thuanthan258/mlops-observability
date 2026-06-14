# Voice Lab

Voice Lab is a Python-first repository for local voice-agent experiments.

The goal is to make it easy to:

- swap between `STT -> LLM -> TTS`, hybrid, and speech-to-speech pipelines
- plug in tool calling without rewriting the runtime
- connect tracing and observability sinks cleanly
- benchmark different provider combinations and interaction patterns
- iterate with a minimal local UI instead of production-heavy infrastructure

## Current Status

This repository is in bootstrap mode.

The current design direction is:

- keep this repository as the product-owned codebase
- bring `Pipecat` in as upstream runtime code under `vendor/pipecat/`
- build our own adapters, runtime layer, tools, tracing, and benchmarks around it

The initial design spec is here:

- [docs/superpowers/specs/2026-06-14-voice-lab-design.md](docs/superpowers/specs/2026-06-14-voice-lab-design.md)

## Planned Layout

```text
vendor/
  pipecat/
src/
  voice_lab/
    adapters/
    runtime/
    tools/
    tracing/
    benchmarks/
apps/
  ui/
tests/
docs/
```

## Principles

- Keep upstream framework code isolated.
- Keep provider integrations behind small interfaces.
- Treat tracing and benchmarking as first-class features.
- Optimize for local experimentation and easy change over premature production concerns.

## Next Steps

1. Finalize the implementation plan.
2. Pull Pipecat into `vendor/pipecat/`.
3. Scaffold the project-owned Python packages and minimal UI shell.
