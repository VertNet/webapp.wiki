# Overview

The VertNet APIs are accessed using HTTP and are located at the domain api.vertnet-portal.appspot.com. All API requests are sent as JSON objects.  There are currently three APIs available: a search API, which returns results as JSON objects; a download API, which returns results as tab-delimited text files; and a feedback API that is used to report data issues.

# Search API

The base URL for search API requests is `http://api.vertnet-portal.appspot.com/api/search?q=query_object`, where `query_object` is the JSON request object specifying the search parameters.  Request objects can include the following properties:

```
q: query string
l: maximum number of records to return per query (OPTIONAL)
c: search cursor for paging over multiple results (OPTIONAL)
```

Requests to the search API return a JSON response object that includes the following properties:

```
recs: list of Darwin Core record objects
count: the total number of records that match the query
cursor: cursor string to use if there are more records to page over
```

As a simple example, the following query searches for _Noturus placidus_ (the threatened [Neosho madtom catfish](http://en.wikipedia.org/wiki/Neosho_madtom)):

[http://api.vertnet-portal.appspot.com/api/search?q={"q":"Noturus placidus"}](http://api.vertnet-portal.appspot.com/api/search?q={%22q%22:%22Noturus%20placidus%22}).

Each possible property of the request object ("q", "l", and "c") is next discussed in detail, beginning with the query string.

## Search query strings

The search query is specified as the value of the "q" property of the JSON API request object (e.g., "Noturus placidus" in the example above).  A search query is just a string that contains at most 2000 Unicode characters. Searches are case insensitive, but the boolean operators AND, OR, and NOT (discussed below) must be written in upper case.

Queries can be used for global full text search, field keyword search, and spatial search.  This document gives a good introduction to each of these.  If you would like to learn more, you will want to read the official [documentation for query strings](https://developers.google.com/appengine/docs/python/search/query_strings) from Google.

### Global full text search

This is the simplest search option.  It provides a basic keyword search that looks for matching text anywhere in a record.  The sample search above for "Noturus placidus" is an example of a global full text search.  As a slightly more complex example, to search for all records that contain "mvz" (the abbreviation for the [Museum of Vertebrate Zoology](http://mvz.berkeley.edu/)), "gymnogyps" (the genus of the rare [California condor](http://en.wikipedia.org/wiki/California_Condor)), and "california" anywhere in the record, you could use this query:

[http://api.vertnet-portal.appspot.com/api/search?q={"q":"mvz gymnogyps california"}](http://api.vertnet-portal.appspot.com/api/search?q={%22q%22:%22mvz%20gymnogyps%20california%22}).

Query strings can use the Boolean operators AND, OR, and NOT (they must be written in upper case).  NOT should always appear _before_ the value it modifies, while AND and OR should be used _between_ values.  If multiple search keywords are provided but no Boolean operators are specified, AND is used by default.  Thus, the previous query is essentially the same as

[http://api.vertnet-portal.appspot.com/api/search?q={"q":"mvz AND gymnogyps AND california"}](http://api.vertnet-portal.appspot.com/api/search?q={%22q%22:%22mvz%20AND%20gymnogyps%20AND%20california%22}),

which means that all three search terms ("mvz", "gymnogyps", and "california") must occur in a record for it to match the search query.  If you try running these two versions of the query, you will see that they produce the same results.

### Field-specific keyword search

You can also limit keyword searches to only match the values of specific Darwin Core terms.  To do so, provide the name of the Darwin Core term immediately before the search text, separated from it by a colon (":").  For example, suppose we want to find records of the [black-footed ferret](http://en.wikipedia.org/wiki/Black-footed_ferret), _Mustela nigripes_, by explicitly searching for its scientific name.  We could use this query:

[http://api.vertnet-portal.appspot.com/api/search?q={"q":"genus:mustela specificepithet:nigripes"}](http://api.vertnet-portal.appspot.com/api/search?q={%22q%22:%22genus:mustela%20specificepithet:nigripes%22}).

The following Darwin Core terms are indexed and available for searching:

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
Because "year" is a number field, it can be searched using less than/greater than comparison operators ("<", "<=", ">", ">=") in addition to the colon (which is equivalent to "=").

Now, let's put together many of the ideas we've discussed so far by using them to build a relatively complex query.  Suppose we want to search for records of the black-footed ferret from _either_ Colorado or Kansas, and we don't want any records from before the 20th century.  This query will give us the data we want:

[http://api.vertnet-portal.appspot.com/api/search?q={"q":"genus:Mustela specificepithet:nigripes stateprovince:(colorado OR kansas) year>=1900"}](http://api.vertnet-portal.appspot.com/api/search?q={%22q%22:%22genus:Mustela%20specificepithet:nigripes%20stateprovince:%28colorado%20OR%20kansas%29%20year%3E=1900%22})

Note the use of the parentheses to group together the two possible values for the "stateprovince" field.

We've also indexed some non-Darwin Core terms to allow you to find records with media, with tissues, or that are mappable.  These fields are called "media", "tissue", and "mappable", respectively.  These fields can be thought of as Boolean properties, with a value of 1 for true and 0 for false.  Thus, to find records for the black-footed ferret that are mappable, you could use this query:

[http://api.vertnet-portal.appspot.com/api/search?q={"q":"genus:mustela specificepithet:nigripes mappable:1"}](http://api.vertnet-portal.appspot.com/api/search?q={%22q%22:%22genus:Mustela%20specificepithet:nigripes%20mappable:1%22}).

### Spatial search

This option allows you to search within a specified number of meters around a given spatial coordinate by using the "distance" operator.  Here is an example query that searches for all records within 2 kilometers of the point 33.529, -105.694:

[http://api.vertnet-portal.appspot.com/api/search?q={"q":"distance(location,geopoint(33.529,-105.694))<2000"}](http://api.vertnet-portal.appspot.com/api/search?q={%22q%22:%22distance%28location,geopoint%2833.529,-105.694%29%29%3C2000%22}).

The "distance" operator returns the distance in meters between its two arguments, which in the example above are the value of the "location" field and the point 33.529,-105.694.

## Limiting the number of records that are returned

The optional "l" property of the search API request object allows you to specify the maximum number of records the request should return.  The default value of "l" is 400.  This default was chosen to optimize search API performance under a wide range of search scenarios, so it should work well most of the time.  If you would like to use a custom value for "l", you can set it to any integer value from 1 to 1,000, inclusive.

For example, to retrieve only the first 20 records for [Swainson's hawk](http://en.wikipedia.org/wiki/Swainson%27s_Hawk), _Buteo swainsoni_, you could use this search API call:

[http://api.vertnet-portal.appspot.com/api/search?q={"q":"buteo swainsoni","l":20}](http://api.vertnet-portal.appspot.com/api/search?q={%22q%22:%22buteo%20swainsoni%22,%22l%22:20}).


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
