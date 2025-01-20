# Test Results: 2025-01-20T01:45:24Z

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
Jan 20 01:43:24 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 01:43:26 debian-instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 20 01:43:26 debian-instance influxd-systemd-start.sh[2262]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 01:43:26 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-20T01:43:26.230777Z lvl=info msg="Welcome to InfluxDB" log_id=0uCLuc5W000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Jan 20 01:43:26 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-20T01:43:26.233736Z lvl=info msg="Resources opened" log_id=0uCLuc5W000 service=bolt path=/var/lib/influxdb/influxd.bolt
Jan 20 01:43:26 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-20T01:43:26.233811Z lvl=info msg="Resources opened" log_id=0uCLuc5W000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Jan 20 01:43:26 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-20T01:43:26.234190Z lvl=info msg="Bringing up metadata migrations" log_id=0uCLuc5W000 service="KV migrations" migration_count=20
Jan 20 01:43:26 debian-instance influxd-systemd-start.sh[2276]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 01:43:26 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-20T01:43:26.275569Z lvl=info msg="Bringing up metadata migrations" log_id=0uCLuc5W000 service="SQL migrations" migration_count=8
Jan 20 01:43:26 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-20T01:43:26.302772Z lvl=info msg="Using data dir" log_id=0uCLuc5W000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Jan 20 01:43:26 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-20T01:43:26.302961Z lvl=info msg="Compaction settings" log_id=0uCLuc5W000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Jan 20 01:43:26 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-20T01:43:26.302979Z lvl=info msg="Open store (start)" log_id=0uCLuc5W000 service=storage-engine service=store op_name=tsdb_open op_event=start
Jan 20 01:43:26 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-20T01:43:26.303031Z lvl=info msg="Open store (end)" log_id=0uCLuc5W000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.053ms
Jan 20 01:43:26 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-20T01:43:26.303063Z lvl=info msg="Starting retention policy enforcement service" log_id=0uCLuc5W000 service=retention check_interval=30m
Jan 20 01:43:26 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-20T01:43:26.303079Z lvl=info msg="Starting precreation service" log_id=0uCLuc5W000 service=shard-precreation check_interval=10m advance_period=30m
Jan 20 01:43:26 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-20T01:43:26.303774Z lvl=info msg="Starting query controller" log_id=0uCLuc5W000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Jan 20 01:43:26 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-20T01:43:26.305103Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0uCLuc5W000 max_select_point=0 max_select_series=0 max_select_buckets=0
Jan 20 01:43:26 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-20T01:43:26.308728Z lvl=info msg=Listening log_id=0uCLuc5W000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Jan 20 01:43:26 debian-instance influxd-systemd-start.sh[2286]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 01:43:26 debian-instance influxd-systemd-start.sh[2260]: InfluxDB started
Jan 20 01:43:26 debian-instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 20 01:43:47 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 01:43:47 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 01:44:02 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 01:44:02 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 01:44:02 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 01:44:02 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 01:44:13 debian-instance systemd[1]: Stopping influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 20 01:44:13 debian-instance systemd[1]: influxdb.service: Deactivated successfully.
Jan 20 01:44:13 debian-instance systemd[1]: Stopped influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 20 01:44:13 debian-instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 20 01:44:14 debian-instance influxd-systemd-start.sh[6179]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 01:44:14 debian-instance influxd-systemd-start.sh[6178]: ts=2025-01-20T01:44:14.055203Z lvl=info msg="Welcome to InfluxDB" log_id=0uCLxXul000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Jan 20 01:44:14 debian-instance influxd-systemd-start.sh[6178]: ts=2025-01-20T01:44:14.055977Z lvl=info msg="Resources opened" log_id=0uCLxXul000 service=bolt path=/var/lib/influxdb/influxd.bolt
Jan 20 01:44:14 debian-instance influxd-systemd-start.sh[6178]: ts=2025-01-20T01:44:14.056120Z lvl=info msg="Resources opened" log_id=0uCLxXul000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Jan 20 01:44:14 debian-instance influxd-systemd-start.sh[6178]: ts=2025-01-20T01:44:14.059155Z lvl=info msg="Checking InfluxDB metadata for prior version." log_id=0uCLxXul000 bolt_path=/var/lib/influxdb/influxd.bolt
Jan 20 01:44:14 debian-instance influxd-systemd-start.sh[6178]: ts=2025-01-20T01:44:14.059352Z lvl=info msg="Using data dir" log_id=0uCLxXul000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Jan 20 01:44:14 debian-instance influxd-systemd-start.sh[6178]: ts=2025-01-20T01:44:14.059406Z lvl=info msg="Compaction settings" log_id=0uCLxXul000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Jan 20 01:44:14 debian-instance influxd-systemd-start.sh[6178]: ts=2025-01-20T01:44:14.059418Z lvl=info msg="Open store (start)" log_id=0uCLxXul000 service=storage-engine service=store op_name=tsdb_open op_event=start
Jan 20 01:44:14 debian-instance influxd-systemd-start.sh[6178]: ts=2025-01-20T01:44:14.059494Z lvl=info msg="Open store (end)" log_id=0uCLxXul000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.078ms
Jan 20 01:44:14 debian-instance influxd-systemd-start.sh[6178]: ts=2025-01-20T01:44:14.059529Z lvl=info msg="Starting retention policy enforcement service" log_id=0uCLxXul000 service=retention check_interval=30m
Jan 20 01:44:14 debian-instance influxd-systemd-start.sh[6178]: ts=2025-01-20T01:44:14.059541Z lvl=info msg="Starting precreation service" log_id=0uCLxXul000 service=shard-precreation check_interval=10m advance_period=30m
Jan 20 01:44:14 debian-instance influxd-systemd-start.sh[6178]: ts=2025-01-20T01:44:14.060245Z lvl=info msg="Starting query controller" log_id=0uCLxXul000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Jan 20 01:44:14 debian-instance influxd-systemd-start.sh[6178]: ts=2025-01-20T01:44:14.061914Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0uCLxXul000 max_select_point=0 max_select_series=0 max_select_buckets=0
Jan 20 01:44:14 debian-instance influxd-systemd-start.sh[6178]: ts=2025-01-20T01:44:14.067471Z lvl=info msg=Listening log_id=0uCLxXul000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Jan 20 01:44:14 debian-instance influxd-systemd-start.sh[6193]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 01:44:14 debian-instance influxd-systemd-start.sh[6205]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 01:44:14 debian-instance influxd-systemd-start.sh[6177]: InfluxDB started
Jan 20 01:44:14 debian-instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 20 01:44:15 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 01:44:24 debian-instance influxd-systemd-start.sh[6178]: ts=2025-01-20T01:44:24.707949Z lvl=info msg="index opened with 8 partitions" log_id=0uCLxXul000 service=storage-engine index=tsi
Jan 20 01:44:24 debian-instance influxd-systemd-start.sh[6178]: ts=2025-01-20T01:44:24.708343Z lvl=info msg="loading changes (start)" log_id=0uCLxXul000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/7ea330232a4a5a25/autogen/1/fields.idxl op_event=start
Jan 20 01:44:24 debian-instance influxd-systemd-start.sh[6178]: ts=2025-01-20T01:44:24.708386Z lvl=info msg="loading changes (end)" log_id=0uCLxXul000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/7ea330232a4a5a25/autogen/1/fields.idxl op_event=end op_elapsed=0.045ms
Jan 20 01:44:24 debian-instance influxd-systemd-start.sh[6178]: ts=2025-01-20T01:44:24.708603Z lvl=info msg="Reindexing TSM data" log_id=0uCLxXul000 service=storage-engine engine=tsm1 db_shard_id=1
Jan 20 01:44:24 debian-instance influxd-systemd-start.sh[6178]: ts=2025-01-20T01:44:24.708617Z lvl=info msg="Reindexing WAL data" log_id=0uCLxXul000 service=storage-engine engine=tsm1 db_shard_id=1
Jan 20 01:44:24 debian-instance influxd-systemd-start.sh[6178]: ts=2025-01-20T01:44:24.716855Z lvl=info msg="saving field index changes (start)" log_id=0uCLxXul000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 20 01:44:24 debian-instance influxd-systemd-start.sh[6178]: ts=2025-01-20T01:44:24.718038Z lvl=info msg="saving field index changes (end)" log_id=0uCLxXul000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=1.206ms
Jan 20 01:44:34 debian-instance influxd-systemd-start.sh[6178]: ts=2025-01-20T01:44:34.694335Z lvl=info msg="saving field index changes (start)" log_id=0uCLxXul000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 20 01:44:34 debian-instance influxd-systemd-start.sh[6178]: ts=2025-01-20T01:44:34.694924Z lvl=info msg="saving field index changes (end)" log_id=0uCLxXul000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.593ms
Jan 20 01:44:44 debian-instance influxd-systemd-start.sh[6178]: ts=2025-01-20T01:44:44.692600Z lvl=info msg="saving field index changes (start)" log_id=0uCLxXul000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 20 01:44:44 debian-instance influxd-systemd-start.sh[6178]: ts=2025-01-20T01:44:44.693532Z lvl=info msg="saving field index changes (end)" log_id=0uCLxXul000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.936ms
Jan 20 01:44:48 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 01:44:48 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring:
```
</details>

<details>
<summary><b>TELEGRAF Logs</b></summary>

```
Jan 20 01:43:47 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 01:43:47 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 01:44:02 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 01:44:02 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 01:44:02 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 01:44:02 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 01:44:14 debian-instance systemd[1]: Starting telegraf.service - Telegraf...
Jan 20 01:44:14 debian-instance telegraf[6264]: 2025-01-20T01:44:14Z I! Loading config: /etc/telegraf/telegraf.conf
Jan 20 01:44:14 debian-instance telegraf[6264]: 2025-01-20T01:44:14Z I! Loading config: /etc/telegraf/telegraf.d/inputs.conf
Jan 20 01:44:14 debian-instance telegraf[6264]: 2025-01-20T01:44:14Z I! Loading config: /etc/telegraf/telegraf.d/output-localhost.conf
Jan 20 01:44:14 debian-instance telegraf[6264]: 2025-01-20T01:44:14Z I! Starting Telegraf 1.33.1 brought to you by InfluxData the makers of InfluxDB
Jan 20 01:44:14 debian-instance telegraf[6264]: 2025-01-20T01:44:14Z I! Available plugins: 236 inputs, 9 aggregators, 33 processors, 26 parsers, 63 outputs, 6 secret-stores
Jan 20 01:44:14 debian-instance telegraf[6264]: 2025-01-20T01:44:14Z I! Loaded inputs: cpu (2x) disk (2x) diskio (2x) interrupts kernel (2x) linux_sysctl_fs mem (2x) net netstat nstat processes (2x) swap (2x) system (2x)
Jan 20 01:44:14 debian-instance telegraf[6264]: 2025-01-20T01:44:14Z I! Loaded aggregators:
Jan 20 01:44:14 debian-instance telegraf[6264]: 2025-01-20T01:44:14Z I! Loaded processors:
Jan 20 01:44:14 debian-instance telegraf[6264]: 2025-01-20T01:44:14Z I! Loaded secretstores:
Jan 20 01:44:14 debian-instance telegraf[6264]: 2025-01-20T01:44:14Z I! Loaded outputs: influxdb_v2
Jan 20 01:44:14 debian-instance telegraf[6264]: 2025-01-20T01:44:14Z I! Tags enabled: host=debian-instance
Jan 20 01:44:14 debian-instance telegraf[6264]: 2025-01-20T01:44:14Z I! [agent] Config: Interval:10s, Quiet:false, Hostname:"debian-instance", Flush Interval:10s
Jan 20 01:44:14 debian-instance telegraf[6264]: 2025-01-20T01:44:14Z W! [agent] The default value of 'skip_processors_after_aggregators' will change to 'true' with Telegraf v1.40.0! If you need the current default behavior, please explicitly set the option to 'false'!
Jan 20 01:44:14 debian-instance telegraf[6264]: 2025-01-20T01:44:14Z W! DeprecationWarning: Value "false" for option "ignore_protocol_stats" of plugin "inputs.net" deprecated since version 1.27.3 and will be removed in 1.36.0: use the 'inputs.nstat' plugin instead for protocol stats
Jan 20 01:44:14 debian-instance systemd[1]: Started telegraf.service - Telegraf.
Jan 20 01:44:15 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 01:44:20 debian-instance telegraf[6264]: 2025-01-20T01:44:20Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Jan 20 01:44:20 debian-instance telegraf[6264]: 2025-01-20T01:44:20Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Jan 20 01:44:20 debian-instance telegraf[6264]: 2025-01-20T01:44:20Z W! [inputs.diskio] Unable to gather disk name for "sdb15": error reading /dev/.udev/db/block:sdb15: stat /dev/.udev/db/block:sdb15: no such file or directory
Jan 20 01:44:20 debian-instance telegraf[6264]: 2025-01-20T01:44:20Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Jan 20 01:44:20 debian-instance telegraf[6264]: 2025-01-20T01:44:20Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Jan 20 01:44:20 debian-instance telegraf[6264]: 2025-01-20T01:44:20Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Jan 20 01:44:20 debian-instance telegraf[6264]: 2025-01-20T01:44:20Z W! [inputs.diskio] Unable to gather disk name for "sdb14": error reading /dev/.udev/db/block:sdb14: stat /dev/.udev/db/block:sdb14: no such file or directory
Jan 20 01:44:20 debian-instance telegraf[6264]: 2025-01-20T01:44:20Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Jan 20 01:44:20 debian-instance telegraf[6264]: 2025-01-20T01:44:20Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Jan 20 01:44:20 debian-instance telegraf[6264]: 2025-01-20T01:44:20Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Jan 20 01:44:20 debian-instance telegraf[6264]: 2025-01-20T01:44:20Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Jan 20 01:44:20 debian-instance telegraf[6264]: 2025-01-20T01:44:20Z W! [inputs.diskio] Unable to gather disk name for "sdb14": error reading /dev/.udev/db/block:sdb14: stat /dev/.udev/db/block:sdb14: no such file or directory
Jan 20 01:44:20 debian-instance telegraf[6264]: 2025-01-20T01:44:20Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Jan 20 01:44:20 debian-instance telegraf[6264]: 2025-01-20T01:44:20Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Jan 20 01:44:20 debian-instance telegraf[6264]: 2025-01-20T01:44:20Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Jan 20 01:44:20 debian-instance telegraf[6264]: 2025-01-20T01:44:20Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Jan 20 01:44:20 debian-instance telegraf[6264]: 2025-01-20T01:44:20Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Jan 20 01:44:20 debian-instance telegraf[6264]: 2025-01-20T01:44:20Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Jan 20 01:44:20 debian-instance telegraf[6264]: 2025-01-20T01:44:20Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Jan 20 01:44:20 debian-instance telegraf[6264]: 2025-01-20T01:44:20Z W! [inputs.diskio] Unable to gather disk name for "sdb15": error reading /dev/.udev/db/block:sdb15: stat /dev/.udev/db/block:sdb15: no such file or directory
Jan 20 01:44:48 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 01:44:48 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
```
</details>

<details>
<summary><b>LOKI Logs</b></summary>

```
Jan 20 01:44:02 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 20 01:44:02 debian-instance loki[5191]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 20 01:44:02 debian-instance loki[5191]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 20 01:44:02 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 20 01:44:02 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 20 01:44:04 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 1.
Jan 20 01:44:04 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 20 01:44:04 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 20 01:44:04 debian-instance loki[5400]: mkdir /var/lib/loki: permission denied
Jan 20 01:44:04 debian-instance loki[5400]: error initialising module: ruler-storage
Jan 20 01:44:04 debian-instance loki[5400]: github.com/grafana/dskit/modules.(*Manager).initModule
Jan 20 01:44:04 debian-instance loki[5400]:         /src/loki/vendor/github.com/grafana/dskit/modules/modules.go:138
Jan 20 01:44:04 debian-instance loki[5400]: github.com/grafana/dskit/modules.(*Manager).InitModuleServices
Jan 20 01:44:04 debian-instance loki[5400]:         /src/loki/vendor/github.com/grafana/dskit/modules/modules.go:108
Jan 20 01:44:04 debian-instance loki[5400]: github.com/grafana/loki/v3/pkg/loki.(*Loki).Run
Jan 20 01:44:04 debian-instance loki[5400]:         /src/loki/pkg/loki/loki.go:492
Jan 20 01:44:04 debian-instance loki[5400]: main.main
Jan 20 01:44:04 debian-instance loki[5400]:         /src/loki/cmd/loki/main.go:129
Jan 20 01:44:04 debian-instance loki[5400]: runtime.main
Jan 20 01:44:04 debian-instance loki[5400]:         /usr/local/go/src/runtime/proc.go:272
Jan 20 01:44:04 debian-instance loki[5400]: runtime.goexit
Jan 20 01:44:04 debian-instance loki[5400]:         /usr/local/go/src/runtime/asm_amd64.s:1700
Jan 20 01:44:04 debian-instance loki[5400]: level=info ts=2025-01-20T01:44:04.91768269Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 20 01:44:04 debian-instance loki[5400]: level=info ts=2025-01-20T01:44:04.917720291Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 20 01:44:04 debian-instance loki[5400]: level=info ts=2025-01-20T01:44:04.918522431Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Jan 20 01:44:04 debian-instance loki[5400]: level=error ts=2025-01-20T01:44:04.920299198Z caller=log.go:216 msg="error running loki" err="mkdir /var/lib/loki: permission denied\nerror initialising module: ruler-storage\ngithub.com/grafana/dskit/modules.(*Manager).initModule\n\t/src/loki/vendor/github.com/grafana/dskit/modules/modules.go:138\ngithub.com/grafana/dskit/modules.(*Manager).InitModuleServices\n\t/src/loki/vendor/github.com/grafana/dskit/modules/modules.go:108\ngithub.com/grafana/loki/v3/pkg/loki.(*Loki).Run\n\t/src/loki/pkg/loki/loki.go:492\nmain.main\n\t/src/loki/cmd/loki/main.go:129\nruntime.main\n\t/usr/local/go/src/runtime/proc.go:272\nruntime.goexit\n\t/usr/local/go/src/runtime/asm_amd64.s:1700"
Jan 20 01:44:04 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 20 01:44:04 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 20 01:44:07 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 2.
Jan 20 01:44:07 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 20 01:44:07 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.150699538Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.15093724Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.153775174Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.156780726Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.157040465Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.823µs distinct_users_len=0 distinct_users=
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.157080321Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.157687085Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.157732992Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.15775801Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.165064027Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.165611609Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.169763548Z caller=module_service.go:82 msg=starting module=server
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.169867805Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.169965114Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.169980955Z caller=module_service.go:82 msg=starting module=memberlist-kv
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.170015931Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.170114275Z caller=module_service.go:82 msg=starting module=store
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.170212475Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.170218522Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=scheduler
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.170231687Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.17040614Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.170434965Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.170457997Z caller=module_service.go:82 msg=starting module=ring
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.17051702Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.17054273Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.170567858Z caller=module_service.go:82 msg=starting module=ingester-querier
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.170568908Z caller=module_service.go:82 msg=starting module=analytics
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.170638105Z caller=module_service.go:82 msg=starting module=ingester
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.170692185Z caller=module_service.go:82 msg=starting module=distributor
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.170691155Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Jan 20 01:44:07 debian-instance loki[5707]: level=error ts=2025-01-20T01:44:07.170734786Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.170749005Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.170782697Z caller=module_service.go:82 msg=starting module=compactor
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.170794322Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=123.726µs errors=false
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.170803219Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.170878749Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.170958872Z caller=module_service.go:82 msg=starting module=ruler
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.170980022Z caller=ruler.go:533 msg="ruler up and running"
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.171079449Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=debian-instance ring=distributor
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.171106075Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=433.094µs errors=false
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.17112482Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.171131724Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=460.626µs
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.171142872Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=compactor
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.171150356Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.171251198Z caller=wal.go:156 msg=started component=wal
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.171309379Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.171308941Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.171324197Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.171339609Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.171372428Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.171398671Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.171531714Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=9.720422232s
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.335812272Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.335890816Z caller=module_service.go:82 msg=starting module=query-scheduler
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.335989315Z caller=module_service.go:82 msg=starting module=query-frontend
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.336107313Z caller=module_service.go:82 msg=starting module=querier
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.366126421Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Jan 20 01:44:07 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:07.366167689Z caller=loki.go:542 msg="Loki started" startup_time=226.616029ms
Jan 20 01:44:10 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:10.336899348Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Jan 20 01:44:10 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:10.336915356Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Jan 20 01:44:12 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:12.367158399Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Jan 20 01:44:12 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:12.367201721Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Jan 20 01:44:15 debian-instance systemd[1]: Stopping loki.service - Loki service...
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.282818697Z caller=signals.go:62 msg="=== received SIGINT/SIGTERM ===\n*** exiting"
Jan 20 01:44:15 debian-instance loki[5707]: level=error ts=2025-01-20T01:44:15.2831342Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.28318427Z caller=manager.go:267 msg="stopping user managers"
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.28319485Z caller=manager.go:281 msg="all user managers stopped"
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.283201532Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.283216778Z caller=wal.go:144 msg=stopped component=wal
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.283219706Z caller=module_service.go:120 msg="module stopped" module=ruler
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.283228961Z caller=lifecycler.go:594 component=ingester msg="lifecycler loop() exited gracefully" ring=ingester
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.283243258Z caller=lifecycler.go:977 component=ingester msg="changing instance state from" old_state=ACTIVE new_state=LEAVING ring=ingester
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.283251165Z caller=basic_lifecycler.go:240 component=distributor msg="ring lifecycler is shutting down" ring=distributor
Jan 20 01:44:15 debian-instance loki[5707]: level=error ts=2025-01-20T01:44:15.283333637Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.283338057Z caller=lifecycler.go:1056 component=ingester msg="transfers are disabled"
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.283339051Z caller=basic_lifecycler.go:405 component=distributor msg="unregistering instance from ring" ring=distributor
Jan 20 01:44:15 debian-instance loki[5707]: level=error ts=2025-01-20T01:44:15.283346721Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.28334527Z caller=lifecycler.go:1073 component=ingester msg="lifecycler entering final sleep before shutdown" final_sleep=0s
Jan 20 01:44:15 debian-instance loki[5707]: level=error ts=2025-01-20T01:44:15.283354736Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.283368527Z caller=basic_lifecycler.go:280 component=distributor msg="instance removed from the ring" ring=distributor
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.283383512Z caller=lifecycler.go:646 component=ingester msg="instance removed from the KV store" ring=ingester
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.28341415Z caller=compactor.go:475 msg="compactor exiting"
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.283435353Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=compactor
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.283490066Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=compactor
Jan 20 01:44:15 debian-instance loki[5707]: level=error ts=2025-01-20T01:44:15.283495291Z caller=compactor.go:534 msg="failed to run compaction" err="context canceled"
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.28350519Z caller=compactor.go:592 msg="compactor started"
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.283541188Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=compactor
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.28365873Z caller=module_service.go:120 msg="module stopped" module=distributor
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.283670401Z caller=module_service.go:120 msg="module stopped" module=compactor
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.283681434Z caller=module_service.go:120 msg="module stopped" module=ingester
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.283967015Z caller=module_service.go:120 msg="module stopped" module=querier
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.283997853Z caller=module_service.go:120 msg="module stopped" module=ingester-querier
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.284365392Z caller=table_manager.go:77 index-store=tsdb-2024-05-30 msg="stopping table manager"
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.284383807Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.284402482Z caller=module_service.go:120 msg="module stopped" module=store
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.783668515Z caller=module_service.go:120 msg="module stopped" module=query-frontend
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.783773585Z caller=module_service.go:120 msg="module stopped" module=query-frontend-tripperware
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.783781733Z caller=module_service.go:120 msg="module stopped" module=query-scheduler
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.783798886Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=scheduler
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.783915816Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=scheduler
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.783945629Z caller=module_service.go:120 msg="module stopped" module=cache-generation-loader
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.783957194Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=scheduler
Jan 20 01:44:15 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:15.783969304Z caller=module_service.go:120 msg="module stopped" module=query-scheduler-ring
Jan 20 01:44:47 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:47.17506921Z caller=module_service.go:120 msg="module stopped" module=analytics
Jan 20 01:44:48 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:48.179077754Z caller=module_service.go:120 msg="module stopped" module=ring
Jan 20 01:44:48 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:48.179167701Z caller=module_service.go:120 msg="module stopped" module=memberlist-kv
Jan 20 01:44:48 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:48.179591938Z caller=modules.go:1917 msg="server stopped"
Jan 20 01:44:48 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:48.179605334Z caller=module_service.go:120 msg="module stopped" module=server
Jan 20 01:44:48 debian-instance loki[5707]: level=info ts=2025-01-20T01:44:48.179618749Z caller=loki.go:542 msg="Loki stopped" running_time=41.04006773s
Jan 20 01:44:48 debian-instance systemd[1]: loki.service: Deactivated successfully.
Jan 20 01:44:48 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 20 01:44:48 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.248178498Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.248215467Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.250803491Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.254667785Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.162µs distinct_users_len=0 distinct_users=
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.254708481Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.254833759Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.254946208Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.254978909Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.255001011Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.256735932Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.25827811Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.261504206Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.261537487Z caller=module_service.go:82 msg=starting module=server
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.261574017Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.261623921Z caller=module_service.go:82 msg=starting module=memberlist-kv
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.261633129Z caller=module_service.go:82 msg=starting module=store
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.261638779Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.261722446Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.261773642Z caller=module_service.go:82 msg=starting module=ring
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.261791075Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.261815982Z caller=module_service.go:82 msg=starting module=analytics
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.261879379Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=scheduler
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.261889959Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.262014866Z caller=module_service.go:82 msg=starting module=ingester-querier
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.262023292Z caller=module_service.go:82 msg=starting module=compactor
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.26202328Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.262036966Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.262049872Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.262076329Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.262085519Z caller=module_service.go:82 msg=starting module=ingester
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.262094476Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.262122516Z caller=module_service.go:82 msg=starting module=ruler
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.26212361Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.26212988Z caller=ruler.go:533 msg="ruler up and running"
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.262167783Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=compactor
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.262172723Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.262183571Z caller=module_service.go:82 msg=starting module=distributor
Jan 20 01:44:48 debian-instance loki[6346]: level=error ts=2025-01-20T01:44:48.262211584Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.262239979Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.262244257Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.262253282Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=debian-instance ring=distributor
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.26226684Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.262274263Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=180.77µs errors=false
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.262279994Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.262454212Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=360.608µs errors=false
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.262462167Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.262467056Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=373.251µs
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.262497253Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.262515677Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.262545133Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.262647144Z caller=wal.go:156 msg=started component=wal
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.262664227Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=3.402703261s
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.420099527Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.420226864Z caller=module_service.go:82 msg=starting module=query-scheduler
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.420329507Z caller=module_service.go:82 msg=starting module=querier
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.420378368Z caller=module_service.go:82 msg=starting module=query-frontend
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.444240124Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Jan 20 01:44:48 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:48.444287904Z caller=loki.go:542 msg="Loki started" startup_time=215.242238ms
Jan 20 01:44:51 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:51.421285339Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Jan 20 01:44:51 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:51.421306076Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Jan 20 01:44:53 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:53.444699438Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Jan 20 01:44:53 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:53.44474821Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Jan 20 01:44:58 debian-instance loki[6346]: level=info ts=2025-01-20T01:44:58.421152299Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Jan 20 01:45:18 debian-instance loki[6346]: level=info ts=2025-01-20T01:45:18.262771147Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Jan 20 01:45:18 debian-instance loki[6346]: level=info ts=2025-01-20T01:45:18.26279375Z caller=recalculate_owned_streams.go:63 msg="detected ring changes, re-evaluating streams ownership"
Jan 20 01:45:18 debian-instance loki[6346]: level=info ts=2025-01-20T01:45:18.262807195Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Jan 20 01:45:32 debian-instance loki[6346]: level=info ts=2025-01-20T01:45:32.033296225Z caller=roundtrip.go:359 org_id=fake traceID=3ba0ab9da53b4e17 msg="executing query" type=range query="{job=\"loki.source.journal.read\"}" start=2025-01-20T01:40:32.032224773Z end=2025-01-20T01:45:32.032224773Z start_delta=5m0.001069539s end_delta=1.069659ms length=5m0s step=1000 query_hash=1494052604
Jan 20 01:45:32 debian-instance loki[6346]: level=info ts=2025-01-20T01:45:32.034170777Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=false table=index_20108 wait_for_lock=1.112µs
Jan 20 01:45:32 debian-instance loki[6346]: level=info ts=2025-01-20T01:45:32.034197237Z caller=table_manager.go:204 index-store=tsdb-2024-05-30 msg="downloading all files for table" table=index_20108
Jan 20 01:45:32 debian-instance loki[6346]: ts=2025-01-20T01:45:32.034523775Z caller=spanlogger.go:111 table-name=index_20108 user=fake caller=log.go:168 level=info msg="init index set" duration=107.702µs success=true
Jan 20 01:45:32 debian-instance loki[6346]: ts=2025-01-20T01:45:32.034528069Z caller=spanlogger.go:111 table-name=index_20108 user-id=fake user=fake caller=log.go:168 level=info msg="init index set" duration=126.027µs success=true
Jan 20 01:45:32 debian-instance loki[6346]: ts=2025-01-20T01:45:32.034543672Z caller=spanlogger.go:111 table-name=index_20108 user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=107.702µs
Jan 20 01:45:32 debian-instance loki[6346]: ts=2025-01-20T01:45:32.034552038Z caller=spanlogger.go:111 table-name=index_20108 user-id=fake user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=126.027µs
Jan 20 01:45:32 debian-instance loki[6346]: level=info ts=2025-01-20T01:45:32.034806534Z caller=metrics.go:409 org_id=fake traceID=3ba0ab9da53b4e17 latency=fast query_type=stats start=2025-01-20T01:40:02Z end=2025-01-20T01:45:32Z start_delta=5m30.03480466s end_delta=34.804881ms length=5m30s duration=768.532µs status=200 query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 total_entries=1
Jan 20 01:45:32 debian-instance loki[6346]: level=info ts=2025-01-20T01:45:32.036254014Z caller=engine.go:263 component=querier org_id=fake traceID=3ba0ab9da53b4e17 msg="executing query" query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 type=range length=5m0s step=1s
Jan 20 01:45:32 debian-instance loki[6346]: level=info ts=2025-01-20T01:45:32.038165286Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20108 wait_for_lock=5.5µs
Jan 20 01:45:32 debian-instance loki[6346]: level=info ts=2025-01-20T01:45:32.038400158Z caller=metrics.go:237 component=querier org_id=fake traceID=3ba0ab9da53b4e17 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.006161418s end_delta=6.161579ms step=1s duration=2.097482ms status=200 limit=2 returned_lines=2 throughput=59MB total_bytes=124kB total_bytes_structured_metadata=9.1kB lines_per_second=542078 total_lines=1137 post_filter_lines=1137 total_entries=2 store_chunks_download_time=0s queue_time=31.311µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=73.118µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=124kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1137 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 20 01:45:32 debian-instance loki[6346]: level=info ts=2025-01-20T01:45:32.039568563Z caller=metrics.go:237 component=frontend org_id=fake traceID=3ba0ab9da53b4e17 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.007335514s end_delta=7.335645ms step=1s duration=6.125691ms status=200 limit=2 returned_lines=0 throughput=20MB total_bytes=124kB total_bytes_structured_metadata=9.1kB lines_per_second=185611 total_lines=1137 post_filter_lines=1137 total_entries=2 store_chunks_download_time=0s queue_time=31µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=73.118µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=124kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1137 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 20 01:45:32 debian-instance loki[6346]: level=info ts=2025-01-20T01:45:32.798625498Z caller=roundtrip.go:359 org_id=fake traceID=38df7aa02d8ff459 msg="executing query" type=range query="{job=~\"loki.*|systemd-journal|alloy.*\"}" start=2025-01-20T01:40:32Z end=2025-01-20T01:45:32.797530947Z start_delta=5m0.798623564s end_delta=1.092757ms length=5m0.797530947s step=1000 query_hash=678938088
Jan 20 01:45:32 debian-instance loki[6346]: level=info ts=2025-01-20T01:45:32.799318963Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20108 wait_for_lock=1.273µs
Jan 20 01:45:32 debian-instance loki[6346]: level=info ts=2025-01-20T01:45:32.799433779Z caller=metrics.go:409 org_id=fake traceID=38df7aa02d8ff459 latency=fast query_type=stats start=2025-01-20T01:40:02Z end=2025-01-20T01:45:32Z start_delta=5m30.799431906s end_delta=799.432066ms length=5m30s duration=295.526µs status=200 query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 total_entries=1
Jan 20 01:45:32 debian-instance loki[6346]: level=info ts=2025-01-20T01:45:32.800391676Z caller=engine.go:263 component=querier org_id=fake traceID=38df7aa02d8ff459 msg="executing query" query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 type=range length=5m0.797530947s step=1s
Jan 20 01:45:32 debian-instance loki[6346]: level=info ts=2025-01-20T01:45:32.802022561Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20108 wait_for_lock=671ns
Jan 20 01:45:32 debian-instance loki[6346]: level=info ts=2025-01-20T01:45:32.802318414Z caller=metrics.go:237 component=querier org_id=fake traceID=38df7aa02d8ff459 latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m0.797530947s start_delta=5m0.802307363s end_delta=4.776556ms step=1s duration=1.880831ms status=200 limit=10 returned_lines=10 throughput=70MB total_bytes=131kB total_bytes_structured_metadata=9.2kB lines_per_second=612495 total_lines=1152 post_filter_lines=1152 total_entries=10 store_chunks_download_time=0s queue_time=43.398µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=123.507µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=131kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1152 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 20 01:45:32 debian-instance loki[6346]: level=info ts=2025-01-20T01:45:32.802961361Z caller=metrics.go:237 component=frontend org_id=fake traceID=38df7aa02d8ff459 latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m0.797530947s start_delta=5m0.802951562s end_delta=5.420745ms step=1s duration=4.131448ms status=200 limit=10 returned_lines=0 throughput=32MB total_bytes=131kB total_bytes_structured_metadata=9.2kB lines_per_second=278836 total_lines=1152 post_filter_lines=1152 total_entries=10 store_chunks_download_time=0s queue_time=43µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=123.507µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=131kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1152 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
```
</details>

<details>
<summary><b>ALLOY Logs</b></summary>

```
Jan 20 01:44:48 debian-instance systemd[1]: Started alloy.service - Vendor-agnostic OpenTelemetry Collector distribution with programmable pipelines.
Jan 20 01:44:49 debian-instance alloy[6433]: ts=2025-01-20T01:44:49.022314676Z level=info "boringcrypto enabled"=false
Jan 20 01:44:49 debian-instance alloy[6433]: ts=2025-01-20T01:44:49.021450913Z level=info source=/go/pkg/mod/github.com/!kim!machine!gun/automemlimit@v0.6.0/memlimit/memlimit.go:170 msg="memory is not limited, skipping: %v" package=github.com/KimMachineGun/automemlimit/memlimit !BADKEY="memory is not limited"
Jan 20 01:44:49 debian-instance alloy[6433]: ts=2025-01-20T01:44:49.022367756Z level=info msg="no peer discovery configured: both join and discover peers are empty" service=cluster
Jan 20 01:44:49 debian-instance alloy[6433]: ts=2025-01-20T01:44:49.022373356Z level=info msg="starting complete graph evaluation" controller_path=/ controller_id="" trace_id=1a5cb598f91240ada9b6d50d606d4510
Jan 20 01:44:49 debian-instance alloy[6433]: ts=2025-01-20T01:44:49.022384648Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=1a5cb598f91240ada9b6d50d606d4510 node_id=logging duration=89.227µs
Jan 20 01:44:49 debian-instance alloy[6433]: ts=2025-01-20T01:44:49.022395108Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=1a5cb598f91240ada9b6d50d606d4510 node_id=otel duration=1.443µs
Jan 20 01:44:49 debian-instance alloy[6433]: ts=2025-01-20T01:44:49.02240683Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=1a5cb598f91240ada9b6d50d606d4510 node_id=labelstore duration=4.358µs
Jan 20 01:44:49 debian-instance alloy[6433]: ts=2025-01-20T01:44:49.023208436Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=1a5cb598f91240ada9b6d50d606d4510 node_id=loki.write.localhost duration=793.551µs
Jan 20 01:44:49 debian-instance alloy[6433]: ts=2025-01-20T01:44:49.023436866Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=1a5cb598f91240ada9b6d50d606d4510 node_id=loki.relabel.journal duration=206.868µs
Jan 20 01:44:49 debian-instance alloy[6433]: ts=2025-01-20T01:44:49.02487054Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=1a5cb598f91240ada9b6d50d606d4510 node_id=loki.source.journal.read duration=1.411833ms
Jan 20 01:44:49 debian-instance alloy[6433]: ts=2025-01-20T01:44:49.024900406Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=1a5cb598f91240ada9b6d50d606d4510 node_id=tracing duration=7.704µs
Jan 20 01:44:49 debian-instance alloy[6433]: ts=2025-01-20T01:44:49.024943878Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=1a5cb598f91240ada9b6d50d606d4510 node_id=remotecfg duration=32.701µs
Jan 20 01:44:49 debian-instance alloy[6433]: ts=2025-01-20T01:44:49.024973113Z level=info msg="applying non-TLS config to HTTP server" service=http
Jan 20 01:44:49 debian-instance alloy[6433]: ts=2025-01-20T01:44:49.024983933Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=1a5cb598f91240ada9b6d50d606d4510 node_id=http duration=21.661µs
Jan 20 01:44:49 debian-instance alloy[6433]: ts=2025-01-20T01:44:49.025002088Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=1a5cb598f91240ada9b6d50d606d4510 node_id=cluster duration=4.729µs
Jan 20 01:44:49 debian-instance alloy[6433]: ts=2025-01-20T01:44:49.025025451Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=1a5cb598f91240ada9b6d50d606d4510 node_id=livedebugging duration=11.942µs
Jan 20 01:44:49 debian-instance alloy[6433]: ts=2025-01-20T01:44:49.025043716Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=1a5cb598f91240ada9b6d50d606d4510 node_id=ui duration=4.429µs
Jan 20 01:44:49 debian-instance alloy[6433]: ts=2025-01-20T01:44:49.025056009Z level=info msg="finished complete graph evaluation" controller_path=/ controller_id="" trace_id=1a5cb598f91240ada9b6d50d606d4510 duration=2.827635ms
Jan 20 01:44:49 debian-instance alloy[6433]: ts=2025-01-20T01:44:49.025175179Z level=info msg="scheduling loaded components and services"
Jan 20 01:44:49 debian-instance alloy[6433]: ts=2025-01-20T01:44:49.025475297Z level=info msg="starting cluster node" service=cluster peers_count=0 peers="" advertise_addr=127.0.0.1:12345
Jan 20 01:44:49 debian-instance alloy[6433]: ts=2025-01-20T01:44:49.025704678Z level=info msg="peers changed" service=cluster peers_count=1 peers=debian-instance
Jan 20 01:44:49 debian-instance alloy[6433]: ts=2025-01-20T01:44:49.025858614Z level=info msg="now listening for http traffic" service=http addr=0.0.0.0:12345
```
</details>


## Process Information

<details>
<summary><b>INFLUXD Processes</b></summary>

```
COMMAND  PID     USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
influxd 6178 influxdb  cwd       DIR               0,57      4096 227654 /
influxd 6178 influxdb  rtd       DIR               0,57      4096 227654 /
influxd 6178 influxdb  txt       REG               0,57 121321064 206288 /usr/bin/influxd
influxd 6178 influxdb  mem       REG               0,57   4194304 658613 /var/lib/influxdb/engine/data/7ea330232a4a5a25/_series/07/0000
influxd 6178 influxdb  mem       REG               0,57   4194304 658612 /var/lib/influxdb/engine/data/7ea330232a4a5a25/_series/06/0000
influxd 6178 influxdb  mem       REG               0,57   4194304 658611 /var/lib/influxdb/engine/data/7ea330232a4a5a25/_series/05/0000
influxd 6178 influxdb  mem       REG               0,57   4194304 658610 /var/lib/influxdb/engine/data/7ea330232a4a5a25/_series/04/0000
influxd 6178 influxdb  mem       REG               0,57   4194304 658609 /var/lib/influxdb/engine/data/7ea330232a4a5a25/_series/03/0000
influxd 6178 influxdb  mem       REG               0,57   4194304 658602 /var/lib/influxdb/engine/data/7ea330232a4a5a25/_series/02/0000
influxd 6178 influxdb  mem       REG               0,57   4194304 658601 /var/lib/influxdb/engine/data/7ea330232a4a5a25/_series/01/0000
influxd 6178 influxdb  mem       REG               0,57   4194304 658594 /var/lib/influxdb/engine/data/7ea330232a4a5a25/_series/00/0000
influxd 6178 influxdb  mem-W     REG               0,57    131072 658524 /var/lib/influxdb/influxd.bolt
influxd 6178 influxdb    0r      CHR                1,3       0t0     56 /dev/null
influxd 6178 influxdb    1u     unix 0xffff8b7c04484c80       0t0  89080 type=STREAM (CONNECTED)
influxd 6178 influxdb    2u     unix 0xffff8b7c04484c80       0t0  89080 type=STREAM (CONNECTED)
influxd 6178 influxdb    3uW     REG               0,57    131072 658524 /var/lib/influxdb/influxd.bolt
influxd 6178 influxdb    4u  a_inode               0,14         0  13442 [eventpoll:5,8,9]
influxd 6178 influxdb    5r     FIFO               0,13       0t0  89735 pipe
influxd 6178 influxdb    6w     FIFO               0,13       0t0  89735 pipe
influxd 6178 influxdb    7u      REG               0,57    122880 658536 /var/lib/influxdb/influxd.sqlite
influxd 6178 influxdb    8u     IPv6              92165       0t0    TCP *:8086 (LISTEN)
influxd 6178 influxdb    9u     IPv6              94464       0t0    TCP localhost:8086->localhost:45934 (ESTABLISHED)
influxd 6178 influxdb   10w      REG               0,57   4194304 658594 /var/lib/influxdb/engine/data/7ea330232a4a5a25/_series/00/0000
influxd 6178 influxdb   11w      REG               0,57   4194304 658601 /var/lib/influxdb/engine/data/7ea330232a4a5a25/_series/01/0000
influxd 6178 influxdb   12w      REG               0,57   4194304 658602 /var/lib/influxdb/engine/data/7ea330232a4a5a25/_series/02/0000
influxd 6178 influxdb   13w      REG               0,57   4194304 658609 /var/lib/influxdb/engine/data/7ea330232a4a5a25/_series/03/0000
influxd 6178 influxdb   14w      REG               0,57   4194304 658610 /var/lib/influxdb/engine/data/7ea330232a4a5a25/_series/04/0000
influxd 6178 influxdb   15w      REG               0,57   4194304 658611 /var/lib/influxdb/engine/data/7ea330232a4a5a25/_series/05/0000
influxd 6178 influxdb   16w      REG               0,57   4194304 658612 /var/lib/influxdb/engine/data/7ea330232a4a5a25/_series/06/0000
influxd 6178 influxdb   17w      REG               0,57   4194304 658613 /var/lib/influxdb/engine/data/7ea330232a4a5a25/_series/07/0000
influxd 6178 influxdb   18w      REG               0,57       117 658615 /var/lib/influxdb/engine/data/7ea330232a4a5a25/autogen/1/index/1/L0-00000001.tsl
influxd 6178 influxdb   19w      REG               0,57        45 658614 /var/lib/influxdb/engine/data/7ea330232a4a5a25/autogen/1/index/3/L0-00000001.tsl
influxd 6178 influxdb   20w      REG               0,57        45 658617 /var/lib/influxdb/engine/data/7ea330232a4a5a25/autogen/1/index/2/L0-00000001.tsl
influxd 6178 influxdb   21w      REG               0,57        99 658616 /var/lib/influxdb/engine/data/7ea330232a4a5a25/autogen/1/index/0/L0-00000001.tsl
influxd 6178 influxdb   22w      REG               0,57        90 658622 /var/lib/influxdb/engine/data/7ea330232a4a5a25/autogen/1/index/4/L0-00000001.tsl
influxd 6178 influxdb   23u      REG               0,57     76808 658631 /var/lib/influxdb/engine/wal/7ea330232a4a5a25/autogen/1/_00001.wal
influxd 6178 influxdb   24w      REG               0,57        54 658628 /var/lib/influxdb/engine/data/7ea330232a4a5a25/autogen/1/index/7/L0-00000001.tsl
influxd 6178 influxdb   25w      REG               0,57        72 658624 /var/lib/influxdb/engine/data/7ea330232a4a5a25/autogen/1/index/6/L0-00000001.tsl
influxd 6178 influxdb   26w      REG               0,57       117 658625 /var/lib/influxdb/engine/data/7ea330232a4a5a25/autogen/1/index/5/L0-00000001.tsl
```
</details>

<details>
<summary><b>TELEGRAF Processes</b></summary>

```
COMMAND   PID     USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
telegraf 6264 telegraf  cwd       DIR               0,57      4096 227654 /
telegraf 6264 telegraf  rtd       DIR               0,57      4096 227654 /
telegraf 6264 telegraf  txt       REG               0,57 277479576 205967 /usr/bin/telegraf
telegraf 6264 telegraf    0r      CHR                1,3       0t0     56 /dev/null
telegraf 6264 telegraf    1u     unix 0xffff8b7c16a6cc80       0t0  91893 type=STREAM (CONNECTED)
telegraf 6264 telegraf    2u     unix 0xffff8b7c16a6cc80       0t0  91893 type=STREAM (CONNECTED)
telegraf 6264 telegraf    3u     unix 0xffff8b7c279e9540       0t0  91068 type=DGRAM (CONNECTED)
telegraf 6264 telegraf    4u  a_inode               0,14         0  13442 [eventpoll:3,5,15]
telegraf 6264 telegraf    5u  a_inode               0,14         0  13442 [eventfd:32]
telegraf 6264 telegraf    6u  a_inode               0,14         0  13442 [pidfd:1]
telegraf 6264 telegraf    7u  a_inode               0,14         0  13442 [pidfd:28]
telegraf 6264 telegraf    8u  a_inode               0,14         0  13442 [pidfd]
telegraf 6264 telegraf    9u  a_inode               0,14         0  13442 [pidfd:6178]
telegraf 6264 telegraf   10u  a_inode               0,14         0  13442 [pidfd]
telegraf 6264 telegraf   11u  a_inode               0,14         0  13442 [pidfd]
telegraf 6264 telegraf   12u  a_inode               0,14         0  13442 [pidfd]
telegraf 6264 telegraf   13u  a_inode               0,14         0  13442 [pidfd]
telegraf 6264 telegraf   14u  a_inode               0,14         0  13442 [pidfd:6264]
telegraf 6264 telegraf   15u     IPv4              93390       0t0    TCP localhost:45934->localhost:8086 (ESTABLISHED)
```
</details>

<details>
<summary><b>LOKI Processes</b></summary>

```
COMMAND  PID USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
loki    6346 loki  cwd       DIR               0,57      4096 227654 /
loki    6346 loki  rtd       DIR               0,57      4096 227654 /
loki    6346 loki  txt       REG               0,57 102408344 206246 /usr/bin/loki
loki    6346 loki    0r      CHR                1,3       0t0     56 /dev/null
loki    6346 loki    1u     unix 0xffff8b7c279eea40       0t0  93406 type=STREAM (CONNECTED)
loki    6346 loki    2u     unix 0xffff8b7c279eea40       0t0  93406 type=STREAM (CONNECTED)
loki    6346 loki    3u     unix 0xffff8b7c279ebfc0       0t0  93410 @00017 type=DGRAM (UNCONNECTED)
loki    6346 loki    4u  a_inode               0,14         0  13442 [eventpoll:3,5,6,7,8,9,10,13,14,15,16,17,18,19,20,21,22,25,26,27,28]
loki    6346 loki    5u  a_inode               0,14         0  13442 [eventfd:31]
loki    6346 loki    6u     IPv4              93553       0t0    UDP localhost:54729->localhost:6831 
loki    6346 loki    7u     unix 0xffff8b7c279eaec0       0t0  93412 type=DGRAM (CONNECTED)
loki    6346 loki    8u     IPv6              93571       0t0    TCP *:3100 (LISTEN)
loki    6346 loki    9u     IPv6              93572       0t0    TCP *:9095 (LISTEN)
loki    6346 loki   10u     IPv4              94531       0t0    TCP localhost:37088->localhost:9095 (ESTABLISHED)
loki    6346 loki   11w      REG               8,17         0 658632 /tmp/loki/tsdb-shipper-active/wal/filesystem_2024-05-30/1737337488/00000000
loki    6346 loki   12w      REG               8,17    162808 658633 /tmp/loki/wal/00000001
loki    6346 loki   13u     IPv6              93608       0t0    TCP localhost:9095->localhost:37088 (ESTABLISHED)
loki    6346 loki   14u     IPv4              93839       0t0    TCP localhost:37090->localhost:9095 (ESTABLISHED)
loki    6346 loki   15u     IPv6              94714       0t0    TCP localhost:9095->localhost:37090 (ESTABLISHED)
loki    6346 loki   16u     IPv6              95691       0t0    TCP localhost:3100->localhost:45462 (ESTABLISHED)
loki    6346 loki   17u     IPv4              94005       0t0    TCP localhost:35804->localhost:9095 (ESTABLISHED)
loki    6346 loki   18u     IPv6              94905       0t0    TCP localhost:9095->localhost:35804 (ESTABLISHED)
loki    6346 loki   19u     IPv4              95052       0t0    TCP localhost:35814->localhost:9095 (ESTABLISHED)
loki    6346 loki   20u     IPv6              95918       0t0    TCP localhost:9095->localhost:35814 (ESTABLISHED)
loki    6346 loki   21u     IPv4              99399       0t0    TCP localhost:35818->localhost:9095 (ESTABLISHED)
loki    6346 loki   22u     IPv6              97499       0t0    TCP localhost:9095->localhost:35818 (ESTABLISHED)
loki    6346 loki   23u  a_inode               0,14         0  13442 [pidfd:6346]
loki    6346 loki   25u     IPv4             125821       0t0    TCP debian-instance:60604->debian-instance:9095 (ESTABLISHED)
loki    6346 loki   26u     IPv6             125822       0t0    TCP debian-instance:9095->debian-instance:60604 (ESTABLISHED)
loki    6346 loki   27u     IPv4             128211       0t0    TCP localhost:43438->localhost:9095 (ESTABLISHED)
loki    6346 loki   28u     IPv6             128212       0t0    TCP localhost:9095->localhost:43438 (ESTABLISHED)
```
</details>

<details>
<summary><b>ALLOY Processes</b></summary>

```
COMMAND  PID  USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
alloy   6433 alloy  cwd       DIR               0,57      4096 678751 /var/lib/alloy
alloy   6433 alloy  rtd       DIR               0,57      4096 227654 /
alloy   6433 alloy  txt       REG               0,57 303806752 205996 /usr/bin/alloy
alloy   6433 alloy  mem       REG               0,57   8388608 205936 /var/log/journal/a14692cc648f4924a797ab98a26a3656/system.journal
alloy   6433 alloy  mem       REG               0,57    157768 543271 /usr/lib/x86_64-linux-gnu/libgpg-error.so.0.33.1
alloy   6433 alloy  mem       REG               0,57    149952 543277 /usr/lib/x86_64-linux-gnu/liblz4.so.1.9.4
alloy   6433 alloy  mem       REG               0,57    763816 543343 /usr/lib/x86_64-linux-gnu/libzstd.so.1.5.4
alloy   6433 alloy  mem       REG               0,57    190456 543279 /usr/lib/x86_64-linux-gnu/liblzma.so.5.4.1
alloy   6433 alloy  mem       REG               0,57   1332480 543265 /usr/lib/x86_64-linux-gnu/libgcrypt.so.20.4.1
alloy   6433 alloy  mem       REG               0,57    844736 543323 /usr/lib/x86_64-linux-gnu/libsystemd.so.0.35.0
alloy   6433 alloy  mem       REG               0,57     47288 543246 /usr/lib/x86_64-linux-gnu/libcap.so.2.66
alloy   6433 alloy  mem       REG               0,57   1922136 543241 /usr/lib/x86_64-linux-gnu/libc.so.6
alloy   6433 alloy  mem       REG               0,57     14480 543254 /usr/lib/x86_64-linux-gnu/libdl.so.2
alloy   6433 alloy  mem       REG               0,57     14480 543308 /usr/lib/x86_64-linux-gnu/libpthread.so.0
alloy   6433 alloy  mem       REG               0,57    210904 543223 /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2
alloy   6433 alloy    0r      CHR                1,3       0t0     56 /dev/null
alloy   6433 alloy    1u     unix 0xffff8b7c78988440       0t0  93784 type=STREAM (CONNECTED)
alloy   6433 alloy    2u     unix 0xffff8b7c78988440       0t0  93784 type=STREAM (CONNECTED)
alloy   6433 alloy    3u     IPv6              94705       0t0    TCP *:12345 (LISTEN)
alloy   6433 alloy    4u  a_inode               0,14         0  13442 [eventpoll:3,5,9]
alloy   6433 alloy    5r     FIFO               0,13       0t0  94696 pipe
alloy   6433 alloy    6w     FIFO               0,13       0t0  94696 pipe
alloy   6433 alloy    7r  a_inode               0,14         0  13442 inotify
alloy   6433 alloy    8r      REG               0,57   8388608 205936 /var/log/journal/a14692cc648f4924a797ab98a26a3656/system.journal
alloy   6433 alloy    9u     IPv4              94004       0t0    TCP localhost:45462->localhost:3100 (ESTABLISHED)
```
</details>

