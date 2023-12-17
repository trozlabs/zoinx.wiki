## Environments & AppConfig
Zoinx has a built-in application configuration. AppConfig.js is used to set up specific needs for any application. It by default uses the .env file to set up environment variables.

The app.js, AppConfig.js, .env, .env.local files are created for the developer when using the npx installation option.

In modern applications, most environment variables are defined either as secrets or public variables stored in cloud provider systems. This isn't required and can also make development more complicated. It is for these reasons, Zoinx supports environment variable files.

In app.js, there is a block to use AppConfig and this is where to define which env file should be used. If none are specified, the .env is used by default.
```js
AppConfig.initConfig(
    // '.env',          // default file loaded
    // '.env.local'
    // '.env.test',
    // '.env.dev',
);
```

<a name="envs-default"></a>
### Default env
.env is the default environment variable file. These values are primarily used to ensure a working application in the Docker containers.<br/>
.env is also used by default by the CLIs provided with Zoinx.<br/>
The two CLI options using the .env file:
```bash
npm run zoinxcli
npm run zoinxcli-usedb
```

<a name="envs-local"></a>
### Local env
.env.local is very similar but is used to allow the NodeJS application to be run outside the Docker container. It is usually faster and more efficient to run the application within IntelliJ or VSCode or the IDE of choice and the references to the Mongo and Kafka containers are different.<br/>
.env.local is also used by the CLIs provided with Zoinx but must be called by separate switches.<br/>
The two CLI options using the .env.local file:
```bash
npm run zoinxcli-localenv
npm run zoinxcli-localenv-usedb
```