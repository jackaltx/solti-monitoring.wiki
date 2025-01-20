# Test Results: 2025-01-20T02:16:54Z

## Environment
- **OS:** Debian 12.9
- **Kernel:** 5.15.0-1074-azure

## Status Summary
- Influxdb: running (Port 8086)
- Telegraf: running
- Loki: running (Port 3100)
- Alloy: running

## Data Collection
- **InfluxDB:** Receiving data
- **Loki:** Receiving data

## Service Logs

<details>
<summary><b>INFLUXDB Logs</b></summary>

```
Jan 20 02:14:54 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 02:14:56 debian-instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 20 02:14:56 debian-instance influxd-systemd-start.sh[2261]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 02:14:56 debian-instance influxd-systemd-start.sh[2260]: ts=2025-01-20T02:14:56.532052Z lvl=info msg="Welcome to InfluxDB" log_id=0uCNh~4l000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Jan 20 02:14:56 debian-instance influxd-systemd-start.sh[2260]: ts=2025-01-20T02:14:56.535184Z lvl=info msg="Resources opened" log_id=0uCNh~4l000 service=bolt path=/var/lib/influxdb/influxd.bolt
Jan 20 02:14:56 debian-instance influxd-systemd-start.sh[2260]: ts=2025-01-20T02:14:56.535283Z lvl=info msg="Resources opened" log_id=0uCNh~4l000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Jan 20 02:14:56 debian-instance influxd-systemd-start.sh[2260]: ts=2025-01-20T02:14:56.535862Z lvl=info msg="Bringing up metadata migrations" log_id=0uCNh~4l000 service="KV migrations" migration_count=20
Jan 20 02:14:56 debian-instance influxd-systemd-start.sh[2275]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 02:14:56 debian-instance influxd-systemd-start.sh[2260]: ts=2025-01-20T02:14:56.579543Z lvl=info msg="Bringing up metadata migrations" log_id=0uCNh~4l000 service="SQL migrations" migration_count=8
Jan 20 02:14:56 debian-instance influxd-systemd-start.sh[2260]: ts=2025-01-20T02:14:56.604419Z lvl=info msg="Using data dir" log_id=0uCNh~4l000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Jan 20 02:14:56 debian-instance influxd-systemd-start.sh[2260]: ts=2025-01-20T02:14:56.604541Z lvl=info msg="Compaction settings" log_id=0uCNh~4l000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Jan 20 02:14:56 debian-instance influxd-systemd-start.sh[2260]: ts=2025-01-20T02:14:56.604551Z lvl=info msg="Open store (start)" log_id=0uCNh~4l000 service=storage-engine service=store op_name=tsdb_open op_event=start
Jan 20 02:14:56 debian-instance influxd-systemd-start.sh[2260]: ts=2025-01-20T02:14:56.604583Z lvl=info msg="Open store (end)" log_id=0uCNh~4l000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.033ms
Jan 20 02:14:56 debian-instance influxd-systemd-start.sh[2260]: ts=2025-01-20T02:14:56.604612Z lvl=info msg="Starting retention policy enforcement service" log_id=0uCNh~4l000 service=retention check_interval=30m
Jan 20 02:14:56 debian-instance influxd-systemd-start.sh[2260]: ts=2025-01-20T02:14:56.604627Z lvl=info msg="Starting precreation service" log_id=0uCNh~4l000 service=shard-precreation check_interval=10m advance_period=30m
Jan 20 02:14:56 debian-instance influxd-systemd-start.sh[2260]: ts=2025-01-20T02:14:56.605093Z lvl=info msg="Starting query controller" log_id=0uCNh~4l000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Jan 20 02:14:56 debian-instance influxd-systemd-start.sh[2260]: ts=2025-01-20T02:14:56.606432Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0uCNh~4l000 max_select_point=0 max_select_series=0 max_select_buckets=0
Jan 20 02:14:56 debian-instance influxd-systemd-start.sh[2260]: ts=2025-01-20T02:14:56.610190Z lvl=info msg=Listening log_id=0uCNh~4l000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Jan 20 02:14:56 debian-instance influxd-systemd-start.sh[2285]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 02:14:56 debian-instance influxd-systemd-start.sh[2259]: InfluxDB started
Jan 20 02:14:56 debian-instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 20 02:15:18 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 02:15:18 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 02:15:33 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 02:15:33 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 02:15:33 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 02:15:34 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 02:15:45 debian-instance systemd[1]: Stopping influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 20 02:15:45 debian-instance systemd[1]: influxdb.service: Deactivated successfully.
Jan 20 02:15:45 debian-instance systemd[1]: Stopped influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 20 02:15:45 debian-instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 20 02:15:45 debian-instance influxd-systemd-start.sh[6182]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 02:15:45 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T02:15:45.852028Z lvl=info msg="Welcome to InfluxDB" log_id=0uCNk~jl000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Jan 20 02:15:45 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T02:15:45.852594Z lvl=info msg="Resources opened" log_id=0uCNk~jl000 service=bolt path=/var/lib/influxdb/influxd.bolt
Jan 20 02:15:45 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T02:15:45.852664Z lvl=info msg="Resources opened" log_id=0uCNk~jl000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Jan 20 02:15:45 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T02:15:45.854663Z lvl=info msg="Checking InfluxDB metadata for prior version." log_id=0uCNk~jl000 bolt_path=/var/lib/influxdb/influxd.bolt
Jan 20 02:15:45 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T02:15:45.854765Z lvl=info msg="Using data dir" log_id=0uCNk~jl000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Jan 20 02:15:45 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T02:15:45.854790Z lvl=info msg="Compaction settings" log_id=0uCNk~jl000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Jan 20 02:15:45 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T02:15:45.854801Z lvl=info msg="Open store (start)" log_id=0uCNk~jl000 service=storage-engine service=store op_name=tsdb_open op_event=start
Jan 20 02:15:45 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T02:15:45.854854Z lvl=info msg="Open store (end)" log_id=0uCNk~jl000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.053ms
Jan 20 02:15:45 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T02:15:45.854893Z lvl=info msg="Starting retention policy enforcement service" log_id=0uCNk~jl000 service=retention check_interval=30m
Jan 20 02:15:45 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T02:15:45.854905Z lvl=info msg="Starting precreation service" log_id=0uCNk~jl000 service=shard-precreation check_interval=10m advance_period=30m
Jan 20 02:15:45 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T02:15:45.855455Z lvl=info msg="Starting query controller" log_id=0uCNk~jl000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Jan 20 02:15:45 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T02:15:45.857314Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0uCNk~jl000 max_select_point=0 max_select_series=0 max_select_buckets=0
Jan 20 02:15:45 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T02:15:45.862462Z lvl=info msg=Listening log_id=0uCNk~jl000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Jan 20 02:15:45 debian-instance influxd-systemd-start.sh[6197]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 02:15:45 debian-instance influxd-systemd-start.sh[6208]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 02:15:45 debian-instance influxd-systemd-start.sh[6180]: InfluxDB started
Jan 20 02:15:45 debian-instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 20 02:15:47 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 02:15:56 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T02:15:56.522662Z lvl=info msg="index opened with 8 partitions" log_id=0uCNk~jl000 service=storage-engine index=tsi
Jan 20 02:15:56 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T02:15:56.523035Z lvl=info msg="loading changes (start)" log_id=0uCNk~jl000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/37349bd0c9b5dc31/autogen/1/fields.idxl op_event=start
Jan 20 02:15:56 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T02:15:56.523069Z lvl=info msg="loading changes (end)" log_id=0uCNk~jl000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/37349bd0c9b5dc31/autogen/1/fields.idxl op_event=end op_elapsed=0.047ms
Jan 20 02:15:56 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T02:15:56.523293Z lvl=info msg="Reindexing TSM data" log_id=0uCNk~jl000 service=storage-engine engine=tsm1 db_shard_id=1
Jan 20 02:15:56 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T02:15:56.523317Z lvl=info msg="Reindexing WAL data" log_id=0uCNk~jl000 service=storage-engine engine=tsm1 db_shard_id=1
Jan 20 02:15:56 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T02:15:56.535945Z lvl=info msg="saving field index changes (start)" log_id=0uCNk~jl000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 20 02:15:56 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T02:15:56.537239Z lvl=info msg="saving field index changes (end)" log_id=0uCNk~jl000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=1.318ms
Jan 20 02:16:06 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T02:16:06.499941Z lvl=info msg="saving field index changes (start)" log_id=0uCNk~jl000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 20 02:16:06 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T02:16:06.500666Z lvl=info msg="saving field index changes (end)" log_id=0uCNk~jl000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.730ms
Jan 20 02:16:16 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T02:16:16.498228Z lvl=info msg="saving field index changes (start)" log_id=0uCNk~jl000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 20 02:16:16 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T02:16:16.498904Z lvl=info msg="saving field index changes (end)" log_id=0uCNk~jl000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.680ms
Jan 20 02:16:19 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 02:16:19 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring:
```
</details>

