## Overview

The Zoinx core provides:

- **Service** – Business-logic layer that wraps a **Domain** (MongoDB/Mongoose) and exposes CRUD and query operations with telemetry.
- **Controller** – HTTP layer that attaches **Route**s to a router, wraps handlers with **APIResponse**/error handling, and delegates to a **Service**.
- **Domain** – Data-access layer that maps Service calls to Mongoose models (find, save, remove, find/count/deleteMany/updateMany).
- **Route** / **RouteDef** – Declarative route configuration and loading of route modules.
- **APIError** / **APIResponse** / **ResponseObj** – Standard error and response shapes for REST APIs.
- **Model** – Base class for field-based data models (get/set, typing, JSON serialization).
- **AppCache** – In-memory cache (extends `node-cache`) with TTL and eviction.
- **SchemaOptions** – Default Mongoose schema options (timestamps, toJSON transform).

All of these are re-exported from `zoinx/src/core` (see `index.js`).

***

There are 3 core concepts in Zoinx framework: Entities & Features & Integrations.

These are in place to suggest how to organize an application and keep separation of concerns clean and easy to find. Entities & Features are the only areas used for defining external APIs. If an endpoint route is defined outside of these directories, Zoinx will not automatically pick them up and create the route.

All needed files to make a fully functional Entity or Feature are included in these folders. This means no bouncing around many locations to find the referenced classes/files. They are contained as a single unit and because of this organization, Entities can easily be copied and pasted between projects.

Integrations are different as they don't have a hard definition in the framework. They are meant to be standalone functionality the rest of the app can make use of. Integrations can be used within the services of Entities or Features or any other way that might be defined.

${\textsf{\color{orange}Entities}}$<br/>1-to-1 representation of a data collection in Mongo. It creates a fully enabled REST CRUD API with security applied.
For example: a user collection or single SQL table holding data defined in the domain file.

${\textsf{\color{lightblue}Features}}$<br/>REST APIs that make use of 1 or many Entities and/or Integrations. Features are where composite functionality is created.
They do NOT have a domain file as they are not responsible for the data store in and out.

${\textsf{\color{purple}Integrations}}$<br/>Where outside services, i.e. other microservices or outside 3rd party APIs, are integrated.
These don't have any template generators as they are completely custom to what is needed to accomplish define requirements.

