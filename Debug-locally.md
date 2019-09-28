## Development environment

Before you start:

- Install [.NET Core SDK](https://dotnet.microsoft.com/)
- Install required OS dependency `sudo apt-get install libgdiplus`
- Install [VS Code](https://code.visualstudio.com/) (or your preferred editor)

### Configuration file

Create a configuration file `appsettings.json` at project root directory.
See the following example and make the appropriate changes to match your use case.

```json
{
  "AllowedHosts": "*",
  "AmazonS3": {
    "AccessKeyId": "",
    "SecretAccessKey": "",
    "BucketName": "",
    "Region": ""
  },
  "JWT": {
    "Issuer": "http://api.example/",
    "Audience": "http://client.example/",
    "Secret": ""
  },
  "Logging": {
    "LogLevel": {
      "Default": "Warning"
    }
  },
  "RabbitMQ": {
    "Host": "amqp://user:pass@hostname:port/vhost",
    "Exchange": "storefront-community.exchange",
    "Queue": "gallery.queue",
  },
  "Sentry": {
    "Dsn": "",
    "IncludeRequestPayload": true,
    "IncludeActivityData": true,
    "Logging": {
      "MinimumBreadcrumbLevel": "Warning"
    }
  }
}
```