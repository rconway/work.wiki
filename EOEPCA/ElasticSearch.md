# Elastic Search

## Install

* Install Elastic Search
* Install Kibana (for developer tools console)

## Create (document)

Add a new document.

```code
POST /<index>/<type>
```

Restriction: One `<type>` per index.  
Configuration: Configure whether index is automatucally created.

## Create (index)

Pre-create the index with some settings.

```json
PUT /<index>
{
  "settings": {
    e.g. number of shards/replicas etc.
  }
}
```

## Create (bulk)

Bulk add many documents.

```code
POST /<index>/<type>/_bulk
```

## Update (overwrite)

Update (overwrite) an existing document.

```code
PUT /<index>/<type>/<id>
```

## Partial Document Update

Update some individual fields in an existing document.

```json
POST /<index>/type/<doc-id>/_update
{
  "doc": {
    "flagged": "true",
    "views": 0
  }
}
```

## Delete

### Delete a document

```code
DELETE /<index>/<type>/<doc-id>
```

### Delete the index

```code
DELETE /<index>
```

## Search (all)

```code
GET /<index>/<type>/_search
```

## Search (query)

```json
GET /<index>/<type>/_search
{
  "query": {
    "match": {
      "business_name": "soup"
    }
  }
}
```

## Queries

Query terms, some examples...

* match ~ text match
* match_phrase ~ test match whole term
* bool
  * must ~ like AND
  * must_not ~ like NOT
  * should
* range

Related terms (not part of query but related to it):

* highlight
* sort

## SQL Query Endpoint

Sample SQL query via REST...

```json
POST /_xpack/sql?format=txt
{
  "query": "SELECT business_name, inspection_score FROM inspections
  ORDER BY inspection_score DESC LIMIT 5"
}
```

## Aggregation

E.g. for faceted search, or metwrics.

Specified through "ranges" in the query ~ returns counts for each of the 'buckets' corresponding to the ranges in the query.

## Mapping (like a schema)

Get the mapping for an existing index.

```code
GET /<index>/_mapping/<type>
```

For each property the field type is described. Field types are dynamically inferred but can be specified.

Set the mapping...

```json
PUT /<index>/_mapping/<type>
{
  "properties": {
    "coordinates": {
      "type": "geo_point"
    }
  }
}
```

## GEO Search

E.g. using coordinates lat/lon.

Need to configure the index 'mapping' (like a schema) so that the relevant field is known to be a 'geo_point' (a 'GeoJSON point').

## Analysers

End-points to perform `tokenisation + filers`.

For example...

```json
GET /<index>/_analyze
{
  "tokenizer": "standard",
  "text": "My email address is fred@bob.com"
}
```

Alternatively, tokenize on whitespace...

```json
GET /<index>/_analyze
{
  "tokenizer": "whitespace",
  "text": "My email address is fred@bob.com"
}
```

Also, filters can be applied...

```json
GET /<index>/_analyze
{
  "tokenizer": "standard",
  "filter": ["lowercase", "unique"],
  "text": "Brown brown brown fox brown dog"
}
```
