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
    "QueueName": "gallery.queue",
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

In case you are running the API as a service on Linux using `systemd`, you can create an environment configuration file (e.g. `storefront.conf`). This is also the same key-value pair that you can use as environment variables.

```bash
Storefront_Gallery__AllowedHosts="*"
Storefront_Gallery_AmazonS3__AccessKeyId=""
Storefront_Gallery_AmazonS3__SecretAccessKey=""
Storefront_Gallery_AmazonS3__BucketName=""
Storefront_Gallery_AmazonS3__Region=""
Storefront_Gallery_JWT__Issuer="http://api.example/"
Storefront_Gallery_JWT__Audience="http://client.example/"
Storefront_Gallery_JWT__Secret=""
Storefront_Gallery_Logging_LogLevel__Default="Warning"
Storefront_Gallery_RabbitMQ__Host="amqp://user:pass@hostname:port/vhost"
Storefront_Gallery_RabbitMQ__Exchange="storefront-community.exchange"
Storefront_Gallery_RabbitMQ__QueueName="gallery.queue"
Storefront_Gallery_Sentry__Dsn=""
Storefront_Gallery_Sentry__IncludeRequestPayload="true"
Storefront_Gallery_Sentry__IncludeActivityData="true"
Storefront_Gallery_Sentry_Logging__MinimumBreadcrumbLevel="Warning"
```