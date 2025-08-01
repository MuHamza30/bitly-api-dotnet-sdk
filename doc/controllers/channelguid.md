# Channelguid

```csharp
ChannelguidController channelguidController = client.ChannelguidController;
```

## Class Name

`ChannelguidController`

## Methods

* [Get a Channel](../../doc/controllers/channelguid.md#get-a-channel)
* [Update a Channel](../../doc/controllers/channelguid.md#update-a-channel)


# Get a Channel

Returns a channel's details.

```csharp
GetAChannelAsync(
    string channelGuid,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `channelGuid` | `string` | Template, Required | (Required) A GUID for a Bitly Channel |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS48>`](../../doc/models/success48.md)

## Example Usage

```csharp
string channelGuid = "Ha1bc2DefGh";
string accept = "application/json";
try
{
    SUCCESS48 result = await channelGuidController.GetAChannelAsync(
        channelGuid,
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
| 402 | Payment Required | [`UPGRADEREQUIREDException`](../../doc/models/upgraderequired-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Update a Channel

Updates an existing channel.

```csharp
UpdateAChannelAsync(
    string channelGuid,
    string accept,
    Models.UpdateAChannelRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `channelGuid` | `string` | Template, Required | (Required) A GUID for a Bitly Channel |
| `accept` | `string` | Header, Required | - |
| `body` | [`UpdateAChannelRequest`](../../doc/models/update-a-channel-request.md) | Body, Required | - |

## Response Type

[`Task<Models.SUCCESS48>`](../../doc/models/success48.md)

## Example Usage

```csharp
string channelGuid = "Ha1bc2DefGh";
string accept = "application/json";
UpdateAChannelRequest body = new UpdateAChannelRequest
{
    GroupGuid = "ipsum fugiat consectetur laboris labore",
    Guid = "cupidatat",
    Name = "aliqua",
    Modified = "sed est amet cupidatat",
    Created = "enim commodo ipsum Ut",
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
    SUCCESS48 result = await channelGuidController.UpdateAChannelAsync(
        channelGuid,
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

