# Specifying the Dataset

Our data in Collections Online is split into two primary datasets, Objects and People. The path parameters for each are as follows, 

For _Objects_: ```https://collection-api.aucklandmuseum.com/api/v3/opacobjects/```

For _People_: ```https://collection-api.aucklandmuseum.com/api/v3/opacpersons/```

# Collection Areas

Tāmaki Paenga Hira's Data is split into three primary collection areas: Natural Science, Human History and Documentary Heritage. The path parameters for each are as follows, 

**Natural Science**

Auckland Museum protects and cares for approximately 1.5 million natural science specimens in collections that have been built over 150 years. The focus of the collections is northern New Zealand, but they also contain material from the rest of the country, the South West Pacific and other parts of the world.    

```https://collection-api.aucklandmuseum.com/api/v3/opacobjects?view=label&facet=collection_area%3ANatural+Science```  
  

**Human History**

Auckland Museum is kaitiaki for nearly 200,000 human history objects, in collections that have been developed and cared for over 150 years. This endpoint provides data from the following human history collections:   

```https://collection-api.aucklandmuseum.com/api/v3/opacobjects?view=label&facet=collection_area%3AHuman+History```  

  

**Documentary Heritage** 

The Documentary Heritage collection is an authoritative source of images depicting New Zealand and Pacific culture and history, including photographs, prints, drawings, posters and paintings. The photograph collection in particular is a major New Zealand collection. This endpoint provides data from the following documentary heritage collections: 
  
```https://collection-api.aucklandmuseum.com/api/v3/opacobjects?view=label&facet=collection_area%3ADocumentary+Heritage``` 

# Departments   

If we wished to specify which department we wanted to search within a collection area, we would use the query search perimeter: ```view=label&facet=department%3A{department name}``` 
  
In some instances, a department may fall under the care of more than one collection area (ie; a manuscript that is both a Human History object, as well as a Documentary Heritage object) - these instances it will be available under the facet for the department without the need to specify collection area, but if you wished to narrow your results to only one specific collection area, that could be included as an additional facet in your query string parameter. 
 
 
These endpoints provides data from the following 

**Natural Sciences** departments:  

 
> ```Botany```   

> ```Entomology```  

>  
> ```Geology```  

> ```Land+mammals``` 
>  

> ```Marine```  

> ```Reptiles+and+amphibians``` 

  

  

  

**Human History** departments: 

> ```Pacific``` 

>   

> ```History``` 

>   

> ```Applied+Arts+and+Design``` 

>   

> ```Archaeology``` 

>   

> ```War+History``` 

>   

> ```Social+History``` 

>   

> ```World``` 

>   

> ```Māori``` 

>   

> ```Pictorial``` 

>   

> ```Manuscripts``` 

  

  

and **Documentary Heritage** departments:   

> ```Photography``` 

> ```Publications``` 

> ```Ephemera```

> ```Manuscripts``` 

> ```Museum+archives``` 

> ```Art``` 

> ```Reference+collection``` 

> ```Documentary+heritage``` 

> ```History``` 

> ```Pictorial``` 

> ```War History``` 


<html>
<body>
<!--StartFragment-->

API  identifier | Object Display Field
-- | --
name | Name/Title
collection_area | Collection Area
department | Department
type_status | Type Status
classification | Classification
taxonomic_classification | Classification
subject | Subject
media_materials | Media/Materials
accession_no | Accession Number
cultural_origin | Cultural Origin
scientific_name | Scientific Name
other_id | Other ID
other_id_type | Other ID type
specimen_category | Specimen Category
tags | Tags
member_object | Member Object
is_part_of | Is Part Of
related_objects | Related Objects
external_object_id |  
thumbnail_caption | Thumbnail Caption
creator | Creator
secondary_creator | Secondary Creator
subject_person | Subject Person
site_collector | Collector
provenance_person | Provenance Person
field_collector | Field Collector
assoc_person | Associated Person
classifier | Classifier
role | Role
av_link | AV link
object_av_link | Object AV Link
external_file_name | External File name
restriction | Restriction
type_title | Type/Title
description | Description
last_modified | Last update
title_person_name | Name
life_date_notes | Life Date Notes
record_type | Record Type
accession_date | Accession Date
assoc_date | Associated Date
assoc_event | Associated Event
assoc_notes | Associated Notes
assoc_place | Associated Place
assoc_role | Associated Role
level_current_record | Level of Current Record
collection | Collection
collection_type | Collection Type
common_name | Common Name
contributor_publisher | Contributor/Publisher
copyright | Rights
credit_line | Credit Line
document_pg_number | Document Pg Number
documentation | Documentation
edition | Edition/State/Version
field_collection_date | Field Collection Date
field_collection_notes | Field Collection Notes
field_collection_latitude_from | Field Collection latitude/longitude
field_collection_latitude_precision | Field Collection Latitude Precision
field_collection_longitude_from | Field Collection Longitude From
field_collection_longitude_precision | Field Collection Longitude Precision
field_collection_place | Field Collection Place
field_collection_site | Field Collection Site
id | system id
isbn_issn | ISBN/ISSN
language | Language
language_description | Language Description
last_update | Last Update
locality_description | Locality Description
measurement_description | Measurement Description
measurement_reading | Measurement Reading
media_materials_notes | Media/Materials Notes
object_type | Object Type
opacObjectId | Object ID
other_name | Other Name
other_name_type | Other Name Type
physical_description | Physical Description
period | Period
place | Place
date | Date
prod_date_notes | Primary Production Date Notes
technique | Technique
provenance_details | Provenance Details
public_access_text | Public Access Text
serial_holdings | Serial Holdings
sex | Sex
signature_marks | Signature and Marks
site_altitude_from | Altitude from
site_collection_date | Collection Date
site_collection_method | Collection Method
site_collector | Collector
site_depth_from | Depth from
site_description | Site Description
site_habitat_notes | Habitat Notes
site_latitude | Site latitude/longitude
site_latitude_precision | Latitude Precision
site_longitude | Longitude
site_longitude_precision | Longitude Precision
site_region | Region
specimen_category | Specimen Category
storage_method | Storage Method
stratigraphy | Stratigraphy
style | Style
subject_category | Subject Category
subject_notes | Subject Notes
taxon_family | Family
taxon_genus | Genus
taxon_order | Order
taxon_species | Species
taxon_subname | Subname
taxon_superfamily | Superfamily
te_reo_name | Te reo Name

<!--EndFragment-->
</body>
</html>
