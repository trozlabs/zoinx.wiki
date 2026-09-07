# Overview

This document describes the **DSL (domain-specific language)** used to configure `testConfig` objects for Zoinx Testing. It is a companion to [Zoinx-Testing.md](./Zoinx-Testing.md), which covers TestHarness, scenario tests, and how to run them.

---

## 1. testConfig object structure

`testConfig` is a plain object keyed by **method name**. Each value describes the **input** parameters and **output** (return value) for that method.

```javascript
static testConfig = {
    'methodName': {
        input: [ /* parameter config strings, one per argument, in order */ ],
        output: [ /* return config strings, usually one element */ ]
    }
}
```

- **`input`**: Array of config strings, one per parameter, in the same order as the method signature.
- **`output`**: Array of config strings for the return value (typically a single element). Uses the same string syntax as input; output can also use the `expectedOut` option.

Only methods listed in `testConfig` are instrumented by TestHarness.

---

## 2. Config string format (grammar)

Each entry in `input` or `output` is a **config string** with this structure:

```
paramName[*][?] => < type [subType] [ , option=: value ] >
```

| Part | Required | Description |
|------|----------|-------------|
| **paramName** | Yes | Parameter or return name (e.g. `id`, `result`). |
| **`*`** | No | If present, marks the value for masking in logs (input or output). |
| **`?`** | No | If present, the parameter is **optional**. |
| **`=>`** | Yes | Literal separator between name and type/details. |
| **`< ... >`** | Yes | Type and options must be enclosed in angle brackets. |
| **type** | Yes | One of the supported types (see below). |
| **subType** | No | For `object`, an optional subtype in angle brackets, e.g. `<IncomingMessage>`. |
| **option=:value** | No | Comma-separated options (e.g. `expectedOut=:["..."]`, `required=:[...]`). |

**Rules:**

- The segment before `=>` must not contain `=` (so options belong after `=>`, inside `<>`).
- If no details are given after `=>`, the parser treats the parameter as type `string` by default.
- Details inside `<>` must start with a recognized **type**; optional modifiers follow (space or comma separated).

---

## 3. Types

Types are defined in Zoinx `TypeDefinitions` and are validated at runtime.

### Primitives

| Type | Description |
|------|-------------|
| `string` | String |
| `number` | Number |
| `bigint` | BigInt |
| `boolean` | Boolean |
| `symbol` | Symbol |
| `undefined` | undefined |
| `null` | null |

### Object / built-in types

| Type | Description |
|------|-------------|
| `object` | Plain object; optional **subType** in angle brackets, e.g. `object<IncomingMessage>`. |
| `array` | Array |
| `function` | Function |
| `date` | Date |
| `event` | Event |

### Other (option modifiers)

| Type | Description |
|------|-------------|
| `regexp` | Used when `acceptedValues` or `rejectedValues` is given as a regex (e.g. `/pattern/gi`). |
| `dynaFunc` | Used when a dynamic function path is used (e.g. in `required`). |

---

## 4. Options inside `<>`

Options are written as **`optionName=:value`**. The value is either a JSON-like **array** `[...]` or **object** `{...}`. Multiple options are separated by commas.

### 4.1 `expectedOut=:[ ... ]` (output only)

Defines the expected return value. Used for validation and for generating test records.

- **Value**: Array with one string element. The string can contain **placeholders** that reference input parameter names: **`${paramName}`**.
- At runtime, placeholders are replaced by the actual argument values for that call; the result is evaluated and compared to the actual return value.

**Example:**

```text
result=><number, expectedOut=:["${numb1} + ${numb2}"]>
```

So for a function `add(numb1, numb2)` returning a number, the expected value is the expression `numb1 + numb2` evaluated with the passed arguments.

**Example (single literal):**

```text
result=><string, expectedOut=:["hello"]>
```

---

### 4.2 `required=:[ ... ]` (input only, for objects)

