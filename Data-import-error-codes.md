# All error codes
|id|File|Line|Error|Message|Error Code|
|---|--|--|--|--|--|
|1|import.cpp|80|not able to find entry                             |"Could not find import with id: " + entry_id + "."                     |I001|
|2|import.cpp|112|not able to find import app                       |"Could not find app with ID: " + app_id + "."                          |I002|
|3|import.cpp|154|name exists already                               |"Slug: " + name + " already exists in app with id: " + app_id          |I101|
|4|import.cpp|172|collection already exists                         |"Collection with slug: " + c->get_slug() + " allready exist in app with ID: " + a->get_id() + "."|I102|			
|5|import.cpp|206|entry name already exists                         |"import with name: " + name + " already exists of the type: " + entry_type|I103|
|6|import.cpp|232|entry already exists                              |"import with name: " + name + " allready exist."                       |I104|
|7|import.cpp|240|succesfully created collection                    |"Successfully created collection with slug: " + name + ".";            |200|	
|8|import.cpp|260|check if import entry exists                      |"Could not find import with id: " + entry_id + "."                     |I003|
|9|import.cpp|284|Succesfully updated import entry                  |"Successfully updated Import with ID: " + entry_id + "."               |200|
|10|import.cpp|303|not able to find import with id                  |"Could not find import with ID: " + entry_id + "."                     |I001|
|11|import.cpp|329|succesfully deleted entry                        |"Successfully deleted import with ID: " + entry_id + "."               |200|
|12|import.cpp|373|not able to find import entry                    |"Could not find the import entry with ID: " + entry_id + "."           |I001|				
|13|import.cpp|414|Succesfully made history object                  |"Successfully created history entry for import entry: " + entry_id + "."|200|
|--|---|---|---|---|---|												
|14|dropin.cpp|59|No content var in request body                    |"There is no data"                                                     |D101|
|15|dropin.cpp|67|content is empty                                  |"Content is empty this cannot be handled"                              |D102|
|16|dropin.cpp|88|No import with id                                 |"Could not find import with ID: " + entry_id + "."                     |D001|			
|17|dropin.cpp|97|Entry is not active                               |Import with ID: " + entry_id + ". Is set to not active, will not update|D503|			
|18|dropin.cpp|122|CSV reader error                                 |Something went wrong While reading the file table has not been updated |D602|			
|19|dropin.cpp|140|Something went wrong clearing mongoDB collection |"Something went wrong clearning the collection."                       |D401|				|20|dropin.cpp|176|No action type                                   |please call an actiontype	                                            |D501|				
|21|dropin.cpp|201|No items                                         |"Nothing to add, possibly only updated items"	                    |D406|				
|22|dropin.cpp|209|Mongo error                                      |Something went wrong writing to MongoDB                                |D403|				
|23|dropin.cpp|224|JSON parse error                                 |Something went wrong reading the JSON                                  |D605|				
|24|dropin.cpp|242|Something went wrong clearing mongoDB collection |"Something went wrong clearning the collection."                       |D401|				
|25|dropin.cpp|278|No action type	                            |please call an actiontype	                                            |D501|				
|26|dropin.cpp|328|JSON parse error                                 |Something went wrong reading the JSON	                            |D605|			
|27|dropin.cpp|362|Something went wrong clearing mongoDB collection |"Something went wrong clearning the collection."	                    |D401|				
|28|dropin.cpp|418|No items	                                    |"Nothing to add, possibly only updated items"	                    |D406|				
|29|dropin.cpp|426|Mongo error	                                    |Something went wrong writing to MongoDB	                            |D403|				
|30|dropin.cpp|435|File Error	                                    |"Not a supported file type"	                                    |D502|				
|--|---|---|---|---|---|---|				
|31|SFTP.cpp|91|not able to find entry                              |"Could not find import with id: " + entry_id + "."	                    |S001|				
|32|SFTP.cpp|103|Entry is not active	                            |Import with ID: " + entry_id + ". Is set to not active, will not update|S503|				|33|SFTP.cpp|162|Something went wrong clearing mongoDB collection   |"Something went wrong clearning the collection."	                    |S401|				
|34|SFTP.cpp|198|No action type                                     |please call an actiontype	                                            |S501|				
|35|SFTP.cpp|252|Something went wrong clearing mongoDB collection   |"Something went wrong clearning the collection."	                    |S401|		
|36|SFTP.cpp|288|No action type                                     |please call an actiontype	                                            |S501|
|37|SFTP.cpp|374|Something went wrong clearing mongoDB collection   |"Something went wrong clearning the collection."	                    |S401|		
|38|SFTP.cpp|410|No action type                                     |please call an actiontype	                                            |S501|				
|39|SFTP.cpp|442|File error	                                    |We did not find a file with the given name	                            |S501|				

## Legend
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

* S401 = Mongo Collection clearing error

* S501 = No known action type
* S503 = Import not active
