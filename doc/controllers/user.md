# User

```csharp
UserController userController = client.UserController;
```

## Class Name

`UserController`

## Methods

* [Update a User](../../doc/controllers/user.md#update-a-user)
* [Retrieve a User](../../doc/controllers/user.md#retrieve-a-user)
* [Get Platform Limits](../../doc/controllers/user.md#get-platform-limits)


# Update a User

Update fields in the user

```csharp
UpdateAUserAsync(
    string accept,
    Models.UpdateAUserRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `string` | Header, Required | - |
| `body` | [`UpdateAUserRequest`](../../doc/models/update-a-user-request.md) | Body, Required | - |

## Response Type

[`Task<Models.SUCCESS45>`](../../doc/models/success45.md)

## Example Usage

```csharp
string accept = "application/json";
UpdateAUserRequest body = new UpdateAUserRequest
{
    DefaultGroupGuid = "",
    Name = "Chauncey McPufferson",
};

try
{
    SUCCESS45 result = await userController.UpdateAUserAsync(
        accept,
        body
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Example Response *(as JSON)*

```json
{
  "login": "proident dolore Duis",
  "is_active": true,
  "created": "veniam voluptate ea eu",
  "modified": "aliquip aute ea magna",
  "is_2fa_enabled": false,
  "name": "dolore",
  "emails": [
    {
      "is_primary": true,
      "is_verified": true,
      "email": "est deserunt ea"
    },
    {
      "is_primary": false,
      "is_verified": true,
      "email": "Ut do quis"
    }
  ],
  "is_sso_user": true,
  "default_group_guid": "officia dolore anim exercitation"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTException`](../../doc/models/badrequest-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 422 | Unprocessable Entity (WebDAV) (RFC 4918) | [`UNPROCESSABLEENTITYException`](../../doc/models/unprocessableentity-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Retrieve a User

Returns information for the current authenticated user.

```csharp
RetrieveAUserAsync(
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS45>`](../../doc/models/success45.md)

## Example Usage

```csharp
string accept = "application/json";
try
{
    SUCCESS45 result = await userController.RetrieveAUserAsync(accept);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Example Response *(as JSON)*

```json
{
  "login": "fugiat anim ea",
  "is_active": true,
  "created": "Lorem",
  "modified": "aute exercitation eiusmod minim cillum",
  "is_2fa_enabled": false,
  "name": "mollit nostrud nisi",
  "emails": [
    {
      "is_primary": true,
      "is_verified": false,
      "email": "dolor aliqua"
    },
    {
      "is_primary": true,
      "is_verified": false,
      "email": "irure ad"
    }
  ],
  "is_sso_user": false,
  "default_group_guid": "qui Duis commodo"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Get Platform Limits

Fetch all platform limits and counts available for an organization

```csharp
GetPlatformLimitsAsync(
    string path,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `path` | `string` | Query, Required | The specific path for which information is requested |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS47>`](../../doc/models/success47.md)

## Example Usage

```csharp
string path = "/organizations/{organization_guid}";
string accept = "application/json";
try
{
    SUCCESS47 result = await userController.GetPlatformLimitsAsync(
        path,
        accept
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Example Response *(as JSON)*

```json
{
  "platform_limits": [
    {
      "endpoint": "Ut culpa qui",
      "methods": [
        {
          "value": "<Error: Too many levels of nesting to fake this schema>"
        },
        {
          "value": "<Error: Too many levels of nesting to fake this schema>"
        }
      ]
    },
    {
      "endpoint": "enim esse dolor",
      "methods": [
        {
          "value": "<Error: Too many levels of nesting to fake this schema>"
        },
        {
          "value": "<Error: Too many levels of nesting to fake this schema>"
        }
      ]
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |

