# Search API

<!-- MarkdownTOC -->

1. [Introduction](#introduction)
    1. [Location and version](#location-and-version)
1. [Sending requests to the API](#sending-requests-to-the-api)
    1. [Query object](#query-object)
        1. [Query string element `q`](#query-string-element-q)
        1. [Limit element `l`](#limit-element-l)
        1. [Cursor element `c`](#cursor-element-c)
        1. [Origin element `o`](#origin-element-o)
    1. [Search query strings](#search-query-strings)
        1. [Global full text search](#global-full-text-search)
        1. [Field-specific keyword search](#field-specific-keyword-search)
        1. [Spatial search](#spatial-search)
        1. [Combining operators](#combining-operators)
        1. [Further reading](#further-reading)
1. [Retrieving the response](#retrieving-the-response)
    1. [Response structure and fields](#response-structure-and-fields)
    1. [Retrieving large results](#retrieving-large-results)
        1. [Using the `c` cursor element](#using-the-c-cursor-element)
        1. [Using the `download` API](#using-the-download-api)

<!-- /MarkdownTOC -->




<a name="introduction"></a>
# Introduction

The `search` function of the VertNet API provides a simple way to access VertNet data programmatically. With appropriate API requests, you can easily automate searching for and retrieving custom data sets from VertNet.

This method returns its results as soon as they are available by wrapping matching VertNet records inside a JSON response object. Thus, calls to the search method are "blocking" in the sense that a response is not returned until the first records matching the search query have been retrieved.

<a name="location-and-version"></a>
## Location and version

See the [documentation home page](https://www.github.com/vertnet/api/wiki/) for information on the current URL to access the service.

<a name="sending-requests-to-the-api"></a>
# Sending requests to the API

Requests are made by building a **query object** (see below) and adding this as a parameter to the API's method's URL. This query object specifies the query parameters and provides some extra arguments for customizing the return values of the call.

As a simple example, the following request searches for all *Noturus placidus* records (the threatened [Neosho madtom catfish](http://en.wikipedia.org/wiki/Neosho_madtom)):

> [http://api-module.vertnet-portal.appspot.com/api/v1/search?q={"q":"noturus placidus"}](http://api-module.vertnet-portal.appspot.com/api/v1/search?q={%22q%22:%22noturus%20placidus%22})


<a name="query-object"></a>
## Query object

The query object is a JSON object that contains the parameters that define the query to be performed, the amount of records to return and other result features. This object is added at the end of the `search` method URL as the value of the `q` method argument, with a question mark `?` separating both entities. The above URL is an example of how to build a basic query. In that URL, the query object is everything between (and including) the curly braces:

```json
{"q": "noturus placidus"}
```

**IMPORTANT NOTE**: As you can see in the URL above, there are two different `q` values. The first one, `?q=` is the **query object** itself whereas the second one, `{"q":` is the **query string** element of the query object (see below). This distinction is important, since the query object should **never** be quoted and the query string should **always** be quoted.

The query object can have the following elements.

<a name="query-string-element-q"></a>
### Query string element `q`

The element that defines the query terms, the definition of the query, the records you want to retrieve. This is the most important element in the quey object and, therefore, is a mandatory element. Without it, the API call will fail. The query terms must be present as a single, quoted string. See the ["Search query string" section below](#search-query-strings) for more information on how to properly build this element and different options for more complex queries.

Example:

```json
{"q": "noturus placidus"}
```

<a name="limit-element-l"></a>
### Limit element `l`

An optional numeric value indicating the maximum amount of records to be returned. Performance depends heavily on this value as described in [Stucky 2014](https://github.com/VertNet/webapp/blob/master/docs/api_cnt_performance_analysis.pdf). There are two "special" values for this element: the optimum (and therefore default) value is 400, while the maximum value allowed by the API infrastructure is 1000. Any value higher than this will be silently replaced by 1000.

Example:

```json
{"q": "noturus placidus", "l": 20}
```

<a name="cursor-element-c"></a>
### Cursor element `c`

An optional string defining the cursor needed to retrieve the next "batch" of results. See the [using the `c` cursor element](#using-the-c-cursor-element) below for more information.

Example:

```json
{"q": "noturus placidus", "c": "False:CrEFCuYCCr4C9wAAABn_____jIGJmo2LkZqL0o..."}
```


<!-- <a name="sort-element-s"></a> -->
<!-- ### Sort element `s` -->



<a name="origin-element-o"></a>
### Origin element `o`

An optional string element declaring the application that made the call, useful for our usage logging systems. This is generally a developer-only element, and regular users can safely skip it.

If absent, queries will be logged in our system as generated by either the API (if used directly) or the data portal (if the query was made via this application).



<a name="search-query-strings"></a>
## Search query strings

As we have seen above, the query string is the value of the `q` element of the query object. A query string (also called search query) is just a string that contains at most 2000 Unicode characters. There are several ways in which you can refine a search to find exactly what you are looking for.

<a name="global-full-text-search"></a>
### Global full text search

This is the simplest search option. It provides a basic keyword search that looks for matching text anywhere in a record. The sample search above for "noturus placidus" is an example of a global full text search, it searches for and retrieves records with both terms "Noturus" and "placidus" in any field:

```json
{"q": "noturus placidus"}
```

Search terms are case insensitive in terms of the content they match (so using "notorus placidus" will retrieve the same results as "Notorus placidus" of "NOTORUS PLACIDUS"). As a slightly more complex example, to search for all records that contain "mvz" (the abbreviation for the [Museum of Vertebrate Zoology](http://mvz.berkeley.edu/)), "gymnogyps" (the genus of the rare [California condor](http://en.wikipedia.org/wiki/California_Condor)), and "california" anywhere in the record, you could use this query object:

```json
{"q": "mvz gymnogyps california"}
```

Looking for quoted content (like an exact set of terms) or punctuated values (like a URN) is a little tricky. You have to enclose the string you are looking for in escaped quotes (`\"` at the beginning and end of the term). For example, the following search object looks for any records that contain the exact string `urn:occurrence:Arctos:CUMV:Amph:14908:2243803`

```json
{"q":"\"urn:occurrence:Arctos:CUMV:Amph:14908:2243803\""}
```

while this one looks for records with "postcranial skeleton" exactly as they are shown here:

```json
{"q":"\"postcranial skeleton\""}
```

<a name="field-specific-keyword-search"></a>
### Field-specific keyword search

You can also limit keyword searches to match only specific values of Darwin Core terms. To do so, provide the name of the Darwin Core term immediately before the search text, in *lower-case* and separated by a colon (":"). For example, the previous query to retrieve records of the *Noturus placidus* would retrieve those records with these terms in the scientific name field, but also in the comment fields, or any other field. So, if we wanted to get only those records with genus *Noturus* and specific epithet *placidus*, we could use this query:

```json
{"q": "genus:noturus specificepithet:placidus"}
```

Or, suppose we already know the globally unique identifier for an occurrence record (`iptrecordid`), we could use this query:

```json
{"q": "iptrecordid:7108667e-1483-4d04-b204-6a44a73a5219"}
```

The following Darwin Core terms are indexed and available for searching:

* basisofrecord
* bed
* catalognumber
* class
* collectioncode
* continent
* coordinateuncertaintyinmeters
* country
* county
* day
* eventdate
* family
* fieldnumber
* formation
* genus
* geodeticdatum
* georeferencedby
* georeferenceverificationstatus
* group
* infraspecificepithet
* institutioncode
* island
* islandgroup
* kingdom
* lifestage
* locality
* member
* month
* municipality
* order
* phylum
* preparations
* recordedby
* recordnumber
* reproductivecondition
* scientificname
* sex
* specificepithet
* stateprovince
* typestatus
* vernacularname
* waterbody
* year

There are other terms that are not exactly aligned to pure DarwinCore standard terms but provide flexible search options:

* dctype: dcterms:type
* fossil: `true` if dwc:basisOfRecord is FossilSpecimen or collection is a paleo collection
* gbifdatasetid: dwc:datasetID
* gbifpublisherid: dwc:institutionID
* hashid: a value between 1 and 9999 (a way to distribute records in 10k bins)
* haslicense: `true` if dcterms:license or eml:intellectualRights has a license designated
* hastypestatus: `true` if dwc:typeStatus is populated
* iptlicense: eml:intellectualRights
* iptrecordid: dwc:occurrenceID
* lastindexed: dcterms:modified
* license: dcterms:license
* location: a Google GeoField of the dwc:decimalLatitude, dwc:decimalLongitude
* mappable: `true` if the record has valid dwc:decimalLatitude, dwc:decimalLongitude)
* media: `true` if the record has dwc:associatedMedia
* migrator: last processed date
* networks: one or more of MaNIS, ORNIS, HerpNET, FishNet, VertNet, Arctos or Paleo
* rank: a value between 1 and 12 (higher signifies a more complete record, these will show first on lists)
* tissue: `true` if the record has dwc:preparation that suggests tissue is available
* type: either specimen or observation
* verbatim_record: the whole records as published
* wascaptive: `true` if dwc:establishmentMeans or occurrenceRemarks suggests it was captive

**NOTE**: code to rank records can be found at [https://github.com/VertNet/dwc-indexer/blob/master/utils.py#L163](https://github.com/VertNet/dwc-indexer/blob/master/utils.py#L163); basically, the most complete records with respect to georeferences, scientific name, and year are rank before all others and appear first in any list.

**NOTE**: Because `year` is a number field, it can be searched using less than/greater than comparison operators ("<", "<=", ">", ">=") in addition to the colon (which is equivalent to "=").


<a name="spatial-search"></a>
### Spatial search

The API allows to search records within a specified distance (in meters) around a given spatial point, represented by a pair of coordinates. This is done using the `distance` operator, a function that returns the distance in meters between two points, passed as arguments. One of the points should be the `location` field of the record and the other, the point we want to use as center. Then, we just need to state that we want the distance between these two to be less than a certain value.

Example: search for all records within 2 kilometers of the point 33.529, -105.694:

```json
{"q":"distance(location,geopoint(33.529,-105.694))<2000"}
```

This will first build the `geopoint` spatial feature from the given coordinates, then calculate the `distance` between that `geopoint` and the `location` field of the records and return only those that match `distance<2000`.

<a name="combining-operators"></a>
### Combining operators

Query string terms can be combined by using the boolean operators `AND`, `OR`, and `NOT`. If used, they **must** be written in upper case. `NOT` must always appear *before* the value it modifies, while `AND` and `OR` should be used *between* values. If multiple search keywords are provided but no Boolean operators are specified, `AND` is used by default.

Here are some examples: 

Search for records with all three terms "mvz", "gymnogyps" and "california"

```json
{"q": "mvz AND gymnogyps AND california"}
```

Search for records with the term "Noturus" but not "placidus"

```json
{"q": "noturus AND NOT placidus"}
```

Search for records from years 1990 or 1991

```json
{"q": "year:1990 OR year:1991"}
```

Search for georeferenced, 20th-21st century records of the black-footed ferret from _either_ Colorado or Kansas (*note the use of parentheses to group together the two possible values for the "stateprovince" field*):

```json
{"q":"genus:Mustela specificepithet:nigripes stateprovince:(colorado OR kansas) year>=1900 mappable:1"}
```

<a name="further-reading"></a>
### Further reading

If you would like to learn more about query strings, you will want to read the [official documentation from Google](https://cloud.google.com/appengine/docs/python/search/query_strings).


<a name="retrieving-the-response"></a>
# Retrieving the response

<a name="response-structure-and-fields"></a>
## Response structure and fields

The result of the API call is a JSON object with the following fields:

| Field | Definition | Description |
|-------|------------|-------------|
|`recs`|returned record set|A list with each of the records that match the query string terms. These records are represented as JSON objects with the DarwinCore, metadata and VertNet-specific fields.|
|`limit`|limit used in the query|The value of the specified limit element, `l`, if any. Otherwise, the value 400 will be shown in this field.|
|`response_records`|returned records|The volume of the returned record set.|
|`matching_records`|estimate of the available records|Calculation of the total amount of records that match the specified criteria, regardless of the `limit` value. When the amount of returned records is small, this number is accurate. However, when the actual matching records are more than 10,000, this number becomes unreliable, even by orders of magnitude. Therefore, when there are more than 10,000 mathing records, the value for this field will simply be ">10000".|
|`cursor`|cursor for the next batch of records|String to be used on the same query to retrieve the next batch of records. See the [using the `c` cursor element](#using-the-c-cursor-element) section below.|
|`request_date`|date of the API call|Date and time (UTC) on which the query was performed.|
|`request_origin`|location of the API call|Estimated coordinates of the place where the query was performed.|
|`api_version`|used version of the API|Specific details on the API version, for feedback purposes.|

<a name="retrieving-large-results"></a>
## Retrieving large results

<a name="using-the-c-cursor-element"></a>
### Using the `c` cursor element

When the query doesn't return all the records that are available (say for example you applied a small limit value on a very broad query), the response will include an element called `cursor`. This value can be used to indicate the query to start returning records where the last query finished. 

So, for example, if you make a query that would return 100 records (according to the `matching_records` returned value) but specify a `limit` value of 30, you can get the first 30 records without specifying a cursor element. The response will show the `cursor` value needed to get the second batch of records (from 31 to 60). The response of applying that cursor will have the cursor for the third batch (61-90) and so on, until there are no more un-retrieved records.

The cursor element is usually a **very** long string, and it must appear **exactly the same** as it appeared in the response.

Let's see it in action. We will search for records of the Swainson's hawk, *Buteo swainsoni* and apply a small limit value of 20:

```json
{"q":"buteo swainsoni","l":20}
```

Here are the first elements of the response:

```json
{
    "matching_records": 2366,
    "request_date": "2016-06-13T21:46:31.982520",
    "request_origin": "42.811663,-1.648265",
    "cursor": "False:CrEFCuYCCr4C9wAAABn_____jIGJmo2LkZqL0o-QjYuek96WkZuah9LNz87L0s_N0s7Onv8AAP90baCgmYuMoKD_AAD_XZ6Pj5qRmJaRmv8AAP9zdG2WkZuah_8AAP9dm4ic_wAA_3N0bZuQnKCWm_8AAP9dm5KRjNCdlo2b0oyPmpyWkpqRjNDNzc7OzP8AAP9zf5uSkYzQnZaNm9KMj5qclpKakYzQzc3Ozsz_AAD__wD-__6MgYmajYuRmovSj5CNi56T3paRm5qH0s3PzsvSz83Szs6e_wB0baCgmYuMoKD_AF2ej4-akZiWkZr_AHN0bZaRm5qH_wBdm4ic_wBzdG2bkJyglpv_AF2bkpGM0J2WjZvSjI-anJaSmpGM0M3Nzs7M_wBzf5uSkYzQnZaNm9KMj5qclpKakYzQzc3Ozsz_AP_-EBQhBN0EkB08Gxk5AAAAAOb___9IFFAAWgsJod6J9YocpMYQARINRG9jdW1lbnRJbmRleBqUAihBTkQgKElTICJjdXN0b21lcl9uYW1lIiAiYXBwZW5naW5lIikgKElTICJncm91cF9uYW1lIiAic352ZXJ0bmV0LXBvcnRhbCIpIChJUyAibmFtZXNwYWNlIiAiaW5kZXgtMjAxNC0wMi0xMWEiKSAoSVMgImluZGV4X25hbWUiICJkd2MiKSAoT1IgKEFORCAoT1IgKFFUICJidXRlbyIpIChJUyAiX19nYXRvbV9fIiAiYnV0ZW8iKSkgKE9SIChRVCAic3dhaW5zb25pIikgKElTICJfX2dhdG9tX18iICJzd2FpbnNvbmkiKSkpIChJUyAiX19nYXRvbV9fIiAiYnV0ZW8gc3dhaW5zb25pIikpKToZCgwoTiBvcmRlcl9pZCkQARkAAAAAAADw_0oFCABA6Ac",
    "limit": 20,
    "response_records": 20,
    "recs": [ ... ]
}
```

As we can see, the query returned 20 records (`response_record`) even though there are many more (`matching_records` = 2,366). We can also see the large `cursor` value there. So, in order to get the next batch of 20 records, we need to supply the value of the `cursor` element **exactly as it is** in the `c` element of the query object, so the new query should be:

```json
{"q":"buteo swainsoni","l":20, "c": "False:CrEFCuYCCr4C9wAAABn_____jIGJmo2LkZqL0o-QjYuek96WkZuah9LNz87L0s_N0s7Onv8AAP90baCgmYuMoKD_AAD_XZ6Pj5qRmJaRmv8AAP9zdG2WkZuah_8AAP9dm4ic_wAA_3N0bZuQnKCWm_8AAP9dm5KRjNCdlo2b0oyPmpyWkpqRjNDNzc7OzP8AAP9zf5uSkYzQnZaNm9KMj5qclpKakYzQzc3Ozsz_AAD__wD-__6MgYmajYuRmovSj5CNi56T3paRm5qH0s3PzsvSz83Szs6e_wB0baCgmYuMoKD_AF2ej4-akZiWkZr_AHN0bZaRm5qH_wBdm4ic_wBzdG2bkJyglpv_AF2bkpGM0J2WjZvSjI-anJaSmpGM0M3Nzs7M_wBzf5uSkYzQnZaNm9KMj5qclpKakYzQzc3Ozsz_AP_-EBQhBN0EkB08Gxk5AAAAAOb___9IFFAAWgsJod6J9YocpMYQARINRG9jdW1lbnRJbmRleBqUAihBTkQgKElTICJjdXN0b21lcl9uYW1lIiAiYXBwZW5naW5lIikgKElTICJncm91cF9uYW1lIiAic352ZXJ0bmV0LXBvcnRhbCIpIChJUyAibmFtZXNwYWNlIiAiaW5kZXgtMjAxNC0wMi0xMWEiKSAoSVMgImluZGV4X25hbWUiICJkd2MiKSAoT1IgKEFORCAoT1IgKFFUICJidXRlbyIpIChJUyAiX19nYXRvbV9fIiAiYnV0ZW8iKSkgKE9SIChRVCAic3dhaW5zb25pIikgKElTICJfX2dhdG9tX18iICJzd2FpbnNvbmkiKSkpIChJUyAiX19nYXRvbV9fIiAiYnV0ZW8gc3dhaW5zb25pIikpKToZCgwoTiBvcmRlcl9pZCkQARkAAAAAAADw_0oFCABA6Ac"}
```

When we execute this second query, we get a different set of 20 records, those in positions 21-40 according to the original sorting. The response will also contain a `cursor` element, with a different value, and we should use this new `cursor` to retrieve records 41-60, and so on. With the last batch of records, there won't be any `cursor` element.

<a name="using-the-download-api"></a>
### Using the `download` API

Although the search API can be used to retrieve large sets of records, with the `cursor` element shown above, it is advisable to use the `download` method when the amount of records to retrieve is large. By large, we could mean more than 10,000 records, but actually the `download` API method can be used to efficiently retrieve any amount of records. Please, check out [this method's documentation page](https://www.github.com/vertnet/api/wiki/Download-API) for more information.
