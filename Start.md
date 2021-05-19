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
