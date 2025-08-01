# Webhookguid

```csharp
WebhookguidController webhookguidController = client.WebhookguidController;
```

## Class Name

`WebhookguidController`

## Methods

* [Retrieve Webhook](../../doc/controllers/webhookguid.md#retrieve-webhook)
* [Update Webhook](../../doc/controllers/webhookguid.md#update-webhook)
* [Delete Webhook](../../doc/controllers/webhookguid.md#delete-webhook)
* [Verify Webhook](../../doc/controllers/webhookguid.md#verify-webhook)


# Retrieve Webhook

Returns a webhook.

```csharp
RetrieveWebhookAsync(
    string webhookGuid,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `webhookGuid` | `string` | Template, Required | (Required) A GUID for a Bitly webhook |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS37>`](../../doc/models/success37.md)

## Example Usage

```csharp
string webhookGuid = "Wa1bcDefG23";
string accept = "application/json";
try
{
    SUCCESS37 result = await webhookGuidController.RetrieveWebhookAsync(
        webhookGuid,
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
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Update Webhook

Update a webhook

```csharp
UpdateWebhookAsync(
    string webhookGuid,
    string accept,
    Models.UpdateWebhookRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `webhookGuid` | `string` | Template, Required | (Required) A GUID for a Bitly webhook |
| `accept` | `string` | Header, Required | - |
| `body` | [`UpdateWebhookRequest`](../../doc/models/update-webhook-request.md) | Body, Required | - |

## Response Type

[`Task<Models.SUCCESS37>`](../../doc/models/success37.md)

## Example Usage

```csharp
string webhookGuid = "Wa1bcDefG23";
string accept = "application/json";
UpdateWebhookRequest body = new UpdateWebhookRequest
{
    Guid = "webhookGUID",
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
    SUCCESS37 result = await webhookGuidController.UpdateWebhookAsync(
        webhookGuid,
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


# Delete Webhook

Deletes a webhook.

```csharp
DeleteWebhookAsync(
    string webhookGuid,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `webhookGuid` | `string` | Template, Required | (Required) A GUID for a Bitly webhook |
| `accept` | `string` | Header, Required | - |

## Response Type

`Task<dynamic>`

## Example Usage

```csharp
string webhookGuid = "Wa1bcDefG23";
string accept = "application/json";
try
{
    dynamic result = await webhookGuidController.DeleteWebhookAsync(
        webhookGuid,
        accept
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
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


# Verify Webhook

Sends ping event to test webhook configuration.

```csharp
VerifyWebhookAsync(
    string webhookGuid,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `webhookGuid` | `string` | Template, Required | (Required) A GUID for a Bitly webhook |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.SUCCESS37>`](../../doc/models/success37.md)

## Example Usage

```csharp
string webhookGuid = "Wa1bcDefG23";
string accept = "application/json";
try
{
    SUCCESS37 result = await webhookGuidController.VerifyWebhookAsync(
        webhookGuid,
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
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |

