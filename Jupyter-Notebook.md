1. Open the Start menu and find the **Jupyter Notebook (anaconda 3)** under the ***Anaconda3*** folder. And Jupyter Notebook opens automatically in a new browser window. 
<p float="left" align="center">
  <img src="https://user-images.githubusercontent.com/66186715/90192790-440a3880-dd89-11ea-8fd4-0159ccf78045.png" width="200" />
  <img src="https://user-images.githubusercontent.com/66186715/90192871-6c923280-dd89-11ea-8a44-9e8f511d3216.png" width="500" /> 
</p>

2. Find ***dcat-metadata*** folder cloned from GitHub repository. 

   For me, it’s `Documents -> GitHub -> dcat-metadata`.
   
<p align="center">
  <img src="https://user-images.githubusercontent.com/66186715/90192812-4ec4cd80-dd89-11ea-8f48-82a450a155ce.png" width="700"/>
</p>  

3. Open the **harvest.ipynb**, scroll down to the cell `Step 2: Manual Items to Change!`. Same as the **harvest.py**, some changes need to be made manually. Jupyter Notebook would autosave all the changes for us. 

   - **ActionDate** - The date the script is being run
   - **PreviousActionDate** - The date of the previous re-accession
   - **directory** - the file path of the ***dcat-metadata*** folder
   <br>
   
   > Note that if you are using MAC or Linux operating system, please use the directory below.

<p align="center">
  <img src="https://user-images.githubusercontent.com/66186715/90192919-86337a00-dd89-11ea-8369-2dcca35b38e9.png" width="600"/>
</p>     

4. Click on the **Kernel** tab in the middle of the menu at the top of the notebook, choose **Restart & Run All** to run the script. 

   Click on the button **Restart and Run All Cells** in the pop-up.

<p align="center">
  <img src="https://user-images.githubusercontent.com/66186715/90193061-c7c42500-dd89-11ea-99a9-67e125b93ee3.png" width="600"/>
  <img src="https://user-images.githubusercontent.com/66186715/90193068-cdba0600-dd89-11ea-8531-b44875927940.png" width="600"/>
</p>     

5. Below the cell `Step 7: Check deleted and newly added links`, the script will print portalName and URL after it loops through the older JSON files.

   If you see the notification `There is no comparison json for ***`, meaning that it is a new data portal added this month. 

   When you see the `In [8]`, the script has been successfully run! 
 
<p align="center">
  <img src="https://user-images.githubusercontent.com/66186715/90193085-d7dc0480-dd89-11ea-8306-443a43ef6856.png" width="600"/>
  <img src="https://user-images.githubusercontent.com/66186715/90193184-11147480-dd8a-11ea-8709-7fbbf08681a5.png" width="650"/>
</p>   
 
6. Click on the **File** tab in the left of the menu at the top of the notebook, choose **Close and Halt** to shutdown this notebook’s kernel and close the window. 

   And then type in `Ctrl + C` twice in the Jupyter Notebook (anaconda 3) to shutdown the Jupyter Notebook server. 

   Now, you have successfully closed your notebook! 

<p align="center">
  <img src="https://user-images.githubusercontent.com/66186715/90193512-ba5b6a80-dd8a-11ea-8e07-12c6d2bc9026.png" width="600"/>
  <img src="https://user-images.githubusercontent.com/66186715/90193517-bc252e00-dd8a-11ea-8b2c-98f3fba51522.png" width="600"/>
</p>  

7. Go to the ***reports*** folder, use **Date modified** column to sort files in descending order. Three csv reports generated just now would go to the top. 

> Tip: Make sure the file size isn’t 0 KB, otherwise you may get into trouble.

<p align="center">
  <img src="https://user-images.githubusercontent.com/66186715/90193576-de1eb080-dd8a-11ea-8131-442c66ba8aa8.png" width="600"/>
</p>     

8. Same as before, go to ***jsons*** folder, check if JSON files are downloaded.

<p align="center">
  <img src="https://user-images.githubusercontent.com/66186715/90193639-fa225200-dd8a-11ea-9063-992dd7c02307.png" width="600"/>
</p>    