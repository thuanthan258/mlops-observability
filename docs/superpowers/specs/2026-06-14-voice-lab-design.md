# Voice Lab Design

Date: 2026-06-14
Status: Draft approved for bootstrap

## Goal

Create a simple Python repository for local voice-agent experiments that is easy to modify over time. The repo should let us:

- start quickly from an existing framework instead of building the runtime from scratch
- keep provider choices replaceable across STT, LLM, TTS, hybrid, and speech-to-speech paths
- plug in tool calling, tracing, and benchmarking without tangling those concerns into framework code
- support a minimal UI for local microphone and speaker experiments

## Decision

Use `Pipecat` as the upstream runtime foundation, but keep this repository as a thin wrapper around it rather than forking the framework directly.

Pipecat will be isolated under `vendor/pipecat/` and treated as upstream machinery. All product-specific architecture will live in this repository's own code.

## Alternatives Considered

### 1. Thin wrapper around Pipecat

Recommended.

Pros:

- preserves a clean boundary between upstream framework code and our app code
- keeps future upgrades from upstream feasible
- makes it easier to replace Pipecat later if needed
- lets us design our own interfaces for providers, tools, tracing, and benchmarks from day one

Cons:

- requires a small amount of upfront repo structure work

### 2. Fork Pipecat directly

Pros:

- fastest path to a running environment

Cons:

- mixes framework concerns with app concerns
- makes upgrades and architectural ownership less clear
- increases the chance that experiments turn into invasive framework edits

### 3. Copy a single Pipecat example into a fresh repo

Pros:

- very clean app-level repository

Cons:

- loses useful upstream examples and framework context
- makes future syncing with upstream harder

## Repository Shape

Initial repository layout:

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
  superpowers/
    specs/
```

## Component Boundaries

### `vendor/pipecat/`

Contains the upstream Pipecat codebase. We do not build product features directly inside this directory unless we intentionally decide to patch upstream.

### `src/voice_lab/adapters/`

Owns provider abstraction layers. Planned interfaces include:

- `SttAdapter`
- `LlmAdapter`
- `TtsAdapter`
- `SpeechToSpeechAdapter`

These adapters hide vendor-specific setup from the rest of the app.

### `src/voice_lab/runtime/`

Owns orchestration that binds the chosen pipeline together for a local experiment. This layer decides whether a run uses cascaded `STT -> LLM -> TTS`, hybrid routing, or direct speech-to-speech.

### `src/voice_lab/tools/`

Owns tool registration and tool execution boundaries. Tool-calling integration should be easy to extend without editing the pipeline core.

### `src/voice_lab/tracing/`

Owns tracing and observability sinks. This allows plugging in OpenTelemetry, Langfuse, Helicone, or custom trace exporters later without coupling them to one model provider.

### `src/voice_lab/benchmarks/`

Owns offline and scripted evaluation. Benchmarking is a first-class concern, not an afterthought. This package should eventually cover:

- latency measurements
- transcript quality checks
- tool-call correctness
- interruption and turn-taking scenarios
- comparative runs across provider combinations

### `apps/ui/`

Contains the minimal local UI for microphone input, playback, and transcript visibility. The UI should stay intentionally small and delegate behavior to `src/voice_lab/`.

## Data Flow

The initial local experiment flow will be:

1. UI or local session captures microphone input
2. runtime selects the configured conversation mode
3. Pipecat executes the media and model pipeline
4. adapters normalize provider interaction
5. tools execute through the tool registry when invoked
6. tracing captures events, timings, and errors
7. benchmark hooks can persist transcripts and timing artifacts for later analysis
8. audio and transcript output return to the UI

## Upstream Integration Strategy

For the first bootstrap, Pipecat should be brought in as vendored upstream code under `vendor/pipecat/`, keeping clone and local iteration simple.

If upstream syncing becomes important, we can later convert this to a subtree workflow. We are intentionally not starting with a submodule because it adds friction for local experimentation and onboarding.

## Error Handling

The bootstrap should keep failure modes easy to inspect:

- provider configuration errors should fail early with clear messages
- adapter boundaries should normalize common upstream exceptions
- tracing should capture pipeline failures with enough metadata to debug experiments
- benchmark runs should record failed cases rather than silently dropping them

## Testing Strategy

Testing should be split by purpose:

- unit tests for adapter selection, tool registration, and runtime config logic
- integration tests for one local happy-path pipeline
- benchmark fixtures for repeatable comparison runs

We should avoid tests that depend on live vendor APIs unless explicitly marked and isolated.

## Non-Goals For Bootstrap

The first bootstrap does not need to include:

- telephony
- production deployment
- multi-agent orchestration
- a polished product UI
- every provider integration at once

## Bootstrap Outcome

A successful first phase means:

- this repo contains a clean project-owned architecture
- Pipecat is present as upstream runtime code under `vendor/pipecat/`
- there is a minimal local UI entrypoint
- the codebase already has clear extension points for providers, tools, tracing, and benchmarks

## Open Decision Resolved

For bootstrapping, we will use a vendor-leaning starter repo and favor local experimentation over production infrastructure. Python is the primary language. The initial UI is minimal by design.
