# Categories
Categories are defined based on the age and gender, however, competitors can be assigned to any category. Categories can be added manually, imported from a file or created from a readout. Each category has its control points and can also have other properties (race type, length, climb, band) different from the race (e. g. one category can run a different discipline than others).

## Manual edit
The only required property of each category is its name, which has to be unique for the race. Other parameters (length, climb, max age...) are optional, but can be displayed in results. Competitors can also be automatically assigned to a category based on gender and age.

<img width="415" height="582" alt="wiki_categories_00" src="https://github.com/user-attachments/assets/4fd8cc21-9422-452c-9e65-e74414bec19c" />

### Control points
Control points are entered as SI codes, separated by space. Spectator control, used at sprint, is labeled with ! (such as 36!), while beacon is labeled with B (so 99B). The spectator control label can only be used at a sprint race.

* Example classic: `31 32 33 34 35 99B`
* Example sprint: `31 32 36! 41 42 43 99B`
* Example orienteering: `121 189 293 211 121 100`

Each input is validated and detailed error messages are displayed with errors.

## Importing from a file
Categories can be imported from a file, using the format specified in the Data formats section. 
1. Open the data import dialog in the menu and select the categories option and data format.
2. Click on Import button, select the file with categories and confirm. 
3. Data will be displayed in a preview window, clicking OK will confirm the import.

Categories with the same names **will be overriden with the data from the file!**

<img width="456" height="259" alt="wiki_categories_01" src="https://github.com/user-attachments/assets/9344489a-6276-451c-8d4a-0484e5b3fb84" />
<img width="401" height="370" alt="wiki_categories_02" src="https://github.com/user-attachments/assets/27889c0c-e22a-41b5-a8e6-180ff542cca6" />


## Creating standard categories
ARDF Manager supports creating the categories based on predefined rules. Currently supported presets are IARU categories and Czech categories. Simply click on the "Create standard categories" in menu and select the required preset, categories will then be created automatically.

<img width="430" height="227" alt="wiki_categories_03" src="https://github.com/user-attachments/assets/9df60d52-16f4-4570-a3db-c79895a9175f" />
<img width="397" height="235" alt="wiki_categories_04" src="https://github.com/user-attachments/assets/6a9a3272-9ea7-45f7-a92b-3168bc0de96e" />



## Managing aliases
Each SI code can have it's own alias (such as F1). Aliases need to be unique. The usage of aliases in results can be toggled in global settings.
Aliases are managed in the "Manage aliases" dialog, available at the category fragment. 

<img width="399" height="225" alt="wiki_categories_05" src="https://github.com/user-attachments/assets/271ee11e-78fd-41e7-a85f-5ea181bbd8ac" />
<img width="416" height="407" alt="wiki_categories_06" src="https://github.com/user-attachments/assets/4772b465-f006-4e97-836e-7591736198eb" />


## Changing category order
You can change the order of the categories in results and exports using the the up and down arrows on the right of each category.

<img width="446" height="129" alt="wiki_categories_07" src="https://github.com/user-attachments/assets/928a6b06-1e07-4305-8196-b110c0418a61" />