<details>
<summary><b>TELEGRAF Logs</b></summary>

```
Jan 20 02:15:18 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 02:15:18 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 02:15:33 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 02:15:33 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 02:15:33 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 02:15:34 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 02:15:46 debian-instance systemd[1]: Starting telegraf.service - Telegraf...
Jan 20 02:15:46 debian-instance telegraf[6267]: 2025-01-20T02:15:46Z I! Loading config: /etc/telegraf/telegraf.conf
Jan 20 02:15:46 debian-instance telegraf[6267]: 2025-01-20T02:15:46Z I! Loading config: /etc/telegraf/telegraf.d/inputs.conf
Jan 20 02:15:46 debian-instance telegraf[6267]: 2025-01-20T02:15:46Z I! Loading config: /etc/telegraf/telegraf.d/output-localhost.conf
Jan 20 02:15:46 debian-instance telegraf[6267]: 2025-01-20T02:15:46Z I! Starting Telegraf 1.33.1 brought to you by InfluxData the makers of InfluxDB
Jan 20 02:15:46 debian-instance telegraf[6267]: 2025-01-20T02:15:46Z I! Available plugins: 236 inputs, 9 aggregators, 33 processors, 26 parsers, 63 outputs, 6 secret-stores
Jan 20 02:15:46 debian-instance telegraf[6267]: 2025-01-20T02:15:46Z I! Loaded inputs: cpu (2x) disk (2x) diskio (2x) interrupts kernel (2x) linux_sysctl_fs mem (2x) net netstat nstat processes (2x) swap (2x) system (2x)
Jan 20 02:15:46 debian-instance telegraf[6267]: 2025-01-20T02:15:46Z I! Loaded aggregators:
Jan 20 02:15:46 debian-instance telegraf[6267]: 2025-01-20T02:15:46Z I! Loaded processors:
Jan 20 02:15:46 debian-instance telegraf[6267]: 2025-01-20T02:15:46Z I! Loaded secretstores:
Jan 20 02:15:46 debian-instance telegraf[6267]: 2025-01-20T02:15:46Z I! Loaded outputs: influxdb_v2
Jan 20 02:15:46 debian-instance telegraf[6267]: 2025-01-20T02:15:46Z I! Tags enabled: host=debian-instance
Jan 20 02:15:46 debian-instance telegraf[6267]: 2025-01-20T02:15:46Z I! [agent] Config: Interval:10s, Quiet:false, Hostname:"debian-instance", Flush Interval:10s
Jan 20 02:15:46 debian-instance telegraf[6267]: 2025-01-20T02:15:46Z W! [agent] The default value of 'skip_processors_after_aggregators' will change to 'true' with Telegraf v1.40.0! If you need the current default behavior, please explicitly set the option to 'false'!
Jan 20 02:15:46 debian-instance telegraf[6267]: 2025-01-20T02:15:46Z W! DeprecationWarning: Value "false" for option "ignore_protocol_stats" of plugin "inputs.net" deprecated since version 1.27.3 and will be removed in 1.36.0: use the 'inputs.nstat' plugin instead for protocol stats
Jan 20 02:15:46 debian-instance systemd[1]: Started telegraf.service - Telegraf.
Jan 20 02:15:47 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 02:15:50 debian-instance telegraf[6267]: 2025-01-20T02:15:50Z W! [inputs.diskio] Unable to gather disk name for "sda14": error reading /dev/.udev/db/block:sda14: stat /dev/.udev/db/block:sda14: no such file or directory
Jan 20 02:15:50 debian-instance telegraf[6267]: 2025-01-20T02:15:50Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Jan 20 02:15:50 debian-instance telegraf[6267]: 2025-01-20T02:15:50Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Jan 20 02:15:50 debian-instance telegraf[6267]: 2025-01-20T02:15:50Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Jan 20 02:15:50 debian-instance telegraf[6267]: 2025-01-20T02:15:50Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Jan 20 02:15:50 debian-instance telegraf[6267]: 2025-01-20T02:15:50Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Jan 20 02:15:50 debian-instance telegraf[6267]: 2025-01-20T02:15:50Z W! [inputs.diskio] Unable to gather disk name for "sda15": error reading /dev/.udev/db/block:sda15: stat /dev/.udev/db/block:sda15: no such file or directory
Jan 20 02:15:50 debian-instance telegraf[6267]: 2025-01-20T02:15:50Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Jan 20 02:15:50 debian-instance telegraf[6267]: 2025-01-20T02:15:50Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Jan 20 02:15:50 debian-instance telegraf[6267]: 2025-01-20T02:15:50Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Jan 20 02:15:50 debian-instance telegraf[6267]: 2025-01-20T02:15:50Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Jan 20 02:15:50 debian-instance telegraf[6267]: 2025-01-20T02:15:50Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Jan 20 02:15:50 debian-instance telegraf[6267]: 2025-01-20T02:15:50Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Jan 20 02:15:50 debian-instance telegraf[6267]: 2025-01-20T02:15:50Z W! [inputs.diskio] Unable to gather disk name for "sda14": error reading /dev/.udev/db/block:sda14: stat /dev/.udev/db/block:sda14: no such file or directory
Jan 20 02:15:50 debian-instance telegraf[6267]: 2025-01-20T02:15:50Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Jan 20 02:15:50 debian-instance telegraf[6267]: 2025-01-20T02:15:50Z W! [inputs.diskio] Unable to gather disk name for "sda15": error reading /dev/.udev/db/block:sda15: stat /dev/.udev/db/block:sda15: no such file or directory
Jan 20 02:15:50 debian-instance telegraf[6267]: 2025-01-20T02:15:50Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Jan 20 02:15:50 debian-instance telegraf[6267]: 2025-01-20T02:15:50Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Jan 20 02:15:50 debian-instance telegraf[6267]: 2025-01-20T02:15:50Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Jan 20 02:15:50 debian-instance telegraf[6267]: 2025-01-20T02:15:50Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Jan 20 02:16:19 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 02:16:19 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
```
</details>

