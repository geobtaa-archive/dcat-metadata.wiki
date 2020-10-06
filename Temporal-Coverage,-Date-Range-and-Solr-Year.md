#### Temporal Coverage, Date Range and Solr Year

1. Similar as before, choose the first column **Title**, open the "**View**" menu to select **Freeze** > **1 column**.

<p align="center"><img src="https://user-images.githubusercontent.com/66186715/90197457-5178f000-dd94-11ea-819d-3a1d2cc2f316.png" width=655></p>

2. Difference between those date fields

   Please refer to the [Metadata Handbook](https://docs.google.com/document/d/1VzfvYYkUwSCrKhlfk4bPyq0iIqabjBojXW6Oxc1niWs/edit#heading=h.m0et5aqjcjc) for more information. 

   | Field Name        | Date Type | Format                                                      |
   | ----------------- | --------- | ----------------------------------------------------------- |
   | Temporal Coverage | String    | Unlimited                                                   |
   | Date Range        | String    | [YYYY TO YYYY]                                              |
   | Solr Year         | Integer   | YYYY (The earliest date in the **Temporal Coverage** field) |

   

3. **Temporal Coverage**

   Type in the current year, autofill the whole column, and compare each cell to the cell in the **Title** column. If it contains date information in the title, modify the Temporal Coverage cell.

<p align="center"><img src="https://user-images.githubusercontent.com/66186715/90197466-59d12b00-dd94-11ea-93d9-13ac6b959685.png" width=655></p>

4. **Date Range**

   Use the following formula to create the date range, and autofill the whole column. 

   ​					`="["&LEFT(K2, 4)&" TO "&RIGHT(K2, 4)&"]"`

   Press **Ctrl + Shift + Down arrow** to select the **Date Range** column, press **Ctrl + X** to cut the text, and press **Ctrl + Shift + V** to paste only the value. 

<p align="center"><img src="https://user-images.githubusercontent.com/66186715/90197478-5fc70c00-dd94-11ea-9349-554acb3a01e5.png" width=655></p>
   
5. **Solr Year**

   Use the following formula to create the date range, and autofill the whole column.

   ​								`=LEFT(K2, 4)`

   Press **Ctrl + Shift + Down arrow** to select the **Solr Year** column, press **Ctrl + X** to cut the text, and press **Ctrl + Shift + V** to paste only the value. 

<p align="center"><img src="https://user-images.githubusercontent.com/66186715/90197496-70778200-dd94-11ea-8028-4cc046bfafaf.png" width=655></p>

