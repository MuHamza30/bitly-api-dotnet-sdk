# Organizationguid

```csharp
OrganizationguidController organizationguidController = client.OrganizationguidController;
```

## Class Name

`OrganizationguidController`

## Methods

* [Retrieve an Organization](../../doc/controllers/organizationguid.md#retrieve-an-organization)
* [Get Shorten Counts for an Organization](../../doc/controllers/organizationguid.md#get-shorten-counts-for-an-organization)
* [Get Plan Limits](../../doc/controllers/organizationguid.md#get-plan-limits)
* [Get Webhooks](../../doc/controllers/organizationguid.md#get-webhooks)


# Retrieve an Organization

Retrive details for the specified organization.

```csharp
RetrieveAnOrganizationAsync(
    string organizationGuid,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `organizationGuid` | `string` | Template, Required | (Required) A GUID for a Bitly organization |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS>`](../../doc/models/success.md)

## Example Usage

```csharp
string organizationGuid = "organization_guid0";
string accept = "application/json";
try
{
    SUCCESS result = await organizationGuidController.RetrieveAnOrganizationAsync(
        organizationGuid,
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
  "references": {
    "nisi52": "in consequat",
    "ameta6": "proident eu",
    "laborumab6": "ad ut aliqua"
  },
  "name": "velit ad sint dolor in",
  "bsds": [
    "sit sunt pariatur in nulla",
    "Lorem culpa a"
  ],
  "created": "pariatur incididunt dolore adipisicing ipsum",
  "is_active": true,
  "modified": "dolore in et nostrud",
  "tier_display_name": "consectetur reprehenderit",
  "tier_family": "officia dolore aute sunt",
  "tier": "ad voluptate id proident",
  "role": "Excepteur",
  "guid": "in exercitatio"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Get Shorten Counts for an Organization

Returns the shorten counts for a specific organization over a specified time period.

```csharp
GetShortenCountsForAnOrganizationAsync(
    string unit,
    int units,
    string unitReference,
    string organizationGuid,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `string` | Query, Required | (Required) A unit of time |
| `units` | `int` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `unitReference` | `string` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `organizationGuid` | `string` | Template, Required | (Required) A GUID for a Bitly organization |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS1>`](../../doc/models/success1.md)

## Example Usage

```csharp
string unit = "day";
int units = 5;
string unitReference = "01/02/2006 22:04:05";
string organizationGuid = "organization_guid0";
string accept = "application/json";
try
{
    SUCCESS1 result = await organizationGuidController.GetShortenCountsForAnOrganizationAsync(
        unit,
        units,
        unitReference,
        organizationGuid,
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
  "units": 32237636,
  "facet": "referrers_by_domain",
  "unit_reference": "proident anim",
  "unit": "qui id incididunt",
  "metrics": [
    {
      "value": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "key": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "value": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "key": {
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


# Get Plan Limits

Returns all plan limits and counts available for an organization.

```csharp
GetPlanLimitsAsync(
    string organizationGuid,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `organizationGuid` | `string` | Template, Required | (Required) A GUID for a Bitly organization |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS2>`](../../doc/models/success2.md)

## Example Usage

```csharp
string organizationGuid = "organization_guid0";
string accept = "application/json";
try
{
    SUCCESS2 result = await organizationGuidController.GetPlanLimitsAsync(
        organizationGuid,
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
  "references": {
    "ut9c": "adipis"
  },
  "organization_guid": "sed enim",
  "plan_limits": [
    {
      "count": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "limit": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "name": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "description": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "count": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "limit": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "name": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "description": {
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
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Get Webhooks

Fetch all webhooks available for an Organization

```csharp
GetWebhooksAsync(
    string organizationGuid,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `organizationGuid` | `string` | Template, Required | (Required) A GUID for a Bitly organization |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS3>`](../../doc/models/success3.md)

## Example Usage

```csharp
string organizationGuid = "organization_guid0";
string accept = "application/json";
try
{
    SUCCESS3 result = await organizationGuidController.GetWebhooksAsync(
        organizationGuid,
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
  "webhooks": [
    {
      "status": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified_by": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "name": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "created": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "url": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "deactivated": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "fetch_tags": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "is_active": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "organization_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "client_id": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "group_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "client_secret": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "oauth_url": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "event": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "status": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified_by": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "name": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "created": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "url": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "deactivated": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "fetch_tags": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "is_active": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "organization_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "client_id": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "group_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "client_secret": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "oauth_url": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "event": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 402 | Payment Required | [`UPGRADEREQUIREDException`](../../doc/models/upgraderequired-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |

