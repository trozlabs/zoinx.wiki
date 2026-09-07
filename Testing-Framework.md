## Overview
Testing is a bit of a hot button topic and generates a lot of zealotry and toxicity in the industry. Because we didn't agree with or outright rejected some of the current practices, we made our own approach. These pages will layout what is available and how to use and configure the testing system. If a developer follows these patterns and approaches, the results seen will surprise most that have done testing in software development.

What is a generic description of the purpose for software testing?
> The purpose of software testing is to ensure the delivery of a high-quality, reliable, and efficient software product. It is a systematic and disciplined approach that aims to identify and rectify defects, errors, and potential issues within the software during its development lifecycle. The primary goals of software testing are to validate the software’s functionality, enhance its performance, and improve the overall user experience.

There are many ways to do testing and it's a simpleton argument to state any one particular approach is right or wrong. With that said, some approaches are painful, slow, rigid, etc. Just because something can be automated doesn't mean it's any less cumbersome or painful for developers and/or DevOps. 

Are we writing software to accomplish a task or are we writing tests to validate the software? There are plenty of people that would fall into either of those categories and yet they are both correct. The tests mean nothing and are worthless if the software being tested isn't useful but the software could be so unstable that it isn't useful. We don't write software to satisfy tests but rather write tests validate the software. While this should seem obvious, there are plenty of zealots who can only see one part of the equation. Chicken or egg anyone?

Why bring this up? Well, the testing approach presented here is not like any other on the market. While it might seem to be or seem to do similar work, it does but it provides many more features and functionality that might not be so obvious from the start. Here is a quick list of the features:
* Configuration based
* Powerful and flexible DSL for test configuration
* Executes tests for input parameters and output results
* Tests can be configured to validate data type and value, input and output
* Unit tests are simple and data driven
* Executes in application or via CLI
* Executes at runtime, regardless of environment, if enabled
* Test specific classes or class functions/methods, at runtime
* Real-time test monitoring via event driven tools
* Built with testing thru microservices as key functionality

If you, as a developer, would like to simplify testing and get better, faster and more informed data, then read on.

***

# Unified Testing Approach
Unified was developed to handle the quirks of JavaScript but these concepts can be applied to any language. 

What is meant by "Unified"? There are many kinds of tests and they can and are many times executed by different people with different agendas. We aren't unifying all kinds of testing, yet :), but we do Unify the primary ones: Unit Testing, Functional Testing, Integration Testing, API Testing, Performance Testing.

What's so special about JavaScript that it can make life "interesting" while developing? Everything in JavaScript is dynamic, optional, non-specific, asynchronous and wide open. JS is so malleable that a developer can quickly get into trouble and not know why. This kind of flexibility can be amazing but it seems most want a more confined and defined approach to coding. While time won't be spent here on an anit-TypeScript soapbox, there are valid reasons that "language" was created. 

Unified Testing Approach is aimed at simplifying testing for the developer but also providing valuable information about the internal working and state of an application at runtime. We do this by NOT shoehorning a different programing paradigm onto the JS paradigm but providing a configurable solution that eliminates a developer from writing "tests" in the traditional sense.

***

### Testing Configuration
There are a number of levels of configuration but the first, configuration for the application. Using the Zoinx installer application, it will create an `AppConfig.js` file which holds a number of configurations but it also creates a testing configuration for each environment. 
```js
global.testingConfig = {
    consoleOut: true,
    isTestingEnabled: true,
    sendResult2Kafka: true,
    classOnlyList: [],
    functionOnlyList: [],
    classExclusionList: [],
    functionExclusionList: []
};
```
${\textsf{\color{orange}consoleOut}}$: determines if testing errors are output to the console. These errors are used to notify the developer to look at the more detailed testing results populated to Kafka topic, _`z-testing-stream`_.

${\textsf{\color{orange}isTestingEnabled}}$: turns testing on/off for the entire application.

${\textsf{\color{orange}sendResult2Kafka}}$: will send testing data to Kafka topic _`z-testing-stream`_ but if turned off, testing output will be sent to the console. This is useful if testing a specific class/function from the CLI.

