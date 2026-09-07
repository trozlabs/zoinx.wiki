# Overview

The Zoinx logging modules provide:

- **`log/Log`** – Lightweight console helper with ANSI colors, level-specific methods, banners, and an Express route logger.
- **`logger/Logger`** – Structured, configurable logger with levels, filters, transformers, and multiple destinations (console, file, worker, Kafka).
- **`logger/Log`** – Single log-entry object with system metadata, formatted lines (ANSI and plain), and JSON serialization.
- **`logger/Color` / `logger/Colors`** – Centralized ANSI color definitions and level-to-color mapping.
- **`logger/StreamCollector`** – Wrapper around a writable stream (e.g. stdout/stderr) to intercept and capture writes.
- **`logger/WatchedFile`** – File wrapper that emits events on content change (for config files or similar).
- **Destinations** – `Destination` base class plus `ConsoleDestination`, `FileDestination`, `WorkerDestination`, and `KafkaDestination`.
- **`logger/util`** – Utility helpers for system info, config file watching/merging, and object diffs.

The main entry points are:

- `require('zoinx/src/log').Log` – Simple colorized console logging utilities.
- `require('zoinx/src/logger')` – Structured logger:
  - `Logger`, `Log`, `WatchedFile`, `StreamCollector`
  - `destination`, `Destination`, `ConsoleDestination`, `WorkerDestination`, `KafkaDestination`

---

## 1. `log/Log` (simple console logger)

**File:** `log/Log.js`  
**Export:** `module.exports` object

A small helper module around `console` with ANSI color support and a few convenience methods. Intended for quick, ad‑hoc logging and debugging.

### Colors and constants

- **`RESET`**, **`BRIGHT`**, **`DIM`**, **`UNDERLINE`**, **`BLINK`**, **`REVERSE`**, **`HIDDEN`**, **`BOLD`**
- **`FG`** – Foreground colors `{ BLACK, RED, GREEN, YELLOW, BLUE, MAGENTA, CYAN, WHITE }`
- **`BG`** – Background colors with the same keys as `FG`
- Aliases:
  - **`Background`** – same as `BG`
  - **`Text`** – same as `FG`

These are raw escape codes and can be used directly if needed.

### Methods

- **`style(...colors)`**  
  Returns a function that prefixes output with the combined ANSI `colors` and resets at the end. Internally calls `this.log`.

- **`log(...args)`** – Direct wrapper for `console.log`.
- **`verbose(...args)`** – `console.info` with dim prefix `VERBOSE:`.
- **`info(...args)`** – `console.info` with blue prefix `INFO:`.
- **`debug(...args)`** – `console.debug` with green prefix `DEBUG:`.
- **`error(...args)`** – `console.error` with red prefix `ERROR:`.
- **`warn(...args)`** – `console.warn` with yellow prefix `WARN:`.

- **`json(value, ...rest)`** – Pretty‑prints JSON:  
  `JSON: <stringified value>` (4‑space indent).

- **`table(...args)`** – Direct wrapper for `console.table`.

- **`route(req, res, next)`** – Express-compatible middleware:
  - Logs `method`, `originalUrl`, `params`, `query`, and `body`.
  - Calls `next()`.  
  Intended for quick request debugging.

- **`banner(message, border='~')`**  
  Prints a bold banner around `message`:
  - Computes a border line the length of the message + 2.
  - Outputs the border, message line, and border again in bold, then resets color.

---

## 2. `logger/Color` and `logger/Colors` (level colors)

**File:** `logger/Color.js`  
**Exports:**
- `Colors`
- `Color`

Provides centralized ANSI color settings and a proxy that maps log levels to colors.

### `Colors`

- **`RESET`**, **`BRIGHT`**, **`DIM`**, **`UNDERLINE`**, **`BLINK`**, **`REVERSE`**, **`HIDDEN`**, **`BOLD`**
- **`FG`** / **`BG`** – Foreground/background color maps with standard 8‑color palette.

### `Color` (Proxy)

- Base structure includes:
  - Global color constants (`RESET`, `BRIGHT`, `DIM`, etc.).
  - Level color mappings:
    - **`LOG.FG`** – reset
    - **`DEBUG.FG`** – green
    - **`INFO.FG`** – cyan
    - **`WARN.FG`** – yellow
    - **`ERROR.FG`** – red
- Proxy `get(target, prop)`:
  - If `prop` exists on `target`, returns it.
  - Otherwise returns an object with:
    - `FG` and `BG` defaulting to `Colors.RESET` (or empty string).  
  This means unknown levels don’t break formatting; they just don’t apply a color.

