We use python scripts to process a monthly metadata harvesting. The scripts are stored in the Github repository [BTAA-Geospatial-Data-Project](https://github.com/BTAA-Geospatial-Data-Project)/[dcat-metadata](https://github.com/BTAA-Geospatial-Data-Project/dcat-metadata). Before jumping into how to run them, let’s take a look at the file structure. 



## Python Scripts

There are two versions of scripts to keep track of changes in ArcGIS Open Portals: 

- **harvest.py** - run in Python 3 from the command line.
- **harvest.ipynb** *-* opened with Anaconda3 Jupyter Notebook. 



The scripts will compare previously harvested JSON files based on data portals from **arcPortals.csv**, generate a full copy of the current JSON files (*stored in **jsons** folder*): 

- **portalName_YYYYMMDD.json**

and then produce three CSV reports (*stored in **reports** folder*): 

- **allNewItems_YYYYMMDD.csv**
- **allDeletedItems_YYYYMMDD.csv**
- **portal_status_report_YYYYMMDD.csv**

> YYYYMMDD appended to the end of the filename indicates the date when processing the metadata. 



Briefly speaking, the script accomplishes the task with the following steps:

1. Set up a loop to walk through the data portal’s metadata listed in **arcPortals.csv**. 
   - Use the *URL* column to open the webpage, load the metadata in JSON format.
   - Download the metadata as new JSON files - **portalName_YYYYMMDD.json**. 

2. Transform JSON files into spreadsheets

   - Make a list of the identifiers for all the items from older JSON files (*stored in **json folder***) and the date is typically last month.

   - Compare the identifiers of each item from newly downloaded JSON files against the list of identifiers created below. 

     - If the older JSON file does not exist, meaning that this is a new portal, every item in this portal will be treated as new. Or if the identifier appears in the new JSON file but not the older one, meaning that this item has been added, the script will add selected fields into dictionary of new items:

       1. key: Identifier
       2. value: A list of values capturing from JSON file based on [DCAT fields	](https://docs.google.com/spreadsheets/d/1dZoO1WZeyfWJnxqT9x7lJsH0MsSqlih8T-mXXjvzLNU/edit#gid=540033253)

       ```python
       {
           Identifier1: ["Title", "Alternative", "Description", ...],
           Identifier2: ["Title", "Alternative", "Description", ...],
           ...
       }
       ```

     - If the identifier from older metadata no longer exists, meaning that this item has been deleted, the script will also add selected fields into a dictionary of deleted items:

       1. key: Identifier
       2. value: A list of values including identifier, landingpage and portalName 

       ```python
       {
           Identifier1: ["Title", "landingpage", "portalName"],
           Identifier2: ["Title", "landingpage", "portalName"],
           ...
       }
       ```

     - Collect information to print status report

       1. key: Identifier
       2. value: A list of values including the total number of data resources in the portal regardless of data format, as well as the number of added and deleted items

       ```python
       {
           Identifier1: [len(newJSON), len(newItems), len(deleteItems)],
           Identifier2: [len(newJSON), len(newItems), len(deleteItems)],
           ...
       }
       ```

       This dictionary is used to print the csv report for new items.The script prints CSV reports that include datasets that have been newly added - **allNewItems_YYYYMMDD.csv** and deleted - **allDeletedItems_YYYYMMDD.csv** since the last time the script was run. Also, it produces a status report - **portal_status_report_YYYYMMDD.csv**.

       Note that **allNewItems_YYYYMMDD.csv** and **allDeletedItems_YYYYMMDD.csv** only contain items whose genre is either `Shapefile` or `Aerial imagery`.

       

## CSV file

- **arcPortals.csv** 

  This csv file contains 5 columns with details about data portals to be checked for new and deleted records: 

> PortalName | URL | provenance | publisher | spatialCoverage



## Folders

- **jsons** - store json files
- **reports** - store csv files
- **socrata** - similar as before, this folder contains scripts to harvest data from portals using Socrata schema
  - **jsons**
  - **reports**
  - **socrata.py**
  - **SocrataPortal.csv**

- **olderScriptsAndWorkingCopies** - store old scripts