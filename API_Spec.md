## Server info
- origin[development]: `http://api.paas.wibase.cloud/api`

## Overview
**01-01** login and redirect to Azure for Oauth 2.0.
```
[GET] /login
```

Example Response body
```json
redirect to index.html
```

**01-02** logout and redirect to PaaS home page.
```
[GET] /logout
```

Example Response body
```json
redirect to home.html
```

**02-01** Get Organization information from PaaS.
```
[GET] /api/v1/org/
```
Example Response body
```json
{
  "organization": "Wibase",
  "org_id": "dfjskgjhwio",
  "status": "Wait import licenses",
  "trial_period_start": "2018-12-19 09:26:03.478039",
  "trial_period_end": "2018-12-19 09:26:03.478039",
  "created_at": "2018-12-19 09:26:03.478039",
  "updated_at": "2018-12-19 09:26:03.478039",
  "licenses_expired": false,
  "licenses":"IAmLicensesAfterYouImport"
}
```

**02-02** Get user information from PaaS.
```
[GET] /api/v1/me/
```
Example Response body
```json
{
  "organization": "Wibase",
  "org_id": "dfjskgjhwio",
  "user_id": "da7f69fe-3834-47d8-b1f5-9801c04a7279",
  "user_name": "sung_liu",
  "user_principal_name": "sung_liu@t3cloud003outlook.onmicrosoft.com
",
  "user_email":"sung_liu@wibase.com",
  "user_phone":"886912345678",
  "created_at": "2018-12-19 09:26:03.478039",
  "last_login_date": "2018-12-19 09:26:03.478039",
  "licenses_expired": 0,
  "is_active": true,
  "is_manager": true
}
```

**02-03** Get all user account information of the organization information from PaaS.
```
[GET] /api/v1/orgs/:org_id/user?limit=10
```
Example Response body
```json
{
  "paging": 
    {
      "after_cursor": "XdjopSK4",
      "before_cursor": null,
      "next_link": "https://api.paas.wibase.cloud/api/v1/orgs?limit=10&afterCursor=XdjopSK4",
      "previous_link": null
    },
  "metadata": 
    {
      "total": 2
    },
  "data":
    [
      {
        "user_name": "SUNG",
        "user_id": "da7f69fe-3834-47d8-b1f5-9801c04a7279",
        "user_principal_name": "SUNG@t3cloud003outlook.onmicrosoft.com",
        "user_email":"SUNG@wibase.com",
        "user_phone":"886912345678",
        "created_at": "2018-12-19 09:26:03.478039",
        "last_login_date": "2018-12-19 09:26:03.478039",
        "is_manager": false
      },
      {
        "user_name": "Steven_Chen@Wibase.com",
        "user_id": "41dbb9ed-78a9-4b17-bf0d-36f515288ae6",
        "user_principal_name": "Steven_Chen_Wibase.com#EXT#@t3cloud003outlook.onmicrosoft.com",
        "user_email":"Steven_Chen@Wibase.com",
        "user_phone":"886912345678",
        "created_at": "2018-12-19 09:26:03.478039",
        "last_login_date": "2018-12-19 09:26:03.478039",
        "is_manager": true
      }
    ]
}
```

**02-04** Register new user into Organization by manager.
```
[POST] /api/v1/orgs/:org_id/user/
```

Example Request Body
```json
{
  "display_name":"stanely",
  "init_pwd":"12345678@abc"
}
```

Example Response body
```json
{
  "user_name": "stanely",
  "user_id": "da7f69fe-3834-47d8-b1f5-9801c04a7279",
  "user_principal_name": "stanely@t3cloud003outlook.onmicrosoft.com",
  "created_at": "2018-12-19 09:26:03.478039",
  "last_login_date": "",
  "is_manager": false
}
```

**02-05** Update user info.
```
[PATCH] /api/v1/orgs/:org_id/user/:user_id
```

Example Request Body
```json
{
  "user_email":"stanely@wibase.com",
  "user_phone":"886912345678",
  "is_manager":true
}
```

