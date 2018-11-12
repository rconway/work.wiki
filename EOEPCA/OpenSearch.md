# OpenSearch

Reference: [OpenSearch documentation on Github](https://github.com/dewitt/opensearch)

* OpenSearch Description Document
* OpenSearch URL Template
* OpenSearch Query Element
* OpenSearch Response Elements

## OpenSearch Description Document

Used to describe the web interface of a search engine.

### Example

```xml
<?xml version="1.0" encoding="UTF-8"?>
<OpenSearchDescription xmlns="http://a9.com/-/spec/opensearch/1.1/">
  <ShortName>Web Search</ShortName>
  <Description>Use Example.com to search the Web.</Description>
  <Tags>example web</Tags>
  <Contact>admin@example.com</Contact>
  <Url type="application/atom+xml"
       template="http://example.com/?q={searchTerms}&amp;pw={startPage?}&amp;format=atom"/>
  <Url type="application/rss+xml"
       template="http://example.com/?q={searchTerms}&amp;pw={startPage?}&amp;format=rss"/>
  <Url type="text/html"
       template="http://example.com/?q={searchTerms}&amp;pw={startPage?}"/>
  <LongName>Example.com Web Search</LongName>
  <Image height="64" width="64" type="image/png">http://example.com/websearch.png</Image>
  <Image height="16" width="16" type="image/vnd.microsoft.icon">http://example.com/websearch.ico</Image>
  <Query role="example" searchTerms="cat" />
  <Developer>Example.com Development Team</Developer>
  <Attribution>
    Search data Copyright 2005, Example.com, Inc., All Rights Reserved
  </Attribution>
  <SyndicationRight>open</SyndicationRight>
  <AdultContent>false</AdultContent>
  <Language>en-us</Language>
  <OutputEncoding>UTF-8</OutputEncoding>
  <InputEncoding>UTF-8</InputEncoding>
</OpenSearchDescription>
```

### Autodiscovery

Search engines that publish OpenSearch description documents can assist search clients in the discovery of OpenSearch interfaces through the use of link elements. Search engines that support OpenSearch should include a reference to the related OpenSearch description document on each page of search results.

```xml
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en" lang="en" dir="ltr">
  <head profile="http://a9.com/-/spec/opensearch/1.1/">
    <!-- ... -->
    <link rel="search"
          type="application/opensearchdescription+xml"
          href="http://example.com/content-search.xml"
          title="Content search" />
    <link rel="search"
          type="application/opensearchdescription+xml"
          href="http://example.com/comment-search.xml"
          title="Comments search" />
    <!-- ... -->
  </head>
  <body>
    <!-- ... -->
  </body>
</html>
```

## OpenSearch URL Template

The OpenSearch URL template format can be used to represent a parameterized form of the URL by which a search engine is queried.

The search client will process the URL template and attempt to replace each instance of a template parameter, generally represented in the form {name}, with a value determined at query time.

Example of a search URL template that contains a template parameter:

```code
http://example.com/search?q={searchTerms}
```

## OpenSearch Query Element

The OpenSearchQuery element can be used to define a specific search request that can be performed by a search client.

The Query element attributes correspond to the search parameters in a URL template. The core set of search parameters are explicitly defined as Query attributes, and custom parameters can be added via namespaces as needed.

Authors should provide at least one Query element of role="example" in each OpenSearch description document so that search clients can test the search engine. Search engines should include a Query element of role="request" in each search response so that search clients can recreate the current search.

Example of a Query element used in an OpenSearch description document to provide an example search request for search clients:

```xml
<Query role="example" searchTerms="cat" />
```

Example of a Query element used in an OpenSearch response to echo back the original search request:

```xml
<Query role="request" searchTerms="cat" startPage="1" />
```

## OpenSearch Response Elements

The OpenSearch response elements can be used by search engines to augment existing XML formats with search-related metadata.

OpenSearch response elements are typically found augmenting search results returned in list-based XML syndication formats, such as RSS 2.0 and Atom 1.0, but may be used in other contexts without restriction.

Example of a page of search results in the XHTML 1.0 format:

```html
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
    "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en" lang="en">
  <head profile="http://a9.com/-/spec/opensearch/1.1/" >
    <title>Example.com Search: New York history</title>
    <link rel="search"
          type="application/opensearchdescription+xml"
          href="http://example.com/opensearchdescription.xml"
          title="Example.com Web Search" />
    <meta name="totalResults" content="4230000"/>
    <meta name="startIndex" content"1"/>
    <meta name="itemsPerPage" content="10"/>
  </head>
  <body>
    <ul>
      <li>
        <a href="http://www.columbia.edu/cu/lweb/eguids/amerihist/nyc.html">
          New York History
        </a>
        <div>
          ... Harlem.NYC - A virtual tour and information on
          businesses ... with historic photos of Columbia's own New York
          neighborhood ... Internet Resources for the City's History. ...
        </div>
      </li>
      <!-- ... -->
    </ul>
  </body>
</html>
```
