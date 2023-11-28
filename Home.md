## About Zoinx
A core vision for Zoinx is the ability to create REST API endpoints fully CRUD (Create, Read, Update, Delete) enabled and secure in minutes and fully instrumented.<br/>
The framework is primarily geared to creating event driven microservices. It is usable for any purpose desired as it's based on industry standard technology.

Why use Zoinx:
* Focus on what matters, business logic and not mundane details most applications need
* Easily add Entities and Features covered in more detail below
* Built in application telemetry
* Built in configuration based testing
* Built in configuration for role based security
* Event driven using Kafka by default
* Built in CLI

***

## Built With
Zoinx is based in **NodeJS** with **MongoDB** as the main datastore. It does not support using any SQL based datastore for the primary datastore. It is of course possible to add connectivity to any SQL datastore but that is a per-project decision.

Zoinx is event driven out of the box. To support an event driven architecture, Kafka is used to produce and consume messages. Kafka is more than pub/sub messaging but Zoinx does not dictate how it can be used but sets up the basic functionality inside of Docker.

***

## Optional Tools
- <a href="https://www.docker.com/products/docker-desktop/" target="_blank">Docker Desktop</a> Installer
- [Compass](https://www.mongodb.com/products/compass){:target="_blank"}: MongoDB Client
- [Insomnia](https://insomnia.rest/download) REST Client
- [Postman](https://www.postman.com/downloads/) REST Client
- [GIT](https://git-scm.com/downloads) Installer (windows will have GitBash Included)
- [GitHub Desktop](https://desktop.github.com/) Installer for Desktop Client
