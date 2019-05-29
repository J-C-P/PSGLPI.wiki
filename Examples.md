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
```powershell
$Details = @{  
    name="PC186574"  
    otherserial="186574"  
}  
Add-GlpiItem -ItemType Computer -Creds $GlpiCreds -Details $Details
```
