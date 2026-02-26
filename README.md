# Config Utilities

A lightweight configuration validation and storage helper for Node.js projects.

This package provides a simple in-memory configuration store with schema-based validation and helper utilities for robust runtime configuration management.

> **Source:** Implementation lives in `configManager.ts`.

## Installation

```bash
npm install config-utils
```

## Usage

```ts
import {
  registerSchema,
  setConfig,
  getConfig,
  deleteConfig,
  validateConfig,
  getAllConfig,
  resetAll,
  getSchemas,
  ConfigSchema,
  ValidationResult,
} from "config-utils";

// Define a schema for your configuration
const schema: ConfigSchema = {
  key: "PORT",
  type: "number",
  required: true,
  defaultValue: 3000,
};
registerSchema(schema);

// Set and retrieve configuration values
setConfig("PORT", 8080);
const port = getConfig("PORT");

// Validate config before starting your app
const result: ValidationResult = validateConfig();
if (!result.valid) {
  console.error("Configuration errors:", result.errors);
  process.exit(1);
}

// Enumerate all stored values
console.log(getAllConfig());

// Remove a config value
deleteConfig("PORT");

// Reset everything (schemas + values)
resetAll();
```

## API Reference

### `registerSchema(schema: ConfigSchema): void`

Register a schema describing the expected type, requiredness, and optional default value for a config key.

### `setConfig(key: string, value: string | number | boolean): void`

Store a configuration value. Will throw a `TypeError` if the value does not match the schema type.

### `getConfig(key: string): string | number | boolean | undefined`

Retrieve a stored config value. If a value has not been set, the schema's `defaultValue` is returned (if provided).

### `deleteConfig(key: string): boolean`

Remove a configuration entry from the store. Returns `true` if the key existed.

### `getAllConfig(): Record<string, string | number | boolean>`

Return all currently set configuration entries as a plain object.

### `validateConfig(): ValidationResult`

Validate all registered schemas against the current config store. Returns an object with `valid` and an array of `errors`.

### `resetAll(): void`

Clear all registered schemas and stored values. Useful for test isolation.

### `getSchemas(): ConfigSchema[]`

Return a copy of all registered schemas.

## Types

### `ConfigSchema`

Defines the metadata for a configuration key.

- `key`: Config key name.
- `type`: Expected type: `string`, `number`, or `boolean`.
- `required`: Whether the key is required.
- `defaultValue?`: Optional default value returned by `getConfig` when not set.

### `ValidationResult`

Returned by `validateConfig`.

- `valid`: `true` if all required keys are present and types match.
- `errors`: List of human-readable validation issues.