<details>
<summary><b>LOKI Logs</b></summary>

```
Jan 20 02:15:34 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 20 02:15:34 debian-instance loki[5194]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 20 02:15:34 debian-instance loki[5194]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 20 02:15:34 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 20 02:15:34 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 20 02:15:36 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 1.
Jan 20 02:15:36 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 20 02:15:36 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 20 02:15:36 debian-instance loki[5404]: mkdir /var/lib/loki: permission denied
Jan 20 02:15:36 debian-instance loki[5404]: error initialising module: ruler-storage
Jan 20 02:15:36 debian-instance loki[5404]: github.com/grafana/dskit/modules.(*Manager).initModule
Jan 20 02:15:36 debian-instance loki[5404]:         /src/loki/vendor/github.com/grafana/dskit/modules/modules.go:138
Jan 20 02:15:36 debian-instance loki[5404]: github.com/grafana/dskit/modules.(*Manager).InitModuleServices
Jan 20 02:15:36 debian-instance loki[5404]:         /src/loki/vendor/github.com/grafana/dskit/modules/modules.go:108
Jan 20 02:15:36 debian-instance loki[5404]: github.com/grafana/loki/v3/pkg/loki.(*Loki).Run
Jan 20 02:15:36 debian-instance loki[5404]:         /src/loki/pkg/loki/loki.go:492
Jan 20 02:15:36 debian-instance loki[5404]: main.main
Jan 20 02:15:36 debian-instance loki[5404]:         /src/loki/cmd/loki/main.go:129
Jan 20 02:15:36 debian-instance loki[5404]: runtime.main
Jan 20 02:15:36 debian-instance loki[5404]:         /usr/local/go/src/runtime/proc.go:272
Jan 20 02:15:36 debian-instance loki[5404]: runtime.goexit
Jan 20 02:15:36 debian-instance loki[5404]:         /usr/local/go/src/runtime/asm_amd64.s:1700
Jan 20 02:15:36 debian-instance loki[5404]: level=info ts=2025-01-20T02:15:36.209263925Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 20 02:15:36 debian-instance loki[5404]: level=info ts=2025-01-20T02:15:36.20949311Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 20 02:15:36 debian-instance loki[5404]: level=error ts=2025-01-20T02:15:36.209825918Z caller=log.go:216 msg="error running loki" err="mkdir /var/lib/loki: permission denied\nerror initialising module: ruler-storage\ngithub.com/grafana/dskit/modules.(*Manager).initModule\n\t/src/loki/vendor/github.com/grafana/dskit/modules/modules.go:138\ngithub.com/grafana/dskit/modules.(*Manager).InitModuleServices\n\t/src/loki/vendor/github.com/grafana/dskit/modules/modules.go:108\ngithub.com/grafana/loki/v3/pkg/loki.(*Loki).Run\n\t/src/loki/pkg/loki/loki.go:492\nmain.main\n\t/src/loki/cmd/loki/main.go:129\nruntime.main\n\t/usr/local/go/src/runtime/proc.go:272\nruntime.goexit\n\t/usr/local/go/src/runtime/asm_amd64.s:1700"
Jan 20 02:15:36 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 20 02:15:36 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 20 02:15:38 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 2.
Jan 20 02:15:38 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 20 02:15:38 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.455225301Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.455266127Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.457707809Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.461611543Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.182µs distinct_users_len=0 distinct_users=
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.461644404Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.461996718Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.462025762Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.462042253Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.463803874Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.465795618Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.466067924Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.46864432Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.468667884Z caller=module_service.go:82 msg=starting module=server
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.468715871Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.468728394Z caller=module_service.go:82 msg=starting module=memberlist-kv
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.468743742Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.46874947Z caller=module_service.go:82 msg=starting module=ring
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.468756458Z caller=module_service.go:82 msg=starting module=store
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.468804154Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.468804142Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.468833722Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=scheduler
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.468845588Z caller=module_service.go:82 msg=starting module=analytics
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.4688438Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.468884564Z caller=module_service.go:82 msg=starting module=ingester-querier
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.468975122Z caller=module_service.go:82 msg=starting module=ruler
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.468977859Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.468995652Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.468995309Z caller=ruler.go:533 msg="ruler up and running"
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.469033322Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.469064067Z caller=module_service.go:82 msg=starting module=ingester
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.469084956Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.469114009Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.469149282Z caller=module_service.go:82 msg=starting module=distributor
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.469172979Z caller=module_service.go:82 msg=starting module=compactor
Jan 20 02:15:38 debian-instance loki[5708]: level=error ts=2025-01-20T02:15:38.469189757Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.469148624Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=65.201µs errors=false
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.469203526Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.46920735Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.469287411Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=compactor
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.469295557Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.469387858Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.469396063Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.469433713Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.46948097Z caller=ring.go:316 component=distributor msg="ring doesn't exist in KV store yet"
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.469540471Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=debian-instance ring=distributor
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.469618573Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=535.019µs errors=false
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.469630645Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.469637478Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=553.734µs
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.469685377Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.469715934Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.469759324Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.469841066Z caller=wal.go:156 msg=started component=wal
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.469867104Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=7.821118154s
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.62132412Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.621393879Z caller=module_service.go:82 msg=starting module=query-scheduler
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.621472112Z caller=module_service.go:82 msg=starting module=query-frontend
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.621531482Z caller=module_service.go:82 msg=starting module=querier
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.655609889Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Jan 20 02:15:38 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:38.655638342Z caller=loki.go:542 msg="Loki started" startup_time=211.19066ms
Jan 20 02:15:41 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:41.622279084Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Jan 20 02:15:41 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:41.62230112Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Jan 20 02:15:43 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:43.656255656Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Jan 20 02:15:43 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:43.656306731Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Jan 20 02:15:47 debian-instance systemd[1]: Stopping loki.service - Loki service...
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.077780018Z caller=signals.go:62 msg="=== received SIGINT/SIGTERM ===\n*** exiting"
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.07793213Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=compactor
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.078160218Z caller=manager.go:267 msg="stopping user managers"
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.0781719Z caller=manager.go:281 msg="all user managers stopped"
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.078179474Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.07820411Z caller=module_service.go:120 msg="module stopped" module=ruler
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.078257574Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=compactor
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.078293931Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=compactor
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.078304429Z caller=wal.go:144 msg=stopped component=wal
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.078305984Z caller=compactor.go:475 msg="compactor exiting"
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.078318665Z caller=lifecycler.go:594 component=ingester msg="lifecycler loop() exited gracefully" ring=ingester
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.078332481Z caller=lifecycler.go:977 component=ingester msg="changing instance state from" old_state=ACTIVE new_state=LEAVING ring=ingester
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.078368613Z caller=basic_lifecycler.go:240 component=distributor msg="ring lifecycler is shutting down" ring=distributor
Jan 20 02:15:47 debian-instance loki[5708]: level=error ts=2025-01-20T02:15:47.078415857Z caller=compactor.go:534 msg="failed to run compaction" err="context canceled"
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.078436819Z caller=basic_lifecycler.go:405 component=distributor msg="unregistering instance from ring" ring=distributor
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.078441425Z caller=compactor.go:592 msg="compactor started"
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.078458547Z caller=lifecycler.go:1056 component=ingester msg="transfers are disabled"
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.078467466Z caller=basic_lifecycler.go:280 component=distributor msg="instance removed from the ring" ring=distributor
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.078464919Z caller=lifecycler.go:1073 component=ingester msg="lifecycler entering final sleep before shutdown" final_sleep=0s
Jan 20 02:15:47 debian-instance loki[5708]: level=error ts=2025-01-20T02:15:47.078455316Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.07850873Z caller=lifecycler.go:646 component=ingester msg="instance removed from the KV store" ring=ingester
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.07851935Z caller=module_service.go:120 msg="module stopped" module=compactor
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.078540782Z caller=module_service.go:120 msg="module stopped" module=distributor
Jan 20 02:15:47 debian-instance loki[5708]: level=error ts=2025-01-20T02:15:47.078493236Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 20 02:15:47 debian-instance loki[5708]: level=error ts=2025-01-20T02:15:47.078558107Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 20 02:15:47 debian-instance loki[5708]: level=error ts=2025-01-20T02:15:47.078558074Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.078644344Z caller=module_service.go:120 msg="module stopped" module=ingester
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.078993512Z caller=module_service.go:120 msg="module stopped" module=querier
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.079031638Z caller=module_service.go:120 msg="module stopped" module=ingester-querier
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.079231243Z caller=table_manager.go:77 index-store=tsdb-2024-05-30 msg="stopping table manager"
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.079241292Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.07925115Z caller=module_service.go:120 msg="module stopped" module=store
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.579138918Z caller=module_service.go:120 msg="module stopped" module=query-frontend
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.579241706Z caller=module_service.go:120 msg="module stopped" module=query-frontend-tripperware
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.579302962Z caller=module_service.go:120 msg="module stopped" module=query-scheduler
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.579341454Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=scheduler
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.579426186Z caller=module_service.go:120 msg="module stopped" module=cache-generation-loader
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.579478999Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=scheduler
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.579565354Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=scheduler
Jan 20 02:15:47 debian-instance loki[5708]: level=info ts=2025-01-20T02:15:47.579578008Z caller=module_service.go:120 msg="module stopped" module=query-scheduler-ring
Jan 20 02:16:18 debian-instance loki[5708]: level=info ts=2025-01-20T02:16:18.473606033Z caller=module_service.go:120 msg="module stopped" module=analytics
Jan 20 02:16:18 debian-instance loki[5708]: level=info ts=2025-01-20T02:16:18.491815277Z caller=module_service.go:120 msg="module stopped" module=ring
Jan 20 02:16:18 debian-instance loki[5708]: level=info ts=2025-01-20T02:16:18.49188147Z caller=module_service.go:120 msg="module stopped" module=memberlist-kv
Jan 20 02:16:18 debian-instance loki[5708]: level=info ts=2025-01-20T02:16:18.492360962Z caller=modules.go:1917 msg="server stopped"
Jan 20 02:16:18 debian-instance loki[5708]: level=info ts=2025-01-20T02:16:18.492374678Z caller=module_service.go:120 msg="module stopped" module=server
Jan 20 02:16:18 debian-instance loki[5708]: level=info ts=2025-01-20T02:16:18.492384677Z caller=loki.go:542 msg="Loki stopped" running_time=40.047937325s
Jan 20 02:16:18 debian-instance systemd[1]: loki.service: Deactivated successfully.
Jan 20 02:16:18 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 20 02:16:18 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.552796582Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.552830445Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.554759424Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.557959893Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.452µs distinct_users_len=0 distinct_users=
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.557994498Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.558258838Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.558328578Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.55837277Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.558482869Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.559447795Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.561917829Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.56696805Z caller=module_service.go:82 msg=starting module=server
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.567081826Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.567097579Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.567105946Z caller=module_service.go:82 msg=starting module=memberlist-kv
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.567118239Z caller=module_service.go:82 msg=starting module=store
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.567122906Z caller=module_service.go:82 msg=starting module=ring
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.567126224Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.567186313Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.567245573Z caller=module_service.go:82 msg=starting module=ingester-querier
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.567256033Z caller=module_service.go:82 msg=starting module=analytics
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.567252343Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=scheduler
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.56726176Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.567421897Z caller=module_service.go:82 msg=starting module=ingester
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.56743967Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.567497928Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.567548653Z caller=module_service.go:82 msg=starting module=distributor
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.567566238Z caller=module_service.go:82 msg=starting module=compactor
Jan 20 02:16:18 debian-instance loki[6346]: level=error ts=2025-01-20T02:16:18.567581273Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.567600582Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.567630124Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=debian-instance ring=distributor
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.567628619Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.567644037Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.567660423Z caller=module_service.go:82 msg=starting module=ruler
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.567673036Z caller=ruler.go:533 msg="ruler up and running"
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.567681016Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.567714769Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=compactor
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.56772117Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.567735111Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=297.214µs errors=false
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.567751762Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.567789217Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.567804545Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.56784512Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.567987029Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=547.809µs errors=false
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.568006495Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.56801453Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=576.152µs
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.568079135Z caller=wal.go:156 msg=started component=wal
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.568253403Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.568281656Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.568291111Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=6.258588881s
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.568324906Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.686063327Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.763980759Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.76405552Z caller=module_service.go:82 msg=starting module=query-scheduler
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.764162939Z caller=module_service.go:82 msg=starting module=query-frontend
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.764179347Z caller=module_service.go:82 msg=starting module=querier
Jan 20 02:16:18 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:18.764244721Z caller=loki.go:542 msg="Loki started" startup_time=228.107379ms
Jan 20 02:16:21 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:21.76424626Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Jan 20 02:16:21 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:21.764287291Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Jan 20 02:16:23 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:23.68695355Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Jan 20 02:16:23 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:23.686998513Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Jan 20 02:16:28 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:28.76451724Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Jan 20 02:16:48 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:48.568450158Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Jan 20 02:16:48 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:48.56846731Z caller=recalculate_owned_streams.go:63 msg="detected ring changes, re-evaluating streams ownership"
Jan 20 02:16:48 debian-instance loki[6346]: level=info ts=2025-01-20T02:16:48.568476206Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Jan 20 02:17:02 debian-instance loki[6346]: level=info ts=2025-01-20T02:17:02.316426727Z caller=roundtrip.go:359 org_id=fake traceID=12f99f8c365fdf4b msg="executing query" type=range query="{job=\"loki.source.journal.read\"}" start=2025-01-20T02:12:02.315425484Z end=2025-01-20T02:17:02.315425484Z start_delta=5m0.000998388s end_delta=998.518µs length=5m0s step=1000 query_hash=1494052604
Jan 20 02:17:02 debian-instance loki[6346]: level=info ts=2025-01-20T02:17:02.317150942Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=false table=index_20108 wait_for_lock=6.883µs
Jan 20 02:17:02 debian-instance loki[6346]: level=info ts=2025-01-20T02:17:02.31717127Z caller=table_manager.go:204 index-store=tsdb-2024-05-30 msg="downloading all files for table" table=index_20108
Jan 20 02:17:02 debian-instance loki[6346]: ts=2025-01-20T02:17:02.317382021Z caller=spanlogger.go:111 table-name=index_20108 user=fake caller=log.go:168 level=info msg="init index set" duration=83.656µs success=true
Jan 20 02:17:02 debian-instance loki[6346]: ts=2025-01-20T02:17:02.317394975Z caller=spanlogger.go:111 table-name=index_20108 user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=83.656µs
Jan 20 02:17:02 debian-instance loki[6346]: ts=2025-01-20T02:17:02.31751094Z caller=spanlogger.go:111 table-name=index_20108 user-id=fake user=fake caller=log.go:168 level=info msg="init index set" duration=45.584µs success=true
Jan 20 02:17:02 debian-instance loki[6346]: ts=2025-01-20T02:17:02.317519416Z caller=spanlogger.go:111 table-name=index_20108 user-id=fake user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=45.584µs
Jan 20 02:17:02 debian-instance loki[6346]: level=info ts=2025-01-20T02:17:02.317762728Z caller=metrics.go:409 org_id=fake traceID=12f99f8c365fdf4b latency=fast query_type=stats start=2025-01-20T02:11:32Z end=2025-01-20T02:17:02Z start_delta=5m30.317760964s end_delta=317.761175ms length=5m30s duration=706.509µs status=200 query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 total_entries=1
Jan 20 02:17:02 debian-instance loki[6346]: level=info ts=2025-01-20T02:17:02.318904502Z caller=engine.go:263 component=querier org_id=fake traceID=12f99f8c365fdf4b msg="executing query" query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 type=range length=5m0s step=1s
Jan 20 02:17:02 debian-instance loki[6346]: level=info ts=2025-01-20T02:17:02.320820229Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20108 wait_for_lock=671ns
Jan 20 02:17:02 debian-instance loki[6346]: level=info ts=2025-01-20T02:17:02.321069447Z caller=metrics.go:237 component=querier org_id=fake traceID=12f99f8c365fdf4b latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.005635116s end_delta=5.635246ms step=1s duration=2.129839ms status=200 limit=2 returned_lines=2 throughput=58MB total_bytes=123kB total_bytes_structured_metadata=9.1kB lines_per_second=531495 total_lines=1132 post_filter_lines=1132 total_entries=2 store_chunks_download_time=0s queue_time=22.221µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=104.62µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=123kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1132 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 20 02:17:02 debian-instance loki[6346]: level=info ts=2025-01-20T02:17:02.32210023Z caller=metrics.go:237 component=frontend org_id=fake traceID=12f99f8c365fdf4b latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.006666862s end_delta=6.666982ms step=1s duration=5.557016ms status=200 limit=2 returned_lines=0 throughput=22MB total_bytes=123kB total_bytes_structured_metadata=9.1kB lines_per_second=203706 total_lines=1132 post_filter_lines=1132 total_entries=2 store_chunks_download_time=0s queue_time=22µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=104.62µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=123kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1132 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 20 02:17:03 debian-instance loki[6346]: level=info ts=2025-01-20T02:17:03.082309724Z caller=roundtrip.go:359 org_id=fake traceID=39858e4461aa8547 msg="executing query" type=range query="{job=~\"loki.*|systemd-journal|alloy.*\"}" start=2025-01-20T02:12:02Z end=2025-01-20T02:17:03.081306626Z start_delta=5m1.082308021s end_delta=1.001515ms length=5m1.081306626s step=1000 query_hash=678938088
Jan 20 02:17:03 debian-instance loki[6346]: level=info ts=2025-01-20T02:17:03.08302057Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20108 wait_for_lock=1.563µs
Jan 20 02:17:03 debian-instance loki[6346]: level=info ts=2025-01-20T02:17:03.083334023Z caller=metrics.go:409 org_id=fake traceID=39858e4461aa8547 latency=fast query_type=stats start=2025-01-20T02:11:32Z end=2025-01-20T02:17:03Z start_delta=5m31.083330175s end_delta=83.330336ms length=5m31s duration=450.827µs status=200 query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 total_entries=1
Jan 20 02:17:03 debian-instance loki[6346]: level=info ts=2025-01-20T02:17:03.084114955Z caller=engine.go:263 component=querier org_id=fake traceID=39858e4461aa8547 msg="executing query" query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 type=range length=5m1.081306626s step=1s
Jan 20 02:17:03 debian-instance loki[6346]: level=info ts=2025-01-20T02:17:03.085736927Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20108 wait_for_lock=922ns
Jan 20 02:17:03 debian-instance loki[6346]: level=info ts=2025-01-20T02:17:03.08603221Z caller=metrics.go:237 component=querier org_id=fake traceID=39858e4461aa8547 latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m1.081306626s start_delta=5m1.086014397s end_delta=4.707931ms step=1s duration=1.857113ms status=200 limit=10 returned_lines=10 throughput=70MB total_bytes=130kB total_bytes_structured_metadata=9.2kB lines_per_second=617625 total_lines=1147 post_filter_lines=1147 total_entries=10 store_chunks_download_time=0s queue_time=29.505µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=104.579µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=130kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1147 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 20 02:17:03 debian-instance loki[6346]: level=info ts=2025-01-20T02:17:03.086604668Z caller=metrics.go:237 component=frontend org_id=fake traceID=39858e4461aa8547 latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m1.081306626s start_delta=5m1.086596362s end_delta=5.289866ms step=1s duration=4.146388ms status=200 limit=10 returned_lines=0 throughput=31MB total_bytes=130kB total_bytes_structured_metadata=9.2kB lines_per_second=276626 total_lines=1147 post_filter_lines=1147 total_entries=10 store_chunks_download_time=0s queue_time=30µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=104.579µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=130kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1147 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
```
</details>

