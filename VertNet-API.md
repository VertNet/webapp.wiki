# Overview

All VertNet API access is over HTTP and is accessed from the api.vertnet-portal.appspot.com domain. All data is sent and received as JSON. Request objects accept the following properties:

```
q: query string
l: max number of records to return (limit)
c: search cursor for paging over multiple results
```

Response objects contain the following properties:

```
recs: list of Darwin Core record objects
count: approximate number of records in index
cursor: string cursor if there are more records to page over
```

# Search API

The VertNet Search API supports querying records in the Darwin Core index. The query itself is a [Google query string](https://developers.google.com/appengine/docs/python/search/query_strings) and you can optionally supply a limit and a cursor (for paging over results).

A query string is just a string that contains at most 2000 Unicode characters. They should be lower case since search is case insensitive and boolean operators AND, OR, and NOT are recognized by writing them in upper case.

With query strings we can do global full text search, field keyword search, and spatial search.

## Global full text search

This is the easiest search option. It lets us search all records that contain a set of keywords. For example, to search all records in the index that contain "mvz", "bird", and "california" anywhere in the record:

```
/api/search?q={"q":"mvz bird california"}
```
Checkout the [global search](https://developers.google.com/appengine/docs/python/search/query_strings#Python_Global_search) docs for all the options here, including one-value queries, multi-value queries, boolean operators, stemming, and tokenization.

## Field keyword search

This option lets us search on specific Darwin Core terms. We've indexed the following terms as text fields:

```
Year
Genus
InstitutionCode
Country
StateProvince
County
SpecificEpithet
CatalogNumber
CollectorName
Class
```

For example, to find birds in california from 1977:

```
/api/search?q={"q":"class:aves stateprovince:california year:1977"}
```

We've also indexed non Darwin Core terms to allow you to find records with media, with tissues, and that are mappable. To find all mappable records for the MVZ:

```
/api/search?q={"q":"mappable:1 institutioncode:mvz"}
```

Checkout the [text field keyword search docs](https://developers.google.com/appengine/docs/python/search/query_strings#Python_Queries_on_text_and_HTML_fields) for all the options when searching on text-based field keywords. 

## Spatial search

This option allows you to search within a specified number of meters around a given spatial coordinate. Check out the [docs](https://developers.google.com/appengine/docs/python/search/query_strings#Python_Queries_on_geopoint_fields) for more details, but here's an example of searching for all birds within 1000 meters of a given point:

```
/api/search?q={"q":"distance(location,geopoint(37.2,-122))<1000 class:aves"}
```

# Download API

The VertNet Download API supports downloading records as a tab delimited text file by supplying a query string, filename, and an email address. Download jobs are queued up FIFO style and an email is sent when the results are ready for download via URL from Google Cloud Storage.

The following request object properties are required:

```
q - the query string
n - the name of your download result file
e - the email address to ping when results are ready for download
```

Here's an example download request:

```
/api/download?q={"q":"mappable:1 institutioncode:mvz","e":"you@gmail.com","n":"myresults"}
```

# Feedback API

The VertNet Feedback API is actually just a URL for submitting a GitHub issue for a particular record via the VertNet portal. This makes it super straight forward to submit data issues without needing to authenticate API access to GitHub. 

Given a record received through the VertNet Search API, the URL can be created like this:

```javascript
var keyname = record['keyname'];
var tokens = keyname.split('/');
var publisher = tokens[0];
var resource = tokens[1];
var occurrence = tokens.splice(2).join('/');
var path = [publisher, resource].join('/') + '?id=' + occurrence;
var url = 'http://portal.vertnet.org/o/' + path; // URL for submitting a GitHub issue
```
