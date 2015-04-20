### Dockerfile
* RUN - runs command when building the container

### Build, tag and push image to repo
```shell
# build and tag with <repo_name>/image_name:tag_name
docker build --no-cache -t repo/base:2.2.2-slim .
# push to Docker Hub 
docker push repo/base:2.2.1-slim
```
