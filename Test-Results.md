# Test Results: 2025-01-20T01:52:16Z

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
Jan 20 01:50:12 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 01:50:14 debian-instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 20 01:50:14 debian-instance influxd-systemd-start.sh[2263]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 01:50:14 debian-instance influxd-systemd-start.sh[2262]: ts=2025-01-20T01:50:14.331295Z lvl=info msg="Welcome to InfluxDB" log_id=0uCMIXEl000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Jan 20 01:50:14 debian-instance influxd-systemd-start.sh[2262]: ts=2025-01-20T01:50:14.333761Z lvl=info msg="Resources opened" log_id=0uCMIXEl000 service=bolt path=/var/lib/influxdb/influxd.bolt
Jan 20 01:50:14 debian-instance influxd-systemd-start.sh[2262]: ts=2025-01-20T01:50:14.333830Z lvl=info msg="Resources opened" log_id=0uCMIXEl000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Jan 20 01:50:14 debian-instance influxd-systemd-start.sh[2262]: ts=2025-01-20T01:50:14.334165Z lvl=info msg="Bringing up metadata migrations" log_id=0uCMIXEl000 service="KV migrations" migration_count=20
Jan 20 01:50:14 debian-instance influxd-systemd-start.sh[2277]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 01:50:14 debian-instance influxd-systemd-start.sh[2262]: ts=2025-01-20T01:50:14.361649Z lvl=info msg="Bringing up metadata migrations" log_id=0uCMIXEl000 service="SQL migrations" migration_count=8
Jan 20 01:50:14 debian-instance influxd-systemd-start.sh[2262]: ts=2025-01-20T01:50:14.386949Z lvl=info msg="Using data dir" log_id=0uCMIXEl000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Jan 20 01:50:14 debian-instance influxd-systemd-start.sh[2262]: ts=2025-01-20T01:50:14.387133Z lvl=info msg="Compaction settings" log_id=0uCMIXEl000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Jan 20 01:50:14 debian-instance influxd-systemd-start.sh[2262]: ts=2025-01-20T01:50:14.387152Z lvl=info msg="Open store (start)" log_id=0uCMIXEl000 service=storage-engine service=store op_name=tsdb_open op_event=start
Jan 20 01:50:14 debian-instance influxd-systemd-start.sh[2262]: ts=2025-01-20T01:50:14.387203Z lvl=info msg="Open store (end)" log_id=0uCMIXEl000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.052ms
Jan 20 01:50:14 debian-instance influxd-systemd-start.sh[2262]: ts=2025-01-20T01:50:14.387230Z lvl=info msg="Starting retention policy enforcement service" log_id=0uCMIXEl000 service=retention check_interval=30m
Jan 20 01:50:14 debian-instance influxd-systemd-start.sh[2262]: ts=2025-01-20T01:50:14.387240Z lvl=info msg="Starting precreation service" log_id=0uCMIXEl000 service=shard-precreation check_interval=10m advance_period=30m
Jan 20 01:50:14 debian-instance influxd-systemd-start.sh[2262]: ts=2025-01-20T01:50:14.388202Z lvl=info msg="Starting query controller" log_id=0uCMIXEl000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Jan 20 01:50:14 debian-instance influxd-systemd-start.sh[2262]: ts=2025-01-20T01:50:14.389769Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0uCMIXEl000 max_select_point=0 max_select_series=0 max_select_buckets=0
Jan 20 01:50:14 debian-instance influxd-systemd-start.sh[2262]: ts=2025-01-20T01:50:14.393170Z lvl=info msg=Listening log_id=0uCMIXEl000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Jan 20 01:50:14 debian-instance influxd-systemd-start.sh[2288]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 01:50:14 debian-instance influxd-systemd-start.sh[2261]: InfluxDB started
Jan 20 01:50:14 debian-instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 20 01:50:40 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 01:50:40 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 01:50:55 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 01:50:55 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 01:50:55 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 01:50:56 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 01:51:07 debian-instance systemd[1]: Stopping influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 20 01:51:07 debian-instance systemd[1]: influxdb.service: Deactivated successfully.
Jan 20 01:51:07 debian-instance systemd[1]: Stopped influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 20 01:51:07 debian-instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 20 01:51:07 debian-instance influxd-systemd-start.sh[6186]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 01:51:07 debian-instance influxd-systemd-start.sh[6185]: ts=2025-01-20T01:51:07.743159Z lvl=info msg="Welcome to InfluxDB" log_id=0uCMLmsW000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Jan 20 01:51:07 debian-instance influxd-systemd-start.sh[6185]: ts=2025-01-20T01:51:07.744104Z lvl=info msg="Resources opened" log_id=0uCMLmsW000 service=bolt path=/var/lib/influxdb/influxd.bolt
Jan 20 01:51:07 debian-instance influxd-systemd-start.sh[6185]: ts=2025-01-20T01:51:07.744198Z lvl=info msg="Resources opened" log_id=0uCMLmsW000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Jan 20 01:51:07 debian-instance influxd-systemd-start.sh[6185]: ts=2025-01-20T01:51:07.746314Z lvl=info msg="Checking InfluxDB metadata for prior version." log_id=0uCMLmsW000 bolt_path=/var/lib/influxdb/influxd.bolt
Jan 20 01:51:07 debian-instance influxd-systemd-start.sh[6185]: ts=2025-01-20T01:51:07.746448Z lvl=info msg="Using data dir" log_id=0uCMLmsW000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Jan 20 01:51:07 debian-instance influxd-systemd-start.sh[6185]: ts=2025-01-20T01:51:07.746475Z lvl=info msg="Compaction settings" log_id=0uCMLmsW000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Jan 20 01:51:07 debian-instance influxd-systemd-start.sh[6185]: ts=2025-01-20T01:51:07.746486Z lvl=info msg="Open store (start)" log_id=0uCMLmsW000 service=storage-engine service=store op_name=tsdb_open op_event=start
Jan 20 01:51:07 debian-instance influxd-systemd-start.sh[6185]: ts=2025-01-20T01:51:07.746552Z lvl=info msg="Open store (end)" log_id=0uCMLmsW000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.067ms
Jan 20 01:51:07 debian-instance influxd-systemd-start.sh[6185]: ts=2025-01-20T01:51:07.746593Z lvl=info msg="Starting retention policy enforcement service" log_id=0uCMLmsW000 service=retention check_interval=30m
Jan 20 01:51:07 debian-instance influxd-systemd-start.sh[6185]: ts=2025-01-20T01:51:07.746616Z lvl=info msg="Starting precreation service" log_id=0uCMLmsW000 service=shard-precreation check_interval=10m advance_period=30m
Jan 20 01:51:07 debian-instance influxd-systemd-start.sh[6185]: ts=2025-01-20T01:51:07.747146Z lvl=info msg="Starting query controller" log_id=0uCMLmsW000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Jan 20 01:51:07 debian-instance influxd-systemd-start.sh[6185]: ts=2025-01-20T01:51:07.748696Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0uCMLmsW000 max_select_point=0 max_select_series=0 max_select_buckets=0
Jan 20 01:51:07 debian-instance influxd-systemd-start.sh[6185]: ts=2025-01-20T01:51:07.751865Z lvl=info msg=Listening log_id=0uCMLmsW000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Jan 20 01:51:07 debian-instance influxd-systemd-start.sh[6200]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 01:51:07 debian-instance influxd-systemd-start.sh[6211]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 20 01:51:07 debian-instance influxd-systemd-start.sh[6184]: InfluxDB started
Jan 20 01:51:07 debian-instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 20 01:51:08 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 01:51:18 debian-instance influxd-systemd-start.sh[6185]: ts=2025-01-20T01:51:18.401159Z lvl=info msg="index opened with 8 partitions" log_id=0uCMLmsW000 service=storage-engine index=tsi
Jan 20 01:51:18 debian-instance influxd-systemd-start.sh[6185]: ts=2025-01-20T01:51:18.401487Z lvl=info msg="loading changes (start)" log_id=0uCMLmsW000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/bec1745b7faea74d/autogen/1/fields.idxl op_event=start
Jan 20 01:51:18 debian-instance influxd-systemd-start.sh[6185]: ts=2025-01-20T01:51:18.401532Z lvl=info msg="loading changes (end)" log_id=0uCMLmsW000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/bec1745b7faea74d/autogen/1/fields.idxl op_event=end op_elapsed=0.048ms
Jan 20 01:51:18 debian-instance influxd-systemd-start.sh[6185]: ts=2025-01-20T01:51:18.401704Z lvl=info msg="Reindexing TSM data" log_id=0uCMLmsW000 service=storage-engine engine=tsm1 db_shard_id=1
Jan 20 01:51:18 debian-instance influxd-systemd-start.sh[6185]: ts=2025-01-20T01:51:18.401712Z lvl=info msg="Reindexing WAL data" log_id=0uCMLmsW000 service=storage-engine engine=tsm1 db_shard_id=1
Jan 20 01:51:18 debian-instance influxd-systemd-start.sh[6185]: ts=2025-01-20T01:51:18.407852Z lvl=info msg="saving field index changes (start)" log_id=0uCMLmsW000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 20 01:51:18 debian-instance influxd-systemd-start.sh[6185]: ts=2025-01-20T01:51:18.408675Z lvl=info msg="saving field index changes (end)" log_id=0uCMLmsW000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.834ms
Jan 20 01:51:28 debian-instance influxd-systemd-start.sh[6185]: ts=2025-01-20T01:51:28.385376Z lvl=info msg="saving field index changes (start)" log_id=0uCMLmsW000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 20 01:51:28 debian-instance influxd-systemd-start.sh[6185]: ts=2025-01-20T01:51:28.385968Z lvl=info msg="saving field index changes (end)" log_id=0uCMLmsW000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.597ms
Jan 20 01:51:38 debian-instance influxd-systemd-start.sh[6185]: ts=2025-01-20T01:51:38.383782Z lvl=info msg="saving field index changes (start)" log_id=0uCMLmsW000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 20 01:51:38 debian-instance influxd-systemd-start.sh[6185]: ts=2025-01-20T01:51:38.384535Z lvl=info msg="saving field index changes (end)" log_id=0uCMLmsW000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.757ms
Jan 20 01:51:41 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 20 01:51:41 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring:
```
</details>

<details>
<summary><b>TELEGRAF Logs</b></summary>

```
Jan 20 01:50:40 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 01:50:40 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 01:50:55 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 01:50:55 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 01:50:55 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 01:50:56 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 01:51:08 debian-instance systemd[1]: Starting telegraf.service - Telegraf...
Jan 20 01:51:08 debian-instance telegraf[6270]: 2025-01-20T01:51:08Z I! Loading config: /etc/telegraf/telegraf.conf
Jan 20 01:51:08 debian-instance telegraf[6270]: 2025-01-20T01:51:08Z I! Loading config: /etc/telegraf/telegraf.d/inputs.conf
Jan 20 01:51:08 debian-instance telegraf[6270]: 2025-01-20T01:51:08Z I! Loading config: /etc/telegraf/telegraf.d/output-localhost.conf
Jan 20 01:51:08 debian-instance telegraf[6270]: 2025-01-20T01:51:08Z I! Starting Telegraf 1.33.1 brought to you by InfluxData the makers of InfluxDB
Jan 20 01:51:08 debian-instance telegraf[6270]: 2025-01-20T01:51:08Z I! Available plugins: 236 inputs, 9 aggregators, 33 processors, 26 parsers, 63 outputs, 6 secret-stores
Jan 20 01:51:08 debian-instance telegraf[6270]: 2025-01-20T01:51:08Z I! Loaded inputs: cpu (2x) disk (2x) diskio (2x) interrupts kernel (2x) linux_sysctl_fs mem (2x) net netstat nstat processes (2x) swap (2x) system (2x)
Jan 20 01:51:08 debian-instance telegraf[6270]: 2025-01-20T01:51:08Z I! Loaded aggregators:
Jan 20 01:51:08 debian-instance telegraf[6270]: 2025-01-20T01:51:08Z I! Loaded processors:
Jan 20 01:51:08 debian-instance telegraf[6270]: 2025-01-20T01:51:08Z I! Loaded secretstores:
Jan 20 01:51:08 debian-instance telegraf[6270]: 2025-01-20T01:51:08Z I! Loaded outputs: influxdb_v2
Jan 20 01:51:08 debian-instance telegraf[6270]: 2025-01-20T01:51:08Z I! Tags enabled: host=debian-instance
Jan 20 01:51:08 debian-instance telegraf[6270]: 2025-01-20T01:51:08Z I! [agent] Config: Interval:10s, Quiet:false, Hostname:"debian-instance", Flush Interval:10s
Jan 20 01:51:08 debian-instance telegraf[6270]: 2025-01-20T01:51:08Z W! [agent] The default value of 'skip_processors_after_aggregators' will change to 'true' with Telegraf v1.40.0! If you need the current default behavior, please explicitly set the option to 'false'!
Jan 20 01:51:08 debian-instance telegraf[6270]: 2025-01-20T01:51:08Z W! DeprecationWarning: Value "false" for option "ignore_protocol_stats" of plugin "inputs.net" deprecated since version 1.27.3 and will be removed in 1.36.0: use the 'inputs.nstat' plugin instead for protocol stats
Jan 20 01:51:08 debian-instance systemd[1]: Started telegraf.service - Telegraf.
Jan 20 01:51:08 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 01:51:10 debian-instance telegraf[6270]: 2025-01-20T01:51:10Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Jan 20 01:51:10 debian-instance telegraf[6270]: 2025-01-20T01:51:10Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Jan 20 01:51:10 debian-instance telegraf[6270]: 2025-01-20T01:51:10Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Jan 20 01:51:10 debian-instance telegraf[6270]: 2025-01-20T01:51:10Z W! [inputs.diskio] Unable to gather disk name for "sda15": error reading /dev/.udev/db/block:sda15: stat /dev/.udev/db/block:sda15: no such file or directory
Jan 20 01:51:10 debian-instance telegraf[6270]: 2025-01-20T01:51:10Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Jan 20 01:51:10 debian-instance telegraf[6270]: 2025-01-20T01:51:10Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Jan 20 01:51:10 debian-instance telegraf[6270]: 2025-01-20T01:51:10Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Jan 20 01:51:10 debian-instance telegraf[6270]: 2025-01-20T01:51:10Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Jan 20 01:51:10 debian-instance telegraf[6270]: 2025-01-20T01:51:10Z W! [inputs.diskio] Unable to gather disk name for "sda14": error reading /dev/.udev/db/block:sda14: stat /dev/.udev/db/block:sda14: no such file or directory
Jan 20 01:51:10 debian-instance telegraf[6270]: 2025-01-20T01:51:10Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Jan 20 01:51:10 debian-instance telegraf[6270]: 2025-01-20T01:51:10Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Jan 20 01:51:10 debian-instance telegraf[6270]: 2025-01-20T01:51:10Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Jan 20 01:51:10 debian-instance telegraf[6270]: 2025-01-20T01:51:10Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Jan 20 01:51:10 debian-instance telegraf[6270]: 2025-01-20T01:51:10Z W! [inputs.diskio] Unable to gather disk name for "sda14": error reading /dev/.udev/db/block:sda14: stat /dev/.udev/db/block:sda14: no such file or directory
Jan 20 01:51:10 debian-instance telegraf[6270]: 2025-01-20T01:51:10Z W! [inputs.diskio] Unable to gather disk name for "sda15": error reading /dev/.udev/db/block:sda15: stat /dev/.udev/db/block:sda15: no such file or directory
Jan 20 01:51:10 debian-instance telegraf[6270]: 2025-01-20T01:51:10Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Jan 20 01:51:10 debian-instance telegraf[6270]: 2025-01-20T01:51:10Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Jan 20 01:51:10 debian-instance telegraf[6270]: 2025-01-20T01:51:10Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Jan 20 01:51:10 debian-instance telegraf[6270]: 2025-01-20T01:51:10Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Jan 20 01:51:10 debian-instance telegraf[6270]: 2025-01-20T01:51:10Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Jan 20 01:51:41 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 20 01:51:41 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
```
</details>

<details>
<summary><b>LOKI Logs</b></summary>

```
Jan 20 01:50:56 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 20 01:50:56 debian-instance loki[5199]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 20 01:50:56 debian-instance loki[5199]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 20 01:50:56 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 20 01:50:56 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 20 01:50:58 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 1.
Jan 20 01:50:58 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 20 01:50:58 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 20 01:50:58 debian-instance loki[5408]: mkdir /var/lib/loki: permission denied
Jan 20 01:50:58 debian-instance loki[5408]: error initialising module: ruler-storage
Jan 20 01:50:58 debian-instance loki[5408]: github.com/grafana/dskit/modules.(*Manager).initModule
Jan 20 01:50:58 debian-instance loki[5408]:         /src/loki/vendor/github.com/grafana/dskit/modules/modules.go:138
Jan 20 01:50:58 debian-instance loki[5408]: github.com/grafana/dskit/modules.(*Manager).InitModuleServices
Jan 20 01:50:58 debian-instance loki[5408]:         /src/loki/vendor/github.com/grafana/dskit/modules/modules.go:108
Jan 20 01:50:58 debian-instance loki[5408]: github.com/grafana/loki/v3/pkg/loki.(*Loki).Run
Jan 20 01:50:58 debian-instance loki[5408]:         /src/loki/pkg/loki/loki.go:492
Jan 20 01:50:58 debian-instance loki[5408]: main.main
Jan 20 01:50:58 debian-instance loki[5408]:         /src/loki/cmd/loki/main.go:129
Jan 20 01:50:58 debian-instance loki[5408]: runtime.main
Jan 20 01:50:58 debian-instance loki[5408]:         /usr/local/go/src/runtime/proc.go:272
Jan 20 01:50:58 debian-instance loki[5408]: runtime.goexit
Jan 20 01:50:58 debian-instance loki[5408]:         /usr/local/go/src/runtime/asm_amd64.s:1700
Jan 20 01:50:58 debian-instance loki[5408]: level=info ts=2025-01-20T01:50:58.26844195Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 20 01:50:58 debian-instance loki[5408]: level=info ts=2025-01-20T01:50:58.268679855Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 20 01:50:58 debian-instance loki[5408]: level=error ts=2025-01-20T01:50:58.269008Z caller=log.go:216 msg="error running loki" err="mkdir /var/lib/loki: permission denied\nerror initialising module: ruler-storage\ngithub.com/grafana/dskit/modules.(*Manager).initModule\n\t/src/loki/vendor/github.com/grafana/dskit/modules/modules.go:138\ngithub.com/grafana/dskit/modules.(*Manager).InitModuleServices\n\t/src/loki/vendor/github.com/grafana/dskit/modules/modules.go:108\ngithub.com/grafana/loki/v3/pkg/loki.(*Loki).Run\n\t/src/loki/pkg/loki/loki.go:492\nmain.main\n\t/src/loki/cmd/loki/main.go:129\nruntime.main\n\t/usr/local/go/src/runtime/proc.go:272\nruntime.goexit\n\t/usr/local/go/src/runtime/asm_amd64.s:1700"
Jan 20 01:50:58 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 20 01:50:58 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 20 01:51:00 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 2.
Jan 20 01:51:00 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 20 01:51:00 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.516831288Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.516864049Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.519162628Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.523864499Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.423µs distinct_users_len=0 distinct_users=
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.524874304Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.524907817Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.525436107Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.525488105Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.525521387Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.527307706Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.531257369Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.535061941Z caller=module_service.go:82 msg=starting module=server
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.535138694Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.535164581Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.535179711Z caller=module_service.go:82 msg=starting module=memberlist-kv
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.535193627Z caller=module_service.go:82 msg=starting module=store
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.535251656Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.535270008Z caller=module_service.go:82 msg=starting module=ring
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.535322647Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.535322649Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.535377882Z caller=module_service.go:82 msg=starting module=analytics
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.53537787Z caller=module_service.go:82 msg=starting module=ingester-querier
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.535399804Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=scheduler
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.535411145Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.535490281Z caller=module_service.go:82 msg=starting module=ruler
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.53550029Z caller=ruler.go:533 msg="ruler up and running"
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.535604968Z caller=module_service.go:82 msg=starting module=distributor
Jan 20 01:51:00 debian-instance loki[5713]: level=error ts=2025-01-20T01:51:00.535682183Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.535743738Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=debian-instance ring=distributor
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.535816853Z caller=module_service.go:82 msg=starting module=compactor
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.535859924Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.535877489Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.535891305Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.535904437Z caller=module_service.go:82 msg=starting module=ingester
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.535918644Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.535933885Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.535949943Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.535994226Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=compactor
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.536003924Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.536074987Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.536079376Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.536117006Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.536131323Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=214.301µs errors=false
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.536142173Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.536319696Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=402.624µs errors=false
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.536329835Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.536334834Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=417.823µs
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.536382223Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.536386353Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=13.741018079s
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.536410827Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.536358461Z caller=wal.go:156 msg=started component=wal
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.536447425Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.650587777Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.650661525Z caller=module_service.go:82 msg=starting module=query-scheduler
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.650787459Z caller=module_service.go:82 msg=starting module=querier
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.65081998Z caller=module_service.go:82 msg=starting module=query-frontend
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.727884563Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Jan 20 01:51:00 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:00.727929867Z caller=loki.go:542 msg="Loki started" startup_time=222.944844ms
Jan 20 01:51:03 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:03.651713143Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Jan 20 01:51:03 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:03.651729238Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Jan 20 01:51:05 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:05.728941399Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Jan 20 01:51:05 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:05.728991863Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Jan 20 01:51:08 debian-instance systemd[1]: Stopping loki.service - Loki service...
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:08.982621533Z caller=signals.go:62 msg="=== received SIGINT/SIGTERM ===\n*** exiting"
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:08.982947374Z caller=manager.go:267 msg="stopping user managers"
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:08.982950503Z caller=wal.go:144 msg=stopped component=wal
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:08.982958415Z caller=manager.go:281 msg="all user managers stopped"
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:08.982964757Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:08.982964059Z caller=lifecycler.go:594 component=ingester msg="lifecycler loop() exited gracefully" ring=ingester
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:08.982979564Z caller=module_service.go:120 msg="module stopped" module=ruler
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:08.982978185Z caller=lifecycler.go:977 component=ingester msg="changing instance state from" old_state=ACTIVE new_state=LEAVING ring=ingester
Jan 20 01:51:09 debian-instance loki[5713]: level=error ts=2025-01-20T01:51:08.983051407Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:08.98306648Z caller=lifecycler.go:1056 component=ingester msg="transfers are disabled"
Jan 20 01:51:09 debian-instance loki[5713]: level=error ts=2025-01-20T01:51:08.983073198Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:08.983073464Z caller=lifecycler.go:1073 component=ingester msg="lifecycler entering final sleep before shutdown" final_sleep=0s
Jan 20 01:51:09 debian-instance loki[5713]: level=error ts=2025-01-20T01:51:08.983082636Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 20 01:51:09 debian-instance loki[5713]: level=error ts=2025-01-20T01:51:08.983097253Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:08.983109516Z caller=compactor.go:475 msg="compactor exiting"
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:08.983116895Z caller=lifecycler.go:646 component=ingester msg="instance removed from the KV store" ring=ingester
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:08.983126037Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=compactor
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:08.983190089Z caller=basic_lifecycler.go:240 component=distributor msg="ring lifecycler is shutting down" ring=distributor
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:08.983193984Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=compactor
Jan 20 01:51:09 debian-instance loki[5713]: level=error ts=2025-01-20T01:51:08.983227547Z caller=compactor.go:534 msg="failed to run compaction" err="context canceled"
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:08.983233118Z caller=compactor.go:592 msg="compactor started"
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:08.983254831Z caller=basic_lifecycler.go:405 component=distributor msg="unregistering instance from ring" ring=distributor
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:08.983284556Z caller=basic_lifecycler.go:280 component=distributor msg="instance removed from the ring" ring=distributor
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:08.983300907Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=compactor
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:08.983312799Z caller=module_service.go:120 msg="module stopped" module=compactor
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:08.983353083Z caller=module_service.go:120 msg="module stopped" module=distributor
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:08.98338595Z caller=module_service.go:120 msg="module stopped" module=ingester
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:08.983785463Z caller=module_service.go:120 msg="module stopped" module=querier
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:08.983818836Z caller=module_service.go:120 msg="module stopped" module=ingester-querier
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:08.984030042Z caller=table_manager.go:77 index-store=tsdb-2024-05-30 msg="stopping table manager"
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:08.984041734Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:08.984051522Z caller=module_service.go:120 msg="module stopped" module=store
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:09.483409376Z caller=module_service.go:120 msg="module stopped" module=query-frontend
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:09.483501731Z caller=module_service.go:120 msg="module stopped" module=query-scheduler
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:09.483515778Z caller=module_service.go:120 msg="module stopped" module=query-frontend-tripperware
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:09.483530886Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=scheduler
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:09.483646262Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=scheduler
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:09.48364597Z caller=module_service.go:120 msg="module stopped" module=cache-generation-loader
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:09.483682711Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=scheduler
Jan 20 01:51:09 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:09.483708963Z caller=module_service.go:120 msg="module stopped" module=query-scheduler-ring
Jan 20 01:51:40 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:40.541874236Z caller=module_service.go:120 msg="module stopped" module=analytics
Jan 20 01:51:40 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:40.548047585Z caller=module_service.go:120 msg="module stopped" module=ring
Jan 20 01:51:40 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:40.548100606Z caller=module_service.go:120 msg="module stopped" module=memberlist-kv
Jan 20 01:51:40 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:40.548505244Z caller=modules.go:1917 msg="server stopped"
Jan 20 01:51:40 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:40.548515554Z caller=module_service.go:120 msg="module stopped" module=server
Jan 20 01:51:40 debian-instance loki[5713]: level=info ts=2025-01-20T01:51:40.548527616Z caller=loki.go:542 msg="Loki stopped" running_time=40.043542583s
Jan 20 01:51:40 debian-instance systemd[1]: loki.service: Deactivated successfully.
Jan 20 01:51:40 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 20 01:51:40 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.60565141Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.605868497Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.609232999Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.615898061Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.964µs distinct_users_len=0 distinct_users=
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.61593994Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.615996212Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.616208784Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.61666592Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.616694744Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.618714149Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.618958978Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.621392239Z caller=module_service.go:82 msg=starting module=server
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.621563219Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.621587772Z caller=module_service.go:82 msg=starting module=memberlist-kv
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.621607659Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.621621535Z caller=module_service.go:82 msg=starting module=store
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.621617067Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.62163842Z caller=module_service.go:82 msg=starting module=ring
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.621703362Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.621698359Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=scheduler
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.621716534Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.621717565Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.621762493Z caller=module_service.go:82 msg=starting module=analytics
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.621773269Z caller=module_service.go:82 msg=starting module=ingester-querier
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.621841367Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.621855173Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.621882584Z caller=module_service.go:82 msg=starting module=distributor
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.621894607Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.621937197Z caller=module_service.go:82 msg=starting module=ingester
Jan 20 01:51:40 debian-instance loki[6348]: level=error ts=2025-01-20T01:51:40.621937748Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.621952075Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.621966665Z caller=module_service.go:82 msg=starting module=compactor
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.621991198Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.622002229Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=debian-instance ring=distributor
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.622023782Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.622032846Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=82.495µs errors=false
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.622041843Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.622076892Z caller=module_service.go:82 msg=starting module=ruler
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.622092481Z caller=ruler.go:533 msg="ruler up and running"
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.62217212Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=compactor
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.622180015Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.622229244Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=278.693µs errors=false
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.622240536Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.622247629Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=296.035µs
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.622271817Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.62227871Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.622320428Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.622352559Z caller=wal.go:156 msg=started component=wal
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.62255226Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.622583749Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.622602864Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=8.120592301s
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.622647528Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.778167747Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.785291342Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.785348039Z caller=module_service.go:82 msg=starting module=query-scheduler
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.785433866Z caller=module_service.go:82 msg=starting module=querier
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.785441524Z caller=module_service.go:82 msg=starting module=query-frontend
Jan 20 01:51:40 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:40.785502057Z caller=loki.go:542 msg="Loki started" startup_time=192.807276ms
Jan 20 01:51:43 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:43.786384935Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Jan 20 01:51:43 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:43.786386906Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Jan 20 01:51:45 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:45.778478241Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Jan 20 01:51:45 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:45.778511013Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Jan 20 01:51:50 debian-instance loki[6348]: level=info ts=2025-01-20T01:51:50.786349952Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Jan 20 01:52:10 debian-instance loki[6348]: level=info ts=2025-01-20T01:52:10.622736562Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Jan 20 01:52:10 debian-instance loki[6348]: level=info ts=2025-01-20T01:52:10.622760927Z caller=recalculate_owned_streams.go:63 msg="detected ring changes, re-evaluating streams ownership"
Jan 20 01:52:10 debian-instance loki[6348]: level=info ts=2025-01-20T01:52:10.622770075Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Jan 20 01:52:24 debian-instance loki[6348]: level=info ts=2025-01-20T01:52:24.034499849Z caller=roundtrip.go:359 org_id=fake traceID=3ac1e78dd9e1a0a2 msg="executing query" type=range query="{job=\"loki.source.journal.read\"}" start=2025-01-20T01:47:24.033338736Z end=2025-01-20T01:52:24.033338736Z start_delta=5m0.001157526s end_delta=1.157767ms length=5m0s step=1000 query_hash=1494052604
Jan 20 01:52:24 debian-instance loki[6348]: level=info ts=2025-01-20T01:52:24.035293015Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=false table=index_20108 wait_for_lock=971ns
Jan 20 01:52:24 debian-instance loki[6348]: level=info ts=2025-01-20T01:52:24.035314135Z caller=table_manager.go:204 index-store=tsdb-2024-05-30 msg="downloading all files for table" table=index_20108
Jan 20 01:52:24 debian-instance loki[6348]: ts=2025-01-20T01:52:24.035613917Z caller=spanlogger.go:111 table-name=index_20108 user-id=fake user=fake caller=log.go:168 level=info msg="init index set" duration=79.399µs success=true
Jan 20 01:52:24 debian-instance loki[6348]: ts=2025-01-20T01:52:24.035613717Z caller=spanlogger.go:111 table-name=index_20108 user=fake caller=log.go:168 level=info msg="init index set" duration=154.53µs success=true
Jan 20 01:52:24 debian-instance loki[6348]: ts=2025-01-20T01:52:24.035632211Z caller=spanlogger.go:111 table-name=index_20108 user-id=fake user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=79.399µs
Jan 20 01:52:24 debian-instance loki[6348]: ts=2025-01-20T01:52:24.035639034Z caller=spanlogger.go:111 table-name=index_20108 user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=154.53µs
Jan 20 01:52:24 debian-instance loki[6348]: level=info ts=2025-01-20T01:52:24.035718666Z caller=metrics.go:409 org_id=fake traceID=3ac1e78dd9e1a0a2 latency=fast query_type=stats start=2025-01-20T01:46:54Z end=2025-01-20T01:52:24Z start_delta=5m30.035715811s end_delta=35.716012ms length=5m30s duration=535.116µs status=200 query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 total_entries=1
Jan 20 01:52:24 debian-instance loki[6348]: level=info ts=2025-01-20T01:52:24.037083031Z caller=engine.go:263 component=querier org_id=fake traceID=3ac1e78dd9e1a0a2 msg="executing query" query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 type=range length=5m0s step=1s
Jan 20 01:52:24 debian-instance loki[6348]: level=info ts=2025-01-20T01:52:24.039267358Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20108 wait_for_lock=571ns
Jan 20 01:52:24 debian-instance loki[6348]: level=info ts=2025-01-20T01:52:24.039555946Z caller=metrics.go:237 component=querier org_id=fake traceID=3ac1e78dd9e1a0a2 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.006204215s end_delta=6.204396ms step=1s duration=2.425817ms status=200 limit=2 returned_lines=2 throughput=51MB total_bytes=124kB total_bytes_structured_metadata=9.1kB lines_per_second=468295 total_lines=1136 post_filter_lines=1136 total_entries=2 store_chunks_download_time=0s queue_time=33.022µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=106.875µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=124kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1136 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 20 01:52:24 debian-instance loki[6348]: level=info ts=2025-01-20T01:52:24.040755344Z caller=metrics.go:237 component=frontend org_id=fake traceID=3ac1e78dd9e1a0a2 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.007408323s end_delta=7.408453ms step=1s duration=6.126163ms status=200 limit=2 returned_lines=0 throughput=20MB total_bytes=124kB total_bytes_structured_metadata=9.1kB lines_per_second=185434 total_lines=1136 post_filter_lines=1136 total_entries=2 store_chunks_download_time=0s queue_time=33µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=106.875µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=124kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1136 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 20 01:52:24 debian-instance loki[6348]: level=info ts=2025-01-20T01:52:24.799345378Z caller=roundtrip.go:359 org_id=fake traceID=510c6b35bd82f36c msg="executing query" type=range query="{job=~\"loki.*|systemd-journal|alloy.*\"}" start=2025-01-20T01:47:24Z end=2025-01-20T01:52:24.798443137Z start_delta=5m0.799343735s end_delta=900.758µs length=5m0.798443137s step=1000 query_hash=678938088
Jan 20 01:52:24 debian-instance loki[6348]: level=info ts=2025-01-20T01:52:24.800055376Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20108 wait_for_lock=1.062µs
Jan 20 01:52:24 debian-instance loki[6348]: level=info ts=2025-01-20T01:52:24.800180075Z caller=metrics.go:409 org_id=fake traceID=510c6b35bd82f36c latency=fast query_type=stats start=2025-01-20T01:46:54Z end=2025-01-20T01:52:24Z start_delta=5m30.800177962s end_delta=800.178142ms length=5m30s duration=289.376µs status=200 query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 total_entries=1
Jan 20 01:52:24 debian-instance loki[6348]: level=info ts=2025-01-20T01:52:24.800985141Z caller=engine.go:263 component=querier org_id=fake traceID=510c6b35bd82f36c msg="executing query" query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 type=range length=5m0.798443137s step=1s
Jan 20 01:52:24 debian-instance loki[6348]: level=info ts=2025-01-20T01:52:24.802651345Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20108 wait_for_lock=1.403µs
Jan 20 01:52:24 debian-instance loki[6348]: level=info ts=2025-01-20T01:52:24.802903695Z caller=metrics.go:237 component=querier org_id=fake traceID=510c6b35bd82f36c latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m0.798443137s start_delta=5m0.80289019s end_delta=4.447193ms step=1s duration=1.869452ms status=200 limit=10 returned_lines=10 throughput=70MB total_bytes=131kB total_bytes_structured_metadata=9.2kB lines_per_second=616223 total_lines=1152 post_filter_lines=1152 total_entries=10 store_chunks_download_time=0s queue_time=31.639µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=89.354µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=131kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1152 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 20 01:52:24 debian-instance loki[6348]: level=info ts=2025-01-20T01:52:24.803590768Z caller=metrics.go:237 component=frontend org_id=fake traceID=510c6b35bd82f36c latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m0.798443137s start_delta=5m0.803577924s end_delta=5.134928ms step=1s duration=4.043953ms status=200 limit=10 returned_lines=0 throughput=32MB total_bytes=131kB total_bytes_structured_metadata=9.2kB lines_per_second=284869 total_lines=1152 post_filter_lines=1152 total_entries=10 store_chunks_download_time=0s queue_time=32µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=89.354µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=131kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1152 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
```
</details>

<details>
<summary><b>ALLOY Logs</b></summary>

```
Jan 20 01:51:41 debian-instance systemd[1]: Started alloy.service - Vendor-agnostic OpenTelemetry Collector distribution with programmable pipelines.
Jan 20 01:51:41 debian-instance alloy[6436]: ts=2025-01-20T01:51:41.428538666Z level=info "boringcrypto enabled"=false
Jan 20 01:51:41 debian-instance alloy[6436]: ts=2025-01-20T01:51:41.426835665Z level=info source=/go/pkg/mod/github.com/!kim!machine!gun/automemlimit@v0.6.0/memlimit/memlimit.go:170 msg="memory is not limited, skipping: %v" package=github.com/KimMachineGun/automemlimit/memlimit !BADKEY="memory is not limited"
Jan 20 01:51:41 debian-instance alloy[6436]: ts=2025-01-20T01:51:41.429084289Z level=info msg="no peer discovery configured: both join and discover peers are empty" service=cluster
Jan 20 01:51:41 debian-instance alloy[6436]: ts=2025-01-20T01:51:41.429093797Z level=info msg="starting complete graph evaluation" controller_path=/ controller_id="" trace_id=ca67d4a84398b91c95e2b810ffa68d9c
Jan 20 01:51:41 debian-instance alloy[6436]: ts=2025-01-20T01:51:41.429106851Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=ca67d4a84398b91c95e2b810ffa68d9c node_id=remotecfg duration=49.393µs
Jan 20 01:51:41 debian-instance alloy[6436]: ts=2025-01-20T01:51:41.42911673Z level=info msg="applying non-TLS config to HTTP server" service=http
Jan 20 01:51:41 debian-instance alloy[6436]: ts=2025-01-20T01:51:41.429123353Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=ca67d4a84398b91c95e2b810ffa68d9c node_id=http duration=6.492µs
Jan 20 01:51:41 debian-instance alloy[6436]: ts=2025-01-20T01:51:41.429132099Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=ca67d4a84398b91c95e2b810ffa68d9c node_id=cluster duration=601ns
Jan 20 01:51:41 debian-instance alloy[6436]: ts=2025-01-20T01:51:41.429140465Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=ca67d4a84398b91c95e2b810ffa68d9c node_id=otel duration=541ns
Jan 20 01:51:41 debian-instance alloy[6436]: ts=2025-01-20T01:51:41.42914866Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=ca67d4a84398b91c95e2b810ffa68d9c node_id=labelstore duration=3.247µs
Jan 20 01:51:41 debian-instance alloy[6436]: ts=2025-01-20T01:51:41.429157577Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=ca67d4a84398b91c95e2b810ffa68d9c node_id=loki.write.localhost duration=718.527µs
Jan 20 01:51:41 debian-instance alloy[6436]: ts=2025-01-20T01:51:41.429166133Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=ca67d4a84398b91c95e2b810ffa68d9c node_id=tracing duration=6.563µs
Jan 20 01:51:41 debian-instance alloy[6436]: ts=2025-01-20T01:51:41.429176602Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=ca67d4a84398b91c95e2b810ffa68d9c node_id=logging duration=654.026µs
Jan 20 01:51:41 debian-instance alloy[6436]: ts=2025-01-20T01:51:41.429200206Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=ca67d4a84398b91c95e2b810ffa68d9c node_id=livedebugging duration=9.858µs
Jan 20 01:51:41 debian-instance alloy[6436]: ts=2025-01-20T01:51:41.429215706Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=ca67d4a84398b91c95e2b810ffa68d9c node_id=ui duration=2.395µs
Jan 20 01:51:41 debian-instance alloy[6436]: ts=2025-01-20T01:51:41.429500399Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=ca67d4a84398b91c95e2b810ffa68d9c node_id=loki.relabel.journal duration=257.613µs
Jan 20 01:51:41 debian-instance alloy[6436]: ts=2025-01-20T01:51:41.431269805Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=ca67d4a84398b91c95e2b810ffa68d9c node_id=loki.source.journal.read duration=1.74452ms
Jan 20 01:51:41 debian-instance alloy[6436]: ts=2025-01-20T01:51:41.431295945Z level=info msg="finished complete graph evaluation" controller_path=/ controller_id="" trace_id=ca67d4a84398b91c95e2b810ffa68d9c duration=3.65488ms
Jan 20 01:51:41 debian-instance alloy[6436]: ts=2025-01-20T01:51:41.43147735Z level=info msg="scheduling loaded components and services"
Jan 20 01:51:41 debian-instance alloy[6436]: ts=2025-01-20T01:51:41.432292384Z level=info msg="now listening for http traffic" service=http addr=0.0.0.0:12345
Jan 20 01:51:41 debian-instance alloy[6436]: ts=2025-01-20T01:51:41.432376191Z level=info msg="starting cluster node" service=cluster peers_count=0 peers="" advertise_addr=127.0.0.1:12345
Jan 20 01:51:41 debian-instance alloy[6436]: ts=2025-01-20T01:51:41.432636329Z level=info msg="peers changed" service=cluster peers_count=1 peers=debian-instance
```
</details>


## Process Information

<details>
<summary><b>INFLUXD Processes</b></summary>

```
COMMAND  PID     USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
influxd 6185 influxdb  cwd       DIR               0,57      4096 227654 /
influxd 6185 influxdb  rtd       DIR               0,57      4096 227654 /
influxd 6185 influxdb  txt       REG               0,57 121321064 206425 /usr/bin/influxd
influxd 6185 influxdb  mem       REG               0,57   4194304 658478 /var/lib/influxdb/engine/data/bec1745b7faea74d/_series/07/0000
influxd 6185 influxdb  mem       REG               0,57   4194304 658477 /var/lib/influxdb/engine/data/bec1745b7faea74d/_series/06/0000
influxd 6185 influxdb  mem       REG               0,57   4194304 658476 /var/lib/influxdb/engine/data/bec1745b7faea74d/_series/05/0000
influxd 6185 influxdb  mem       REG               0,57   4194304 658475 /var/lib/influxdb/engine/data/bec1745b7faea74d/_series/04/0000
influxd 6185 influxdb  mem       REG               0,57   4194304 658474 /var/lib/influxdb/engine/data/bec1745b7faea74d/_series/03/0000
influxd 6185 influxdb  mem       REG               0,57   4194304 658467 /var/lib/influxdb/engine/data/bec1745b7faea74d/_series/02/0000
influxd 6185 influxdb  mem       REG               0,57   4194304 658466 /var/lib/influxdb/engine/data/bec1745b7faea74d/_series/01/0000
influxd 6185 influxdb  mem       REG               0,57   4194304 658459 /var/lib/influxdb/engine/data/bec1745b7faea74d/_series/00/0000
influxd 6185 influxdb  mem-W     REG               0,57    131072 658389 /var/lib/influxdb/influxd.bolt
influxd 6185 influxdb    0r      CHR                1,3       0t0     56 /dev/null
influxd 6185 influxdb    1u     unix 0xffff93cd86a3cc80       0t0  91300 type=STREAM (CONNECTED)
influxd 6185 influxdb    2u     unix 0xffff93cd86a3cc80       0t0  91300 type=STREAM (CONNECTED)
influxd 6185 influxdb    3uW     REG               0,57    131072 658389 /var/lib/influxdb/influxd.bolt
influxd 6185 influxdb    4u  a_inode               0,14         0  12422 [eventpoll:5,8,9]
influxd 6185 influxdb    5r     FIFO               0,13       0t0  90059 pipe
influxd 6185 influxdb    6w     FIFO               0,13       0t0  90059 pipe
influxd 6185 influxdb    7u      REG               0,57    122880 658401 /var/lib/influxdb/influxd.sqlite
influxd 6185 influxdb    8u     IPv6              92194       0t0    TCP *:8086 (LISTEN)
influxd 6185 influxdb    9u     IPv6              92711       0t0    TCP localhost:8086->localhost:44932 (ESTABLISHED)
influxd 6185 influxdb   10w      REG               0,57   4194304 658459 /var/lib/influxdb/engine/data/bec1745b7faea74d/_series/00/0000
influxd 6185 influxdb   11w      REG               0,57   4194304 658466 /var/lib/influxdb/engine/data/bec1745b7faea74d/_series/01/0000
influxd 6185 influxdb   12w      REG               0,57   4194304 658467 /var/lib/influxdb/engine/data/bec1745b7faea74d/_series/02/0000
influxd 6185 influxdb   13w      REG               0,57   4194304 658474 /var/lib/influxdb/engine/data/bec1745b7faea74d/_series/03/0000
influxd 6185 influxdb   14w      REG               0,57   4194304 658475 /var/lib/influxdb/engine/data/bec1745b7faea74d/_series/04/0000
influxd 6185 influxdb   15w      REG               0,57   4194304 658476 /var/lib/influxdb/engine/data/bec1745b7faea74d/_series/05/0000
influxd 6185 influxdb   16w      REG               0,57   4194304 658477 /var/lib/influxdb/engine/data/bec1745b7faea74d/_series/06/0000
influxd 6185 influxdb   17w      REG               0,57   4194304 658478 /var/lib/influxdb/engine/data/bec1745b7faea74d/_series/07/0000
influxd 6185 influxdb   18w      REG               0,57        45 658479 /var/lib/influxdb/engine/data/bec1745b7faea74d/autogen/1/index/3/L0-00000001.tsl
influxd 6185 influxdb   19w      REG               0,57        90 658480 /var/lib/influxdb/engine/data/bec1745b7faea74d/autogen/1/index/0/L0-00000001.tsl
influxd 6185 influxdb   20w      REG               0,57       117 658481 /var/lib/influxdb/engine/data/bec1745b7faea74d/autogen/1/index/1/L0-00000001.tsl
influxd 6185 influxdb   21w      REG               0,57        36 658484 /var/lib/influxdb/engine/data/bec1745b7faea74d/autogen/1/index/2/L0-00000001.tsl
influxd 6185 influxdb   22w      REG               0,57        90 658487 /var/lib/influxdb/engine/data/bec1745b7faea74d/autogen/1/index/4/L0-00000001.tsl
influxd 6185 influxdb   23w      REG               0,57       126 658488 /var/lib/influxdb/engine/data/bec1745b7faea74d/autogen/1/index/5/L0-00000001.tsl
influxd 6185 influxdb   24u      REG               0,57     75823 658496 /var/lib/influxdb/engine/wal/bec1745b7faea74d/autogen/1/_00001.wal
influxd 6185 influxdb   26w      REG               0,57        90 658491 /var/lib/influxdb/engine/data/bec1745b7faea74d/autogen/1/index/6/L0-00000001.tsl
influxd 6185 influxdb   27w      REG               0,57        45 658492 /var/lib/influxdb/engine/data/bec1745b7faea74d/autogen/1/index/7/L0-00000001.tsl
```
</details>

<details>
<summary><b>TELEGRAF Processes</b></summary>

```
COMMAND   PID     USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
telegraf 6270 telegraf  cwd       DIR               0,57      4096 227654 /
telegraf 6270 telegraf  rtd       DIR               0,57      4096 227654 /
telegraf 6270 telegraf  txt       REG               0,57 277479576 206104 /usr/bin/telegraf
telegraf 6270 telegraf    0r      CHR                1,3       0t0     56 /dev/null
telegraf 6270 telegraf    1u     unix 0xffff93cd43c40880       0t0  93245 type=STREAM (CONNECTED)
telegraf 6270 telegraf    2u     unix 0xffff93cd43c40880       0t0  93245 type=STREAM (CONNECTED)
telegraf 6270 telegraf    3u     unix 0xffff93cd4527cc80       0t0  90980 type=DGRAM (CONNECTED)
telegraf 6270 telegraf    4u  a_inode               0,14         0  12422 [eventpoll:3,5,15]
telegraf 6270 telegraf    5u  a_inode               0,14         0  12422 [eventfd:32]
telegraf 6270 telegraf    6u  a_inode               0,14         0  12422 [pidfd:1]
telegraf 6270 telegraf    7u  a_inode               0,14         0  12422 [pidfd:28]
telegraf 6270 telegraf    8u  a_inode               0,14         0  12422 [pidfd]
telegraf 6270 telegraf    9u  a_inode               0,14         0  12422 [pidfd:6185]
telegraf 6270 telegraf   10u  a_inode               0,14         0  12422 [pidfd]
telegraf 6270 telegraf   11u  a_inode               0,14         0  12422 [pidfd]
telegraf 6270 telegraf   12u  a_inode               0,14         0  12422 [pidfd]
telegraf 6270 telegraf   13u  a_inode               0,14         0  12422 [pidfd]
telegraf 6270 telegraf   14u  a_inode               0,14         0  12422 [pidfd:6270]
telegraf 6270 telegraf   15u     IPv4              94283       0t0    TCP localhost:44932->localhost:8086 (ESTABLISHED)
```
</details>

<details>
<summary><b>LOKI Processes</b></summary>

```
COMMAND  PID USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
loki    6348 loki  cwd       DIR               0,57      4096 227654 /
loki    6348 loki  rtd       DIR               0,57      4096 227654 /
loki    6348 loki  txt       REG               0,57 102408344 206383 /usr/bin/loki
loki    6348 loki    0r      CHR                1,3       0t0     56 /dev/null
loki    6348 loki    1u     unix 0xffff93cd4527d500       0t0  94311 type=STREAM (CONNECTED)
loki    6348 loki    2u     unix 0xffff93cd4527d500       0t0  94311 type=STREAM (CONNECTED)
loki    6348 loki    3u     unix 0xffff93cd4527bfc0       0t0  94315 @00017 type=DGRAM (UNCONNECTED)
loki    6348 loki    4u  a_inode               0,14         0  12422 [eventpoll:3,5,6,7,8,9,12,13,14,15,16,17,18,19,20,21,22,25,26,27,28]
loki    6348 loki    5u  a_inode               0,14         0  12422 [eventfd:31]
loki    6348 loki    6u     IPv4              93574       0t0    UDP localhost:52638->localhost:6831 
loki    6348 loki    7u     unix 0xffff93cd45278000       0t0  94317 type=DGRAM (CONNECTED)
loki    6348 loki    8u     IPv6              94457       0t0    TCP *:3100 (LISTEN)
loki    6348 loki    9u     IPv6              94458       0t0    TCP *:9095 (LISTEN)
loki    6348 loki   10w      REG                8,1         0 658497 /tmp/loki/tsdb-shipper-active/wal/filesystem_2024-05-30/1737337900/00000000
loki    6348 loki   11w      REG                8,1    163078 658498 /tmp/loki/wal/00000001
loki    6348 loki   12u     IPv4              94585       0t0    TCP localhost:51044->localhost:9095 (ESTABLISHED)
loki    6348 loki   13u     IPv6              93044       0t0    TCP localhost:9095->localhost:51044 (ESTABLISHED)
loki    6348 loki   14u     IPv4              93777       0t0    TCP localhost:51048->localhost:9095 (ESTABLISHED)
loki    6348 loki   15u     IPv6              93778       0t0    TCP localhost:9095->localhost:51048 (ESTABLISHED)
loki    6348 loki   16u     IPv6              94749       0t0    TCP localhost:3100->localhost:51096 (ESTABLISHED)
loki    6348 loki   17u     IPv4              93945       0t0    TCP localhost:51062->localhost:9095 (ESTABLISHED)
loki    6348 loki   18u     IPv6              93946       0t0    TCP localhost:9095->localhost:51062 (ESTABLISHED)
loki    6348 loki   19u     IPv4              94876       0t0    TCP localhost:51068->localhost:9095 (ESTABLISHED)
loki    6348 loki   20u     IPv6              96351       0t0    TCP localhost:9095->localhost:51068 (ESTABLISHED)
loki    6348 loki   21u     IPv4              98316       0t0    TCP localhost:37896->localhost:9095 (ESTABLISHED)
loki    6348 loki   22u     IPv6              95711       0t0    TCP localhost:9095->localhost:37896 (ESTABLISHED)
loki    6348 loki   23u  a_inode               0,14         0  12422 [pidfd:6348]
loki    6348 loki   25u     IPv4             126977       0t0    TCP debian-instance:53548->debian-instance:9095 (ESTABLISHED)
loki    6348 loki   26u     IPv6             126517       0t0    TCP debian-instance:9095->debian-instance:53548 (ESTABLISHED)
loki    6348 loki   27u     IPv4             125547       0t0    TCP localhost:43072->localhost:9095 (ESTABLISHED)
loki    6348 loki   28u     IPv6             126978       0t0    TCP localhost:9095->localhost:43072 (ESTABLISHED)
```
</details>

<details>
<summary><b>ALLOY Processes</b></summary>

```
COMMAND  PID  USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
alloy   6436 alloy  cwd       DIR               0,57      4096 678750 /var/lib/alloy
alloy   6436 alloy  rtd       DIR               0,57      4096 227654 /
alloy   6436 alloy  txt       REG               0,57 303806752 206133 /usr/bin/alloy
alloy   6436 alloy  mem       REG               0,57   8388608 206073 /var/log/journal/a14692cc648f4924a797ab98a26a3656/system.journal
alloy   6436 alloy  mem       REG               0,57    157768 543315 /usr/lib/x86_64-linux-gnu/libgpg-error.so.0.33.1
alloy   6436 alloy  mem       REG               0,57    149952 543321 /usr/lib/x86_64-linux-gnu/liblz4.so.1.9.4
alloy   6436 alloy  mem       REG               0,57    763816 543387 /usr/lib/x86_64-linux-gnu/libzstd.so.1.5.4
alloy   6436 alloy  mem       REG               0,57    190456 543323 /usr/lib/x86_64-linux-gnu/liblzma.so.5.4.1
alloy   6436 alloy  mem       REG               0,57   1332480 543309 /usr/lib/x86_64-linux-gnu/libgcrypt.so.20.4.1
alloy   6436 alloy  mem       REG               0,57     47288 543290 /usr/lib/x86_64-linux-gnu/libcap.so.2.66
alloy   6436 alloy  mem       REG               0,57    844736 543367 /usr/lib/x86_64-linux-gnu/libsystemd.so.0.35.0
alloy   6436 alloy  mem       REG               0,57   1922136 543285 /usr/lib/x86_64-linux-gnu/libc.so.6
alloy   6436 alloy  mem       REG               0,57     14480 543298 /usr/lib/x86_64-linux-gnu/libdl.so.2
alloy   6436 alloy  mem       REG               0,57     14480 543352 /usr/lib/x86_64-linux-gnu/libpthread.so.0
alloy   6436 alloy  mem       REG               0,57    210904 543267 /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2
alloy   6436 alloy    0r      CHR                1,3       0t0     56 /dev/null
alloy   6436 alloy    1u     unix 0xffff93cd4527d0c0       0t0  94574 type=STREAM (CONNECTED)
alloy   6436 alloy    2u     unix 0xffff93cd4527d0c0       0t0  94574 type=STREAM (CONNECTED)
alloy   6436 alloy    3u     IPv6              94583       0t0    TCP *:12345 (LISTEN)
alloy   6436 alloy    4u  a_inode               0,14         0  12422 [eventpoll:3,5,9]
alloy   6436 alloy    5r     FIFO               0,13       0t0  91785 pipe
alloy   6436 alloy    6w     FIFO               0,13       0t0  91785 pipe
alloy   6436 alloy    7r  a_inode               0,14         0  12422 inotify
alloy   6436 alloy    8r      REG               0,57   8388608 206073 /var/log/journal/a14692cc648f4924a797ab98a26a3656/system.journal
alloy   6436 alloy    9u     IPv4              93168       0t0    TCP localhost:51096->localhost:3100 (ESTABLISHED)
```
</details>

