# gRPC API

Bob has an gRPC Api specified in 
[bob-grpc/proto/bob.proto](https://github.com/qoollo/bob/blob/master/bob-grpc/proto/bob.proto).

Don't type any fields for PutOptions and GetOptions structs.

## Methods

<a name="toc"></a>

* [Put](#put)

* [Get](#get)

* [Ping](#ping)

* [Exist](#exist)

<a name="put"></a>
### Put 
Put data to bob cluster by key

Arguments:

* PutRequest
  * BlobKey key
    * uint64 key
  * Blob data
  * PutOptions options
    * repeated string remote_nodes - list of nodes
    * bool force_node - force operation to be served by node to which it comes
    * bool overwrite - overwrite data in case of id existence

Returns:

* OpStatus
  * BobError error
    * int32 code - error code in case of error
    * string desc - error description

<a name="get"></a>
### Get 
Get data from bob cluster by key

Arguments:
* GetRequest
  * BlobKey key
    * uint64 key
  * GetOptions options
    * bool force_node - force operation to be served by node to which it comes
    * GetSource source - set source for data reading

Returns:
* Blob
  * bytes data
  * BlobMeta meta
    * uint64 timestamp - timestamp for versioning

<a name="ping"></a>
### Ping 
Check availability of service

Arguments:
* Null - empty structure

Returns:
* Null - empty structure

<a name="exist"></a>
### Exist 
Check if data with presented keys exists

Arguments:
* ExistRequest
  * repeated BlobKey keys - array of BlobKey
    * uint64 key
  * GetOptions options
    * bool force_node - force operation to be served by node to which it comes
    * GetSource source - set source for data reading

Returns:
* ExistResponse
  * repeated bool exist