<details>
<summary><b>ALLOY Logs</b></summary>

```
Jan 20 02:16:19 debian-instance systemd[1]: Started alloy.service - Vendor-agnostic OpenTelemetry Collector distribution with programmable pipelines.
Jan 20 02:16:19 debian-instance alloy[6434]: ts=2025-01-20T02:16:19.318832878Z level=info "boringcrypto enabled"=false
Jan 20 02:16:19 debian-instance alloy[6434]: ts=2025-01-20T02:16:19.31778298Z level=info source=/go/pkg/mod/github.com/!kim!machine!gun/automemlimit@v0.6.0/memlimit/memlimit.go:170 msg="memory is not limited, skipping: %v" package=github.com/KimMachineGun/automemlimit/memlimit !BADKEY="memory is not limited"
Jan 20 02:16:19 debian-instance alloy[6434]: ts=2025-01-20T02:16:19.318896436Z level=info msg="no peer discovery configured: both join and discover peers are empty" service=cluster
Jan 20 02:16:19 debian-instance alloy[6434]: ts=2025-01-20T02:16:19.318902508Z level=info msg="starting complete graph evaluation" controller_path=/ controller_id="" trace_id=57485c281b5a691937fd6632d601ce28
Jan 20 02:16:19 debian-instance alloy[6434]: ts=2025-01-20T02:16:19.318910963Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=57485c281b5a691937fd6632d601ce28 node_id=remotecfg duration=36.848µs
Jan 20 02:16:19 debian-instance alloy[6434]: ts=2025-01-20T02:16:19.318917265Z level=info msg="applying non-TLS config to HTTP server" service=http
Jan 20 02:16:19 debian-instance alloy[6434]: ts=2025-01-20T02:16:19.318921563Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=57485c281b5a691937fd6632d601ce28 node_id=http duration=5.08µs
Jan 20 02:16:19 debian-instance alloy[6434]: ts=2025-01-20T02:16:19.318928897Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=57485c281b5a691937fd6632d601ce28 node_id=cluster duration=420ns
Jan 20 02:16:19 debian-instance alloy[6434]: ts=2025-01-20T02:16:19.318934557Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=57485c281b5a691937fd6632d601ce28 node_id=loki.relabel.journal duration=197.497µs
Jan 20 02:16:19 debian-instance alloy[6434]: ts=2025-01-20T02:16:19.31894156Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=57485c281b5a691937fd6632d601ce28 node_id=logging duration=122.217µs
Jan 20 02:16:19 debian-instance alloy[6434]: ts=2025-01-20T02:16:19.318957219Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=57485c281b5a691937fd6632d601ce28 node_id=labelstore duration=4.89µs
Jan 20 02:16:19 debian-instance alloy[6434]: ts=2025-01-20T02:16:19.319379212Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=57485c281b5a691937fd6632d601ce28 node_id=loki.write.localhost duration=414.209µs
Jan 20 02:16:19 debian-instance alloy[6434]: ts=2025-01-20T02:16:19.320790531Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=57485c281b5a691937fd6632d601ce28 node_id=loki.source.journal.read duration=1.394087ms
Jan 20 02:16:19 debian-instance alloy[6434]: ts=2025-01-20T02:16:19.320826989Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=57485c281b5a691937fd6632d601ce28 node_id=tracing duration=8.987µs
Jan 20 02:16:19 debian-instance alloy[6434]: ts=2025-01-20T02:16:19.320840163Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=57485c281b5a691937fd6632d601ce28 node_id=otel duration=3.076µs
Jan 20 02:16:19 debian-instance alloy[6434]: ts=2025-01-20T02:16:19.320858187Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=57485c281b5a691937fd6632d601ce28 node_id=livedebugging duration=10.319µs
Jan 20 02:16:19 debian-instance alloy[6434]: ts=2025-01-20T02:16:19.320877773Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=57485c281b5a691937fd6632d601ce28 node_id=ui duration=5.62µs
Jan 20 02:16:19 debian-instance alloy[6434]: ts=2025-01-20T02:16:19.320890757Z level=info msg="finished complete graph evaluation" controller_path=/ controller_id="" trace_id=57485c281b5a691937fd6632d601ce28 duration=2.383032ms
Jan 20 02:16:19 debian-instance alloy[6434]: ts=2025-01-20T02:16:19.321025605Z level=info msg="scheduling loaded components and services"
Jan 20 02:16:19 debian-instance alloy[6434]: ts=2025-01-20T02:16:19.321283558Z level=info msg="starting cluster node" service=cluster peers_count=0 peers="" advertise_addr=127.0.0.1:12345
Jan 20 02:16:19 debian-instance alloy[6434]: ts=2025-01-20T02:16:19.321501132Z level=info msg="peers changed" service=cluster peers_count=1 peers=debian-instance
Jan 20 02:16:19 debian-instance alloy[6434]: ts=2025-01-20T02:16:19.321512678Z level=info msg="now listening for http traffic" service=http addr=0.0.0.0:12345
```
</details>


