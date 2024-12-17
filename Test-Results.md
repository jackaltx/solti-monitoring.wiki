# Test Results: 2024-12-17T21:23:55Z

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
Dec 17 21:21:52 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 21:21:54 instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 17 21:21:54 instance influxd-systemd-start.sh[2402]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 17 21:21:54 instance influxd-systemd-start.sh[2401]: ts=2024-12-17T21:21:54.624113Z lvl=info msg="Welcome to InfluxDB" log_id=0tXcpRl0000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Dec 17 21:21:54 instance influxd-systemd-start.sh[2401]: ts=2024-12-17T21:21:54.627400Z lvl=info msg="Resources opened" log_id=0tXcpRl0000 service=bolt path=/var/lib/influxdb/influxd.bolt
Dec 17 21:21:54 instance influxd-systemd-start.sh[2401]: ts=2024-12-17T21:21:54.627475Z lvl=info msg="Resources opened" log_id=0tXcpRl0000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Dec 17 21:21:54 instance influxd-systemd-start.sh[2401]: ts=2024-12-17T21:21:54.627782Z lvl=info msg="Bringing up metadata migrations" log_id=0tXcpRl0000 service="KV migrations" migration_count=20
Dec 17 21:21:54 instance influxd-systemd-start.sh[2416]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 17 21:21:54 instance influxd-systemd-start.sh[2401]: ts=2024-12-17T21:21:54.662799Z lvl=info msg="Bringing up metadata migrations" log_id=0tXcpRl0000 service="SQL migrations" migration_count=8
Dec 17 21:21:54 instance influxd-systemd-start.sh[2401]: ts=2024-12-17T21:21:54.689124Z lvl=info msg="Using data dir" log_id=0tXcpRl0000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Dec 17 21:21:54 instance influxd-systemd-start.sh[2401]: ts=2024-12-17T21:21:54.689268Z lvl=info msg="Compaction settings" log_id=0tXcpRl0000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Dec 17 21:21:54 instance influxd-systemd-start.sh[2401]: ts=2024-12-17T21:21:54.689298Z lvl=info msg="Open store (start)" log_id=0tXcpRl0000 service=storage-engine service=store op_name=tsdb_open op_event=start
Dec 17 21:21:54 instance influxd-systemd-start.sh[2401]: ts=2024-12-17T21:21:54.689384Z lvl=info msg="Open store (end)" log_id=0tXcpRl0000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.088ms
Dec 17 21:21:54 instance influxd-systemd-start.sh[2401]: ts=2024-12-17T21:21:54.689430Z lvl=info msg="Starting retention policy enforcement service" log_id=0tXcpRl0000 service=retention check_interval=30m
Dec 17 21:21:54 instance influxd-systemd-start.sh[2401]: ts=2024-12-17T21:21:54.689459Z lvl=info msg="Starting precreation service" log_id=0tXcpRl0000 service=shard-precreation check_interval=10m advance_period=30m
Dec 17 21:21:54 instance influxd-systemd-start.sh[2401]: ts=2024-12-17T21:21:54.690306Z lvl=info msg="Starting query controller" log_id=0tXcpRl0000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Dec 17 21:21:54 instance influxd-systemd-start.sh[2401]: ts=2024-12-17T21:21:54.692193Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0tXcpRl0000 max_select_point=0 max_select_series=0 max_select_buckets=0
Dec 17 21:21:54 instance influxd-systemd-start.sh[2401]: ts=2024-12-17T21:21:54.697459Z lvl=info msg=Listening log_id=0tXcpRl0000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Dec 17 21:21:54 instance influxd-systemd-start.sh[2427]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 17 21:21:54 instance influxd-systemd-start.sh[2400]: InfluxDB started
Dec 17 21:21:54 instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 17 21:22:17 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 21:22:18 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 21:22:34 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 21:22:34 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 21:22:34 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 21:22:35 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 21:22:47 instance systemd[1]: Stopping influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 17 21:22:47 instance systemd[1]: influxdb.service: Deactivated successfully.
Dec 17 21:22:47 instance systemd[1]: Stopped influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 17 21:22:47 instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 17 21:22:47 instance influxd-systemd-start.sh[6566]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 17 21:22:47 instance influxd-systemd-start.sh[6565]: ts=2024-12-17T21:22:47.415287Z lvl=info msg="Welcome to InfluxDB" log_id=0tXcseyl000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Dec 17 21:22:47 instance influxd-systemd-start.sh[6565]: ts=2024-12-17T21:22:47.415997Z lvl=info msg="Resources opened" log_id=0tXcseyl000 service=bolt path=/var/lib/influxdb/influxd.bolt
Dec 17 21:22:47 instance influxd-systemd-start.sh[6565]: ts=2024-12-17T21:22:47.416072Z lvl=info msg="Resources opened" log_id=0tXcseyl000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Dec 17 21:22:47 instance influxd-systemd-start.sh[6565]: ts=2024-12-17T21:22:47.418095Z lvl=info msg="Checking InfluxDB metadata for prior version." log_id=0tXcseyl000 bolt_path=/var/lib/influxdb/influxd.bolt
Dec 17 21:22:47 instance influxd-systemd-start.sh[6565]: ts=2024-12-17T21:22:47.418219Z lvl=info msg="Using data dir" log_id=0tXcseyl000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Dec 17 21:22:47 instance influxd-systemd-start.sh[6565]: ts=2024-12-17T21:22:47.418243Z lvl=info msg="Compaction settings" log_id=0tXcseyl000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Dec 17 21:22:47 instance influxd-systemd-start.sh[6565]: ts=2024-12-17T21:22:47.418254Z lvl=info msg="Open store (start)" log_id=0tXcseyl000 service=storage-engine service=store op_name=tsdb_open op_event=start
Dec 17 21:22:47 instance influxd-systemd-start.sh[6565]: ts=2024-12-17T21:22:47.418328Z lvl=info msg="Open store (end)" log_id=0tXcseyl000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.074ms
Dec 17 21:22:47 instance influxd-systemd-start.sh[6565]: ts=2024-12-17T21:22:47.418357Z lvl=info msg="Starting retention policy enforcement service" log_id=0tXcseyl000 service=retention check_interval=30m
Dec 17 21:22:47 instance influxd-systemd-start.sh[6565]: ts=2024-12-17T21:22:47.418367Z lvl=info msg="Starting precreation service" log_id=0tXcseyl000 service=shard-precreation check_interval=10m advance_period=30m
Dec 17 21:22:47 instance influxd-systemd-start.sh[6565]: ts=2024-12-17T21:22:47.418959Z lvl=info msg="Starting query controller" log_id=0tXcseyl000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Dec 17 21:22:47 instance influxd-systemd-start.sh[6565]: ts=2024-12-17T21:22:47.419931Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0tXcseyl000 max_select_point=0 max_select_series=0 max_select_buckets=0
Dec 17 21:22:47 instance influxd-systemd-start.sh[6565]: ts=2024-12-17T21:22:47.423142Z lvl=info msg=Listening log_id=0tXcseyl000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Dec 17 21:22:47 instance influxd-systemd-start.sh[6580]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 17 21:22:47 instance influxd-systemd-start.sh[6591]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 17 21:22:47 instance influxd-systemd-start.sh[6564]: InfluxDB started
Dec 17 21:22:47 instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 17 21:22:48 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 21:22:58 instance influxd-systemd-start.sh[6565]: ts=2024-12-17T21:22:58.162532Z lvl=info msg="index opened with 8 partitions" log_id=0tXcseyl000 service=storage-engine index=tsi
Dec 17 21:22:58 instance influxd-systemd-start.sh[6565]: ts=2024-12-17T21:22:58.162779Z lvl=info msg="loading changes (start)" log_id=0tXcseyl000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/060d82592dc52f4c/autogen/1/fields.idxl op_event=start
Dec 17 21:22:58 instance influxd-systemd-start.sh[6565]: ts=2024-12-17T21:22:58.162825Z lvl=info msg="loading changes (end)" log_id=0tXcseyl000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/060d82592dc52f4c/autogen/1/fields.idxl op_event=end op_elapsed=0.048ms
Dec 17 21:22:58 instance influxd-systemd-start.sh[6565]: ts=2024-12-17T21:22:58.164255Z lvl=info msg="Reindexing TSM data" log_id=0tXcseyl000 service=storage-engine engine=tsm1 db_shard_id=1
Dec 17 21:22:58 instance influxd-systemd-start.sh[6565]: ts=2024-12-17T21:22:58.164290Z lvl=info msg="Reindexing WAL data" log_id=0tXcseyl000 service=storage-engine engine=tsm1 db_shard_id=1
Dec 17 21:22:58 instance influxd-systemd-start.sh[6565]: ts=2024-12-17T21:22:58.172176Z lvl=info msg="saving field index changes (start)" log_id=0tXcseyl000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Dec 17 21:22:58 instance influxd-systemd-start.sh[6565]: ts=2024-12-17T21:22:58.173070Z lvl=info msg="saving field index changes (end)" log_id=0tXcseyl000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.892ms
Dec 17 21:23:08 instance influxd-systemd-start.sh[6565]: ts=2024-12-17T21:23:08.153013Z lvl=info msg="saving field index changes (start)" log_id=0tXcseyl000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Dec 17 21:23:08 instance influxd-systemd-start.sh[6565]: ts=2024-12-17T21:23:08.153946Z lvl=info msg="saving field index changes (end)" log_id=0tXcseyl000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.943ms
Dec 17 21:23:17 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 21:23:18 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 21:23:18 instance influxd-systemd-start.sh[6565]: ts=2024-12-17T21:23:18.151615Z lvl=info msg="saving field index changes (start)" log_id=0tXcseyl000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Dec 17 21:23:18 instance influxd-systemd-start.sh[6565]: ts=2024-12-17T21:23:18.154263Z lvl=info msg="saving field index changes (end)" log_id=0tXcseyl000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=2.660ms
Dec 17 21:23:28 instance influxd-systemd-start.sh[6565]: ts=2024-12-17T21:23:28.151916Z lvl=info msg="saving field index changes (start)" log_id=0tXcseyl000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Dec 17 21:23:28 instance influxd-systemd-start.sh[6565]: ts=2024-12-17T21:23:28.152544Z lvl=info msg="saving field index changes (end)" log_id=0tXcseyl000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.631ms
```
</details>

<details>
<summary><b>TELEGRAF Logs</b></summary>

```
Dec 17 21:22:17 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 21:22:18 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 21:22:34 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 21:22:34 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 21:22:34 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 21:22:35 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 21:22:48 instance systemd[1]: Starting telegraf.service - Telegraf...
Dec 17 21:22:48 instance telegraf[6660]: 2024-12-17T21:22:48Z I! Loading config: /etc/telegraf/telegraf.conf
Dec 17 21:22:48 instance telegraf[6660]: 2024-12-17T21:22:48Z I! Loading config: /etc/telegraf/telegraf.d/inputs.conf
Dec 17 21:22:48 instance telegraf[6660]: 2024-12-17T21:22:48Z I! Loading config: /etc/telegraf/telegraf.d/output-localhost.conf
Dec 17 21:22:48 instance telegraf[6660]: 2024-12-17T21:22:48Z I! Starting Telegraf 1.33.0 brought to you by InfluxData the makers of InfluxDB
Dec 17 21:22:48 instance telegraf[6660]: 2024-12-17T21:22:48Z I! Available plugins: 236 inputs, 9 aggregators, 33 processors, 26 parsers, 63 outputs, 6 secret-stores
Dec 17 21:22:48 instance telegraf[6660]: 2024-12-17T21:22:48Z I! Loaded inputs: cpu (2x) disk (2x) diskio (2x) interrupts kernel (2x) linux_sysctl_fs mem (2x) net netstat nstat processes (2x) swap (2x) system (2x)
Dec 17 21:22:48 instance telegraf[6660]: 2024-12-17T21:22:48Z I! Loaded aggregators:
Dec 17 21:22:48 instance telegraf[6660]: 2024-12-17T21:22:48Z I! Loaded processors:
Dec 17 21:22:48 instance telegraf[6660]: 2024-12-17T21:22:48Z I! Loaded secretstores:
Dec 17 21:22:48 instance telegraf[6660]: 2024-12-17T21:22:48Z I! Loaded outputs: influxdb_v2
Dec 17 21:22:48 instance telegraf[6660]: 2024-12-17T21:22:48Z I! Tags enabled: host=instance
Dec 17 21:22:48 instance telegraf[6660]: 2024-12-17T21:22:48Z I! [agent] Config: Interval:10s, Quiet:false, Hostname:"instance", Flush Interval:10s
Dec 17 21:22:48 instance telegraf[6660]: 2024-12-17T21:22:48Z W! DeprecationWarning: Value "false" for option "ignore_protocol_stats" of plugin "inputs.net" deprecated since version 1.27.3 and will be removed in 1.36.0: use the 'inputs.nstat' plugin instead for protocol stats
Dec 17 21:22:48 instance systemd[1]: Started telegraf.service - Telegraf.
Dec 17 21:22:48 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 21:22:50 instance telegraf[6660]: 2024-12-17T21:22:50Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Dec 17 21:22:50 instance telegraf[6660]: 2024-12-17T21:22:50Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Dec 17 21:22:50 instance telegraf[6660]: 2024-12-17T21:22:50Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Dec 17 21:22:50 instance telegraf[6660]: 2024-12-17T21:22:50Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Dec 17 21:22:50 instance telegraf[6660]: 2024-12-17T21:22:50Z W! [inputs.diskio] Unable to gather disk name for "sdb14": error reading /dev/.udev/db/block:sdb14: stat /dev/.udev/db/block:sdb14: no such file or directory
Dec 17 21:22:50 instance telegraf[6660]: 2024-12-17T21:22:50Z W! [inputs.diskio] Unable to gather disk name for "sdb15": error reading /dev/.udev/db/block:sdb15: stat /dev/.udev/db/block:sdb15: no such file or directory
Dec 17 21:22:50 instance telegraf[6660]: 2024-12-17T21:22:50Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Dec 17 21:22:50 instance telegraf[6660]: 2024-12-17T21:22:50Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Dec 17 21:22:50 instance telegraf[6660]: 2024-12-17T21:22:50Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Dec 17 21:22:50 instance telegraf[6660]: 2024-12-17T21:22:50Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Dec 17 21:22:50 instance telegraf[6660]: 2024-12-17T21:22:50Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Dec 17 21:22:50 instance telegraf[6660]: 2024-12-17T21:22:50Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Dec 17 21:22:50 instance telegraf[6660]: 2024-12-17T21:22:50Z W! [inputs.diskio] Unable to gather disk name for "sdb15": error reading /dev/.udev/db/block:sdb15: stat /dev/.udev/db/block:sdb15: no such file or directory
Dec 17 21:22:50 instance telegraf[6660]: 2024-12-17T21:22:50Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Dec 17 21:22:50 instance telegraf[6660]: 2024-12-17T21:22:50Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Dec 17 21:22:50 instance telegraf[6660]: 2024-12-17T21:22:50Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Dec 17 21:22:50 instance telegraf[6660]: 2024-12-17T21:22:50Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Dec 17 21:22:50 instance telegraf[6660]: 2024-12-17T21:22:50Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Dec 17 21:22:50 instance telegraf[6660]: 2024-12-17T21:22:50Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Dec 17 21:22:50 instance telegraf[6660]: 2024-12-17T21:22:50Z W! [inputs.diskio] Unable to gather disk name for "sdb14": error reading /dev/.udev/db/block:sdb14: stat /dev/.udev/db/block:sdb14: no such file or directory
Dec 17 21:23:17 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 21:23:18 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
```
</details>

<details>
<summary><b>LOKI Logs</b></summary>

```
Dec 17 21:22:35 instance systemd[1]: Started loki.service - Loki service.
Dec 17 21:22:35 instance loki[5647]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 17 21:22:35 instance loki[5647]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 17 21:22:35 instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 17 21:22:35 instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 17 21:22:37 instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 1.
Dec 17 21:22:37 instance systemd[1]: Stopped loki.service - Loki service.
Dec 17 21:22:37 instance systemd[1]: Started loki.service - Loki service.
Dec 17 21:22:37 instance loki[5869]: level=error ts=2024-12-17T21:22:37.257157793Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Dec 17 21:22:48 instance systemd[1]: Stopping loki.service - Loki service...
Dec 17 21:22:48 instance loki[5869]: level=error ts=2024-12-17T21:22:48.836621549Z caller=compactor.go:534 msg="failed to run compaction" err="context canceled"
Dec 17 21:22:48 instance loki[5869]: level=error ts=2024-12-17T21:22:48.83683222Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9096
Dec 17 21:22:48 instance loki[5869]: level=error ts=2024-12-17T21:22:48.836833085Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9096
Dec 17 21:22:48 instance loki[5869]: level=error ts=2024-12-17T21:22:48.836861564Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9096
Dec 17 21:22:48 instance loki[5869]: level=error ts=2024-12-17T21:22:48.836876863Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9096
Dec 17 21:23:17 instance systemd[1]: loki.service: Deactivated successfully.
Dec 17 21:23:17 instance systemd[1]: Stopped loki.service - Loki service.
Dec 17 21:23:17 instance systemd[1]: Started loki.service - Loki service.
Dec 17 21:23:17 instance loki[6748]: level=error ts=2024-12-17T21:23:17.355606349Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
```
</details>

<details>
<summary><b>ALLOY Logs</b></summary>

```
Dec 17 21:23:18 instance systemd[1]: Started alloy.service - Vendor-agnostic OpenTelemetry Collector distribution with programmable pipelines.
Dec 17 21:23:18 instance alloy[6847]: ts=2024-12-17T21:23:18.221332057Z level=info "boringcrypto enabled"=false
Dec 17 21:23:18 instance alloy[6847]: ts=2024-12-17T21:23:18.217531525Z level=info source=/go/pkg/mod/github.com/!kim!machine!gun/automemlimit@v0.6.0/memlimit/memlimit.go:170 msg="memory is not limited, skipping: %v" package=github.com/KimMachineGun/automemlimit/memlimit !BADKEY="memory is not limited"
Dec 17 21:23:18 instance alloy[6847]: ts=2024-12-17T21:23:18.221582795Z level=info msg="no peer discovery configured: both join and discover peers are empty" service=cluster
Dec 17 21:23:18 instance alloy[6847]: ts=2024-12-17T21:23:18.221594096Z level=info msg="starting complete graph evaluation" controller_path=/ controller_id="" trace_id=2ca32a78ce1098ec02b936921f05fff2
Dec 17 21:23:18 instance alloy[6847]: ts=2024-12-17T21:23:18.22160673Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=2ca32a78ce1098ec02b936921f05fff2 node_id=loki.relabel.journal duration=279.103µs
Dec 17 21:23:18 instance alloy[6847]: ts=2024-12-17T21:23:18.221616218Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=2ca32a78ce1098ec02b936921f05fff2 node_id=otel duration=2.926µs
Dec 17 21:23:18 instance alloy[6847]: ts=2024-12-17T21:23:18.221624984Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=2ca32a78ce1098ec02b936921f05fff2 node_id=livedebugging duration=5.941µs
Dec 17 21:23:18 instance alloy[6847]: ts=2024-12-17T21:23:18.221635373Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=2ca32a78ce1098ec02b936921f05fff2 node_id=loki.write.monitor0 duration=553.266µs
Dec 17 21:23:18 instance alloy[6847]: ts=2024-12-17T21:23:18.221645072Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=2ca32a78ce1098ec02b936921f05fff2 node_id=loki.source.journal.read duration=2.034267ms
Dec 17 21:23:18 instance alloy[6847]: ts=2024-12-17T21:23:18.221653397Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=2ca32a78ce1098ec02b936921f05fff2 node_id=labelstore duration=10.188µs
Dec 17 21:23:18 instance alloy[6847]: ts=2024-12-17T21:23:18.221661212Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=2ca32a78ce1098ec02b936921f05fff2 node_id=tracing duration=9.337µs
Dec 17 21:23:18 instance alloy[6847]: ts=2024-12-17T21:23:18.22167641Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=2ca32a78ce1098ec02b936921f05fff2 node_id=logging duration=406.99µs
Dec 17 21:23:18 instance alloy[6847]: ts=2024-12-17T21:23:18.221739148Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=2ca32a78ce1098ec02b936921f05fff2 node_id=remotecfg duration=42.109µs
Dec 17 21:23:18 instance alloy[6847]: ts=2024-12-17T21:23:18.221763363Z level=info msg="applying non-TLS config to HTTP server" service=http
Dec 17 21:23:18 instance alloy[6847]: ts=2024-12-17T21:23:18.221771188Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=2ca32a78ce1098ec02b936921f05fff2 node_id=http duration=16.912µs
Dec 17 21:23:18 instance alloy[6847]: ts=2024-12-17T21:23:18.221787929Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=2ca32a78ce1098ec02b936921f05fff2 node_id=ui duration=4.208µs
Dec 17 21:23:18 instance alloy[6847]: ts=2024-12-17T21:23:18.221809599Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=2ca32a78ce1098ec02b936921f05fff2 node_id=cluster duration=4.248µs
Dec 17 21:23:18 instance alloy[6847]: ts=2024-12-17T21:23:18.221821272Z level=info msg="finished complete graph evaluation" controller_path=/ controller_id="" trace_id=2ca32a78ce1098ec02b936921f05fff2 duration=3.560762ms
Dec 17 21:23:18 instance alloy[6847]: ts=2024-12-17T21:23:18.222123838Z level=info msg="scheduling loaded components and services"
Dec 17 21:23:18 instance alloy[6847]: ts=2024-12-17T21:23:18.222193859Z level=info msg="starting cluster node" service=cluster peers_count=0 peers="" advertise_addr=127.0.0.1:12345
Dec 17 21:23:18 instance alloy[6847]: ts=2024-12-17T21:23:18.222421084Z level=info msg="peers changed" service=cluster peers_count=1 peers=instance
Dec 17 21:23:18 instance alloy[6847]: ts=2024-12-17T21:23:18.223239125Z level=info msg="now listening for http traffic" service=http addr=0.0.0.0:12345
```
</details>


## Process Information

<details>
<summary><b>INFLUXD Processes</b></summary>

```
COMMAND  PID     USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
influxd 6565 influxdb  cwd       DIR               0,48      4096 3170436 /
influxd 6565 influxdb  rtd       DIR               0,48      4096 3170436 /
influxd 6565 influxdb  txt       REG               0,48 121321064 3171390 /usr/bin/influxd
influxd 6565 influxdb  mem       REG               8,17           3171488 /var/lib/influxdb/engine/data/060d82592dc52f4c/_series/07/0000 (path dev=0,48)
influxd 6565 influxdb  mem       REG               8,17           3171486 /var/lib/influxdb/engine/data/060d82592dc52f4c/_series/06/0000 (path dev=0,48)
influxd 6565 influxdb  mem       REG               8,17           3171484 /var/lib/influxdb/engine/data/060d82592dc52f4c/_series/05/0000 (path dev=0,48)
influxd 6565 influxdb  mem       REG               8,17           3171482 /var/lib/influxdb/engine/data/060d82592dc52f4c/_series/04/0000 (path dev=0,48)
influxd 6565 influxdb  mem       REG               8,17           3171480 /var/lib/influxdb/engine/data/060d82592dc52f4c/_series/03/0000 (path dev=0,48)
influxd 6565 influxdb  mem       REG               8,17           3171478 /var/lib/influxdb/engine/data/060d82592dc52f4c/_series/02/0000 (path dev=0,48)
influxd 6565 influxdb  mem       REG               8,17           3171474 /var/lib/influxdb/engine/data/060d82592dc52f4c/_series/01/0000 (path dev=0,48)
influxd 6565 influxdb  mem       REG               8,17           3171468 /var/lib/influxdb/engine/data/060d82592dc52f4c/_series/00/0000 (path dev=0,48)
influxd 6565 influxdb  mem       REG               8,17           3170527 /var/lib/influxdb/influxd.bolt (path dev=0,48)
influxd 6565 influxdb  mem       REG               8,17           3171390 /usr/bin/influxd (path dev=0,48)
influxd 6565 influxdb    0r      CHR                1,3       0t0      47 /dev/null
influxd 6565 influxdb    1u     unix 0xffff96cf56dda640       0t0   74037 type=STREAM (CONNECTED)
influxd 6565 influxdb    2u     unix 0xffff96cf56dda640       0t0   74037 type=STREAM (CONNECTED)
influxd 6565 influxdb    3uW     REG               0,48    131072 3170527 /var/lib/influxdb/influxd.bolt
influxd 6565 influxdb    4u  a_inode               0,15         0      59 [eventpoll:5,8,9]
influxd 6565 influxdb    5r     FIFO               0,14       0t0   71933 pipe
influxd 6565 influxdb    6w     FIFO               0,14       0t0   71933 pipe
influxd 6565 influxdb    7u      REG               0,48    122880 3170535 /var/lib/influxdb/influxd.sqlite
influxd 6565 influxdb    8u     IPv6              73103       0t0     TCP *:8086 (LISTEN)
influxd 6565 influxdb    9u     IPv6              72213       0t0     TCP localhost:8086->localhost:34018 (ESTABLISHED)
influxd 6565 influxdb   10w      REG               0,48   4194304 3171468 /var/lib/influxdb/engine/data/060d82592dc52f4c/_series/00/0000
influxd 6565 influxdb   11w      REG               0,48   4194304 3171474 /var/lib/influxdb/engine/data/060d82592dc52f4c/_series/01/0000
influxd 6565 influxdb   12w      REG               0,48   4194304 3171478 /var/lib/influxdb/engine/data/060d82592dc52f4c/_series/02/0000
influxd 6565 influxdb   13w      REG               0,48   4194304 3171480 /var/lib/influxdb/engine/data/060d82592dc52f4c/_series/03/0000
influxd 6565 influxdb   14w      REG               0,48   4194304 3171482 /var/lib/influxdb/engine/data/060d82592dc52f4c/_series/04/0000
influxd 6565 influxdb   15w      REG               0,48   4194304 3171484 /var/lib/influxdb/engine/data/060d82592dc52f4c/_series/05/0000
influxd 6565 influxdb   16w      REG               0,48   4194304 3171486 /var/lib/influxdb/engine/data/060d82592dc52f4c/_series/06/0000
influxd 6565 influxdb   17w      REG               0,48   4194304 3171488 /var/lib/influxdb/engine/data/060d82592dc52f4c/_series/07/0000
influxd 6565 influxdb   18w      REG               0,48        72 3171493 /var/lib/influxdb/engine/data/060d82592dc52f4c/autogen/1/index/3/L0-00000001.tsl
influxd 6565 influxdb   19w      REG               0,48        63 3171496 /var/lib/influxdb/engine/data/060d82592dc52f4c/autogen/1/index/1/L0-00000001.tsl
influxd 6565 influxdb   20w      REG               0,48        99 3171498 /var/lib/influxdb/engine/data/060d82592dc52f4c/autogen/1/index/0/L0-00000001.tsl
influxd 6565 influxdb   21w      REG               0,48        99 3171497 /var/lib/influxdb/engine/data/060d82592dc52f4c/autogen/1/index/2/L0-00000001.tsl
influxd 6565 influxdb   22w      REG               0,48        99 3171506 /var/lib/influxdb/engine/data/060d82592dc52f4c/autogen/1/index/4/L0-00000001.tsl
influxd 6565 influxdb   23w      REG               0,48        63 3171510 /var/lib/influxdb/engine/data/060d82592dc52f4c/autogen/1/index/5/L0-00000001.tsl
influxd 6565 influxdb   24w      REG               0,48        72 3171507 /var/lib/influxdb/engine/data/060d82592dc52f4c/autogen/1/index/6/L0-00000001.tsl
influxd 6565 influxdb   25u      REG               0,48     73566 3171516 /var/lib/influxdb/engine/wal/060d82592dc52f4c/autogen/1/_00001.wal
influxd 6565 influxdb   26w      REG               0,48        63 3171513 /var/lib/influxdb/engine/data/060d82592dc52f4c/autogen/1/index/7/L0-00000001.tsl
```
</details>

<details>
<summary><b>TELEGRAF Processes</b></summary>

```
COMMAND   PID     USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
telegraf 6660 telegraf  cwd       DIR               0,48      4096 3170436 /
telegraf 6660 telegraf  rtd       DIR               0,48      4096 3170436 /
telegraf 6660 telegraf  txt       REG               0,48 268763288 3171338 /usr/bin/telegraf
telegraf 6660 telegraf  mem       REG               8,17           3171338 /usr/bin/telegraf (path dev=0,48)
telegraf 6660 telegraf    0r      CHR                1,3       0t0      47 /dev/null
telegraf 6660 telegraf    1u     unix 0xffff96cfb5aa2a80       0t0   73257 type=STREAM (CONNECTED)
telegraf 6660 telegraf    2u     unix 0xffff96cfb5aa2a80       0t0   73257 type=STREAM (CONNECTED)
telegraf 6660 telegraf    3u     unix 0xffff96cf56ddb740       0t0   74210 type=DGRAM (CONNECTED)
telegraf 6660 telegraf    4u  a_inode               0,15         0      59 [eventpoll:3,5,17]
telegraf 6660 telegraf    5u  a_inode               0,15         0      59 [eventfd:15]
telegraf 6660 telegraf    6u  a_inode               0,15         0      59 [pidfd:1]
telegraf 6660 telegraf    7u  a_inode               0,15         0      59 [pidfd:28]
telegraf 6660 telegraf    8u  a_inode               0,15         0      59 [pidfd]
telegraf 6660 telegraf    9u  a_inode               0,15         0      59 [pidfd:6565]
telegraf 6660 telegraf   10u  a_inode               0,15         0      59 [pidfd]
telegraf 6660 telegraf   11u  a_inode               0,15         0      59 [pidfd]
telegraf 6660 telegraf   12u  a_inode               0,15         0      59 [pidfd]
telegraf 6660 telegraf   13u  a_inode               0,15         0      59 [pidfd]
telegraf 6660 telegraf   14u  a_inode               0,15         0      59 [pidfd]
telegraf 6660 telegraf   15u  a_inode               0,15         0      59 [pidfd]
telegraf 6660 telegraf   16u  a_inode               0,15         0      59 [pidfd:6660]
telegraf 6660 telegraf   17u     IPv4              74416       0t0     TCP localhost:34018->localhost:8086 (ESTABLISHED)
```
</details>

<details>
<summary><b>LOKI Processes</b></summary>

```
COMMAND  PID USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
loki    6748 loki  cwd       DIR               0,48      4096 3170436 /
loki    6748 loki  rtd       DIR               0,48      4096 3170436 /
loki    6748 loki  txt       REG               0,48 102408344 3171439 /usr/bin/loki
loki    6748 loki  mem       REG               8,17           3171439 /usr/bin/loki (path dev=0,48)
loki    6748 loki    0r      CHR                1,3       0t0      47 /dev/null
loki    6748 loki    1u     unix 0xffff96d002916a40       0t0   74425 type=STREAM (CONNECTED)
loki    6748 loki    2u     unix 0xffff96d002916a40       0t0   74425 type=STREAM (CONNECTED)
loki    6748 loki    3u     unix 0xffff96d002912a80       0t0   74430 @a0742 type=DGRAM (UNCONNECTED)
loki    6748 loki    4u  a_inode               0,15         0      59 [eventpoll:3,5,6,7,8,9,12,13,14,15,16,17,18,19,20,21,22,25,26,27,28]
loki    6748 loki    5u  a_inode               0,15         0      59 [eventfd:14]
loki    6748 loki    6u     IPv4              75829       0t0     UDP localhost:47995->localhost:6831 
loki    6748 loki    7u     unix 0xffff96d002914400       0t0   74432 type=DGRAM (CONNECTED)
loki    6748 loki    8u     IPv6              75836       0t0     TCP *:3100 (LISTEN)
loki    6748 loki    9u     IPv4              75837       0t0     TCP localhost:9096 (LISTEN)
loki    6748 loki   10w      REG               0,48         0 3171449 /tmp/loki/tsdb-shipper-active/wal/filesystem_2024-05-30/1734470597/00000000
loki    6748 loki   11w      REG               0,48    173290 3171517 /tmp/loki/wal/00000001
loki    6748 loki   12u     IPv4              75979       0t0     TCP localhost:39064->localhost:9096 (ESTABLISHED)
loki    6748 loki   13u     IPv4              74628       0t0     TCP localhost:9096->localhost:39064 (ESTABLISHED)
loki    6748 loki   14u     IPv4              74630       0t0     TCP localhost:39078->localhost:9096 (ESTABLISHED)
loki    6748 loki   15u     IPv4              75980       0t0     TCP localhost:9096->localhost:39078 (ESTABLISHED)
loki    6748 loki   16u     IPv6              74751       0t0     TCP localhost:3100->localhost:55946 (ESTABLISHED)
loki    6748 loki   17u     IPv4              72573       0t0     TCP localhost:39082->localhost:9096 (ESTABLISHED)
loki    6748 loki   18u     IPv4              76879       0t0     TCP localhost:9096->localhost:39082 (ESTABLISHED)
loki    6748 loki   19u     IPv4              76229       0t0     TCP localhost:39088->localhost:9096 (ESTABLISHED)
loki    6748 loki   20u     IPv4              78883       0t0     TCP localhost:9096->localhost:39088 (ESTABLISHED)
loki    6748 loki   21u     IPv4              78118       0t0     TCP localhost:46514->localhost:9096 (ESTABLISHED)
loki    6748 loki   22u     IPv4              77490       0t0     TCP localhost:9096->localhost:46514 (ESTABLISHED)
loki    6748 loki   23u  a_inode               0,15         0      59 [pidfd:6748]
loki    6748 loki   25u     IPv4              98753       0t0     TCP localhost:34414->localhost:9096 (ESTABLISHED)
loki    6748 loki   26u     IPv4              98051       0t0     TCP localhost:9096->localhost:34414 (ESTABLISHED)
loki    6748 loki   27u     IPv4              99702       0t0     TCP localhost:34424->localhost:9096 (ESTABLISHED)
loki    6748 loki   28u     IPv4              98053       0t0     TCP localhost:9096->localhost:34424 (ESTABLISHED)
```
</details>

<details>
<summary><b>ALLOY Processes</b></summary>

```
COMMAND  PID  USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
alloy   6847 alloy  cwd       DIR               0,48      4096 3171204 /var/lib/alloy
alloy   6847 alloy  rtd       DIR               0,48      4096 3170436 /
alloy   6847 alloy  txt       REG               0,48 303806752 3171463 /usr/bin/alloy
alloy   6847 alloy  mem       REG               8,17           3171463 /usr/bin/alloy (path dev=0,48)
alloy   6847 alloy  mem       REG               8,17           3170467 /var/log/journal/210fde3b3daa48d7a07704c9e990c5d5/system.journal (path dev=0,48)
alloy   6847 alloy  mem       REG               8,17           2683921 /usr/lib/x86_64-linux-gnu/libgpg-error.so.0.33.1 (path dev=0,48)
alloy   6847 alloy  mem       REG               8,17           2683927 /usr/lib/x86_64-linux-gnu/liblz4.so.1.9.4 (path dev=0,48)
alloy   6847 alloy  mem       REG               8,17           2683992 /usr/lib/x86_64-linux-gnu/libzstd.so.1.5.4 (path dev=0,48)
alloy   6847 alloy  mem       REG               8,17           2683929 /usr/lib/x86_64-linux-gnu/liblzma.so.5.4.1 (path dev=0,48)
alloy   6847 alloy  mem       REG               8,17           2683915 /usr/lib/x86_64-linux-gnu/libgcrypt.so.20.4.1 (path dev=0,48)
alloy   6847 alloy  mem       REG               8,17           2683896 /usr/lib/x86_64-linux-gnu/libcap.so.2.66 (path dev=0,48)
alloy   6847 alloy  mem       REG               8,17           2683972 /usr/lib/x86_64-linux-gnu/libsystemd.so.0.35.0 (path dev=0,48)
alloy   6847 alloy  mem       REG               8,17           2683891 /usr/lib/x86_64-linux-gnu/libc.so.6 (path dev=0,48)
alloy   6847 alloy  mem       REG               8,17           2683904 /usr/lib/x86_64-linux-gnu/libdl.so.2 (path dev=0,48)
alloy   6847 alloy  mem       REG               8,17           2683957 /usr/lib/x86_64-linux-gnu/libpthread.so.0 (path dev=0,48)
alloy   6847 alloy  mem       REG               8,17           2683873 /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2 (path dev=0,48)
alloy   6847 alloy    0r      CHR                1,3       0t0      47 /dev/null
alloy   6847 alloy    1u     unix 0xffff96cf56df4400       0t0   72389 type=STREAM (CONNECTED)
alloy   6847 alloy    2u     unix 0xffff96cf56df4400       0t0   72389 type=STREAM (CONNECTED)
alloy   6847 alloy    3u     IPv6              75977       0t0     TCP *:12345 (LISTEN)
alloy   6847 alloy    4u  a_inode               0,15         0      59 [eventpoll:3,5,9]
alloy   6847 alloy    5r     FIFO               0,14       0t0   72394 pipe
alloy   6847 alloy    6w     FIFO               0,14       0t0   72394 pipe
alloy   6847 alloy    7r  a_inode               0,15         0      59 inotify
alloy   6847 alloy    8r      REG               0,48   8388608 3170467 /var/log/journal/210fde3b3daa48d7a07704c9e990c5d5/system.journal
alloy   6847 alloy    9u     IPv4              72572       0t0     TCP localhost:55946->localhost:3100 (ESTABLISHED)
```
</details>

