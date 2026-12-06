# drive-voice-agent

A personal toy project: an in-vehicle voice assistant on Android Automotive OS (AAOS), built to learn how a car voice pipeline fits together and how to measure its quality.

```
Wake word -> ASR/STT -> LLM agent (intent + tool call) -> Navigation / Vehicle control -> TTS
```

## Goals

1. Run end to end on the AAOS emulator: "Navigate to the nearest gas station", "Set the temperature to 22 degrees", "Turn on seat heating".
2. Measure every turn and make quality visible, not just "it works on my machine".
3. Keep the pipeline swappable: each stage (wake word, STT, agent, TTS) sits behind an interface so engines can be compared.

## Quality metrics

| Metric | Definition |
|---|---|
| Wake-up success rate | wake word detected / wake word spoken |
| ASR accuracy | 1 - WER (word error rate) on the utterance set |
| Intent accuracy | correct intent and slots / total utterances |
| Task success rate | tool call executed with correct result / total utterances |
| False reject / false accept | missed commands, wrong actions on non-commands |
| Latency | end of speech -> first TTS audio (p50, p90) |

## Repository layout

```
app/          AAOS app (Kotlin): voice pipeline, CarPropertyManager vehicle control, navigation intents
eval/         Utterance sets (no recorded voice is committed) and the evaluation runner
dashboard/    Static HTML dashboard built from eval results
docs/         Requirements, dependency map, risk log, release gates
scripts/      Helper scripts (emulator setup, pre-commit checks)
```

## Roadmap

- [ ] M1: AAOS emulator project, push-to-talk -> STT -> rule-based intent -> HVAC property change
- [ ] M2: LLM agent with tool calling (navigation, HVAC, seat, media)
- [ ] M3: Wake word and TTS, end-to-end latency logging
- [ ] M4: Evaluation runner over the utterance set, noise conditions (cabin, highway, rain)
- [ ] M5: Dashboard and release gate (thresholds that block a release)

## Security

- API keys live in `.env` / `local.properties`, both git-ignored. See `.env.example`.
- Recorded audio and eval outputs are git-ignored.
- `scripts/pre-commit` blocks commits that contain keys or personal data patterns. Install with `ln -s ../../scripts/pre-commit .git/hooks/pre-commit`.

## License

MIT