## Process Information

<details>
<summary><b>INFLUXD Processes</b></summary>

```
COMMAND  PID     USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
influxd 6181 influxdb  cwd       DIR               0,57      4096 227654 /
influxd 6181 influxdb  rtd       DIR               0,57      4096 227654 /
influxd 6181 influxdb  txt       REG               0,57 121321064 206275 /usr/bin/influxd
influxd 6181 influxdb  mem       REG               0,57   4194304 658624 /var/lib/influxdb/engine/data/37349bd0c9b5dc31/_series/07/0000
influxd 6181 influxdb  mem       REG               0,57   4194304 658623 /var/lib/influxdb/engine/data/37349bd0c9b5dc31/_series/06/0000
influxd 6181 influxdb  mem       REG               0,57   4194304 658622 /var/lib/influxdb/engine/data/37349bd0c9b5dc31/_series/05/0000
influxd 6181 influxdb  mem       REG               0,57   4194304 658621 /var/lib/influxdb/engine/data/37349bd0c9b5dc31/_series/04/0000
influxd 6181 influxdb  mem       REG               0,57   4194304 658620 /var/lib/influxdb/engine/data/37349bd0c9b5dc31/_series/03/0000
influxd 6181 influxdb  mem       REG               0,57   4194304 658613 /var/lib/influxdb/engine/data/37349bd0c9b5dc31/_series/02/0000
influxd 6181 influxdb  mem       REG               0,57   4194304 658612 /var/lib/influxdb/engine/data/37349bd0c9b5dc31/_series/01/0000
influxd 6181 influxdb  mem       REG               0,57   4194304 658605 /var/lib/influxdb/engine/data/37349bd0c9b5dc31/_series/00/0000
influxd 6181 influxdb  mem-W     REG               0,57    131072 658535 /var/lib/influxdb/influxd.bolt
influxd 6181 influxdb    0r      CHR                1,3       0t0     56 /dev/null
influxd 6181 influxdb    1u     unix 0xffff996eb6e20000       0t0  90084 type=STREAM (CONNECTED)
influxd 6181 influxdb    2u     unix 0xffff996eb6e20000       0t0  90084 type=STREAM (CONNECTED)
influxd 6181 influxdb    3uW     REG               0,57    131072 658535 /var/lib/influxdb/influxd.bolt
influxd 6181 influxdb    4u  a_inode               0,14         0  14426 [eventpoll:5,8,9]
influxd 6181 influxdb    5r     FIFO               0,13       0t0  92482 pipe
influxd 6181 influxdb    6w     FIFO               0,13       0t0  92482 pipe
influxd 6181 influxdb    7u      REG               0,57    122880 658547 /var/lib/influxdb/influxd.sqlite
influxd 6181 influxdb    8u     IPv6              90746       0t0    TCP *:8086 (LISTEN)
influxd 6181 influxdb    9u     IPv6              93705       0t0    TCP localhost:8086->localhost:39548 (ESTABLISHED)
influxd 6181 influxdb   10w      REG               0,57   4194304 658605 /var/lib/influxdb/engine/data/37349bd0c9b5dc31/_series/00/0000
influxd 6181 influxdb   11w      REG               0,57   4194304 658612 /var/lib/influxdb/engine/data/37349bd0c9b5dc31/_series/01/0000
influxd 6181 influxdb   12w      REG               0,57   4194304 658613 /var/lib/influxdb/engine/data/37349bd0c9b5dc31/_series/02/0000
influxd 6181 influxdb   13w      REG               0,57   4194304 658620 /var/lib/influxdb/engine/data/37349bd0c9b5dc31/_series/03/0000
influxd 6181 influxdb   14w      REG               0,57   4194304 658621 /var/lib/influxdb/engine/data/37349bd0c9b5dc31/_series/04/0000
influxd 6181 influxdb   15w      REG               0,57   4194304 658622 /var/lib/influxdb/engine/data/37349bd0c9b5dc31/_series/05/0000
influxd 6181 influxdb   16w      REG               0,57   4194304 658623 /var/lib/influxdb/engine/data/37349bd0c9b5dc31/_series/06/0000
influxd 6181 influxdb   17w      REG               0,57   4194304 658624 /var/lib/influxdb/engine/data/37349bd0c9b5dc31/_series/07/0000
influxd 6181 influxdb   18w      REG               0,57        45 658625 /var/lib/influxdb/engine/data/37349bd0c9b5dc31/autogen/1/index/3/L0-00000001.tsl
influxd 6181 influxdb   19w      REG               0,57       117 658626 /var/lib/influxdb/engine/data/37349bd0c9b5dc31/autogen/1/index/1/L0-00000001.tsl
influxd 6181 influxdb   20w      REG               0,57        90 658627 /var/lib/influxdb/engine/data/37349bd0c9b5dc31/autogen/1/index/0/L0-00000001.tsl
influxd 6181 influxdb   21w      REG               0,57        36 658628 /var/lib/influxdb/engine/data/37349bd0c9b5dc31/autogen/1/index/2/L0-00000001.tsl
influxd 6181 influxdb   22w      REG               0,57        90 658633 /var/lib/influxdb/engine/data/37349bd0c9b5dc31/autogen/1/index/4/L0-00000001.tsl
influxd 6181 influxdb   23w      REG               0,57       126 658634 /var/lib/influxdb/engine/data/37349bd0c9b5dc31/autogen/1/index/5/L0-00000001.tsl
influxd 6181 influxdb   24u      REG               0,57     75286 658642 /var/lib/influxdb/engine/wal/37349bd0c9b5dc31/autogen/1/_00001.wal
influxd 6181 influxdb   25w      REG               0,57        90 658637 /var/lib/influxdb/engine/data/37349bd0c9b5dc31/autogen/1/index/6/L0-00000001.tsl
influxd 6181 influxdb   28w      REG               0,57        45 658639 /var/lib/influxdb/engine/data/37349bd0c9b5dc31/autogen/1/index/7/L0-00000001.tsl
```
</details>