Used heavily by `logger/Log` to colorize the level portion of a log line.

---

## 3. `logger/util` (logging utilities)

**File:** `logger/util.js`

Utility functions used across the logging system for system info, config management, and diagnostics.

### System info and formatting

- **`getIPv4Interfaces()`** – Returns an array of non‑loopback IPv4 addresses (skips `127.0.0.1` and APIPA `169.254.*`).
- **`formatBytes(bytes, decimals=2)`** – Human‑readable byte formatting (`1024` → `"1 KiB"`).
- **`getSystemInfo()`** – Returns:
  ```js
  {
    address,       // IPv4 address from getIPv4Interfaces
    hostname,      // os.hostname()
    platform,      // os.platform()
    arch,          // os.arch()
    release,       // os.release()
    uptime,        // os.uptime()
    freeMemory     // formatted free memory
  }
  ```

### Config and object helpers

- **`debuglog(name)`**  
  Returns a function `(isEnabled) => (...args) => { if (isEnabled) console.debug(name, ...args); }`.

- **`mergeArray(target=[], source=[])`**  
  Adds items from `source` to `target` only if not already present (by equality).

- **`mergeArrayObjectsByKey(target, source, key='id')`**  
  Merges arrays of objects:
  - If an object with the same `key` exists in `target`, it is shallow‑merged.
  - Otherwise the object from `source` is pushed into `target`.

- **`deepMerge(target, source)`**  
  Deeply merges:
  - Nested objects → recursive merge.
  - Arrays → uses `mergeArray`.
  - Primitives → overwritten by `source`.  
  Returns the mutated `target`.

- **`diffObjects(a, b)`**  
  Returns an object mapping `dot.paths` to `{ a, b }` where values differ or exist in `b` but not `a`.

### Config file watching

- **`watchConfigFile(filepath, target)`**  
  - Initially loads JSON from `filepath`, merging into `target` via `deepMerge`.
  - Logs success or errors to console.
  - Uses `fs.watch` to watch for `change`:
    - Re‑reads JSON, deep‑merges into `target`.
    - Calls **`updateConfigFile`** to keep file content in sync with in‑memory config when differences are detected.

- **`readConfigFile(filepath)`** – Reads and parses JSON from file.
- **`updateConfigFile(filepath, config={})`** – If file contents differ from `config`, writes the pretty‑printed JSON to disk.

---

## 4. `logger/WatchedFile` (observable file)

**File:** `logger/WatchedFile.js`  
**Base:** `EventEmitter`  
**Export:** `module.exports = class WatchedFile`

Wraps a single file and emits events when it changes. Also adds convenience read/write APIs.

### Constructor

- **`new WatchedFile({ name, filepath, initFileContent='' })`**
  - `name`: friendly identifier.
  - `filepath`: full path to file.
  - `initFileContent`: content to write if the file does not yet exist.
  - Behavior:
    - If `filepath` does not exist, writes `initFileContent`.
    - Calls `fs.watch(filepath, ...)`:
      - On `'change'`, reads the file and emits `change` with `{ filename, data }`.

### Methods

- **`read()`** – Returns file contents as UTF‑8 string.
- **`write(data='')`** – Writes `data` to `filepath` using UTF‑8.

Typically used by `Logger` when a `configFile` is configured, to keep logger config in sync with an on‑disk JSON file.

---

## 5. `logger/StreamCollector` (intercepting streams)

**File:** `logger/StreamCollector.js`  
**Export:** `module.exports = function StreamCollector(...)`

Wraps a writable stream (e.g. `process.stdout`) so that every write can be observed and processed, while still passing through to the original stream.

### Constructor

- **`new StreamCollector({ name, ws, onWrite=(data)=>{} })`**
  - `name`: identifier for the stream.
  - `ws`: writable stream to wrap (`stdout`, `stderr`, or any stream with `write`).
  - `onWrite`: callback invoked with `{ timestamp, name, raw, plain }`:
    - `timestamp`: `Date` of the write.
    - `raw`: raw string chunk (with ANSI codes).
    - `plain`: same string with ANSI codes stripped.

If `StreamCollector` is called without `new`, it throws an error.

### Methods

- **`enable()`** – Replaces `ws.write` with the internal override.
- **`disable()`** – Restores original `ws.write`.

The override:

