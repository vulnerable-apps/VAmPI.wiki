Pushing to dockerhub:


```bash
export DOCKER_DEFAULT_PLATFORM=linux/amd64
docker tag vampi-vampi-vulnerable:latest insecureapps/vampi-vulnerable:latest
docker push insecureapps/vampi-vulnerable:latest
```