<details>
<summary><b>TELEGRAF Processes</b></summary>

```
COMMAND   PID     USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
telegraf 6267 telegraf  cwd       DIR               0,57      4096 227654 /
telegraf 6267 telegraf  rtd       DIR               0,57      4096 227654 /
telegraf 6267 telegraf  txt       REG               0,57 277479576 205954 /usr/bin/telegraf
telegraf 6267 telegraf    0r      CHR                1,3       0t0     56 /dev/null
telegraf 6267 telegraf    1u     unix 0xffff996ed0dd2ec0       0t0  90919 type=STREAM (CONNECTED)
telegraf 6267 telegraf    2u     unix 0xffff996ed0dd2ec0       0t0  90919 type=STREAM (CONNECTED)
telegraf 6267 telegraf    3u     unix 0xffff996eb6e23300       0t0  93304 type=DGRAM (CONNECTED)
telegraf 6267 telegraf    4u  a_inode               0,14         0  14426 [eventpoll:3,5,15]
telegraf 6267 telegraf    5u  a_inode               0,14         0  14426 [eventfd:32]
telegraf 6267 telegraf    6u  a_inode               0,14         0  14426 [pidfd:1]
telegraf 6267 telegraf    7u  a_inode               0,14         0  14426 [pidfd:28]
telegraf 6267 telegraf    8u  a_inode               0,14         0  14426 [pidfd]
telegraf 6267 telegraf    9u  a_inode               0,14         0  14426 [pidfd:6181]
telegraf 6267 telegraf   10u  a_inode               0,14         0  14426 [pidfd]
telegraf 6267 telegraf   11u  a_inode               0,14         0  14426 [pidfd]
telegraf 6267 telegraf   12u  a_inode               0,14         0  14426 [pidfd]
telegraf 6267 telegraf   13u  a_inode               0,14         0  14426 [pidfd]
telegraf 6267 telegraf   14u  a_inode               0,14         0  14426 [pidfd:6267]
telegraf 6267 telegraf   15u     IPv4              92962       0t0    TCP localhost:39548->localhost:8086 (ESTABLISHED)
```
</details>

