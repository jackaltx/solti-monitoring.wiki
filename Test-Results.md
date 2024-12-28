# Test Results: 2024-12-28T19:04:27Z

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
Dec 28 19:01:24 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 28 19:01:26 debian-instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 28 19:01:26 debian-instance influxd-systemd-start.sh[2260]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 28 19:01:26 debian-instance influxd-systemd-start.sh[2259]: ts=2024-12-28T19:01:26.737414Z lvl=info msg="Welcome to InfluxDB" log_id=0tkf9rKG000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Dec 28 19:01:26 debian-instance influxd-systemd-start.sh[2259]: ts=2024-12-28T19:01:26.740985Z lvl=info msg="Resources opened" log_id=0tkf9rKG000 service=bolt path=/var/lib/influxdb/influxd.bolt
Dec 28 19:01:26 debian-instance influxd-systemd-start.sh[2259]: ts=2024-12-28T19:01:26.741084Z lvl=info msg="Resources opened" log_id=0tkf9rKG000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Dec 28 19:01:26 debian-instance influxd-systemd-start.sh[2259]: ts=2024-12-28T19:01:26.741657Z lvl=info msg="Bringing up metadata migrations" log_id=0tkf9rKG000 service="KV migrations" migration_count=20
Dec 28 19:01:26 debian-instance influxd-systemd-start.sh[2274]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 28 19:01:26 debian-instance influxd-systemd-start.sh[2259]: ts=2024-12-28T19:01:26.784591Z lvl=info msg="Bringing up metadata migrations" log_id=0tkf9rKG000 service="SQL migrations" migration_count=8
Dec 28 19:01:26 debian-instance influxd-systemd-start.sh[2259]: ts=2024-12-28T19:01:26.827058Z lvl=info msg="Using data dir" log_id=0tkf9rKG000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Dec 28 19:01:26 debian-instance influxd-systemd-start.sh[2259]: ts=2024-12-28T19:01:26.827422Z lvl=info msg="Compaction settings" log_id=0tkf9rKG000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Dec 28 19:01:26 debian-instance influxd-systemd-start.sh[2259]: ts=2024-12-28T19:01:26.827506Z lvl=info msg="Open store (start)" log_id=0tkf9rKG000 service=storage-engine service=store op_name=tsdb_open op_event=start
Dec 28 19:01:26 debian-instance influxd-systemd-start.sh[2259]: ts=2024-12-28T19:01:26.827652Z lvl=info msg="Open store (end)" log_id=0tkf9rKG000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.149ms
Dec 28 19:01:26 debian-instance influxd-systemd-start.sh[2259]: ts=2024-12-28T19:01:26.827743Z lvl=info msg="Starting retention policy enforcement service" log_id=0tkf9rKG000 service=retention check_interval=30m
Dec 28 19:01:26 debian-instance influxd-systemd-start.sh[2259]: ts=2024-12-28T19:01:26.827789Z lvl=info msg="Starting precreation service" log_id=0tkf9rKG000 service=shard-precreation check_interval=10m advance_period=30m
Dec 28 19:01:26 debian-instance influxd-systemd-start.sh[2259]: ts=2024-12-28T19:01:26.828610Z lvl=info msg="Starting query controller" log_id=0tkf9rKG000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Dec 28 19:01:26 debian-instance influxd-systemd-start.sh[2259]: ts=2024-12-28T19:01:26.830648Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0tkf9rKG000 max_select_point=0 max_select_series=0 max_select_buckets=0
Dec 28 19:01:26 debian-instance influxd-systemd-start.sh[2259]: ts=2024-12-28T19:01:26.838187Z lvl=info msg=Listening log_id=0tkf9rKG000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Dec 28 19:01:26 debian-instance influxd-systemd-start.sh[2284]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 28 19:01:26 debian-instance influxd-systemd-start.sh[2258]: InfluxDB started
Dec 28 19:01:26 debian-instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 28 19:01:51 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 28 19:01:51 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 28 19:02:18 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 28 19:02:18 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 28 19:02:18 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 28 19:02:19 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 28 19:03:12 debian-instance systemd[1]: Stopping influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 28 19:03:12 debian-instance systemd[1]: influxdb.service: Deactivated successfully.
Dec 28 19:03:12 debian-instance systemd[1]: Stopped influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 28 19:03:12 debian-instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 28 19:03:12 debian-instance influxd-systemd-start.sh[6138]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 28 19:03:12 debian-instance influxd-systemd-start.sh[6137]: ts=2024-12-28T19:03:12.796051Z lvl=info msg="Welcome to InfluxDB" log_id=0tkfGKbl000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Dec 28 19:03:12 debian-instance influxd-systemd-start.sh[6137]: ts=2024-12-28T19:03:12.797061Z lvl=info msg="Resources opened" log_id=0tkfGKbl000 service=bolt path=/var/lib/influxdb/influxd.bolt
Dec 28 19:03:12 debian-instance influxd-systemd-start.sh[6137]: ts=2024-12-28T19:03:12.797123Z lvl=info msg="Resources opened" log_id=0tkfGKbl000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Dec 28 19:03:12 debian-instance influxd-systemd-start.sh[6137]: ts=2024-12-28T19:03:12.805661Z lvl=info msg="Checking InfluxDB metadata for prior version." log_id=0tkfGKbl000 bolt_path=/var/lib/influxdb/influxd.bolt
Dec 28 19:03:12 debian-instance influxd-systemd-start.sh[6137]: ts=2024-12-28T19:03:12.805827Z lvl=info msg="Using data dir" log_id=0tkfGKbl000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Dec 28 19:03:12 debian-instance influxd-systemd-start.sh[6137]: ts=2024-12-28T19:03:12.805868Z lvl=info msg="Compaction settings" log_id=0tkfGKbl000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Dec 28 19:03:12 debian-instance influxd-systemd-start.sh[6137]: ts=2024-12-28T19:03:12.805877Z lvl=info msg="Open store (start)" log_id=0tkfGKbl000 service=storage-engine service=store op_name=tsdb_open op_event=start
Dec 28 19:03:12 debian-instance influxd-systemd-start.sh[6137]: ts=2024-12-28T19:03:12.805996Z lvl=info msg="Open store (end)" log_id=0tkfGKbl000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.119ms
Dec 28 19:03:12 debian-instance influxd-systemd-start.sh[6137]: ts=2024-12-28T19:03:12.806018Z lvl=info msg="Starting retention policy enforcement service" log_id=0tkfGKbl000 service=retention check_interval=30m
Dec 28 19:03:12 debian-instance influxd-systemd-start.sh[6137]: ts=2024-12-28T19:03:12.806035Z lvl=info msg="Starting precreation service" log_id=0tkfGKbl000 service=shard-precreation check_interval=10m advance_period=30m
Dec 28 19:03:12 debian-instance influxd-systemd-start.sh[6137]: ts=2024-12-28T19:03:12.806611Z lvl=info msg="Starting query controller" log_id=0tkfGKbl000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Dec 28 19:03:12 debian-instance influxd-systemd-start.sh[6152]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 28 19:03:12 debian-instance influxd-systemd-start.sh[6137]: ts=2024-12-28T19:03:12.812864Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0tkfGKbl000 max_select_point=0 max_select_series=0 max_select_buckets=0
Dec 28 19:03:12 debian-instance influxd-systemd-start.sh[6137]: ts=2024-12-28T19:03:12.820719Z lvl=info msg=Listening log_id=0tkfGKbl000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Dec 28 19:03:12 debian-instance influxd-systemd-start.sh[6162]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 28 19:03:12 debian-instance influxd-systemd-start.sh[6136]: InfluxDB started
Dec 28 19:03:12 debian-instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 28 19:03:14 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 28 19:03:23 debian-instance influxd-systemd-start.sh[6137]: ts=2024-12-28T19:03:23.609283Z lvl=info msg="index opened with 8 partitions" log_id=0tkfGKbl000 service=storage-engine index=tsi
Dec 28 19:03:23 debian-instance influxd-systemd-start.sh[6137]: ts=2024-12-28T19:03:23.609729Z lvl=info msg="loading changes (start)" log_id=0tkfGKbl000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/80ba3c98b2730cd1/autogen/1/fields.idxl op_event=start
Dec 28 19:03:23 debian-instance influxd-systemd-start.sh[6137]: ts=2024-12-28T19:03:23.609801Z lvl=info msg="loading changes (end)" log_id=0tkfGKbl000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/80ba3c98b2730cd1/autogen/1/fields.idxl op_event=end op_elapsed=0.086ms
Dec 28 19:03:23 debian-instance influxd-systemd-start.sh[6137]: ts=2024-12-28T19:03:23.610136Z lvl=info msg="Reindexing TSM data" log_id=0tkfGKbl000 service=storage-engine engine=tsm1 db_shard_id=1
Dec 28 19:03:23 debian-instance influxd-systemd-start.sh[6137]: ts=2024-12-28T19:03:23.610161Z lvl=info msg="Reindexing WAL data" log_id=0tkfGKbl000 service=storage-engine engine=tsm1 db_shard_id=1
Dec 28 19:03:23 debian-instance influxd-systemd-start.sh[6137]: ts=2024-12-28T19:03:23.616406Z lvl=info msg="saving field index changes (start)" log_id=0tkfGKbl000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Dec 28 19:03:23 debian-instance influxd-systemd-start.sh[6137]: ts=2024-12-28T19:03:23.618489Z lvl=info msg="saving field index changes (end)" log_id=0tkfGKbl000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=2.102ms
Dec 28 19:03:33 debian-instance influxd-systemd-start.sh[6137]: ts=2024-12-28T19:03:33.594035Z lvl=info msg="saving field index changes (start)" log_id=0tkfGKbl000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Dec 28 19:03:33 debian-instance influxd-systemd-start.sh[6137]: ts=2024-12-28T19:03:33.594584Z lvl=info msg="saving field index changes (end)" log_id=0tkfGKbl000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.554ms
Dec 28 19:03:33 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 28 19:03:33 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring:
```
</details>

<details>
<summary><b>TELEGRAF Logs</b></summary>

```
Dec 28 19:01:51 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 28 19:01:51 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 28 19:02:18 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 28 19:02:18 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 28 19:02:18 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 28 19:02:19 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 28 19:03:13 debian-instance systemd[1]: Starting telegraf.service - Telegraf...
Dec 28 19:03:13 debian-instance telegraf[6221]: 2024-12-28T19:03:13Z I! Loading config: /etc/telegraf/telegraf.conf
Dec 28 19:03:13 debian-instance telegraf[6221]: 2024-12-28T19:03:13Z I! Loading config: /etc/telegraf/telegraf.d/inputs.conf
Dec 28 19:03:13 debian-instance telegraf[6221]: 2024-12-28T19:03:13Z I! Loading config: /etc/telegraf/telegraf.d/output-localhost.conf
Dec 28 19:03:13 debian-instance telegraf[6221]: 2024-12-28T19:03:13Z I! Starting Telegraf 1.33.0 brought to you by InfluxData the makers of InfluxDB
Dec 28 19:03:13 debian-instance telegraf[6221]: 2024-12-28T19:03:13Z I! Available plugins: 236 inputs, 9 aggregators, 33 processors, 26 parsers, 63 outputs, 6 secret-stores
Dec 28 19:03:13 debian-instance telegraf[6221]: 2024-12-28T19:03:13Z I! Loaded inputs: cpu (2x) disk (2x) diskio (2x) interrupts kernel (2x) linux_sysctl_fs mem (2x) net netstat nstat processes (2x) swap (2x) system (2x)
Dec 28 19:03:13 debian-instance telegraf[6221]: 2024-12-28T19:03:13Z I! Loaded aggregators:
Dec 28 19:03:13 debian-instance telegraf[6221]: 2024-12-28T19:03:13Z I! Loaded processors:
Dec 28 19:03:13 debian-instance telegraf[6221]: 2024-12-28T19:03:13Z I! Loaded secretstores:
Dec 28 19:03:13 debian-instance telegraf[6221]: 2024-12-28T19:03:13Z I! Loaded outputs: influxdb_v2
Dec 28 19:03:13 debian-instance telegraf[6221]: 2024-12-28T19:03:13Z I! Tags enabled: host=debian-instance
Dec 28 19:03:13 debian-instance telegraf[6221]: 2024-12-28T19:03:13Z I! [agent] Config: Interval:10s, Quiet:false, Hostname:"debian-instance", Flush Interval:10s
Dec 28 19:03:13 debian-instance telegraf[6221]: 2024-12-28T19:03:13Z W! DeprecationWarning: Value "false" for option "ignore_protocol_stats" of plugin "inputs.net" deprecated since version 1.27.3 and will be removed in 1.36.0: use the 'inputs.nstat' plugin instead for protocol stats
Dec 28 19:03:13 debian-instance systemd[1]: Started telegraf.service - Telegraf.
Dec 28 19:03:14 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 28 19:03:20 debian-instance telegraf[6221]: 2024-12-28T19:03:20Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Dec 28 19:03:20 debian-instance telegraf[6221]: 2024-12-28T19:03:20Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Dec 28 19:03:20 debian-instance telegraf[6221]: 2024-12-28T19:03:20Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Dec 28 19:03:20 debian-instance telegraf[6221]: 2024-12-28T19:03:20Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Dec 28 19:03:20 debian-instance telegraf[6221]: 2024-12-28T19:03:20Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Dec 28 19:03:20 debian-instance telegraf[6221]: 2024-12-28T19:03:20Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Dec 28 19:03:20 debian-instance telegraf[6221]: 2024-12-28T19:03:20Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Dec 28 19:03:20 debian-instance telegraf[6221]: 2024-12-28T19:03:20Z W! [inputs.diskio] Unable to gather disk name for "sdb14": error reading /dev/.udev/db/block:sdb14: stat /dev/.udev/db/block:sdb14: no such file or directory
Dec 28 19:03:20 debian-instance telegraf[6221]: 2024-12-28T19:03:20Z W! [inputs.diskio] Unable to gather disk name for "sdb15": error reading /dev/.udev/db/block:sdb15: stat /dev/.udev/db/block:sdb15: no such file or directory
Dec 28 19:03:20 debian-instance telegraf[6221]: 2024-12-28T19:03:20Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Dec 28 19:03:20 debian-instance telegraf[6221]: 2024-12-28T19:03:20Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Dec 28 19:03:20 debian-instance telegraf[6221]: 2024-12-28T19:03:20Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Dec 28 19:03:20 debian-instance telegraf[6221]: 2024-12-28T19:03:20Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Dec 28 19:03:20 debian-instance telegraf[6221]: 2024-12-28T19:03:20Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Dec 28 19:03:20 debian-instance telegraf[6221]: 2024-12-28T19:03:20Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Dec 28 19:03:20 debian-instance telegraf[6221]: 2024-12-28T19:03:20Z W! [inputs.diskio] Unable to gather disk name for "sdb14": error reading /dev/.udev/db/block:sdb14: stat /dev/.udev/db/block:sdb14: no such file or directory
Dec 28 19:03:20 debian-instance telegraf[6221]: 2024-12-28T19:03:20Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Dec 28 19:03:20 debian-instance telegraf[6221]: 2024-12-28T19:03:20Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Dec 28 19:03:20 debian-instance telegraf[6221]: 2024-12-28T19:03:20Z W! [inputs.diskio] Unable to gather disk name for "sdb15": error reading /dev/.udev/db/block:sdb15: stat /dev/.udev/db/block:sdb15: no such file or directory
Dec 28 19:03:20 debian-instance telegraf[6221]: 2024-12-28T19:03:20Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Dec 28 19:03:33 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 28 19:03:33 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
```
</details>

<details>
<summary><b>LOKI Logs</b></summary>

```
Dec 28 19:02:19 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 28 19:02:19 debian-instance loki[5211]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 28 19:02:19 debian-instance loki[5211]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 28 19:02:19 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 28 19:02:19 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 28 19:02:21 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 1.
Dec 28 19:02:21 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 28 19:02:21 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 28 19:02:21 debian-instance loki[5235]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 28 19:02:21 debian-instance loki[5235]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 28 19:02:21 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 28 19:02:21 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 28 19:02:23 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 2.
Dec 28 19:02:23 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 28 19:02:23 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 28 19:02:23 debian-instance loki[5242]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 28 19:02:23 debian-instance loki[5242]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 28 19:02:23 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 28 19:02:23 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 28 19:02:25 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 3.
Dec 28 19:02:25 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 28 19:02:25 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 28 19:02:25 debian-instance loki[5249]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 28 19:02:25 debian-instance loki[5249]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 28 19:02:25 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 28 19:02:25 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 28 19:02:28 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 4.
Dec 28 19:02:28 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 28 19:02:28 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 28 19:02:28 debian-instance loki[5256]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 28 19:02:28 debian-instance loki[5256]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 28 19:02:28 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 28 19:02:28 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 28 19:02:30 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 5.
Dec 28 19:02:30 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 28 19:02:30 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 28 19:02:30 debian-instance loki[5263]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 28 19:02:30 debian-instance loki[5263]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 28 19:02:30 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 28 19:02:30 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 28 19:02:32 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 6.
Dec 28 19:02:32 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 28 19:02:32 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 28 19:02:32 debian-instance loki[5270]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 28 19:02:32 debian-instance loki[5270]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 28 19:02:32 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 28 19:02:32 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 28 19:02:34 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 7.
Dec 28 19:02:34 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 28 19:02:34 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 28 19:02:34 debian-instance loki[5278]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 28 19:02:34 debian-instance loki[5278]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 28 19:02:34 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 28 19:02:34 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 28 19:02:37 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 8.
Dec 28 19:02:37 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 28 19:02:37 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 28 19:02:37 debian-instance loki[5286]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 28 19:02:37 debian-instance loki[5286]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 28 19:02:37 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 28 19:02:37 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 28 19:02:39 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 9.
Dec 28 19:02:39 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 28 19:02:39 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 28 19:02:39 debian-instance loki[5293]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 28 19:02:39 debian-instance loki[5293]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 28 19:02:39 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 28 19:02:39 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 28 19:02:41 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 10.
Dec 28 19:02:41 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 28 19:02:41 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 28 19:02:41 debian-instance loki[5300]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 28 19:02:41 debian-instance loki[5300]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 28 19:02:41 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 28 19:02:41 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 28 19:02:43 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 11.
Dec 28 19:02:43 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 28 19:02:43 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 28 19:02:43 debian-instance loki[5307]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 28 19:02:43 debian-instance loki[5307]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 28 19:02:43 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 28 19:02:43 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 28 19:02:46 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 12.
Dec 28 19:02:46 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 28 19:02:46 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 28 19:02:46 debian-instance loki[5314]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 28 19:02:46 debian-instance loki[5314]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 28 19:02:46 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 28 19:02:46 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 28 19:02:48 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 13.
Dec 28 19:02:48 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 28 19:02:48 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 28 19:02:48 debian-instance loki[5321]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 28 19:02:48 debian-instance loki[5321]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 28 19:02:48 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 28 19:02:48 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 28 19:02:50 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 14.
Dec 28 19:02:50 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 28 19:02:50 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 28 19:02:50 debian-instance loki[5328]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 28 19:02:50 debian-instance loki[5328]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 28 19:02:50 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 28 19:02:50 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 28 19:02:52 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 15.
Dec 28 19:02:52 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 28 19:02:52 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.92361115Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.923649733Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.925688391Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.931460185Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.931515596Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=2.124µs distinct_users_len=0 distinct_users=
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.931539361Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.932066187Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.93210998Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.932136589Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.93543621Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.93583649Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.939270622Z caller=module_service.go:82 msg=starting module=server
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.939543482Z caller=module_service.go:82 msg=starting module=memberlist-kv
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.939661282Z caller=module_service.go:82 msg=starting module=store
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.939711306Z caller=module_service.go:82 msg=starting module=ring
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.939759182Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.939864713Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.939888124Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.939945912Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.939966915Z caller=module_service.go:82 msg=starting module=ingester-querier
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.939984257Z caller=module_service.go:82 msg=starting module=analytics
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.940110551Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.940116059Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=scheduler
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.940125797Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.940289296Z caller=module_service.go:82 msg=starting module=ruler
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.940306428Z caller=ruler.go:533 msg="ruler up and running"
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.940323057Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.940336251Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.940391274Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.940403903Z caller=module_service.go:82 msg=starting module=ingester
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.940415061Z caller=module_service.go:82 msg=starting module=distributor
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.940418605Z caller=module_service.go:82 msg=starting module=compactor
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.940421607Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.940460103Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 28 19:02:53 debian-instance loki[5495]: level=error ts=2024-12-28T19:02:52.940449816Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.940510323Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.940540145Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=debian-instance ring=distributor
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.940579913Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=159.959µs errors=false
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.940592467Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.940609413Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=compactor
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.940616086Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.940627579Z caller=ring.go:316 component=distributor msg="ring doesn't exist in KV store yet"
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.940865983Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.940883126Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.940919208Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=497.361µs errors=false
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.940937653Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.940948814Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=528.79µs
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.940955531Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.940998983Z caller=wal.go:156 msg=started component=wal
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.94118155Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.941230411Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.941292282Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=13.795117148s
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:52.941351408Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:53.113076975Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:53.12335613Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:53.123429848Z caller=module_service.go:82 msg=starting module=query-scheduler
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:53.123551245Z caller=module_service.go:82 msg=starting module=query-frontend
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:53.123611488Z caller=module_service.go:82 msg=starting module=querier
Dec 28 19:02:53 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:53.123680084Z caller=loki.go:542 msg="Loki started" startup_time=218.913627ms
Dec 28 19:02:56 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:56.124079046Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Dec 28 19:02:56 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:56.124097754Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Dec 28 19:02:58 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:58.11358749Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Dec 28 19:02:58 debian-instance loki[5495]: level=info ts=2024-12-28T19:02:58.113647733Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Dec 28 19:03:03 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:03.124155392Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Dec 28 19:03:14 debian-instance systemd[1]: Stopping loki.service - Loki service...
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.377935282Z caller=signals.go:62 msg="=== received SIGINT/SIGTERM ===\n*** exiting"
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.378222856Z caller=manager.go:267 msg="stopping user managers"
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.378234939Z caller=manager.go:281 msg="all user managers stopped"
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.37824109Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.378262901Z caller=module_service.go:120 msg="module stopped" module=ruler
Dec 28 19:03:14 debian-instance loki[5495]: level=error ts=2024-12-28T19:03:14.378370906Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Dec 28 19:03:14 debian-instance loki[5495]: level=error ts=2024-12-28T19:03:14.378399319Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.378398846Z caller=basic_lifecycler.go:240 component=distributor msg="ring lifecycler is shutting down" ring=distributor
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.378515025Z caller=wal.go:144 msg=stopped component=wal
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.378521135Z caller=basic_lifecycler.go:405 component=distributor msg="unregistering instance from ring" ring=distributor
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.378527168Z caller=lifecycler.go:594 component=ingester msg="lifecycler loop() exited gracefully" ring=ingester
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.378539542Z caller=lifecycler.go:977 component=ingester msg="changing instance state from" old_state=ACTIVE new_state=LEAVING ring=ingester
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.378550941Z caller=basic_lifecycler.go:280 component=distributor msg="instance removed from the ring" ring=distributor
Dec 28 19:03:14 debian-instance loki[5495]: level=error ts=2024-12-28T19:03:14.378556666Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.378577345Z caller=compactor.go:475 msg="compactor exiting"
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.378589227Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=compactor
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.378608791Z caller=lifecycler.go:1056 component=ingester msg="transfers are disabled"
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.378619992Z caller=lifecycler.go:1073 component=ingester msg="lifecycler entering final sleep before shutdown" final_sleep=0s
Dec 28 19:03:14 debian-instance loki[5495]: level=error ts=2024-12-28T19:03:14.378645613Z caller=compactor.go:534 msg="failed to run compaction" err="context canceled"
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.378651644Z caller=compactor.go:592 msg="compactor started"
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.378658534Z caller=lifecycler.go:646 component=ingester msg="instance removed from the KV store" ring=ingester
Dec 28 19:03:14 debian-instance loki[5495]: level=error ts=2024-12-28T19:03:14.378691596Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.378715233Z caller=module_service.go:120 msg="module stopped" module=distributor
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.378716593Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=compactor
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.378745227Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=compactor
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.378797513Z caller=module_service.go:120 msg="module stopped" module=ingester
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.378832283Z caller=module_service.go:120 msg="module stopped" module=compactor
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.379233737Z caller=module_service.go:120 msg="module stopped" module=querier
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.379280003Z caller=module_service.go:120 msg="module stopped" module=ingester-querier
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.37958241Z caller=table_manager.go:77 index-store=tsdb-2024-05-30 msg="stopping table manager"
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.379603048Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.379616694Z caller=module_service.go:120 msg="module stopped" module=store
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.879543624Z caller=module_service.go:120 msg="module stopped" module=query-frontend
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.879602604Z caller=module_service.go:120 msg="module stopped" module=query-scheduler
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.879611336Z caller=module_service.go:120 msg="module stopped" module=query-frontend-tripperware
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.879621449Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=scheduler
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.879730694Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=scheduler
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.879764214Z caller=module_service.go:120 msg="module stopped" module=cache-generation-loader
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.879788342Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=scheduler
Dec 28 19:03:14 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:14.879806939Z caller=module_service.go:120 msg="module stopped" module=query-scheduler-ring
Dec 28 19:03:32 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:32.946480788Z caller=module_service.go:120 msg="module stopped" module=analytics
Dec 28 19:03:32 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:32.947550815Z caller=module_service.go:120 msg="module stopped" module=ring
Dec 28 19:03:32 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:32.947592192Z caller=module_service.go:120 msg="module stopped" module=memberlist-kv
Dec 28 19:03:32 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:32.94797111Z caller=modules.go:1917 msg="server stopped"
Dec 28 19:03:32 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:32.947980678Z caller=module_service.go:120 msg="module stopped" module=server
Dec 28 19:03:32 debian-instance loki[5495]: level=info ts=2024-12-28T19:03:32.947990757Z caller=loki.go:542 msg="Loki stopped" running_time=40.043225342s
Dec 28 19:03:32 debian-instance systemd[1]: loki.service: Deactivated successfully.
Dec 28 19:03:32 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 28 19:03:32 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.02408556Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.024361236Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.0266551Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.030106685Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.202µs distinct_users_len=0 distinct_users=
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.030121027Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.030132734Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.030324323Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.030355952Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.0303763Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.033336986Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.03400126Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.036148783Z caller=module_service.go:82 msg=starting module=server
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.036565668Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.036683682Z caller=module_service.go:82 msg=starting module=memberlist-kv
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.036701997Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.036727757Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.036729405Z caller=module_service.go:82 msg=starting module=store
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.036736115Z caller=module_service.go:82 msg=starting module=ring
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.036775278Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.036854447Z caller=module_service.go:82 msg=starting module=ingester-querier
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.036868022Z caller=module_service.go:82 msg=starting module=analytics
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.036929212Z caller=module_service.go:82 msg=starting module=ingester
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.036946489Z caller=module_service.go:82 msg=starting module=ruler
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.036955341Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.03696303Z caller=ruler.go:533 msg="ruler up and running"
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.036977094Z caller=module_service.go:82 msg=starting module=distributor
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.036999534Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Dec 28 19:03:33 debian-instance loki[6298]: level=error ts=2024-12-28T19:03:33.037009034Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.037023449Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=71.062µs errors=false
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.037033498Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.037039Z caller=module_service.go:82 msg=starting module=compactor
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.037088167Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.037100044Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=compactor
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.037113139Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.037223363Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=270.967µs errors=false
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.037224179Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=scheduler
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.037233001Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.037234288Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.03723782Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=285.304µs
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.037272768Z caller=wal.go:156 msg=started component=wal
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.037277735Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.037296375Z caller=ring.go:316 component=distributor msg="ring doesn't exist in KV store yet"
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.037335132Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=14.453728537s
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.037336119Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.037350767Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.037386734Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.037418105Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.037422553Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.037431904Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.037444124Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.037473532Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.037511215Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=debian-instance ring=distributor
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.205000196Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.23327806Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.233359312Z caller=module_service.go:82 msg=starting module=query-scheduler
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.233448439Z caller=module_service.go:82 msg=starting module=query-frontend
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.233535262Z caller=module_service.go:82 msg=starting module=querier
Dec 28 19:03:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:33.233592399Z caller=loki.go:542 msg="Loki started" startup_time=221.53535ms
Dec 28 19:03:36 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:36.234530183Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Dec 28 19:03:36 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:36.234562311Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Dec 28 19:03:38 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:38.205546458Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Dec 28 19:03:38 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:38.205606891Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Dec 28 19:03:43 debian-instance loki[6298]: level=info ts=2024-12-28T19:03:43.234053097Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Dec 28 19:04:03 debian-instance loki[6298]: level=info ts=2024-12-28T19:04:03.038235903Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Dec 28 19:04:03 debian-instance loki[6298]: level=info ts=2024-12-28T19:04:03.038254107Z caller=recalculate_owned_streams.go:63 msg="detected ring changes, re-evaluating streams ownership"
Dec 28 19:04:03 debian-instance loki[6298]: level=info ts=2024-12-28T19:04:03.038263535Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Dec 28 19:04:32 debian-instance loki[6298]: level=info ts=2024-12-28T19:04:32.391009558Z caller=roundtrip.go:359 org_id=fake traceID=5cfc274bd61672c6 msg="executing query" type=range query="{job=\"loki.source.journal.read\"}" start=2024-12-28T18:59:32.390059103Z end=2024-12-28T19:04:32.390059103Z start_delta=5m0.00094778s end_delta=947.91µs length=5m0s step=1000 query_hash=1494052604
Dec 28 19:04:32 debian-instance loki[6298]: level=info ts=2024-12-28T19:04:32.391808443Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=false table=index_20085 wait_for_lock=982ns
Dec 28 19:04:32 debian-instance loki[6298]: level=info ts=2024-12-28T19:04:32.391826967Z caller=table_manager.go:204 index-store=tsdb-2024-05-30 msg="downloading all files for table" table=index_20085
Dec 28 19:04:32 debian-instance loki[6298]: ts=2024-12-28T19:04:32.392099763Z caller=spanlogger.go:111 table-name=index_20085 user=fake caller=log.go:168 level=info msg="init index set" duration=140.773µs success=true
Dec 28 19:04:32 debian-instance loki[6298]: ts=2024-12-28T19:04:32.39210635Z caller=spanlogger.go:111 table-name=index_20085 user-id=fake user=fake caller=log.go:168 level=info msg="init index set" duration=94.537µs success=true
Dec 28 19:04:32 debian-instance loki[6298]: ts=2024-12-28T19:04:32.39211983Z caller=spanlogger.go:111 table-name=index_20085 user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=140.773µs
Dec 28 19:04:32 debian-instance loki[6298]: ts=2024-12-28T19:04:32.392120958Z caller=spanlogger.go:111 table-name=index_20085 user-id=fake user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=94.537µs
Dec 28 19:04:32 debian-instance loki[6298]: level=info ts=2024-12-28T19:04:32.392410881Z caller=metrics.go:409 org_id=fake traceID=5cfc274bd61672c6 latency=fast query_type=stats start=2024-12-28T18:59:02Z end=2024-12-28T19:04:32Z start_delta=5m30.392408136s end_delta=392.408326ms length=5m30s duration=716.411µs status=200 query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 total_entries=1
Dec 28 19:04:32 debian-instance loki[6298]: level=info ts=2024-12-28T19:04:32.393814808Z caller=engine.go:263 component=querier org_id=fake traceID=5cfc274bd61672c6 msg="executing query" query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 type=range length=5m0s step=1s
Dec 28 19:04:32 debian-instance loki[6298]: level=info ts=2024-12-28T19:04:32.395792986Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20085 wait_for_lock=802ns
Dec 28 19:04:32 debian-instance loki[6298]: level=info ts=2024-12-28T19:04:32.396110187Z caller=metrics.go:237 component=querier org_id=fake traceID=5cfc274bd61672c6 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.006039592s end_delta=6.039743ms step=1s duration=2.238443ms status=200 limit=2 returned_lines=2 throughput=58MB total_bytes=129kB total_bytes_structured_metadata=9.9kB lines_per_second=554403 total_lines=1241 post_filter_lines=1241 total_entries=2 store_chunks_download_time=0s queue_time=28.363µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=115.229µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=129kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1241 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Dec 28 19:04:32 debian-instance loki[6298]: level=info ts=2024-12-28T19:04:32.397350879Z caller=metrics.go:237 component=frontend org_id=fake traceID=5cfc274bd61672c6 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.007283681s end_delta=7.283821ms step=1s duration=6.224461ms status=200 limit=2 returned_lines=0 throughput=21MB total_bytes=129kB total_bytes_structured_metadata=9.9kB lines_per_second=199374 total_lines=1241 post_filter_lines=1241 total_entries=2 store_chunks_download_time=0s queue_time=28µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=115.229µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=129kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1241 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Dec 28 19:04:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:04:33.030286465Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Dec 28 19:04:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:04:33.037347959Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Dec 28 19:04:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:04:33.037378256Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Dec 28 19:04:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:04:33.378723253Z caller=roundtrip.go:359 org_id=fake traceID=2cc7657846601bfb msg="executing query" type=range query="{job=~\"loki.*|systemd-journal|alloy.*\"}" start=2024-12-28T18:59:32Z end=2024-12-28T19:04:33.37761778Z start_delta=5m1.37872146s end_delta=1.1039ms length=5m1.37761778s step=1000 query_hash=678938088
Dec 28 19:04:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:04:33.379352311Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20085 wait_for_lock=1.342µs
Dec 28 19:04:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:04:33.379645729Z caller=metrics.go:409 org_id=fake traceID=2cc7657846601bfb latency=fast query_type=stats start=2024-12-28T18:59:02Z end=2024-12-28T19:04:33Z start_delta=5m31.379643615s end_delta=379.643785ms length=5m31s duration=419.724µs status=200 query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 total_entries=1
Dec 28 19:04:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:04:33.380463197Z caller=engine.go:263 component=querier org_id=fake traceID=2cc7657846601bfb msg="executing query" query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 type=range length=5m1.37761778s step=1s
Dec 28 19:04:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:04:33.38230143Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20085 wait_for_lock=1.142µs
Dec 28 19:04:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:04:33.382565378Z caller=metrics.go:237 component=querier org_id=fake traceID=2cc7657846601bfb latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m1.37761778s start_delta=5m1.382552183s end_delta=4.934553ms step=1s duration=2.036006ms status=200 limit=10 returned_lines=10 throughput=63MB total_bytes=129kB total_bytes_structured_metadata=9.9kB lines_per_second=609526 total_lines=1241 post_filter_lines=1241 total_entries=10 store_chunks_download_time=0s queue_time=34.43µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=125.082µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=129kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1241 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Dec 28 19:04:33 debian-instance loki[6298]: level=info ts=2024-12-28T19:04:33.383125564Z caller=metrics.go:237 component=frontend org_id=fake traceID=2cc7657846601bfb latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m1.37761778s start_delta=5m1.383115635s end_delta=5.497996ms step=1s duration=4.246108ms status=200 limit=10 returned_lines=0 throughput=30MB total_bytes=129kB total_bytes_structured_metadata=9.9kB lines_per_second=292267 total_lines=1241 post_filter_lines=1241 total_entries=10 store_chunks_download_time=0s queue_time=34µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=125.082µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=129kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1241 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
```
</details>

<details>
<summary><b>ALLOY Logs</b></summary>

```
Dec 28 19:03:33 debian-instance systemd[1]: Started alloy.service - Vendor-agnostic OpenTelemetry Collector distribution with programmable pipelines.
Dec 28 19:03:34 debian-instance alloy[6388]: ts=2024-12-28T19:03:34.032288733Z level=info "boringcrypto enabled"=false
Dec 28 19:03:34 debian-instance alloy[6388]: ts=2024-12-28T19:03:34.028847006Z level=info source=/go/pkg/mod/github.com/!kim!machine!gun/automemlimit@v0.6.0/memlimit/memlimit.go:170 msg="memory is not limited, skipping: %v" package=github.com/KimMachineGun/automemlimit/memlimit !BADKEY="memory is not limited"
Dec 28 19:03:34 debian-instance alloy[6388]: ts=2024-12-28T19:03:34.032357311Z level=info msg="no peer discovery configured: both join and discover peers are empty" service=cluster
Dec 28 19:03:34 debian-instance alloy[6388]: ts=2024-12-28T19:03:34.032365516Z level=info msg="starting complete graph evaluation" controller_path=/ controller_id="" trace_id=4a427203b49cdc3cc0de612e56168fca
Dec 28 19:03:34 debian-instance alloy[6388]: ts=2024-12-28T19:03:34.032377258Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=4a427203b49cdc3cc0de612e56168fca node_id=loki.relabel.journal duration=214.432µs
Dec 28 19:03:34 debian-instance alloy[6388]: ts=2024-12-28T19:03:34.032386836Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=4a427203b49cdc3cc0de612e56168fca node_id=tracing duration=5.58µs
Dec 28 19:03:34 debian-instance alloy[6388]: ts=2024-12-28T19:03:34.032395913Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=4a427203b49cdc3cc0de612e56168fca node_id=livedebugging duration=20.799µs
Dec 28 19:03:34 debian-instance alloy[6388]: ts=2024-12-28T19:03:34.03240475Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=4a427203b49cdc3cc0de612e56168fca node_id=loki.write.localhost duration=612.808µs
Dec 28 19:03:34 debian-instance alloy[6388]: ts=2024-12-28T19:03:34.032413376Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=4a427203b49cdc3cc0de612e56168fca node_id=loki.source.journal.read duration=1.715152ms
Dec 28 19:03:34 debian-instance alloy[6388]: ts=2024-12-28T19:03:34.03242612Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=4a427203b49cdc3cc0de612e56168fca node_id=logging duration=163.987µs
Dec 28 19:03:34 debian-instance alloy[6388]: ts=2024-12-28T19:03:34.032484049Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=4a427203b49cdc3cc0de612e56168fca node_id=remotecfg duration=44.423µs
Dec 28 19:03:34 debian-instance alloy[6388]: ts=2024-12-28T19:03:34.032513013Z level=info msg="applying non-TLS config to HTTP server" service=http
Dec 28 19:03:34 debian-instance alloy[6388]: ts=2024-12-28T19:03:34.032522861Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=4a427203b49cdc3cc0de612e56168fca node_id=http duration=20.669µs
Dec 28 19:03:34 debian-instance alloy[6388]: ts=2024-12-28T19:03:34.032541857Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=4a427203b49cdc3cc0de612e56168fca node_id=ui duration=5.43µs
Dec 28 19:03:34 debian-instance alloy[6388]: ts=2024-12-28T19:03:34.032559831Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=4a427203b49cdc3cc0de612e56168fca node_id=cluster duration=6.111µs
Dec 28 19:03:34 debian-instance alloy[6388]: ts=2024-12-28T19:03:34.032577293Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=4a427203b49cdc3cc0de612e56168fca node_id=otel duration=4.919µs
Dec 28 19:03:34 debian-instance alloy[6388]: ts=2024-12-28T19:03:34.032597361Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=4a427203b49cdc3cc0de612e56168fca node_id=labelstore duration=8.045µs
Dec 28 19:03:34 debian-instance alloy[6388]: ts=2024-12-28T19:03:34.032611247Z level=info msg="finished complete graph evaluation" controller_path=/ controller_id="" trace_id=4a427203b49cdc3cc0de612e56168fca duration=3.003206ms
Dec 28 19:03:34 debian-instance alloy[6388]: ts=2024-12-28T19:03:34.03295712Z level=info msg="scheduling loaded components and services"
Dec 28 19:03:34 debian-instance alloy[6388]: ts=2024-12-28T19:03:34.033144892Z level=info msg="starting cluster node" service=cluster peers_count=0 peers="" advertise_addr=127.0.0.1:12345
Dec 28 19:03:34 debian-instance alloy[6388]: ts=2024-12-28T19:03:34.033387927Z level=info msg="peers changed" service=cluster peers_count=1 peers=debian-instance
Dec 28 19:03:34 debian-instance alloy[6388]: ts=2024-12-28T19:03:34.033716096Z level=info msg="now listening for http traffic" service=http addr=0.0.0.0:12345
```
</details>


## Process Information

<details>
<summary><b>INFLUXD Processes</b></summary>

```
COMMAND  PID     USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
influxd 6137 influxdb  cwd       DIR               0,48      4096 4998764 /
influxd 6137 influxdb  rtd       DIR               0,48      4096 4998764 /
influxd 6137 influxdb  txt       REG               0,48 121321064 4999715 /usr/bin/influxd
influxd 6137 influxdb  mem       REG               8,17           4999919 /var/lib/influxdb/engine/data/80ba3c98b2730cd1/_series/07/0000 (path dev=0,48)
influxd 6137 influxdb  mem       REG               8,17           4999915 /var/lib/influxdb/engine/data/80ba3c98b2730cd1/_series/06/0000 (path dev=0,48)
influxd 6137 influxdb  mem       REG               8,17           4999903 /var/lib/influxdb/engine/data/80ba3c98b2730cd1/_series/05/0000 (path dev=0,48)
influxd 6137 influxdb  mem       REG               8,17           4999887 /var/lib/influxdb/engine/data/80ba3c98b2730cd1/_series/04/0000 (path dev=0,48)
influxd 6137 influxdb  mem       REG               8,17           4999883 /var/lib/influxdb/engine/data/80ba3c98b2730cd1/_series/03/0000 (path dev=0,48)
influxd 6137 influxdb  mem       REG               8,17           4999879 /var/lib/influxdb/engine/data/80ba3c98b2730cd1/_series/02/0000 (path dev=0,48)
influxd 6137 influxdb  mem       REG               8,17           4999875 /var/lib/influxdb/engine/data/80ba3c98b2730cd1/_series/01/0000 (path dev=0,48)
influxd 6137 influxdb  mem       REG               8,17           4999871 /var/lib/influxdb/engine/data/80ba3c98b2730cd1/_series/00/0000 (path dev=0,48)
influxd 6137 influxdb  mem       REG               8,17           4999639 /var/lib/influxdb/influxd.bolt (path dev=0,48)
influxd 6137 influxdb  mem       REG               8,17           4999715 /usr/bin/influxd (path dev=0,48)
influxd 6137 influxdb    0r      CHR                1,3       0t0      47 /dev/null
influxd 6137 influxdb    1u     unix 0xffff9a79067e2a80       0t0  108700 type=STREAM (CONNECTED)
influxd 6137 influxdb    2u     unix 0xffff9a79067e2a80       0t0  108700 type=STREAM (CONNECTED)
influxd 6137 influxdb    3uW     REG               0,48    131072 4999639 /var/lib/influxdb/influxd.bolt
influxd 6137 influxdb    4u  a_inode               0,15         0      59 [eventpoll:5,8,9]
influxd 6137 influxdb    5r     FIFO               0,14       0t0  108022 pipe
influxd 6137 influxdb    6w     FIFO               0,14       0t0  108022 pipe
influxd 6137 influxdb    7u      REG               0,48    122880 4999645 /var/lib/influxdb/influxd.sqlite
influxd 6137 influxdb    8u     IPv6             108739       0t0     TCP *:8086 (LISTEN)
influxd 6137 influxdb    9u     IPv6             111917       0t0     TCP localhost:8086->localhost:34124 (ESTABLISHED)
influxd 6137 influxdb   10w      REG               0,48   4194304 4999871 /var/lib/influxdb/engine/data/80ba3c98b2730cd1/_series/00/0000
influxd 6137 influxdb   11w      REG               0,48   4194304 4999875 /var/lib/influxdb/engine/data/80ba3c98b2730cd1/_series/01/0000
influxd 6137 influxdb   12w      REG               0,48   4194304 4999879 /var/lib/influxdb/engine/data/80ba3c98b2730cd1/_series/02/0000
influxd 6137 influxdb   13w      REG               0,48   4194304 4999883 /var/lib/influxdb/engine/data/80ba3c98b2730cd1/_series/03/0000
influxd 6137 influxdb   14w      REG               0,48   4194304 4999887 /var/lib/influxdb/engine/data/80ba3c98b2730cd1/_series/04/0000
influxd 6137 influxdb   15w      REG               0,48   4194304 4999903 /var/lib/influxdb/engine/data/80ba3c98b2730cd1/_series/05/0000
influxd 6137 influxdb   16w      REG               0,48   4194304 4999915 /var/lib/influxdb/engine/data/80ba3c98b2730cd1/_series/06/0000
influxd 6137 influxdb   17w      REG               0,48   4194304 4999919 /var/lib/influxdb/engine/data/80ba3c98b2730cd1/_series/07/0000
influxd 6137 influxdb   18w      REG               0,48       117 4999926 /var/lib/influxdb/engine/data/80ba3c98b2730cd1/autogen/1/index/0/L0-00000001.tsl
influxd 6137 influxdb   19w      REG               0,48       117 4999925 /var/lib/influxdb/engine/data/80ba3c98b2730cd1/autogen/1/index/1/L0-00000001.tsl
influxd 6137 influxdb   20w      REG               0,48        81 4999944 /var/lib/influxdb/engine/data/80ba3c98b2730cd1/autogen/1/index/4/L0-00000001.tsl
influxd 6137 influxdb   21w      REG               0,48       117 4999942 /var/lib/influxdb/engine/data/80ba3c98b2730cd1/autogen/1/index/5/L0-00000001.tsl
influxd 6137 influxdb   22w      REG               0,48        36 4999929 /var/lib/influxdb/engine/data/80ba3c98b2730cd1/autogen/1/index/2/L0-00000001.tsl
influxd 6137 influxdb   23w      REG               0,48        72 4999938 /var/lib/influxdb/engine/data/80ba3c98b2730cd1/autogen/1/index/6/L0-00000001.tsl
influxd 6137 influxdb   24w      REG               0,48        27 4999932 /var/lib/influxdb/engine/data/80ba3c98b2730cd1/autogen/1/index/3/L0-00000001.tsl
influxd 6137 influxdb   25w      REG               0,48        72 4999939 /var/lib/influxdb/engine/data/80ba3c98b2730cd1/autogen/1/index/7/L0-00000001.tsl
influxd 6137 influxdb   26u      REG               0,48     87287 4999949 /var/lib/influxdb/engine/wal/80ba3c98b2730cd1/autogen/1/_00001.wal
```
</details>

<details>
<summary><b>TELEGRAF Processes</b></summary>

```
COMMAND   PID     USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
telegraf 6221 telegraf  cwd       DIR               0,48      4096 4998764 /
telegraf 6221 telegraf  rtd       DIR               0,48      4096 4998764 /
telegraf 6221 telegraf  txt       REG               0,48 268763288 4999764 /usr/bin/telegraf
telegraf 6221 telegraf  mem       REG               8,17           4999764 /usr/bin/telegraf (path dev=0,48)
telegraf 6221 telegraf    0r      CHR                1,3       0t0      47 /dev/null
telegraf 6221 telegraf    1u     unix 0xffff9a7856bcea40       0t0  109940 type=STREAM (CONNECTED)
telegraf 6221 telegraf    2u     unix 0xffff9a7856bcea40       0t0  109940 type=STREAM (CONNECTED)
telegraf 6221 telegraf    3u     unix 0xffff9a7856bcc400       0t0  109945 type=DGRAM (CONNECTED)
telegraf 6221 telegraf    4u  a_inode               0,15         0      59 [eventpoll:3,5,15]
telegraf 6221 telegraf    5u  a_inode               0,15         0      59 [eventfd:14]
telegraf 6221 telegraf    6u  a_inode               0,15         0      59 [pidfd:1]
telegraf 6221 telegraf    7u  a_inode               0,15         0      59 [pidfd:28]
telegraf 6221 telegraf    8u  a_inode               0,15         0      59 [pidfd]
telegraf 6221 telegraf    9u  a_inode               0,15         0      59 [pidfd:6137]
telegraf 6221 telegraf   10u  a_inode               0,15         0      59 [pidfd]
telegraf 6221 telegraf   11u  a_inode               0,15         0      59 [pidfd]
telegraf 6221 telegraf   12u  a_inode               0,15         0      59 [pidfd]
telegraf 6221 telegraf   13u  a_inode               0,15         0      59 [pidfd]
telegraf 6221 telegraf   14u  a_inode               0,15         0      59 [pidfd:6221]
telegraf 6221 telegraf   15u     IPv4             113796       0t0     TCP localhost:34124->localhost:8086 (ESTABLISHED)
```
</details>

<details>
<summary><b>LOKI Processes</b></summary>

```
COMMAND  PID USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
loki    6298 loki  cwd       DIR               0,48      4096 4998764 /
loki    6298 loki  rtd       DIR               0,48      4096 4998764 /
loki    6298 loki  txt       REG               0,48 102408344 4999816 /usr/bin/loki
loki    6298 loki  mem       REG               8,17           4999816 /usr/bin/loki (path dev=0,48)
loki    6298 loki    0r      CHR                1,3       0t0      47 /dev/null
loki    6298 loki    1u     unix 0xffff9a78b5556e80       0t0  110401 type=STREAM (CONNECTED)
loki    6298 loki    2u     unix 0xffff9a78b5556e80       0t0  110401 type=STREAM (CONNECTED)
loki    6298 loki    3u     unix 0xffff9a78b5551dc0       0t0  110404 @c7395 type=DGRAM (UNCONNECTED)
loki    6298 loki    4u  a_inode               0,15         0      59 [eventpoll:3,5,6,7,8,9,10,13,14,15,16,17,18,19,20,21,22,25,26,27,28]
loki    6298 loki    5u  a_inode               0,15         0      59 [eventfd:13]
loki    6298 loki    6u     IPv4             112089       0t0     UDP localhost:43602->localhost:6831 
loki    6298 loki    7u     unix 0xffff9a78b55572c0       0t0  110406 type=DGRAM (CONNECTED)
loki    6298 loki    8u     IPv6             114157       0t0     TCP *:3100 (LISTEN)
loki    6298 loki    9u     IPv6             114158       0t0     TCP *:9095 (LISTEN)
loki    6298 loki   10u     IPv4             112093       0t0     TCP localhost:52644->localhost:9095 (ESTABLISHED)
loki    6298 loki   11w      REG               8,17         0    7103 /tmp/loki/tsdb-shipper-active/wal/filesystem_2024-05-30/1735412613/00000000
loki    6298 loki   12w      REG               8,17    169546    7105 /tmp/loki/wal/00000001
loki    6298 loki   13u     IPv6             114194       0t0     TCP localhost:9095->localhost:52644 (ESTABLISHED)
loki    6298 loki   14u     IPv4             115003       0t0     TCP localhost:52656->localhost:9095 (ESTABLISHED)
loki    6298 loki   15u     IPv6             115924       0t0     TCP localhost:9095->localhost:52656 (ESTABLISHED)
loki    6298 loki   16u     IPv6             116281       0t0     TCP localhost:3100->localhost:43592 (ESTABLISHED)
loki    6298 loki   17u     IPv4             115259       0t0     TCP localhost:52664->localhost:9095 (ESTABLISHED)
loki    6298 loki   18u     IPv6             115260       0t0     TCP localhost:9095->localhost:52664 (ESTABLISHED)
loki    6298 loki   19u     IPv4             115651       0t0     TCP localhost:52668->localhost:9095 (ESTABLISHED)
loki    6298 loki   20u     IPv6             116521       0t0     TCP localhost:9095->localhost:52668 (ESTABLISHED)
loki    6298 loki   21u     IPv4             121210       0t0     TCP localhost:47638->localhost:9095 (ESTABLISHED)
loki    6298 loki   22u     IPv6             120303       0t0     TCP localhost:9095->localhost:47638 (ESTABLISHED)
loki    6298 loki   23u  a_inode               0,15         0      59 [pidfd:6298]
loki    6298 loki   25u     IPv4             161200       0t0     TCP debian-instance:57346->debian-instance:9095 (ESTABLISHED)
loki    6298 loki   26u     IPv6             160190       0t0     TCP debian-instance:9095->debian-instance:57346 (ESTABLISHED)
loki    6298 loki   27u     IPv4             161201       0t0     TCP localhost:55492->localhost:9095 (ESTABLISHED)
loki    6298 loki   28u     IPv6             161844       0t0     TCP localhost:9095->localhost:55492 (ESTABLISHED)
```
</details>

<details>
<summary><b>ALLOY Processes</b></summary>

```
COMMAND  PID  USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
alloy   6388 alloy  cwd       DIR               0,48      4096 4999709 /var/lib/alloy
alloy   6388 alloy  rtd       DIR               0,48      4096 4998764 /
alloy   6388 alloy  txt       REG               0,48 303806752 4999832 /usr/bin/alloy
alloy   6388 alloy  mem       REG               8,17           4999832 /usr/bin/alloy (path dev=0,48)
alloy   6388 alloy  mem       REG               8,17           4998815 /var/log/journal/7eb46eab1a2a4a4da8901052d3797a9a/system.journal (path dev=0,48)
alloy   6388 alloy  mem       REG               8,17           4487081 /usr/lib/x86_64-linux-gnu/libgpg-error.so.0.33.1 (path dev=0,48)
alloy   6388 alloy  mem       REG               8,17           4487087 /usr/lib/x86_64-linux-gnu/liblz4.so.1.9.4 (path dev=0,48)
alloy   6388 alloy  mem       REG               8,17           4487152 /usr/lib/x86_64-linux-gnu/libzstd.so.1.5.4 (path dev=0,48)
alloy   6388 alloy  mem       REG               8,17           4487089 /usr/lib/x86_64-linux-gnu/liblzma.so.5.4.1 (path dev=0,48)
alloy   6388 alloy  mem       REG               8,17           4487075 /usr/lib/x86_64-linux-gnu/libgcrypt.so.20.4.1 (path dev=0,48)
alloy   6388 alloy  mem       REG               8,17           4487132 /usr/lib/x86_64-linux-gnu/libsystemd.so.0.35.0 (path dev=0,48)
alloy   6388 alloy  mem       REG               8,17           4487056 /usr/lib/x86_64-linux-gnu/libcap.so.2.66 (path dev=0,48)
alloy   6388 alloy  mem       REG               8,17           4487051 /usr/lib/x86_64-linux-gnu/libc.so.6 (path dev=0,48)
alloy   6388 alloy  mem       REG               8,17           4487064 /usr/lib/x86_64-linux-gnu/libdl.so.2 (path dev=0,48)
alloy   6388 alloy  mem       REG               8,17           4487117 /usr/lib/x86_64-linux-gnu/libpthread.so.0 (path dev=0,48)
alloy   6388 alloy  mem       REG               8,17           4487033 /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2 (path dev=0,48)
alloy   6388 alloy    0r      CHR                1,3       0t0      47 /dev/null
alloy   6388 alloy    1u     unix 0xffff9a78561ed500       0t0  112266 type=STREAM (CONNECTED)
alloy   6388 alloy    2u     unix 0xffff9a78561ed500       0t0  112266 type=STREAM (CONNECTED)
alloy   6388 alloy    3u     IPv6             112279       0t0     TCP *:12345 (LISTEN)
alloy   6388 alloy    4u  a_inode               0,15         0      59 [eventpoll:3,5,9]
alloy   6388 alloy    5r     FIFO               0,14       0t0  112271 pipe
alloy   6388 alloy    6w     FIFO               0,14       0t0  112271 pipe
alloy   6388 alloy    7r  a_inode               0,15         0      59 inotify
alloy   6388 alloy    8r      REG               0,48   8388608 4998815 /var/log/journal/7eb46eab1a2a4a4da8901052d3797a9a/system.journal
alloy   6388 alloy    9u     IPv4             115258       0t0     TCP localhost:43592->localhost:3100 (ESTABLISHED)
```
</details>

