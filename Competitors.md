# Competitors
This fragment allows quick management of competitors in a race. There are 4 different types of views for the table:
- Overview
- Start list
- On the way
- Finished 

Some of the views hide/show certain columns, the finished view is sorted by the readout time, the on the way view is sorted by the drawn start time of the competitor. If a competitor has a drawn time set, the app will automatically calculate his current run time and amount of time left till the end of his time limit. 

<img width="427" height="412" alt="wiki_competitors_00" src="https://github.com/user-attachments/assets/1904f689-45a5-43bb-ba77-f1b74e125b95" />


## Manual edit
The only required properties are the name and last name and a unique starting number (will be assigned automatically if not set). The SI number does not need to be entered, but if it is, it needs to be unique. If SI reader station is connected and a card was read out, it's number can be automatically inserted to the field by clicking on the end icon.

<img width="396" height="593" alt="wiki_competitors_01" src="https://github.com/user-attachments/assets/c0825cb8-a0b4-40ba-b5b6-7bdc971b9044" />

## Importing from a file
Import of the competitors is handled in a similar way as importing categories, using the data import dialog. Select the appropriate format and open the desired file using import button. After previewing first 5 entries for validity, click OK and competitors will be automatically imported. If a category specified in the file does not exist yet, it will be created.

## Asign categories automatically
If you imported competitors or have competitors with years of birth set and no category, you can automatically assign them to their age category. The categories must of have the maximum age set for this option to be supported.

Click on the "Assign categories automatically" button and a confirmation dialog opens. Make sure the genders are specified correctly, because there is no undo button after you assign the categories. Click on OK and the categories will be assigned.

## Deleting all competitors
If you want to delete all the competitors from a race, click on the apropriate option in the menu. Make sure you know what you are doing, because there is no undo button for this step! After you confirm the deleting in the dialog, all competitors from the race will get removed.