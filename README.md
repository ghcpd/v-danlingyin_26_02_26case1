# Config Utilities

Shared configuration management helpers for backend services. This small library provides an in-memory configuration store with schema support, making it easy to register typed settings, validate them, and retrieve values safely.

> **Source:** implementation lives in `configManager.ts` within this repository.

## Installation

```bash
npm install config-utils
```

## Overview

The module exports two interfaces plus a suite of functions for managing configuration values along with associated schemas.

### Interfaces

- **`ConfigSchema`**
  ```ts
  export interface ConfigSchema {
    key: string;
    type: "string" | "number" | "boolean";
    required: boolean;
    defaultValue?: string | number | boolean;
  }
  ```
  Describes the expected type of a configuration entry, whether it is required, and an optional default to be returned when a value has not been set.

- **`ValidationResult`**
  ```ts
  export interface ValidationResult {
    valid: boolean;
    errors: string[];
  }
  ```
  Returned by `validateConfig()` to indicate if all registered schemas are satisfied by the current store and to surface any problems.

### Public API

- **`registerSchema(schema: ConfigSchema): void`**
  Register a new schema or update an existing one for the given key. Schemas are used during `setConfig` and `validateConfig`.

- **`setConfig(key: string, value: string | number | boolean): void`**
  Store a configuration value. If a schema exists for the key, the type of `value` is checked and a `TypeError` is thrown on mismatch.

- **`getConfig(key: string): string | number | boolean | undefined`**
  Retrieve a value from the store. If the key is unset but a schema specifies a `defaultValue`, that default is returned instead.

- **`deleteConfig(key: string): boolean`**
  Remove a configuration entry. Returns `true` if the key existed and was deleted, otherwise `false`.

- **`getAllConfig(): Record<string, string | number | boolean>`**
  Return a plain object containing all currently set entries.

- **`validateConfig(): ValidationResult`**
  Examine each registered schema and ensure required keys are present and all values match their declared types. Useful for sanity checks before using configuration.

- **`resetAll(): void`**
  Clear the internal store and remove all registered schemas. Helpful during testing or when reinitializing state.

- **`getSchemas(): ConfigSchema[]`**
  Return a shallow copy of the list of registered schemas.

## Usage Example

```ts
import {
  registerSchema,
  setConfig,
  getConfig,
  validateConfig,
  ConfigSchema,
  ValidationResult,
} from "config-utils"; // or from "./configManager" when using the source file

// define expected configuration
registerSchema({ key: "port", type: "number", required: true });
registerSchema({ key: "debug", type: "boolean", required: false, defaultValue: false });

// set values (will be type-checked)
setConfig("port", 8080);
setConfig("debug", true);

// retrieve values
const port = getConfig("port"); // 8080
const debug = getConfig("debug"); // true

// validate everything
const result: ValidationResult = validateConfig();
if (!result.valid) {
  console.error("Configuration errors:", result.errors);
}
```

## Additional Notes

- The implementation is entirely in-memory; nothing is persisted to disk.
- Schemas are optional but provide helpful runtime checks and defaults.
- See `configManager.ts` for the full source.

