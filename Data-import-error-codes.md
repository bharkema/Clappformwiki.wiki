# All error codes

![errocodes 1](https://github.com/bharkema/Clappformwiki/blob/main/Data-import/images/Error%20codes1.PNG)
![errorcodes2](https://github.com/bharkema/Clappformwiki/blob/main/Data-import/images/Error%20codes2.PNG)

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


***

## Import.cpp
* I001 = Not able to find entry
* I002 = Not able to find import app

* I101 = Name already exists
* I102 = Collection already exists
* I103 = I101
* I104 = I101

## Dropin.cpp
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

## SFTP.cpp
* S001 = Not able to find entry

* S401 = Mongo Collection clearing error

* S501 = No known action type
* S503 = Import not active
