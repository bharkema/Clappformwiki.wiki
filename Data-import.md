# Import dashboard
The import dashboard is an overview of all imports created on this account. The user can sort the import by filtering on name, type, description or status. The search bar is also an option if a specific import needs to be found. The user can use keywords of the name or description, but also search on type.  

## Import actions
Behind each import row there are four action buttons with each a specific function.

### - Import overview: 
Brings the user to the import overview screen of the current import. 

![openlink](https://github.com/bharkema/Clappformwiki/blob/main/Data-import/images/Openlinkpicture.png)

### - Deactivate import: 
Deactivate updates on the current import, when the action is successfully conducted the status should change from “Yes” to “No”. The import will still remain intact in the import dashboard, no data will be lost nor updated after deactivating the import.

![disable](https://github.com/bharkema/Clappformwiki/blob/main/Data-import/images/Disable-import.png)

### - Activate import: 
When an import has been deactivated you can simply activate it by clicking this button. When successfully conducted the status should change from “No” to “Yes”. From now on the current import will be active and all incoming updates can be assigned.

![activate](https://github.com/bharkema/Clappformwiki/blob/main/Data-import/images/activate-import'.png)

### - Delete import: 
To delete an import completely the user can click the “delete import” button. When the user clicks on the button a pop-up will appear with a warning if the user is sure to delete the import. The user has the option to continue or cancel the action, when successfully deleted the import will disappear in the import dashboard. 
*note: after successfully deleting an import the action cannot be reverted*

![delete](https://github.com/bharkema/Clappformwiki/blob/main/Data-import/images/Delete-import.png)

# Creating a new import
To create a new import the user can navigate to the plus icon next to the search bar in the right corner at the top of the dashboard. A form appears in the middle of the screen.

![add screen](https://github.com/bharkema/Clappformwiki/blob/main/Data-import/images/Addimportscreen.png)

The user can successfully add a new import by filling in every required field in the form. Each import must contain of name, import type and specific settings that belongs to the the import type that is chosen.
If the required fields are filled in correctly the “Create” button in the right corner will be enabled and the user gets a pop-up whether the import has succeeded or failed. When the import has successfully been created the user will be redirected to the import overview of the current import. In the case of failed attempt an error message will be displayed containing either the front-end error message or the error from the back-end.
General form settings
- Name – The title of the import. Note that everything is saved in lowercase and all special characters are not allowed and will automatically be removed when the import is created. The slug of the collection is also equal to the import name. 
- Description – Description of the import is optional. Although we recommend the user to give each import a description when the user decide to make multiple imports in the future. This will make it easier to oversee things.  
- Import type – Choose the import type that you would like. At this moment the user has the option to choose between 2 import types: ‘SFTP’ and ‘Direct Import’. The information that needs to be provided can differ after selecting one of the types.

## SFTP form settings

![SFTP](https://github.com/bharkema/Clappformwiki/blob/main/Data-import/images/addimportSFTP.PNG)

### Collection update method 
Choose one of the methods to update the collection of this import. The modes that the user can choose from:
- Synchronize: This method deletes all the current data from the collection and replaces it with the new data.
- Add: When using the add method all the new data is stacked on top of the current data, and is retained inside the same data collection.
- Update: This method updates the data based on a specific key, by default it is the id key. The system checks the new data first, if the data is unknown it adds the data and updates the collection. 
### File Name 
The user can enter a file name without extension. The SFTP-route will use this file name to update the data collection. 

## Direct import form settings

![Direct](https://github.com/bharkema/Clappformwiki/blob/main/Data-import/images/addimportDirect.PNG)

### Collection update method 
Choose one of the methods to update the collection of this import. The modes that the user can choose from: 
- Synchronize: This method deletes all the current data from the collection and replaces it with the new data.
- Add: When using the add method all the new data is stacked on top of the current data, and is retained inside the same data collection.
- Update: This method updates the data based on a specific key, by default it the id key. The system checks the new data first, if the data is unknown it adds the data and updates the collection. 

### File type 
Choose one of the desired file type for this import. When the user selects the desired file type a drop-in zone will appear at the bottom of the form. 

At this moment it is possible to upload the following file types:
- CSV
- JSON
- Excel
- Pickle (WIP)

### File keys
File keys are the variables we will use to fill with data. What is important is that the drop-in has a max size that is available. so please make sure to use a empty copy without data. of the final version you want to import. otherwise we wont be able to read the file because of the size.

# Import overview
Every import on the dashboard can be selected to go to the import overview of a specific import, when the “import overview- button” is pressed. 
The import overview gives the user a better view of all the details, settings and changes that has been made on the current import. The options that the user has within the overview can variate depending on the import type that the user chose (SFTP or Direct import).

## Import overview – SFTP
If we look into the SFTP Import overview the user will see three different widgets. Each of them contains a small part of information regarding the import.

### Name and description
The name and description of the import will be shown in the first widget. The name cannot be changed, the user has the option to change the description of the import within the overview. To do this you can click on the edit button in the top right corner. After clicking the edit button the user can edit the description and save or disregard any changes by exiting the form without saving. 
### Data view and settings 
In the second widget the user can view the settings on this specific import containing the “Collection update method” and “File name”. These settings can also be changed by clicking on the edit button on the first widget. After you are finished with changing the settings you need to save the changes by clicking the save button. 
The user has the possibility to zoom-in into the data of the import by clicking on the view-button. By clicking this button a screen will pop-up with all the data that is included within the import collection*. 

*Note: the user can only view the first 10.000 characters of the data collection. If the data is exceeding this amount the data viewer will still show the first 10.000 characters, but not anything past that.

### History 
In the last widget the user can look into all the changes / updates that has been made on this import. These changes can be found in the history. The history contains the following details:
- Date: The date and time of the activity on this import
- User: The user account that is linked to the changes
- Response: Shows if the update / changes has succeed or failed

The user can scroll through the whole data-table or can filter these actions on one of the details to organize the actions and have a better overview. If it is a specific action that needs to be found it is recommended to use the search bar instead.

## Import overview – Direct import
The options that are given within the import overview of the direct import are almost the same as the one from SFTP overview. The small difference is that the direct import overview includes one extra widget that contain a drop-in zone to update the data.

### Name and description 
The name and description of the import will be shown in the first widget. The name of the import cannot be changed, the user has the option to change the description within the overview. To do this the user can click on the edit button in the top right corner. After clicking the edit button the user can edit the description and save or disregard any changes by exiting the form without saving.

### Drop Zone 
The data import overview includes a drop zone where the user can import data manually. The drop zone can be used in two different ways, both methods are possible:
- Browse: To use the browse method the user needs to click on the drop zone.  The library appears in a pop-up screen. The user can now browse and select the specific file and click on open*.
- Drag and drop: The second method is to simply drag the specific file and drop it into the drop zone.  

*Note: that each file has to be in the correct format. There are certain requirements for each file type. These requirements can be found in the “Before you start” section on the left side of the drop zone. If the file type that needs to be imported has changed to a different file type the user needs to change the current settings in the overview to match your new file type. This can be done by clicking the edit button on the first widget and click on save after the settings are correct.

### Data view and settings 
In the third widget the user can view his settings on this specific import containing the “File type”, “Collection update method” and “Key names”. These settings can also be changed by clicking on the edit button on the first widget. After you are finished with changing the settings you need to save the changes by clicking the save button. 
The user has the possibility to zoom-in into the data of the import by clicking on the view-button. By clicking this button a screen will pop-up with all the data that is included within the import collection*. 

*Note: the user can only view the first 10.000 characters of the data collection. If the data is exceeding this amount the data viewer will still show the first 10.000 characters, but not anything past that.

### History 
In the last widget the user can look into all the changes / updates that has been made on this import. These changes can be found in the history. The history contains the following details:
- Date: The date and time of the activity on this import
- User: The user account that is linked to the changes
- Response: Shows if the update / changes has succeed or failed

The user can scroll through the whole data-table or can filter these actions on one of the details to organize the actions and have a better overview. If it is a specific action that needs to be found it is recommended to use the search bar instead.

For more info please contact your Clappform contact

