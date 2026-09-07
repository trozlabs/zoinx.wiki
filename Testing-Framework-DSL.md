# Overview

This document describes the **DSL (domain-specific language)** used to configure `testConfig` objects for Zoinx Testing. It is a companion to Framework Testing, which covers TestHarness, scenario tests, and how to run them.

---

## testConfig object structure
Configuration based testing is at the core of Unified Testing and to provide the flexibility needed, we have created a Domain Specific Language (DSL). This DSL is heavily based on Regular Expressions so if a developer is accustomed to RegExp use will seem understandable. If a developer is new to RegExp it might seem difficult. This guide aims to be helpful to both audiences. 

Unified Testing is used to check input/output data types and can also validate those incoming and out going values. This is not just an IDE trick transpiling to real JS that loses all "extra" functionality. Unified Testing provides useful information on what is happening with methods in regular testing approaches but also at runtime in any environment. 

Here is an example of simple data type checking for a function with 1 input param and 1 possible result.
```js
static testConfig = {
    'simpleFunction': {
        input: ['numb1=><number>'],
        output: ['result=><number>']
    }
}
```

- **`input`**: Array of config strings, one per parameter, in the same order as the method signature.
- **`output`**: Array of config strings for the return value (typically a single element). Uses the same string syntax as input; output can also use the `expectedOut` option.

Only methods listed in `testConfig` are instrumented by TestHarness.


> [!important]  
> If a test fails and ${\textsf{\color{orange}consoleOut}}$ is on, a message similar to the below will appear in the console.
```css
INFO: [TEST] [12/31/1999, 11:59:59 PM] [MyClass.simpleFunction] -- ********** Function parameters for simpleFunction passed 0 of 1 tests. ********** 
```

---

## Config string format (grammar)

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

## Types

Types are defined in Zoinx `TypeDefinitions` and are validated at runtime.

**Primitives**
| Type | Description |
|------|-------------|
| `string` | String |
| `number` | Number |
| `bigint` | BigInt |
| `boolean` | Boolean |
| `symbol` | Symbol |
| `undefined` | undefined |
| `null` | null |


**Object / built-in types**
| Type | Description |
|------|-------------|
| `object` | Plain object; optional **subType** in angle brackets, e.g. `object<IncomingMessage>`. |
| `array` | Array |
| `function` | Function |
| `date` | Date |
| `event` | Event |


**Other (option modifiers)**
| Type | Description |
|------|-------------|
| `regexp` | Used when `acceptedValues` or `rejectedValues` is given as a regex (e.g. `/pattern/gi`). |
| `dynaFunc` | Used when a dynamic function path is used (e.g. in `required`). |

---

## Options inside `<>`

Options are written as **`optionName=:value`**. The value is either a JSON-like **array** `[...]` or **object** `{...}`. Multiple options are separated by commas.


**`expectedOut=:[ ... ]` (output only)**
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

**`required=:[ ... ]` (input only, for objects)**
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

**`acceptedValues=:[ ... ]` (input only)**
List of values that are **allowed** for this parameter. The value is a **JSON array**. Elements are parsed according to the parameter type (number, string, regex, etc.). For a single regex, use `/pattern/flags`; for a dynamic function, use `(path/to/module.functionName)`.

- If **both** `acceptedValues` and `rejectedValues` are present, the parser may normalize to one or the other; in practice use one per parameter.
- For objects/arrays, array elements are typically JSON.

**Example:**

```text
status=><string, acceptedValues=:["active","inactive","pending"]>
```

---

**`rejectedValues=:[ ... ]` (input only)**
List of values that are **disallowed**. Same array format as `acceptedValues`. Validation fails if the actual argument is in this list (or matches a regex/function in the list).

**Example:**

```text
role=><string, rejectedValues=:["superadmin"]>
```

---

**Masking: `*` on param name vs `*=` in `required`**
- **`*` on the parameter name** (e.g. `password*=><string>`): the **entire** parameter value is masked in logs (for strings, typically replaced with `*` characters).
- **`*=` in `required`** (e.g. `{"secret*=string"}`): only that **nested property** is marked for masking when logging or storing test data.

---

## Minimal and default behavior

- **No `=>` or nothing after `=>`**: Parser treats the parameter as type **string**.
- **Empty `input` or `output`**: The framework uses a single config `<=><undefined>` for that slot.
- **Optional parameter (`?`)**: If the argument is `undefined` or `null`, the parameter is considered valid even if type would otherwise fail.

---

## Examples (summary)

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

## Verifying a config string

Use the TestRunner command **verifyTestConfig** (alias **vtc**) to parse and validate a single config string:

```bash
node ./bin/TestRunner.js 'vtc--value?=><string>'
```

This helps debug syntax and type errors without running full tests.

---

## Examples
This example shows for param _`name`_ it should be of type _`string`_ but it also has an array of accepted values. If the name coming in does not match, exactly, any of those options (OR), the test will fail.
![Test Config - String Array Input](https://github.com/trozlabs/zoinx/blob/main/images/stringArrayInput.png)
***

This example shows for param _`name`_ it should be of type _`string`_ but it also has an array of rejected values. If the name coming in matches, exactly, any of those options (OR), the test will not fail.
![Test Config - String Array Input Rejected](https://github.com/trozlabs/zoinx/blob/main/images/stringArrayInputRejected.png)
***

This example shows for param _`name`_ it should be of type _`number`_ but it also has an array of accepted values. If the name coming in does not match, exactly, any of those options (OR), the test will fail.
![Test Config - Number Array Input](https://github.com/trozlabs/zoinx/blob/main/images/numberArrayInput.png)
***

This example shows for param _`projName`_ it should be of type _`string`_ and has a regular expression defined. The name can only be a lowercase alphanumeric followed by 1-127 characters that can be lowercase alphanumeric or a hypen or underscope, anything else will fail.
![Test Config - Regular Expression Input](https://github.com/trozlabs/zoinx/blob/main/images/stringREinput.png)
***

This example shows for param _`req`_ it should be an object of type _`IncomingMessage`_ but it also specified object properties. If the IncomingMessage object contains a property _`client.server`_ which is an object AND _`params`_ which is an object, the test will pass. All other inputs will fail.
![Test Config - Object Properties Input AND](https://github.com/trozlabs/zoinx/blob/main/images/objectInputAnd.png)
***

This example shows for param _`req`_ it should be an object of type _`IncomingMessage`_ but it also specified object properties. If the IncomingMessage object contains a property _`client.server`_ which is an object OR _`params`_ which is an object, the test will pass. All other inputs will fail.
![Test Config - Object Properties Input OR](https://github.com/trozlabs/zoinx/blob/main/images/objectInputOr.png)
***

This example shows for param _`options`_ it should be an object of type _`creds`_ with 3 required properties.
1. _`email`_ is a string with the exact value 'some@eamil.com'. This is an array but can also be a regular expression.
2. _`secret.password`_ is a string with a regular expression, can be 7 upper and lowercase alpha characters. (very week password)
3. _`id`_ doesn't have a type defined but rather a validating function. Function should be a pure static function and must return true or false and can have any kind of validation within. Path to function is from project execution root. 

![Test Config - Complex Object](https://github.com/trozlabs/zoinx/blob/main/images/objectComplextInput.png)
