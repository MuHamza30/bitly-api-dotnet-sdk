# Groupguid

```csharp
GroupguidController groupguidController = client.GroupguidController;
```

## Class Name

`GroupguidController`

## Methods

* [Update a Group](../../doc/controllers/groupguid.md#update-a-group)
* [Retrieve a Group](../../doc/controllers/groupguid.md#retrieve-a-group)
* [Get Click Metrics for a Group by Referring Networks](../../doc/controllers/groupguid.md#get-click-metrics-for-a-group-by-referring-networks)
* [Retrieve Tags by Group](../../doc/controllers/groupguid.md#retrieve-tags-by-group)
* [Get Clicks by Group](../../doc/controllers/groupguid.md#get-clicks-by-group)
* [Group Overrides](../../doc/controllers/groupguid.md#group-overrides)
* [Get Click Metrics for a Group by Device Type](../../doc/controllers/groupguid.md#get-click-metrics-for-a-group-by-device-type)
* [Get Click Metrics for a Group by Country](../../doc/controllers/groupguid.md#get-click-metrics-for-a-group-by-country)
* [Get Click Metrics for a Group by City](../../doc/controllers/groupguid.md#get-click-metrics-for-a-group-by-city)
* [Retrieve Group Shorten Counts](../../doc/controllers/groupguid.md#retrieve-group-shorten-counts)


# Update a Group

Updates the details of a group.

```csharp
UpdateAGroupAsync(
    string groupGuid,
    string accept,
    Models.UpdateAGroupRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `string` | Header, Required | - |
| `body` | [`UpdateAGroupRequest`](../../doc/models/update-a-group-request.md) | Body, Required | - |

## Response Type

[`Task<Models.SUCCESS14>`](../../doc/models/success14.md)

## Example Usage

```csharp
string groupGuid = "group_guid6";
string accept = "application/json";
UpdateAGroupRequest body = new UpdateAGroupRequest
{
    Bsds = new List<string>
    {
        "chauncey.ly",
    },
    Name = "My New Group",
    OrganizationGuid = "",
};

try
{
    SUCCESS14 result = await groupGuidController.UpdateAGroupAsync(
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
  "references": {
    "consectetur_70": "ven",
    "fugiat4": "nulla qui sed"
  },
  "name": "dolore ut",
  "bsds": [
    "veniam cupidatat incididunt",
    "in culpa non sint"
  ],
  "created": "ea do sit cillum",
  "is_active": true,
  "modified": "reprehenderit sit voluptate",
  "organization_guid": "eiusmod qui ullamco ipsum",
  "role": "dolor",
  "guid": "dolor nisi tempor do"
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


# Retrieve a Group

Returns details for a group.

```csharp
RetrieveAGroupAsync(
    string groupGuid,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS15>`](../../doc/models/success15.md)

## Example Usage

```csharp
string groupGuid = "group_guid6";
string accept = "application/json";
try
{
    SUCCESS15 result = await groupGuidController.RetrieveAGroupAsync(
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
  "references": {
    "nulla_e56": "amet sed ut"
  },
  "name": "aliquip Duis deserunt",
  "bsds": [
    "enim venia",
    "velit officia"
  ],
  "created": "reprehenderit sunt laboris adipisicing nisi",
  "is_active": false,
  "modified": "et eu",
  "organization_guid": "in dolore",
  "role": "commodo occaecat",
  "guid": "ven"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Get Click Metrics for a Group by Referring Networks

Returns metrics by referring networks for the specified group's links.

```csharp
GetClickMetricsForAGroupByReferringNetworksAsync(
    string groupGuid,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS16>`](../../doc/models/success16.md)

## Example Usage

```csharp
string groupGuid = "group_guid6";
string accept = "application/json";
try
{
    SUCCESS16 result = await groupGuidController.GetClickMetricsForAGroupByReferringNetworksAsync(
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
  "units": 29800491,
  "facet": "shorten_counts",
  "unit_reference": "et Lorem dolor",
  "unit": "eu nulla",
  "metrics": [
    {
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "value": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "value": {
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


# Retrieve Tags by Group

Returns the tags currently used in the specified group. Maximum 1000.

```csharp
RetrieveTagsByGroupAsync(
    string groupGuid,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS17>`](../../doc/models/success17.md)

## Example Usage

```csharp
string groupGuid = "group_guid6";
string accept = "application/json";
try
{
    SUCCESS17 result = await groupGuidController.RetrieveTagsByGroupAsync(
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
  "tags": [
    "ea commodo aute occaecat",
    "nulla commodo dolore"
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


# Get Clicks by Group

get number of clicks on bitlinks in a group

```csharp
GetClicksByGroupAsync(
    string unit,
    int units,
    string unitReference,
    string groupGuid,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `string` | Query, Required | (Required) A unit of time |
| `units` | `int` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `unitReference` | `string` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `groupGuid` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS18>`](../../doc/models/success18.md)

## Example Usage

```csharp
string unit = "day";
int units = 5;
string unitReference = "01/02/2006 22:04:05";
string groupGuid = "group_guid6";
string accept = "application/json";
try
{
    SUCCESS18 result = await groupGuidController.GetClicksByGroupAsync(
        unit,
        units,
        unitReference,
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
  "units": 26881122,
  "data": [
    {
      "count": -43346718,
      "ts": "esse in sint"
    },
    {
      "count": -7992992,
      "ts": "enim fugiat non"
    }
  ],
  "unit_reference": "Ut consectetur",
  "unit": "sed"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTException`](../../doc/models/badrequest-exception.md) |
| 402 | Payment Required | [`UPGRADEREQUIREDException`](../../doc/models/upgraderequired-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Group Overrides

retrieves all account overrides matching specified group_guid and bsd query filters.

```csharp
GroupOverridesAsync(
    string groupGuid,
    int createdAfter,
    int limit,
    int offset,
    string bsd,
    string groupGuidTemplate,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `string` | Query, Required | GUIDs for a Bitly group |
| `createdAfter` | `int` | Query, Required | Timestamp as an integer unix epoch |
| `limit` | `int` | Query, Required | limit the amount of results returned |
| `offset` | `int` | Query, Required | set the starting index of the result set |
| `bsd` | `string` | Query, Required | a branded short domains to filter results |
| `groupGuidTemplate` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS19>`](../../doc/models/success19.md)

## Example Usage

```csharp
string groupGuid = "group_guid6";
int createdAfter = 1501027200;
int limit = 50;
int offset = 50;
string bsd = "consequat nisi pariatur enim";
string groupGuidTemplate = "group_guidTemplate6";
string accept = "application/json";
try
{
    SUCCESS19 result = await groupGuidController.GroupOverridesAsync(
        groupGuid,
        createdAfter,
        limit,
        offset,
        bsd,
        groupGuidTemplate,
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
  "overrides": [
    {
      "created": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "rules": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "group_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "version": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "link": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "id": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "created": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "rules": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "group_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "version": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "link": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "id": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    }
  ],
  "total_count": 44902084
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTException`](../../doc/models/badrequest-exception.md) |
| 402 | Payment Required | [`UPGRADEREQUIREDException`](../../doc/models/upgraderequired-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Get Click Metrics for a Group by Device Type

Returns the device types generating click traffic to the specified group's links.

```csharp
GetClickMetricsForAGroupByDeviceTypeAsync(
    string unit,
    int units,
    int size,
    string unitReference,
    string groupGuid,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `string` | Query, Required | (Required) A unit of time |
| `units` | `int` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `size` | `int` | Query, Required | The quantity of items to be be returned |
| `unitReference` | `string` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `groupGuid` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS20>`](../../doc/models/success20.md)

## Example Usage

```csharp
string unit = "day";
int units = 5;
int size = 10;
string unitReference = "01/02/2006 22:04:05";
string groupGuid = "group_guid6";
string accept = "text/csv";
try
{
    SUCCESS20 result = await groupGuidController.GetClickMetricsForAGroupByDeviceTypeAsync(
        unit,
        units,
        size,
        unitReference,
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
  "units": -71186860,
  "facet": "cities",
  "unit_reference": "consectetur veniam",
  "unit": "pariatur nisi",
  "metrics": [
    {
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "device_type": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "device_type": {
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


# Get Click Metrics for a Group by Country

Returns the geographic origins of click traffic by country for the specified group.

```csharp
GetClickMetricsForAGroupByCountryAsync(
    string unit,
    int units,
    int size,
    string unitReference,
    string groupGuid,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `string` | Query, Required | (Required) A unit of time |
| `units` | `int` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `size` | `int` | Query, Required | The quantity of items to be be returned |
| `unitReference` | `string` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `groupGuid` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS16>`](../../doc/models/success16.md)

## Example Usage

```csharp
string unit = "day";
int units = 5;
int size = 10;
string unitReference = "01/02/2006 22:04:05";
string groupGuid = "group_guid6";
string accept = "text/csv";
try
{
    SUCCESS16 result = await groupGuidController.GetClickMetricsForAGroupByCountryAsync(
        unit,
        units,
        size,
        unitReference,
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
  "units": 97484401,
  "facet": "cities",
  "unit_reference": "mollit",
  "unit": "elit ut adipisicing",
  "metrics": [
    {
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "value": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "value": {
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


# Get Click Metrics for a Group by City

Returns the geographic origins of click traffic by city for the specified group.

```csharp
GetClickMetricsForAGroupByCityAsync(
    string unit,
    int units,
    int size,
    string unitReference,
    string groupGuid,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `string` | Query, Required | (Required) A unit of time |
| `units` | `int` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `size` | `int` | Query, Required | The quantity of items to be be returned |
| `unitReference` | `string` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `groupGuid` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS22>`](../../doc/models/success22.md)

## Example Usage

```csharp
string unit = "day";
int units = 5;
int size = 10;
string unitReference = "01/02/2006 22:04:05";
string groupGuid = "group_guid6";
string accept = "text/csv";
try
{
    SUCCESS22 result = await groupGuidController.GetClickMetricsForAGroupByCityAsync(
        unit,
        units,
        size,
        unitReference,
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
  "units": -32365585,
  "facet": "referring_domains",
  "unit_reference": "consectetur ea ullamco mollit sed",
  "unit": "ad pariatur",
  "metrics": [
    {
      "city": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "region": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "subregion": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "country": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "city": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "region": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "subregion": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "country": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    }
  ],
  "other_metrics": {
    "other_city_clicks": -89916026,
    "no_city_clicks": 48588317
  }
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


# Retrieve Group Shorten Counts

Returns all the shorten counts for a group.

```csharp
RetrieveGroupShortenCountsAsync(
    string unit,
    int units,
    string unitReference,
    string groupGuid,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `string` | Query, Required | (Required) A unit of time |
| `units` | `int` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `unitReference` | `string` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `groupGuid` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS1>`](../../doc/models/success1.md)

## Example Usage

```csharp
string unit = "day";
int units = 5;
string unitReference = "01/02/2006 22:04:05";
string groupGuid = "group_guid6";
string accept = "application/json";
try
{
    SUCCESS1 result = await groupGuidController.RetrieveGroupShortenCountsAsync(
        unit,
        units,
        unitReference,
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
  "units": -29154403,
  "facet": "referring_domains",
  "unit_reference": "consequat mollit velit consectetur officia",
  "unit": "in eiusmod consectetur nostrud o",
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

