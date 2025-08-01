# Bitlink

```csharp
BitlinkController bitlinkController = client.BitlinkController;
```

## Class Name

`BitlinkController`

## Methods

* [Update a Bitlink](../../doc/controllers/bitlink.md#update-a-bitlink)
* [Retrieve a Bitlink](../../doc/controllers/bitlink.md#retrieve-a-bitlink)
* [Get Metrics for a Bitlink by Country](../../doc/controllers/bitlink.md#get-metrics-for-a-bitlink-by-country)
* [Get Metrics for a Bitlink by Referring Domains](../../doc/controllers/bitlink.md#get-metrics-for-a-bitlink-by-referring-domains)
* [Get a QR Code](../../doc/controllers/bitlink.md#get-a-qr-code)
* [Get Metrics for a Bitlink by City](../../doc/controllers/bitlink.md#get-metrics-for-a-bitlink-by-city)
* [Get Metrics for a Bitlink by Device Type](../../doc/controllers/bitlink.md#get-metrics-for-a-bitlink-by-device-type)
* [Get Metrics for a Bitlink by Referrers by Domain](../../doc/controllers/bitlink.md#get-metrics-for-a-bitlink-by-referrers-by-domain)
* [Get Metrics for a Bitlink by Referrers](../../doc/controllers/bitlink.md#get-metrics-for-a-bitlink-by-referrers)


# Update a Bitlink

Updates fields in the specified link.

```csharp
UpdateABitlinkAsync(
    string bitlink,
    string accept,
    Models.UpdateABitlinkRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bitlink` | `string` | Template, Required | (Required) A Bitlink made of the domain and hash |
| `accept` | `string` | Header, Required | - |
| `body` | [`UpdateABitlinkRequest`](../../doc/models/update-a-bitlink-request.md) | Body, Required | - |

## Response Type

[`Task<Models.SUCCESS27>`](../../doc/models/success27.md)

## Example Usage

```csharp
string bitlink = "bit.ly/12a4b6c";
string accept = "application/json";
UpdateABitlinkRequest body = new UpdateABitlinkRequest
{
    References = new References7
    {
        In9 = "occaecat non ipsum exercitation",
    },
    Archived = true,
    IsDeleted = true,
    Tags = new List<string>
    {
        "Excepteur",
        "Lorem do",
    },
    CreatedAt = "officia adipisicing ut",
    Title = "deserunt consequat",
    Deeplinks = new List<Deeplink>
    {
        new Deeplink
        {
            MValue = "<Error: Too many levels of nesting to fake this schema>",
        },
        new Deeplink
        {
            MValue = "<Error: Too many levels of nesting to fake this schema>",
        },
    },
    CreatedBy = "proident eu",
    LongUrl = "fugiat in consectetur",
    ClientId = "consectetur reprehenderit",
    CustomBitlinks = new List<string>
    {
        "do ea",
        "est do incididunt",
    },
    Link = "cupidatat esse amet",
    LaunchpadIds = new List<string>
    {
        "laborum deserunt eiusmod ut",
        "U",
    },
    Id = "ad quis",
};

try
{
    SUCCESS27 result = await bitlinkController.UpdateABitlinkAsync(
        bitlink,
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
    "in_9": "occaecat non ipsum exercitation"
  },
  "archived": true,
  "is_deleted": true,
  "tags": [
    "Excepteur",
    "Lorem do"
  ],
  "created_at": "officia adipisicing ut",
  "title": "deserunt consequat",
  "deeplinks": [
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    }
  ],
  "created_by": "proident eu",
  "long_url": "fugiat in consectetur",
  "client_id": "consectetur reprehenderit",
  "custom_bitlinks": [
    "do ea",
    "est do incididunt"
  ],
  "link": "cupidatat esse amet",
  "launchpad_ids": [
    "laborum deserunt eiusmod ut",
    "U"
  ],
  "id": "ad quis"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTException`](../../doc/models/badrequest-exception.md) |
| 402 | Payment Required | [`UPGRADEREQUIREDException`](../../doc/models/upgraderequired-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 410 | Gone | [`GONEException`](../../doc/models/gone-exception.md) |
| 422 | Unprocessable Entity (WebDAV) (RFC 4918) | [`UNPROCESSABLEENTITYException`](../../doc/models/unprocessableentity-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Retrieve a Bitlink

Returns information for the specified link.

```csharp
RetrieveABitlinkAsync(
    string bitlink,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bitlink` | `string` | Template, Required | (Required) A Bitlink made of the domain and hash |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS27>`](../../doc/models/success27.md)

## Example Usage

```csharp
string bitlink = "bit.ly/12a4b6c";
string accept = "application/json";
try
{
    SUCCESS27 result = await bitlinkController.RetrieveABitlinkAsync(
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
  "references": {
    "in_9": "occaecat non ipsum exercitation"
  },
  "archived": true,
  "is_deleted": true,
  "tags": [
    "Excepteur",
    "Lorem do"
  ],
  "created_at": "officia adipisicing ut",
  "title": "deserunt consequat",
  "deeplinks": [
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    }
  ],
  "created_by": "proident eu",
  "long_url": "fugiat in consectetur",
  "client_id": "consectetur reprehenderit",
  "custom_bitlinks": [
    "do ea",
    "est do incididunt"
  ],
  "link": "cupidatat esse amet",
  "launchpad_ids": [
    "laborum deserunt eiusmod ut",
    "U"
  ],
  "id": "ad quis"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 410 | Gone | [`GONEException`](../../doc/models/gone-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Get Metrics for a Bitlink by Country

Returns the country origins of click traffic for the specified link.

```csharp
GetMetricsForABitlinkByCountryAsync(
    string unit,
    int units,
    int size,
    string unitReference,
    string bitlink,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `string` | Query, Required | (Required) A unit of time |
| `units` | `int` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `size` | `int` | Query, Required | The quantity of items to be be returned |
| `unitReference` | `string` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `bitlink` | `string` | Template, Required | (Required) A Bitlink made of the domain and hash |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS16>`](../../doc/models/success16.md)

## Example Usage

```csharp
string unit = "day";
int units = 5;
int size = 10;
string unitReference = "01/02/2006 22:04:05";
string bitlink = "bit.ly/12a4b6c";
string accept = "text/csv";
try
{
    SUCCESS16 result = await bitlinkController.GetMetricsForABitlinkByCountryAsync(
        unit,
        units,
        size,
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
| 400 | Bad Request | [`BADREQUESTException`](../../doc/models/badrequest-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 410 | Gone | [`GONEException`](../../doc/models/gone-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Get Metrics for a Bitlink by Referring Domains

Returns the referring domain click counts for the specified link.

```csharp
GetMetricsForABitlinkByReferringDomainsAsync(
    string unit,
    int units,
    int size,
    string unitReference,
    string bitlink,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `string` | Query, Required | (Required) A unit of time |
| `units` | `int` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `size` | `int` | Query, Required | The quantity of items to be be returned |
| `unitReference` | `string` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `bitlink` | `string` | Template, Required | (Required) A Bitlink made of the domain and hash |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS16>`](../../doc/models/success16.md)

## Example Usage

```csharp
string unit = "day";
int units = 5;
int size = 10;
string unitReference = "01/02/2006 22:04:05";
string bitlink = "bit.ly/12a4b6c";
string accept = "application/json";
try
{
    SUCCESS16 result = await bitlinkController.GetMetricsForABitlinkByReferringDomainsAsync(
        unit,
        units,
        size,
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
| 400 | Bad Request | [`BADREQUESTException`](../../doc/models/badrequest-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 410 | Gone | [`GONEException`](../../doc/models/gone-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Get a QR Code

Generates a QR code for a Bitlink.

```csharp
GetAQRCodeAsync(
    string color,
    bool excludeBitlyLogo,
    string imageFormat,
    string bitlink,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `color` | `string` | Query, Required | A color denoted in hexidecimal RGB format |
| `excludeBitlyLogo` | `bool` | Query, Required | Removes the Bitly logo from the center of the generated QR image |
| `imageFormat` | `string` | Query, Required | Determines the image format of the returned QR code |
| `bitlink` | `string` | Template, Required | (Required) A Bitlink made of the domain and hash |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS31>`](../../doc/models/success31.md)

## Example Usage

```csharp
string color = "1133ff";
bool excludeBitlyLogo = false;
string imageFormat = "svg";
string bitlink = "bit.ly/12a4b6c";
string accept = "application/json";
try
{
    SUCCESS31 result = await bitlinkController.GetAQRCodeAsync(
        color,
        excludeBitlyLogo,
        imageFormat,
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
  "qr_code": "adipisicing non qui",
  "link": "adipisicing incididunt do",
  "id": "esse elit ex"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTException`](../../doc/models/badrequest-exception.md) |
| 402 | Payment Required | [`UPGRADEREQUIREDException`](../../doc/models/upgraderequired-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 410 | Gone | [`GONEException`](../../doc/models/gone-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |


# Get Metrics for a Bitlink by City

Returns the city origins of click traffic for the specified link.

```csharp
GetMetricsForABitlinkByCityAsync(
    string unit,
    int units,
    int size,
    string unitReference,
    string bitlink,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `string` | Query, Required | (Required) A unit of time |
| `units` | `int` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `size` | `int` | Query, Required | The quantity of items to be be returned |
| `unitReference` | `string` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `bitlink` | `string` | Template, Required | (Required) A Bitlink made of the domain and hash |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS22>`](../../doc/models/success22.md)

## Example Usage

```csharp
string unit = "day";
int units = 5;
int size = 10;
string unitReference = "01/02/2006 22:04:05";
string bitlink = "bit.ly/12a4b6c";
string accept = "text/csv";
try
{
    SUCCESS22 result = await bitlinkController.GetMetricsForABitlinkByCityAsync(
        unit,
        units,
        size,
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
  "units": 15458905,
  "facet": "referrers_by_domain",
  "unit_reference": "esse",
  "unit": "mini",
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
    "other_city_clicks": 76143487,
    "no_city_clicks": 17045656
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTException`](../../doc/models/badrequest-exception.md) |
| 402 | Payment Required | [`UPGRADEREQUIREDException`](../../doc/models/upgraderequired-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 410 | Gone | [`GONEException`](../../doc/models/gone-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Get Metrics for a Bitlink by Device Type

Returns the device types generating click traffic to the specified link.

```csharp
GetMetricsForABitlinkByDeviceTypeAsync(
    string unit,
    int units,
    int size,
    string unitReference,
    string bitlink,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `string` | Query, Required | (Required) A unit of time |
| `units` | `int` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `size` | `int` | Query, Required | The quantity of items to be be returned |
| `unitReference` | `string` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `bitlink` | `string` | Template, Required | (Required) A Bitlink made of the domain and hash |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS20>`](../../doc/models/success20.md)

## Example Usage

```csharp
string unit = "day";
int units = 5;
int size = 10;
string unitReference = "01/02/2006 22:04:05";
string bitlink = "bit.ly/12a4b6c";
string accept = "text/csv";
try
{
    SUCCESS20 result = await bitlinkController.GetMetricsForABitlinkByDeviceTypeAsync(
        unit,
        units,
        size,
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
  "units": 81785721,
  "facet": "shorten_counts",
  "unit_reference": "ad of",
  "unit": "elit nostrud quis cupidatat dolore",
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
| 400 | Bad Request | [`BADREQUESTException`](../../doc/models/badrequest-exception.md) |
| 402 | Payment Required | [`UPGRADEREQUIREDException`](../../doc/models/upgraderequired-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 410 | Gone | [`GONEException`](../../doc/models/gone-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Get Metrics for a Bitlink by Referrers by Domain

Returns click metrics grouped by referrers for the specified link.

```csharp
GetMetricsForABitlinkByReferrersByDomainAsync(
    string unit,
    int units,
    int size,
    string unitReference,
    string bitlink,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `string` | Query, Required | (Required) A unit of time |
| `units` | `int` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `size` | `int` | Query, Required | The quantity of items to be be returned |
| `unitReference` | `string` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `bitlink` | `string` | Template, Required | (Required) A Bitlink made of the domain and hash |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS34>`](../../doc/models/success34.md)

## Example Usage

```csharp
string unit = "day";
int units = 5;
int size = 10;
string unitReference = "01/02/2006 22:04:05";
string bitlink = "bit.ly/12a4b6c";
string accept = "application/json";
try
{
    SUCCESS34 result = await bitlinkController.GetMetricsForABitlinkByReferrersByDomainAsync(
        unit,
        units,
        size,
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
  "units": -15937648,
  "facet": "referrers_by_domains",
  "referrers_by_domain": [
    {
      "referrers": [
        {
          "value": "<Error: Too many levels of nesting to fake this schema>"
        },
        {
          "value": "<Error: Too many levels of nesting to fake this schema>"
        }
      ],
      "network": "aliqua nisi Duis velit"
    },
    {
      "referrers": [
        {
          "value": "<Error: Too many levels of nesting to fake this schema>"
        },
        {
          "value": "<Error: Too many levels of nesting to fake this schema>"
        }
      ],
      "network": "ut labore eiusmod"
    }
  ],
  "unit_reference": "aliquip ipsum aliqua",
  "unit": "eu culpa in in qui"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTException`](../../doc/models/badrequest-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 410 | Gone | [`GONEException`](../../doc/models/gone-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Get Metrics for a Bitlink by Referrers

Returns referrer click counts for the specified link.

```csharp
GetMetricsForABitlinkByReferrersAsync(
    string unit,
    int units,
    int size,
    string unitReference,
    string bitlink,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `string` | Query, Required | (Required) A unit of time |
| `units` | `int` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `size` | `int` | Query, Required | The quantity of items to be be returned |
| `unitReference` | `string` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `bitlink` | `string` | Template, Required | (Required) A Bitlink made of the domain and hash |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS16>`](../../doc/models/success16.md)

## Example Usage

```csharp
string unit = "day";
int units = 5;
int size = 10;
string unitReference = "01/02/2006 22:04:05";
string bitlink = "bit.ly/12a4b6c";
string accept = "text/csv";
try
{
    SUCCESS16 result = await bitlinkController.GetMetricsForABitlinkByReferrersAsync(
        unit,
        units,
        size,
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
| 400 | Bad Request | [`BADREQUESTException`](../../doc/models/badrequest-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 410 | Gone | [`GONEException`](../../doc/models/gone-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |

