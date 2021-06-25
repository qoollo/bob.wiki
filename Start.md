- [Start bob in shell](#start-bob-in-shell)
- [Start bob with docker](#start-bob-with-docker)
- [Start bob with docker-compose](#start-bob-with-docker-compose)

# Start bob in shell

You can run instance of bob from 
command line:
```
bobd -c cluster.yaml -n nodeN.yaml
```

`--cluster` accepts path to [cluster config](Cluster-config).

`--node` accepts path to [node config](Bob-config).

`cluster.yaml` should be same for different nodes in 
same cluster.

# Start bob with docker

Firstly you should [build](Build-from-source#docker)
bob docker image. This image accept path to 
[cluster config](Cluster-config)
as first argument and path to 
[node config](Bob-config) as second argument.

If you have `cluster.yaml`, `node1.yaml`, ..., `nodeN.yaml` in 
`CONFIG_DIR` directory
then you can run bob with this command:
```
docker run -d -v CONFIG_DIR:/configs bob cluster.yaml node1.yaml
...
docker run -d -v CONFIG_DIR:/configs bob cluster.yaml nodeN.yaml
```

# Start bob with docker-compose

Firstly you should [build](Build-from-source#docker_compose)
docker-compose services.

Then you can run cluster from directory
with `docker-compose.yaml` with command:
```
docker-compose up
```
