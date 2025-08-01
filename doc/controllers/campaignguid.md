# Campaignguid

```csharp
CampaignguidController campaignguidController = client.CampaignguidController;
```

## Class Name

`CampaignguidController`

## Methods

* [Retrieve a Campaign](../../doc/controllers/campaignguid.md#retrieve-a-campaign)
* [Update Campaign](../../doc/controllers/campaignguid.md#update-campaign)


# Retrieve a Campaign

Returns details for a campaign.

```csharp
RetrieveACampaignAsync(
    string campaignGuid,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `campaignGuid` | `string` | Template, Required | (Required) A GUID for a Bitly campaign |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS5>`](../../doc/models/success5.md)

## Example Usage

```csharp
string campaignGuid = "Ca1bcd2EFGh";
string accept = "application/json";
try
{
    SUCCESS5 result = await campaignGuidController.RetrieveACampaignAsync(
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
  "references": {
    "consequataf": "eu reprehen"
  },
  "name": "qui est consectetur",
  "created": "commodo",
  "group_guid": "ipsum labore voluptate irure",
  "modified": "quis est irure voluptate",
  "created_by": "dolore velit",
  "guid": "sit",
  "description": "esse in"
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


# Update Campaign

Updates a campaign's details.

```csharp
UpdateCampaignAsync(
    string campaignGuid,
    string accept,
    Models.UpdateCampaignRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `campaignGuid` | `string` | Template, Required | (Required) A GUID for a Bitly campaign |
| `accept` | `string` | Header, Required | - |
| `body` | [`UpdateCampaignRequest`](../../doc/models/update-campaign-request.md) | Body, Required | - |

## Response Type

[`Task<Models.SUCCESS5>`](../../doc/models/success5.md)

## Example Usage

```csharp
string campaignGuid = "Ca1bcd2EFGh";
string accept = "application/json";
UpdateCampaignRequest body = new UpdateCampaignRequest
{
    GroupGuid = "",
    ChannelGuids = new List<string>
    {
        "Ha1bc2DefGj",
        "Ha1bc2DefGk",
    },
    Description = "my new campaign",
    Name = "My Campaign",
};

try
{
    SUCCESS5 result = await campaignGuidController.UpdateCampaignAsync(
        campaignGuid,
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
    "consequataf": "eu reprehen"
  },
  "name": "qui est consectetur",
  "created": "commodo",
  "group_guid": "ipsum labore voluptate irure",
  "modified": "quis est irure voluptate",
  "created_by": "dolore velit",
  "guid": "sit",
  "description": "esse in"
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

