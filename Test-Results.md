# Test Results: 2024-12-20T06:17:07Z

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
Dec 20 06:14:12 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 06:14:14 debian-instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 20 06:14:14 debian-instance influxd-systemd-start.sh[2320]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 20 06:14:14 debian-instance influxd-systemd-start.sh[2319]: ts=2024-12-20T06:14:14.702218Z lvl=info msg="Welcome to InfluxDB" log_id=0t_g4mgG000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Dec 20 06:14:14 debian-instance influxd-systemd-start.sh[2319]: ts=2024-12-20T06:14:14.704776Z lvl=info msg="Resources opened" log_id=0t_g4mgG000 service=bolt path=/var/lib/influxdb/influxd.bolt
Dec 20 06:14:14 debian-instance influxd-systemd-start.sh[2319]: ts=2024-12-20T06:14:14.704861Z lvl=info msg="Resources opened" log_id=0t_g4mgG000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Dec 20 06:14:14 debian-instance influxd-systemd-start.sh[2319]: ts=2024-12-20T06:14:14.705550Z lvl=info msg="Bringing up metadata migrations" log_id=0t_g4mgG000 service="KV migrations" migration_count=20
Dec 20 06:14:14 debian-instance influxd-systemd-start.sh[2319]: ts=2024-12-20T06:14:14.743717Z lvl=info msg="Bringing up metadata migrations" log_id=0t_g4mgG000 service="SQL migrations" migration_count=8
Dec 20 06:14:14 debian-instance influxd-systemd-start.sh[2334]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 20 06:14:14 debian-instance influxd-systemd-start.sh[2319]: ts=2024-12-20T06:14:14.774946Z lvl=info msg="Using data dir" log_id=0t_g4mgG000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Dec 20 06:14:14 debian-instance influxd-systemd-start.sh[2319]: ts=2024-12-20T06:14:14.775135Z lvl=info msg="Compaction settings" log_id=0t_g4mgG000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Dec 20 06:14:14 debian-instance influxd-systemd-start.sh[2319]: ts=2024-12-20T06:14:14.775153Z lvl=info msg="Open store (start)" log_id=0t_g4mgG000 service=storage-engine service=store op_name=tsdb_open op_event=start
Dec 20 06:14:14 debian-instance influxd-systemd-start.sh[2319]: ts=2024-12-20T06:14:14.775211Z lvl=info msg="Open store (end)" log_id=0t_g4mgG000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.060ms
Dec 20 06:14:14 debian-instance influxd-systemd-start.sh[2319]: ts=2024-12-20T06:14:14.775240Z lvl=info msg="Starting retention policy enforcement service" log_id=0t_g4mgG000 service=retention check_interval=30m
Dec 20 06:14:14 debian-instance influxd-systemd-start.sh[2319]: ts=2024-12-20T06:14:14.775258Z lvl=info msg="Starting precreation service" log_id=0t_g4mgG000 service=shard-precreation check_interval=10m advance_period=30m
Dec 20 06:14:14 debian-instance influxd-systemd-start.sh[2319]: ts=2024-12-20T06:14:14.776139Z lvl=info msg="Starting query controller" log_id=0t_g4mgG000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Dec 20 06:14:14 debian-instance influxd-systemd-start.sh[2319]: ts=2024-12-20T06:14:14.777913Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0t_g4mgG000 max_select_point=0 max_select_series=0 max_select_buckets=0
Dec 20 06:14:14 debian-instance influxd-systemd-start.sh[2319]: ts=2024-12-20T06:14:14.783189Z lvl=info msg=Listening log_id=0t_g4mgG000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Dec 20 06:14:14 debian-instance influxd-systemd-start.sh[2345]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 20 06:14:14 debian-instance influxd-systemd-start.sh[2318]: InfluxDB started
Dec 20 06:14:14 debian-instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 20 06:14:38 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 06:14:38 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 06:15:02 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 06:15:02 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 06:15:03 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 06:15:03 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 06:15:52 debian-instance systemd[1]: Stopping influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 20 06:15:52 debian-instance systemd[1]: influxdb.service: Deactivated successfully.
Dec 20 06:15:52 debian-instance systemd[1]: Stopped influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 20 06:15:52 debian-instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 20 06:15:52 debian-instance influxd-systemd-start.sh[6283]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 20 06:15:52 debian-instance influxd-systemd-start.sh[6282]: ts=2024-12-20T06:15:52.351893Z lvl=info msg="Welcome to InfluxDB" log_id=0t_gAk7l000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Dec 20 06:15:52 debian-instance influxd-systemd-start.sh[6282]: ts=2024-12-20T06:15:52.359374Z lvl=info msg="Resources opened" log_id=0t_gAk7l000 service=bolt path=/var/lib/influxdb/influxd.bolt
Dec 20 06:15:52 debian-instance influxd-systemd-start.sh[6282]: ts=2024-12-20T06:15:52.359459Z lvl=info msg="Resources opened" log_id=0t_gAk7l000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Dec 20 06:15:52 debian-instance influxd-systemd-start.sh[6282]: ts=2024-12-20T06:15:52.362793Z lvl=info msg="Checking InfluxDB metadata for prior version." log_id=0t_gAk7l000 bolt_path=/var/lib/influxdb/influxd.bolt
Dec 20 06:15:52 debian-instance influxd-systemd-start.sh[6282]: ts=2024-12-20T06:15:52.362935Z lvl=info msg="Using data dir" log_id=0t_gAk7l000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Dec 20 06:15:52 debian-instance influxd-systemd-start.sh[6282]: ts=2024-12-20T06:15:52.362970Z lvl=info msg="Compaction settings" log_id=0t_gAk7l000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Dec 20 06:15:52 debian-instance influxd-systemd-start.sh[6282]: ts=2024-12-20T06:15:52.363007Z lvl=info msg="Open store (start)" log_id=0t_gAk7l000 service=storage-engine service=store op_name=tsdb_open op_event=start
Dec 20 06:15:52 debian-instance influxd-systemd-start.sh[6282]: ts=2024-12-20T06:15:52.363294Z lvl=info msg="Open store (end)" log_id=0t_gAk7l000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.300ms
Dec 20 06:15:52 debian-instance influxd-systemd-start.sh[6282]: ts=2024-12-20T06:15:52.363424Z lvl=info msg="Starting retention policy enforcement service" log_id=0t_gAk7l000 service=retention check_interval=30m
Dec 20 06:15:52 debian-instance influxd-systemd-start.sh[6282]: ts=2024-12-20T06:15:52.363527Z lvl=info msg="Starting precreation service" log_id=0t_gAk7l000 service=shard-precreation check_interval=10m advance_period=30m
Dec 20 06:15:52 debian-instance influxd-systemd-start.sh[6282]: ts=2024-12-20T06:15:52.364721Z lvl=info msg="Starting query controller" log_id=0t_gAk7l000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Dec 20 06:15:52 debian-instance influxd-systemd-start.sh[6282]: ts=2024-12-20T06:15:52.367871Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0t_gAk7l000 max_select_point=0 max_select_series=0 max_select_buckets=0
Dec 20 06:15:52 debian-instance influxd-systemd-start.sh[6282]: ts=2024-12-20T06:15:52.377431Z lvl=info msg=Listening log_id=0t_gAk7l000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Dec 20 06:15:52 debian-instance influxd-systemd-start.sh[6299]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 20 06:15:52 debian-instance influxd-systemd-start.sh[6309]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 20 06:15:52 debian-instance influxd-systemd-start.sh[6281]: InfluxDB started
Dec 20 06:15:52 debian-instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 20 06:15:53 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 06:16:03 debian-instance influxd-systemd-start.sh[6282]: ts=2024-12-20T06:16:03.154767Z lvl=info msg="index opened with 8 partitions" log_id=0t_gAk7l000 service=storage-engine index=tsi
Dec 20 06:16:03 debian-instance influxd-systemd-start.sh[6282]: ts=2024-12-20T06:16:03.155465Z lvl=info msg="loading changes (start)" log_id=0t_gAk7l000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/d2c7b60413a0a422/autogen/1/fields.idxl op_event=start
Dec 20 06:16:03 debian-instance influxd-systemd-start.sh[6282]: ts=2024-12-20T06:16:03.155674Z lvl=info msg="loading changes (end)" log_id=0t_gAk7l000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/d2c7b60413a0a422/autogen/1/fields.idxl op_event=end op_elapsed=0.236ms
Dec 20 06:16:03 debian-instance influxd-systemd-start.sh[6282]: ts=2024-12-20T06:16:03.156019Z lvl=info msg="Reindexing TSM data" log_id=0t_gAk7l000 service=storage-engine engine=tsm1 db_shard_id=1
Dec 20 06:16:03 debian-instance influxd-systemd-start.sh[6282]: ts=2024-12-20T06:16:03.156034Z lvl=info msg="Reindexing WAL data" log_id=0t_gAk7l000 service=storage-engine engine=tsm1 db_shard_id=1
Dec 20 06:16:03 debian-instance influxd-systemd-start.sh[6282]: ts=2024-12-20T06:16:03.164086Z lvl=info msg="saving field index changes (start)" log_id=0t_gAk7l000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Dec 20 06:16:03 debian-instance influxd-systemd-start.sh[6282]: ts=2024-12-20T06:16:03.165404Z lvl=info msg="saving field index changes (end)" log_id=0t_gAk7l000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=1.335ms
Dec 20 06:16:13 debian-instance influxd-systemd-start.sh[6282]: ts=2024-12-20T06:16:13.141896Z lvl=info msg="saving field index changes (start)" log_id=0t_gAk7l000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Dec 20 06:16:13 debian-instance influxd-systemd-start.sh[6282]: ts=2024-12-20T06:16:13.142466Z lvl=info msg="saving field index changes (end)" log_id=0t_gAk7l000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.574ms
Dec 20 06:16:15 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 06:16:15 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring:
```
</details>

<details>
<summary><b>TELEGRAF Logs</b></summary>

```
Dec 20 06:14:38 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 06:14:38 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 06:15:02 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 06:15:02 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 06:15:03 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 06:15:03 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 06:15:53 debian-instance systemd[1]: Starting telegraf.service - Telegraf...
Dec 20 06:15:53 debian-instance telegraf[6370]: 2024-12-20T06:15:53Z I! Loading config: /etc/telegraf/telegraf.conf
Dec 20 06:15:53 debian-instance telegraf[6370]: 2024-12-20T06:15:53Z I! Loading config: /etc/telegraf/telegraf.d/inputs.conf
Dec 20 06:15:53 debian-instance telegraf[6370]: 2024-12-20T06:15:53Z I! Loading config: /etc/telegraf/telegraf.d/output-localhost.conf
Dec 20 06:15:53 debian-instance telegraf[6370]: 2024-12-20T06:15:53Z I! Starting Telegraf 1.33.0 brought to you by InfluxData the makers of InfluxDB
Dec 20 06:15:53 debian-instance telegraf[6370]: 2024-12-20T06:15:53Z I! Available plugins: 236 inputs, 9 aggregators, 33 processors, 26 parsers, 63 outputs, 6 secret-stores
Dec 20 06:15:53 debian-instance telegraf[6370]: 2024-12-20T06:15:53Z I! Loaded inputs: cpu (2x) disk (2x) diskio (2x) interrupts kernel (2x) linux_sysctl_fs mem (2x) net netstat nstat processes (2x) swap (2x) system (2x)
Dec 20 06:15:53 debian-instance telegraf[6370]: 2024-12-20T06:15:53Z I! Loaded aggregators:
Dec 20 06:15:53 debian-instance telegraf[6370]: 2024-12-20T06:15:53Z I! Loaded processors:
Dec 20 06:15:53 debian-instance telegraf[6370]: 2024-12-20T06:15:53Z I! Loaded secretstores:
Dec 20 06:15:53 debian-instance telegraf[6370]: 2024-12-20T06:15:53Z I! Loaded outputs: influxdb_v2
Dec 20 06:15:53 debian-instance telegraf[6370]: 2024-12-20T06:15:53Z I! Tags enabled: host=debian-instance
Dec 20 06:15:53 debian-instance telegraf[6370]: 2024-12-20T06:15:53Z I! [agent] Config: Interval:10s, Quiet:false, Hostname:"debian-instance", Flush Interval:10s
Dec 20 06:15:53 debian-instance telegraf[6370]: 2024-12-20T06:15:53Z W! DeprecationWarning: Value "false" for option "ignore_protocol_stats" of plugin "inputs.net" deprecated since version 1.27.3 and will be removed in 1.36.0: use the 'inputs.nstat' plugin instead for protocol stats
Dec 20 06:15:53 debian-instance systemd[1]: Started telegraf.service - Telegraf.
Dec 20 06:15:53 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 06:16:00 debian-instance telegraf[6370]: 2024-12-20T06:16:00Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Dec 20 06:16:00 debian-instance telegraf[6370]: 2024-12-20T06:16:00Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Dec 20 06:16:00 debian-instance telegraf[6370]: 2024-12-20T06:16:00Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Dec 20 06:16:00 debian-instance telegraf[6370]: 2024-12-20T06:16:00Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Dec 20 06:16:00 debian-instance telegraf[6370]: 2024-12-20T06:16:00Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Dec 20 06:16:00 debian-instance telegraf[6370]: 2024-12-20T06:16:00Z W! [inputs.diskio] Unable to gather disk name for "sdb15": error reading /dev/.udev/db/block:sdb15: stat /dev/.udev/db/block:sdb15: no such file or directory
Dec 20 06:16:00 debian-instance telegraf[6370]: 2024-12-20T06:16:00Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Dec 20 06:16:00 debian-instance telegraf[6370]: 2024-12-20T06:16:00Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Dec 20 06:16:00 debian-instance telegraf[6370]: 2024-12-20T06:16:00Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Dec 20 06:16:00 debian-instance telegraf[6370]: 2024-12-20T06:16:00Z W! [inputs.diskio] Unable to gather disk name for "sdb14": error reading /dev/.udev/db/block:sdb14: stat /dev/.udev/db/block:sdb14: no such file or directory
Dec 20 06:16:00 debian-instance telegraf[6370]: 2024-12-20T06:16:00Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Dec 20 06:16:00 debian-instance telegraf[6370]: 2024-12-20T06:16:00Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Dec 20 06:16:00 debian-instance telegraf[6370]: 2024-12-20T06:16:00Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Dec 20 06:16:00 debian-instance telegraf[6370]: 2024-12-20T06:16:00Z W! [inputs.diskio] Unable to gather disk name for "sdb14": error reading /dev/.udev/db/block:sdb14: stat /dev/.udev/db/block:sdb14: no such file or directory
Dec 20 06:16:00 debian-instance telegraf[6370]: 2024-12-20T06:16:00Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Dec 20 06:16:00 debian-instance telegraf[6370]: 2024-12-20T06:16:00Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Dec 20 06:16:00 debian-instance telegraf[6370]: 2024-12-20T06:16:00Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Dec 20 06:16:00 debian-instance telegraf[6370]: 2024-12-20T06:16:00Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Dec 20 06:16:00 debian-instance telegraf[6370]: 2024-12-20T06:16:00Z W! [inputs.diskio] Unable to gather disk name for "sdb15": error reading /dev/.udev/db/block:sdb15: stat /dev/.udev/db/block:sdb15: no such file or directory
Dec 20 06:16:00 debian-instance telegraf[6370]: 2024-12-20T06:16:00Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Dec 20 06:16:15 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 06:16:15 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
```
</details>

<details>
<summary><b>LOKI Logs</b></summary>

```
Dec 20 06:15:03 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:15:03 debian-instance loki[5340]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:15:03 debian-instance loki[5340]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:15:03 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:15:03 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:15:05 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 1.
Dec 20 06:15:05 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:15:05 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:15:05 debian-instance loki[5364]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:15:05 debian-instance loki[5364]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:15:05 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:15:05 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:15:07 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 2.
Dec 20 06:15:07 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:15:07 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:15:07 debian-instance loki[5371]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:15:07 debian-instance loki[5371]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:15:07 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:15:07 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:15:09 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 3.
Dec 20 06:15:09 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:15:09 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:15:09 debian-instance loki[5379]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:15:09 debian-instance loki[5379]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:15:09 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:15:09 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:15:12 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 4.
Dec 20 06:15:12 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:15:12 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:15:12 debian-instance loki[5386]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:15:12 debian-instance loki[5386]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:15:12 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:15:12 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:15:14 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 5.
Dec 20 06:15:14 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:15:14 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:15:14 debian-instance loki[5393]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:15:14 debian-instance loki[5393]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:15:14 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:15:14 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:15:16 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 6.
Dec 20 06:15:16 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:15:16 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:15:16 debian-instance loki[5400]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:15:16 debian-instance loki[5400]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:15:16 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:15:16 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:15:18 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 7.
Dec 20 06:15:18 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:15:18 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:15:18 debian-instance loki[5407]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:15:18 debian-instance loki[5407]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:15:18 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:15:18 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:15:21 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 8.
Dec 20 06:15:21 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:15:21 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:15:21 debian-instance loki[5414]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:15:21 debian-instance loki[5414]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:15:21 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:15:21 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:15:23 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 9.
Dec 20 06:15:23 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:15:23 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:15:23 debian-instance loki[5421]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:15:23 debian-instance loki[5421]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:15:23 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:15:23 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:15:25 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 10.
Dec 20 06:15:25 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:15:25 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:15:25 debian-instance loki[5429]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:15:25 debian-instance loki[5429]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:15:25 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:15:25 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:15:27 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 11.
Dec 20 06:15:27 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:15:27 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:15:27 debian-instance loki[5436]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:15:27 debian-instance loki[5436]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:15:27 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:15:27 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:15:30 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 12.
Dec 20 06:15:30 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:15:30 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:15:30 debian-instance loki[5445]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:15:30 debian-instance loki[5445]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:15:30 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:15:30 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:15:32 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 13.
Dec 20 06:15:32 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:15:32 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:15:32 debian-instance loki[5452]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:15:32 debian-instance loki[5452]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:15:32 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:15:32 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:15:34 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 14.
Dec 20 06:15:34 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:15:34 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.710984827Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.1, branch=release-3.3.x, revision=60f2af32)"
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.711012779Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.712341753Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.714433459Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.072µs distinct_users_len=0 distinct_users=
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.714458095Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.714851702Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.714887088Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.71490398Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.715266409Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.719555578Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.71988802Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.722734469Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.722697911Z caller=module_service.go:82 msg=starting module=server
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.722940428Z caller=module_service.go:82 msg=starting module=memberlist-kv
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.722968311Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.722983369Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.722990512Z caller=module_service.go:82 msg=starting module=store
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.72300734Z caller=module_service.go:82 msg=starting module=ring
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.723070712Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.723097619Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=scheduler
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.723107157Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.723129442Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.723186595Z caller=module_service.go:82 msg=starting module=analytics
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.723247523Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.723260858Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.723298489Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.723333624Z caller=module_service.go:82 msg=starting module=ingester-querier
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.72339211Z caller=module_service.go:82 msg=starting module=distributor
Dec 20 06:15:34 debian-instance loki[5657]: level=error ts=2024-12-20T06:15:34.723427837Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.723435265Z caller=module_service.go:82 msg=starting module=ingester
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.723451405Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.723470297Z caller=ring.go:316 component=distributor msg="ring doesn't exist in KV store yet"
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.723490689Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.723530599Z caller=module_service.go:82 msg=starting module=ruler
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.723544044Z caller=ruler.go:533 msg="ruler up and running"
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.723544229Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=debian-instance ring=distributor
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.723624128Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=174.136µs errors=false
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.723634047Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.723823412Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=373.159µs errors=false
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.723837628Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.723844801Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=394.158µs
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.723894084Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.723920353Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.723962782Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.724045227Z caller=wal.go:156 msg=started component=wal
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.724099759Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=17.367593628s
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.724256057Z caller=module_service.go:82 msg=starting module=compactor
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.724329615Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.724328284Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=compactor
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.724336018Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.724394447Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.724399336Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.724436285Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.875923753Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.87598438Z caller=module_service.go:82 msg=starting module=query-scheduler
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.876042048Z caller=module_service.go:82 msg=starting module=querier
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.876085389Z caller=module_service.go:82 msg=starting module=query-frontend
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.915253796Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Dec 20 06:15:34 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:34.915316212Z caller=loki.go:542 msg="Loki started" startup_time=219.364073ms
Dec 20 06:15:37 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:37.876811431Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Dec 20 06:15:37 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:37.876821109Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Dec 20 06:15:40 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:39.915876878Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Dec 20 06:15:40 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:39.915934697Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Dec 20 06:15:44 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:44.876759355Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Dec 20 06:15:53 debian-instance systemd[1]: Stopping loki.service - Loki service...
Dec 20 06:15:53 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:53.898754762Z caller=signals.go:62 msg="=== received SIGINT/SIGTERM ===\n*** exiting"
Dec 20 06:15:53 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:53.899130362Z caller=manager.go:267 msg="stopping user managers"
Dec 20 06:15:53 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:53.899143126Z caller=manager.go:281 msg="all user managers stopped"
Dec 20 06:15:53 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:53.899150269Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Dec 20 06:15:53 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:53.89916686Z caller=module_service.go:120 msg="module stopped" module=ruler
Dec 20 06:15:53 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:53.899184263Z caller=compactor.go:475 msg="compactor exiting"
Dec 20 06:15:53 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:53.899198289Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=compactor
Dec 20 06:15:53 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:53.89930533Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=compactor
Dec 20 06:15:53 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:53.899337039Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=compactor
Dec 20 06:15:53 debian-instance loki[5657]: level=error ts=2024-12-20T06:15:53.899350354Z caller=compactor.go:534 msg="failed to run compaction" err="context canceled"
Dec 20 06:15:53 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:53.899378356Z caller=compactor.go:592 msg="compactor started"
Dec 20 06:15:53 debian-instance loki[5657]: level=error ts=2024-12-20T06:15:53.899391704Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Dec 20 06:15:53 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:53.899436084Z caller=module_service.go:120 msg="module stopped" module=compactor
Dec 20 06:15:53 debian-instance loki[5657]: level=error ts=2024-12-20T06:15:53.899444162Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Dec 20 06:15:53 debian-instance loki[5657]: level=error ts=2024-12-20T06:15:53.899460623Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Dec 20 06:15:53 debian-instance loki[5657]: level=error ts=2024-12-20T06:15:53.899473036Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Dec 20 06:15:53 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:53.899543205Z caller=wal.go:144 msg=stopped component=wal
Dec 20 06:15:53 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:53.899557542Z caller=lifecycler.go:594 component=ingester msg="lifecycler loop() exited gracefully" ring=ingester
Dec 20 06:15:53 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:53.899571047Z caller=lifecycler.go:977 component=ingester msg="changing instance state from" old_state=ACTIVE new_state=LEAVING ring=ingester
Dec 20 06:15:53 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:53.899638283Z caller=lifecycler.go:1056 component=ingester msg="transfers are disabled"
Dec 20 06:15:53 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:53.899646288Z caller=lifecycler.go:1073 component=ingester msg="lifecycler entering final sleep before shutdown" final_sleep=0s
Dec 20 06:15:53 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:53.899976997Z caller=lifecycler.go:646 component=ingester msg="instance removed from the KV store" ring=ingester
Dec 20 06:15:53 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:53.900012474Z caller=basic_lifecycler.go:240 component=distributor msg="ring lifecycler is shutting down" ring=distributor
Dec 20 06:15:53 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:53.900081052Z caller=basic_lifecycler.go:405 component=distributor msg="unregistering instance from ring" ring=distributor
Dec 20 06:15:53 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:53.900120436Z caller=basic_lifecycler.go:280 component=distributor msg="instance removed from the ring" ring=distributor
Dec 20 06:15:53 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:53.900456825Z caller=module_service.go:120 msg="module stopped" module=ingester
Dec 20 06:15:53 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:53.900581709Z caller=module_service.go:120 msg="module stopped" module=distributor
Dec 20 06:15:53 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:53.901260961Z caller=module_service.go:120 msg="module stopped" module=querier
Dec 20 06:15:53 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:53.90130884Z caller=module_service.go:120 msg="module stopped" module=ingester-querier
Dec 20 06:15:53 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:53.901620674Z caller=table_manager.go:77 index-store=tsdb-2024-05-30 msg="stopping table manager"
Dec 20 06:15:53 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:53.901641543Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Dec 20 06:15:53 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:53.90165592Z caller=module_service.go:120 msg="module stopped" module=store
Dec 20 06:15:54 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:54.400276261Z caller=module_service.go:120 msg="module stopped" module=query-frontend
Dec 20 06:15:54 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:54.400399612Z caller=module_service.go:120 msg="module stopped" module=query-frontend-tripperware
Dec 20 06:15:54 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:54.400425423Z caller=module_service.go:120 msg="module stopped" module=query-scheduler
Dec 20 06:15:54 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:54.400453656Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=scheduler
Dec 20 06:15:54 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:54.400493248Z caller=module_service.go:120 msg="module stopped" module=cache-generation-loader
Dec 20 06:15:54 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:54.400560987Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=scheduler
Dec 20 06:15:54 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:54.400622539Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=scheduler
Dec 20 06:15:54 debian-instance loki[5657]: level=info ts=2024-12-20T06:15:54.400632658Z caller=module_service.go:120 msg="module stopped" module=query-scheduler-ring
Dec 20 06:16:14 debian-instance loki[5657]: level=info ts=2024-12-20T06:16:14.7296415Z caller=module_service.go:120 msg="module stopped" module=analytics
Dec 20 06:16:14 debian-instance loki[5657]: level=info ts=2024-12-20T06:16:14.737721624Z caller=module_service.go:120 msg="module stopped" module=ring
Dec 20 06:16:14 debian-instance loki[5657]: level=info ts=2024-12-20T06:16:14.737753464Z caller=module_service.go:120 msg="module stopped" module=memberlist-kv
Dec 20 06:16:14 debian-instance loki[5657]: level=info ts=2024-12-20T06:16:14.738085836Z caller=modules.go:1917 msg="server stopped"
Dec 20 06:16:14 debian-instance loki[5657]: level=info ts=2024-12-20T06:16:14.738101736Z caller=module_service.go:120 msg="module stopped" module=server
Dec 20 06:16:14 debian-instance loki[5657]: level=info ts=2024-12-20T06:16:14.738116594Z caller=loki.go:542 msg="Loki stopped" running_time=40.042164805s
Dec 20 06:16:14 debian-instance systemd[1]: loki.service: Deactivated successfully.
Dec 20 06:16:14 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:16:14 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.831298045Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.1, branch=release-3.3.x, revision=60f2af32)"
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.831478553Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.832344424Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.83552402Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.83563249Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.132µs distinct_users_len=0 distinct_users=
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.8356754Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.835917323Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.835948902Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.83596894Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.838210386Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.83999666Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.842227836Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.842251099Z caller=module_service.go:82 msg=starting module=server
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.84230279Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.84230952Z caller=module_service.go:82 msg=starting module=memberlist-kv
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.842368012Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.842374972Z caller=module_service.go:82 msg=starting module=ring
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.842383772Z caller=module_service.go:82 msg=starting module=store
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.842495588Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.842569266Z caller=module_service.go:82 msg=starting module=analytics
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.842607376Z caller=module_service.go:82 msg=starting module=ingester-querier
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.842643788Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.842653417Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=scheduler
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.842663515Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.842672689Z caller=module_service.go:82 msg=starting module=ruler
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.842685062Z caller=ruler.go:533 msg="ruler up and running"
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.84269268Z caller=module_service.go:82 msg=starting module=compactor
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.842728306Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.842751476Z caller=module_service.go:82 msg=starting module=ingester
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.842754976Z caller=module_service.go:82 msg=starting module=distributor
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.842766374Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Dec 20 06:16:14 debian-instance loki[6455]: level=error ts=2024-12-20T06:16:14.842781506Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.842798244Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.842809619Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.842822012Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.842831256Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=66.284µs errors=false
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.842838463Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=compactor
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.842840042Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.842846398Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.842864311Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.842865411Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=debian-instance ring=distributor
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.842912712Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.843021311Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=256.28µs errors=false
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.843032392Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.843037471Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=272.45µs
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.843083478Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.843126248Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.843173807Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.843243872Z caller=wal.go:156 msg=started component=wal
Dec 20 06:16:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.843259237Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=15.072453531s
Dec 20 06:16:15 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.973330579Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Dec 20 06:16:15 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:14.973457587Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Dec 20 06:16:15 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:15.006520076Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Dec 20 06:16:15 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:15.006592061Z caller=module_service.go:82 msg=starting module=query-scheduler
Dec 20 06:16:15 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:15.006737442Z caller=module_service.go:82 msg=starting module=querier
Dec 20 06:16:15 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:15.006762455Z caller=module_service.go:82 msg=starting module=query-frontend
Dec 20 06:16:15 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:15.151004245Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Dec 20 06:16:15 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:15.151062795Z caller=loki.go:542 msg="Loki started" startup_time=338.349158ms
Dec 20 06:16:18 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:18.006790987Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Dec 20 06:16:18 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:18.006863924Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Dec 20 06:16:20 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:20.152053373Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Dec 20 06:16:20 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:20.152132631Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Dec 20 06:16:25 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:25.007051946Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Dec 20 06:16:44 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:44.843521534Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Dec 20 06:16:44 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:44.843543666Z caller=recalculate_owned_streams.go:63 msg="detected ring changes, re-evaluating streams ownership"
Dec 20 06:16:44 debian-instance loki[6455]: level=info ts=2024-12-20T06:16:44.843555307Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Dec 20 06:17:12 debian-instance loki[6455]: level=info ts=2024-12-20T06:17:12.170769425Z caller=roundtrip.go:359 org_id=fake traceID=161c5a6a54bd1e62 msg="executing query" type=range query="{job=\"loki.source.journal.read\"}" start=2024-12-20T06:12:12.16974611Z end=2024-12-20T06:17:12.16974611Z start_delta=5m0.00102048s end_delta=1.02067ms length=5m0s step=1000 query_hash=1494052604
Dec 20 06:17:12 debian-instance loki[6455]: level=info ts=2024-12-20T06:17:12.171800976Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=false table=index_20077 wait_for_lock=811ns
Dec 20 06:17:12 debian-instance loki[6455]: level=info ts=2024-12-20T06:17:12.171821705Z caller=table_manager.go:204 index-store=tsdb-2024-05-30 msg="downloading all files for table" table=index_20077
Dec 20 06:17:12 debian-instance loki[6455]: ts=2024-12-20T06:17:12.17215012Z caller=spanlogger.go:111 table-name=index_20077 user-id=fake user=fake caller=log.go:168 level=info msg="init index set" duration=117.77µs success=true
Dec 20 06:17:12 debian-instance loki[6455]: ts=2024-12-20T06:17:12.172149793Z caller=spanlogger.go:111 table-name=index_20077 user=fake caller=log.go:168 level=info msg="init index set" duration=169.427µs success=true
Dec 20 06:17:12 debian-instance loki[6455]: ts=2024-12-20T06:17:12.172170953Z caller=spanlogger.go:111 table-name=index_20077 user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=169.427µs
Dec 20 06:17:12 debian-instance loki[6455]: ts=2024-12-20T06:17:12.172178377Z caller=spanlogger.go:111 table-name=index_20077 user-id=fake user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=117.77µs
Dec 20 06:17:12 debian-instance loki[6455]: level=info ts=2024-12-20T06:17:12.172262501Z caller=metrics.go:409 org_id=fake traceID=161c5a6a54bd1e62 latency=fast query_type=stats start=2024-12-20T06:11:42Z end=2024-12-20T06:17:12Z start_delta=5m30.172260046s end_delta=172.260316ms length=5m30s duration=754.352µs status=200 query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 total_entries=1
Dec 20 06:17:12 debian-instance loki[6455]: level=info ts=2024-12-20T06:17:12.17400687Z caller=engine.go:263 component=querier org_id=fake traceID=161c5a6a54bd1e62 msg="executing query" query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 type=range length=5m0s step=1s
Dec 20 06:17:12 debian-instance loki[6455]: level=info ts=2024-12-20T06:17:12.176262288Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20077 wait_for_lock=621ns
Dec 20 06:17:12 debian-instance loki[6455]: level=info ts=2024-12-20T06:17:12.176559719Z caller=metrics.go:237 component=querier org_id=fake traceID=161c5a6a54bd1e62 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.006800144s end_delta=6.800314ms step=1s duration=2.496324ms status=200 limit=2 returned_lines=2 throughput=69MB total_bytes=172kB total_bytes_structured_metadata=13kB lines_per_second=638538 total_lines=1594 post_filter_lines=1594 total_entries=2 store_chunks_download_time=0s queue_time=77.298µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=102.786µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=172kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1594 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Dec 20 06:17:12 debian-instance loki[6455]: level=info ts=2024-12-20T06:17:12.177686616Z caller=metrics.go:237 component=frontend org_id=fake traceID=161c5a6a54bd1e62 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.007932681s end_delta=7.932811ms step=1s duration=6.764344ms status=200 limit=2 returned_lines=0 throughput=26MB total_bytes=172kB total_bytes_structured_metadata=13kB lines_per_second=235647 total_lines=1594 post_filter_lines=1594 total_entries=2 store_chunks_download_time=0s queue_time=77µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=102.786µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=172kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1594 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Dec 20 06:17:13 debian-instance loki[6455]: level=info ts=2024-12-20T06:17:13.052523417Z caller=roundtrip.go:359 org_id=fake traceID=24d841024d093ed5 msg="executing query" type=range query="{job=~\"loki.*|systemd-journal|alloy.*\"}" start=2024-12-20T06:12:12Z end=2024-12-20T06:17:13.051413439Z start_delta=5m1.052521653s end_delta=1.108365ms length=5m1.051413439s step=1000 query_hash=678938088
Dec 20 06:17:13 debian-instance loki[6455]: level=info ts=2024-12-20T06:17:13.053137467Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20077 wait_for_lock=1.552µs
Dec 20 06:17:13 debian-instance loki[6455]: level=info ts=2024-12-20T06:17:13.05335126Z caller=metrics.go:409 org_id=fake traceID=24d841024d093ed5 latency=fast query_type=stats start=2024-12-20T06:11:42Z end=2024-12-20T06:17:13Z start_delta=5m31.053349266s end_delta=53.349487ms length=5m31s duration=278.315µs status=200 query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 total_entries=1
Dec 20 06:17:13 debian-instance loki[6455]: level=info ts=2024-12-20T06:17:13.054097187Z caller=engine.go:263 component=querier org_id=fake traceID=24d841024d093ed5 msg="executing query" query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 type=range length=5m1.051413439s step=1s
Dec 20 06:17:13 debian-instance loki[6455]: level=info ts=2024-12-20T06:17:13.056495613Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20077 wait_for_lock=1.512µs
Dec 20 06:17:13 debian-instance loki[6455]: level=info ts=2024-12-20T06:17:13.056759621Z caller=metrics.go:237 component=querier org_id=fake traceID=24d841024d093ed5 latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m1.051413439s start_delta=5m1.056747138s end_delta=5.333849ms step=1s duration=2.614094ms status=200 limit=10 returned_lines=10 throughput=69MB total_bytes=180kB total_bytes_structured_metadata=13kB lines_per_second=618952 total_lines=1618 post_filter_lines=1618 total_entries=10 store_chunks_download_time=0s queue_time=32.393µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=114.431µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=180kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1618 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Dec 20 06:17:13 debian-instance loki[6455]: level=info ts=2024-12-20T06:17:13.057332474Z caller=metrics.go:237 component=frontend org_id=fake traceID=24d841024d093ed5 latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m1.051413439s start_delta=5m1.057324789s end_delta=5.91147ms step=1s duration=4.646212ms status=200 limit=10 returned_lines=0 throughput=39MB total_bytes=180kB total_bytes_structured_metadata=13kB lines_per_second=348240 total_lines=1618 post_filter_lines=1618 total_entries=10 store_chunks_download_time=0s queue_time=32µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=114.431µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=180kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1618 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Dec 20 06:17:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:17:14.836223021Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Dec 20 06:17:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:17:14.843873342Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Dec 20 06:17:14 debian-instance loki[6455]: level=info ts=2024-12-20T06:17:14.843894992Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
```
</details>

<details>
<summary><b>ALLOY Logs</b></summary>

```
Dec 20 06:16:15 debian-instance systemd[1]: Started alloy.service - Vendor-agnostic OpenTelemetry Collector distribution with programmable pipelines.
Dec 20 06:16:15 debian-instance alloy[6546]: ts=2024-12-20T06:16:15.816851018Z level=info "boringcrypto enabled"=false
Dec 20 06:16:15 debian-instance alloy[6546]: ts=2024-12-20T06:16:15.81270658Z level=info source=/go/pkg/mod/github.com/!kim!machine!gun/automemlimit@v0.6.0/memlimit/memlimit.go:170 msg="memory is not limited, skipping: %v" package=github.com/KimMachineGun/automemlimit/memlimit !BADKEY="memory is not limited"
Dec 20 06:16:15 debian-instance alloy[6546]: ts=2024-12-20T06:16:15.816917683Z level=info msg="no peer discovery configured: both join and discover peers are empty" service=cluster
Dec 20 06:16:15 debian-instance alloy[6546]: ts=2024-12-20T06:16:15.816926339Z level=info msg="starting complete graph evaluation" controller_path=/ controller_id="" trace_id=e5ee2602c7bf8abde53bb06b487436bc
Dec 20 06:16:15 debian-instance alloy[6546]: ts=2024-12-20T06:16:15.816938412Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=e5ee2602c7bf8abde53bb06b487436bc node_id=loki.write.localhost duration=750.685µs
Dec 20 06:16:15 debian-instance alloy[6546]: ts=2024-12-20T06:16:15.816949994Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=e5ee2602c7bf8abde53bb06b487436bc node_id=loki.relabel.journal duration=241.712µs
Dec 20 06:16:15 debian-instance alloy[6546]: ts=2024-12-20T06:16:15.81695901Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=e5ee2602c7bf8abde53bb06b487436bc node_id=loki.source.journal.read duration=2.09427ms
Dec 20 06:16:15 debian-instance alloy[6546]: ts=2024-12-20T06:16:15.816970442Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=e5ee2602c7bf8abde53bb06b487436bc node_id=logging duration=142.847µs
Dec 20 06:16:15 debian-instance alloy[6546]: ts=2024-12-20T06:16:15.816991762Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=e5ee2602c7bf8abde53bb06b487436bc node_id=otel duration=7.905µs
Dec 20 06:16:15 debian-instance alloy[6546]: ts=2024-12-20T06:16:15.817045051Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=e5ee2602c7bf8abde53bb06b487436bc node_id=remotecfg duration=40.996µs
Dec 20 06:16:15 debian-instance alloy[6546]: ts=2024-12-20T06:16:15.817071802Z level=info msg="applying non-TLS config to HTTP server" service=http
Dec 20 06:16:15 debian-instance alloy[6546]: ts=2024-12-20T06:16:15.817081199Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=e5ee2602c7bf8abde53bb06b487436bc node_id=http duration=19.166µs
Dec 20 06:16:15 debian-instance alloy[6546]: ts=2024-12-20T06:16:15.817101317Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=e5ee2602c7bf8abde53bb06b487436bc node_id=cluster duration=5.32µs
Dec 20 06:16:15 debian-instance alloy[6546]: ts=2024-12-20T06:16:15.817133637Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=e5ee2602c7bf8abde53bb06b487436bc node_id=livedebugging duration=17.743µs
Dec 20 06:16:15 debian-instance alloy[6546]: ts=2024-12-20T06:16:15.817151611Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=e5ee2602c7bf8abde53bb06b487436bc node_id=ui duration=4.147µs
Dec 20 06:16:15 debian-instance alloy[6546]: ts=2024-12-20T06:16:15.817168342Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=e5ee2602c7bf8abde53bb06b487436bc node_id=labelstore duration=6.392µs
Dec 20 06:16:15 debian-instance alloy[6546]: ts=2024-12-20T06:16:15.817194872Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=e5ee2602c7bf8abde53bb06b487436bc node_id=tracing duration=11.391µs
Dec 20 06:16:15 debian-instance alloy[6546]: ts=2024-12-20T06:16:15.817205562Z level=info msg="finished complete graph evaluation" controller_path=/ controller_id="" trace_id=e5ee2602c7bf8abde53bb06b487436bc duration=3.566757ms
Dec 20 06:16:15 debian-instance alloy[6546]: ts=2024-12-20T06:16:15.817641478Z level=info msg="scheduling loaded components and services"
Dec 20 06:16:15 debian-instance alloy[6546]: ts=2024-12-20T06:16:15.818115703Z level=info msg="starting cluster node" service=cluster peers_count=0 peers="" advertise_addr=127.0.0.1:12345
Dec 20 06:16:15 debian-instance alloy[6546]: ts=2024-12-20T06:16:15.818262902Z level=info msg="now listening for http traffic" service=http addr=0.0.0.0:12345
Dec 20 06:16:15 debian-instance alloy[6546]: ts=2024-12-20T06:16:15.818358658Z level=info msg="peers changed" service=cluster peers_count=1 peers=debian-instance
```
</details>


## Process Information

<details>
<summary><b>INFLUXD Processes</b></summary>

```
COMMAND  PID     USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
influxd 6282 influxdb  cwd       DIR               0,48      4096 4998754 /
influxd 6282 influxdb  rtd       DIR               0,48      4096 4998754 /
influxd 6282 influxdb  txt       REG               0,48 121321064 4999724 /usr/bin/influxd
influxd 6282 influxdb  mem       REG               8,17           4999879 /var/lib/influxdb/engine/data/d2c7b60413a0a422/_series/07/0000 (path dev=0,48)
influxd 6282 influxdb  mem       REG               8,17           4999877 /var/lib/influxdb/engine/data/d2c7b60413a0a422/_series/06/0000 (path dev=0,48)
influxd 6282 influxdb  mem       REG               8,17           4999875 /var/lib/influxdb/engine/data/d2c7b60413a0a422/_series/05/0000 (path dev=0,48)
influxd 6282 influxdb  mem       REG               8,17           4999873 /var/lib/influxdb/engine/data/d2c7b60413a0a422/_series/04/0000 (path dev=0,48)
influxd 6282 influxdb  mem       REG               8,17           4999871 /var/lib/influxdb/engine/data/d2c7b60413a0a422/_series/03/0000 (path dev=0,48)
influxd 6282 influxdb  mem       REG               8,17           4999869 /var/lib/influxdb/engine/data/d2c7b60413a0a422/_series/02/0000 (path dev=0,48)
influxd 6282 influxdb  mem       REG               8,17           4999867 /var/lib/influxdb/engine/data/d2c7b60413a0a422/_series/01/0000 (path dev=0,48)
influxd 6282 influxdb  mem       REG               8,17           4999865 /var/lib/influxdb/engine/data/d2c7b60413a0a422/_series/00/0000 (path dev=0,48)
influxd 6282 influxdb  mem       REG               8,17           4999648 /var/lib/influxdb/influxd.bolt (path dev=0,48)
influxd 6282 influxdb  mem       REG               8,17           4999724 /usr/bin/influxd (path dev=0,48)
influxd 6282 influxdb    0r      CHR                1,3       0t0      47 /dev/null
influxd 6282 influxdb    1u     unix 0xffff8df0d774fb40       0t0  111713 type=STREAM (CONNECTED)
influxd 6282 influxdb    2u     unix 0xffff8df0d774fb40       0t0  111713 type=STREAM (CONNECTED)
influxd 6282 influxdb    3uW     REG               0,48    131072 4999648 /var/lib/influxdb/influxd.bolt
influxd 6282 influxdb    4u  a_inode               0,15         0    2071 [eventpoll:5,8,9]
influxd 6282 influxdb    5r     FIFO               0,14       0t0  109513 pipe
influxd 6282 influxdb    6w     FIFO               0,14       0t0  109513 pipe
influxd 6282 influxdb    7u      REG               0,48    122880 4999654 /var/lib/influxdb/influxd.sqlite
influxd 6282 influxdb    8u     IPv6             110840       0t0     TCP *:8086 (LISTEN)
influxd 6282 influxdb    9u     IPv6             115916       0t0     TCP localhost:8086->localhost:48590 (ESTABLISHED)
influxd 6282 influxdb   10w      REG               0,48   4194304 4999865 /var/lib/influxdb/engine/data/d2c7b60413a0a422/_series/00/0000
influxd 6282 influxdb   11w      REG               0,48   4194304 4999867 /var/lib/influxdb/engine/data/d2c7b60413a0a422/_series/01/0000
influxd 6282 influxdb   12w      REG               0,48   4194304 4999869 /var/lib/influxdb/engine/data/d2c7b60413a0a422/_series/02/0000
influxd 6282 influxdb   13w      REG               0,48   4194304 4999871 /var/lib/influxdb/engine/data/d2c7b60413a0a422/_series/03/0000
influxd 6282 influxdb   14w      REG               0,48   4194304 4999873 /var/lib/influxdb/engine/data/d2c7b60413a0a422/_series/04/0000
influxd 6282 influxdb   15w      REG               0,48   4194304 4999875 /var/lib/influxdb/engine/data/d2c7b60413a0a422/_series/05/0000
influxd 6282 influxdb   16w      REG               0,48   4194304 4999877 /var/lib/influxdb/engine/data/d2c7b60413a0a422/_series/06/0000
influxd 6282 influxdb   17w      REG               0,48   4194304 4999879 /var/lib/influxdb/engine/data/d2c7b60413a0a422/_series/07/0000
influxd 6282 influxdb   18w      REG               0,48        27 4999884 /var/lib/influxdb/engine/data/d2c7b60413a0a422/autogen/1/index/3/L0-00000001.tsl
influxd 6282 influxdb   19w      REG               0,48       117 4999886 /var/lib/influxdb/engine/data/d2c7b60413a0a422/autogen/1/index/1/L0-00000001.tsl
influxd 6282 influxdb   20w      REG               0,48        36 4999889 /var/lib/influxdb/engine/data/d2c7b60413a0a422/autogen/1/index/2/L0-00000001.tsl
influxd 6282 influxdb   21w      REG               0,48       117 4999888 /var/lib/influxdb/engine/data/d2c7b60413a0a422/autogen/1/index/0/L0-00000001.tsl
influxd 6282 influxdb   22w      REG               0,48        72 4999896 /var/lib/influxdb/engine/data/d2c7b60413a0a422/autogen/1/index/6/L0-00000001.tsl
influxd 6282 influxdb   23w      REG               0,48        72 4999903 /var/lib/influxdb/engine/data/d2c7b60413a0a422/autogen/1/index/7/L0-00000001.tsl
influxd 6282 influxdb   24u      REG               0,48     87068 4999954 /var/lib/influxdb/engine/wal/d2c7b60413a0a422/autogen/1/_00001.wal
influxd 6282 influxdb   25w      REG               0,48        81 4999900 /var/lib/influxdb/engine/data/d2c7b60413a0a422/autogen/1/index/4/L0-00000001.tsl
influxd 6282 influxdb   26w      REG               0,48       117 4999901 /var/lib/influxdb/engine/data/d2c7b60413a0a422/autogen/1/index/5/L0-00000001.tsl
```
</details>

<details>
<summary><b>TELEGRAF Processes</b></summary>

```
COMMAND   PID     USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
telegraf 6370 telegraf  cwd       DIR               0,48      4096 4998754 /
telegraf 6370 telegraf  rtd       DIR               0,48      4096 4998754 /
telegraf 6370 telegraf  txt       REG               0,48 268763288 4999773 /usr/bin/telegraf
telegraf 6370 telegraf  mem       REG               8,17           4999773 /usr/bin/telegraf (path dev=0,48)
telegraf 6370 telegraf    0r      CHR                1,3       0t0      47 /dev/null
telegraf 6370 telegraf    1u     unix 0xffff8df0c5648cc0       0t0  112878 type=STREAM (CONNECTED)
telegraf 6370 telegraf    2u     unix 0xffff8df0c5648cc0       0t0  112878 type=STREAM (CONNECTED)
telegraf 6370 telegraf    3u     unix 0xffff8df0d774bfc0       0t0  111969 type=DGRAM (CONNECTED)
telegraf 6370 telegraf    4u  a_inode               0,15         0    2071 [eventpoll:3,5,17]
telegraf 6370 telegraf    5u  a_inode               0,15         0    2071 [eventfd:16]
telegraf 6370 telegraf    6u  a_inode               0,15         0    2071 [pidfd:1]
telegraf 6370 telegraf    7u  a_inode               0,15         0    2071 [pidfd:28]
telegraf 6370 telegraf    8u  a_inode               0,15         0    2071 [pidfd]
telegraf 6370 telegraf    9u  a_inode               0,15         0    2071 [pidfd:6282]
telegraf 6370 telegraf   10u  a_inode               0,15         0    2071 [pidfd]
telegraf 6370 telegraf   11u  a_inode               0,15         0    2071 [pidfd]
telegraf 6370 telegraf   12u  a_inode               0,15         0    2071 [pidfd]
telegraf 6370 telegraf   13u  a_inode               0,15         0    2071 [pidfd]
telegraf 6370 telegraf   14u  a_inode               0,15         0    2071 [pidfd]
telegraf 6370 telegraf   15u  a_inode               0,15         0    2071 [pidfd]
telegraf 6370 telegraf   16u  a_inode               0,15         0    2071 [pidfd:6370]
telegraf 6370 telegraf   17u     IPv4             114363       0t0     TCP localhost:48590->localhost:8086 (ESTABLISHED)
```
</details>

<details>
<summary><b>LOKI Processes</b></summary>

```
COMMAND  PID USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
loki    6455 loki  cwd       DIR               0,48      4096 4998754 /
loki    6455 loki  rtd       DIR               0,48      4096 4998754 /
loki    6455 loki  txt       REG               0,48 102408344 4999825 /usr/bin/loki
loki    6455 loki  mem       REG               8,17           4999825 /usr/bin/loki (path dev=0,48)
loki    6455 loki    0r      CHR                1,3       0t0      47 /dev/null
loki    6455 loki    1u     unix 0xffff8df16279b300       0t0  115033 type=STREAM (CONNECTED)
loki    6455 loki    2u     unix 0xffff8df16279b300       0t0  115033 type=STREAM (CONNECTED)
loki    6455 loki    3u     unix 0xffff8df16279aa80       0t0  115037 @80783 type=DGRAM (UNCONNECTED)
loki    6455 loki    4u  a_inode               0,15         0    2071 [eventpoll:3,5,6,7,8,9,10,13,14,15,16,17,18,19,20,21,22,25,26,27,28]
loki    6455 loki    5u  a_inode               0,15         0    2071 [eventfd:15]
loki    6455 loki    6u     IPv4             115088       0t0     UDP localhost:45728->localhost:6831 
loki    6455 loki    7u     unix 0xffff8df162798440       0t0  115039 type=DGRAM (CONNECTED)
loki    6455 loki    8u     IPv6             115095       0t0     TCP *:3100 (LISTEN)
loki    6455 loki    9u     IPv6             115096       0t0     TCP *:9095 (LISTEN)
loki    6455 loki   10u     IPv4             117866       0t0     TCP localhost:60010->localhost:9095 (ESTABLISHED)
loki    6455 loki   11w      REG               8,17         0    7078 /tmp/loki/tsdb-shipper-active/wal/filesystem_2024-05-30/1734675374/00000000
loki    6455 loki   12w      REG               8,17    223445    7101 /tmp/loki/wal/00000001
loki    6455 loki   13u     IPv6             116941       0t0     TCP localhost:9095->localhost:60010 (ESTABLISHED)
loki    6455 loki   14u     IPv4             118151       0t0     TCP localhost:60020->localhost:9095 (ESTABLISHED)
loki    6455 loki   15u     IPv6             118152       0t0     TCP localhost:9095->localhost:60020 (ESTABLISHED)
loki    6455 loki   16u     IPv6             117405       0t0     TCP localhost:3100->localhost:41174 (ESTABLISHED)
loki    6455 loki   17u     IPv4             118822       0t0     TCP localhost:60034->localhost:9095 (ESTABLISHED)
loki    6455 loki   18u     IPv6             118823       0t0     TCP localhost:9095->localhost:60034 (ESTABLISHED)
loki    6455 loki   19u     IPv4             117751       0t0     TCP localhost:60036->localhost:9095 (ESTABLISHED)
loki    6455 loki   20u     IPv6             117752       0t0     TCP localhost:9095->localhost:60036 (ESTABLISHED)
loki    6455 loki   21u     IPv4             120831       0t0     TCP localhost:52436->localhost:9095 (ESTABLISHED)
loki    6455 loki   22u     IPv6             122792       0t0     TCP localhost:9095->localhost:52436 (ESTABLISHED)
loki    6455 loki   23u  a_inode               0,15         0    2071 [pidfd:6455]
loki    6455 loki   25u     IPv4             163398       0t0     TCP debian-instance:45014->debian-instance:9095 (ESTABLISHED)
loki    6455 loki   26u     IPv6             163399       0t0     TCP debian-instance:9095->debian-instance:45014 (ESTABLISHED)
loki    6455 loki   27u     IPv4             161525       0t0     TCP localhost:51472->localhost:9095 (ESTABLISHED)
loki    6455 loki   28u     IPv6             163401       0t0     TCP localhost:9095->localhost:51472 (ESTABLISHED)
```
</details>

<details>
<summary><b>ALLOY Processes</b></summary>

```
COMMAND  PID  USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
alloy   6546 alloy  cwd       DIR               0,48      4096 4999718 /var/lib/alloy
alloy   6546 alloy  rtd       DIR               0,48      4096 4998754 /
alloy   6546 alloy  txt       REG               0,48 303806752 4999841 /usr/bin/alloy
alloy   6546 alloy  mem       REG               8,17           4999841 /usr/bin/alloy (path dev=0,48)
alloy   6546 alloy  mem       REG               8,17           4998819 /var/log/journal/210fde3b3daa48d7a07704c9e990c5d5/system.journal (path dev=0,48)
alloy   6546 alloy  mem       REG               8,17           4487081 /usr/lib/x86_64-linux-gnu/libgpg-error.so.0.33.1 (path dev=0,48)
alloy   6546 alloy  mem       REG               8,17           4487087 /usr/lib/x86_64-linux-gnu/liblz4.so.1.9.4 (path dev=0,48)
alloy   6546 alloy  mem       REG               8,17           4487152 /usr/lib/x86_64-linux-gnu/libzstd.so.1.5.4 (path dev=0,48)
alloy   6546 alloy  mem       REG               8,17           4487089 /usr/lib/x86_64-linux-gnu/liblzma.so.5.4.1 (path dev=0,48)
alloy   6546 alloy  mem       REG               8,17           4487075 /usr/lib/x86_64-linux-gnu/libgcrypt.so.20.4.1 (path dev=0,48)
alloy   6546 alloy  mem       REG               8,17           4487056 /usr/lib/x86_64-linux-gnu/libcap.so.2.66 (path dev=0,48)
alloy   6546 alloy  mem       REG               8,17           4487132 /usr/lib/x86_64-linux-gnu/libsystemd.so.0.35.0 (path dev=0,48)
alloy   6546 alloy  mem       REG               8,17           4487051 /usr/lib/x86_64-linux-gnu/libc.so.6 (path dev=0,48)
alloy   6546 alloy  mem       REG               8,17           4487064 /usr/lib/x86_64-linux-gnu/libdl.so.2 (path dev=0,48)
alloy   6546 alloy  mem       REG               8,17           4487117 /usr/lib/x86_64-linux-gnu/libpthread.so.0 (path dev=0,48)
alloy   6546 alloy  mem       REG               8,17           4487033 /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2 (path dev=0,48)
alloy   6546 alloy    0r      CHR                1,3       0t0      47 /dev/null
alloy   6546 alloy    1u     unix 0xffff8df12d7bd940       0t0  117140 type=STREAM (CONNECTED)
alloy   6546 alloy    2u     unix 0xffff8df12d7bd940       0t0  117140 type=STREAM (CONNECTED)
alloy   6546 alloy    3u     IPv6             116394       0t0     TCP *:12345 (LISTEN)
alloy   6546 alloy    4u  a_inode               0,15         0    2071 [eventpoll:3,5,9]
alloy   6546 alloy    5r     FIFO               0,14       0t0  116376 pipe
alloy   6546 alloy    6w     FIFO               0,14       0t0  116376 pipe
alloy   6546 alloy    7r  a_inode               0,15         0    2071 inotify
alloy   6546 alloy    8r      REG               0,48   8388608 4998819 /var/log/journal/210fde3b3daa48d7a07704c9e990c5d5/system.journal
alloy   6546 alloy    9u     IPv4             117404       0t0     TCP localhost:41174->localhost:3100 (ESTABLISHED)
```
</details>

