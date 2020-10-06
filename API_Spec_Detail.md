# Server info
- origin[development]: `http://api.paas.wibase.cloud/api`

## Overview
### **01-01** login and redirect to Azure for Oauth 2.0
```
[GET] /login
```

Action item:
- Use The api to redirect to azure AD login page
- Callback to get access token
- Redirect to index.html

### **01-02** logout and redirect to PaaS home page
```
[GET] /logout
```

Action item:
- clear session and redirect to home.html

### **02-01** Get Organization  information from PaaS
```
[GET] /api/v1/me/
```
Action item:
- Check the access token exist at session cookie
- Get organization information from azure by access token
- Get organization information from database
- Update information to database
(if OOBE, than insert created_at, status, org_mail, org_id, organization... to database, ref the database table)

### **03-01** Retrieve all devices basic information and device connection information from Azure IoT Hub

```
[GET] /v1/devices/
```
Action item:
- Check the access token exist at session cookie
- Get org_id information from azure by access token
- Get IoT Hub resource by org_id
- Get all devices from IoT Hub of org by access token
- Get device name, model_name,  description, serial_number, lat, lng...from databse, ref the database table)
(If OOBE, than insert name, device_id, primary_key, secondary_key, model_name... to database, ref the database table)
- Get every device labels key & value from database
- Combine & format the devices information 
- Return json format

### **03-02** Create a device to IOT Hub and database
```
[POST] /v1/devices/
```
Action item:
- Check the access token exist at session cookie
- Get org_id information from azure by access token
- Check the org status and licenses
- Check IoT Hub exist, than create device and get device information back to insert database
- If IoT Hub not exist, get licenses information to create a new IoT Hub and get device information back to insert database
- Setting device IoT Hub --> SA --> Function(validate topic) --> bolb object with label(label key same as mqtt topic)
- Insert the device post data "labels" to database
- Return json format

### **04-01** Retrieve a devices basic information and device connection information from Azure IoT Hub

```
[GET] /v1/devices/:iamdeivceid/
```
Action item:
- Check the access token exist at session cookie
- Get org_id information from azure by access token
- Check the org status and licenses
- Check IoT Hub and device exist from IoT Hub
- Get the device device name, model_name,  description, serial_number and labels key and value from database
- Return json format

### **05-01** Retrieve a devices real time data with label key and value from Azure storage account

```
[GET] /v1/devices/:iamdeivceid/data/:iamlabelkey/
```
Action item:
- Check the access token exist at session cookie
- Get org_id information from azure by access token
- Check the org status and licenses
- Check IoT Hub and device exist from IoT Hub
- Check label key iamlabelkey exist from database
- Get the device label key iamlabelkey and label value
- Get the device's bolb object in the storage account container
- Return json format