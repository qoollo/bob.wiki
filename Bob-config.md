This page provides a specification of the node
configuration file. An example
configuration can be found [here](https://github.com/qoollo/bob/blob/master/config-examples/node.yaml).


## Table of contents

* [Specification](#specification)
  * [node](#node_type)
    * [log_config](#node_log_config_field)
    * [name](#node_name_field)
    * [quorum](#node_quorum_field)
    * [operation_timeout](#node_operation_timeout_field)
    * [check_interval](#node_check_interval_field)
    * [count_interval](#node_count_interval_field)
    * [cluster_policy](#node_cluster_policy_field)
    * [backend_type](#node_backend_type_field)
    * [pearl](#node_pearl_field)
    * [metrics](#node_metrics_field)
    * [cleanup_interval](#node_cleanup_interval_field)
    * [open_blobs_soft_limit](#node_open_blobs_soft_limit_field)
    * [open_blobs_hard_limit](#node_open_blobs_hard_limit_field)
    * [init_par_degree](#node_init_par_degree_field)
    * [disk_access_par_degree](#node_disk_access_par_degree_field)
  * [pearl](#pearl_type)
    * [max_blob_size](#pearl_max_blob_size_field)
    * [max_data_in_blob](#pearl_max_data_in_blob_field)
    * [blob_file_name_prefix](#pearl_blob_file_name_prefix_field)
    * [fail_retry_timeout](#pearl_fail_retry_timeout_field)
    * [fail_retry_count](#pearl_fail_retry_count_field)
    * [alien_disk](#pearl_alien_disk_field)
    * [allow_duplicates](#pearl_allow_duplicates_field)
    * [settings](#pearl_settings_field)
    * [hash_chars_count](#pearl_hash_chars_count_field)
    * [enable_aio](#pearl_enable_aio_field)
    * [disks_events_logfile](#pearl_disks_events_logfile_field)
    * [bloom_filter_max_buf_bits_count_field](#pearl_bloom_filter_max_buf_bits_count_field)
  * [metrics](#metrics_type)
    * [name](#metrics_name_field)
    * [graphite](#metrics_graphite_field)
    * [prefix](#metrics_prefix_field)
  * [settings](#settings_type)
    * [root_dir_name_field](#settings_root_dir_name_field)
    * [alien_root_dir_name_field](#settings_alien_root_dir_name_field)
    * [timestamp_period_field](#settings_timestamp_period_field)
    * [create_pearl_wait_delay_field](#settings_create_pearl_wait_delay_field)

<a name="specification"></a>
# Specification

<a name="node_type"></a>
## Node config

<a name="node_log_config_field"></a>
* log_config
  - Description: logger config file path
  - Type: string
  - Required: true
<a name="node_name_field"></a>
* name
  - Description: node name, required to match with cluster config
  - Type: string
  - Required: true
<a name="node_quorum_field"></a>
* quorum
  - Description: min count of successful operations on replicas to consider operation successful
  - Type: uint
  - Required: true
<a name="node_operation_timeout_field"></a>
* operation_timeout
  - Description: timeout for every GRPC operation
  - Type: [Time](#time_type)
  - Required: true
<a name="node_check_interval_field"></a>
* check_interval
  - Description: interval for checking connections
  - Type: [Time](#time_type)
  - Required: true
<a name="node_count_interval_field"></a>
* count_interval
  - Description: interval for checking connections
  - Type: [Time](#time_type)
  - Required: false
  - Default: "10000ms"
<a name="node_cluster_policy_field"></a>
* cluster_policy
  - Description: policy of interaction with another nodes
  - Type: string
  - Variants:
    - "simple": without connection checking
    - "quorum": with connection checking
  - Required: true
<a name="node_backend_type_field"></a>
* backend_type
  - Description: type of the backend
  - Type: string
  - Variants:
    - "pearl": stores data on disk
    - "in_memory": stores data in memory
    - "stub": does not store data
  - Required: true
<a name="node_pearl_field"></a>
* pearl
  - Description: used only for "backend_type: pearl"
  - Type: [Pearl](#pearl_type)
  - Required: false
<a name="node_metrics_field"></a>
* metrics
  - Description: send metrics
  - Type: [Metrics](#metrics_type)
  - Required: false
<a name="node_cleanup_interval_field"></a>
* cleanup_interval
  - Description: interval for checking for blobs cleanup
  - Type: [Time](#time_type)
  - Required: true
<a name="node_open_blobs_soft_limit_field"></a>
* open_blobs_soft_limit
  - Description: soft limit for count of max blobs to remain in ram
  - Type: uint
  - Required: false
<a name="node_open_blobs_hard_limit_field"></a>
* open_blobs_hard_limit
  - Description: hard limit for count of max blobs to remain in ram
  - Type: uint
  - Required: false
<a name="node_init_par_degree_field"></a>
* init_par_degree
  - Description: 
  - Type: uint
  - Required: false
  - Default: 1
<a name="node_disk_access_par_degree_field"></a>
* disk_access_par_degree
  - Description: 
  - Type: uint
  - Required: false
  - Default: 1

<a name="time_type"></a>
## Time type

`time` is a concatenation of spans. Where each span is an integer number and a suffix.

E.g.: [1y 2M 4w 8d 16h 32min 64s 128ms 256us]

Supported suffixes:
* nsec, ns -- microseconds
* usec, us -- microseconds
* msec, ms -- milliseconds
* seconds, second, sec, s
* minutes, minute, min, m
* hours, hour, hr, h
* days, day, d
* weeks, week, w
* months, month, M -- defined as 30.44 days
* years, year, y -- defined as 365.25 days

<a name="metrics_type"></a>
## Metrics type

<a name="metrics_name_field"></a>
* name
  - Description: base name for metrics
  - Type: string
  - Required: false
<a name="metrics_graphite_field"></a>
* graphite
  - Description: graphite address
  - Type: string
  - Required: true
<a name="metrics_prefix_field"></a>
* prefix
  - Description: metrics format string
  - Variables:
    - "{local_address}" - address of the current node
    - "{node_name}" - name of the current node
    - "{metrics_name}" - base name
  - Type: string
  - Required: false

<a name="pearl_type"></a>
## Pearl type

<a name="pearl_max_blob_size_field"></a>
* max_blob_size
  - Description: max blob size in bytes
  - Type: uint
  - Required: false
  - Default: 1000000
<a name="pearl_max_data_in_blob_field"></a>
* max_data_in_blob
  - Description: max records in blob
  - Type: uint
  - Required: false
  - Default: 1000000
<a name="pearl_blob_file_name_prefix_field"></a>
* blob_file_name_prefix
  - Description: prefix of the blob file
  - Type: string
  - Required: false
  - Default: "bob"
<a name="pearl_fail_retry_timeout_field"></a>
* fail_retry_timeout
  - Description: timeout to retry to reinit pearl backend after fail
  - Type: [Time](#time_type)
  - Required: false
  - Default: "100ms"
<a name="pearl_fail_retry_count_field"></a>
* fail_retry_count
  - Description: maximum number of initialization attempts
  - Type: uint
  - Required: false
  - Default: 3
<a name="pearl_alien_disk_field"></a>
* alien_disk
  - Description: name of the disk to store aliens
  - Type: string
  - Required: false
<a name="pearl_allow_duplicates_field"></a>
* allow_duplicates
  - Description: disables search for existing keys before write
  - Type: bool
  - Required: false
  - Default: true
<a name="pearl_settings_field"></a>
* settings
  - Description: describes how create and manage bob directories
  - Type: [Settings](#settings_type)
  - Required: true
<a name="pearl_hash_chars_count_field"></a>
* hash_chars_count
  - Description: count of chars in directory with blobs
  - Type: uint
  - Required: false
  - Default: 10
<a name="pearl_enable_aio_field"></a>
* enable_aio
  - Description: enable aio if available
  - Type: bool
  - Required: false
  - Default: true
<a name="pearl_disks_events_logfile_field"></a>
* disks_events_logfile
  - Description: path to log file for disks events
  - Type: string
  - Required: false
  - Default: "/tmp/bob_events.csv"
<a name="pearl_bloom_filter_max_buf_bits_count_field"></a>
* bloom_filter_max_buf_bits_count
  - Description: Max number of bits in bloom filter buffer
  - Type: uint
  - Required: false
  - Default: 8_388_608 (1 Mb)

<a name="settings_type"></a>
## Settings type

<a name="settings_root_dir_name_field"></a>
* root_dir_name
  - Description: root dir for bob storage
  - Type: string
  - Required: true
<a name="settings_alien_root_dir_name_field"></a>
* alien_root_dir_name
  - Description: root dir for alien storage in 'alien_disk'
  - Type: string
  - Required: true
<a name="settings_timestamp_period_field"></a>
* timestamp_period
  - Description: period when new pearl directory created
  - Type: [Time](#time_type)
  - Required: true
<a name="settings_create_pearl_wait_delay_field"></a>
* create_pearl_wait_delay
  - Description: each thread will wait this period if another thread creating pearl
  - Type: string
  - Required: true