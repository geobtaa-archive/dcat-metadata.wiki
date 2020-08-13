As mentioned before, there are several different platform technologies such as **ArcGIS Open Data Portals (HUB)** and **Socrata**. These platforms have slightly different metadata schemas and different levels of consistency in how each element is formatted. 

The biggest differences between those two schemas are that :

- **distribution**

  ArcGIS Open Portals have categories named ***shapefile*** and ***ESRI Rest API*** . These terms make it easy for us to obtain the download urls and other format information, while Socrata doesn’t provide such categories.

- **Spatial**

  This field provides bounding box coordinates. The Socrata scheme doesn't have the spatial coverage of the study area. 

<br>

### DCAT fields implemented in standard ArcGIS Hub and Socrata data portals

| DCAT top level fields | GBL Template                                      | Multivalued? | Contains subfields? | ArcGIS | Socrata |
| --------------------- | ------------------------------------------------- | :----------: | :-----------------: | :----: | :-----: |
| identifier            | Identifier                                        |              |                     |   x    |    x    |
| license               | *Not used yet, but may become Access Rights soon* |              |                     |   x    |         |
| langdingPage          | Information                                       |              |                     |   x    |    x    |
| title                 | Title                                             |              |                     |   x    |    x    |
| description           | Description                                       |              |                     |   x    |    x    |
| keyword               | Keyword                                           |      x       |                     |   x    |    x    |
| issued                | Date Issued                                       |              |                     |   x    |    x    |
| modified              | *Not used*                                        |              |                     |   x    |    x    |
| publisher             | Publisher                                         |              |          x          |   x    |    x    |
| contactPoint          | *Not used*                                        |              |          x          |   x    |    x    |
| accessLevel           | *Not used*                                        |              |                     |   x    |    x    |
| distribution          | (multiple References)                             |      x       |          x          |        |    x    |
| spatial               | Bounding Box                                      |              |                     |   x    |         |
| theme                 | *Not used*                                        |      x       |                     |   x    |    x    |

<br>

### A comparison of the Distribution object in ArcGIS Hub vs Socrata data portals

| Distribution    | ArcGIS                                                       | Socrata                                                      |
| --------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| title           | A string label for display                                   | *Not used*                                                   |
| format          | A string label denoting the file format                      | *Not used*                                                   |
| mediaType       | Controlled list of mimetypes from [IANA](https://www.iana.org/assignments/media-types/media-types.xhtml) | Controlled list of mimetypes from [IANA](https://www.iana.org/assignments/media-types/media-types.xhtml) |
| accessURL       | All links are put in this fields (usually)                   | *Not used*                                                   |
| downloadURL     | *Not used, though it was a ArcGIS Hubs at one time and may still be present in some instances* | All links are put in this field, so we need to query the link itself to look for the phrase `format=Shapefile` |
| describedBy     | *Not used*                                                   | Link to RDF, JSON, SVC, XML type files                       |
| describedByType | *Not used*                                                   | Similar to media type - controlled list from [IANA](https://www.iana.org/assignments/media-types/media-types.xhtml) |

<br> 

### The connections between the Title, Format, and mediaType fields under Distribution for ArcGIS Hub data portals

| Title              | Format    | mediaType (mediatypes)               | Comments                                                     |
| ------------------ | --------- | ------------------------------------ | ------------------------------------------------------------ |
| ArcGIS Hub Dataset | Web Page  | text/html                            | This is the same link as the top level landingPage           |
| Esri Rest API      | Esri REST | application/json                     | This is used for all of the web services. To differentiate between FeatureServer, MapServer, and ImageServer, we also have to query the web service link itself. <br>A tricky part of this one is that it is also used for web map applications. If the web service link does not contain one of the “...Server” terms, it is probably an external link and not added to our portal. |
| GeoJSON            | GeoJSON   | application/vnd.geo+json             |                                                              |
| CSV                | CSV       | text/csv                             |                                                              |
| KML                | KML       | application/vnd.google-earth.kml+xml |                                                              |
| Shapefile          | ZIP       | application/zip                      | Since shapefiles get zipped, there is no mimetype specifically for them |