- Converts `chunk` to string.
- Computes `plain` by stripping ANSI escape sequences.
- Calls the original `write`.
- Temporarily disables override while invoking `onWrite` to avoid recursion, then re‑enables.

---

## 6. `logger/Log` (log entry model)

**File:** `logger/Log.js`  
**Export:** `module.exports = Log`

Represents a single log entry with metadata (system info, logger info, timestamp), plus multiple representations (ANSI line, plain line, JSON).

### Fields

Public properties:

- **`id`** – `crypto.randomUUID()`.
- **`app`** – unused field (logger’s app name is taken from `logger.app`).
- **`logger`** – logger instance or `{ name: '', app: '' }`.
- **`method`** – method used (e.g. `'info'`, `'error'`).
- **`level`** – level code, typically uppercased method (e.g. `'INFO'`).
- **`config`** – logger config snapshot.
- **`system`** – system metadata from `getSystemInfo()`.
- **`timestamp`** – `Date` set at construction.
- **`message`** – log message string.
- **`args`** – array of additional arguments.

### Derived getters

- **`get line()`** – Returns colored, human‑friendly line:
  - `"[timestamp] hostname address [app > logger > LEVEL] message"` with:
    - Dim color around timestamp/host.
    - Level colored using `Color[this.level].FG`.
    - Resets at the end.

- **`get plain()`** – Same as `line` but without ANSI colors.

### Constructor

- **`new Log(options={})`**
  - Recognized properties:
    - `logger`, `method`, `level`, `config`, `message`, `args`, optional `toString`.
  - Defaults:
    - `id` – new UUID.
    - `system` – from `getSystemInfo()`.
    - `level` – `method.toUpperCase()` if not given.
    - `message` – empty string.
    - `args` – empty array.
  - If `options.toString` is provided, `this.toString` is overridden and bound.

### Methods

- **`toJSON()`** – Returns a serialized version of all properties (using `ObjectUtil.serialize`) including `line` and `plain`.
- **`toString(color=true)`** – Returns `this.line` when `color` is true, `this.plain` otherwise.
- **`toStringTag()`** – Returns `'[object Log]'`.

---

## 7. `logger/Logger` (structured logger)

**File:** `logger/Logger.js`  
**Export:** `module.exports = Logger`

Main logging class. Manages configuration, levels, filters, transformers, and destinations. Produces `Log` objects and dispatches them.

### Static properties

- **`destinations`** – Map of destination classes:
  - `{ ConsoleDestination, WorkerDestination, FileDestination, KafkaDestination, Destination }`

- **`Levels`** – Enum mapping levels to numeric values:
  - `OFF: -1`, `ERROR: 0`, `WARN: 1`, `DEBUG: 2`, `INFO: 3`, `LOG: 4`, `JSON: 50`, `BANNER: 51`, `ALL: 100`

- **`defaultConfig`**:
  ```js
  {
    level: 'all',
    colors: true,
    loggers: {
      default: 'all'
    }
  }
  ```

- **`defaultOptions`**:
  ```js
  {
    id: null,
    app: 'zoinx',
    name: 'default',
    configFile: undefined,
    config: this.defaultConfig,
    filters: [],
    transformers: [],
    destinations: [
      new ConsoleDestination({
        id: 'default',
        name: 'default-console',
        type: 'stdout'
      })
    ]
  }
  ```

Internal statics:

- `#file` – optional `WatchedFile` used when `configFile` is set.
- `#options` – singleton default options and global config.
- `#instances` – `Map` of logger instances keyed by `name`.

### Static initialization block

When the class is first loaded:

- `#instances` initialized as an empty `Map`.
- `#options` set to `defaultOptions`.
- `#options.config` wrapped in `ObservableObject`:
  - Listens to `'config.loggers` changes and, if `#file` exists, writes updated config back to the `configFile`.

### Static methods

- **`defaults(options = Logger.defaultOptions)`**
  - Merges `options.filters`, `options.transformers`, `options.destinations` into `#options` using `mergeArrayObjectsByKey`.
  - `Object.assign` to overlay `defaultOptions` and `options` into `#options`.
  - If `options.configFile` is set:
    - Creates a `WatchedFile` to manage that config file.
    - Writes initial config if not present.
    - Attempts to parse JSON and merge into `#options.config`.
    - Subscribes to `file.on('change', ...)`:
      - Parses new JSON, computes diffs via `diffObjects`, and merges into `#options.config`.
  - Returns `this.create()` (creates a default logger instance).

- **`setLevel(level)`** – Sets `#options.level` when provided.

