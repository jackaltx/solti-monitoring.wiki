# Test Results: 2025-01-22T03:37:22Z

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
Jan 22 03:33:49 uut-ct0 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 03:33:52 uut-ct0 systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 22 03:33:52 uut-ct0 influxd-systemd-start.sh[2005]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 03:33:52 uut-ct0 influxd-systemd-start.sh[2004]: ts=2025-01-22T03:33:52.824808Z lvl=info msg="Welcome to InfluxDB" log_id=0uF10xE0000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Jan 22 03:33:52 uut-ct0 influxd-systemd-start.sh[2004]: ts=2025-01-22T03:33:52.830596Z lvl=info msg="Resources opened" log_id=0uF10xE0000 service=bolt path=/var/lib/influxdb/influxd.bolt
Jan 22 03:33:52 uut-ct0 influxd-systemd-start.sh[2004]: ts=2025-01-22T03:33:52.830726Z lvl=info msg="Resources opened" log_id=0uF10xE0000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Jan 22 03:33:52 uut-ct0 influxd-systemd-start.sh[2004]: ts=2025-01-22T03:33:52.831177Z lvl=info msg="Bringing up metadata migrations" log_id=0uF10xE0000 service="KV migrations" migration_count=20
Jan 22 03:33:52 uut-ct0 influxd-systemd-start.sh[2020]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 03:33:52 uut-ct0 influxd-systemd-start.sh[2004]: ts=2025-01-22T03:33:52.924432Z lvl=info msg="Bringing up metadata migrations" log_id=0uF10xE0000 service="SQL migrations" migration_count=8
Jan 22 03:33:52 uut-ct0 influxd-systemd-start.sh[2004]: ts=2025-01-22T03:33:52.964276Z lvl=info msg="Using data dir" log_id=0uF10xE0000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Jan 22 03:33:52 uut-ct0 influxd-systemd-start.sh[2004]: ts=2025-01-22T03:33:52.964465Z lvl=info msg="Compaction settings" log_id=0uF10xE0000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Jan 22 03:33:52 uut-ct0 influxd-systemd-start.sh[2004]: ts=2025-01-22T03:33:52.964479Z lvl=info msg="Open store (start)" log_id=0uF10xE0000 service=storage-engine service=store op_name=tsdb_open op_event=start
Jan 22 03:33:52 uut-ct0 influxd-systemd-start.sh[2004]: ts=2025-01-22T03:33:52.964550Z lvl=info msg="Open store (end)" log_id=0uF10xE0000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.073ms
Jan 22 03:33:52 uut-ct0 influxd-systemd-start.sh[2004]: ts=2025-01-22T03:33:52.964604Z lvl=info msg="Starting retention policy enforcement service" log_id=0uF10xE0000 service=retention check_interval=30m
Jan 22 03:33:52 uut-ct0 influxd-systemd-start.sh[2004]: ts=2025-01-22T03:33:52.964616Z lvl=info msg="Starting precreation service" log_id=0uF10xE0000 service=shard-precreation check_interval=10m advance_period=30m
Jan 22 03:33:52 uut-ct0 influxd-systemd-start.sh[2004]: ts=2025-01-22T03:33:52.965675Z lvl=info msg="Starting query controller" log_id=0uF10xE0000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Jan 22 03:33:52 uut-ct0 influxd-systemd-start.sh[2004]: ts=2025-01-22T03:33:52.968941Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0uF10xE0000 max_select_point=0 max_select_series=0 max_select_buckets=0
Jan 22 03:33:52 uut-ct0 influxd-systemd-start.sh[2004]: ts=2025-01-22T03:33:52.974081Z lvl=info msg=Listening log_id=0uF10xE0000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Jan 22 03:33:53 uut-ct0 influxd-systemd-start.sh[2031]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 03:33:53 uut-ct0 influxd-systemd-start.sh[2003]: InfluxDB started
Jan 22 03:33:53 uut-ct0 systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 22 03:34:20 uut-ct0 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 03:34:20 uut-ct0 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 03:34:57 uut-ct0 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 03:34:57 uut-ct0 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 03:34:58 uut-ct0 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 03:34:58 uut-ct0 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 03:36:02 uut-ct0 systemd[1]: Stopping influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 22 03:36:02 uut-ct0 systemd[1]: influxdb.service: Deactivated successfully.
Jan 22 03:36:02 uut-ct0 systemd[1]: Stopped influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 22 03:36:02 uut-ct0 systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 22 03:36:02 uut-ct0 influxd-systemd-start.sh[6324]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 03:36:02 uut-ct0 influxd-systemd-start.sh[6338]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 03:36:02 uut-ct0 influxd-systemd-start.sh[6323]: ts=2025-01-22T03:36:02.816959Z lvl=info msg="Welcome to InfluxDB" log_id=0uF18t00000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Jan 22 03:36:02 uut-ct0 influxd-systemd-start.sh[6323]: ts=2025-01-22T03:36:02.820430Z lvl=info msg="Resources opened" log_id=0uF18t00000 service=bolt path=/var/lib/influxdb/influxd.bolt
Jan 22 03:36:02 uut-ct0 influxd-systemd-start.sh[6323]: ts=2025-01-22T03:36:02.820599Z lvl=info msg="Resources opened" log_id=0uF18t00000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Jan 22 03:36:02 uut-ct0 influxd-systemd-start.sh[6323]: ts=2025-01-22T03:36:02.824491Z lvl=info msg="Checking InfluxDB metadata for prior version." log_id=0uF18t00000 bolt_path=/var/lib/influxdb/influxd.bolt
Jan 22 03:36:02 uut-ct0 influxd-systemd-start.sh[6323]: ts=2025-01-22T03:36:02.824634Z lvl=info msg="Using data dir" log_id=0uF18t00000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Jan 22 03:36:02 uut-ct0 influxd-systemd-start.sh[6323]: ts=2025-01-22T03:36:02.824657Z lvl=info msg="Compaction settings" log_id=0uF18t00000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Jan 22 03:36:02 uut-ct0 influxd-systemd-start.sh[6323]: ts=2025-01-22T03:36:02.824667Z lvl=info msg="Open store (start)" log_id=0uF18t00000 service=storage-engine service=store op_name=tsdb_open op_event=start
Jan 22 03:36:02 uut-ct0 influxd-systemd-start.sh[6323]: ts=2025-01-22T03:36:02.824743Z lvl=info msg="Open store (end)" log_id=0uF18t00000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.076ms
Jan 22 03:36:02 uut-ct0 influxd-systemd-start.sh[6323]: ts=2025-01-22T03:36:02.824776Z lvl=info msg="Starting retention policy enforcement service" log_id=0uF18t00000 service=retention check_interval=30m
Jan 22 03:36:02 uut-ct0 influxd-systemd-start.sh[6323]: ts=2025-01-22T03:36:02.824786Z lvl=info msg="Starting precreation service" log_id=0uF18t00000 service=shard-precreation check_interval=10m advance_period=30m
Jan 22 03:36:02 uut-ct0 influxd-systemd-start.sh[6323]: ts=2025-01-22T03:36:02.825657Z lvl=info msg="Starting query controller" log_id=0uF18t00000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Jan 22 03:36:02 uut-ct0 influxd-systemd-start.sh[6323]: ts=2025-01-22T03:36:02.829199Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0uF18t00000 max_select_point=0 max_select_series=0 max_select_buckets=0
Jan 22 03:36:02 uut-ct0 influxd-systemd-start.sh[6323]: ts=2025-01-22T03:36:02.833771Z lvl=info msg=Listening log_id=0uF18t00000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Jan 22 03:36:02 uut-ct0 influxd-systemd-start.sh[6349]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 03:36:02 uut-ct0 influxd-systemd-start.sh[6322]: InfluxDB started
Jan 22 03:36:02 uut-ct0 systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 22 03:36:04 uut-ct0 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 03:36:13 uut-ct0 influxd-systemd-start.sh[6323]: ts=2025-01-22T03:36:13.682449Z lvl=info msg="index opened with 8 partitions" log_id=0uF18t00000 service=storage-engine index=tsi
Jan 22 03:36:13 uut-ct0 influxd-systemd-start.sh[6323]: ts=2025-01-22T03:36:13.682749Z lvl=info msg="loading changes (start)" log_id=0uF18t00000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/d9ed30f5e8509a43/autogen/1/fields.idxl op_event=start
Jan 22 03:36:13 uut-ct0 influxd-systemd-start.sh[6323]: ts=2025-01-22T03:36:13.682795Z lvl=info msg="loading changes (end)" log_id=0uF18t00000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/d9ed30f5e8509a43/autogen/1/fields.idxl op_event=end op_elapsed=0.055ms
Jan 22 03:36:13 uut-ct0 influxd-systemd-start.sh[6323]: ts=2025-01-22T03:36:13.682996Z lvl=info msg="Reindexing TSM data" log_id=0uF18t00000 service=storage-engine engine=tsm1 db_shard_id=1
Jan 22 03:36:13 uut-ct0 influxd-systemd-start.sh[6323]: ts=2025-01-22T03:36:13.683006Z lvl=info msg="Reindexing WAL data" log_id=0uF18t00000 service=storage-engine engine=tsm1 db_shard_id=1
Jan 22 03:36:13 uut-ct0 influxd-systemd-start.sh[6323]: ts=2025-01-22T03:36:13.696141Z lvl=info msg="saving field index changes (start)" log_id=0uF18t00000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 22 03:36:13 uut-ct0 influxd-systemd-start.sh[6323]: ts=2025-01-22T03:36:13.697668Z lvl=info msg="saving field index changes (end)" log_id=0uF18t00000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=1.541ms
Jan 22 03:36:21 uut-ct0 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 03:36:21 uut-ct0 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 03:36:23 uut-ct0 influxd-systemd-start.sh[6323]: ts=2025-01-22T03:36:23.669370Z lvl=info msg="saving field index changes (start)" log_id=0uF18t00000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 22 03:36:23 uut-ct0 influxd-systemd-start.sh[6323]: ts=2025-01-22T03:36:23.670217Z lvl=info msg="saving field index changes (end)" log_id=0uF18t00000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.852ms
Jan 22 03:37:33 uut-ct0 influxd-systemd-start.sh[6323]: ts=2025-01-22T03:37:33.668826Z lvl=info msg="saving field index changes (start)" log_id=0uF18t00000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 22 03:37:33 uut-ct0 influxd-systemd-start.sh[6323]: ts=2025-01-22T03:37:33.669839Z lvl=info msg="saving field index changes (end)" log_id=0uF18t00000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=1.029ms
```
</details>

<details>
<summary><b>TELEGRAF Logs</b></summary>

```
Jan 22 03:34:20 uut-ct0 systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 22 03:34:20 uut-ct0 systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 22 03:34:57 uut-ct0 systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 22 03:34:57 uut-ct0 systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 22 03:34:58 uut-ct0 systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 22 03:34:58 uut-ct0 systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 22 03:36:03 uut-ct0 systemd[1]: Starting telegraf.service - Telegraf...
Jan 22 03:36:03 uut-ct0 telegraf[6411]: 2025-01-22T03:36:03Z I! Loading config: /etc/telegraf/telegraf.conf
Jan 22 03:36:03 uut-ct0 telegraf[6411]: 2025-01-22T03:36:03Z I! Loading config: /etc/telegraf/telegraf.d/inputs.conf
Jan 22 03:36:03 uut-ct0 telegraf[6411]: 2025-01-22T03:36:03Z I! Loading config: /etc/telegraf/telegraf.d/output-localhost.conf
Jan 22 03:36:03 uut-ct0 telegraf[6411]: 2025-01-22T03:36:03Z I! Starting Telegraf 1.33.1 brought to you by InfluxData the makers of InfluxDB
Jan 22 03:36:03 uut-ct0 telegraf[6411]: 2025-01-22T03:36:03Z I! Available plugins: 236 inputs, 9 aggregators, 33 processors, 26 parsers, 63 outputs, 6 secret-stores
Jan 22 03:36:03 uut-ct0 telegraf[6411]: 2025-01-22T03:36:03Z I! Loaded inputs: cpu (2x) disk (2x) diskio (2x) interrupts kernel (2x) linux_sysctl_fs mem (2x) net netstat nstat processes (2x) swap (2x) system (2x)
Jan 22 03:36:03 uut-ct0 telegraf[6411]: 2025-01-22T03:36:03Z I! Loaded aggregators:
Jan 22 03:36:03 uut-ct0 telegraf[6411]: 2025-01-22T03:36:03Z I! Loaded processors:
Jan 22 03:36:03 uut-ct0 telegraf[6411]: 2025-01-22T03:36:03Z I! Loaded secretstores:
Jan 22 03:36:03 uut-ct0 telegraf[6411]: 2025-01-22T03:36:03Z I! Loaded outputs: influxdb_v2
Jan 22 03:36:03 uut-ct0 telegraf[6411]: 2025-01-22T03:36:03Z I! Tags enabled: host=uut-ct0
Jan 22 03:36:03 uut-ct0 telegraf[6411]: 2025-01-22T03:36:03Z I! [agent] Config: Interval:10s, Quiet:false, Hostname:"uut-ct0", Flush Interval:10s
Jan 22 03:36:03 uut-ct0 telegraf[6411]: 2025-01-22T03:36:03Z W! [agent] The default value of 'skip_processors_after_aggregators' will change to 'true' with Telegraf v1.40.0! If you need the current default behavior, please explicitly set the option to 'false'!
Jan 22 03:36:03 uut-ct0 telegraf[6411]: 2025-01-22T03:36:03Z W! DeprecationWarning: Value "false" for option "ignore_protocol_stats" of plugin "inputs.net" deprecated since version 1.27.3 and will be removed in 1.36.0: use the 'inputs.nstat' plugin instead for protocol stats
Jan 22 03:36:03 uut-ct0 systemd[1]: Started telegraf.service - Telegraf.
Jan 22 03:36:04 uut-ct0 systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 22 03:36:10 uut-ct0 telegraf[6411]: 2025-01-22T03:36:10Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Jan 22 03:36:10 uut-ct0 telegraf[6411]: 2025-01-22T03:36:10Z W! [inputs.diskio] Unable to gather disk name for "sda15": error reading /dev/.udev/db/block:sda15: stat /dev/.udev/db/block:sda15: no such file or directory
Jan 22 03:36:10 uut-ct0 telegraf[6411]: 2025-01-22T03:36:10Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Jan 22 03:36:10 uut-ct0 telegraf[6411]: 2025-01-22T03:36:10Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Jan 22 03:36:10 uut-ct0 telegraf[6411]: 2025-01-22T03:36:10Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Jan 22 03:36:10 uut-ct0 telegraf[6411]: 2025-01-22T03:36:10Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Jan 22 03:36:10 uut-ct0 telegraf[6411]: 2025-01-22T03:36:10Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Jan 22 03:36:10 uut-ct0 telegraf[6411]: 2025-01-22T03:36:10Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Jan 22 03:36:10 uut-ct0 telegraf[6411]: 2025-01-22T03:36:10Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Jan 22 03:36:10 uut-ct0 telegraf[6411]: 2025-01-22T03:36:10Z W! [inputs.diskio] Unable to gather disk name for "sda14": error reading /dev/.udev/db/block:sda14: stat /dev/.udev/db/block:sda14: no such file or directory
Jan 22 03:36:10 uut-ct0 telegraf[6411]: 2025-01-22T03:36:10Z W! [inputs.diskio] Unable to gather disk name for "sda14": error reading /dev/.udev/db/block:sda14: stat /dev/.udev/db/block:sda14: no such file or directory
Jan 22 03:36:10 uut-ct0 telegraf[6411]: 2025-01-22T03:36:10Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Jan 22 03:36:10 uut-ct0 telegraf[6411]: 2025-01-22T03:36:10Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Jan 22 03:36:10 uut-ct0 telegraf[6411]: 2025-01-22T03:36:10Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Jan 22 03:36:10 uut-ct0 telegraf[6411]: 2025-01-22T03:36:10Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Jan 22 03:36:10 uut-ct0 telegraf[6411]: 2025-01-22T03:36:10Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Jan 22 03:36:10 uut-ct0 telegraf[6411]: 2025-01-22T03:36:10Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Jan 22 03:36:10 uut-ct0 telegraf[6411]: 2025-01-22T03:36:10Z W! [inputs.diskio] Unable to gather disk name for "sda15": error reading /dev/.udev/db/block:sda15: stat /dev/.udev/db/block:sda15: no such file or directory
Jan 22 03:36:10 uut-ct0 telegraf[6411]: 2025-01-22T03:36:10Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Jan 22 03:36:10 uut-ct0 telegraf[6411]: 2025-01-22T03:36:10Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Jan 22 03:36:21 uut-ct0 systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 22 03:36:21 uut-ct0 systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
```
</details>

<details>
<summary><b>LOKI Logs</b></summary>

```
Jan 22 03:34:58 uut-ct0 systemd[1]: Started loki.service - Loki service.
Jan 22 03:34:58 uut-ct0 loki[5053]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 22 03:34:58 uut-ct0 loki[5053]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 22 03:34:58 uut-ct0 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 03:34:58 uut-ct0 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 03:35:00 uut-ct0 systemd[1]: loki.service: Scheduled restart job, restart counter is at 1.
Jan 22 03:35:00 uut-ct0 systemd[1]: Stopped loki.service - Loki service.
Jan 22 03:35:00 uut-ct0 systemd[1]: Started loki.service - Loki service.
Jan 22 03:35:00 uut-ct0 loki[5177]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 22 03:35:00 uut-ct0 loki[5177]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 22 03:35:00 uut-ct0 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 03:35:00 uut-ct0 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 03:35:02 uut-ct0 systemd[1]: loki.service: Scheduled restart job, restart counter is at 2.
Jan 22 03:35:02 uut-ct0 systemd[1]: Stopped loki.service - Loki service.
Jan 22 03:35:02 uut-ct0 systemd[1]: Started loki.service - Loki service.
Jan 22 03:35:02 uut-ct0 loki[5184]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 22 03:35:02 uut-ct0 loki[5184]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 22 03:35:02 uut-ct0 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 03:35:02 uut-ct0 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 03:35:04 uut-ct0 systemd[1]: loki.service: Scheduled restart job, restart counter is at 3.
Jan 22 03:35:04 uut-ct0 systemd[1]: Stopped loki.service - Loki service.
Jan 22 03:35:04 uut-ct0 systemd[1]: Started loki.service - Loki service.
Jan 22 03:35:04 uut-ct0 loki[5191]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 22 03:35:04 uut-ct0 loki[5191]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 22 03:35:04 uut-ct0 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 03:35:04 uut-ct0 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 03:35:07 uut-ct0 systemd[1]: loki.service: Scheduled restart job, restart counter is at 4.
Jan 22 03:35:07 uut-ct0 systemd[1]: Stopped loki.service - Loki service.
Jan 22 03:35:07 uut-ct0 systemd[1]: Started loki.service - Loki service.
Jan 22 03:35:07 uut-ct0 loki[5199]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 22 03:35:07 uut-ct0 loki[5199]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 22 03:35:07 uut-ct0 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 03:35:07 uut-ct0 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 03:35:09 uut-ct0 systemd[1]: loki.service: Scheduled restart job, restart counter is at 5.
Jan 22 03:35:09 uut-ct0 systemd[1]: Stopped loki.service - Loki service.
Jan 22 03:35:09 uut-ct0 systemd[1]: Started loki.service - Loki service.
Jan 22 03:35:09 uut-ct0 loki[5206]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 22 03:35:09 uut-ct0 loki[5206]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 22 03:35:09 uut-ct0 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 03:35:09 uut-ct0 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 03:35:11 uut-ct0 systemd[1]: loki.service: Scheduled restart job, restart counter is at 6.
Jan 22 03:35:11 uut-ct0 systemd[1]: Stopped loki.service - Loki service.
Jan 22 03:35:11 uut-ct0 systemd[1]: Started loki.service - Loki service.
Jan 22 03:35:11 uut-ct0 loki[5213]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 22 03:35:11 uut-ct0 loki[5213]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 22 03:35:11 uut-ct0 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 03:35:11 uut-ct0 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 03:35:13 uut-ct0 systemd[1]: loki.service: Scheduled restart job, restart counter is at 7.
Jan 22 03:35:13 uut-ct0 systemd[1]: Stopped loki.service - Loki service.
Jan 22 03:35:13 uut-ct0 systemd[1]: Started loki.service - Loki service.
Jan 22 03:35:13 uut-ct0 loki[5220]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 22 03:35:13 uut-ct0 loki[5220]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 22 03:35:13 uut-ct0 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 03:35:13 uut-ct0 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 03:35:16 uut-ct0 systemd[1]: loki.service: Scheduled restart job, restart counter is at 8.
Jan 22 03:35:16 uut-ct0 systemd[1]: Stopped loki.service - Loki service.
Jan 22 03:35:16 uut-ct0 systemd[1]: Started loki.service - Loki service.
Jan 22 03:35:16 uut-ct0 loki[5227]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 22 03:35:16 uut-ct0 loki[5227]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 22 03:35:16 uut-ct0 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 03:35:16 uut-ct0 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 03:35:18 uut-ct0 systemd[1]: loki.service: Scheduled restart job, restart counter is at 9.
Jan 22 03:35:18 uut-ct0 systemd[1]: Stopped loki.service - Loki service.
Jan 22 03:35:18 uut-ct0 systemd[1]: Started loki.service - Loki service.
Jan 22 03:35:18 uut-ct0 loki[5234]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 22 03:35:18 uut-ct0 loki[5234]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 22 03:35:18 uut-ct0 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 03:35:18 uut-ct0 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 03:35:20 uut-ct0 systemd[1]: loki.service: Scheduled restart job, restart counter is at 10.
Jan 22 03:35:20 uut-ct0 systemd[1]: Stopped loki.service - Loki service.
Jan 22 03:35:20 uut-ct0 systemd[1]: Started loki.service - Loki service.
Jan 22 03:35:20 uut-ct0 loki[5241]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 22 03:35:20 uut-ct0 loki[5241]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 22 03:35:20 uut-ct0 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 03:35:20 uut-ct0 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 03:35:22 uut-ct0 systemd[1]: loki.service: Scheduled restart job, restart counter is at 11.
Jan 22 03:35:22 uut-ct0 systemd[1]: Stopped loki.service - Loki service.
Jan 22 03:35:22 uut-ct0 systemd[1]: Started loki.service - Loki service.
Jan 22 03:35:22 uut-ct0 loki[5248]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 22 03:35:22 uut-ct0 loki[5248]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 22 03:35:22 uut-ct0 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 03:35:22 uut-ct0 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 03:35:25 uut-ct0 systemd[1]: loki.service: Scheduled restart job, restart counter is at 12.
Jan 22 03:35:25 uut-ct0 systemd[1]: Stopped loki.service - Loki service.
Jan 22 03:35:25 uut-ct0 systemd[1]: Started loki.service - Loki service.
Jan 22 03:35:25 uut-ct0 loki[5255]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 22 03:35:25 uut-ct0 loki[5255]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 22 03:35:25 uut-ct0 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 03:35:25 uut-ct0 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 03:35:27 uut-ct0 systemd[1]: loki.service: Scheduled restart job, restart counter is at 13.
Jan 22 03:35:27 uut-ct0 systemd[1]: Stopped loki.service - Loki service.
Jan 22 03:35:27 uut-ct0 systemd[1]: Started loki.service - Loki service.
Jan 22 03:35:27 uut-ct0 loki[5263]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 22 03:35:27 uut-ct0 loki[5263]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 22 03:35:27 uut-ct0 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 03:35:27 uut-ct0 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 03:35:29 uut-ct0 systemd[1]: loki.service: Scheduled restart job, restart counter is at 14.
Jan 22 03:35:29 uut-ct0 systemd[1]: Stopped loki.service - Loki service.
Jan 22 03:35:29 uut-ct0 systemd[1]: Started loki.service - Loki service.
Jan 22 03:35:29 uut-ct0 loki[5270]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 22 03:35:29 uut-ct0 loki[5270]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 22 03:35:29 uut-ct0 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 03:35:29 uut-ct0 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 03:35:31 uut-ct0 systemd[1]: loki.service: Scheduled restart job, restart counter is at 15.
Jan 22 03:35:31 uut-ct0 systemd[1]: Stopped loki.service - Loki service.
Jan 22 03:35:31 uut-ct0 systemd[1]: Started loki.service - Loki service.
Jan 22 03:35:31 uut-ct0 loki[5277]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 22 03:35:31 uut-ct0 loki[5277]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 22 03:35:31 uut-ct0 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 03:35:31 uut-ct0 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 03:35:34 uut-ct0 systemd[1]: loki.service: Scheduled restart job, restart counter is at 16.
Jan 22 03:35:34 uut-ct0 systemd[1]: Stopped loki.service - Loki service.
Jan 22 03:35:34 uut-ct0 systemd[1]: Started loki.service - Loki service.
Jan 22 03:35:34 uut-ct0 loki[5284]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 22 03:35:34 uut-ct0 loki[5284]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 22 03:35:34 uut-ct0 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 03:35:34 uut-ct0 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 03:35:36 uut-ct0 systemd[1]: loki.service: Scheduled restart job, restart counter is at 17.
Jan 22 03:35:36 uut-ct0 systemd[1]: Stopped loki.service - Loki service.
Jan 22 03:35:36 uut-ct0 systemd[1]: Started loki.service - Loki service.
Jan 22 03:35:36 uut-ct0 loki[5331]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 22 03:35:36 uut-ct0 loki[5331]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 22 03:35:36 uut-ct0 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 03:35:36 uut-ct0 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 03:35:38 uut-ct0 systemd[1]: loki.service: Scheduled restart job, restart counter is at 18.
Jan 22 03:35:38 uut-ct0 systemd[1]: Stopped loki.service - Loki service.
Jan 22 03:35:38 uut-ct0 systemd[1]: Started loki.service - Loki service.
Jan 22 03:35:38 uut-ct0 loki[5537]: mkdir /var/lib/loki: permission denied
Jan 22 03:35:38 uut-ct0 loki[5537]: error initialising module: ruler-storage
Jan 22 03:35:38 uut-ct0 loki[5537]: github.com/grafana/dskit/modules.(*Manager).initModule
Jan 22 03:35:38 uut-ct0 loki[5537]:         /src/loki/vendor/github.com/grafana/dskit/modules/modules.go:138
Jan 22 03:35:38 uut-ct0 loki[5537]: github.com/grafana/dskit/modules.(*Manager).InitModuleServices
Jan 22 03:35:38 uut-ct0 loki[5537]:         /src/loki/vendor/github.com/grafana/dskit/modules/modules.go:108
Jan 22 03:35:38 uut-ct0 loki[5537]: github.com/grafana/loki/v3/pkg/loki.(*Loki).Run
Jan 22 03:35:38 uut-ct0 loki[5537]:         /src/loki/pkg/loki/loki.go:492
Jan 22 03:35:38 uut-ct0 loki[5537]: main.main
Jan 22 03:35:38 uut-ct0 loki[5537]:         /src/loki/cmd/loki/main.go:129
Jan 22 03:35:38 uut-ct0 loki[5537]: runtime.main
Jan 22 03:35:38 uut-ct0 loki[5537]:         /usr/local/go/src/runtime/proc.go:272
Jan 22 03:35:38 uut-ct0 loki[5537]: runtime.goexit
Jan 22 03:35:38 uut-ct0 loki[5537]:         /usr/local/go/src/runtime/asm_amd64.s:1700
Jan 22 03:35:38 uut-ct0 loki[5537]: level=info ts=2025-01-22T03:35:38.64067191Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 22 03:35:38 uut-ct0 loki[5537]: level=info ts=2025-01-22T03:35:38.640709179Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 22 03:35:38 uut-ct0 loki[5537]: level=error ts=2025-01-22T03:35:38.644117859Z caller=log.go:216 msg="error running loki" err="mkdir /var/lib/loki: permission denied\nerror initialising module: ruler-storage\ngithub.com/grafana/dskit/modules.(*Manager).initModule\n\t/src/loki/vendor/github.com/grafana/dskit/modules/modules.go:138\ngithub.com/grafana/dskit/modules.(*Manager).InitModuleServices\n\t/src/loki/vendor/github.com/grafana/dskit/modules/modules.go:108\ngithub.com/grafana/loki/v3/pkg/loki.(*Loki).Run\n\t/src/loki/pkg/loki/loki.go:492\nmain.main\n\t/src/loki/cmd/loki/main.go:129\nruntime.main\n\t/usr/local/go/src/runtime/proc.go:272\nruntime.goexit\n\t/usr/local/go/src/runtime/asm_amd64.s:1700"
Jan 22 03:35:38 uut-ct0 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 03:35:38 uut-ct0 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 03:35:40 uut-ct0 systemd[1]: loki.service: Scheduled restart job, restart counter is at 19.
Jan 22 03:35:40 uut-ct0 systemd[1]: Stopped loki.service - Loki service.
Jan 22 03:35:40 uut-ct0 systemd[1]: Started loki.service - Loki service.
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.871014333Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.871339427Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.873699012Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.876530888Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.363µs distinct_users_len=0 distinct_users=
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.876561966Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.877001473Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.877038782Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.877058779Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.877687658Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.882985205Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.884523383Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.887686355Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.887751974Z caller=module_service.go:82 msg=starting module=server
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.887867384Z caller=module_service.go:82 msg=starting module=memberlist-kv
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.88788031Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.887900488Z caller=module_service.go:82 msg=starting module=store
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.887900399Z caller=module_service.go:82 msg=starting module=ring
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.8879033Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.887958407Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.887977268Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.887990916Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=uut-ct0 ring=scheduler
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.888013638Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.888022813Z caller=module_service.go:82 msg=starting module=analytics
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.888025332Z caller=module_service.go:82 msg=starting module=ingester-querier
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.888139222Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.888163378Z caller=module_service.go:82 msg=starting module=ingester
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.888153929Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.888181842Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.888214481Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.888226556Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.888253364Z caller=module_service.go:82 msg=starting module=distributor
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.88825836Z caller=module_service.go:82 msg=starting module=ruler
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.888260649Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=80.509µs errors=false
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.888270948Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.888272717Z caller=ruler.go:533 msg="ruler up and running"
Jan 22 03:35:40 uut-ct0 loki[5716]: level=error ts=2025-01-22T03:35:40.888285794Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.888336666Z caller=module_service.go:82 msg=starting module=compactor
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.888335917Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=uut-ct0 ring=distributor
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.88838218Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.8884464Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=uut-ct0 ring=compactor
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.888449219Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=268.959µs errors=false
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.888455106Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.888464638Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.888471271Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=290.92µs
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.888527665Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.88854357Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.888550263Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.888558693Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.888585989Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.88861082Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.888637725Z caller=wal.go:156 msg=started component=wal
Jan 22 03:35:40 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:40.88869388Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=7.61345116s
Jan 22 03:35:41 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:41.016335405Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Jan 22 03:35:41 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:41.016405936Z caller=module_service.go:82 msg=starting module=query-scheduler
Jan 22 03:35:41 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:41.016476096Z caller=module_service.go:82 msg=starting module=querier
Jan 22 03:35:41 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:41.016506653Z caller=module_service.go:82 msg=starting module=query-frontend
Jan 22 03:35:41 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:41.075122931Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Jan 22 03:35:41 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:41.075202108Z caller=loki.go:542 msg="Loki started" startup_time=222.730231ms
Jan 22 03:35:44 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:44.017469571Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Jan 22 03:35:44 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:44.017485282Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Jan 22 03:35:46 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:46.076066722Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Jan 22 03:35:46 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:46.076126393Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Jan 22 03:35:51 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:35:51.017274466Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Jan 22 03:36:04 uut-ct0 systemd[1]: Stopping loki.service - Loki service...
Jan 22 03:36:04 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:04.71018688Z caller=signals.go:62 msg="=== received SIGINT/SIGTERM ===\n*** exiting"
Jan 22 03:36:04 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:04.710434758Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=compactor
Jan 22 03:36:04 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:04.710529471Z caller=manager.go:267 msg="stopping user managers"
Jan 22 03:36:04 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:04.710539229Z caller=manager.go:281 msg="all user managers stopped"
Jan 22 03:36:04 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:04.710545842Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 22 03:36:04 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:04.710561925Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=compactor
Jan 22 03:36:04 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:04.710566971Z caller=module_service.go:120 msg="module stopped" module=ruler
Jan 22 03:36:04 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:04.710594545Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=compactor
Jan 22 03:36:04 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:04.710757894Z caller=compactor.go:475 msg="compactor exiting"
Jan 22 03:36:04 uut-ct0 loki[5716]: level=error ts=2025-01-22T03:36:04.710783283Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 22 03:36:04 uut-ct0 loki[5716]: level=error ts=2025-01-22T03:36:04.710828737Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 22 03:36:04 uut-ct0 loki[5716]: level=error ts=2025-01-22T03:36:04.710841701Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 22 03:36:04 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:04.710912741Z caller=basic_lifecycler.go:240 component=distributor msg="ring lifecycler is shutting down" ring=distributor
Jan 22 03:36:04 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:04.710929745Z caller=wal.go:144 msg=stopped component=wal
Jan 22 03:36:04 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:04.710941637Z caller=lifecycler.go:594 component=ingester msg="lifecycler loop() exited gracefully" ring=ingester
Jan 22 03:36:04 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:04.710954561Z caller=lifecycler.go:977 component=ingester msg="changing instance state from" old_state=ACTIVE new_state=LEAVING ring=ingester
Jan 22 03:36:04 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:04.710985116Z caller=basic_lifecycler.go:405 component=distributor msg="unregistering instance from ring" ring=distributor
Jan 22 03:36:04 uut-ct0 loki[5716]: level=error ts=2025-01-22T03:36:04.711014001Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 22 03:36:04 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:04.711017135Z caller=basic_lifecycler.go:280 component=distributor msg="instance removed from the ring" ring=distributor
Jan 22 03:36:04 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:04.711034197Z caller=lifecycler.go:1056 component=ingester msg="transfers are disabled"
Jan 22 03:36:04 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:04.71104081Z caller=lifecycler.go:1073 component=ingester msg="lifecycler entering final sleep before shutdown" final_sleep=0s
Jan 22 03:36:04 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:04.711099248Z caller=lifecycler.go:646 component=ingester msg="instance removed from the KV store" ring=ingester
Jan 22 03:36:04 uut-ct0 loki[5716]: level=error ts=2025-01-22T03:36:04.711176061Z caller=compactor.go:534 msg="failed to run compaction" err="context canceled"
Jan 22 03:36:04 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:04.711199184Z caller=compactor.go:592 msg="compactor started"
Jan 22 03:36:04 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:04.711210154Z caller=module_service.go:120 msg="module stopped" module=compactor
Jan 22 03:36:04 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:04.711340995Z caller=module_service.go:120 msg="module stopped" module=distributor
Jan 22 03:36:04 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:04.711417952Z caller=module_service.go:120 msg="module stopped" module=querier
Jan 22 03:36:04 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:04.711420262Z caller=module_service.go:120 msg="module stopped" module=ingester
Jan 22 03:36:04 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:04.711442959Z caller=module_service.go:120 msg="module stopped" module=ingester-querier
Jan 22 03:36:04 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:04.712017893Z caller=table_manager.go:77 index-store=tsdb-2024-05-30 msg="stopping table manager"
Jan 22 03:36:04 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:04.712040375Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 22 03:36:04 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:04.712057607Z caller=module_service.go:120 msg="module stopped" module=store
Jan 22 03:36:05 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:05.211345773Z caller=module_service.go:120 msg="module stopped" module=query-frontend
Jan 22 03:36:05 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:05.211419804Z caller=module_service.go:120 msg="module stopped" module=query-scheduler
Jan 22 03:36:05 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:05.211419999Z caller=module_service.go:120 msg="module stopped" module=query-frontend-tripperware
Jan 22 03:36:05 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:05.211441785Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=scheduler
Jan 22 03:36:05 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:05.211547423Z caller=module_service.go:120 msg="module stopped" module=cache-generation-loader
Jan 22 03:36:05 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:05.211580202Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=scheduler
Jan 22 03:36:05 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:05.211632249Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=scheduler
Jan 22 03:36:05 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:05.211645503Z caller=module_service.go:120 msg="module stopped" module=query-scheduler-ring
Jan 22 03:36:20 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:20.891530008Z caller=module_service.go:120 msg="module stopped" module=analytics
Jan 22 03:36:20 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:20.902657359Z caller=module_service.go:120 msg="module stopped" module=ring
Jan 22 03:36:20 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:20.902705563Z caller=module_service.go:120 msg="module stopped" module=memberlist-kv
Jan 22 03:36:20 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:20.903181528Z caller=modules.go:1917 msg="server stopped"
Jan 22 03:36:20 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:20.903195714Z caller=module_service.go:120 msg="module stopped" module=server
Jan 22 03:36:20 uut-ct0 loki[5716]: level=info ts=2025-01-22T03:36:20.903210822Z caller=loki.go:542 msg="Loki stopped" running_time=40.050739426s
Jan 22 03:36:20 uut-ct0 systemd[1]: loki.service: Deactivated successfully.
Jan 22 03:36:20 uut-ct0 systemd[1]: Stopped loki.service - Loki service.
Jan 22 03:36:20 uut-ct0 systemd[1]: Started loki.service - Loki service.
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:20.987839747Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:20.988072359Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:20.989214272Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:20.991709239Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.743µs distinct_users_len=0 distinct_users=
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:20.991735848Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:20.991993126Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:20.992041466Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:20.992068917Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:20.992496748Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:20.99664915Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:20.997026962Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.00156154Z caller=module_service.go:82 msg=starting module=server
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.0019677Z caller=module_service.go:82 msg=starting module=memberlist-kv
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.001980047Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.002002925Z caller=module_service.go:82 msg=starting module=ring
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.002074358Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.002161319Z caller=module_service.go:82 msg=starting module=ingester-querier
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.002166745Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.00219903Z caller=module_service.go:82 msg=starting module=store
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.002213301Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.002221782Z caller=module_service.go:82 msg=starting module=analytics
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.002272431Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=uut-ct0 ring=scheduler
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.002282349Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.002414746Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.002429863Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.002464538Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.002489464Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.00252189Z caller=module_service.go:82 msg=starting module=ingester
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.002530701Z caller=module_service.go:82 msg=starting module=compactor
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.002545143Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.002579041Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.002593202Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.002646105Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=uut-ct0 ring=compactor
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.002646481Z caller=module_service.go:82 msg=starting module=distributor
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.002652277Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 22 03:36:21 uut-ct0 loki[6491]: level=error ts=2025-01-22T03:36:21.002682679Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.002726996Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.002732706Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.002736869Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=uut-ct0 ring=distributor
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.002763193Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.002806023Z caller=module_service.go:82 msg=starting module=ruler
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.002825309Z caller=ruler.go:533 msg="ruler up and running"
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.002901771Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=358.09µs errors=false
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.002914464Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.003426075Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=882.104µs errors=false
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.003441694Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.003449238Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=905.367µs
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.003493756Z caller=wal.go:156 msg=started component=wal
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.003504942Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.003563761Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.003575939Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=18.164974379s
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.003608714Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.128016377Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.130340306Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.130425745Z caller=module_service.go:82 msg=starting module=query-scheduler
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.130529197Z caller=module_service.go:82 msg=starting module=querier
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.130574061Z caller=module_service.go:82 msg=starting module=query-frontend
Jan 22 03:36:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:21.130688393Z caller=loki.go:542 msg="Loki started" startup_time=176.82152ms
Jan 22 03:36:24 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:24.130642016Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Jan 22 03:36:24 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:24.130779461Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Jan 22 03:36:26 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:26.12912902Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Jan 22 03:36:26 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:26.129181247Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Jan 22 03:36:31 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:31.13132475Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Jan 22 03:36:51 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:51.003633542Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Jan 22 03:36:51 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:51.003657095Z caller=recalculate_owned_streams.go:63 msg="detected ring changes, re-evaluating streams ownership"
Jan 22 03:36:51 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:36:51.003668306Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Jan 22 03:37:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:37:20.992795857Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 22 03:37:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:37:21.004636737Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Jan 22 03:37:21 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:37:21.004663787Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Jan 22 03:37:34 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:37:34.779875778Z caller=roundtrip.go:359 org_id=fake traceID=27e1167238412db1 msg="executing query" type=range query="{job=\"loki.source.journal.read\"}" start=2025-01-22T03:32:34.778393779Z end=2025-01-22T03:37:34.778393779Z start_delta=5m0.001479073s end_delta=1.479354ms length=5m0s step=1000 query_hash=1494052604
Jan 22 03:37:34 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:37:34.780717077Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=false table=index_20110 wait_for_lock=561ns
Jan 22 03:37:34 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:37:34.780735811Z caller=table_manager.go:204 index-store=tsdb-2024-05-30 msg="downloading all files for table" table=index_20110
Jan 22 03:37:34 uut-ct0 loki[6491]: ts=2025-01-22T03:37:34.781008057Z caller=spanlogger.go:111 table-name=index_20110 user=fake caller=log.go:168 level=info msg="init index set" duration=129.14µs success=true
Jan 22 03:37:34 uut-ct0 loki[6491]: ts=2025-01-22T03:37:34.781022324Z caller=spanlogger.go:111 table-name=index_20110 user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=129.14µs
Jan 22 03:37:34 uut-ct0 loki[6491]: ts=2025-01-22T03:37:34.78117905Z caller=spanlogger.go:111 table-name=index_20110 user-id=fake user=fake caller=log.go:168 level=info msg="init index set" duration=144.799µs success=true
Jan 22 03:37:34 uut-ct0 loki[6491]: ts=2025-01-22T03:37:34.781194368Z caller=spanlogger.go:111 table-name=index_20110 user-id=fake user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=144.799µs
Jan 22 03:37:34 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:37:34.78134084Z caller=metrics.go:409 org_id=fake traceID=27e1167238412db1 latency=fast query_type=stats start=2025-01-22T03:32:04Z end=2025-01-22T03:37:34Z start_delta=5m30.781337975s end_delta=781.338245ms length=5m30s duration=688.644µs status=200 query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 total_entries=1
Jan 22 03:37:34 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:37:34.786753209Z caller=engine.go:263 component=querier org_id=fake traceID=27e1167238412db1 msg="executing query" query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 type=range length=5m0s step=1s
Jan 22 03:37:34 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:37:34.792870829Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20110 wait_for_lock=8.956µs
Jan 22 03:37:34 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:37:34.793401005Z caller=metrics.go:237 component=querier org_id=fake traceID=27e1167238412db1 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.014992378s end_delta=14.992549ms step=1s duration=6.590989ms status=200 limit=2 returned_lines=2 throughput=29MB total_bytes=189kB total_bytes_structured_metadata=14kB lines_per_second=270065 total_lines=1780 post_filter_lines=1780 total_entries=2 store_chunks_download_time=0s queue_time=53.89µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=215.941µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=19 ingester_requests=1 ingester_chunk_head_bytes=189kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1780 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 22 03:37:34 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:37:34.795338113Z caller=metrics.go:237 component=frontend org_id=fake traceID=27e1167238412db1 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.01693123s end_delta=16.93138ms step=1s duration=15.272272ms status=200 limit=2 returned_lines=0 throughput=12MB total_bytes=189kB total_bytes_structured_metadata=14kB lines_per_second=116551 total_lines=1780 post_filter_lines=1780 total_entries=2 store_chunks_download_time=0s queue_time=54µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=215.941µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=19 ingester_requests=1 ingester_chunk_head_bytes=189kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1780 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 22 03:37:36 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:37:36.057157351Z caller=roundtrip.go:359 org_id=fake traceID=03c6a7638ea4d828 msg="executing query" type=range query="{job=~\"loki.*|systemd-journal|alloy.*\"}" start=2025-01-22T03:32:35Z end=2025-01-22T03:37:36.055943563Z start_delta=5m1.057154776s end_delta=1.211374ms length=5m1.055943563s step=1000 query_hash=678938088
Jan 22 03:37:36 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:37:36.060639894Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20110 wait_for_lock=9.989µs
Jan 22 03:37:36 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:37:36.060862257Z caller=metrics.go:409 org_id=fake traceID=03c6a7638ea4d828 latency=fast query_type=stats start=2025-01-22T03:32:05Z end=2025-01-22T03:37:36Z start_delta=5m31.060858309s end_delta=60.85858ms length=5m31s duration=3.114228ms status=200 query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 total_entries=1
Jan 22 03:37:36 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:37:36.062396488Z caller=engine.go:263 component=querier org_id=fake traceID=03c6a7638ea4d828 msg="executing query" query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 type=range length=5m1.055943563s step=1s
Jan 22 03:37:36 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:37:36.072229702Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20110 wait_for_lock=9.948µs
Jan 22 03:37:36 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:37:36.072611631Z caller=metrics.go:237 component=querier org_id=fake traceID=03c6a7638ea4d828 latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m1.055943563s start_delta=5m1.072587216s end_delta=16.643813ms step=1s duration=10.136447ms status=200 limit=10 returned_lines=10 throughput=20MB total_bytes=198kB total_bytes_structured_metadata=14kB lines_per_second=178563 total_lines=1810 post_filter_lines=1810 total_entries=10 store_chunks_download_time=0s queue_time=41.086µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=157.713µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=19 ingester_requests=1 ingester_chunk_head_bytes=198kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1810 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 22 03:37:36 uut-ct0 loki[6491]: level=info ts=2025-01-22T03:37:36.077742754Z caller=metrics.go:237 component=frontend org_id=fake traceID=03c6a7638ea4d828 latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m1.055943563s start_delta=5m1.077718039s end_delta=21.774656ms step=1s duration=16.293309ms status=200 limit=10 returned_lines=0 throughput=12MB total_bytes=198kB total_bytes_structured_metadata=14kB lines_per_second=111088 total_lines=1810 post_filter_lines=1810 total_entries=10 store_chunks_download_time=0s queue_time=41µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=157.713µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=19 ingester_requests=1 ingester_chunk_head_bytes=198kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1810 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
```
</details>

<details>
<summary><b>ALLOY Logs</b></summary>

```
Jan 22 03:36:21 uut-ct0 systemd[1]: Started alloy.service - Vendor-agnostic OpenTelemetry Collector distribution with programmable pipelines.
Jan 22 03:36:22 uut-ct0 alloy[6581]: ts=2025-01-22T03:36:22.119717181Z level=info "boringcrypto enabled"=false
Jan 22 03:36:22 uut-ct0 alloy[6581]: ts=2025-01-22T03:36:22.11681659Z level=info source=/go/pkg/mod/github.com/!kim!machine!gun/automemlimit@v0.6.0/memlimit/memlimit.go:170 msg="memory is not limited, skipping: %v" package=github.com/KimMachineGun/automemlimit/memlimit !BADKEY="memory is not limited"
Jan 22 03:36:22 uut-ct0 alloy[6581]: ts=2025-01-22T03:36:22.119820684Z level=info msg="no peer discovery configured: both join and discover peers are empty" service=cluster
Jan 22 03:36:22 uut-ct0 alloy[6581]: ts=2025-01-22T03:36:22.11982985Z level=info msg="starting complete graph evaluation" controller_path=/ controller_id="" trace_id=8a8687bd43ce9b4228c7e6634a430de5
Jan 22 03:36:22 uut-ct0 alloy[6581]: ts=2025-01-22T03:36:22.119842293Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=8a8687bd43ce9b4228c7e6634a430de5 node_id=loki.write.localhost duration=1.212854ms
Jan 22 03:36:22 uut-ct0 alloy[6581]: ts=2025-01-22T03:36:22.119855368Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=8a8687bd43ce9b4228c7e6634a430de5 node_id=logging duration=212.174µs
Jan 22 03:36:22 uut-ct0 alloy[6581]: ts=2025-01-22T03:36:22.119950685Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=8a8687bd43ce9b4228c7e6634a430de5 node_id=remotecfg duration=81µs
Jan 22 03:36:22 uut-ct0 alloy[6581]: ts=2025-01-22T03:36:22.119978096Z level=info msg="applying non-TLS config to HTTP server" service=http
Jan 22 03:36:22 uut-ct0 alloy[6581]: ts=2025-01-22T03:36:22.119988876Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=8a8687bd43ce9b4228c7e6634a430de5 node_id=http duration=18.585µs
Jan 22 03:36:22 uut-ct0 alloy[6581]: ts=2025-01-22T03:36:22.120052164Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=8a8687bd43ce9b4228c7e6634a430de5 node_id=cluster duration=3.166µs
Jan 22 03:36:22 uut-ct0 alloy[6581]: ts=2025-01-22T03:36:22.120069195Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=8a8687bd43ce9b4228c7e6634a430de5 node_id=otel duration=2.785µs
Jan 22 03:36:22 uut-ct0 alloy[6581]: ts=2025-01-22T03:36:22.120097227Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=8a8687bd43ce9b4228c7e6634a430de5 node_id=livedebugging duration=15.529µs
Jan 22 03:36:22 uut-ct0 alloy[6581]: ts=2025-01-22T03:36:22.120115762Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=8a8687bd43ce9b4228c7e6634a430de5 node_id=ui duration=2.815µs
Jan 22 03:36:22 uut-ct0 alloy[6581]: ts=2025-01-22T03:36:22.120134346Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=8a8687bd43ce9b4228c7e6634a430de5 node_id=labelstore duration=5.239µs
Jan 22 03:36:22 uut-ct0 alloy[6581]: ts=2025-01-22T03:36:22.120493564Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=8a8687bd43ce9b4228c7e6634a430de5 node_id=loki.relabel.journal duration=347.887µs
Jan 22 03:36:22 uut-ct0 alloy[6581]: ts=2025-01-22T03:36:22.122443127Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=8a8687bd43ce9b4228c7e6634a430de5 node_id=loki.source.journal.read duration=1.912565ms
Jan 22 03:36:22 uut-ct0 alloy[6581]: ts=2025-01-22T03:36:22.122481108Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=8a8687bd43ce9b4228c7e6634a430de5 node_id=tracing duration=9.899µs
Jan 22 03:36:22 uut-ct0 alloy[6581]: ts=2025-01-22T03:36:22.122641656Z level=info msg="finished complete graph evaluation" controller_path=/ controller_id="" trace_id=8a8687bd43ce9b4228c7e6634a430de5 duration=4.326932ms
Jan 22 03:36:22 uut-ct0 alloy[6581]: ts=2025-01-22T03:36:22.122789231Z level=info msg="scheduling loaded components and services"
Jan 22 03:36:22 uut-ct0 alloy[6581]: ts=2025-01-22T03:36:22.123962702Z level=info msg="now listening for http traffic" service=http addr=0.0.0.0:12345
Jan 22 03:36:22 uut-ct0 alloy[6581]: ts=2025-01-22T03:36:22.12403743Z level=info msg="starting cluster node" service=cluster peers_count=0 peers="" advertise_addr=127.0.0.1:12345
Jan 22 03:36:22 uut-ct0 alloy[6581]: ts=2025-01-22T03:36:22.124143908Z level=info msg="peers changed" service=cluster peers_count=1 peers=uut-ct0
Jan 22 03:36:23 uut-ct0 alloy[6581]: ts=2025-01-22T03:36:23.124357016Z level=info msg="peers changed" service=cluster peers_count=1 peers=uut-ct0
```
</details>


## Process Information

<details>
<summary><b>INFLUXD Processes</b></summary>

```
COMMAND  PID     USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
influxd 6323 influxdb  cwd       DIR               0,57      4096 227628 /
influxd 6323 influxdb  rtd       DIR               0,57      4096 227628 /
influxd 6323 influxdb  txt       REG               0,57 121321064 600742 /usr/bin/influxd
influxd 6323 influxdb  mem       REG               0,57   4194304 601036 /var/lib/influxdb/engine/data/d9ed30f5e8509a43/_series/07/0000
influxd 6323 influxdb  mem       REG               0,57   4194304 601033 /var/lib/influxdb/engine/data/d9ed30f5e8509a43/_series/06/0000
influxd 6323 influxdb  mem       REG               0,57   4194304 601031 /var/lib/influxdb/engine/data/d9ed30f5e8509a43/_series/05/0000
influxd 6323 influxdb  mem       REG               0,57   4194304 601030 /var/lib/influxdb/engine/data/d9ed30f5e8509a43/_series/04/0000
influxd 6323 influxdb  mem       REG               0,57   4194304 601029 /var/lib/influxdb/engine/data/d9ed30f5e8509a43/_series/03/0000
influxd 6323 influxdb  mem       REG               0,57   4194304 601014 /var/lib/influxdb/engine/data/d9ed30f5e8509a43/_series/02/0000
influxd 6323 influxdb  mem       REG               0,57   4194304 600990 /var/lib/influxdb/engine/data/d9ed30f5e8509a43/_series/01/0000
influxd 6323 influxdb  mem       REG               0,57   4194304 600891 /var/lib/influxdb/engine/data/d9ed30f5e8509a43/_series/00/0000
influxd 6323 influxdb  mem-W     REG               0,57    131072 600837 /var/lib/influxdb/influxd.bolt
influxd 6323 influxdb    0r      CHR                1,3       0t0     56 /dev/null
influxd 6323 influxdb    1u     unix 0xffff91e381cd3740       0t0 205047 type=STREAM (CONNECTED)
influxd 6323 influxdb    2u     unix 0xffff91e381cd3740       0t0 205047 type=STREAM (CONNECTED)
influxd 6323 influxdb    3uW     REG               0,57    131072 600837 /var/lib/influxdb/influxd.bolt
influxd 6323 influxdb    4u  a_inode               0,14         0  12422 [eventpoll:5,8,9]
influxd 6323 influxdb    5r     FIFO               0,13       0t0 203359 pipe
influxd 6323 influxdb    6w     FIFO               0,13       0t0 203359 pipe
influxd 6323 influxdb    7u      REG               0,57    122880 600849 /var/lib/influxdb/influxd.sqlite
influxd 6323 influxdb    8u     IPv6             205082       0t0    TCP *:8086 (LISTEN)
influxd 6323 influxdb    9u     IPv6             212159       0t0    TCP localhost:8086->localhost:36316 (ESTABLISHED)
influxd 6323 influxdb   10w      REG               0,57   4194304 600891 /var/lib/influxdb/engine/data/d9ed30f5e8509a43/_series/00/0000
influxd 6323 influxdb   11w      REG               0,57   4194304 600990 /var/lib/influxdb/engine/data/d9ed30f5e8509a43/_series/01/0000
influxd 6323 influxdb   12w      REG               0,57   4194304 601014 /var/lib/influxdb/engine/data/d9ed30f5e8509a43/_series/02/0000
influxd 6323 influxdb   13w      REG               0,57   4194304 601029 /var/lib/influxdb/engine/data/d9ed30f5e8509a43/_series/03/0000
influxd 6323 influxdb   14w      REG               0,57   4194304 601030 /var/lib/influxdb/engine/data/d9ed30f5e8509a43/_series/04/0000
influxd 6323 influxdb   15w      REG               0,57   4194304 601031 /var/lib/influxdb/engine/data/d9ed30f5e8509a43/_series/05/0000
influxd 6323 influxdb   16w      REG               0,57   4194304 601033 /var/lib/influxdb/engine/data/d9ed30f5e8509a43/_series/06/0000
influxd 6323 influxdb   17w      REG               0,57   4194304 601036 /var/lib/influxdb/engine/data/d9ed30f5e8509a43/_series/07/0000
influxd 6323 influxdb   18w      REG               0,57        63 601042 /var/lib/influxdb/engine/data/d9ed30f5e8509a43/autogen/1/index/2/L0-00000001.tsl
influxd 6323 influxdb   19w      REG               0,57        99 601037 /var/lib/influxdb/engine/data/d9ed30f5e8509a43/autogen/1/index/3/L0-00000001.tsl
influxd 6323 influxdb   20w      REG               0,57        90 601038 /var/lib/influxdb/engine/data/d9ed30f5e8509a43/autogen/1/index/1/L0-00000001.tsl
influxd 6323 influxdb   21w      REG               0,57        63 601039 /var/lib/influxdb/engine/data/d9ed30f5e8509a43/autogen/1/index/0/L0-00000001.tsl
influxd 6323 influxdb   22w      REG               0,57        90 601045 /var/lib/influxdb/engine/data/d9ed30f5e8509a43/autogen/1/index/4/L0-00000001.tsl
influxd 6323 influxdb   23w      REG               0,57        63 601048 /var/lib/influxdb/engine/data/d9ed30f5e8509a43/autogen/1/index/5/L0-00000001.tsl
influxd 6323 influxdb   24w      REG               0,57        81 601051 /var/lib/influxdb/engine/data/d9ed30f5e8509a43/autogen/1/index/7/L0-00000001.tsl
influxd 6323 influxdb   25u      REG               0,57     97301 601054 /var/lib/influxdb/engine/wal/d9ed30f5e8509a43/autogen/1/_00001.wal
influxd 6323 influxdb   26w      REG               0,57        81 601047 /var/lib/influxdb/engine/data/d9ed30f5e8509a43/autogen/1/index/6/L0-00000001.tsl
```
</details>

<details>
<summary><b>TELEGRAF Processes</b></summary>

```
COMMAND   PID     USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
telegraf 6411 telegraf  cwd       DIR               0,57      4096 227628 /
telegraf 6411 telegraf  rtd       DIR               0,57      4096 227628 /
telegraf 6411 telegraf  txt       REG               0,57 277479576 600888 /usr/bin/telegraf
telegraf 6411 telegraf    0r      CHR                1,3       0t0     56 /dev/null
telegraf 6411 telegraf    1u     unix 0xffff91e396574400       0t0 206670 type=STREAM (CONNECTED)
telegraf 6411 telegraf    2u     unix 0xffff91e396574400       0t0 206670 type=STREAM (CONNECTED)
telegraf 6411 telegraf    3u     unix 0xffff91e374368cc0       0t0 204652 type=DGRAM (CONNECTED)
telegraf 6411 telegraf    4u  a_inode               0,14         0  12422 [eventpoll:3,5,21]
telegraf 6411 telegraf    5u  a_inode               0,14         0  12422 [eventfd:38]
telegraf 6411 telegraf    6u  a_inode               0,14         0  12422 [pidfd:1]
telegraf 6411 telegraf    7u  a_inode               0,14         0  12422 [pidfd:29]
telegraf 6411 telegraf    8u  a_inode               0,14         0  12422 [pidfd:47]
telegraf 6411 telegraf    9u  a_inode               0,14         0  12422 [pidfd:50]
telegraf 6411 telegraf   10u  a_inode               0,14         0  12422 [pidfd:53]
telegraf 6411 telegraf   11u  a_inode               0,14         0  12422 [pidfd:60]
telegraf 6411 telegraf   12u  a_inode               0,14         0  12422 [pidfd]
telegraf 6411 telegraf   13u  a_inode               0,14         0  12422 [pidfd:6323]
telegraf 6411 telegraf   14u  a_inode               0,14         0  12422 [pidfd]
telegraf 6411 telegraf   15u  a_inode               0,14         0  12422 [pidfd]
telegraf 6411 telegraf   16u  a_inode               0,14         0  12422 [pidfd]
telegraf 6411 telegraf   17u  a_inode               0,14         0  12422 [pidfd]
telegraf 6411 telegraf   18u  a_inode               0,14         0  12422 [pidfd]
telegraf 6411 telegraf   19u  a_inode               0,14         0  12422 [pidfd]
telegraf 6411 telegraf   20u  a_inode               0,14         0  12422 [pidfd:6411]
telegraf 6411 telegraf   21u     IPv4             210456       0t0    TCP localhost:36316->localhost:8086 (ESTABLISHED)
```
</details>

<details>
<summary><b>LOKI Processes</b></summary>

```
COMMAND  PID USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
loki    6491 loki  cwd       DIR               0,57      4096 227628 /
loki    6491 loki  rtd       DIR               0,57      4096 227628 /
loki    6491 loki  txt       REG               0,57 102408344 600954 /usr/bin/loki
loki    6491 loki    0r      CHR                1,3       0t0     56 /dev/null
loki    6491 loki    1u     unix 0xffff91e396571980       0t0 212525 type=STREAM (CONNECTED)
loki    6491 loki    2u     unix 0xffff91e396571980       0t0 212525 type=STREAM (CONNECTED)
loki    6491 loki    3u     unix 0xffff91e3967d6e80       0t0 211133 @00047 type=DGRAM (UNCONNECTED)
loki    6491 loki    4u  a_inode               0,14         0  12422 [eventpoll:3,5,6,7,8,9,10,13,14,15,16,17,18,19,20,21,22,25,26,27,28]
loki    6491 loki    5u  a_inode               0,14         0  12422 [eventfd:37]
loki    6491 loki    6u     IPv4             211217       0t0    UDP localhost:40031->localhost:6831 
loki    6491 loki    7u     unix 0xffff91e3967d7b40       0t0 211135 type=DGRAM (CONNECTED)
loki    6491 loki    8u     IPv6             212596       0t0    TCP *:3100 (LISTEN)
loki    6491 loki    9u     IPv6             212597       0t0    TCP *:9095 (LISTEN)
loki    6491 loki   10u     IPv4             211219       0t0    TCP localhost:45854->localhost:9095 (ESTABLISHED)
loki    6491 loki   11w      REG               0,57         0 600975 /tmp/loki/tsdb-shipper-active/wal/filesystem_2024-05-30/1737516980/00000000
loki    6491 loki   12w      REG               0,57    244936 601003 /tmp/loki/wal/00000001
loki    6491 loki   13u     IPv6             212633       0t0    TCP localhost:9095->localhost:45854 (ESTABLISHED)
loki    6491 loki   14u     IPv4             215210       0t0    TCP localhost:45870->localhost:9095 (ESTABLISHED)
loki    6491 loki   15u     IPv6             215211       0t0    TCP localhost:9095->localhost:45870 (ESTABLISHED)
loki    6491 loki   16u     IPv6             215566       0t0    TCP localhost:3100->localhost:46850 (ESTABLISHED)
loki    6491 loki   17u     IPv4             217108       0t0    TCP localhost:45902->localhost:9095 (ESTABLISHED)
loki    6491 loki   18u     IPv6             217110       0t0    TCP localhost:9095->localhost:45902 (ESTABLISHED)
loki    6491 loki   19u     IPv4             214878       0t0    TCP localhost:45918->localhost:9095 (ESTABLISHED)
loki    6491 loki   20u     IPv6             214879       0t0    TCP localhost:9095->localhost:45918 (ESTABLISHED)
loki    6491 loki   21u     IPv4             222029       0t0    TCP localhost:46696->localhost:9095 (ESTABLISHED)
loki    6491 loki   22u     IPv6             222823       0t0    TCP localhost:9095->localhost:46696 (ESTABLISHED)
loki    6491 loki   25u     IPv4             315430       0t0    TCP uut-ct0:58062->uut-ct0:9095 (ESTABLISHED)
loki    6491 loki   26u     IPv6             315431       0t0    TCP uut-ct0:9095->uut-ct0:58062 (ESTABLISHED)
loki    6491 loki   27u     IPv4             315433       0t0    TCP localhost:37654->localhost:9095 (ESTABLISHED)
loki    6491 loki   28u     IPv6             315434       0t0    TCP localhost:9095->localhost:37654 (ESTABLISHED)
```
</details>

<details>
<summary><b>ALLOY Processes</b></summary>

```
COMMAND  PID  USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
alloy   6581 alloy  cwd       DIR               0,57      4096 630170 /var/lib/alloy
alloy   6581 alloy  rtd       DIR               0,57      4096 227628 /
alloy   6581 alloy  txt       REG               0,57 303806752 601004 /usr/bin/alloy
alloy   6581 alloy  mem       REG               0,57   8388608 599627 /var/log/journal/3524fbc5ac87493c8aaf1be0cf2f87da/system.journal
alloy   6581 alloy  mem       REG               0,57    157768 820678 /usr/lib/x86_64-linux-gnu/libgpg-error.so.0.33.1
alloy   6581 alloy  mem       REG               0,57    149952 820684 /usr/lib/x86_64-linux-gnu/liblz4.so.1.9.4
alloy   6581 alloy  mem       REG               0,57    763816 820750 /usr/lib/x86_64-linux-gnu/libzstd.so.1.5.4
alloy   6581 alloy  mem       REG               0,57    190456 820686 /usr/lib/x86_64-linux-gnu/liblzma.so.5.4.1
alloy   6581 alloy  mem       REG               0,57   1332480 820672 /usr/lib/x86_64-linux-gnu/libgcrypt.so.20.4.1
alloy   6581 alloy  mem       REG               0,57     47288 820653 /usr/lib/x86_64-linux-gnu/libcap.so.2.66
alloy   6581 alloy  mem       REG               0,57    844736 820730 /usr/lib/x86_64-linux-gnu/libsystemd.so.0.35.0
alloy   6581 alloy  mem       REG               0,57   1922136 820648 /usr/lib/x86_64-linux-gnu/libc.so.6
alloy   6581 alloy  mem       REG               0,57     14480 820661 /usr/lib/x86_64-linux-gnu/libdl.so.2
alloy   6581 alloy  mem       REG               0,57     14480 820715 /usr/lib/x86_64-linux-gnu/libpthread.so.0
alloy   6581 alloy  mem       REG               0,57    210904 820629 /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2
alloy   6581 alloy    0r      CHR                1,3       0t0     56 /dev/null
alloy   6581 alloy    1u     unix 0xffff91e37436ea40       0t0 213541 type=STREAM (CONNECTED)
alloy   6581 alloy    2u     unix 0xffff91e37436ea40       0t0 213541 type=STREAM (CONNECTED)
alloy   6581 alloy    3u     IPv6             213712       0t0    TCP *:12345 (LISTEN)
alloy   6581 alloy    4u  a_inode               0,14         0  12422 [eventpoll:3,5,9]
alloy   6581 alloy    5r     FIFO               0,13       0t0 213547 pipe
alloy   6581 alloy    6w     FIFO               0,13       0t0 213547 pipe
alloy   6581 alloy    7r  a_inode               0,14         0  12422 inotify
alloy   6581 alloy    8r      REG               0,57   8388608 599627 /var/log/journal/3524fbc5ac87493c8aaf1be0cf2f87da/system.journal
alloy   6581 alloy    9u     IPv4             215565       0t0    TCP localhost:46850->localhost:3100 (ESTABLISHED)
```
</details>

