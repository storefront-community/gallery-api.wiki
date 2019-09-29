### Run the Menu API in a Docker container

Create an environment configuration file (e.g. `gallery-api.conf`).
See the following example and make the appropriate changes to match your use case.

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

Replace the word `VERSION` with the desired version and run the command to start the container.

```bash
docker container run -d \
    --name gallery-api \
    --hostname gallery-api \
    --restart=always \
    -p 5020:80 \
    --env-file /path/to/gallery-api.conf \
    storefront.community/api/gallery:VERSION
```