Example Response body
```json
{
  "user_name": "stanely",
  "user_id": "da7f69fe-3834-47d8-b1f5-9801c04a7279",
  "user_principal_name":"stanely@t3cloud003outlook.onmicrosoft.com",
  "user_email":"stanely@Wibase.com",
  "user_phone":"886912345678",
  "created_at": "2018-12-19 09:26:03.478039",
  "last_login_date": "",
  "is_active": true,
  "is_manager": false
}
```

**02-06** Delete user from Organization.
```
[DELETE] /api/v1/orgs/:org_id/user/:user_id
```

Response body  
```json
{
  "message": "ok"
}
```

**03-01** Retrieve all devices basic information and device connection information from Azure IoT Hub.

```
[GET] /v1/devices?limit=10&sort_by=created_at
```

Example Response body
```json
{
  "paging": 
    {
      "after_cursor": "X2lkOjg5",
      "before_cursor": null,
      "next_link": "https://api.paas.wibase.cloud/v1/devices?limit=10&afterCursor=X2lkOjg5",
      "previous_link": null
    },
  "metadata": 
    {
      "total": 2
    },
  "data":
    [
      {
        "device_id": "deviceId001",
        "name": "device name 1",
        "primary_key": "qweasdzxc",
        "secondary_key": "zxcasdqwe",
        "is_edge": true,
        "connection_state": "offline",
        "last_activity_time": "2020-09-09T08:00:00+08:00",
        "created_at": "2020-09-09T08:00:00+08:00",
        "updated_at": "2020-09-09T08:00:00+08:00",
        "pro_type": "aibox",
        "model_name": "TX2",
        "description": "test device description",
        "serial_number": "00000000",
        "lat": "-90.000000",
        "lng": "0.000000",
        "hostname": "SungIoTHub.azure-devices.net",
        "enable": true,
        "labels": 
          [
            {
              "key": "SmartFactory",
              "value": "true",
              "is_data_bucket":true
            },
          ],
      },
      {
        "device_id": "deviceId002",
        "name": "device name 2",
        "primary_key": "qweasdzxc",
        "secondary_key": "zxcasdqwe",
        "is_edge": true,
        "connection_state": "connected",
        "last_activity_time": "2020-09-09T08:00:00+08:00",
        "created_at": "2020-09-09T08:00:00+08:00",
        "updated_at": "2020-09-09T08:00:00+08:00",
        "pro_type": "aibox",
        "model_name": "TX2",
        "description": "test device description",
        "serial_number": "00000001",
        "lat": "-90.000000",
        "lng": "0.000000",
        "hostname": "SungIoTHub.azure-devices.net",
        "enable": true,
        "labels": 
          [
            {
              "key": "FOTA",
              "value": "true",
              "is_data_bucket":true
            },
          ],
      }
    ]
}
```

**03-02** Enroll a device to IOT Hub and database.
```
[POST] /v1/devices/
```

Example Request Body
```json
{
  "device_id": "deviceId001",
  "name": "device name 1",
  "is_edge": true,
  "pro_type": "aibox",
  "model_name": "TX2",
  "description": "wibase devices use for PaaS",
  "serial_number": "sn000001",
  "lat": -90,
  "lng": 0,
  "enable": true,
  "labels": 
    [ 
      {
        "key": "SmartFactory",
        "value": "true",
        "is_data_bucket":true
      },
      {
        "key":"FOTA",
        "value":"true",
        "is_data_bucket":true
      },
      {
        "key": "ota_version",
        "value": "1",
      }
    ],
}
```

Example Response body
```json
{
  "data":
    {
      "device_id": "deviceId001",
      "name": "device name 1",
      "primary_key": "qweasdzxc",
      "secondary_key": "zxcasdqwe",
      "is_edge": true,
      "connection_state": "connected",
      "last_activity_time": "2020-09-09T08:00:00+08:00",
      "created_at": "2020-09-09T08:00:00+08:00",
      "updated_at": "2020-09-09T08:00:00+08:00",
      "pro_type": "aibox",
      "model_name": "TX2",
      "description": "wibase devices use for PaaS",
      "serial_number": "sn000001",
      "lat": -90.000000,
      "lng": 0.000000,
      "hostname": "SungIoTHub.azure-devices.net",
      "enable": true,
      "labels": 
        [ 
          {
            "key": "SmartFactory",
            "value": "true",
            "is_data_bucket":true
          },
          {
            "key":"FOTA",
            "value":"true",
            "is_data_bucket":true
          },
          {
            "key": "ota_version",
            "value": "1",
            "is_data_bucket":false
          }
        ],
    }
}
```

