# Clicks

```csharp
ClicksController clicksController = client.ClicksController;
```

## Class Name

`ClicksController`

## Methods

* [Get Clicks for a Bitlink](../../doc/controllers/clicks.md#get-clicks-for-a-bitlink)
* [Get a Clicks Summary for a Bitlink](../../doc/controllers/clicks.md#get-a-clicks-summary-for-a-bitlink)


# Get Clicks for a Bitlink

Returns the click counts for the specified link in an array based on a date.

```csharp
GetClicksForABitlinkAsync(
    string unit,
    int units,
    string unitReference,
    string bitlink,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `string` | Query, Required | (Required) A unit of time |
| `units` | `int` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `unitReference` | `string` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `bitlink` | `string` | Template, Required | (Required) A Bitlink made of the domain and hash |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS25>`](../../doc/models/success25.md)

## Example Usage

```csharp
string unit = "day";
int units = 5;
string unitReference = "01/02/2006 22:04:05";
string bitlink = "bit.ly/12a4b6c";
string accept = "application/json";
try
{
    SUCCESS25 result = await clicksController.GetClicksForABitlinkAsync(
        unit,
        units,
        unitReference,
        bitlink,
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
  "units": 29821187,
  "unit_reference": "cillum",
  "unit": "week",
  "link_clicks": [
    {
      "date": "qui eu",
      "clicks": -72409576
    },
    {
      "date": "aliqua cupidatat",
      "clicks": -78363135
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


# Get a Clicks Summary for a Bitlink

Returns the click counts for the specified link rolled up into a single field.

```csharp
GetAClicksSummaryForABitlinkAsync(
    string unit,
    int units,
    string unitReference,
    string bitlink,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `string` | Query, Required | (Required) A unit of time |
| `units` | `int` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `unitReference` | `string` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `bitlink` | `string` | Template, Required | (Required) A Bitlink made of the domain and hash |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS26>`](../../doc/models/success26.md)

## Example Usage

```csharp
string unit = "day";
int units = 5;
string unitReference = "01/02/2006 22:04:05";
string bitlink = "bit.ly/12a4b6c";
string accept = "application/json";
try
{
    SUCCESS26 result = await clicksController.GetAClicksSummaryForABitlinkAsync(
        unit,
        units,
        unitReference,
        bitlink,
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
  "units": 96534090,
  "unit": "minute",
  "total_clicks": -46486521,
  "unit_reference": "laborum laboris dolor cillum"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |

