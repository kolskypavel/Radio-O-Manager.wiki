# Readouts
The readout fragment contains all read SI cards in a race, displayed by newest first. Each competitor is displayed with its run time and status of his ranking. Unknown competitors are displayed with `?`

<img width="422" height="361" alt="wiki_readouts_00" src="https://github.com/user-attachments/assets/62010861-31bf-4173-a58a-2c9d9802d7a9" />

## Readout detail
After clicking on a readout, the detailed view is displayed. It contains all the punches with codes, aliases and split times.

<img width="409" height="399" alt="wiki_readouts_01" src="https://github.com/user-attachments/assets/7d3845e2-42c9-456b-ac27-963e0a8f0275" />

### Creating a category from a readout
Use the appropriate option in readout detail fragment menu to create a new category with control points from the given readout. This option will create a new category, so make sure you don't want to assign control points instead.

### Assigning control points to a category
If you already have created/assigned categories, you can add the control points to this category using the option in readout detail fragment menu. Select an appropriate category, then control points can be modified to your liking. After confirming, the control points in the given category will be saved (overriden).

<img width="434" height="287" alt="wiki_readouts_02" src="https://github.com/user-attachments/assets/e194e663-2eae-4a5d-9d84-30666106af20" />

## Finish ticket printing
Finish ticket printing can be enabled in the settings, please see detailed [page](https://github.com/kolskypavel/ARDF-Manager/wiki/Printing). Finish ticket can be printed manually using the ticket printout icon.

## Editing / creating readout
After clicking the appropriate option in context menu, readout can be manually edited. You can quickly change the competitor, category and put a manual status of the readout. After enabling the edit punches switch, you can edit the punch data directly. Readouts with modified punches are marked with `*` in the result list.

Each punch has its time, day of week (0 - Sunday, 6 - Saturday) and week counter (0-3). These correspond with the SI timing format, which is set from the point that stations were synchronized with PC time.

<img width="377" height="375" alt="wiki_readouts_03" src="https://github.com/user-attachments/assets/8479d0d9-986b-4e81-8aca-f8168e8f63e8" />
<img width="427" height="317" alt="wiki_readouts_04" src="https://github.com/user-attachments/assets/101b41cb-63a4-4303-b64e-ba812efbb20e" />

## Deleting all readouts
Deleting all readouts is possible with the appropriate option in fragment menu. Make sure you really want to delete all the readouts, since this option can't be undone! 