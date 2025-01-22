# Test Results: 2025-01-22T04:04:53Z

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
Jan 22 04:01:18 uut-ct2 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 04:01:21 uut-ct2 systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 22 04:01:21 uut-ct2 influxd-systemd-start.sh[2065]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 04:01:21 uut-ct2 influxd-systemd-start.sh[2064]: ts=2025-01-22T04:01:21.653770Z lvl=info msg="Welcome to InfluxDB" log_id=0uF2a_yG000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Jan 22 04:01:21 uut-ct2 influxd-systemd-start.sh[2064]: ts=2025-01-22T04:01:21.659017Z lvl=info msg="Resources opened" log_id=0uF2a_yG000 service=bolt path=/var/lib/influxdb/influxd.bolt
Jan 22 04:01:21 uut-ct2 influxd-systemd-start.sh[2064]: ts=2025-01-22T04:01:21.659190Z lvl=info msg="Resources opened" log_id=0uF2a_yG000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Jan 22 04:01:21 uut-ct2 influxd-systemd-start.sh[2064]: ts=2025-01-22T04:01:21.661679Z lvl=info msg="Bringing up metadata migrations" log_id=0uF2a_yG000 service="KV migrations" migration_count=20
Jan 22 04:01:21 uut-ct2 influxd-systemd-start.sh[2080]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 04:01:21 uut-ct2 influxd-systemd-start.sh[2064]: ts=2025-01-22T04:01:21.712362Z lvl=info msg="Bringing up metadata migrations" log_id=0uF2a_yG000 service="SQL migrations" migration_count=8
Jan 22 04:01:21 uut-ct2 influxd-systemd-start.sh[2064]: ts=2025-01-22T04:01:21.738643Z lvl=info msg="Using data dir" log_id=0uF2a_yG000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Jan 22 04:01:21 uut-ct2 influxd-systemd-start.sh[2064]: ts=2025-01-22T04:01:21.738809Z lvl=info msg="Compaction settings" log_id=0uF2a_yG000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Jan 22 04:01:21 uut-ct2 influxd-systemd-start.sh[2064]: ts=2025-01-22T04:01:21.738828Z lvl=info msg="Open store (start)" log_id=0uF2a_yG000 service=storage-engine service=store op_name=tsdb_open op_event=start
Jan 22 04:01:21 uut-ct2 influxd-systemd-start.sh[2064]: ts=2025-01-22T04:01:21.738908Z lvl=info msg="Open store (end)" log_id=0uF2a_yG000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.082ms
Jan 22 04:01:21 uut-ct2 influxd-systemd-start.sh[2064]: ts=2025-01-22T04:01:21.738951Z lvl=info msg="Starting retention policy enforcement service" log_id=0uF2a_yG000 service=retention check_interval=30m
Jan 22 04:01:21 uut-ct2 influxd-systemd-start.sh[2064]: ts=2025-01-22T04:01:21.738962Z lvl=info msg="Starting precreation service" log_id=0uF2a_yG000 service=shard-precreation check_interval=10m advance_period=30m
Jan 22 04:01:21 uut-ct2 influxd-systemd-start.sh[2064]: ts=2025-01-22T04:01:21.739835Z lvl=info msg="Starting query controller" log_id=0uF2a_yG000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Jan 22 04:01:21 uut-ct2 influxd-systemd-start.sh[2064]: ts=2025-01-22T04:01:21.741630Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0uF2a_yG000 max_select_point=0 max_select_series=0 max_select_buckets=0
Jan 22 04:01:21 uut-ct2 influxd-systemd-start.sh[2064]: ts=2025-01-22T04:01:21.745202Z lvl=info msg=Listening log_id=0uF2a_yG000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Jan 22 04:01:21 uut-ct2 influxd-systemd-start.sh[2090]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 04:01:21 uut-ct2 influxd-systemd-start.sh[2063]: InfluxDB started
Jan 22 04:01:21 uut-ct2 systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 22 04:01:48 uut-ct2 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 04:01:48 uut-ct2 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 04:03:07 uut-ct2 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 04:03:07 uut-ct2 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 04:03:07 uut-ct2 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 04:03:07 uut-ct2 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 04:03:33 uut-ct2 systemd[1]: Stopping influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 22 04:03:33 uut-ct2 systemd[1]: influxdb.service: Deactivated successfully.
Jan 22 04:03:33 uut-ct2 systemd[1]: Stopped influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 22 04:03:33 uut-ct2 systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 22 04:03:33 uut-ct2 influxd-systemd-start.sh[6454]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 04:03:34 uut-ct2 influxd-systemd-start.sh[6453]: ts=2025-01-22T04:03:34.037804Z lvl=info msg="Welcome to InfluxDB" log_id=0uF2if5G000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Jan 22 04:03:34 uut-ct2 influxd-systemd-start.sh[6453]: ts=2025-01-22T04:03:34.040800Z lvl=info msg="Resources opened" log_id=0uF2if5G000 service=bolt path=/var/lib/influxdb/influxd.bolt
Jan 22 04:03:34 uut-ct2 influxd-systemd-start.sh[6453]: ts=2025-01-22T04:03:34.040892Z lvl=info msg="Resources opened" log_id=0uF2if5G000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Jan 22 04:03:34 uut-ct2 influxd-systemd-start.sh[6453]: ts=2025-01-22T04:03:34.047405Z lvl=info msg="Checking InfluxDB metadata for prior version." log_id=0uF2if5G000 bolt_path=/var/lib/influxdb/influxd.bolt
Jan 22 04:03:34 uut-ct2 influxd-systemd-start.sh[6453]: ts=2025-01-22T04:03:34.047528Z lvl=info msg="Using data dir" log_id=0uF2if5G000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Jan 22 04:03:34 uut-ct2 influxd-systemd-start.sh[6453]: ts=2025-01-22T04:03:34.047551Z lvl=info msg="Compaction settings" log_id=0uF2if5G000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Jan 22 04:03:34 uut-ct2 influxd-systemd-start.sh[6453]: ts=2025-01-22T04:03:34.047562Z lvl=info msg="Open store (start)" log_id=0uF2if5G000 service=storage-engine service=store op_name=tsdb_open op_event=start
Jan 22 04:03:34 uut-ct2 influxd-systemd-start.sh[6453]: ts=2025-01-22T04:03:34.047619Z lvl=info msg="Open store (end)" log_id=0uF2if5G000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.058ms
Jan 22 04:03:34 uut-ct2 influxd-systemd-start.sh[6453]: ts=2025-01-22T04:03:34.047653Z lvl=info msg="Starting retention policy enforcement service" log_id=0uF2if5G000 service=retention check_interval=30m
Jan 22 04:03:34 uut-ct2 influxd-systemd-start.sh[6453]: ts=2025-01-22T04:03:34.047666Z lvl=info msg="Starting precreation service" log_id=0uF2if5G000 service=shard-precreation check_interval=10m advance_period=30m
Jan 22 04:03:34 uut-ct2 influxd-systemd-start.sh[6453]: ts=2025-01-22T04:03:34.048193Z lvl=info msg="Starting query controller" log_id=0uF2if5G000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Jan 22 04:03:34 uut-ct2 influxd-systemd-start.sh[6453]: ts=2025-01-22T04:03:34.049416Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0uF2if5G000 max_select_point=0 max_select_series=0 max_select_buckets=0
Jan 22 04:03:34 uut-ct2 influxd-systemd-start.sh[6453]: ts=2025-01-22T04:03:34.055042Z lvl=info msg=Listening log_id=0uF2if5G000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Jan 22 04:03:34 uut-ct2 influxd-systemd-start.sh[6469]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 04:03:34 uut-ct2 influxd-systemd-start.sh[6479]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 04:03:34 uut-ct2 influxd-systemd-start.sh[6452]: InfluxDB started
Jan 22 04:03:34 uut-ct2 systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 22 04:03:35 uut-ct2 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 04:03:45 uut-ct2 influxd-systemd-start.sh[6453]: ts=2025-01-22T04:03:45.001511Z lvl=info msg="index opened with 8 partitions" log_id=0uF2if5G000 service=storage-engine index=tsi
Jan 22 04:03:45 uut-ct2 influxd-systemd-start.sh[6453]: ts=2025-01-22T04:03:45.001781Z lvl=info msg="loading changes (start)" log_id=0uF2if5G000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/f82fdae3100bc925/autogen/1/fields.idxl op_event=start
Jan 22 04:03:45 uut-ct2 influxd-systemd-start.sh[6453]: ts=2025-01-22T04:03:45.001809Z lvl=info msg="loading changes (end)" log_id=0uF2if5G000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/f82fdae3100bc925/autogen/1/fields.idxl op_event=end op_elapsed=0.054ms
Jan 22 04:03:45 uut-ct2 influxd-systemd-start.sh[6453]: ts=2025-01-22T04:03:45.001981Z lvl=info msg="Reindexing TSM data" log_id=0uF2if5G000 service=storage-engine engine=tsm1 db_shard_id=1
Jan 22 04:03:45 uut-ct2 influxd-systemd-start.sh[6453]: ts=2025-01-22T04:03:45.001989Z lvl=info msg="Reindexing WAL data" log_id=0uF2if5G000 service=storage-engine engine=tsm1 db_shard_id=1
Jan 22 04:03:45 uut-ct2 influxd-systemd-start.sh[6453]: ts=2025-01-22T04:03:45.009550Z lvl=info msg="saving field index changes (start)" log_id=0uF2if5G000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 22 04:03:45 uut-ct2 influxd-systemd-start.sh[6453]: ts=2025-01-22T04:03:45.010874Z lvl=info msg="saving field index changes (end)" log_id=0uF2if5G000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=1.330ms
Jan 22 04:03:53 uut-ct2 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 04:03:53 uut-ct2 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 04:03:54 uut-ct2 influxd-systemd-start.sh[6453]: ts=2025-01-22T04:03:54.992723Z lvl=info msg="saving field index changes (start)" log_id=0uF2if5G000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 22 04:03:54 uut-ct2 influxd-systemd-start.sh[6453]: ts=2025-01-22T04:03:54.993852Z lvl=info msg="saving field index changes (end)" log_id=0uF2if5G000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=1.135ms
```
</details>

<details>
<summary><b>TELEGRAF Logs</b></summary>

```
Jan 22 04:03:34 uut-ct2 systemd[1]: Starting telegraf.service - Telegraf...
Jan 22 04:03:34 uut-ct2 (telegraf)[6541]: telegraf.service: Referenced but unset environment variable evaluates to an empty string: TELEGRAF_OPTS
Jan 22 04:03:34 uut-ct2 telegraf[6541]: 2025-01-22T04:03:34Z I! Loading config: /etc/telegraf/telegraf.conf
Jan 22 04:03:34 uut-ct2 telegraf[6541]: 2025-01-22T04:03:34Z I! Loading config: /etc/telegraf/telegraf.d/inputs.conf
Jan 22 04:03:34 uut-ct2 telegraf[6541]: 2025-01-22T04:03:34Z I! Loading config: /etc/telegraf/telegraf.d/output-localhost.conf
Jan 22 04:03:34 uut-ct2 telegraf[6541]: 2025-01-22T04:03:34Z I! Starting Telegraf 1.33.1 brought to you by InfluxData the makers of InfluxDB
Jan 22 04:03:34 uut-ct2 telegraf[6541]: 2025-01-22T04:03:34Z I! Available plugins: 236 inputs, 9 aggregators, 33 processors, 26 parsers, 63 outputs, 6 secret-stores
Jan 22 04:03:34 uut-ct2 telegraf[6541]: 2025-01-22T04:03:34Z I! Loaded inputs: cpu (2x) disk (2x) diskio (2x) interrupts kernel (2x) linux_sysctl_fs mem (2x) net netstat nstat processes (2x) swap (2x) system (2x)
Jan 22 04:03:34 uut-ct2 telegraf[6541]: 2025-01-22T04:03:34Z I! Loaded aggregators:
Jan 22 04:03:34 uut-ct2 telegraf[6541]: 2025-01-22T04:03:34Z I! Loaded processors:
Jan 22 04:03:34 uut-ct2 telegraf[6541]: 2025-01-22T04:03:34Z I! Loaded secretstores:
Jan 22 04:03:34 uut-ct2 telegraf[6541]: 2025-01-22T04:03:34Z I! Loaded outputs: influxdb_v2
Jan 22 04:03:34 uut-ct2 telegraf[6541]: 2025-01-22T04:03:34Z I! Tags enabled: host=uut-ct2
Jan 22 04:03:34 uut-ct2 telegraf[6541]: 2025-01-22T04:03:34Z I! [agent] Config: Interval:10s, Quiet:false, Hostname:"uut-ct2", Flush Interval:10s
Jan 22 04:03:34 uut-ct2 telegraf[6541]: 2025-01-22T04:03:34Z W! [agent] The default value of 'skip_processors_after_aggregators' will change to 'true' with Telegraf v1.40.0! If you need the current default behavior, please explicitly set the option to 'false'!
Jan 22 04:03:34 uut-ct2 telegraf[6541]: 2025-01-22T04:03:34Z W! DeprecationWarning: Value "false" for option "ignore_protocol_stats" of plugin "inputs.net" deprecated since version 1.27.3 and will be removed in 1.36.0: use the 'inputs.nstat' plugin instead for protocol stats
Jan 22 04:03:34 uut-ct2 systemd[1]: Started telegraf.service - Telegraf.
Jan 22 04:03:40 uut-ct2 telegraf[6541]: 2025-01-22T04:03:40Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Jan 22 04:03:40 uut-ct2 telegraf[6541]: 2025-01-22T04:03:40Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Jan 22 04:03:40 uut-ct2 telegraf[6541]: 2025-01-22T04:03:40Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Jan 22 04:03:40 uut-ct2 telegraf[6541]: 2025-01-22T04:03:40Z W! [inputs.diskio] Unable to gather disk name for "sdb14": error reading /dev/.udev/db/block:sdb14: stat /dev/.udev/db/block:sdb14: no such file or directory
Jan 22 04:03:40 uut-ct2 telegraf[6541]: 2025-01-22T04:03:40Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Jan 22 04:03:40 uut-ct2 telegraf[6541]: 2025-01-22T04:03:40Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Jan 22 04:03:40 uut-ct2 telegraf[6541]: 2025-01-22T04:03:40Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Jan 22 04:03:40 uut-ct2 telegraf[6541]: 2025-01-22T04:03:40Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Jan 22 04:03:40 uut-ct2 telegraf[6541]: 2025-01-22T04:03:40Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Jan 22 04:03:40 uut-ct2 telegraf[6541]: 2025-01-22T04:03:40Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Jan 22 04:03:40 uut-ct2 telegraf[6541]: 2025-01-22T04:03:40Z W! [inputs.diskio] Unable to gather disk name for "sdb15": error reading /dev/.udev/db/block:sdb15: stat /dev/.udev/db/block:sdb15: no such file or directory
Jan 22 04:03:40 uut-ct2 telegraf[6541]: 2025-01-22T04:03:40Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Jan 22 04:03:40 uut-ct2 telegraf[6541]: 2025-01-22T04:03:40Z W! [inputs.diskio] Unable to gather disk name for "sdb14": error reading /dev/.udev/db/block:sdb14: stat /dev/.udev/db/block:sdb14: no such file or directory
Jan 22 04:03:40 uut-ct2 telegraf[6541]: 2025-01-22T04:03:40Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Jan 22 04:03:40 uut-ct2 telegraf[6541]: 2025-01-22T04:03:40Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Jan 22 04:03:40 uut-ct2 telegraf[6541]: 2025-01-22T04:03:40Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Jan 22 04:03:40 uut-ct2 telegraf[6541]: 2025-01-22T04:03:40Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Jan 22 04:03:40 uut-ct2 telegraf[6541]: 2025-01-22T04:03:40Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Jan 22 04:03:40 uut-ct2 telegraf[6541]: 2025-01-22T04:03:40Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Jan 22 04:03:40 uut-ct2 telegraf[6541]: 2025-01-22T04:03:40Z W! [inputs.diskio] Unable to gather disk name for "sdb15": error reading /dev/.udev/db/block:sdb15: stat /dev/.udev/db/block:sdb15: no such file or directory
```
</details>

<details>
<summary><b>LOKI Logs</b></summary>

```
Jan 22 04:03:07 uut-ct2 systemd[1]: Started loki.service - Loki service.
Jan 22 04:03:07 uut-ct2 loki[5366]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 22 04:03:07 uut-ct2 loki[5366]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 22 04:03:07 uut-ct2 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 04:03:07 uut-ct2 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 04:03:10 uut-ct2 systemd[1]: loki.service: Scheduled restart job, restart counter is at 1.
Jan 22 04:03:10 uut-ct2 systemd[1]: Started loki.service - Loki service.
Jan 22 04:03:10 uut-ct2 loki[5525]: mkdir /var/lib/loki: permission denied
Jan 22 04:03:10 uut-ct2 loki[5525]: error initialising module: ruler-storage
Jan 22 04:03:10 uut-ct2 loki[5525]: github.com/grafana/dskit/modules.(*Manager).initModule
Jan 22 04:03:10 uut-ct2 loki[5525]:         /src/loki/vendor/github.com/grafana/dskit/modules/modules.go:138
Jan 22 04:03:10 uut-ct2 loki[5525]: github.com/grafana/dskit/modules.(*Manager).InitModuleServices
Jan 22 04:03:10 uut-ct2 loki[5525]:         /src/loki/vendor/github.com/grafana/dskit/modules/modules.go:108
Jan 22 04:03:10 uut-ct2 loki[5525]: github.com/grafana/loki/v3/pkg/loki.(*Loki).Run
Jan 22 04:03:10 uut-ct2 loki[5525]:         /src/loki/pkg/loki/loki.go:492
Jan 22 04:03:10 uut-ct2 loki[5525]: main.main
Jan 22 04:03:10 uut-ct2 loki[5525]:         /src/loki/cmd/loki/main.go:129
Jan 22 04:03:10 uut-ct2 loki[5525]: runtime.main
Jan 22 04:03:10 uut-ct2 loki[5525]:         /usr/local/go/src/runtime/proc.go:272
Jan 22 04:03:10 uut-ct2 loki[5525]: runtime.goexit
Jan 22 04:03:10 uut-ct2 loki[5525]:         /usr/local/go/src/runtime/asm_amd64.s:1700
Jan 22 04:03:10 uut-ct2 loki[5525]: level=info ts=2025-01-22T04:03:10.19760664Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 22 04:03:10 uut-ct2 loki[5525]: level=info ts=2025-01-22T04:03:10.197654719Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 22 04:03:10 uut-ct2 loki[5525]: level=error ts=2025-01-22T04:03:10.199202917Z caller=log.go:216 msg="error running loki" err="mkdir /var/lib/loki: permission denied\nerror initialising module: ruler-storage\ngithub.com/grafana/dskit/modules.(*Manager).initModule\n\t/src/loki/vendor/github.com/grafana/dskit/modules/modules.go:138\ngithub.com/grafana/dskit/modules.(*Manager).InitModuleServices\n\t/src/loki/vendor/github.com/grafana/dskit/modules/modules.go:108\ngithub.com/grafana/loki/v3/pkg/loki.(*Loki).Run\n\t/src/loki/pkg/loki/loki.go:492\nmain.main\n\t/src/loki/cmd/loki/main.go:129\nruntime.main\n\t/usr/local/go/src/runtime/proc.go:272\nruntime.goexit\n\t/usr/local/go/src/runtime/asm_amd64.s:1700"
Jan 22 04:03:10 uut-ct2 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 04:03:10 uut-ct2 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 04:03:12 uut-ct2 systemd[1]: loki.service: Scheduled restart job, restart counter is at 2.
Jan 22 04:03:12 uut-ct2 systemd[1]: Started loki.service - Loki service.
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.434758451Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.434803093Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.437273093Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.446447492Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.572µs distinct_users_len=0 distinct_users=
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.446487125Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.446717759Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.446757733Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.446781186Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.447543831Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.447607291Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.449034196Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.454873621Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.45495418Z caller=module_service.go:82 msg=starting module=server
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.455183382Z caller=module_service.go:82 msg=starting module=memberlist-kv
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.455203188Z caller=module_service.go:82 msg=starting module=store
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.455216623Z caller=module_service.go:82 msg=starting module=ring
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.45529073Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.455370226Z caller=module_service.go:82 msg=starting module=analytics
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.455652867Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.455707968Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.455771345Z caller=module_service.go:82 msg=starting module=ingester-querier
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.455836896Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=uut-ct2 ring=scheduler
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.455848147Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.455877063Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.455893483Z caller=module_service.go:82 msg=starting module=compactor
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.455952619Z caller=module_service.go:82 msg=starting module=distributor
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.455960917Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 04:03:12 uut-ct2 loki[5725]: level=error ts=2025-01-22T04:03:12.455982644Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.456010569Z caller=module_service.go:82 msg=starting module=ingester
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.456031247Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.456064388Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.456083633Z caller=module_service.go:82 msg=starting module=ruler
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.45608332Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=uut-ct2 ring=distributor
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.45609786Z caller=ruler.go:533 msg="ruler up and running"
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.456182746Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=uut-ct2 ring=compactor
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.45619058Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.456242486Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.456256321Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.456292869Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.456363218Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.45636957Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.456404294Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.456415434Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=393.134µs errors=false
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.456425884Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.456590908Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=568.307µs errors=false
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.456605805Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.456613018Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=590.387µs
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.456666857Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.456694528Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.456902992Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.456971188Z caller=wal.go:156 msg=started component=wal
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.457004359Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=15.478995046s
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.575352062Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.575440425Z caller=module_service.go:82 msg=starting module=query-scheduler
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.575531142Z caller=module_service.go:82 msg=starting module=querier
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.575579822Z caller=module_service.go:82 msg=starting module=query-frontend
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.60135641Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Jan 22 04:03:12 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:12.601408346Z caller=loki.go:542 msg="Loki started" startup_time=193.522899ms
Jan 22 04:03:15 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:15.575928478Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Jan 22 04:03:15 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:15.575930625Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Jan 22 04:03:17 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:17.601832639Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Jan 22 04:03:17 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:17.601884244Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Jan 22 04:03:22 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:22.576324582Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Jan 22 04:03:35 uut-ct2 systemd[1]: Stopping loki.service - Loki service...
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:35.983873279Z caller=signals.go:62 msg="=== received SIGINT/SIGTERM ===\n*** exiting"
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:35.984055643Z caller=manager.go:267 msg="stopping user managers"
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:35.984066603Z caller=manager.go:281 msg="all user managers stopped"
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:35.984073646Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:35.984103922Z caller=module_service.go:120 msg="module stopped" module=ruler
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:35.984263756Z caller=wal.go:144 msg=stopped component=wal
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:35.984274897Z caller=lifecycler.go:594 component=ingester msg="lifecycler loop() exited gracefully" ring=ingester
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:35.984289965Z caller=lifecycler.go:977 component=ingester msg="changing instance state from" old_state=ACTIVE new_state=LEAVING ring=ingester
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:35.984415145Z caller=lifecycler.go:1056 component=ingester msg="transfers are disabled"
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:35.984424523Z caller=lifecycler.go:1073 component=ingester msg="lifecycler entering final sleep before shutdown" final_sleep=0s
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:35.984465669Z caller=lifecycler.go:646 component=ingester msg="instance removed from the KV store" ring=ingester
Jan 22 04:03:36 uut-ct2 loki[5725]: level=error ts=2025-01-22T04:03:35.984505194Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 22 04:03:36 uut-ct2 loki[5725]: level=error ts=2025-01-22T04:03:35.984540169Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 22 04:03:36 uut-ct2 loki[5725]: level=error ts=2025-01-22T04:03:35.984564453Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 22 04:03:36 uut-ct2 loki[5725]: level=error ts=2025-01-22T04:03:35.98458953Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:35.984621268Z caller=compactor.go:475 msg="compactor exiting"
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:35.984634883Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=compactor
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:35.984712236Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=compactor
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:35.984740408Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=compactor
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:35.984740656Z caller=module_service.go:120 msg="module stopped" module=ingester
Jan 22 04:03:36 uut-ct2 loki[5725]: level=error ts=2025-01-22T04:03:35.984753011Z caller=compactor.go:534 msg="failed to run compaction" err="context canceled"
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:35.984760795Z caller=compactor.go:592 msg="compactor started"
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:35.984771054Z caller=basic_lifecycler.go:240 component=distributor msg="ring lifecycler is shutting down" ring=distributor
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:35.984832227Z caller=basic_lifecycler.go:405 component=distributor msg="unregistering instance from ring" ring=distributor
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:35.984860459Z caller=basic_lifecycler.go:280 component=distributor msg="instance removed from the ring" ring=distributor
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:35.984907806Z caller=module_service.go:120 msg="module stopped" module=compactor
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:35.984917111Z caller=module_service.go:120 msg="module stopped" module=distributor
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:35.985440699Z caller=module_service.go:120 msg="module stopped" module=querier
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:35.985493526Z caller=module_service.go:120 msg="module stopped" module=ingester-querier
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:35.98566918Z caller=table_manager.go:77 index-store=tsdb-2024-05-30 msg="stopping table manager"
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:35.985687043Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:35.985701039Z caller=module_service.go:120 msg="module stopped" module=store
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:36.485516924Z caller=module_service.go:120 msg="module stopped" module=query-frontend
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:36.48557333Z caller=module_service.go:120 msg="module stopped" module=query-frontend-tripperware
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:36.48558938Z caller=module_service.go:120 msg="module stopped" module=query-scheduler
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:36.485637749Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=scheduler
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:36.485654016Z caller=module_service.go:120 msg="module stopped" module=cache-generation-loader
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:36.485750637Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=scheduler
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:36.48578444Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=scheduler
Jan 22 04:03:36 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:36.485801631Z caller=module_service.go:120 msg="module stopped" module=query-scheduler-ring
Jan 22 04:03:52 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:52.462088938Z caller=module_service.go:120 msg="module stopped" module=analytics
Jan 22 04:03:52 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:52.464156647Z caller=module_service.go:120 msg="module stopped" module=ring
Jan 22 04:03:52 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:52.464187207Z caller=module_service.go:120 msg="module stopped" module=memberlist-kv
Jan 22 04:03:52 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:52.464531973Z caller=modules.go:1917 msg="server stopped"
Jan 22 04:03:52 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:52.46454666Z caller=module_service.go:120 msg="module stopped" module=server
Jan 22 04:03:52 uut-ct2 loki[5725]: level=info ts=2025-01-22T04:03:52.464563741Z caller=loki.go:542 msg="Loki stopped" running_time=40.056678915s
Jan 22 04:03:52 uut-ct2 systemd[1]: loki.service: Deactivated successfully.
Jan 22 04:03:52 uut-ct2 systemd[1]: Stopped loki.service - Loki service.
Jan 22 04:03:52 uut-ct2 systemd[1]: Started loki.service - Loki service.
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.535468679Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.53571326Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.537814314Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.543186872Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.332µs distinct_users_len=0 distinct_users=
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.543219141Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.543327641Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.543354782Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.54337026Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.544341491Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.544902115Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.546369761Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.550073451Z caller=module_service.go:82 msg=starting module=server
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.550129617Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.55018719Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.550218248Z caller=module_service.go:82 msg=starting module=memberlist-kv
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.550232484Z caller=module_service.go:82 msg=starting module=ring
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.550237836Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.550307665Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.550315537Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.550356883Z caller=module_service.go:82 msg=starting module=ingester-querier
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.550392692Z caller=module_service.go:82 msg=starting module=analytics
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.550407326Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=uut-ct2 ring=scheduler
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.550416032Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.550538318Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.550552614Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.550588601Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.550593672Z caller=module_service.go:82 msg=starting module=compactor
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.55062052Z caller=module_service.go:82 msg=starting module=distributor
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.550632294Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 04:03:52 uut-ct2 loki[6630]: level=error ts=2025-01-22T04:03:52.55064808Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.550701329Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=uut-ct2 ring=distributor
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.550718503Z caller=ring.go:316 component=distributor msg="ring doesn't exist in KV store yet"
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.550741382Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=uut-ct2 ring=compactor
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.550747183Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.550845374Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.550851485Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.550883605Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.55119023Z caller=module_service.go:82 msg=starting module=store
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.551213513Z caller=module_service.go:82 msg=starting module=ruler
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.551224916Z caller=module_service.go:82 msg=starting module=ingester
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.551241968Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.551243288Z caller=ruler.go:533 msg="ruler up and running"
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.551273005Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.55129705Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=56.224µs errors=false
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.551307178Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.551446996Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=206µs errors=false
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.55146Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.551465821Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=225.026µs
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.551492988Z caller=wal.go:156 msg=started component=wal
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.551699772Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.551693227Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=15.77087182s
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.551729206Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.55176365Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.657047807Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.714115681Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.714217148Z caller=module_service.go:82 msg=starting module=query-scheduler
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.714285885Z caller=module_service.go:82 msg=starting module=query-frontend
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.714365792Z caller=module_service.go:82 msg=starting module=querier
Jan 22 04:03:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:52.714409112Z caller=loki.go:542 msg="Loki started" startup_time=194.792275ms
Jan 22 04:03:55 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:55.714528121Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Jan 22 04:03:55 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:55.714671134Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Jan 22 04:03:57 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:57.657779606Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Jan 22 04:03:57 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:03:57.657833125Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Jan 22 04:04:02 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:04:02.71452445Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Jan 22 04:04:22 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:04:22.552262252Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Jan 22 04:04:22 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:04:22.552281948Z caller=recalculate_owned_streams.go:63 msg="detected ring changes, re-evaluating streams ownership"
Jan 22 04:04:22 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:04:22.552290344Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Jan 22 04:04:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:04:52.547055247Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 22 04:04:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:04:52.552766019Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Jan 22 04:04:52 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:04:52.552791696Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Jan 22 04:05:04 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:05:04.606517913Z caller=roundtrip.go:359 org_id=fake traceID=66854d1cbdae6fe7 msg="executing query" type=range query="{job=\"loki.source.journal.read\"}" start=2025-01-22T04:00:04.60421859Z end=2025-01-22T04:05:04.60421859Z start_delta=5m0.002296708s end_delta=2.296909ms length=5m0s step=1000 query_hash=1494052604
Jan 22 04:05:04 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:05:04.607647571Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=false table=index_20110 wait_for_lock=652ns
Jan 22 04:05:04 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:05:04.607666426Z caller=table_manager.go:204 index-store=tsdb-2024-05-30 msg="downloading all files for table" table=index_20110
Jan 22 04:05:04 uut-ct2 loki[6630]: ts=2025-01-22T04:05:04.607818637Z caller=spanlogger.go:111 table-name=index_20110 user=fake caller=log.go:168 level=info msg="init index set" duration=87.491µs success=true
Jan 22 04:05:04 uut-ct2 loki[6630]: ts=2025-01-22T04:05:04.607832122Z caller=spanlogger.go:111 table-name=index_20110 user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=87.491µs
Jan 22 04:05:04 uut-ct2 loki[6630]: ts=2025-01-22T04:05:04.607922249Z caller=spanlogger.go:111 table-name=index_20110 user-id=fake user=fake caller=log.go:168 level=info msg="init index set" duration=43.971µs success=true
Jan 22 04:05:04 uut-ct2 loki[6630]: ts=2025-01-22T04:05:04.607930263Z caller=spanlogger.go:111 table-name=index_20110 user-id=fake user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=43.971µs
Jan 22 04:05:04 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:05:04.608001215Z caller=metrics.go:409 org_id=fake traceID=66854d1cbdae6fe7 latency=fast query_type=stats start=2025-01-22T03:59:34Z end=2025-01-22T04:05:04Z start_delta=5m30.607999451s end_delta=607.999662ms length=5m30s duration=746.96µs status=200 query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 total_entries=1
Jan 22 04:05:04 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:05:04.609906646Z caller=engine.go:263 component=querier org_id=fake traceID=66854d1cbdae6fe7 msg="executing query" query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 type=range length=5m0s step=1s
Jan 22 04:05:04 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:05:04.612407869Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20110 wait_for_lock=651ns
Jan 22 04:05:04 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:05:04.612635209Z caller=metrics.go:237 component=querier org_id=fake traceID=66854d1cbdae6fe7 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.008407723s end_delta=8.407853ms step=1s duration=2.690963ms status=200 limit=2 returned_lines=2 throughput=65MB total_bytes=175kB total_bytes_structured_metadata=13kB lines_per_second=605731 total_lines=1630 post_filter_lines=1630 total_entries=2 store_chunks_download_time=0s queue_time=37.409µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=84.005µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=22 ingester_requests=1 ingester_chunk_head_bytes=175kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1630 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 22 04:05:04 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:05:04.614381046Z caller=metrics.go:237 component=frontend org_id=fake traceID=66854d1cbdae6fe7 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.010153319s end_delta=10.153449ms step=1s duration=7.714388ms status=200 limit=2 returned_lines=0 throughput=23MB total_bytes=175kB total_bytes_structured_metadata=13kB lines_per_second=211293 total_lines=1630 post_filter_lines=1630 total_entries=2 store_chunks_download_time=0s queue_time=37µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=84.005µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=22 ingester_requests=1 ingester_chunk_head_bytes=175kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1630 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 22 04:05:06 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:05:05.941170648Z caller=roundtrip.go:359 org_id=fake traceID=18a4e1ff53a0360b msg="executing query" type=range query="{job=~\"loki.*|systemd-journal|alloy.*\"}" start=2025-01-22T04:00:05Z end=2025-01-22T04:05:05.939711041Z start_delta=5m0.941167693s end_delta=1.456862ms length=5m0.939711041s step=1000 query_hash=678938088
Jan 22 04:05:06 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:05:05.941866111Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20110 wait_for_lock=1.273µs
Jan 22 04:05:06 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:05:05.942014946Z caller=metrics.go:409 org_id=fake traceID=18a4e1ff53a0360b latency=fast query_type=stats start=2025-01-22T03:59:35Z end=2025-01-22T04:05:05Z start_delta=5m30.942012942s end_delta=942.013112ms length=5m30s duration=248.63µs status=200 query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 total_entries=1
Jan 22 04:05:06 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:05:05.942905184Z caller=engine.go:263 component=querier org_id=fake traceID=18a4e1ff53a0360b msg="executing query" query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 type=range length=5m0.939711041s step=1s
Jan 22 04:05:06 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:05:05.945319142Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20110 wait_for_lock=852ns
Jan 22 04:05:06 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:05:05.945514804Z caller=metrics.go:237 component=querier org_id=fake traceID=18a4e1ff53a0360b latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m0.939711041s start_delta=5m0.945504966s end_delta=5.794045ms step=1s duration=2.568173ms status=200 limit=10 returned_lines=10 throughput=71MB total_bytes=183kB total_bytes_structured_metadata=13kB lines_per_second=642480 total_lines=1650 post_filter_lines=1650 total_entries=10 store_chunks_download_time=0s queue_time=24.245µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=84.486µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=22 ingester_requests=1 ingester_chunk_head_bytes=183kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1650 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 22 04:05:06 uut-ct2 loki[6630]: level=info ts=2025-01-22T04:05:05.946040075Z caller=metrics.go:237 component=frontend org_id=fake traceID=18a4e1ff53a0360b latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m0.939711041s start_delta=5m0.946029305s end_delta=6.318394ms step=1s duration=4.68172ms status=200 limit=10 returned_lines=0 throughput=39MB total_bytes=183kB total_bytes_structured_metadata=13kB lines_per_second=352434 total_lines=1650 post_filter_lines=1650 total_entries=10 store_chunks_download_time=0s queue_time=24µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=84.486µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=22 ingester_requests=1 ingester_chunk_head_bytes=183kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1650 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
```
</details>

<details>
<summary><b>ALLOY Logs</b></summary>

```
Jan 22 04:03:53 uut-ct2 systemd[1]: Started alloy.service - Vendor-agnostic OpenTelemetry Collector distribution with programmable pipelines.
Jan 22 04:03:53 uut-ct2 alloy[6741]: ts=2025-01-22T04:03:53.740514956Z level=info "boringcrypto enabled"=false
Jan 22 04:03:53 uut-ct2 alloy[6741]: ts=2025-01-22T04:03:53.732962048Z level=info source=/go/pkg/mod/github.com/!kim!machine!gun/automemlimit@v0.6.0/memlimit/memlimit.go:170 msg="memory is not limited, skipping: %v" package=github.com/KimMachineGun/automemlimit/memlimit !BADKEY="memory is not limited"
Jan 22 04:03:53 uut-ct2 alloy[6741]: ts=2025-01-22T04:03:53.740590555Z level=info msg="no peer discovery configured: both join and discover peers are empty" service=cluster
Jan 22 04:03:53 uut-ct2 alloy[6741]: ts=2025-01-22T04:03:53.740599291Z level=info msg="starting complete graph evaluation" controller_path=/ controller_id="" trace_id=862b8409a0e504cff45d08c5c178e97d
Jan 22 04:03:53 uut-ct2 alloy[6741]: ts=2025-01-22T04:03:53.740611815Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=862b8409a0e504cff45d08c5c178e97d node_id=remotecfg duration=126.453µs
Jan 22 04:03:53 uut-ct2 alloy[6741]: ts=2025-01-22T04:03:53.740621573Z level=info msg="applying non-TLS config to HTTP server" service=http
Jan 22 04:03:53 uut-ct2 alloy[6741]: ts=2025-01-22T04:03:53.740628556Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=862b8409a0e504cff45d08c5c178e97d node_id=http duration=8.195µs
Jan 22 04:03:53 uut-ct2 alloy[6741]: ts=2025-01-22T04:03:53.740637753Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=862b8409a0e504cff45d08c5c178e97d node_id=cluster duration=2.033µs
Jan 22 04:03:53 uut-ct2 alloy[6741]: ts=2025-01-22T04:03:53.740647881Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=862b8409a0e504cff45d08c5c178e97d node_id=labelstore duration=3.517µs
Jan 22 04:03:53 uut-ct2 alloy[6741]: ts=2025-01-22T04:03:53.740657078Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=862b8409a0e504cff45d08c5c178e97d node_id=loki.write.localhost duration=4.952592ms
Jan 22 04:03:53 uut-ct2 alloy[6741]: ts=2025-01-22T04:03:53.740666135Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=862b8409a0e504cff45d08c5c178e97d node_id=loki.relabel.journal duration=251.974µs
Jan 22 04:03:53 uut-ct2 alloy[6741]: ts=2025-01-22T04:03:53.740675101Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=862b8409a0e504cff45d08c5c178e97d node_id=loki.source.journal.read duration=1.077487ms
Jan 22 04:03:53 uut-ct2 alloy[6741]: ts=2025-01-22T04:03:53.740684699Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=862b8409a0e504cff45d08c5c178e97d node_id=tracing duration=11.421µs
Jan 22 04:03:53 uut-ct2 alloy[6741]: ts=2025-01-22T04:03:53.740695439Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=862b8409a0e504cff45d08c5c178e97d node_id=logging duration=203.314µs
Jan 22 04:03:53 uut-ct2 alloy[6741]: ts=2025-01-22T04:03:53.740716147Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=862b8409a0e504cff45d08c5c178e97d node_id=otel duration=7.514µs
Jan 22 04:03:53 uut-ct2 alloy[6741]: ts=2025-01-22T04:03:53.740740021Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=862b8409a0e504cff45d08c5c178e97d node_id=livedebugging duration=11.892µs
Jan 22 04:03:53 uut-ct2 alloy[6741]: ts=2025-01-22T04:03:53.740758676Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=862b8409a0e504cff45d08c5c178e97d node_id=ui duration=4.769µs
Jan 22 04:03:53 uut-ct2 alloy[6741]: ts=2025-01-22T04:03:53.740772751Z level=info msg="finished complete graph evaluation" controller_path=/ controller_id="" trace_id=862b8409a0e504cff45d08c5c178e97d duration=6.850061ms
Jan 22 04:03:53 uut-ct2 alloy[6741]: ts=2025-01-22T04:03:53.742379504Z level=info msg="scheduling loaded components and services"
Jan 22 04:03:53 uut-ct2 alloy[6741]: ts=2025-01-22T04:03:53.742815117Z level=info msg="starting cluster node" service=cluster peers_count=0 peers="" advertise_addr=127.0.0.1:12345
Jan 22 04:03:53 uut-ct2 alloy[6741]: ts=2025-01-22T04:03:53.74305483Z level=info msg="peers changed" service=cluster peers_count=1 peers=uut-ct2
Jan 22 04:03:53 uut-ct2 alloy[6741]: ts=2025-01-22T04:03:53.743578455Z level=info msg="now listening for http traffic" service=http addr=0.0.0.0:12345
```
</details>


## Process Information

<details>
<summary><b>INFLUXD Processes</b></summary>

```
COMMAND  PID     USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
influxd 6453 influxdb  cwd       DIR               0,74      4096 661354 /
influxd 6453 influxdb  rtd       DIR               0,74      4096 661354 /
influxd 6453 influxdb  txt       REG               0,74 121321064 627795 /usr/bin/influxd
influxd 6453 influxdb  mem       REG               0,74   4194304 628004 /var/lib/influxdb/engine/data/f82fdae3100bc925/_series/07/0000
influxd 6453 influxdb  mem       REG               0,74   4194304 628001 /var/lib/influxdb/engine/data/f82fdae3100bc925/_series/06/0000
influxd 6453 influxdb  mem       REG               0,74   4194304 627997 /var/lib/influxdb/engine/data/f82fdae3100bc925/_series/05/0000
influxd 6453 influxdb  mem       REG               0,74   4194304 627995 /var/lib/influxdb/engine/data/f82fdae3100bc925/_series/04/0000
influxd 6453 influxdb  mem       REG               0,74   4194304 627994 /var/lib/influxdb/engine/data/f82fdae3100bc925/_series/03/0000
influxd 6453 influxdb  mem       REG               0,74   4194304 627982 /var/lib/influxdb/engine/data/f82fdae3100bc925/_series/02/0000
influxd 6453 influxdb  mem       REG               0,74   4194304 627963 /var/lib/influxdb/engine/data/f82fdae3100bc925/_series/01/0000
influxd 6453 influxdb  mem       REG               0,74   4194304 627952 /var/lib/influxdb/engine/data/f82fdae3100bc925/_series/00/0000
influxd 6453 influxdb  mem-W     REG               0,74    131072 627818 /var/lib/influxdb/influxd.bolt
influxd 6453 influxdb    0r      CHR                1,3       0t0     56 /dev/null
influxd 6453 influxdb    1u     unix 0xffff9ef7c4691980       0t0 203994 type=STREAM (CONNECTED)
influxd 6453 influxdb    2u     unix 0xffff9ef7c4691980       0t0 203994 type=STREAM (CONNECTED)
influxd 6453 influxdb    3uW     REG               0,74    131072 627818 /var/lib/influxdb/influxd.bolt
influxd 6453 influxdb    4u  a_inode               0,14         0  14426 [eventpoll:5,8,9]
influxd 6453 influxdb    5r     FIFO               0,13       0t0 203998 pipe
influxd 6453 influxdb    6w     FIFO               0,13       0t0 203998 pipe
influxd 6453 influxdb    7u      REG               0,74    122880 626700 /var/lib/influxdb/influxd.sqlite
influxd 6453 influxdb    8u     IPv6             204969       0t0    TCP *:8086 (LISTEN)
influxd 6453 influxdb    9u     IPv6             211013       0t0    TCP localhost:8086->localhost:50562 (ESTABLISHED)
influxd 6453 influxdb   10w      REG               0,74   4194304 627952 /var/lib/influxdb/engine/data/f82fdae3100bc925/_series/00/0000
influxd 6453 influxdb   11w      REG               0,74   4194304 627963 /var/lib/influxdb/engine/data/f82fdae3100bc925/_series/01/0000
influxd 6453 influxdb   12w      REG               0,74   4194304 627982 /var/lib/influxdb/engine/data/f82fdae3100bc925/_series/02/0000
influxd 6453 influxdb   13w      REG               0,74   4194304 627994 /var/lib/influxdb/engine/data/f82fdae3100bc925/_series/03/0000
influxd 6453 influxdb   14w      REG               0,74   4194304 627995 /var/lib/influxdb/engine/data/f82fdae3100bc925/_series/04/0000
influxd 6453 influxdb   15w      REG               0,74   4194304 627997 /var/lib/influxdb/engine/data/f82fdae3100bc925/_series/05/0000
influxd 6453 influxdb   16w      REG               0,74   4194304 628001 /var/lib/influxdb/engine/data/f82fdae3100bc925/_series/06/0000
influxd 6453 influxdb   17w      REG               0,74   4194304 628004 /var/lib/influxdb/engine/data/f82fdae3100bc925/_series/07/0000
influxd 6453 influxdb   18w      REG               0,74        36 628005 /var/lib/influxdb/engine/data/f82fdae3100bc925/autogen/1/index/3/L0-00000001.tsl
influxd 6453 influxdb   19w      REG               0,74        72 628006 /var/lib/influxdb/engine/data/f82fdae3100bc925/autogen/1/index/1/L0-00000001.tsl
influxd 6453 influxdb   20w      REG               0,74       144 628009 /var/lib/influxdb/engine/data/f82fdae3100bc925/autogen/1/index/2/L0-00000001.tsl
influxd 6453 influxdb   21w      REG               0,74        72 628007 /var/lib/influxdb/engine/data/f82fdae3100bc925/autogen/1/index/0/L0-00000001.tsl
influxd 6453 influxdb   22w      REG               0,74        72 628013 /var/lib/influxdb/engine/data/f82fdae3100bc925/autogen/1/index/4/L0-00000001.tsl
influxd 6453 influxdb   23w      REG               0,74       117 628017 /var/lib/influxdb/engine/data/f82fdae3100bc925/autogen/1/index/6/L0-00000001.tsl
influxd 6453 influxdb   24u      REG               0,74     95740 628043 /var/lib/influxdb/engine/wal/f82fdae3100bc925/autogen/1/_00001.wal
influxd 6453 influxdb   26w      REG               0,74       108 628015 /var/lib/influxdb/engine/data/f82fdae3100bc925/autogen/1/index/5/L0-00000001.tsl
influxd 6453 influxdb   27w      REG               0,74         9 628019 /var/lib/influxdb/engine/data/f82fdae3100bc925/autogen/1/index/7/L0-00000001.tsl
```
</details>

<details>
<summary><b>TELEGRAF Processes</b></summary>

```
COMMAND   PID     USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
telegraf 6541 telegraf  cwd       DIR               0,74      4096 661354 /
telegraf 6541 telegraf  rtd       DIR               0,74      4096 661354 /
telegraf 6541 telegraf  txt       REG               0,74 277479576 627869 /usr/bin/telegraf
telegraf 6541 telegraf    0r      CHR                1,3       0t0     56 /dev/null
telegraf 6541 telegraf    1u     unix 0xffff9ef7f6ab5500       0t0 205473 type=STREAM (CONNECTED)
telegraf 6541 telegraf    2u     unix 0xffff9ef7f6ab5500       0t0 205473 type=STREAM (CONNECTED)
telegraf 6541 telegraf    3u     unix 0xffff9ef7f7939100       0t0 203649 type=DGRAM (CONNECTED)
telegraf 6541 telegraf    4u  a_inode               0,14         0  14426 [eventpoll:3,5,22]
telegraf 6541 telegraf    5u  a_inode               0,14         0  14426 [eventfd:38]
telegraf 6541 telegraf    6u  a_inode               0,14         0  14426 [pidfd:1]
telegraf 6541 telegraf    7u  a_inode               0,14         0  14426 [pidfd:828]
telegraf 6541 telegraf    8u  a_inode               0,14         0  14426 [pidfd:870]
telegraf 6541 telegraf    9u  a_inode               0,14         0  14426 [pidfd:876]
telegraf 6541 telegraf   10u  a_inode               0,14         0  14426 [pidfd:879]
telegraf 6541 telegraf   11u  a_inode               0,14         0  14426 [pidfd:882]
telegraf 6541 telegraf   12u  a_inode               0,14         0  14426 [pidfd:885]
telegraf 6541 telegraf   13u  a_inode               0,14         0  14426 [pidfd]
telegraf 6541 telegraf   14u  a_inode               0,14         0  14426 [pidfd:6453]
telegraf 6541 telegraf   15u  a_inode               0,14         0  14426 [pidfd]
telegraf 6541 telegraf   16u  a_inode               0,14         0  14426 [pidfd]
telegraf 6541 telegraf   17u  a_inode               0,14         0  14426 [pidfd]
telegraf 6541 telegraf   18u  a_inode               0,14         0  14426 [pidfd]
telegraf 6541 telegraf   19u  a_inode               0,14         0  14426 [pidfd]
telegraf 6541 telegraf   20u  a_inode               0,14         0  14426 [pidfd]
telegraf 6541 telegraf   21u  a_inode               0,14         0  14426 [pidfd:6541]
telegraf 6541 telegraf   22u     IPv4             210519       0t0    TCP localhost:50562->localhost:8086 (ESTABLISHED)
```
</details>

<details>
<summary><b>LOKI Processes</b></summary>

```
COMMAND  PID USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
loki    6630 loki  cwd       DIR               0,74      4096 661354 /
loki    6630 loki  rtd       DIR               0,74      4096 661354 /
loki    6630 loki  txt       REG               0,74 102408344 627954 /usr/bin/loki
loki    6630 loki    0r      CHR                1,3       0t0     56 /dev/null
loki    6630 loki    1u     unix 0xffff9ef87aa31100       0t0 208724 type=STREAM (CONNECTED)
loki    6630 loki    2u     unix 0xffff9ef87aa31100       0t0 208724 type=STREAM (CONNECTED)
loki    6630 loki    3u     unix 0xffff9ef7f793f700       0t0 211107 @00049 type=DGRAM (UNCONNECTED)
loki    6630 loki    4u  a_inode               0,14         0  14426 [eventpoll:3,5,6,7,8,9,12,13,14,15,16,17,18,19,20,21,22,25,26,27,28]
loki    6630 loki    5u  a_inode               0,14         0  14426 [eventfd:36]
loki    6630 loki    6u     IPv4             211245       0t0    UDP localhost:32832->localhost:6831 
loki    6630 loki    7u     unix 0xffff9ef7f7938000       0t0 211109 type=DGRAM (CONNECTED)
loki    6630 loki    8u     IPv6             211252       0t0    TCP *:3100 (LISTEN)
loki    6630 loki    9u     IPv6             211253       0t0    TCP *:9095 (LISTEN)
loki    6630 loki   10w      REG               0,95         0    685 /tmp/loki/tsdb-shipper-active/wal/filesystem_2024-05-30/1737518632/00000000
loki    6630 loki   11w      REG               0,95    227752    686 /tmp/loki/wal/00000001
loki    6630 loki   12u     IPv4             214316       0t0    TCP localhost:33970->localhost:9095 (ESTABLISHED)
loki    6630 loki   13u     IPv6             214317       0t0    TCP localhost:9095->localhost:33970 (ESTABLISHED)
loki    6630 loki   14u     IPv4             214331       0t0    TCP localhost:33982->localhost:9095 (ESTABLISHED)
loki    6630 loki   15u     IPv6             214332       0t0    TCP localhost:9095->localhost:33982 (ESTABLISHED)
loki    6630 loki   16u     IPv6             214800       0t0    TCP localhost:3100->localhost:51066 (ESTABLISHED)
loki    6630 loki   17u     IPv4             214802       0t0    TCP localhost:34002->localhost:9095 (ESTABLISHED)
loki    6630 loki   18u     IPv6             214803       0t0    TCP localhost:9095->localhost:34002 (ESTABLISHED)
loki    6630 loki   19u     IPv4             217091       0t0    TCP localhost:34042->localhost:9095 (ESTABLISHED)
loki    6630 loki   20u     IPv6             217092       0t0    TCP localhost:9095->localhost:34042 (ESTABLISHED)
loki    6630 loki   21u     IPv4             222579       0t0    TCP localhost:36862->localhost:9095 (ESTABLISHED)
loki    6630 loki   22u     IPv6             222580       0t0    TCP localhost:9095->localhost:36862 (ESTABLISHED)
loki    6630 loki   23u  a_inode               0,14         0  14426 [pidfd:6630]
loki    6630 loki   25u     IPv4             314539       0t0    TCP uut-ct2:52576->uut-ct2:9095 (ESTABLISHED)
loki    6630 loki   26u     IPv6             314540       0t0    TCP uut-ct2:9095->uut-ct2:52576 (ESTABLISHED)
loki    6630 loki   27u     IPv4             314542       0t0    TCP localhost:34166->localhost:9095 (ESTABLISHED)
loki    6630 loki   28u     IPv6             314543       0t0    TCP localhost:9095->localhost:34166 (ESTABLISHED)
```
</details>

<details>
<summary><b>ALLOY Processes</b></summary>

```
COMMAND  PID  USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
alloy   6741 alloy  cwd       DIR               0,74      4096 661830 /var/lib/alloy
alloy   6741 alloy  rtd       DIR               0,74      4096 661354 /
alloy   6741 alloy  txt       REG               0,74 303806752 627983 /usr/bin/alloy
alloy   6741 alloy  mem       REG               0,74    772248 593461 /usr/lib/x86_64-linux-gnu/libzstd.so.1.5.6
alloy   6741 alloy  mem       REG               0,74   8388608 626634 /var/log/journal/70017234f51642008dbce1a66079bc19/system.journal
alloy   6741 alloy  mem       REG               0,74    939360 593441 /usr/lib/x86_64-linux-gnu/libsystemd.so.0.39.0
alloy   6741 alloy  mem       REG               0,74     51616 593351 /usr/lib/x86_64-linux-gnu/libcap.so.2.66
alloy   6741 alloy  mem       REG               0,74   2182752 593346 /usr/lib/x86_64-linux-gnu/libc.so.6
alloy   6741 alloy  mem       REG               0,74     14488 593360 /usr/lib/x86_64-linux-gnu/libdl.so.2
alloy   6741 alloy  mem       REG               0,74     14488 593425 /usr/lib/x86_64-linux-gnu/libpthread.so.0
alloy   6741 alloy  mem       REG               0,74    244816 593324 /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2
alloy   6741 alloy    0r      CHR                1,3       0t0     56 /dev/null
alloy   6741 alloy    1u     unix 0xffff9ef8d619d0c0       0t0 212269 type=STREAM (CONNECTED)
alloy   6741 alloy    2u     unix 0xffff9ef8d619d0c0       0t0 212269 type=STREAM (CONNECTED)
alloy   6741 alloy    3u     IPv6             214369       0t0    TCP *:12345 (LISTEN)
alloy   6741 alloy    4u  a_inode               0,14         0  14426 [eventpoll:3,5,9]
alloy   6741 alloy    5r     FIFO               0,13       0t0 212273 pipe
alloy   6741 alloy    6w     FIFO               0,13       0t0 212273 pipe
alloy   6741 alloy    7r  a_inode               0,14         0  14426 inotify
alloy   6741 alloy    8r      REG               0,74   8388608 626634 /var/log/journal/70017234f51642008dbce1a66079bc19/system.journal
alloy   6741 alloy    9u     IPv4             215369       0t0    TCP localhost:51066->localhost:3100 (ESTABLISHED)
```
</details>

