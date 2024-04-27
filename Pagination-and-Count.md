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

## The Range header should be ignored for requests other than GET requests

In PostgREST 11.0.0 the behaviour of the Range header changed sligthly:
[Ignore Range header when the method is different than GET #2710](https://github.com/PostgREST/postgrest/pull/2710)
(Other methods should use the limit/offset query parameters for sub-ranges)

This is was done to comply with the [RFC9110](https://www.rfc-editor.org/rfc/rfc9110#section-14.2):
> A server MUST ignore a Range header field received with a request method that is unrecognized or for which range handling is not defined. For this specification, GET is the only method for which range handling is defined.

While it seems like the right thing ignoring the Range header for calls that modify the state, maybe the header could be considered for [HEAD](https://www.rfc-editor.org/rfc/rfc9110#section-9.3.2) calls:
> The server SHOULD send the same header fields in response to a HEAD request as it would have sent if the request method had been GET. 

However
> a server MAY omit header fields for which a value is determined only while generating the content.
[...]
These minor inconsistencies are considered preferable to generating and discarding the content for a HEAD request, since HEAD is usually requested for the sake of efficiency.

## Compliant Range and Content-Range format

Another thing that is noted in [Shortcomings in HTTP compliance](https://github.com/PostgREST/postgrest/issues/1089) is that instead of using the Range-Unit header, PostgREST should use:

```http
GET /people HTTP/1.1
Range: items=0-19

HTTP/1.1 206 Partial Content
Content-Range: items 0-19/*
```

as [commented by Roy Fielding (!)](https://github.com/PostgREST/postgrest/issues/1089#issuecomment-515184613)

## Mixing `limit` and `offset` with the Range header

PostgREST currently allows mixing of limit&offset with the Range heades, as noted in [Proposal to stop mixing limit and offset with the Range header](https://github.com/PostgREST/postgrest/issues/3007).

One could specify the offset with the first number in the range header and the limit with the query parameter.

The Range header has precedence, anyway.

