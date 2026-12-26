# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.0.19] - 2026-12-26

### Changed

- Require Pi `>=1.12.0 <1.13.0`.

## [0.0.18] - 2026-12-22

### Changed

- Require Pi `>=1.11.0 <1.12.0`.

## [0.0.17] - 2026-12-12

### Changed

- Require Pi `>=1.10.0 <1.11.0`.

## [0.0.16] - 2026-12-11

### Changed

- Require Pi `>=1.9.1 <1.10.0`.

## [0.0.15] - 2026-12-10

### Changed

- Require Pi `>=1.9.0 <1.10.0`.

## [0.0.14] - 2026-12-05

### Changed

- Select models by Pi API instead of provider name. Any provider whose model uses
  `anthropic-messages`, `openai-responses`, or `openai-codex-responses` and accepts system
  messages mid-conversation now gets the instructions and `compact`. This covers Pi's `openai`
  provider with an OpenAI API key, through Pi's adapter or `pi-openai-codex-compat` 0.0.41, and a
  `models.json` provider beside `anthropic`, such as a second Anthropic provider with its own API
  key, through Pi's adapter or `pi-anthropic-compat`.

## [0.0.13] - 2026-12-05

### Changed

- Require Pi `>=1.8.0 <1.9.0`.

## [0.0.12] - 2026-11-28

### Changed

- Require Pi `>=1.7.0 <1.8.0`.

## [0.0.11] - 2026-11-27

### Changed

- Require Pi `>=1.6.1 <1.7.0`.

## [0.0.10] - 2026-11-20

### Changed

- Require Pi `>=1.6.0 <1.7.0`.

## [0.0.9] - 2026-11-11

### Changed

- Require Pi `>=1.5.2 <1.6.0`.

## [0.0.8] - 2026-11-10

### Changed

- Require Pi `>=1.5.1 <1.6.0`.

## [0.0.7] - 2026-11-04

### Changed

- Require Pi `>=1.5.0 <1.6.0`.

## [0.0.6] - 2026-10-22

### Added

- The notice for a cancelled compaction now states why when the cancelling extension publishes a
  reason on the shared `pi.events` channel `compaction:cancelled`, instead of Pi's generic
  "Compaction cancelled". pi-anthropic-compat 0.0.16 and later publish their reasons.

## [0.0.5] - 2026-10-22

### Changed

- Require Pi `>=1.4.0 <1.5.0`.

## [0.0.4] - 2026-10-21

### Changed

- Declare the `compact` tool only once usage reaches `compactAt`, with the `[Compaction required]`
  instruction, and withdraw it after every compaction. Models no longer see the tool or its
  guidance before the threshold, so they no longer compact on their own. The model can no longer
  compact at the user's request before the threshold. The tool has no system prompt guidelines;
  the instruction, the tool description, and the cancellation notice carry its guidance.
  Anthropic receives the tool inside the conversation, so the cached prefix stays valid. With
  `pi-openai-codex-compat`, adding the tool costs one prompt-cache miss.

### Removed

- Remove the `[Compaction preparation]` instruction and the `prepareAt` setting. At `compactAt`,
  the model gets only the self-contained `[Compaction required]` instruction, which asks it to
  record the state in a Markdown state file and then call `compact`. The default is now
  `{ "compactAt": "80%" }`. Settings files that still set `prepareAt` stay valid; the field is
  ignored. Resumed sessions skip preparation instructions recorded by earlier versions.

## [0.0.3] - 2026-10-17

### Changed

- Require Pi `>=1.3.0 <1.4.0`.
- The interactive TUI shows each recorded compaction instruction in the transcript as a box with
  its stage and token count, instead of a passing status line. Expanding tool output shows the
  exact instruction text. The box stays out of model context, and it reappears when a session is
  resumed. RPC clients still get a notice.

## [0.0.2] - 2026-10-15

### Changed

- Require Pi `>=1.2.0 <1.3.0`.

## [0.0.1] - 2026-10-15

### Added

- Monitor context usage before every model request and add a compaction preparation instruction,
  then a compaction instruction, as request-local system messages when per-model thresholds are
  reached. Each instruction stays at its position in later requests, even when several messages
  share a timestamp. Only `anthropic` and `openai-codex` models that accept mid-conversation
  system messages are instructed: Anthropic receives them as system messages and OpenAI Codex as
  developer messages. Codex models also require a loaded `pi-openai-codex-compat` to be 0.0.23 or
  later. The preparation instruction tells the model to
  keep working and record the work's state in a Markdown state file outside project documentation
  and Git. The compaction instruction tells it to update that file now and call `compact`. When
  usage passes both thresholds at once, a self-contained compaction instruction covers both steps.
  A model that cannot write files puts the state in its continuation message.
- Add the `compact` tool. The model calls it alone with a required continuation message, which
  gives the Markdown state file's absolute path and the exact next step, and optional summarizer
  instructions. The continuation tells the model to read the state file before acting. After a
  failed or cancelled compaction, the tool guidelines tell the model to check the reason before
  retrying. The extension compacts after the turn ends, then delivers the message and resumes the
  agent. Queued messages never cancel the request: messages queued before the run ends reach the
  model before compaction, and user input that arrives later waits until compaction finishes.
  After compaction, the continuation comes first and every other message follows it as a
  separate message. An aborted run or a failed compaction cancels the request with a notice, and
  held input follows the notice. The extension adds no command.
  The tool is declared only to supported models that the settings enable.
- Read token or percentage thresholds from `~/.pi/agent/pi-compact-assistant.json`, with exact
  `provider/modelId` entries and a default for other models. `prepareAt` is optional; without
  it, only the self-contained compaction instruction is posted.
