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
[GET] /v1/org/
```
Example Response body
```json
{
  "organization": "WiBASE 緯昌科技股份有限公司",
  "group_id": "1313b105-d61f-41f6-b991-f099baad5dcf",
  "status": "Wait import licenses",
  "trial_period_start": "2020-09-09T16:03:20.2554006Z",
  "trial_period_end": "2020-09-09T16:03:20.2554006Z",
  "created_at": "2020-09-09T16:03:20.2554006Z",
  "updated_at": "2020-09-09T16:03:20.2554006Z",
  "licenses_expired": false,
  "licenses":"IAmLicensesAfterYouImport"
}
```

**02-02** Get self account information from PaaS.
```
[GET] /v1/me/
```
Example Response body
```json
{
  "organization": "WiBASE 緯昌科技股份有限公司",
  "group_id": "1313b105-d61f-41f6-b991-f099baad5dcf",
  "user_id": "da7f69fe-3834-47d8-b1f5-9801c04a7279",
  "user_name": "sung_liu",
  "user_principal_name": "sung_liu@t3cloud003outlook.onmicrosoft.com",
  "user_email":"sung_liu@wibase.com",
  "user_phone":"886912345678",
  "created_at": "2020-09-09T16:03:20.2554006Z",
  "last_login_date": "2020-09-09T16:03:20.2554006Z",
  "licenses_expired": 0,
  "is_active": true,
  "user_role": "manager"
}
```

**02-03** Get all user account information of the organization information from PaaS.
```
[GET] /v1/orgs/user?limit=10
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
        "created_at": "2020-09-09T16:03:20.2554006Z",
        "last_login_date": "2018-12-19 09:26:03.478039",
        "user_role": "member"
      },
      {
        "user_name": "Steven_Chen@Wibase.com",
        "user_id": "41dbb9ed-78a9-4b17-bf0d-36f515288ae6",
        "user_principal_name": "Steven_Chen_Wibase.com#EXT#@t3cloud003outlook.onmicrosoft.com",
        "user_email":"Steven_Chen@Wibase.com",
        "user_phone":"886912345678",
        "created_at": "2020-09-09T16:03:20.2554006Z",
        "last_login_date": "2018-12-19 09:26:03.478039",
        "user_role": "manager"
      }
    ]
}
```

**02-04** Register a AAD user into Organization by `manager`.
```
[POST] /v1/orgs/user/
```

Example Request Body
```json
{
  "user_name":"stanely",
  "init_pwd":"12345678@abc",
  "user_role": "Member"
}
```

Example Response body
```json
{
  "user_name": "stanely",
  "user_id": "da7f69fe-3834-47d8-b1f5-9801c04a7279",
  "user_email":"stanely@wibase.com",
  "user_phone":"886912345678",
  "user_principal_name": "stanely@t3cloud003outlook.onmicrosoft.com",
  "created_at": "2020-09-09T16:03:20.2554006Z",
  "last_login_date": "",
  "user_role": "Member"
}
```

**02-05** Update member role by `manager`.
```
[PATCH] /v1/orgs/user/:user_id
```

Example Request Body
```json
{
  "user_role": "member"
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
  "created_at": "2020-09-09T16:03:20.2554006Z",
  "last_login_date": "",
  "is_active": true,
  "user_role": "member"
}
```

**02-06** Delete/remove member from Organization by `manager`.
```
[DELETE] /v1/orgs/user/:user_id
```

Response body  
```json
{
  "message": "ok"
}
```

**02-07** Register a Organization and create Organization's manager by `admin`.
```
[POST] /v1/orgs/
```

Example Request Body
```json
{
  "organization": "WiBASE 緯昌科技股份有限公司",
  "user_email":"stanely@Wibase.com",
  "user_name":"stanely",
  "init_pwd":"12345678@abc"
}
```

Example Response body
```json
{
  "organization": "WiBASE 緯昌科技股份有限公司",
  "group_id": "created-group_id",
  "status": "Wait import licenses",
  "trial_period_start": "2020-09-09T16:03:20.2554006Z",
  "trial_period_end": "2020-09-09T16:03:20.2554006Z",
  "created_at": "2020-09-09T16:03:20.2554006Z",
  "updated_at": "2020-09-09T16:03:20.2554006Z",
  "licenses_expired": false,
  "licenses":"IAmLicensesAfterYouImport",
  "user_name":"stanely",
  "user_principal_name": "stanely#EXT#@t3cloud003outlook.onmicrosoft.com",
  "user_phone":"",
  "user_email":"stanely@Wibase.com",
  "user_role": "manager"
}
```

**02-08** Invite an AAD user to join Organization by `manager`.
```
[POST] /v1/invitations/
```

Example Request Body
```json
{
  "inviteRedirectUrl": "https://wibase-aiotplatform-dev.eastasia.cloudapp.azure.com",
  "invitedUserEmailAddress": "external_aad_user@wibase.com",
  "sendInvitationMessage": true
}
```

Example Response body
```json
{
  "@odata.context": "https://graph.microsoft.com/v1.0/$metadata#invitations/$entity",
  "id": "7d71c469-1169-4d2f-9d9b-e13b54d7a66f",
  "inviteRedeemUrl": "https://login.microsoftonline.com/redeem?rd=https%3a%2f%2finvitations.microsoft.com%2fredeem%2f%3ftenant%3d42afd233-e0ea-4658-97e2-e9f253bf19de%26user%3d7d71c469-1169-4d2f-9d9b-e13b54d7a66f%26ticket%3db4z%252f9FT%252fjQYkRqeVBqJPqByz%252bbpP5rFq0IqEXTbbi7A%253d%26ver%3d2.0",
  "invitedUserDisplayName": null,
  "invitedUserType": "Guest",
  "invitedUserEmailAddress": "cindy@wibase.com",
  "sendInvitationMessage": true,
  "inviteRedirectUrl": "https://wibase-aiot-platform.eastasia.cloudapp.azure.com/",
  "status": "PendingAcceptance",
  "invitedUserMessageInfo": {
      "messageLanguage": null,
      "customizedMessageBody": null,
      "ccRecipients": [
          {
              "emailAddress": {
                  "name": null,
                  "address": null
              }
          }
      ]
  },
  "invitedUser": {
      "id": "2da54706-5876-49e3-82ac-935622d36b5b"
  }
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
        "last_activity_time": "2020-09-09T16:03:20.2554006Z",
        "created_at": "2020-09-09T16:03:20.2554006Z",
        "updated_at": "2020-09-09T16:03:20.2554006Z",
        "pro_type": "aibox",
        "model_name": "TX2",
        "description": "test device description",
        "serial_number": "00000000",
        "lat": "-90.000000",
        "lng": "0.000000",
        "hostname": "SungIoTHub.azure-devices.net",
        "enable": true,
        "remark":"I amm Remark",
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
        "last_activity_time": "2020-09-09T16:03:20.2554006Z",
        "created_at": "2020-09-09T16:03:20.2554006Z",
        "updated_at": "2020-09-09T16:03:20.2554006Z",
        "pro_type": "aibox",
        "model_name": "TX2",
        "description": "test device description",
        "serial_number": "00000001",
        "lat": "-90.000000",
        "lng": "0.000000",
        "hostname": "SungIoTHub.azure-devices.net",
        "enable": true,
        "remark":"I amm Remark",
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
  "remark":"I amm Remark",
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
      "last_activity_time": "2020-09-09T16:03:20.2554006Z",
      "created_at": "2020-09-09T16:03:20.2554006Z",
      "updated_at": "2020-09-09T16:03:20.2554006Z",
      "pro_type": "aibox",
      "model_name": "TX2",
      "description": "wibase devices use for PaaS",
      "serial_number": "sn000001",
      "lat": -90.000000,
      "lng": 0.000000,
      "hostname": "SungIoTHub.azure-devices.net",
      "enable": true,
      "remark":"I amm Remark",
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

**03-03** Retrieve the basic information of the device list after query string.

Example query Request
```
[GET] /v1/devices?labels[foo]=bar&labels[foo2]=bar2&labelOperator=and
```
```
[GET] /v1/devices?serial_number=sn
```
```
[GET] /v1/devices?model_name=tx2
```
```
[GET] /v1/devices?pro_type=aibox&labels[sf_version]=0002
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
      "last_activity_time": "2020-09-09T16:03:20.2554006Z",
      "created_at": "2020-09-09T16:03:20.2554006Z",
      "updated_at": "2020-09-09T16:03:20.2554006Z",
      "pro_type": "handheld",
      "model_name": "TX2",
      "description": "test device description",
      "serial_number": "00000000",
      "lat": "-90.000000",
      "lng": "0.000000",
      "hostname": "SungIoTHub.azure-devices.net",
      "enable": true,
      "remark":"I amm Remark",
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
  "remark":"I amm Remark"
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
      "last_activity_time": "2020-09-09T16:03:20.2554006Z",
      "created_at": "2020-09-09T16:03:20.2554006Z",
      "updated_at": "2020-09-09T16:03:20.2554006Z",
      "pro_type": "handheld",
      "model_name": "new TX2",
      "description": "new wibase devices use for PaaS",
      "lat": "-90.000000",
      "lng": "0.000000",
      "hostname": "SungIoTHub.azure-devices.net",
      "enable": true,
      "remark":"I amm Remark",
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

**07-01** Create billing alert.

```
[POST] /v1/alert/billing/
```

Example Request Body
```json
{
  "alert_type":"days_before_expiration",
  "value": "14",
  "period": "3600"
}
```

Example Response body  
```json
{
  "alert_id": "dsafgsaeds",
  "alert_type": "days_before_expiration",
  "value": "14",
  "unit": "days",
  "period": "3600"
}
```

Example Request Body
```json
{
  "alert_type": "percentage_of_total_messages_max_value",
  "value": "80",
  "period": "3600"
}
```

Example Response body
```json
{
  "alert_id": "fdsjgkdlsopk",
  "alert_type": "percentage_of_total_messages_max_value",
  "value": "80",
  "unit": "percentage",
  "period": "3600"
}
```

**07-02** Get billing alert.

```
[GET] /v1/alert/billing/
```

Example Response body
```json
{
  "metadata": 
    {
      "total": 2
    },
  "data":
    [
      {
        "alert_id": "fdsjgkdlsopk",
        "alert_type": "percentage_of_total_messages_max_value",
        "value": "80",
        "unit": "percentage",
        "period": "3600"
      },
      {
        "alert_id": "dsafgsaeds",
        "alert_type": "days_before_expiration",
        "value": "14",
        "unit": "days",
        "period": "3600"
      }
    ]
}
```

**07-03** Delete billing alert.

```
[DELETE] /v1/alert/billing/:alert_id
```

Response body  
```json
{
  "message": "ok"
}
```

**08-01** Get a licenses key by `admin`.

```
[POST] /v1/licenses/
```

Example Request Body
```json
{
  "licenses_name":"basic",
  "group_id": "7bbd445c-8d74-4967-a4b7-885ee4a650df"
}
```

Download a csv file with name `WiCloud_Licenses_Key_20201026201530`:
```csv
  group_id,licenses_key
  7bbd445c-8d74-4967-a4b7-885ee4a650df,fgjsdkghwieoghfnvsjkdlghbwioghbndjwsbno
```

**08-02** Get licenses list by `admin`.

```
[GET] /v1/licenses/
```

Example Response body
```json
{
  "metadata": 
    {
      "total": 2
    },
  "data":
    [
      {
        "licenses_name": "basic",
        "total_message_max_value": "400000"
      },
      {
        "licenses_name": "enterprise",
        "total_message_max_value": "800000"
      }
    ]
}
```