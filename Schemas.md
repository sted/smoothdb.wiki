Following the PostgREST approach, SmoothDB allows you to specify which schema to use on a per-call basis via headers:

 * **`Accept-Profile`** for GET and HEAD requests
 * **`Content-Profile`** for POST, PUT, PATCH, and DELETE requests

If a schema is not specified, SmoothDB defaults to the first schema configured in **`Database.SchemaSearchPath`**.

> Similarly, PostgREST defaults to the first schema configured in `dbschemas`.

Since SmoothDB also supports administering databases with DDL commands, this schema selection logic will apply to those commands as well. Work is currently in progress to fully implement this feature.