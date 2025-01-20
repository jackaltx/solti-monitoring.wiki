# Test Results: 2025-01-20T02:09:36Z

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
Jan 20 02:07:34 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 02:07:36 debian-instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 20 02:07:36 debian-instance influxd-systemd-start.sh[2265]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 02:07:36 debian-instance influxd-systemd-start.sh[2264]: ts=2025-01-20T02:07:36.219264Z lvl=info msg="Welcome to InfluxDB" log_id=0uCNI76l000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Jan 20 02:07:36 debian-instance influxd-systemd-start.sh[2264]: ts=2025-01-20T02:07:36.221873Z lvl=info msg="Resources opened" log_id=0uCNI76l000 service=bolt path=/var/lib/influxdb/influxd.bolt
Jan 20 02:07:36 debian-instance influxd-systemd-start.sh[2264]: ts=2025-01-20T02:07:36.221945Z lvl=info msg="Resources opened" log_id=0uCNI76l000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Jan 20 02:07:36 debian-instance influxd-systemd-start.sh[2264]: ts=2025-01-20T02:07:36.222241Z lvl=info msg="Bringing up metadata migrations" log_id=0uCNI76l000 service="KV migrations" migration_count=20
Jan 20 02:07:36 debian-instance influxd-systemd-start.sh[2279]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 02:07:36 debian-instance influxd-systemd-start.sh[2264]: ts=2025-01-20T02:07:36.262061Z lvl=info msg="Bringing up metadata migrations" log_id=0uCNI76l000 service="SQL migrations" migration_count=8
Jan 20 02:07:36 debian-instance influxd-systemd-start.sh[2264]: ts=2025-01-20T02:07:36.288480Z lvl=info msg="Using data dir" log_id=0uCNI76l000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Jan 20 02:07:36 debian-instance influxd-systemd-start.sh[2264]: ts=2025-01-20T02:07:36.288702Z lvl=info msg="Compaction settings" log_id=0uCNI76l000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Jan 20 02:07:36 debian-instance influxd-systemd-start.sh[2264]: ts=2025-01-20T02:07:36.288725Z lvl=info msg="Open store (start)" log_id=0uCNI76l000 service=storage-engine service=store op_name=tsdb_open op_event=start
Jan 20 02:07:36 debian-instance influxd-systemd-start.sh[2264]: ts=2025-01-20T02:07:36.288787Z lvl=info msg="Open store (end)" log_id=0uCNI76l000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.062ms
Jan 20 02:07:36 debian-instance influxd-systemd-start.sh[2264]: ts=2025-01-20T02:07:36.288829Z lvl=info msg="Starting retention policy enforcement service" log_id=0uCNI76l000 service=retention check_interval=30m
Jan 20 02:07:36 debian-instance influxd-systemd-start.sh[2264]: ts=2025-01-20T02:07:36.288840Z lvl=info msg="Starting precreation service" log_id=0uCNI76l000 service=shard-precreation check_interval=10m advance_period=30m
Jan 20 02:07:36 debian-instance influxd-systemd-start.sh[2264]: ts=2025-01-20T02:07:36.289509Z lvl=info msg="Starting query controller" log_id=0uCNI76l000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Jan 20 02:07:36 debian-instance influxd-systemd-start.sh[2264]: ts=2025-01-20T02:07:36.290859Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0uCNI76l000 max_select_point=0 max_select_series=0 max_select_buckets=0
Jan 20 02:07:36 debian-instance influxd-systemd-start.sh[2264]: ts=2025-01-20T02:07:36.295355Z lvl=info msg=Listening log_id=0uCNI76l000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Jan 20 02:07:36 debian-instance influxd-systemd-start.sh[2289]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 02:07:36 debian-instance influxd-systemd-start.sh[2263]: InfluxDB started
Jan 20 02:07:36 debian-instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 20 02:07:58 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 02:07:58 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 02:08:14 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 02:08:14 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 02:08:14 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 02:08:14 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 02:08:26 debian-instance systemd[1]: Stopping influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 20 02:08:26 debian-instance systemd[1]: influxdb.service: Deactivated successfully.
Jan 20 02:08:26 debian-instance systemd[1]: Stopped influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 20 02:08:26 debian-instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 20 02:08:26 debian-instance influxd-systemd-start.sh[6185]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 02:08:26 debian-instance influxd-systemd-start.sh[6184]: ts=2025-01-20T02:08:26.697675Z lvl=info msg="Welcome to InfluxDB" log_id=0uCNLCIG000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Jan 20 02:08:26 debian-instance influxd-systemd-start.sh[6184]: ts=2025-01-20T02:08:26.698721Z lvl=info msg="Resources opened" log_id=0uCNLCIG000 service=bolt path=/var/lib/influxdb/influxd.bolt
Jan 20 02:08:26 debian-instance influxd-systemd-start.sh[6184]: ts=2025-01-20T02:08:26.698767Z lvl=info msg="Resources opened" log_id=0uCNLCIG000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Jan 20 02:08:26 debian-instance influxd-systemd-start.sh[6184]: ts=2025-01-20T02:08:26.700910Z lvl=info msg="Checking InfluxDB metadata for prior version." log_id=0uCNLCIG000 bolt_path=/var/lib/influxdb/influxd.bolt
Jan 20 02:08:26 debian-instance influxd-systemd-start.sh[6184]: ts=2025-01-20T02:08:26.701052Z lvl=info msg="Using data dir" log_id=0uCNLCIG000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Jan 20 02:08:26 debian-instance influxd-systemd-start.sh[6184]: ts=2025-01-20T02:08:26.701065Z lvl=info msg="Compaction settings" log_id=0uCNLCIG000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Jan 20 02:08:26 debian-instance influxd-systemd-start.sh[6184]: ts=2025-01-20T02:08:26.701071Z lvl=info msg="Open store (start)" log_id=0uCNLCIG000 service=storage-engine service=store op_name=tsdb_open op_event=start
Jan 20 02:08:26 debian-instance influxd-systemd-start.sh[6184]: ts=2025-01-20T02:08:26.701124Z lvl=info msg="Open store (end)" log_id=0uCNLCIG000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.053ms
Jan 20 02:08:26 debian-instance influxd-systemd-start.sh[6184]: ts=2025-01-20T02:08:26.701146Z lvl=info msg="Starting retention policy enforcement service" log_id=0uCNLCIG000 service=retention check_interval=30m
Jan 20 02:08:26 debian-instance influxd-systemd-start.sh[6184]: ts=2025-01-20T02:08:26.701153Z lvl=info msg="Starting precreation service" log_id=0uCNLCIG000 service=shard-precreation check_interval=10m advance_period=30m
Jan 20 02:08:26 debian-instance influxd-systemd-start.sh[6184]: ts=2025-01-20T02:08:26.701563Z lvl=info msg="Starting query controller" log_id=0uCNLCIG000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Jan 20 02:08:26 debian-instance influxd-systemd-start.sh[6184]: ts=2025-01-20T02:08:26.702567Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0uCNLCIG000 max_select_point=0 max_select_series=0 max_select_buckets=0
Jan 20 02:08:26 debian-instance influxd-systemd-start.sh[6184]: ts=2025-01-20T02:08:26.706713Z lvl=info msg=Listening log_id=0uCNLCIG000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Jan 20 02:08:26 debian-instance influxd-systemd-start.sh[6199]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 02:08:26 debian-instance influxd-systemd-start.sh[6210]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 02:08:26 debian-instance influxd-systemd-start.sh[6183]: InfluxDB started
Jan 20 02:08:26 debian-instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 20 02:08:27 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 02:08:37 debian-instance influxd-systemd-start.sh[6184]: ts=2025-01-20T02:08:37.358241Z lvl=info msg="index opened with 8 partitions" log_id=0uCNLCIG000 service=storage-engine index=tsi
Jan 20 02:08:37 debian-instance influxd-systemd-start.sh[6184]: ts=2025-01-20T02:08:37.358619Z lvl=info msg="loading changes (start)" log_id=0uCNLCIG000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/49aea68e2d4eb926/autogen/1/fields.idxl op_event=start
Jan 20 02:08:37 debian-instance influxd-systemd-start.sh[6184]: ts=2025-01-20T02:08:37.358651Z lvl=info msg="loading changes (end)" log_id=0uCNLCIG000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/49aea68e2d4eb926/autogen/1/fields.idxl op_event=end op_elapsed=0.036ms
Jan 20 02:08:37 debian-instance influxd-systemd-start.sh[6184]: ts=2025-01-20T02:08:37.358865Z lvl=info msg="Reindexing TSM data" log_id=0uCNLCIG000 service=storage-engine engine=tsm1 db_shard_id=1
Jan 20 02:08:37 debian-instance influxd-systemd-start.sh[6184]: ts=2025-01-20T02:08:37.358878Z lvl=info msg="Reindexing WAL data" log_id=0uCNLCIG000 service=storage-engine engine=tsm1 db_shard_id=1
Jan 20 02:08:37 debian-instance influxd-systemd-start.sh[6184]: ts=2025-01-20T02:08:37.367968Z lvl=info msg="saving field index changes (start)" log_id=0uCNLCIG000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 20 02:08:37 debian-instance influxd-systemd-start.sh[6184]: ts=2025-01-20T02:08:37.369205Z lvl=info msg="saving field index changes (end)" log_id=0uCNLCIG000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=1.253ms
Jan 20 02:08:47 debian-instance influxd-systemd-start.sh[6184]: ts=2025-01-20T02:08:47.339718Z lvl=info msg="saving field index changes (start)" log_id=0uCNLCIG000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 20 02:08:47 debian-instance influxd-systemd-start.sh[6184]: ts=2025-01-20T02:08:47.340293Z lvl=info msg="saving field index changes (end)" log_id=0uCNLCIG000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.582ms
Jan 20 02:08:57 debian-instance influxd-systemd-start.sh[6184]: ts=2025-01-20T02:08:57.338141Z lvl=info msg="saving field index changes (start)" log_id=0uCNLCIG000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 20 02:08:57 debian-instance influxd-systemd-start.sh[6184]: ts=2025-01-20T02:08:57.338853Z lvl=info msg="saving field index changes (end)" log_id=0uCNLCIG000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.718ms
Jan 20 02:08:59 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 02:08:59 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring:
```
</details>

<details>
<summary><b>TELEGRAF Logs</b></summary>

```
Jan 20 02:07:58 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 02:07:58 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 02:08:14 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 02:08:14 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 02:08:14 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 02:08:14 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 02:08:27 debian-instance systemd[1]: Starting telegraf.service - Telegraf...
Jan 20 02:08:27 debian-instance telegraf[6269]: 2025-01-20T02:08:27Z I! Loading config: /etc/telegraf/telegraf.conf
Jan 20 02:08:27 debian-instance telegraf[6269]: 2025-01-20T02:08:27Z I! Loading config: /etc/telegraf/telegraf.d/inputs.conf
Jan 20 02:08:27 debian-instance telegraf[6269]: 2025-01-20T02:08:27Z I! Loading config: /etc/telegraf/telegraf.d/output-localhost.conf
Jan 20 02:08:27 debian-instance telegraf[6269]: 2025-01-20T02:08:27Z I! Starting Telegraf 1.33.1 brought to you by InfluxData the makers of InfluxDB
Jan 20 02:08:27 debian-instance telegraf[6269]: 2025-01-20T02:08:27Z I! Available plugins: 236 inputs, 9 aggregators, 33 processors, 26 parsers, 63 outputs, 6 secret-stores
Jan 20 02:08:27 debian-instance telegraf[6269]: 2025-01-20T02:08:27Z I! Loaded inputs: cpu (2x) disk (2x) diskio (2x) interrupts kernel (2x) linux_sysctl_fs mem (2x) net netstat nstat processes (2x) swap (2x) system (2x)
Jan 20 02:08:27 debian-instance telegraf[6269]: 2025-01-20T02:08:27Z I! Loaded aggregators:
Jan 20 02:08:27 debian-instance telegraf[6269]: 2025-01-20T02:08:27Z I! Loaded processors:
Jan 20 02:08:27 debian-instance telegraf[6269]: 2025-01-20T02:08:27Z I! Loaded secretstores:
Jan 20 02:08:27 debian-instance telegraf[6269]: 2025-01-20T02:08:27Z I! Loaded outputs: influxdb_v2
Jan 20 02:08:27 debian-instance telegraf[6269]: 2025-01-20T02:08:27Z I! Tags enabled: host=debian-instance
Jan 20 02:08:27 debian-instance systemd[1]: Started telegraf.service - Telegraf.
Jan 20 02:08:27 debian-instance telegraf[6269]: 2025-01-20T02:08:27Z I! [agent] Config: Interval:10s, Quiet:false, Hostname:"debian-instance", Flush Interval:10s
Jan 20 02:08:27 debian-instance telegraf[6269]: 2025-01-20T02:08:27Z W! [agent] The default value of 'skip_processors_after_aggregators' will change to 'true' with Telegraf v1.40.0! If you need the current default behavior, please explicitly set the option to 'false'!
Jan 20 02:08:27 debian-instance telegraf[6269]: 2025-01-20T02:08:27Z W! DeprecationWarning: Value "false" for option "ignore_protocol_stats" of plugin "inputs.net" deprecated since version 1.27.3 and will be removed in 1.36.0: use the 'inputs.nstat' plugin instead for protocol stats
Jan 20 02:08:27 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 02:08:30 debian-instance telegraf[6269]: 2025-01-20T02:08:30Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Jan 20 02:08:30 debian-instance telegraf[6269]: 2025-01-20T02:08:30Z W! [inputs.diskio] Unable to gather disk name for "sda15": error reading /dev/.udev/db/block:sda15: stat /dev/.udev/db/block:sda15: no such file or directory
Jan 20 02:08:30 debian-instance telegraf[6269]: 2025-01-20T02:08:30Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Jan 20 02:08:30 debian-instance telegraf[6269]: 2025-01-20T02:08:30Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Jan 20 02:08:30 debian-instance telegraf[6269]: 2025-01-20T02:08:30Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Jan 20 02:08:30 debian-instance telegraf[6269]: 2025-01-20T02:08:30Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Jan 20 02:08:30 debian-instance telegraf[6269]: 2025-01-20T02:08:30Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Jan 20 02:08:30 debian-instance telegraf[6269]: 2025-01-20T02:08:30Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Jan 20 02:08:30 debian-instance telegraf[6269]: 2025-01-20T02:08:30Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Jan 20 02:08:30 debian-instance telegraf[6269]: 2025-01-20T02:08:30Z W! [inputs.diskio] Unable to gather disk name for "sda14": error reading /dev/.udev/db/block:sda14: stat /dev/.udev/db/block:sda14: no such file or directory
Jan 20 02:08:30 debian-instance telegraf[6269]: 2025-01-20T02:08:30Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Jan 20 02:08:30 debian-instance telegraf[6269]: 2025-01-20T02:08:30Z W! [inputs.diskio] Unable to gather disk name for "sda14": error reading /dev/.udev/db/block:sda14: stat /dev/.udev/db/block:sda14: no such file or directory
Jan 20 02:08:30 debian-instance telegraf[6269]: 2025-01-20T02:08:30Z W! [inputs.diskio] Unable to gather disk name for "sda15": error reading /dev/.udev/db/block:sda15: stat /dev/.udev/db/block:sda15: no such file or directory
Jan 20 02:08:30 debian-instance telegraf[6269]: 2025-01-20T02:08:30Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Jan 20 02:08:30 debian-instance telegraf[6269]: 2025-01-20T02:08:30Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Jan 20 02:08:30 debian-instance telegraf[6269]: 2025-01-20T02:08:30Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Jan 20 02:08:30 debian-instance telegraf[6269]: 2025-01-20T02:08:30Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Jan 20 02:08:30 debian-instance telegraf[6269]: 2025-01-20T02:08:30Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Jan 20 02:08:30 debian-instance telegraf[6269]: 2025-01-20T02:08:30Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Jan 20 02:08:30 debian-instance telegraf[6269]: 2025-01-20T02:08:30Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Jan 20 02:08:59 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 02:08:59 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
```
</details>

<details>
<summary><b>LOKI Logs</b></summary>

```
Jan 20 02:08:14 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 20 02:08:14 debian-instance loki[5201]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 20 02:08:14 debian-instance loki[5201]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 20 02:08:14 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 20 02:08:14 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 20 02:08:16 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 1.
Jan 20 02:08:16 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 20 02:08:16 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 20 02:08:16 debian-instance loki[5390]: mkdir /var/lib/loki: permission denied
Jan 20 02:08:16 debian-instance loki[5390]: error initialising module: ruler-storage
Jan 20 02:08:16 debian-instance loki[5390]: github.com/grafana/dskit/modules.(*Manager).initModule
Jan 20 02:08:16 debian-instance loki[5390]:         /src/loki/vendor/github.com/grafana/dskit/modules/modules.go:138
Jan 20 02:08:16 debian-instance loki[5390]: github.com/grafana/dskit/modules.(*Manager).InitModuleServices
Jan 20 02:08:16 debian-instance loki[5390]:         /src/loki/vendor/github.com/grafana/dskit/modules/modules.go:108
Jan 20 02:08:16 debian-instance loki[5390]: github.com/grafana/loki/v3/pkg/loki.(*Loki).Run
Jan 20 02:08:16 debian-instance loki[5390]:         /src/loki/pkg/loki/loki.go:492
Jan 20 02:08:16 debian-instance loki[5390]: main.main
Jan 20 02:08:16 debian-instance loki[5390]:         /src/loki/cmd/loki/main.go:129
Jan 20 02:08:16 debian-instance loki[5390]: runtime.main
Jan 20 02:08:16 debian-instance loki[5390]:         /usr/local/go/src/runtime/proc.go:272
Jan 20 02:08:16 debian-instance loki[5390]: runtime.goexit
Jan 20 02:08:16 debian-instance loki[5390]:         /usr/local/go/src/runtime/asm_amd64.s:1700
Jan 20 02:08:16 debian-instance loki[5390]: level=info ts=2025-01-20T02:08:16.653196039Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 20 02:08:16 debian-instance loki[5390]: level=info ts=2025-01-20T02:08:16.653393379Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 20 02:08:16 debian-instance loki[5390]: level=error ts=2025-01-20T02:08:16.653584677Z caller=log.go:216 msg="error running loki" err="mkdir /var/lib/loki: permission denied\nerror initialising module: ruler-storage\ngithub.com/grafana/dskit/modules.(*Manager).initModule\n\t/src/loki/vendor/github.com/grafana/dskit/modules/modules.go:138\ngithub.com/grafana/dskit/modules.(*Manager).InitModuleServices\n\t/src/loki/vendor/github.com/grafana/dskit/modules/modules.go:108\ngithub.com/grafana/loki/v3/pkg/loki.(*Loki).Run\n\t/src/loki/pkg/loki/loki.go:492\nmain.main\n\t/src/loki/cmd/loki/main.go:129\nruntime.main\n\t/usr/local/go/src/runtime/proc.go:272\nruntime.goexit\n\t/usr/local/go/src/runtime/asm_amd64.s:1700"
Jan 20 02:08:16 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 20 02:08:16 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 20 02:08:18 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 2.
Jan 20 02:08:18 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 20 02:08:18 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.897136007Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.897172054Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.899934438Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.905359326Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.824µs distinct_users_len=0 distinct_users=
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.905407015Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.905955717Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.906042996Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.906084544Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.906113849Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.909277444Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.910960647Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.9141212Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.914163186Z caller=module_service.go:82 msg=starting module=server
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.914186652Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.914196992Z caller=module_service.go:82 msg=starting module=memberlist-kv
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.914210517Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.914290226Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.91436133Z caller=module_service.go:82 msg=starting module=store
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.914388918Z caller=module_service.go:82 msg=starting module=ring
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.914420591Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=scheduler
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.914428846Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.914434444Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.914476162Z caller=module_service.go:82 msg=starting module=analytics
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.91456956Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.914583235Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.914620906Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.914656683Z caller=module_service.go:82 msg=starting module=ingester-querier
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.914731363Z caller=module_service.go:82 msg=starting module=ruler
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.91474601Z caller=ruler.go:533 msg="ruler up and running"
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.914760454Z caller=module_service.go:82 msg=starting module=compactor
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.914800429Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.914826902Z caller=module_service.go:82 msg=starting module=ingester
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.91484707Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.914880512Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.914887893Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=compactor
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.914895557Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.914901822Z caller=module_service.go:82 msg=starting module=distributor
Jan 20 02:08:18 debian-instance loki[5674]: level=error ts=2025-01-20T02:08:18.914931217Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.914979097Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=debian-instance ring=distributor
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.914995024Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.915001235Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.915038004Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.915058553Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=217.634µs errors=false
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.915068121Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.915534274Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=693.045µs errors=false
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.91554843Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.915556044Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=714.725µs
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.915711539Z caller=wal.go:156 msg=started component=wal
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.915791315Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.915811897Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=2.493751975s
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.915826271Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Jan 20 02:08:18 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:18.915872096Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Jan 20 02:08:19 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:19.029049565Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Jan 20 02:08:19 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:19.029120047Z caller=module_service.go:82 msg=starting module=query-scheduler
Jan 20 02:08:19 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:19.029191931Z caller=module_service.go:82 msg=starting module=query-frontend
Jan 20 02:08:19 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:19.029255641Z caller=module_service.go:82 msg=starting module=querier
Jan 20 02:08:19 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:19.075484876Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Jan 20 02:08:19 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:19.075549377Z caller=loki.go:542 msg="Loki started" startup_time=189.941706ms
Jan 20 02:08:22 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:22.029421058Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Jan 20 02:08:22 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:22.029444074Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Jan 20 02:08:24 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:24.076454594Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Jan 20 02:08:24 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:24.076510188Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Jan 20 02:08:27 debian-instance systemd[1]: Stopping loki.service - Loki service...
Jan 20 02:08:27 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:27.944194701Z caller=signals.go:62 msg="=== received SIGINT/SIGTERM ===\n*** exiting"
Jan 20 02:08:27 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:27.944382516Z caller=manager.go:267 msg="stopping user managers"
Jan 20 02:08:27 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:27.944394168Z caller=manager.go:281 msg="all user managers stopped"
Jan 20 02:08:27 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:27.94440096Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 20 02:08:27 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:27.944424565Z caller=module_service.go:120 msg="module stopped" module=ruler
Jan 20 02:08:27 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:27.944722483Z caller=basic_lifecycler.go:240 component=distributor msg="ring lifecycler is shutting down" ring=distributor
Jan 20 02:08:27 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:27.944826388Z caller=basic_lifecycler.go:405 component=distributor msg="unregistering instance from ring" ring=distributor
Jan 20 02:08:27 debian-instance loki[5674]: level=error ts=2025-01-20T02:08:27.944821357Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 20 02:08:27 debian-instance loki[5674]: level=error ts=2025-01-20T02:08:27.94484954Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 20 02:08:27 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:27.944855111Z caller=basic_lifecycler.go:280 component=distributor msg="instance removed from the ring" ring=distributor
Jan 20 02:08:27 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:27.944854867Z caller=wal.go:144 msg=stopped component=wal
Jan 20 02:08:27 debian-instance loki[5674]: level=error ts=2025-01-20T02:08:27.944861533Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 20 02:08:27 debian-instance loki[5674]: level=error ts=2025-01-20T02:08:27.944872213Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 20 02:08:27 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:27.944868743Z caller=lifecycler.go:594 component=ingester msg="lifecycler loop() exited gracefully" ring=ingester
Jan 20 02:08:27 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:27.94488313Z caller=lifecycler.go:977 component=ingester msg="changing instance state from" old_state=ACTIVE new_state=LEAVING ring=ingester
Jan 20 02:08:27 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:27.944961407Z caller=lifecycler.go:1056 component=ingester msg="transfers are disabled"
Jan 20 02:08:27 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:27.944970614Z caller=lifecycler.go:1073 component=ingester msg="lifecycler entering final sleep before shutdown" final_sleep=0s
Jan 20 02:08:27 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:27.945020277Z caller=lifecycler.go:646 component=ingester msg="instance removed from the KV store" ring=ingester
Jan 20 02:08:27 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:27.945055032Z caller=compactor.go:475 msg="compactor exiting"
Jan 20 02:08:27 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:27.945071553Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=compactor
Jan 20 02:08:27 debian-instance loki[5674]: level=error ts=2025-01-20T02:08:27.945125588Z caller=compactor.go:534 msg="failed to run compaction" err="context canceled"
Jan 20 02:08:27 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:27.945136248Z caller=compactor.go:592 msg="compactor started"
Jan 20 02:08:27 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:27.945134802Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=compactor
Jan 20 02:08:27 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:27.945170899Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=compactor
Jan 20 02:08:27 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:27.945178136Z caller=module_service.go:120 msg="module stopped" module=distributor
Jan 20 02:08:27 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:27.945323077Z caller=module_service.go:120 msg="module stopped" module=querier
Jan 20 02:08:27 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:27.945325208Z caller=module_service.go:120 msg="module stopped" module=ingester
Jan 20 02:08:27 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:27.945341378Z caller=module_service.go:120 msg="module stopped" module=compactor
Jan 20 02:08:27 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:27.945370206Z caller=module_service.go:120 msg="module stopped" module=ingester-querier
Jan 20 02:08:27 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:27.945628696Z caller=table_manager.go:77 index-store=tsdb-2024-05-30 msg="stopping table manager"
Jan 20 02:08:27 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:27.945650798Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 20 02:08:27 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:27.945666988Z caller=module_service.go:120 msg="module stopped" module=store
Jan 20 02:08:28 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:28.444863203Z caller=module_service.go:120 msg="module stopped" module=query-frontend
Jan 20 02:08:28 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:28.444938101Z caller=module_service.go:120 msg="module stopped" module=query-frontend-tripperware
Jan 20 02:08:28 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:28.444982614Z caller=module_service.go:120 msg="module stopped" module=query-scheduler
Jan 20 02:08:28 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:28.445009013Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=scheduler
Jan 20 02:08:28 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:28.445104262Z caller=module_service.go:120 msg="module stopped" module=cache-generation-loader
Jan 20 02:08:28 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:28.445116254Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=scheduler
Jan 20 02:08:28 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:28.445144147Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=scheduler
Jan 20 02:08:28 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:28.445168656Z caller=module_service.go:120 msg="module stopped" module=query-scheduler-ring
Jan 20 02:08:58 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:58.92006959Z caller=module_service.go:120 msg="module stopped" module=analytics
Jan 20 02:08:58 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:58.931206977Z caller=module_service.go:120 msg="module stopped" module=ring
Jan 20 02:08:58 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:58.931249196Z caller=module_service.go:120 msg="module stopped" module=memberlist-kv
Jan 20 02:08:58 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:58.931638167Z caller=modules.go:1917 msg="server stopped"
Jan 20 02:08:58 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:58.93165032Z caller=module_service.go:120 msg="module stopped" module=server
Jan 20 02:08:58 debian-instance loki[5674]: level=info ts=2025-01-20T02:08:58.931662072Z caller=loki.go:542 msg="Loki stopped" running_time=40.046055174s
Jan 20 02:08:58 debian-instance systemd[1]: loki.service: Deactivated successfully.
Jan 20 02:08:58 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 20 02:08:58 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:58.993847064Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:58.99389278Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.000152729Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.007812338Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.007943233Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.312µs distinct_users_len=0 distinct_users=
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.007971797Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.00824082Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.00828898Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.008319688Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.009180289Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.011267527Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.014546995Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.014620914Z caller=module_service.go:82 msg=starting module=server
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.014805787Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.014822388Z caller=module_service.go:82 msg=starting module=memberlist-kv
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.014841073Z caller=module_service.go:82 msg=starting module=ring
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.015146144Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.015210304Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.015209816Z caller=module_service.go:82 msg=starting module=ingester-querier
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.015224964Z caller=module_service.go:82 msg=starting module=analytics
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.015252052Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.015289202Z caller=module_service.go:82 msg=starting module=store
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.015523941Z caller=module_service.go:82 msg=starting module=ingester
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.015549389Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.015603881Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.015646771Z caller=module_service.go:82 msg=starting module=ruler
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.015641662Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=scheduler
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.015658132Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.01566231Z caller=ruler.go:533 msg="ruler up and running"
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.015684705Z caller=module_service.go:82 msg=starting module=distributor
Jan 20 02:08:59 debian-instance loki[6347]: level=error ts=2025-01-20T02:08:59.015720202Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.015732572Z caller=module_service.go:82 msg=starting module=compactor
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.015760838Z caller=ring.go:316 component=distributor msg="ring doesn't exist in KV store yet"
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.015782275Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.015781513Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.015795009Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.015831807Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.015831961Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=debian-instance ring=distributor
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.015837027Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=compactor
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.015843219Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.015861202Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=313.737µs errors=false
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.015871462Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.016012268Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.016021936Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.016070818Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.016111441Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=563.785µs errors=false
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.016123994Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.016130847Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=583.081µs
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.016170895Z caller=wal.go:156 msg=started component=wal
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.019590297Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.019588633Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=69.953637ms
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.019645731Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.019705924Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.120269068Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.120357734Z caller=module_service.go:82 msg=starting module=query-scheduler
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.12047303Z caller=module_service.go:82 msg=starting module=query-frontend
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.120483212Z caller=module_service.go:82 msg=starting module=querier
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.136466801Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Jan 20 02:08:59 debian-instance loki[6347]: level=info ts=2025-01-20T02:08:59.136539807Z caller=loki.go:542 msg="Loki started" startup_time=156.694988ms
Jan 20 02:09:02 debian-instance loki[6347]: level=info ts=2025-01-20T02:09:02.12086151Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Jan 20 02:09:02 debian-instance loki[6347]: level=info ts=2025-01-20T02:09:02.120892541Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Jan 20 02:09:04 debian-instance loki[6347]: level=info ts=2025-01-20T02:09:04.137474508Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Jan 20 02:09:04 debian-instance loki[6347]: level=info ts=2025-01-20T02:09:04.137554888Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Jan 20 02:09:09 debian-instance loki[6347]: level=info ts=2025-01-20T02:09:09.121284815Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Jan 20 02:09:29 debian-instance loki[6347]: level=info ts=2025-01-20T02:09:29.020691709Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Jan 20 02:09:29 debian-instance loki[6347]: level=info ts=2025-01-20T02:09:29.020709603Z caller=recalculate_owned_streams.go:63 msg="detected ring changes, re-evaluating streams ownership"
Jan 20 02:09:29 debian-instance loki[6347]: level=info ts=2025-01-20T02:09:29.020721926Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Jan 20 02:09:44 debian-instance loki[6347]: level=info ts=2025-01-20T02:09:44.454199064Z caller=roundtrip.go:359 org_id=fake traceID=353f8fc981f83153 msg="executing query" type=range query="{job=\"loki.source.journal.read\"}" start=2025-01-20T02:04:44.453133949Z end=2025-01-20T02:09:44.453133949Z start_delta=5m0.001061969s end_delta=1.062129ms length=5m0s step=1000 query_hash=1494052604
Jan 20 02:09:44 debian-instance loki[6347]: level=info ts=2025-01-20T02:09:44.455313231Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=false table=index_20108 wait_for_lock=972ns
Jan 20 02:09:44 debian-instance loki[6347]: level=info ts=2025-01-20T02:09:44.455359036Z caller=table_manager.go:204 index-store=tsdb-2024-05-30 msg="downloading all files for table" table=index_20108
Jan 20 02:09:44 debian-instance loki[6347]: ts=2025-01-20T02:09:44.455700566Z caller=spanlogger.go:111 table-name=index_20108 user-id=fake user=fake caller=log.go:168 level=info msg="init index set" duration=102.943µs success=true
Jan 20 02:09:44 debian-instance loki[6347]: ts=2025-01-20T02:09:44.455715324Z caller=spanlogger.go:111 table-name=index_20108 user=fake caller=log.go:168 level=info msg="init index set" duration=215.013µs success=true
Jan 20 02:09:44 debian-instance loki[6347]: ts=2025-01-20T02:09:44.455722988Z caller=spanlogger.go:111 table-name=index_20108 user-id=fake user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=102.943µs
Jan 20 02:09:44 debian-instance loki[6347]: ts=2025-01-20T02:09:44.45572894Z caller=spanlogger.go:111 table-name=index_20108 user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=215.013µs
Jan 20 02:09:44 debian-instance loki[6347]: level=info ts=2025-01-20T02:09:44.455813508Z caller=metrics.go:409 org_id=fake traceID=353f8fc981f83153 latency=fast query_type=stats start=2025-01-20T02:04:14Z end=2025-01-20T02:09:44Z start_delta=5m30.455810693s end_delta=455.810913ms length=5m30s duration=842.979µs status=200 query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 total_entries=1
Jan 20 02:09:44 debian-instance loki[6347]: level=info ts=2025-01-20T02:09:44.457437365Z caller=engine.go:263 component=querier org_id=fake traceID=353f8fc981f83153 msg="executing query" query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 type=range length=5m0s step=1s
Jan 20 02:09:44 debian-instance loki[6347]: level=info ts=2025-01-20T02:09:44.459639172Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20108 wait_for_lock=902ns
Jan 20 02:09:44 debian-instance loki[6347]: level=info ts=2025-01-20T02:09:44.45994252Z caller=metrics.go:237 component=querier org_id=fake traceID=353f8fc981f83153 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.006794285s end_delta=6.794435ms step=1s duration=2.451685ms status=200 limit=2 returned_lines=2 throughput=51MB total_bytes=124kB total_bytes_structured_metadata=9.1kB lines_per_second=464986 total_lines=1140 post_filter_lines=1140 total_entries=2 store_chunks_download_time=0s queue_time=57.528µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=122.499µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=124kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1140 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 20 02:09:44 debian-instance loki[6347]: level=info ts=2025-01-20T02:09:44.461106928Z caller=metrics.go:237 component=frontend org_id=fake traceID=353f8fc981f83153 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.007964884s end_delta=7.965024ms step=1s duration=6.750089ms status=200 limit=2 returned_lines=0 throughput=18MB total_bytes=124kB total_bytes_structured_metadata=9.1kB lines_per_second=168886 total_lines=1140 post_filter_lines=1140 total_entries=2 store_chunks_download_time=0s queue_time=58µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=122.499µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=124kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1140 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 20 02:09:45 debian-instance loki[6347]: level=info ts=2025-01-20T02:09:45.238468743Z caller=roundtrip.go:359 org_id=fake traceID=003576177b4057b6 msg="executing query" type=range query="{job=~\"loki.*|systemd-journal|alloy.*\"}" start=2025-01-20T02:04:44Z end=2025-01-20T02:09:45.237472396Z start_delta=5m1.238464886s end_delta=992.6µs length=5m1.237472396s step=1000 query_hash=678938088
Jan 20 02:09:45 debian-instance loki[6347]: level=info ts=2025-01-20T02:09:45.239103939Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20108 wait_for_lock=1.864µs
Jan 20 02:09:45 debian-instance loki[6347]: level=info ts=2025-01-20T02:09:45.23926822Z caller=metrics.go:409 org_id=fake traceID=003576177b4057b6 latency=fast query_type=stats start=2025-01-20T02:04:14Z end=2025-01-20T02:09:45Z start_delta=5m31.239264633s end_delta=239.264844ms length=5m31s duration=324.076µs status=200 query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 total_entries=1
Jan 20 02:09:45 debian-instance loki[6347]: level=info ts=2025-01-20T02:09:45.240046815Z caller=engine.go:263 component=querier org_id=fake traceID=003576177b4057b6 msg="executing query" query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 type=range length=5m1.237472396s step=1s
Jan 20 02:09:45 debian-instance loki[6347]: level=info ts=2025-01-20T02:09:45.241788988Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20108 wait_for_lock=751ns
Jan 20 02:09:45 debian-instance loki[6347]: level=info ts=2025-01-20T02:09:45.242044927Z caller=metrics.go:237 component=querier org_id=fake traceID=003576177b4057b6 latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m1.237472396s start_delta=5m1.242035881s end_delta=4.563605ms step=1s duration=1.961253ms status=200 limit=10 returned_lines=10 throughput=67MB total_bytes=131kB total_bytes_structured_metadata=9.2kB lines_per_second=588909 total_lines=1155 post_filter_lines=1155 total_entries=10 store_chunks_download_time=0s queue_time=25.618µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=109.629µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=131kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1155 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 20 02:09:45 debian-instance loki[6347]: level=info ts=2025-01-20T02:09:45.242682024Z caller=metrics.go:237 component=frontend org_id=fake traceID=003576177b4057b6 latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m1.237472396s start_delta=5m1.242672856s end_delta=5.200611ms step=1s duration=4.047671ms status=200 limit=10 returned_lines=0 throughput=32MB total_bytes=131kB total_bytes_structured_metadata=9.2kB lines_per_second=285349 total_lines=1155 post_filter_lines=1155 total_entries=10 store_chunks_download_time=0s queue_time=26µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=109.629µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=131kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1155 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
```
</details>

<details>
<summary><b>ALLOY Logs</b></summary>

```
Jan 20 02:08:59 debian-instance systemd[1]: Started alloy.service - Vendor-agnostic OpenTelemetry Collector distribution with programmable pipelines.
Jan 20 02:08:59 debian-instance alloy[6435]: ts=2025-01-20T02:08:59.812115258Z level=info "boringcrypto enabled"=false
Jan 20 02:08:59 debian-instance alloy[6435]: ts=2025-01-20T02:08:59.811107962Z level=info source=/go/pkg/mod/github.com/!kim!machine!gun/automemlimit@v0.6.0/memlimit/memlimit.go:170 msg="memory is not limited, skipping: %v" package=github.com/KimMachineGun/automemlimit/memlimit !BADKEY="memory is not limited"
Jan 20 02:08:59 debian-instance alloy[6435]: ts=2025-01-20T02:08:59.812172735Z level=info msg="no peer discovery configured: both join and discover peers are empty" service=cluster
Jan 20 02:08:59 debian-instance alloy[6435]: ts=2025-01-20T02:08:59.812178125Z level=info msg="starting complete graph evaluation" controller_path=/ controller_id="" trace_id=829e703fb685bcc380d105c9c121b4ad
Jan 20 02:08:59 debian-instance alloy[6435]: ts=2025-01-20T02:08:59.812188084Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=829e703fb685bcc380d105c9c121b4ad node_id=otel duration=2.305µs
Jan 20 02:08:59 debian-instance alloy[6435]: ts=2025-01-20T02:08:59.812194386Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=829e703fb685bcc380d105c9c121b4ad node_id=livedebugging duration=8.005µs
Jan 20 02:08:59 debian-instance alloy[6435]: ts=2025-01-20T02:08:59.812200227Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=829e703fb685bcc380d105c9c121b4ad node_id=tracing duration=3.257µs
Jan 20 02:08:59 debian-instance alloy[6435]: ts=2025-01-20T02:08:59.812206649Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=829e703fb685bcc380d105c9c121b4ad node_id=logging duration=107.832µs
Jan 20 02:08:59 debian-instance alloy[6435]: ts=2025-01-20T02:08:59.81225007Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=829e703fb685bcc380d105c9c121b4ad node_id=remotecfg duration=34.484µs
Jan 20 02:08:59 debian-instance alloy[6435]: ts=2025-01-20T02:08:59.812272452Z level=info msg="applying non-TLS config to HTTP server" service=http
Jan 20 02:08:59 debian-instance alloy[6435]: ts=2025-01-20T02:08:59.812281609Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=829e703fb685bcc380d105c9c121b4ad node_id=http duration=14.948µs
Jan 20 02:08:59 debian-instance alloy[6435]: ts=2025-01-20T02:08:59.812295245Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=829e703fb685bcc380d105c9c121b4ad node_id=cluster duration=972ns
Jan 20 02:08:59 debian-instance alloy[6435]: ts=2025-01-20T02:08:59.812344537Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=829e703fb685bcc380d105c9c121b4ad node_id=ui duration=811ns
Jan 20 02:08:59 debian-instance alloy[6435]: ts=2025-01-20T02:08:59.812787526Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=829e703fb685bcc380d105c9c121b4ad node_id=loki.write.localhost duration=432.71µs
Jan 20 02:08:59 debian-instance alloy[6435]: ts=2025-01-20T02:08:59.812955711Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=829e703fb685bcc380d105c9c121b4ad node_id=loki.relabel.journal duration=152.345µs
Jan 20 02:08:59 debian-instance alloy[6435]: ts=2025-01-20T02:08:59.81434392Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=829e703fb685bcc380d105c9c121b4ad node_id=loki.source.journal.read duration=1.373231ms
Jan 20 02:08:59 debian-instance alloy[6435]: ts=2025-01-20T02:08:59.814389916Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=829e703fb685bcc380d105c9c121b4ad node_id=labelstore duration=25.428µs
Jan 20 02:08:59 debian-instance alloy[6435]: ts=2025-01-20T02:08:59.814401678Z level=info msg="finished complete graph evaluation" controller_path=/ controller_id="" trace_id=829e703fb685bcc380d105c9c121b4ad duration=2.391878ms
Jan 20 02:08:59 debian-instance alloy[6435]: ts=2025-01-20T02:08:59.814565148Z level=info msg="scheduling loaded components and services"
Jan 20 02:08:59 debian-instance alloy[6435]: ts=2025-01-20T02:08:59.814675774Z level=info msg="starting cluster node" service=cluster peers_count=0 peers="" advertise_addr=127.0.0.1:12345
Jan 20 02:08:59 debian-instance alloy[6435]: ts=2025-01-20T02:08:59.814917096Z level=info msg="peers changed" service=cluster peers_count=1 peers=debian-instance
Jan 20 02:08:59 debian-instance alloy[6435]: ts=2025-01-20T02:08:59.8150756Z level=info msg="now listening for http traffic" service=http addr=0.0.0.0:12345
```
</details>


## Process Information

<details>
<summary><b>INFLUXD Processes</b></summary>

```
COMMAND  PID     USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
influxd 6184 influxdb  cwd       DIR               0,57      4096 227654 /
influxd 6184 influxdb  rtd       DIR               0,57      4096 227654 /
influxd 6184 influxdb  txt       REG               0,57 121321064 206181 /usr/bin/influxd
influxd 6184 influxdb  mem       REG               0,57   4194304 658719 /var/lib/influxdb/engine/data/49aea68e2d4eb926/_series/07/0000
influxd 6184 influxdb  mem       REG               0,57   4194304 658718 /var/lib/influxdb/engine/data/49aea68e2d4eb926/_series/06/0000
influxd 6184 influxdb  mem       REG               0,57   4194304 658717 /var/lib/influxdb/engine/data/49aea68e2d4eb926/_series/05/0000
influxd 6184 influxdb  mem       REG               0,57   4194304 658714 /var/lib/influxdb/engine/data/49aea68e2d4eb926/_series/04/0000
influxd 6184 influxdb  mem       REG               0,57   4194304 658713 /var/lib/influxdb/engine/data/49aea68e2d4eb926/_series/03/0000
influxd 6184 influxdb  mem       REG               0,57   4194304 658708 /var/lib/influxdb/engine/data/49aea68e2d4eb926/_series/02/0000
influxd 6184 influxdb  mem       REG               0,57   4194304 658707 /var/lib/influxdb/engine/data/49aea68e2d4eb926/_series/01/0000
influxd 6184 influxdb  mem       REG               0,57   4194304 658698 /var/lib/influxdb/engine/data/49aea68e2d4eb926/_series/00/0000
influxd 6184 influxdb  mem-W     REG               0,57    131072 658628 /var/lib/influxdb/influxd.bolt
influxd 6184 influxdb    0r      CHR                1,3       0t0     56 /dev/null
influxd 6184 influxdb    1u     unix 0xffff9a210c963b80       0t0  90835 type=STREAM (CONNECTED)
influxd 6184 influxdb    2u     unix 0xffff9a210c963b80       0t0  90835 type=STREAM (CONNECTED)
influxd 6184 influxdb    3uW     REG               0,57    131072 658628 /var/lib/influxdb/influxd.bolt
influxd 6184 influxdb    4u  a_inode               0,14         0  14436 [eventpoll:5,8,9]
influxd 6184 influxdb    5r     FIFO               0,13       0t0  91901 pipe
influxd 6184 influxdb    6w     FIFO               0,13       0t0  91901 pipe
influxd 6184 influxdb    7u      REG               0,57    122880 658640 /var/lib/influxdb/influxd.sqlite
influxd 6184 influxdb    8u     IPv6              93357       0t0    TCP *:8086 (LISTEN)
influxd 6184 influxdb    9u     IPv6              96674       0t0    TCP localhost:8086->localhost:59876 (ESTABLISHED)
influxd 6184 influxdb   10w      REG               0,57   4194304 658698 /var/lib/influxdb/engine/data/49aea68e2d4eb926/_series/00/0000
influxd 6184 influxdb   11w      REG               0,57   4194304 658707 /var/lib/influxdb/engine/data/49aea68e2d4eb926/_series/01/0000
influxd 6184 influxdb   12w      REG               0,57   4194304 658708 /var/lib/influxdb/engine/data/49aea68e2d4eb926/_series/02/0000
influxd 6184 influxdb   13w      REG               0,57   4194304 658713 /var/lib/influxdb/engine/data/49aea68e2d4eb926/_series/03/0000
influxd 6184 influxdb   14w      REG               0,57   4194304 658714 /var/lib/influxdb/engine/data/49aea68e2d4eb926/_series/04/0000
influxd 6184 influxdb   15w      REG               0,57   4194304 658717 /var/lib/influxdb/engine/data/49aea68e2d4eb926/_series/05/0000
influxd 6184 influxdb   16w      REG               0,57   4194304 658718 /var/lib/influxdb/engine/data/49aea68e2d4eb926/_series/06/0000
influxd 6184 influxdb   17w      REG               0,57   4194304 658719 /var/lib/influxdb/engine/data/49aea68e2d4eb926/_series/07/0000
influxd 6184 influxdb   18w      REG               0,57        45 658720 /var/lib/influxdb/engine/data/49aea68e2d4eb926/autogen/1/index/3/L0-00000001.tsl
influxd 6184 influxdb   19w      REG               0,57       117 658722 /var/lib/influxdb/engine/data/49aea68e2d4eb926/autogen/1/index/1/L0-00000001.tsl
influxd 6184 influxdb   20w      REG               0,57        90 658721 /var/lib/influxdb/engine/data/49aea68e2d4eb926/autogen/1/index/0/L0-00000001.tsl
influxd 6184 influxdb   21w      REG               0,57        36 658723 /var/lib/influxdb/engine/data/49aea68e2d4eb926/autogen/1/index/2/L0-00000001.tsl
influxd 6184 influxdb   22w      REG               0,57        90 658728 /var/lib/influxdb/engine/data/49aea68e2d4eb926/autogen/1/index/4/L0-00000001.tsl
influxd 6184 influxdb   23u      REG               0,57     75107 658737 /var/lib/influxdb/engine/wal/49aea68e2d4eb926/autogen/1/_00001.wal
influxd 6184 influxdb   24w      REG               0,57       126 658730 /var/lib/influxdb/engine/data/49aea68e2d4eb926/autogen/1/index/5/L0-00000001.tsl
influxd 6184 influxdb   25w      REG               0,57        45 658734 /var/lib/influxdb/engine/data/49aea68e2d4eb926/autogen/1/index/7/L0-00000001.tsl
influxd 6184 influxdb   26w      REG               0,57        90 658731 /var/lib/influxdb/engine/data/49aea68e2d4eb926/autogen/1/index/6/L0-00000001.tsl
```
</details>

<details>
<summary><b>TELEGRAF Processes</b></summary>

```
COMMAND   PID     USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
telegraf 6269 telegraf  cwd       DIR               0,57      4096 227654 /
telegraf 6269 telegraf  rtd       DIR               0,57      4096 227654 /
telegraf 6269 telegraf  txt       REG               0,57 277479576 205860 /usr/bin/telegraf
telegraf 6269 telegraf    0r      CHR                1,3       0t0     56 /dev/null
telegraf 6269 telegraf    1u     unix 0xffff9a20cd5c9100       0t0  92115 type=STREAM (CONNECTED)
telegraf 6269 telegraf    2u     unix 0xffff9a20cd5c9100       0t0  92115 type=STREAM (CONNECTED)
telegraf 6269 telegraf    3u     unix 0xffff9a20cd5c8880       0t0  92121 type=DGRAM (CONNECTED)
telegraf 6269 telegraf    4u  a_inode               0,14         0  14436 [eventpoll:3,5,15]
telegraf 6269 telegraf    5u  a_inode               0,14         0  14436 [eventfd:32]
telegraf 6269 telegraf    6u  a_inode               0,14         0  14436 [pidfd:1]
telegraf 6269 telegraf    7u  a_inode               0,14         0  14436 [pidfd:28]
telegraf 6269 telegraf    8u  a_inode               0,14         0  14436 [pidfd]
telegraf 6269 telegraf    9u  a_inode               0,14         0  14436 [pidfd:6184]
telegraf 6269 telegraf   10u  a_inode               0,14         0  14436 [pidfd]
telegraf 6269 telegraf   11u  a_inode               0,14         0  14436 [pidfd]
telegraf 6269 telegraf   12u  a_inode               0,14         0  14436 [pidfd]
telegraf 6269 telegraf   13u  a_inode               0,14         0  14436 [pidfd]
telegraf 6269 telegraf   14u  a_inode               0,14         0  14436 [pidfd:6269]
telegraf 6269 telegraf   15u     IPv4              93635       0t0    TCP localhost:59876->localhost:8086 (ESTABLISHED)
```
</details>

<details>
<summary><b>LOKI Processes</b></summary>

```
COMMAND  PID USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
loki    6347 loki  cwd       DIR               0,57      4096 227654 /
loki    6347 loki  rtd       DIR               0,57      4096 227654 /
loki    6347 loki  txt       REG               0,57 102408344 206139 /usr/bin/loki
loki    6347 loki    0r      CHR                1,3       0t0     56 /dev/null
loki    6347 loki    1u     unix 0xffff9a20446350c0       0t0  94284 type=STREAM (CONNECTED)
loki    6347 loki    2u     unix 0xffff9a20446350c0       0t0  94284 type=STREAM (CONNECTED)
loki    6347 loki    3u     unix 0xffff9a20c9b92200       0t0  93653 @00017 type=DGRAM (UNCONNECTED)
loki    6347 loki    4u  a_inode               0,14         0  14436 [eventpoll:3,5,6,7,8,9,10,13,14,15,16,17,18,19,20,21,22,25,26,27,28]
loki    6347 loki    5u  a_inode               0,14         0  14436 [eventfd:31]
loki    6347 loki    6u     IPv4              94407       0t0    UDP localhost:50640->localhost:6831 
loki    6347 loki    7u     unix 0xffff9a20c9b91dc0       0t0  93655 type=DGRAM (CONNECTED)
loki    6347 loki    8u     IPv6              94414       0t0    TCP *:3100 (LISTEN)
loki    6347 loki    9u     IPv6              94415       0t0    TCP *:9095 (LISTEN)
loki    6347 loki   10u     IPv4              94416       0t0    TCP localhost:40766->localhost:9095 (ESTABLISHED)
loki    6347 loki   11w      REG                8,1         0 658700 /tmp/loki/tsdb-shipper-active/wal/filesystem_2024-05-30/1737338939/00000000
loki    6347 loki   12w      REG                8,1    163295 658701 /tmp/loki/wal/00000001
loki    6347 loki   13u     IPv6              94452       0t0    TCP localhost:9095->localhost:40766 (ESTABLISHED)
loki    6347 loki   14u     IPv4              96963       0t0    TCP localhost:44768->localhost:9095 (ESTABLISHED)
loki    6347 loki   15u     IPv6              94645       0t0    TCP localhost:9095->localhost:44768 (ESTABLISHED)
loki    6347 loki   16u     IPv6              94737       0t0    TCP localhost:3100->localhost:40098 (ESTABLISHED)
loki    6347 loki   17u     IPv4              95783       0t0    TCP localhost:44770->localhost:9095 (ESTABLISHED)
loki    6347 loki   18u     IPv6              94739       0t0    TCP localhost:9095->localhost:44770 (ESTABLISHED)
loki    6347 loki   19u     IPv4              94906       0t0    TCP localhost:44784->localhost:9095 (ESTABLISHED)
loki    6347 loki   20u     IPv6              97290       0t0    TCP localhost:9095->localhost:44784 (ESTABLISHED)
loki    6347 loki   21u     IPv4             100416       0t0    TCP localhost:44794->localhost:9095 (ESTABLISHED)
loki    6347 loki   22u     IPv6              98931       0t0    TCP localhost:9095->localhost:44794 (ESTABLISHED)
loki    6347 loki   23u  a_inode               0,14         0  14436 [pidfd:6347]
loki    6347 loki   25u     IPv4             129087       0t0    TCP debian-instance:57132->debian-instance:9095 (ESTABLISHED)
loki    6347 loki   26u     IPv6             128726       0t0    TCP debian-instance:9095->debian-instance:57132 (ESTABLISHED)
loki    6347 loki   27u     IPv4             127504       0t0    TCP localhost:59916->localhost:9095 (ESTABLISHED)
loki    6347 loki   28u     IPv6             128728       0t0    TCP localhost:9095->localhost:59916 (ESTABLISHED)
```
</details>

<details>
<summary><b>ALLOY Processes</b></summary>

```
COMMAND  PID  USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
alloy   6435 alloy  cwd       DIR               0,57      4096 678758 /var/lib/alloy
alloy   6435 alloy  rtd       DIR               0,57      4096 227654 /
alloy   6435 alloy  txt       REG               0,57 303806752 205877 /usr/bin/alloy
alloy   6435 alloy  mem       REG               0,57   8388608 205829 /var/log/journal/a14692cc648f4924a797ab98a26a3656/system.journal
alloy   6435 alloy  mem       REG               0,57    157768 543281 /usr/lib/x86_64-linux-gnu/libgpg-error.so.0.33.1
alloy   6435 alloy  mem       REG               0,57    149952 543287 /usr/lib/x86_64-linux-gnu/liblz4.so.1.9.4
alloy   6435 alloy  mem       REG               0,57    763816 543352 /usr/lib/x86_64-linux-gnu/libzstd.so.1.5.4
alloy   6435 alloy  mem       REG               0,57    190456 543289 /usr/lib/x86_64-linux-gnu/liblzma.so.5.4.1
alloy   6435 alloy  mem       REG               0,57   1332480 543275 /usr/lib/x86_64-linux-gnu/libgcrypt.so.20.4.1
alloy   6435 alloy  mem       REG               0,57     47288 543256 /usr/lib/x86_64-linux-gnu/libcap.so.2.66
alloy   6435 alloy  mem       REG               0,57    844736 543332 /usr/lib/x86_64-linux-gnu/libsystemd.so.0.35.0
alloy   6435 alloy  mem       REG               0,57   1922136 543251 /usr/lib/x86_64-linux-gnu/libc.so.6
alloy   6435 alloy  mem       REG               0,57     14480 543264 /usr/lib/x86_64-linux-gnu/libdl.so.2
alloy   6435 alloy  mem       REG               0,57     14480 543317 /usr/lib/x86_64-linux-gnu/libpthread.so.0
alloy   6435 alloy  mem       REG               0,57    210904 543233 /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2
alloy   6435 alloy    0r      CHR                1,3       0t0     56 /dev/null
alloy   6435 alloy    1u     unix 0xffff9a208a5c2a80       0t0  94578 type=STREAM (CONNECTED)
alloy   6435 alloy    2u     unix 0xffff9a208a5c2a80       0t0  94578 type=STREAM (CONNECTED)
alloy   6435 alloy    3u     IPv6              94633       0t0    TCP *:12345 (LISTEN)
alloy   6435 alloy    4u  a_inode               0,14         0  14436 [eventpoll:3,5,9]
alloy   6435 alloy    5r     FIFO               0,13       0t0  95456 pipe
alloy   6435 alloy    6w     FIFO               0,13       0t0  95456 pipe
alloy   6435 alloy    7r  a_inode               0,14         0  14436 inotify
alloy   6435 alloy    8r      REG               0,57   8388608 205829 /var/log/journal/a14692cc648f4924a797ab98a26a3656/system.journal
alloy   6435 alloy    9u     IPv4              95782       0t0    TCP localhost:40098->localhost:3100 (ESTABLISHED)
```
</details>

