### .NET Core

To run the API you need to install [.NET Core](https://dotnet.microsoft.com/).

### File storage

API uses [Amazon S3](https://aws.amazon.com/s3/) to store the image files.

You need to have an AWS account and create a bucket.

### OS native dependencies

API requires the native OS dependency `ligdiplus` to optimize the images.

On Linux you can install it with `apt`.

```bash
sudo apt-get install libgdiplus
```
