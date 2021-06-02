# All error codes
The response / error codes are made up by file for example S stands for SFTP. then we need to declare what type of error for example 5 this is a Import settings error. and then each of hem has an ID for example 1 this will give you the code: S501

and in this example s501 means "No known action type"

### File 
* Ixxx = Import script error
* Dxxx = Dropin error
* Sxxx = SFTP error

### Error type
* x0xx = Find error
* x1xx = Create error
* x2xx = Delete error
* x3xx = Update error
* x4xx = Collection error
* x5xx = Import settings error
* x6xx = Filereader error

### Import.cpp
* I001 = Not able to find entry
* I002 = Not able to find import app

* I101 = Name already exists
* I102 = Collection already exists
* I103 = I101
* I104 = I101

### Dropin.cpp
* D001 = Entry ID unknown

* D101 = No data in request
* D102 = Content is empty

* D401 = Mongo Collection clearing error
* D403 = Mongo writing error
* D406 = No entrys to add

* D501 = No known action type
* D502 = No known file type
* D503 = Import not active

* D602 = CSV File reader error
* D605 = JSON filereader error

### SFTP.cpp
* S001 = Not able to find entry
* S002 = Not able to find file

* S401 = Mongo Collection clearing error

* S501 = No known action type
* S503 = Import not active

## What to do with what error
|Error code|Follow up actions|
|--|--|
|I/D/S 001|Import entry does not exist check if the ID is correct and or get in contact with Clappform|
|I 002|Import app does not exist please create one|
|S 002|File is not findable on the SFTP server, Please make sure the file is on the server and make sure the name is correct|
|I 101|Name of the import entry already exists, Please use a different name|
|I 102|Name of the collection already exists, Please use a different name|
|D 101|Request is empty. If this happens while on the site seek immediate contact with Clappform|
|D 102|File was not read correctly. Please check file if it is according the rules|
|D/S 401|Retry if possible, otherwise get in contact with Clappform|
|D 403|Please check file if it is according the rules|
|D 406|There are no objects to add. Make sure file is filled|
|D/S 501|Actiontype entered is not known, Get in contact with Clappform|
|D 502|Unknown file type, Get in contact with Clappform|
|D/S 503|Import is inactive. You can reenable the import in the overview|
|D 602|Please make sure the CSV file is correct|
|D 605|Please make sure the JSON file is correct|


## Table with all error codes
|id|File|Line|Error|Message|Code|
|--|--|--|--|--|--|
|1|import|80|not able to find entry                             |"Could not find import with id: " + entry_id + "."                     |I001|
|2|import|112|not able to find import app                       |"Could not find app with ID: " + app_id + "."                          |I002|
|3|import|154|name exists already                               |"Slug: " + name + " already exists in app with id: " + app_id          |I101|
|4|import|172|collection already exists                         |"Collection with slug: " + c->get_slug() + " allready exist in app with ID: " + a->get_id() + "."|I102|			
|5|import|206|entry name already exists                         |"import with name: " + name + " already exists of the type: " + entry_type|I103|
|6|import|232|entry already exists                              |"import with name: " + name + " allready exist."                       |I104|
|7|import|240|succesfully created collection                    |"Successfully created collection with slug: " + name + ".";            |200|	
|8|import|260|check if import entry exists                      |"Could not find import with id: " + entry_id + "."                     |I003|
|9|import|284|Succesfully updated import entry                  |"Successfully updated Import with ID: " + entry_id + "."               |200|
|10|import|303|not able to find import with id                  |"Could not find import with ID: " + entry_id + "."                     |I001|
|11|import|329|succesfully deleted entry                        |"Successfully deleted import with ID: " + entry_id + "."               |200|
|12|import|373|not able to find import entry                    |"Could not find the import entry with ID: " + entry_id + "."           |I001|				
|13|import|414|Succesfully made history object                  |"Successfully created history entry for import entry: " + entry_id + "."|200|
|--|---|---|---|---|---|												
|14|dropin|59|No content var in request body                    |"There is no data"                                                     |D101|
|15|dropin|67|content is empty                                  |"Content is empty this cannot be handled"                              |D102|
|16|dropin|88|No import with id                                 |"Could not find import with ID: " + entry_id + "."                     |D001|			
|17|dropin|97|Entry is not active                               |Import with ID: " + entry_id + ". Is set to not active, will not update|D503|			
|18|dropin|122|CSV reader error                                 |Something went wrong While reading the file table has not been updated |D602|			
|19|dropin|140|Something went wrong clearing mongoDB collection |"Something went wrong clearning the collection."                       |D401|				|20|dropin|176|No action type                                   |please call an actiontype	                                            |D501|				
|21|dropin|201|No items                                         |"Nothing to add, possibly only updated items"	                    |D406|				
|22|dropin|209|Mongo error                                      |Something went wrong writing to MongoDB                                |D403|				
|23|dropin|224|JSON parse error                                 |Something went wrong reading the JSON                                  |D605|				
|24|dropin|242|Something went wrong clearing mongoDB collection |"Something went wrong clearning the collection."                       |D401|				
|25|dropin|278|No action type	                            |please call an actiontype	                                            |D501|				
|26|dropin|328|JSON parse error                                 |Something went wrong reading the JSON	                            |D605|			
|27|dropin|362|Something went wrong clearing mongoDB collection |"Something went wrong clearning the collection."	                    |D401|				
|28|dropin|418|No items	                                    |"Nothing to add, possibly only updated items"	                    |D406|				
|29|dropin|426|Mongo error	                                    |Something went wrong writing to MongoDB	                            |D403|				
|30|dropin|435|File Error	                                    |"Not a supported file type"	                                    |D502|				
|--|---|---|---|---|---|---|				
|31|SFTP|91|not able to find entry                              |"Could not find import with id: " + entry_id + "."	                    |S001|				
|32|SFTP|103|Entry is not active	                            |Import with ID: " + entry_id + ". Is set to not active, will not update|S503|				|33|SFTP|162|Something went wrong clearing mongoDB collection   |"Something went wrong clearning the collection."	                    |S401|				
|34|SFTP|198|No action type                                     |please call an actiontype	                                            |S501|				
|35|SFTP|252|Something went wrong clearing mongoDB collection   |"Something went wrong clearning the collection."	                    |S401|		
|36|SFTP|288|No action type                                     |please call an actiontype	                                            |S501|
|37|SFTP|374|Something went wrong clearing mongoDB collection   |"Something went wrong clearning the collection."	                    |S401|		
|38|SFTP|410|No action type                                     |please call an actiontype	                                            |S501|				
|39|SFTP|442|File error	                                    |We did not find a file with the given name	                                    |S002|				
