
# Create Channel Request

## Structure

`CreateChannelRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `GroupGuid` | `string` | Required | - |
| `Guid` | `string` | Required | - |
| `Name` | `string` | Required | - |
| `Modified` | `string` | Required | - |
| `Created` | `string` | Required | - |
| `Bitlinks` | [`List<Bitlink3>`](../../doc/models/bitlink-3.md) | Required | - |

## Example (as JSON)

```json
{
  "group_guid": "cupidatat reprehenderi",
  "guid": "in labore",
  "name": "exercitation",
  "modified": "ea",
  "created": "Lorem id",
  "bitlinks": [
    {
      "campaign_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "bitlink_id": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "campaign_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "bitlink_id": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    }
  ]
}
```

