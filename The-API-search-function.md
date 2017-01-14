<!-- MarkdownTOC -->

1. [Requirements](#requirements)
1. [Architecture Overview](#architecture-overview)
1. [Configuring `gcloud`](#configuring-gcloud)
1. [Getting started](#getting-started)
    1. [Grabbing the code](#grabbing-the-code)
    1. [Launching the development server](#launching-the-development-server)

# Introduction

The search function of the VertNet API provides a simple way to access VertNet data programmatically.  With appropriate API requests, you can easily automate searching for and retrieving custom data sets from VertNet.

The base URL for API search requests is `http://api.vertnet-portal.appspot.com/api/search?q=query_object`, where `query_object` is a JSON object specifying the request parameters.  Request objects can include the following properties:

* **q**: query string<br>
* **l**: maximum number of records to return per query. Performance depends heavily on this value as described in [Stucky 2013](https://github.com/VertNet/webapp/blob/master/docs/api_cnt_performance_analysis.pdf). Optimum and default value is 400. (OPTIONAL)<br>
* **c**: search cursor for paging over multiple results (OPTIONAL)<br>

Search requests to the API return a JSON response object that includes the following properties:

* **recs**: a list of records including Darwin Core fields, data set metadata fields, and VertNet-specific index fields<br>
* **cursor**: cursor string to use if there are more records to page over<br>
* **api_version**: the version of the API source code used in the request<br>
* **query_version**: the version of the query source code (search.py) used in the request<br>
* **limit**: the maximum number of records to return in a response<br>
* **request_date**: the UTC datetime when the request was submitted<br>
* **request_origin**: the latitude,longitude of the source of the request<br>
* **response_records**: the total number of records in the current response<br>
* **matching_records**: the total number of records that match the query<br>

As a simple example, the following request searches for _Noturus placidus_ (the threatened [Neosho madtom catfish](http://en.wikipedia.org/wiki/Neosho_madtom)):

[http://api.vertnet-portal.appspot.com/api/search?q={"q":"noturus placidus"}](http://api.vertnet-portal.appspot.com/api/search?q={%22q%22:%22noturus%20placidus%22})

This document discusses each possible property of the search request object ("q", "l", and "c") in detail, beginning with the query string.

# Search query strings

The search query is specified as the value of the "q" property of the JSON API request object (e.g., "noturus placidus" in the example above).  A search query is just a string that contains at most 2000 Unicode characters. Searches are case insensitive in terms of the content they match, but the boolean operators AND, OR, and NOT (discussed below) must be written in upper case and the term names must be in all lower case (e.g. "basisofrecord"). Looking for punctuated content is a little tricky. You have to enclose the exact string you are looking for in escaped quotes, for example, the following API search looks for any records that contain the exact string ```urn:occurrence:Arctos:CUMV:Amph:10008:2243441```:

http://api.vertnet-portal.appspot.com/api/search?q={"q":"iptrecordid:\"urn:occurrence:Arctos:CUMV:Amph:10008:2243441\""}

Queries can be used for global full text search, field k