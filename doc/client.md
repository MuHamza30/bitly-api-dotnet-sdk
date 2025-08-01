
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Environment | `Environment` | The API environment. <br> **Default: `Environment.Production`** |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(100)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| BearerAuthCredentials | [`BearerAuthCredentials`](auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |

The API client can be initialized as follows:

```csharp
using BitlyAPI.Standard;
using BitlyAPI.Standard.Authentication;

BitlyAPIClient client = new BitlyAPIClient.Builder()
    .BearerAuthCredentials(
        new BearerAuthModel.Builder(
            "AccessToken"
        )
        .Build())
    .Environment(BitlyAPI.Standard.Environment.Production)
    .Build();
```

## Bitly APIClient Class

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

### Controllers

| Name | Description |
|  --- | --- |
| OrganizationGuidController | Gets OrganizationGuidController controller. |
| OrganizationsController | Gets OrganizationsController controller. |
| CampaignGuidController | Gets CampaignGuidController controller. |
| CampaignsController | Gets CampaignsController controller. |
| PreferencesController | Gets PreferencesController controller. |
| BitlinksController | Gets BitlinksController controller. |
| GroupGuidController | Gets GroupGuidController controller. |
| GroupsController | Gets GroupsController controller. |
| ClicksController | Gets ClicksController controller. |
| BitlinkController | Gets BitlinkController controller. |
| WebhookGuidController | Gets WebhookGuidController controller. |
| WebhooksController | Gets WebhooksController controller. |
| CustomBitlinkController | Gets CustomBitlinkController controller. |
| CustomBitlinksController | Gets CustomBitlinksController controller. |
| UserController | Gets UserController controller. |
| ChannelGuidController | Gets ChannelGuidController controller. |
| ChannelsController | Gets ChannelsController controller. |
| MiscController | Gets MiscController controller. |

### Properties

| Name | Description | Type |
|  --- | --- | --- |
| HttpClientConfiguration | Gets the configuration of the Http Client associated with this client. | [`IHttpClientConfiguration`](../doc/http-client-configuration.md) |
| Timeout | Http client timeout. | `TimeSpan` |
| Environment | Current API environment. | `Environment` |
| BearerAuthCredentials | Gets the credentials to use with BearerAuth. | [`IBearerAuthCredentials`](auth/oauth-2-bearer-token.md) |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `GetBaseUri(Server alias = Server.Server1)` | Gets the URL for a particular alias in the current environment and appends it with template parameters. | `string` |
| `ToBuilder()` | Creates an object of the Bitly APIClient using the values provided for the builder. | `Builder` |

## Bitly APIClient Builder Class

Class to build instances of Bitly APIClient.

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `HttpClientConfiguration(Action<`[`HttpClientConfiguration.Builder`](../doc/http-client-configuration-builder.md)`> action)` | Gets the configuration of the Http Client associated with this client. | `Builder` |
| `Timeout(TimeSpan timeout)` | Http client timeout. | `Builder` |
| `Environment(Environment environment)` | Current API environment. | `Builder` |
| `BearerAuthCredentials(Action<BearerAuthModel.Builder> action)` | Sets credentials for BearerAuth. | `Builder` |