<details>
<summary><b>LOKI Processes</b></summary>

```
COMMAND  PID USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
loki    6346 loki  cwd       DIR               0,57      4096 227654 /
loki    6346 loki  rtd       DIR               0,57      4096 227654 /
loki    6346 loki  txt       REG               0,57 102408344 206233 /usr/bin/loki
loki    6346 loki    0r      CHR                1,3       0t0     56 /dev/null
loki    6346 loki    1u     unix 0xffff996ec5026e80       0t0  91777 type=STREAM (CONNECTED)
loki    6346 loki    2u     unix 0xffff996ec5026e80       0t0  91777 type=STREAM (CONNECTED)
loki    6346 loki    3u     unix 0xffff996ec5021100       0t0  91782 @00017 type=DGRAM (UNCONNECTED)
loki    6346 loki    4u  a_inode               0,14         0  14426 [eventpoll:3,5,6,7,8,9,12,13,14,15,16,17,18,19,20,21,22,25,26,27,28]
loki    6346 loki    5u  a_inode               0,14         0  14426 [eventfd:31]
loki    6346 loki    6u     IPv4              91801       0t0    UDP localhost:54073->localhost:6831 
loki    6346 loki    7u     unix 0xffff996ec5023300       0t0  91784 type=DGRAM (CONNECTED)
loki    6346 loki    8u     IPv6              91809       0t0    TCP *:3100 (LISTEN)
loki    6346 loki    9u     IPv6              91810       0t0    TCP *:9095 (LISTEN)
loki    6346 loki   10w      REG                8,1         0 658643 /tmp/loki/tsdb-shipper-active/wal/filesystem_2024-05-30/1737339378/00000000
loki    6346 loki   11w      REG                8,1    162648 658644 /tmp/loki/wal/00000001
loki    6346 loki   12u     IPv4              91956       0t0    TCP localhost:39962->localhost:9095 (ESTABLISHED)
loki    6346 loki   13u     IPv6              94458       0t0    TCP localhost:9095->localhost:39962 (ESTABLISHED)
loki    6346 loki   14u     IPv4              95283       0t0    TCP localhost:39964->localhost:9095 (ESTABLISHED)
loki    6346 loki   15u     IPv6              91957       0t0    TCP localhost:9095->localhost:39964 (ESTABLISHED)
loki    6346 loki   16u     IPv6              95433       0t0    TCP localhost:3100->localhost:59114 (ESTABLISHED)
loki    6346 loki   17u     IPv4              96276       0t0    TCP localhost:39980->localhost:9095 (ESTABLISHED)
loki    6346 loki   18u     IPv6              94208       0t0    TCP localhost:9095->localhost:39980 (ESTABLISHED)
loki    6346 loki   19u     IPv4              96602       0t0    TCP localhost:39994->localhost:9095 (ESTABLISHED)
loki    6346 loki   20u     IPv6              97463       0t0    TCP localhost:9095->localhost:39994 (ESTABLISHED)
loki    6346 loki   21u     IPv4              95045       0t0    TCP localhost:37274->localhost:9095 (ESTABLISHED)
loki    6346 loki   22u     IPv6              95046       0t0    TCP localhost:9095->localhost:37274 (ESTABLISHED)
loki    6346 loki   23u  a_inode               0,14         0  14426 [pidfd:6346]
loki    6346 loki   25u     IPv4             125886       0t0    TCP debian-instance:39082->debian-instance:9095 (ESTABLISHED)
loki    6346 loki   26u     IPv6             128195       0t0    TCP debian-instance:9095->debian-instance:39082 (ESTABLISHED)
loki    6346 loki   27u     IPv4             125887       0t0    TCP localhost:53406->localhost:9095 (ESTABLISHED)
loki    6346 loki   28u     IPv6             128197       0t0    TCP localhost:9095->localhost:53406 (ESTABLISHED)
```
</details>

