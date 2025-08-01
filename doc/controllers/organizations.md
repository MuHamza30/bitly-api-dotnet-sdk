# Organizations

```csharp
OrganizationsController organizationsController = client.OrganizationsController;
```

## Class Name

`OrganizationsController`


# Retrieve Organizations

Retrieve a list of organizations.

```csharp
RetrieveOrganizationsAsync(
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS4>`](../../doc/models/success4.md)

## Example Usage

```csharp
string accept = "application/json";
try
{
    SUCCESS4 result = await organizationsController.RetrieveOrganizationsAsync(accept);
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
  "organizations": [
    {
      "name": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "bsds": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "created": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "is_active": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "tier_display_name": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "tier_family": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "tier": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "role": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "name": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "bsds": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "created": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "is_active": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "tier_display_name": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "tier_family": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "tier": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "role": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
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

