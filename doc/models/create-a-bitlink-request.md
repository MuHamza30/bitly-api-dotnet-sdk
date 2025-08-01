
# Create a Bitlink Request

## Structure

`CreateABitlinkRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Domain` | `string` | Required | - |
| `Title` | `string` | Required | - |
| `GroupGuid` | `string` | Required | - |
| `Tags` | `List<string>` | Required | - |
| `Deeplinks` | [`List<Deeplink3>`](../../doc/models/deeplink-3.md) | Required | - |
| `LongUrl` | `string` | Required | - |

## Example (as JSON)

```json
{
  "domain": "bit.ly",
  "title": "Bitly API Documentation",
  "group_guid": "",
  "tags": [
    "bitly",
    "api"
  ],
  "deeplinks": [
    {
      "app_uri_path": "/store?id=123456",
      "install_type": "promote_install",
      "install_url": "https://play.google.com/store/apps/details?id=com.bitly.app&hl=en_US",
      "app_id": "com.bitly.app"
    }
  ],
  "long_url": "https://dev.bitly.com"
}
```

