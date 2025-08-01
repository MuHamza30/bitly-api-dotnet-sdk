
# Conflict Exception

## Structure

`ConflictException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Message` | `string` | Required | - |
| `Errors` | [`List<Error518>`](../../doc/models/error-518.md) | Required | - |
| `Resource` | `string` | Required | - |
| `Description` | `string` | Required | - |

## Example (as JSON)

```json
{
  "message": "nostrud proident officia anim",
  "errors": [
    {
      "field": "eiusmod deserunt incididunt ea",
      "message": "cillum",
      "error_code": "laborum"
    },
    {
      "field": "dolore ut magna",
      "message": "dolore ut",
      "error_code": "ipsum ullamco dolore"
    }
  ],
  "resource": "velit commodo Excepteur aute",
  "description": "amet ex nulla dolore"
}
```

