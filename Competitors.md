# Competitors
This fragment allows quick management of competitors in a race. There are 4 different types of views for the table:
- Overview
- Start list
- On the way
- Finished 
- SI rent

Some of the views hide/show certain columns, the finished view is sorted by the readout time, the on the way view is sorted by the drawn start time of the competitor. If a competitor has a drawn time set, the app will automatically calculate his current run time and amount of time left till the end of his time limit. 

<img width="419" height="457" alt="wiki_competitors_00" src="https://github.com/user-attachments/assets/d833b67e-5894-4d35-9c8a-4537f3f5c62e" />


## Manual edit
The only required properties are the name and last name and a unique starting number (will be assigned automatically if not set). The SI number does not need to be entered, but if it is, it needs to be unique. If SI reader station is connected and a card was read out, it's number can be automatically inserted to the field by clicking on the end icon.

<img width="396" height="593" alt="wiki_competitors_01" src="https://github.com/user-attachments/assets/c0825cb8-a0b4-40ba-b5b6-7bdc971b9044" />

## Importing from a file
Import of the competitors is handled in a similar way as importing categories, using the data import dialog. Select the appropriate format and open the desired file using import button. After previewing first 5 entries for validity, click OK and competitors will be automatically imported. If a category specified in the file does not exist yet, it will be created.

## Deleting all competitors
If you want to delete all the competitors from a race, click on the apropriate option in the menu. Make sure you know what you are doing, because there is no undo button for this step! After you confirm the deleting in the dialog, all competitors from the race will get removed.