${\textsf{\color{orange}classOnlyList}}$: array of string values representing the class names to ONLY test. This will only execute tests for the functions within the listed classes.

${\textsf{\color{orange}functionOnlyList}}$: array of string values representing the function names to ONLY test. Function names are not class specific so if there are multiple functions with the same name, this will allow testing for all named the same.

${\textsf{\color{orange}classExclusionList}}$: array of string values representing the class names to EXCLUDE from all testing. 

${\textsf{\color{orange}functionExclusionList}}$: array of string values representing the function names to EXCLUDE from all testing. Function names are not class specific so if there are multiple functions with the same name, this will exclude testing for all named the same.

Unified testing can produce a lot of useful data but it can also be a lot of data especially when attempting to narrow down what might be going wrong. These options allow the developer or tester or operations engineer to dynamically enable and focus the testing environment. 

In `src/AppConfig.js`, `initTesting()` sets `global.testingConfig` by environment:

- **dev / development**: Testing on, console output on, send to Kafka on.
- **qa / test**: Same as dev.
- **prod / production**: Testing off, console off, send to Kafka off.

`initTesting()` is called from:

- `initConfig()` (full app with DB)
- `initConfigNoDB()` (no DB)
- `initConfigCLI()` (CLI, e.g. TestRunner)

Any process that uses these (app, Zoinx CLI, TestRunner) gets the same testing configuration.

***

### TestHarness
`TestHarness` wraps a class or function so that when methods are called, the framework:

1. Runs the real method.
2. Builds a test record from the method’s `testConfig` and the actual arguments/return value.
3. Validates **input** parameters (types, optional/required, accepted/rejected values).
4. Validates **output** (return type and optional expected value).
5. Can send the result to Kafka and/or log it.

**Wrapping a class**

```javascript
const { TestHarness } = require('zoinx/testing');
const Service = require('zoinx/...');

module.exports = TestHarness(class MyService extends Service {
    static testConfig = {
        myMethod: {
            input: ['id=><string>', 'options?=><object>'],
            output: ['result=><object>']
        }
    }

    myMethod(id, options) {
        // ...
    }
});
```

- Only methods listed in `static testConfig` are instrumented.
- The class (or its prototype) is wrapped so that when those methods run, the test logic runs as well.

**Wrapping a static function**

```javascript
const { TestHarness } = require('zoinx/testing');

module.exports = TestHarness(function add(a, b) {
    return a + b;
}, {
    add: {
        input: ['a=><number>', 'b=><number>'],
        output: ['result=><number, expectedOut=:["${a} + ${b}"]>']
    }
});
```

**Wrapping a standalone function with inline config**

For a single function, you can pass the function and (if needed) a second argument as the `testConfig` object keyed by function name. Classes usually define `static testConfig` on the class itself.

***

### Adding testing to a new class or function
1. **Wrap** the export with `TestHarness`:
   - `module.exports = TestHarness(MyClass);` or
   - `module.exports = TestHarness(myFunction, testConfig);`
2. **Define** `static testConfig` (on the class) or pass config for the function:
   - For each method: `input` array and `output` array using the `paramName?=><type,...>` syntax.
3. **Optional**: Add scenario JSON under `src/scenarios/` or under the entity/feature and run with:
   - `npm run run-scenario-test` or
   - `node ./bin/TestRunner.js .env.local usedb 'rssf--/path/to/scenario.json'`

Ensure the app (or TestRunner) has loaded config so that `initTesting()` has run and `global.testingConfig.isTestingEnabled` is true for your environment.


***

### Test configuration (`testConfig`)
Each key in `testConfig` is a **method name**. The value describes **input** and **output** for that method. For a full reference of the config string DSL (syntax, types, and options).

**Structure**

```javascript
static testConfig = {
    'methodName': {
        input: [ /* parameter config strings */ ],
        output: [ /* return config strings */ ]
    }
}
```

