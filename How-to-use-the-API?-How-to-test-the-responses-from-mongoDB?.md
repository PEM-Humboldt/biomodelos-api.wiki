Right now we have a complete database solution: a database motor (mongoDB), a database (MY_DATABASE), some collections (models, records and species collections). But... how can use the API to make calls to the database and receive the response (using the web services designed and developed for the API)?

Use the terminal, and acces the main folder (where server.js is located). Then type:

> node server.js

> $Escuchando en el puerto 4000

To test (you need to have test tools previously installed; in this case, a tool that can show us the fields of the response of the web service will be PostMan, a plugin for Chrome. You can use a rest-testing software too) you need to send a request, with some parameters and query-body using the sintaxis of the fields described in server.js

Example:

I want to obtain all the species in BioModelos (using REC1 web service, line 286).
You need to make the call this way:

In the address bar of PostMan (or your REST-tester) you need to type:

localhost:4000/BioModelos/species (in the case you are running the script locally, with the 4000 port as the gateway).

You will have a JSON response with all the species that belongs to the BioModelos database.

![PostMan response](https://docs.google.com/drawings/d/1EbR6waX9rLR3C5lz8HVGunw0foaMF91gqHPlfo6LflI/pub?w=960&h=720)