# Managing race
ARDF manager is developed as a single race manager, meaning all the data in a race is independent on other races. Deleting and creating new competitors, categories, readouts and other data won't impact any other races. However, this means that you need to be importing data for each race separately.

Overall, the process of evaluating any race can be taken down into the following steps:
1. Creating a race
2. Creating or importing categories
3. Creating or importing competitors
4. Reading out SI cards
5. Exporting the results

## Creating a new race
### Using dialog
Using the floating button, you can create a new race from scratch. Fill in all the required parameters, including race limit and race type, which will then be used for result evaluation. Add ROBis API key if you want to use online results sending.

<img width="388" height="467" alt="wiki_race_00" src="https://github.com/user-attachments/assets/f564bb55-e52e-4201-910e-65dbaa10db04" />

### Importing race from a file
The race can also be imported from the ARDF JSON file. In case the file is invalid, an information dialog is displayed with the specific error.

<img width="432" height="350" alt="wiki_race_01" src="https://github.com/user-attachments/assets/56020e39-e5e5-4c1b-a93f-c0010e24dfa2" />

## Opening and managing race
All created races are displayed in the list, sorted by the the start date time. Each race can be edited, exported or deleted using the context menu on the right.

<img width="426" height="243" alt="wiki_race_02" src="https://github.com/user-attachments/assets/b3900787-f25c-4869-b6a3-e46f32297bb2" />


Select the race you want to open by clicking on its title.
You can edit opened race properties by using the option Edit Race in fragment menu. 

<img width="461" height="274" alt="wiki_race_03" src="https://github.com/user-attachments/assets/bdb181c7-5cf7-4fe7-997a-19f4219261b0" />


