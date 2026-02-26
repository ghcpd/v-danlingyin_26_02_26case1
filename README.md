# Config Utilities

Shared configuration management helpers for backend services.

## Getting Started

```bash
npm install config-utils
```

## API Reference

### Interfaces

#### ConfigSchema

Defines the structure and constraints for a configuration key.

**Properties:**
- `key` (string): The configuration key identifier
- `type` ("string" | "number" | "boolean"): The expected data type
- `required` (boolean): Whether this configuration is mandatory
- `defaultValue` (optional): Default value if not explicitly set

**Example:**
```typescript
const apiKeySchema: ConfigSchema = {
  key: "API_KEY",
  type: "string",
  required: true
};
```

#### ValidationResult

Result of configuration validation with success status and any errors.

**Properties:**
- `valid` (boolean): Whether the configuration passed validation
- `errors` (string[]): Array of error messages (empty if valid)

**Example:**
```typescript
const result: ValidationResult = {
  valid: true,
  errors: []
};
```

### Functions

#### registerSchema(schema: ConfigSchema): void

Register a schema that describes a configuration key's type and constraints. If a schema with the same key already exists, it will be replaced.

**Parameters:**
- `schema`: The ConfigSchema to register

**Example:**
```typescript
registerSchema({
  key: "DEBUG_MODE",
  type: "boolean",
  required: false,
  defaultValue: false
});
```

#### setConfig(key: string, value: ConfigValue): void

Set a configuration value. Throws a TypeError if the value type does not match the registered schema.

**Parameters:**
- `key`: The configuration key
- `value`: The value to set (string, number, or boolean)

**Throws:** TypeError if type mismatch with schema

**Example:**
```typescript
setConfig("DEBUG_MODE", true);
setConfig("PORT", 3000);
setConfig("APP_NAME", "MyApp");
```

#### getConfig(key: string): ConfigValue | undefined

Retrieve a configuration value. Returns the default from schema if the key is not explicitly set.

**Parameters:**
- `key`: The configuration key to retrieve

**Returns:** The configuration value, default value from schema, or undefined

**Example:**
```typescript
const port = getConfig("PORT");
const debugMode = getConfig("DEBUG_MODE") ?? false;
```

#### deleteConfig(key: string): boolean

Remove a configuration value by key.

**Parameters:**
- `key`: The configuration key to delete

**Returns:** true if the key existed and was deleted, false otherwise

**Example:**
```typescript
const wasDeleted = deleteConfig("TEMPORARY_KEY");
if (wasDeleted) {
  console.log("Configuration removed");
}
```

#### getAllConfig(): Record<string, ConfigValue>

Return all currently set configuration entries as a plain object.

**Returns:** Object with all active configurations (does not include defaults)

**Example:**
```typescript
const allConfigs = getAllConfig();
console.log(allConfigs);
// Output: { DEBUG_MODE: true, PORT: 3000 }
```

#### validateConfig(): ValidationResult

Validate the current configuration against all registered schemas. Checks that all required fields are present and all values match their expected types.

**Returns:** ValidationResult with validity status and any errors

**Example:**
```typescript
const result = validateConfig();
if (!result.valid) {
  console.error("Configuration errors:", result.errors);
}
```

#### resetAll(): void

Clear all configuration values and registered schemas. Useful for testing or resetting the system to a clean state.

**Example:**
```typescript
// Clean up after tests
resetAll();
```

#### getSchemas(): ConfigSchema[]

Return the list of all registered schemas.

**Returns:** Array of ConfigSchema objects

**Example:**
```typescript
const allSchemas = getSchemas();
console.log(`${allSchemas.length} schemas registered`);
```

## Usage Example

```typescript
import {
  registerSchema,
  setConfig,
  getConfig,
  validateConfig,
  ConfigSchema
} from "configManager.ts";

// Define schemas
registerSchema({
  key: "DATABASE_URL",
  type: "string",
  required: true
});

registerSchema({
  key: "LOG_LEVEL",
  type: "string",
  required: false,
  defaultValue: "info"
});

registerSchema({
  key: "MAX_CONNECTIONS",
  type: "number",
  required: true
});

// Set configuration values
setConfig("DATABASE_URL", "postgresql://localhost/mydb");
setConfig("MAX_CONNECTIONS", 10);

// Validate configuration
const result = validateConfig();
if (!result.valid) {
  console.error("Config errors:", result.errors);
  process.exit(1);
}

// Retrieve values
const dbUrl = getConfig("DATABASE_URL");
const logLevel = getConfig("LOG_LEVEL");
```

## Features

- **Type Safety**: Enforces type constraints via registered schemas
- **Default Values**: Supports optional defaults for configuration keys
- **Required Fields**: Ensures mandatory configurations are present
- **Validation**: Built-in validation against all registered schemas
- **Simple API**: Easy-to-use functions for common configuration operations

## Source Code

All functionality is defined in [configManager.ts](configManager.ts).