- **`getLevel()`** – Intended to get global level (there is a small bug in the current source) – conceptually returns the configured global level.

- **`get(name = this.#options.name)`**
  - Returns existing logger from `#instances` if present.
  - Otherwise calls `this.create({ name })`.

- **`add(instance)`**
  - Adds instance to `#instances` if not already present.
  - Ensures `#options.config.loggers[instance.name]` has a level (defaults to `'all'`).

- **`create(options={})`**
  - `return new this(options);` – convenience for instantiation.

### Constructor and instance configuration

- **`constructor({ id, app, name, config={}, filters=[], transformers=[], destinations=[] } = {})`**
  - Uses `#self` to refer to the `Logger` constructor.
  - Sets:
    - `id` – given or `crypto.randomUUID()`.
    - `app` – given or global `#options.app`.
    - `name` – given or global `#options.name`.
  - Private fields:
    - `#config` – merges `#options.config` and `config`.
    - `#filters` – instance filters.
    - `#transformers` – instance transformers.
    - `#destinations` – instance destinations.
  - Calls `self.add(this)` to register with the static instances map.

### Instance fields and getters

- Public: `id`, `app`, `name`.
- Private:
  - `#self`;
  - `#config`;
  - `#filters`;
  - `#transformers`;
  - `#destinations`.

- **`setLevel(level)`** – Sets `this.#self.#options.config.loggers[this.name] = level`.

- **`getConfig()`**, **`getFilters()`**, **`getTransformers()`**, **`getDestinations()`** – Accessors for instance configuration.

### Core logging pipeline

- **`#log(method, message, ...args)`**
  1. Normalizes multi‑line indentation via `StringUtil.normalizeMultiLineIndent`.
  2. Computes:
     - `LEVEL` – `method.toUpperCase()`.
     - `globalLevel` – `#options.config.level` or `'all'`.
     - `configLevel` – per‑logger level from `#options.config.loggers[this.name]` or `'all'`.
  3. Checks whether the log should be emitted:
     - Uses `Logger.Levels[LEVEL] <= Logger.Levels[globalLevel]` **and** per‑logger level.
  4. If allowed:
     - Creates a new **`Log`** with logger, method/level, config, message, and args.
     - Runs **filters**:
       - Global filters from `#options.filters` and instance filters.
       - Each filter is called as `filterFn.bind(this)(log)`.
       - If any returns `false`, the log is dropped.
     - Runs **transformers**:
       - Global + instance transformers.
       - `log = transformers.reduce((log, fn) => fn(log), log)`.
     - Resolves **destinations**:
       - Global `#options.destinations` + instance destinations.
       - Filters to only `destination.enabled === true`.
       - Warns if none defined/enabled.
       - Calls `destination.run(log)` for each.

The built‑in destinations then handle how the `Log` is persisted or transmitted.

### Public logging methods

- **`log(message, ...args)`**
- **`info(message, ...args)`**
- **`debug(message, ...args)`**
- **`warn(message, ...args)`**

All delegate to `#log`.

- **`error(...args)`**
  - Handles:
    - `error('message')`
    - `error('message', new Error(...))`
    - `error(new Error(...))`
    - `error(new Error(...), 1, 'a', true, {}, [])`
  - If first arg is `Error`, uses its `.message` and keeps the error in `args`.
  - Calls `#log('error', message || arg0 || 'No Error Message', args)`.

### Console passthrough (stdout only)

These methods call the global `console` directly; they do not go through the structured logging pipeline:

- **`time(label)`**, **`timeEnd(label)`**
- **`dir(...args)`**, **`dirxml(...args)`**
- **`table(...args)`**
- **`group(...args)`**, **`groupCollapsed(...args)`**, **`groupEnd(...args)`**

### Additional helpers

- **`banner(message='', border='-')`**
  - Prints a simple, plain‑text banner with a line of `border` above and below `message`.
  - Width is `message.length + 2`.

- **`json(...args)`**
  - Logs a pretty JSON string with a prefix `JSON:` and a color reset.

- **`route(req, res, next)`**
  - Same shape as the simple `log/Log` route helper:
    - Logs method, URL, params, query, and body.
    - Calls `next()`.

---

## 8. Destinations (Console, File, Worker, Kafka)

Zoinx’s logger routes `Log` objects to one or more **Destinations**. Each destination implements a common interface and can have its own filters, transformers, and configuration.

### 8.1 Destination (base)

**File:** `logger/destination/Destination.js`  
**Export:** `module.exports = class Destination`

Base class for all destinations.

