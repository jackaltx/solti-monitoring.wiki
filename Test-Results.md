# Test Results: 2024-12-19T17:12:50Z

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
Dec 19 17:10:44 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 19 17:10:47 instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 19 17:10:47 instance influxd-systemd-start.sh[2401]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 19 17:10:47 instance influxd-systemd-start.sh[2400]: ts=2024-12-19T17:10:47.237261Z lvl=info msg="Welcome to InfluxDB" log_id=0tZzFfmG000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Dec 19 17:10:47 instance influxd-systemd-start.sh[2400]: ts=2024-12-19T17:10:47.239714Z lvl=info msg="Resources opened" log_id=0tZzFfmG000 service=bolt path=/var/lib/influxdb/influxd.bolt
Dec 19 17:10:47 instance influxd-systemd-start.sh[2400]: ts=2024-12-19T17:10:47.239780Z lvl=info msg="Resources opened" log_id=0tZzFfmG000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Dec 19 17:10:47 instance influxd-systemd-start.sh[2400]: ts=2024-12-19T17:10:47.240254Z lvl=info msg="Bringing up metadata migrations" log_id=0tZzFfmG000 service="KV migrations" migration_count=20
Dec 19 17:10:47 instance influxd-systemd-start.sh[2415]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 19 17:10:47 instance influxd-systemd-start.sh[2400]: ts=2024-12-19T17:10:47.280992Z lvl=info msg="Bringing up metadata migrations" log_id=0tZzFfmG000 service="SQL migrations" migration_count=8
Dec 19 17:10:47 instance influxd-systemd-start.sh[2400]: ts=2024-12-19T17:10:47.312157Z lvl=info msg="Using data dir" log_id=0tZzFfmG000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Dec 19 17:10:47 instance influxd-systemd-start.sh[2400]: ts=2024-12-19T17:10:47.312307Z lvl=info msg="Compaction settings" log_id=0tZzFfmG000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Dec 19 17:10:47 instance influxd-systemd-start.sh[2400]: ts=2024-12-19T17:10:47.312329Z lvl=info msg="Open store (start)" log_id=0tZzFfmG000 service=storage-engine service=store op_name=tsdb_open op_event=start
Dec 19 17:10:47 instance influxd-systemd-start.sh[2400]: ts=2024-12-19T17:10:47.312387Z lvl=info msg="Open store (end)" log_id=0tZzFfmG000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.059ms
Dec 19 17:10:47 instance influxd-systemd-start.sh[2400]: ts=2024-12-19T17:10:47.312419Z lvl=info msg="Starting retention policy enforcement service" log_id=0tZzFfmG000 service=retention check_interval=30m
Dec 19 17:10:47 instance influxd-systemd-start.sh[2400]: ts=2024-12-19T17:10:47.312430Z lvl=info msg="Starting precreation service" log_id=0tZzFfmG000 service=shard-precreation check_interval=10m advance_period=30m
Dec 19 17:10:47 instance influxd-systemd-start.sh[2400]: ts=2024-12-19T17:10:47.313120Z lvl=info msg="Starting query controller" log_id=0tZzFfmG000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Dec 19 17:10:47 instance influxd-systemd-start.sh[2400]: ts=2024-12-19T17:10:47.314984Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0tZzFfmG000 max_select_point=0 max_select_series=0 max_select_buckets=0
Dec 19 17:10:47 instance influxd-systemd-start.sh[2400]: ts=2024-12-19T17:10:47.318868Z lvl=info msg=Listening log_id=0tZzFfmG000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Dec 19 17:10:47 instance influxd-systemd-start.sh[2425]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 19 17:10:47 instance influxd-systemd-start.sh[2399]: InfluxDB started
Dec 19 17:10:47 instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 19 17:11:11 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 19 17:11:11 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 19 17:11:29 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 19 17:11:29 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 19 17:11:29 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 19 17:11:29 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 19 17:11:41 instance systemd[1]: Stopping influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 19 17:11:41 instance systemd[1]: influxdb.service: Deactivated successfully.
Dec 19 17:11:41 instance systemd[1]: Stopped influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 19 17:11:41 instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 19 17:11:41 instance influxd-systemd-start.sh[6564]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 19 17:11:41 instance influxd-systemd-start.sh[6563]: ts=2024-12-19T17:11:41.708788Z lvl=info msg="Welcome to InfluxDB" log_id=0tZzI~Z0000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Dec 19 17:11:41 instance influxd-systemd-start.sh[6563]: ts=2024-12-19T17:11:41.709508Z lvl=info msg="Resources opened" log_id=0tZzI~Z0000 service=bolt path=/var/lib/influxdb/influxd.bolt
Dec 19 17:11:41 instance influxd-systemd-start.sh[6563]: ts=2024-12-19T17:11:41.709598Z lvl=info msg="Resources opened" log_id=0tZzI~Z0000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Dec 19 17:11:41 instance influxd-systemd-start.sh[6563]: ts=2024-12-19T17:11:41.711737Z lvl=info msg="Checking InfluxDB metadata for prior version." log_id=0tZzI~Z0000 bolt_path=/var/lib/influxdb/influxd.bolt
Dec 19 17:11:41 instance influxd-systemd-start.sh[6563]: ts=2024-12-19T17:11:41.711898Z lvl=info msg="Using data dir" log_id=0tZzI~Z0000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Dec 19 17:11:41 instance influxd-systemd-start.sh[6563]: ts=2024-12-19T17:11:41.711926Z lvl=info msg="Compaction settings" log_id=0tZzI~Z0000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Dec 19 17:11:41 instance influxd-systemd-start.sh[6563]: ts=2024-12-19T17:11:41.711937Z lvl=info msg="Open store (start)" log_id=0tZzI~Z0000 service=storage-engine service=store op_name=tsdb_open op_event=start
Dec 19 17:11:41 instance influxd-systemd-start.sh[6563]: ts=2024-12-19T17:11:41.711991Z lvl=info msg="Open store (end)" log_id=0tZzI~Z0000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.055ms
Dec 19 17:11:41 instance influxd-systemd-start.sh[6563]: ts=2024-12-19T17:11:41.712026Z lvl=info msg="Starting retention policy enforcement service" log_id=0tZzI~Z0000 service=retention check_interval=30m
Dec 19 17:11:41 instance influxd-systemd-start.sh[6563]: ts=2024-12-19T17:11:41.712039Z lvl=info msg="Starting precreation service" log_id=0tZzI~Z0000 service=shard-precreation check_interval=10m advance_period=30m
Dec 19 17:11:41 instance influxd-systemd-start.sh[6563]: ts=2024-12-19T17:11:41.712733Z lvl=info msg="Starting query controller" log_id=0tZzI~Z0000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Dec 19 17:11:41 instance influxd-systemd-start.sh[6563]: ts=2024-12-19T17:11:41.714290Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0tZzI~Z0000 max_select_point=0 max_select_series=0 max_select_buckets=0
Dec 19 17:11:41 instance influxd-systemd-start.sh[6563]: ts=2024-12-19T17:11:41.717704Z lvl=info msg=Listening log_id=0tZzI~Z0000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Dec 19 17:11:41 instance influxd-systemd-start.sh[6578]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 19 17:11:41 instance influxd-systemd-start.sh[6589]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 19 17:11:41 instance influxd-systemd-start.sh[6562]: InfluxDB started
Dec 19 17:11:41 instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 19 17:11:43 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 19 17:11:52 instance influxd-systemd-start.sh[6563]: ts=2024-12-19T17:11:52.491747Z lvl=info msg="index opened with 8 partitions" log_id=0tZzI~Z0000 service=storage-engine index=tsi
Dec 19 17:11:52 instance influxd-systemd-start.sh[6563]: ts=2024-12-19T17:11:52.492129Z lvl=info msg="loading changes (start)" log_id=0tZzI~Z0000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/922d9539d4cf5e8a/autogen/1/fields.idxl op_event=start
Dec 19 17:11:52 instance influxd-systemd-start.sh[6563]: ts=2024-12-19T17:11:52.492165Z lvl=info msg="loading changes (end)" log_id=0tZzI~Z0000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/922d9539d4cf5e8a/autogen/1/fields.idxl op_event=end op_elapsed=0.046ms
Dec 19 17:11:52 instance influxd-systemd-start.sh[6563]: ts=2024-12-19T17:11:52.492373Z lvl=info msg="Reindexing TSM data" log_id=0tZzI~Z0000 service=storage-engine engine=tsm1 db_shard_id=1
Dec 19 17:11:52 instance influxd-systemd-start.sh[6563]: ts=2024-12-19T17:11:52.492382Z lvl=info msg="Reindexing WAL data" log_id=0tZzI~Z0000 service=storage-engine engine=tsm1 db_shard_id=1
Dec 19 17:11:52 instance influxd-systemd-start.sh[6563]: ts=2024-12-19T17:11:52.500925Z lvl=info msg="saving field index changes (start)" log_id=0tZzI~Z0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Dec 19 17:11:52 instance influxd-systemd-start.sh[6563]: ts=2024-12-19T17:11:52.502053Z lvl=info msg="saving field index changes (end)" log_id=0tZzI~Z0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=1.161ms
Dec 19 17:12:02 instance influxd-systemd-start.sh[6563]: ts=2024-12-19T17:12:02.477741Z lvl=info msg="saving field index changes (start)" log_id=0tZzI~Z0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Dec 19 17:12:02 instance influxd-systemd-start.sh[6563]: ts=2024-12-19T17:12:02.478504Z lvl=info msg="saving field index changes (end)" log_id=0tZzI~Z0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.771ms
Dec 19 17:12:12 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 19 17:12:12 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 19 17:12:22 instance influxd-systemd-start.sh[6563]: ts=2024-12-19T17:12:22.476480Z lvl=info msg="saving field index changes (start)" log_id=0tZzI~Z0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Dec 19 17:12:22 instance influxd-systemd-start.sh[6563]: ts=2024-12-19T17:12:22.477415Z lvl=info msg="saving field index changes (end)" log_id=0tZzI~Z0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.940ms
```
</details>

<details>
<summary><b>TELEGRAF Logs</b></summary>

```
Dec 19 17:11:11 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 19 17:11:11 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 19 17:11:29 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 19 17:11:29 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 19 17:11:29 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 19 17:11:29 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 19 17:11:42 instance systemd[1]: Starting telegraf.service - Telegraf...
Dec 19 17:11:42 instance telegraf[6658]: 2024-12-19T17:11:42Z I! Loading config: /etc/telegraf/telegraf.conf
Dec 19 17:11:42 instance telegraf[6658]: 2024-12-19T17:11:42Z I! Loading config: /etc/telegraf/telegraf.d/inputs.conf
Dec 19 17:11:42 instance telegraf[6658]: 2024-12-19T17:11:42Z I! Loading config: /etc/telegraf/telegraf.d/output-localhost.conf
Dec 19 17:11:42 instance telegraf[6658]: 2024-12-19T17:11:42Z I! Starting Telegraf 1.33.0 brought to you by InfluxData the makers of InfluxDB
Dec 19 17:11:42 instance telegraf[6658]: 2024-12-19T17:11:42Z I! Available plugins: 236 inputs, 9 aggregators, 33 processors, 26 parsers, 63 outputs, 6 secret-stores
Dec 19 17:11:42 instance telegraf[6658]: 2024-12-19T17:11:42Z I! Loaded inputs: cpu (2x) disk (2x) diskio (2x) interrupts kernel (2x) linux_sysctl_fs mem (2x) net netstat nstat processes (2x) swap (2x) system (2x)
Dec 19 17:11:42 instance telegraf[6658]: 2024-12-19T17:11:42Z I! Loaded aggregators:
Dec 19 17:11:42 instance telegraf[6658]: 2024-12-19T17:11:42Z I! Loaded processors:
Dec 19 17:11:42 instance telegraf[6658]: 2024-12-19T17:11:42Z I! Loaded secretstores:
Dec 19 17:11:42 instance telegraf[6658]: 2024-12-19T17:11:42Z I! Loaded outputs: influxdb_v2
Dec 19 17:11:42 instance telegraf[6658]: 2024-12-19T17:11:42Z I! Tags enabled: host=instance
Dec 19 17:11:42 instance telegraf[6658]: 2024-12-19T17:11:42Z I! [agent] Config: Interval:10s, Quiet:false, Hostname:"instance", Flush Interval:10s
Dec 19 17:11:42 instance telegraf[6658]: 2024-12-19T17:11:42Z W! DeprecationWarning: Value "false" for option "ignore_protocol_stats" of plugin "inputs.net" deprecated since version 1.27.3 and will be removed in 1.36.0: use the 'inputs.nstat' plugin instead for protocol stats
Dec 19 17:11:42 instance systemd[1]: Started telegraf.service - Telegraf.
Dec 19 17:11:43 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 19 17:11:50 instance telegraf[6658]: 2024-12-19T17:11:50Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Dec 19 17:11:50 instance telegraf[6658]: 2024-12-19T17:11:50Z W! [inputs.diskio] Unable to gather disk name for "sdb15": error reading /dev/.udev/db/block:sdb15: stat /dev/.udev/db/block:sdb15: no such file or directory
Dec 19 17:11:50 instance telegraf[6658]: 2024-12-19T17:11:50Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Dec 19 17:11:50 instance telegraf[6658]: 2024-12-19T17:11:50Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Dec 19 17:11:50 instance telegraf[6658]: 2024-12-19T17:11:50Z W! [inputs.diskio] Unable to gather disk name for "sdb14": error reading /dev/.udev/db/block:sdb14: stat /dev/.udev/db/block:sdb14: no such file or directory
Dec 19 17:11:50 instance telegraf[6658]: 2024-12-19T17:11:50Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Dec 19 17:11:50 instance telegraf[6658]: 2024-12-19T17:11:50Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Dec 19 17:11:50 instance telegraf[6658]: 2024-12-19T17:11:50Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Dec 19 17:11:50 instance telegraf[6658]: 2024-12-19T17:11:50Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Dec 19 17:11:50 instance telegraf[6658]: 2024-12-19T17:11:50Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Dec 19 17:11:50 instance telegraf[6658]: 2024-12-19T17:11:50Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Dec 19 17:11:50 instance telegraf[6658]: 2024-12-19T17:11:50Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Dec 19 17:11:50 instance telegraf[6658]: 2024-12-19T17:11:50Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Dec 19 17:11:50 instance telegraf[6658]: 2024-12-19T17:11:50Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Dec 19 17:11:50 instance telegraf[6658]: 2024-12-19T17:11:50Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Dec 19 17:11:50 instance telegraf[6658]: 2024-12-19T17:11:50Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Dec 19 17:11:50 instance telegraf[6658]: 2024-12-19T17:11:50Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Dec 19 17:11:50 instance telegraf[6658]: 2024-12-19T17:11:50Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Dec 19 17:11:50 instance telegraf[6658]: 2024-12-19T17:11:50Z W! [inputs.diskio] Unable to gather disk name for "sdb14": error reading /dev/.udev/db/block:sdb14: stat /dev/.udev/db/block:sdb14: no such file or directory
Dec 19 17:11:50 instance telegraf[6658]: 2024-12-19T17:11:50Z W! [inputs.diskio] Unable to gather disk name for "sdb15": error reading /dev/.udev/db/block:sdb15: stat /dev/.udev/db/block:sdb15: no such file or directory
Dec 19 17:12:12 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 19 17:12:12 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
```
</details>

<details>
<summary><b>LOKI Logs</b></summary>

```
Dec 19 17:11:29 instance systemd[1]: Started loki.service - Loki service.
Dec 19 17:11:29 instance loki[5648]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 19 17:11:29 instance loki[5648]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 19 17:11:29 instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 19 17:11:29 instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 19 17:11:31 instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 1.
Dec 19 17:11:31 instance systemd[1]: Stopped loki.service - Loki service.
Dec 19 17:11:31 instance systemd[1]: Started loki.service - Loki service.
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.663209093Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.1, branch=release-3.3.x, revision=60f2af32)"
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.663466793Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.665755155Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.668673128Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.042µs distinct_users_len=0 distinct_users=
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.668701662Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.669245083Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.669820435Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.669857154Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.669879986Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.67549182Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.676156377Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.678715532Z caller=module_service.go:82 msg=starting module=server
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.678850585Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.678866204Z caller=module_service.go:82 msg=starting module=memberlist-kv
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.678902763Z caller=module_service.go:82 msg=starting module=ring
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.679006896Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.679109407Z caller=module_service.go:82 msg=starting module=ingester-querier
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.679133552Z caller=module_service.go:82 msg=starting module=store
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.679203117Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.679221506Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.679260093Z caller=module_service.go:82 msg=starting module=analytics
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.679289082Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.679396743Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=instance ring=scheduler
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.67940615Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.679504082Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.679523517Z caller=module_service.go:82 msg=starting module=ruler
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.679533016Z caller=module_service.go:82 msg=starting module=compactor
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.679532544Z caller=ruler.go:533 msg="ruler up and running"
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.679576016Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.679603646Z caller=module_service.go:82 msg=starting module=distributor
Dec 19 17:11:31 instance loki[5855]: level=error ts=2024-12-19T17:11:31.679640214Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.67965577Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=instance ring=distributor
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.679679588Z caller=ring.go:316 component=distributor msg="ring doesn't exist in KV store yet"
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.679700458Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=instance ring=compactor
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.679707471Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.679790285Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.679797198Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.679808365Z caller=module_service.go:82 msg=starting module=ingester
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.679827901Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.679832254Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.679873566Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.679903201Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=77.204µs errors=false
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.679914011Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.68011181Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=285.512µs errors=false
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.680124563Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.680131737Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=305.579µs
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.680191789Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.680219891Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.680266438Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.680359471Z caller=wal.go:156 msg=started component=wal
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.680635595Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=16.380087769s
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.801039583Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.871416278Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.871543615Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.976758136Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.976831452Z caller=module_service.go:82 msg=starting module=query-scheduler
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.976929332Z caller=module_service.go:82 msg=starting module=querier
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.976976229Z caller=module_service.go:82 msg=starting module=query-frontend
Dec 19 17:11:31 instance loki[5855]: level=info ts=2024-12-19T17:11:31.977028317Z caller=loki.go:542 msg="Loki started" startup_time=324.390634ms
Dec 19 17:11:35 instance loki[5855]: level=info ts=2024-12-19T17:11:34.977226627Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Dec 19 17:11:35 instance loki[5855]: level=info ts=2024-12-19T17:11:34.977247236Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Dec 19 17:11:36 instance loki[5855]: level=info ts=2024-12-19T17:11:36.80136918Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Dec 19 17:11:36 instance loki[5855]: level=info ts=2024-12-19T17:11:36.801425254Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Dec 19 17:11:42 instance loki[5855]: level=info ts=2024-12-19T17:11:41.977245796Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Dec 19 17:11:43 instance systemd[1]: Stopping loki.service - Loki service...
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.203747371Z caller=signals.go:62 msg="=== received SIGINT/SIGTERM ===\n*** exiting"
Dec 19 17:11:43 instance loki[5855]: level=error ts=2024-12-19T17:11:43.204142121Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Dec 19 17:11:43 instance loki[5855]: level=error ts=2024-12-19T17:11:43.204142143Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Dec 19 17:11:43 instance loki[5855]: level=error ts=2024-12-19T17:11:43.204171315Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Dec 19 17:11:43 instance loki[5855]: level=error ts=2024-12-19T17:11:43.204171357Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.204192605Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=compactor
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.204276487Z caller=wal.go:144 msg=stopped component=wal
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.204277751Z caller=manager.go:267 msg="stopping user managers"
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.204287038Z caller=manager.go:281 msg="all user managers stopped"
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.204293059Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.204291304Z caller=lifecycler.go:594 component=ingester msg="lifecycler loop() exited gracefully" ring=ingester
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.204298051Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=compactor
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.204305461Z caller=lifecycler.go:977 component=ingester msg="changing instance state from" old_state=ACTIVE new_state=LEAVING ring=ingester
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.204315421Z caller=module_service.go:120 msg="module stopped" module=ruler
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.204332546Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=compactor
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.204338078Z caller=basic_lifecycler.go:240 component=distributor msg="ring lifecycler is shutting down" ring=distributor
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.20435631Z caller=compactor.go:475 msg="compactor exiting"
Dec 19 17:11:43 instance loki[5855]: level=error ts=2024-12-19T17:11:43.204420081Z caller=compactor.go:534 msg="failed to run compaction" err="context canceled"
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.204428496Z caller=compactor.go:592 msg="compactor started"
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.204452807Z caller=lifecycler.go:1056 component=ingester msg="transfers are disabled"
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.204462375Z caller=lifecycler.go:1073 component=ingester msg="lifecycler entering final sleep before shutdown" final_sleep=0s
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.204514241Z caller=lifecycler.go:646 component=ingester msg="instance removed from the KV store" ring=ingester
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.204536563Z caller=basic_lifecycler.go:405 component=distributor msg="unregistering instance from ring" ring=distributor
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.204566669Z caller=basic_lifecycler.go:280 component=distributor msg="instance removed from the ring" ring=distributor
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.204651735Z caller=module_service.go:120 msg="module stopped" module=compactor
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.204663377Z caller=module_service.go:120 msg="module stopped" module=distributor
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.20470792Z caller=module_service.go:120 msg="module stopped" module=ingester
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.204817715Z caller=module_service.go:120 msg="module stopped" module=querier
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.204846939Z caller=module_service.go:120 msg="module stopped" module=ingester-querier
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.205163901Z caller=table_manager.go:77 index-store=tsdb-2024-05-30 msg="stopping table manager"
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.205185421Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.20521164Z caller=module_service.go:120 msg="module stopped" module=store
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.705068061Z caller=module_service.go:120 msg="module stopped" module=query-frontend
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.705135152Z caller=module_service.go:120 msg="module stopped" module=query-frontend-tripperware
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.705146772Z caller=module_service.go:120 msg="module stopped" module=query-scheduler
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.70516741Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=scheduler
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.705277846Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=scheduler
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.705287459Z caller=module_service.go:120 msg="module stopped" module=cache-generation-loader
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.705321828Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=scheduler
Dec 19 17:11:43 instance loki[5855]: level=info ts=2024-12-19T17:11:43.705337808Z caller=module_service.go:120 msg="module stopped" module=query-scheduler-ring
Dec 19 17:12:11 instance loki[5855]: level=info ts=2024-12-19T17:12:11.686224835Z caller=module_service.go:120 msg="module stopped" module=analytics
Dec 19 17:12:11 instance loki[5855]: level=info ts=2024-12-19T17:12:11.6943328Z caller=module_service.go:120 msg="module stopped" module=ring
Dec 19 17:12:11 instance loki[5855]: level=info ts=2024-12-19T17:12:11.694361551Z caller=module_service.go:120 msg="module stopped" module=memberlist-kv
Dec 19 17:12:11 instance loki[5855]: level=info ts=2024-12-19T17:12:11.694670086Z caller=modules.go:1917 msg="server stopped"
Dec 19 17:12:11 instance loki[5855]: level=info ts=2024-12-19T17:12:11.694682579Z caller=module_service.go:120 msg="module stopped" module=server
Dec 19 17:12:11 instance loki[5855]: level=info ts=2024-12-19T17:12:11.694695263Z caller=loki.go:542 msg="Loki stopped" running_time=40.042057641s
Dec 19 17:12:11 instance systemd[1]: loki.service: Deactivated successfully.
Dec 19 17:12:11 instance systemd[1]: Stopped loki.service - Loki service.
Dec 19 17:12:11 instance systemd[1]: Started loki.service - Loki service.
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.777321008Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.1, branch=release-3.3.x, revision=60f2af32)"
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.77754759Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.779417663Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.781956272Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.673µs distinct_users_len=0 distinct_users=
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.782010403Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.782147886Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.782388417Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.782442238Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.782480529Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.785646967Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.787615645Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.79133902Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.791241435Z caller=module_service.go:82 msg=starting module=server
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.79152978Z caller=module_service.go:82 msg=starting module=memberlist-kv
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.791559586Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.791580339Z caller=module_service.go:82 msg=starting module=ring
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.7915834Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.791581138Z caller=module_service.go:82 msg=starting module=store
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.791662467Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.7916613Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.791698997Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=instance ring=scheduler
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.791712552Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.791733364Z caller=module_service.go:82 msg=starting module=ingester-querier
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.791776976Z caller=module_service.go:82 msg=starting module=analytics
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.791829704Z caller=module_service.go:82 msg=starting module=ingester
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.791848028Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.791868882Z caller=module_service.go:82 msg=starting module=distributor
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.791874354Z caller=module_service.go:82 msg=starting module=compactor
Dec 19 17:12:11 instance loki[6749]: level=error ts=2024-12-19T17:12:11.791907594Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.791909472Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.791952468Z caller=module_service.go:82 msg=starting module=ruler
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.79197533Z caller=ruler.go:533 msg="ruler up and running"
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.791977008Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=130.133µs errors=false
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.791990153Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.792112937Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=instance ring=distributor
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.792112838Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.792130631Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.792193167Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.792198085Z caller=ring.go:316 component=distributor msg="ring doesn't exist in KV store yet"
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.79222107Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.792331616Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=instance ring=compactor
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.792339851Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.792343621Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=497.006µs errors=false
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.792355243Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.792361885Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=515.079µs
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.792442355Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.792455757Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.792463151Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.792469987Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.792512873Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.792565341Z caller=wal.go:156 msg=started component=wal
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.792592161Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=6.02071796s
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.792739078Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.901731929Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.988052625Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.988122826Z caller=module_service.go:82 msg=starting module=query-scheduler
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.988211832Z caller=module_service.go:82 msg=starting module=query-frontend
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.988289782Z caller=module_service.go:82 msg=starting module=querier
Dec 19 17:12:11 instance loki[6749]: level=info ts=2024-12-19T17:12:11.988351629Z caller=loki.go:542 msg="Loki started" startup_time=228.970048ms
Dec 19 17:12:15 instance loki[6749]: level=info ts=2024-12-19T17:12:14.9888648Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Dec 19 17:12:15 instance loki[6749]: level=info ts=2024-12-19T17:12:14.988907576Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Dec 19 17:12:16 instance loki[6749]: level=info ts=2024-12-19T17:12:16.901875364Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Dec 19 17:12:16 instance loki[6749]: level=info ts=2024-12-19T17:12:16.901931969Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Dec 19 17:12:22 instance loki[6749]: level=info ts=2024-12-19T17:12:21.988679358Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Dec 19 17:12:41 instance loki[6749]: level=info ts=2024-12-19T17:12:41.793780775Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Dec 19 17:12:41 instance loki[6749]: level=info ts=2024-12-19T17:12:41.79379952Z caller=recalculate_owned_streams.go:63 msg="detected ring changes, re-evaluating streams ownership"
Dec 19 17:12:41 instance loki[6749]: level=info ts=2024-12-19T17:12:41.793811593Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Dec 19 17:12:55 instance loki[6749]: level=info ts=2024-12-19T17:12:55.509285602Z caller=roundtrip.go:359 org_id=fake traceID=37bb5fbc48ccbac2 msg="executing query" type=range query="{job=\"loki.source.journal.read\"}" start=2024-12-19T17:07:55.508305726Z end=2024-12-19T17:12:55.508305726Z start_delta=5m0.000978073s end_delta=978.203µs length=5m0s step=1000 query_hash=1494052604
Dec 19 17:12:55 instance loki[6749]: level=info ts=2024-12-19T17:12:55.510157736Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=false table=index_20076 wait_for_lock=842ns
Dec 19 17:12:55 instance loki[6749]: level=info ts=2024-12-19T17:12:55.510177853Z caller=table_manager.go:204 index-store=tsdb-2024-05-30 msg="downloading all files for table" table=index_20076
Dec 19 17:12:55 instance loki[6749]: ts=2024-12-19T17:12:55.510504212Z caller=spanlogger.go:111 table-name=index_20076 user=fake caller=log.go:168 level=info msg="init index set" duration=102.581µs success=true
Dec 19 17:12:55 instance loki[6749]: ts=2024-12-19T17:12:55.510509852Z caller=spanlogger.go:111 table-name=index_20076 user-id=fake user=fake caller=log.go:168 level=info msg="init index set" duration=122.718µs success=true
Dec 19 17:12:55 instance loki[6749]: ts=2024-12-19T17:12:55.510528908Z caller=spanlogger.go:111 table-name=index_20076 user-id=fake user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=122.718µs
Dec 19 17:12:55 instance loki[6749]: ts=2024-12-19T17:12:55.510536833Z caller=spanlogger.go:111 table-name=index_20076 user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=102.581µs
Dec 19 17:12:55 instance loki[6749]: level=info ts=2024-12-19T17:12:55.510797617Z caller=metrics.go:409 org_id=fake traceID=37bb5fbc48ccbac2 latency=fast query_type=stats start=2024-12-19T17:07:25Z end=2024-12-19T17:12:55Z start_delta=5m30.510794923s end_delta=510.795163ms length=5m30s duration=700.024µs status=200 query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 total_entries=1
Dec 19 17:12:55 instance loki[6749]: level=info ts=2024-12-19T17:12:55.512316449Z caller=engine.go:263 component=querier org_id=fake traceID=37bb5fbc48ccbac2 msg="executing query" query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 type=range length=5m0s step=1s
Dec 19 17:12:55 instance loki[6749]: level=info ts=2024-12-19T17:12:55.514616504Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20076 wait_for_lock=1.132µs
Dec 19 17:12:55 instance loki[6749]: level=info ts=2024-12-19T17:12:55.514930218Z caller=metrics.go:237 component=querier org_id=fake traceID=37bb5fbc48ccbac2 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.006610275s end_delta=6.610445ms step=1s duration=2.557534ms status=200 limit=2 returned_lines=2 throughput=63MB total_bytes=161kB total_bytes_structured_metadata=12kB lines_per_second=569298 total_lines=1456 post_filter_lines=1456 total_entries=2 store_chunks_download_time=0s queue_time=40.034µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=102.401µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=18 ingester_requests=1 ingester_chunk_head_bytes=161kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1456 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Dec 19 17:12:55 instance loki[6749]: level=info ts=2024-12-19T17:12:55.516060384Z caller=metrics.go:237 component=frontend org_id=fake traceID=37bb5fbc48ccbac2 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.007746582s end_delta=7.746713ms step=1s duration=6.622257ms status=200 limit=2 returned_lines=0 throughput=24MB total_bytes=161kB total_bytes_structured_metadata=12kB lines_per_second=219864 total_lines=1456 post_filter_lines=1456 total_entries=2 store_chunks_download_time=0s queue_time=40µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=102.401µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=18 ingester_requests=1 ingester_chunk_head_bytes=161kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1456 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Dec 19 17:12:56 instance loki[6749]: level=info ts=2024-12-19T17:12:56.534872769Z caller=roundtrip.go:359 org_id=fake traceID=6110702476f4739f msg="executing query" type=range query="{job=~\"loki.*|systemd-journal|alloy.*\"}" start=2024-12-19T17:07:56Z end=2024-12-19T17:12:56.533919861Z start_delta=5m0.534871086s end_delta=951.356µs length=5m0.533919861s step=1000 query_hash=678938088
Dec 19 17:12:56 instance loki[6749]: level=info ts=2024-12-19T17:12:56.53563018Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20076 wait_for_lock=1.333µs
Dec 19 17:12:56 instance loki[6749]: level=info ts=2024-12-19T17:12:56.535962419Z caller=metrics.go:409 org_id=fake traceID=6110702476f4739f latency=fast query_type=stats start=2024-12-19T17:07:26Z end=2024-12-19T17:12:56Z start_delta=5m30.535960666s end_delta=535.960876ms length=5m30s duration=511.974µs status=200 query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 total_entries=1
Dec 19 17:12:56 instance loki[6749]: level=info ts=2024-12-19T17:12:56.536694419Z caller=engine.go:263 component=querier org_id=fake traceID=6110702476f4739f msg="executing query" query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 type=range length=5m0.533919861s step=1s
Dec 19 17:12:56 instance loki[6749]: level=info ts=2024-12-19T17:12:56.538705416Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20076 wait_for_lock=581ns
Dec 19 17:12:56 instance loki[6749]: level=info ts=2024-12-19T17:12:56.538987705Z caller=metrics.go:237 component=querier org_id=fake traceID=6110702476f4739f latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m0.533919861s start_delta=5m0.538973949s end_delta=5.054229ms step=1s duration=2.23091ms status=200 limit=10 returned_lines=10 throughput=76MB total_bytes=169kB total_bytes_structured_metadata=12kB lines_per_second=663406 total_lines=1480 post_filter_lines=1480 total_entries=10 store_chunks_download_time=0s queue_time=27.452µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=108.556µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=18 ingester_requests=1 ingester_chunk_head_bytes=169kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1480 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Dec 19 17:12:56 instance loki[6749]: level=info ts=2024-12-19T17:12:56.539550774Z caller=metrics.go:237 component=frontend org_id=fake traceID=6110702476f4739f latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m0.533919861s start_delta=5m0.539540104s end_delta=5.620363ms step=1s duration=4.510733ms status=200 limit=10 returned_lines=0 throughput=38MB total_bytes=169kB total_bytes_structured_metadata=12kB lines_per_second=328106 total_lines=1480 post_filter_lines=1480 total_entries=10 store_chunks_download_time=0s queue_time=27µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=108.556µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=18 ingester_requests=1 ingester_chunk_head_bytes=169kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1480 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
```
</details>

<details>
<summary><b>ALLOY Logs</b></summary>

```
Dec 19 17:12:12 instance systemd[1]: Started alloy.service - Vendor-agnostic OpenTelemetry Collector distribution with programmable pipelines.
Dec 19 17:12:12 instance alloy[6847]: ts=2024-12-19T17:12:12.656460433Z level=info "boringcrypto enabled"=false
Dec 19 17:12:12 instance alloy[6847]: ts=2024-12-19T17:12:12.654978232Z level=info source=/go/pkg/mod/github.com/!kim!machine!gun/automemlimit@v0.6.0/memlimit/memlimit.go:170 msg="memory is not limited, skipping: %v" package=github.com/KimMachineGun/automemlimit/memlimit !BADKEY="memory is not limited"
Dec 19 17:12:12 instance alloy[6847]: ts=2024-12-19T17:12:12.656512099Z level=info msg="no peer discovery configured: both join and discover peers are empty" service=cluster
Dec 19 17:12:12 instance alloy[6847]: ts=2024-12-19T17:12:12.656518641Z level=info msg="starting complete graph evaluation" controller_path=/ controller_id="" trace_id=06b56fdaa6021100ea9adab717f98db6
Dec 19 17:12:12 instance alloy[6847]: ts=2024-12-19T17:12:12.656527237Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=06b56fdaa6021100ea9adab717f98db6 node_id=otel duration=2.134µs
Dec 19 17:12:12 instance alloy[6847]: ts=2024-12-19T17:12:12.656533389Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=06b56fdaa6021100ea9adab717f98db6 node_id=loki.write.localhost duration=593.245µs
Dec 19 17:12:12 instance alloy[6847]: ts=2024-12-19T17:12:12.656539029Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=06b56fdaa6021100ea9adab717f98db6 node_id=tracing duration=4.699µs
Dec 19 17:12:12 instance alloy[6847]: ts=2024-12-19T17:12:12.656546393Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=06b56fdaa6021100ea9adab717f98db6 node_id=logging duration=99.646µs
Dec 19 17:12:12 instance alloy[6847]: ts=2024-12-19T17:12:12.656578122Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=06b56fdaa6021100ea9adab717f98db6 node_id=remotecfg duration=23.955µs
Dec 19 17:12:12 instance alloy[6847]: ts=2024-12-19T17:12:12.656590796Z level=info msg="applying non-TLS config to HTTP server" service=http
Dec 19 17:12:12 instance alloy[6847]: ts=2024-12-19T17:12:12.656599732Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=06b56fdaa6021100ea9adab717f98db6 node_id=http duration=12.893µs
Dec 19 17:12:12 instance alloy[6847]: ts=2024-12-19T17:12:12.65660942Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=06b56fdaa6021100ea9adab717f98db6 node_id=cluster duration=2.043µs
Dec 19 17:12:12 instance alloy[6847]: ts=2024-12-19T17:12:12.65661969Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=06b56fdaa6021100ea9adab717f98db6 node_id=labelstore duration=3.116µs
Dec 19 17:12:12 instance alloy[6847]: ts=2024-12-19T17:12:12.656773967Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=06b56fdaa6021100ea9adab717f98db6 node_id=loki.relabel.journal duration=146.142µs
Dec 19 17:12:12 instance alloy[6847]: ts=2024-12-19T17:12:12.658680919Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=06b56fdaa6021100ea9adab717f98db6 node_id=loki.source.journal.read duration=1.891483ms
Dec 19 17:12:12 instance alloy[6847]: ts=2024-12-19T17:12:12.658723949Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=06b56fdaa6021100ea9adab717f98db6 node_id=livedebugging duration=14.287µs
Dec 19 17:12:12 instance alloy[6847]: ts=2024-12-19T17:12:12.658746521Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=06b56fdaa6021100ea9adab717f98db6 node_id=ui duration=6.031µs
Dec 19 17:12:12 instance alloy[6847]: ts=2024-12-19T17:12:12.658760036Z level=info msg="finished complete graph evaluation" controller_path=/ controller_id="" trace_id=06b56fdaa6021100ea9adab717f98db6 duration=3.006921ms
Dec 19 17:12:12 instance alloy[6847]: ts=2024-12-19T17:12:12.658915864Z level=info msg="scheduling loaded components and services"
Dec 19 17:12:12 instance alloy[6847]: ts=2024-12-19T17:12:12.659331799Z level=info msg="starting cluster node" service=cluster peers_count=0 peers="" advertise_addr=127.0.0.1:12345
Dec 19 17:12:12 instance alloy[6847]: ts=2024-12-19T17:12:12.659589559Z level=info msg="peers changed" service=cluster peers_count=1 peers=instance
Dec 19 17:12:12 instance alloy[6847]: ts=2024-12-19T17:12:12.660593839Z level=info msg="now listening for http traffic" service=http addr=0.0.0.0:12345
```
</details>


## Process Information

<details>
<summary><b>INFLUXD Processes</b></summary>

```
COMMAND  PID     USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
influxd 6563 influxdb  cwd       DIR               0,48      4096 5461113 /
influxd 6563 influxdb  rtd       DIR               0,48      4096 5461113 /
influxd 6563 influxdb  txt       REG               0,48 121321064 5462050 /usr/bin/influxd
influxd 6563 influxdb  mem       REG               8,17           5462148 /var/lib/influxdb/engine/data/922d9539d4cf5e8a/_series/07/0000 (path dev=0,48)
influxd 6563 influxdb  mem       REG               8,17           5462146 /var/lib/influxdb/engine/data/922d9539d4cf5e8a/_series/06/0000 (path dev=0,48)
influxd 6563 influxdb  mem       REG               8,17           5462144 /var/lib/influxdb/engine/data/922d9539d4cf5e8a/_series/05/0000 (path dev=0,48)
influxd 6563 influxdb  mem       REG               8,17           5462142 /var/lib/influxdb/engine/data/922d9539d4cf5e8a/_series/04/0000 (path dev=0,48)
influxd 6563 influxdb  mem       REG               8,17           5462140 /var/lib/influxdb/engine/data/922d9539d4cf5e8a/_series/03/0000 (path dev=0,48)
influxd 6563 influxdb  mem       REG               8,17           5462138 /var/lib/influxdb/engine/data/922d9539d4cf5e8a/_series/02/0000 (path dev=0,48)
influxd 6563 influxdb  mem       REG               8,17           5462134 /var/lib/influxdb/engine/data/922d9539d4cf5e8a/_series/01/0000 (path dev=0,48)
influxd 6563 influxdb  mem       REG               8,17           5462128 /var/lib/influxdb/engine/data/922d9539d4cf5e8a/_series/00/0000 (path dev=0,48)
influxd 6563 influxdb  mem       REG               8,17           5461187 /var/lib/influxdb/influxd.bolt (path dev=0,48)
influxd 6563 influxdb  mem       REG               8,17           5462050 /usr/bin/influxd (path dev=0,48)
influxd 6563 influxdb    0r      CHR                1,3       0t0      47 /dev/null
influxd 6563 influxdb    1u     unix 0xffff99b54c1bd0c0       0t0   73036 type=STREAM (CONNECTED)
influxd 6563 influxdb    2u     unix 0xffff99b54c1bd0c0       0t0   73036 type=STREAM (CONNECTED)
influxd 6563 influxdb    3uW     REG               0,48    131072 5461187 /var/lib/influxdb/influxd.bolt
influxd 6563 influxdb    4u  a_inode               0,15         0    2084 [eventpoll:5,8,9]
influxd 6563 influxdb    5r     FIFO               0,14       0t0   71671 pipe
influxd 6563 influxdb    6w     FIFO               0,14       0t0   71671 pipe
influxd 6563 influxdb    7u      REG               0,48    122880 5461195 /var/lib/influxdb/influxd.sqlite
influxd 6563 influxdb    8u     IPv6              73046       0t0     TCP *:8086 (LISTEN)
influxd 6563 influxdb    9u     IPv6              72521       0t0     TCP localhost:8086->localhost:58036 (ESTABLISHED)
influxd 6563 influxdb   10w      REG               0,48   4194304 5462128 /var/lib/influxdb/engine/data/922d9539d4cf5e8a/_series/00/0000
influxd 6563 influxdb   11w      REG               0,48   4194304 5462134 /var/lib/influxdb/engine/data/922d9539d4cf5e8a/_series/01/0000
influxd 6563 influxdb   12w      REG               0,48   4194304 5462138 /var/lib/influxdb/engine/data/922d9539d4cf5e8a/_series/02/0000
influxd 6563 influxdb   13w      REG               0,48   4194304 5462140 /var/lib/influxdb/engine/data/922d9539d4cf5e8a/_series/03/0000
influxd 6563 influxdb   14w      REG               0,48   4194304 5462142 /var/lib/influxdb/engine/data/922d9539d4cf5e8a/_series/04/0000
influxd 6563 influxdb   15w      REG               0,48   4194304 5462144 /var/lib/influxdb/engine/data/922d9539d4cf5e8a/_series/05/0000
influxd 6563 influxdb   16w      REG               0,48   4194304 5462146 /var/lib/influxdb/engine/data/922d9539d4cf5e8a/_series/06/0000
influxd 6563 influxdb   17w      REG               0,48   4194304 5462148 /var/lib/influxdb/engine/data/922d9539d4cf5e8a/_series/07/0000
influxd 6563 influxdb   18w      REG               0,48        72 5462153 /var/lib/influxdb/engine/data/922d9539d4cf5e8a/autogen/1/index/3/L0-00000001.tsl
influxd 6563 influxdb   19w      REG               0,48        63 5462156 /var/lib/influxdb/engine/data/922d9539d4cf5e8a/autogen/1/index/1/L0-00000001.tsl
influxd 6563 influxdb   20w      REG               0,48        99 5462158 /var/lib/influxdb/engine/data/922d9539d4cf5e8a/autogen/1/index/0/L0-00000001.tsl
influxd 6563 influxdb   21w      REG               0,48        99 5462157 /var/lib/influxdb/engine/data/922d9539d4cf5e8a/autogen/1/index/2/L0-00000001.tsl
influxd 6563 influxdb   22w      REG               0,48        63 5462166 /var/lib/influxdb/engine/data/922d9539d4cf5e8a/autogen/1/index/5/L0-00000001.tsl
influxd 6563 influxdb   23w      REG               0,48        72 5462169 /var/lib/influxdb/engine/data/922d9539d4cf5e8a/autogen/1/index/6/L0-00000001.tsl
influxd 6563 influxdb   24w      REG               0,48        99 5462167 /var/lib/influxdb/engine/data/922d9539d4cf5e8a/autogen/1/index/4/L0-00000001.tsl
influxd 6563 influxdb   25u      REG               0,48     75233 5462176 /var/lib/influxdb/engine/wal/922d9539d4cf5e8a/autogen/1/_00001.wal
influxd 6563 influxdb   28w      REG               0,48        63 5462173 /var/lib/influxdb/engine/data/922d9539d4cf5e8a/autogen/1/index/7/L0-00000001.tsl
```
</details>

<details>
<summary><b>TELEGRAF Processes</b></summary>

```
COMMAND   PID     USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
telegraf 6658 telegraf  cwd       DIR               0,48      4096 5461113 /
telegraf 6658 telegraf  rtd       DIR               0,48      4096 5461113 /
telegraf 6658 telegraf  txt       REG               0,48 268763288 5461998 /usr/bin/telegraf
telegraf 6658 telegraf  mem       REG               8,17           5461998 /usr/bin/telegraf (path dev=0,48)
telegraf 6658 telegraf    0r      CHR                1,3       0t0      47 /dev/null
telegraf 6658 telegraf    1u     unix 0xffff99b547676600       0t0   73186 type=STREAM (CONNECTED)
telegraf 6658 telegraf    2u     unix 0xffff99b547676600       0t0   73186 type=STREAM (CONNECTED)
telegraf 6658 telegraf    3u     unix 0xffff99b5f745bfc0       0t0   72345 type=DGRAM (CONNECTED)
telegraf 6658 telegraf    4u  a_inode               0,15         0    2084 [eventpoll:3,5,17]
telegraf 6658 telegraf    5u  a_inode               0,15         0    2084 [eventfd:15]
telegraf 6658 telegraf    6u  a_inode               0,15         0    2084 [pidfd:1]
telegraf 6658 telegraf    7u  a_inode               0,15         0    2084 [pidfd:28]
telegraf 6658 telegraf    8u  a_inode               0,15         0    2084 [pidfd]
telegraf 6658 telegraf    9u  a_inode               0,15         0    2084 [pidfd:6563]
telegraf 6658 telegraf   10u  a_inode               0,15         0    2084 [pidfd]
telegraf 6658 telegraf   11u  a_inode               0,15         0    2084 [pidfd]
telegraf 6658 telegraf   12u  a_inode               0,15         0    2084 [pidfd]
telegraf 6658 telegraf   13u  a_inode               0,15         0    2084 [pidfd]
telegraf 6658 telegraf   14u  a_inode               0,15         0    2084 [pidfd]
telegraf 6658 telegraf   15u  a_inode               0,15         0    2084 [pidfd]
telegraf 6658 telegraf   16u  a_inode               0,15         0    2084 [pidfd:6658]
telegraf 6658 telegraf   17u     IPv4              74442       0t0     TCP localhost:58036->localhost:8086 (ESTABLISHED)
```
</details>

<details>
<summary><b>LOKI Processes</b></summary>

```
COMMAND  PID USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
loki    6749 loki  cwd       DIR               0,48      4096 5461113 /
loki    6749 loki  rtd       DIR               0,48      4096 5461113 /
loki    6749 loki  txt       REG               0,48 102408344 5462099 /usr/bin/loki
loki    6749 loki  mem       REG               8,17           5462099 /usr/bin/loki (path dev=0,48)
loki    6749 loki    0r      CHR                1,3       0t0      47 /dev/null
loki    6749 loki    1u     unix 0xffff99b5ecff5940       0t0   74456 type=STREAM (CONNECTED)
loki    6749 loki    2u     unix 0xffff99b5ecff5940       0t0   74456 type=STREAM (CONNECTED)
loki    6749 loki    3u     unix 0xffff99b544f21100       0t0   74460 @6ce8b type=DGRAM (UNCONNECTED)
loki    6749 loki    4u  a_inode               0,15         0    2084 [eventpoll:3,5,6,7,8,9,12,13,14,15,16,17,18,19,20,21,22,25,26,27,28]
loki    6749 loki    5u  a_inode               0,15         0    2084 [eventfd:14]
loki    6749 loki    6u     IPv4              75185       0t0     UDP localhost:56441->localhost:6831 
loki    6749 loki    7u     unix 0xffff99b564cf4400       0t0   74462 type=DGRAM (CONNECTED)
loki    6749 loki    8u     IPv6              75192       0t0     TCP *:3100 (LISTEN)
loki    6749 loki    9u     IPv6              75193       0t0     TCP *:9095 (LISTEN)
loki    6749 loki   10w      REG               0,48         0 5462109 /tmp/loki/tsdb-shipper-active/wal/filesystem_2024-05-30/1734628331/00000000
loki    6749 loki   11w      REG               0,48    211038 5462177 /tmp/loki/wal/00000001
loki    6749 loki   12u     IPv4              74745       0t0     TCP localhost:52454->localhost:9095 (ESTABLISHED)
loki    6749 loki   13u     IPv6              75372       0t0     TCP localhost:9095->localhost:52454 (ESTABLISHED)
loki    6749 loki   14u     IPv4              75374       0t0     TCP localhost:52458->localhost:9095 (ESTABLISHED)
loki    6749 loki   15u     IPv6              75375       0t0     TCP localhost:9095->localhost:52458 (ESTABLISHED)
loki    6749 loki   16u     IPv6              75562       0t0     TCP localhost:3100->localhost:56958 (ESTABLISHED)
loki    6749 loki   17u     IPv4              76902       0t0     TCP localhost:52462->localhost:9095 (ESTABLISHED)
loki    6749 loki   18u     IPv6              75923       0t0     TCP localhost:9095->localhost:52462 (ESTABLISHED)
loki    6749 loki   19u     IPv4              77132       0t0     TCP localhost:52470->localhost:9095 (ESTABLISHED)
loki    6749 loki   20u     IPv6              75668       0t0     TCP localhost:9095->localhost:52470 (ESTABLISHED)
loki    6749 loki   21u     IPv4              76358       0t0     TCP localhost:54196->localhost:9095 (ESTABLISHED)
loki    6749 loki   22u     IPv6              78747       0t0     TCP localhost:9095->localhost:54196 (ESTABLISHED)
loki    6749 loki   23u  a_inode               0,15         0    2084 [pidfd:6749]
loki    6749 loki   25u     IPv4              96941       0t0     TCP instance:49586->instance:9095 (ESTABLISHED)
loki    6749 loki   26u     IPv6              96942       0t0     TCP instance:9095->instance:49586 (ESTABLISHED)
loki    6749 loki   27u     IPv4              98792       0t0     TCP localhost:35326->localhost:9095 (ESTABLISHED)
loki    6749 loki   28u     IPv6              96201       0t0     TCP localhost:9095->localhost:35326 (ESTABLISHED)
```
</details>

<details>
<summary><b>ALLOY Processes</b></summary>

```
COMMAND  PID  USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
alloy   6847 alloy  cwd       DIR               0,48      4096 5461864 /var/lib/alloy
alloy   6847 alloy  rtd       DIR               0,48      4096 5461113 /
alloy   6847 alloy  txt       REG               0,48 303806752 5462123 /usr/bin/alloy
alloy   6847 alloy  mem       REG               8,17           5462123 /usr/bin/alloy (path dev=0,48)
alloy   6847 alloy  mem       REG               8,17           5461127 /var/log/journal/210fde3b3daa48d7a07704c9e990c5d5/system.journal (path dev=0,48)
alloy   6847 alloy  mem       REG               8,17           4487081 /usr/lib/x86_64-linux-gnu/libgpg-error.so.0.33.1 (path dev=0,48)
alloy   6847 alloy  mem       REG               8,17           4487087 /usr/lib/x86_64-linux-gnu/liblz4.so.1.9.4 (path dev=0,48)
alloy   6847 alloy  mem       REG               8,17           4487152 /usr/lib/x86_64-linux-gnu/libzstd.so.1.5.4 (path dev=0,48)
alloy   6847 alloy  mem       REG               8,17           4487089 /usr/lib/x86_64-linux-gnu/liblzma.so.5.4.1 (path dev=0,48)
alloy   6847 alloy  mem       REG               8,17           4487075 /usr/lib/x86_64-linux-gnu/libgcrypt.so.20.4.1 (path dev=0,48)
alloy   6847 alloy  mem       REG               8,17           4487056 /usr/lib/x86_64-linux-gnu/libcap.so.2.66 (path dev=0,48)
alloy   6847 alloy  mem       REG               8,17           4487132 /usr/lib/x86_64-linux-gnu/libsystemd.so.0.35.0 (path dev=0,48)
alloy   6847 alloy  mem       REG               8,17           4487051 /usr/lib/x86_64-linux-gnu/libc.so.6 (path dev=0,48)
alloy   6847 alloy  mem       REG               8,17           4487064 /usr/lib/x86_64-linux-gnu/libdl.so.2 (path dev=0,48)
alloy   6847 alloy  mem       REG               8,17           4487117 /usr/lib/x86_64-linux-gnu/libpthread.so.0 (path dev=0,48)
alloy   6847 alloy  mem       REG               8,17           4487033 /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2 (path dev=0,48)
alloy   6847 alloy    0r      CHR                1,3       0t0      47 /dev/null
alloy   6847 alloy    1u     unix 0xffff99b544a56a40       0t0   72685 type=STREAM (CONNECTED)
alloy   6847 alloy    2u     unix 0xffff99b544a56a40       0t0   72685 type=STREAM (CONNECTED)
alloy   6847 alloy    3u     IPv6              73700       0t0     TCP *:12345 (LISTEN)
alloy   6847 alloy    4u  a_inode               0,15         0    2084 [eventpoll:3,5,9]
alloy   6847 alloy    5r     FIFO               0,14       0t0   74733 pipe
alloy   6847 alloy    6w     FIFO               0,14       0t0   74733 pipe
alloy   6847 alloy    7r  a_inode               0,15         0    2084 inotify
alloy   6847 alloy    8r      REG               0,48   8388608 5461127 /var/log/journal/210fde3b3daa48d7a07704c9e990c5d5/system.journal
alloy   6847 alloy    9u     IPv4              75922       0t0     TCP localhost:56958->localhost:3100 (ESTABLISHED)
```
</details>

