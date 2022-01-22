# Worker in general
The worker is functional but in a stage where it is quite easy to break. It can be used in multiple ways but please try to give it the time to finish working. Based on the size of the sript this can take a few seconds / minutes.

# Using worker in Datatable / worker settings send with sync
You can create a actionflow sync button in the data table and get variables send with the sync. 

follow this set up:
```json
[
  {
    "name": "$name"
  }
]
```

And this for reading the settings:
```python
try:
    tasksettings = self.tasksettings
    print(tasksettings)
    
    if(tasksettings != ""):
        print(self.tasksettings)
        jsonparse = json.loads(self.tasksettings)
        print(jsonparse["name"])
    else:
        print("No settings")
except Exception  as e: print(e)
```

This wil try and find the variable name in the noSQL database and send this with the settings in the sync so it can be used in the python

# Saving data in the enviroment
You can save data in the worker enviroment. Using this you are able to sent data through to other scripts and get the data. You do need to watch out while using this as it does use RAM of the enviroment. so this needs to be cleared when done.

## Code examples:
### Libs to import:
```python
import Clappform
import base64
import os
from io import StringIO 
```

### Writing data to enviroment
```python
location_data = Clappform.App('import').Collection('location_data').DataFrame().Read()

#Encode dataframe string to bytes and ecode this to base64 Should only be needed once
try:
    data_string = location_data.to_csv()

    print("encoding")
    data_bytes = data_string.encode('utf-8') #Zet alles om naar bytes
    base64_data_bytes = base64.b64encode(data_bytes) 

    print("writing")
    os.environ['VARNAME'] = base64_data_bytes.decode('utf-8')
except Exception  as e: print(e) 
```
### Writing data to the websocket
The websocket will automatically delete senddata when it has been used. to save space but also so new data can be send.
```python
location_data = Clappform.App('import').Collection('location_data').DataFrame().Read()

#Encode dataframe string to bytes and ecode this to base64 Should only be needed once
try:
    data_string = location_data.to_csv()

    print("encoding")
    data_bytes = data_string.encode('utf-8') #Zet alles om naar bytes
    base64_data_bytes = base64.b64encode(data_bytes) 

    print("writing")
    os.environ['senddata'] = base64_data_bytes.decode('utf-8')
except Exception  as e: print(e) 
```

### Reading the enviroment variable:
```python
#Get the eviroment variable and decode this to original string
print("Reading")
try:
location_data = pd.DataFrame()
# Get the eviroment variable and decode this to original string
print("Reading")
try:
    data_get = os.environ.get('VARNAME')
    print("Got enviroment variable")

    temp_data_bytes = data_get.encode(encoding='utf-8')
    print("String to bytes")

    b64_data_bytes = base64.b64decode(temp_data_bytes)
    print("base 64 decoded")

    read_data = b64_data_bytes.decode(encoding='utf-8')
    
    #Debugging
    print(read_data[0:100])
    
    data = StringIO(read_data)
    location_data = pd.read_csv(data, delimiter=',')
    print(location_data.shape)
except Exception  as e: print(e)
```
### Delete variable:
```python
del os.environ['VARNAME']
```

### Delete items from DataFrame
```python 
try:
    data_check = Clappform.App("doorstromingsmodel").Collection('input_doorstroom_keten_optimizer').DataFrame().Read()
    to_delete = data_check[data_check['userid']==userid].index.values
    to_delete_array = to_delete.tolist()
    rep = Clappform.App("doorstromingsmodel").Collection('input_doorstroom_keten_optimizer').DataFrame().DeleteItems(to_delete_array)

except Exception  as e: print(e)

```

### set up filter and projection for Clappform collection query:
```python
import Clappform

Filter = {"data.userid": {"$eq": 1}}
Projection = {"_id": 0, "id": 1, "kamers": "$data.aantal_kamers","aantal_kamers": {"$add": ["$data.aantal_kamers", "$data.afstand_tot_ziekenhuis"]},"afstand":{"$add": ["$data.afstand_tot_ziekenhuis"]}}

Clappform.App("test_app").Collection("test_collection").Query(filters=Filter, projection=Projection, sorting={}, original=True)
```


### Send email when done:
```python
import Clappform

Clappform.Email.Create(user='YOUR_EMAIL', subject='Data Updated', content='Dear ..., The data has been updated.')
```