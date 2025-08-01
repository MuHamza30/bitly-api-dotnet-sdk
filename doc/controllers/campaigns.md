# Campaigns

```csharp
CampaignsController campaignsController = client.CampaignsController;
```

## Class Name

`CampaignsController`

## Methods

* [Create Campaign](../../doc/controllers/campaigns.md#create-campaign)
* [Retrieve Campaigns](../../doc/controllers/campaigns.md#retrieve-campaigns)


# Create Campaign

Creates a new campaign.

```csharp
CreateCampaignAsync(
    string accept,
    Models.CreateCampaignRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `string` | Header, Required | - |
| `body` | [`CreateCampaignRequest`](../../doc/models/create-campaign-request.md) | Body, Required | - |

## Response Type

[`Task<Models.SUCCESS5>`](../../doc/models/success5.md)

## Example Usage

```csharp
string accept = "application/json";
CreateCampaignRequest body = new CreateCampaignRequest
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
    SUCCESS5 result = await campaignsController.CreateCampaignAsync(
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


# Retrieve Campaigns

Returns the campaigns for the current authenticated user.

```csharp
RetrieveCampaignsAsync(
    string groupGuid,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `string` | Query, Required | A GUID for a Bitly group |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS8>`](../../doc/models/success8.md)

## Example Usage

```csharp
string groupGuid = "group_guid6";
string accept = "application/json";
try
{
    SUCCESS8 result = await campaignsController.RetrieveCampaignsAsync(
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
  "campaigns": [
    {
      "name": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "created": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "group_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "created_by": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "description": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "name": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "created": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "group_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "created_by": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "guid": {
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
| 400 | Bad Request | [`BADREQUESTException`](../../doc/models/badrequest-exception.md) |
| 402 | Payment Required | [`UPGRADEREQUIREDException`](../../doc/models/upgraderequired-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 502 | Bad Gateway | [`BADGATEWAYException`](../../doc/models/badgateway-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |

