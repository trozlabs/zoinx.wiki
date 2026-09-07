# Overview
To generate code templates, the ZoinxCLI can be run by using the node script:

```bash
npm run zoinxcli
```

Template generator will create 1 to 6 files for an entity or a feature
depending on configuration. The files created are:

1. ${\textsf{\color{orange}index.js}}$ - Used by express to define API routes is also used to define subroutes
2. ${\textsf{\color{orange}route.js}}$ - Used to setup the relationship between controllers, services and domains and will likely not be modified. (might be hidden in future versions)
3. ${\textsf{\color{orange}service.js}}$ - Used to contain actual logic and operations that can
   range from simple CRUD to related Domain or more complex
   hybrid operations across services or to remote services. These are meant to be the organizing functionality and/or internal orchestration
4. ${\textsf{\color{orange}domain.js}}$ - Used to define the Schema used in Mongo to store data
   into collections. Domains are not strictly needed for
   services to be functional and are NOT present when creating Features
5. ${\textsf{\color{orange}controller.js}}$ - Used to define the actual endpoints, their method and
   the function that handles the incoming request. These methods are generally
   used to verify incoming data and access perms then pass the request and
   needed data to the service class. Role based controls are placed on each defined endpoint.
6. ${\textsf{\color{orange}static.js}}$ - Used to define static methods that are specific to the Entity or Feature or Integration


</br>The CLI will provide a prompt in the command line where the following example
commands can be run.

> [!note] 
> `--entity` and `--feature` work in nearly identical manners. Feature differences will be noted i.e. Features NOT having a domain class.</br></br>

<a name="code-gen-ex"></a>

# Code Generating Examples
```js
create --entity={"name": "newEntity", "className": "NewEntity", "schemaName": "test.newEntity"}
```

This line will create all 6 entity files with the supplied names, `name`
and `schemaName` are required for generating an Entity. `className` is
optional but will be set using `name` if absent.

    entities/
    ├── newEntity/
    │   ├── domain.js
    │   ├── index.js
    │   ├── route.js
    │   ├── service.js
    │   ├── controller.js
    │   └── statics.js


```js
create --entity={"name": "newEntity", "className": "NewEntity", "schemaName": "test.newEntity", "overwrite":"true"}
```

This line will overwrite all 6 existing files if the Entity already exists.
If the first command is run twice, it will state it already exists and
`overwrite` will need to be provided.<br/><br/>

```js
create --entity={"name": "newEntity", "className": "NewEntity", "schemaName": "test.newEntity", "only": "index"}
```

This line will ONLY generate the `index` file for a specified Entity or
Feature. Add `"overwrite":"true"` to overwrite the single file.<br/><br/>

```js
create --entity={"name": "newEntity", "className": "NewEntity", "schemaName": "test.newEntity", "exclude": ["domain","service"]}
```

This line will create all files NOT mentioned in the `exclude` array.
Add `"overwrite":"true"` to overwrite the generated files.<br/><br/>


```js
create --feature={"name": "newFeature", "className": "NewFeature"}
```
This line is an explicit example for creating a Feature and will create the structure below.

    features/
    ├── newFeature/
    │   ├── index.js
    │   ├── route.js
    │   ├── service.js
    │   ├── controller.js
    │   └── statics.js