# Conceptual architecture
Consider a distributed Bob cluster
that consists of nodes,
each storing some part of data. Each node, in
its turn, constitutes a vdisk set consisting
of several vdisks. Each vdisk consists of 
replicas. Node select vdisk using distribution
function (usually mod).

The whole dataset is logically partitioned into
a predefined number of vdisks, each assigned 
a unique number
ranging from 0 to N-1, where N is the total number
of vdisks. The number of vdisks is specifically
chosen to be several orders of magnitude larger
than the potential number of cluster nodes, even
given future cluster scaling.

# Main terms

**Pearl** is append only key-value **blob**
storage on disk. Used in bob as backend.

**Blob** (Binary large object) is a collection of
binary data stored as a single entity.

**Node** running instance of bob. Usually dedicated server in cluster.

**Cluster** is set of nodes that work together
and presented in the same config file.

**VDisk** is virtual storage that stores a unique subset
of data from a dataset. Vdisk has a unique identifier
and contains multiple replicas. Data from
VDisk duplicated in replicas.

**Alien** is folder for data that cannot 
be written to its node. 
It has the same structure that **normal** folder 
but also has "node name" in folder hierarchy.
