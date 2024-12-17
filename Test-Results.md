# Test Results: 2024-12-17T21:54:57Z

## Environment
- **OS:** Debian 12.8
- **Kernel:** 6.5.0-1025-azure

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
Dec 17 21:52:52 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 21:52:54 instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 17 21:52:54 instance influxd-systemd-start.sh[2402]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 17 21:52:54 instance influxd-systemd-start.sh[2401]: ts=2024-12-17T21:52:54.818444Z lvl=info msg="Welcome to InfluxDB" log_id=0tXeaz8W000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Dec 17 21:52:54 instance influxd-systemd-start.sh[2401]: ts=2024-12-17T21:52:54.821275Z lvl=info msg="Resources opened" log_id=0tXeaz8W000 service=bolt path=/var/lib/influxdb/influxd.bolt
Dec 17 21:52:54 instance influxd-systemd-start.sh[2401]: ts=2024-12-17T21:52:54.821400Z lvl=info msg="Resources opened" log_id=0tXeaz8W000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Dec 17 21:52:54 instance influxd-systemd-start.sh[2401]: ts=2024-12-17T21:52:54.822142Z lvl=info msg="Bringing up metadata migrations" log_id=0tXeaz8W000 service="KV migrations" migration_count=20
Dec 17 21:52:54 instance influxd-systemd-start.sh[2416]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 17 21:52:54 instance influxd-systemd-start.sh[2401]: ts=2024-12-17T21:52:54.864747Z lvl=info msg="Bringing up metadata migrations" log_id=0tXeaz8W000 service="SQL migrations" migration_count=8
Dec 17 21:52:54 instance influxd-systemd-start.sh[2401]: ts=2024-12-17T21:52:54.892122Z lvl=info msg="Using data dir" log_id=0tXeaz8W000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Dec 17 21:52:54 instance influxd-systemd-start.sh[2401]: ts=2024-12-17T21:52:54.892271Z lvl=info msg="Compaction settings" log_id=0tXeaz8W000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Dec 17 21:52:54 instance influxd-systemd-start.sh[2401]: ts=2024-12-17T21:52:54.892285Z lvl=info msg="Open store (start)" log_id=0tXeaz8W000 service=storage-engine service=store op_name=tsdb_open op_event=start
Dec 17 21:52:54 instance influxd-systemd-start.sh[2401]: ts=2024-12-17T21:52:54.892368Z lvl=info msg="Open store (end)" log_id=0tXeaz8W000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.083ms
Dec 17 21:52:54 instance influxd-systemd-start.sh[2401]: ts=2024-12-17T21:52:54.892403Z lvl=info msg="Starting retention policy enforcement service" log_id=0tXeaz8W000 service=retention check_interval=30m
Dec 17 21:52:54 instance influxd-systemd-start.sh[2401]: ts=2024-12-17T21:52:54.892414Z lvl=info msg="Starting precreation service" log_id=0tXeaz8W000 service=shard-precreation check_interval=10m advance_period=30m
Dec 17 21:52:54 instance influxd-systemd-start.sh[2401]: ts=2024-12-17T21:52:54.893275Z lvl=info msg="Starting query controller" log_id=0tXeaz8W000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Dec 17 21:52:54 instance influxd-systemd-start.sh[2401]: ts=2024-12-17T21:52:54.895200Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0tXeaz8W000 max_select_point=0 max_select_series=0 max_select_buckets=0
Dec 17 21:52:54 instance influxd-systemd-start.sh[2401]: ts=2024-12-17T21:52:54.899452Z lvl=info msg=Listening log_id=0tXeaz8W000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Dec 17 21:52:54 instance influxd-systemd-start.sh[2426]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 17 21:52:54 instance influxd-systemd-start.sh[2400]: InfluxDB started
Dec 17 21:52:54 instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 17 21:53:18 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 21:53:18 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 21:53:35 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 21:53:35 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 21:53:35 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 21:53:35 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 21:53:46 instance systemd[1]: Stopping influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 17 21:53:46 instance systemd[1]: influxdb.service: Deactivated successfully.
Dec 17 21:53:46 instance systemd[1]: Stopped influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 17 21:53:46 instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 17 21:53:47 instance influxd-systemd-start.sh[6570]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 17 21:53:47 instance influxd-systemd-start.sh[6569]: ts=2024-12-17T21:53:47.056260Z lvl=info msg="Welcome to InfluxDB" log_id=0tXeeAC0000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Dec 17 21:53:47 instance influxd-systemd-start.sh[6569]: ts=2024-12-17T21:53:47.057484Z lvl=info msg="Resources opened" log_id=0tXeeAC0000 service=bolt path=/var/lib/influxdb/influxd.bolt
Dec 17 21:53:47 instance influxd-systemd-start.sh[6569]: ts=2024-12-17T21:53:47.057562Z lvl=info msg="Resources opened" log_id=0tXeeAC0000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Dec 17 21:53:47 instance influxd-systemd-start.sh[6569]: ts=2024-12-17T21:53:47.060466Z lvl=info msg="Checking InfluxDB metadata for prior version." log_id=0tXeeAC0000 bolt_path=/var/lib/influxdb/influxd.bolt
Dec 17 21:53:47 instance influxd-systemd-start.sh[6569]: ts=2024-12-17T21:53:47.060661Z lvl=info msg="Using data dir" log_id=0tXeeAC0000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Dec 17 21:53:47 instance influxd-systemd-start.sh[6569]: ts=2024-12-17T21:53:47.060692Z lvl=info msg="Compaction settings" log_id=0tXeeAC0000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Dec 17 21:53:47 instance influxd-systemd-start.sh[6569]: ts=2024-12-17T21:53:47.060703Z lvl=info msg="Open store (start)" log_id=0tXeeAC0000 service=storage-engine service=store op_name=tsdb_open op_event=start
Dec 17 21:53:47 instance influxd-systemd-start.sh[6569]: ts=2024-12-17T21:53:47.060781Z lvl=info msg="Open store (end)" log_id=0tXeeAC0000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.079ms
Dec 17 21:53:47 instance influxd-systemd-start.sh[6569]: ts=2024-12-17T21:53:47.060814Z lvl=info msg="Starting retention policy enforcement service" log_id=0tXeeAC0000 service=retention check_interval=30m
Dec 17 21:53:47 instance influxd-systemd-start.sh[6569]: ts=2024-12-17T21:53:47.060825Z lvl=info msg="Starting precreation service" log_id=0tXeeAC0000 service=shard-precreation check_interval=10m advance_period=30m
Dec 17 21:53:47 instance influxd-systemd-start.sh[6569]: ts=2024-12-17T21:53:47.061711Z lvl=info msg="Starting query controller" log_id=0tXeeAC0000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Dec 17 21:53:47 instance influxd-systemd-start.sh[6569]: ts=2024-12-17T21:53:47.063477Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0tXeeAC0000 max_select_point=0 max_select_series=0 max_select_buckets=0
Dec 17 21:53:47 instance influxd-systemd-start.sh[6569]: ts=2024-12-17T21:53:47.068140Z lvl=info msg=Listening log_id=0tXeeAC0000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Dec 17 21:53:47 instance influxd-systemd-start.sh[6584]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 17 21:53:47 instance influxd-systemd-start.sh[6595]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 17 21:53:47 instance influxd-systemd-start.sh[6568]: InfluxDB started
Dec 17 21:53:47 instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 17 21:53:48 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 21:53:57 instance influxd-systemd-start.sh[6569]: ts=2024-12-17T21:53:57.792675Z lvl=info msg="index opened with 8 partitions" log_id=0tXeeAC0000 service=storage-engine index=tsi
Dec 17 21:53:57 instance influxd-systemd-start.sh[6569]: ts=2024-12-17T21:53:57.793010Z lvl=info msg="loading changes (start)" log_id=0tXeeAC0000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/d8669c2507eee7aa/autogen/1/fields.idxl op_event=start
Dec 17 21:53:57 instance influxd-systemd-start.sh[6569]: ts=2024-12-17T21:53:57.793044Z lvl=info msg="loading changes (end)" log_id=0tXeeAC0000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/d8669c2507eee7aa/autogen/1/fields.idxl op_event=end op_elapsed=0.045ms
Dec 17 21:53:57 instance influxd-systemd-start.sh[6569]: ts=2024-12-17T21:53:57.793229Z lvl=info msg="Reindexing TSM data" log_id=0tXeeAC0000 service=storage-engine engine=tsm1 db_shard_id=1
Dec 17 21:53:57 instance influxd-systemd-start.sh[6569]: ts=2024-12-17T21:53:57.793253Z lvl=info msg="Reindexing WAL data" log_id=0tXeeAC0000 service=storage-engine engine=tsm1 db_shard_id=1
Dec 17 21:53:57 instance influxd-systemd-start.sh[6569]: ts=2024-12-17T21:53:57.802162Z lvl=info msg="saving field index changes (start)" log_id=0tXeeAC0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Dec 17 21:53:57 instance influxd-systemd-start.sh[6569]: ts=2024-12-17T21:53:57.803241Z lvl=info msg="saving field index changes (end)" log_id=0tXeeAC0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=1.098ms
Dec 17 21:54:07 instance influxd-systemd-start.sh[6569]: ts=2024-12-17T21:54:07.777446Z lvl=info msg="saving field index changes (start)" log_id=0tXeeAC0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Dec 17 21:54:07 instance influxd-systemd-start.sh[6569]: ts=2024-12-17T21:54:07.778224Z lvl=info msg="saving field index changes (end)" log_id=0tXeeAC0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.784ms
Dec 17 21:54:17 instance influxd-systemd-start.sh[6569]: ts=2024-12-17T21:54:17.776966Z lvl=info msg="saving field index changes (start)" log_id=0tXeeAC0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Dec 17 21:54:17 instance influxd-systemd-start.sh[6569]: ts=2024-12-17T21:54:17.777714Z lvl=info msg="saving field index changes (end)" log_id=0tXeeAC0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.752ms
Dec 17 21:54:18 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 21:54:18 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 21:54:47 instance influxd-systemd-start.sh[6569]: ts=2024-12-17T21:54:47.779867Z lvl=info msg="saving field index changes (start)" log_id=0tXeeAC0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Dec 17 21:54:47 instance influxd-systemd-start.sh[6569]: ts=2024-12-17T21:54:47.780763Z lvl=info msg="saving field index changes (end)" log_id=0tXeeAC0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.914ms
```
</details>

<details>
<summary><b>TELEGRAF Logs</b></summary>

```
Dec 17 21:53:18 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 21:53:18 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 21:53:35 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 21:53:35 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 21:53:35 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 21:53:35 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 21:53:47 instance systemd[1]: Starting telegraf.service - Telegraf...
Dec 17 21:53:47 instance telegraf[6664]: 2024-12-17T21:53:47Z I! Loading config: /etc/telegraf/telegraf.conf
Dec 17 21:53:47 instance telegraf[6664]: 2024-12-17T21:53:47Z I! Loading config: /etc/telegraf/telegraf.d/inputs.conf
Dec 17 21:53:47 instance telegraf[6664]: 2024-12-17T21:53:47Z I! Loading config: /etc/telegraf/telegraf.d/output-localhost.conf
Dec 17 21:53:47 instance telegraf[6664]: 2024-12-17T21:53:47Z I! Starting Telegraf 1.33.0 brought to you by InfluxData the makers of InfluxDB
Dec 17 21:53:47 instance telegraf[6664]: 2024-12-17T21:53:47Z I! Available plugins: 236 inputs, 9 aggregators, 33 processors, 26 parsers, 63 outputs, 6 secret-stores
Dec 17 21:53:47 instance telegraf[6664]: 2024-12-17T21:53:47Z I! Loaded inputs: cpu (2x) disk (2x) diskio (2x) interrupts kernel (2x) linux_sysctl_fs mem (2x) net netstat nstat processes (2x) swap (2x) system (2x)
Dec 17 21:53:47 instance telegraf[6664]: 2024-12-17T21:53:47Z I! Loaded aggregators:
Dec 17 21:53:47 instance telegraf[6664]: 2024-12-17T21:53:47Z I! Loaded processors:
Dec 17 21:53:47 instance telegraf[6664]: 2024-12-17T21:53:47Z I! Loaded secretstores:
Dec 17 21:53:47 instance telegraf[6664]: 2024-12-17T21:53:47Z I! Loaded outputs: influxdb_v2
Dec 17 21:53:47 instance telegraf[6664]: 2024-12-17T21:53:47Z I! Tags enabled: host=instance
Dec 17 21:53:47 instance telegraf[6664]: 2024-12-17T21:53:47Z I! [agent] Config: Interval:10s, Quiet:false, Hostname:"instance", Flush Interval:10s
Dec 17 21:53:47 instance telegraf[6664]: 2024-12-17T21:53:47Z W! DeprecationWarning: Value "false" for option "ignore_protocol_stats" of plugin "inputs.net" deprecated since version 1.27.3 and will be removed in 1.36.0: use the 'inputs.nstat' plugin instead for protocol stats
Dec 17 21:53:47 instance systemd[1]: Started telegraf.service - Telegraf.
Dec 17 21:53:48 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 21:53:50 instance telegraf[6664]: 2024-12-17T21:53:50Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Dec 17 21:53:50 instance telegraf[6664]: 2024-12-17T21:53:50Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Dec 17 21:53:50 instance telegraf[6664]: 2024-12-17T21:53:50Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Dec 17 21:53:50 instance telegraf[6664]: 2024-12-17T21:53:50Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Dec 17 21:53:50 instance telegraf[6664]: 2024-12-17T21:53:50Z W! [inputs.diskio] Unable to gather disk name for "sdb14": error reading /dev/.udev/db/block:sdb14: stat /dev/.udev/db/block:sdb14: no such file or directory
Dec 17 21:53:50 instance telegraf[6664]: 2024-12-17T21:53:50Z W! [inputs.diskio] Unable to gather disk name for "sdb15": error reading /dev/.udev/db/block:sdb15: stat /dev/.udev/db/block:sdb15: no such file or directory
Dec 17 21:53:50 instance telegraf[6664]: 2024-12-17T21:53:50Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Dec 17 21:53:50 instance telegraf[6664]: 2024-12-17T21:53:50Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Dec 17 21:53:50 instance telegraf[6664]: 2024-12-17T21:53:50Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Dec 17 21:53:50 instance telegraf[6664]: 2024-12-17T21:53:50Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Dec 17 21:53:50 instance telegraf[6664]: 2024-12-17T21:53:50Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Dec 17 21:53:50 instance telegraf[6664]: 2024-12-17T21:53:50Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Dec 17 21:53:50 instance telegraf[6664]: 2024-12-17T21:53:50Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Dec 17 21:53:50 instance telegraf[6664]: 2024-12-17T21:53:50Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Dec 17 21:53:50 instance telegraf[6664]: 2024-12-17T21:53:50Z W! [inputs.diskio] Unable to gather disk name for "sdb14": error reading /dev/.udev/db/block:sdb14: stat /dev/.udev/db/block:sdb14: no such file or directory
Dec 17 21:53:50 instance telegraf[6664]: 2024-12-17T21:53:50Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Dec 17 21:53:50 instance telegraf[6664]: 2024-12-17T21:53:50Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Dec 17 21:53:50 instance telegraf[6664]: 2024-12-17T21:53:50Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Dec 17 21:53:50 instance telegraf[6664]: 2024-12-17T21:53:50Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Dec 17 21:53:50 instance telegraf[6664]: 2024-12-17T21:53:50Z W! [inputs.diskio] Unable to gather disk name for "sdb15": error reading /dev/.udev/db/block:sdb15: stat /dev/.udev/db/block:sdb15: no such file or directory
Dec 17 21:54:18 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 21:54:18 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
```
</details>

<details>
<summary><b>LOKI Logs</b></summary>

```
Dec 17 21:53:35 instance systemd[1]: Started loki.service - Loki service.
Dec 17 21:53:36 instance loki[5654]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 17 21:53:36 instance loki[5654]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 17 21:53:36 instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 17 21:53:36 instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 17 21:53:38 instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 1.
Dec 17 21:53:38 instance systemd[1]: Stopped loki.service - Loki service.
Dec 17 21:53:38 instance systemd[1]: Started loki.service - Loki service.
Dec 17 21:53:38 instance loki[5877]: level=error ts=2024-12-17T21:53:38.148449049Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Dec 17 21:53:48 instance systemd[1]: Stopping loki.service - Loki service...
Dec 17 21:53:48 instance loki[5877]: level=error ts=2024-12-17T21:53:48.485644401Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9096
Dec 17 21:53:48 instance loki[5877]: level=error ts=2024-12-17T21:53:48.485698451Z caller=compactor.go:534 msg="failed to run compaction" err="context canceled"
Dec 17 21:53:48 instance loki[5877]: level=error ts=2024-12-17T21:53:48.485721018Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9096
Dec 17 21:53:48 instance loki[5877]: level=error ts=2024-12-17T21:53:48.485748109Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9096
Dec 17 21:53:48 instance loki[5877]: level=error ts=2024-12-17T21:53:48.485755198Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9096
Dec 17 21:54:18 instance systemd[1]: loki.service: Deactivated successfully.
Dec 17 21:54:18 instance systemd[1]: Stopped loki.service - Loki service.
Dec 17 21:54:18 instance systemd[1]: Started loki.service - Loki service.
Dec 17 21:54:18 instance loki[6754]: level=error ts=2024-12-17T21:54:18.257157695Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
```
</details>

<details>
<summary><b>ALLOY Logs</b></summary>

```
Dec 17 21:54:19 instance systemd[1]: Started alloy.service - Vendor-agnostic OpenTelemetry Collector distribution with programmable pipelines.
Dec 17 21:54:19 instance alloy[6852]: ts=2024-12-17T21:54:19.132270319Z level=info "boringcrypto enabled"=false
Dec 17 21:54:19 instance alloy[6852]: ts=2024-12-17T21:54:19.131444671Z level=info source=/go/pkg/mod/github.com/!kim!machine!gun/automemlimit@v0.6.0/memlimit/memlimit.go:170 msg="memory is not limited, skipping: %v" package=github.com/KimMachineGun/automemlimit/memlimit !BADKEY="memory is not limited"
Dec 17 21:54:19 instance alloy[6852]: ts=2024-12-17T21:54:19.132330902Z level=info msg="no peer discovery configured: both join and discover peers are empty" service=cluster
Dec 17 21:54:19 instance alloy[6852]: ts=2024-12-17T21:54:19.132339037Z level=info msg="starting complete graph evaluation" controller_path=/ controller_id="" trace_id=e62b31564e93c2a402dabc6d900cc0fb
Dec 17 21:54:19 instance alloy[6852]: ts=2024-12-17T21:54:19.132353875Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=e62b31564e93c2a402dabc6d900cc0fb node_id=logging duration=102.04µs
Dec 17 21:54:19 instance alloy[6852]: ts=2024-12-17T21:54:19.132413886Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=e62b31564e93c2a402dabc6d900cc0fb node_id=remotecfg duration=35.246µs
Dec 17 21:54:19 instance alloy[6852]: ts=2024-12-17T21:54:19.132436529Z level=info msg="applying non-TLS config to HTTP server" service=http
Dec 17 21:54:19 instance alloy[6852]: ts=2024-12-17T21:54:19.132446818Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=e62b31564e93c2a402dabc6d900cc0fb node_id=http duration=15.449µs
Dec 17 21:54:19 instance alloy[6852]: ts=2024-12-17T21:54:19.132462016Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=e62b31564e93c2a402dabc6d900cc0fb node_id=cluster duration=1.032µs
Dec 17 21:54:19 instance alloy[6852]: ts=2024-12-17T21:54:19.132478817Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=e62b31564e93c2a402dabc6d900cc0fb node_id=otel duration=781ns
Dec 17 21:54:19 instance alloy[6852]: ts=2024-12-17T21:54:19.132498264Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=e62b31564e93c2a402dabc6d900cc0fb node_id=livedebugging duration=6.151µs
Dec 17 21:54:19 instance alloy[6852]: ts=2024-12-17T21:54:19.132512831Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=e62b31564e93c2a402dabc6d900cc0fb node_id=ui duration=812ns
Dec 17 21:54:19 instance alloy[6852]: ts=2024-12-17T21:54:19.132528009Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=e62b31564e93c2a402dabc6d900cc0fb node_id=labelstore duration=3.266µs
Dec 17 21:54:19 instance alloy[6852]: ts=2024-12-17T21:54:19.133331696Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=e62b31564e93c2a402dabc6d900cc0fb node_id=loki.write.monitor0 duration=790.713µs
Dec 17 21:54:19 instance alloy[6852]: ts=2024-12-17T21:54:19.133557927Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=e62b31564e93c2a402dabc6d900cc0fb node_id=loki.relabel.journal duration=200.102µs
Dec 17 21:54:19 instance alloy[6852]: ts=2024-12-17T21:54:19.135313087Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=e62b31564e93c2a402dabc6d900cc0fb node_id=loki.source.journal.read duration=1.723922ms
Dec 17 21:54:19 instance alloy[6852]: ts=2024-12-17T21:54:19.135351107Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=e62b31564e93c2a402dabc6d900cc0fb node_id=tracing duration=10.289µs
Dec 17 21:54:19 instance alloy[6852]: ts=2024-12-17T21:54:19.135368189Z level=info msg="finished complete graph evaluation" controller_path=/ controller_id="" trace_id=e62b31564e93c2a402dabc6d900cc0fb duration=3.183209ms
Dec 17 21:54:19 instance alloy[6852]: ts=2024-12-17T21:54:19.135554406Z level=info msg="scheduling loaded components and services"
Dec 17 21:54:19 instance alloy[6852]: ts=2024-12-17T21:54:19.135804322Z level=info msg="starting cluster node" service=cluster peers_count=0 peers="" advertise_addr=127.0.0.1:12345
Dec 17 21:54:19 instance alloy[6852]: ts=2024-12-17T21:54:19.136083291Z level=info msg="peers changed" service=cluster peers_count=1 peers=instance
Dec 17 21:54:19 instance alloy[6852]: ts=2024-12-17T21:54:19.136647526Z level=info msg="now listening for http traffic" service=http addr=0.0.0.0:12345
```
</details>


## Process Information

<details>
<summary><b>INFLUXD Processes</b></summary>

```
COMMAND  PID     USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
influxd 6569 influxdb  cwd       DIR               0,48      4096 3170436 /
influxd 6569 influxdb  rtd       DIR               0,48      4096 3170436 /
influxd 6569 influxdb  txt       REG               0,48 121321064 3171390 /usr/bin/influxd
influxd 6569 influxdb  mem       REG               8,17           3171488 /var/lib/influxdb/engine/data/d8669c2507eee7aa/_series/07/0000 (path dev=0,48)
influxd 6569 influxdb  mem       REG               8,17           3171486 /var/lib/influxdb/engine/data/d8669c2507eee7aa/_series/06/0000 (path dev=0,48)
influxd 6569 influxdb  mem       REG               8,17           3171484 /var/lib/influxdb/engine/data/d8669c2507eee7aa/_series/05/0000 (path dev=0,48)
influxd 6569 influxdb  mem       REG               8,17           3171482 /var/lib/influxdb/engine/data/d8669c2507eee7aa/_series/04/0000 (path dev=0,48)
influxd 6569 influxdb  mem       REG               8,17           3171480 /var/lib/influxdb/engine/data/d8669c2507eee7aa/_series/03/0000 (path dev=0,48)
influxd 6569 influxdb  mem       REG               8,17           3171478 /var/lib/influxdb/engine/data/d8669c2507eee7aa/_series/02/0000 (path dev=0,48)
influxd 6569 influxdb  mem       REG               8,17           3171474 /var/lib/influxdb/engine/data/d8669c2507eee7aa/_series/01/0000 (path dev=0,48)
influxd 6569 influxdb  mem       REG               8,17           3171468 /var/lib/influxdb/engine/data/d8669c2507eee7aa/_series/00/0000 (path dev=0,48)
influxd 6569 influxdb  mem       REG               8,17           3170527 /var/lib/influxdb/influxd.bolt (path dev=0,48)
influxd 6569 influxdb  mem       REG               8,17           3171390 /usr/bin/influxd (path dev=0,48)
influxd 6569 influxdb    0r      CHR                1,3       0t0      47 /dev/null
influxd 6569 influxdb    1u     unix 0xffff8b2d2fdd1dc0       0t0   73902 type=STREAM (CONNECTED)
influxd 6569 influxdb    2u     unix 0xffff8b2d2fdd1dc0       0t0   73902 type=STREAM (CONNECTED)
influxd 6569 influxdb    3uW     REG               0,48    131072 3170527 /var/lib/influxdb/influxd.bolt
influxd 6569 influxdb    4u  a_inode               0,15         0    2078 [eventpoll:5,8,9]
influxd 6569 influxdb    5r     FIFO               0,14       0t0   71541 pipe
influxd 6569 influxdb    6w     FIFO               0,14       0t0   71541 pipe
influxd 6569 influxdb    7u      REG               0,48    122880 3170535 /var/lib/influxdb/influxd.sqlite
influxd 6569 influxdb    8u     IPv6              73916       0t0     TCP *:8086 (LISTEN)
influxd 6569 influxdb    9u     IPv6              75423       0t0     TCP localhost:8086->localhost:51016 (ESTABLISHED)
influxd 6569 influxdb   10w      REG               0,48   4194304 3171468 /var/lib/influxdb/engine/data/d8669c2507eee7aa/_series/00/0000
influxd 6569 influxdb   11w      REG               0,48   4194304 3171474 /var/lib/influxdb/engine/data/d8669c2507eee7aa/_series/01/0000
influxd 6569 influxdb   12w      REG               0,48   4194304 3171478 /var/lib/influxdb/engine/data/d8669c2507eee7aa/_series/02/0000
influxd 6569 influxdb   13w      REG               0,48   4194304 3171480 /var/lib/influxdb/engine/data/d8669c2507eee7aa/_series/03/0000
influxd 6569 influxdb   14w      REG               0,48   4194304 3171482 /var/lib/influxdb/engine/data/d8669c2507eee7aa/_series/04/0000
influxd 6569 influxdb   15w      REG               0,48   4194304 3171484 /var/lib/influxdb/engine/data/d8669c2507eee7aa/_series/05/0000
influxd 6569 influxdb   16w      REG               0,48   4194304 3171486 /var/lib/influxdb/engine/data/d8669c2507eee7aa/_series/06/0000
influxd 6569 influxdb   17w      REG               0,48   4194304 3171488 /var/lib/influxdb/engine/data/d8669c2507eee7aa/_series/07/0000
influxd 6569 influxdb   18w      REG               0,48        72 3171493 /var/lib/influxdb/engine/data/d8669c2507eee7aa/autogen/1/index/3/L0-00000001.tsl
influxd 6569 influxdb   19w      REG               0,48        99 3171495 /var/lib/influxdb/engine/data/d8669c2507eee7aa/autogen/1/index/0/L0-00000001.tsl
influxd 6569 influxdb   20w      REG               0,48        99 3171497 /var/lib/influxdb/engine/data/d8669c2507eee7aa/autogen/1/index/2/L0-00000001.tsl
influxd 6569 influxdb   21w      REG               0,48        99 3171504 /var/lib/influxdb/engine/data/d8669c2507eee7aa/autogen/1/index/4/L0-00000001.tsl
influxd 6569 influxdb   22w      REG               0,48        63 3171499 /var/lib/influxdb/engine/data/d8669c2507eee7aa/autogen/1/index/1/L0-00000001.tsl
influxd 6569 influxdb   23w      REG               0,48        63 3171508 /var/lib/influxdb/engine/data/d8669c2507eee7aa/autogen/1/index/5/L0-00000001.tsl
influxd 6569 influxdb   24u      REG               0,48     74388 3171516 /var/lib/influxdb/engine/wal/d8669c2507eee7aa/autogen/1/_00001.wal
influxd 6569 influxdb   26w      REG               0,48        72 3171509 /var/lib/influxdb/engine/data/d8669c2507eee7aa/autogen/1/index/6/L0-00000001.tsl
influxd 6569 influxdb   28w      REG               0,48        63 3171513 /var/lib/influxdb/engine/data/d8669c2507eee7aa/autogen/1/index/7/L0-00000001.tsl
```
</details>

<details>
<summary><b>TELEGRAF Processes</b></summary>

```
COMMAND   PID     USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
telegraf 6664 telegraf  cwd       DIR               0,48      4096 3170436 /
telegraf 6664 telegraf  rtd       DIR               0,48      4096 3170436 /
telegraf 6664 telegraf  txt       REG               0,48 268763288 3171338 /usr/bin/telegraf
telegraf 6664 telegraf  mem       REG               8,17           3171338 /usr/bin/telegraf (path dev=0,48)
telegraf 6664 telegraf    0r      CHR                1,3       0t0      47 /dev/null
telegraf 6664 telegraf    1u     unix 0xffff8b2da9606a40       0t0   74829 type=STREAM (CONNECTED)
telegraf 6664 telegraf    2u     unix 0xffff8b2da9606a40       0t0   74829 type=STREAM (CONNECTED)
telegraf 6664 telegraf    3u     unix 0xffff8b2da9605d80       0t0   74835 type=DGRAM (CONNECTED)
telegraf 6664 telegraf    4u  a_inode               0,15         0    2078 [eventpoll:3,5,17]
telegraf 6664 telegraf    5u  a_inode               0,15         0    2078 [eventfd:15]
telegraf 6664 telegraf    6u  a_inode               0,15         0    2078 [pidfd:1]
telegraf 6664 telegraf    7u  a_inode               0,15         0    2078 [pidfd:28]
telegraf 6664 telegraf    8u  a_inode               0,15         0    2078 [pidfd]
telegraf 6664 telegraf    9u  a_inode               0,15         0    2078 [pidfd:6569]
telegraf 6664 telegraf   10u  a_inode               0,15         0    2078 [pidfd]
telegraf 6664 telegraf   11u  a_inode               0,15         0    2078 [pidfd]
telegraf 6664 telegraf   12u  a_inode               0,15         0    2078 [pidfd]
telegraf 6664 telegraf   13u  a_inode               0,15         0    2078 [pidfd]
telegraf 6664 telegraf   14u  a_inode               0,15         0    2078 [pidfd]
telegraf 6664 telegraf   15u  a_inode               0,15         0    2078 [pidfd]
telegraf 6664 telegraf   16u  a_inode               0,15         0    2078 [pidfd:6664]
telegraf 6664 telegraf   17u     IPv4              73590       0t0     TCP localhost:51016->localhost:8086 (ESTABLISHED)
```
</details>

<details>
<summary><b>LOKI Processes</b></summary>

```
COMMAND  PID USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
loki    6754 loki  cwd       DIR               0,48      4096 3170436 /
loki    6754 loki  rtd       DIR               0,48      4096 3170436 /
loki    6754 loki  txt       REG               0,48 102408344 3171439 /usr/bin/loki
loki    6754 loki  mem       REG               8,17           3171439 /usr/bin/loki (path dev=0,48)
loki    6754 loki    0r      CHR                1,3       0t0      47 /dev/null
loki    6754 loki    1u     unix 0xffff8b2d2fdd50c0       0t0   74368 type=STREAM (CONNECTED)
loki    6754 loki    2u     unix 0xffff8b2d2fdd50c0       0t0   74368 type=STREAM (CONNECTED)
loki    6754 loki    3u     unix 0xffff8b2da9603740       0t0   75435 @59da1 type=DGRAM (UNCONNECTED)
loki    6754 loki    4u  a_inode               0,15         0    2078 [eventpoll:3,5,6,7,8,9,10,13,14,15,16,17,18,19,20,21,22,25,26,27,28]
loki    6754 loki    5u  a_inode               0,15         0    2078 [eventfd:14]
loki    6754 loki    6u     IPv4              75924       0t0     UDP localhost:37364->localhost:6831 
loki    6754 loki    7u     unix 0xffff8b2d2fdd6600       0t0   74372 type=DGRAM (CONNECTED)
loki    6754 loki    8u     IPv6              76841       0t0     TCP *:3100 (LISTEN)
loki    6754 loki    9u     IPv4              76842       0t0     TCP localhost:9096 (LISTEN)
loki    6754 loki   10u     IPv4              75928       0t0     TCP localhost:33240->localhost:9096 (ESTABLISHED)
loki    6754 loki   11w      REG               0,48         0 3171441 /tmp/loki/tsdb-shipper-active/wal/filesystem_2024-05-30/1734472458/00000000
loki    6754 loki   12w      REG               0,48    173825 3171517 /tmp/loki/wal/00000001
loki    6754 loki   13u     IPv4              75608       0t0     TCP localhost:33242->localhost:9096 (ESTABLISHED)
loki    6754 loki   14u     IPv4              74553       0t0     TCP localhost:9096->localhost:33242 (ESTABLISHED)
loki    6754 loki   15u     IPv4              75455       0t0     TCP localhost:9096->localhost:33240 (ESTABLISHED)
loki    6754 loki   16u     IPv6              74697       0t0     TCP localhost:3100->localhost:49688 (ESTABLISHED)
loki    6754 loki   17u     IPv4              74699       0t0     TCP localhost:33086->localhost:9096 (ESTABLISHED)
loki    6754 loki   18u     IPv4              75689       0t0     TCP localhost:9096->localhost:33086 (ESTABLISHED)
loki    6754 loki   19u     IPv4              76603       0t0     TCP localhost:33100->localhost:9096 (ESTABLISHED)
loki    6754 loki   20u     IPv4              78916       0t0     TCP localhost:9096->localhost:33100 (ESTABLISHED)
loki    6754 loki   21u     IPv4              77657       0t0     TCP localhost:33108->localhost:9096 (ESTABLISHED)
loki    6754 loki   22u     IPv4              79211       0t0     TCP localhost:9096->localhost:33108 (ESTABLISHED)
loki    6754 loki   23u  a_inode               0,15         0    2078 [pidfd:6754]
loki    6754 loki   25u     IPv4             100371       0t0     TCP localhost:37638->localhost:9096 (ESTABLISHED)
loki    6754 loki   26u     IPv4              97246       0t0     TCP localhost:9096->localhost:37638 (ESTABLISHED)
loki    6754 loki   27u     IPv4             100372       0t0     TCP localhost:37654->localhost:9096 (ESTABLISHED)
loki    6754 loki   28u     IPv4             100373       0t0     TCP localhost:9096->localhost:37654 (ESTABLISHED)
```
</details>

<details>
<summary><b>ALLOY Processes</b></summary>

```
COMMAND  PID  USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
alloy   6852 alloy  cwd       DIR               0,48      4096 3171204 /var/lib/alloy
alloy   6852 alloy  rtd       DIR               0,48      4096 3170436 /
alloy   6852 alloy  txt       REG               0,48 303806752 3171463 /usr/bin/alloy
alloy   6852 alloy  mem       REG               8,17           3171463 /usr/bin/alloy (path dev=0,48)
alloy   6852 alloy  mem       REG               8,17           3170467 /var/log/journal/210fde3b3daa48d7a07704c9e990c5d5/system.journal (path dev=0,48)
alloy   6852 alloy  mem       REG               8,17           2683921 /usr/lib/x86_64-linux-gnu/libgpg-error.so.0.33.1 (path dev=0,48)
alloy   6852 alloy  mem       REG               8,17           2683927 /usr/lib/x86_64-linux-gnu/liblz4.so.1.9.4 (path dev=0,48)
alloy   6852 alloy  mem       REG               8,17           2683992 /usr/lib/x86_64-linux-gnu/libzstd.so.1.5.4 (path dev=0,48)
alloy   6852 alloy  mem       REG               8,17           2683929 /usr/lib/x86_64-linux-gnu/liblzma.so.5.4.1 (path dev=0,48)
alloy   6852 alloy  mem       REG               8,17           2683915 /usr/lib/x86_64-linux-gnu/libgcrypt.so.20.4.1 (path dev=0,48)
alloy   6852 alloy  mem       REG               8,17           2683896 /usr/lib/x86_64-linux-gnu/libcap.so.2.66 (path dev=0,48)
alloy   6852 alloy  mem       REG               8,17           2683972 /usr/lib/x86_64-linux-gnu/libsystemd.so.0.35.0 (path dev=0,48)
alloy   6852 alloy  mem       REG               8,17           2683891 /usr/lib/x86_64-linux-gnu/libc.so.6 (path dev=0,48)
alloy   6852 alloy  mem       REG               8,17           2683904 /usr/lib/x86_64-linux-gnu/libdl.so.2 (path dev=0,48)
alloy   6852 alloy  mem       REG               8,17           2683957 /usr/lib/x86_64-linux-gnu/libpthread.so.0 (path dev=0,48)
alloy   6852 alloy  mem       REG               8,17           2683873 /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2 (path dev=0,48)
alloy   6852 alloy    0r      CHR                1,3       0t0      47 /dev/null
alloy   6852 alloy    1u     unix 0xffff8b2d2d5961c0       0t0   76016 type=STREAM (CONNECTED)
alloy   6852 alloy    2u     unix 0xffff8b2d2d5961c0       0t0   76016 type=STREAM (CONNECTED)
alloy   6852 alloy    3u     IPv6              74546       0t0     TCP *:12345 (LISTEN)
alloy   6852 alloy    4u  a_inode               0,15         0    2078 [eventpoll:3,5,9]
alloy   6852 alloy    5r     FIFO               0,14       0t0   77022 pipe
alloy   6852 alloy    6w     FIFO               0,14       0t0   77022 pipe
alloy   6852 alloy    7r  a_inode               0,15         0    2078 inotify
alloy   6852 alloy    8r      REG               0,48   8388608 3170467 /var/log/journal/210fde3b3daa48d7a07704c9e990c5d5/system.journal
alloy   6852 alloy    9u     IPv4              75688       0t0     TCP localhost:49688->localhost:3100 (ESTABLISHED)
```
</details>