![Entities Features Integrations](https://github.com/trozlabs/zoinx/blob/main/images/Entity-Feature-Integration.png)

## How to Use Entities
When creating a new entity, the framework will automatically create the files to enable API endpoints via controller, entity base routes (covered in more detail later), entity service, entity domain and entity statics used with the specified entity.

```js
create --entity={"name": "newEntity", "className": "NewEntity", "schemaName": "test.newEntity"}
```

When using the Zoinx CLI, this line will create all 6 entity files with the supplied names, `name` and `schemaName` are required for generating an Entity. `className` is optional but will be set using `name` if absent. `schemaName` is used to organize collections within Mongo and not specific to organization within the Zoinx application.

    entities/
    ├── newEntity/
    │   ├── domain.js
    │   ├── index.js
    │   ├── route.js
    │   ├── service.js
    │   ├── controller.js
    │   └── statics.js

***

### API Routes
All entity controllers come with 5 routes defined covering the 4 CRUD operations plus a `find` operation. Find supports filtering, sorting, paging, offsets and specified properties to return if provided. Find will supply all properties of the entity if no `select` query param is supplied. 

Within `index.js`, routes are defined and shouldn't be changed unless multiple routes are desired. The route shown below is the default manner they are defined and all other files, service, domain, etc., will need to be in the same folder as the `index.js` & `route.js`.
```js
let routes = {
    NewEntity: {
        base: '/newEntity',
        router: path.join(__dirname, './route'),
        enabled: true
    }
};
```

It is possible to define multiple routes within the `index.js` but the path structure will need to be produces within the file/directory structure. 
```js
let routes = {
    NewEntity: {
        base: '/newEntity',
        router: path.join(__dirname, './route'),
        enabled: true
    },
    NewEntitySubRoute: {
        base: '/newEntitySubRoute',
        router: path.join(__dirname, './newEntity/subRoute'),
        enabled: true
    }
};
```
This means a subsequent entity structure will need to reside within a `subRoute` directory that is within the `newEntity` folder. While this is possible, it is encouraged to NOT do this unless absolutely necessary. 

***

### Controllers
Controllers are used to define individual routes enabling CRUD operations and any other needed endpoints specific to the entity. Controllers should have no business logic other than validating input before using the coupled service. While it is possible to place business logic within the Controller, services are made for reused across the application where controllers are not.
> [!note]
There is more flexibility with **Features** which will be covered later in this doc. 

Plain configuration object for a single HTTP route.

**Properties (defaults)**

| Property | Default | Purpose |
|----------|--------|--------|
| **method** | `'get'` | HTTP method (e.g. get, post, put, delete). |
| **path** | `'/'` | API Path (e.g. `'/:id'`). |
| **handler** | `null` | Function or string name of Controller method. |
| **before** | `[]` | Middleware(s) run before the handler. |
| **after** | `[]` | Reserved. |
| **enabled** | `true` | Whether the route is active. |

**Constructor**
- **`constructor(config)`** – Overrides only the properties present in `config`; others keep class defaults.

```js
route = '/newEntity';
routes = [
    new Route({ method: 'get',      path: '/find',      before: [VerifyAuth],      handler: 'find' }),
    new Route({ method: 'get',      path: '/:id?',      before: [VerifyAuth],      handler: 'get' }),
    new Route({ method: 'put',      path: '/:id',       before: [VerifyAuth],      handler: 'put' }),
    new Route({ method: 'delete',   path: '/:id',       before: [VerifyAuth],      handler: 'delete' }),
    new Route({ method: 'post',     path: '/',          before: [VerifyAuth],      handler: 'post' })
]
```
The route lines shown above have 4 configuration properties.
* `method` : is the HTTP method for the path
* `path`   : is the URL path appended to the route. In this example: /newEntity/find
* `before` : is middleware that enforces RBAC security for that route endpoint. If no security is needed for that specific endpoint, remove the `before`. This does NOT removed the need to authenticate, it only addresses the endpoint authorization.
* `handler`: is the function within the class that handles the incoming requres.

It is possible to add any route needed and when the application starts, it will automatically create the route and the `routeRoles` needed to grant access to the route (security roles still need to be added separately covered in security).

> [!important]  
> There is currently an issue with GET methods. The workaround is to put any new GET methods before the GET method with `/:id?` that is defined by default.

***

### Services
Services are where all business logic should be placed. These services can be used throughout the application and while this portion is specific to entities that have API routes consuming them, APIs are just one possible use of a service. They can be used with the CLI interface or within features or integrations or in any other interface created. 

Services when used in conjunction with a domain, provide many pieces of functionality to interact with collections within Mongo. These methods/functions are included with a service when extended from the Service framework class. 
> [!note]
Features and Integrations do NOT have a domain and therefore don't extend from the Service class.


**Constructor**
- **`constructor(domainPath)`**  
  - `domainPath`: string path to a Domain class module (required and instantiated as `new Maindomain()`), or an existing Domain instance (object).  
  - Creates a logger and stores the domain.

**Properties**

- **`domain`** (getter) – The wrapped Domain instance.

**CRUD and query methods**

| Method | Purpose |
|--------|--------|
| **`get(id)`** | Get one record by id, or list (no id) via `domain.list().where()`. |
| **`save(body, session, id)`** | Create (no id) or update (with id). Requires `session.user` unless `RBA_ALLOW_NOAUTH` is set. Sets `created_user`/`updated_user`. |
| **`remove(id, session)`** | Delete one record by id. |
| **`getFindQueryParams(req)`** | Parse `req.query` into `{ filters, sorters, select, limit, offset }` using Zoinx `Filter`, `Sort`, `SelectInclude`. Requires at least `fields` or `filters`. Default `limit` 1000, `offset` 0. Throws **APIError** 400 if invalid. |
| **`find(queryParams)`** | Run a find with filters, sort, select, limit, offset. |
| **`count(queryParams)`** | Same as find but returns `{ count }` from countDocuments. |
| **`distinctList(propName)`** | Distinct values for a property. |
| **`insertMany(rawObjects)`** | Bulk insert (ordered: false, populate: null). |
| **`updateMany(queryParams, updateValue)`** | Update many documents matching queryParams with `$set`. |
| **`deleteMany(queryParams)`** | Delete many matching queryParams. |

**Helpers**

- **`addFunctionMixin({}, ...mixins)`** – Attach functions as prototype methods (by `mixin.name`).
- **`createDomainObject(dataObj)`** – Build an object from `getDomainTemplate()` and overlay `dataObj`.
- **`getDomainTemplate()`** – Returns a default object from the domain’s Mongoose schema (property names and default types: string→'', number→0, object→{}, array→[], boolean→false; skips `created_user`/`updated_user`).

***

> **Function** $\textsf{\color{#ffda33}{get()}}$<br/>
> Retrieves a document based on ID provided

| Param | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | [x] |ID property of document in Mongo, same as the _id property |
||||
| return | object | |Will be undefined if nothing is found |

> $\textsf{\color{#ffda33}{Example Use}}$<br/>
> ```js
> newEntityService.get('681d431e613a6fd8616da522');
> ```

***

> **Function** $\textsf{\color{#ffda33}{save()}}$<br/>
> Saves the passed in JSON document to Mongo. If the ID is empty the document is created, if the ID is supplied the document is updated. If and ID is supplied and that doc can not be found, it will return undefined.

| Param | Type | Required | Description |
| --- | --- | --- | --- |
| `body` | object | [x] | JSON document to be saved |
| `session` | object | [x] | User session identifying who is making changes |
| `id` | string | [ ] | ID property of document in Mongo, same as the _id property |
||||
| return | object | |Will be undefined if nothing is found |

> $\textsf{\color{#ffda33}{Example Use}}$<br/>
> ```js
> newEntityService.save({
>         "first_name:": "Jimmy",
>         "last_name: "Jam"
>     }, {
>         "user": "Sam Iam (userId)",
>         "roles": [
>             "Special"
>         ]
>     });
> or
> newEntityService.save({
>         "first_name:": "Jimmy",
>         "last_name: "Jam"
>     }, {
>         "user": "Sam Iam (userId)",
>         "roles": [
>             "Special"
>         ]
>     },
>     '681d431e613a6fd8616da522'
> );
> ```
***

> **Function** $\textsf{\color{#ffda33}{remove()}}$<br/>
> Removes/deletes a document based on ID provided

| Param | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | [x] |ID property of document in Mongo, same as the _id property |
| `session` | object | [x] | User session identifying who is making changes |
||||
| return | object | | |

> $\textsf{\color{#ffda33}{Example Use}}$<br/>
> ```js
> newEntityService.remove('681d431e613a6fd8616da522', {
>         "user": "Sam Iam (userId)",
>         "roles": [
>             "Special"
>         ]
>     }
> );
> ```
***

> **Function** $\textsf{\color{#ffda33}{getFindQueryParams()}}$<br/>
> Fills Mongo query options from Request query params: filters, sorting, limit, offset, select(covered later in doc).

| Param | Type | Required | Description |
| --- | --- | --- | --- |
| `req` | object | [x] | Requst object provided from ExpressJS |
||||
| return | object | | |

> $\textsf{\color{#ffda33}{Example Use}}$<br/>
> ```js
> newEntityService.getFindQueryParams(`request object`);
> ```
***

> **Function** $\textsf{\color{#ffda33}{find()}}$<br/>
> Finds documents with selection criteria, paging controls

| Param | Type | Required | Description |
| --- | --- | --- | --- |
| `queryParams` | object | [x] | Object containing: filters, sorting, limit, offset, select |
||||
| return | [records] | | |

> $\textsf{\color{#ffda33}{Example Use}}$<br/>
> ```js
> newEntityService.find({"filters": {}, "sort": {}, "limit": 10, "offset": 0, "select": {}});
> ```
***

> **Function** $\textsf{\color{#ffda33}{count()}}$<br/>
> Counts documents with selection criteria similar to find.

| Param | Type | Required | Description |
| --- | --- | --- | --- |
| `queryParams` | object | [x] | Object containing: filters, sorting, limit, offset, select |
||||
| return | number | | |

> $\textsf{\color{#ffda33}{Example Use}}$<br/>
> ```js
> newEntityService.count({"filters": {}, "sort": {}, "limit": 10, "offset": 0, "select": {}});
> ```
***

> **Function** $\textsf{\color{#ffda33}{distinctList()}}$<br/>
> Get a distinct list of values for the specified property name.

| Param | Type | Required | Description |
| --- | --- | --- | --- |
| `propName` | string | [x] | Name of the property get a unique list of |
||||
| return | [Object] | | |

> $\textsf{\color{#ffda33}{Example Use}}$<br/>
> ```js
> newEntityService.distinctList('propertyName');
> ```
***

> **Function** $\textsf{\color{#ffda33}{insertMany()}}$<br/>
> Takes an array of object the domain will take and batch insert into the Mongo DB.

| Param | Type | Required | Description |
| --- | --- | --- | --- |
| `rawObjects` | [objects] | [x] | Array of objects that should be based on the domain model. |
||||
| return | [Object] | | |

> $\textsf{\color{#ffda33}{Example Use}}$<br/>
> ```js
> newEntityService.insertMany([{name: "Jimmy"},{name: "John"}]);
> ```
***

> **Function** $\textsf{\color{#ffda33}{updateMany()}}$<br/>
> Takes an array of object the domain will take and batch insert into the Mongo DB.

| Param | Type | Required | Description |
| --- | --- | --- | --- |
| `queryParams` | object | [x] | Object containing filters, used to find the records to update. If no valid filter is provide, it will return nothing |
| `updateValue` | any | [x] | The value to be saved to all documents found with queryParams. The value can be any data type |
||||
| return | [Object] | | |

> $\textsf{\color{#ffda33}{Example Use}}$<br/>
> ```js
> newEntityService.updateMany({"filters": {}}, "James");
> ```
***

> **Function** $\textsf{\color{#ffda33}{deleteMany()}}$<br/>
> Takes a filter used to find records that need to be deleted. 

| Param | Type | Required | Description |
| --- | --- | --- | --- |
| `queryParams` | object | [x] | Object containing filters, used to find the records to be deleted |
||||
| return | [Object] | | |

> $\textsf{\color{#ffda33}{Example Use}}$<br/>
> ```js
> newEntityService.deleteMany({"filters": {}});
> ```
***

> **Function** $\textsf{\color{#ffda33}{createDomainObject()}}$<br/>
> This creates an object defined in the domain class. Properties in the object must match the properties in the domain to ensure correct mapping and assignment.

| Param | Type | Required | Description |
| --- | --- | --- | --- |
| `dataObj` | object | [x] | Object that contains properties to be placed into the domain model |
||||
| return | object | | |

> $\textsf{\color{#ffda33}{Example Use}}$<br/>
> ```js
> newEntityService.createDomainObject({});
> ```
***

> **Function** $\textsf{\color{#ffda33}{getDomainTemplate()}}$<br/>
> Provides an object with empty values based on the domain definition.

| Param | Type | Required | Description |
| --- | --- | --- | --- |
||||
| return | object | | |

> $\textsf{\color{#ffda33}{Example Use}}$<br/>
> ```js
> newEntityService.getDomainTemplate();
> ```

***
### Domain
Domains are the core of how the data store, Mongo, is used and defined. The generated domain file has created and updated timestamps, 2 properties for created by and updated by and `_id` is included by default. All other properties/fields, indices, aggregates, etc. will need to be defined by the developer

**File:** `Domain.js`

Domain wraps a single Mongoose model and implements get/list/find/save/remove and bulk operations. Used by **Service**.

**Constructor**
- **`constructor(Domain)`** – `Domain` is the Mongoose model (schema) class.

**Read / list**
- **`get(id)`** – `this.#Domain.findById(id).select('-__v')`. Sets a telemetry event.
- **`list()`** – `this.#Domain.find().select('-__v')`. Sets a telemetry event.

**Query**
- **`find(queryParams, count, deleteMany, updateMany)`**  
  - `queryParams`: `{ filters, sorters, select, limit, offset }`.  
  - Applies sort, skip(offset), limit (default 500), select.  
  - **filters**: Supports numeric operators (=, !=, >, <, >=, <=), date (and `between`), and generic (in, !in, between, regex, equals).  
  - If `count` true: uses `countDocuments()`.  
  - If `deleteMany` true: uses `deleteMany()`.  
  - If `updateMany` true: returns the query (for chaining `.updateMany(updateValue)`).  
  - Otherwise returns `thisMdl.exec()`.

**Write**
- **`save(doc, id)`** – Update by id (with `__v` increment) or insert new document (assigns `_id`).
- **`remove(id)`** – `findByIdAndDelete(id)`.
- **`insertMany(rawObjects)`** – Mongoose `insertMany`.
- **`updateMany(filters, updateValue)`** – Builds find with filters then `.updateMany(updateValue)`.

**Telemetry**
- **`telemetryEvent`** (getter) – Last set telemetry event for the current operation.

***

### Model

**File:** `Model.js`

Base class for field-based models (e.g. forms or DTOs). Uses a **`fields`** array (expected to be defined by subclasses) and provides get/set, type coercion, defaults, and JSON output.

**Constructor / init**
- **`constructor()`** – No-arg.
- **`init(jsonInputObj)`** – If `jsonInputObj` is provided, calls `setFieldsFromObject`; else sets `id` to `randomUUID()` for the field named `'id'`. Then updates internal field names.

**Field access**
- **`get(fieldName)`** – Returns value; applies default from field config if value empty/undefined.
- **`set(fieldName, value)`** – Sets value with type coercion and default handling.
- **`getValueDataTyped(type, value)`** – Coerces by type: int, float, array, object, date, boolean.
- **`getFieldDefaultValue(field, value)`** – Returns `field.defaultValue` (or result of default function) when value is null/undefined/NaN.

**Output and metadata**
- **`getData()`**, **`toJsonObj()`**, **`get json`** – All return the internal JSON representation of fields.
- **`getFields(includeEmpty)`** – Returns all fields or only non-empty (by value).
- **`getFieldNames()`** – Array of field names.
- **`getModelType()`** – `this.constructor.name`.

**Property**
- **`fields`** – Array (or list) of field definitions (name, type, value, defaultValue, etc.). Subclasses populate this.


***

### Available with all 3 core concepts

#### APIError

**File:** `APIError.js`  
**Base:** `Error`

Standard HTTP error for APIs. Uses Zoinx **HTTPStatus** enum for status codes and messages.

**Constructor**
- **`constructor(statusCode, userMessage, errorMessage)`**  
  - `statusCode`: HTTP status code (e.g. 400, 404, 501).  
  - `userMessage`: message for the client.  
  - `errorMessage`: optional; defaults to `userMessage` (used for `super()`).

Sets **summary** by range: 1xx “Hold on”, 2xx “Here you go”, 3xx “Go away”, 4xx “You messed up”, 5xx “Server messed up”.

**Properties**
- **statusCode**, **statusMessage**, **userMessage**, **summary**

**Method**
- **`toJSON()`** – Returns `{ statusCode, statusMessage, userMessage }`.

***

#### APIResponse

**File:** `APIResponse.js`

Standard response container for controller handlers. Data and errors are stored as arrays; single values are normalized to one-element arrays.

**Constructor**
- **`constructor()`** – Sets `hostname` (os.hostname()), `status` 200.

**Properties (public)**
- **hostname**, **statusCode**, **statusMessage**, **dataCount**, **errorCount**, **messageCount**, **srvInstance**

**Setters / getters**
- **`status`** – Setter sets `statusCode` and `statusMessage` (from **HTTPStatus**). Getter returns `{ statusCode, statusMessage }`.
- **`data`** – Setter appends to internal data array and sets `dataCount`. Getter returns the array.
- **`error`** – Setter appends to internal error array and sets `errorCount`. Getter returns first error’s `message` (or '').
- **`message`** – Setter appends to internal message array. Getter returns internal data (note: possible bug vs. “message” semantics).

**Methods**
- **`clear(prop)`** – Clears private property by name (e.g. `'data'`).
- **`toString()`** / **`toJSON()`** – Serialize to object with hostname, statusCode, statusMessage, errors, dataCount, data. Controller uses `toJSON()` for `res.send()`.

***

#### ResponseObj

**File:** `ResponseObj.js`

Static helpers for building JSON response objects (alternative to **APIResponse** when you want a plain object).

**Static methods**
| Method | Purpose |
|--------|--------|
| **`getJson(data, statusMsg, statusCode, serverInstance, errors)`** | Builds `{ statusCode, statusMsg, dataCount, data, svrInstance }`; adds `errorCount` and `errors` if provided. Normalizes data/errors to arrays. |
| **`getJsonMsgOnly(statusMsg, statusCode, errors)`** | Same shape with `dataCount: 0`, `data: []`. |
| **`getJsonExMsg(exception, statusCode)`** | Response object with status and message from exception (message or string). |
| **`omitProperties(objectList, subDoc, removeProps)`** | Returns list or single object with specified keys omitted; optional `subDoc` to take one sub-document. |

***

#### AppCache

**File:** `AppCache.js`  
**Base:** `NodeCache` (node-cache)

In-memory cache with TTL. Extends **NodeCache** and keeps an internal time map for eviction order.

**Constructor**
- **`constructor(configObj)`** – Passes config to NodeCache; subscribes to `del`, `expired`, `flush` to keep internal map in sync.

**Methods**
- **`getEntry(key)`** – `this.get(key)`.
- **`setEntry(key, value, ttl)`** – `this.set(key, value, ttl)`. On set failure (e.g. full), evicts oldest entry (by internal time map) and retries.
- **`delEntry(key)`** – `this.del(key)`.

***

#### SchemaOptions

**File:** `SchemaOptions.js`  
**Export:** Class named `SchemaOptionsDefault` (exported as `SchemaOptions` from core index)

Default Mongoose schema options for Zoinx entities.

**Static properties**
- **`timestamps`** – `{ createdAt: 'created_at', updatedAt: 'updated_at' }`.
- **`toJSON`** – `{ virtuals: true, versionKey: false, transform }` where transform renames `_id` to `id` and deletes `_id`.

Use as base options when defining Mongoose schemas so all entities share the same timestamp names and JSON shape.


***

## How to Use Features
Features are designed to the be orchestration arm of the framework. They are NOT meant to save data to the data store as Entities do but rather when and how the entities are used along with any desired business logic stretching across multiple domains. Organizing persistence functionality allows Entity service reuse across the application/service in development.

Features have all the same functionality as an Entity without any backing domain or model object. It is certainly allowed to create models not used with domains but models addressed in this page/context are to be used with Domains.

***

## How to Use Integrations
Integrations are only an organizational folder to place functionality for integrating with services outside the application/service being developed. Any other folders are allowed and ignored so place any needed functionality separate from Entities and Features. 

***

## Summary

| Export | Purpose |
|--------|--------|
| **Service** | Business layer over a Domain; CRUD, find/count, bulk ops, telemetry. |
| **Controller** | Registers Route(s), wraps handlers with APIResponse/telemetry, sends JSON. |
| **Domain** | Mongoose model wrapper: get, list, find, save, remove, insertMany, updateMany. |
| **Route** | Config for one HTTP route (method, path, handler, before, enabled). |
| **APIError** | HTTP error with statusCode, statusMessage, userMessage, toJSON. |
| **APIResponse** | Response object with status, data, error, message; toJSON for sending. |
| **ResponseObj** | Static helpers to build JSON response objects or strip properties. |
| **Model** | Base for field-based models (get/set, types, defaults, JSON). |
| **AppCache** | NodeCache with getEntry/setEntry/delEntry and TTL/eviction. |
| **SchemaOptions** | Default Mongoose timestamps and toJSON (id, no versionKey). |

For testing of Zoinx-wrapped code, see Testing Framework.