<details>
<summary><b>ALLOY Processes</b></summary>

```
COMMAND  PID  USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
alloy   6434 alloy  cwd       DIR               0,57      4096 678754 /var/lib/alloy
alloy   6434 alloy  rtd       DIR               0,57      4096 227654 /
alloy   6434 alloy  txt       REG               0,57 303806752 205983 /usr/bin/alloy
alloy   6434 alloy  mem       REG               0,57   8388608 205923 /var/log/journal/a14692cc648f4924a797ab98a26a3656/system.journal
alloy   6434 alloy  mem       REG               0,57    157768 543277 /usr/lib/x86_64-linux-gnu/libgpg-error.so.0.33.1
alloy   6434 alloy  mem       REG               0,57    149952 543283 /usr/lib/x86_64-linux-gnu/liblz4.so.1.9.4
alloy   6434 alloy  mem       REG               0,57    763816 543348 /usr/lib/x86_64-linux-gnu/libzstd.so.1.5.4
alloy   6434 alloy  mem       REG               0,57    190456 543285 /usr/lib/x86_64-linux-gnu/liblzma.so.5.4.1
alloy   6434 alloy  mem       REG               0,57   1332480 543271 /usr/lib/x86_64-linux-gnu/libgcrypt.so.20.4.1
alloy   6434 alloy  mem       REG               0,57     47288 543252 /usr/lib/x86_64-linux-gnu/libcap.so.2.66
alloy   6434 alloy  mem       REG               0,57    844736 543328 /usr/lib/x86_64-linux-gnu/libsystemd.so.0.35.0
alloy   6434 alloy  mem       REG               0,57   1922136 543247 /usr/lib/x86_64-linux-gnu/libc.so.6
alloy   6434 alloy  mem       REG               0,57     14480 543260 /usr/lib/x86_64-linux-gnu/libdl.so.2
alloy   6434 alloy  mem       REG               0,57     14480 543313 /usr/lib/x86_64-linux-gnu/libpthread.so.0
alloy   6434 alloy  mem       REG               0,57    210904 543229 /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2
alloy   6434 alloy    0r      CHR                1,3       0t0     56 /dev/null
alloy   6434 alloy    1u     unix 0xffff996ed0dd0880       0t0  94442 type=STREAM (CONNECTED)
alloy   6434 alloy    2u     unix 0xffff996ed0dd0880       0t0  94442 type=STREAM (CONNECTED)
alloy   6434 alloy    3u     IPv6              93996       0t0    TCP *:12345 (LISTEN)
alloy   6434 alloy    4u  a_inode               0,14         0  14426 [eventpoll:3,5,9]
alloy   6434 alloy    5r     FIFO               0,13       0t0  93980 pipe
alloy   6434 alloy    6w     FIFO               0,13       0t0  93980 pipe
alloy   6434 alloy    7r  a_inode               0,14         0  14426 inotify
alloy   6434 alloy    8r      REG               0,57   8388608 205923 /var/log/journal/a14692cc648f4924a797ab98a26a3656/system.journal
alloy   6434 alloy    9u     IPv4              94207       0t0    TCP localhost:59114->localhost:3100 (ESTABLISHED)
```
</details>

