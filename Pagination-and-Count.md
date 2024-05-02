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
HTTP/1.1 206 OK
Range-Unit: items
Content-Range: 30-44/*
```

It is possible to ask for open ranges like `Range: 10-`

Here we collect some comments, issues and implementation notes related to pagination, count and range headers. 
SmoothDB is not yet following in a strict way these notes.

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

## Content-Range header

In [Content-Range for INSERTs and UPDATEs](https://github.com/PostgREST/postgrest/issues/1089) I have reported some inconsistencies in the management of the header in response to POST and PATCH calls. On the other hand, the Content-Range header, as stated in RFC 7233, is only a feature of special partial responses, which are indicated by the status code 206 (Partial Content), which in turn can’t happen unless the request has a Range. So we should emit Content-Range on GET calls only.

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

PostgREST currently allows mixing of limit&offset with the Range heades, as noted in [Proposal to stop mixing limit and offset with the Range header #3007](https://github.com/PostgREST/postgrest/issues/3007).

One could specify the offset with the first number in the range header and the limit with the query parameter.

Despite this, the Range header ultimately takes precedence over limit&offset query parameters.

The proposal in the issue #3007 suggests considering the Range header post hoc, after potentially partitioning the call with limit and offset: 

> The selected resource will now include limits and offsets, so the Range values will apply over that selected resource, e.g. this query:
>
> ```curl "http://localhost:3000/projects?select=id,name&offset=1" -H "Range: 1-"```
>
> Will no longer return
>
> ```
> [{"id":2,"name":"Windows 10"},
>  {"id":3,"name":"IOS"},
>  {"id":4,"name":"OSX"},
>  {"id":5,"name":"Orphan"}]
> ```
>
> Instead, it will show:
>
> ```
> [{"id":3,"name":"IOS"},
>  {"id":4,"name":"OSX"},
>  {"id":5,"name":"Orphan"}]
> ```
>
> It does not mix offset=1 with Range: 1-, it applies the
> offset first and then the first position range value over the already offset query.

[This comment](https://github.com/PostgREST/postgrest/issues/3007#issuecomment-1766266179) summarizes why this proposal seems to be moving in the right direction:

> "Changing the URL actually changes the requested resource ("a list of 3" is a different thing from "a list of 5"), but using Range headers just "browses through the same resource"

## Pagination implementation

Pagination can be *easily* implemented using LIMIT and OFFSET directly in the produced SQL and this is also what PostgREST does.

`limit` and `offset` query parameters are reflected exacly *as is* in the query language:

```
OFFSET := offset 

LIMIT  := limit
```

The Range header (\<RangeMin\>:\<RangeMax\>) is translated as 

```
OFFSET := RangeMin 

LIMIT  := RangeMax - RangeMin + 1
```

Currently SmoothDB gives precedence to the Range header. When the proposal from the previous paragraph is implemented, it will calculate the parameters like this:

```
OFFSET := offset + RangeMin

LIMIT  := RangeMax - (offset + RangeMin) + 1
```

with the constraint LIMIT >= 0

## Count

PostgREST documentation defines Count as follows

> In order to obtain the total size of the table (such as when rendering the last page link in a pagination control), you can specify a Prefer: count=<value> header. The values can be exact, planned and estimated.

From simple experiments, however, it turns out that the count is used to discover the number of elements that the query would return if it did not have limit, offset and Range header.

If we consider, as we did in the paragraph 'Mixing limit and offset with the Range header', that the query parameters `limit` and `offset` contribute to defining the resource, and that the Range header is what defines the partition (the Partial Content), then one might also come to think that the count is relative to the GET call including limit and offset. 
If this was the case, the standard way to do pagination would be through the Range header, in order to get the real total count.

The count is returned as the last number in the Content-Range response header:

```http
HTTP/1.1 206 OK
Range-Unit: items
Content-Range: 0-99/1000
```

If the count is not explicitely requested an asterisk '*' is returned:

```http
HTTP/1.1 200 OK
Range-Unit: items
Content-Range: 0-99/*
```

Note that here the returned status would be 200 instead of 206, because the total count is not known and so the server cannot discern if this is a partial response.

## Count implementation

PostgREST implements three ways to get a count: exact, planned and estimated. Planned and estimated counts are used to get faster responses, at the expense of precision. For now, we will consider just count=exact.

If there is no limit, offset or Range, the count can be implemented just counting the returned rows.

> PostgREST implementation of the count feature is complicated by the fact that it transforms the result of a query into JSON on the PostgreSQL side. SmoothDB, on the other hand, translates the result into JSON internally and this normally makes it easier to know the number of elements in the response.

If there is no OFFSET (or OFFSET is 0) and LIMIT is not 0, the count can be calculated with a query like

```sql
SELECT *, COUNT(*) OVER() AS _count FROM table WHERE ... LIMIT ...
```

If the previous contraints are not valid, meaning if the query might not return any rows, then it is necessary to create a more complex and general query, such as:

```sql
WITH Total AS (
    SELECT COUNT(*) AS _count
    FROM table
),
Data AS (
    SELECT *
    FROM table
    LIMIT 10 OFFSET 1000
),
PseudoRow AS (
    SELECT 1 AS Dummy -- This CTE creates a single dummy row
)
SELECT 
    d.*, 
    t._count
FROM PseudoRow
CROSS JOIN Total t
LEFT JOIN Data d ON true; -- Left join ensures all data or nulls are returned
```

## Partial Content

The rules to return 206 Partial Content:

* `GET` method (in doubt for `HEAD`)
* A `Range` header (and not with just offset or limit)
* A `Prefer: count=exact` header (and planned or estimated)
* RangeMax - RangeMin + 1 < count
