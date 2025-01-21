# Test Results: 2025-01-21T22:09:46Z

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
Jan 21 22:07:46 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 21 22:07:48 debian-instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 21 22:07:48 debian-instance influxd-systemd-start.sh[2262]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 21 22:07:48 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-21T22:07:48.521421Z lvl=info msg="Welcome to InfluxDB" log_id=0uEjMqAG000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Jan 21 22:07:48 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-21T22:07:48.523630Z lvl=info msg="Resources opened" log_id=0uEjMqAG000 service=bolt path=/var/lib/influxdb/influxd.bolt
Jan 21 22:07:48 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-21T22:07:48.523694Z lvl=info msg="Resources opened" log_id=0uEjMqAG000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Jan 21 22:07:48 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-21T22:07:48.524670Z lvl=info msg="Bringing up metadata migrations" log_id=0uEjMqAG000 service="KV migrations" migration_count=20
Jan 21 22:07:48 debian-instance influxd-systemd-start.sh[2277]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 21 22:07:48 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-21T22:07:48.569499Z lvl=info msg="Bringing up metadata migrations" log_id=0uEjMqAG000 service="SQL migrations" migration_count=8
Jan 21 22:07:48 debian-instance influxd-systemd-start.sh[2287]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 21 22:07:48 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-21T22:07:48.598387Z lvl=info msg="Using data dir" log_id=0uEjMqAG000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Jan 21 22:07:48 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-21T22:07:48.598544Z lvl=info msg="Compaction settings" log_id=0uEjMqAG000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Jan 21 22:07:48 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-21T22:07:48.598561Z lvl=info msg="Open store (start)" log_id=0uEjMqAG000 service=storage-engine service=store op_name=tsdb_open op_event=start
Jan 21 22:07:48 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-21T22:07:48.598639Z lvl=info msg="Open store (end)" log_id=0uEjMqAG000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.078ms
Jan 21 22:07:48 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-21T22:07:48.598671Z lvl=info msg="Starting retention policy enforcement service" log_id=0uEjMqAG000 service=retention check_interval=30m
Jan 21 22:07:48 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-21T22:07:48.598686Z lvl=info msg="Starting precreation service" log_id=0uEjMqAG000 service=shard-precreation check_interval=10m advance_period=30m
Jan 21 22:07:48 debian-instance influxd-systemd-start.sh[2260]: InfluxDB API at http://0.0.0.0:8086/ready unavailable after 1 attempts...
Jan 21 22:07:48 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-21T22:07:48.599431Z lvl=info msg="Starting query controller" log_id=0uEjMqAG000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Jan 21 22:07:48 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-21T22:07:48.600875Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0uEjMqAG000 max_select_point=0 max_select_series=0 max_select_buckets=0
Jan 21 22:07:48 debian-instance influxd-systemd-start.sh[2261]: ts=2025-01-21T22:07:48.603882Z lvl=info msg=Listening log_id=0uEjMqAG000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Jan 21 22:07:49 debian-instance influxd-systemd-start.sh[2260]: InfluxDB started
Jan 21 22:07:49 debian-instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 21 22:08:11 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 21 22:08:11 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 21 22:08:25 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 21 22:08:25 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 21 22:08:25 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 21 22:08:25 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 21 22:08:36 debian-instance systemd[1]: Stopping influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 21 22:08:36 debian-instance systemd[1]: influxdb.service: Deactivated successfully.
Jan 21 22:08:36 debian-instance systemd[1]: Stopped influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 21 22:08:36 debian-instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 21 22:08:36 debian-instance influxd-systemd-start.sh[6184]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 21 22:08:36 debian-instance influxd-systemd-start.sh[6183]: ts=2025-01-21T22:08:36.688946Z lvl=info msg="Welcome to InfluxDB" log_id=0uEjPmK0000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Jan 21 22:08:36 debian-instance influxd-systemd-start.sh[6183]: ts=2025-01-21T22:08:36.689914Z lvl=info msg="Resources opened" log_id=0uEjPmK0000 service=bolt path=/var/lib/influxdb/influxd.bolt
Jan 21 22:08:36 debian-instance influxd-systemd-start.sh[6183]: ts=2025-01-21T22:08:36.689999Z lvl=info msg="Resources opened" log_id=0uEjPmK0000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Jan 21 22:08:36 debian-instance influxd-systemd-start.sh[6183]: ts=2025-01-21T22:08:36.691855Z lvl=info msg="Checking InfluxDB metadata for prior version." log_id=0uEjPmK0000 bolt_path=/var/lib/influxdb/influxd.bolt
Jan 21 22:08:36 debian-instance influxd-systemd-start.sh[6183]: ts=2025-01-21T22:08:36.691991Z lvl=info msg="Using data dir" log_id=0uEjPmK0000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Jan 21 22:08:36 debian-instance influxd-systemd-start.sh[6183]: ts=2025-01-21T22:08:36.692015Z lvl=info msg="Compaction settings" log_id=0uEjPmK0000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Jan 21 22:08:36 debian-instance influxd-systemd-start.sh[6183]: ts=2025-01-21T22:08:36.692037Z lvl=info msg="Open store (start)" log_id=0uEjPmK0000 service=storage-engine service=store op_name=tsdb_open op_event=start
Jan 21 22:08:36 debian-instance influxd-systemd-start.sh[6183]: ts=2025-01-21T22:08:36.692095Z lvl=info msg="Open store (end)" log_id=0uEjPmK0000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.060ms
Jan 21 22:08:36 debian-instance influxd-systemd-start.sh[6183]: ts=2025-01-21T22:08:36.692124Z lvl=info msg="Starting retention policy enforcement service" log_id=0uEjPmK0000 service=retention check_interval=30m
Jan 21 22:08:36 debian-instance influxd-systemd-start.sh[6183]: ts=2025-01-21T22:08:36.692134Z lvl=info msg="Starting precreation service" log_id=0uEjPmK0000 service=shard-precreation check_interval=10m advance_period=30m
Jan 21 22:08:36 debian-instance influxd-systemd-start.sh[6183]: ts=2025-01-21T22:08:36.692649Z lvl=info msg="Starting query controller" log_id=0uEjPmK0000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Jan 21 22:08:36 debian-instance influxd-systemd-start.sh[6183]: ts=2025-01-21T22:08:36.694090Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0uEjPmK0000 max_select_point=0 max_select_series=0 max_select_buckets=0
Jan 21 22:08:36 debian-instance influxd-systemd-start.sh[6183]: ts=2025-01-21T22:08:36.697426Z lvl=info msg=Listening log_id=0uEjPmK0000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Jan 21 22:08:36 debian-instance influxd-systemd-start.sh[6199]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 21 22:08:36 debian-instance influxd-systemd-start.sh[6209]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 21 22:08:36 debian-instance influxd-systemd-start.sh[6182]: InfluxDB started
Jan 21 22:08:36 debian-instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 21 22:08:37 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 21 22:08:47 debian-instance influxd-systemd-start.sh[6183]: ts=2025-01-21T22:08:47.337679Z lvl=info msg="index opened with 8 partitions" log_id=0uEjPmK0000 service=storage-engine index=tsi
Jan 21 22:08:47 debian-instance influxd-systemd-start.sh[6183]: ts=2025-01-21T22:08:47.338409Z lvl=info msg="loading changes (start)" log_id=0uEjPmK0000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/02a5fd0c7874dee2/autogen/1/fields.idxl op_event=start
Jan 21 22:08:47 debian-instance influxd-systemd-start.sh[6183]: ts=2025-01-21T22:08:47.338506Z lvl=info msg="loading changes (end)" log_id=0uEjPmK0000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/02a5fd0c7874dee2/autogen/1/fields.idxl op_event=end op_elapsed=0.100ms
Jan 21 22:08:47 debian-instance influxd-systemd-start.sh[6183]: ts=2025-01-21T22:08:47.338780Z lvl=info msg="Reindexing TSM data" log_id=0uEjPmK0000 service=storage-engine engine=tsm1 db_shard_id=1
Jan 21 22:08:47 debian-instance influxd-systemd-start.sh[6183]: ts=2025-01-21T22:08:47.338857Z lvl=info msg="Reindexing WAL data" log_id=0uEjPmK0000 service=storage-engine engine=tsm1 db_shard_id=1
Jan 21 22:08:47 debian-instance influxd-systemd-start.sh[6183]: ts=2025-01-21T22:08:47.347384Z lvl=info msg="saving field index changes (start)" log_id=0uEjPmK0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 21 22:08:47 debian-instance influxd-systemd-start.sh[6183]: ts=2025-01-21T22:08:47.348469Z lvl=info msg="saving field index changes (end)" log_id=0uEjPmK0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=1.096ms
Jan 21 22:08:57 debian-instance influxd-systemd-start.sh[6183]: ts=2025-01-21T22:08:57.316892Z lvl=info msg="saving field index changes (start)" log_id=0uEjPmK0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 21 22:08:57 debian-instance influxd-systemd-start.sh[6183]: ts=2025-01-21T22:08:57.317476Z lvl=info msg="saving field index changes (end)" log_id=0uEjPmK0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.590ms
Jan 21 22:09:07 debian-instance influxd-systemd-start.sh[6183]: ts=2025-01-21T22:09:07.314336Z lvl=info msg="saving field index changes (start)" log_id=0uEjPmK0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 21 22:09:07 debian-instance influxd-systemd-start.sh[6183]: ts=2025-01-21T22:09:07.315066Z lvl=info msg="saving field index changes (end)" log_id=0uEjPmK0000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.735ms
Jan 21 22:09:11 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 21 22:09:11 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring:
```
</details>

<details>
<summary><b>TELEGRAF Logs</b></summary>

```
Jan 21 22:08:11 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 21 22:08:11 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 21 22:08:25 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 21 22:08:25 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 21 22:08:25 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 21 22:08:25 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 21 22:08:37 debian-instance systemd[1]: Starting telegraf.service - Telegraf...
Jan 21 22:08:37 debian-instance telegraf[6268]: 2025-01-21T22:08:37Z I! Loading config: /etc/telegraf/telegraf.conf
Jan 21 22:08:37 debian-instance telegraf[6268]: 2025-01-21T22:08:37Z I! Loading config: /etc/telegraf/telegraf.d/inputs.conf
Jan 21 22:08:37 debian-instance telegraf[6268]: 2025-01-21T22:08:37Z I! Loading config: /etc/telegraf/telegraf.d/output-localhost.conf
Jan 21 22:08:37 debian-instance telegraf[6268]: 2025-01-21T22:08:37Z I! Starting Telegraf 1.33.1 brought to you by InfluxData the makers of InfluxDB
Jan 21 22:08:37 debian-instance telegraf[6268]: 2025-01-21T22:08:37Z I! Available plugins: 236 inputs, 9 aggregators, 33 processors, 26 parsers, 63 outputs, 6 secret-stores
Jan 21 22:08:37 debian-instance telegraf[6268]: 2025-01-21T22:08:37Z I! Loaded inputs: cpu (2x) disk (2x) diskio (2x) interrupts kernel (2x) linux_sysctl_fs mem (2x) net netstat nstat processes (2x) swap (2x) system (2x)
Jan 21 22:08:37 debian-instance telegraf[6268]: 2025-01-21T22:08:37Z I! Loaded aggregators:
Jan 21 22:08:37 debian-instance telegraf[6268]: 2025-01-21T22:08:37Z I! Loaded processors:
Jan 21 22:08:37 debian-instance telegraf[6268]: 2025-01-21T22:08:37Z I! Loaded secretstores:
Jan 21 22:08:37 debian-instance telegraf[6268]: 2025-01-21T22:08:37Z I! Loaded outputs: influxdb_v2
Jan 21 22:08:37 debian-instance telegraf[6268]: 2025-01-21T22:08:37Z I! Tags enabled: host=debian-instance
Jan 21 22:08:37 debian-instance telegraf[6268]: 2025-01-21T22:08:37Z I! [agent] Config: Interval:10s, Quiet:false, Hostname:"debian-instance", Flush Interval:10s
Jan 21 22:08:37 debian-instance telegraf[6268]: 2025-01-21T22:08:37Z W! [agent] The default value of 'skip_processors_after_aggregators' will change to 'true' with Telegraf v1.40.0! If you need the current default behavior, please explicitly set the option to 'false'!
Jan 21 22:08:37 debian-instance telegraf[6268]: 2025-01-21T22:08:37Z W! DeprecationWarning: Value "false" for option "ignore_protocol_stats" of plugin "inputs.net" deprecated since version 1.27.3 and will be removed in 1.36.0: use the 'inputs.nstat' plugin instead for protocol stats
Jan 21 22:08:37 debian-instance systemd[1]: Started telegraf.service - Telegraf.
Jan 21 22:08:37 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 21 22:08:40 debian-instance telegraf[6268]: 2025-01-21T22:08:40Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Jan 21 22:08:40 debian-instance telegraf[6268]: 2025-01-21T22:08:40Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Jan 21 22:08:40 debian-instance telegraf[6268]: 2025-01-21T22:08:40Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Jan 21 22:08:40 debian-instance telegraf[6268]: 2025-01-21T22:08:40Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Jan 21 22:08:40 debian-instance telegraf[6268]: 2025-01-21T22:08:40Z W! [inputs.diskio] Unable to gather disk name for "sda15": error reading /dev/.udev/db/block:sda15: stat /dev/.udev/db/block:sda15: no such file or directory
Jan 21 22:08:40 debian-instance telegraf[6268]: 2025-01-21T22:08:40Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Jan 21 22:08:40 debian-instance telegraf[6268]: 2025-01-21T22:08:40Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Jan 21 22:08:40 debian-instance telegraf[6268]: 2025-01-21T22:08:40Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Jan 21 22:08:40 debian-instance telegraf[6268]: 2025-01-21T22:08:40Z W! [inputs.diskio] Unable to gather disk name for "sda14": error reading /dev/.udev/db/block:sda14: stat /dev/.udev/db/block:sda14: no such file or directory
Jan 21 22:08:40 debian-instance telegraf[6268]: 2025-01-21T22:08:40Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Jan 21 22:08:40 debian-instance telegraf[6268]: 2025-01-21T22:08:40Z W! [inputs.diskio] Unable to gather disk name for "sda14": error reading /dev/.udev/db/block:sda14: stat /dev/.udev/db/block:sda14: no such file or directory
Jan 21 22:08:40 debian-instance telegraf[6268]: 2025-01-21T22:08:40Z W! [inputs.diskio] Unable to gather disk name for "sda15": error reading /dev/.udev/db/block:sda15: stat /dev/.udev/db/block:sda15: no such file or directory
Jan 21 22:08:40 debian-instance telegraf[6268]: 2025-01-21T22:08:40Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Jan 21 22:08:40 debian-instance telegraf[6268]: 2025-01-21T22:08:40Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Jan 21 22:08:40 debian-instance telegraf[6268]: 2025-01-21T22:08:40Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Jan 21 22:08:40 debian-instance telegraf[6268]: 2025-01-21T22:08:40Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Jan 21 22:08:40 debian-instance telegraf[6268]: 2025-01-21T22:08:40Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Jan 21 22:08:40 debian-instance telegraf[6268]: 2025-01-21T22:08:40Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Jan 21 22:08:40 debian-instance telegraf[6268]: 2025-01-21T22:08:40Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Jan 21 22:08:40 debian-instance telegraf[6268]: 2025-01-21T22:08:40Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Jan 21 22:09:11 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 21 22:09:11 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
```
</details>

<details>
<summary><b>LOKI Logs</b></summary>

```
Jan 21 22:08:25 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 21 22:08:25 debian-instance loki[5197]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 21 22:08:25 debian-instance loki[5197]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 21 22:08:25 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 21 22:08:25 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 21 22:08:28 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 1.
Jan 21 22:08:28 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 21 22:08:28 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 21 22:08:28 debian-instance loki[5423]: mkdir /var/lib/loki: permission denied
Jan 21 22:08:28 debian-instance loki[5423]: error initialising module: ruler-storage
Jan 21 22:08:28 debian-instance loki[5423]: github.com/grafana/dskit/modules.(*Manager).initModule
Jan 21 22:08:28 debian-instance loki[5423]:         /src/loki/vendor/github.com/grafana/dskit/modules/modules.go:138
Jan 21 22:08:28 debian-instance loki[5423]: github.com/grafana/dskit/modules.(*Manager).InitModuleServices
Jan 21 22:08:28 debian-instance loki[5423]:         /src/loki/vendor/github.com/grafana/dskit/modules/modules.go:108
Jan 21 22:08:28 debian-instance loki[5423]: github.com/grafana/loki/v3/pkg/loki.(*Loki).Run
Jan 21 22:08:28 debian-instance loki[5423]:         /src/loki/pkg/loki/loki.go:492
Jan 21 22:08:28 debian-instance loki[5423]: main.main
Jan 21 22:08:28 debian-instance loki[5423]:         /src/loki/cmd/loki/main.go:129
Jan 21 22:08:28 debian-instance loki[5423]: runtime.main
Jan 21 22:08:28 debian-instance loki[5423]:         /usr/local/go/src/runtime/proc.go:272
Jan 21 22:08:28 debian-instance loki[5423]: runtime.goexit
Jan 21 22:08:28 debian-instance loki[5423]:         /usr/local/go/src/runtime/asm_amd64.s:1700
Jan 21 22:08:28 debian-instance loki[5423]: level=info ts=2025-01-21T22:08:28.177701397Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 21 22:08:28 debian-instance loki[5423]: level=info ts=2025-01-21T22:08:28.177743255Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 21 22:08:28 debian-instance loki[5423]: level=error ts=2025-01-21T22:08:28.179428608Z caller=log.go:216 msg="error running loki" err="mkdir /var/lib/loki: permission denied\nerror initialising module: ruler-storage\ngithub.com/grafana/dskit/modules.(*Manager).initModule\n\t/src/loki/vendor/github.com/grafana/dskit/modules/modules.go:138\ngithub.com/grafana/dskit/modules.(*Manager).InitModuleServices\n\t/src/loki/vendor/github.com/grafana/dskit/modules/modules.go:108\ngithub.com/grafana/loki/v3/pkg/loki.(*Loki).Run\n\t/src/loki/pkg/loki/loki.go:492\nmain.main\n\t/src/loki/cmd/loki/main.go:129\nruntime.main\n\t/usr/local/go/src/runtime/proc.go:272\nruntime.goexit\n\t/usr/local/go/src/runtime/asm_amd64.s:1700"
Jan 21 22:08:28 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 21 22:08:28 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 21 22:08:30 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 2.
Jan 21 22:08:30 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 21 22:08:30 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.410444331Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.410472914Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.412736061Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.419444543Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=3.146µs distinct_users_len=0 distinct_users=
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.419484228Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.419484976Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.41989323Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.419922024Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.419948764Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.421007638Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.422693803Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425190398Z caller=module_service.go:82 msg=starting module=server
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425316043Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425329628Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.42535768Z caller=module_service.go:82 msg=starting module=memberlist-kv
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425374572Z caller=module_service.go:82 msg=starting module=store
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425386454Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425427961Z caller=module_service.go:82 msg=starting module=ring
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425462736Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425479628Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425499862Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=scheduler
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425520454Z caller=module_service.go:82 msg=starting module=analytics
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425517956Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425547194Z caller=module_service.go:82 msg=starting module=ingester-querier
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425644265Z caller=module_service.go:82 msg=starting module=ingester
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425644873Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425657376Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425660134Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425699084Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425701431Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425738527Z caller=module_service.go:82 msg=starting module=ruler
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425742708Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=83.636µs errors=false
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.42576491Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425767284Z caller=module_service.go:82 msg=starting module=distributor
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425776768Z caller=module_service.go:82 msg=starting module=compactor
Jan 21 22:08:30 debian-instance loki[5715]: level=error ts=2025-01-21T22:08:30.425796208Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425802136Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.42584025Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=debian-instance ring=distributor
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425859883Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=compactor
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425865965Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425747143Z caller=ruler.go:533 msg="ruler up and running"
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425917751Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425959299Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=300.306µs errors=false
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425976792Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.425982833Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=323.55µs
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.426076901Z caller=wal.go:156 msg=started component=wal
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.426245072Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.426276801Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.426297232Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=8.457308752s
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.426319851Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.565324159Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.565439143Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.61661348Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.616652393Z caller=module_service.go:82 msg=starting module=query-scheduler
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.616738397Z caller=module_service.go:82 msg=starting module=querier
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.616821512Z caller=module_service.go:82 msg=starting module=query-frontend
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.704867961Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Jan 21 22:08:30 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:30.704925368Z caller=loki.go:542 msg="Loki started" startup_time=304.002403ms
Jan 21 22:08:33 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:33.616958068Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Jan 21 22:08:33 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:33.617079855Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Jan 21 22:08:35 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:35.705748841Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Jan 21 22:08:35 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:35.705807741Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Jan 21 22:08:37 debian-instance systemd[1]: Stopping loki.service - Loki service...
Jan 21 22:08:37 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:37.886924964Z caller=signals.go:62 msg="=== received SIGINT/SIGTERM ===\n*** exiting"
Jan 21 22:08:37 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:37.887223889Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=compactor
Jan 21 22:08:37 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:37.887250941Z caller=basic_lifecycler.go:240 component=distributor msg="ring lifecycler is shutting down" ring=distributor
Jan 21 22:08:37 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:37.887328616Z caller=manager.go:267 msg="stopping user managers"
Jan 21 22:08:37 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:37.887332732Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=compactor
Jan 21 22:08:37 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:37.887337313Z caller=manager.go:281 msg="all user managers stopped"
Jan 21 22:08:37 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:37.887344205Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 21 22:08:37 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:37.88735057Z caller=wal.go:144 msg=stopped component=wal
Jan 21 22:08:37 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:37.887360163Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=compactor
Jan 21 22:08:37 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:37.887364172Z caller=module_service.go:120 msg="module stopped" module=ruler
Jan 21 22:08:37 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:37.887362522Z caller=lifecycler.go:594 component=ingester msg="lifecycler loop() exited gracefully" ring=ingester
Jan 21 22:08:37 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:37.887374194Z caller=lifecycler.go:977 component=ingester msg="changing instance state from" old_state=ACTIVE new_state=LEAVING ring=ingester
Jan 21 22:08:37 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:37.887392634Z caller=compactor.go:475 msg="compactor exiting"
Jan 21 22:08:37 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:37.887433404Z caller=lifecycler.go:1056 component=ingester msg="transfers are disabled"
Jan 21 22:08:37 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:37.88744172Z caller=lifecycler.go:1073 component=ingester msg="lifecycler entering final sleep before shutdown" final_sleep=0s
Jan 21 22:08:37 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:37.887493016Z caller=lifecycler.go:646 component=ingester msg="instance removed from the KV store" ring=ingester
Jan 21 22:08:37 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:37.887499072Z caller=basic_lifecycler.go:405 component=distributor msg="unregistering instance from ring" ring=distributor
Jan 21 22:08:37 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:37.887526373Z caller=basic_lifecycler.go:280 component=distributor msg="instance removed from the ring" ring=distributor
Jan 21 22:08:37 debian-instance loki[5715]: level=error ts=2025-01-21T22:08:37.887559555Z caller=compactor.go:534 msg="failed to run compaction" err="context canceled"
Jan 21 22:08:37 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:37.887566237Z caller=compactor.go:592 msg="compactor started"
Jan 21 22:08:37 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:37.887574212Z caller=module_service.go:120 msg="module stopped" module=distributor
Jan 21 22:08:37 debian-instance loki[5715]: level=error ts=2025-01-21T22:08:37.887688467Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 21 22:08:37 debian-instance loki[5715]: level=error ts=2025-01-21T22:08:37.887712382Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 21 22:08:37 debian-instance loki[5715]: level=error ts=2025-01-21T22:08:37.887723773Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 21 22:08:37 debian-instance loki[5715]: level=error ts=2025-01-21T22:08:37.887734924Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 21 22:08:37 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:37.887781003Z caller=module_service.go:120 msg="module stopped" module=ingester
Jan 21 22:08:37 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:37.887792474Z caller=module_service.go:120 msg="module stopped" module=compactor
Jan 21 22:08:37 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:37.888042976Z caller=module_service.go:120 msg="module stopped" module=querier
Jan 21 22:08:37 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:37.888091887Z caller=module_service.go:120 msg="module stopped" module=ingester-querier
Jan 21 22:08:37 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:37.888310401Z caller=table_manager.go:77 index-store=tsdb-2024-05-30 msg="stopping table manager"
Jan 21 22:08:37 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:37.888328024Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 21 22:08:37 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:37.888343062Z caller=module_service.go:120 msg="module stopped" module=store
Jan 21 22:08:38 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:38.38750736Z caller=module_service.go:120 msg="module stopped" module=query-frontend
Jan 21 22:08:38 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:38.387602827Z caller=module_service.go:120 msg="module stopped" module=query-frontend-tripperware
Jan 21 22:08:38 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:38.387630345Z caller=module_service.go:120 msg="module stopped" module=query-scheduler
Jan 21 22:08:38 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:38.387661183Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=scheduler
Jan 21 22:08:38 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:38.387752788Z caller=module_service.go:120 msg="module stopped" module=cache-generation-loader
Jan 21 22:08:38 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:38.387809489Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=scheduler
Jan 21 22:08:38 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:38.387848241Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=scheduler
Jan 21 22:08:38 debian-instance loki[5715]: level=info ts=2025-01-21T22:08:38.387876332Z caller=module_service.go:120 msg="module stopped" module=query-scheduler-ring
Jan 21 22:09:10 debian-instance loki[5715]: level=info ts=2025-01-21T22:09:10.430063011Z caller=module_service.go:120 msg="module stopped" module=analytics
Jan 21 22:09:10 debian-instance loki[5715]: level=info ts=2025-01-21T22:09:10.44216696Z caller=module_service.go:120 msg="module stopped" module=ring
Jan 21 22:09:10 debian-instance loki[5715]: level=info ts=2025-01-21T22:09:10.442202516Z caller=module_service.go:120 msg="module stopped" module=memberlist-kv
Jan 21 22:09:10 debian-instance loki[5715]: level=info ts=2025-01-21T22:09:10.442540957Z caller=modules.go:1917 msg="server stopped"
Jan 21 22:09:10 debian-instance loki[5715]: level=info ts=2025-01-21T22:09:10.442554593Z caller=module_service.go:120 msg="module stopped" module=server
Jan 21 22:09:10 debian-instance loki[5715]: level=info ts=2025-01-21T22:09:10.442565162Z caller=loki.go:542 msg="Loki stopped" running_time=40.041642588s
Jan 21 22:09:10 debian-instance systemd[1]: loki.service: Deactivated successfully.
Jan 21 22:09:10 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 21 22:09:10 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.507694814Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.507933649Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.510207205Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.515251955Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.515492453Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.813µs distinct_users_len=0 distinct_users=
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.51551731Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.515835242Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.516276706Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.516363878Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.520540135Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.522635583Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.525180364Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.525240369Z caller=module_service.go:82 msg=starting module=server
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.525421854Z caller=module_service.go:82 msg=starting module=memberlist-kv
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.525460837Z caller=module_service.go:82 msg=starting module=store
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.525474953Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.525577578Z caller=module_service.go:82 msg=starting module=ring
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.525573868Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.525613816Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.525650995Z caller=module_service.go:82 msg=starting module=analytics
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.525669256Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=scheduler
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.525677832Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.526079771Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.526092325Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.526129875Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.526163487Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.526177463Z caller=module_service.go:82 msg=starting module=ingester-querier
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.526198045Z caller=module_service.go:82 msg=starting module=compactor
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.526202089Z caller=module_service.go:82 msg=starting module=ruler
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.526214112Z caller=ruler.go:533 msg="ruler up and running"
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.526250974Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.526285605Z caller=module_service.go:82 msg=starting module=ingester
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.52629912Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.526315494Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=compactor
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.526322978Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.526331641Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.526383878Z caller=module_service.go:82 msg=starting module=distributor
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.526410652Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Jan 21 22:09:10 debian-instance loki[6348]: level=error ts=2025-01-21T22:09:10.526412251Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.526416883Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.526449534Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.526456093Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=debian-instance ring=distributor
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.526494304Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=196.456µs errors=false
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.526503491Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.526646498Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=348.409µs errors=false
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.526658851Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.526666014Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=367.746µs
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.526697143Z caller=wal.go:156 msg=started component=wal
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.527037507Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.527067373Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.527111094Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.52717329Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=10.346391927s
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.641384253Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.641482472Z caller=module_service.go:82 msg=starting module=query-scheduler
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.641708113Z caller=module_service.go:82 msg=starting module=querier
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.641746475Z caller=module_service.go:82 msg=starting module=query-frontend
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.655523096Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Jan 21 22:09:10 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:10.655586725Z caller=loki.go:542 msg="Loki started" startup_time=160.761761ms
Jan 21 22:09:13 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:13.64185732Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Jan 21 22:09:13 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:13.641876167Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Jan 21 22:09:15 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:15.656558445Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Jan 21 22:09:15 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:15.656598881Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Jan 21 22:09:20 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:20.641997574Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Jan 21 22:09:40 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:40.52726911Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Jan 21 22:09:40 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:40.527291713Z caller=recalculate_owned_streams.go:63 msg="detected ring changes, re-evaluating streams ownership"
Jan 21 22:09:40 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:40.527302523Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Jan 21 22:09:54 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:53.949050211Z caller=roundtrip.go:359 org_id=fake traceID=1220ea8ba45bce06 msg="executing query" type=range query="{job=\"loki.source.journal.read\"}" start=2025-01-21T22:04:53.948146713Z end=2025-01-21T22:09:53.948146713Z start_delta=5m0.000901885s end_delta=902.025µs length=5m0s step=1000 query_hash=1494052604
Jan 21 22:09:54 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:53.949824712Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=false table=index_20109 wait_for_lock=761ns
Jan 21 22:09:54 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:53.949846643Z caller=table_manager.go:204 index-store=tsdb-2024-05-30 msg="downloading all files for table" table=index_20109
Jan 21 22:09:54 debian-instance loki[6348]: ts=2025-01-21T22:09:53.950143179Z caller=spanlogger.go:111 table-name=index_20109 user=fake caller=log.go:168 level=info msg="init index set" duration=155.991µs success=true
Jan 21 22:09:54 debian-instance loki[6348]: ts=2025-01-21T22:09:53.950148536Z caller=spanlogger.go:111 table-name=index_20109 user-id=fake user=fake caller=log.go:168 level=info msg="init index set" duration=92.453µs success=true
Jan 21 22:09:54 debian-instance loki[6348]: ts=2025-01-21T22:09:53.950163407Z caller=spanlogger.go:111 table-name=index_20109 user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=155.991µs
Jan 21 22:09:54 debian-instance loki[6348]: ts=2025-01-21T22:09:53.950172344Z caller=spanlogger.go:111 table-name=index_20109 user-id=fake user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=92.453µs
Jan 21 22:09:54 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:53.950449597Z caller=metrics.go:409 org_id=fake traceID=1220ea8ba45bce06 latency=fast query_type=stats start=2025-01-21T22:04:23Z end=2025-01-21T22:09:53Z start_delta=5m30.950447784s end_delta=950.447994ms length=5m30s duration=717.268µs status=200 query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 total_entries=1
Jan 21 22:09:54 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:53.951871379Z caller=engine.go:263 component=querier org_id=fake traceID=1220ea8ba45bce06 msg="executing query" query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 type=range length=5m0s step=1s
Jan 21 22:09:54 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:53.953758351Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20109 wait_for_lock=851ns
Jan 21 22:09:54 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:53.954079797Z caller=metrics.go:237 component=querier org_id=fake traceID=1220ea8ba45bce06 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.005919258s end_delta=5.919398ms step=1s duration=2.157543ms status=200 limit=2 returned_lines=2 throughput=58MB total_bytes=124kB total_bytes_structured_metadata=9.1kB lines_per_second=527915 total_lines=1139 post_filter_lines=1139 total_entries=2 store_chunks_download_time=0s queue_time=22.582µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=112.667µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=124kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1139 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 21 22:09:54 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:53.955138902Z caller=metrics.go:237 component=frontend org_id=fake traceID=1220ea8ba45bce06 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.006984445s end_delta=6.984585ms step=1s duration=5.963818ms status=200 limit=2 returned_lines=0 throughput=21MB total_bytes=124kB total_bytes_structured_metadata=9.1kB lines_per_second=190985 total_lines=1139 post_filter_lines=1139 total_entries=2 store_chunks_download_time=0s queue_time=23µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=112.667µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=124kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1139 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 21 22:09:54 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:54.698756531Z caller=roundtrip.go:359 org_id=fake traceID=208a72e7fda8c61a msg="executing query" type=range query="{job=~\"loki.*|systemd-journal|alloy.*\"}" start=2025-01-21T22:04:54Z end=2025-01-21T22:09:54.697667273Z start_delta=5m0.698754377s end_delta=1.087324ms length=5m0.697667273s step=1000 query_hash=678938088
Jan 21 22:09:54 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:54.699417684Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20109 wait_for_lock=1.653µs
Jan 21 22:09:54 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:54.699572282Z caller=metrics.go:409 org_id=fake traceID=208a72e7fda8c61a latency=fast query_type=stats start=2025-01-21T22:04:24Z end=2025-01-21T22:09:54Z start_delta=5m30.699570609s end_delta=699.570789ms length=5m30s duration=280.784µs status=200 query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 total_entries=1
Jan 21 22:09:54 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:54.700299392Z caller=engine.go:263 component=querier org_id=fake traceID=208a72e7fda8c61a msg="executing query" query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 type=range length=5m0.697667273s step=1s
Jan 21 22:09:54 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:54.702172361Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20109 wait_for_lock=862ns
Jan 21 22:09:54 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:54.702430155Z caller=metrics.go:237 component=querier org_id=fake traceID=208a72e7fda8c61a latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m0.697667273s start_delta=5m0.702421208s end_delta=4.754056ms step=1s duration=2.093003ms status=200 limit=10 returned_lines=10 throughput=63MB total_bytes=131kB total_bytes_structured_metadata=9.2kB lines_per_second=551838 total_lines=1155 post_filter_lines=1155 total_entries=10 store_chunks_download_time=0s queue_time=36.772µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=106.392µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=131kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1155 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 21 22:09:54 debian-instance loki[6348]: level=info ts=2025-01-21T22:09:54.703004576Z caller=metrics.go:237 component=frontend org_id=fake traceID=208a72e7fda8c61a latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m0.697667273s start_delta=5m0.702995529s end_delta=5.328376ms step=1s duration=4.0949ms status=200 limit=10 returned_lines=0 throughput=32MB total_bytes=131kB total_bytes_structured_metadata=9.2kB lines_per_second=282058 total_lines=1155 post_filter_lines=1155 total_entries=10 store_chunks_download_time=0s queue_time=37µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=106.392µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=131kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1155 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
```
</details>

<details>
<summary><b>ALLOY Logs</b></summary>

```
Jan 21 22:09:11 debian-instance systemd[1]: Started alloy.service - Vendor-agnostic OpenTelemetry Collector distribution with programmable pipelines.
Jan 21 22:09:11 debian-instance alloy[6436]: ts=2025-01-21T22:09:11.293114676Z level=info "boringcrypto enabled"=false
Jan 21 22:09:11 debian-instance alloy[6436]: ts=2025-01-21T22:09:11.289860308Z level=info source=/go/pkg/mod/github.com/!kim!machine!gun/automemlimit@v0.6.0/memlimit/memlimit.go:170 msg="memory is not limited, skipping: %v" package=github.com/KimMachineGun/automemlimit/memlimit !BADKEY="memory is not limited"
Jan 21 22:09:11 debian-instance alloy[6436]: ts=2025-01-21T22:09:11.293182733Z level=info msg="no peer discovery configured: both join and discover peers are empty" service=cluster
Jan 21 22:09:11 debian-instance alloy[6436]: ts=2025-01-21T22:09:11.293191079Z level=info msg="starting complete graph evaluation" controller_path=/ controller_id="" trace_id=fbf7de677f6346ad3a8864695fa04cda
Jan 21 22:09:11 debian-instance alloy[6436]: ts=2025-01-21T22:09:11.29320258Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=fbf7de677f6346ad3a8864695fa04cda node_id=tracing duration=5.07µs
Jan 21 22:09:11 debian-instance alloy[6436]: ts=2025-01-21T22:09:11.293212058Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=fbf7de677f6346ad3a8864695fa04cda node_id=remotecfg duration=44.383µs
Jan 21 22:09:11 debian-instance alloy[6436]: ts=2025-01-21T22:09:11.293220534Z level=info msg="applying non-TLS config to HTTP server" service=http
Jan 21 22:09:11 debian-instance alloy[6436]: ts=2025-01-21T22:09:11.293227026Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=fbf7de677f6346ad3a8864695fa04cda node_id=http duration=6.442µs
Jan 21 22:09:11 debian-instance alloy[6436]: ts=2025-01-21T22:09:11.293235902Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=fbf7de677f6346ad3a8864695fa04cda node_id=cluster duration=691ns
Jan 21 22:09:11 debian-instance alloy[6436]: ts=2025-01-21T22:09:11.293244027Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=fbf7de677f6346ad3a8864695fa04cda node_id=livedebugging duration=4.208µs
Jan 21 22:09:11 debian-instance alloy[6436]: ts=2025-01-21T22:09:11.293253074Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=fbf7de677f6346ad3a8864695fa04cda node_id=ui duration=531ns
Jan 21 22:09:11 debian-instance alloy[6436]: ts=2025-01-21T22:09:11.29326149Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=fbf7de677f6346ad3a8864695fa04cda node_id=loki.write.localhost duration=670.53µs
Jan 21 22:09:11 debian-instance alloy[6436]: ts=2025-01-21T22:09:11.293270376Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=fbf7de677f6346ad3a8864695fa04cda node_id=loki.relabel.journal duration=215.882µs
Jan 21 22:09:11 debian-instance alloy[6436]: ts=2025-01-21T22:09:11.293281648Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=fbf7de677f6346ad3a8864695fa04cda node_id=loki.source.journal.read duration=1.393618ms
Jan 21 22:09:11 debian-instance alloy[6436]: ts=2025-01-21T22:09:11.293292067Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=fbf7de677f6346ad3a8864695fa04cda node_id=logging duration=204.171µs
Jan 21 22:09:11 debian-instance alloy[6436]: ts=2025-01-21T22:09:11.293310441Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=fbf7de677f6346ad3a8864695fa04cda node_id=otel duration=6.051µs
Jan 21 22:09:11 debian-instance alloy[6436]: ts=2025-01-21T22:09:11.29333104Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=fbf7de677f6346ad3a8864695fa04cda node_id=labelstore duration=8.596µs
Jan 21 22:09:11 debian-instance alloy[6436]: ts=2025-01-21T22:09:11.293344815Z level=info msg="finished complete graph evaluation" controller_path=/ controller_id="" trace_id=fbf7de677f6346ad3a8864695fa04cda duration=2.71927ms
Jan 21 22:09:11 debian-instance alloy[6436]: ts=2025-01-21T22:09:11.293784756Z level=info msg="scheduling loaded components and services"
Jan 21 22:09:11 debian-instance alloy[6436]: ts=2025-01-21T22:09:11.294292149Z level=info msg="starting cluster node" service=cluster peers_count=0 peers="" advertise_addr=127.0.0.1:12345
Jan 21 22:09:11 debian-instance alloy[6436]: ts=2025-01-21T22:09:11.294524091Z level=info msg="peers changed" service=cluster peers_count=1 peers=debian-instance
Jan 21 22:09:11 debian-instance alloy[6436]: ts=2025-01-21T22:09:11.294584507Z level=info msg="now listening for http traffic" service=http addr=0.0.0.0:12345
```
</details>


## Process Information

<details>
<summary><b>INFLUXD Processes</b></summary>

```
COMMAND  PID     USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
influxd 6183 influxdb  cwd       DIR               0,57      4096 227654 /
influxd 6183 influxdb  rtd       DIR               0,57      4096 227654 /
influxd 6183 influxdb  txt       REG               0,57 121321064 206220 /usr/bin/influxd
influxd 6183 influxdb  mem       REG               0,57   4194304 658675 /var/lib/influxdb/engine/data/02a5fd0c7874dee2/_series/07/0000
influxd 6183 influxdb  mem       REG               0,57   4194304 658674 /var/lib/influxdb/engine/data/02a5fd0c7874dee2/_series/06/0000
influxd 6183 influxdb  mem       REG               0,57   4194304 658673 /var/lib/influxdb/engine/data/02a5fd0c7874dee2/_series/05/0000
influxd 6183 influxdb  mem       REG               0,57   4194304 658672 /var/lib/influxdb/engine/data/02a5fd0c7874dee2/_series/04/0000
influxd 6183 influxdb  mem       REG               0,57   4194304 658671 /var/lib/influxdb/engine/data/02a5fd0c7874dee2/_series/03/0000
influxd 6183 influxdb  mem       REG               0,57   4194304 658664 /var/lib/influxdb/engine/data/02a5fd0c7874dee2/_series/02/0000
influxd 6183 influxdb  mem       REG               0,57   4194304 658663 /var/lib/influxdb/engine/data/02a5fd0c7874dee2/_series/01/0000
influxd 6183 influxdb  mem       REG               0,57   4194304 658656 /var/lib/influxdb/engine/data/02a5fd0c7874dee2/_series/00/0000
influxd 6183 influxdb  mem-W     REG               0,57    131072 658586 /var/lib/influxdb/influxd.bolt
influxd 6183 influxdb    0r      CHR                1,3       0t0     56 /dev/null
influxd 6183 influxdb    1u     unix 0xffff9210353d50c0       0t0  91649 type=STREAM (CONNECTED)
influxd 6183 influxdb    2u     unix 0xffff9210353d50c0       0t0  91649 type=STREAM (CONNECTED)
influxd 6183 influxdb    3uW     REG               0,57    131072 658586 /var/lib/influxdb/influxd.bolt
influxd 6183 influxdb    4u  a_inode               0,14         0  12422 [eventpoll:5,8,9]
influxd 6183 influxdb    5r     FIFO               0,13       0t0  91025 pipe
influxd 6183 influxdb    6w     FIFO               0,13       0t0  91025 pipe
influxd 6183 influxdb    7u      REG               0,57    122880 658598 /var/lib/influxdb/influxd.sqlite
influxd 6183 influxdb    8u     IPv6              91031       0t0    TCP *:8086 (LISTEN)
influxd 6183 influxdb    9u     IPv6              92857       0t0    TCP localhost:8086->localhost:59768 (ESTABLISHED)
influxd 6183 influxdb   10w      REG               0,57   4194304 658656 /var/lib/influxdb/engine/data/02a5fd0c7874dee2/_series/00/0000
influxd 6183 influxdb   11w      REG               0,57   4194304 658663 /var/lib/influxdb/engine/data/02a5fd0c7874dee2/_series/01/0000
influxd 6183 influxdb   12w      REG               0,57   4194304 658664 /var/lib/influxdb/engine/data/02a5fd0c7874dee2/_series/02/0000
influxd 6183 influxdb   13w      REG               0,57   4194304 658671 /var/lib/influxdb/engine/data/02a5fd0c7874dee2/_series/03/0000
influxd 6183 influxdb   14w      REG               0,57   4194304 658672 /var/lib/influxdb/engine/data/02a5fd0c7874dee2/_series/04/0000
influxd 6183 influxdb   15w      REG               0,57   4194304 658673 /var/lib/influxdb/engine/data/02a5fd0c7874dee2/_series/05/0000
influxd 6183 influxdb   16w      REG               0,57   4194304 658674 /var/lib/influxdb/engine/data/02a5fd0c7874dee2/_series/06/0000
influxd 6183 influxdb   17w      REG               0,57   4194304 658675 /var/lib/influxdb/engine/data/02a5fd0c7874dee2/_series/07/0000
influxd 6183 influxdb   18w      REG               0,57        45 658676 /var/lib/influxdb/engine/data/02a5fd0c7874dee2/autogen/1/index/3/L0-00000001.tsl
influxd 6183 influxdb   19w      REG               0,57       117 658677 /var/lib/influxdb/engine/data/02a5fd0c7874dee2/autogen/1/index/1/L0-00000001.tsl
influxd 6183 influxdb   20w      REG               0,57        36 658678 /var/lib/influxdb/engine/data/02a5fd0c7874dee2/autogen/1/index/2/L0-00000001.tsl
influxd 6183 influxdb   21w      REG               0,57        90 658679 /var/lib/influxdb/engine/data/02a5fd0c7874dee2/autogen/1/index/0/L0-00000001.tsl
influxd 6183 influxdb   22w      REG               0,57       126 658684 /var/lib/influxdb/engine/data/02a5fd0c7874dee2/autogen/1/index/5/L0-00000001.tsl
influxd 6183 influxdb   23w      REG               0,57        90 658685 /var/lib/influxdb/engine/data/02a5fd0c7874dee2/autogen/1/index/4/L0-00000001.tsl
influxd 6183 influxdb   24u      REG               0,57     75362 658693 /var/lib/influxdb/engine/wal/02a5fd0c7874dee2/autogen/1/_00001.wal
influxd 6183 influxdb   26w      REG               0,57        90 658688 /var/lib/influxdb/engine/data/02a5fd0c7874dee2/autogen/1/index/6/L0-00000001.tsl
influxd 6183 influxdb   27w      REG               0,57        45 658689 /var/lib/influxdb/engine/data/02a5fd0c7874dee2/autogen/1/index/7/L0-00000001.tsl
```
</details>

<details>
<summary><b>TELEGRAF Processes</b></summary>

```
COMMAND   PID     USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
telegraf 6268 telegraf  cwd       DIR               0,57      4096 227654 /
telegraf 6268 telegraf  rtd       DIR               0,57      4096 227654 /
telegraf 6268 telegraf  txt       REG               0,57 277479576 205899 /usr/bin/telegraf
telegraf 6268 telegraf    0r      CHR                1,3       0t0     56 /dev/null
telegraf 6268 telegraf    1u     unix 0xffff920fe0a3f2c0       0t0  92628 type=STREAM (CONNECTED)
telegraf 6268 telegraf    2u     unix 0xffff920fe0a3f2c0       0t0  92628 type=STREAM (CONNECTED)
telegraf 6268 telegraf    3u     unix 0xffff921042f8c840       0t0  93454 type=DGRAM (CONNECTED)
telegraf 6268 telegraf    4u  a_inode               0,14         0  12422 [eventpoll:3,5,15]
telegraf 6268 telegraf    5u  a_inode               0,14         0  12422 [eventfd:31]
telegraf 6268 telegraf    6u  a_inode               0,14         0  12422 [pidfd:1]
telegraf 6268 telegraf    7u  a_inode               0,14         0  12422 [pidfd:28]
telegraf 6268 telegraf    8u  a_inode               0,14         0  12422 [pidfd]
telegraf 6268 telegraf    9u  a_inode               0,14         0  12422 [pidfd:6183]
telegraf 6268 telegraf   10u  a_inode               0,14         0  12422 [pidfd]
telegraf 6268 telegraf   11u  a_inode               0,14         0  12422 [pidfd]
telegraf 6268 telegraf   12u  a_inode               0,14         0  12422 [pidfd]
telegraf 6268 telegraf   13u  a_inode               0,14         0  12422 [pidfd]
telegraf 6268 telegraf   14u  a_inode               0,14         0  12422 [pidfd:6268]
telegraf 6268 telegraf   15u     IPv4              91981       0t0    TCP localhost:59768->localhost:8086 (ESTABLISHED)
```
</details>

<details>
<summary><b>LOKI Processes</b></summary>

```
COMMAND  PID USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
loki    6348 loki  cwd       DIR               0,57      4096 227654 /
loki    6348 loki  rtd       DIR               0,57      4096 227654 /
loki    6348 loki  txt       REG               0,57 102408344 206178 /usr/bin/loki
loki    6348 loki    0r      CHR                1,3       0t0     56 /dev/null
loki    6348 loki    1u     unix 0xffff9210435f9dc0       0t0  94890 type=STREAM (CONNECTED)
loki    6348 loki    2u     unix 0xffff9210435f9dc0       0t0  94890 type=STREAM (CONNECTED)
loki    6348 loki    3u     unix 0xffff9210353d3fc0       0t0  92160 @00017 type=DGRAM (UNCONNECTED)
loki    6348 loki    4u  a_inode               0,14         0  12422 [eventpoll:3,5,6,7,8,9,10,13,14,15,16,17,18,19,20,21,22,25,26,27,28]
loki    6348 loki    5u  a_inode               0,14         0  12422 [eventfd:30]
loki    6348 loki    6u     IPv4              93050       0t0    UDP localhost:60260->localhost:6831 
loki    6348 loki    7u     unix 0xffff9210353d2640       0t0  95234 type=DGRAM (CONNECTED)
loki    6348 loki    8u     IPv6              95365       0t0    TCP *:3100 (LISTEN)
loki    6348 loki    9u     IPv6              95366       0t0    TCP *:9095 (LISTEN)
loki    6348 loki   10u     IPv4              93789       0t0    TCP localhost:45852->localhost:9095 (ESTABLISHED)
loki    6348 loki   11w      REG                8,1         0 658694 /tmp/loki/tsdb-shipper-active/wal/filesystem_2024-05-30/1737497350/00000000
loki    6348 loki   12w      REG                8,1    163025 658695 /tmp/loki/wal/00000001
loki    6348 loki   13u     IPv6              93089       0t0    TCP localhost:9095->localhost:45852 (ESTABLISHED)
loki    6348 loki   14u     IPv4              96303       0t0    TCP localhost:45856->localhost:9095 (ESTABLISHED)
loki    6348 loki   15u     IPv6              93937       0t0    TCP localhost:9095->localhost:45856 (ESTABLISHED)
loki    6348 loki   16u     IPv6              97396       0t0    TCP localhost:3100->localhost:56516 (ESTABLISHED)
loki    6348 loki   17u     IPv4              97398       0t0    TCP localhost:45858->localhost:9095 (ESTABLISHED)
loki    6348 loki   18u     IPv6              95692       0t0    TCP localhost:9095->localhost:45858 (ESTABLISHED)
loki    6348 loki   19u     IPv4              95868       0t0    TCP localhost:34320->localhost:9095 (ESTABLISHED)
loki    6348 loki   20u     IPv6              97567       0t0    TCP localhost:9095->localhost:34320 (ESTABLISHED)
loki    6348 loki   21u     IPv4              99536       0t0    TCP localhost:34332->localhost:9095 (ESTABLISHED)
loki    6348 loki   22u     IPv6              98603       0t0    TCP localhost:9095->localhost:34332 (ESTABLISHED)
loki    6348 loki   23u  a_inode               0,14         0  12422 [pidfd:6348]
loki    6348 loki   25u     IPv4             125680       0t0    TCP debian-instance:47072->debian-instance:9095 (ESTABLISHED)
loki    6348 loki   26u     IPv6             128368       0t0    TCP debian-instance:9095->debian-instance:47072 (ESTABLISHED)
loki    6348 loki   27u     IPv4             126854       0t0    TCP localhost:33444->localhost:9095 (ESTABLISHED)
loki    6348 loki   28u     IPv6             125681       0t0    TCP localhost:9095->localhost:33444 (ESTABLISHED)
```
</details>

<details>
<summary><b>ALLOY Processes</b></summary>

```
COMMAND  PID  USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
alloy   6436 alloy  cwd       DIR               0,57      4096 678759 /var/lib/alloy
alloy   6436 alloy  rtd       DIR               0,57      4096 227654 /
alloy   6436 alloy  txt       REG               0,57 303806752 205928 /usr/bin/alloy
alloy   6436 alloy  mem       REG               0,57   8388608 205868 /var/log/journal/a14692cc648f4924a797ab98a26a3656/system.journal
alloy   6436 alloy  mem       REG               0,57    763816 543349 /usr/lib/x86_64-linux-gnu/libzstd.so.1.5.4
alloy   6436 alloy  mem       REG               0,57   1332480 543272 /usr/lib/x86_64-linux-gnu/libgcrypt.so.20.4.1
alloy   6436 alloy  mem       REG               0,57    157768 543278 /usr/lib/x86_64-linux-gnu/libgpg-error.so.0.33.1
alloy   6436 alloy  mem       REG               0,57    149952 543284 /usr/lib/x86_64-linux-gnu/liblz4.so.1.9.4
alloy   6436 alloy  mem       REG               0,57    190456 543286 /usr/lib/x86_64-linux-gnu/liblzma.so.5.4.1
alloy   6436 alloy  mem       REG               0,57     47288 543253 /usr/lib/x86_64-linux-gnu/libcap.so.2.66
alloy   6436 alloy  mem       REG               0,57    844736 543329 /usr/lib/x86_64-linux-gnu/libsystemd.so.0.35.0
alloy   6436 alloy  mem       REG               0,57   1922136 543097 /usr/lib/x86_64-linux-gnu/libc.so.6
alloy   6436 alloy  mem       REG               0,57     14480 543261 /usr/lib/x86_64-linux-gnu/libdl.so.2
alloy   6436 alloy  mem       REG               0,57     14480 543314 /usr/lib/x86_64-linux-gnu/libpthread.so.0
alloy   6436 alloy  mem       REG               0,57    210904 543242 /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2
alloy   6436 alloy    0r      CHR                1,3       0t0     56 /dev/null
alloy   6436 alloy    1u     unix 0xffff9210435fdd80       0t0  95117 type=STREAM (CONNECTED)
alloy   6436 alloy    2u     unix 0xffff9210435fdd80       0t0  95117 type=STREAM (CONNECTED)
alloy   6436 alloy    3u     IPv6              96300       0t0    TCP *:12345 (LISTEN)
alloy   6436 alloy    4u  a_inode               0,14         0  12422 [eventpoll:3,5,9]
alloy   6436 alloy    5r     FIFO               0,13       0t0  96285 pipe
alloy   6436 alloy    6w     FIFO               0,13       0t0  96285 pipe
alloy   6436 alloy    7r  a_inode               0,14         0  12422 inotify
alloy   6436 alloy    8r      REG               0,57   8388608 205868 /var/log/journal/a14692cc648f4924a797ab98a26a3656/system.journal
alloy   6436 alloy    9u     IPv4              94180       0t0    TCP localhost:56516->localhost:3100 (ESTABLISHED)
```
</details>

