Mockiato is comprised of 3 basic architectural components: a web-based user interface, a REST API for managing services, and a Mongo database.

**Web UI**

Mockiato provides a simple, intuitive interface for managing virtual services. Built on AngularJS, this single-page application acts as a client to a Mockiato server.

**REST API**

In Mockiato, virtual services are considered resources. A REST API is exposed to facilitate CRUD (create, read, update, delete) operations on these resources.

For more information on the methods available in the API, please see our Swagger documentation available with in application.

**NoSQL**

All of the data that comprises a virtual service (base path, request data, response data, etc.) is stored in a Mongo database.
Please see the next section for more information on the data models behind Mockiato.
<br><br><br>
![Mockiato Architecture](https://user-images.githubusercontent.com/42637261/70131135-ccd3bf00-16a7-11ea-8a77-619c737c10c9.png)
<br><br><br>
<u>[Back](https://github.com/Optum/mockiato/wiki/What-is-Mockiato%3F)</u>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<u>[Next](https://github.com/Optum/mockiato/wiki/datamodels)</u>