**04-01** Retrieve a device basic information and device connection information from Azure IoT Hub.

```
[GET] /v1/devices/:iamdeivceid/
```
Example Response body
```json
{
  "data":
    {
      "device_id": "deviceId001",
      "name": "device name 1",
      "primary_key": "qweasdzxc",
      "secondary_key": "zxcasdqwe",
      "is_edge": true,
      "connection_state": "connected",
      "last_activity_time": "2020-09-09T08:00:00+08:00",
      "created_at": "2020-09-09T08:00:00+08:00",
      "updated_at": "2020-09-09T08:00:00+08:00",
      "pro_type": "handheld",
      "model_name": "TX2",
      "description": "test device description",
      "serial_number": "00000000",
      "lat": "-90.000000",
      "lng": "0.000000",
      "hostname": "SungIoTHub.azure-devices.net",
      "enable": true,
      "labels": 
        [
          {
            "key": "SmartFactory",
            "value": "true",
            "is_data_bucket":true
          },
          {
            "key": "FOTA",
            "value": "true",
            "is_data_bucket":true
          },
          {
            "key": "ota_version",
            "value": "1",
            "is_data_bucket":false
          }
        ],
    }
}
```

**04-02** Modify a device basic information.

```
[PATCH] /v1/devices/:iamdeivceid/
```

Example Request Body
```json
{
  "device_id": "iamdeivceid",
  "name": "new device name",
  "pro_type": "handheld",
  "model_name": "new TX2",
  "is_edge": false,
  "description": "new wibase devices use for PaaS",
  "serial_number": "newsn000001",
  "lat": -90,
  "lng": 0,
  "enable": true,
}
```

Example Response body
```json
{
  "data":
    {
      "device_id": "iamdeivceid",
      "name": "new device name",
      "serial_number": "newsn000001",
      "primary_key": "qweasdzxc",
      "secondary_key": "zxcasdqwe",
      "is_edge": false,
      "connection_state": "connected",
      "last_activity_time": "2020-09-09T08:00:00+08:00",
      "created_at": "2020-09-09T08:00:00+08:00",
      "updated_at": "2020-09-09T08:00:00+08:00",
      "pro_type": "handheld",
      "model_name": "new TX2",
      "description": "new wibase devices use for PaaS",
      "lat": "-90.000000",
      "lng": "0.000000",
      "hostname": "SungIoTHub.azure-devices.net",
      "enable": true,
      "labels": 
        [
          {
            "key": "SmartFactory",
            "value": "true",
            "is_data_bucket":true
          },
          {
            "key": "FOTA",
            "value": "true",
            "is_data_bucket":true
          },
          {
            "key": "ota_version",
            "value": "1",
            "is_data_bucket":false
          }
        ],
    }
}
```

**04-03** Delete a device basic information and device connection from Azure IoT Hub.

```
[DELETE] /v1/devices/:iamdeivceid/
```

Response body  
```json
{
  "message": "ok"
}
```

**05-01** Retrieve a device real time data with label key and value from Azure storage account.

```
[GET] /v1/devices/:iamdeivceid/data/:iamlabelkey/
```

Example Response body  
```json
{
  "data":
    {
      "device_id": "deviceId001",
      "cpu_info": "xxx",
      "cpu_temp": 99,
      "ai_result": "pass",
    },
 "labels":
    {
      "key": "iamlabelkey",
      "value": "iamlabelvalue",
      "is_data_bucket":true
    }
}
```

**06-01** Update a device existing label by key or create a new one if it doesn't exist.

```
[POST] /v1/devices/:iamdeivceid/labels/:iamlabelkey/
```

Example Request Body
```json
{
  "value": "new value"
}
```

Example Response body  
```json
{
  "message": "ok"
}
```

**06-02** Delete a device existing label and key.

```
[DELETE] /v1/devices/:iamdeivceid/labels/:iamlabelkey/
```

Response body  
```json
{
  "message": "ok"
}
```
