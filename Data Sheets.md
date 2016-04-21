### Metadata spreadsheet
* The metadata spreadsheet is an excel file (.xlsx) containing separate sheets
  (`_md`) for site, stand, species, plant and environmental metadata.
  The spreadsheet also has separate dictionary sheets (`_dic`), with detailed
  descriptions of variable and values.

* The metadata spreadsheet also contains two sheets as an aid to generate the
  headers of the *sapflow* and *environmental* data files (`sapflow_hd` and
  `environmental_hd`, respectively). Please see below.

* The spreadsheet is documented with additional instructions and help boxes to
  further clarify which information is required in each cell.

* It is advisable to **fill the _plant metadata_ sheet within the spreadsheet in
  the same order as the column order in your sap flow data files**. This is
  because the `sapflow_hd` generates the headers for the sap flow variables in
  the same order as that entered in the *plant metadata* sheet.

* Files must be named following the **automatically generated name in the
  metadata spreadsheet**. This file name is composed by the unique dataset code
  `si_code` and the *metadata* suffix:

  > `si_code`_metadata.xlsx

  Example:

  > ESP_VAL_SOR_metadata.xlsx


### Sap Flow Data

* Accepted timestamp formats are: **YYYY/MM/DD HH:MM:SS** and
  **DD/MM/YYYY HH:MM:SS**.

* The `sapflow_hd` sheet is used to automatically generate headers for sap flow
  data extracted from the metadata in the `plant_md` sheet. These headers
  consist of four rows indicating plant user code, measure units, type of
  measurement (derived form units) and plant identity code (unique for each
  plant in the database):

  ![](resources/sap_flow_header.png)

* These headers can be copied to a new spreadsheet document to fill each column
  with data and save the sheet as a `csv` file.

* Files must be named following the **automatically generated name in the metadata
  spreadsheet**. This file name is composed by the unique dataset code `si_code`
  and the 'sapflow' suffix:

  > `si_code`_sapflow.csv

  Example:

  > ESP_VAL_SOR_sapflow.csv

### Environmental Data

* Accepted timestamp formats are: **YYYY/MM/DD HH:MM:SS** and
  **DD/MM/YYYY HH:MM:SS**.

* The `environmental_hd` sheet is used to generate headers for environmental
  data from the metadata in the `environmental_md` sheet. Only variables names
  selected in the `environmental_md` will appear as a header.

  ![](resources/environmental_header.png)

* These headers can be copied to a new spreadsheet document to fill each column
  with data and save the sheet as a `csv` file.

* Files must be named following the **automatically generated name in the metadata
  spreadsheet**. This file name is composed by the unique dataset code `si_code`
  and the 'environmental' suffix:

  > `si_code`_environmental.csv

  Example:
  > ESP_VAL_SOR_environmental.csv
