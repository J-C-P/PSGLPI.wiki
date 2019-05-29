# Mandatory step
First, you need to have the credentials object.
You need
- **GLPI URL** (Which is the "path" to find the API)
- **APP token** (the "door" to enter the API)
- **UserToken** (the "key" to open the door)
- **AuthorizationType** (the type of key to use). It HAS to be "**Basic**" or "**user_token**"

```powershell
$GlpiCreds = @{  
    AppURL = "https://support.mydomain.local/glpi/apirest.php"  
    AppToken = "h3zOY7xLWMIxsHdeDzhAw9ASUOKDQbhbp8H3BCv5"  
    UserToken = "Z2xwaTpTYW11cmFpMjAxNDZQse2Z=="  
    AuthorizationType = "Basic"  
}
```
## Create a computer
You need to create the new object with all the details. Then, you add the object in GLPI.  
You can use the Get-GlpiItem function to get all the fields names.
```powershell
$Details = @{  
    name="PC186574"  
    otherserial="186574"  
}  
Add-GlpiItem -ItemType Computer -Creds $GlpiCreds -Details $Details
```

## Search for monitors
You need to create the search options variable. Then, you use it to find what you search in GLPI.  
IF the search variable is only ONE criteria, the string MUST start with a coma.
Here, we are searching for monitor which "location" is "Stock".  
You can use the Get-GlpiSearchOptions function to get all the fields names.  
It tells us the "location" field is the number 3.
```powershell
$SearchOptions = ,("AND",3,"is","Stock")
Search-GlpiItem -ItemType monitor -SearchOptions $SearchOptions -Creds $GlpiCreds
```
To find monitors which are in "stock" and "model" is "Brilliance 241B7QPJKEB/00"
```powershell
$SearchOptions = ("AND",3,"is","Stock"),("AND",40,"is","Brilliance 241B7QPJKEB/00")
Search-GlpiItem -ItemType monitor -SearchOptions $SearchOptions -Creds $GlpiCreds
```

## Retrieve all information for a printer
Get-GlpiItem is what we need here.
```powershell
Get-GlpiItem -Creds $GlpiCreds -ItemType printer -id 1282

id                 : 1282
entities_id        : 0
is_recursive       : 0
name               : PRT181271
date_mod           : 2019-05-24 01:31:29
contact            : 
contact_num        : 
users_id_tech      : 9
groups_id_tech     : 0
serial             : VNBKK7xxxx
otherserial        : PRT181271
have_serial        : 0
have_parallel      : 0
have_usb           : 1
have_wifi          : 0
have_ethernet      : 1
comment            : Print, copy, scan, fax, email
                     
                     HP 410X Black LaserJet Toner Cartridge (~6500 pages) CF410X
                     HP 410X Cyan LaserJet Toner Cartridge (~5000 pages) CF411X
                     HP 410X Yellow LaserJet Toner Cartridge (~5000 pages) CF412X
                     HP 410X Magenta LaserJet Toner Cartridge (~5000 pages) CF413X
memory_size        : 256
locations_id       : 160
domains_id         : 0
networks_id        : 0
printertypes_id    : 2
printermodels_id   : 14
manufacturers_id   : 28
is_global          : 0
is_deleted         : 0
is_template        : 0
template_name      : HP LaserJet MFP M477fdn
init_pages_counter : 0
last_pages_counter : 2333
users_id           : 0
groups_id          : 0
states_id          : 0
ticket_tco         : 0
is_dynamic         : 1
date_creation      : 2017-10-19 13:51:37
links              : {@{rel=Entity; href=https://support.mydomain.local/glpi/apirest.php/Entity/0}, @{rel=User; href=https://support.mydomain.local/glpi/apirest.php/User/9}, @{rel=Location; href=https://support.mydomain.local/glpi/apirest.php/Location/160}, 
                     @{rel=PrinterType; href=https://support.mydomain.local/glpi/apirest.php/PrinterType/2}...}
```