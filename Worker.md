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
### Writing data to enviroment
```python
#Getting data Should only be needed once
Clappform.Auth(baseURL="YOURURL", username="USERNAME", password="PASSWORD")
print("auth")

App = Clappform.App("APP")
data = App.Collection("COLLECTION").DataFrame().Read()
print("reading done")

#Convert dataframe to string Should only be needed once
print("Converting to string")
try: 
    data_string = data.to_string()
except Exception  as e: print(e)

#Encode dataframe string to bytes and ecode this to base64 Should only be needed once
print("encoding")
try:
    data_bytes = data_string.encode('utf-8') #Zet alles om naar bytes
    base64_data_bytes = base64.b64encode(data_bytes) 
except Exception  as e: print(e) 

##set the base64 bytes to a string so it can be written in enviroment Should only be needed once
print("writing")
try:
    os.environ['VARNAME'] = base64_data_bytes.decode('utf-8')
except Exception  as e: print(e)
```
### Reading the enviroment variable:
```python
#Get the eviroment variable and decode this to original string
print("Reading")
try:
    data_get = os.environ.get('location_data')
    print("Got enviroment variable")

    temp_data_bytes = data_get.encode(encoding='utf-8')
    print("String to bytes")

    b64_data_bytes = base64.b64decode(temp_data_bytes)
    print("base 64 decoded")

    read_data = b64_data_bytes.decode(encoding='utf-8')
    
    #Debugging
    print(read_data[0:100])
    
    data = StringIO(read_data)
    df = pd.read_csv(data)
except Exception  as e: print(e)
```
### Delete variable:
```python
del os.environ['VARNAME']
```

### Send email when done:
```python
import Clappform

Clappform.Email.Create(user='YOUR_EMAIL', subject='Data Updated', content='Dear ..., The data has been updated.')
```