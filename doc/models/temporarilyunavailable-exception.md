
# TEMPORARILYUNAVAILABLE Exception

## Structure

`TEMPORARILYUNAVAILABLEException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Message` | `string` | Required | - |
| `Errors` | [`List<Error>`](../../doc/models/error.md) | Required | - |
| `Resource` | `string` | Required | - |
| `Description` | `string` | Required | - |

## Example (as JSON)

```json
{
  "message": "Lorem eu sit et",
  "errors": [
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    }
  ],
  "resource": "velit",
  "description": "dolor quis sit reprehenderit Lorem"
}
```

