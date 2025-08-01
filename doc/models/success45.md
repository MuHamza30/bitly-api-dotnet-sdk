
# SUCCESS45

## Structure

`SUCCESS45`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Login` | `string` | Required | - |
| `IsActive` | `bool` | Required | - |
| `Created` | `string` | Required | - |
| `Modified` | `string` | Required | - |
| `Is2faEnabled` | `bool` | Required | - |
| `Name` | `string` | Required | - |
| `Emails` | [`List<Email>`](../../doc/models/email.md) | Required | - |
| `IsSsoUser` | `bool` | Required | - |
| `DefaultGroupGuid` | `string` | Required | - |

## Example (as JSON)

```json
{
  "login": "proident dolore Duis",
  "is_active": true,
  "created": "veniam voluptate ea eu",
  "modified": "aliquip aute ea magna",
  "is_2fa_enabled": false,
  "name": "dolore",
  "emails": [
    {
      "is_primary": true,
      "is_verified": true,
      "email": "est deserunt ea"
    },
    {
      "is_primary": false,
      "is_verified": true,
      "email": "Ut do quis"
    }
  ],
  "is_sso_user": true,
  "default_group_guid": "officia dolore anim exercitation"
}
```

