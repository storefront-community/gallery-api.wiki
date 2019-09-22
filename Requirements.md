### Development platform

To run the API you need to install [.NET Core](https://dotnet.microsoft.com/).

### File storage

API uses [Amazon S3](https://aws.amazon.com/s3/) to store the image files.

You need to have an AWS account and create an S3 bucket.

### Event bus

API uses [RabbitMQ](https://www.rabbitmq.com) for asynchronous messaging strategy.

You need to install and configure the RabbitMQ.

### Error tracking

API sends logs to [Sentry](https://sentry.io) when exceptions are thrown.

You need to have a Sentry account and create a project to get the DSN.

### OS native dependencies

API requires the native OS dependency `ligdiplus` to optimize the images.

On Linux you can install it with `apt`.

```bash
sudo apt-get install libgdiplus
```
