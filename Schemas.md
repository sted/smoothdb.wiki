Following the PostgREST approach, SmoothDB allows you to specify which schema to use on a per-call basis via headers:

 * **`Accept-Profile`** for GET and HEAD requests
 * **`Content-Profile`** for POST, PUT, PATCH, and DELETE requests

If a schema is not specified, SmoothDB defaults to the first schema configured in **`Database.SchemaSearchPath`**.

> Similarly, PostgREST defaults to the first schema configured in `dbschemas`.

Since SmoothDB also supports administering databases with DDL commands, this schema selection logic will apply to those commands as well. Work is currently in progress to fully implement this feature.

## Schemas for DDL commands

Until version 0.2.6 smoothdb used to accept a *full table name* in most of its DDL commands, that is a table name with the optional schema name, using the classic SQL format <schema>.<table> (and <schema>.<function>, etc).

In the current revision, the schema name has been added in all the database structures, to have an explicit schema.

Furthermore the DLL requests, like normal requests, are now accepting the schema using the Accept-Profile and Content-Profile.

A couple of examples:

* **CreateTable** will consider the field in the struct, the profile header and the default schema, in this order.
* **UpdateTable**, which does not have an inpout struct, will consider the profile header and the default schema, in this order.

