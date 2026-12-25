# Container image: file uploads

Part of `jmix-verify-bootrun`.

A local upload does not test the container's file permissions; run the upload
check against the built image or the deployed application. For an image that
runs as a non-root `app` user with `/app` as its working directory, create the
Jmix temporary directory before switching to that user:

```dockerfile
RUN mkdir -p /app/.jmix/temp && chown -R app:app /app/.jmix
```
