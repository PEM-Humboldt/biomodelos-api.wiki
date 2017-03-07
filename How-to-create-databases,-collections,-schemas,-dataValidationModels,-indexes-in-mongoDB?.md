Right now, we will work just with mongoDB.

To invoke an instance of mongo, type in the terminal of your Ubuntu (in the rest of the wiki we will use the term "terminal" to make reference to the command line interface of the operative system, and the term "shell" to make reference a mongo instance terminal):

> mongo

The interface will change. (We are now in the mongo shell, not in the OS terminal, please take this in mind).

How to create a new database?

> use MY_DATABASE

> $switched to MY_DATABASE

How I know in which database Im currently working?

> db

> $MY_DATABASE

Right now, you can take a look for the file server.js. You will see that the pointing address for the database is in the 8 line (mongose.connect). Editing this line you can connect a local or remote database, use the standard port (27017) or other as you need, and the name of the required database.

How to create a collection (a collection is like the tables in a SQL database)? You can do that in 2 different ways:

> db.createCollection("MY_COLLECTION")

or

> db.MY_COLLECTION.insert({key_1: value:1,...key_n: value_n})

In the same server.js you will see (lines 11 to 16) we are invoking some files (model.js, record.js, specie.js) that are referencing specific collections inside the database.

In this moment we have the database and the 3 collections.

You can show the collections inside an specific database:

> use records

> $switched to records

> show collections

> $models

> $records

> $species

Now you can exit the shell by typing:

> exit

> $bye

The schemas for the collections (a schema is the structure of documents and how the application represents relationships between data) are located in the /models folder. You won't use those files directly, but when you start the application (in the OS shell, typing: node server.js), the API makes all the calls between the schemas and the database. As you can see in any of those files, each field (key) in the collection has a expected type, and even expected value. The sintaxis of every {key:value} pairs uses the JSON sintaxis (https://www.w3schools.com/js/js_json_syntax.asp).

A dataValidationModel (provides the capability to validate documents during updates and insertions. Validation rules are specified on a per-collection basis using the validator option, which takes a document that specifies the validation rules or expressions - https://docs.mongodb.com/manual/core/document-validation/) file, for every collection, is located at /dataValidationModels folder. We did make scripts to put the validationModels for every collection in a single command. For "install" the dataValidationModel, in the terminal (remind that terminal reffers to the OS terminal, and you must be in the /dataValidationModel folder) type:

> mongo DATA_VALIDATION_MODEL_NAME.js

mongoDB can run scripts too! That way, when you run the 3 scripts (1 for every correspondant collection) you will put strict validation for the insertion and update processes. What is strict validation? The document MUST approve all the conditions of the validation model to pass the process (that means, all the fields and the correspondant conditions; if you try to send an "unofficial" field, or an invalid type, or an invalid value the process will end in a failure of insertion/update).

An index allows mongoDB to handle more fast the documents on a key-basis search. The indexes can be single-field-index and compound-index. When you create a collection you have no indexes at all (except for the mongo_id which is incremental and unique for the collection to avoid collisions). You can edit the indexes that are located in the /indexMongoDB folder. Using the same sintax in the above process, you can run the indexes scripts just typing (remind to access from the terminal the folder ubication):

> mongo NAME_index.js

Right now, from zero, you have a database, 3 collections, validation models and indexes for each!

Are you tired of using shell command line? We recommend to download RoboMongo (we are using the RC 0.9 version). That way you will have a GUI for to interact with the mongoDB instance, not just shell commands).