- **`input`**: Array of one string per parameter (in order). Each string uses the syntax below.
- **`output`**: Array of config strings for the return value (often one element). Same syntax as input for type; output can also specify `expectedOut`.

**Parameter/return config syntax**

Format: **`paramName?=><type>`** or with options **`paramName?=><type, option=:value>`**.

- **`paramName`**: Parameter (or return) name.
- **`?`**: Optional parameter.
- **`=>`**: Separator before type and options.
- **`<...>`**: Type and optional modifiers inside `<>`.

**Types** (from Zoinx `TypeDefinitions`):  
`string`, `number`, `bigint`, `boolean`, `symbol`, `undefined`, `null`, `object`, `array`, `function`, `date`, `regexp`.

**Examples:**

| Config string | Meaning |
|---------------|--------|
| `'id=><string>'` | Required param `id`, type string |
| `'options?=><object>'` | Optional param `options`, type object |
| `'value?=><string>'`, `'defaultReturn?=><boolean>'` | Two params: string and boolean (optional) |
| `'result=><boolean>'` | Return value must be boolean |
| `'result=><number, expectedOut=:["${numb1} + ${numb2}"]>'` | Return type number, expected value expression using param names |

**Output-only option:**

- **`expectedOut=:["expression"]`** – Expected return value. Can reference input param names (e.g. `"${numb1} + ${numb2}"` for a sum).

**Input-only options** (in `<>`):

- **`required=:[{ propName, type, values?, regex?, dynaFunc? }]`** – Required properties for objects.
- **`acceptedValues=:[...]`** – Allowed values.
- **`rejectedValues=:[...]`** – Disallowed values.
- **`maskValue`** – Mask sensitive values in logs.

**Example from Application: `AppStatics.js`**

```javascript
static testConfig = {
    'StringToBoolean': {
        input: [
            'value?=><string>',
            'defaultReturn?=><boolean>'
        ],
        output: ['result=><boolean>']
    },
    'ObjectsDiff': {
        input: [
            'initialObj=><object>',
            'changedOjb=><object>',
            'returnChangedDiff?=><boolean>'
        ],
        output: ['result=><object>']
    }
}
```

**Example: expected output expression (`entity/statics.js`)**

```javascript
static testConfig = {
    'additionFunc': {
        input: ['numb1=><number>', 'numb2=><number>'],
        output: ['result=><number, expectedOut=:["${numb1} + ${numb2}"]>']
    }
}
```

***

### Testing DSL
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

> [!important]  
> If a test fails and ${\textsf{\color{orange}consoleOut}}$ is on, a message similar to the below will appear in the console.
```css
INFO: [TEST] [12/31/1999, 11:59:59 PM] [MyClass.simpleFunction] -- ********** Function parameters for simpleFunction passed 0 of 1 tests. ********** 
```
***

### Testing Input Parameters

Why do we test input parameters? We want to know the data sent to a method/function is the type expected but Unified Testing can also check the actual values. This validation will help to catch unexpected values that might be an edge case or environment specific data.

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
***

### Verify DSL Configuration
The TestRunner CLI tool is available to test input/output test configurations. This only parses the config but does show the resulting JSON object. Here is an example of running the CLI to test the configuration input.
```shell
node ./bin/TestRunner.js 'vtc--req=><object<IncomingMessage> required=:[{"client.server": "object", "params": "object"}]>'
```
If parsing is successful, it should return:
```json
{
    "name": "req",
    "type": "object",
    "subType": "IncomingMessage",
    "optional": false,
    "maskValue": false,
    "required": [
        [
            {
                "propName": "client.server",
                "values": [],
                "maskValue": false,
                "type": "object"
            },
            {
                "propName": "params",
                "values": [],
                "maskValue": false,
                "type": "object"
            }
        ]
    ],
    "acceptedValues": [],
    "rejectedValues": [],
    "expectedOut": [],
    "testParamConfigStr": "req=><object<IncomingMessage> required=:[{\"client.server\": \"object\", \"params\": \"object\"}]>>"
}

```

