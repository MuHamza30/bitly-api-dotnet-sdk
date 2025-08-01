
# Update a Channel Request

## Structure

`UpdateAChannelRequest`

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
  "group_guid": "ipsum fugiat consectetur laboris labore",
  "guid": "cupidatat",
  "name": "aliqua",
  "modified": "sed est amet cupidatat",
  "created": "enim commodo ipsum Ut",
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

