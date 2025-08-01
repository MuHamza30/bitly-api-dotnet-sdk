
# Update Webhook Request

## Structure

`UpdateWebhookRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Guid` | `string` | Required | - |
| `Name` | `string` | Required | - |
| `Url` | `string` | Required | - |
| `GroupGuid` | `string` | Required | - |
| `IsActive` | `bool` | Required | - |
| `OrganizationGuid` | `string` | Required | - |
| `ClientId` | `string` | Required | - |
| `ClientSecret` | `string` | Required | - |
| `OauthUrl` | `string` | Required | - |
| `Event` | `string` | Required | - |

## Example (as JSON)

```json
{
  "guid": "webhookGUID",
  "name": "My Webhook",
  "url": "your-webhook-url",
  "group_guid": "",
  "is_active": true,
  "organization_guid": "",
  "client_id": "your-oauth-id",
  "client_secret": "your-oauth-secret",
  "oauth_url": "your-oauth-url",
  "event": "decodes"
}
```

