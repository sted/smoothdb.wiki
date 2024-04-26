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

It is possible to ask for open ranges like `Range: 10-`

In PostgREST 11.0.0 the behaviour of the Range header changed sligthly:
[Ignore Range header when the method is different than GET #2710](https://github.com/PostgREST/postgrest/pull/2710)
(Other methods should use the limit/offset query parameters for sub-ranges)

This is was done to comply with the [RFC9110](https://www.rfc-editor.org/rfc/rfc9110#section-14.2):
> A server MUST ignore a Range header field received with a request method that is unrecognized or for which range handling is not defined. For this specification, GET is the only method for which range handling is defined.
