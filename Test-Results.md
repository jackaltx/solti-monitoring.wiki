# Test Results: 2025-01-20T01:25:30Z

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
Jan 20 01:23:29 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 01:23:31 debian-instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 20 01:23:31 debian-instance influxd-systemd-start.sh[2262]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 01:23:31 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-20T01:23:31.668601Z lvl=info msg="Welcome to InfluxDB" log_id=0uCKlhq0000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Jan 20 01:23:31 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-20T01:23:31.674729Z lvl=info msg="Resources opened" log_id=0uCKlhq0000 service=bolt path=/var/lib/influxdb/influxd.bolt
Jan 20 01:23:31 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-20T01:23:31.674800Z lvl=info msg="Resources opened" log_id=0uCKlhq0000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Jan 20 01:23:31 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-20T01:23:31.675275Z lvl=info msg="Bringing up metadata migrations" log_id=0uCKlhq0000 service="KV migrations" migration_count=20
Jan 20 01:23:31 debian-instance influxd-systemd-start.sh[2276]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 01:23:31 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-20T01:23:31.718036Z lvl=info msg="Bringing up metadata migrations" log_id=0uCKlhq0000 service="SQL migrations" migration_count=8
Jan 20 01:23:31 debian-instance influxd-systemd-start.sh[2286]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 01:23:31 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-20T01:23:31.747309Z lvl=info msg="Using data dir" log_id=0uCKlhq0000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Jan 20 01:23:31 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-20T01:23:31.747467Z lvl=info msg="Compaction settings" log_id=0uCKlhq0000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Jan 20 01:23:31 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-20T01:23:31.747485Z lvl=info msg="Open store (start)" log_id=0uCKlhq0000 service=storage-engine service=store op_name=tsdb_open op_event=start
Jan 20 01:23:31 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-20T01:23:31.747530Z lvl=info msg="Open store (end)" log_id=0uCKlhq0000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.046ms
Jan 20 01:23:31 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-20T01:23:31.747561Z lvl=info msg="Starting retention policy enforcement service" log_id=0uCKlhq0000 service=retention check_interval=30m
Jan 20 01:23:31 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-20T01:23:31.747571Z lvl=info msg="Starting precreation service" log_id=0uCKlhq0000 service=shard-precreation check_interval=10m advance_period=30m
Jan 20 01:23:31 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-20T01:23:31.748261Z lvl=info msg="Starting query controller" log_id=0uCKlhq0000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Jan 20 01:23:31 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-20T01:23:31.749882Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0uCKlhq0000 max_select_point=0 max_select_series=0 max_select_buckets=0
Jan 20 01:23:31 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-20T01:23:31.753176Z lvl=info msg=Listening log_id=0uCKlhq0000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Jan 20 01:23:31 debian-instance influxd-systemd-start.sh[2260]: InfluxDB API at http://0.0.0.0:8086/ready unavailable after 1 attempts...
Jan 20 01:23:32 debian-instance influxd-systemd-start.sh[2260]: InfluxDB started
Jan 20 01:23:32 debian-instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 20 01:23:54 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 01:23:54 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 01:24:09 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 01:24:09 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 01:24:09 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 01:24:09 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 01:24:23 debian-instance systemd[1]: Stopping influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 20 01:24:23 debian-instance systemd[1]: influxdb.service: Deactivated successfully.
Jan 20 01:24:23 debian-instance systemd[1]: Stopped influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 20 01:24:23 debian-instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 20 01:24:23 debian-instance influxd-systemd-start.sh[6182]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 01:24:23 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T01:24:23.684296Z lvl=info msg="Welcome to InfluxDB" log_id=0uCKot10000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Jan 20 01:24:23 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T01:24:23.685420Z lvl=info msg="Resources opened" log_id=0uCKot10000 service=bolt path=/var/lib/influxdb/influxd.bolt
Jan 20 01:24:23 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T01:24:23.685480Z lvl=info msg="Resources opened" log_id=0uCKot10000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Jan 20 01:24:23 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T01:24:23.688707Z lvl=info msg="Checking InfluxDB metadata for prior version." log_id=0uCKot10000 bolt_path=/var/lib/influxdb/influxd.bolt
Jan 20 01:24:23 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T01:24:23.688844Z lvl=info msg="Using data dir" log_id=0uCKot10000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Jan 20 01:24:23 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T01:24:23.688892Z lvl=info msg="Compaction settings" log_id=0uCKot10000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Jan 20 01:24:23 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T01:24:23.688902Z lvl=info msg="Open store (start)" log_id=0uCKot10000 service=storage-engine service=store op_name=tsdb_open op_event=start
Jan 20 01:24:23 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T01:24:23.688969Z lvl=info msg="Open store (end)" log_id=0uCKot10000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.069ms
Jan 20 01:24:23 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T01:24:23.689000Z lvl=info msg="Starting retention policy enforcement service" log_id=0uCKot10000 service=retention check_interval=30m
Jan 20 01:24:23 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T01:24:23.689014Z lvl=info msg="Starting precreation service" log_id=0uCKot10000 service=shard-precreation check_interval=10m advance_period=30m
Jan 20 01:24:23 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T01:24:23.689686Z lvl=info msg="Starting query controller" log_id=0uCKot10000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Jan 20 01:24:23 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T01:24:23.691217Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0uCKot10000 max_select_point=0 max_select_series=0 max_select_buckets=0
Jan 20 01:24:23 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T01:24:23.696716Z lvl=info msg=Listening log_id=0uCKot10000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Jan 20 01:24:23 debian-instance influxd-systemd-start.sh[6196]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 01:24:23 debian-instance influxd-systemd-start.sh[6207]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 01:24:23 debian-instance influxd-systemd-start.sh[6180]: InfluxDB started
Jan 20 01:24:23 debian-instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 20 01:24:24 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 01:24:34 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T01:24:34.325712Z lvl=info msg="index opened with 8 partitions" log_id=0uCKot10000 service=storage-engine index=tsi
Jan 20 01:24:34 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T01:24:34.326099Z lvl=info msg="loading changes (start)" log_id=0uCKot10000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/5d3f3dfc7c905695/autogen/1/fields.idxl op_event=start
Jan 20 01:24:34 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T01:24:34.326141Z lvl=info msg="loading changes (end)" log_id=0uCKot10000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/5d3f3dfc7c905695/autogen/1/fields.idxl op_event=end op_elapsed=0.051ms
Jan 20 01:24:34 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T01:24:34.326335Z lvl=info msg="Reindexing TSM data" log_id=0uCKot10000 service=storage-engine engine=tsm1 db_shard_id=1
Jan 20 01:24:34 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T01:24:34.326349Z lvl=info msg="Reindexing WAL data" log_id=0uCKot10000 service=storage-engine engine=tsm1 db_shard_id=1
Jan 20 01:24:34 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T01:24:34.335389Z lvl=info msg="saving field index changes (start)" log_id=0uCKot10000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 20 01:24:34 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T01:24:34.336359Z lvl=info msg="saving field index changes (end)" log_id=0uCKot10000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.982ms
Jan 20 01:24:44 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T01:24:44.311491Z lvl=info msg="saving field index changes (start)" log_id=0uCKot10000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 20 01:24:44 debian-instance influxd-systemd-start.sh[6181]: ts=2025-01-20T01:24:44.312329Z lvl=info msg="saving field index changes (end)" log_id=0uCKot10000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.845ms
Jan 20 01:24:54 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 01:24:54 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring:
```
</details>

<details>
<summary><b>TELEGRAF Logs</b></summary>

```
Jan 20 01:23:54 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 01:23:54 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 01:24:09 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 01:24:09 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 01:24:09 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 01:24:09 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 01:24:24 debian-instance systemd[1]: Starting telegraf.service - Telegraf...
Jan 20 01:24:24 debian-instance telegraf[6266]: 2025-01-20T01:24:24Z I! Loading config: /etc/telegraf/telegraf.conf
Jan 20 01:24:24 debian-instance telegraf[6266]: 2025-01-20T01:24:24Z I! Loading config: /etc/telegraf/telegraf.d/inputs.conf
Jan 20 01:24:24 debian-instance telegraf[6266]: 2025-01-20T01:24:24Z I! Loading config: /etc/telegraf/telegraf.d/output-localhost.conf
Jan 20 01:24:24 debian-instance telegraf[6266]: 2025-01-20T01:24:24Z I! Starting Telegraf 1.33.1 brought to you by InfluxData the makers of InfluxDB
Jan 20 01:24:24 debian-instance telegraf[6266]: 2025-01-20T01:24:24Z I! Available plugins: 236 inputs, 9 aggregators, 33 processors, 26 parsers, 63 outputs, 6 secret-stores
Jan 20 01:24:24 debian-instance telegraf[6266]: 2025-01-20T01:24:24Z I! Loaded inputs: cpu (2x) disk (2x) diskio (2x) interrupts kernel (2x) linux_sysctl_fs mem (2x) net netstat nstat processes (2x) swap (2x) system (2x)
Jan 20 01:24:24 debian-instance telegraf[6266]: 2025-01-20T01:24:24Z I! Loaded aggregators:
Jan 20 01:24:24 debian-instance telegraf[6266]: 2025-01-20T01:24:24Z I! Loaded processors:
Jan 20 01:24:24 debian-instance telegraf[6266]: 2025-01-20T01:24:24Z I! Loaded secretstores:
Jan 20 01:24:24 debian-instance telegraf[6266]: 2025-01-20T01:24:24Z I! Loaded outputs: influxdb_v2
Jan 20 01:24:24 debian-instance telegraf[6266]: 2025-01-20T01:24:24Z I! Tags enabled: host=debian-instance
Jan 20 01:24:24 debian-instance telegraf[6266]: 2025-01-20T01:24:24Z I! [agent] Config: Interval:10s, Quiet:false, Hostname:"debian-instance", Flush Interval:10s
Jan 20 01:24:24 debian-instance telegraf[6266]: 2025-01-20T01:24:24Z W! [agent] The default value of 'skip_processors_after_aggregators' will change to 'true' with Telegraf v1.40.0! If you need the current default behavior, please explicitly set the option to 'false'!
Jan 20 01:24:24 debian-instance telegraf[6266]: 2025-01-20T01:24:24Z W! DeprecationWarning: Value "false" for option "ignore_protocol_stats" of plugin "inputs.net" deprecated since version 1.27.3 and will be removed in 1.36.0: use the 'inputs.nstat' plugin instead for protocol stats
Jan 20 01:24:24 debian-instance systemd[1]: Started telegraf.service - Telegraf.
Jan 20 01:24:24 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 01:24:30 debian-instance telegraf[6266]: 2025-01-20T01:24:30Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Jan 20 01:24:30 debian-instance telegraf[6266]: 2025-01-20T01:24:30Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Jan 20 01:24:30 debian-instance telegraf[6266]: 2025-01-20T01:24:30Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Jan 20 01:24:30 debian-instance telegraf[6266]: 2025-01-20T01:24:30Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Jan 20 01:24:30 debian-instance telegraf[6266]: 2025-01-20T01:24:30Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Jan 20 01:24:30 debian-instance telegraf[6266]: 2025-01-20T01:24:30Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Jan 20 01:24:30 debian-instance telegraf[6266]: 2025-01-20T01:24:30Z W! [inputs.diskio] Unable to gather disk name for "sda14": error reading /dev/.udev/db/block:sda14: stat /dev/.udev/db/block:sda14: no such file or directory
Jan 20 01:24:30 debian-instance telegraf[6266]: 2025-01-20T01:24:30Z W! [inputs.diskio] Unable to gather disk name for "sda15": error reading /dev/.udev/db/block:sda15: stat /dev/.udev/db/block:sda15: no such file or directory
Jan 20 01:24:30 debian-instance telegraf[6266]: 2025-01-20T01:24:30Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Jan 20 01:24:30 debian-instance telegraf[6266]: 2025-01-20T01:24:30Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Jan 20 01:24:30 debian-instance telegraf[6266]: 2025-01-20T01:24:30Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Jan 20 01:24:30 debian-instance telegraf[6266]: 2025-01-20T01:24:30Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Jan 20 01:24:30 debian-instance telegraf[6266]: 2025-01-20T01:24:30Z W! [inputs.diskio] Unable to gather disk name for "sda14": error reading /dev/.udev/db/block:sda14: stat /dev/.udev/db/block:sda14: no such file or directory
Jan 20 01:24:30 debian-instance telegraf[6266]: 2025-01-20T01:24:30Z W! [inputs.diskio] Unable to gather disk name for "sda15": error reading /dev/.udev/db/block:sda15: stat /dev/.udev/db/block:sda15: no such file or directory
Jan 20 01:24:30 debian-instance telegraf[6266]: 2025-01-20T01:24:30Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Jan 20 01:24:30 debian-instance telegraf[6266]: 2025-01-20T01:24:30Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Jan 20 01:24:30 debian-instance telegraf[6266]: 2025-01-20T01:24:30Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Jan 20 01:24:30 debian-instance telegraf[6266]: 2025-01-20T01:24:30Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Jan 20 01:24:30 debian-instance telegraf[6266]: 2025-01-20T01:24:30Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Jan 20 01:24:30 debian-instance telegraf[6266]: 2025-01-20T01:24:30Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Jan 20 01:24:54 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 01:24:54 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
```
</details>

<details>
<summary><b>LOKI Logs</b></summary>

```
Jan 20 01:24:09 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 20 01:24:09 debian-instance loki[5193]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 20 01:24:09 debian-instance loki[5193]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 20 01:24:09 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 20 01:24:09 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 20 01:24:11 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 1.
Jan 20 01:24:11 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 20 01:24:11 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 20 01:24:11 debian-instance loki[5401]: mkdir /var/lib/loki: permission denied
Jan 20 01:24:11 debian-instance loki[5401]: error initialising module: ruler-storage
Jan 20 01:24:11 debian-instance loki[5401]: github.com/grafana/dskit/modules.(*Manager).initModule
Jan 20 01:24:11 debian-instance loki[5401]:         /src/loki/vendor/github.com/grafana/dskit/modules/modules.go:138
Jan 20 01:24:11 debian-instance loki[5401]: github.com/grafana/dskit/modules.(*Manager).InitModuleServices
Jan 20 01:24:11 debian-instance loki[5401]:         /src/loki/vendor/github.com/grafana/dskit/modules/modules.go:108
Jan 20 01:24:11 debian-instance loki[5401]: github.com/grafana/loki/v3/pkg/loki.(*Loki).Run
Jan 20 01:24:11 debian-instance loki[5401]:         /src/loki/pkg/loki/loki.go:492
Jan 20 01:24:11 debian-instance loki[5401]: main.main
Jan 20 01:24:11 debian-instance loki[5401]:         /src/loki/cmd/loki/main.go:129
Jan 20 01:24:11 debian-instance loki[5401]: runtime.main
Jan 20 01:24:11 debian-instance loki[5401]:         /usr/local/go/src/runtime/proc.go:272
Jan 20 01:24:11 debian-instance loki[5401]: runtime.goexit
Jan 20 01:24:11 debian-instance loki[5401]:         /usr/local/go/src/runtime/asm_amd64.s:1700
Jan 20 01:24:11 debian-instance loki[5401]: level=info ts=2025-01-20T01:24:11.859191815Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 20 01:24:11 debian-instance loki[5401]: level=info ts=2025-01-20T01:24:11.8592263Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 20 01:24:11 debian-instance loki[5401]: level=error ts=2025-01-20T01:24:11.861492023Z caller=log.go:216 msg="error running loki" err="mkdir /var/lib/loki: permission denied\nerror initialising module: ruler-storage\ngithub.com/grafana/dskit/modules.(*Manager).initModule\n\t/src/loki/vendor/github.com/grafana/dskit/modules/modules.go:138\ngithub.com/grafana/dskit/modules.(*Manager).InitModuleServices\n\t/src/loki/vendor/github.com/grafana/dskit/modules/modules.go:108\ngithub.com/grafana/loki/v3/pkg/loki.(*Loki).Run\n\t/src/loki/pkg/loki/loki.go:492\nmain.main\n\t/src/loki/cmd/loki/main.go:129\nruntime.main\n\t/usr/local/go/src/runtime/proc.go:272\nruntime.goexit\n\t/usr/local/go/src/runtime/asm_amd64.s:1700"
Jan 20 01:24:11 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 20 01:24:11 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 20 01:24:14 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 2.
Jan 20 01:24:14 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 20 01:24:14 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.113276204Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.11355896Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.115827588Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.12067013Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.120720667Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.603µs distinct_users_len=0 distinct_users=
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.120751475Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.121294274Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.121338156Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.121366258Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.124944252Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.126060999Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.130470566Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.130503731Z caller=module_service.go:82 msg=starting module=server
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.130526721Z caller=module_service.go:82 msg=starting module=memberlist-kv
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.13055306Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.130565272Z caller=module_service.go:82 msg=starting module=ring
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.130633172Z caller=module_service.go:82 msg=starting module=store
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.130657036Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.130683753Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.13070757Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.130738915Z caller=module_service.go:82 msg=starting module=analytics
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.130820891Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=scheduler
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.13083088Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.130974874Z caller=module_service.go:82 msg=starting module=ingester-querier
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.130987127Z caller=module_service.go:82 msg=starting module=ruler
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.130997897Z caller=ruler.go:533 msg="ruler up and running"
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.13101956Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.131036332Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.131070823Z caller=module_service.go:82 msg=starting module=ingester
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.131081463Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.131084541Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.131102091Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.131118451Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=38.261µs errors=false
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.131124322Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.13113198Z caller=module_service.go:82 msg=starting module=distributor
Jan 20 01:24:14 debian-instance loki[5709]: level=error ts=2025-01-20T01:24:14.131167626Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.131199365Z caller=module_service.go:82 msg=starting module=compactor
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.131252003Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.131306811Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=226.411µs errors=false
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.131315337Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.131320086Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=239.505µs
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.131376615Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=debian-instance ring=distributor
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.131468131Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.131524667Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.131593525Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.131716283Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=compactor
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.131731451Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.13198911Z caller=wal.go:156 msg=started component=wal
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.132023685Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=13.553278273s
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.132167642Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.132182149Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.132220751Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.284123744Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.300231563Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.300285039Z caller=module_service.go:82 msg=starting module=query-scheduler
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.300392262Z caller=module_service.go:82 msg=starting module=querier
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.300425464Z caller=module_service.go:82 msg=starting module=query-frontend
Jan 20 01:24:14 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:14.300491005Z caller=loki.go:542 msg="Loki started" startup_time=200.550355ms
Jan 20 01:24:17 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:17.300864059Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Jan 20 01:24:17 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:17.300885522Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Jan 20 01:24:19 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:19.285116523Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Jan 20 01:24:19 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:19.2851577Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Jan 20 01:24:24 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:24.301097127Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Jan 20 01:24:24 debian-instance systemd[1]: Stopping loki.service - Loki service...
Jan 20 01:24:24 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:24.901375949Z caller=signals.go:62 msg="=== received SIGINT/SIGTERM ===\n*** exiting"
Jan 20 01:24:24 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:24.901599104Z caller=manager.go:267 msg="stopping user managers"
Jan 20 01:24:24 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:24.901611747Z caller=manager.go:281 msg="all user managers stopped"
Jan 20 01:24:24 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:24.901619642Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 20 01:24:24 debian-instance loki[5709]: level=error ts=2025-01-20T01:24:24.901612544Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 20 01:24:24 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:24.901643747Z caller=module_service.go:120 msg="module stopped" module=ruler
Jan 20 01:24:24 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:24.901687809Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=compactor
Jan 20 01:24:24 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:24.901819885Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=compactor
Jan 20 01:24:24 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:24.901846945Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=compactor
Jan 20 01:24:24 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:24.901856062Z caller=compactor.go:475 msg="compactor exiting"
Jan 20 01:24:24 debian-instance loki[5709]: level=error ts=2025-01-20T01:24:24.901939432Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 20 01:24:24 debian-instance loki[5709]: level=error ts=2025-01-20T01:24:24.901968862Z caller=compactor.go:534 msg="failed to run compaction" err="context canceled"
Jan 20 01:24:24 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:24.901992756Z caller=compactor.go:592 msg="compactor started"
Jan 20 01:24:24 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:24.901999368Z caller=module_service.go:120 msg="module stopped" module=compactor
Jan 20 01:24:24 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:24.902041722Z caller=wal.go:144 msg=stopped component=wal
Jan 20 01:24:24 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:24.902050353Z caller=basic_lifecycler.go:240 component=distributor msg="ring lifecycler is shutting down" ring=distributor
Jan 20 01:24:24 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:24.902055438Z caller=lifecycler.go:594 component=ingester msg="lifecycler loop() exited gracefully" ring=ingester
Jan 20 01:24:24 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:24.902067781Z caller=lifecycler.go:977 component=ingester msg="changing instance state from" old_state=ACTIVE new_state=LEAVING ring=ingester
Jan 20 01:24:24 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:24.902105977Z caller=basic_lifecycler.go:405 component=distributor msg="unregistering instance from ring" ring=distributor
Jan 20 01:24:24 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:24.902124812Z caller=basic_lifecycler.go:280 component=distributor msg="instance removed from the ring" ring=distributor
Jan 20 01:24:24 debian-instance loki[5709]: level=error ts=2025-01-20T01:24:24.902128974Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 20 01:24:24 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:24.902142024Z caller=lifecycler.go:1056 component=ingester msg="transfers are disabled"
Jan 20 01:24:24 debian-instance loki[5709]: level=error ts=2025-01-20T01:24:24.902150354Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 20 01:24:24 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:24.902152082Z caller=lifecycler.go:1073 component=ingester msg="lifecycler entering final sleep before shutdown" final_sleep=0s
Jan 20 01:24:24 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:24.902178822Z caller=lifecycler.go:646 component=ingester msg="instance removed from the KV store" ring=ingester
Jan 20 01:24:24 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:24.902249974Z caller=module_service.go:120 msg="module stopped" module=distributor
Jan 20 01:24:24 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:24.902367488Z caller=module_service.go:120 msg="module stopped" module=ingester
Jan 20 01:24:24 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:24.902505298Z caller=module_service.go:120 msg="module stopped" module=querier
Jan 20 01:24:24 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:24.902541762Z caller=module_service.go:120 msg="module stopped" module=ingester-querier
Jan 20 01:24:24 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:24.902782223Z caller=table_manager.go:77 index-store=tsdb-2024-05-30 msg="stopping table manager"
Jan 20 01:24:24 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:24.902800316Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 20 01:24:24 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:24.902813791Z caller=module_service.go:120 msg="module stopped" module=store
Jan 20 01:24:25 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:25.402463041Z caller=module_service.go:120 msg="module stopped" module=query-frontend
Jan 20 01:24:25 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:25.402509748Z caller=module_service.go:120 msg="module stopped" module=query-frontend-tripperware
Jan 20 01:24:25 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:25.402528528Z caller=module_service.go:120 msg="module stopped" module=query-scheduler
Jan 20 01:24:25 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:25.402565477Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=scheduler
Jan 20 01:24:25 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:25.402641672Z caller=module_service.go:120 msg="module stopped" module=cache-generation-loader
Jan 20 01:24:25 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:25.402670322Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=scheduler
Jan 20 01:24:25 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:25.402698734Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=scheduler
Jan 20 01:24:25 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:25.402742676Z caller=module_service.go:120 msg="module stopped" module=query-scheduler-ring
Jan 20 01:24:54 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:54.134751452Z caller=module_service.go:120 msg="module stopped" module=analytics
Jan 20 01:24:54 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:54.139890294Z caller=module_service.go:120 msg="module stopped" module=ring
Jan 20 01:24:54 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:54.139936884Z caller=module_service.go:120 msg="module stopped" module=memberlist-kv
Jan 20 01:24:54 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:54.140318474Z caller=modules.go:1917 msg="server stopped"
Jan 20 01:24:54 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:54.140328622Z caller=module_service.go:120 msg="module stopped" module=server
Jan 20 01:24:54 debian-instance loki[5709]: level=info ts=2025-01-20T01:24:54.140338972Z caller=loki.go:542 msg="Loki stopped" running_time=40.040398472s
Jan 20 01:24:54 debian-instance systemd[1]: loki.service: Deactivated successfully.
Jan 20 01:24:54 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 20 01:24:54 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.200847874Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.200875305Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.202054849Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.205009583Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.223µs distinct_users_len=0 distinct_users=
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.205036112Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.205237587Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.205268635Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.205289504Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.205526495Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.208154872Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.208413753Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.212435551Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.212492046Z caller=module_service.go:82 msg=starting module=server
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.212587604Z caller=module_service.go:82 msg=starting module=memberlist-kv
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.212600759Z caller=module_service.go:82 msg=starting module=ring
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.21266098Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.212700895Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.212711965Z caller=module_service.go:82 msg=starting module=analytics
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.212904944Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.212953324Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.212987347Z caller=module_service.go:82 msg=starting module=store
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.21301015Z caller=module_service.go:82 msg=starting module=ingester-querier
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.21302089Z caller=module_service.go:82 msg=starting module=distributor
Jan 20 01:24:54 debian-instance loki[6342]: level=error ts=2025-01-20T01:24:54.213040977Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.213098033Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=scheduler
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.213106098Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.213185516Z caller=module_service.go:82 msg=starting module=ruler
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.213201956Z caller=ruler.go:533 msg="ruler up and running"
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.213261156Z caller=module_service.go:82 msg=starting module=compactor
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.213298576Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.213344231Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=debian-instance ring=distributor
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.213493198Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.213504178Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.213530347Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.213584087Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=compactor
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.213591511Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.213869488Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.213877232Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.213912257Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.214038953Z caller=module_service.go:82 msg=starting module=ingester
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.214054291Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.214087503Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.21411811Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=65.081µs errors=false
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.214127968Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.214292234Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=238.945µs errors=false
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.214304907Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.214312562Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=258.18µs
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.214353768Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.21438157Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.214422596Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.214498046Z caller=wal.go:156 msg=started component=wal
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.214738153Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=12.612683086s
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.3878095Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.387897864Z caller=module_service.go:82 msg=starting module=query-scheduler
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.388003586Z caller=module_service.go:82 msg=starting module=querier
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.388053459Z caller=module_service.go:82 msg=starting module=query-frontend
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.413424345Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Jan 20 01:24:54 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:54.413471322Z caller=loki.go:542 msg="Loki started" startup_time=228.684461ms
Jan 20 01:24:57 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:57.389005711Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Jan 20 01:24:57 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:57.389015806Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Jan 20 01:24:59 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:59.413733259Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Jan 20 01:24:59 debian-instance loki[6342]: level=info ts=2025-01-20T01:24:59.413783733Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Jan 20 01:25:04 debian-instance loki[6342]: level=info ts=2025-01-20T01:25:04.38816858Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Jan 20 01:25:24 debian-instance loki[6342]: level=info ts=2025-01-20T01:25:24.215708017Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Jan 20 01:25:24 debian-instance loki[6342]: level=info ts=2025-01-20T01:25:24.215732132Z caller=recalculate_owned_streams.go:63 msg="detected ring changes, re-evaluating streams ownership"
Jan 20 01:25:24 debian-instance loki[6342]: level=info ts=2025-01-20T01:25:24.215743343Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Jan 20 01:25:38 debian-instance loki[6342]: level=info ts=2025-01-20T01:25:38.062786693Z caller=roundtrip.go:359 org_id=fake traceID=7794ca789a4296c0 msg="executing query" type=range query="{job=\"loki.source.journal.read\"}" start=2025-01-20T01:20:38.06179674Z end=2025-01-20T01:25:38.06179674Z start_delta=5m0.000986336s end_delta=986.466µs length=5m0s step=1000 query_hash=1494052604
Jan 20 01:25:38 debian-instance loki[6342]: level=info ts=2025-01-20T01:25:38.063638316Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=false table=index_20108 wait_for_lock=881ns
Jan 20 01:25:38 debian-instance loki[6342]: level=info ts=2025-01-20T01:25:38.063664095Z caller=table_manager.go:204 index-store=tsdb-2024-05-30 msg="downloading all files for table" table=index_20108
Jan 20 01:25:38 debian-instance loki[6342]: ts=2025-01-20T01:25:38.063978419Z caller=spanlogger.go:111 table-name=index_20108 user-id=fake user=fake caller=log.go:168 level=info msg="init index set" duration=89.155µs success=true
Jan 20 01:25:38 debian-instance loki[6342]: ts=2025-01-20T01:25:38.063983554Z caller=spanlogger.go:111 table-name=index_20108 user=fake caller=log.go:168 level=info msg="init index set" duration=131.916µs success=true
Jan 20 01:25:38 debian-instance loki[6342]: ts=2025-01-20T01:25:38.063999007Z caller=spanlogger.go:111 table-name=index_20108 user-id=fake user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=89.155µs
Jan 20 01:25:38 debian-instance loki[6342]: ts=2025-01-20T01:25:38.064009357Z caller=spanlogger.go:111 table-name=index_20108 user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=131.916µs
Jan 20 01:25:38 debian-instance loki[6342]: level=info ts=2025-01-20T01:25:38.064292669Z caller=metrics.go:409 org_id=fake traceID=7794ca789a4296c0 latency=fast query_type=stats start=2025-01-20T01:20:08Z end=2025-01-20T01:25:38Z start_delta=5m30.064289473s end_delta=64.289693ms length=5m30s duration=774.956µs status=200 query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 total_entries=1
Jan 20 01:25:38 debian-instance loki[6342]: level=info ts=2025-01-20T01:25:38.065612586Z caller=engine.go:263 component=querier org_id=fake traceID=7794ca789a4296c0 msg="executing query" query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 type=range length=5m0s step=1s
Jan 20 01:25:38 debian-instance loki[6342]: level=info ts=2025-01-20T01:25:38.067520314Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20108 wait_for_lock=781ns
Jan 20 01:25:38 debian-instance loki[6342]: level=info ts=2025-01-20T01:25:38.067802008Z caller=metrics.go:237 component=querier org_id=fake traceID=7794ca789a4296c0 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.005988998s end_delta=5.989148ms step=1s duration=2.13986ms status=200 limit=2 returned_lines=2 throughput=58MB total_bytes=124kB total_bytes_structured_metadata=9.1kB lines_per_second=532277 total_lines=1139 post_filter_lines=1139 total_entries=2 store_chunks_download_time=0s queue_time=23.153µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=106.388µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=124kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1139 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 20 01:25:38 debian-instance loki[6342]: level=info ts=2025-01-20T01:25:38.068941915Z caller=metrics.go:237 component=frontend org_id=fake traceID=7794ca789a4296c0 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.007136279s end_delta=7.136419ms step=1s duration=5.996187ms status=200 limit=2 returned_lines=0 throughput=21MB total_bytes=124kB total_bytes_structured_metadata=9.1kB lines_per_second=189954 total_lines=1139 post_filter_lines=1139 total_entries=2 store_chunks_download_time=0s queue_time=23µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=106.388µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=124kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1139 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 20 01:25:38 debian-instance loki[6342]: level=info ts=2025-01-20T01:25:38.834592708Z caller=roundtrip.go:359 org_id=fake traceID=6a1afc4f55dbe0aa msg="executing query" type=range query="{job=~\"loki.*|systemd-journal|alloy.*\"}" start=2025-01-20T01:20:38Z end=2025-01-20T01:25:38.833348361Z start_delta=5m0.834590654s end_delta=1.242414ms length=5m0.833348361s step=1000 query_hash=678938088
Jan 20 01:25:38 debian-instance loki[6342]: level=info ts=2025-01-20T01:25:38.835253434Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20108 wait_for_lock=1.753µs
Jan 20 01:25:38 debian-instance loki[6342]: level=info ts=2025-01-20T01:25:38.835390644Z caller=metrics.go:409 org_id=fake traceID=6a1afc4f55dbe0aa latency=fast query_type=stats start=2025-01-20T01:20:08Z end=2025-01-20T01:25:38Z start_delta=5m30.835388329s end_delta=835.38849ms length=5m30s duration=306.391µs status=200 query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 total_entries=1
Jan 20 01:25:38 debian-instance loki[6342]: level=info ts=2025-01-20T01:25:38.836162855Z caller=engine.go:263 component=querier org_id=fake traceID=6a1afc4f55dbe0aa msg="executing query" query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 type=range length=5m0.833348361s step=1s
Jan 20 01:25:38 debian-instance loki[6342]: level=info ts=2025-01-20T01:25:38.837902303Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20108 wait_for_lock=511ns
Jan 20 01:25:38 debian-instance loki[6342]: level=info ts=2025-01-20T01:25:38.8381634Z caller=metrics.go:237 component=querier org_id=fake traceID=6a1afc4f55dbe0aa latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m0.833348361s start_delta=5m0.838148933s end_delta=4.800733ms step=1s duration=1.953678ms status=200 limit=10 returned_lines=10 throughput=67MB total_bytes=131kB total_bytes_structured_metadata=9.2kB lines_per_second=590680 total_lines=1154 post_filter_lines=1154 total_entries=10 store_chunks_download_time=0s queue_time=65.362µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=97.769µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=131kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1154 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 20 01:25:38 debian-instance loki[6342]: level=info ts=2025-01-20T01:25:38.838820912Z caller=metrics.go:237 component=frontend org_id=fake traceID=6a1afc4f55dbe0aa latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m0.833348361s start_delta=5m0.838807917s end_delta=5.459727ms step=1s duration=4.045573ms status=200 limit=10 returned_lines=0 throughput=32MB total_bytes=131kB total_bytes_structured_metadata=9.2kB lines_per_second=285250 total_lines=1154 post_filter_lines=1154 total_entries=10 store_chunks_download_time=0s queue_time=64.999µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=97.769µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=131kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1154 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
```
</details>

<details>
<summary><b>ALLOY Logs</b></summary>

```
Jan 20 01:24:54 debian-instance systemd[1]: Started alloy.service - Vendor-agnostic OpenTelemetry Collector distribution with programmable pipelines.
Jan 20 01:24:54 debian-instance alloy[6430]: ts=2025-01-20T01:24:54.985254212Z level=info "boringcrypto enabled"=false
Jan 20 01:24:54 debian-instance alloy[6430]: ts=2025-01-20T01:24:54.983848018Z level=info source=/go/pkg/mod/github.com/!kim!machine!gun/automemlimit@v0.6.0/memlimit/memlimit.go:170 msg="memory is not limited, skipping: %v" package=github.com/KimMachineGun/automemlimit/memlimit !BADKEY="memory is not limited"
Jan 20 01:24:54 debian-instance alloy[6430]: ts=2025-01-20T01:24:54.985316518Z level=info msg="no peer discovery configured: both join and discover peers are empty" service=cluster
Jan 20 01:24:54 debian-instance alloy[6430]: ts=2025-01-20T01:24:54.985326918Z level=info msg="starting complete graph evaluation" controller_path=/ controller_id="" trace_id=647a8bbab457f554406084861395758c
Jan 20 01:24:54 debian-instance alloy[6430]: ts=2025-01-20T01:24:54.985340182Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=647a8bbab457f554406084861395758c node_id=loki.write.localhost duration=527.39µs
Jan 20 01:24:54 debian-instance alloy[6430]: ts=2025-01-20T01:24:54.985351152Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=647a8bbab457f554406084861395758c node_id=logging duration=111.457µs
Jan 20 01:24:54 debian-instance alloy[6430]: ts=2025-01-20T01:24:54.985396106Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=647a8bbab457f554406084861395758c node_id=remotecfg duration=33.162µs
Jan 20 01:24:54 debian-instance alloy[6430]: ts=2025-01-20T01:24:54.985416985Z level=info msg="applying non-TLS config to HTTP server" service=http
Jan 20 01:24:54 debian-instance alloy[6430]: ts=2025-01-20T01:24:54.985426142Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=647a8bbab457f554406084861395758c node_id=http duration=15.95µs
Jan 20 01:24:54 debian-instance alloy[6430]: ts=2025-01-20T01:24:54.985440829Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=647a8bbab457f554406084861395758c node_id=cluster duration=2.444µs
Jan 20 01:24:54 debian-instance alloy[6430]: ts=2025-01-20T01:24:54.985459394Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=647a8bbab457f554406084861395758c node_id=livedebugging duration=7.224µs
Jan 20 01:24:54 debian-instance alloy[6430]: ts=2025-01-20T01:24:54.985475624Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=647a8bbab457f554406084861395758c node_id=ui duration=3.116µs
Jan 20 01:24:54 debian-instance alloy[6430]: ts=2025-01-20T01:24:54.985492435Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=647a8bbab457f554406084861395758c node_id=labelstore duration=5.48µs
Jan 20 01:24:54 debian-instance alloy[6430]: ts=2025-01-20T01:24:54.985728925Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=647a8bbab457f554406084861395758c node_id=loki.relabel.journal duration=222.885µs
Jan 20 01:24:54 debian-instance alloy[6430]: ts=2025-01-20T01:24:54.987292562Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=647a8bbab457f554406084861395758c node_id=loki.source.journal.read duration=1.543429ms
Jan 20 01:24:54 debian-instance alloy[6430]: ts=2025-01-20T01:24:54.987327207Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=647a8bbab457f554406084861395758c node_id=tracing duration=10.57µs
Jan 20 01:24:54 debian-instance alloy[6430]: ts=2025-01-20T01:24:54.9873502Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=647a8bbab457f554406084861395758c node_id=otel duration=4.979µs
Jan 20 01:24:54 debian-instance alloy[6430]: ts=2025-01-20T01:24:54.987365498Z level=info msg="finished complete graph evaluation" controller_path=/ controller_id="" trace_id=647a8bbab457f554406084861395758c duration=2.720028ms
Jan 20 01:24:54 debian-instance alloy[6430]: ts=2025-01-20T01:24:54.987528349Z level=info msg="scheduling loaded components and services"
Jan 20 01:24:54 debian-instance alloy[6430]: ts=2025-01-20T01:24:54.987696223Z level=info msg="starting cluster node" service=cluster peers_count=0 peers="" advertise_addr=127.0.0.1:12345
Jan 20 01:24:54 debian-instance alloy[6430]: ts=2025-01-20T01:24:54.987876418Z level=info msg="peers changed" service=cluster peers_count=1 peers=debian-instance
Jan 20 01:24:54 debian-instance alloy[6430]: ts=2025-01-20T01:24:54.988241656Z level=info msg="now listening for http traffic" service=http addr=0.0.0.0:12345
```
</details>


## Process Information

<details>
<summary><b>INFLUXD Processes</b></summary>

```
COMMAND  PID     USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
influxd 6181 influxdb  cwd       DIR               0,57      4096 227655 /
influxd 6181 influxdb  rtd       DIR               0,57      4096 227655 /
influxd 6181 influxdb  txt       REG               0,57 121321064 206354 /usr/bin/influxd
influxd 6181 influxdb  mem       REG               0,57   4194304 658638 /var/lib/influxdb/engine/data/5d3f3dfc7c905695/_series/07/0000
influxd 6181 influxdb  mem       REG               0,57   4194304 658637 /var/lib/influxdb/engine/data/5d3f3dfc7c905695/_series/06/0000
influxd 6181 influxdb  mem       REG               0,57   4194304 658636 /var/lib/influxdb/engine/data/5d3f3dfc7c905695/_series/05/0000
influxd 6181 influxdb  mem       REG               0,57   4194304 658635 /var/lib/influxdb/engine/data/5d3f3dfc7c905695/_series/04/0000
influxd 6181 influxdb  mem       REG               0,57   4194304 658634 /var/lib/influxdb/engine/data/5d3f3dfc7c905695/_series/03/0000
influxd 6181 influxdb  mem       REG               0,57   4194304 658633 /var/lib/influxdb/engine/data/5d3f3dfc7c905695/_series/02/0000
influxd 6181 influxdb  mem       REG               0,57   4194304 658627 /var/lib/influxdb/engine/data/5d3f3dfc7c905695/_series/01/0000
influxd 6181 influxdb  mem       REG               0,57   4194304 658619 /var/lib/influxdb/engine/data/5d3f3dfc7c905695/_series/00/0000
influxd 6181 influxdb  mem-W     REG               0,57    131072 658549 /var/lib/influxdb/influxd.bolt
influxd 6181 influxdb    0r      CHR                1,3       0t0     56 /dev/null
influxd 6181 influxdb    1u     unix 0xffff8a95580350c0       0t0  91037 type=STREAM (CONNECTED)
influxd 6181 influxdb    2u     unix 0xffff8a95580350c0       0t0  91037 type=STREAM (CONNECTED)
influxd 6181 influxdb    3uW     REG               0,57    131072 658549 /var/lib/influxdb/influxd.bolt
influxd 6181 influxdb    4u  a_inode               0,14         0  12422 [eventpoll:5,8,9]
influxd 6181 influxdb    5r     FIFO               0,13       0t0  91046 pipe
influxd 6181 influxdb    6w     FIFO               0,13       0t0  91046 pipe
influxd 6181 influxdb    7u      REG               0,57    122880 658561 /var/lib/influxdb/influxd.sqlite
influxd 6181 influxdb    8u     IPv6              92013       0t0    TCP *:8086 (LISTEN)
influxd 6181 influxdb    9u     IPv6              93496       0t0    TCP localhost:8086->localhost:44086 (ESTABLISHED)
influxd 6181 influxdb   10w      REG               0,57   4194304 658619 /var/lib/influxdb/engine/data/5d3f3dfc7c905695/_series/00/0000
influxd 6181 influxdb   11w      REG               0,57   4194304 658627 /var/lib/influxdb/engine/data/5d3f3dfc7c905695/_series/01/0000
influxd 6181 influxdb   12w      REG               0,57   4194304 658633 /var/lib/influxdb/engine/data/5d3f3dfc7c905695/_series/02/0000
influxd 6181 influxdb   13w      REG               0,57   4194304 658634 /var/lib/influxdb/engine/data/5d3f3dfc7c905695/_series/03/0000
influxd 6181 influxdb   14w      REG               0,57   4194304 658635 /var/lib/influxdb/engine/data/5d3f3dfc7c905695/_series/04/0000
influxd 6181 influxdb   15w      REG               0,57   4194304 658636 /var/lib/influxdb/engine/data/5d3f3dfc7c905695/_series/05/0000
influxd 6181 influxdb   16w      REG               0,57   4194304 658637 /var/lib/influxdb/engine/data/5d3f3dfc7c905695/_series/06/0000
influxd 6181 influxdb   17w      REG               0,57   4194304 658638 /var/lib/influxdb/engine/data/5d3f3dfc7c905695/_series/07/0000
influxd 6181 influxdb   18w      REG               0,57        45 658639 /var/lib/influxdb/engine/data/5d3f3dfc7c905695/autogen/1/index/3/L0-00000001.tsl
influxd 6181 influxdb   19w      REG               0,57       117 658642 /var/lib/influxdb/engine/data/5d3f3dfc7c905695/autogen/1/index/1/L0-00000001.tsl
influxd 6181 influxdb   20w      REG               0,57        90 658640 /var/lib/influxdb/engine/data/5d3f3dfc7c905695/autogen/1/index/0/L0-00000001.tsl
influxd 6181 influxdb   21w      REG               0,57        36 658641 /var/lib/influxdb/engine/data/5d3f3dfc7c905695/autogen/1/index/2/L0-00000001.tsl
influxd 6181 influxdb   22w      REG               0,57       126 658647 /var/lib/influxdb/engine/data/5d3f3dfc7c905695/autogen/1/index/5/L0-00000001.tsl
influxd 6181 influxdb   23w      REG               0,57        90 658650 /var/lib/influxdb/engine/data/5d3f3dfc7c905695/autogen/1/index/4/L0-00000001.tsl
influxd 6181 influxdb   24u      REG               0,57     74915 658656 /var/lib/influxdb/engine/wal/5d3f3dfc7c905695/autogen/1/_00001.wal
influxd 6181 influxdb   26w      REG               0,57        90 658648 /var/lib/influxdb/engine/data/5d3f3dfc7c905695/autogen/1/index/6/L0-00000001.tsl
influxd 6181 influxdb   28w      REG               0,57        45 658653 /var/lib/influxdb/engine/data/5d3f3dfc7c905695/autogen/1/index/7/L0-00000001.tsl
```
</details>

<details>
<summary><b>TELEGRAF Processes</b></summary>

```
COMMAND   PID     USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
telegraf 6266 telegraf  cwd       DIR               0,57      4096 227655 /
telegraf 6266 telegraf  rtd       DIR               0,57      4096 227655 /
telegraf 6266 telegraf  txt       REG               0,57 277479576 206033 /usr/bin/telegraf
telegraf 6266 telegraf    0r      CHR                1,3       0t0     56 /dev/null
telegraf 6266 telegraf    1u     unix 0xffff8a9543bdaec0       0t0  95252 type=STREAM (CONNECTED)
telegraf 6266 telegraf    2u     unix 0xffff8a9543bdaec0       0t0  95252 type=STREAM (CONNECTED)
telegraf 6266 telegraf    3u     unix 0xffff8a9543bde1c0       0t0  95258 type=DGRAM (CONNECTED)
telegraf 6266 telegraf    4u  a_inode               0,14         0  12422 [eventpoll:3,5,15]
telegraf 6266 telegraf    5u  a_inode               0,14         0  12422 [eventfd:32]
telegraf 6266 telegraf    6u  a_inode               0,14         0  12422 [pidfd:1]
telegraf 6266 telegraf    7u  a_inode               0,14         0  12422 [pidfd:28]
telegraf 6266 telegraf    8u  a_inode               0,14         0  12422 [pidfd]
telegraf 6266 telegraf    9u  a_inode               0,14         0  12422 [pidfd:6181]
telegraf 6266 telegraf   10u  a_inode               0,14         0  12422 [pidfd]
telegraf 6266 telegraf   11u  a_inode               0,14         0  12422 [pidfd]
telegraf 6266 telegraf   12u  a_inode               0,14         0  12422 [pidfd]
telegraf 6266 telegraf   13u  a_inode               0,14         0  12422 [pidfd]
telegraf 6266 telegraf   14u  a_inode               0,14         0  12422 [pidfd:6266]
telegraf 6266 telegraf   15u     IPv4              94479       0t0    TCP localhost:44086->localhost:8086 (ESTABLISHED)
```
</details>

<details>
<summary><b>LOKI Processes</b></summary>

```
COMMAND  PID USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
loki    6342 loki  cwd       DIR               0,57      4096 227655 /
loki    6342 loki  rtd       DIR               0,57      4096 227655 /
loki    6342 loki  txt       REG               0,57 102408344 206312 /usr/bin/loki
loki    6342 loki    0r      CHR                1,3       0t0     56 /dev/null
loki    6342 loki    1u     unix 0xffff8a95b6d3bb80       0t0  96556 type=STREAM (CONNECTED)
loki    6342 loki    2u     unix 0xffff8a95b6d3bb80       0t0  96556 type=STREAM (CONNECTED)
loki    6342 loki    3u     unix 0xffff8a95b6d38880       0t0  96560 @00017 type=DGRAM (UNCONNECTED)
loki    6342 loki    4u  a_inode               0,14         0  12422 [eventpoll:3,5,6,7,9,10,12,13,14,15,16,17,18,19,20,21,22,25,26,27,28]
loki    6342 loki    5u  a_inode               0,14         0  12422 [eventfd:31]
loki    6342 loki    6u     IPv4              93520       0t0    UDP localhost:52498->localhost:6831 
loki    6342 loki    7u     unix 0xffff8a95b6d38000       0t0  96562 type=DGRAM (CONNECTED)
loki    6342 loki    8w      REG                8,1         0 658657 /tmp/loki/tsdb-shipper-active/wal/filesystem_2024-05-30/1737336294/00000000
loki    6342 loki    9u     IPv6              93527       0t0    TCP *:3100 (LISTEN)
loki    6342 loki   10u     IPv6              93528       0t0    TCP *:9095 (LISTEN)
loki    6342 loki   11w      REG                8,1    164169 658658 /tmp/loki/wal/00000001
loki    6342 loki   12u     IPv4              95601       0t0    TCP localhost:38322->localhost:9095 (ESTABLISHED)
loki    6342 loki   13u     IPv6              93757       0t0    TCP localhost:9095->localhost:38322 (ESTABLISHED)
loki    6342 loki   14u     IPv4              94680       0t0    TCP localhost:38324->localhost:9095 (ESTABLISHED)
loki    6342 loki   15u     IPv6              95602       0t0    TCP localhost:9095->localhost:38324 (ESTABLISHED)
loki    6342 loki   16u     IPv6              95758       0t0    TCP localhost:3100->localhost:54794 (ESTABLISHED)
loki    6342 loki   17u     IPv4              93933       0t0    TCP localhost:38332->localhost:9095 (ESTABLISHED)
loki    6342 loki   18u     IPv6              95760       0t0    TCP localhost:9095->localhost:38332 (ESTABLISHED)
loki    6342 loki   19u     IPv4              95993       0t0    TCP localhost:38338->localhost:9095 (ESTABLISHED)
loki    6342 loki   20u     IPv6              97301       0t0    TCP localhost:9095->localhost:38338 (ESTABLISHED)
loki    6342 loki   21u     IPv4              98565       0t0    TCP localhost:35340->localhost:9095 (ESTABLISHED)
loki    6342 loki   22u     IPv6              98566       0t0    TCP localhost:9095->localhost:35340 (ESTABLISHED)
loki    6342 loki   23u  a_inode               0,14         0  12422 [pidfd:6342]
loki    6342 loki   25u     IPv4             128131       0t0    TCP debian-instance:39948->debian-instance:9095 (ESTABLISHED)
loki    6342 loki   26u     IPv6             126675       0t0    TCP debian-instance:9095->debian-instance:39948 (ESTABLISHED)
loki    6342 loki   27u     IPv4             128132       0t0    TCP localhost:53264->localhost:9095 (ESTABLISHED)
loki    6342 loki   28u     IPv6             128133       0t0    TCP localhost:9095->localhost:53264 (ESTABLISHED)
```
</details>

<details>
<summary><b>ALLOY Processes</b></summary>

```
COMMAND  PID  USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
alloy   6430 alloy  cwd       DIR               0,57      4096 678750 /var/lib/alloy
alloy   6430 alloy  rtd       DIR               0,57      4096 227655 /
alloy   6430 alloy  txt       REG               0,57 303806752 206062 /usr/bin/alloy
alloy   6430 alloy  mem       REG               0,57   8388608 206002 /var/log/journal/a14692cc648f4924a797ab98a26a3656/system.journal
alloy   6430 alloy  mem       REG               0,57    157768 543365 /usr/lib/x86_64-linux-gnu/libgpg-error.so.0.33.1
alloy   6430 alloy  mem       REG               0,57    149952 543371 /usr/lib/x86_64-linux-gnu/liblz4.so.1.9.4
alloy   6430 alloy  mem       REG               0,57    763816 543437 /usr/lib/x86_64-linux-gnu/libzstd.so.1.5.4
alloy   6430 alloy  mem       REG               0,57    190456 543373 /usr/lib/x86_64-linux-gnu/liblzma.so.5.4.1
alloy   6430 alloy  mem       REG               0,57   1332480 543359 /usr/lib/x86_64-linux-gnu/libgcrypt.so.20.4.1
alloy   6430 alloy  mem       REG               0,57     47288 543340 /usr/lib/x86_64-linux-gnu/libcap.so.2.66
alloy   6430 alloy  mem       REG               0,57    844736 543417 /usr/lib/x86_64-linux-gnu/libsystemd.so.0.35.0
alloy   6430 alloy  mem       REG               0,57   1922136 543335 /usr/lib/x86_64-linux-gnu/libc.so.6
alloy   6430 alloy  mem       REG               0,57     14480 543348 /usr/lib/x86_64-linux-gnu/libdl.so.2
alloy   6430 alloy  mem       REG               0,57     14480 543402 /usr/lib/x86_64-linux-gnu/libpthread.so.0
alloy   6430 alloy  mem       REG               0,57    210904 543317 /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2
alloy   6430 alloy    0r      CHR                1,3       0t0     56 /dev/null
alloy   6430 alloy    1u     unix 0xffff8a9543c2fb40       0t0  95525 type=STREAM (CONNECTED)
alloy   6430 alloy    2u     unix 0xffff8a9543c2fb40       0t0  95525 type=STREAM (CONNECTED)
alloy   6430 alloy    3u     IPv6              95587       0t0    TCP *:12345 (LISTEN)
alloy   6430 alloy    4u  a_inode               0,14         0  12422 [eventpoll:3,5,9]
alloy   6430 alloy    5r     FIFO               0,13       0t0  96874 pipe
alloy   6430 alloy    6w     FIFO               0,13       0t0  96874 pipe
alloy   6430 alloy    7r  a_inode               0,14         0  12422 inotify
alloy   6430 alloy    8r      REG               0,57   8388608 206002 /var/log/journal/a14692cc648f4924a797ab98a26a3656/system.journal
alloy   6430 alloy    9u     IPv4              94805       0t0    TCP localhost:54794->localhost:3100 (ESTABLISHED)
```
</details>

