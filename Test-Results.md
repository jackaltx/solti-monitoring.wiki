# Test Results: 2025-01-22T03:29:16Z

## Environment
- **OS:** Rocky 9.5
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
Jan 22 03:25:53 uut-ct1 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 03:25:55 uut-ct1 systemd[1]: Starting InfluxDB is an open-source, distributed, time series database...
Jan 22 03:25:55 uut-ct1 influxd-systemd-start.sh[985]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 03:25:55 uut-ct1 influxd-systemd-start.sh[984]: ts=2025-01-22T03:25:55.858886Z lvl=info msg="Welcome to InfluxDB" log_id=0uF0Zq4W000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Jan 22 03:25:55 uut-ct1 influxd-systemd-start.sh[984]: ts=2025-01-22T03:25:55.863612Z lvl=info msg="Resources opened" log_id=0uF0Zq4W000 service=bolt path=/var/lib/influxdb/influxd.bolt
Jan 22 03:25:55 uut-ct1 influxd-systemd-start.sh[984]: ts=2025-01-22T03:25:55.863687Z lvl=info msg="Resources opened" log_id=0uF0Zq4W000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Jan 22 03:25:55 uut-ct1 influxd-systemd-start.sh[984]: ts=2025-01-22T03:25:55.864318Z lvl=info msg="Bringing up metadata migrations" log_id=0uF0Zq4W000 service="KV migrations" migration_count=20
Jan 22 03:25:55 uut-ct1 influxd-systemd-start.sh[999]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 03:25:55 uut-ct1 influxd-systemd-start.sh[984]: ts=2025-01-22T03:25:55.947430Z lvl=info msg="Bringing up metadata migrations" log_id=0uF0Zq4W000 service="SQL migrations" migration_count=8
Jan 22 03:25:55 uut-ct1 influxd-systemd-start.sh[1010]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 03:25:55 uut-ct1 influxd-systemd-start.sh[983]: InfluxDB API at http://0.0.0.0:8086/ready unavailable after 1 attempts...
Jan 22 03:25:55 uut-ct1 influxd-systemd-start.sh[984]: ts=2025-01-22T03:25:55.983226Z lvl=info msg="Using data dir" log_id=0uF0Zq4W000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Jan 22 03:25:55 uut-ct1 influxd-systemd-start.sh[984]: ts=2025-01-22T03:25:55.983434Z lvl=info msg="Compaction settings" log_id=0uF0Zq4W000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Jan 22 03:25:55 uut-ct1 influxd-systemd-start.sh[984]: ts=2025-01-22T03:25:55.983452Z lvl=info msg="Open store (start)" log_id=0uF0Zq4W000 service=storage-engine service=store op_name=tsdb_open op_event=start
Jan 22 03:25:55 uut-ct1 influxd-systemd-start.sh[984]: ts=2025-01-22T03:25:55.983523Z lvl=info msg="Open store (end)" log_id=0uF0Zq4W000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.072ms
Jan 22 03:25:55 uut-ct1 influxd-systemd-start.sh[984]: ts=2025-01-22T03:25:55.983555Z lvl=info msg="Starting retention policy enforcement service" log_id=0uF0Zq4W000 service=retention check_interval=30m
Jan 22 03:25:55 uut-ct1 influxd-systemd-start.sh[984]: ts=2025-01-22T03:25:55.983570Z lvl=info msg="Starting precreation service" log_id=0uF0Zq4W000 service=shard-precreation check_interval=10m advance_period=30m
Jan 22 03:25:55 uut-ct1 influxd-systemd-start.sh[984]: ts=2025-01-22T03:25:55.984402Z lvl=info msg="Starting query controller" log_id=0uF0Zq4W000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Jan 22 03:25:55 uut-ct1 influxd-systemd-start.sh[984]: ts=2025-01-22T03:25:55.986039Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0uF0Zq4W000 max_select_point=0 max_select_series=0 max_select_buckets=0
Jan 22 03:25:55 uut-ct1 influxd-systemd-start.sh[984]: ts=2025-01-22T03:25:55.990923Z lvl=info msg=Listening log_id=0uF0Zq4W000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Jan 22 03:25:56 uut-ct1 influxd-systemd-start.sh[983]: InfluxDB started
Jan 22 03:25:56 uut-ct1 systemd[1]: Started InfluxDB is an open-source, distributed, time series database.
Jan 22 03:26:20 uut-ct1 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 03:26:20 uut-ct1 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 03:26:20 uut-ct1 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 03:26:21 uut-ct1 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 03:27:23 uut-ct1 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 03:27:23 uut-ct1 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 03:27:23 uut-ct1 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 03:27:24 uut-ct1 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 03:27:24 uut-ct1 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 03:27:45 uut-ct1 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 03:27:57 uut-ct1 systemd[1]: Stopping InfluxDB is an open-source, distributed, time series database...
Jan 22 03:27:57 uut-ct1 systemd[1]: influxdb.service: Deactivated successfully.
Jan 22 03:27:57 uut-ct1 systemd[1]: Stopped InfluxDB is an open-source, distributed, time series database.
Jan 22 03:27:57 uut-ct1 systemd[1]: Starting InfluxDB is an open-source, distributed, time series database...
Jan 22 03:27:57 uut-ct1 influxd-systemd-start.sh[3745]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 03:27:57 uut-ct1 influxd-systemd-start.sh[3744]: ts=2025-01-22T03:27:57.998301Z lvl=info msg="Welcome to InfluxDB" log_id=0uF0gIBW000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Jan 22 03:27:57 uut-ct1 influxd-systemd-start.sh[3744]: ts=2025-01-22T03:27:57.999424Z lvl=info msg="Resources opened" log_id=0uF0gIBW000 service=bolt path=/var/lib/influxdb/influxd.bolt
Jan 22 03:27:57 uut-ct1 influxd-systemd-start.sh[3744]: ts=2025-01-22T03:27:57.999508Z lvl=info msg="Resources opened" log_id=0uF0gIBW000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Jan 22 03:27:58 uut-ct1 influxd-systemd-start.sh[3744]: ts=2025-01-22T03:27:58.002240Z lvl=info msg="Checking InfluxDB metadata for prior version." log_id=0uF0gIBW000 bolt_path=/var/lib/influxdb/influxd.bolt
Jan 22 03:27:58 uut-ct1 influxd-systemd-start.sh[3744]: ts=2025-01-22T03:27:58.002419Z lvl=info msg="Using data dir" log_id=0uF0gIBW000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Jan 22 03:27:58 uut-ct1 influxd-systemd-start.sh[3744]: ts=2025-01-22T03:27:58.002448Z lvl=info msg="Compaction settings" log_id=0uF0gIBW000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Jan 22 03:27:58 uut-ct1 influxd-systemd-start.sh[3744]: ts=2025-01-22T03:27:58.002457Z lvl=info msg="Open store (start)" log_id=0uF0gIBW000 service=storage-engine service=store op_name=tsdb_open op_event=start
Jan 22 03:27:58 uut-ct1 influxd-systemd-start.sh[3744]: ts=2025-01-22T03:27:58.002536Z lvl=info msg="Open store (end)" log_id=0uF0gIBW000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.081ms
Jan 22 03:27:58 uut-ct1 influxd-systemd-start.sh[3744]: ts=2025-01-22T03:27:58.002561Z lvl=info msg="Starting retention policy enforcement service" log_id=0uF0gIBW000 service=retention check_interval=30m
Jan 22 03:27:58 uut-ct1 influxd-systemd-start.sh[3744]: ts=2025-01-22T03:27:58.002572Z lvl=info msg="Starting precreation service" log_id=0uF0gIBW000 service=shard-precreation check_interval=10m advance_period=30m
Jan 22 03:27:58 uut-ct1 influxd-systemd-start.sh[3744]: ts=2025-01-22T03:27:58.003195Z lvl=info msg="Starting query controller" log_id=0uF0gIBW000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Jan 22 03:27:58 uut-ct1 influxd-systemd-start.sh[3744]: ts=2025-01-22T03:27:58.004978Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0uF0gIBW000 max_select_point=0 max_select_series=0 max_select_buckets=0
Jan 22 03:27:58 uut-ct1 influxd-systemd-start.sh[3744]: ts=2025-01-22T03:27:58.011413Z lvl=info msg=Listening log_id=0uF0gIBW000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Jan 22 03:27:58 uut-ct1 influxd-systemd-start.sh[3758]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 03:27:58 uut-ct1 influxd-systemd-start.sh[3768]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 03:27:58 uut-ct1 influxd-systemd-start.sh[3743]: InfluxDB started
Jan 22 03:27:58 uut-ct1 systemd[1]: Started InfluxDB is an open-source, distributed, time series database.
Jan 22 03:27:59 uut-ct1 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 03:28:08 uut-ct1 influxd-systemd-start.sh[3744]: ts=2025-01-22T03:28:08.860172Z lvl=info msg="index opened with 8 partitions" log_id=0uF0gIBW000 service=storage-engine index=tsi
Jan 22 03:28:08 uut-ct1 influxd-systemd-start.sh[3744]: ts=2025-01-22T03:28:08.860420Z lvl=info msg="loading changes (start)" log_id=0uF0gIBW000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/04e90d217eb67fda/autogen/1/fields.idxl op_event=start
Jan 22 03:28:08 uut-ct1 influxd-systemd-start.sh[3744]: ts=2025-01-22T03:28:08.860448Z lvl=info msg="loading changes (end)" log_id=0uF0gIBW000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/04e90d217eb67fda/autogen/1/fields.idxl op_event=end op_elapsed=0.036ms
Jan 22 03:28:08 uut-ct1 influxd-systemd-start.sh[3744]: ts=2025-01-22T03:28:08.862041Z lvl=info msg="Reindexing TSM data" log_id=0uF0gIBW000 service=storage-engine engine=tsm1 db_shard_id=1
Jan 22 03:28:08 uut-ct1 influxd-systemd-start.sh[3744]: ts=2025-01-22T03:28:08.862075Z lvl=info msg="Reindexing WAL data" log_id=0uF0gIBW000 service=storage-engine engine=tsm1 db_shard_id=1
Jan 22 03:28:08 uut-ct1 influxd-systemd-start.sh[3744]: ts=2025-01-22T03:28:08.871726Z lvl=info msg="saving field index changes (start)" log_id=0uF0gIBW000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 22 03:28:08 uut-ct1 influxd-systemd-start.sh[3744]: ts=2025-01-22T03:28:08.873298Z lvl=info msg="saving field index changes (end)" log_id=0uF0gIBW000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=1.594ms
Jan 22 03:28:18 uut-ct1 influxd-systemd-start.sh[3744]: ts=2025-01-22T03:28:18.848849Z lvl=info msg="saving field index changes (start)" log_id=0uF0gIBW000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 22 03:28:18 uut-ct1 influxd-systemd-start.sh[3744]: ts=2025-01-22T03:28:18.851031Z lvl=info msg="saving field index changes (end)" log_id=0uF0gIBW000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=2.195ms
Jan 22 03:28:20 uut-ct1 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 03:28:20 uut-ct1 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 03:28:38 uut-ct1 influxd-systemd-start.sh[3744]: ts=2025-01-22T03:28:38.846994Z lvl=info msg="saving field index changes (start)" log_id=0uF0gIBW000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 22 03:28:38 uut-ct1 influxd-systemd-start.sh[3744]: ts=2025-01-22T03:28:38.847856Z lvl=info msg="saving field index changes (end)" log_id=0uF0gIBW000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.867ms
```
</details>

<details>
<summary><b>TELEGRAF Logs</b></summary>

```
Jan 22 03:26:20 uut-ct1 systemd[1]: /usr/lib/systemd/system/telegraf.service:12: Unknown key name 'ImportCredential' in section 'Service', ignoring.
Jan 22 03:26:20 uut-ct1 systemd[1]: /usr/lib/systemd/system/telegraf.service:12: Unknown key name 'ImportCredential' in section 'Service', ignoring.
Jan 22 03:26:20 uut-ct1 systemd[1]: /usr/lib/systemd/system/telegraf.service:12: Unknown key name 'ImportCredential' in section 'Service', ignoring.
Jan 22 03:26:21 uut-ct1 systemd[1]: /usr/lib/systemd/system/telegraf.service:12: Unknown key name 'ImportCredential' in section 'Service', ignoring.
Jan 22 03:27:23 uut-ct1 systemd[1]: /usr/lib/systemd/system/telegraf.service:12: Unknown key name 'ImportCredential' in section 'Service', ignoring.
Jan 22 03:27:23 uut-ct1 systemd[1]: /usr/lib/systemd/system/telegraf.service:12: Unknown key name 'ImportCredential' in section 'Service', ignoring.
Jan 22 03:27:23 uut-ct1 systemd[1]: /usr/lib/systemd/system/telegraf.service:12: Unknown key name 'ImportCredential' in section 'Service', ignoring.
Jan 22 03:27:24 uut-ct1 systemd[1]: /usr/lib/systemd/system/telegraf.service:12: Unknown key name 'ImportCredential' in section 'Service', ignoring.
Jan 22 03:27:24 uut-ct1 systemd[1]: /usr/lib/systemd/system/telegraf.service:12: Unknown key name 'ImportCredential' in section 'Service', ignoring.
Jan 22 03:27:45 uut-ct1 systemd[1]: /usr/lib/systemd/system/telegraf.service:12: Unknown key name 'ImportCredential' in section 'Service', ignoring.
Jan 22 03:27:58 uut-ct1 systemd[1]: Starting Telegraf...
Jan 22 03:27:58 uut-ct1 telegraf[3820]: 2025-01-22T03:27:58Z I! Loading config: /etc/telegraf/telegraf.conf
Jan 22 03:27:58 uut-ct1 telegraf[3820]: 2025-01-22T03:27:58Z I! Loading config: /etc/telegraf/telegraf.d/inputs.conf
Jan 22 03:27:58 uut-ct1 telegraf[3820]: 2025-01-22T03:27:58Z I! Loading config: /etc/telegraf/telegraf.d/output-localhost.conf
Jan 22 03:27:58 uut-ct1 telegraf[3820]: 2025-01-22T03:27:58Z I! Starting Telegraf 1.33.1 brought to you by InfluxData the makers of InfluxDB
Jan 22 03:27:58 uut-ct1 telegraf[3820]: 2025-01-22T03:27:58Z I! Available plugins: 236 inputs, 9 aggregators, 33 processors, 26 parsers, 63 outputs, 6 secret-stores
Jan 22 03:27:58 uut-ct1 telegraf[3820]: 2025-01-22T03:27:58Z I! Loaded inputs: cpu (2x) disk (2x) diskio (2x) interrupts kernel (2x) linux_sysctl_fs mem (2x) net netstat nstat processes (2x) swap (2x) system (2x)
Jan 22 03:27:58 uut-ct1 telegraf[3820]: 2025-01-22T03:27:58Z I! Loaded aggregators:
Jan 22 03:27:58 uut-ct1 telegraf[3820]: 2025-01-22T03:27:58Z I! Loaded processors:
Jan 22 03:27:58 uut-ct1 telegraf[3820]: 2025-01-22T03:27:58Z I! Loaded secretstores:
Jan 22 03:27:58 uut-ct1 telegraf[3820]: 2025-01-22T03:27:58Z I! Loaded outputs: influxdb_v2
Jan 22 03:27:58 uut-ct1 telegraf[3820]: 2025-01-22T03:27:58Z I! Tags enabled: host=uut-ct1
Jan 22 03:27:58 uut-ct1 telegraf[3820]: 2025-01-22T03:27:58Z I! [agent] Config: Interval:10s, Quiet:false, Hostname:"uut-ct1", Flush Interval:10s
Jan 22 03:27:58 uut-ct1 telegraf[3820]: 2025-01-22T03:27:58Z W! [agent] The default value of 'skip_processors_after_aggregators' will change to 'true' with Telegraf v1.40.0! If you need the current default behavior, please explicitly set the option to 'false'!
Jan 22 03:27:58 uut-ct1 telegraf[3820]: 2025-01-22T03:27:58Z W! DeprecationWarning: Value "false" for option "ignore_protocol_stats" of plugin "inputs.net" deprecated since version 1.27.3 and will be removed in 1.36.0: use the 'inputs.nstat' plugin instead for protocol stats
Jan 22 03:27:58 uut-ct1 systemd[1]: Started Telegraf.
Jan 22 03:27:59 uut-ct1 systemd[1]: /usr/lib/systemd/system/telegraf.service:12: Unknown key name 'ImportCredential' in section 'Service', ignoring.
Jan 22 03:28:00 uut-ct1 telegraf[3820]: 2025-01-22T03:28:00Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Jan 22 03:28:00 uut-ct1 telegraf[3820]: 2025-01-22T03:28:00Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Jan 22 03:28:00 uut-ct1 telegraf[3820]: 2025-01-22T03:28:00Z W! [inputs.diskio] Unable to gather disk name for "sdb14": error reading /dev/.udev/db/block:sdb14: stat /dev/.udev/db/block:sdb14: no such file or directory
Jan 22 03:28:00 uut-ct1 telegraf[3820]: 2025-01-22T03:28:00Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Jan 22 03:28:00 uut-ct1 telegraf[3820]: 2025-01-22T03:28:00Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Jan 22 03:28:00 uut-ct1 telegraf[3820]: 2025-01-22T03:28:00Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Jan 22 03:28:00 uut-ct1 telegraf[3820]: 2025-01-22T03:28:00Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Jan 22 03:28:00 uut-ct1 telegraf[3820]: 2025-01-22T03:28:00Z W! [inputs.diskio] Unable to gather disk name for "sdb15": error reading /dev/.udev/db/block:sdb15: stat /dev/.udev/db/block:sdb15: no such file or directory
Jan 22 03:28:00 uut-ct1 telegraf[3820]: 2025-01-22T03:28:00Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Jan 22 03:28:00 uut-ct1 telegraf[3820]: 2025-01-22T03:28:00Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Jan 22 03:28:00 uut-ct1 telegraf[3820]: 2025-01-22T03:28:00Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Jan 22 03:28:00 uut-ct1 telegraf[3820]: 2025-01-22T03:28:00Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Jan 22 03:28:00 uut-ct1 telegraf[3820]: 2025-01-22T03:28:00Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Jan 22 03:28:00 uut-ct1 telegraf[3820]: 2025-01-22T03:28:00Z W! [inputs.diskio] Unable to gather disk name for "sdb14": error reading /dev/.udev/db/block:sdb14: stat /dev/.udev/db/block:sdb14: no such file or directory
Jan 22 03:28:00 uut-ct1 telegraf[3820]: 2025-01-22T03:28:00Z W! [inputs.diskio] Unable to gather disk name for "sdb15": error reading /dev/.udev/db/block:sdb15: stat /dev/.udev/db/block:sdb15: no such file or directory
Jan 22 03:28:00 uut-ct1 telegraf[3820]: 2025-01-22T03:28:00Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Jan 22 03:28:00 uut-ct1 telegraf[3820]: 2025-01-22T03:28:00Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Jan 22 03:28:00 uut-ct1 telegraf[3820]: 2025-01-22T03:28:00Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Jan 22 03:28:00 uut-ct1 telegraf[3820]: 2025-01-22T03:28:00Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Jan 22 03:28:00 uut-ct1 telegraf[3820]: 2025-01-22T03:28:00Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Jan 22 03:28:20 uut-ct1 systemd[1]: /usr/lib/systemd/system/telegraf.service:12: Unknown key name 'ImportCredential' in section 'Service', ignoring.
Jan 22 03:28:20 uut-ct1 systemd[1]: /usr/lib/systemd/system/telegraf.service:12: Unknown key name 'ImportCredential' in section 'Service', ignoring.
```
</details>

<details>
<summary><b>LOKI Logs</b></summary>

```
Jan 22 03:27:24 uut-ct1 systemd[1]: Started Loki service.
Jan 22 03:27:24 uut-ct1 loki[2947]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 22 03:27:24 uut-ct1 loki[2947]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 22 03:27:24 uut-ct1 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 03:27:24 uut-ct1 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 03:27:26 uut-ct1 systemd[1]: loki.service: Scheduled restart job, restart counter is at 1.
Jan 22 03:27:26 uut-ct1 systemd[1]: Stopped Loki service.
Jan 22 03:27:26 uut-ct1 systemd[1]: Started Loki service.
Jan 22 03:27:26 uut-ct1 loki[2975]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 22 03:27:26 uut-ct1 loki[2975]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 22 03:27:26 uut-ct1 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 03:27:26 uut-ct1 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 03:27:28 uut-ct1 systemd[1]: loki.service: Scheduled restart job, restart counter is at 2.
Jan 22 03:27:28 uut-ct1 systemd[1]: Stopped Loki service.
Jan 22 03:27:28 uut-ct1 systemd[1]: Started Loki service.
Jan 22 03:27:28 uut-ct1 loki[2982]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 22 03:27:28 uut-ct1 loki[2982]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 22 03:27:28 uut-ct1 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 03:27:28 uut-ct1 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 03:27:30 uut-ct1 systemd[1]: loki.service: Scheduled restart job, restart counter is at 3.
Jan 22 03:27:30 uut-ct1 systemd[1]: Stopped Loki service.
Jan 22 03:27:30 uut-ct1 systemd[1]: Started Loki service.
Jan 22 03:27:30 uut-ct1 loki[2989]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 22 03:27:30 uut-ct1 loki[2989]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 22 03:27:30 uut-ct1 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 03:27:30 uut-ct1 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 03:27:33 uut-ct1 systemd[1]: loki.service: Scheduled restart job, restart counter is at 4.
Jan 22 03:27:33 uut-ct1 systemd[1]: Stopped Loki service.
Jan 22 03:27:33 uut-ct1 systemd[1]: Started Loki service.
Jan 22 03:27:33 uut-ct1 loki[2996]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 22 03:27:33 uut-ct1 loki[2996]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 22 03:27:33 uut-ct1 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 03:27:33 uut-ct1 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 03:27:35 uut-ct1 systemd[1]: loki.service: Scheduled restart job, restart counter is at 5.
Jan 22 03:27:35 uut-ct1 systemd[1]: Stopped Loki service.
Jan 22 03:27:35 uut-ct1 systemd[1]: Started Loki service.
Jan 22 03:27:35 uut-ct1 loki[3004]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 22 03:27:35 uut-ct1 loki[3004]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 22 03:27:35 uut-ct1 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 03:27:35 uut-ct1 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 03:27:37 uut-ct1 systemd[1]: loki.service: Scheduled restart job, restart counter is at 6.
Jan 22 03:27:37 uut-ct1 systemd[1]: Stopped Loki service.
Jan 22 03:27:37 uut-ct1 systemd[1]: Started Loki service.
Jan 22 03:27:37 uut-ct1 loki[3208]: mkdir /var/lib/loki: permission denied
Jan 22 03:27:37 uut-ct1 loki[3208]: error initialising module: ruler-storage
Jan 22 03:27:37 uut-ct1 loki[3208]: github.com/grafana/dskit/modules.(*Manager).initModule
Jan 22 03:27:37 uut-ct1 loki[3208]:         /src/loki/vendor/github.com/grafana/dskit/modules/modules.go:138
Jan 22 03:27:37 uut-ct1 loki[3208]: github.com/grafana/dskit/modules.(*Manager).InitModuleServices
Jan 22 03:27:37 uut-ct1 loki[3208]:         /src/loki/vendor/github.com/grafana/dskit/modules/modules.go:108
Jan 22 03:27:37 uut-ct1 loki[3208]: github.com/grafana/loki/v3/pkg/loki.(*Loki).Run
Jan 22 03:27:37 uut-ct1 loki[3208]:         /src/loki/pkg/loki/loki.go:492
Jan 22 03:27:37 uut-ct1 loki[3208]: main.main
Jan 22 03:27:37 uut-ct1 loki[3208]:         /src/loki/cmd/loki/main.go:129
Jan 22 03:27:37 uut-ct1 loki[3208]: runtime.main
Jan 22 03:27:37 uut-ct1 loki[3208]:         /usr/local/go/src/runtime/proc.go:272
Jan 22 03:27:37 uut-ct1 loki[3208]: runtime.goexit
Jan 22 03:27:37 uut-ct1 loki[3208]:         /usr/local/go/src/runtime/asm_amd64.s:1700
Jan 22 03:27:37 uut-ct1 loki[3208]: level=info ts=2025-01-22T03:27:37.589412442Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 22 03:27:37 uut-ct1 loki[3208]: level=info ts=2025-01-22T03:27:37.589668831Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 22 03:27:37 uut-ct1 loki[3208]: level=error ts=2025-01-22T03:27:37.589926093Z caller=log.go:216 msg="error running loki" err="mkdir /var/lib/loki: permission denied\nerror initialising module: ruler-storage\ngithub.com/grafana/dskit/modules.(*Manager).initModule\n\t/src/loki/vendor/github.com/grafana/dskit/modules/modules.go:138\ngithub.com/grafana/dskit/modules.(*Manager).InitModuleServices\n\t/src/loki/vendor/github.com/grafana/dskit/modules/modules.go:108\ngithub.com/grafana/loki/v3/pkg/loki.(*Loki).Run\n\t/src/loki/pkg/loki/loki.go:492\nmain.main\n\t/src/loki/cmd/loki/main.go:129\nruntime.main\n\t/usr/local/go/src/runtime/proc.go:272\nruntime.goexit\n\t/usr/local/go/src/runtime/asm_amd64.s:1700"
Jan 22 03:27:37 uut-ct1 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 03:27:37 uut-ct1 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 03:27:39 uut-ct1 systemd[1]: loki.service: Scheduled restart job, restart counter is at 7.
Jan 22 03:27:39 uut-ct1 systemd[1]: Stopped Loki service.
Jan 22 03:27:39 uut-ct1 systemd[1]: Started Loki service.
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.733902134Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.733952709Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.736312818Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.740490858Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.740524238Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.292µs distinct_users_len=0 distinct_users=
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.74055714Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.741140282Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.741187941Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.741227455Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.742367749Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.743241795Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.749633719Z caller=module_service.go:82 msg=starting module=server
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.749777297Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.74980467Z caller=module_service.go:82 msg=starting module=memberlist-kv
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.749826409Z caller=module_service.go:82 msg=starting module=store
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.749830949Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.750053454Z caller=module_service.go:82 msg=starting module=ring
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.750116452Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.750170265Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.750202123Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=uut-ct1 ring=scheduler
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.750212622Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.750264772Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.750330004Z caller=module_service.go:82 msg=starting module=ingester-querier
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.750340241Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.750352223Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.75040893Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.750441771Z caller=module_service.go:82 msg=starting module=analytics
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.75070306Z caller=module_service.go:82 msg=starting module=compactor
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.750760307Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.750822985Z caller=module_service.go:82 msg=starting module=distributor
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.75084245Z caller=module_service.go:82 msg=starting module=ruler
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.750862661Z caller=module_service.go:82 msg=starting module=ingester
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.750860925Z caller=ruler.go:533 msg="ruler up and running"
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.750877629Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Jan 22 03:27:39 uut-ct1 loki[3388]: level=error ts=2025-01-22T03:27:39.750870994Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.750926931Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.750951687Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=75.541µs errors=false
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.750961426Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.75101858Z caller=ring.go:316 component=distributor msg="ring doesn't exist in KV store yet"
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.751065989Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=uut-ct1 ring=compactor
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.751073924Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.75113583Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=uut-ct1 ring=distributor
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.751214958Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.75122133Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.751250525Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.751340816Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=464.289µs errors=false
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.751355433Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.751363989Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=487.422µs
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.751427809Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.751450619Z caller=wal.go:156 msg=started component=wal
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.751479345Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.751531343Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.751529647Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=13.803957679s
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.894489027Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.919632446Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.91972572Z caller=module_service.go:82 msg=starting module=query-scheduler
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.919820418Z caller=module_service.go:82 msg=starting module=querier
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.919830268Z caller=module_service.go:82 msg=starting module=query-frontend
Jan 22 03:27:39 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:39.91987955Z caller=loki.go:542 msg="Loki started" startup_time=198.309339ms
Jan 22 03:27:42 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:42.920862896Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Jan 22 03:27:42 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:42.92089037Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Jan 22 03:27:44 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:44.894783429Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Jan 22 03:27:44 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:44.894836508Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Jan 22 03:27:49 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:49.920296049Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Jan 22 03:27:59 uut-ct1 systemd[1]: Stopping Loki service...
Jan 22 03:27:59 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.491131037Z caller=signals.go:62 msg="=== received SIGINT/SIGTERM ===\n*** exiting"
Jan 22 03:27:59 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.49135135Z caller=manager.go:267 msg="stopping user managers"
Jan 22 03:27:59 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.49136213Z caller=manager.go:281 msg="all user managers stopped"
Jan 22 03:27:59 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.491369113Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 22 03:27:59 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.491392917Z caller=module_service.go:120 msg="module stopped" module=ruler
Jan 22 03:27:59 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.49149613Z caller=compactor.go:475 msg="compactor exiting"
Jan 22 03:27:59 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.491512301Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=compactor
Jan 22 03:27:59 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.491643096Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=compactor
Jan 22 03:27:59 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.491680506Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=compactor
Jan 22 03:27:59 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.491711441Z caller=basic_lifecycler.go:240 component=distributor msg="ring lifecycler is shutting down" ring=distributor
Jan 22 03:27:59 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.49180147Z caller=basic_lifecycler.go:405 component=distributor msg="unregistering instance from ring" ring=distributor
Jan 22 03:27:59 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.491832418Z caller=basic_lifecycler.go:280 component=distributor msg="instance removed from the ring" ring=distributor
Jan 22 03:27:59 uut-ct1 loki[3388]: level=error ts=2025-01-22T03:27:59.491931786Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 22 03:27:59 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.491945341Z caller=module_service.go:120 msg="module stopped" module=compactor
Jan 22 03:27:59 uut-ct1 loki[3388]: level=error ts=2025-01-22T03:27:59.492069524Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 22 03:27:59 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.4920892Z caller=module_service.go:120 msg="module stopped" module=distributor
Jan 22 03:27:59 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.492104169Z caller=wal.go:144 msg=stopped component=wal
Jan 22 03:27:59 uut-ct1 loki[3388]: level=error ts=2025-01-22T03:27:59.492109068Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 22 03:27:59 uut-ct1 loki[3388]: level=error ts=2025-01-22T03:27:59.492122563Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 22 03:27:59 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.492120319Z caller=lifecycler.go:594 component=ingester msg="lifecycler loop() exited gracefully" ring=ingester
Jan 22 03:27:59 uut-ct1 loki[3388]: level=error ts=2025-01-22T03:27:59.491694492Z caller=compactor.go:534 msg="failed to run compaction" err="context canceled"
Jan 22 03:27:59 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.492219314Z caller=compactor.go:592 msg="compactor started"
Jan 22 03:27:59 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.492135287Z caller=lifecycler.go:977 component=ingester msg="changing instance state from" old_state=ACTIVE new_state=LEAVING ring=ingester
Jan 22 03:27:59 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.492258636Z caller=module_service.go:120 msg="module stopped" module=querier
Jan 22 03:27:59 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.492288231Z caller=module_service.go:120 msg="module stopped" module=ingester-querier
Jan 22 03:27:59 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.492314513Z caller=lifecycler.go:1056 component=ingester msg="transfers are disabled"
Jan 22 03:27:59 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.492327407Z caller=lifecycler.go:1073 component=ingester msg="lifecycler entering final sleep before shutdown" final_sleep=0s
Jan 22 03:27:59 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.492376729Z caller=lifecycler.go:646 component=ingester msg="instance removed from the KV store" ring=ingester
Jan 22 03:27:59 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.492564598Z caller=module_service.go:120 msg="module stopped" module=ingester
Jan 22 03:27:59 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.492874278Z caller=table_manager.go:77 index-store=tsdb-2024-05-30 msg="stopping table manager"
Jan 22 03:27:59 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.492895137Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 22 03:27:59 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.492906909Z caller=module_service.go:120 msg="module stopped" module=store
Jan 22 03:28:00 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.99168914Z caller=module_service.go:120 msg="module stopped" module=query-frontend
Jan 22 03:28:00 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.991752341Z caller=module_service.go:120 msg="module stopped" module=query-frontend-tripperware
Jan 22 03:28:00 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.991766046Z caller=module_service.go:120 msg="module stopped" module=query-scheduler
Jan 22 03:28:00 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.991784791Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=scheduler
Jan 22 03:28:00 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.991879647Z caller=module_service.go:120 msg="module stopped" module=cache-generation-loader
Jan 22 03:28:00 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.991890559Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=scheduler
Jan 22 03:28:00 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.991911699Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=scheduler
Jan 22 03:28:00 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:27:59.991955841Z caller=module_service.go:120 msg="module stopped" module=query-scheduler-ring
Jan 22 03:28:19 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:28:19.755695361Z caller=module_service.go:120 msg="module stopped" module=analytics
Jan 22 03:28:19 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:28:19.76382652Z caller=module_service.go:120 msg="module stopped" module=ring
Jan 22 03:28:19 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:28:19.763866665Z caller=module_service.go:120 msg="module stopped" module=memberlist-kv
Jan 22 03:28:19 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:28:19.764246056Z caller=modules.go:1917 msg="server stopped"
Jan 22 03:28:19 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:28:19.764258248Z caller=module_service.go:120 msg="module stopped" module=server
Jan 22 03:28:19 uut-ct1 loki[3388]: level=info ts=2025-01-22T03:28:19.764273958Z caller=loki.go:542 msg="Loki stopped" running_time=40.042703987s
Jan 22 03:28:19 uut-ct1 systemd[1]: loki.service: Deactivated successfully.
Jan 22 03:28:19 uut-ct1 systemd[1]: Stopped Loki service.
Jan 22 03:28:19 uut-ct1 systemd[1]: Started Loki service.
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.836701292Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.836883443Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.837501901Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.839594217Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.323µs distinct_users_len=0 distinct_users=
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.839618262Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.839838354Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.839874321Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.839896774Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.840457024Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.84143923Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.845163551Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.847889867Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.847930543Z caller=module_service.go:82 msg=starting module=server
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.848205898Z caller=module_service.go:82 msg=starting module=memberlist-kv
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.848221357Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.848243098Z caller=module_service.go:82 msg=starting module=ring
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.848284916Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.848344367Z caller=module_service.go:82 msg=starting module=analytics
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.848594866Z caller=module_service.go:82 msg=starting module=store
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.848611688Z caller=module_service.go:82 msg=starting module=ingester-querier
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.848622087Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.848657734Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.848728226Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=uut-ct1 ring=scheduler
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.848734858Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.84880514Z caller=module_service.go:82 msg=starting module=ruler
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.848817824Z caller=ruler.go:533 msg="ruler up and running"
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.848872326Z caller=module_service.go:82 msg=starting module=ingester
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.848888877Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.848920255Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.848951624Z caller=module_service.go:82 msg=starting module=distributor
Jan 22 03:28:19 uut-ct1 loki[3892]: level=error ts=2025-01-22T03:28:19.848979336Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.849001968Z caller=module_service.go:82 msg=starting module=compactor
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.849033768Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.849112245Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.849123696Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.849176445Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.849212152Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=uut-ct1 ring=distributor
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.849330473Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=uut-ct1 ring=compactor
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.849336845Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.849441551Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=553.677µs errors=false
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.849450788Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.849942158Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.849951175Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.849991Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.850073945Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=1.186ms errors=false
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.850084444Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.850090916Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=1.202792ms
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.850137093Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.850164374Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.850202565Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.850273889Z caller=wal.go:156 msg=started component=wal
Jan 22 03:28:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:19.850320156Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=4.244184141s
Jan 22 03:28:20 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:20.032971902Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Jan 22 03:28:20 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:20.033044578Z caller=module_service.go:82 msg=starting module=query-scheduler
Jan 22 03:28:20 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:20.033105762Z caller=module_service.go:82 msg=starting module=query-frontend
Jan 22 03:28:20 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:20.033198175Z caller=module_service.go:82 msg=starting module=querier
Jan 22 03:28:20 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:20.036409576Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Jan 22 03:28:20 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:20.036442447Z caller=loki.go:542 msg="Loki started" startup_time=221.100524ms
Jan 22 03:28:23 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:23.033704503Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Jan 22 03:28:23 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:23.03371254Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Jan 22 03:28:25 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:25.036928749Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Jan 22 03:28:25 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:25.036974344Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Jan 22 03:28:30 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:30.034091004Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Jan 22 03:28:49 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:49.850360813Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Jan 22 03:28:49 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:49.850376994Z caller=recalculate_owned_streams.go:63 msg="detected ring changes, re-evaluating streams ownership"
Jan 22 03:28:49 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:28:49.850384608Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Jan 22 03:29:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:29:19.840510002Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 22 03:29:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:29:19.851181115Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Jan 22 03:29:19 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:29:19.851208707Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Jan 22 03:29:27 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:29:27.628337153Z caller=roundtrip.go:359 org_id=fake traceID=683deca3aa9bd336 msg="executing query" type=range query="{job=\"loki.source.journal.read\"}" start=2025-01-22T03:24:27.626736014Z end=2025-01-22T03:29:27.626736014Z start_delta=5m0.001598494s end_delta=1.598705ms length=5m0s step=1000 query_hash=1494052604
Jan 22 03:29:27 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:29:27.62904067Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=false table=index_20110 wait_for_lock=451ns
Jan 22 03:29:27 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:29:27.629057181Z caller=table_manager.go:204 index-store=tsdb-2024-05-30 msg="downloading all files for table" table=index_20110
Jan 22 03:29:27 uut-ct1 loki[3892]: ts=2025-01-22T03:29:27.629276672Z caller=spanlogger.go:111 table-name=index_20110 user=fake caller=log.go:168 level=info msg="init index set" duration=84.99µs success=true
Jan 22 03:29:27 uut-ct1 loki[3892]: ts=2025-01-22T03:29:27.629290378Z caller=spanlogger.go:111 table-name=index_20110 user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=84.99µs
Jan 22 03:29:27 uut-ct1 loki[3892]: ts=2025-01-22T03:29:27.629443394Z caller=spanlogger.go:111 table-name=index_20110 user-id=fake user=fake caller=log.go:168 level=info msg="init index set" duration=52.488µs success=true
Jan 22 03:29:27 uut-ct1 loki[3892]: ts=2025-01-22T03:29:27.6294518Z caller=spanlogger.go:111 table-name=index_20110 user-id=fake user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=52.488µs
Jan 22 03:29:27 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:29:27.629695125Z caller=metrics.go:409 org_id=fake traceID=683deca3aa9bd336 latency=fast query_type=stats start=2025-01-22T03:23:57Z end=2025-01-22T03:29:27Z start_delta=5m30.62969227s end_delta=629.69251ms length=5m30s duration=724.687µs status=200 query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 total_entries=1
Jan 22 03:29:27 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:29:27.63133768Z caller=engine.go:263 component=querier org_id=fake traceID=683deca3aa9bd336 msg="executing query" query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 type=range length=5m0s step=1s
Jan 22 03:29:27 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:29:27.6369994Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20110 wait_for_lock=852ns
Jan 22 03:29:27 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:29:27.637420446Z caller=metrics.go:237 component=querier org_id=fake traceID=683deca3aa9bd336 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.010671849s end_delta=10.672029ms step=1s duration=6.030428ms status=200 limit=2 returned_lines=2 throughput=32MB total_bytes=192kB total_bytes_structured_metadata=16kB lines_per_second=327174 total_lines=1973 post_filter_lines=1973 total_entries=2 store_chunks_download_time=0s queue_time=22.151µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=141.292µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=147 ingester_requests=1 ingester_chunk_head_bytes=192kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1973 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 22 03:29:27 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:29:27.63915835Z caller=metrics.go:237 component=frontend org_id=fake traceID=683deca3aa9bd336 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.012409241s end_delta=12.409422ms step=1s duration=10.649816ms status=200 limit=2 returned_lines=0 throughput=18MB total_bytes=192kB total_bytes_structured_metadata=16kB lines_per_second=185261 total_lines=1973 post_filter_lines=1973 total_entries=2 store_chunks_download_time=0s queue_time=22µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=141.292µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=147 ingester_requests=1 ingester_chunk_head_bytes=192kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1973 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 22 03:29:28 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:29:28.58386979Z caller=roundtrip.go:359 org_id=fake traceID=788f2ba12b8272a4 msg="executing query" type=range query="{job=~\"loki.*|systemd-journal|alloy.*\"}" start=2025-01-22T03:24:28Z end=2025-01-22T03:29:28.582660987Z start_delta=5m0.583868167s end_delta=1.2073ms length=5m0.582660987s step=1000 query_hash=678938088
Jan 22 03:29:28 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:29:28.584421674Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20110 wait_for_lock=7.003µs
Jan 22 03:29:28 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:29:28.584720343Z caller=metrics.go:409 org_id=fake traceID=788f2ba12b8272a4 latency=fast query_type=stats start=2025-01-22T03:23:58Z end=2025-01-22T03:29:28Z start_delta=5m30.58471865s end_delta=584.71881ms length=5m30s duration=401.702µs status=200 query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 total_entries=1
Jan 22 03:29:28 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:29:28.585363827Z caller=engine.go:263 component=querier org_id=fake traceID=788f2ba12b8272a4 msg="executing query" query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 type=range length=5m0.582660987s step=1s
Jan 22 03:29:28 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:29:28.588216555Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20110 wait_for_lock=1.623µs
Jan 22 03:29:28 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:29:28.588585135Z caller=metrics.go:237 component=querier org_id=fake traceID=788f2ba12b8272a4 latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m0.582660987s start_delta=5m0.588572181s end_delta=5.911344ms step=1s duration=3.173368ms status=200 limit=10 returned_lines=10 throughput=60MB total_bytes=192kB total_bytes_structured_metadata=16kB lines_per_second=621736 total_lines=1973 post_filter_lines=1973 total_entries=10 store_chunks_download_time=0s queue_time=17.994µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=188.704µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=147 ingester_requests=1 ingester_chunk_head_bytes=192kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1973 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 22 03:29:28 uut-ct1 loki[3892]: level=info ts=2025-01-22T03:29:28.589255042Z caller=metrics.go:237 component=frontend org_id=fake traceID=788f2ba12b8272a4 latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m0.582660987s start_delta=5m0.589241637s end_delta=6.58081ms step=1s duration=5.211066ms status=200 limit=10 returned_lines=0 throughput=37MB total_bytes=192kB total_bytes_structured_metadata=16kB lines_per_second=378617 total_lines=1973 post_filter_lines=1973 total_entries=10 store_chunks_download_time=0s queue_time=18µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=188.704µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=147 ingester_requests=1 ingester_chunk_head_bytes=192kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1973 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
```
</details>

<details>
<summary><b>ALLOY Logs</b></summary>

```
Jan 22 03:28:20 uut-ct1 systemd[1]: Started Vendor-agnostic OpenTelemetry Collector distribution with programmable pipelines.
Jan 22 03:28:20 uut-ct1 alloy[3966]: ts=2025-01-22T03:28:20.63808348Z level=info "boringcrypto enabled"=false
Jan 22 03:28:20 uut-ct1 alloy[3966]: ts=2025-01-22T03:28:20.637248718Z level=info source=/go/pkg/mod/github.com/!kim!machine!gun/automemlimit@v0.6.0/memlimit/memlimit.go:170 msg="memory is not limited, skipping: %v" package=github.com/KimMachineGun/automemlimit/memlimit !BADKEY="memory is not limited"
Jan 22 03:28:20 uut-ct1 alloy[3966]: ts=2025-01-22T03:28:20.638143533Z level=info msg="no peer discovery configured: both join and discover peers are empty" service=cluster
Jan 22 03:28:20 uut-ct1 alloy[3966]: ts=2025-01-22T03:28:20.638152189Z level=info msg="running usage stats reporter"
Jan 22 03:28:20 uut-ct1 alloy[3966]: ts=2025-01-22T03:28:20.638160394Z level=info msg="starting complete graph evaluation" controller_path=/ controller_id="" trace_id=dd3dda696c5273b65a7fc46182a152c7
Jan 22 03:28:20 uut-ct1 alloy[3966]: ts=2025-01-22T03:28:20.638173569Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=dd3dda696c5273b65a7fc46182a152c7 node_id=remotecfg duration=38.532µs
Jan 22 03:28:20 uut-ct1 alloy[3966]: ts=2025-01-22T03:28:20.638183277Z level=info msg="applying non-TLS config to HTTP server" service=http
Jan 22 03:28:20 uut-ct1 alloy[3966]: ts=2025-01-22T03:28:20.638190711Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=dd3dda696c5273b65a7fc46182a152c7 node_id=http duration=8.325µs
Jan 22 03:28:20 uut-ct1 alloy[3966]: ts=2025-01-22T03:28:20.638199948Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=dd3dda696c5273b65a7fc46182a152c7 node_id=cluster duration=692ns
Jan 22 03:28:20 uut-ct1 alloy[3966]: ts=2025-01-22T03:28:20.638209436Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=dd3dda696c5273b65a7fc46182a152c7 node_id=otel duration=320ns
Jan 22 03:28:20 uut-ct1 alloy[3966]: ts=2025-01-22T03:28:20.638218503Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=dd3dda696c5273b65a7fc46182a152c7 node_id=labelstore duration=2.074µs
Jan 22 03:28:20 uut-ct1 alloy[3966]: ts=2025-01-22T03:28:20.638229925Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=dd3dda696c5273b65a7fc46182a152c7 node_id=logging duration=159.719µs
Jan 22 03:28:20 uut-ct1 alloy[3966]: ts=2025-01-22T03:28:20.638251886Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=dd3dda696c5273b65a7fc46182a152c7 node_id=livedebugging duration=7.865µs
Jan 22 03:28:20 uut-ct1 alloy[3966]: ts=2025-01-22T03:28:20.638266814Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=dd3dda696c5273b65a7fc46182a152c7 node_id=ui duration=1.042µs
Jan 22 03:28:20 uut-ct1 alloy[3966]: ts=2025-01-22T03:28:20.639148975Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=dd3dda696c5273b65a7fc46182a152c7 node_id=loki.write.localhost duration=856.704µs
Jan 22 03:28:20 uut-ct1 alloy[3966]: ts=2025-01-22T03:28:20.639375439Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=dd3dda696c5273b65a7fc46182a152c7 node_id=loki.relabel.journal duration=201.617µs
Jan 22 03:28:20 uut-ct1 alloy[3966]: ts=2025-01-22T03:28:20.640659172Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=dd3dda696c5273b65a7fc46182a152c7 node_id=loki.source.journal.read duration=1.257454ms
Jan 22 03:28:20 uut-ct1 alloy[3966]: ts=2025-01-22T03:28:20.640698355Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=dd3dda696c5273b65a7fc46182a152c7 node_id=tracing duration=10.029µs
Jan 22 03:28:20 uut-ct1 alloy[3966]: ts=2025-01-22T03:28:20.64071707Z level=info msg="finished complete graph evaluation" controller_path=/ controller_id="" trace_id=dd3dda696c5273b65a7fc46182a152c7 duration=2.769985ms
Jan 22 03:28:20 uut-ct1 alloy[3966]: ts=2025-01-22T03:28:20.640799386Z level=info msg="scheduling loaded components and services"
Jan 22 03:28:20 uut-ct1 alloy[3966]: ts=2025-01-22T03:28:20.640988948Z level=info msg="starting cluster node" service=cluster peers_count=0 peers="" advertise_addr=127.0.0.1:12345
Jan 22 03:28:20 uut-ct1 alloy[3966]: ts=2025-01-22T03:28:20.641245959Z level=info msg="peers changed" service=cluster peers_count=1 peers=uut-ct1
Jan 22 03:28:20 uut-ct1 alloy[3966]: ts=2025-01-22T03:28:20.641348181Z level=info msg="now listening for http traffic" service=http addr=127.0.0.1:12345
```
</details>


## Process Information

<details>
<summary><b>INFLUXD Processes</b></summary>

```
COMMAND  PID     USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
influxd 3744 influxdb  cwd       DIR               0,57      4096 227621 /
influxd 3744 influxdb  rtd       DIR               0,57      4096 227621 /
influxd 3744 influxdb  txt       REG               0,57 121321064 626770 /usr/bin/influxd
influxd 3744 influxdb  mem       REG               0,57   4194304 627425 /var/lib/influxdb/engine/data/04e90d217eb67fda/_series/07/0000
influxd 3744 influxdb  mem       REG               0,57   4194304 627424 /var/lib/influxdb/engine/data/04e90d217eb67fda/_series/06/0000
influxd 3744 influxdb  mem       REG               0,57   4194304 627421 /var/lib/influxdb/engine/data/04e90d217eb67fda/_series/05/0000
influxd 3744 influxdb  mem       REG               0,57   4194304 627420 /var/lib/influxdb/engine/data/04e90d217eb67fda/_series/04/0000
influxd 3744 influxdb  mem       REG               0,57   4194304 627415 /var/lib/influxdb/engine/data/04e90d217eb67fda/_series/03/0000
influxd 3744 influxdb  mem       REG               0,57   4194304 627414 /var/lib/influxdb/engine/data/04e90d217eb67fda/_series/02/0000
influxd 3744 influxdb  mem       REG               0,57   4194304 627413 /var/lib/influxdb/engine/data/04e90d217eb67fda/_series/01/0000
influxd 3744 influxdb  mem       REG               0,57   4194304 627398 /var/lib/influxdb/engine/data/04e90d217eb67fda/_series/00/0000
influxd 3744 influxdb  mem-W     REG               0,57    131072 626657 /var/lib/influxdb/influxd.bolt
influxd 3744 influxdb    0r      CHR                1,3       0t0     56 /dev/null
influxd 3744 influxdb    1u     unix 0xffff9eb6cbe64c80       0t0 145568 type=STREAM (CONNECTED)
influxd 3744 influxdb    2u     unix 0xffff9eb6cbe64c80       0t0 145568 type=STREAM (CONNECTED)
influxd 3744 influxdb    3uW     REG               0,57    131072 626657 /var/lib/influxdb/influxd.bolt
influxd 3744 influxdb    4u  a_inode               0,14         0  12422 [eventpoll:5,8,9]
influxd 3744 influxdb    5r     FIFO               0,13       0t0 147530 pipe
influxd 3744 influxdb    6w     FIFO               0,13       0t0 147530 pipe
influxd 3744 influxdb    7u      REG               0,57    122880 626776 /var/lib/influxdb/influxd.sqlite
influxd 3744 influxdb    8u     IPv6             145268       0t0    TCP *:d-s-n (LISTEN)
influxd 3744 influxdb    9u     IPv6             149845       0t0    TCP localhost:d-s-n->localhost:52654 (ESTABLISHED)
influxd 3744 influxdb   10w      REG               0,57   4194304 627398 /var/lib/influxdb/engine/data/04e90d217eb67fda/_series/00/0000
influxd 3744 influxdb   11w      REG               0,57   4194304 627413 /var/lib/influxdb/engine/data/04e90d217eb67fda/_series/01/0000
influxd 3744 influxdb   12w      REG               0,57   4194304 627414 /var/lib/influxdb/engine/data/04e90d217eb67fda/_series/02/0000
influxd 3744 influxdb   13w      REG               0,57   4194304 627415 /var/lib/influxdb/engine/data/04e90d217eb67fda/_series/03/0000
influxd 3744 influxdb   14w      REG               0,57   4194304 627420 /var/lib/influxdb/engine/data/04e90d217eb67fda/_series/04/0000
influxd 3744 influxdb   15w      REG               0,57   4194304 627421 /var/lib/influxdb/engine/data/04e90d217eb67fda/_series/05/0000
influxd 3744 influxdb   16w      REG               0,57   4194304 627424 /var/lib/influxdb/engine/data/04e90d217eb67fda/_series/06/0000
influxd 3744 influxdb   17w      REG               0,57   4194304 627425 /var/lib/influxdb/engine/data/04e90d217eb67fda/_series/07/0000
influxd 3744 influxdb   18w      REG               0,57        99 627427 /var/lib/influxdb/engine/data/04e90d217eb67fda/autogen/1/index/3/L0-00000001.tsl
influxd 3744 influxdb   19w      REG               0,57        54 627430 /var/lib/influxdb/engine/data/04e90d217eb67fda/autogen/1/index/2/L0-00000001.tsl
influxd 3744 influxdb   20w      REG               0,57        72 627431 /var/lib/influxdb/engine/data/04e90d217eb67fda/autogen/1/index/1/L0-00000001.tsl
influxd 3744 influxdb   21w      REG               0,57        63 627437 /var/lib/influxdb/engine/data/04e90d217eb67fda/autogen/1/index/5/L0-00000001.tsl
influxd 3744 influxdb   22u      REG               0,57     97443 627449 /var/lib/influxdb/engine/wal/04e90d217eb67fda/autogen/1/_00001.wal
influxd 3744 influxdb   23w      REG               0,57        54 627434 /var/lib/influxdb/engine/data/04e90d217eb67fda/autogen/1/index/0/L0-00000001.tsl
influxd 3744 influxdb   24w      REG               0,57       108 627440 /var/lib/influxdb/engine/data/04e90d217eb67fda/autogen/1/index/6/L0-00000001.tsl
influxd 3744 influxdb   25w      REG               0,57        72 627443 /var/lib/influxdb/engine/data/04e90d217eb67fda/autogen/1/index/7/L0-00000001.tsl
influxd 3744 influxdb   26w      REG               0,57       108 627439 /var/lib/influxdb/engine/data/04e90d217eb67fda/autogen/1/index/4/L0-00000001.tsl
```
</details>

<details>
<summary><b>TELEGRAF Processes</b></summary>

```
COMMAND   PID     USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
telegraf 3820 telegraf  cwd       DIR               0,57      4096 227621 /
telegraf 3820 telegraf  rtd       DIR               0,57      4096 227621 /
telegraf 3820 telegraf  txt       REG               0,57 277479576 627333 /usr/bin/telegraf
telegraf 3820 telegraf    0r      CHR                1,3       0t0     56 /dev/null
telegraf 3820 telegraf    1u     unix 0xffff9eb6cbe62200       0t0 145962 type=STREAM (CONNECTED)
telegraf 3820 telegraf    2u     unix 0xffff9eb6cbe62200       0t0 145962 type=STREAM (CONNECTED)
telegraf 3820 telegraf    3u     unix 0xffff9eb6cbe63300       0t0 145969 type=DGRAM (CONNECTED)
telegraf 3820 telegraf    4u  a_inode               0,14         0  12422 [eventpoll:3,5,23]
telegraf 3820 telegraf    5u  a_inode               0,14         0  12422 [eventfd:35]
telegraf 3820 telegraf    6u  a_inode               0,14         0  12422 [pidfd:1]
telegraf 3820 telegraf    7u  a_inode               0,14         0  12422 [pidfd:24]
telegraf 3820 telegraf    8u  a_inode               0,14         0  12422 [pidfd:33]
telegraf 3820 telegraf    9u  a_inode               0,14         0  12422 [pidfd:34]
telegraf 3820 telegraf   10u  a_inode               0,14         0  12422 [pidfd:37]
telegraf 3820 telegraf   11u  a_inode               0,14         0  12422 [pidfd:39]
telegraf 3820 telegraf   12u  a_inode               0,14         0  12422 [pidfd:205]
telegraf 3820 telegraf   13u  a_inode               0,14         0  12422 [pidfd:207]
telegraf 3820 telegraf   14u  a_inode               0,14         0  12422 [pidfd:2862]
telegraf 3820 telegraf   15u  a_inode               0,14         0  12422 [pidfd:2864]
telegraf 3820 telegraf   16u  a_inode               0,14         0  12422 [pidfd]
telegraf 3820 telegraf   17u  a_inode               0,14         0  12422 [pidfd:3744]
telegraf 3820 telegraf   18u  a_inode               0,14         0  12422 [pidfd]
telegraf 3820 telegraf   19u  a_inode               0,14         0  12422 [pidfd]
telegraf 3820 telegraf   20u  a_inode               0,14         0  12422 [pidfd]
telegraf 3820 telegraf   21u  a_inode               0,14         0  12422 [pidfd]
telegraf 3820 telegraf   22u  a_inode               0,14         0  12422 [pidfd:3820]
telegraf 3820 telegraf   23u     IPv4             146432       0t0    TCP localhost:52654->localhost:d-s-n (ESTABLISHED)
```
</details>

<details>
<summary><b>LOKI Processes</b></summary>

```
COMMAND  PID USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
loki    3892 loki  cwd       DIR               0,57      4096 227621 /
loki    3892 loki  rtd       DIR               0,57      4096 227621 /
loki    3892 loki  txt       REG               0,57 102408344 627376 /usr/bin/loki
loki    3892 loki    0r      CHR                1,3       0t0     56 /dev/null
loki    3892 loki    1u     unix 0xffff9eb7168f1100       0t0 151714 type=STREAM (CONNECTED)
loki    3892 loki    2u     unix 0xffff9eb7168f1100       0t0 151714 type=STREAM (CONNECTED)
loki    3892 loki    3u     unix 0xffff9eb7168f5940       0t0 151719 @00036 type=DGRAM (UNCONNECTED)
loki    3892 loki    4u  a_inode               0,14         0  12422 [eventpoll:3,5,6,7,8,9,11,13,14,15,16,17,18,19,20,21,22,25,26,27,28]
loki    3892 loki    5u  a_inode               0,14         0  12422 [eventfd:34]
loki    3892 loki    6u     IPv4             151860       0t0    UDP localhost:48725->localhost:ambit-lm 
loki    3892 loki    7u     unix 0xffff9eb7168f6e80       0t0 151721 type=DGRAM (CONNECTED)
loki    3892 loki    8u     IPv6             151867       0t0    TCP *:opcon-xps (LISTEN)
loki    3892 loki    9u     IPv6             151868       0t0    TCP *:9095 (LISTEN)
loki    3892 loki   10w      REG               0,57         0 627400 /tmp/loki/tsdb-shipper-active/wal/filesystem_2024-05-30/1737516499/00000000
loki    3892 loki   11u     IPv4             150824       0t0    TCP localhost:53392->localhost:9095 (ESTABLISHED)
loki    3892 loki   12w      REG               0,57    277990 627296 /tmp/loki/wal/00000001
loki    3892 loki   13u     IPv6             150825       0t0    TCP localhost:9095->localhost:53392 (ESTABLISHED)
loki    3892 loki   14u     IPv4             153173       0t0    TCP localhost:53416->localhost:9095 (ESTABLISHED)
loki    3892 loki   15u     IPv6             150236       0t0    TCP localhost:9095->localhost:53416 (ESTABLISHED)
loki    3892 loki   16u     IPv6             150503       0t0    TCP localhost:opcon-xps->localhost:48156 (ESTABLISHED)
loki    3892 loki   17u     IPv4             152517       0t0    TCP localhost:44528->localhost:9095 (ESTABLISHED)
loki    3892 loki   18u     IPv6             150505       0t0    TCP localhost:9095->localhost:44528 (ESTABLISHED)
loki    3892 loki   19u     IPv4             156936       0t0    TCP localhost:44546->localhost:9095 (ESTABLISHED)
loki    3892 loki   20u     IPv6             153915       0t0    TCP localhost:9095->localhost:44546 (ESTABLISHED)
loki    3892 loki   21u     IPv4             159991       0t0    TCP localhost:44568->localhost:9095 (ESTABLISHED)
loki    3892 loki   22u     IPv6             158321       0t0    TCP localhost:9095->localhost:44568 (ESTABLISHED)
loki    3892 loki   23u  a_inode               0,14         0  12422 [pidfd:3892]
loki    3892 loki   25u     IPv4             218507       0t0    TCP uut-ct1:42182->uut-ct1:9095 (ESTABLISHED)
loki    3892 loki   26u     IPv6             218508       0t0    TCP uut-ct1:9095->uut-ct1:42182 (ESTABLISHED)
loki    3892 loki   27u     IPv4             218510       0t0    TCP localhost:39642->localhost:9095 (ESTABLISHED)
loki    3892 loki   28u     IPv6             218511       0t0    TCP localhost:9095->localhost:39642 (ESTABLISHED)
```
</details>

<details>
<summary><b>ALLOY Processes</b></summary>

```
COMMAND  PID  USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
alloy   3966 alloy  cwd       DIR               0,57      4096 661539 /var/lib/alloy
alloy   3966 alloy  rtd       DIR               0,57      4096 227621 /
alloy   3966 alloy  txt       REG               0,57 303806752 627406 /usr/bin/alloy
alloy   3966 alloy  mem       REG               0,57   8388608 626608 /var/log/journal/7ad2034de76e4016a9836f9c17124788/system.journal
alloy   3966 alloy  mem       REG               0,57    882384 574886 /usr/lib64/libzstd.so.1.5.1
alloy   3966 alloy  mem       REG               0,57   1304848 201061 /usr/lib64/libgcrypt.so.20.4.0
alloy   3966 alloy  mem       REG               0,57    153600 574692 /usr/lib64/libgpg-error.so.0.32.0
alloy   3966 alloy  mem       REG               0,57    108136 584527 /usr/lib64/libgcc_s-11-20240719.so.1
alloy   3966 alloy  mem       REG               0,57    144144 574733 /usr/lib64/liblz4.so.1.9.3
alloy   3966 alloy  mem       REG               0,57    178744 574736 /usr/lib64/liblzma.so.5.2.5
alloy   3966 alloy  mem       REG               0,57     36304 574613 /usr/lib64/libcap.so.2.48
alloy   3966 alloy  mem       REG               0,57    920064 201163 /usr/lib64/libsystemd.so.0.35.0
alloy   3966 alloy  mem       REG               0,57   2543976 201020 /usr/lib64/libc.so.6
alloy   3966 alloy  mem       REG               0,57     15632 201038 /usr/lib64/libdl.so.2
alloy   3966 alloy  mem       REG               0,57     15640 201134 /usr/lib64/libpthread.so.0
alloy   3966 alloy  mem       REG               0,57    892480 201004 /usr/lib64/ld-linux-x86-64.so.2
alloy   3966 alloy    0r      CHR                1,3       0t0     56 /dev/null
alloy   3966 alloy    1u     unix 0xffff9eb689b2d0c0       0t0 151077 type=STREAM (CONNECTED)
alloy   3966 alloy    2u     unix 0xffff9eb689b2d0c0       0t0 151077 type=STREAM (CONNECTED)
alloy   3966 alloy    3u     IPv4             150234       0t0    TCP localhost:italk (LISTEN)
alloy   3966 alloy    4u  a_inode               0,14         0  12422 [eventpoll:3,5,9]
alloy   3966 alloy    5r     FIFO               0,13       0t0 150202 pipe
alloy   3966 alloy    6w     FIFO               0,13       0t0 150202 pipe
alloy   3966 alloy    7r  a_inode               0,14         0  12422 inotify
alloy   3966 alloy    8r      REG               0,57   8388608 626608 /var/log/journal/7ad2034de76e4016a9836f9c17124788/system.journal
alloy   3966 alloy    9u     IPv4             150502       0t0    TCP localhost:48156->localhost:opcon-xps (ESTABLISHED)
```
</details>

