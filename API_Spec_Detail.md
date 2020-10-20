# Server info
- origin[development]: `http://api.paas.wibase.cloud/api`

## Overview
### **01-01** login and redirect to Azure for Oauth 2.0.
```
[GET] /login
```

Action item:
- Use The api to redirect to azure AD login page
- Callback to get access token
- Redirect to index.html

### **01-02** logout and redirect to PaaS home page.
```
[GET] /logout
```

Action item:
- clear session and redirect to home.html

### **02-01** Get Organization information from PaaS.
```
[GET] /api/v1/org/
```
Action item:
- Check the access token exist at session cookie
- Get organization information from azure by access token
- Get organization information from database
- `Check is_manager permission`
- `Update information to database`
`(if organization not exist, than insert created_at, status, org_id, organization, licenses_expired... to database, ref the database table)`

### **02-02** Get user information from PaaS.
```
[GET] /api/v1/me/
```
Action item:
- Check the access token exist at session cookie
- Get user information from azure by access token
- Get user information from database
- `Check user & group exist, user not exist than create, group not exist than API 02-05`
- `Update information to database`
- `Replace "last_login_date"`
`(if OOBE, than insert created_at, org_id, organization... to database, ref the database table)`

**02-03** Get all user account information of the organization information from PaaS.
```
[GET] /api/v1/orgs/:org_id/user?limit=10
```
Action item:
- Check the access token exist at session cookie
- Get organization information & group information from azure by access token
- Get organization information & group information from database
- `Check is_manager permission`
- `Get all user information from database
(if OOBE, than insert created_at, status, org_mail, org_id, organization... to database, ref the database table)`

**02-04** Register new user into Organization by manager.
```
[POST] /api/v1/orgs/:org_id/user/
```
Action item:
- Check the access token exist at session cookie
- Get organization information & group information from azure by access token
- Get organization information & group information from database
- `Check is_manager permission`
- `Create user at Azure AAD org_id's group`
- `Save user info into db without pwd that from Azure`

**02-05** Update user info.
```
[PATCH] /api/v1/orgs/:org_id/user/:user_id
```
Action item:
- Check the access token exist at session cookie
- Get organization information from azure by access token
- Get organization information from database
- `Check group exist`
- `Update "is_active" value to "true" after verify user_email and user_phone`
- `Update user info to Azure AAD & database`
- `When group not exist & Request Body "is_manager" value is "true"`
	* `Create group`
	* `Update "is_manager" value to "true"`

**02-06** Delete user from Organization.
```
[DELETE] /api/v1/orgs/:org_id/user/:user_id
```
Action item:
- Check the access token exist at session cookie
- Get organization information from azure by access token
- Get organization information from database
- `Check is_manager permission`
- `Delete user info from Azure AAD and database`

### **03-01** Retrieve all devices basic information and device connection information from Azure IoT Hub

```
[GET] /v1/devices/
```
Action item:
- Check the access token exist at session cookie
- Get organization information from azure by access token
- `Get IoT Hub resource by org_id`
- `Get all devices from IoT Hub of org by access token`
- `Get device name, model_name,  description, serial_number, lat, lng...from databse, ref the database table)
(If OOBE, than insert name, device_id, primary_key, secondary_key, model_name... to database, ref the database table)`
- `Get every device labels key & value from database`
- `Combine & format the devices information`
- Return json format

### **03-02** Enroll a device to IOT Hub and database
```
[POST] /v1/devices/
```
Action item:
- Check the access token exist at session cookie
- Get organization information from azure by access token
- `Check the org status and licenses`
- `Check IoT Hub exist, than create device and get device information back to insert database`
- `If IoT Hub not exist, get licenses information to create a new IoT Hub and get device information back to insert database`
- `Setting device IoT Hub --> SA --> Function(validate topic) --> bolb object with label(label key same as mqtt topic)`
- `Insert the device post data "labels" to database`
- Return json format

### **04-01** Retrieve a devices basic information and device connection information from Azure IoT Hub

```
[GET] /v1/devices/:iamdeivceid/
```
Action item:
- Check the access token exist at session cookie
- Get organization information from azure by access token
- Check the org status and licenses
- Check IoT Hub and device exist from IoT Hub
- `Get the device device name, model_name, description, serial_number and labels key and value from database`
- Return json format

### **04-02** Modify a device basic information.

```
[PATCH] /v1/devices/:iamdeivceid/
```
Action item:
- Check the access token exist at session cookie
- Get organization information from azure by access token
- Check the org status and licenses
- Check IoT Hub and device exist from IoT Hub
- `Update the device device name, model_name, description, serial_number from database`
- Return json format

### **04-03** Delete a device basic information and device connection from Azure IoT Hub.

```
[DELETE] /v1/devices/:iamdeivceid/
```
Action item:
- Check the access token exist at session cookie
- Get organization information from azure by access token
- Check the org status and licenses
- Check IoT Hub and device exist from IoT Hub
- `Delete from Azure IoT Hub and delete device/labels from database`
- Return json format

### **05-01** Retrieve a devices real time data with label key and value from Azure storage account.

```
[GET] /v1/devices/:iamdeivceid/data/:iamlabelkey/
```
Action item:
- Check the access token exist at session cookie
- Get organization information from azure by access token
- Check the org status and licenses
- Check IoT Hub and device exist from IoT Hub
- Check label key iamlabelkey exist from database
- `Get the device label key iamlabelkey and label value`
- `Get the device's bolb object in the storage account container`
- Return json format

### **06-01** Update a device existing label by key or create a new one if it doesn't exist.

```
[POST] /v1/devices/:iamdeivceid/labels/:iamlabelkey/
```
Action item:
- Check the access token exist at session cookie
- Get organization information from azure by access token
- Check the org status and licenses
- Check IoT Hub and device exist from IoT Hub
- `Update/Insert new key and value to database`
- Return json format

### **06-02** Delete a device existing label and key.

```
[DELETE] /v1/devices/:iamdeivceid/labels/:iamlabelkey/
```
Action item:
- Check the access token exist at session cookie
- Get organization information from azure by access token
- Check the org status and licenses
- Check IoT Hub and device exist from IoT Hub
- `Delete label key and value from labels table of database`
- Return json format