# Bitlinks

```csharp
BitlinksController bitlinksController = client.BitlinksController;
```

## Class Name

`BitlinksController`

## Methods

* [Retrieve Bitlinks by Group](../../doc/controllers/bitlinks.md#retrieve-bitlinks-by-group)
* [Bulk Update Bitlinks](../../doc/controllers/bitlinks.md#bulk-update-bitlinks)
* [Retrieve Sorted Bitlinks for Group](../../doc/controllers/bitlinks.md#retrieve-sorted-bitlinks-for-group)
* [Create a Bitlink](../../doc/controllers/bitlinks.md#create-a-bitlink)


# Retrieve Bitlinks by Group

Returns a paginated collection of Bitlinks for a group.

```csharp
RetrieveBitlinksByGroupAsync(
    int size,
    int page,
    string keyword,
    string query,
    int createdBefore,
    int createdAfter,
    int modifiedAfter,
    string archived,
    string deeplinks,
    string domainDeeplinks,
    string campaignGuid,
    string channelGuid,
    string customBitlink,
    string tags,
    string launchpadIds,
    string encodingLogin,
    string groupGuid,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `size` | `int` | Query, Required | The quantity of items to be be returned |
| `page` | `int` | Query, Required | Integer specifying the numbered result at which to start |
| `keyword` | `string` | Query, Required | Custom keyword to filter on history entries |
| `query` | `string` | Query, Required | the value that you would like to search |
| `createdBefore` | `int` | Query, Required | Timestamp as an integer unix epoch |
| `createdAfter` | `int` | Query, Required | Timestamp as an integer unix epoch |
| `modifiedAfter` | `int` | Query, Required | Timestamp as an integer unix epoch |
| `archived` | `string` | Query, Required | Whether or not to include archived bitlinks |
| `deeplinks` | `string` | Query, Required | Filter to only Bitlinks that contain deeplinks |
| `domainDeeplinks` | `string` | Query, Required | Filter to only Bitlinks that contain deeplinks configured with a custom domain |
| `campaignGuid` | `string` | Query, Required | Filter to return only links for the given campaign GUID, can be provided |
| `channelGuid` | `string` | Query, Required | Filter to return only links for the given channel GUID, can be provided, overrides all other parameters |
| `customBitlink` | `string` | Query, Required | - |
| `tags` | `string` | Query, Required | filter by given tags |
| `launchpadIds` | `string` | Query, Required | filter by launchpad id |
| `encodingLogin` | `string` | Query, Required | Filter by the login of the authenticated user that created the Bitlink |
| `groupGuid` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS11>`](../../doc/models/success11.md)

## Example Usage

```csharp
int size = 10;
int page = 1;
string keyword = "chauncey";
string query = "api";
int createdBefore = 1501027200;
int createdAfter = 1501027200;
int modifiedAfter = 1501027200;
string archived = "both";
string deeplinks = "both";
string domainDeeplinks = "both";
string campaignGuid = "Ca1bcd2EFGh";
string channelGuid = "Ha1bc2DefGh";
string customBitlink = "both";
string tags = "bitly";
string launchpadIds = "M1234567890";
string encodingLogin = "chauncey";
string groupGuid = "group_guid6";
string accept = "application/json";
try
{
    SUCCESS11 result = await bitlinksController.RetrieveBitlinksByGroupAsync(
        size,
        page,
        keyword,
        query,
        createdBefore,
        createdAfter,
        modifiedAfter,
        archived,
        deeplinks,
        domainDeeplinks,
        campaignGuid,
        channelGuid,
        customBitlink,
        tags,
        launchpadIds,
        encodingLogin,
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
  "pagination": {
    "total": 3530056,
    "size": 60402546,
    "prev": "est in sint ea ",
    "page": -47721514,
    "next": "dolor sit ullamco officia"
  },
  "links": [
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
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


# Bulk Update Bitlinks

Bulk update can add or remove tags or archive up to 100 links at a time; The response includes a list of bitlink ids that were updated.

```csharp
BulkUpdateBitlinksAsync(
    string groupGuid,
    string accept,
    Models.BulkUpdateBitlinksRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `string` | Header, Required | - |
| `body` | [`BulkUpdateBitlinksRequest`](../../doc/models/bulk-update-bitlinks-request.md) | Body, Required | - |

## Response Type

[`Task<Models.SUCCESS12>`](../../doc/models/success12.md)

## Example Usage

```csharp
string groupGuid = "group_guid6";
string accept = "application/json";
BulkUpdateBitlinksRequest body = new BulkUpdateBitlinksRequest
{
    Action = "edit_tags",
    Links = new List<string>
    {
        "bit.ly/1234abcd",
        "bit.ly/5678efgh",
    },
    AddTags = new List<string>
    {
        "tag1",
        "tag2",
    },
};

try
{
    SUCCESS12 result = await bitlinksController.BulkUpdateBitlinksAsync(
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
  "links": [
    "occaecat reprehenderit esse ut cupidatat",
    "aliquip anim qui enim sunt"
  ]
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


# Retrieve Sorted Bitlinks for Group

Returns a list of Bitlinks sorted by group.

```csharp
RetrieveSortedBitlinksForGroupAsync(
    string unit,
    int units,
    string unitReference,
    int size,
    string groupGuid,
    string sort,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `string` | Query, Required | A unit of time |
| `units` | `int` | Query, Required | An integer representing the time units to query data for. pass -1 to return all units of time. |
| `unitReference` | `string` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `size` | `int` | Query, Required | The quantity of items to be be returned |
| `groupGuid` | `string` | Template, Required | (Required) A GUID for a Bitly group |
| `sort` | `string` | Template, Required | (Required) The type of sorting that you would like to do |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS13>`](../../doc/models/success13.md)

## Example Usage

```csharp
string unit = "day";
int units = 5;
string unitReference = "01/02/2006 22:04:05";
int size = 10;
string groupGuid = "group_guid6";
string sort = "clicks";
string accept = "application/json";
try
{
    SUCCESS13 result = await bitlinksController.RetrieveSortedBitlinksForGroupAsync(
        unit,
        units,
        unitReference,
        size,
        groupGuid,
        sort,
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
  "sorted_links": [
    {
      "clicks": -72831963,
      "id": "aute ex"
    },
    {
      "clicks": 56827849,
      "id": "velit eiusmod ex ull"
    }
  ],
  "links": [
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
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


# Create a Bitlink

Converts a long url to a Bitlink and sets additional parameters. You may see errors returned from this endpoint - "BRANDED_LINK_MONTHLY_LIMIT_EXCEEDED" occurs if you have shortened more links than your account is configured for for the month, and "DNS_CONFIGURATION_ERROR" occurs if you are attempting to shorten links against a custom domain which doesn't have DNS properly configured.

```csharp
CreateABitlinkAsync(
    string accept,
    Models.CreateABitlinkRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `string` | Header, Required | - |
| `body` | [`CreateABitlinkRequest`](../../doc/models/create-a-bitlink-request.md) | Body, Required | - |

## Response Type

[`Task<Models.SUCCESS36>`](../../doc/models/success36.md)

## Example Usage

```csharp
string accept = "application/json";
CreateABitlinkRequest body = new CreateABitlinkRequest
{
    Domain = "bit.ly",
    Title = "Bitly API Documentation",
    GroupGuid = "",
    Tags = new List<string>
    {
        "bitly",
        "api",
    },
    Deeplinks = new List<Deeplink3>
    {
        new Deeplink3
        {
            AppUriPath = "/store?id=123456",
            InstallType = "promote_install",
            InstallUrl = "https://play.google.com/store/apps/details?id=com.bitly.app&hl=en_US",
            AppId = "com.bitly.app",
        },
    },
    LongUrl = "https://dev.bitly.com",
};

try
{
    SUCCESS36 result = await bitlinksController.CreateABitlinkAsync(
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
    "quis_6": "consequat"
  },
  "archived": false,
  "is_deleted": true,
  "tags": [
    "pariatur enim do Excepteur",
    "aliqua eu"
  ],
  "created_at": "officia cillum eiusmod",
  "title": "adipisicing minim",
  "deeplinks": [
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    }
  ],
  "created_by": "culpa aute reprehenderit qui",
  "long_url": "",
  "client_id": "exercitation",
  "custom_bitlinks": [
    "id aliqua",
    "laborum irure sun"
  ],
  "link": "pariatur elit dolore est",
  "launchpad_ids": [
    "",
    "magna"
  ],
  "id": "incididunt fugiat velit"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTException`](../../doc/models/badrequest-exception.md) |
| 402 | Payment Required | [`UPGRADEREQUIREDException`](../../doc/models/upgraderequired-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 417 | Expectation Failed | [`EXPECTATIONFAILEDException`](../../doc/models/expectationfailed-exception.md) |
| 422 | Unprocessable Entity (WebDAV) (RFC 4918) | [`UNPROCESSABLEENTITYException`](../../doc/models/unprocessableentity-exception.md) |
| 429 | Too Many Requests | [`TOOMANYREQUESTSException`](../../doc/models/toomanyrequests-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |

