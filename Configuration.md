## Configure the API

You can configure the API using a configuration file or a environment file.

Refer to the following examples and make the appropriate changes to match your use case.

### Configuration file

Create a configuration file `appsettings.json` at project root directory .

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

### Environment file

Use an environment configuration file (e.g. `gallery-api.conf`) if you are running the API in a Docker container or as a service on Linux using `systemd`. This is also the same key-value pair that you can use as environment variables on Windows.

```bash
StorefrontCommunity_Gallery__AllowedHosts="*"
StorefrontCommunity_Gallery_AmazonS3__AccessKeyId=""
StorefrontCommunity_Gallery_AmazonS3__SecretAccessKey=""
StorefrontCommunity_Gallery_AmazonS3__BucketName=""
StorefrontCommunity_Gallery_AmazonS3__Region=""
StorefrontCommunity_Gallery_JWT__Issuer="http://api.example/"
StorefrontCommunity_Gallery_JWT__Audience="http://client.example/"
StorefrontCommunity_Gallery_JWT__Secret=""
StorefrontCommunity_Gallery_Logging_LogLevel__Default="Warning"
StorefrontCommunity_Gallery_RabbitMQ__Host="amqp://user:pass@hostname:port/vhost"
StorefrontCommunity_Gallery_RabbitMQ__Exchange="storefront-community.exchange"
StorefrontCommunity_Gallery_RabbitMQ__Queue="gallery.queue"
StorefrontCommunity_Gallery_Sentry__Dsn=""
StorefrontCommunity_Gallery_Sentry__IncludeRequestPayload="true"
StorefrontCommunity_Gallery_Sentry__IncludeActivityData="true"
StorefrontCommunity_Gallery_Sentry_Logging__MinimumBreadcrumbLevel="Warning"
```