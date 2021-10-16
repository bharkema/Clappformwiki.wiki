Here you can find premade files / code that you just need to update with your own settings and or locations

* [Authentication Clappform API](https://github.com/bharkema/Clappformwiki/blob/main/Worker/Premade%20code/AuthToAPI.py)
```python
import Clappform
import base64
import os
from io import StringIO 

Clappform.Auth(baseURL="https://EXAMPLE.clappform.com/", username="EXAMPLE@MAIL.COM", password="PASSWORD")
```

* [Read from worker enviroment](https://github.com/bharkema/Clappformwiki/blob/main/Worker/Premade%20code/ReadFromEnvo.py)
```python
import Clappform
import base64
import os
from io import StringIO 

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

* [Write to worker enviroment](https://github.com/bharkema/Clappformwiki/blob/main/Worker/Premade%20code/WriteToEnvo.py)
```python
import Clappform
import base64
import os
from io import StringIO 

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