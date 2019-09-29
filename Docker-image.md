### Run the Gallery API in a Docker container

Replace the word `VERSION` with the desired version of the Docker image and make appropriate changes to the environment variables to match your use case.

```bash
docker container run -d \
    --name gallery-api \
    --hostname gallery-api \
    -p 5020:80 \
    -e ASPNETCORE_AllowedHosts="*" \
    -e ASPNETCORE_AmazonS3__AccessKeyId="" \
    -e ASPNETCORE_AmazonS3__SecretAccessKey="" \
    -e ASPNETCORE_AmazonS3__BucketName="" \
    -e ASPNETCORE_AmazonS3__Region="" \
    -e ASPNETCORE_JWT__Issuer="http://api.example/" \
    -e ASPNETCORE_JWT__Audience="http://client.example/" \
    -e ASPNETCORE_JWT__Secret="" \
    -e ASPNETCORE_Logging_LogLevel__Default="Warning" \
    -e ASPNETCORE_RabbitMQ__Host="amqp://user:pass@hostname:port/vhost" \
    -e ASPNETCORE_RabbitMQ__Exchange="storefront-community.exchange" \
    -e ASPNETCORE_RabbitMQ__Queue="gallery.queue" \
    -e ASPNETCORE_Sentry__Dsn="" \
    -e ASPNETCORE_Sentry__IncludeRequestPayload="true" \
    -e ASPNETCORE_Sentry__IncludeActivityData="true" \
    -e ASPNETCORE_Sentry_Logging__MinimumBreadcrumbLevel="Warning" \
    storefront.community/api/gallery:VERSION
```