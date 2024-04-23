**Pagination** is a way to partition the data returned by a query.

The **Count** is the total number of elements that a query would return without the partition.

SmoothDB, as usual, tries to be as compatible as possibile with PostgREST, which allows to request pagination in two ways:

* with `limit` and `offset` query parameters

```http
GET /people?limit=15&offset=30 HTTP/1.1
```

* with the Range header

```http
GET /people HTTP/1.1
Range-Unit: items
Range: 30-44
```

In both case the server will respond something like

```http
HTTP/1.1 200 OK
Range-Unit: items
Content-Range: 30-44/*
```
