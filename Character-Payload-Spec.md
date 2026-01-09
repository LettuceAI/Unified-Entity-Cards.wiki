The Character payload contains the canonical character data. It is stored under `payload` when `kind: "character"`.

## Fields

- `id` (string, required)  
  Unique identifier (UUID recommended).

- `name` (string, required)  
  Display name.

- `description` (string, optional; required in strict validation)  
  Short summary of the character.

- `definitions` (string, optional)  
  LLM-facing explanation of persona and behavior.

- `tags` (string[], optional)  
  Short labels for search/grouping.

- `avatar` (string | null, optional)  
  Base64 data URI or https URL.

- `chatBackground` (string | null, optional)  
  Base64 data URI or https URL.

- `rules` (string[], optional; required in strict validation)  
  Behavior rules and constraints.

- `scenes` (Scene[], optional; required in strict validation)  
  Scenario seeds, intros, or starting context.

- `defaultSceneId` (string | null, optional)  
  Scene to use by default.

- `defaultModelId` (string | null, optional)  
  Default model selection.

- `systemPrompt` (string | null, optional)  
  System prompt text, or `_ID:<id>` to reference a template.

- `voiceConfig` (object | null, optional)  
  Voice setup for TTS (see below).

- `voiceAutoplay` (boolean, optional)  
  Whether to auto-play voice.

- `createdAt` (number, optional; required in strict validation)  
  Timestamp (unix seconds recommended).

- `updatedAt` (number, optional; required in strict validation)  
  Timestamp (unix seconds recommended).

## Scene

Each `scenes[]` item:

- `id` (string, required)
- `content` (string, required)
- `direction` (string, optional)
- `createdAt` (number, optional)
- `variants` (MessageVariant[], optional)
- `selectedVariantId` (string | null, optional)

### MessageVariant

- `id` (string, required)
- `content` (string, required)
- `createdAt` (number, required)  
Additional fields are allowed and ignored by validation.

## VoiceConfig

- `source` (string, required)
- `providerId` (string, required)
- `voiceId` (string, required)