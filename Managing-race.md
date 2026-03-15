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

<img width="402" height="800" alt="image" src="https://github.com/user-attachments/assets/00dfa395-4742-4477-93d5-440cadda081c" />

<img width="434" height="737" alt="image" src="https://github.com/user-attachments/assets/0cbef5b7-6144-4438-931c-8e554bf92d0c" />

### Importing race from a file
The race can also be imported from the ARDF JSON file. In case the file is invalid, an information dialog is displayed with the specific error. After loading data, it is possible to edit basic info about the race as same as when creating a new race.

<img width="376" height="270" alt="image" src="https://github.com/user-attachments/assets/c7a7ba2a-2907-4aba-958e-911684098b62" />

### Import race from internet
For importing race from internet firstly choose the provider type, then enter the API key and click OK. Afterwards, you can edit the race parameters as same as when creating a new race.

<img width="397" height="286" alt="image" src="https://github.com/user-attachments/assets/c69ab2eb-fe98-4572-bcd4-b8ea0568f33a" />
<img width="398" height="302" alt="image" src="https://github.com/user-attachments/assets/493dcdac-6a05-4423-bb5f-9155cd388a8f" />

## Opening and managing race
All created races are displayed in the list, sorted by the the start date time. Each race can be edited, exported or deleted using the context menu on the right.

<img width="426" height="243" alt="wiki_race_02" src="https://github.com/user-attachments/assets/b3900787-f25c-4869-b6a3-e46f32297bb2" />


Select the race you want to open by clicking on its title.
You can edit opened race properties by using the option Edit Race in fragment menu. 

<img width="461" height="274" alt="wiki_race_03" src="https://github.com/user-attachments/assets/bdb181c7-5cf7-4fe7-997a-19f4219261b0" />