If parsing fails, it will return
```json
{
    "type": "PARSE_ERROR",
    "reason": "Test config details must with <>",
    "confDetails": "<object<IncomingMessage> required=:[{\"client.server\": \"object\", \"params\": \"object\"}]",
    "required": [
        [
            {
                "propName": "client.server",
                "values": [],
                "maskValue": false,
                "type": "object"
            },
            {
                "propName": "params",
                "values": [],
                "maskValue": false,
                "type": "object"
            }
        ]
    ]
}

```

***
As an application grows, it will become redundant copy/paste of test configurations or validations. This becomes a real maintenance problem if you have go thru many classes to find instances of the same configuration and/or validations. Yes you could do a project wide search and replace or you can use 2 available options. 

1. Option is shown in the last example where a validation is in a separate callable pure static function returning true or false.
2. Option is to place test configurations in a separate file and reference that file from the class the configuration should apply.
From within the class to be tested. Option 1 is also applicable within the testConfigs file.
```js
const TestConfig = require('./testConfigs/controller');

module.exports = class someClass {
    static testConfig = TestConfig;
}
```

The referenced object should be a JS file formatted as:
```js
module.exports = {
    'someFunc': {
        input: [
            'req=><object<IncomingMessage> required=:[{"client.server": "object"}, {"params": "object"}]>',
            'res=><object<ServerResponse> required=:[{"socket.server": "object"}]>'
        ],
        output: ['result=><array>']
    }
}
```
This is an example of a controller with an incoming req and res object _`someFunc`_ will match a function with the same name in the calling class. 

This is following the organization and naming principles used throughout Zoinx. When using Entities and Features, folders named testConfigs or scenarios are placed right next to the files they apply to (scenarios will be covered a bit further down). The files within should be named the same as the file they are testing. 

> [!note]  
> * If a controller class lives at _/src/entities/person/controller.js_
> * the testConfigs should be at _/src/entities/person/testConfigs/controller.js_
> * and scenarios should be at _/src/entities/person/scenarios/controller.json_

This is done for a number of reasons:
1. Keeps all files for a specific context together and not sprinkled all over the application. 
2. Scenarios can be excluded from builds via CI/CD
3. testConfigs can be easily made to be an empty object {} via CI/CD effectively disabling testing for any class referencing the configs.

You can place testConfigs anywhere they are needed within the project but you will loose the above advantages. Granted, certain types of classes that are repeated, i.e. controllers, will likely have similar testConfigs. This means it is possible to have a single testConfigs files referenced by all controllers. But if any 1 controller needs special testing, then those configs should be in their own file or defined within the class. 

> [!caution]
> Combining multiple testConfigs object files is not supported and will likely produce unexpected results.


***

### Running tests
**npm scripts**

| Script | Command | Description |
|--------|---------|-------------|
| **test** | `npm test` | Runs `node ./test` (project-specific test entry). |
| **run-scenario-test** | `npm run run-scenario-test` | Runs scenario file `src/scenarios/AppStatics.json` with `.env.local` and DB. |

**TestRunner CLI**

The TestRunner is started with:

```bash
node ./bin/TestRunner.js [envFile] [usedb] [command--args]
```

- **envFile**: e.g. `.env.local` (optional).
- **usedb**: Literal `usedb` to connect to DB (optional).
- **command--args**: Command name, then `--`, then arguments.

**Commands:**

| Command | Alias | Description |
|---------|--------|-------------|
| **runSpecifiedScenarioFile** | **rssf** | Run one or more scenario JSON files. Args: path(s) relative to project root, e.g. `/src/scenarios/AppStatics.json`. |
| **testStatic** | — | Discover files under `src` that have `testConfig` and run automated static-method tests. |
| **verifyTestConfig** | **vtc** | Parse and validate a test config string (for debugging). |

**Example: run one scenario file (with DB and .env.local):**

```bash
node ./bin/TestRunner.js .env.local usedb 'rssf--/src/scenarios/AppStatics.json'
```

Which matches:

```bash
npm run run-scenario-test
```

**Example: run TestRunner interactively**

