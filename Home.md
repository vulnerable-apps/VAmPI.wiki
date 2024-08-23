Pushing to dockerhub:


```bash
export DOCKER_DEFAULT_PLATFORM=linux/amd64
docker tag vampi-vampi-vulnerable:latest insecureapps/vampi-vulnerable:latest
docker push insecureapps/vampi-vulnerable:latest
```

Then use this docker compose so you don't have to build it every time:

```yaml
services:
 vampi-vulnerable:
  image: insecureapps/vampi-vulnerable:latest
  container_name: vampi-vulnerable
  ports:
   - 5002:5000
  environment:
   - vulnerable=1
```
