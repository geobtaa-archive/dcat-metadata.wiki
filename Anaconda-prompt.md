1. Open the Start menu and find the **Anaconda prompt** under the **_Anaconda3_** folder
<p float="left" align="center">
  <img src="https://user-images.githubusercontent.com/66186715/90172055-0fd25000-dd68-11ea-870d-db6bed9c1040.png" width="200" />
  <img src="https://user-images.githubusercontent.com/66186715/90172697-01386880-dd69-11ea-9689-246c69226e15.png" width="655" /> 
</p>

2. Type in `cd C:\Users\Zhouy\Documents\GitHub\dcat-metadata`
   <br><br>
   This command helps change from base directory to working directory where you put the ***dcat-metadata*** folder cloned from GitHub repository.<br> 
   For me, it’s `C:\Users\Zhouy\Documents\GitHub\dcat-metadata`. 

   >The command **cd** (Change Directory) enables you to navigate to another folder. 

   >If the ***dcat-metadata*** folder is located in a different drive, for example, you can use the command **`E:`** to direct to **E** drive 
  
<p align="center">
  <img src="https://user-images.githubusercontent.com/66186715/90172666-f8e02d80-dd68-11ea-8cc5-6d0776ee1a07.png" width="600"/>
</p>

3. Navigate to the ***dcat-metadata*** folder, some changes need to be made manually for the Python script. Open **harvest.py**, scroll down to a section commented as *Manual items to change!* Remember to save the script after editing. 

   - **directory** - the file path of the ***dcat-metadata*** folder
   <br>

   > Note that if you are using MAC or Linux operating system, please use the directory below.


   ```python
   ######################################
   
   ### Manual items to change!
   
   ## names of the main directory containing folders named "jsons" and "reports"
   ## Windows:
   directory = r'C:\Users\Zhouy\Documents\GitHub\dcat-metadata'
   ## MAC or Linux:
   ## directory = r'D:/Library RA/GitHub/dcat-metadata-master'
   
   ## csv file contaning portal list
   portalFile = 'arcPortals.csv'
   
   ## list of metadata fields from the DCAT json schema for open data portals desired in the final report
   fieldnames = ['Title', 'Alternative Title', 'Description', 'Language', 'Creator', 'Publisher', 'Genre',
                 'Subject', 'Keyword', 'Date Issued', 'Temporal Coverage', 'Date Range', 'Solr Year', 'Spatial Coverage',
                 'Bounding Box', 'Type', 'Geometry Type', 'Format', 'Information', 'Download', 'MapServer', 
                 'FeatureServer', 'ImageServer', 'Identifier', 'Provenance', 'Code', 'Is Part Of', 'Status',
                 'Accrual Method', 'Date Accessioned', 'Rights', 'Access Rights', 'Suppressed', 'Child']
   
   ## list of fields to use for the deletedItems report
   delFieldsReport = ['identifier', 'landingPage', 'portalName']
   
   ## list of fields to use for the portal status report
   statusFieldsReport = ['portalName', 'total', 'new_items', 'deleted_items']
   #######################################
   ```

4. In the Anaconda prompt, type in `python harvest.py` to execute the script

   The script will print portalName and URL after it loops through the older JSON files.<br> 
   If you see the notification `There is no comparison json for ***`, meaning that it is a new data portal added this month.<br>
   When you see the file path again, the script has been successfully run!  
   
<p float="left" align="center">
  <img src="https://user-images.githubusercontent.com/66186715/90172807-25944500-dd69-11ea-82d2-1aef7b2135ef.png" width="550" />
  <img src="https://user-images.githubusercontent.com/66186715/90172867-393fab80-dd69-11ea-942e-9369ada84d0c.png" width="550" /> 
</p>   

5. Go to the ***reports*** folder, use **Date modified** column to sort files in descending order. Three csv reports generated just now would go to the top. 

   > Tip: Make sure the file size isn’t 0 KB, otherwise you may get into trouble. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/66186715/90172909-43fa4080-dd69-11ea-9231-c2960e36a3b4.png" width="600"/>
</p>

6. Same as before, go to ***jsons*** folder, check if JSON files are downloaded. 
<p align="center">
  <img src="https://user-images.githubusercontent.com/66186715/90172922-465c9a80-dd69-11ea-95f4-09b04f7afa56.png" width="600"/>
</p>