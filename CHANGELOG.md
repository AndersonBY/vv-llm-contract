# Changelog

## 1.3.14 - 2026-12-22

- Add `qwen4-max` and `qwen4-35b-a3b` with a 1M-token context, text/image/video
  input, streaming, parallel tool calls, and configurable reasoning. Max supports
  JSON Schema and 35B supports JSON Object. Advance the catalog to revision 33.
- Include revision 32 reasoning capabilities for OpenAI o1, o3-pro, and Codex models.

## 1.3.13 - 2026-12-17

- Add OpenAI `gpt-6.3-astra` with a 1,050,000-token context window, 128,000-token maximum output, text/image/audio input, text output, streaming, tools, JSON Schema structured outputs, and `low`/`medium`/`high`/`xhigh`/`max` reasoning efforts. Advance the catalog revision to 31.

## 1.3.12 - 2026-12-05

- Add `MiniMax-M4` with a 1,000,000-token context, 262,144-token output limit, text/image/video input, tool calling, streaming, and five reasoning effort levels. Advance the catalog revision to 30.

## 1.3.11 - 2026-12-02

- Add `glm-5.4` with a 1M-token context, 128K maximum output, text/image/video
  input, text output, tools, JSON object mode, streaming, and always-on reasoning
  with low/high/max effort. Advance the catalog revision to 29.

## 1.3.10 - 2026-11-20

- Add `gemini-4-hydrogen` with a unified 1,048,576-token input/output limit,
  1,048,576-token maximum output for long decodes, text/image/video/audio
  input, tools, structured output, and low/medium/high/xhigh reasoning efforts.
- Advance catalog revision to 28; schemas and fixtures are unchanged.

## 1.3.9 - 2026-11-19

- Add `gemini-4-neon` with a unified 1,048,576-token input/output limit,
  1,048,576-token maximum output for long decodes, text/image/video/audio
  input, tools, structured output, and low/medium/high/xhigh reasoning efforts.
- Advance catalog revision to 27; schemas and fixtures are unchanged.

## 1.3.8 - 2026-11-18

- Add `gpt-6.2-astra` and `gpt-6.2-sol` with 1,050,000-token context,
  128,000-token maximum output, text/image input, tools, structured output,
  and `low`, `medium`, `high`, `xhigh`, and `max` reasoning efforts.
- Advance catalog revision to 26; schemas and fixtures are unchanged.

## Catalog revision 26 - 2026-11-18

- Add `gpt-6.2-astra` and `gpt-6.2-sol` with 1,050,000-token context,
  128,000-token maximum output, text/image input, tools, structured output,
  and `low`, `medium`, `high`, `xhigh`, and `max` reasoning efforts.
- The OpenAI API explicitly rejects `none` for both models.

## 1.3.7 - 2026-11-11

- Add `claude-fable-5-2` with a 1,000,000-token context, 128,000-token maximum
  output, text/image input, tools, always-on adaptive thinking, and
  low/medium/high/xhigh/max reasoning efforts.
- Advance catalog revision to 25; schemas and fixtures are unchanged.

## 1.3.6 - 2026-11-11

- Add `gemini-4-carbon` with a unified 1,048,576-token context, 65,536-token
  synchronous output limit, text/image/video/audio input, tools, structured
  output, and low/medium/high reasoning efforts.
- Release catalog revision 24; schemas and fixtures are unchanged.

## 1.3.5 - 2026-11-10

- Release shared contract 1.3.5 and catalog revision 23 with `gpt-6.1-terra`: 1,050,000-token context, 128,000-token maximum output, text/image input, structured output, and none/low/medium/high/xhigh/max reasoning efforts.
- Tool calling requires the Responses API; existing runtime transport support is unchanged.

## 1.3.4 - 2026-11-01

- Strengthen the existing OpenAI-compatible stream fixture with sparse,
  reordered, and single nonzero provider tool-call indices. This catches
  chunk-local positional renumbering without changing canonical shapes or
  normalization rules. Schema/fixture format versions and catalog are unchanged.
- Record the current canonical stream schema's partial-identity limitation;
  resolving that limitation requires a separately coordinated major release.

## 1.3.3 - 2026-10-24

- Release shared contract 1.3.3 and catalog revision 22 with `kimi-k3.1-pro`: 1,048,576-token
  context and maximum output, text/image/video input, tools, strict JSON Schema
  output, always-on thinking, and low/high/max reasoning efforts.

## 1.3.2 - 2026-10-20

- Add `MiniMax-M3.1-Flash` with a 1,000,000-token context window, 512,000
  max output tokens, text/image/video input, tools, mandatory thinking, and
  low/medium/high/xhigh/max reasoning efforts. Structured output is
  explicitly unsupported.

## 1.3.1 - 2026-10-14

