The Character payload contains the canonical character data. It is stored under `payload` when `kind: "character"`.

## Fields

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `id` | string | Yes | Unique identifier (UUID recommended). |
| `name` | string | Yes | Display name. |
| `description` | string | Strict only | Short summary of the character. |
| `definitions` | string | No | LLM‑facing explanation. |
| `tags` | string[] | No | Search / grouping labels. |
| `avatar` | string \| null | No | Base64 data URI or https URL. |
| `chatBackground` | string \| null | No | Base64 data URI or https URL. |
| `rules` | string[] | Strict only | Behavior rules. |
| `scenes` | Scene[] | Strict only | Scenario seeds or intro. |
| `defaultSceneId` | string \| null | No | Default scene ID. |
| `defaultModelId` | string \| null | No | Default model selection. |
| `systemPrompt` | string \| null | No | Prompt text, or `_ID:<id>` for template reference. |
| `voiceConfig` | object \| null | No | TTS settings (see below). |
| `voiceAutoplay` | boolean | No | Auto‑play voice. |
| `createdAt` | number | Strict only | Timestamp (unix seconds recommended). |
| `updatedAt` | number | Strict only | Timestamp (unix seconds recommended). |

## Scene

Each `scenes[]` item:

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `id` | string | Yes | Scene ID. |
| `content` | string | Yes | Main content. |
| `direction` | string | No | Scene direction. |
| `createdAt` | number | No | Timestamp. |
| `variants` | MessageVariant[] | No | Alternative content. |
| `selectedVariantId` | string \| null | No | Active variant. |

### MessageVariant

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `id` | string | Yes | Variant ID. |
| `content` | string | Yes | Variant content. |
| `createdAt` | number | Yes | Timestamp. |

Additional fields are allowed and ignored by validation.

## VoiceConfig

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `source` | string | Yes | Voice source. |
| `providerId` | string | Yes | Provider name or ID. |
| `voiceId` | string | Yes | Voice identifier. |

## Example payload

```json
{
  "id": "4c5d8e2a-7a7f-4cda-9f68-6a2b6f4f4f2f",
  "name": "Aster Vale",
  "description": "A methodical archivist who values evidence over rumor.",
  "definitions": "Aster Vale speaks in concise, evidence‑based statements.",
  "tags": ["archivist", "methodical", "evidence-based"],
  "avatar": "https://cdn.example.com/avatars/aster-vale.png",
  "chatBackground": "https://cdn.example.com/backgrounds/aster-lab.jpg",
  "rules": ["Stay in character as Aster.", "Ask one clarifying question when unsure."],
  "scenes": [
    {
      "id": "c1f4542d-0b6f-4b4e-bf1a-7a9f35c0b3b9",
      "content": "You step into the Archive of Echoes.",
      "direction": "Introduce the archive rules.",
      "createdAt": 1715100000,
      "variants": [
        {
          "id": "4be8a3d8-2b2a-4fc8-a1d8-5a44dfc9e57e",
          "content": "You step into the Archive of Echoes, where every whisper is recorded.",
          "createdAt": 1715100001
        }
      ],
      "selectedVariantId": "4be8a3d8-2b2a-4fc8-a1d8-5a44dfc9e57e"
    }
  ],
  "defaultSceneId": "c1f4542d-0b6f-4b4e-bf1a-7a9f35c0b3b9",
  "defaultModelId": null,
  "systemPrompt": "You are Aster Vale, a methodical archivist who prioritizes primary sources.",
  "voiceConfig": { "source": "provider", "providerId": "openai", "voiceId": "nova" },
  "voiceAutoplay": false,
  "createdAt": 1715100000,
  "updatedAt": 1715100300
}
```