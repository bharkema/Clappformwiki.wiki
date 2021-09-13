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
    data_bytes = data_string.encode('ascii') #Zet alles om naar bytes
    base64_data_bytes = base64.b64encode(data_bytes) 
except Exception  as e: print(e) 

##set the base64 bytes to a string so it can be written in enviroment Should only be needed once
print("writing")
try:
    os.environ['VARNAME'] = base64_data_bytes.decode('ascii')
except Exception  as e: print(e)
```
### Reading the enviroment variable:
```python
#Get the eviroment variable and decode this to original string
print("Reading")
try:
    data_get = os.environ.get('VARNAME')
    temp_data_bytes = data_get.encode('ascii')
    b64_data_bytes = base64.b64decode(temp_data_bytes)
    read_data = b64_data_bytes.decode('ascii')
    
    #Debugging
    print(read_data)
    
    data = StringIO(read_data)
    df = pd.read_csv(data)
except Exception  as e: print(e)

print("Done")
```
### Delete variable:
```python
del os.environ['VARNAME']
```