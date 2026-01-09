The Persona payload contains a smaller identity profile. It is stored under `payload` when `kind: "persona"`.

## Fields

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `id` | string | Yes | Unique identifier (UUID recommended). |
| `title` | string | Yes | Persona title. |
| `description` | string | Strict only | Summary of the persona. |
| `avatar` | string \| null | No | Base64 data URI or https URL. |
| `isDefault` | boolean | No | Marks default persona. |
| `createdAt` | number | Strict only | Timestamp (unix seconds recommended). |
| `updatedAt` | number | Strict only | Timestamp (unix seconds recommended). |

## Example payload

```json
{
  "id": "7b3c1a6f-9c2a-4b0e-8ad3-2e8f4d2c9a61",
  "title": "Pragmatic Analyst",
  "description": "Direct, grounded, and practical. Focuses on tradeoffs.",
  "avatar": "https://cdn.example.com/avatars/personas/pragmatic-analyst.png",
  "isDefault": false,
  "createdAt": 1715200000,
  "updatedAt": 1715200500
}