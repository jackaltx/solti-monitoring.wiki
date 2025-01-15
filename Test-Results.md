# Test Results: 2025-01-15T15:50:25Z

## Environment
- **OS:** Debian 12.8
- **Kernel:** 6.8.0-1017-azure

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
Jan 15 15:47:19 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 15 15:47:22 debian-instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 15 15:47:22 debian-instance influxd-systemd-start.sh[2259]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 15 15:47:22 debian-instance influxd-systemd-start.sh[2258]: ts=2025-01-15T15:47:22.245348Z lvl=info msg="Welcome to InfluxDB" log_id=0u6fD01G000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Jan 15 15:47:22 debian-instance influxd-systemd-start.sh[2258]: ts=2025-01-15T15:47:22.251850Z lvl=info msg="Resources opened" log_id=0u6fD01G000 service=bolt path=/var/lib/influxdb/influxd.bolt
Jan 15 15:47:22 debian-instance influxd-systemd-start.sh[2258]: ts=2025-01-15T15:47:22.252187Z lvl=info msg="Resources opened" log_id=0u6fD01G000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Jan 15 15:47:22 debian-instance influxd-systemd-start.sh[2258]: ts=2025-01-15T15:47:22.252841Z lvl=info msg="Bringing up metadata migrations" log_id=0u6fD01G000 service="KV migrations" migration_count=20
Jan 15 15:47:22 debian-instance influxd-systemd-start.sh[2275]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 15 15:47:22 debian-instance influxd-systemd-start.sh[2258]: ts=2025-01-15T15:47:22.312393Z lvl=info msg="Bringing up metadata migrations" log_id=0u6fD01G000 service="SQL migrations" migration_count=8
Jan 15 15:47:22 debian-instance influxd-systemd-start.sh[2258]: ts=2025-01-15T15:47:22.343405Z lvl=info msg="Using data dir" log_id=0u6fD01G000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Jan 15 15:47:22 debian-instance influxd-systemd-start.sh[2258]: ts=2025-01-15T15:47:22.343649Z lvl=info msg="Compaction settings" log_id=0u6fD01G000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Jan 15 15:47:22 debian-instance influxd-systemd-start.sh[2258]: ts=2025-01-15T15:47:22.343667Z lvl=info msg="Open store (start)" log_id=0u6fD01G000 service=storage-engine service=store op_name=tsdb_open op_event=start
Jan 15 15:47:22 debian-instance influxd-systemd-start.sh[2258]: ts=2025-01-15T15:47:22.343748Z lvl=info msg="Open store (end)" log_id=0u6fD01G000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.083ms
Jan 15 15:47:22 debian-instance influxd-systemd-start.sh[2258]: ts=2025-01-15T15:47:22.343779Z lvl=info msg="Starting retention policy enforcement service" log_id=0u6fD01G000 service=retention check_interval=30m
Jan 15 15:47:22 debian-instance influxd-systemd-start.sh[2258]: ts=2025-01-15T15:47:22.343789Z lvl=info msg="Starting precreation service" log_id=0u6fD01G000 service=shard-precreation check_interval=10m advance_period=30m
Jan 15 15:47:22 debian-instance influxd-systemd-start.sh[2258]: ts=2025-01-15T15:47:22.344785Z lvl=info msg="Starting query controller" log_id=0u6fD01G000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Jan 15 15:47:22 debian-instance influxd-systemd-start.sh[2258]: ts=2025-01-15T15:47:22.346665Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0u6fD01G000 max_select_point=0 max_select_series=0 max_select_buckets=0
Jan 15 15:47:22 debian-instance influxd-systemd-start.sh[2258]: ts=2025-01-15T15:47:22.353953Z lvl=info msg=Listening log_id=0u6fD01G000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Jan 15 15:47:22 debian-instance influxd-systemd-start.sh[2284]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 15 15:47:22 debian-instance influxd-systemd-start.sh[2257]: InfluxDB started
Jan 15 15:47:22 debian-instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 15 15:47:45 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 15 15:47:45 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 15 15:48:11 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 15 15:48:11 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 15 15:48:11 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 15 15:48:11 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 15 15:49:06 debian-instance systemd[1]: Stopping influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 15 15:49:06 debian-instance systemd[1]: influxdb.service: Deactivated successfully.
Jan 15 15:49:06 debian-instance systemd[1]: Stopped influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 15 15:49:06 debian-instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 15 15:49:06 debian-instance influxd-systemd-start.sh[6100]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 15 15:49:06 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:49:06.560711Z lvl=info msg="Welcome to InfluxDB" log_id=0u6fJNW0000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Jan 15 15:49:06 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:49:06.564356Z lvl=info msg="Resources opened" log_id=0u6fJNW0000 service=bolt path=/var/lib/influxdb/influxd.bolt
Jan 15 15:49:06 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:49:06.564473Z lvl=info msg="Resources opened" log_id=0u6fJNW0000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Jan 15 15:49:06 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:49:06.567797Z lvl=info msg="Checking InfluxDB metadata for prior version." log_id=0u6fJNW0000 bolt_path=/var/lib/influxdb/influxd.bolt
Jan 15 15:49:06 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:49:06.568057Z lvl=info msg="Using data dir" log_id=0u6fJNW0000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Jan 15 15:49:06 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:49:06.568142Z lvl=info msg="Compaction settings" log_id=0u6fJNW0000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Jan 15 15:49:06 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:49:06.568212Z lvl=info msg="Open store (start)" log_id=0u6fJNW0000 service=storage-engine service=store op_name=tsdb_open op_event=start
Jan 15 15:49:06 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:49:06.568344Z lvl=info msg="Open store (end)" log_id=0u6fJNW0000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.133ms
Jan 15 15:49:06 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:49:06.568449Z lvl=info msg="Starting retention policy enforcement service" log_id=0u6fJNW0000 service=retention check_interval=30m
Jan 15 15:49:06 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:49:06.568557Z lvl=info msg="Starting precreation service" log_id=0u6fJNW0000 service=shard-precreation check_interval=10m advance_period=30m
Jan 15 15:49:06 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:49:06.569270Z lvl=info msg="Starting query controller" log_id=0u6fJNW0000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Jan 15 15:49:06 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:49:06.573004Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0u6fJNW0000 max_select_point=0 max_select_series=0 max_select_buckets=0
Jan 15 15:49:06 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:49:06.580169Z lvl=info msg=Listening log_id=0u6fJNW0000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Jan 15 15:49:06 debian-instance influxd-systemd-start.sh[6114]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 15 15:49:06 debian-instance influxd-systemd-start.sh[6124]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 15 15:49:06 debian-instance influxd-systemd-start.sh[6098]: InfluxDB started
Jan 15 15:49:06 debian-instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 15 15:49:07 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 15 15:49:17 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:49:17.335175Z lvl=info msg="index opened with 8 partitions" log_id=0u6fJNW0000 service=storage-engine index=tsi
Jan 15 15:49:17 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:49:17.337263Z lvl=info msg="loading changes (start)" log_id=0u6fJNW0000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/f156281b1c64a55d/autogen/1/fields.idxl op_event=start
Jan 15 15:49:17 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:49:17.337308Z lvl=info msg="loading changes (end)" log_id=0u6fJNW0000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/f156281b1c64a55d/autogen/1/fields.idxl op_event=end op_elapsed=0.072ms
Jan 15 15:49:17 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:49:17.337511Z lvl=info msg="Reindexing TSM data" log_id=0u6fJNW0000 service=storage-engine engine=tsm1 db_shard_id=1
Jan 15 15:49:17 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:49:17.337526Z lvl=info msg="Reindexing WAL data" log_id=0u6fJNW0000 service=storage-engine engine=tsm1 db_shard_id=1
Jan 15 15:49:17 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:49:17.350061Z lvl=info msg="saving field index changes (start)" log_id=0u6fJNW0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 15 15:49:17 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:49:17.351190Z lvl=info msg="saving field index changes (end)" log_id=0u6fJNW0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=1.141ms
Jan 15 15:49:27 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:49:27.320947Z lvl=info msg="saving field index changes (start)" log_id=0u6fJNW0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 15 15:49:27 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:49:27.322151Z lvl=info msg="saving field index changes (end)" log_id=0u6fJNW0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=1.210ms
Jan 15 15:49:28 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 15 15:49:28 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 15 15:49:37 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:49:37.315441Z lvl=info msg="saving field index changes (start)" log_id=0u6fJNW0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 15 15:49:37 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:49:37.316968Z lvl=info msg="saving field index changes (end)" log_id=0u6fJNW0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=1.545ms
Jan 15 15:49:57 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:49:57.317251Z lvl=info msg="saving field index changes (start)" log_id=0u6fJNW0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 15 15:49:57 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:49:57.319243Z lvl=info msg="saving field index changes (end)" log_id=0u6fJNW0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=1.997ms
```
</details>

<details>
<summary><b>TELEGRAF Logs</b></summary>

```
Jan 15 15:47:45 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 15 15:47:45 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 15 15:48:11 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 15 15:48:11 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 15 15:48:11 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 15 15:48:11 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 15 15:49:07 debian-instance systemd[1]: Starting telegraf.service - Telegraf...
Jan 15 15:49:07 debian-instance telegraf[6183]: 2025-01-15T15:49:07Z I! Loading config: /etc/telegraf/telegraf.conf
Jan 15 15:49:07 debian-instance telegraf[6183]: 2025-01-15T15:49:07Z I! Loading config: /etc/telegraf/telegraf.d/inputs.conf
Jan 15 15:49:07 debian-instance telegraf[6183]: 2025-01-15T15:49:07Z I! Loading config: /etc/telegraf/telegraf.d/output-localhost.conf
Jan 15 15:49:07 debian-instance telegraf[6183]: 2025-01-15T15:49:07Z I! Starting Telegraf 1.33.1 brought to you by InfluxData the makers of InfluxDB
Jan 15 15:49:07 debian-instance telegraf[6183]: 2025-01-15T15:49:07Z I! Available plugins: 236 inputs, 9 aggregators, 33 processors, 26 parsers, 63 outputs, 6 secret-stores
Jan 15 15:49:07 debian-instance telegraf[6183]: 2025-01-15T15:49:07Z I! Loaded inputs: cpu (2x) disk (2x) diskio (2x) interrupts kernel (2x) linux_sysctl_fs mem (2x) net netstat nstat processes (2x) swap (2x) system (2x)
Jan 15 15:49:07 debian-instance telegraf[6183]: 2025-01-15T15:49:07Z I! Loaded aggregators:
Jan 15 15:49:07 debian-instance telegraf[6183]: 2025-01-15T15:49:07Z I! Loaded processors:
Jan 15 15:49:07 debian-instance telegraf[6183]: 2025-01-15T15:49:07Z I! Loaded secretstores:
Jan 15 15:49:07 debian-instance telegraf[6183]: 2025-01-15T15:49:07Z I! Loaded outputs: influxdb_v2
Jan 15 15:49:07 debian-instance telegraf[6183]: 2025-01-15T15:49:07Z I! Tags enabled: host=debian-instance
Jan 15 15:49:07 debian-instance telegraf[6183]: 2025-01-15T15:49:07Z I! [agent] Config: Interval:10s, Quiet:false, Hostname:"debian-instance", Flush Interval:10s
Jan 15 15:49:07 debian-instance telegraf[6183]: 2025-01-15T15:49:07Z W! [agent] The default value of 'skip_processors_after_aggregators' will change to 'true' with Telegraf v1.40.0! If you need the current default behavior, please explicitly set the option to 'false'!
Jan 15 15:49:07 debian-instance telegraf[6183]: 2025-01-15T15:49:07Z W! DeprecationWarning: Value "false" for option "ignore_protocol_stats" of plugin "inputs.net" deprecated since version 1.27.3 and will be removed in 1.36.0: use the 'inputs.nstat' plugin instead for protocol stats
Jan 15 15:49:07 debian-instance systemd[1]: Started telegraf.service - Telegraf.
Jan 15 15:49:07 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 15 15:49:10 debian-instance telegraf[6183]: 2025-01-15T15:49:10Z W! [inputs.diskio] Unable to gather disk name for "sda14": error reading /dev/.udev/db/block:sda14: stat /dev/.udev/db/block:sda14: no such file or directory
Jan 15 15:49:10 debian-instance telegraf[6183]: 2025-01-15T15:49:10Z W! [inputs.diskio] Unable to gather disk name for "sda15": error reading /dev/.udev/db/block:sda15: stat /dev/.udev/db/block:sda15: no such file or directory
Jan 15 15:49:10 debian-instance telegraf[6183]: 2025-01-15T15:49:10Z W! [inputs.diskio] Unable to gather disk name for "sda16": error reading /dev/.udev/db/block:sda16: stat /dev/.udev/db/block:sda16: no such file or directory
Jan 15 15:49:10 debian-instance telegraf[6183]: 2025-01-15T15:49:10Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Jan 15 15:49:10 debian-instance telegraf[6183]: 2025-01-15T15:49:10Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Jan 15 15:49:10 debian-instance telegraf[6183]: 2025-01-15T15:49:10Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Jan 15 15:49:10 debian-instance telegraf[6183]: 2025-01-15T15:49:10Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Jan 15 15:49:10 debian-instance telegraf[6183]: 2025-01-15T15:49:10Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Jan 15 15:49:10 debian-instance telegraf[6183]: 2025-01-15T15:49:10Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Jan 15 15:49:10 debian-instance telegraf[6183]: 2025-01-15T15:49:10Z W! [inputs.diskio] Unable to gather disk name for "sda14": error reading /dev/.udev/db/block:sda14: stat /dev/.udev/db/block:sda14: no such file or directory
Jan 15 15:49:10 debian-instance telegraf[6183]: 2025-01-15T15:49:10Z W! [inputs.diskio] Unable to gather disk name for "sda15": error reading /dev/.udev/db/block:sda15: stat /dev/.udev/db/block:sda15: no such file or directory
Jan 15 15:49:10 debian-instance telegraf[6183]: 2025-01-15T15:49:10Z W! [inputs.diskio] Unable to gather disk name for "sda16": error reading /dev/.udev/db/block:sda16: stat /dev/.udev/db/block:sda16: no such file or directory
Jan 15 15:49:10 debian-instance telegraf[6183]: 2025-01-15T15:49:10Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Jan 15 15:49:10 debian-instance telegraf[6183]: 2025-01-15T15:49:10Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Jan 15 15:49:10 debian-instance telegraf[6183]: 2025-01-15T15:49:10Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Jan 15 15:49:10 debian-instance telegraf[6183]: 2025-01-15T15:49:10Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Jan 15 15:49:28 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 15 15:49:28 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
```
</details>

<details>
<summary><b>LOKI Logs</b></summary>

```
Jan 15 15:48:11 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:48:11 debian-instance loki[5172]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:48:11 debian-instance loki[5172]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:48:11 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:48:11 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:48:13 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 1.
Jan 15 15:48:13 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:48:13 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:48:13 debian-instance loki[5196]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:48:13 debian-instance loki[5196]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:48:13 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:48:13 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:48:15 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 2.
Jan 15 15:48:15 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:48:15 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:48:15 debian-instance loki[5203]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:48:15 debian-instance loki[5203]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:48:15 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:48:15 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:48:18 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 3.
Jan 15 15:48:18 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:48:18 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:48:18 debian-instance loki[5210]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:48:18 debian-instance loki[5210]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:48:18 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:48:18 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:48:20 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 4.
Jan 15 15:48:20 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:48:20 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:48:20 debian-instance loki[5218]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:48:20 debian-instance loki[5218]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:48:20 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:48:20 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:48:22 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 5.
Jan 15 15:48:22 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:48:22 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:48:22 debian-instance loki[5226]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:48:22 debian-instance loki[5226]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:48:22 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:48:22 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:48:24 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 6.
Jan 15 15:48:24 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:48:24 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:48:24 debian-instance loki[5234]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:48:24 debian-instance loki[5234]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:48:24 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:48:24 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:48:27 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 7.
Jan 15 15:48:27 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:48:27 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:48:27 debian-instance loki[5241]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:48:27 debian-instance loki[5241]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:48:27 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:48:27 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:48:29 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 8.
Jan 15 15:48:29 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:48:29 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:48:29 debian-instance loki[5248]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:48:29 debian-instance loki[5248]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:48:29 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:48:29 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:48:31 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 9.
Jan 15 15:48:31 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:48:31 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:48:31 debian-instance loki[5255]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:48:31 debian-instance loki[5255]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:48:31 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:48:31 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:48:33 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 10.
Jan 15 15:48:33 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:48:33 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:48:33 debian-instance loki[5262]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:48:33 debian-instance loki[5262]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:48:33 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:48:33 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:48:36 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 11.
Jan 15 15:48:36 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:48:36 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:48:36 debian-instance loki[5269]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:48:36 debian-instance loki[5269]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:48:36 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:48:36 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:48:38 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 12.
Jan 15 15:48:38 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:48:38 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:48:38 debian-instance loki[5276]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:48:38 debian-instance loki[5276]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:48:38 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:48:38 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:48:40 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 13.
Jan 15 15:48:40 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:48:40 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:48:40 debian-instance loki[5284]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:48:40 debian-instance loki[5284]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:48:40 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:48:40 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:48:42 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 14.
Jan 15 15:48:42 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:48:42 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:48:42 debian-instance loki[5291]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:48:42 debian-instance loki[5291]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:48:42 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:48:42 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:48:45 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 15.
Jan 15 15:48:45 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:48:45 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:48:45 debian-instance loki[5298]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:48:45 debian-instance loki[5298]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:48:45 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:48:45 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:48:47 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 16.
Jan 15 15:48:47 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:48:47 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.333066157Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.333101534Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.334391239Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.342402299Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.643µs distinct_users_len=0 distinct_users=
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.34247156Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.342509258Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.34289364Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.342936141Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.342955648Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.347954175Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.348813955Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.351968937Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.352088323Z caller=module_service.go:82 msg=starting module=server
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.352115845Z caller=module_service.go:82 msg=starting module=memberlist-kv
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.352140011Z caller=module_service.go:82 msg=starting module=ring
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.35231872Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.352487049Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.35250312Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.352525462Z caller=module_service.go:82 msg=starting module=store
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.352547113Z caller=module_service.go:82 msg=starting module=ingester-querier
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.352565758Z caller=module_service.go:82 msg=starting module=analytics
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.352605123Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.352704291Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=scheduler
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.35271408Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.352872219Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.352879533Z caller=module_service.go:82 msg=starting module=ruler
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.352894722Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.3529042Z caller=ruler.go:533 msg="ruler up and running"
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.352935139Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.352983991Z caller=module_service.go:82 msg=starting module=compactor
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.35298848Z caller=module_service.go:82 msg=starting module=distributor
Jan 15 15:48:47 debian-instance loki[5434]: level=error ts=2025-01-15T15:48:47.353026502Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.353034517Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.353089061Z caller=module_service.go:82 msg=starting module=ingester
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.353091946Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=debian-instance ring=distributor
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.353113427Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.353146269Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.353249154Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=compactor
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.353257189Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.353357379Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.353364934Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.353404519Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.353417413Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=311.05µs errors=false
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.353471306Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.354307391Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=1.200737ms errors=false
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.354320946Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.354328601Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=1.221606ms
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.354388514Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.354419463Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.354453758Z caller=wal.go:156 msg=started component=wal
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.354482813Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=7.970212816s
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.354543648Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.472411193Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.472497948Z caller=module_service.go:82 msg=starting module=query-scheduler
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.472558793Z caller=module_service.go:82 msg=starting module=query-frontend
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.472618506Z caller=module_service.go:82 msg=starting module=querier
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.546516961Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Jan 15 15:48:47 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:47.546600269Z caller=loki.go:542 msg="Loki started" startup_time=229.399196ms
Jan 15 15:48:50 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:50.473052289Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Jan 15 15:48:50 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:50.473045162Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Jan 15 15:48:52 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:52.547142016Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Jan 15 15:48:52 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:52.547238607Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Jan 15 15:48:57 debian-instance loki[5434]: level=info ts=2025-01-15T15:48:57.473052694Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Jan 15 15:49:08 debian-instance systemd[1]: Stopping loki.service - Loki service...
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.039799596Z caller=signals.go:62 msg="=== received SIGINT/SIGTERM ===\n*** exiting"
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.039981711Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=compactor
Jan 15 15:49:08 debian-instance loki[5434]: level=error ts=2025-01-15T15:49:08.040272253Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 15 15:49:08 debian-instance loki[5434]: level=error ts=2025-01-15T15:49:08.040298853Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 15 15:49:08 debian-instance loki[5434]: level=error ts=2025-01-15T15:49:08.040310646Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 15 15:49:08 debian-instance loki[5434]: level=error ts=2025-01-15T15:49:08.040321476Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.040407988Z caller=compactor.go:475 msg="compactor exiting"
Jan 15 15:49:08 debian-instance loki[5434]: level=error ts=2025-01-15T15:49:08.040507235Z caller=compactor.go:534 msg="failed to run compaction" err="context canceled"
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.040517073Z caller=compactor.go:592 msg="compactor started"
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.040538433Z caller=manager.go:267 msg="stopping user managers"
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.040546057Z caller=manager.go:281 msg="all user managers stopped"
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.04055238Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.04056837Z caller=module_service.go:120 msg="module stopped" module=ruler
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.040596152Z caller=basic_lifecycler.go:240 component=distributor msg="ring lifecycler is shutting down" ring=distributor
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.040683229Z caller=wal.go:144 msg=stopped component=wal
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.04069999Z caller=lifecycler.go:594 component=ingester msg="lifecycler loop() exited gracefully" ring=ingester
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.040713876Z caller=lifecycler.go:977 component=ingester msg="changing instance state from" old_state=ACTIVE new_state=LEAVING ring=ingester
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.040741905Z caller=basic_lifecycler.go:405 component=distributor msg="unregistering instance from ring" ring=distributor
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.0407761Z caller=basic_lifecycler.go:280 component=distributor msg="instance removed from the ring" ring=distributor
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.040776053Z caller=lifecycler.go:1056 component=ingester msg="transfers are disabled"
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.040783677Z caller=lifecycler.go:1073 component=ingester msg="lifecycler entering final sleep before shutdown" final_sleep=0s
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.040823562Z caller=lifecycler.go:646 component=ingester msg="instance removed from the KV store" ring=ingester
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.040948163Z caller=module_service.go:120 msg="module stopped" module=distributor
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.04101044Z caller=module_service.go:120 msg="module stopped" module=ingester
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.041384191Z caller=module_service.go:120 msg="module stopped" module=querier
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.041448375Z caller=module_service.go:120 msg="module stopped" module=ingester-querier
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.041680217Z caller=table_manager.go:77 index-store=tsdb-2024-05-30 msg="stopping table manager"
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.041693853Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.041706156Z caller=module_service.go:120 msg="module stopped" module=store
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.041776508Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=compactor
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.041930217Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=compactor
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.042003585Z caller=module_service.go:120 msg="module stopped" module=compactor
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.540781294Z caller=module_service.go:120 msg="module stopped" module=query-frontend
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.540846547Z caller=module_service.go:120 msg="module stopped" module=query-scheduler
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.540862958Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=scheduler
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.540896494Z caller=module_service.go:120 msg="module stopped" module=query-frontend-tripperware
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.540960441Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=scheduler
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.5409868Z caller=module_service.go:120 msg="module stopped" module=cache-generation-loader
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.540993153Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=scheduler
Jan 15 15:49:08 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:08.541005666Z caller=module_service.go:120 msg="module stopped" module=query-scheduler-ring
Jan 15 15:49:27 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:27.356899003Z caller=module_service.go:120 msg="module stopped" module=analytics
Jan 15 15:49:27 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:27.364020509Z caller=module_service.go:120 msg="module stopped" module=ring
Jan 15 15:49:27 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:27.364055815Z caller=module_service.go:120 msg="module stopped" module=memberlist-kv
Jan 15 15:49:27 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:27.364465904Z caller=modules.go:1917 msg="server stopped"
Jan 15 15:49:27 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:27.364477796Z caller=module_service.go:120 msg="module stopped" module=server
Jan 15 15:49:27 debian-instance loki[5434]: level=info ts=2025-01-15T15:49:27.364488366Z caller=loki.go:542 msg="Loki stopped" running_time=40.047287985s
Jan 15 15:49:27 debian-instance systemd[1]: loki.service: Deactivated successfully.
Jan 15 15:49:27 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:49:27 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.424939093Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.424974279Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.428268637Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.431133894Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=2.635µs distinct_users_len=0 distinct_users=
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.431161729Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.431179169Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.431471738Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.431511923Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.431533123Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.435978166Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.436859249Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.439519558Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.439988408Z caller=module_service.go:82 msg=starting module=server
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.440137157Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.440138442Z caller=module_service.go:82 msg=starting module=memberlist-kv
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.440172927Z caller=module_service.go:82 msg=starting module=ring
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.440232105Z caller=module_service.go:82 msg=starting module=store
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.44025417Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.440284022Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.440359617Z caller=module_service.go:82 msg=starting module=analytics
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.440376215Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.440470152Z caller=module_service.go:82 msg=starting module=ingester-querier
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.44042133Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=scheduler
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.440498916Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.440634349Z caller=module_service.go:82 msg=starting module=compactor
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.440697909Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.440718588Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.440736161Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.440762721Z caller=module_service.go:82 msg=starting module=ingester
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.440784201Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.440788629Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.440830528Z caller=module_service.go:82 msg=starting module=ruler
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.440844995Z caller=ruler.go:533 msg="ruler up and running"
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.440836068Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.440916209Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=compactor
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.440928181Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.440951658Z caller=module_service.go:82 msg=starting module=distributor
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.440952737Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=170.16µs errors=false
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.440962786Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Jan 15 15:49:27 debian-instance loki[6263]: level=error ts=2025-01-15T15:49:27.440988437Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.441031555Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.44103987Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.441041347Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=debian-instance ring=distributor
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.44108044Z caller=ring.go:316 component=distributor msg="ring doesn't exist in KV store yet"
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.441093751Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.441159128Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=376.51µs errors=false
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.441172693Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.441180678Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=397.87µs
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.441238717Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.441331231Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.441396994Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.441398103Z caller=wal.go:156 msg=started component=wal
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.441470759Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=12.568398296s
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.554899832Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.603223604Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.603352456Z caller=module_service.go:82 msg=starting module=query-scheduler
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.603545668Z caller=module_service.go:82 msg=starting module=querier
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.603582601Z caller=module_service.go:82 msg=starting module=query-frontend
Jan 15 15:49:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:27.603669223Z caller=loki.go:542 msg="Loki started" startup_time=190.72128ms
Jan 15 15:49:30 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:30.603792243Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Jan 15 15:49:30 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:30.603779392Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Jan 15 15:49:32 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:32.555596435Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Jan 15 15:49:32 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:32.555659633Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Jan 15 15:49:37 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:37.60450562Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Jan 15 15:49:57 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:57.441743099Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Jan 15 15:49:57 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:57.441766954Z caller=recalculate_owned_streams.go:63 msg="detected ring changes, re-evaluating streams ownership"
Jan 15 15:49:57 debian-instance loki[6263]: level=info ts=2025-01-15T15:49:57.441778235Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Jan 15 15:50:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:50:27.431933377Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 15 15:50:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:50:27.441561098Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Jan 15 15:50:27 debian-instance loki[6263]: level=info ts=2025-01-15T15:50:27.441585524Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Jan 15 15:50:29 debian-instance loki[6263]: level=info ts=2025-01-15T15:50:29.487540112Z caller=roundtrip.go:359 org_id=fake traceID=6f71bc4fa42483cb msg="executing query" type=range query="{job=\"loki.source.journal.read\"}" start=2025-01-15T15:45:29.486618991Z end=2025-01-15T15:50:29.486618991Z start_delta=5m0.000918626s end_delta=918.827µs length=5m0s step=1000 query_hash=1494052604
Jan 15 15:50:29 debian-instance loki[6263]: level=info ts=2025-01-15T15:50:29.488395614Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=false table=index_20103 wait_for_lock=691ns
Jan 15 15:50:29 debian-instance loki[6263]: level=info ts=2025-01-15T15:50:29.488414319Z caller=table_manager.go:204 index-store=tsdb-2024-05-30 msg="downloading all files for table" table=index_20103
Jan 15 15:50:29 debian-instance loki[6263]: ts=2025-01-15T15:50:29.488726336Z caller=spanlogger.go:111 table-name=index_20103 user=fake caller=log.go:168 level=info msg="init index set" duration=152.836µs success=true
Jan 15 15:50:29 debian-instance loki[6263]: ts=2025-01-15T15:50:29.488732104Z caller=spanlogger.go:111 table-name=index_20103 user-id=fake user=fake caller=log.go:168 level=info msg="init index set" duration=105.938µs success=true
Jan 15 15:50:29 debian-instance loki[6263]: ts=2025-01-15T15:50:29.488746184Z caller=spanlogger.go:111 table-name=index_20103 user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=152.836µs
Jan 15 15:50:29 debian-instance loki[6263]: ts=2025-01-15T15:50:29.488756092Z caller=spanlogger.go:111 table-name=index_20103 user-id=fake user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=105.938µs
Jan 15 15:50:29 debian-instance loki[6263]: level=info ts=2025-01-15T15:50:29.488999996Z caller=metrics.go:409 org_id=fake traceID=6f71bc4fa42483cb latency=fast query_type=stats start=2025-01-15T15:44:59Z end=2025-01-15T15:50:29Z start_delta=5m30.488998102s end_delta=488.998312ms length=5m30s duration=703.577µs status=200 query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 total_entries=1
Jan 15 15:50:29 debian-instance loki[6263]: level=info ts=2025-01-15T15:50:29.49038572Z caller=engine.go:263 component=querier org_id=fake traceID=6f71bc4fa42483cb msg="executing query" query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 type=range length=5m0s step=1s
Jan 15 15:50:29 debian-instance loki[6263]: level=info ts=2025-01-15T15:50:29.492538511Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20103 wait_for_lock=1.373µs
Jan 15 15:50:29 debian-instance loki[6263]: level=info ts=2025-01-15T15:50:29.492834979Z caller=metrics.go:237 component=querier org_id=fake traceID=6f71bc4fa42483cb latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.006201431s end_delta=6.201591ms step=1s duration=2.400408ms status=200 limit=2 returned_lines=2 throughput=55MB total_bytes=132kB total_bytes_structured_metadata=10kB lines_per_second=524077 total_lines=1258 post_filter_lines=1258 total_entries=2 store_chunks_download_time=0s queue_time=38.215µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=100.932µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=132kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1258 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 15 15:50:29 debian-instance loki[6263]: level=info ts=2025-01-15T15:50:29.493962056Z caller=metrics.go:237 component=frontend org_id=fake traceID=6f71bc4fa42483cb latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.007335701s end_delta=7.335842ms step=1s duration=6.300026ms status=200 limit=2 returned_lines=0 throughput=21MB total_bytes=132kB total_bytes_structured_metadata=10kB lines_per_second=199681 total_lines=1258 post_filter_lines=1258 total_entries=2 store_chunks_download_time=0s queue_time=38µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=100.932µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=132kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1258 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 15 15:50:30 debian-instance loki[6263]: level=info ts=2025-01-15T15:50:30.317254971Z caller=roundtrip.go:359 org_id=fake traceID=5e8cdb89c8a3fb43 msg="executing query" type=range query="{job=~\"loki.*|systemd-journal|alloy.*\"}" start=2025-01-15T15:45:29Z end=2025-01-15T15:50:30.316091512Z start_delta=5m1.317251825s end_delta=1.160553ms length=5m1.316091512s step=1000 query_hash=678938088
Jan 15 15:50:30 debian-instance loki[6263]: level=info ts=2025-01-15T15:50:30.317895941Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20103 wait_for_lock=1.022µs
Jan 15 15:50:30 debian-instance loki[6263]: level=info ts=2025-01-15T15:50:30.31822289Z caller=metrics.go:409 org_id=fake traceID=5e8cdb89c8a3fb43 latency=fast query_type=stats start=2025-01-15T15:44:59Z end=2025-01-15T15:50:30Z start_delta=5m31.318220906s end_delta=318.221117ms length=5m31s duration=461.521µs status=200 query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 total_entries=1
Jan 15 15:50:30 debian-instance loki[6263]: level=info ts=2025-01-15T15:50:30.318974427Z caller=engine.go:263 component=querier org_id=fake traceID=5e8cdb89c8a3fb43 msg="executing query" query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 type=range length=5m1.316091512s step=1s
Jan 15 15:50:30 debian-instance loki[6263]: level=info ts=2025-01-15T15:50:30.320890004Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20103 wait_for_lock=862ns
Jan 15 15:50:30 debian-instance loki[6263]: level=info ts=2025-01-15T15:50:30.32120176Z caller=metrics.go:237 component=querier org_id=fake traceID=5e8cdb89c8a3fb43 latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m1.316091512s start_delta=5m1.321188466s end_delta=5.097114ms step=1s duration=2.178392ms status=200 limit=10 returned_lines=10 throughput=63MB total_bytes=138kB total_bytes_structured_metadata=10kB lines_per_second=584375 total_lines=1273 post_filter_lines=1273 total_entries=10 store_chunks_download_time=0s queue_time=58.012µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=119.848µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=138kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1273 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 15 15:50:30 debian-instance loki[6263]: level=info ts=2025-01-15T15:50:30.321820078Z caller=metrics.go:237 component=frontend org_id=fake traceID=5e8cdb89c8a3fb43 latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m1.316091512s start_delta=5m1.321811302s end_delta=5.71992ms step=1s duration=4.393837ms status=200 limit=10 returned_lines=0 throughput=31MB total_bytes=138kB total_bytes_structured_metadata=10kB lines_per_second=289723 total_lines=1273 post_filter_lines=1273 total_entries=10 store_chunks_download_time=0s queue_time=58µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=119.848µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=138kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1273 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
```
</details>

<details>
<summary><b>ALLOY Logs</b></summary>

```
Jan 15 15:49:28 debian-instance systemd[1]: Started alloy.service - Vendor-agnostic OpenTelemetry Collector distribution with programmable pipelines.
Jan 15 15:49:28 debian-instance alloy[6352]: ts=2025-01-15T15:49:28.363359358Z level=info "boringcrypto enabled"=false
Jan 15 15:49:28 debian-instance alloy[6352]: ts=2025-01-15T15:49:28.362280033Z level=info source=/go/pkg/mod/github.com/!kim!machine!gun/automemlimit@v0.6.0/memlimit/memlimit.go:170 msg="memory is not limited, skipping: %v" package=github.com/KimMachineGun/automemlimit/memlimit !BADKEY="memory is not limited"
Jan 15 15:49:28 debian-instance alloy[6352]: ts=2025-01-15T15:49:28.363419131Z level=info msg="no peer discovery configured: both join and discover peers are empty" service=cluster
Jan 15 15:49:28 debian-instance alloy[6352]: ts=2025-01-15T15:49:28.363445019Z level=info msg="starting complete graph evaluation" controller_path=/ controller_id="" trace_id=d903135a76f31728f0ce950c18ea3cb1
Jan 15 15:49:28 debian-instance alloy[6352]: ts=2025-01-15T15:49:28.363457813Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=d903135a76f31728f0ce950c18ea3cb1 node_id=labelstore duration=7.183µs
Jan 15 15:49:28 debian-instance alloy[6352]: ts=2025-01-15T15:49:28.36346705Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=d903135a76f31728f0ce950c18ea3cb1 node_id=loki.relabel.journal duration=195.497µs
Jan 15 15:49:28 debian-instance alloy[6352]: ts=2025-01-15T15:49:28.363475837Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=d903135a76f31728f0ce950c18ea3cb1 node_id=tracing duration=4.779µs
Jan 15 15:49:28 debian-instance alloy[6352]: ts=2025-01-15T15:49:28.363489102Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=d903135a76f31728f0ce950c18ea3cb1 node_id=logging duration=146.034µs
Jan 15 15:49:28 debian-instance alloy[6352]: ts=2025-01-15T15:49:28.363551739Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=d903135a76f31728f0ce950c18ea3cb1 node_id=remotecfg duration=50.254µs
Jan 15 15:49:28 debian-instance alloy[6352]: ts=2025-01-15T15:49:28.363576506Z level=info msg="applying non-TLS config to HTTP server" service=http
Jan 15 15:49:28 debian-instance alloy[6352]: ts=2025-01-15T15:49:28.363585312Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=d903135a76f31728f0ce950c18ea3cb1 node_id=http duration=16.501µs
Jan 15 15:49:28 debian-instance alloy[6352]: ts=2025-01-15T15:49:28.363611993Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=d903135a76f31728f0ce950c18ea3cb1 node_id=cluster duration=2.915µs
Jan 15 15:49:28 debian-instance alloy[6352]: ts=2025-01-15T15:49:28.363626009Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=d903135a76f31728f0ce950c18ea3cb1 node_id=otel duration=2.004µs
Jan 15 15:49:28 debian-instance alloy[6352]: ts=2025-01-15T15:49:28.363646197Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=d903135a76f31728f0ce950c18ea3cb1 node_id=livedebugging duration=8.115µs
Jan 15 15:49:28 debian-instance alloy[6352]: ts=2025-01-15T15:49:28.363661776Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=d903135a76f31728f0ce950c18ea3cb1 node_id=ui duration=2.535µs
Jan 15 15:49:28 debian-instance alloy[6352]: ts=2025-01-15T15:49:28.364473719Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=d903135a76f31728f0ce950c18ea3cb1 node_id=loki.write.localhost duration=800.292µs
Jan 15 15:49:28 debian-instance alloy[6352]: ts=2025-01-15T15:49:28.366005684Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=d903135a76f31728f0ce950c18ea3cb1 node_id=loki.source.journal.read duration=1.508831ms
Jan 15 15:49:28 debian-instance alloy[6352]: ts=2025-01-15T15:49:28.366027986Z level=info msg="finished complete graph evaluation" controller_path=/ controller_id="" trace_id=d903135a76f31728f0ce950c18ea3cb1 duration=2.970824ms
Jan 15 15:49:28 debian-instance alloy[6352]: ts=2025-01-15T15:49:28.366138743Z level=info msg="scheduling loaded components and services"
Jan 15 15:49:28 debian-instance alloy[6352]: ts=2025-01-15T15:49:28.366373985Z level=info msg="starting cluster node" service=cluster peers_count=0 peers="" advertise_addr=127.0.0.1:12345
Jan 15 15:49:28 debian-instance alloy[6352]: ts=2025-01-15T15:49:28.366615738Z level=info msg="peers changed" service=cluster peers_count=1 peers=debian-instance
Jan 15 15:49:28 debian-instance alloy[6352]: ts=2025-01-15T15:49:28.366880996Z level=info msg="now listening for http traffic" service=http addr=0.0.0.0:12345
```
</details>


## Process Information

<details>
<summary><b>INFLUXD Processes</b></summary>

```
COMMAND  PID     USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
influxd 6099 influxdb  cwd       DIR               0,49      4096 5004591 /
influxd 6099 influxdb  rtd       DIR               0,49      4096 5004591 /
influxd 6099 influxdb  txt       REG               0,49 121321064 5005676 /usr/bin/influxd
influxd 6099 influxdb  mem       REG               0,49   4194304 5005884 /var/lib/influxdb/engine/data/f156281b1c64a55d/_series/07/0000
influxd 6099 influxdb  mem       REG               0,49   4194304 5005882 /var/lib/influxdb/engine/data/f156281b1c64a55d/_series/06/0000
influxd 6099 influxdb  mem       REG               0,49   4194304 5005880 /var/lib/influxdb/engine/data/f156281b1c64a55d/_series/05/0000
influxd 6099 influxdb  mem       REG               0,49   4194304 5005878 /var/lib/influxdb/engine/data/f156281b1c64a55d/_series/04/0000
influxd 6099 influxdb  mem       REG               0,49   4194304 5005876 /var/lib/influxdb/engine/data/f156281b1c64a55d/_series/03/0000
influxd 6099 influxdb  mem       REG               0,49   4194304 5005874 /var/lib/influxdb/engine/data/f156281b1c64a55d/_series/02/0000
influxd 6099 influxdb  mem       REG               0,49   4194304 5005872 /var/lib/influxdb/engine/data/f156281b1c64a55d/_series/01/0000
influxd 6099 influxdb  mem       REG               0,49   4194304 5005870 /var/lib/influxdb/engine/data/f156281b1c64a55d/_series/00/0000
influxd 6099 influxdb  mem-W     REG               0,49    131072 5005726 /var/lib/influxdb/influxd.bolt
influxd 6099 influxdb    0r      CHR                1,3       0t0      56 /dev/null
influxd 6099 influxdb    1u     unix 0xffff8f794a99d800       0t0   94926 type=STREAM (CONNECTED)
influxd 6099 influxdb    2u     unix 0xffff8f794a99d800       0t0   94926 type=STREAM (CONNECTED)
influxd 6099 influxdb    3uW     REG               0,49    131072 5005726 /var/lib/influxdb/influxd.bolt
influxd 6099 influxdb    4u  a_inode               0,15         0      61 [eventpoll:5,8,9]
influxd 6099 influxdb    5r     FIFO               0,14       0t0   94935 pipe
influxd 6099 influxdb    6w     FIFO               0,14       0t0   94935 pipe
influxd 6099 influxdb    7u      REG               0,49    122880 5005728 /var/lib/influxdb/influxd.sqlite
influxd 6099 influxdb    8u     IPv6              95551       0t0     TCP *:8086 (LISTEN)
influxd 6099 influxdb    9u     IPv6              99692       0t0     TCP localhost:8086->localhost:60126 (ESTABLISHED)
influxd 6099 influxdb   10w      REG               0,49   4194304 5005870 /var/lib/influxdb/engine/data/f156281b1c64a55d/_series/00/0000
influxd 6099 influxdb   11w      REG               0,49   4194304 5005872 /var/lib/influxdb/engine/data/f156281b1c64a55d/_series/01/0000
influxd 6099 influxdb   12w      REG               0,49   4194304 5005874 /var/lib/influxdb/engine/data/f156281b1c64a55d/_series/02/0000
influxd 6099 influxdb   13w      REG               0,49   4194304 5005876 /var/lib/influxdb/engine/data/f156281b1c64a55d/_series/03/0000
influxd 6099 influxdb   14w      REG               0,49   4194304 5005878 /var/lib/influxdb/engine/data/f156281b1c64a55d/_series/04/0000
influxd 6099 influxdb   15w      REG               0,49   4194304 5005880 /var/lib/influxdb/engine/data/f156281b1c64a55d/_series/05/0000
influxd 6099 influxdb   16w      REG               0,49   4194304 5005882 /var/lib/influxdb/engine/data/f156281b1c64a55d/_series/06/0000
influxd 6099 influxdb   17w      REG               0,49   4194304 5005884 /var/lib/influxdb/engine/data/f156281b1c64a55d/_series/07/0000
influxd 6099 influxdb   18w      REG               0,49        27 5005889 /var/lib/influxdb/engine/data/f156281b1c64a55d/autogen/1/index/3/L0-00000001.tsl
influxd 6099 influxdb   19w      REG               0,49        99 5005892 /var/lib/influxdb/engine/data/f156281b1c64a55d/autogen/1/index/1/L0-00000001.tsl
influxd 6099 influxdb   20w      REG               0,49        27 5005893 /var/lib/influxdb/engine/data/f156281b1c64a55d/autogen/1/index/2/L0-00000001.tsl
influxd 6099 influxdb   21w      REG               0,49        99 5005896 /var/lib/influxdb/engine/data/f156281b1c64a55d/autogen/1/index/0/L0-00000001.tsl
influxd 6099 influxdb   22w      REG               0,49       135 5005901 /var/lib/influxdb/engine/data/f156281b1c64a55d/autogen/1/index/5/L0-00000001.tsl
influxd 6099 influxdb   23w      REG               0,49        81 5005902 /var/lib/influxdb/engine/data/f156281b1c64a55d/autogen/1/index/4/L0-00000001.tsl
influxd 6099 influxdb   24w      REG               0,49        90 5005907 /var/lib/influxdb/engine/data/f156281b1c64a55d/autogen/1/index/6/L0-00000001.tsl
influxd 6099 influxdb   25w      REG               0,49        63 5005908 /var/lib/influxdb/engine/data/f156281b1c64a55d/autogen/1/index/7/L0-00000001.tsl
influxd 6099 influxdb   26u      REG               0,49     84524 5005929 /var/lib/influxdb/engine/wal/f156281b1c64a55d/autogen/1/_00001.wal
```
</details>

<details>
<summary><b>TELEGRAF Processes</b></summary>

```
COMMAND   PID     USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
telegraf 6183 telegraf  cwd       DIR               0,49      4096 5004591 /
telegraf 6183 telegraf  rtd       DIR               0,49      4096 5004591 /
telegraf 6183 telegraf  txt       REG               0,49 277479576 5005754 /usr/bin/telegraf
telegraf 6183 telegraf    0r      CHR                1,3       0t0      56 /dev/null
telegraf 6183 telegraf    1u     unix 0xffff8f797d5f4400       0t0   95171 type=STREAM (CONNECTED)
telegraf 6183 telegraf    2u     unix 0xffff8f797d5f4400       0t0   95171 type=STREAM (CONNECTED)
telegraf 6183 telegraf    3u     unix 0xffff8f797d5f7400       0t0   95177 type=DGRAM (CONNECTED)
telegraf 6183 telegraf    4u  a_inode               0,15         0      61 [eventpoll:3,5,6]
telegraf 6183 telegraf    5u  a_inode               0,15         0      61 [eventfd:24]
telegraf 6183 telegraf    6u     IPv4              98926       0t0     TCP localhost:60126->localhost:8086 (ESTABLISHED)
```
</details>

<details>
<summary><b>LOKI Processes</b></summary>

```
COMMAND  PID USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
loki    6263 loki  cwd       DIR               0,49      4096 5004591 /
loki    6263 loki  rtd       DIR               0,49      4096 5004591 /
loki    6263 loki  txt       REG               0,49 102408344 5005812 /usr/bin/loki
loki    6263 loki    0r      CHR                1,3       0t0      56 /dev/null
loki    6263 loki    1u     unix 0xffff8f770e7bb000       0t0  100025 type=STREAM (CONNECTED)
loki    6263 loki    2u     unix 0xffff8f770e7bb000       0t0  100025 type=STREAM (CONNECTED)
loki    6263 loki    3u     unix 0xffff8f794f959400       0t0   98968 @3b5a7 type=DGRAM (UNCONNECTED)
loki    6263 loki    4u  a_inode               0,15         0      61 [eventpoll:3,5,6,7,8,9,12,13,14,15,16,17,18,19,20,21,22,25,26,27,28]
loki    6263 loki    5u  a_inode               0,15         0      61 [eventfd:22]
loki    6263 loki    6u     IPv4             100647       0t0     UDP localhost:52020->localhost:6831 
loki    6263 loki    7u     unix 0xffff8f794f95bc00       0t0   98970 type=DGRAM (CONNECTED)
loki    6263 loki    8u     IPv6              98089       0t0     TCP *:3100 (LISTEN)
loki    6263 loki    9u     IPv6              98090       0t0     TCP *:9095 (LISTEN)
loki    6263 loki   10w      REG                8,1         0  279922 /tmp/loki/tsdb-shipper-active/wal/filesystem_2024-05-30/1736956167/00000000
loki    6263 loki   11w      REG                8,1    172951  281208 /tmp/loki/wal/00000001
loki    6263 loki   12u     IPv4             101414       0t0     TCP localhost:41362->localhost:9095 (ESTABLISHED)
loki    6263 loki   13u     IPv6              99275       0t0     TCP localhost:9095->localhost:41362 (ESTABLISHED)
loki    6263 loki   14u     IPv4             101440       0t0     TCP localhost:41368->localhost:9095 (ESTABLISHED)
loki    6263 loki   15u     IPv6              99299       0t0     TCP localhost:9095->localhost:41368 (ESTABLISHED)
loki    6263 loki   16u     IPv6             101354       0t0     TCP localhost:3100->localhost:47634 (ESTABLISHED)
loki    6263 loki   17u     IPv4             103624       0t0     TCP localhost:41384->localhost:9095 (ESTABLISHED)
loki    6263 loki   18u     IPv6             103625       0t0     TCP localhost:9095->localhost:41384 (ESTABLISHED)
loki    6263 loki   19u     IPv4             103137       0t0     TCP localhost:41402->localhost:9095 (ESTABLISHED)
loki    6263 loki   20u     IPv6             103138       0t0     TCP localhost:9095->localhost:41402 (ESTABLISHED)
loki    6263 loki   21u     IPv4             105999       0t0     TCP localhost:54860->localhost:9095 (ESTABLISHED)
loki    6263 loki   22u     IPv6             108642       0t0     TCP localhost:9095->localhost:54860 (ESTABLISHED)
loki    6263 loki   23u  a_inode               0,15         0      61 [pidfd:6263]
loki    6263 loki   25u     IPv4             148651       0t0     TCP debian-instance:51684->debian-instance:9095 (ESTABLISHED)
loki    6263 loki   26u     IPv6             147811       0t0     TCP debian-instance:9095->debian-instance:51684 (ESTABLISHED)
loki    6263 loki   27u     IPv4             148652       0t0     TCP localhost:34106->localhost:9095 (ESTABLISHED)
loki    6263 loki   28u     IPv6             148653       0t0     TCP localhost:9095->localhost:34106 (ESTABLISHED)
```
</details>

<details>
<summary><b>ALLOY Processes</b></summary>

```
COMMAND  PID  USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
alloy   6352 alloy  cwd       DIR               0,49      4096 5005670 /var/lib/alloy
alloy   6352 alloy  rtd       DIR               0,49      4096 5004591 /
alloy   6352 alloy  txt       REG               0,49 303806752 5005845 /usr/bin/alloy
alloy   6352 alloy  mem       REG               0,49   8388608 5004644 /var/log/journal/07e1a67a2a9c4d2f8a98b17f02ec3fdd/system.journal
alloy   6352 alloy  mem       REG               0,49    157768 4457396 /usr/lib/x86_64-linux-gnu/libgpg-error.so.0.33.1
alloy   6352 alloy  mem       REG               0,49    763816 4457468 /usr/lib/x86_64-linux-gnu/libzstd.so.1.5.4
alloy   6352 alloy  mem       REG               0,49   1332480 4457390 /usr/lib/x86_64-linux-gnu/libgcrypt.so.20.4.1
alloy   6352 alloy  mem       REG               0,49    149952 4457402 /usr/lib/x86_64-linux-gnu/liblz4.so.1.9.4
alloy   6352 alloy  mem       REG               0,49    844736 4470795 /usr/lib/x86_64-linux-gnu/libsystemd.so.0.35.0
alloy   6352 alloy  mem       REG               0,49    190456 4457404 /usr/lib/x86_64-linux-gnu/liblzma.so.5.4.1
alloy   6352 alloy  mem       REG               0,49     47288 4457371 /usr/lib/x86_64-linux-gnu/libcap.so.2.66
alloy   6352 alloy  mem       REG               0,49   1922136 4457366 /usr/lib/x86_64-linux-gnu/libc.so.6
alloy   6352 alloy  mem       REG               0,49     14480 4457379 /usr/lib/x86_64-linux-gnu/libdl.so.2
alloy   6352 alloy  mem       REG               0,49     14480 4457433 /usr/lib/x86_64-linux-gnu/libpthread.so.0
alloy   6352 alloy  mem       REG               0,49    210904 4457348 /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2
alloy   6352 alloy    0r      CHR                1,3       0t0      56 /dev/null
alloy   6352 alloy    1u     unix 0xffff8f78caa89c00       0t0  102407 type=STREAM (CONNECTED)
alloy   6352 alloy    2u     unix 0xffff8f78caa89c00       0t0  102407 type=STREAM (CONNECTED)
alloy   6352 alloy    3u     IPv6             102439       0t0     TCP *:12345 (LISTEN)
alloy   6352 alloy    4u  a_inode               0,15         0      61 [eventpoll:3,5,9]
alloy   6352 alloy    5r     FIFO               0,14       0t0  102412 pipe
alloy   6352 alloy    6w     FIFO               0,14       0t0  102412 pipe
alloy   6352 alloy    7r  a_inode               0,15         0      61 inotify
alloy   6352 alloy    8r      REG               0,49   8388608 5004644 /var/log/journal/07e1a67a2a9c4d2f8a98b17f02ec3fdd/system.journal
alloy   6352 alloy    9u     IPv4             103623       0t0     TCP localhost:47634->localhost:3100 (ESTABLISHED)
```
</details>

