# Json Viewer

The Auckland Museum API provided responses using the JSON data standard. In order to view the data that the API sends back you will need some way to view JSON data. We recommend you install a JSON viewer for your browser.

<html>
<body>
<!--StartFragment-->
-- | -- 
Chrome: [JSON View extension](https://chrome.google.com/webstore/detail/json-viewer/gbmdgpbipfallnflgajpaliibnhdgobh)
Firefox: [JSON View extension](https://addons.mozilla.org/en-us/firefox/addon/jsonview/)
Safari: [JSON formatter extension](https://github.com/rfletcher/safari-json-formatter)
<!--EndFragment-->
</body>
</html>

# Query string syntax

<html>
<body>
<!--StartFragment-->

syntax | usage | Example | link
-- | -- | -- | --
%20 | Used in place of a gap in a string, ie; `` `` | Search for records containing Edmund Hillary | https://collection-api.aucklandmuseum.com/api/v3/opacobjects?query=edmund%20hillary |
- | Must not be present | Search for ice axe and not Hillary | https://collection-api.aucklandmuseum.com/api/v3/opacobjects?query=ice%20axe%20-hillary

<!--EndFragment-->
</body>
</html>

- | Must not be present | Search for ice axe and not Hillary | https://collection-api.aucklandmuseum.com/api/v3/opacobjects?query=ice%20axe%20-hillary
+ | Must be present | Search for Hillary, Nepal must be present | collection-api.aucklandmuseum.com/api/v3/opacobjects?query=hillary%20+nepal
OR | Contains either search term | Search for both Hillary and Tenzing | https://collection-api.aucklandmuseum.com/api/v3/opacobjects?query=hillary%20or%20tenzing
_missing_ | Field has no value | Results missing a Title field | http://api.aucklandmuseum.com/search/collectionsonline/_search?q=_missing_:dc_title
_exists_ | Field must have a value | Results must contain the language field | http://api.aucklandmuseum.com/search/collectionsonline/_search?q=_exists_:language

<!--EndFragment-->
</body>
</html>

Due to the number of Person records in the system you may wish to add the following to the end of any general queries:

``-type=am_MilitaryPerson -type:ecrm_E21``

## Wildcards and Fuzziness

<html>
<body>
<!--StartFragment-->

syntax | usage | Example
-- | -- | --
? | replace a single character | http://api.aucklandmuseum.com/search/collectionsonline/_search?q=auc?land
* | replace zero or more characters | http://api.aucklandmuseum.com/search/collectionsonline/_search?q=auck*
~ | search for terms that are similar to, but not exactly like our search terms | http://api.aucklandmuseum.com/search/collectionsonline/_search?q=aptery~1

<!--EndFragment-->
</body>
</html>

# Simple Range Searches 

Inclusive ranges are specified with square brackets [min TO max] dc_date:[2012-01-01 TO 2012-12-31]

[http://api.aucklandmuseum.com/search/collectionsonline/_search?q=dc_date:[1950-01-01 TO 2012-01-01]](http://api.aucklandmuseum.com/search/collectionsonline/_search?q=dc_date:%5B1950-01-01%20TO%202012-01-01%5D)

# Boosting 

We can use the boost operator ^ to make one term more relevant than another. In this example we want all vases, but we are partially interested in vases with flowers on them

[http://api.aucklandmuseum.com/search/collectionsonline/_search?q=dc_title:vase +flower^2](http://api.aucklandmuseum.com/search/collectionsonline/_search?q=dc_title:vase%20flower%5E2)

The default boost value is 1, but can be any positive floating point number. Boosts between 0 and 1 reduce relevance.

Boosts can also be applied to phrases or to groups

# Fields available for query-string searches 

Instead of an all text field search we can also specify certain fields in a query string search. If we only wanted to search the description field we would use: http://api.aucklandmuseum.com/search/collectionsonline/_search?q=dc_description:dog

<html>
<body>
<!--StartFragment-->

field | usage | example
-- | -- | --
dc_contributor | The person associated with the record. This could be the field collector, author, creator or classifier. | http://api.aucklandmuseum.com/search/collectionsonline/_search?q=dc_contributor:Robin+Morrison
dc_date | Searches the Text date fields - for complex date searches see below | http://api.aucklandmuseum.com/search/collectionsonline/_search?q=dc_date:1985
dc_description | The free text description of the object | http://api.aucklandmuseum.com/search/collectionsonline/_search?q=dc_description:dog
dc_identifier | If you know the museums identification number for the object | http://api.aucklandmuseum.com/search/collectionsonline/_search?q=dc_identifier:2008.30.1
dc_format | Used in Documentary Heritage to show the file format or physical medium of the object | http://api.aucklandmuseum.com/search/collectionsonline/_search?q=dc_format:film
dc_place | Concatenation of all places data (place made, place found, place acquired, place published, place associated place captured) | http://api.aucklandmuseum.com/search/collectionsonline/_search?q=dc_place:auckland
dc_title | The name given to the record. | http://api.aucklandmuseum.com/search/collectionsonline/_search?q=dc_title:ice axe
department | The Collection area responsible for the record. | http://api.aucklandmuseum.com/search/collectionsonline/_search?q=department:Botany
culturalOrigin |   | http://api.aucklandmuseum.com/search/collectionsonline/_search?q=culturalOrigin:samoan
documentType |   | http://api.aucklandmuseum.com/search/collectionsonline/_search?q=documentType:serial
gender | Used in Person dataset and Natural Science Specimens | http://api.aucklandmuseum.com/search/collectionsonline/_search?q=gender:male
geoSubject | The geographic subject heading associated with the object | http://api.aucklandmuseum.com/search/collectionsonline/_search?q=geoSubject:Hawke's Bay
kindOfSpecimen |   | http://api.aucklandmuseum.com/search/collectionsonline/_search?q=kindOfSpecimen:bones
localityDescription |   | http://api.aucklandmuseum.com/search/collectionsonline/_search?q=localityDescription:browns bay
notes | Free text additional notes | http://api.aucklandmuseum.com/search/collectionsonline/_search?q=notes:Auckland
subjectCategory | Used in the History Collection | http://api.aucklandmuseum.com/search/collectionsonline/_search?q=subjectCategory:war
subjectStatus | Library Of Congress Subject Headings used in Documentary Heritage Collections | http://api.aucklandmuseum.com/search/collectionsonline/_search?q=subjectStatus:Sheep
collection |   | http://api.aucklandmuseum.com/search/collectionsonline/_search?q=collection:Melanesian+Mission
content |   | http://api.aucklandmuseum.com/search/collectionsonline/_search?q=content:
language |   | http://api.aucklandmuseum.com/search/collectionsonline/_search?q=language:samoan
keyword |   | http://api.aucklandmuseum.com/search/collectionsonline/_search?q=keyword:Auckland
responsibility |   | http://api.aucklandmuseum.com/search/collectionsonline/_search?q=responsibility:edmund+hillary
copyright |   | http://api.aucklandmuseum.com/search/collectionsonline/_search?q=copyright:CC

<!--EndFragment-->
</body>
</html>field	usage	example
dc_contributor	The person associated with the record. This could be the field collector, author, creator or classifier.	http://api.aucklandmuseum.com/search/collectionsonline/_search?q=dc_contributor:Robin+Morrison
dc_date	Searches the Text date fields - for complex date searches see below	http://api.aucklandmuseum.com/search/collectionsonline/_search?q=dc_date:1985
dc_description	The free text description of the object	http://api.aucklandmuseum.com/search/collectionsonline/_search?q=dc_description:dog
dc_identifier	If you know the museums identification number for the object	http://api.aucklandmuseum.com/search/collectionsonline/_search?q=dc_identifier:2008.30.1
dc_format	Used in Documentary Heritage to show the file format or physical medium of the object	http://api.aucklandmuseum.com/search/collectionsonline/_search?q=dc_format:film
dc_place	Concatenation of all places data (place made, place found, place acquired, place published, place associated place captured)	http://api.aucklandmuseum.com/search/collectionsonline/_search?q=dc_place:auckland
dc_title	The name given to the record.	http://api.aucklandmuseum.com/search/collectionsonline/_search?q=dc_title:ice axe
department	The Collection area responsible for the record.	http://api.aucklandmuseum.com/search/collectionsonline/_search?q=department:Botany
culturalOrigin		http://api.aucklandmuseum.com/search/collectionsonline/_search?q=culturalOrigin:samoan
documentType		http://api.aucklandmuseum.com/search/collectionsonline/_search?q=documentType:serial
gender	Used in Person dataset and Natural Science Specimens	http://api.aucklandmuseum.com/search/collectionsonline/_search?q=gender:male
geoSubject	The geographic subject heading associated with the object	[http://api.aucklandmuseum.com/search/collectionsonline/_search?q=geoSubject:Hawke's](http://api.aucklandmuseum.com/search/collectionsonline/_search?q=geoSubject:Hawke%27s) Bay
kindOfSpecimen		http://api.aucklandmuseum.com/search/collectionsonline/_search?q=kindOfSpecimen:bones
localityDescription		http://api.aucklandmuseum.com/search/collectionsonline/_search?q=localityDescription:browns bay
notes	Free text additional notes	http://api.aucklandmuseum.com/search/collectionsonline/_search?q=notes:Auckland
subjectCategory	Used in the History Collection	http://api.aucklandmuseum.com/search/collectionsonline/_search?q=subjectCategory:war
subjectStatus	Library Of Congress Subject Headings used in Documentary Heritage Collections	http://api.aucklandmuseum.com/search/collectionsonline/_search?q=subjectStatus:Sheep
collection		http://api.aucklandmuseum.com/search/collectionsonline/_search?q=collection:Melanesian+Mission
content		http://api.aucklandmuseum.com/search/collectionsonline/_search?q=content:
language		http://api.aucklandmuseum.com/search/collectionsonline/_search?q=language:samoan
keyword		http://api.aucklandmuseum.com/search/collectionsonline/_search?q=keyword:Auckland
responsibility		http://api.aucklandmuseum.com/search/collectionsonline/_search?q=responsibility:edmund+hillary
copyright		http://api.aucklandmuseum.com/search/collectionsonline/_search?q=copyright:CC

# How to find a record if you know the ID

We can specify the address of the record — the collections area, object or library sub-collection, and the ID of the record. Using those three pieces of information, we can return the original JSON document:

eg. http://api.aucklandmuseum.com/id/library/ephemera/13270

```json
	naturalsciences/object/{ID}  
	library/photography/{ID}  
	library/manuscriptsandarchives/{ID}  
	library/paintinganddrawings/{ID}  
	library/catalogq40/{ID}  
	library/ephemera/{ID} 
```

# Complex searches

Query-string search is handy for ad hoc searches, but it has limitations. We can use the Elasticsearch Domain-specific language (DSL) to build much more complicated, robust queries. For these searches we will be POST data to the API. To do this you will require a API Client - software that will allow you interact with our API. For Chrome you can use [Postman](https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop?hl=en) or [Advanced REST Client](https://chrome.google.com/webstore/detail/advanced-rest-client/hgmloofddffdnphfgcellkdfbfbjeloo)

We have instructions how to set these up [here](https://github.com/amcollections/APIDocs/wiki/Postman-Set-Up#setting-up-postman-with-auckland-museum-api)

The search URL remains the same: http://api.aucklandmuseum.com/search/collectionsonline/_search 

The basic all text set up will look like this:
```json
{
    "query": {
        "query_string": {
            "query": "Cat"
        }
    }
 }
```
You can use all the standard search operators in the query:
```json
{
    "query": {
        "query_string": {
            "query": "Cat +dog -kitten"
        }
    }
 }
```
Lets try searching just the free text field "dc_description" for references to the Victoria Cross.
```json
{
    "query" : {
        "match" : {
            "dc_description" : "Victoria Cross",
     
        }
    }
}
```json
#Boolean Searches
```json
	{  
	    "query" : {  
	        "bool": {  
	            "must": {  
	                "match" : {  
	                    "firstName" : "Edmund"   
	                }  
	            },  
	            "filter": {  
	                "range" : {  
	                    "_score" : { "gt" : 8 }   
	                }  
	            }  
	        }  
	    }  
	}  
{
  "query": {
    "bool": {
      "should": [
        { "match": { "am_documentNotes":  "Vol1" }},
        { "match": { "am_embarkationBody.rdf_value": "6th*"   }}
      ]
    }
  }
}
```
#Selecting a list of records

If you have a list of known records.

http://api.aucklandmuseum.com/search/collectionsonline/_search
```json
{
    "query" :{
        "ids": {
            "values": [
                "http://api.aucklandmuseum.com/id/humanhistory/object/65211",
                "http://api.aucklandmuseum.com/id/humanhistory/object/657199"
        ]
        }
    }
}
```
Boolean Searches.
```json
{
    "query" : {
        "bool": {
            "must": {
                "match" : {
                    "firstName" : "Edmund" 
                }
            }
        }
    }
}
```
# Faceted Search

Elasticsearch has functionality called aggregations, which allow you to generate sophisticated analytics over the data. Agrregations can be run over all the available fields. We are setting the ``size`` to zero as we don’t need the actual search results we just want the summary. Returning zero hits will also speeds up the query.
```json
{
  "size":0, 
  "aggs": {
    "Format": {
      "terms": { "field": "dc_format" }
    }
  }
}
```
Or the most common surname:
```json
{
   "size":0,  
   "aggs": {
    "FamilyName": {
      "terms": { "field": "familyName" }
    }
  }
}
```
# Complex Facets
```json
{
   "size" : 0,
   "aggs": {
      "LastModified": {
         "date_histogram": {
            "field": "lastModifiedOn",
            "interval": "day", 
            "format": "yyyy-MM-dd" 
         }
      }
   }
}
```
# Nested Fields
```json
{
  "size" : 0,
  "aggs": {
    "accession date": { 
      "nested": {
        "path": "period"
      },
      "aggs": {
        "by_month": {
          "date_histogram": { 
            "field":    "period.accession.end",
            "interval": "month",
            "format":   "yyyy-MM"
          }	
        }
      }
   }
}
}
```

This query doesn't include any months with 0 results - if you require this data (for creating graphs etc) then the following parameters can be added

# Geographical Bounding Box Search

The geo_distance filter draws a circle around the specified location and finds all documents that have a geo-point within that circle:
```json
{
  "query": {
    "filtered": {
      "filter": {
        "geo_distance": {
          "distance": "100km", 
          "geopos": { 
            "lat":  36.5,
            "lon": 175
          }
        }
      }
    }
  }
}
```
# Errors 200 search results found
400 bad request
404 not found

# Pagination

By default, a search will only return the top 10 results, you can use size and from to change how many results you can view.
Beware of paging too deep or requesting too many results at once. Results are sorted before being returned and large requests may results in a timeout error.

http://api.aucklandmuseum.com/search/_search?q=dc_description:cat&size=100

# Media 

The /id/media endpoint is used to obtain media (images and pdf documents) that’s associated with subjects.

In this example, we’re looking for the image whose URI is http://api.aucklandmuseum.com/id/media/v/232518. This URI is fully resolvable and by default, will return the original image.

The API provides the same image in multiple sizes, depending on the query parameter rendering.

The following table summarises the renderings available for the various media rdf:type’s.

<html>
<body>
<!--StartFragment-->

rdf:type | rendering | note
-- | -- | --
ecrm:E38_Image | original.jpg | The original jpeg
ecrm:E38_Image | thumbnail.jpg | jpeg image with a fixed width of 70px
ecrm:E38_Image | preview.jpg | jpeg image with a fixed height of 100px
ecrm:E38_Image | standard.jpg | jpeg image with a fixed with of 440px and a fixed height of 440px
ecrm:E31_Document | original.pdf | The original PDF
ecrm:E31_Document | original.jpg | JPEG of the first page of the PDF

<!--EndFragment-->
</body>
</html>

Getting the image with the URI and a rendering is simple. Just use the URI along with an appropriate value for the query parameter rendering and an appropriate Accept header:

http://api.aucklandmuseum.com/id/media/v/232518?rendering=preview.jpg

The response is the preview version of the original image with content type image/jpeg.



