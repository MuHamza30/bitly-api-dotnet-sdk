# Preferences

```csharp
PreferencesController preferencesController = client.PreferencesController;
```

## Class Name

`PreferencesController`

## Methods

* [Retrieve Group Preferences](../../doc/controllers/preferences.md#retrieve-group-preferences)
* [Update Group Preferences](../../doc/controllers/preferences.md#update-group-preferences)


# Retrieve Group Preferences

Returns preferences for the specified group.

```csharp
RetrieveGroupPreferencesAsync(
    string groupGuid,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS9>`](../../doc/models/success9.md)

## Example Usage

```csharp
string groupGuid = "group_guid6";
string accept = "application/json";
try
{
    SUCCESS9 result = await preferencesController.RetrieveGroupPreferencesAsync(
        groupGuid,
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
  "group_guid": "reprehenderi",
  "domain_preference": "enim nisi quis mollit"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Update Group Preferences

Updates preferences for a group.

```csharp
UpdateGroupPreferencesAsync(
    string groupGuid,
    string accept,
    Models.UpdateGroupPreferencesRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `string` | Header, Required | - |
| `body` | [`UpdateGroupPreferencesRequest`](../../doc/models/update-group-preferences-request.md) | Body, Required | - |

## Response Type

[`Task<Models.SUCCESS9>`](../../doc/models/success9.md)

## Example Usage

```csharp
string groupGuid = "group_guid6";
string accept = "application/json";
UpdateGroupPreferencesRequest body = new UpdateGroupPreferencesRequest
{
    GroupGuid = "reprehenderi",
    DomainPreference = "enim nisi quis mollit",
};

try
{
    SUCCESS9 result = await preferencesController.UpdateGroupPreferencesAsync(
        groupGuid,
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
  "group_guid": "reprehenderi",
  "domain_preference": "enim nisi quis mollit"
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

