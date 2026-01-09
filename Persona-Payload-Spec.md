The Persona payload contains a smaller identity profile. It is stored under `payload` when `kind: "persona"`.

## Fields

- `id` (string, required)  
  Unique identifier (UUID recommended).

- `title` (string, required)  
  Persona title (display name).

- `description` (string, optional; required in strict validation)  
  Summary of the persona.

- `avatar` (string | null, optional)  
  Base64 data URI or https URL.

- `isDefault` (boolean, optional)  
  Marks default persona.

- `createdAt` (number, optional; required in strict validation)  
  Timestamp (unix seconds recommended).

- `updatedAt` (number, optional; required in strict validation)  
  Timestamp (unix seconds recommended).