# Channels

```csharp
ChannelsController channelsController = client.ChannelsController;
```

## Class Name

`ChannelsController`

## Methods

* [Create Channel](../../doc/controllers/channels.md#create-channel)
* [Retrieve Channels](../../doc/controllers/channels.md#retrieve-channels)


# Create Channel

Creates a new channel.

```csharp
CreateChannelAsync(
    string accept,
    Models.CreateChannelRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `string` | Header, Required | - |
| `body` | [`CreateChannelRequest`](../../doc/models/create-channel-request.md) | Body, Required | - |

## Response Type

[`Task<Models.SUCCESS48>`](../../doc/models/success48.md)

## Example Usage

```csharp
string accept = "application/json";
CreateChannelRequest body = new CreateChannelRequest
{
    GroupGuid = "cupidatat reprehenderi",
    Guid = "in labore",
    Name = "exercitation",
    Modified = "ea",
    Created = "Lorem id",
    Bitlinks = new List<Bitlink3>
    {
        new Bitlink3
        {
            CampaignGuid = new CampaignGuid
            {
                MValue = "<Error: Too many levels of nesting to fake this schema>",
            },
            BitlinkId = new BitlinkId
            {
                MValue = "<Error: Too many levels of nesting to fake this schema>",
            },
        },
        new Bitlink3
        {
            CampaignGuid = new CampaignGuid
            {
                MValue = "<Error: Too many levels of nesting to fake this schema>",
            },
            BitlinkId = new BitlinkId
            {
                MValue = "<Error: Too many levels of nesting to fake this schema>",
            },
        },
    },
};

try
{
    SUCCESS48 result = await channelsController.CreateChannelAsync(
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
  "group_guid": "dolore sunt",
  "guid": "exercitation do deserunt esse commodo",
  "name": "quis aliquip in",
  "modified": "anim dolore veniam ipsum",
  "created": "dolore nostrud",
  "references": {
    "suntf6": "et dolore"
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
| 422 | Unprocessable Entity (WebDAV) (RFC 4918) | [`UNPROCESSABLEENTITYException`](../../doc/models/unprocessableentity-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Retrieve Channels

Returns the channels available to a user.

```csharp
RetrieveChannelsAsync(
    string groupGuid,
    string campaignGuid,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `string` | Query, Required | A GUID for a Bitly group |
| `campaignGuid` | `string` | Query, Required | A GUID for a Bitly campaign |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS51>`](../../doc/models/success51.md)

## Example Usage

```csharp
string groupGuid = "group_guid6";
string campaignGuid = "Ca1bcd2EFGh";
string accept = "application/json";
try
{
    SUCCESS51 result = await channelsController.RetrieveChannelsAsync(
        groupGuid,
        campaignGuid,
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
  "channels": [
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
| 402 | Payment Required | [`UPGRADEREQUIREDException`](../../doc/models/upgraderequired-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |

