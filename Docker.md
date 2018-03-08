# Docker

# Docker-compose

## run a container 

Don't start the default entrypoint or if it has no entrypoint:

```
# specific
docker-compose -f compose-build.yml run container_name bash

# generic
docker-compose -f compose-build.yml run CONTAINER_NAME COMMAND
```

* https://docs.docker.com/compose/reference/run/