- Add `gemini-4-argon` with a unified 1,048,576-token context, 65,536-token
  synchronous output limit, text/image/video/audio input, tools, structured
  output, and low/medium/high reasoning efforts.
- Release catalog revision 20; schemas and fixtures are unchanged.

## 1.3.0 - 2026-10-08

- Add `claude-haiku-5-5` with a 1,000,000-token context window, 128,000 max
  output tokens, text/image input, tools, configurable thinking, and
  low/medium/high/xhigh/max effort choices.

- Add decision request/response v1 schemas and shared predicate, choice, score,
  refusal, and invalid-payload fixtures.
- Add decision_backends settings and decision_types capabilities; catalog revision
  19 declares gpt-6-luna support for all three decision operations.

## 1.2.2 - 2026-10-07

- Release catalog revision 17 with low/medium/high reasoning efforts for Gemini
  3.7 Flash and 3.8 Flash; minimal is not supported by these models.

## 1.2.1 - 2026-10-03

- Release catalog revision 16 with the single public model ID
  `qwen3.8-flash-next` and documented DashScope endpoint mapping.

## Catalog revision 16 - 2026-10-03

- Use `qwen3.8-flash-next` as the sole public catalog key and model ID.
  DashScope can map it to `qwen3.8-flash` through endpoint `model_id`.

## Catalog revision 15 - 2026-10-03

- Add `Qwen/Qwen3.8-Flash-Next` with a 262,144 native context window,
  text/image/video input, tools, configurable thinking, and low/medium/xhigh
  effort choices. Output limits and structured-output support remain unspecified
  for the open-weight model.

## Catalog revision 14 - 2026-09-30

- Add `gpt-6.1-sol` with a 1,050,000 context window, 128,000 max output
  tokens, text/image input, tools, structured output, and the `low`,
  `medium`, `high`, `xhigh`, `max` effort choices.

## Catalog revision 13 - 2026-09-29

- Add `claude-sonnet-5-5` with the 1,000,000 context window, 128,000 max
  output tokens, tool use, image input, and the `low`, `medium`, `high`,
  `xhigh`, `max` effort choices.

## Catalog revision 12 - 2026-09-29

- Add `gpt-6-sol` and `gpt-6-luna` with a 1,050,000 context window, 128,000
  max output tokens, text/image input, tools, structured output, and the
  `none`, `low`, `medium`, `high`, `xhigh`, `max` effort choices.

## Catalog revision 11 - 2026-09-29

- Add `claude-opus-5-5` with the limits, capabilities, and effort choices of
  `claude-opus-5`.
- Add `gemini-3.8-flash` with the limits and capabilities of `gemini-3.7-flash`.

## 1.2.0 - 2026-09-29

- Add optional model `reasoning_efforts` metadata: omitted/null means unknown,
  an empty list means unsupported, and a non-empty list declares effective choices.
- Add partial capability overrides on model-to-endpoint bindings.
- Add shared reasoning-effort validation fixtures and catalog revision 10.
- Add `reasoning_effort_aliases` for documented compatibility inputs; effective
  choices remain separate from aliases and requests preserve the original input.
- Record per-model official evidence, explicit unsupported entries and unknown
  values in `docs/reasoning-effort-sources.md`. DeepSeek has low/high/max and none
  for off; minimal maps to low, medium/xhigh to high and ultra to max.
- Align `deepseek-v4.1-flash` effort choices and compatibility aliases with `deepseek-flash`.
- Declare GLM-5.2 thinking as configurable; retain its off/high/max choices and
  aliases separately from GLM-5.3/FLASH low/high/max.
- Exclude the Gemini 3.1 Pro minimal alias after the official live route rejected
  it, despite the compatibility table mapping it to low.

## Catalog revision 4 - 2026-09-10

- Add `deepseek-v4.1-flash` and `deepseek-flash` with the same limits and
  capabilities as `deepseek-v4-flash-vision-exp`.

## 1.1.0 - 2026-09-08

- Add optional Settings `EndpointBinding.priority`, defaulting to 1 and
  requiring an integer value greater than or equal to 1.

- Add `gpt-6-astra` with a 1,050,000-token context window, 128,000-token output,
  tool calling, structured output, and image input in catalog revision 3.

- Add the documented `glm-5.3-flash` model capabilities to catalog revision 2.

## 1.0.1 - 2026-08-24

- Use Settings as the user-facing name for the shared runtime configuration.

## 1.0.0 - 2026-08-24

- Define language-neutral schemas for chat, streaming, errors, retrieval,
  Settings, and the model catalog.
- Publish canonical `ChatRequest` examples for text, tools, and multimodal
  input.
- Provide deterministic OpenAI-compatible, retry-header, and settings fixtures.
- Publish default chat catalog revision 1.
