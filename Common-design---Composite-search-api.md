Composite search API provides a single window access to all indexed data in the platform. The search is backed by an elastic search index, allowing the user to search for different types of objects using a single keyword. The index is updated on every update to the Graph. 

References: 
* [Composite Search Design]()
* [List of fields indexed for every node type]()

The API has the following resources:

### Search

`POST - v2/search`

This is the main API that accepts the search request and returns the response. The API contract is identical to the graph data structures. So the returned data structures for each node type conform to the graph specification for that node type. 

Note: Since the API is common for all node types, it doesn't prefix the corresponding node type in the REST URL (e.g. v2/search instead of v2/content/search). The prefixed APIs are the respective structured search APIs on the nodes. 

This API takes optional parameters for 'limit' to control the number of results to be returned. Additional search filters can be specified with the request and matching results are returned.

#### Request Parameters
* `request/query` - Text query string to match
* request/[filters](#filters) - Additional filters to apply based on the attributes of the objects
* `request/exists` - Filter to match objects which contains a given field
* `request/not_exists` - Filter to match objects which does not contain a given field
* `request/facets` - Presents the aggregated count of the search result by given field(s)
* `request/sort_by` - Sorts the results 
* `request/offset` - Index of the first result returned, use '0' to fetch from the first result  
* `request/limit` - Number of results to be returned
* `request/fields` - Fields to be fetched in the result
* `request/mode` - Specifies to consider other properties such as soft constraints and others
* `request/softConstraints` - fields which are not mandatory and if is specified list all the matches at the top
                               boost value provides more weight to a particular [soft constraint](https://github.com/ekstep/Common-Design/wiki/%5BSearch-Service%5D-%5BDesign%5D-Soft-Constraints) relatively
                                                              
```javascript
{
  "id": "ekstep.composite-search.search",
  "ver": "1.0",
  "ts": "YYYY-MM-DDThh:mm:ssZ+/-nn.nn",
  "params": {
    "msgid": "" // unique request message id, UUID
  },
  "request": { 
      "query":"elephant",
      "filters":{"contentType":"Story"},
      "exists": ["name"],
      "not_exists": ["appIcon"],
      "facets":["contentType","domain","ageGroup","language","gradeLevel"],
      "fields" : ["genre","appIcon","downloadUrl","contentType","mediaType","description","name",
		"pkgVersion","tags","status","code","language","portalOwner","identifier","node_id"],
      "sort_by":{"name":"asc"},
      "offset":0,
      "limit":10
  }
}
```

**Response**
* content - List of content items

```javascript
{
  "id": "ekstep.composite-search.search",
  "ver": "1.0",
  "ts": "2016-04-27T02:05:26ZZ",
  "params": {
    "resmsgid": "5edf49c4-313c-4f57-ab52-9bfe35e3c8c2",
    "msgid": null,
    "err": null,
    "status": "Success",
    "errmsg": null
  },
  "responseCode": "OK",
  "result": {
    "content": [
      {
        "genre": [
          "Chapter Books",
          "Alphabet Books",
          "Folktales"
        ],
        "appIcon": "https://ekstep-public.s3-ap-southeast-1.amazonaws.com/language_assets/cutmypic_1459156399517.png",
        "downloadUrl": "https://ekstep-public.s3-ap-southeast-1.amazonaws.com/ecar_files/domain_14302_1459396142038.ecar",
        "contentType": "Story",
        "mediaType": "content",
        "description": "Elephant and the Monkey",
        "name": "Elephant and the Monkey",
        "pkgVersion": 1,
        "tags": [
          "elephant"
        ],
        "status": "Live",
        "code": "org.ekstep.numeracy.story.150",
        "language": [
          "English"
        ],
        "portalOwner": "EkStep",
        "identifier": "domain_14302",
        "node_id": 14302,
        ...
      },
      ...
    ],
 "facets": [
      {
        "values": [
          {
            "count": 2,
            "name": "grade 1"
          }
        ],
        "name": "gradeLevel"
      },
      {
        "values": [
          {
            "count": 2,
            "name": "english"
          }
        ],
        "name": "language"
      },
      {
        "values": [
          {
            "count": 2,
            "name": "story"
          }
        ],
        "name": "contentType"
      },
      {
        "values": [
          {
            "count": 2,
            "name": "5-6"
          }
        ],
        "name": "ageGroup"
      }
    ]
  }
}
```

**Notes**
* Any of the attributes of content model can be used in the filters.
* This API doesn't return the relations of the nodes. 
* To get the relations, access the node directly.

### Operators

Filters are by default searched based on `equals` match, that is `case insensitive` but the request can specify other operators to search against the fields. These are as follows:

**String fields**

* Default - String match, contains, case insensitive
* `startsWith` - String match, starts with
* `endsWith` - String match, ends with
* `value` - Contains match
* Array - Exact match with any of the given values

**Number fields**

* Default - Equals
* `>=` - Greater than or equals
* `>` - Greater than
* `<=` - Less than or equals
* `<` - Less than
* Array - Exact match with any of the given values

### Examples

> Sample 1 - Find all node types that contain specific search term (content, words, assets)
```javascript
{
  "request": { 
      "query":"elephant",
      "limit":10
  }
}
```

> Sample 2 - Find only stories
```javascript
{
  "request": { 
      "query":"elephant",
      "filters":{"contentType":"Story"},
      "limit":10
  }
}
```

> Sample 3 - Find stories less than 1MB
```javascript
{
  "request": { 
      "query":"elephant",
      "filters":{
        "contentType":"Story"
        "size": {"<=" : "1000000"}
      },
      "limit":10
  }
}
```

> Sample 4 - Find words with orthographic complexity in the specified range
```javascript
{
  "request": {
     "query":"jump",
     "filters":{"orthographic_complexity":{"<=":2,">":0.5}}
  }
}
```

> Sample 5 - Find stories whose name starts with "A" (e.g. for alphabetic navigation)
```javascript
{
  "request": {
     "filters": {
      "contentType":"Story"
      "name": {
        "startsWith": "A"
      }
    }
  }
}
```

> Sample 6 - Find stories without appIcon
```javascript
{
  "request": {
     "filters": {
      "contentType":"Story"
      "name": {
        "startsWith": "A"
      }
    },
    "not_exists":["appIcon"]
  }
}
```

> Sample 7 - Find stories with posterImage
```javascript
{
  "request": {
     "filters": {
      "contentType":"Story"
      "name": {
        "startsWith": "A"
      }
    },
    "exists":["posterImage"]
  }
}
```

> Sample 8 - Find stories and aggregate results by Content type, grade level, language and age group
```javascript
{
  "request": {
     "filters": {
      "contentType":"Story"
      "name": {
        "startsWith": "A"
      }
    },
    "facets":["contentType","ageGroup","language","gradeLevel"]
  }
}
```

> Sample 9 - Find stories and sort results by name ascending and grade level desc
```javascript
{
  "request": {
     "filters": {
      "contentType":"Story"
      "name": {
        "startsWith": "A"
      }
    },
    "sort_by":{"name":"asc", "gradeLevel":"desc"}
  }
}
```

> Sample 10 - Get first 10 results
```javascript
{
  "request": {
     "filters": {
      "contentType":"Story"
    },
    "sort_by":{"name":"asc", "gradeLevel":"desc"},
    "offset": 0,
    "limit": 10
  }
}
```

> Sample 11 - Get 4th page of results. Results from 30 - 40 index.
```javascript
{
  "request": {
     "filters": {
      "contentType":"Story"
    },
    "sort_by":{"name":"asc", "gradeLevel":"desc"},
    "offset": 30,
    "limit": 10
  }
}
```

> Sample 12 - Get the fields specified.
```javascript
{
  "request": {
     "filters": {
      "contentType":"Story"
    },
    "fields": ["status","code","identifier","node_id"]
  }
}
```

> Sample 13 - Search for content with soft constraints
```javascript
{
  "request": {
     "filters": {
                "objectType": ["Content"],
		"contentType": ["Story", "Worksheet", "Collection", "Game"],
		"gradeLevel" : ["Grade 1"],
		"ageGroup" : ["5-6"],
		"status": ["Live"]
     },
     "mode" : ["soft"],
     "softConstraints": { //can be specified in request body or configuration file
		"ageGroup" : 2 //soft constraint with boost value
		"gradeLevel" : 3 //soft constraint with boost value
     },
  }
}
```

> Sample 14 - Search for content as well as Textbooks using these contents.
```javascript
{
  "request": {
     "filters":{
         "dialcodes": "C4TVNF" //DialcodeId
     },
     "mode":"collection" // If we dont pass - Return all the contents linked with this dialcode. If we pass - Return all the contents as well as all the Textbook which uses those contents.
 }
}
```
### filters:
Filters can have parameters to filter based on the parameters.

> Sample 1 - Search for content with 'notEquals' filter
```javascript
{
  "request": {
     "filters": {
                "objectType": ["Content"],
		"contentType": ["Story", "Worksheet", "Collection", "Game"],
		"gradeLevel" : {"notEquals":"Grade 1"},
		"ageGroup" : ["5-6"],
		"status": ["Live"]
     }
  }
}
```
> Sample 2 - Search for content with '!=' filter
```javascript
{
  "request": {
     "filters": {
                "objectType": ["Content"],
		"contentType": ["Story", "Worksheet", "Collection", "Game"],
		"gradeLevel" : {"!=":"Grade 1"},
		"ageGroup" : ["5-6"],
		"status": ["Live"]
     }
  }
}
```
> Sample 3 - Search for content with 'ne' filter
```javascript
{
  "request": {
     "filters": {
                "objectType": ["Content"],
		"contentType": ["Story", "Worksheet", "Collection", "Game"],
		"gradeLevel" : {"ne":"Grade 1"},
		"ageGroup" : ["5-6"],
		"status": ["Live"]
     }
  }
}
```
> Sample 4 - Search for content with 'NE' filter
```javascript
{
  "request": {
     "filters": {
                "objectType": ["Content"],
		"contentType": ["Story", "Worksheet", "Collection", "Game"],
		"gradeLevel" : {"NE":"Grade 1"},
		"ageGroup" : ["5-6"],
		"status": ["Live"]
     }
  }
}
```