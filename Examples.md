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
You can use the Get-GlpiSearchOptions function to get all the fields names.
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