```bash
node ./bin/TestRunner.js .env.local usedb
# Then at prompt: rssf--/src/scenarios/AppStatics.json
```

**Example: verify a config string**

```bash
node ./bin/TestRunner.js 'vtc--value?=><string>'
```

***

### Unit Testing Scenarios
Scenario tests call real methods with fixed inputs and assert whether the run should “pass” or “fail” (e.g. invalid input).

**Scenario JSON layout**

- **File location**: Typically under `src/scenarios/` (e.g. `AppStatics.json`) or under an entity/feature (e.g. `src/entities/picklists/scenarios/controller.json`).
- **Structure**: Method names as top-level keys; under each method, named scenarios with `inputValues` and `shouldFail`.

```json
{
  "MethodName": {
    "scenario name one": {
      "inputValues": [ "arg1", 42 ],
      "shouldFail": false
    },
    "scenario name two": {
      "inputValues": [ null ],
      "shouldFail": true
    }
  }
}
```

- **`inputValues`**: Array of arguments in order (same as the method signature).
- **`shouldFail`**:  
  - `false`: test passes if the method runs and the framework’s validation passes.  
  - `true`: test passes if the method fails or validation fails (you’re asserting “this should fail”).

**Resolving `$ref` in scenarios**

If an element of `inputValues` is an object with a `$ref` property, ScenarioTesting can resolve it to data from another file (path relative to the scenario file). Used for shared fixtures.

**How scenario execution works**

1. **TestRunner** parses the path(s) you pass to `rssf` (e.g. `/src/scenarios/AppStatics.json`).
2. **ScenarioTesting** loads the JSON, finds the corresponding class file (by convention: same directory tree, replace `scenarios/FileName.json` with the class file `FileName.js`), and `require`s it.
3. For each method and each scenario it:
   - Instantiates the class once per method (if instance method) or uses the class (if static).
   - Calls the method with `scenario.inputValues`.
   - The call goes through **TestHarness**, which runs the normal test validation and records the result in a cache keyed by hashed inputs.
   - After all scenarios run, the runner compares `shouldFail` to the actual pass/fail and prints a report (and optionally writes test data under `testingResults/`).

So scenario tests **rely on TestHarness** being active and the class/function being wrapped; they don’t replace `testConfig`, they feed it with concrete inputs.

**Example: `src/scenarios/AppStatics.json`**

```json
{
  "StringToBoolean": {
    "true should work": { "inputValues": [true], "shouldFail": false },
    "'true' should work": { "inputValues": ["true"], "shouldFail": false },
    "array input should return false": { "inputValues": [[34, 45]], "shouldFail": false }
  },
  "ObjectsDiff": {
    "simple objects should show a diff": {
      "inputValues": [
        {"name": "John Doe", "age": 34, "gender": "male"},
        {"name": "John Doe", "age": 34, "gender": "not specified"}
      ],
      "shouldFail": false
    },
    "missing second param": {
      "inputValues": [{"name": "John Doe", "age": 34, "gender": "male"}],
      "shouldFail": true
    }
  }
}
```

This exercises `AppStatics.StringToBoolean` and `AppStatics.ObjectsDiff` with the given inputs and pass/fail expectations.


***

### Summary

| Concept | Purpose |
|--------|----------|
| **TestHarness** | Wraps classes/functions so calls are validated and recorded. |
| **testConfig** | Declares parameter and return types (and optional expected output) for each method. |
| **initTesting()** | Sets `global.testingConfig` (on/off, Kafka, console, allowlists/blocklists). |
| **TestRunner** | CLI to run scenario files (`rssf`), auto static tests (`testStatic`), or verify config (`vtc`). |
| **Scenario JSON** | Method name → scenario name → `inputValues` + `shouldFail`; used by `rssf` to drive and assert on real calls. |

For the Zoinx core API (Service, Controller, Domain, Route, APIResponse, etc.), see **[Zoinx-Core.md](./Zoinx-Core.md)**. For the framework overview, see `node_modules/zoinx/readme.md`.
