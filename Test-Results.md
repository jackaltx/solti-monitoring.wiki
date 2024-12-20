# Test Results: 2024-12-20T06:40:47Z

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
Dec 20 06:38:44 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 06:38:46 debian-instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 20 06:38:46 debian-instance influxd-systemd-start.sh[2262]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 20 06:38:46 debian-instance influxd-systemd-start.sh[2261]: ts=2024-12-20T06:38:46.760094Z lvl=info msg="Welcome to InfluxDB" log_id=0t_hUcul000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Dec 20 06:38:46 debian-instance influxd-systemd-start.sh[2261]: ts=2024-12-20T06:38:46.762087Z lvl=info msg="Resources opened" log_id=0t_hUcul000 service=bolt path=/var/lib/influxdb/influxd.bolt
Dec 20 06:38:46 debian-instance influxd-systemd-start.sh[2261]: ts=2024-12-20T06:38:46.762188Z lvl=info msg="Resources opened" log_id=0t_hUcul000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Dec 20 06:38:46 debian-instance influxd-systemd-start.sh[2261]: ts=2024-12-20T06:38:46.762520Z lvl=info msg="Bringing up metadata migrations" log_id=0t_hUcul000 service="KV migrations" migration_count=20
Dec 20 06:38:46 debian-instance influxd-systemd-start.sh[2277]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 20 06:38:46 debian-instance influxd-systemd-start.sh[2261]: ts=2024-12-20T06:38:46.795752Z lvl=info msg="Bringing up metadata migrations" log_id=0t_hUcul000 service="SQL migrations" migration_count=8
Dec 20 06:38:46 debian-instance influxd-systemd-start.sh[2261]: ts=2024-12-20T06:38:46.821648Z lvl=info msg="Using data dir" log_id=0t_hUcul000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Dec 20 06:38:46 debian-instance influxd-systemd-start.sh[2261]: ts=2024-12-20T06:38:46.821773Z lvl=info msg="Compaction settings" log_id=0t_hUcul000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Dec 20 06:38:46 debian-instance influxd-systemd-start.sh[2261]: ts=2024-12-20T06:38:46.821782Z lvl=info msg="Open store (start)" log_id=0t_hUcul000 service=storage-engine service=store op_name=tsdb_open op_event=start
Dec 20 06:38:46 debian-instance influxd-systemd-start.sh[2261]: ts=2024-12-20T06:38:46.821838Z lvl=info msg="Open store (end)" log_id=0t_hUcul000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.057ms
Dec 20 06:38:46 debian-instance influxd-systemd-start.sh[2261]: ts=2024-12-20T06:38:46.821864Z lvl=info msg="Starting retention policy enforcement service" log_id=0t_hUcul000 service=retention check_interval=30m
Dec 20 06:38:46 debian-instance influxd-systemd-start.sh[2261]: ts=2024-12-20T06:38:46.821876Z lvl=info msg="Starting precreation service" log_id=0t_hUcul000 service=shard-precreation check_interval=10m advance_period=30m
Dec 20 06:38:46 debian-instance influxd-systemd-start.sh[2261]: ts=2024-12-20T06:38:46.822511Z lvl=info msg="Starting query controller" log_id=0t_hUcul000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Dec 20 06:38:46 debian-instance influxd-systemd-start.sh[2261]: ts=2024-12-20T06:38:46.824065Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0t_hUcul000 max_select_point=0 max_select_series=0 max_select_buckets=0
Dec 20 06:38:46 debian-instance influxd-systemd-start.sh[2261]: ts=2024-12-20T06:38:46.827244Z lvl=info msg=Listening log_id=0t_hUcul000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Dec 20 06:38:46 debian-instance influxd-systemd-start.sh[2287]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 20 06:38:46 debian-instance influxd-systemd-start.sh[2260]: InfluxDB started
Dec 20 06:38:46 debian-instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 20 06:39:10 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 06:39:10 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 06:39:27 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 06:39:27 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 06:39:27 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 06:39:27 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 06:39:38 debian-instance systemd[1]: Stopping influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 20 06:39:38 debian-instance systemd[1]: influxdb.service: Deactivated successfully.
Dec 20 06:39:38 debian-instance systemd[1]: Stopped influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 20 06:39:38 debian-instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 20 06:39:38 debian-instance influxd-systemd-start.sh[6013]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 20 06:39:38 debian-instance influxd-systemd-start.sh[6012]: ts=2024-12-20T06:39:38.550006Z lvl=info msg="Welcome to InfluxDB" log_id=0t_hXnDG000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Dec 20 06:39:38 debian-instance influxd-systemd-start.sh[6012]: ts=2024-12-20T06:39:38.550597Z lvl=info msg="Resources opened" log_id=0t_hXnDG000 service=bolt path=/var/lib/influxdb/influxd.bolt
Dec 20 06:39:38 debian-instance influxd-systemd-start.sh[6012]: ts=2024-12-20T06:39:38.550659Z lvl=info msg="Resources opened" log_id=0t_hXnDG000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Dec 20 06:39:38 debian-instance influxd-systemd-start.sh[6012]: ts=2024-12-20T06:39:38.552344Z lvl=info msg="Checking InfluxDB metadata for prior version." log_id=0t_hXnDG000 bolt_path=/var/lib/influxdb/influxd.bolt
Dec 20 06:39:38 debian-instance influxd-systemd-start.sh[6012]: ts=2024-12-20T06:39:38.552414Z lvl=info msg="Using data dir" log_id=0t_hXnDG000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Dec 20 06:39:38 debian-instance influxd-systemd-start.sh[6012]: ts=2024-12-20T06:39:38.552427Z lvl=info msg="Compaction settings" log_id=0t_hXnDG000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Dec 20 06:39:38 debian-instance influxd-systemd-start.sh[6012]: ts=2024-12-20T06:39:38.552453Z lvl=info msg="Open store (start)" log_id=0t_hXnDG000 service=storage-engine service=store op_name=tsdb_open op_event=start
Dec 20 06:39:38 debian-instance influxd-systemd-start.sh[6012]: ts=2024-12-20T06:39:38.552542Z lvl=info msg="Open store (end)" log_id=0t_hXnDG000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.109ms
Dec 20 06:39:38 debian-instance influxd-systemd-start.sh[6012]: ts=2024-12-20T06:39:38.552570Z lvl=info msg="Starting retention policy enforcement service" log_id=0t_hXnDG000 service=retention check_interval=30m
Dec 20 06:39:38 debian-instance influxd-systemd-start.sh[6012]: ts=2024-12-20T06:39:38.552586Z lvl=info msg="Starting precreation service" log_id=0t_hXnDG000 service=shard-precreation check_interval=10m advance_period=30m
Dec 20 06:39:38 debian-instance influxd-systemd-start.sh[6012]: ts=2024-12-20T06:39:38.553122Z lvl=info msg="Starting query controller" log_id=0t_hXnDG000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Dec 20 06:39:38 debian-instance influxd-systemd-start.sh[6012]: ts=2024-12-20T06:39:38.554557Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0t_hXnDG000 max_select_point=0 max_select_series=0 max_select_buckets=0
Dec 20 06:39:38 debian-instance influxd-systemd-start.sh[6012]: ts=2024-12-20T06:39:38.559558Z lvl=info msg=Listening log_id=0t_hXnDG000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Dec 20 06:39:38 debian-instance influxd-systemd-start.sh[6027]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 20 06:39:38 debian-instance influxd-systemd-start.sh[6038]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 20 06:39:38 debian-instance influxd-systemd-start.sh[6011]: InfluxDB started
Dec 20 06:39:38 debian-instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 20 06:39:39 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 06:39:49 debian-instance influxd-systemd-start.sh[6012]: ts=2024-12-20T06:39:49.259697Z lvl=info msg="index opened with 8 partitions" log_id=0t_hXnDG000 service=storage-engine index=tsi
Dec 20 06:39:49 debian-instance influxd-systemd-start.sh[6012]: ts=2024-12-20T06:39:49.259997Z lvl=info msg="loading changes (start)" log_id=0t_hXnDG000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/75f313337033cb8c/autogen/1/fields.idxl op_event=start
Dec 20 06:39:49 debian-instance influxd-systemd-start.sh[6012]: ts=2024-12-20T06:39:49.260057Z lvl=info msg="loading changes (end)" log_id=0t_hXnDG000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/75f313337033cb8c/autogen/1/fields.idxl op_event=end op_elapsed=0.063ms
Dec 20 06:39:49 debian-instance influxd-systemd-start.sh[6012]: ts=2024-12-20T06:39:49.260251Z lvl=info msg="Reindexing TSM data" log_id=0t_hXnDG000 service=storage-engine engine=tsm1 db_shard_id=1
Dec 20 06:39:49 debian-instance influxd-systemd-start.sh[6012]: ts=2024-12-20T06:39:49.260264Z lvl=info msg="Reindexing WAL data" log_id=0t_hXnDG000 service=storage-engine engine=tsm1 db_shard_id=1
Dec 20 06:39:49 debian-instance influxd-systemd-start.sh[6012]: ts=2024-12-20T06:39:49.269972Z lvl=info msg="saving field index changes (start)" log_id=0t_hXnDG000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Dec 20 06:39:49 debian-instance influxd-systemd-start.sh[6012]: ts=2024-12-20T06:39:49.270771Z lvl=info msg="saving field index changes (end)" log_id=0t_hXnDG000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.810ms
Dec 20 06:39:59 debian-instance influxd-systemd-start.sh[6012]: ts=2024-12-20T06:39:59.245316Z lvl=info msg="saving field index changes (start)" log_id=0t_hXnDG000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Dec 20 06:39:59 debian-instance influxd-systemd-start.sh[6012]: ts=2024-12-20T06:39:59.245879Z lvl=info msg="saving field index changes (end)" log_id=0t_hXnDG000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.565ms
Dec 20 06:40:09 debian-instance influxd-systemd-start.sh[6012]: ts=2024-12-20T06:40:09.243886Z lvl=info msg="saving field index changes (start)" log_id=0t_hXnDG000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Dec 20 06:40:09 debian-instance influxd-systemd-start.sh[6012]: ts=2024-12-20T06:40:09.244620Z lvl=info msg="saving field index changes (end)" log_id=0t_hXnDG000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.737ms
Dec 20 06:40:10 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 06:40:10 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring:
```
</details>

<details>
<summary><b>TELEGRAF Logs</b></summary>

```
Dec 20 06:39:10 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 06:39:10 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 06:39:27 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 06:39:27 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 06:39:27 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 06:39:27 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 06:39:39 debian-instance systemd[1]: Starting telegraf.service - Telegraf...
Dec 20 06:39:39 debian-instance telegraf[6097]: 2024-12-20T06:39:39Z I! Loading config: /etc/telegraf/telegraf.conf
Dec 20 06:39:39 debian-instance telegraf[6097]: 2024-12-20T06:39:39Z I! Loading config: /etc/telegraf/telegraf.d/inputs.conf
Dec 20 06:39:39 debian-instance telegraf[6097]: 2024-12-20T06:39:39Z I! Loading config: /etc/telegraf/telegraf.d/output-localhost.conf
Dec 20 06:39:39 debian-instance telegraf[6097]: 2024-12-20T06:39:39Z I! Starting Telegraf 1.33.0 brought to you by InfluxData the makers of InfluxDB
Dec 20 06:39:39 debian-instance telegraf[6097]: 2024-12-20T06:39:39Z I! Available plugins: 236 inputs, 9 aggregators, 33 processors, 26 parsers, 63 outputs, 6 secret-stores
Dec 20 06:39:39 debian-instance telegraf[6097]: 2024-12-20T06:39:39Z I! Loaded inputs: cpu (2x) disk (2x) diskio (2x) interrupts kernel (2x) linux_sysctl_fs mem (2x) net netstat nstat processes (2x) swap (2x) system (2x)
Dec 20 06:39:39 debian-instance telegraf[6097]: 2024-12-20T06:39:39Z I! Loaded aggregators:
Dec 20 06:39:39 debian-instance telegraf[6097]: 2024-12-20T06:39:39Z I! Loaded processors:
Dec 20 06:39:39 debian-instance telegraf[6097]: 2024-12-20T06:39:39Z I! Loaded secretstores:
Dec 20 06:39:39 debian-instance telegraf[6097]: 2024-12-20T06:39:39Z I! Loaded outputs: influxdb_v2
Dec 20 06:39:39 debian-instance telegraf[6097]: 2024-12-20T06:39:39Z I! Tags enabled: host=debian-instance
Dec 20 06:39:39 debian-instance telegraf[6097]: 2024-12-20T06:39:39Z I! [agent] Config: Interval:10s, Quiet:false, Hostname:"debian-instance", Flush Interval:10s
Dec 20 06:39:39 debian-instance telegraf[6097]: 2024-12-20T06:39:39Z W! DeprecationWarning: Value "false" for option "ignore_protocol_stats" of plugin "inputs.net" deprecated since version 1.27.3 and will be removed in 1.36.0: use the 'inputs.nstat' plugin instead for protocol stats
Dec 20 06:39:39 debian-instance systemd[1]: Started telegraf.service - Telegraf.
Dec 20 06:39:39 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 06:39:40 debian-instance telegraf[6097]: 2024-12-20T06:39:40Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Dec 20 06:39:40 debian-instance telegraf[6097]: 2024-12-20T06:39:40Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Dec 20 06:39:40 debian-instance telegraf[6097]: 2024-12-20T06:39:40Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Dec 20 06:39:40 debian-instance telegraf[6097]: 2024-12-20T06:39:40Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Dec 20 06:39:40 debian-instance telegraf[6097]: 2024-12-20T06:39:40Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Dec 20 06:39:40 debian-instance telegraf[6097]: 2024-12-20T06:39:40Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Dec 20 06:39:40 debian-instance telegraf[6097]: 2024-12-20T06:39:40Z W! [inputs.diskio] Unable to gather disk name for "sda14": error reading /dev/.udev/db/block:sda14: stat /dev/.udev/db/block:sda14: no such file or directory
Dec 20 06:39:40 debian-instance telegraf[6097]: 2024-12-20T06:39:40Z W! [inputs.diskio] Unable to gather disk name for "sda15": error reading /dev/.udev/db/block:sda15: stat /dev/.udev/db/block:sda15: no such file or directory
Dec 20 06:39:40 debian-instance telegraf[6097]: 2024-12-20T06:39:40Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Dec 20 06:39:40 debian-instance telegraf[6097]: 2024-12-20T06:39:40Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Dec 20 06:39:40 debian-instance telegraf[6097]: 2024-12-20T06:39:40Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Dec 20 06:39:40 debian-instance telegraf[6097]: 2024-12-20T06:39:40Z W! [inputs.diskio] Unable to gather disk name for "sda15": error reading /dev/.udev/db/block:sda15: stat /dev/.udev/db/block:sda15: no such file or directory
Dec 20 06:39:40 debian-instance telegraf[6097]: 2024-12-20T06:39:40Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Dec 20 06:39:40 debian-instance telegraf[6097]: 2024-12-20T06:39:40Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Dec 20 06:39:40 debian-instance telegraf[6097]: 2024-12-20T06:39:40Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Dec 20 06:39:40 debian-instance telegraf[6097]: 2024-12-20T06:39:40Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Dec 20 06:39:40 debian-instance telegraf[6097]: 2024-12-20T06:39:40Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Dec 20 06:39:40 debian-instance telegraf[6097]: 2024-12-20T06:39:40Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Dec 20 06:39:40 debian-instance telegraf[6097]: 2024-12-20T06:39:40Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Dec 20 06:39:40 debian-instance telegraf[6097]: 2024-12-20T06:39:40Z W! [inputs.diskio] Unable to gather disk name for "sda14": error reading /dev/.udev/db/block:sda14: stat /dev/.udev/db/block:sda14: no such file or directory
Dec 20 06:40:10 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 06:40:10 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
```
</details>

<details>
<summary><b>LOKI Logs</b></summary>

```
Dec 20 06:39:27 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:39:27 debian-instance loki[5196]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:39:27 debian-instance loki[5196]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:39:27 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:39:27 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:39:29 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 1.
Dec 20 06:39:29 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:39:29 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.786119555Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.1, branch=release-3.3.x, revision=60f2af32)"
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.786351961Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.789572952Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.794167626Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.794297501Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=3.477µs distinct_users_len=0 distinct_users=
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.794337656Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.794738718Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.794768675Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.794796727Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.796258649Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.796828066Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.798906664Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.799254117Z caller=module_service.go:82 msg=starting module=server
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.799364703Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.799365786Z caller=module_service.go:82 msg=starting module=memberlist-kv
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.799395852Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.799396964Z caller=module_service.go:82 msg=starting module=store
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.799428043Z caller=module_service.go:82 msg=starting module=ring
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.79946962Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.79951258Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.799539701Z caller=module_service.go:82 msg=starting module=analytics
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.799541584Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=scheduler
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.799549779Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.79957602Z caller=module_service.go:82 msg=starting module=ingester-querier
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.799684293Z caller=module_service.go:82 msg=starting module=ruler
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.799701636Z caller=ruler.go:533 msg="ruler up and running"
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.799697807Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.79971013Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.799752269Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.799767539Z caller=module_service.go:82 msg=starting module=distributor
Dec 20 06:39:29 debian-instance loki[5406]: level=error ts=2024-12-20T06:39:29.799805731Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.799820056Z caller=module_service.go:82 msg=starting module=compactor
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.799835186Z caller=module_service.go:82 msg=starting module=ingester
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.799848431Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.799856234Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.799883717Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.799897422Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=compactor
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.799903103Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.799920446Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=73.067µs errors=false
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.799930224Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.799932797Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=debian-instance ring=distributor
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.799976399Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.800077671Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=230.552µs errors=false
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.800086257Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.800091086Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=243.918µs
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.800142863Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.800171697Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.800217213Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.800232189Z caller=wal.go:156 msg=started component=wal
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.800319825Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=20.359756388s
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.923257001Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Dec 20 06:39:29 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.923380242Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Dec 20 06:39:30 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.988568963Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Dec 20 06:39:30 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.988639918Z caller=module_service.go:82 msg=starting module=query-scheduler
Dec 20 06:39:30 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.98873728Z caller=module_service.go:82 msg=starting module=querier
Dec 20 06:39:30 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:29.98878621Z caller=module_service.go:82 msg=starting module=query-frontend
Dec 20 06:39:30 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:30.101929773Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Dec 20 06:39:30 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:30.102019241Z caller=loki.go:542 msg="Loki started" startup_time=329.754155ms
Dec 20 06:39:33 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:32.989344589Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Dec 20 06:39:33 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:32.989367072Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Dec 20 06:39:35 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:35.102703983Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Dec 20 06:39:35 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:35.102775277Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Dec 20 06:39:39 debian-instance systemd[1]: Stopping loki.service - Loki service...
Dec 20 06:39:39 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:39.904192144Z caller=signals.go:62 msg="=== received SIGINT/SIGTERM ===\n*** exiting"
Dec 20 06:39:39 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:39.904366682Z caller=manager.go:267 msg="stopping user managers"
Dec 20 06:39:39 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:39.904383864Z caller=manager.go:281 msg="all user managers stopped"
Dec 20 06:39:39 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:39.904392791Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Dec 20 06:39:39 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:39.904416846Z caller=module_service.go:120 msg="module stopped" module=ruler
Dec 20 06:39:39 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:39.904464596Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=compactor
Dec 20 06:39:39 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:39.904594489Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=compactor
Dec 20 06:39:39 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:39.904627872Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=compactor
Dec 20 06:39:39 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:39.904640786Z caller=compactor.go:475 msg="compactor exiting"
Dec 20 06:39:39 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:39.904694476Z caller=basic_lifecycler.go:240 component=distributor msg="ring lifecycler is shutting down" ring=distributor
Dec 20 06:39:39 debian-instance loki[5406]: level=error ts=2024-12-20T06:39:39.904767023Z caller=compactor.go:534 msg="failed to run compaction" err="context canceled"
Dec 20 06:39:39 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:39.904777282Z caller=compactor.go:592 msg="compactor started"
Dec 20 06:39:39 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:39.904777251Z caller=basic_lifecycler.go:405 component=distributor msg="unregistering instance from ring" ring=distributor
Dec 20 06:39:39 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:39.904786409Z caller=module_service.go:120 msg="module stopped" module=compactor
Dec 20 06:39:39 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:39.904811024Z caller=basic_lifecycler.go:280 component=distributor msg="instance removed from the ring" ring=distributor
Dec 20 06:39:39 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:39.904893489Z caller=module_service.go:120 msg="module stopped" module=distributor
Dec 20 06:39:39 debian-instance loki[5406]: level=error ts=2024-12-20T06:39:39.904890572Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Dec 20 06:39:39 debian-instance loki[5406]: level=error ts=2024-12-20T06:39:39.904970855Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Dec 20 06:39:39 debian-instance loki[5406]: level=error ts=2024-12-20T06:39:39.904988408Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Dec 20 06:39:39 debian-instance loki[5406]: level=error ts=2024-12-20T06:39:39.904995699Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Dec 20 06:39:39 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:39.905010407Z caller=wal.go:144 msg=stopped component=wal
Dec 20 06:39:39 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:39.905023752Z caller=lifecycler.go:594 component=ingester msg="lifecycler loop() exited gracefully" ring=ingester
Dec 20 06:39:39 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:39.905039071Z caller=lifecycler.go:977 component=ingester msg="changing instance state from" old_state=ACTIVE new_state=LEAVING ring=ingester
Dec 20 06:39:39 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:39.905101147Z caller=lifecycler.go:1056 component=ingester msg="transfers are disabled"
Dec 20 06:39:39 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:39.905110184Z caller=lifecycler.go:1073 component=ingester msg="lifecycler entering final sleep before shutdown" final_sleep=0s
Dec 20 06:39:39 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:39.90515598Z caller=lifecycler.go:646 component=ingester msg="instance removed from the KV store" ring=ingester
Dec 20 06:39:39 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:39.905229167Z caller=module_service.go:120 msg="module stopped" module=querier
Dec 20 06:39:39 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:39.905266267Z caller=module_service.go:120 msg="module stopped" module=ingester-querier
Dec 20 06:39:39 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:39.905308016Z caller=module_service.go:120 msg="module stopped" module=ingester
Dec 20 06:39:39 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:39.905565729Z caller=table_manager.go:77 index-store=tsdb-2024-05-30 msg="stopping table manager"
Dec 20 06:39:39 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:39.905585767Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Dec 20 06:39:39 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:39.905599753Z caller=module_service.go:120 msg="module stopped" module=store
Dec 20 06:39:40 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:39.989664928Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Dec 20 06:39:40 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:40.404810967Z caller=module_service.go:120 msg="module stopped" module=query-frontend
Dec 20 06:39:40 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:40.40484995Z caller=module_service.go:120 msg="module stopped" module=query-frontend-tripperware
Dec 20 06:39:40 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:40.404856192Z caller=module_service.go:120 msg="module stopped" module=query-scheduler
Dec 20 06:39:40 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:40.404885346Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=scheduler
Dec 20 06:39:40 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:40.404962832Z caller=module_service.go:120 msg="module stopped" module=cache-generation-loader
Dec 20 06:39:40 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:40.404971659Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=scheduler
Dec 20 06:39:40 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:40.405016973Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=scheduler
Dec 20 06:39:40 debian-instance loki[5406]: level=info ts=2024-12-20T06:39:40.40503639Z caller=module_service.go:120 msg="module stopped" module=query-scheduler-ring
Dec 20 06:40:09 debian-instance loki[5406]: level=info ts=2024-12-20T06:40:09.804502629Z caller=module_service.go:120 msg="module stopped" module=analytics
Dec 20 06:40:09 debian-instance loki[5406]: level=info ts=2024-12-20T06:40:09.815680201Z caller=module_service.go:120 msg="module stopped" module=ring
Dec 20 06:40:09 debian-instance loki[5406]: level=info ts=2024-12-20T06:40:09.815724504Z caller=module_service.go:120 msg="module stopped" module=memberlist-kv
Dec 20 06:40:09 debian-instance loki[5406]: level=info ts=2024-12-20T06:40:09.816044053Z caller=modules.go:1917 msg="server stopped"
Dec 20 06:40:09 debian-instance loki[5406]: level=info ts=2024-12-20T06:40:09.816055975Z caller=module_service.go:120 msg="module stopped" module=server
Dec 20 06:40:09 debian-instance loki[5406]: level=info ts=2024-12-20T06:40:09.816066475Z caller=loki.go:542 msg="Loki stopped" running_time=40.043802491s
Dec 20 06:40:09 debian-instance systemd[1]: loki.service: Deactivated successfully.
Dec 20 06:40:09 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:40:09 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.893988711Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.1, branch=release-3.3.x, revision=60f2af32)"
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.894213342Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.896006572Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.898149928Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.312µs distinct_users_len=0 distinct_users=
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.898175506Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.898214237Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.898367145Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.898400668Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.898429702Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.900557507Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.901716529Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.904604421Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.904644557Z caller=module_service.go:82 msg=starting module=server
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.904685403Z caller=module_service.go:82 msg=starting module=memberlist-kv
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.904703537Z caller=module_service.go:82 msg=starting module=store
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.904705689Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.904727983Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.90473805Z caller=module_service.go:82 msg=starting module=ring
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.904808843Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.904804796Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.904826167Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=scheduler
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.904834623Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.904846614Z caller=module_service.go:82 msg=starting module=analytics
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.904871051Z caller=module_service.go:82 msg=starting module=ingester-querier
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.904904243Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.905026783Z caller=module_service.go:82 msg=starting module=distributor
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.905024627Z caller=module_service.go:82 msg=starting module=ingester
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.905042751Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Dec 20 06:40:09 debian-instance loki[6174]: level=error ts=2024-12-20T06:40:09.905061819Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.9050795Z caller=ring.go:316 component=distributor msg="ring doesn't exist in KV store yet"
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.90508473Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.905101561Z caller=module_service.go:82 msg=starting module=ruler
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.905115548Z caller=ruler.go:533 msg="ruler up and running"
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.905122752Z caller=module_service.go:82 msg=starting module=compactor
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.90512619Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=debian-instance ring=distributor
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.905129273Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=88.536µs errors=false
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.9051383Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.905170221Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.905217099Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=compactor
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.905225174Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.905302738Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=261.8µs errors=false
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.905315021Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.905315202Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.905321884Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=280.726µs
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.905326783Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.905346932Z caller=wal.go:156 msg=started component=wal
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.905379412Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.905459662Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.905466426Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=13.955131534s
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.905488957Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Dec 20 06:40:09 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:09.905536676Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Dec 20 06:40:10 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:10.024389743Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Dec 20 06:40:10 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:10.024495Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Dec 20 06:40:10 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:10.062543765Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Dec 20 06:40:10 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:10.147803687Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Dec 20 06:40:10 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:10.148058793Z caller=module_service.go:82 msg=starting module=query-scheduler
Dec 20 06:40:10 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:10.148128664Z caller=module_service.go:82 msg=starting module=querier
Dec 20 06:40:10 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:10.148166945Z caller=module_service.go:82 msg=starting module=query-frontend
Dec 20 06:40:10 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:10.148242487Z caller=loki.go:542 msg="Loki started" startup_time=270.31924ms
Dec 20 06:40:13 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:13.148215053Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Dec 20 06:40:13 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:13.148205678Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Dec 20 06:40:15 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:15.062777157Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Dec 20 06:40:15 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:15.06284278Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Dec 20 06:40:20 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:20.149024223Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Dec 20 06:40:39 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:39.905645712Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Dec 20 06:40:39 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:39.90566622Z caller=recalculate_owned_streams.go:63 msg="detected ring changes, re-evaluating streams ownership"
Dec 20 06:40:39 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:39.905676389Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Dec 20 06:40:51 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:51.345309401Z caller=roundtrip.go:359 org_id=fake traceID=17246db4d53ce354 msg="executing query" type=range query="{job=\"loki.source.journal.read\"}" start=2024-12-20T06:35:51.344175896Z end=2024-12-20T06:40:51.344175896Z start_delta=5m0.00113106s end_delta=1.13123ms length=5m0s step=1000 query_hash=1494052604
Dec 20 06:40:51 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:51.346160088Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=false table=index_20077 wait_for_lock=881ns
Dec 20 06:40:51 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:51.346182911Z caller=table_manager.go:204 index-store=tsdb-2024-05-30 msg="downloading all files for table" table=index_20077
Dec 20 06:40:51 debian-instance loki[6174]: ts=2024-12-20T06:40:51.34649785Z caller=spanlogger.go:111 table-name=index_20077 user=fake caller=log.go:168 level=info msg="init index set" duration=172.053µs success=true
Dec 20 06:40:51 debian-instance loki[6174]: ts=2024-12-20T06:40:51.346493603Z caller=spanlogger.go:111 table-name=index_20077 user-id=fake user=fake caller=log.go:168 level=info msg="init index set" duration=112.952µs success=true
Dec 20 06:40:51 debian-instance loki[6174]: ts=2024-12-20T06:40:51.346514412Z caller=spanlogger.go:111 table-name=index_20077 user-id=fake user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=112.952µs
Dec 20 06:40:51 debian-instance loki[6174]: ts=2024-12-20T06:40:51.346521275Z caller=spanlogger.go:111 table-name=index_20077 user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=172.053µs
Dec 20 06:40:51 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:51.346781873Z caller=metrics.go:409 org_id=fake traceID=17246db4d53ce354 latency=fast query_type=stats start=2024-12-20T06:35:21Z end=2024-12-20T06:40:51Z start_delta=5m30.346779128s end_delta=346.779338ms length=5m30s duration=724.658µs status=200 query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 total_entries=1
Dec 20 06:40:51 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:51.348218237Z caller=engine.go:263 component=querier org_id=fake traceID=17246db4d53ce354 msg="executing query" query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 type=range length=5m0s step=1s
Dec 20 06:40:51 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:51.350127028Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20077 wait_for_lock=801ns
Dec 20 06:40:51 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:51.350387416Z caller=metrics.go:237 component=querier org_id=fake traceID=17246db4d53ce354 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.006198566s end_delta=6.198736ms step=1s duration=2.119406ms status=200 limit=2 returned_lines=2 throughput=56MB total_bytes=120kB total_bytes_structured_metadata=8.9kB lines_per_second=524675 total_lines=1112 post_filter_lines=1112 total_entries=2 store_chunks_download_time=0s queue_time=74.6µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=84.078µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=120kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1112 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Dec 20 06:40:51 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:51.351633846Z caller=metrics.go:237 component=frontend org_id=fake traceID=17246db4d53ce354 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.007449514s end_delta=7.449644ms step=1s duration=6.178812ms status=200 limit=2 returned_lines=0 throughput=19MB total_bytes=120kB total_bytes_structured_metadata=8.9kB lines_per_second=179969 total_lines=1112 post_filter_lines=1112 total_entries=2 store_chunks_download_time=0s queue_time=75µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=84.078µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=120kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1112 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Dec 20 06:40:52 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:52.31586568Z caller=roundtrip.go:359 org_id=fake traceID=72e973ec78e54a96 msg="executing query" type=range query="{job=~\"loki.*|systemd-journal|alloy.*\"}" start=2024-12-20T06:35:51Z end=2024-12-20T06:40:52.314861044Z start_delta=5m1.315863726s end_delta=1.002892ms length=5m1.314861044s step=1000 query_hash=678938088
Dec 20 06:40:52 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:52.316579979Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20077 wait_for_lock=1.252µs
Dec 20 06:40:52 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:52.31670893Z caller=metrics.go:409 org_id=fake traceID=72e973ec78e54a96 latency=fast query_type=stats start=2024-12-20T06:35:21Z end=2024-12-20T06:40:52Z start_delta=5m31.316705784s end_delta=316.706004ms length=5m31s duration=300.142µs status=200 query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 total_entries=1
Dec 20 06:40:52 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:52.317458487Z caller=engine.go:263 component=querier org_id=fake traceID=72e973ec78e54a96 msg="executing query" query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 type=range length=5m1.314861044s step=1s
Dec 20 06:40:52 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:52.318923996Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20077 wait_for_lock=822ns
Dec 20 06:40:52 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:52.319258673Z caller=metrics.go:237 component=querier org_id=fake traceID=72e973ec78e54a96 latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m1.314861044s start_delta=5m1.319243114s end_delta=4.38226ms step=1s duration=1.751925ms status=200 limit=10 returned_lines=10 throughput=72MB total_bytes=126kB total_bytes_structured_metadata=9.0kB lines_per_second=643292 total_lines=1127 post_filter_lines=1127 total_entries=10 store_chunks_download_time=0s queue_time=25.098µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=106.348µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=126kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1127 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Dec 20 06:40:52 debian-instance loki[6174]: level=info ts=2024-12-20T06:40:52.31992355Z caller=metrics.go:237 component=frontend org_id=fake traceID=72e973ec78e54a96 latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m1.314861044s start_delta=5m1.319908862s end_delta=5.047979ms step=1s duration=3.882441ms status=200 limit=10 returned_lines=0 throughput=33MB total_bytes=126kB total_bytes_structured_metadata=9.0kB lines_per_second=290281 total_lines=1127 post_filter_lines=1127 total_entries=10 store_chunks_download_time=0s queue_time=25µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=106.348µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=126kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1127 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
```
</details>

<details>
<summary><b>ALLOY Logs</b></summary>

```
Dec 20 06:40:10 debian-instance systemd[1]: Started alloy.service - Vendor-agnostic OpenTelemetry Collector distribution with programmable pipelines.
Dec 20 06:40:10 debian-instance alloy[6263]: ts=2024-12-20T06:40:10.735180402Z level=info "boringcrypto enabled"=false
Dec 20 06:40:10 debian-instance alloy[6263]: ts=2024-12-20T06:40:10.731480988Z level=info source=/go/pkg/mod/github.com/!kim!machine!gun/automemlimit@v0.6.0/memlimit/memlimit.go:170 msg="memory is not limited, skipping: %v" package=github.com/KimMachineGun/automemlimit/memlimit !BADKEY="memory is not limited"
Dec 20 06:40:10 debian-instance alloy[6263]: ts=2024-12-20T06:40:10.73524328Z level=info msg="no peer discovery configured: both join and discover peers are empty" service=cluster
Dec 20 06:40:10 debian-instance alloy[6263]: ts=2024-12-20T06:40:10.735252828Z level=info msg="starting complete graph evaluation" controller_path=/ controller_id="" trace_id=789fbf7d50369a285af117dad06cf498
Dec 20 06:40:10 debian-instance alloy[6263]: ts=2024-12-20T06:40:10.735266233Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=789fbf7d50369a285af117dad06cf498 node_id=loki.write.localhost duration=654.275µs
Dec 20 06:40:10 debian-instance alloy[6263]: ts=2024-12-20T06:40:10.735276432Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=789fbf7d50369a285af117dad06cf498 node_id=loki.relabel.journal duration=201.437µs
Dec 20 06:40:10 debian-instance alloy[6263]: ts=2024-12-20T06:40:10.735284767Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=789fbf7d50369a285af117dad06cf498 node_id=loki.source.journal.read duration=1.583367ms
Dec 20 06:40:10 debian-instance alloy[6263]: ts=2024-12-20T06:40:10.735293273Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=789fbf7d50369a285af117dad06cf498 node_id=remotecfg duration=29.916µs
Dec 20 06:40:10 debian-instance alloy[6263]: ts=2024-12-20T06:40:10.735301238Z level=info msg="applying non-TLS config to HTTP server" service=http
Dec 20 06:40:10 debian-instance alloy[6263]: ts=2024-12-20T06:40:10.73530749Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=789fbf7d50369a285af117dad06cf498 node_id=http duration=6.352µs
Dec 20 06:40:10 debian-instance alloy[6263]: ts=2024-12-20T06:40:10.735315325Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=789fbf7d50369a285af117dad06cf498 node_id=cluster duration=7.224µs
Dec 20 06:40:10 debian-instance alloy[6263]: ts=2024-12-20T06:40:10.735323059Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=789fbf7d50369a285af117dad06cf498 node_id=livedebugging duration=10.17µs
Dec 20 06:40:10 debian-instance alloy[6263]: ts=2024-12-20T06:40:10.735332006Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=789fbf7d50369a285af117dad06cf498 node_id=ui duration=3.977µs
Dec 20 06:40:10 debian-instance alloy[6263]: ts=2024-12-20T06:40:10.735340412Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=789fbf7d50369a285af117dad06cf498 node_id=labelstore duration=7.253µs
Dec 20 06:40:10 debian-instance alloy[6263]: ts=2024-12-20T06:40:10.735349158Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=789fbf7d50369a285af117dad06cf498 node_id=otel duration=4.428µs
Dec 20 06:40:10 debian-instance alloy[6263]: ts=2024-12-20T06:40:10.735357564Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=789fbf7d50369a285af117dad06cf498 node_id=tracing duration=7.825µs
Dec 20 06:40:10 debian-instance alloy[6263]: ts=2024-12-20T06:40:10.735367753Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=789fbf7d50369a285af117dad06cf498 node_id=logging duration=206.777µs
Dec 20 06:40:10 debian-instance alloy[6263]: ts=2024-12-20T06:40:10.735386398Z level=info msg="finished complete graph evaluation" controller_path=/ controller_id="" trace_id=789fbf7d50369a285af117dad06cf498 duration=2.932967ms
Dec 20 06:40:10 debian-instance alloy[6263]: ts=2024-12-20T06:40:10.735673045Z level=info msg="scheduling loaded components and services"
Dec 20 06:40:10 debian-instance alloy[6263]: ts=2024-12-20T06:40:10.735748145Z level=info msg="starting cluster node" service=cluster peers_count=0 peers="" advertise_addr=127.0.0.1:12345
Dec 20 06:40:10 debian-instance alloy[6263]: ts=2024-12-20T06:40:10.735962166Z level=info msg="peers changed" service=cluster peers_count=1 peers=debian-instance
Dec 20 06:40:10 debian-instance alloy[6263]: ts=2024-12-20T06:40:10.737018406Z level=info msg="now listening for http traffic" service=http addr=0.0.0.0:12345
```
</details>


## Process Information

<details>
<summary><b>INFLUXD Processes</b></summary>

```
COMMAND  PID     USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
influxd 6012 influxdb  cwd       DIR               0,48      4096 4994200 /
influxd 6012 influxdb  rtd       DIR               0,48      4096 4994200 /
influxd 6012 influxdb  txt       REG               0,48 121321064 4995072 /usr/bin/influxd
influxd 6012 influxdb  mem       REG                8,1           5258267 /var/lib/influxdb/engine/data/75f313337033cb8c/_series/07/0000 (path dev=0,48)
influxd 6012 influxdb  mem       REG                8,1           5258265 /var/lib/influxdb/engine/data/75f313337033cb8c/_series/06/0000 (path dev=0,48)
influxd 6012 influxdb  mem       REG                8,1           5258263 /var/lib/influxdb/engine/data/75f313337033cb8c/_series/05/0000 (path dev=0,48)
influxd 6012 influxdb  mem       REG                8,1           5258261 /var/lib/influxdb/engine/data/75f313337033cb8c/_series/04/0000 (path dev=0,48)
influxd 6012 influxdb  mem       REG                8,1           5258259 /var/lib/influxdb/engine/data/75f313337033cb8c/_series/03/0000 (path dev=0,48)
influxd 6012 influxdb  mem       REG                8,1           5258257 /var/lib/influxdb/engine/data/75f313337033cb8c/_series/02/0000 (path dev=0,48)
influxd 6012 influxdb  mem       REG                8,1           5258255 /var/lib/influxdb/engine/data/75f313337033cb8c/_series/01/0000 (path dev=0,48)
influxd 6012 influxdb  mem       REG                8,1           5258253 /var/lib/influxdb/engine/data/75f313337033cb8c/_series/00/0000 (path dev=0,48)
influxd 6012 influxdb  mem       REG                8,1           5258182 /var/lib/influxdb/influxd.bolt (path dev=0,48)
influxd 6012 influxdb  mem       REG                8,1           4995072 /usr/bin/influxd (path dev=0,48)
influxd 6012 influxdb    0r      CHR                1,3       0t0      47 /dev/null
influxd 6012 influxdb    1u     unix 0xffff8a20c32a0cc0       0t0   69936 type=STREAM (CONNECTED)
influxd 6012 influxdb    2u     unix 0xffff8a20c32a0cc0       0t0   69936 type=STREAM (CONNECTED)
influxd 6012 influxdb    3uW     REG               0,48    131072 5258182 /var/lib/influxdb/influxd.bolt
influxd 6012 influxdb    4u  a_inode               0,15         0      59 [eventpoll:5,8,9]
influxd 6012 influxdb    5r     FIFO               0,14       0t0   70902 pipe
influxd 6012 influxdb    6w     FIFO               0,14       0t0   70902 pipe
influxd 6012 influxdb    7u      REG               0,48    122880 5258183 /var/lib/influxdb/influxd.sqlite
influxd 6012 influxdb    8u     IPv6              69486       0t0     TCP *:8086 (LISTEN)
influxd 6012 influxdb    9u     IPv6              73186       0t0     TCP localhost:8086->localhost:59656 (ESTABLISHED)
influxd 6012 influxdb   10w      REG               0,48   4194304 5258253 /var/lib/influxdb/engine/data/75f313337033cb8c/_series/00/0000
influxd 6012 influxdb   11w      REG               0,48   4194304 5258255 /var/lib/influxdb/engine/data/75f313337033cb8c/_series/01/0000
influxd 6012 influxdb   12w      REG               0,48   4194304 5258257 /var/lib/influxdb/engine/data/75f313337033cb8c/_series/02/0000
influxd 6012 influxdb   13w      REG               0,48   4194304 5258259 /var/lib/influxdb/engine/data/75f313337033cb8c/_series/03/0000
influxd 6012 influxdb   14w      REG               0,48   4194304 5258261 /var/lib/influxdb/engine/data/75f313337033cb8c/_series/04/0000
influxd 6012 influxdb   15w      REG               0,48   4194304 5258263 /var/lib/influxdb/engine/data/75f313337033cb8c/_series/05/0000
influxd 6012 influxdb   16w      REG               0,48   4194304 5258265 /var/lib/influxdb/engine/data/75f313337033cb8c/_series/06/0000
influxd 6012 influxdb   17w      REG               0,48   4194304 5258267 /var/lib/influxdb/engine/data/75f313337033cb8c/_series/07/0000
influxd 6012 influxdb   18w      REG               0,48        27 5258272 /var/lib/influxdb/engine/data/75f313337033cb8c/autogen/1/index/3/L0-00000001.tsl
influxd 6012 influxdb   19w      REG               0,48        27 5258279 /var/lib/influxdb/engine/data/75f313337033cb8c/autogen/1/index/2/L0-00000001.tsl
influxd 6012 influxdb   20w      REG               0,48       108 5258275 /var/lib/influxdb/engine/data/75f313337033cb8c/autogen/1/index/0/L0-00000001.tsl
influxd 6012 influxdb   21w      REG               0,48       117 5258276 /var/lib/influxdb/engine/data/75f313337033cb8c/autogen/1/index/1/L0-00000001.tsl
influxd 6012 influxdb   22w      REG               0,48        81 5258284 /var/lib/influxdb/engine/data/75f313337033cb8c/autogen/1/index/4/L0-00000001.tsl
influxd 6012 influxdb   23w      REG               0,48        63 5258292 /var/lib/influxdb/engine/data/75f313337033cb8c/autogen/1/index/7/L0-00000001.tsl
influxd 6012 influxdb   24u      REG               0,48     75910 5258295 /var/lib/influxdb/engine/wal/75f313337033cb8c/autogen/1/_00001.wal
influxd 6012 influxdb   25w      REG               0,48        90 5258288 /var/lib/influxdb/engine/data/75f313337033cb8c/autogen/1/index/6/L0-00000001.tsl
influxd 6012 influxdb   26w      REG               0,48       126 5258287 /var/lib/influxdb/engine/data/75f313337033cb8c/autogen/1/index/5/L0-00000001.tsl
```
</details>

<details>
<summary><b>TELEGRAF Processes</b></summary>

```
COMMAND   PID     USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
telegraf 6097 telegraf  cwd       DIR               0,48      4096 4994200 /
telegraf 6097 telegraf  rtd       DIR               0,48      4096 4994200 /
telegraf 6097 telegraf  txt       REG               0,48 268763288 4994265 /usr/bin/telegraf
telegraf 6097 telegraf  mem       REG                8,1           4994265 /usr/bin/telegraf (path dev=0,48)
telegraf 6097 telegraf    0r      CHR                1,3       0t0      47 /dev/null
telegraf 6097 telegraf    1u     unix 0xffff8a21952e1540       0t0   69536 type=STREAM (CONNECTED)
telegraf 6097 telegraf    2u     unix 0xffff8a21952e1540       0t0   69536 type=STREAM (CONNECTED)
telegraf 6097 telegraf    3u     unix 0xffff8a213f1bbb80       0t0   71789 type=DGRAM (CONNECTED)
telegraf 6097 telegraf    4u  a_inode               0,15         0      59 [eventpoll:3,5,15]
telegraf 6097 telegraf    5u  a_inode               0,15         0      59 [eventfd:15]
telegraf 6097 telegraf    6u  a_inode               0,15         0      59 [pidfd:1]
telegraf 6097 telegraf    7u  a_inode               0,15         0      59 [pidfd:28]
telegraf 6097 telegraf    8u  a_inode               0,15         0      59 [pidfd]
telegraf 6097 telegraf    9u  a_inode               0,15         0      59 [pidfd:6012]
telegraf 6097 telegraf   10u  a_inode               0,15         0      59 [pidfd]
telegraf 6097 telegraf   11u  a_inode               0,15         0      59 [pidfd]
telegraf 6097 telegraf   12u  a_inode               0,15         0      59 [pidfd]
telegraf 6097 telegraf   13u  a_inode               0,15         0      59 [pidfd]
telegraf 6097 telegraf   14u  a_inode               0,15         0      59 [pidfd:6097]
telegraf 6097 telegraf   15u     IPv4              71963       0t0     TCP localhost:59656->localhost:8086 (ESTABLISHED)
```
</details>

<details>
<summary><b>LOKI Processes</b></summary>

```
COMMAND  PID USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
loki    6174 loki  cwd       DIR               0,48      4096 4994200 /
loki    6174 loki  rtd       DIR               0,48      4096 4994200 /
loki    6174 loki  txt       REG               0,48 102408344 4995036 /usr/bin/loki
loki    6174 loki  mem       REG                8,1           4995036 /usr/bin/loki (path dev=0,48)
loki    6174 loki    0r      CHR                1,3       0t0      47 /dev/null
loki    6174 loki    1u     unix 0xffff8a20c3486a40       0t0   70196 type=STREAM (CONNECTED)
loki    6174 loki    2u     unix 0xffff8a20c3486a40       0t0   70196 type=STREAM (CONNECTED)
loki    6174 loki    3u     unix 0xffff8a20c5604840       0t0   71980 @5af15 type=DGRAM (UNCONNECTED)
loki    6174 loki    4u  a_inode               0,15         0      59 [eventpoll:3,5,6,7,8,9,12,13,14,15,16,17,18,19,20,21,22,25,26,27,28]
loki    6174 loki    5u  a_inode               0,15         0      59 [eventfd:14]
loki    6174 loki    6u     IPv4              71300       0t0     UDP localhost:34803->localhost:6831 
loki    6174 loki    7u     unix 0xffff8a20c3484400       0t0   70200 type=DGRAM (CONNECTED)
loki    6174 loki    8u     IPv6              71307       0t0     TCP *:3100 (LISTEN)
loki    6174 loki    9u     IPv6              71308       0t0     TCP *:9095 (LISTEN)
loki    6174 loki   10w      REG                8,1         0  537606 /tmp/loki/tsdb-shipper-active/wal/filesystem_2024-05-30/1734676809/00000000
loki    6174 loki   11w      REG                8,1    158423  537610 /tmp/loki/wal/00000001
loki    6174 loki   12u     IPv4              73407       0t0     TCP localhost:56334->localhost:9095 (ESTABLISHED)
loki    6174 loki   13u     IPv6              73408       0t0     TCP localhost:9095->localhost:56334 (ESTABLISHED)
loki    6174 loki   14u     IPv4              71454       0t0     TCP localhost:56338->localhost:9095 (ESTABLISHED)
loki    6174 loki   15u     IPv6              70364       0t0     TCP localhost:9095->localhost:56338 (ESTABLISHED)
loki    6174 loki   16u     IPv6              71505       0t0     TCP localhost:3100->localhost:35564 (ESTABLISHED)
loki    6174 loki   17u     IPv4              72278       0t0     TCP localhost:56344->localhost:9095 (ESTABLISHED)
loki    6174 loki   18u     IPv6              71507       0t0     TCP localhost:9095->localhost:56344 (ESTABLISHED)
loki    6174 loki   19u     IPv4              72388       0t0     TCP localhost:56360->localhost:9095 (ESTABLISHED)
loki    6174 loki   20u     IPv6              70573       0t0     TCP localhost:9095->localhost:56360 (ESTABLISHED)
loki    6174 loki   21u     IPv4              74079       0t0     TCP localhost:54866->localhost:9095 (ESTABLISHED)
loki    6174 loki   22u     IPv6              76103       0t0     TCP localhost:9095->localhost:54866 (ESTABLISHED)
loki    6174 loki   23u  a_inode               0,15         0      59 [pidfd:6174]
loki    6174 loki   25u     IPv4              93690       0t0     TCP debian-instance:33792->debian-instance:9095 (ESTABLISHED)
loki    6174 loki   26u     IPv6              94538       0t0     TCP debian-instance:9095->debian-instance:33792 (ESTABLISHED)
loki    6174 loki   27u     IPv4              92447       0t0     TCP localhost:60070->localhost:9095 (ESTABLISHED)
loki    6174 loki   28u     IPv6              95340       0t0     TCP localhost:9095->localhost:60070 (ESTABLISHED)
```
</details>

<details>
<summary><b>ALLOY Processes</b></summary>

```
COMMAND  PID  USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
alloy   6263 alloy  cwd       DIR               0,48      4096 5258230 /var/lib/alloy
alloy   6263 alloy  rtd       DIR               0,48      4096 4994200 /
alloy   6263 alloy  txt       REG               0,48 303806752 4994535 /usr/bin/alloy
alloy   6263 alloy  mem       REG                8,1           4994535 /usr/bin/alloy (path dev=0,48)
alloy   6263 alloy  mem       REG                8,1           4994214 /var/log/journal/210fde3b3daa48d7a07704c9e990c5d5/system.journal (path dev=0,48)
alloy   6263 alloy  mem       REG                8,1           4487081 /usr/lib/x86_64-linux-gnu/libgpg-error.so.0.33.1 (path dev=0,48)
alloy   6263 alloy  mem       REG                8,1           4487087 /usr/lib/x86_64-linux-gnu/liblz4.so.1.9.4 (path dev=0,48)
alloy   6263 alloy  mem       REG                8,1           4487152 /usr/lib/x86_64-linux-gnu/libzstd.so.1.5.4 (path dev=0,48)
alloy   6263 alloy  mem       REG                8,1           4487089 /usr/lib/x86_64-linux-gnu/liblzma.so.5.4.1 (path dev=0,48)
alloy   6263 alloy  mem       REG                8,1           4487075 /usr/lib/x86_64-linux-gnu/libgcrypt.so.20.4.1 (path dev=0,48)
alloy   6263 alloy  mem       REG                8,1           4487056 /usr/lib/x86_64-linux-gnu/libcap.so.2.66 (path dev=0,48)
alloy   6263 alloy  mem       REG                8,1           4487132 /usr/lib/x86_64-linux-gnu/libsystemd.so.0.35.0 (path dev=0,48)
alloy   6263 alloy  mem       REG                8,1           4487051 /usr/lib/x86_64-linux-gnu/libc.so.6 (path dev=0,48)
alloy   6263 alloy  mem       REG                8,1           4487064 /usr/lib/x86_64-linux-gnu/libdl.so.2 (path dev=0,48)
alloy   6263 alloy  mem       REG                8,1           4487117 /usr/lib/x86_64-linux-gnu/libpthread.so.0 (path dev=0,48)
alloy   6263 alloy  mem       REG                8,1           4487033 /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2 (path dev=0,48)
alloy   6263 alloy    0r      CHR                1,3       0t0      47 /dev/null
alloy   6263 alloy    1u     unix 0xffff8a21952e6a40       0t0   73366 type=STREAM (CONNECTED)
alloy   6263 alloy    2u     unix 0xffff8a21952e6a40       0t0   73366 type=STREAM (CONNECTED)
alloy   6263 alloy    3u     IPv6              73405       0t0     TCP *:12345 (LISTEN)
alloy   6263 alloy    4u  a_inode               0,15         0      59 [eventpoll:3,5,9]
alloy   6263 alloy    5r     FIFO               0,14       0t0   71441 pipe
alloy   6263 alloy    6w     FIFO               0,14       0t0   71441 pipe
alloy   6263 alloy    7r  a_inode               0,15         0      59 inotify
alloy   6263 alloy    8r      REG               0,48   8388608 4994214 /var/log/journal/210fde3b3daa48d7a07704c9e990c5d5/system.journal
alloy   6263 alloy    9u     IPv4              73643       0t0     TCP localhost:35564->localhost:3100 (ESTABLISHED)
```
</details>

