
This page provides a specification of the cluster
configuration file and instructions for the generation
of this configuration with CCG. An example
configuration can be found [here](https://github.com/qoollo/bob/blob/master/config-examples/cluster.yaml).

## Table of contents
* [Config specification](#config_specification)
  * [cluster](#cluster_type)
    * [cluster_nodes](#cluster_nodes_field)
    * [cluster_vdisks](#cluster_vdisks_field)
  * [node](#node_type)
    * [node_name](#node_name_field)
    * [node_address](#node_address_field)
    * [node_disks](#node_disks_field)
  * [vdisk](#vdisk_type)
    * [vdisk_id](#vdisk_id_field)
    * [vdisk_replicas](#vdisk_replicas_field)
  * [replica](#replica_type)
    * [replica_node](#replica_node_field)
    * [replica_disk](#replica_disk_field)
  * [disk](#disk_type)
    * [disk_name](#disk_name_field)
    * [disk_path](#disk_path_field)
* [Generating config](#generating_config)

<a name="config_specification"></a>
# Config specification
<a name="cluster_type"></a>
## Cluster config

<a name="cluster_nodes_field"></a>
* nodes
  - Description: list of nodes in cluster
  - Type: array of [Node](#node_type)
  - Required: true
<a name="cluster_vdisks_field"></a>
* vdisks
  - Description: list of vdisks in cluster
  - Type: array of [Vdisk](#vdisk_type)
  - Required: true

[list] of all cluster nodes

<a name="node_type"></a>
## Node type

<a name="node_name_field"></a>
* name
  - Description: node name
  - Type: string
  - Required: true
<a name="node_address_field"></a>
* address
  - Description: node address
  - Type: string
  - Required: true
<a name="node_disks_field"></a>
* disks
  - Description: list of physical node disks
  - Type: array of [Disk](#disk_type)
  - Required: true

<a name="vdisk_type"></a>
## Vdisk type

<a name="vdisk_id_field"></a>
* id
  - Description: unique vdisk identifiers
  - Type: uint
  - Required: true
<a name="vdisk_replicas_field"></a>
* replicas
  - Description: list of vdisk replicas locations
  - Type: array of [Replica](#replica_type)
  - Required: true

<a name="replica_type"></a>
## Replica type

<a name="replica_node_field"></a>
* node
  - Description: node name, to find target node in nodes list
  - Type: string
  - Required: true
<a name="replica_disk_field"></a>
* disk
  - Description: disk name, to find location of the replica on the node in disks list
  - Type: string
  - Required: true

<a name="disk_type"></a>
## Disk type

<a name="disk_name_field"></a>
* name
  - Description: disk name
  - Type: string
  - Required: true
<a name="disk_path_field"></a>
* path
  - Description: mount point, it doesn't matter if it is a whole physical disk or a directory
  - Type: string
  - Required: true


<a name="generating_config"></a>
# Generating config

You can generate config with [CCG](Tools#CCG). 
In order to generate the configuration, you need to create a 
configuration file with information about the servers 
(for example, cluster.yaml). This file must contain `nodes` field of cluster config.

Then you can use the CCG to generate the `vdisks` field with `VDISKS` count of vdisks and `REPLICAS` count of replicas.

```
ccg new -i cluster.yaml -o cluster.g.yaml -r REPLICAS -d VDISKS
```