
# Create Campaign Request

## Structure

`CreateCampaignRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `GroupGuid` | `string` | Required | - |
| `ChannelGuids` | `List<string>` | Required | - |
| `Description` | `string` | Required | - |
| `Name` | `string` | Required | - |

## Example (as JSON)

```json
{
  "group_guid": "",
  "channel_guids": [
    "Ha1bc2DefGj",
    "Ha1bc2DefGk"
  ],
  "description": "my new campaign",
  "name": "My Campaign"
}
```

