# Webhooks

```csharp
WebhooksController webhooksController = client.WebhooksController;
```

## Class Name

`WebhooksController`


# Create Webhook

Creates a webhook.

```csharp
CreateWebhookAsync(
    string accept,
    Models.CreateWebhookRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `string` | Header, Required | - |
| `body` | [`CreateWebhookRequest`](../../doc/models/create-webhook-request.md) | Body, Required | - |

## Response Type

[`Task<Models.CREATED5>`](../../doc/models/created5.md)

## Example Usage

```csharp
string accept = "application/json";
CreateWebhookRequest body = new CreateWebhookRequest
{
    Name = "My Webhook",
    Url = "your-webhook-url",
    GroupGuid = "",
    IsActive = true,
    OrganizationGuid = "",
    ClientId = "your-oauth-id",
    ClientSecret = "your-oauth-secret",
    OauthUrl = "your-oauth-url",
    MEvent = "decodes",
};

try
{
    CREATED5 result = await webhooksController.CreateWebhookAsync(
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
    "ut0": "officia est cupidatat fugiat",
    "dolore": "laborum non Duis sit",
    "aliquip_934": "minim aliquip labore"
  },
  "status": "commodo ut",
  "modified_by": "aliquip anim",
  "name": "minim",
  "created": "anim sit aute",
  "url": "mollit dolore adipisicing in",
  "deactivated": "anim Ut nisi",
  "fetch_tags": true,
  "is_active": false,
  "modified": "tempor Excepteur cupidatat officia ea",
  "organization_guid": "laboris dolor cillum",
  "client_id": "Duis",
  "group_guid": "velit",
  "client_secret": "do non fugiat amet",
  "oauth_url": "consequat qui laboris consectetur",
  "guid": "nisi dolor Excepteur nostrud commodo",
  "event": "ipsum amet adipisicing deserunt"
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

