# Test Results: 2025-01-22T03:01:55Z

## Environment
- **OS:** Ubuntu 24.10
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
Jan 22 02:58:53 uut-ct2 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 02:58:54 uut-ct2 systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 22 02:58:54 uut-ct2 influxd-systemd-start.sh[2228]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 02:58:54 uut-ct2 influxd-systemd-start.sh[2227]: ts=2025-01-22T02:58:54.735867Z lvl=info msg="Welcome to InfluxDB" log_id=0uE~0tZl000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Jan 22 02:58:54 uut-ct2 influxd-systemd-start.sh[2227]: ts=2025-01-22T02:58:54.737933Z lvl=info msg="Resources opened" log_id=0uE~0tZl000 service=bolt path=/var/lib/influxdb/influxd.bolt
Jan 22 02:58:54 uut-ct2 influxd-systemd-start.sh[2227]: ts=2025-01-22T02:58:54.737994Z lvl=info msg="Resources opened" log_id=0uE~0tZl000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Jan 22 02:58:54 uut-ct2 influxd-systemd-start.sh[2227]: ts=2025-01-22T02:58:54.738351Z lvl=info msg="Bringing up metadata migrations" log_id=0uE~0tZl000 service="KV migrations" migration_count=20
Jan 22 02:58:54 uut-ct2 influxd-systemd-start.sh[2242]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 02:58:54 uut-ct2 influxd-systemd-start.sh[2227]: ts=2025-01-22T02:58:54.778412Z lvl=info msg="Bringing up metadata migrations" log_id=0uE~0tZl000 service="SQL migrations" migration_count=8
Jan 22 02:58:54 uut-ct2 influxd-systemd-start.sh[2227]: ts=2025-01-22T02:58:54.801363Z lvl=info msg="Using data dir" log_id=0uE~0tZl000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Jan 22 02:58:54 uut-ct2 influxd-systemd-start.sh[2227]: ts=2025-01-22T02:58:54.801528Z lvl=info msg="Compaction settings" log_id=0uE~0tZl000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Jan 22 02:58:54 uut-ct2 influxd-systemd-start.sh[2227]: ts=2025-01-22T02:58:54.801545Z lvl=info msg="Open store (start)" log_id=0uE~0tZl000 service=storage-engine service=store op_name=tsdb_open op_event=start
Jan 22 02:58:54 uut-ct2 influxd-systemd-start.sh[2227]: ts=2025-01-22T02:58:54.801623Z lvl=info msg="Open store (end)" log_id=0uE~0tZl000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.079ms
Jan 22 02:58:54 uut-ct2 influxd-systemd-start.sh[2227]: ts=2025-01-22T02:58:54.801654Z lvl=info msg="Starting retention policy enforcement service" log_id=0uE~0tZl000 service=retention check_interval=30m
Jan 22 02:58:54 uut-ct2 influxd-systemd-start.sh[2227]: ts=2025-01-22T02:58:54.801664Z lvl=info msg="Starting precreation service" log_id=0uE~0tZl000 service=shard-precreation check_interval=10m advance_period=30m
Jan 22 02:58:54 uut-ct2 influxd-systemd-start.sh[2227]: ts=2025-01-22T02:58:54.802354Z lvl=info msg="Starting query controller" log_id=0uE~0tZl000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Jan 22 02:58:54 uut-ct2 influxd-systemd-start.sh[2227]: ts=2025-01-22T02:58:54.803732Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0uE~0tZl000 max_select_point=0 max_select_series=0 max_select_buckets=0
Jan 22 02:58:54 uut-ct2 influxd-systemd-start.sh[2227]: ts=2025-01-22T02:58:54.806833Z lvl=info msg=Listening log_id=0uE~0tZl000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Jan 22 02:58:54 uut-ct2 influxd-systemd-start.sh[2252]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 02:58:54 uut-ct2 influxd-systemd-start.sh[2226]: InfluxDB started
Jan 22 02:58:54 uut-ct2 systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 22 02:59:17 uut-ct2 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 02:59:17 uut-ct2 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 02:59:34 uut-ct2 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 02:59:34 uut-ct2 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 02:59:34 uut-ct2 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 02:59:34 uut-ct2 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 02:59:47 uut-ct2 systemd[1]: Stopping influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 22 02:59:47 uut-ct2 systemd[1]: influxdb.service: Deactivated successfully.
Jan 22 02:59:47 uut-ct2 systemd[1]: Stopped influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 22 02:59:47 uut-ct2 systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 22 02:59:47 uut-ct2 influxd-systemd-start.sh[6604]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 02:59:47 uut-ct2 influxd-systemd-start.sh[6603]: ts=2025-01-22T02:59:47.780736Z lvl=info msg="Welcome to InfluxDB" log_id=0uE~47m0000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Jan 22 02:59:47 uut-ct2 influxd-systemd-start.sh[6603]: ts=2025-01-22T02:59:47.781337Z lvl=info msg="Resources opened" log_id=0uE~47m0000 service=bolt path=/var/lib/influxdb/influxd.bolt
Jan 22 02:59:47 uut-ct2 influxd-systemd-start.sh[6603]: ts=2025-01-22T02:59:47.781390Z lvl=info msg="Resources opened" log_id=0uE~47m0000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Jan 22 02:59:47 uut-ct2 influxd-systemd-start.sh[6603]: ts=2025-01-22T02:59:47.786968Z lvl=info msg="Checking InfluxDB metadata for prior version." log_id=0uE~47m0000 bolt_path=/var/lib/influxdb/influxd.bolt
Jan 22 02:59:47 uut-ct2 influxd-systemd-start.sh[6603]: ts=2025-01-22T02:59:47.787065Z lvl=info msg="Using data dir" log_id=0uE~47m0000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Jan 22 02:59:47 uut-ct2 influxd-systemd-start.sh[6603]: ts=2025-01-22T02:59:47.787078Z lvl=info msg="Compaction settings" log_id=0uE~47m0000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Jan 22 02:59:47 uut-ct2 influxd-systemd-start.sh[6603]: ts=2025-01-22T02:59:47.787084Z lvl=info msg="Open store (start)" log_id=0uE~47m0000 service=storage-engine service=store op_name=tsdb_open op_event=start
Jan 22 02:59:47 uut-ct2 influxd-systemd-start.sh[6603]: ts=2025-01-22T02:59:47.787138Z lvl=info msg="Open store (end)" log_id=0uE~47m0000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.054ms
Jan 22 02:59:47 uut-ct2 influxd-systemd-start.sh[6603]: ts=2025-01-22T02:59:47.787161Z lvl=info msg="Starting retention policy enforcement service" log_id=0uE~47m0000 service=retention check_interval=30m
Jan 22 02:59:47 uut-ct2 influxd-systemd-start.sh[6603]: ts=2025-01-22T02:59:47.787172Z lvl=info msg="Starting precreation service" log_id=0uE~47m0000 service=shard-precreation check_interval=10m advance_period=30m
Jan 22 02:59:47 uut-ct2 influxd-systemd-start.sh[6603]: ts=2025-01-22T02:59:47.787638Z lvl=info msg="Starting query controller" log_id=0uE~47m0000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Jan 22 02:59:47 uut-ct2 influxd-systemd-start.sh[6603]: ts=2025-01-22T02:59:47.788532Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0uE~47m0000 max_select_point=0 max_select_series=0 max_select_buckets=0
Jan 22 02:59:47 uut-ct2 influxd-systemd-start.sh[6603]: ts=2025-01-22T02:59:47.792026Z lvl=info msg=Listening log_id=0uE~47m0000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Jan 22 02:59:47 uut-ct2 influxd-systemd-start.sh[6618]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 02:59:47 uut-ct2 influxd-systemd-start.sh[6629]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 02:59:47 uut-ct2 influxd-systemd-start.sh[6602]: InfluxDB started
Jan 22 02:59:47 uut-ct2 systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 22 02:59:48 uut-ct2 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 02:59:58 uut-ct2 influxd-systemd-start.sh[6603]: ts=2025-01-22T02:59:58.458203Z lvl=info msg="index opened with 8 partitions" log_id=0uE~47m0000 service=storage-engine index=tsi
Jan 22 02:59:58 uut-ct2 influxd-systemd-start.sh[6603]: ts=2025-01-22T02:59:58.458643Z lvl=info msg="loading changes (start)" log_id=0uE~47m0000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/dfbebe94496293b3/autogen/1/fields.idxl op_event=start
Jan 22 02:59:58 uut-ct2 influxd-systemd-start.sh[6603]: ts=2025-01-22T02:59:58.458683Z lvl=info msg="loading changes (end)" log_id=0uE~47m0000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/dfbebe94496293b3/autogen/1/fields.idxl op_event=end op_elapsed=0.052ms
Jan 22 02:59:58 uut-ct2 influxd-systemd-start.sh[6603]: ts=2025-01-22T02:59:58.460809Z lvl=info msg="Reindexing TSM data" log_id=0uE~47m0000 service=storage-engine engine=tsm1 db_shard_id=1
Jan 22 02:59:58 uut-ct2 influxd-systemd-start.sh[6603]: ts=2025-01-22T02:59:58.460832Z lvl=info msg="Reindexing WAL data" log_id=0uE~47m0000 service=storage-engine engine=tsm1 db_shard_id=1
Jan 22 02:59:58 uut-ct2 influxd-systemd-start.sh[6603]: ts=2025-01-22T02:59:58.470568Z lvl=info msg="saving field index changes (start)" log_id=0uE~47m0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 22 02:59:58 uut-ct2 influxd-systemd-start.sh[6603]: ts=2025-01-22T02:59:58.471878Z lvl=info msg="saving field index changes (end)" log_id=0uE~47m0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=1.318ms
Jan 22 03:00:08 uut-ct2 influxd-systemd-start.sh[6603]: ts=2025-01-22T03:00:08.431907Z lvl=info msg="saving field index changes (start)" log_id=0uE~47m0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 22 03:00:08 uut-ct2 influxd-systemd-start.sh[6603]: ts=2025-01-22T03:00:08.432641Z lvl=info msg="saving field index changes (end)" log_id=0uE~47m0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.741ms
Jan 22 03:00:18 uut-ct2 influxd-systemd-start.sh[6603]: ts=2025-01-22T03:00:18.430435Z lvl=info msg="saving field index changes (start)" log_id=0uE~47m0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 22 03:00:18 uut-ct2 influxd-systemd-start.sh[6603]: ts=2025-01-22T03:00:18.431183Z lvl=info msg="saving field index changes (end)" log_id=0uE~47m0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.750ms
Jan 22 03:00:19 uut-ct2 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 03:00:19 uut-ct2 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring:
```
</details>

<details>
<summary><b>TELEGRAF Logs</b></summary>

```
Jan 22 02:59:48 uut-ct2 systemd[1]: Starting telegraf.service - Telegraf...
Jan 22 02:59:48 uut-ct2 (telegraf)[6690]: telegraf.service: Referenced but unset environment variable evaluates to an empty string: TELEGRAF_OPTS
Jan 22 02:59:48 uut-ct2 telegraf[6690]: 2025-01-22T02:59:48Z I! Loading config: /etc/telegraf/telegraf.conf
Jan 22 02:59:48 uut-ct2 telegraf[6690]: 2025-01-22T02:59:48Z I! Loading config: /etc/telegraf/telegraf.d/inputs.conf
Jan 22 02:59:48 uut-ct2 telegraf[6690]: 2025-01-22T02:59:48Z I! Loading config: /etc/telegraf/telegraf.d/output-localhost.conf
Jan 22 02:59:48 uut-ct2 telegraf[6690]: 2025-01-22T02:59:48Z I! Starting Telegraf 1.33.1 brought to you by InfluxData the makers of InfluxDB
Jan 22 02:59:48 uut-ct2 telegraf[6690]: 2025-01-22T02:59:48Z I! Available plugins: 236 inputs, 9 aggregators, 33 processors, 26 parsers, 63 outputs, 6 secret-stores
Jan 22 02:59:48 uut-ct2 telegraf[6690]: 2025-01-22T02:59:48Z I! Loaded inputs: cpu (2x) disk (2x) diskio (2x) interrupts kernel (2x) linux_sysctl_fs mem (2x) net netstat nstat processes (2x) swap (2x) system (2x)
Jan 22 02:59:48 uut-ct2 telegraf[6690]: 2025-01-22T02:59:48Z I! Loaded aggregators:
Jan 22 02:59:48 uut-ct2 telegraf[6690]: 2025-01-22T02:59:48Z I! Loaded processors:
Jan 22 02:59:48 uut-ct2 telegraf[6690]: 2025-01-22T02:59:48Z I! Loaded secretstores:
Jan 22 02:59:48 uut-ct2 telegraf[6690]: 2025-01-22T02:59:48Z I! Loaded outputs: influxdb_v2
Jan 22 02:59:48 uut-ct2 telegraf[6690]: 2025-01-22T02:59:48Z I! Tags enabled: host=uut-ct2
Jan 22 02:59:48 uut-ct2 telegraf[6690]: 2025-01-22T02:59:48Z I! [agent] Config: Interval:10s, Quiet:false, Hostname:"uut-ct2", Flush Interval:10s
Jan 22 02:59:48 uut-ct2 telegraf[6690]: 2025-01-22T02:59:48Z W! [agent] The default value of 'skip_processors_after_aggregators' will change to 'true' with Telegraf v1.40.0! If you need the current default behavior, please explicitly set the option to 'false'!
Jan 22 02:59:48 uut-ct2 telegraf[6690]: 2025-01-22T02:59:48Z W! DeprecationWarning: Value "false" for option "ignore_protocol_stats" of plugin "inputs.net" deprecated since version 1.27.3 and will be removed in 1.36.0: use the 'inputs.nstat' plugin instead for protocol stats
Jan 22 02:59:48 uut-ct2 systemd[1]: Started telegraf.service - Telegraf.
Jan 22 02:59:50 uut-ct2 telegraf[6690]: 2025-01-22T02:59:50Z W! [inputs.diskio] Unable to gather disk name for "sda14": error reading /dev/.udev/db/block:sda14: stat /dev/.udev/db/block:sda14: no such file or directory
Jan 22 02:59:50 uut-ct2 telegraf[6690]: 2025-01-22T02:59:50Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Jan 22 02:59:50 uut-ct2 telegraf[6690]: 2025-01-22T02:59:50Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Jan 22 02:59:50 uut-ct2 telegraf[6690]: 2025-01-22T02:59:50Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Jan 22 02:59:50 uut-ct2 telegraf[6690]: 2025-01-22T02:59:50Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Jan 22 02:59:50 uut-ct2 telegraf[6690]: 2025-01-22T02:59:50Z W! [inputs.diskio] Unable to gather disk name for "sda15": error reading /dev/.udev/db/block:sda15: stat /dev/.udev/db/block:sda15: no such file or directory
Jan 22 02:59:50 uut-ct2 telegraf[6690]: 2025-01-22T02:59:50Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Jan 22 02:59:50 uut-ct2 telegraf[6690]: 2025-01-22T02:59:50Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Jan 22 02:59:50 uut-ct2 telegraf[6690]: 2025-01-22T02:59:50Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Jan 22 02:59:50 uut-ct2 telegraf[6690]: 2025-01-22T02:59:50Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Jan 22 02:59:50 uut-ct2 telegraf[6690]: 2025-01-22T02:59:50Z W! [inputs.diskio] Unable to gather disk name for "sda14": error reading /dev/.udev/db/block:sda14: stat /dev/.udev/db/block:sda14: no such file or directory
Jan 22 02:59:50 uut-ct2 telegraf[6690]: 2025-01-22T02:59:50Z W! [inputs.diskio] Unable to gather disk name for "sda15": error reading /dev/.udev/db/block:sda15: stat /dev/.udev/db/block:sda15: no such file or directory
Jan 22 02:59:50 uut-ct2 telegraf[6690]: 2025-01-22T02:59:50Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Jan 22 02:59:50 uut-ct2 telegraf[6690]: 2025-01-22T02:59:50Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Jan 22 02:59:50 uut-ct2 telegraf[6690]: 2025-01-22T02:59:50Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Jan 22 02:59:50 uut-ct2 telegraf[6690]: 2025-01-22T02:59:50Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Jan 22 02:59:50 uut-ct2 telegraf[6690]: 2025-01-22T02:59:50Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Jan 22 02:59:50 uut-ct2 telegraf[6690]: 2025-01-22T02:59:50Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Jan 22 02:59:50 uut-ct2 telegraf[6690]: 2025-01-22T02:59:50Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Jan 22 02:59:50 uut-ct2 telegraf[6690]: 2025-01-22T02:59:50Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
```
</details>

<details>
<summary><b>LOKI Logs</b></summary>

```
Jan 22 02:59:34 uut-ct2 systemd[1]: Started loki.service - Loki service.
Jan 22 02:59:34 uut-ct2 loki[5517]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 22 02:59:34 uut-ct2 loki[5517]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 22 02:59:34 uut-ct2 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 02:59:34 uut-ct2 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 02:59:36 uut-ct2 systemd[1]: loki.service: Scheduled restart job, restart counter is at 1.
Jan 22 02:59:36 uut-ct2 systemd[1]: Started loki.service - Loki service.
Jan 22 02:59:36 uut-ct2 loki[5732]: mkdir /var/lib/loki: permission denied
Jan 22 02:59:36 uut-ct2 loki[5732]: error initialising module: ruler-storage
Jan 22 02:59:36 uut-ct2 loki[5732]: github.com/grafana/dskit/modules.(*Manager).initModule
Jan 22 02:59:36 uut-ct2 loki[5732]:         /src/loki/vendor/github.com/grafana/dskit/modules/modules.go:138
Jan 22 02:59:36 uut-ct2 loki[5732]: github.com/grafana/dskit/modules.(*Manager).InitModuleServices
Jan 22 02:59:36 uut-ct2 loki[5732]:         /src/loki/vendor/github.com/grafana/dskit/modules/modules.go:108
Jan 22 02:59:36 uut-ct2 loki[5732]: github.com/grafana/loki/v3/pkg/loki.(*Loki).Run
Jan 22 02:59:36 uut-ct2 loki[5732]:         /src/loki/pkg/loki/loki.go:492
Jan 22 02:59:36 uut-ct2 loki[5732]: main.main
Jan 22 02:59:36 uut-ct2 loki[5732]:         /src/loki/cmd/loki/main.go:129
Jan 22 02:59:36 uut-ct2 loki[5732]: runtime.main
Jan 22 02:59:36 uut-ct2 loki[5732]:         /usr/local/go/src/runtime/proc.go:272
Jan 22 02:59:36 uut-ct2 loki[5732]: runtime.goexit
Jan 22 02:59:36 uut-ct2 loki[5732]:         /usr/local/go/src/runtime/asm_amd64.s:1700
Jan 22 02:59:36 uut-ct2 loki[5732]: level=info ts=2025-01-22T02:59:36.874938678Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 22 02:59:36 uut-ct2 loki[5732]: level=info ts=2025-01-22T02:59:36.875188462Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 22 02:59:36 uut-ct2 loki[5732]: level=info ts=2025-01-22T02:59:36.876559025Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Jan 22 02:59:36 uut-ct2 loki[5732]: level=error ts=2025-01-22T02:59:36.878435479Z caller=log.go:216 msg="error running loki" err="mkdir /var/lib/loki: permission denied\nerror initialising module: ruler-storage\ngithub.com/grafana/dskit/modules.(*Manager).initModule\n\t/src/loki/vendor/github.com/grafana/dskit/modules/modules.go:138\ngithub.com/grafana/dskit/modules.(*Manager).InitModuleServices\n\t/src/loki/vendor/github.com/grafana/dskit/modules/modules.go:108\ngithub.com/grafana/loki/v3/pkg/loki.(*Loki).Run\n\t/src/loki/pkg/loki/loki.go:492\nmain.main\n\t/src/loki/cmd/loki/main.go:129\nruntime.main\n\t/usr/local/go/src/runtime/proc.go:272\nruntime.goexit\n\t/usr/local/go/src/runtime/asm_amd64.s:1700"
Jan 22 02:59:36 uut-ct2 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 02:59:36 uut-ct2 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 02:59:39 uut-ct2 systemd[1]: loki.service: Scheduled restart job, restart counter is at 2.
Jan 22 02:59:39 uut-ct2 systemd[1]: Started loki.service - Loki service.
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.110386672Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.110423109Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.114627672Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.117358399Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.172µs distinct_users_len=0 distinct_users=
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.117395528Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.117616799Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.117615051Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.117647215Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.117674175Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.120276795Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.121280518Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.123767463Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.123781088Z caller=module_service.go:82 msg=starting module=server
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.123834252Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.123850815Z caller=module_service.go:82 msg=starting module=memberlist-kv
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.123867666Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.123879366Z caller=module_service.go:82 msg=starting module=ring
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.123914356Z caller=module_service.go:82 msg=starting module=store
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.123924982Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.123939357Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.123979762Z caller=module_service.go:82 msg=starting module=analytics
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.124003819Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=uut-ct2 ring=scheduler
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.124011062Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.124106349Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.124116568Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.124141624Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.124160499Z caller=module_service.go:82 msg=starting module=ingester-querier
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.124219437Z caller=module_service.go:82 msg=starting module=ruler
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.124237691Z caller=ruler.go:533 msg="ruler up and running"
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.124246662Z caller=module_service.go:82 msg=starting module=compactor
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.124259743Z caller=module_service.go:82 msg=starting module=distributor
Jan 22 02:59:39 uut-ct2 loki[6078]: level=error ts=2025-01-22T02:59:39.124286974Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.12430468Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.124332837Z caller=ring.go:316 component=distributor msg="ring doesn't exist in KV store yet"
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.124342727Z caller=module_service.go:82 msg=starting module=ingester
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.124360901Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.124369761Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=uut-ct2 ring=compactor
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.124377555Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.124390486Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.124408027Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=uut-ct2 ring=distributor
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.124425681Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=65.902µs errors=false
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.124435369Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.124472321Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.124479304Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.124549705Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.124574978Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=215.109µs errors=false
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.124585588Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.12459199Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=231.91µs
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.124648097Z caller=wal.go:156 msg=started component=wal
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.124857503Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.124888991Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.124957537Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=9.301303586s
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.125117776Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.235954691Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.236015762Z caller=module_service.go:82 msg=starting module=query-scheduler
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.236087044Z caller=module_service.go:82 msg=starting module=querier
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.23612278Z caller=module_service.go:82 msg=starting module=query-frontend
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.270114508Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Jan 22 02:59:39 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:39.270178506Z caller=loki.go:542 msg="Loki started" startup_time=169.987848ms
Jan 22 02:59:42 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:42.236228019Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Jan 22 02:59:42 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:42.236251265Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Jan 22 02:59:44 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:44.270873143Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Jan 22 02:59:44 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:44.270927083Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Jan 22 02:59:49 uut-ct2 systemd[1]: Stopping loki.service - Loki service...
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.045331566Z caller=signals.go:62 msg="=== received SIGINT/SIGTERM ===\n*** exiting"
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.045605689Z caller=manager.go:267 msg="stopping user managers"
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.045617461Z caller=manager.go:281 msg="all user managers stopped"
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.045625025Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.045649Z caller=module_service.go:120 msg="module stopped" module=ruler
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.045810643Z caller=wal.go:144 msg=stopped component=wal
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.045824418Z caller=lifecycler.go:594 component=ingester msg="lifecycler loop() exited gracefully" ring=ingester
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.045839106Z caller=lifecycler.go:977 component=ingester msg="changing instance state from" old_state=ACTIVE new_state=LEAVING ring=ingester
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.045856314Z caller=basic_lifecycler.go:240 component=distributor msg="ring lifecycler is shutting down" ring=distributor
Jan 22 02:59:49 uut-ct2 loki[6078]: level=error ts=2025-01-22T02:59:49.045858604Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.045887066Z caller=compactor.go:475 msg="compactor exiting"
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.045902795Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=compactor
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.04592199Z caller=lifecycler.go:1056 component=ingester msg="transfers are disabled"
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.045928952Z caller=lifecycler.go:1073 component=ingester msg="lifecycler entering final sleep before shutdown" final_sleep=0s
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.045978635Z caller=lifecycler.go:646 component=ingester msg="instance removed from the KV store" ring=ingester
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.045983736Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=compactor
Jan 22 02:59:49 uut-ct2 loki[6078]: level=error ts=2025-01-22T02:59:49.046009659Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.046019131Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=compactor
Jan 22 02:59:49 uut-ct2 loki[6078]: level=error ts=2025-01-22T02:59:49.046027011Z caller=compactor.go:534 msg="failed to run compaction" err="context canceled"
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.046034705Z caller=compactor.go:592 msg="compactor started"
Jan 22 02:59:49 uut-ct2 loki[6078]: level=error ts=2025-01-22T02:59:49.046046197Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.046063814Z caller=basic_lifecycler.go:405 component=distributor msg="unregistering instance from ring" ring=distributor
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.046096605Z caller=basic_lifecycler.go:280 component=distributor msg="instance removed from the ring" ring=distributor
Jan 22 02:59:49 uut-ct2 loki[6078]: level=error ts=2025-01-22T02:59:49.046117975Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.046135938Z caller=module_service.go:120 msg="module stopped" module=distributor
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.046145596Z caller=module_service.go:120 msg="module stopped" module=compactor
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.046168414Z caller=module_service.go:120 msg="module stopped" module=ingester
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.046567464Z caller=module_service.go:120 msg="module stopped" module=querier
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.046615277Z caller=module_service.go:120 msg="module stopped" module=ingester-querier
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.046776425Z caller=table_manager.go:77 index-store=tsdb-2024-05-30 msg="stopping table manager"
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.046787566Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.046797915Z caller=module_service.go:120 msg="module stopped" module=store
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.236600637Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.546572048Z caller=module_service.go:120 msg="module stopped" module=query-frontend
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.546609637Z caller=module_service.go:120 msg="module stopped" module=query-frontend-tripperware
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.546639019Z caller=module_service.go:120 msg="module stopped" module=query-scheduler
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.546657423Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=scheduler
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.546751628Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=scheduler
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.546759981Z caller=module_service.go:120 msg="module stopped" module=cache-generation-loader
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.546784479Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=scheduler
Jan 22 02:59:49 uut-ct2 loki[6078]: level=info ts=2025-01-22T02:59:49.546798515Z caller=module_service.go:120 msg="module stopped" module=query-scheduler-ring
Jan 22 03:00:19 uut-ct2 loki[6078]: level=info ts=2025-01-22T03:00:19.129391149Z caller=module_service.go:120 msg="module stopped" module=analytics
Jan 22 03:00:19 uut-ct2 loki[6078]: level=info ts=2025-01-22T03:00:19.140464128Z caller=module_service.go:120 msg="module stopped" module=ring
Jan 22 03:00:19 uut-ct2 loki[6078]: level=info ts=2025-01-22T03:00:19.140506269Z caller=module_service.go:120 msg="module stopped" module=memberlist-kv
Jan 22 03:00:19 uut-ct2 loki[6078]: level=info ts=2025-01-22T03:00:19.140899178Z caller=modules.go:1917 msg="server stopped"
Jan 22 03:00:19 uut-ct2 loki[6078]: level=info ts=2025-01-22T03:00:19.140915439Z caller=module_service.go:120 msg="module stopped" module=server
Jan 22 03:00:19 uut-ct2 loki[6078]: level=info ts=2025-01-22T03:00:19.140931238Z caller=loki.go:542 msg="Loki stopped" running_time=40.040741542s
Jan 22 03:00:19 uut-ct2 systemd[1]: loki.service: Deactivated successfully.
Jan 22 03:00:19 uut-ct2 systemd[1]: Stopped loki.service - Loki service.
Jan 22 03:00:19 uut-ct2 systemd[1]: Started loki.service - Loki service.
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.223728754Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.223952139Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.227375741Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.231657331Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.231801969Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.554µs distinct_users_len=0 distinct_users=
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.231838086Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.232043087Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.232084303Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.232106865Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.237366525Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.237804366Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.240435068Z caller=module_service.go:82 msg=starting module=server
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.240572203Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.240594234Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.240604832Z caller=module_service.go:82 msg=starting module=memberlist-kv
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.240624689Z caller=module_service.go:82 msg=starting module=ring
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.240638567Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.240688197Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.240702525Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.240763166Z caller=module_service.go:82 msg=starting module=store
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.240778515Z caller=module_service.go:82 msg=starting module=analytics
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.240799921Z caller=module_service.go:82 msg=starting module=ingester-querier
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.240808332Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=uut-ct2 ring=scheduler
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.240818741Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.240961626Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.24097436Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.241010457Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.241034652Z caller=module_service.go:82 msg=starting module=ruler
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.241038457Z caller=module_service.go:82 msg=starting module=compactor
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.241048658Z caller=ruler.go:533 msg="ruler up and running"
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.241086617Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.241112656Z caller=module_service.go:82 msg=starting module=ingester
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.241126422Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.241149795Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.241158901Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=uut-ct2 ring=compactor
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.241168268Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.24118455Z caller=module_service.go:82 msg=starting module=distributor
Jan 22 03:00:19 uut-ct2 loki[6785]: level=error ts=2025-01-22T03:00:19.241233881Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.24129268Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=uut-ct2 ring=distributor
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.241393857Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.241414735Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=289.867µs errors=false
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.241425736Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.241626539Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=501.109µs errors=false
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.241642939Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.241651184Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=525.915µs
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.241707469Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.24174038Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.241793308Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.241899695Z caller=wal.go:156 msg=started component=wal
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.241925183Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=2.369551669s
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.42070798Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.420837911Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.42884358Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.428894671Z caller=module_service.go:82 msg=starting module=query-scheduler
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.428976187Z caller=module_service.go:82 msg=starting module=query-frontend
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.429038862Z caller=module_service.go:82 msg=starting module=querier
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.581218784Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Jan 22 03:00:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:19.581272634Z caller=loki.go:542 msg="Loki started" startup_time=375.364358ms
Jan 22 03:00:22 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:22.429181821Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Jan 22 03:00:22 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:22.429201221Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Jan 22 03:00:24 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:24.581767658Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Jan 22 03:00:24 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:24.581817931Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Jan 22 03:00:29 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:29.429308989Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Jan 22 03:00:49 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:49.242077195Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Jan 22 03:00:49 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:49.242102493Z caller=recalculate_owned_streams.go:63 msg="detected ring changes, re-evaluating streams ownership"
Jan 22 03:00:49 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:00:49.242112481Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Jan 22 03:01:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:01:19.231878851Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 22 03:01:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:01:19.242375524Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Jan 22 03:01:19 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:01:19.242404117Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Jan 22 03:01:49 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:01:49.241961035Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Jan 22 03:01:49 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:01:49.241991692Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Jan 22 03:02:03 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:02:03.753941017Z caller=roundtrip.go:359 org_id=fake traceID=6e1c9fd6489cb022 msg="executing query" type=range query="{job=\"loki.source.journal.read\"}" start=2025-01-22T02:57:03.752784932Z end=2025-01-22T03:02:03.752784932Z start_delta=5m0.001154372s end_delta=1.154492ms length=5m0s step=1000 query_hash=1494052604
Jan 22 03:02:03 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:02:03.754964135Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=false table=index_20110 wait_for_lock=742ns
Jan 22 03:02:03 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:02:03.754989022Z caller=table_manager.go:204 index-store=tsdb-2024-05-30 msg="downloading all files for table" table=index_20110
Jan 22 03:02:03 uut-ct2 loki[6785]: ts=2025-01-22T03:02:03.75516597Z caller=spanlogger.go:111 table-name=index_20110 user=fake caller=log.go:168 level=info msg="init index set" duration=111.948µs success=true
Jan 22 03:02:03 uut-ct2 loki[6785]: ts=2025-01-22T03:02:03.755170309Z caller=spanlogger.go:111 table-name=index_20110 user-id=fake user=fake caller=log.go:168 level=info msg="init index set" duration=81.662µs success=true
Jan 22 03:02:03 uut-ct2 loki[6785]: ts=2025-01-22T03:02:03.755184965Z caller=spanlogger.go:111 table-name=index_20110 user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=111.948µs
Jan 22 03:02:03 uut-ct2 loki[6785]: ts=2025-01-22T03:02:03.75519296Z caller=spanlogger.go:111 table-name=index_20110 user-id=fake user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=81.662µs
Jan 22 03:02:03 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:02:03.755269874Z caller=metrics.go:409 org_id=fake traceID=6e1c9fd6489cb022 latency=fast query_type=stats start=2025-01-22T02:56:33Z end=2025-01-22T03:02:03Z start_delta=5m30.755268111s end_delta=755.268311ms length=5m30s duration=565.721µs status=200 query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 total_entries=1
Jan 22 03:02:03 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:02:03.75678468Z caller=engine.go:263 component=querier org_id=fake traceID=6e1c9fd6489cb022 msg="executing query" query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 type=range length=5m0s step=1s
Jan 22 03:02:03 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:02:03.758747075Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20110 wait_for_lock=842ns
Jan 22 03:02:03 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:02:03.759087937Z caller=metrics.go:237 component=querier org_id=fake traceID=6e1c9fd6489cb022 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.006285553s end_delta=6.285693ms step=1s duration=2.248836ms status=200 limit=2 returned_lines=2 throughput=57MB total_bytes=129kB total_bytes_structured_metadata=7.2kB lines_per_second=402430 total_lines=905 post_filter_lines=905 total_entries=2 store_chunks_download_time=0s queue_time=55.743µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=117.372µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=11 ingester_requests=1 ingester_chunk_head_bytes=129kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=905 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 22 03:02:03 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:02:03.760333916Z caller=metrics.go:237 component=frontend org_id=fake traceID=6e1c9fd6489cb022 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.007540378s end_delta=7.540518ms step=1s duration=6.254072ms status=200 limit=2 returned_lines=0 throughput=21MB total_bytes=129kB total_bytes_structured_metadata=7.2kB lines_per_second=144705 total_lines=905 post_filter_lines=905 total_entries=2 store_chunks_download_time=0s queue_time=56µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=117.372µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=11 ingester_requests=1 ingester_chunk_head_bytes=129kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=905 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 22 03:02:04 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:02:04.522935753Z caller=roundtrip.go:359 org_id=fake traceID=5d319744b98b91d3 msg="executing query" type=range query="{job=~\"loki.*|systemd-journal|alloy.*\"}" start=2025-01-22T02:57:04Z end=2025-01-22T03:02:04.521845418Z start_delta=5m0.522933008s end_delta=1.08771ms length=5m0.521845418s step=1000 query_hash=678938088
Jan 22 03:02:04 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:02:04.523613123Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20110 wait_for_lock=961ns
Jan 22 03:02:04 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:02:04.523911547Z caller=metrics.go:409 org_id=fake traceID=5d319744b98b91d3 latency=fast query_type=stats start=2025-01-22T02:56:34Z end=2025-01-22T03:02:04Z start_delta=5m30.523909723s end_delta=523.909854ms length=5m30s duration=448.933µs status=200 query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 total_entries=1
Jan 22 03:02:04 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:02:04.524650014Z caller=engine.go:263 component=querier org_id=fake traceID=5d319744b98b91d3 msg="executing query" query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 type=range length=5m0.521845418s step=1s
Jan 22 03:02:04 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:02:04.525995921Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20110 wait_for_lock=1.092µs
Jan 22 03:02:04 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:02:04.526246571Z caller=metrics.go:237 component=querier org_id=fake traceID=5d319744b98b91d3 latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m0.521845418s start_delta=5m0.526233036s end_delta=4.387798ms step=1s duration=1.550402ms status=200 limit=10 returned_lines=10 throughput=84MB total_bytes=130kB total_bytes_structured_metadata=7.3kB lines_per_second=589524 total_lines=914 post_filter_lines=914 total_entries=10 store_chunks_download_time=0s queue_time=24.856µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=109.528µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=11 ingester_requests=1 ingester_chunk_head_bytes=130kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=914 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 22 03:02:04 uut-ct2 loki[6785]: level=info ts=2025-01-22T03:02:04.526803624Z caller=metrics.go:237 component=frontend org_id=fake traceID=5d319744b98b91d3 latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m0.521845418s start_delta=5m0.526794427s end_delta=4.94913ms step=1s duration=3.719607ms status=200 limit=10 returned_lines=0 throughput=35MB total_bytes=130kB total_bytes_structured_metadata=7.3kB lines_per_second=245724 total_lines=914 post_filter_lines=914 total_entries=10 store_chunks_download_time=0s queue_time=25µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=109.528µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=11 ingester_requests=1 ingester_chunk_head_bytes=130kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=914 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
```
</details>

<details>
<summary><b>ALLOY Logs</b></summary>

```
Jan 22 03:00:19 uut-ct2 systemd[1]: Started alloy.service - Vendor-agnostic OpenTelemetry Collector distribution with programmable pipelines.
Jan 22 03:00:20 uut-ct2 alloy[6896]: ts=2025-01-22T03:00:20.085369974Z level=info "boringcrypto enabled"=false
Jan 22 03:00:20 uut-ct2 alloy[6896]: ts=2025-01-22T03:00:20.081666281Z level=info source=/go/pkg/mod/github.com/!kim!machine!gun/automemlimit@v0.6.0/memlimit/memlimit.go:170 msg="memory is not limited, skipping: %v" package=github.com/KimMachineGun/automemlimit/memlimit !BADKEY="memory is not limited"
Jan 22 03:00:20 uut-ct2 alloy[6896]: ts=2025-01-22T03:00:20.085438111Z level=info msg="no peer discovery configured: both join and discover peers are empty" service=cluster
Jan 22 03:00:20 uut-ct2 alloy[6896]: ts=2025-01-22T03:00:20.085445474Z level=info msg="starting complete graph evaluation" controller_path=/ controller_id="" trace_id=6511a4153440798f5f9fc1da1b9a1bb4
Jan 22 03:00:20 uut-ct2 alloy[6896]: ts=2025-01-22T03:00:20.085457757Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=6511a4153440798f5f9fc1da1b9a1bb4 node_id=labelstore duration=8.866µs
Jan 22 03:00:20 uut-ct2 alloy[6896]: ts=2025-01-22T03:00:20.085466894Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=6511a4153440798f5f9fc1da1b9a1bb4 node_id=loki.relabel.journal duration=346.082µs
Jan 22 03:00:20 uut-ct2 alloy[6896]: ts=2025-01-22T03:00:20.085475199Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=6511a4153440798f5f9fc1da1b9a1bb4 node_id=remotecfg duration=62.025µs
Jan 22 03:00:20 uut-ct2 alloy[6896]: ts=2025-01-22T03:00:20.085483415Z level=info msg="applying non-TLS config to HTTP server" service=http
Jan 22 03:00:20 uut-ct2 alloy[6896]: ts=2025-01-22T03:00:20.085490187Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=6511a4153440798f5f9fc1da1b9a1bb4 node_id=http duration=6.783µs
Jan 22 03:00:20 uut-ct2 alloy[6896]: ts=2025-01-22T03:00:20.085497942Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=6511a4153440798f5f9fc1da1b9a1bb4 node_id=cluster duration=3.416µs
Jan 22 03:00:20 uut-ct2 alloy[6896]: ts=2025-01-22T03:00:20.085505926Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=6511a4153440798f5f9fc1da1b9a1bb4 node_id=livedebugging duration=8.937µs
Jan 22 03:00:20 uut-ct2 alloy[6896]: ts=2025-01-22T03:00:20.085513701Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=6511a4153440798f5f9fc1da1b9a1bb4 node_id=ui duration=1.713µs
Jan 22 03:00:20 uut-ct2 alloy[6896]: ts=2025-01-22T03:00:20.085521736Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=6511a4153440798f5f9fc1da1b9a1bb4 node_id=otel duration=16.41µs
Jan 22 03:00:20 uut-ct2 alloy[6896]: ts=2025-01-22T03:00:20.085530011Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=6511a4153440798f5f9fc1da1b9a1bb4 node_id=loki.write.localhost duration=846.231µs
Jan 22 03:00:20 uut-ct2 alloy[6896]: ts=2025-01-22T03:00:20.085538557Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=6511a4153440798f5f9fc1da1b9a1bb4 node_id=loki.source.journal.read duration=1.048926ms
Jan 22 03:00:20 uut-ct2 alloy[6896]: ts=2025-01-22T03:00:20.085546812Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=6511a4153440798f5f9fc1da1b9a1bb4 node_id=tracing duration=19.136µs
Jan 22 03:00:20 uut-ct2 alloy[6896]: ts=2025-01-22T03:00:20.0855563Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=6511a4153440798f5f9fc1da1b9a1bb4 node_id=logging duration=206.374µs
Jan 22 03:00:20 uut-ct2 alloy[6896]: ts=2025-01-22T03:00:20.085567891Z level=info msg="finished complete graph evaluation" controller_path=/ controller_id="" trace_id=6511a4153440798f5f9fc1da1b9a1bb4 duration=2.736327ms
Jan 22 03:00:20 uut-ct2 alloy[6896]: ts=2025-01-22T03:00:20.085639773Z level=info msg="scheduling loaded components and services"
Jan 22 03:00:20 uut-ct2 alloy[6896]: ts=2025-01-22T03:00:20.085730932Z level=info msg="starting cluster node" service=cluster peers_count=0 peers="" advertise_addr=127.0.0.1:12345
Jan 22 03:00:20 uut-ct2 alloy[6896]: ts=2025-01-22T03:00:20.085830357Z level=info msg="peers changed" service=cluster peers_count=1 peers=uut-ct2
Jan 22 03:00:20 uut-ct2 alloy[6896]: ts=2025-01-22T03:00:20.086875997Z level=info msg="now listening for http traffic" service=http addr=0.0.0.0:12345
Jan 22 03:00:21 uut-ct2 alloy[6896]: ts=2025-01-22T03:00:21.086821856Z level=info msg="peers changed" service=cluster peers_count=1 peers=uut-ct2
```
</details>


## Process Information

<details>
<summary><b>INFLUXD Processes</b></summary>

```
COMMAND  PID     USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
influxd 6603 influxdb  cwd       DIR               0,60      4096 243730 /
influxd 6603 influxdb  rtd       DIR               0,60      4096 243730 /
influxd 6603 influxdb  txt       REG               0,60 121321064 627331 /usr/bin/influxd
influxd 6603 influxdb  mem       REG               0,60   4194304 627399 /var/lib/influxdb/engine/data/dfbebe94496293b3/_series/07/0000
influxd 6603 influxdb  mem       REG               0,60   4194304 627398 /var/lib/influxdb/engine/data/dfbebe94496293b3/_series/06/0000
influxd 6603 influxdb  mem       REG               0,60   4194304 627393 /var/lib/influxdb/engine/data/dfbebe94496293b3/_series/05/0000
influxd 6603 influxdb  mem       REG               0,60   4194304 627392 /var/lib/influxdb/engine/data/dfbebe94496293b3/_series/04/0000
influxd 6603 influxdb  mem       REG               0,60   4194304 627391 /var/lib/influxdb/engine/data/dfbebe94496293b3/_series/03/0000
influxd 6603 influxdb  mem       REG               0,60   4194304 627390 /var/lib/influxdb/engine/data/dfbebe94496293b3/_series/02/0000
influxd 6603 influxdb  mem       REG               0,60   4194304 627375 /var/lib/influxdb/engine/data/dfbebe94496293b3/_series/01/0000
influxd 6603 influxdb  mem       REG               0,60   4194304 627372 /var/lib/influxdb/engine/data/dfbebe94496293b3/_series/00/0000
influxd 6603 influxdb  mem-W     REG               0,60    131072 627233 /var/lib/influxdb/influxd.bolt
influxd 6603 influxdb    0r      CHR                1,3       0t0     56 /dev/null
influxd 6603 influxdb    1u     unix 0xffff9163743c9540       0t0 145750 type=STREAM (CONNECTED)
influxd 6603 influxdb    2u     unix 0xffff9163743c9540       0t0 145750 type=STREAM (CONNECTED)
influxd 6603 influxdb    3uW     REG               0,60    131072 627233 /var/lib/influxdb/influxd.bolt
influxd 6603 influxdb    4u  a_inode               0,14         0  12422 [eventpoll:5,8,9]
influxd 6603 influxdb    5r     FIFO               0,13       0t0 146599 pipe
influxd 6603 influxdb    6w     FIFO               0,13       0t0 146599 pipe
influxd 6603 influxdb    7u      REG               0,60    122880 627234 /var/lib/influxdb/influxd.sqlite
influxd 6603 influxdb    8u     IPv6             144865       0t0    TCP *:8086 (LISTEN)
influxd 6603 influxdb    9u     IPv6             148837       0t0    TCP localhost:8086->localhost:42540 (ESTABLISHED)
influxd 6603 influxdb   10w      REG               0,60   4194304 627372 /var/lib/influxdb/engine/data/dfbebe94496293b3/_series/00/0000
influxd 6603 influxdb   11w      REG               0,60   4194304 627375 /var/lib/influxdb/engine/data/dfbebe94496293b3/_series/01/0000
influxd 6603 influxdb   12w      REG               0,60   4194304 627390 /var/lib/influxdb/engine/data/dfbebe94496293b3/_series/02/0000
influxd 6603 influxdb   13w      REG               0,60   4194304 627391 /var/lib/influxdb/engine/data/dfbebe94496293b3/_series/03/0000
influxd 6603 influxdb   14w      REG               0,60   4194304 627392 /var/lib/influxdb/engine/data/dfbebe94496293b3/_series/04/0000
influxd 6603 influxdb   15w      REG               0,60   4194304 627393 /var/lib/influxdb/engine/data/dfbebe94496293b3/_series/05/0000
influxd 6603 influxdb   16w      REG               0,60   4194304 627398 /var/lib/influxdb/engine/data/dfbebe94496293b3/_series/06/0000
influxd 6603 influxdb   17w      REG               0,60   4194304 627399 /var/lib/influxdb/engine/data/dfbebe94496293b3/_series/07/0000
influxd 6603 influxdb   18w      REG               0,60        36 627402 /var/lib/influxdb/engine/data/dfbebe94496293b3/autogen/1/index/3/L0-00000001.tsl
influxd 6603 influxdb   19w      REG               0,60        72 627403 /var/lib/influxdb/engine/data/dfbebe94496293b3/autogen/1/index/1/L0-00000001.tsl
influxd 6603 influxdb   20w      REG               0,60       144 627405 /var/lib/influxdb/engine/data/dfbebe94496293b3/autogen/1/index/2/L0-00000001.tsl
influxd 6603 influxdb   21w      REG               0,60        54 627413 /var/lib/influxdb/engine/data/dfbebe94496293b3/autogen/1/index/4/L0-00000001.tsl
influxd 6603 influxdb   22w      REG               0,60        72 627409 /var/lib/influxdb/engine/data/dfbebe94496293b3/autogen/1/index/0/L0-00000001.tsl
influxd 6603 influxdb   23u      REG               0,60    137895 627422 /var/lib/influxdb/engine/wal/dfbebe94496293b3/autogen/1/_00001.wal
influxd 6603 influxdb   25w      REG               0,60       126 627416 /var/lib/influxdb/engine/data/dfbebe94496293b3/autogen/1/index/6/L0-00000001.tsl
influxd 6603 influxdb   26w      REG               0,60       108 627415 /var/lib/influxdb/engine/data/dfbebe94496293b3/autogen/1/index/5/L0-00000001.tsl
influxd 6603 influxdb   28w      REG               0,60        18 627419 /var/lib/influxdb/engine/data/dfbebe94496293b3/autogen/1/index/7/L0-00000001.tsl
```
</details>

<details>
<summary><b>TELEGRAF Processes</b></summary>

```
COMMAND   PID     USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
telegraf 6690 telegraf  cwd       DIR               0,60      4096 243730 /
telegraf 6690 telegraf  rtd       DIR               0,60      4096 243730 /
telegraf 6690 telegraf  txt       REG               0,60 277479576 627348 /usr/bin/telegraf
telegraf 6690 telegraf    0r      CHR                1,3       0t0     56 /dev/null
telegraf 6690 telegraf    1u     unix 0xffff91638205e600       0t0 145956 type=STREAM (CONNECTED)
telegraf 6690 telegraf    2u     unix 0xffff91638205e600       0t0 145956 type=STREAM (CONNECTED)
telegraf 6690 telegraf    3u     unix 0xffff91638205e1c0       0t0 145959 type=DGRAM (CONNECTED)
telegraf 6690 telegraf    4u  a_inode               0,14         0  12422 [eventpoll:3,5,22]
telegraf 6690 telegraf    5u  a_inode               0,14         0  12422 [eventfd:36]
telegraf 6690 telegraf   22u     IPv4             146833       0t0    TCP localhost:42540->localhost:8086 (ESTABLISHED)
```
</details>

<details>
<summary><b>LOKI Processes</b></summary>

```
COMMAND  PID USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
loki    6785 loki  cwd       DIR               0,60      4096 243730 /
loki    6785 loki  rtd       DIR               0,60      4096 243730 /
loki    6785 loki  txt       REG               0,60 102408344 627386 /usr/bin/loki
loki    6785 loki    0r      CHR                1,3       0t0     56 /dev/null
loki    6785 loki    1u     unix 0xffff916383fcdd80       0t0 149696 type=STREAM (CONNECTED)
loki    6785 loki    2u     unix 0xffff916383fcdd80       0t0 149696 type=STREAM (CONNECTED)
loki    6785 loki    3u     unix 0xffff91638205a640       0t0 148853 @0002f type=DGRAM (UNCONNECTED)
loki    6785 loki    4u  a_inode               0,14         0  12422 [eventpoll:3,5,6,7,8,9,12,13,14,15,16,17,18,19,20,21,22,25,26,27,28]
loki    6785 loki    5u  a_inode               0,14         0  12422 [eventfd:35]
loki    6785 loki    6u     IPv4             149836       0t0    UDP localhost:48591->localhost:6831 
loki    6785 loki    7u     unix 0xffff91638205dd80       0t0 148855 type=DGRAM (CONNECTED)
loki    6785 loki    8u     IPv6             149843       0t0    TCP *:3100 (LISTEN)
loki    6785 loki    9u     IPv6             149844       0t0    TCP *:9095 (LISTEN)
loki    6785 loki   10w      REG               0,82         0    695 /tmp/loki/tsdb-shipper-active/wal/filesystem_2024-05-30/1737514819/00000000
loki    6785 loki   11w      REG               0,82    229323    696 /tmp/loki/wal/00000001
loki    6785 loki   12u     IPv4             147168       0t0    TCP localhost:53936->localhost:9095 (ESTABLISHED)
loki    6785 loki   13u     IPv6             149043       0t0    TCP localhost:9095->localhost:53936 (ESTABLISHED)
loki    6785 loki   14u     IPv4             149045       0t0    TCP localhost:53944->localhost:9095 (ESTABLISHED)
loki    6785 loki   15u     IPv6             148190       0t0    TCP localhost:9095->localhost:53944 (ESTABLISHED)
loki    6785 loki   16u     IPv6             147340       0t0    TCP localhost:3100->localhost:48780 (ESTABLISHED)
loki    6785 loki   17u     IPv4             148332       0t0    TCP localhost:53948->localhost:9095 (ESTABLISHED)
loki    6785 loki   18u     IPv6             150145       0t0    TCP localhost:9095->localhost:53948 (ESTABLISHED)
loki    6785 loki   19u     IPv4             150347       0t0    TCP localhost:53960->localhost:9095 (ESTABLISHED)
loki    6785 loki   20u     IPv6             151556       0t0    TCP localhost:9095->localhost:53960 (ESTABLISHED)
loki    6785 loki   21u     IPv4             150454       0t0    TCP localhost:52028->localhost:9095 (ESTABLISHED)
loki    6785 loki   22u     IPv6             150814       0t0    TCP localhost:9095->localhost:52028 (ESTABLISHED)
loki    6785 loki   23u  a_inode               0,14         0  12422 [pidfd:6785]
loki    6785 loki   25u     IPv4             206992       0t0    TCP uut-ct2:40018->uut-ct2:9095 (ESTABLISHED)
loki    6785 loki   26u     IPv6             209053       0t0    TCP uut-ct2:9095->uut-ct2:40018 (ESTABLISHED)
loki    6785 loki   27u     IPv4             206993       0t0    TCP localhost:44624->localhost:9095 (ESTABLISHED)
loki    6785 loki   28u     IPv6             209055       0t0    TCP localhost:9095->localhost:44624 (ESTABLISHED)
```
</details>

<details>
<summary><b>ALLOY Processes</b></summary>

```
COMMAND  PID  USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
alloy   6896 alloy  cwd       DIR               0,60      4096 661544 /var/lib/alloy
alloy   6896 alloy  rtd       DIR               0,60      4096 243730 /
alloy   6896 alloy  txt       REG               0,60 303806752 627394 /usr/bin/alloy
alloy   6896 alloy  mem       REG               0,60    772248 593467 /usr/lib/x86_64-linux-gnu/libzstd.so.1.5.6
alloy   6896 alloy  mem       REG               0,60   8388608 626610 /var/log/journal/70017234f51642008dbce1a66079bc19/system.journal
alloy   6896 alloy  mem       REG               0,60    939360 593447 /usr/lib/x86_64-linux-gnu/libsystemd.so.0.39.0
alloy   6896 alloy  mem       REG               0,60     51616 593357 /usr/lib/x86_64-linux-gnu/libcap.so.2.66
alloy   6896 alloy  mem       REG               0,60   2182752 593351 /usr/lib/x86_64-linux-gnu/libc.so.6
alloy   6896 alloy  mem       REG               0,60     14488 593366 /usr/lib/x86_64-linux-gnu/libdl.so.2
alloy   6896 alloy  mem       REG               0,60     14488 593431 /usr/lib/x86_64-linux-gnu/libpthread.so.0
alloy   6896 alloy  mem       REG               0,60    244816 593329 /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2
alloy   6896 alloy    0r      CHR                1,3       0t0     56 /dev/null
alloy   6896 alloy    1u     unix 0xffff916317ed2640       0t0 148081 type=STREAM (CONNECTED)
alloy   6896 alloy    2u     unix 0xffff916317ed2640       0t0 148081 type=STREAM (CONNECTED)
alloy   6896 alloy    3u     IPv6             147162       0t0    TCP *:12345 (LISTEN)
alloy   6896 alloy    4u  a_inode               0,14         0  12422 [eventpoll:3,5,9]
alloy   6896 alloy    5r     FIFO               0,13       0t0 149003 pipe
alloy   6896 alloy    6w     FIFO               0,13       0t0 149003 pipe
alloy   6896 alloy    7r  a_inode               0,14         0  12422 inotify
alloy   6896 alloy    8r      REG               0,60   8388608 626610 /var/log/journal/70017234f51642008dbce1a66079bc19/system.journal
alloy   6896 alloy    9u     IPv4             150144       0t0    TCP localhost:48780->localhost:3100 (ESTABLISHED)
```
</details>