#### Constructor

- **`new Destination({ id, name, type, enabled, debug, config={}, transformers=[], filters=[] } = {})`**
  - Sets:
    - `id` – or `randomUUID()`.
    - `name` / `type` – use given or class defaults.
    - `enabled` – defaults to `true` if not explicitly set.
    - `debug` – arbitrary debug flag.
  - Private:
    - `#config` – arbitrary key/value config.
    - `#filters` – array of functions `filter(log)`.
    - `#transformers` – array of functions `transform(log)`.

#### Configuration methods

- **`getConfig()`**, **`setConfig(config={})`** – Get/merge config.
- **`getFilters()`**, **`addFilter(fn)`**
- **`getTransformers()`**, **`addTransformer(fn)`**

#### Execution

- **`run(log)`**
  - Ensures `this.handle` is a function; throws if not.
  - Runs filters:
    - If any filter returns `false`, the log is dropped.
  - Runs transformers:
    - `log = this.getTransformers().reduce((data, transformerFn) => transformerFn(data), log)`.
  - Calls `this.handle(log)` inside a try/catch; wraps any error in a new `Error` with message `"Destination Handler Error ..."` and original error as cause.

Subclasses must implement `handle(log)`.

---

### 8.2 ConsoleDestination

**File:** `logger/destination/ConsoleDestination.js`  
**Base:** `Destination`  
**Type:** `'stdout'`

Writes logs to process stdout/stderr as colored lines.

#### Constructor

- **`new ConsoleDestination(options={})`**
  - Calls `super`.
  - Creates an internal `console.Console` instance wired to `process.stdout` and `process.stderr` with `colorMode: 'auto'`.

#### Handling

- **`handle(log)`**
  - If `this.debug`, prints a debug line.
  - Looks up `const method = this.#console[log.method]`:
    - If it exists, calls `method.apply(this, [ log.line, ...log.args ])`.
    - Otherwise, logs a debug message and falls back to `this.#console.log(...log.args)`.

---

### 8.3 FileDestination

**File:** `logger/destination/FileDestination.js`  
**Base:** `Destination`  
**Type:** `'file'`

Writes **plain** log lines to a file, with optional rotation based on age and size.

#### Configuration

From `this.getConfig()`:

- **`file`** – path of the log file (default `'logs/app.log'`).
- **`maxAge`** – max age in seconds (default `24h` – `3600 * 24`).
- **`maxSize`** – max size in bytes (default `1_048` in source, conceptually a small demo size).
- **`rotationInterval`** – how often (ms) to check for rotation (default `10_000`).

#### Constructor

- **`new FileDestination(options={})`**
  - Calls `super`.
  - Normalizes config with defaults.
  - Creates a write stream to `config.file`.
  - Creates a `console.Console` that writes to that stream with `colorMode: false`.
  - Calls `#rotateLogIfNeeded()` once and also on an interval using `setInterval`.

#### Rotation logic

- **`#rotateLogIfNeeded()`**
  - Ensures log directory exists (creates with `fs.mkdirSync` if needed).
  - Checks:
    - **`#isFileOlderThan(filePath, maxAge)`**
    - **`#isFileTooBig(filePath, maxSize)`**
  - If either condition is met:
    - Renames the current file to `name-<timestamp>.ext`.
    - Creates a new write stream for the original path and rewires the internal console’s `_stdout`/`_stderr`.

- **`#isFileOlderThan(filePath, maxAgeInSeconds)`**
  - Compares file `ctime` to `maxAgeInSeconds`.

- **`#isFileTooBig(filePath, maxSizeBytes)`**
  - Compares file size to `maxSizeBytes`.

#### Handling

- **`handle(log)`**
  - Optionally prints debug output.
  - Uses `log.plain` (no colors).
  - Calls `this.#console[log.method]` with `[ log.plain, ...log.args ]` if that method exists; otherwise falls back to `.log`.

---

### 8.4 WorkerDestination

**File:** `logger/destination/WorkerDestination.js`  
**Base:** `Destination`  
**Type:** `'worker'`

Dispatches logs to a Node.js `Worker` thread for out‑of‑process handling.

#### Constructor

- **`new WorkerDestination({ name='worker-destination', config={ workerOptions: {}, file: '' } } = {})`**
  - Calls `super`.
  - Sets `this.name`.
  - If `config.file` is provided:
    - Creates a `Worker` with `config.file` and `config.workerOptions`.
    - Subscribes to:
      - `online`, `connection`, `message`, `messageerror`, `error`, `close`.
    - Event handlers are currently stubs meant for extension.

