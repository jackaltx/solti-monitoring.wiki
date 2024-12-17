# Test Results: 2024-12-17T03:37:40Z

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
Dec 17 03:35:35 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 03:35:38 instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 17 03:35:38 instance influxd-systemd-start.sh[2401]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 17 03:35:38 instance influxd-systemd-start.sh[2400]: ts=2024-12-17T03:35:38.206629Z lvl=info msg="Welcome to InfluxDB" log_id=0tWfocsW000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Dec 17 03:35:38 instance influxd-systemd-start.sh[2400]: ts=2024-12-17T03:35:38.208702Z lvl=info msg="Resources opened" log_id=0tWfocsW000 service=bolt path=/var/lib/influxdb/influxd.bolt
Dec 17 03:35:38 instance influxd-systemd-start.sh[2400]: ts=2024-12-17T03:35:38.208764Z lvl=info msg="Resources opened" log_id=0tWfocsW000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Dec 17 03:35:38 instance influxd-systemd-start.sh[2400]: ts=2024-12-17T03:35:38.209051Z lvl=info msg="Bringing up metadata migrations" log_id=0tWfocsW000 service="KV migrations" migration_count=20
Dec 17 03:35:38 instance influxd-systemd-start.sh[2415]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 17 03:35:38 instance influxd-systemd-start.sh[2400]: ts=2024-12-17T03:35:38.242751Z lvl=info msg="Bringing up metadata migrations" log_id=0tWfocsW000 service="SQL migrations" migration_count=8
Dec 17 03:35:38 instance influxd-systemd-start.sh[2400]: ts=2024-12-17T03:35:38.268329Z lvl=info msg="Using data dir" log_id=0tWfocsW000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Dec 17 03:35:38 instance influxd-systemd-start.sh[2400]: ts=2024-12-17T03:35:38.268471Z lvl=info msg="Compaction settings" log_id=0tWfocsW000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Dec 17 03:35:38 instance influxd-systemd-start.sh[2400]: ts=2024-12-17T03:35:38.268485Z lvl=info msg="Open store (start)" log_id=0tWfocsW000 service=storage-engine service=store op_name=tsdb_open op_event=start
Dec 17 03:35:38 instance influxd-systemd-start.sh[2400]: ts=2024-12-17T03:35:38.268554Z lvl=info msg="Open store (end)" log_id=0tWfocsW000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.070ms
Dec 17 03:35:38 instance influxd-systemd-start.sh[2400]: ts=2024-12-17T03:35:38.268584Z lvl=info msg="Starting retention policy enforcement service" log_id=0tWfocsW000 service=retention check_interval=30m
Dec 17 03:35:38 instance influxd-systemd-start.sh[2400]: ts=2024-12-17T03:35:38.268595Z lvl=info msg="Starting precreation service" log_id=0tWfocsW000 service=shard-precreation check_interval=10m advance_period=30m
Dec 17 03:35:38 instance influxd-systemd-start.sh[2400]: ts=2024-12-17T03:35:38.269270Z lvl=info msg="Starting query controller" log_id=0tWfocsW000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Dec 17 03:35:38 instance influxd-systemd-start.sh[2400]: ts=2024-12-17T03:35:38.271041Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0tWfocsW000 max_select_point=0 max_select_series=0 max_select_buckets=0
Dec 17 03:35:38 instance influxd-systemd-start.sh[2400]: ts=2024-12-17T03:35:38.274172Z lvl=info msg=Listening log_id=0tWfocsW000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Dec 17 03:35:38 instance influxd-systemd-start.sh[2425]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 17 03:35:38 instance influxd-systemd-start.sh[2399]: InfluxDB started
Dec 17 03:35:38 instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 17 03:36:01 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 03:36:02 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 03:36:18 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 03:36:19 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 03:36:19 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 03:36:19 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 03:36:31 instance systemd[1]: Stopping influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 17 03:36:31 instance systemd[1]: influxdb.service: Deactivated successfully.
Dec 17 03:36:31 instance systemd[1]: Stopped influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 17 03:36:31 instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 17 03:36:31 instance influxd-systemd-start.sh[6567]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 17 03:36:31 instance influxd-systemd-start.sh[6566]: ts=2024-12-17T03:36:31.283844Z lvl=info msg="Welcome to InfluxDB" log_id=0tWfrsCl000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Dec 17 03:36:31 instance influxd-systemd-start.sh[6566]: ts=2024-12-17T03:36:31.284596Z lvl=info msg="Resources opened" log_id=0tWfrsCl000 service=bolt path=/var/lib/influxdb/influxd.bolt
Dec 17 03:36:31 instance influxd-systemd-start.sh[6566]: ts=2024-12-17T03:36:31.284652Z lvl=info msg="Resources opened" log_id=0tWfrsCl000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Dec 17 03:36:31 instance influxd-systemd-start.sh[6566]: ts=2024-12-17T03:36:31.286523Z lvl=info msg="Checking InfluxDB metadata for prior version." log_id=0tWfrsCl000 bolt_path=/var/lib/influxdb/influxd.bolt
Dec 17 03:36:31 instance influxd-systemd-start.sh[6566]: ts=2024-12-17T03:36:31.286618Z lvl=info msg="Using data dir" log_id=0tWfrsCl000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Dec 17 03:36:31 instance influxd-systemd-start.sh[6566]: ts=2024-12-17T03:36:31.286651Z lvl=info msg="Compaction settings" log_id=0tWfrsCl000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Dec 17 03:36:31 instance influxd-systemd-start.sh[6566]: ts=2024-12-17T03:36:31.286659Z lvl=info msg="Open store (start)" log_id=0tWfrsCl000 service=storage-engine service=store op_name=tsdb_open op_event=start
Dec 17 03:36:31 instance influxd-systemd-start.sh[6566]: ts=2024-12-17T03:36:31.286713Z lvl=info msg="Open store (end)" log_id=0tWfrsCl000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.055ms
Dec 17 03:36:31 instance influxd-systemd-start.sh[6566]: ts=2024-12-17T03:36:31.286735Z lvl=info msg="Starting retention policy enforcement service" log_id=0tWfrsCl000 service=retention check_interval=30m
Dec 17 03:36:31 instance influxd-systemd-start.sh[6566]: ts=2024-12-17T03:36:31.286746Z lvl=info msg="Starting precreation service" log_id=0tWfrsCl000 service=shard-precreation check_interval=10m advance_period=30m
Dec 17 03:36:31 instance influxd-systemd-start.sh[6566]: ts=2024-12-17T03:36:31.287307Z lvl=info msg="Starting query controller" log_id=0tWfrsCl000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Dec 17 03:36:31 instance influxd-systemd-start.sh[6566]: ts=2024-12-17T03:36:31.288773Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0tWfrsCl000 max_select_point=0 max_select_series=0 max_select_buckets=0
Dec 17 03:36:31 instance influxd-systemd-start.sh[6566]: ts=2024-12-17T03:36:31.292106Z lvl=info msg=Listening log_id=0tWfrsCl000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Dec 17 03:36:31 instance influxd-systemd-start.sh[6581]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 17 03:36:31 instance influxd-systemd-start.sh[6592]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 17 03:36:31 instance influxd-systemd-start.sh[6565]: InfluxDB started
Dec 17 03:36:31 instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 17 03:36:32 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 03:36:42 instance influxd-systemd-start.sh[6566]: ts=2024-12-17T03:36:42.024601Z lvl=info msg="index opened with 8 partitions" log_id=0tWfrsCl000 service=storage-engine index=tsi
Dec 17 03:36:42 instance influxd-systemd-start.sh[6566]: ts=2024-12-17T03:36:42.025328Z lvl=info msg="loading changes (start)" log_id=0tWfrsCl000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/c012a760057480f0/autogen/1/fields.idxl op_event=start
Dec 17 03:36:42 instance influxd-systemd-start.sh[6566]: ts=2024-12-17T03:36:42.025382Z lvl=info msg="loading changes (end)" log_id=0tWfrsCl000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/c012a760057480f0/autogen/1/fields.idxl op_event=end op_elapsed=0.057ms
Dec 17 03:36:42 instance influxd-systemd-start.sh[6566]: ts=2024-12-17T03:36:42.026337Z lvl=info msg="Reindexing TSM data" log_id=0tWfrsCl000 service=storage-engine engine=tsm1 db_shard_id=1
Dec 17 03:36:42 instance influxd-systemd-start.sh[6566]: ts=2024-12-17T03:36:42.026348Z lvl=info msg="Reindexing WAL data" log_id=0tWfrsCl000 service=storage-engine engine=tsm1 db_shard_id=1
Dec 17 03:36:42 instance influxd-systemd-start.sh[6566]: ts=2024-12-17T03:36:42.033264Z lvl=info msg="saving field index changes (start)" log_id=0tWfrsCl000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Dec 17 03:36:42 instance influxd-systemd-start.sh[6566]: ts=2024-12-17T03:36:42.034244Z lvl=info msg="saving field index changes (end)" log_id=0tWfrsCl000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.992ms
Dec 17 03:36:52 instance influxd-systemd-start.sh[6566]: ts=2024-12-17T03:36:52.012179Z lvl=info msg="saving field index changes (start)" log_id=0tWfrsCl000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Dec 17 03:36:52 instance influxd-systemd-start.sh[6566]: ts=2024-12-17T03:36:52.012701Z lvl=info msg="saving field index changes (end)" log_id=0tWfrsCl000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.528ms
Dec 17 03:37:02 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 03:37:02 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring:
```
</details>

<details>
<summary><b>TELEGRAF Logs</b></summary>

```
Dec 17 03:36:01 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 03:36:02 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 03:36:18 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 03:36:18 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 03:36:19 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 03:36:19 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 03:36:31 instance systemd[1]: Starting telegraf.service - Telegraf...
Dec 17 03:36:32 instance telegraf[6661]: 2024-12-17T03:36:32Z I! Loading config: /etc/telegraf/telegraf.conf
Dec 17 03:36:32 instance telegraf[6661]: 2024-12-17T03:36:32Z I! Loading config: /etc/telegraf/telegraf.d/inputs.conf
Dec 17 03:36:32 instance telegraf[6661]: 2024-12-17T03:36:32Z I! Loading config: /etc/telegraf/telegraf.d/output-localhost.conf
Dec 17 03:36:32 instance telegraf[6661]: 2024-12-17T03:36:32Z I! Starting Telegraf 1.33.0 brought to you by InfluxData the makers of InfluxDB
Dec 17 03:36:32 instance telegraf[6661]: 2024-12-17T03:36:32Z I! Available plugins: 236 inputs, 9 aggregators, 33 processors, 26 parsers, 63 outputs, 6 secret-stores
Dec 17 03:36:32 instance telegraf[6661]: 2024-12-17T03:36:32Z I! Loaded inputs: cpu (2x) disk (2x) diskio (2x) interrupts kernel (2x) linux_sysctl_fs mem (2x) net netstat nstat processes (2x) swap (2x) system (2x)
Dec 17 03:36:32 instance telegraf[6661]: 2024-12-17T03:36:32Z I! Loaded aggregators:
Dec 17 03:36:32 instance telegraf[6661]: 2024-12-17T03:36:32Z I! Loaded processors:
Dec 17 03:36:32 instance telegraf[6661]: 2024-12-17T03:36:32Z I! Loaded secretstores:
Dec 17 03:36:32 instance telegraf[6661]: 2024-12-17T03:36:32Z I! Loaded outputs: influxdb_v2
Dec 17 03:36:32 instance telegraf[6661]: 2024-12-17T03:36:32Z I! Tags enabled: host=instance
Dec 17 03:36:32 instance telegraf[6661]: 2024-12-17T03:36:32Z I! [agent] Config: Interval:10s, Quiet:false, Hostname:"instance", Flush Interval:10s
Dec 17 03:36:32 instance telegraf[6661]: 2024-12-17T03:36:32Z W! DeprecationWarning: Value "false" for option "ignore_protocol_stats" of plugin "inputs.net" deprecated since version 1.27.3 and will be removed in 1.36.0: use the 'inputs.nstat' plugin instead for protocol stats
Dec 17 03:36:32 instance systemd[1]: Started telegraf.service - Telegraf.
Dec 17 03:36:32 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 03:36:40 instance telegraf[6661]: 2024-12-17T03:36:40Z W! [inputs.diskio] Unable to gather disk name for "sda15": error reading /dev/.udev/db/block:sda15: stat /dev/.udev/db/block:sda15: no such file or directory
Dec 17 03:36:40 instance telegraf[6661]: 2024-12-17T03:36:40Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Dec 17 03:36:40 instance telegraf[6661]: 2024-12-17T03:36:40Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Dec 17 03:36:40 instance telegraf[6661]: 2024-12-17T03:36:40Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Dec 17 03:36:40 instance telegraf[6661]: 2024-12-17T03:36:40Z W! [inputs.diskio] Unable to gather disk name for "sda14": error reading /dev/.udev/db/block:sda14: stat /dev/.udev/db/block:sda14: no such file or directory
Dec 17 03:36:40 instance telegraf[6661]: 2024-12-17T03:36:40Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Dec 17 03:36:40 instance telegraf[6661]: 2024-12-17T03:36:40Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Dec 17 03:36:40 instance telegraf[6661]: 2024-12-17T03:36:40Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Dec 17 03:36:40 instance telegraf[6661]: 2024-12-17T03:36:40Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Dec 17 03:36:40 instance telegraf[6661]: 2024-12-17T03:36:40Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Dec 17 03:36:40 instance telegraf[6661]: 2024-12-17T03:36:40Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Dec 17 03:36:40 instance telegraf[6661]: 2024-12-17T03:36:40Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Dec 17 03:36:40 instance telegraf[6661]: 2024-12-17T03:36:40Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Dec 17 03:36:40 instance telegraf[6661]: 2024-12-17T03:36:40Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Dec 17 03:36:40 instance telegraf[6661]: 2024-12-17T03:36:40Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Dec 17 03:36:40 instance telegraf[6661]: 2024-12-17T03:36:40Z W! [inputs.diskio] Unable to gather disk name for "sda14": error reading /dev/.udev/db/block:sda14: stat /dev/.udev/db/block:sda14: no such file or directory
Dec 17 03:36:40 instance telegraf[6661]: 2024-12-17T03:36:40Z W! [inputs.diskio] Unable to gather disk name for "sda15": error reading /dev/.udev/db/block:sda15: stat /dev/.udev/db/block:sda15: no such file or directory
Dec 17 03:36:40 instance telegraf[6661]: 2024-12-17T03:36:40Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Dec 17 03:36:40 instance telegraf[6661]: 2024-12-17T03:36:40Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Dec 17 03:36:40 instance telegraf[6661]: 2024-12-17T03:36:40Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Dec 17 03:37:02 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 03:37:02 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
```
</details>

<details>
<summary><b>LOKI Logs</b></summary>

```
Dec 17 03:36:19 instance systemd[1]: Started loki.service - Loki service.
Dec 17 03:36:19 instance loki[5650]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 17 03:36:19 instance loki[5650]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 17 03:36:19 instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 17 03:36:19 instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 17 03:36:21 instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 1.
Dec 17 03:36:21 instance systemd[1]: Stopped loki.service - Loki service.
Dec 17 03:36:21 instance systemd[1]: Started loki.service - Loki service.
Dec 17 03:36:21 instance loki[5884]: level=error ts=2024-12-17T03:36:21.64958713Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Dec 17 03:36:32 instance systemd[1]: Stopping loki.service - Loki service...
Dec 17 03:36:32 instance loki[5884]: level=error ts=2024-12-17T03:36:32.705414911Z caller=compactor.go:534 msg="failed to run compaction" err="context canceled"
Dec 17 03:36:32 instance loki[5884]: level=error ts=2024-12-17T03:36:32.705548422Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9096
Dec 17 03:36:32 instance loki[5884]: level=error ts=2024-12-17T03:36:32.705626258Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9096
Dec 17 03:36:32 instance loki[5884]: level=error ts=2024-12-17T03:36:32.705642027Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9096
Dec 17 03:36:32 instance loki[5884]: level=error ts=2024-12-17T03:36:32.705653308Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9096
Dec 17 03:37:01 instance systemd[1]: loki.service: Deactivated successfully.
Dec 17 03:37:01 instance systemd[1]: Stopped loki.service - Loki service.
Dec 17 03:37:01 instance systemd[1]: Started loki.service - Loki service.
Dec 17 03:37:01 instance loki[6750]: level=error ts=2024-12-17T03:37:01.755570082Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
```
</details>

<details>
<summary><b>ALLOY Logs</b></summary>

```
Dec 17 03:37:02 instance systemd[1]: Started alloy.service - Vendor-agnostic OpenTelemetry Collector distribution with programmable pipelines.
Dec 17 03:37:02 instance alloy[6848]: ts=2024-12-17T03:37:02.62077629Z level=info "boringcrypto enabled"=false
Dec 17 03:37:02 instance alloy[6848]: ts=2024-12-17T03:37:02.617182468Z level=info source=/go/pkg/mod/github.com/!kim!machine!gun/automemlimit@v0.6.0/memlimit/memlimit.go:170 msg="memory is not limited, skipping: %v" package=github.com/KimMachineGun/automemlimit/memlimit !BADKEY="memory is not limited"
Dec 17 03:37:02 instance alloy[6848]: ts=2024-12-17T03:37:02.620841382Z level=info msg="no peer discovery configured: both join and discover peers are empty" service=cluster
Dec 17 03:37:02 instance alloy[6848]: ts=2024-12-17T03:37:02.620851601Z level=info msg="starting complete graph evaluation" controller_path=/ controller_id="" trace_id=8fb30534e82203e09d5df902f0e254c4
Dec 17 03:37:02 instance alloy[6848]: ts=2024-12-17T03:37:02.620869404Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=8fb30534e82203e09d5df902f0e254c4 node_id=remotecfg duration=38.121µs
Dec 17 03:37:02 instance alloy[6848]: ts=2024-12-17T03:37:02.620879092Z level=info msg="applying non-TLS config to HTTP server" service=http
Dec 17 03:37:02 instance alloy[6848]: ts=2024-12-17T03:37:02.620885384Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=8fb30534e82203e09d5df902f0e254c4 node_id=http duration=4.649µs
Dec 17 03:37:02 instance alloy[6848]: ts=2024-12-17T03:37:02.620894231Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=8fb30534e82203e09d5df902f0e254c4 node_id=cluster duration=391ns
Dec 17 03:37:02 instance alloy[6848]: ts=2024-12-17T03:37:02.620902336Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=8fb30534e82203e09d5df902f0e254c4 node_id=otel duration=701ns
Dec 17 03:37:02 instance alloy[6848]: ts=2024-12-17T03:37:02.620910061Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=8fb30534e82203e09d5df902f0e254c4 node_id=livedebugging duration=4.368µs
Dec 17 03:37:02 instance alloy[6848]: ts=2024-12-17T03:37:02.620917805Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=8fb30534e82203e09d5df902f0e254c4 node_id=ui duration=501ns
Dec 17 03:37:02 instance alloy[6848]: ts=2024-12-17T03:37:02.620926512Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=8fb30534e82203e09d5df902f0e254c4 node_id=labelstore duration=1.823µs
Dec 17 03:37:02 instance alloy[6848]: ts=2024-12-17T03:37:02.620935498Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=8fb30534e82203e09d5df902f0e254c4 node_id=tracing duration=3.547µs
Dec 17 03:37:02 instance alloy[6848]: ts=2024-12-17T03:37:02.620944154Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=8fb30534e82203e09d5df902f0e254c4 node_id=loki.write.monitor0 duration=585.849µs
Dec 17 03:37:02 instance alloy[6848]: ts=2024-12-17T03:37:02.620952811Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=8fb30534e82203e09d5df902f0e254c4 node_id=loki.relabel.journal duration=206.878µs
Dec 17 03:37:02 instance alloy[6848]: ts=2024-12-17T03:37:02.620961197Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=8fb30534e82203e09d5df902f0e254c4 node_id=loki.source.journal.read duration=1.891078ms
Dec 17 03:37:02 instance alloy[6848]: ts=2024-12-17T03:37:02.620972177Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=8fb30534e82203e09d5df902f0e254c4 node_id=logging duration=219.692µs
Dec 17 03:37:02 instance alloy[6848]: ts=2024-12-17T03:37:02.62098442Z level=info msg="finished complete graph evaluation" controller_path=/ controller_id="" trace_id=8fb30534e82203e09d5df902f0e254c4 duration=3.05969ms
Dec 17 03:37:02 instance alloy[6848]: ts=2024-12-17T03:37:02.621141197Z level=info msg="scheduling loaded components and services"
Dec 17 03:37:02 instance alloy[6848]: ts=2024-12-17T03:37:02.621936015Z level=info msg="now listening for http traffic" service=http addr=0.0.0.0:12345
Dec 17 03:37:02 instance alloy[6848]: ts=2024-12-17T03:37:02.621428185Z level=info msg="starting cluster node" service=cluster peers_count=0 peers="" advertise_addr=127.0.0.1:12345
Dec 17 03:37:02 instance alloy[6848]: ts=2024-12-17T03:37:02.622269481Z level=info msg="peers changed" service=cluster peers_count=1 peers=instance
```
</details>


## Process Information

<details>
<summary><b>INFLUXD Processes</b></summary>

```
COMMAND  PID     USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
influxd 6566 influxdb  cwd       DIR               0,48      4096 5461115 /
influxd 6566 influxdb  rtd       DIR               0,48      4096 5461115 /
influxd 6566 influxdb  txt       REG               0,48 121321064 5462052 /usr/bin/influxd
influxd 6566 influxdb  mem       REG                8,1           5462150 /var/lib/influxdb/engine/data/c012a760057480f0/_series/07/0000 (path dev=0,48)
influxd 6566 influxdb  mem       REG                8,1           5462148 /var/lib/influxdb/engine/data/c012a760057480f0/_series/06/0000 (path dev=0,48)
influxd 6566 influxdb  mem       REG                8,1           5462146 /var/lib/influxdb/engine/data/c012a760057480f0/_series/05/0000 (path dev=0,48)
influxd 6566 influxdb  mem       REG                8,1           5462144 /var/lib/influxdb/engine/data/c012a760057480f0/_series/04/0000 (path dev=0,48)
influxd 6566 influxdb  mem       REG                8,1           5462142 /var/lib/influxdb/engine/data/c012a760057480f0/_series/03/0000 (path dev=0,48)
influxd 6566 influxdb  mem       REG                8,1           5462140 /var/lib/influxdb/engine/data/c012a760057480f0/_series/02/0000 (path dev=0,48)
influxd 6566 influxdb  mem       REG                8,1           5462136 /var/lib/influxdb/engine/data/c012a760057480f0/_series/01/0000 (path dev=0,48)
influxd 6566 influxdb  mem       REG                8,1           5462130 /var/lib/influxdb/engine/data/c012a760057480f0/_series/00/0000 (path dev=0,48)
influxd 6566 influxdb  mem       REG                8,1           5461189 /var/lib/influxdb/influxd.bolt (path dev=0,48)
influxd 6566 influxdb  mem       REG                8,1           5462052 /usr/bin/influxd (path dev=0,48)
influxd 6566 influxdb    0r      CHR                1,3       0t0      47 /dev/null
influxd 6566 influxdb    1u     unix 0xffff9bfbcec1e600       0t0   73263 type=STREAM (CONNECTED)
influxd 6566 influxdb    2u     unix 0xffff9bfbcec1e600       0t0   73263 type=STREAM (CONNECTED)
influxd 6566 influxdb    3uW     REG               0,48    131072 5461189 /var/lib/influxdb/influxd.bolt
influxd 6566 influxdb    4u  a_inode               0,15         0    3100 [eventpoll:5,8,9]
influxd 6566 influxdb    5r     FIFO               0,14       0t0   71680 pipe
influxd 6566 influxdb    6w     FIFO               0,14       0t0   71680 pipe
influxd 6566 influxdb    7u      REG               0,48    122880 5461197 /var/lib/influxdb/influxd.sqlite
influxd 6566 influxdb    8u     IPv6              73277       0t0     TCP *:8086 (LISTEN)
influxd 6566 influxdb    9u     IPv6              76080       0t0     TCP localhost:8086->localhost:35812 (ESTABLISHED)
influxd 6566 influxdb   10w      REG               0,48   4194304 5462130 /var/lib/influxdb/engine/data/c012a760057480f0/_series/00/0000
influxd 6566 influxdb   11w      REG               0,48   4194304 5462136 /var/lib/influxdb/engine/data/c012a760057480f0/_series/01/0000
influxd 6566 influxdb   12w      REG               0,48   4194304 5462140 /var/lib/influxdb/engine/data/c012a760057480f0/_series/02/0000
influxd 6566 influxdb   13w      REG               0,48   4194304 5462142 /var/lib/influxdb/engine/data/c012a760057480f0/_series/03/0000
influxd 6566 influxdb   14w      REG               0,48   4194304 5462144 /var/lib/influxdb/engine/data/c012a760057480f0/_series/04/0000
influxd 6566 influxdb   15w      REG               0,48   4194304 5462146 /var/lib/influxdb/engine/data/c012a760057480f0/_series/05/0000
influxd 6566 influxdb   16w      REG               0,48   4194304 5462148 /var/lib/influxdb/engine/data/c012a760057480f0/_series/06/0000
influxd 6566 influxdb   17w      REG               0,48   4194304 5462150 /var/lib/influxdb/engine/data/c012a760057480f0/_series/07/0000
influxd 6566 influxdb   18w      REG               0,48        63 5462157 /var/lib/influxdb/engine/data/c012a760057480f0/autogen/1/index/1/L0-00000001.tsl
influxd 6566 influxdb   19w      REG               0,48        81 5462155 /var/lib/influxdb/engine/data/c012a760057480f0/autogen/1/index/3/L0-00000001.tsl
influxd 6566 influxdb   20w      REG               0,48       108 5462160 /var/lib/influxdb/engine/data/c012a760057480f0/autogen/1/index/2/L0-00000001.tsl
influxd 6566 influxdb   21w      REG               0,48        99 5462159 /var/lib/influxdb/engine/data/c012a760057480f0/autogen/1/index/0/L0-00000001.tsl
influxd 6566 influxdb   22w      REG               0,48        72 5462171 /var/lib/influxdb/engine/data/c012a760057480f0/autogen/1/index/6/L0-00000001.tsl
influxd 6566 influxdb   23w      REG               0,48        63 5462168 /var/lib/influxdb/engine/data/c012a760057480f0/autogen/1/index/5/L0-00000001.tsl
influxd 6566 influxdb   24w      REG               0,48        90 5462170 /var/lib/influxdb/engine/data/c012a760057480f0/autogen/1/index/4/L0-00000001.tsl
influxd 6566 influxdb   25u      REG               0,48     73119 5462178 /var/lib/influxdb/engine/wal/c012a760057480f0/autogen/1/_00001.wal
influxd 6566 influxdb   26w      REG               0,48        54 5462174 /var/lib/influxdb/engine/data/c012a760057480f0/autogen/1/index/7/L0-00000001.tsl
```
</details>

<details>
<summary><b>TELEGRAF Processes</b></summary>

```
COMMAND   PID     USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
telegraf 6661 telegraf  cwd       DIR               0,48      4096 5461115 /
telegraf 6661 telegraf  rtd       DIR               0,48      4096 5461115 /
telegraf 6661 telegraf  txt       REG               0,48 268763288 5462000 /usr/bin/telegraf
telegraf 6661 telegraf  mem       REG                8,1           5462000 /usr/bin/telegraf (path dev=0,48)
telegraf 6661 telegraf    0r      CHR                1,3       0t0      47 /dev/null
telegraf 6661 telegraf    1u     unix 0xffff9bfc2df8d940       0t0   72308 type=STREAM (CONNECTED)
telegraf 6661 telegraf    2u     unix 0xffff9bfc2df8d940       0t0   72308 type=STREAM (CONNECTED)
telegraf 6661 telegraf    3u     unix 0xffff9bfc2a07ea40       0t0   74030 type=DGRAM (CONNECTED)
telegraf 6661 telegraf    4u  a_inode               0,15         0    3100 [eventpoll:3,5,17]
telegraf 6661 telegraf    5u  a_inode               0,15         0    3100 [eventfd:15]
telegraf 6661 telegraf    6u  a_inode               0,15         0    3100 [pidfd:1]
telegraf 6661 telegraf    7u  a_inode               0,15         0    3100 [pidfd:37]
telegraf 6661 telegraf    8u  a_inode               0,15         0    3100 [pidfd]
telegraf 6661 telegraf    9u  a_inode               0,15         0    3100 [pidfd:6566]
telegraf 6661 telegraf   10u  a_inode               0,15         0    3100 [pidfd]
telegraf 6661 telegraf   11u  a_inode               0,15         0    3100 [pidfd]
telegraf 6661 telegraf   12u  a_inode               0,15         0    3100 [pidfd]
telegraf 6661 telegraf   13u  a_inode               0,15         0    3100 [pidfd]
telegraf 6661 telegraf   14u  a_inode               0,15         0    3100 [pidfd]
telegraf 6661 telegraf   15u  a_inode               0,15         0    3100 [pidfd]
telegraf 6661 telegraf   16u  a_inode               0,15         0    3100 [pidfd:6661]
telegraf 6661 telegraf   17u     IPv4              72479       0t0     TCP localhost:35812->localhost:8086 (ESTABLISHED)
```
</details>

<details>
<summary><b>LOKI Processes</b></summary>

```
COMMAND  PID USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
loki    6750 loki  cwd       DIR               0,48      4096 5461115 /
loki    6750 loki  rtd       DIR               0,48      4096 5461115 /
loki    6750 loki  txt       REG               0,48 102408344 5462101 /usr/bin/loki
loki    6750 loki  mem       REG                8,1           5462101 /usr/bin/loki (path dev=0,48)
loki    6750 loki    0r      CHR                1,3       0t0      47 /dev/null
loki    6750 loki    1u     unix 0xffff9bfc2df8d500       0t0   72501 type=STREAM (CONNECTED)
loki    6750 loki    2u     unix 0xffff9bfc2df8d500       0t0   72501 type=STREAM (CONNECTED)
loki    6750 loki    3u     unix 0xffff9bfbcec1fb40       0t0   76090 @5ae05 type=DGRAM (UNCONNECTED)
loki    6750 loki    4u  a_inode               0,15         0    3100 [eventpoll:3,5,6,7,8,9,12,13,14,15,16,17,18,19,20,21,22,25,26,27,28]
loki    6750 loki    5u  a_inode               0,15         0    3100 [eventfd:14]
loki    6750 loki    6u     IPv4              75109       0t0     UDP localhost:58709->localhost:6831 
loki    6750 loki    7u     unix 0xffff9bfc2a07b740       0t0   74189 type=DGRAM (CONNECTED)
loki    6750 loki    8u     IPv6              76217       0t0     TCP *:3100 (LISTEN)
loki    6750 loki    9u     IPv4              76218       0t0     TCP localhost:9096 (LISTEN)
loki    6750 loki   10w      REG               0,48         0 5462111 /tmp/loki/tsdb-shipper-active/wal/filesystem_2024-05-30/1734406621/00000000
loki    6750 loki   11w      REG               0,48    171626 5462179 /tmp/loki/wal/00000001
loki    6750 loki   12u     IPv4              75281       0t0     TCP localhost:59560->localhost:9096 (ESTABLISHED)
loki    6750 loki   13u     IPv4              75282       0t0     TCP localhost:9096->localhost:59560 (ESTABLISHED)
loki    6750 loki   14u     IPv4              74337       0t0     TCP localhost:59566->localhost:9096 (ESTABLISHED)
loki    6750 loki   15u     IPv4              75284       0t0     TCP localhost:9096->localhost:59566 (ESTABLISHED)
loki    6750 loki   16u     IPv6              75385       0t0     TCP localhost:3100->localhost:40622 (ESTABLISHED)
loki    6750 loki   17u     IPv4              76961       0t0     TCP localhost:59568->localhost:9096 (ESTABLISHED)
loki    6750 loki   18u     IPv4              75387       0t0     TCP localhost:9096->localhost:59568 (ESTABLISHED)
loki    6750 loki   19u     IPv4              76756       0t0     TCP localhost:59578->localhost:9096 (ESTABLISHED)
loki    6750 loki   20u     IPv4              75536       0t0     TCP localhost:9096->localhost:59578 (ESTABLISHED)
loki    6750 loki   21u     IPv4              77489       0t0     TCP localhost:60682->localhost:9096 (ESTABLISHED)
loki    6750 loki   22u     IPv4              77490       0t0     TCP localhost:9096->localhost:60682 (ESTABLISHED)
loki    6750 loki   23u  a_inode               0,15         0    3100 [pidfd:6750]
loki    6750 loki   25u     IPv4              99554       0t0     TCP localhost:41698->localhost:9096 (ESTABLISHED)
loki    6750 loki   26u     IPv4              97236       0t0     TCP localhost:9096->localhost:41698 (ESTABLISHED)
loki    6750 loki   27u     IPv4              98258       0t0     TCP localhost:41712->localhost:9096 (ESTABLISHED)
loki    6750 loki   28u     IPv4              98817       0t0     TCP localhost:9096->localhost:41712 (ESTABLISHED)
```
</details>

<details>
<summary><b>ALLOY Processes</b></summary>

```
COMMAND  PID  USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
alloy   6848 alloy  cwd       DIR               0,48      4096 5461866 /var/lib/alloy
alloy   6848 alloy  rtd       DIR               0,48      4096 5461115 /
alloy   6848 alloy  txt       REG               0,48 303806752 5462125 /usr/bin/alloy
alloy   6848 alloy  mem       REG                8,1           5462125 /usr/bin/alloy (path dev=0,48)
alloy   6848 alloy  mem       REG                8,1           5461129 /var/log/journal/210fde3b3daa48d7a07704c9e990c5d5/system.journal (path dev=0,48)
alloy   6848 alloy  mem       REG                8,1           4487081 /usr/lib/x86_64-linux-gnu/libgpg-error.so.0.33.1 (path dev=0,48)
alloy   6848 alloy  mem       REG                8,1           4487087 /usr/lib/x86_64-linux-gnu/liblz4.so.1.9.4 (path dev=0,48)
alloy   6848 alloy  mem       REG                8,1           4487152 /usr/lib/x86_64-linux-gnu/libzstd.so.1.5.4 (path dev=0,48)
alloy   6848 alloy  mem       REG                8,1           4487089 /usr/lib/x86_64-linux-gnu/liblzma.so.5.4.1 (path dev=0,48)
alloy   6848 alloy  mem       REG                8,1           4487075 /usr/lib/x86_64-linux-gnu/libgcrypt.so.20.4.1 (path dev=0,48)
alloy   6848 alloy  mem       REG                8,1           4487056 /usr/lib/x86_64-linux-gnu/libcap.so.2.66 (path dev=0,48)
alloy   6848 alloy  mem       REG                8,1           4487132 /usr/lib/x86_64-linux-gnu/libsystemd.so.0.35.0 (path dev=0,48)
alloy   6848 alloy  mem       REG                8,1           4487051 /usr/lib/x86_64-linux-gnu/libc.so.6 (path dev=0,48)
alloy   6848 alloy  mem       REG                8,1           4487064 /usr/lib/x86_64-linux-gnu/libdl.so.2 (path dev=0,48)
alloy   6848 alloy  mem       REG                8,1           4487117 /usr/lib/x86_64-linux-gnu/libpthread.so.0 (path dev=0,48)
alloy   6848 alloy  mem       REG                8,1           4487033 /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2 (path dev=0,48)
alloy   6848 alloy    0r      CHR                1,3       0t0      47 /dev/null
alloy   6848 alloy    1u     unix 0xffff9bfbc3487700       0t0   75262 type=STREAM (CONNECTED)
alloy   6848 alloy    2u     unix 0xffff9bfbc3487700       0t0   75262 type=STREAM (CONNECTED)
alloy   6848 alloy    3u     IPv6              75279       0t0     TCP *:12345 (LISTEN)
alloy   6848 alloy    4u  a_inode               0,15         0    3100 [eventpoll:3,5,9]
alloy   6848 alloy    5r     FIFO               0,14       0t0   75267 pipe
alloy   6848 alloy    6w     FIFO               0,14       0t0   75267 pipe
alloy   6848 alloy    7r  a_inode               0,15         0    3100 inotify
alloy   6848 alloy    8r      REG               0,48   8388608 5461129 /var/log/journal/210fde3b3daa48d7a07704c9e990c5d5/system.journal
alloy   6848 alloy    9u     IPv4              74446       0t0     TCP localhost:40622->localhost:3100 (ESTABLISHED)
```
</details>

