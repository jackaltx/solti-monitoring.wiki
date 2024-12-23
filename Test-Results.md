# Test Results: 2024-12-23T23:44:15Z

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
Dec 23 23:41:12 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 23 23:41:14 debian-instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 23 23:41:14 debian-instance influxd-systemd-start.sh[2276]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 23 23:41:14 debian-instance influxd-systemd-start.sh[2275]: ts=2024-12-23T23:41:14.821999Z lvl=info msg="Welcome to InfluxDB" log_id=0teUBKmG000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Dec 23 23:41:14 debian-instance influxd-systemd-start.sh[2275]: ts=2024-12-23T23:41:14.825738Z lvl=info msg="Resources opened" log_id=0teUBKmG000 service=bolt path=/var/lib/influxdb/influxd.bolt
Dec 23 23:41:14 debian-instance influxd-systemd-start.sh[2275]: ts=2024-12-23T23:41:14.825830Z lvl=info msg="Resources opened" log_id=0teUBKmG000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Dec 23 23:41:14 debian-instance influxd-systemd-start.sh[2275]: ts=2024-12-23T23:41:14.826493Z lvl=info msg="Bringing up metadata migrations" log_id=0teUBKmG000 service="KV migrations" migration_count=20
Dec 23 23:41:14 debian-instance influxd-systemd-start.sh[2290]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 23 23:41:14 debian-instance influxd-systemd-start.sh[2275]: ts=2024-12-23T23:41:14.877028Z lvl=info msg="Bringing up metadata migrations" log_id=0teUBKmG000 service="SQL migrations" migration_count=8
Dec 23 23:41:14 debian-instance influxd-systemd-start.sh[2275]: ts=2024-12-23T23:41:14.919704Z lvl=info msg="Using data dir" log_id=0teUBKmG000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Dec 23 23:41:14 debian-instance influxd-systemd-start.sh[2275]: ts=2024-12-23T23:41:14.919922Z lvl=info msg="Compaction settings" log_id=0teUBKmG000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Dec 23 23:41:14 debian-instance influxd-systemd-start.sh[2275]: ts=2024-12-23T23:41:14.919945Z lvl=info msg="Open store (start)" log_id=0teUBKmG000 service=storage-engine service=store op_name=tsdb_open op_event=start
Dec 23 23:41:14 debian-instance influxd-systemd-start.sh[2275]: ts=2024-12-23T23:41:14.920008Z lvl=info msg="Open store (end)" log_id=0teUBKmG000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.064ms
Dec 23 23:41:14 debian-instance influxd-systemd-start.sh[2275]: ts=2024-12-23T23:41:14.920057Z lvl=info msg="Starting retention policy enforcement service" log_id=0teUBKmG000 service=retention check_interval=30m
Dec 23 23:41:14 debian-instance influxd-systemd-start.sh[2275]: ts=2024-12-23T23:41:14.920070Z lvl=info msg="Starting precreation service" log_id=0teUBKmG000 service=shard-precreation check_interval=10m advance_period=30m
Dec 23 23:41:14 debian-instance influxd-systemd-start.sh[2275]: ts=2024-12-23T23:41:14.920940Z lvl=info msg="Starting query controller" log_id=0teUBKmG000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Dec 23 23:41:14 debian-instance influxd-systemd-start.sh[2275]: ts=2024-12-23T23:41:14.924139Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0teUBKmG000 max_select_point=0 max_select_series=0 max_select_buckets=0
Dec 23 23:41:14 debian-instance influxd-systemd-start.sh[2300]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 23 23:41:14 debian-instance influxd-systemd-start.sh[2275]: ts=2024-12-23T23:41:14.929042Z lvl=info msg=Listening log_id=0teUBKmG000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Dec 23 23:41:14 debian-instance influxd-systemd-start.sh[2274]: InfluxDB started
Dec 23 23:41:14 debian-instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 23 23:41:39 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 23 23:41:39 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 23 23:42:04 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 23 23:42:04 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 23 23:42:05 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 23 23:42:05 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 23 23:42:56 debian-instance systemd[1]: Stopping influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 23 23:42:56 debian-instance systemd[1]: influxdb.service: Deactivated successfully.
Dec 23 23:42:56 debian-instance systemd[1]: Stopped influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 23 23:42:56 debian-instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 23 23:42:56 debian-instance influxd-systemd-start.sh[6152]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 23 23:42:56 debian-instance influxd-systemd-start.sh[6151]: ts=2024-12-23T23:42:56.394067Z lvl=info msg="Welcome to InfluxDB" log_id=0teUHXYG000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Dec 23 23:42:56 debian-instance influxd-systemd-start.sh[6151]: ts=2024-12-23T23:42:56.395105Z lvl=info msg="Resources opened" log_id=0teUHXYG000 service=bolt path=/var/lib/influxdb/influxd.bolt
Dec 23 23:42:56 debian-instance influxd-systemd-start.sh[6151]: ts=2024-12-23T23:42:56.395259Z lvl=info msg="Resources opened" log_id=0teUHXYG000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Dec 23 23:42:56 debian-instance influxd-systemd-start.sh[6151]: ts=2024-12-23T23:42:56.397465Z lvl=info msg="Checking InfluxDB metadata for prior version." log_id=0teUHXYG000 bolt_path=/var/lib/influxdb/influxd.bolt
Dec 23 23:42:56 debian-instance influxd-systemd-start.sh[6151]: ts=2024-12-23T23:42:56.397665Z lvl=info msg="Using data dir" log_id=0teUHXYG000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Dec 23 23:42:56 debian-instance influxd-systemd-start.sh[6151]: ts=2024-12-23T23:42:56.397755Z lvl=info msg="Compaction settings" log_id=0teUHXYG000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Dec 23 23:42:56 debian-instance influxd-systemd-start.sh[6151]: ts=2024-12-23T23:42:56.397864Z lvl=info msg="Open store (start)" log_id=0teUHXYG000 service=storage-engine service=store op_name=tsdb_open op_event=start
Dec 23 23:42:56 debian-instance influxd-systemd-start.sh[6151]: ts=2024-12-23T23:42:56.397992Z lvl=info msg="Open store (end)" log_id=0teUHXYG000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.129ms
Dec 23 23:42:56 debian-instance influxd-systemd-start.sh[6151]: ts=2024-12-23T23:42:56.398086Z lvl=info msg="Starting retention policy enforcement service" log_id=0teUHXYG000 service=retention check_interval=30m
Dec 23 23:42:56 debian-instance influxd-systemd-start.sh[6151]: ts=2024-12-23T23:42:56.398157Z lvl=info msg="Starting precreation service" log_id=0teUHXYG000 service=shard-precreation check_interval=10m advance_period=30m
Dec 23 23:42:56 debian-instance influxd-systemd-start.sh[6151]: ts=2024-12-23T23:42:56.398720Z lvl=info msg="Starting query controller" log_id=0teUHXYG000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Dec 23 23:42:56 debian-instance influxd-systemd-start.sh[6151]: ts=2024-12-23T23:42:56.400384Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0teUHXYG000 max_select_point=0 max_select_series=0 max_select_buckets=0
Dec 23 23:42:56 debian-instance influxd-systemd-start.sh[6151]: ts=2024-12-23T23:42:56.405973Z lvl=info msg=Listening log_id=0teUHXYG000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Dec 23 23:42:56 debian-instance influxd-systemd-start.sh[6167]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 23 23:42:56 debian-instance influxd-systemd-start.sh[6177]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 23 23:42:56 debian-instance influxd-systemd-start.sh[6150]: InfluxDB started
Dec 23 23:42:56 debian-instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 23 23:42:57 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 23 23:43:07 debian-instance influxd-systemd-start.sh[6151]: ts=2024-12-23T23:43:07.227836Z lvl=info msg="index opened with 8 partitions" log_id=0teUHXYG000 service=storage-engine index=tsi
Dec 23 23:43:07 debian-instance influxd-systemd-start.sh[6151]: ts=2024-12-23T23:43:07.228570Z lvl=info msg="loading changes (start)" log_id=0teUHXYG000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/78fb0e902d4d1bcc/autogen/1/fields.idxl op_event=start
Dec 23 23:43:07 debian-instance influxd-systemd-start.sh[6151]: ts=2024-12-23T23:43:07.228675Z lvl=info msg="loading changes (end)" log_id=0teUHXYG000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/78fb0e902d4d1bcc/autogen/1/fields.idxl op_event=end op_elapsed=0.119ms
Dec 23 23:43:07 debian-instance influxd-systemd-start.sh[6151]: ts=2024-12-23T23:43:07.228993Z lvl=info msg="Reindexing TSM data" log_id=0teUHXYG000 service=storage-engine engine=tsm1 db_shard_id=1
Dec 23 23:43:07 debian-instance influxd-systemd-start.sh[6151]: ts=2024-12-23T23:43:07.229016Z lvl=info msg="Reindexing WAL data" log_id=0teUHXYG000 service=storage-engine engine=tsm1 db_shard_id=1
Dec 23 23:43:07 debian-instance influxd-systemd-start.sh[6151]: ts=2024-12-23T23:43:07.238458Z lvl=info msg="saving field index changes (start)" log_id=0teUHXYG000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Dec 23 23:43:07 debian-instance influxd-systemd-start.sh[6151]: ts=2024-12-23T23:43:07.239650Z lvl=info msg="saving field index changes (end)" log_id=0teUHXYG000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=1.209ms
Dec 23 23:43:17 debian-instance influxd-systemd-start.sh[6151]: ts=2024-12-23T23:43:17.211745Z lvl=info msg="saving field index changes (start)" log_id=0teUHXYG000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Dec 23 23:43:17 debian-instance influxd-systemd-start.sh[6151]: ts=2024-12-23T23:43:17.212326Z lvl=info msg="saving field index changes (end)" log_id=0teUHXYG000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.584ms
Dec 23 23:43:19 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 23 23:43:19 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring:
```
</details>

<details>
<summary><b>TELEGRAF Logs</b></summary>

```
Dec 23 23:41:39 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 23 23:41:39 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 23 23:42:04 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 23 23:42:04 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 23 23:42:05 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 23 23:42:05 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 23 23:42:57 debian-instance systemd[1]: Starting telegraf.service - Telegraf...
Dec 23 23:42:57 debian-instance telegraf[6237]: 2024-12-23T23:42:57Z I! Loading config: /etc/telegraf/telegraf.conf
Dec 23 23:42:57 debian-instance telegraf[6237]: 2024-12-23T23:42:57Z I! Loading config: /etc/telegraf/telegraf.d/inputs.conf
Dec 23 23:42:57 debian-instance telegraf[6237]: 2024-12-23T23:42:57Z I! Loading config: /etc/telegraf/telegraf.d/output-localhost.conf
Dec 23 23:42:57 debian-instance telegraf[6237]: 2024-12-23T23:42:57Z I! Starting Telegraf 1.33.0 brought to you by InfluxData the makers of InfluxDB
Dec 23 23:42:57 debian-instance telegraf[6237]: 2024-12-23T23:42:57Z I! Available plugins: 236 inputs, 9 aggregators, 33 processors, 26 parsers, 63 outputs, 6 secret-stores
Dec 23 23:42:57 debian-instance telegraf[6237]: 2024-12-23T23:42:57Z I! Loaded inputs: cpu (2x) disk (2x) diskio (2x) interrupts kernel (2x) linux_sysctl_fs mem (2x) net netstat nstat processes (2x) swap (2x) system (2x)
Dec 23 23:42:57 debian-instance telegraf[6237]: 2024-12-23T23:42:57Z I! Loaded aggregators:
Dec 23 23:42:57 debian-instance telegraf[6237]: 2024-12-23T23:42:57Z I! Loaded processors:
Dec 23 23:42:57 debian-instance telegraf[6237]: 2024-12-23T23:42:57Z I! Loaded secretstores:
Dec 23 23:42:57 debian-instance telegraf[6237]: 2024-12-23T23:42:57Z I! Loaded outputs: influxdb_v2
Dec 23 23:42:57 debian-instance telegraf[6237]: 2024-12-23T23:42:57Z I! Tags enabled: host=debian-instance
Dec 23 23:42:57 debian-instance telegraf[6237]: 2024-12-23T23:42:57Z I! [agent] Config: Interval:10s, Quiet:false, Hostname:"debian-instance", Flush Interval:10s
Dec 23 23:42:57 debian-instance telegraf[6237]: 2024-12-23T23:42:57Z W! DeprecationWarning: Value "false" for option "ignore_protocol_stats" of plugin "inputs.net" deprecated since version 1.27.3 and will be removed in 1.36.0: use the 'inputs.nstat' plugin instead for protocol stats
Dec 23 23:42:57 debian-instance systemd[1]: Started telegraf.service - Telegraf.
Dec 23 23:42:57 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 23 23:43:00 debian-instance telegraf[6237]: 2024-12-23T23:43:00Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Dec 23 23:43:00 debian-instance telegraf[6237]: 2024-12-23T23:43:00Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Dec 23 23:43:00 debian-instance telegraf[6237]: 2024-12-23T23:43:00Z W! [inputs.diskio] Unable to gather disk name for "sdb14": error reading /dev/.udev/db/block:sdb14: stat /dev/.udev/db/block:sdb14: no such file or directory
Dec 23 23:43:00 debian-instance telegraf[6237]: 2024-12-23T23:43:00Z W! [inputs.diskio] Unable to gather disk name for "sdb15": error reading /dev/.udev/db/block:sdb15: stat /dev/.udev/db/block:sdb15: no such file or directory
Dec 23 23:43:00 debian-instance telegraf[6237]: 2024-12-23T23:43:00Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Dec 23 23:43:00 debian-instance telegraf[6237]: 2024-12-23T23:43:00Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Dec 23 23:43:00 debian-instance telegraf[6237]: 2024-12-23T23:43:00Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Dec 23 23:43:00 debian-instance telegraf[6237]: 2024-12-23T23:43:00Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Dec 23 23:43:00 debian-instance telegraf[6237]: 2024-12-23T23:43:00Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Dec 23 23:43:00 debian-instance telegraf[6237]: 2024-12-23T23:43:00Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Dec 23 23:43:00 debian-instance telegraf[6237]: 2024-12-23T23:43:00Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Dec 23 23:43:00 debian-instance telegraf[6237]: 2024-12-23T23:43:00Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Dec 23 23:43:00 debian-instance telegraf[6237]: 2024-12-23T23:43:00Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Dec 23 23:43:00 debian-instance telegraf[6237]: 2024-12-23T23:43:00Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Dec 23 23:43:00 debian-instance telegraf[6237]: 2024-12-23T23:43:00Z W! [inputs.diskio] Unable to gather disk name for "sdb14": error reading /dev/.udev/db/block:sdb14: stat /dev/.udev/db/block:sdb14: no such file or directory
Dec 23 23:43:00 debian-instance telegraf[6237]: 2024-12-23T23:43:00Z W! [inputs.diskio] Unable to gather disk name for "sdb15": error reading /dev/.udev/db/block:sdb15: stat /dev/.udev/db/block:sdb15: no such file or directory
Dec 23 23:43:00 debian-instance telegraf[6237]: 2024-12-23T23:43:00Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Dec 23 23:43:00 debian-instance telegraf[6237]: 2024-12-23T23:43:00Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Dec 23 23:43:00 debian-instance telegraf[6237]: 2024-12-23T23:43:00Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Dec 23 23:43:00 debian-instance telegraf[6237]: 2024-12-23T23:43:00Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Dec 23 23:43:19 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 23 23:43:19 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
```
</details>

<details>
<summary><b>LOKI Logs</b></summary>

```
Dec 23 23:42:05 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 23 23:42:05 debian-instance loki[5220]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 23 23:42:05 debian-instance loki[5220]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 23 23:42:05 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 23 23:42:05 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 23 23:42:07 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 1.
Dec 23 23:42:07 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 23 23:42:07 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 23 23:42:07 debian-instance loki[5244]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 23 23:42:07 debian-instance loki[5244]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 23 23:42:07 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 23 23:42:07 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 23 23:42:09 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 2.
Dec 23 23:42:09 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 23 23:42:09 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 23 23:42:09 debian-instance loki[5251]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 23 23:42:09 debian-instance loki[5251]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 23 23:42:09 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 23 23:42:09 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 23 23:42:11 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 3.
Dec 23 23:42:11 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 23 23:42:11 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 23 23:42:12 debian-instance loki[5258]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 23 23:42:12 debian-instance loki[5258]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 23 23:42:12 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 23 23:42:12 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 23 23:42:14 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 4.
Dec 23 23:42:14 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 23 23:42:14 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 23 23:42:14 debian-instance loki[5266]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 23 23:42:14 debian-instance loki[5266]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 23 23:42:14 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 23 23:42:14 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 23 23:42:16 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 5.
Dec 23 23:42:16 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 23 23:42:16 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 23 23:42:16 debian-instance loki[5273]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 23 23:42:16 debian-instance loki[5273]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 23 23:42:16 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 23 23:42:16 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 23 23:42:18 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 6.
Dec 23 23:42:18 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 23 23:42:18 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 23 23:42:18 debian-instance loki[5281]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 23 23:42:18 debian-instance loki[5281]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 23 23:42:18 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 23 23:42:18 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 23 23:42:20 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 7.
Dec 23 23:42:20 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 23 23:42:20 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 23 23:42:21 debian-instance loki[5288]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 23 23:42:21 debian-instance loki[5288]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 23 23:42:21 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 23 23:42:21 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 23 23:42:23 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 8.
Dec 23 23:42:23 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 23 23:42:23 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 23 23:42:23 debian-instance loki[5296]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 23 23:42:23 debian-instance loki[5296]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 23 23:42:23 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 23 23:42:23 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 23 23:42:25 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 9.
Dec 23 23:42:25 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 23 23:42:25 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 23 23:42:25 debian-instance loki[5303]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 23 23:42:25 debian-instance loki[5303]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 23 23:42:25 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 23 23:42:25 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 23 23:42:27 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 10.
Dec 23 23:42:27 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 23 23:42:27 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 23 23:42:27 debian-instance loki[5310]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 23 23:42:27 debian-instance loki[5310]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 23 23:42:27 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 23 23:42:27 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 23 23:42:29 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 11.
Dec 23 23:42:29 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 23 23:42:29 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 23 23:42:30 debian-instance loki[5317]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 23 23:42:30 debian-instance loki[5317]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 23 23:42:30 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 23 23:42:30 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 23 23:42:32 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 12.
Dec 23 23:42:32 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 23 23:42:32 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 23 23:42:32 debian-instance loki[5324]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 23 23:42:32 debian-instance loki[5324]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 23 23:42:32 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 23 23:42:32 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 23 23:42:34 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 13.
Dec 23 23:42:34 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 23 23:42:34 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 23 23:42:34 debian-instance loki[5331]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 23 23:42:34 debian-instance loki[5331]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 23 23:42:34 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 23 23:42:34 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 23 23:42:36 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 14.
Dec 23 23:42:36 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 23 23:42:36 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 23 23:42:36 debian-instance loki[5339]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 23 23:42:36 debian-instance loki[5339]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 23 23:42:36 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 23 23:42:36 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 23 23:42:38 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 15.
Dec 23 23:42:38 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 23 23:42:38 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.056460289Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.056502708Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.058496332Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.062506125Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.062651514Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.773µs distinct_users_len=0 distinct_users=
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.062682541Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.063184547Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.06322889Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.06325633Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.067854398Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.068241389Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.071559701Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.071641534Z caller=module_service.go:82 msg=starting module=server
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.071935473Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.071953998Z caller=module_service.go:82 msg=starting module=memberlist-kv
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.071992539Z caller=module_service.go:82 msg=starting module=ring
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.071997627Z caller=module_service.go:82 msg=starting module=store
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072024172Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072086227Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072086114Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072103855Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=scheduler
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072113223Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072159794Z caller=module_service.go:82 msg=starting module=analytics
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072160002Z caller=module_service.go:82 msg=starting module=ingester-querier
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072209677Z caller=module_service.go:82 msg=starting module=distributor
Dec 23 23:42:39 debian-instance loki[5573]: level=error ts=2024-12-23T23:42:39.072236567Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072277183Z caller=ring.go:316 component=distributor msg="ring doesn't exist in KV store yet"
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.0722771Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=debian-instance ring=distributor
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072329908Z caller=module_service.go:82 msg=starting module=ruler
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072344245Z caller=ruler.go:533 msg="ruler up and running"
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072370838Z caller=module_service.go:82 msg=starting module=ingester
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072386046Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072398364Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072413692Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072416523Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072442301Z caller=module_service.go:82 msg=starting module=compactor
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072449138Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072491953Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072523807Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=139.234µs errors=false
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072533606Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072557876Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=compactor
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072566873Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072678561Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072687818Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072700637Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=315.472µs errors=false
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072715505Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072721626Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=336.862µs
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072773012Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072784488Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072811824Z caller=wal.go:156 msg=started component=wal
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072820806Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.072838774Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=5.845771158s
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.07286606Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.180803277Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.273093357Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.273161353Z caller=module_service.go:82 msg=starting module=query-scheduler
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.273260249Z caller=module_service.go:82 msg=starting module=querier
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.273317003Z caller=module_service.go:82 msg=starting module=query-frontend
Dec 23 23:42:39 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:39.27338474Z caller=loki.go:542 msg="Loki started" startup_time=232.657172ms
Dec 23 23:42:42 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:42.273898879Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Dec 23 23:42:42 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:42.273921718Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Dec 23 23:42:44 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:44.181870501Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Dec 23 23:42:44 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:44.181946543Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Dec 23 23:42:49 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:49.273745373Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Dec 23 23:42:58 debian-instance systemd[1]: Stopping loki.service - Loki service...
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.023291075Z caller=signals.go:62 msg="=== received SIGINT/SIGTERM ===\n*** exiting"
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.023479606Z caller=manager.go:267 msg="stopping user managers"
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.023491889Z caller=manager.go:281 msg="all user managers stopped"
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.023500024Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.023526233Z caller=module_service.go:120 msg="module stopped" module=ruler
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.024036133Z caller=wal.go:144 msg=stopped component=wal
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.02405086Z caller=lifecycler.go:594 component=ingester msg="lifecycler loop() exited gracefully" ring=ingester
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.024068774Z caller=lifecycler.go:977 component=ingester msg="changing instance state from" old_state=ACTIVE new_state=LEAVING ring=ingester
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.024173469Z caller=lifecycler.go:1056 component=ingester msg="transfers are disabled"
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.024182947Z caller=lifecycler.go:1073 component=ingester msg="lifecycler entering final sleep before shutdown" final_sleep=0s
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.024229303Z caller=lifecycler.go:646 component=ingester msg="instance removed from the KV store" ring=ingester
Dec 23 23:42:58 debian-instance loki[5573]: level=error ts=2024-12-23T23:42:58.024497625Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.024535365Z caller=compactor.go:475 msg="compactor exiting"
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.024552607Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=compactor
Dec 23 23:42:58 debian-instance loki[5573]: level=error ts=2024-12-23T23:42:58.024564949Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Dec 23 23:42:58 debian-instance loki[5573]: level=error ts=2024-12-23T23:42:58.024582478Z caller=compactor.go:534 msg="failed to run compaction" err="context canceled"
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.024591124Z caller=compactor.go:592 msg="compactor started"
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.024601634Z caller=basic_lifecycler.go:240 component=distributor msg="ring lifecycler is shutting down" ring=distributor
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.024620722Z caller=module_service.go:120 msg="module stopped" module=ingester
Dec 23 23:42:58 debian-instance loki[5573]: level=error ts=2024-12-23T23:42:58.024639437Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Dec 23 23:42:58 debian-instance loki[5573]: level=error ts=2024-12-23T23:42:58.024654375Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.024656942Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=compactor
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.024672125Z caller=basic_lifecycler.go:405 component=distributor msg="unregistering instance from ring" ring=distributor
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.024706188Z caller=basic_lifecycler.go:280 component=distributor msg="instance removed from the ring" ring=distributor
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.024723601Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=compactor
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.02476898Z caller=module_service.go:120 msg="module stopped" module=distributor
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.024786568Z caller=module_service.go:120 msg="module stopped" module=compactor
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.025122574Z caller=module_service.go:120 msg="module stopped" module=querier
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.0251578Z caller=module_service.go:120 msg="module stopped" module=ingester-querier
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.025487083Z caller=table_manager.go:77 index-store=tsdb-2024-05-30 msg="stopping table manager"
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.025500629Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.025513212Z caller=module_service.go:120 msg="module stopped" module=store
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.524672018Z caller=module_service.go:120 msg="module stopped" module=query-frontend
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.524742883Z caller=module_service.go:120 msg="module stopped" module=query-frontend-tripperware
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.524755428Z caller=module_service.go:120 msg="module stopped" module=query-scheduler
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.524789385Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=scheduler
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.524835553Z caller=module_service.go:120 msg="module stopped" module=cache-generation-loader
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.524930217Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=scheduler
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.5249692Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=scheduler
Dec 23 23:42:58 debian-instance loki[5573]: level=info ts=2024-12-23T23:42:58.524986712Z caller=module_service.go:120 msg="module stopped" module=query-scheduler-ring
Dec 23 23:43:19 debian-instance loki[5573]: level=info ts=2024-12-23T23:43:19.076513387Z caller=module_service.go:120 msg="module stopped" module=analytics
Dec 23 23:43:19 debian-instance loki[5573]: level=info ts=2024-12-23T23:43:19.086692022Z caller=module_service.go:120 msg="module stopped" module=ring
Dec 23 23:43:19 debian-instance loki[5573]: level=info ts=2024-12-23T23:43:19.086755494Z caller=module_service.go:120 msg="module stopped" module=memberlist-kv
Dec 23 23:43:19 debian-instance loki[5573]: level=info ts=2024-12-23T23:43:19.08710237Z caller=modules.go:1917 msg="server stopped"
Dec 23 23:43:19 debian-instance loki[5573]: level=info ts=2024-12-23T23:43:19.087116566Z caller=module_service.go:120 msg="module stopped" module=server
Dec 23 23:43:19 debian-instance loki[5573]: level=info ts=2024-12-23T23:43:19.087127236Z caller=loki.go:542 msg="Loki stopped" running_time=40.0464004s
Dec 23 23:43:19 debian-instance systemd[1]: loki.service: Deactivated successfully.
Dec 23 23:43:19 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 23 23:43:19 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.17110874Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.171147181Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.173462145Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.178969317Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.178988261Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.322µs distinct_users_len=0 distinct_users=
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.179017616Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.179278662Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.179312515Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.179332001Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.180967749Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.181268098Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.183875737Z caller=module_service.go:82 msg=starting module=server
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.183895876Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.184026749Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.184040905Z caller=module_service.go:82 msg=starting module=memberlist-kv
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.184070811Z caller=module_service.go:82 msg=starting module=store
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.18406558Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.184099405Z caller=module_service.go:82 msg=starting module=ring
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.184171949Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=scheduler
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.184195853Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.184204189Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.184271446Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.184287925Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.184343268Z caller=module_service.go:82 msg=starting module=analytics
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.184348488Z caller=module_service.go:82 msg=starting module=ingester-querier
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.184444928Z caller=module_service.go:82 msg=starting module=ruler
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.184457281Z caller=ruler.go:533 msg="ruler up and running"
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.184464265Z caller=module_service.go:82 msg=starting module=ingester
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.184466795Z caller=module_service.go:82 msg=starting module=distributor
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.184480335Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Dec 23 23:43:19 debian-instance loki[6318]: level=error ts=2024-12-23T23:43:19.184510476Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.184516711Z caller=module_service.go:82 msg=starting module=compactor
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.184516663Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.184546598Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=67.506µs errors=false
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.184556547Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.184564871Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.184572021Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=debian-instance ring=distributor
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.184629171Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=compactor
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.184643908Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.184699783Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.184767288Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=287.144µs errors=false
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.184783588Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.184791684Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=312.13µs
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.184813861Z caller=wal.go:156 msg=started component=wal
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.18502031Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.185053542Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.185112852Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.185118739Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=16.088628029s
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.30677893Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.306894275Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.36387708Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.364003175Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.425205632Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.425281674Z caller=module_service.go:82 msg=starting module=query-scheduler
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.425388272Z caller=module_service.go:82 msg=starting module=querier
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.42541494Z caller=module_service.go:82 msg=starting module=query-frontend
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.476535517Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Dec 23 23:43:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:19.476599727Z caller=loki.go:542 msg="Loki started" startup_time=323.466328ms
Dec 23 23:43:22 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:22.426190799Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Dec 23 23:43:22 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:22.42620527Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Dec 23 23:43:24 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:24.476782745Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Dec 23 23:43:24 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:24.476861803Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Dec 23 23:43:29 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:29.426232329Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Dec 23 23:43:49 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:49.185130764Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Dec 23 23:43:49 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:49.185151804Z caller=recalculate_owned_streams.go:63 msg="detected ring changes, re-evaluating streams ownership"
Dec 23 23:43:49 debian-instance loki[6318]: level=info ts=2024-12-23T23:43:49.185163285Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Dec 23 23:44:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:44:19.17923668Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Dec 23 23:44:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:44:19.185255152Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Dec 23 23:44:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:44:19.18528109Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Dec 23 23:44:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:44:19.81413842Z caller=roundtrip.go:359 org_id=fake traceID=6f8ec4e977f6f80c msg="executing query" type=range query="{job=\"loki.source.journal.read\"}" start=2024-12-23T23:39:19.813052431Z end=2024-12-23T23:44:19.813052431Z start_delta=5m0.001083995s end_delta=1.084126ms length=5m0s step=1000 query_hash=1494052604
Dec 23 23:44:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:44:19.815021521Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=false table=index_20080 wait_for_lock=962ns
Dec 23 23:44:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:44:19.81504291Z caller=table_manager.go:204 index-store=tsdb-2024-05-30 msg="downloading all files for table" table=index_20080
Dec 23 23:44:19 debian-instance loki[6318]: ts=2024-12-23T23:44:19.815335456Z caller=spanlogger.go:111 table-name=index_20080 user-id=fake user=fake caller=log.go:168 level=info msg="init index set" duration=102.23µs success=true
Dec 23 23:44:19 debian-instance loki[6318]: ts=2024-12-23T23:44:19.815339677Z caller=spanlogger.go:111 table-name=index_20080 user=fake caller=log.go:168 level=info msg="init index set" duration=160.428µs success=true
Dec 23 23:44:19 debian-instance loki[6318]: ts=2024-12-23T23:44:19.815350203Z caller=spanlogger.go:111 table-name=index_20080 user-id=fake user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=102.23µs
Dec 23 23:44:19 debian-instance loki[6318]: ts=2024-12-23T23:44:19.815358232Z caller=spanlogger.go:111 table-name=index_20080 user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=160.428µs
Dec 23 23:44:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:44:19.815613995Z caller=metrics.go:409 org_id=fake traceID=6f8ec4e977f6f80c latency=fast query_type=stats start=2024-12-23T23:38:49Z end=2024-12-23T23:44:19Z start_delta=5m30.815612262s end_delta=815.612452ms length=5m30s duration=701.086µs status=200 query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 total_entries=1
Dec 23 23:44:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:44:19.817087965Z caller=engine.go:263 component=querier org_id=fake traceID=6f8ec4e977f6f80c msg="executing query" query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 type=range length=5m0s step=1s
Dec 23 23:44:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:44:19.819399083Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20080 wait_for_lock=1.532µs
Dec 23 23:44:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:44:19.819691954Z caller=metrics.go:237 component=querier org_id=fake traceID=6f8ec4e977f6f80c latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.006628743s end_delta=6.628863ms step=1s duration=2.562111ms status=200 limit=2 returned_lines=2 throughput=50MB total_bytes=129kB total_bytes_structured_metadata=9.9kB lines_per_second=482804 total_lines=1237 post_filter_lines=1237 total_entries=2 store_chunks_download_time=0s queue_time=30.457µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=118.795µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=129kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1237 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Dec 23 23:44:19 debian-instance loki[6318]: level=info ts=2024-12-23T23:44:19.821022347Z caller=metrics.go:237 component=frontend org_id=fake traceID=6f8ec4e977f6f80c latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.007961621s end_delta=7.961751ms step=1s duration=6.750428ms status=200 limit=2 returned_lines=0 throughput=19MB total_bytes=129kB total_bytes_structured_metadata=9.9kB lines_per_second=183247 total_lines=1237 post_filter_lines=1237 total_entries=2 store_chunks_download_time=0s queue_time=30µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=118.795µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=129kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1237 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Dec 23 23:44:20 debian-instance loki[6318]: level=info ts=2024-12-23T23:44:20.742689075Z caller=roundtrip.go:359 org_id=fake traceID=0a0fe4b4700503d2 msg="executing query" type=range query="{job=~\"loki.*|systemd-journal|alloy.*\"}" start=2024-12-23T23:39:20Z end=2024-12-23T23:44:20.741353478Z start_delta=5m0.742684246s end_delta=1.331049ms length=5m0.741353478s step=1000 query_hash=678938088
Dec 23 23:44:20 debian-instance loki[6318]: level=info ts=2024-12-23T23:44:20.743316577Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20080 wait_for_lock=1.082µs
Dec 23 23:44:20 debian-instance loki[6318]: level=info ts=2024-12-23T23:44:20.743481552Z caller=metrics.go:409 org_id=fake traceID=0a0fe4b4700503d2 latency=fast query_type=stats start=2024-12-23T23:38:50Z end=2024-12-23T23:44:20Z start_delta=5m30.743477324s end_delta=743.477575ms length=5m30s duration=279.488µs status=200 query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 total_entries=1
Dec 23 23:44:20 debian-instance loki[6318]: level=info ts=2024-12-23T23:44:20.744267689Z caller=engine.go:263 component=querier org_id=fake traceID=0a0fe4b4700503d2 msg="executing query" query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 type=range length=5m0.741353478s step=1s
Dec 23 23:44:20 debian-instance loki[6318]: level=info ts=2024-12-23T23:44:20.746986213Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20080 wait_for_lock=681ns
Dec 23 23:44:20 debian-instance loki[6318]: level=info ts=2024-12-23T23:44:20.747337267Z caller=metrics.go:237 component=querier org_id=fake traceID=0a0fe4b4700503d2 latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m0.741353478s start_delta=5m0.747323331s end_delta=5.969994ms step=1s duration=3.01691ms status=200 limit=10 returned_lines=10 throughput=43MB total_bytes=129kB total_bytes_structured_metadata=9.9kB lines_per_second=410022 total_lines=1237 post_filter_lines=1237 total_entries=10 store_chunks_download_time=0s queue_time=24.605µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=167.813µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=129kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1237 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Dec 23 23:44:20 debian-instance loki[6318]: level=info ts=2024-12-23T23:44:20.748032032Z caller=metrics.go:237 component=frontend org_id=fake traceID=0a0fe4b4700503d2 latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m0.741353478s start_delta=5m0.74802058s end_delta=6.667303ms step=1s duration=5.154716ms status=200 limit=10 returned_lines=0 throughput=25MB total_bytes=129kB total_bytes_structured_metadata=9.9kB lines_per_second=239974 total_lines=1237 post_filter_lines=1237 total_entries=10 store_chunks_download_time=0s queue_time=25µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=167.813µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=129kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1237 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
```
</details>

<details>
<summary><b>ALLOY Logs</b></summary>

```
Dec 23 23:43:20 debian-instance systemd[1]: Started alloy.service - Vendor-agnostic OpenTelemetry Collector distribution with programmable pipelines.
Dec 23 23:43:20 debian-instance alloy[6409]: ts=2024-12-23T23:43:20.174707035Z level=info "boringcrypto enabled"=false
Dec 23 23:43:20 debian-instance alloy[6409]: ts=2024-12-23T23:43:20.170651499Z level=info source=/go/pkg/mod/github.com/!kim!machine!gun/automemlimit@v0.6.0/memlimit/memlimit.go:170 msg="memory is not limited, skipping: %v" package=github.com/KimMachineGun/automemlimit/memlimit !BADKEY="memory is not limited"
Dec 23 23:43:20 debian-instance alloy[6409]: ts=2024-12-23T23:43:20.174776966Z level=info msg="no peer discovery configured: both join and discover peers are empty" service=cluster
Dec 23 23:43:20 debian-instance alloy[6409]: ts=2024-12-23T23:43:20.174784289Z level=info msg="starting complete graph evaluation" controller_path=/ controller_id="" trace_id=bb11e2dc62435d1fddae48de10b170b8
Dec 23 23:43:20 debian-instance alloy[6409]: ts=2024-12-23T23:43:20.174796462Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=bb11e2dc62435d1fddae48de10b170b8 node_id=loki.write.localhost duration=738.296µs
Dec 23 23:43:20 debian-instance alloy[6409]: ts=2024-12-23T23:43:20.174805759Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=bb11e2dc62435d1fddae48de10b170b8 node_id=tracing duration=5.83µs
Dec 23 23:43:20 debian-instance alloy[6409]: ts=2024-12-23T23:43:20.174813614Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=bb11e2dc62435d1fddae48de10b170b8 node_id=otel duration=3.176µs
Dec 23 23:43:20 debian-instance alloy[6409]: ts=2024-12-23T23:43:20.174821298Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=bb11e2dc62435d1fddae48de10b170b8 node_id=labelstore duration=5.831µs
Dec 23 23:43:20 debian-instance alloy[6409]: ts=2024-12-23T23:43:20.174829243Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=bb11e2dc62435d1fddae48de10b170b8 node_id=loki.relabel.journal duration=249.354µs
Dec 23 23:43:20 debian-instance alloy[6409]: ts=2024-12-23T23:43:20.174836947Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=bb11e2dc62435d1fddae48de10b170b8 node_id=loki.source.journal.read duration=2.058365ms
Dec 23 23:43:20 debian-instance alloy[6409]: ts=2024-12-23T23:43:20.174846826Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=bb11e2dc62435d1fddae48de10b170b8 node_id=logging duration=162.312µs
Dec 23 23:43:20 debian-instance alloy[6409]: ts=2024-12-23T23:43:20.174908791Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=bb11e2dc62435d1fddae48de10b170b8 node_id=remotecfg duration=46.928µs
Dec 23 23:43:20 debian-instance alloy[6409]: ts=2024-12-23T23:43:20.174933647Z level=info msg="applying non-TLS config to HTTP server" service=http
Dec 23 23:43:20 debian-instance alloy[6409]: ts=2024-12-23T23:43:20.174944748Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=bb11e2dc62435d1fddae48de10b170b8 node_id=http duration=20.518µs
Dec 23 23:43:20 debian-instance alloy[6409]: ts=2024-12-23T23:43:20.17496198Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=bb11e2dc62435d1fddae48de10b170b8 node_id=cluster duration=4.369µs
Dec 23 23:43:20 debian-instance alloy[6409]: ts=2024-12-23T23:43:20.174980204Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=bb11e2dc62435d1fddae48de10b170b8 node_id=livedebugging duration=8.055µs
Dec 23 23:43:20 debian-instance alloy[6409]: ts=2024-12-23T23:43:20.174995843Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=bb11e2dc62435d1fddae48de10b170b8 node_id=ui duration=4.429µs
Dec 23 23:43:20 debian-instance alloy[6409]: ts=2024-12-23T23:43:20.175006333Z level=info msg="finished complete graph evaluation" controller_path=/ controller_id="" trace_id=bb11e2dc62435d1fddae48de10b170b8 duration=3.483751ms
Dec 23 23:43:20 debian-instance alloy[6409]: ts=2024-12-23T23:43:20.175077163Z level=info msg="scheduling loaded components and services"
Dec 23 23:43:20 debian-instance alloy[6409]: ts=2024-12-23T23:43:20.175564511Z level=info msg="starting cluster node" service=cluster peers_count=0 peers="" advertise_addr=127.0.0.1:12345
Dec 23 23:43:20 debian-instance alloy[6409]: ts=2024-12-23T23:43:20.175803617Z level=info msg="peers changed" service=cluster peers_count=1 peers=debian-instance
Dec 23 23:43:20 debian-instance alloy[6409]: ts=2024-12-23T23:43:20.175842411Z level=info msg="now listening for http traffic" service=http addr=0.0.0.0:12345
```
</details>


## Process Information

<details>
<summary><b>INFLUXD Processes</b></summary>

```
COMMAND  PID     USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
influxd 6151 influxdb  cwd       DIR               0,48      4096 4998741 /
influxd 6151 influxdb  rtd       DIR               0,48      4096 4998741 /
influxd 6151 influxdb  txt       REG               0,48 121321064 4999721 /usr/bin/influxd
influxd 6151 influxdb  mem       REG               8,17           4999927 /var/lib/influxdb/engine/data/78fb0e902d4d1bcc/_series/07/0000 (path dev=0,48)
influxd 6151 influxdb  mem       REG               8,17           4999925 /var/lib/influxdb/engine/data/78fb0e902d4d1bcc/_series/06/0000 (path dev=0,48)
influxd 6151 influxdb  mem       REG               8,17           4999923 /var/lib/influxdb/engine/data/78fb0e902d4d1bcc/_series/05/0000 (path dev=0,48)
influxd 6151 influxdb  mem       REG               8,17           4999915 /var/lib/influxdb/engine/data/78fb0e902d4d1bcc/_series/04/0000 (path dev=0,48)
influxd 6151 influxdb  mem       REG               8,17           4999896 /var/lib/influxdb/engine/data/78fb0e902d4d1bcc/_series/03/0000 (path dev=0,48)
influxd 6151 influxdb  mem       REG               8,17           4999891 /var/lib/influxdb/engine/data/78fb0e902d4d1bcc/_series/02/0000 (path dev=0,48)
influxd 6151 influxdb  mem       REG               8,17           4999887 /var/lib/influxdb/engine/data/78fb0e902d4d1bcc/_series/01/0000 (path dev=0,48)
influxd 6151 influxdb  mem       REG               8,17           4999883 /var/lib/influxdb/engine/data/78fb0e902d4d1bcc/_series/00/0000 (path dev=0,48)
influxd 6151 influxdb  mem       REG               8,17           4999643 /var/lib/influxdb/influxd.bolt (path dev=0,48)
influxd 6151 influxdb  mem       REG               8,17           4999721 /usr/bin/influxd (path dev=0,48)
influxd 6151 influxdb    0r      CHR                1,3       0t0      47 /dev/null
influxd 6151 influxdb    1u     unix 0xffff8b8657091540       0t0  109111 type=STREAM (CONNECTED)
influxd 6151 influxdb    2u     unix 0xffff8b8657091540       0t0  109111 type=STREAM (CONNECTED)
influxd 6151 influxdb    3uW     REG               0,48    131072 4999643 /var/lib/influxdb/influxd.bolt
influxd 6151 influxdb    4u  a_inode               0,15         0      56 [eventpoll:5,8,9]
influxd 6151 influxdb    5r     FIFO               0,14       0t0  109796 pipe
influxd 6151 influxdb    6w     FIFO               0,14       0t0  109796 pipe
influxd 6151 influxdb    7u      REG               0,48    122880 4999649 /var/lib/influxdb/influxd.sqlite
influxd 6151 influxdb    8u     IPv6             108297       0t0     TCP *:8086 (LISTEN)
influxd 6151 influxdb    9u     IPv6             112208       0t0     TCP localhost:8086->localhost:45758 (ESTABLISHED)
influxd 6151 influxdb   10w      REG               0,48   4194304 4999883 /var/lib/influxdb/engine/data/78fb0e902d4d1bcc/_series/00/0000
influxd 6151 influxdb   11w      REG               0,48   4194304 4999887 /var/lib/influxdb/engine/data/78fb0e902d4d1bcc/_series/01/0000
influxd 6151 influxdb   12w      REG               0,48   4194304 4999891 /var/lib/influxdb/engine/data/78fb0e902d4d1bcc/_series/02/0000
influxd 6151 influxdb   13w      REG               0,48   4194304 4999896 /var/lib/influxdb/engine/data/78fb0e902d4d1bcc/_series/03/0000
influxd 6151 influxdb   14w      REG               0,48   4194304 4999915 /var/lib/influxdb/engine/data/78fb0e902d4d1bcc/_series/04/0000
influxd 6151 influxdb   15w      REG               0,48   4194304 4999923 /var/lib/influxdb/engine/data/78fb0e902d4d1bcc/_series/05/0000
influxd 6151 influxdb   16w      REG               0,48   4194304 4999925 /var/lib/influxdb/engine/data/78fb0e902d4d1bcc/_series/06/0000
influxd 6151 influxdb   17w      REG               0,48   4194304 4999927 /var/lib/influxdb/engine/data/78fb0e902d4d1bcc/_series/07/0000
influxd 6151 influxdb   18w      REG               0,48       117 4999932 /var/lib/influxdb/engine/data/78fb0e902d4d1bcc/autogen/1/index/0/L0-00000001.tsl
influxd 6151 influxdb   19w      REG               0,48        81 4999933 /var/lib/influxdb/engine/data/78fb0e902d4d1bcc/autogen/1/index/4/L0-00000001.tsl
influxd 6151 influxdb   20w      REG               0,48        27 4999936 /var/lib/influxdb/engine/data/78fb0e902d4d1bcc/autogen/1/index/3/L0-00000001.tsl
influxd 6151 influxdb   21w      REG               0,48       117 4999947 /var/lib/influxdb/engine/data/78fb0e902d4d1bcc/autogen/1/index/5/L0-00000001.tsl
influxd 6151 influxdb   22w      REG               0,48       117 4999938 /var/lib/influxdb/engine/data/78fb0e902d4d1bcc/autogen/1/index/1/L0-00000001.tsl
influxd 6151 influxdb   23w      REG               0,48        36 4999940 /var/lib/influxdb/engine/data/78fb0e902d4d1bcc/autogen/1/index/2/L0-00000001.tsl
influxd 6151 influxdb   24w      REG               0,48        72 4999950 /var/lib/influxdb/engine/data/78fb0e902d4d1bcc/autogen/1/index/6/L0-00000001.tsl
influxd 6151 influxdb   25u      REG               0,48     86638 4999957 /var/lib/influxdb/engine/wal/78fb0e902d4d1bcc/autogen/1/_00001.wal
influxd 6151 influxdb   27w      REG               0,48        72 4999952 /var/lib/influxdb/engine/data/78fb0e902d4d1bcc/autogen/1/index/7/L0-00000001.tsl
```
</details>

<details>
<summary><b>TELEGRAF Processes</b></summary>

```
COMMAND   PID     USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
telegraf 6237 telegraf  cwd       DIR               0,48      4096 4998741 /
telegraf 6237 telegraf  rtd       DIR               0,48      4096 4998741 /
telegraf 6237 telegraf  txt       REG               0,48 268763288 4999772 /usr/bin/telegraf
telegraf 6237 telegraf  mem       REG               8,17           4999772 /usr/bin/telegraf (path dev=0,48)
telegraf 6237 telegraf    0r      CHR                1,3       0t0      47 /dev/null
telegraf 6237 telegraf    1u     unix 0xffff8b86b5dcfb40       0t0  110054 type=STREAM (CONNECTED)
telegraf 6237 telegraf    2u     unix 0xffff8b86b5dcfb40       0t0  110054 type=STREAM (CONNECTED)
telegraf 6237 telegraf    3u     unix 0xffff8b86b5dce600       0t0  110060 type=DGRAM (CONNECTED)
telegraf 6237 telegraf    4u  a_inode               0,15         0      56 [eventpoll:3,5,15]
telegraf 6237 telegraf    5u  a_inode               0,15         0      56 [eventfd:16]
telegraf 6237 telegraf    6u  a_inode               0,15         0      56 [pidfd:1]
telegraf 6237 telegraf    7u  a_inode               0,15         0      56 [pidfd:28]
telegraf 6237 telegraf    8u  a_inode               0,15         0      56 [pidfd]
telegraf 6237 telegraf    9u  a_inode               0,15         0      56 [pidfd:6151]
telegraf 6237 telegraf   10u  a_inode               0,15         0      56 [pidfd]
telegraf 6237 telegraf   11u  a_inode               0,15         0      56 [pidfd]
telegraf 6237 telegraf   12u  a_inode               0,15         0      56 [pidfd]
telegraf 6237 telegraf   13u  a_inode               0,15         0      56 [pidfd]
telegraf 6237 telegraf   14u  a_inode               0,15         0      56 [pidfd:6237]
telegraf 6237 telegraf   15u     IPv4             113950       0t0     TCP localhost:45758->localhost:8086 (ESTABLISHED)
```
</details>

<details>
<summary><b>LOKI Processes</b></summary>

```
COMMAND  PID USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
loki    6318 loki  cwd       DIR               0,48      4096 4998741 /
loki    6318 loki  rtd       DIR               0,48      4096 4998741 /
loki    6318 loki  txt       REG               0,48 102408344 4999824 /usr/bin/loki
loki    6318 loki  mem       REG               8,17           4999824 /usr/bin/loki (path dev=0,48)
loki    6318 loki    0r      CHR                1,3       0t0      47 /dev/null
loki    6318 loki    1u     unix 0xffff8b86570950c0       0t0  112277 type=STREAM (CONNECTED)
loki    6318 loki    2u     unix 0xffff8b86570950c0       0t0  112277 type=STREAM (CONNECTED)
loki    6318 loki    3u     unix 0xffff8b8657091100       0t0  112282 @615cc type=DGRAM (UNCONNECTED)
loki    6318 loki    4u  a_inode               0,15         0      56 [eventpoll:3,5,6,7,8,9,12,13,14,15,16,17,18,19,20,21,22,25,26,27,28]
loki    6318 loki    5u  a_inode               0,15         0      56 [eventfd:12]
loki    6318 loki    6u     IPv4             113423       0t0     UDP localhost:36851->localhost:6831 
loki    6318 loki    7u     unix 0xffff8b8657090880       0t0  112284 type=DGRAM (CONNECTED)
loki    6318 loki    8u     IPv6             113430       0t0     TCP *:3100 (LISTEN)
loki    6318 loki    9u     IPv6             113431       0t0     TCP *:9095 (LISTEN)
loki    6318 loki   10w      REG               8,17         0    7078 /tmp/loki/tsdb-shipper-active/wal/filesystem_2024-05-30/1734997399/00000000
loki    6318 loki   11w      REG               8,17    169764    7096 /tmp/loki/wal/00000001
loki    6318 loki   12u     IPv4             112601       0t0     TCP localhost:45032->localhost:9095 (ESTABLISHED)
loki    6318 loki   13u     IPv6             115883       0t0     TCP localhost:9095->localhost:45032 (ESTABLISHED)
loki    6318 loki   14u     IPv4             112612       0t0     TCP localhost:45044->localhost:9095 (ESTABLISHED)
loki    6318 loki   15u     IPv6             115240       0t0     TCP localhost:9095->localhost:45044 (ESTABLISHED)
loki    6318 loki   16u     IPv6             117963       0t0     TCP localhost:3100->localhost:45944 (ESTABLISHED)
loki    6318 loki   17u     IPv4             115498       0t0     TCP localhost:45060->localhost:9095 (ESTABLISHED)
loki    6318 loki   18u     IPv6             116138       0t0     TCP localhost:9095->localhost:45060 (ESTABLISHED)
loki    6318 loki   19u     IPv4             119857       0t0     TCP localhost:45064->localhost:9095 (ESTABLISHED)
loki    6318 loki   20u     IPv6             118326       0t0     TCP localhost:9095->localhost:45064 (ESTABLISHED)
loki    6318 loki   21u     IPv4             121509       0t0     TCP localhost:45116->localhost:9095 (ESTABLISHED)
loki    6318 loki   22u     IPv6             121510       0t0     TCP localhost:9095->localhost:45116 (ESTABLISHED)
loki    6318 loki   23u  a_inode               0,15         0      56 [pidfd:6318]
loki    6318 loki   25u     IPv4             163084       0t0     TCP debian-instance:55994->debian-instance:9095 (ESTABLISHED)
loki    6318 loki   26u     IPv6             160531       0t0     TCP debian-instance:9095->debian-instance:55994 (ESTABLISHED)
loki    6318 loki   27u     IPv4             163085       0t0     TCP localhost:44374->localhost:9095 (ESTABLISHED)
loki    6318 loki   28u     IPv6             163086       0t0     TCP localhost:9095->localhost:44374 (ESTABLISHED)
```
</details>

<details>
<summary><b>ALLOY Processes</b></summary>

```
COMMAND  PID  USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
alloy   6409 alloy  cwd       DIR               0,48      4096 4999715 /var/lib/alloy
alloy   6409 alloy  rtd       DIR               0,48      4096 4998741 /
alloy   6409 alloy  txt       REG               0,48 303806752 4999840 /usr/bin/alloy
alloy   6409 alloy  mem       REG               8,17           4999840 /usr/bin/alloy (path dev=0,48)
alloy   6409 alloy  mem       REG               8,17           4998806 /var/log/journal/7eb46eab1a2a4a4da8901052d3797a9a/system.journal (path dev=0,48)
alloy   6409 alloy  mem       REG               8,17           4487081 /usr/lib/x86_64-linux-gnu/libgpg-error.so.0.33.1 (path dev=0,48)
alloy   6409 alloy  mem       REG               8,17           4487087 /usr/lib/x86_64-linux-gnu/liblz4.so.1.9.4 (path dev=0,48)
alloy   6409 alloy  mem       REG               8,17           4487152 /usr/lib/x86_64-linux-gnu/libzstd.so.1.5.4 (path dev=0,48)
alloy   6409 alloy  mem       REG               8,17           4487089 /usr/lib/x86_64-linux-gnu/liblzma.so.5.4.1 (path dev=0,48)
alloy   6409 alloy  mem       REG               8,17           4487075 /usr/lib/x86_64-linux-gnu/libgcrypt.so.20.4.1 (path dev=0,48)
alloy   6409 alloy  mem       REG               8,17           4487056 /usr/lib/x86_64-linux-gnu/libcap.so.2.66 (path dev=0,48)
alloy   6409 alloy  mem       REG               8,17           4487132 /usr/lib/x86_64-linux-gnu/libsystemd.so.0.35.0 (path dev=0,48)
alloy   6409 alloy  mem       REG               8,17           4487051 /usr/lib/x86_64-linux-gnu/libc.so.6 (path dev=0,48)
alloy   6409 alloy  mem       REG               8,17           4487064 /usr/lib/x86_64-linux-gnu/libdl.so.2 (path dev=0,48)
alloy   6409 alloy  mem       REG               8,17           4487117 /usr/lib/x86_64-linux-gnu/libpthread.so.0 (path dev=0,48)
alloy   6409 alloy  mem       REG               8,17           4487033 /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2 (path dev=0,48)
alloy   6409 alloy    0r      CHR                1,3       0t0      47 /dev/null
alloy   6409 alloy    1u     unix 0xffff8b864555a640       0t0  117072 type=STREAM (CONNECTED)
alloy   6409 alloy    2u     unix 0xffff8b864555a640       0t0  117072 type=STREAM (CONNECTED)
alloy   6409 alloy    3u     IPv6             115224       0t0     TCP *:12345 (LISTEN)
alloy   6409 alloy    4u  a_inode               0,15         0      56 [eventpoll:3,5,9]
alloy   6409 alloy    5r     FIFO               0,14       0t0  115208 pipe
alloy   6409 alloy    6w     FIFO               0,14       0t0  115208 pipe
alloy   6409 alloy    7r  a_inode               0,15         0      56 inotify
alloy   6409 alloy    8r      REG               0,48   8388608 4998806 /var/log/journal/7eb46eab1a2a4a4da8901052d3797a9a/system.journal
alloy   6409 alloy    9u     IPv4             116137       0t0     TCP localhost:45944->localhost:3100 (ESTABLISHED)
```
</details>