#### Handling

- **`handle(data)`**
  - Posts a JSON string (`JSON.stringify(data)`) to the worker via `this.#worker.postMessage`.

Used when you want to process logs asynchronously or in another process.

---

### 8.5 KafkaDestination

**File:** `logger/destination/KafkaDestination.js`  
**Base:** `Destination`  
**Type:** `'kafka'`

Sends error and warning logs to Kafka, with optional encryption and fallback persistence on failure.

#### Constructor

- **`new KafkaDestination(options = {})`**
  - Calls `super`.
  - Reads `options.enabled` to determine whether the destination is active.
  - If enabled, calls `#createLoggerProducer()` to initialize a shared Kafka producer in `global.kafka.LoggerProducer`.

#### Producer initialization

- **`#createLoggerProducer()`** (async)
  - Ensures `global.kafka` and `global.kafka.LoggerProducer` exist.
  - Uses:
    - `process.env.LOGGER_ENV`
    - `process.env['LOGGER_MESSAGE_SERVERS_' + ENV]`
    - `process.env['LOGGER_USE_SSL_' + ENV]`
  - Creates a `KafkaClient('LoggerProducer', [brokers])` and calls `setClientConfig`.
  - Stores the client on `global.kafka.LoggerProducer`.

#### Handling

- **`handle(data)`** (async)
  - Only runs if destination was constructed with `enabled: true`.
  - Uses `data.plain` as `logMsg`.
  - Builds `keyString` from `process.env.SERVICE_NAME` or `'DevApplication'`.
  - For `level` in `['ERROR', 'WARN']` and non‑empty `logMsg`:
    - Optionally encrypts `logMsg` using `Encryption.encrypt` if `LOGGER_ENCRYPT_<ENV>` is truthy.
    - Appends level/logger/timestamp to `keyString`; falls back to a random UUID if empty.
    - Sends a Kafka message:
      - `key: keyString`
      - `value: JSON.stringify(logMsg)`
      - topic from `process.env['LOGGER_TOPIC_NAME_' + ENV]`
  - On error, calls **`saveLoggingSendFail(loggingObj, error)`**.

- **`saveLoggingSendFail(loggingObj={}, error)`** (async)
  - Builds an object with:
    - `send_to_server`, `ip_address`, `logging_obj`, `error_message`.
  - Uses a `loggingSendFails` service (`lsfService`) to persist the failure with `user: 'SYSTEM'`.
  - On failure, logs via `Log.error(e)` (from `../../log/Log`).

---

# `logger/index` exports

**File:** `logger/index.js`

Re-exports key logging components:

- **`exports.Log`** – `./Log.js`
- **`exports.Logger`** – `./Logger.js`
- **`exports.WatchedFile`** – `./WatchedFile.js`
- **`exports.StreamCollector`** – `./StreamCollector.js`
- **`exports.destination`** – `./destination` (index of destination types)
- **`exports.Destination`**, **`exports.ConsoleDestination`**, **`exports.WorkerDestination`** – direct exports for core destinations

---

# Summary

| Export / Module                          | Purpose |
|-----------------------------------------|---------|
| **`log/Log`**                           | Simple ANSI‑colored console logging helpers, including route logger and banners. |
| **`logger/Color` / `logger/Colors`**    | Centralized ANSI color definitions and level → color mapping. |
| **`logger/util`**                       | System info, config watch/merge, debug utilities, and object diff helpers. |
| **`logger/WatchedFile`**                | Wraps a file with read/write and change events. |
| **`logger/StreamCollector`**            | Intercepts writes to a stream (stdout/stderr) for capture while still forwarding. |
| **`logger/Log`**                        | Structured log entry with metadata, ANSI and plain representations, and JSON serialization. |
| **`logger/Logger`**                     | Main logging façade with levels, filters, transformers, destinations, and optional JSON config file integration. |
| **`Destination`**                       | Base class for destinations (filters, transformers, config). |
| **`ConsoleDestination`**                | Writes colored log lines to stdout/stderr using `console.Console`. |
| **`FileDestination`**                   | Writes plain log lines to a file with rotation by age/size. |
| **`WorkerDestination`**                 | Sends logs to a Node worker thread for asynchronous handling. |
| **`KafkaDestination`**                  | Publishes error/warn logs to Kafka, with encryption and persistence on failure. |
| **`logger/index`**                      | Aggregates exports for logger, log, utilities, and destinations. |
