## Server info
- origin[development]: `http://api.paas.wibase.cloud/api`

## Overview
**01-01** login and redirect to Azure for Oauth 2.0
```
[GET] /login
```

Example Response body
```json
redirect to index.html
```

**01-02** logout and redirect to PaaS home page
```
[GET] /logout
```

Example Response body
```json
redirect to home.html
```

**02-01** Get Organization  information from PaaS
```
[GET] /api/v1/me/
```
Response body  
```json
{
  "organization": "Wibase", 
  "org_id": "dfjskgjhwio", 
  "org_email": "wibase_paas0@wibase.com",
  "admin_name": "sung_liu", 
  "status": 1, 
  "trial_period_start": "2018-12-19 09:26:03.478039", 
  "trial_period_end": "2018-12-19 09:26:03.478039",
  "created_at": "2018-12-19 09:26:03.478039", 
  "updated_at": "2018-12-19 09:26:03.478039", 
  "licenses_expired": 0
}
```

**03-01** Retrieve all devices basic information and device connection information from Azure IoT Hub

```
[GET] /v1/devices/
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
      "total": 14
    },
  "data":
    [
      {
        "device_id": "deviceId001",
        "name": "device name 1",
        "primary_key": "qweasdzxc",
        "secondary_key": "zxcasdqwe",
        "is_edge": true,
        "connection_state": 1,
        "last_activity_time": "2020-09-09T08:00:00+08:00",
        "created_at": "2020-09-09T08:00:00+08:00",
        "updated_at": "2020-09-09T08:00:00+08:00",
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
              "value": "true"
            },
          ],
      },
      {
        "device_id": "deviceId002",
        "name": "device name 2",
        "primary_key": "qweasdzxc",
        "secondary_key": "zxcasdqwe",
        "is_edge": true,
        "connection_state": 1,
        "last_activity_time": "2020-09-09T08:00:00+08:00",
        "created_at": "2020-09-09T08:00:00+08:00",
        "updated_at": "2020-09-09T08:00:00+08:00",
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
              "value": "true"
            },
          ],
      }
    ]
}
```
**03-02** Create a device to IOT Hub and database
```
[POST] /v1/devices/
```

Example Request Body
```json
{
  "device_id": "deviceId001",
  "name": "device name 1",
  "is_edge": true,
  "model_name": "TX2",
  "description": "wibase devices use for PaaS",
  "serial_number": "sn000001",
  "lat": -90,
  "lng": 0,
  "hostname": "SungIoTHub.azure-devices.net",
  "enable": true,
  "labels": 
    [ 
      {
        "key": "SmartFactory",
        "value": "true"
      },
      {
        "key":"FOTA",
        "value":"true"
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
      "connection_state": 1,
      "last_activity_time": "2020-09-09T08:00:00+08:00",
      "created_at": "2020-09-09T08:00:00+08:00",
      "updated_at": "2020-09-09T08:00:00+08:00",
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
            "value": "true"
          },
          {
            "key":"FOTA",
            "value":"true"
          }
        ],
    }
}
```

**04-01** Retrieve a devices basic information and device connection information from Azure IoT Hub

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
      "connection_state": 1,
      "last_activity_time": "2020-09-09T08:00:00+08:00",
      "created_at": "2020-09-09T08:00:00+08:00",
      "updated_at": "2020-09-09T08:00:00+08:00",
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
            "value": true
          },
          {
            "key": "FOTA",
            "value": true
          },
          {
            "key": "ota_version",
            "value": 1
          }
        ],
    }
}
```

**05-01** Retrieve a devices real time data with label key and value from Azure storage account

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
      "value": "iamlabelvalue"
    }
}
```
