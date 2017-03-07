In previous page we show you how to insert a record. What is a dataset? Is just a bunch of records that need to be in the same structure to pass the validation models implemmented before.

There is 2 ways to import a dataset into a specific collection. The first one is when you have a previous dataset obtained from another mongoDB instance (i. e., we need to restore a previous backup of database(s) from mongo). The second way is when you are using your own dataset to upload information to a collection.

To restore a database you can use the next sentence (being in the father folder of a dump):

> mongorestore --host YOUR_HOST --port YOUR_PORT --db YOUR_DESTINATION_DB --collection YOUR_DESTINATION_COLLECTION

To import a dataset you, first at all, must be sure that all the fields are in correct way according to the data validation model for your collection, and then type:

> mongoimport --type YOUR_FILE_TYPE --file YOUR_FILE_NAME --db YOUR_DESTINATION_DB --collection YOUR_DESTINATION_COLLECTION --headerline 

For deeper knowledge of how to import different types of dataset (CSV, TSV, JSON), please refer to:
https://docs.mongodb.com/manual/reference/program/mongoimport/
