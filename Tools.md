# Cluster config generator (ccg)

CCG is a utility for generating 
`vdisks` field of cluster configuration.

## CLI interface

### new subcommand

```
FLAGS:
    -e, --exact      Create config with exactly provided vdisks count
    -h, --help       Prints help information
    -V, --version    Prints version information

OPTIONS:
    -i <input>                [default: cluster.yaml]
    -o <output>              output file, if not set, use stdout instead
    -r <replicas>             [default: 1]
    -d <vdisks_count>        min - equal to number of pairs node-disk
```

### expand subcommand

```
FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

OPTIONS:
    -H <hardware>        new hardware configuration
    -i <input>            [default: cluster.yaml]
    -o <output>          output file, if not set, use stdout instead
```

# Bob benchmark tool (bobp)
Bobp is a utility to benchmark bob by sending 
large amount of requests.

## CLI interface

```
FLAGS:
    -d, --direct     direct command to node
        --help       Prints help information
    -V, --version    Prints version information
        --verify     verify results of put requests

OPTIONS:
        --amount <amount>        amount of bytes to write
    -b, --behavior <behavior>    put / get / test [default: test]
    -c, --count <count>          count of records to proceed [default: 1000000]
    -f, --first <first>          first index of records to proceed [default: 0]
    -h, --host <host>            ip or hostname of bob [default: 127.0.0.1]
    -l, --payload <payload>      payload size in bytes [default: 1024]
    -p, --port <port>            port of bob [default: 20000]
    -t, --threads <threads>      worker thread count [default: 1]
        --time <time>            max time for benchmark
```
