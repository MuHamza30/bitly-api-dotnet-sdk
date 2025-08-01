
# Update a Bitlink Request

## Structure

`UpdateABitlinkRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `References` | [`References7`](../../doc/models/references-7.md) | Required | - |
| `Archived` | `bool` | Required | - |
| `IsDeleted` | `bool` | Required | - |
| `Tags` | `List<string>` | Required | - |
| `CreatedAt` | `string` | Required | - |
| `Title` | `string` | Required | - |
| `Deeplinks` | [`List<Deeplink>`](../../doc/models/deeplink.md) | Required | - |
| `CreatedBy` | `string` | Required | - |
| `LongUrl` | `string` | Required | - |
| `ClientId` | `string` | Required | - |
| `CustomBitlinks` | `List<string>` | Required | - |
| `Link` | `string` | Required | - |
| `LaunchpadIds` | `List<string>` | Required | - |
| `Id` | `string` | Required | - |

## Example (as JSON)

```json
{
  "references": {
    "in_9": "occaecat non ipsum exercitation"
  },
  "archived": true,
  "is_deleted": true,
  "tags": [
    "Excepteur",
    "Lorem do"
  ],
  "created_at": "officia adipisicing ut",
  "title": "deserunt consequat",
  "deeplinks": [
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    }
  ],
  "created_by": "proident eu",
  "long_url": "fugiat in consectetur",
  "client_id": "consectetur reprehenderit",
  "custom_bitlinks": [
    "do ea",
    "est do incididunt"
  ],
  "link": "cupidatat esse amet",
  "launchpad_ids": [
    "laborum deserunt eiusmod ut",
    "U"
  ],
  "id": "ad quis"
}
```

