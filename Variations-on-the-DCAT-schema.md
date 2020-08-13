As mentioned before, there are several different platform technologies such as **ArcGIS Open Data Portals (HUB)** and **Socrata**. These platforms have slightly different metadata schemas and different levels of consistency in how each element is formatted. 

The biggest differences between those two schemas are that :

- **distribution**

  ArcGIS Open Portals have categories named ***shapefile*** and ***ESRI Rest API*** . These terms make it easy for us to obtain the download urls and other format information, while Socrata doesn’t provide such categories.

- **Spatial**

  This field provides bounding box coordinates. The Socrata scheme doesn't have the spatial coverage of the study area. 