Declares required **nested properties** (and their types) for an object parameter. The value must be a **JSON array of objects**. Each object has **one key** (property path) and **one value** (type or type with modifiers).

**Format:**

```text
required=:[{"path.to.prop": "type"}, {"other.prop": "object"}]
```

- **Property path**: Dot-separated path into the object (e.g. `client.server`, `params`, `body`).
- **Type value**: A type string, or type plus one of:
  - **`*=`** prefix: mask this property in logs (e.g. `*=string`).
  - **`type[val1|val2]`**: allowed literal values for that property.
  - **`type(/path/to/module.functionName)`**: validated by a dynamic function.
  - **`type/regex/flags`**: value must match the regex.

**Example (from DataCrisper picklists controller):**

```text
req=><object<IncomingMessage> required=:[{"client.server": "object"}, {"params": "object"}]>
```

So `req` must be an object (subtype `IncomingMessage`) with required properties `client.server` (object) and `params` (object).

**Example with masking:**

```text
req=><object required=:[{"secret*=string"}]>
```

---

### 4.3 `acceptedValues=:[ ... ]` (input only)

List of values that are **allowed** for this parameter. The value is a **JSON array**. Elements are parsed according to the parameter type (number, string, regex, etc.). For a single regex, use `/pattern/flags`; for a dynamic function, use `(path/to/module.functionName)`.

- If **both** `acceptedValues` and `rejectedValues` are present, the parser may normalize to one or the other; in practice use one per parameter.
- For objects/arrays, array elements are typically JSON.

**Example:**

```text
status=><string, acceptedValues=:["active","inactive","pending"]>
```

---

### 4.4 `rejectedValues=:[ ... ]` (input only)

List of values that are **disallowed**. Same array format as `acceptedValues`. Validation fails if the actual argument is in this list (or matches a regex/function in the list).

**Example:**

```text
role=><string, rejectedValues=:["superadmin"]>
```

---

### 4.5 Masking: `*` on param name vs `*=` in `required`

- **`*` on the parameter name** (e.g. `password*=><string>`): the **entire** parameter value is masked in logs (for strings, typically replaced with `*` characters).
- **`*=` in `required`** (e.g. `{"secret*=string"}`): only that **nested property** is marked for masking when logging or storing test data.

---

## 5. Minimal and default behavior

- **No `=>` or nothing after `=>`**: Parser treats the parameter as type **string**.
- **Empty `input` or `output`**: The framework uses a single config `<=><undefined>` for that slot.
- **Optional parameter (`?`)**: If the argument is `undefined` or `null`, the parameter is considered valid even if type would otherwise fail.

---

## 6. Examples (summary)

| Config string | Meaning |
|---------------|--------|
| `'id=><string>'` | Required param `id`, type string. |
| `'options?=><object>'` | Optional param `options`, type object. |
| `'result=><boolean>'` | Return value must be boolean. |
| `'value?=><string>'`, `'defaultReturn?=><boolean>'` | Two params: optional string, optional boolean. |
| `'result=><number, expectedOut=:["${a} + ${b}"]>'` | Return type number; expected value is expression `a + b` using input params. |
| `'req=><object<IncomingMessage> required=:[{"params": "object"}]>'` | Object param with required nested property `params` of type object. |
| `'password*=><string>'` | Required string param; value masked in logs. |

---

## 7. Verifying a config string

Use the TestRunner command **verifyTestConfig** (alias **vtc**) to parse and validate a single config string:

```bash
node ./bin/TestRunner.js 'vtc--value?=><string>'
```

This helps debug syntax and type errors without running full tests.

---

## 8. References

- [Zoinx-Testing.md](./Zoinx-Testing.md) – TestHarness, scenario tests, TestRunner, `initTesting()`.
- Zoinx source: `node_modules/zoinx/src/testing/ParseFunctionConfig.js` (parser), `TypeDefinitions.js` (types), `Test.js` (validation and masking).
