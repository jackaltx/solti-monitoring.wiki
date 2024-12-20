# Test Results: 2024-12-20T06:54:39Z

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
Dec 20 06:51:35 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 06:51:38 debian-instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 20 06:51:38 debian-instance influxd-systemd-start.sh[2268]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 20 06:51:38 debian-instance influxd-systemd-start.sh[2267]: ts=2024-12-20T06:51:38.314173Z lvl=info msg="Welcome to InfluxDB" log_id=0t_iDinW000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Dec 20 06:51:38 debian-instance influxd-systemd-start.sh[2267]: ts=2024-12-20T06:51:38.316546Z lvl=info msg="Resources opened" log_id=0t_iDinW000 service=bolt path=/var/lib/influxdb/influxd.bolt
Dec 20 06:51:38 debian-instance influxd-systemd-start.sh[2267]: ts=2024-12-20T06:51:38.316615Z lvl=info msg="Resources opened" log_id=0t_iDinW000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Dec 20 06:51:38 debian-instance influxd-systemd-start.sh[2267]: ts=2024-12-20T06:51:38.316941Z lvl=info msg="Bringing up metadata migrations" log_id=0t_iDinW000 service="KV migrations" migration_count=20
Dec 20 06:51:38 debian-instance influxd-systemd-start.sh[2267]: ts=2024-12-20T06:51:38.348717Z lvl=info msg="Bringing up metadata migrations" log_id=0t_iDinW000 service="SQL migrations" migration_count=8
Dec 20 06:51:38 debian-instance influxd-systemd-start.sh[2283]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 20 06:51:38 debian-instance influxd-systemd-start.sh[2267]: ts=2024-12-20T06:51:38.382473Z lvl=info msg="Using data dir" log_id=0t_iDinW000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Dec 20 06:51:38 debian-instance influxd-systemd-start.sh[2267]: ts=2024-12-20T06:51:38.382613Z lvl=info msg="Compaction settings" log_id=0t_iDinW000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Dec 20 06:51:38 debian-instance influxd-systemd-start.sh[2267]: ts=2024-12-20T06:51:38.382633Z lvl=info msg="Open store (start)" log_id=0t_iDinW000 service=storage-engine service=store op_name=tsdb_open op_event=start
Dec 20 06:51:38 debian-instance influxd-systemd-start.sh[2267]: ts=2024-12-20T06:51:38.382696Z lvl=info msg="Open store (end)" log_id=0t_iDinW000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.064ms
Dec 20 06:51:38 debian-instance influxd-systemd-start.sh[2267]: ts=2024-12-20T06:51:38.382743Z lvl=info msg="Starting retention policy enforcement service" log_id=0t_iDinW000 service=retention check_interval=30m
Dec 20 06:51:38 debian-instance influxd-systemd-start.sh[2267]: ts=2024-12-20T06:51:38.382753Z lvl=info msg="Starting precreation service" log_id=0t_iDinW000 service=shard-precreation check_interval=10m advance_period=30m
Dec 20 06:51:38 debian-instance influxd-systemd-start.sh[2267]: ts=2024-12-20T06:51:38.383635Z lvl=info msg="Starting query controller" log_id=0t_iDinW000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Dec 20 06:51:38 debian-instance influxd-systemd-start.sh[2267]: ts=2024-12-20T06:51:38.387200Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0t_iDinW000 max_select_point=0 max_select_series=0 max_select_buckets=0
Dec 20 06:51:38 debian-instance influxd-systemd-start.sh[2267]: ts=2024-12-20T06:51:38.393386Z lvl=info msg=Listening log_id=0t_iDinW000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Dec 20 06:51:38 debian-instance influxd-systemd-start.sh[2293]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 20 06:51:38 debian-instance influxd-systemd-start.sh[2266]: InfluxDB started
Dec 20 06:51:38 debian-instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 20 06:52:02 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 06:52:02 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 06:52:27 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 06:52:27 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 06:52:27 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 06:52:27 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 06:53:21 debian-instance systemd[1]: Stopping influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 20 06:53:21 debian-instance systemd[1]: influxdb.service: Deactivated successfully.
Dec 20 06:53:21 debian-instance systemd[1]: Stopped influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 20 06:53:21 debian-instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 20 06:53:21 debian-instance influxd-systemd-start.sh[6150]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 20 06:53:21 debian-instance influxd-systemd-start.sh[6149]: ts=2024-12-20T06:53:21.930516Z lvl=info msg="Welcome to InfluxDB" log_id=0t_iK2YW000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Dec 20 06:53:21 debian-instance influxd-systemd-start.sh[6149]: ts=2024-12-20T06:53:21.931114Z lvl=info msg="Resources opened" log_id=0t_iK2YW000 service=bolt path=/var/lib/influxdb/influxd.bolt
Dec 20 06:53:21 debian-instance influxd-systemd-start.sh[6149]: ts=2024-12-20T06:53:21.931265Z lvl=info msg="Resources opened" log_id=0t_iK2YW000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Dec 20 06:53:21 debian-instance influxd-systemd-start.sh[6149]: ts=2024-12-20T06:53:21.934258Z lvl=info msg="Checking InfluxDB metadata for prior version." log_id=0t_iK2YW000 bolt_path=/var/lib/influxdb/influxd.bolt
Dec 20 06:53:21 debian-instance influxd-systemd-start.sh[6149]: ts=2024-12-20T06:53:21.934437Z lvl=info msg="Using data dir" log_id=0t_iK2YW000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Dec 20 06:53:21 debian-instance influxd-systemd-start.sh[6149]: ts=2024-12-20T06:53:21.934479Z lvl=info msg="Compaction settings" log_id=0t_iK2YW000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Dec 20 06:53:21 debian-instance influxd-systemd-start.sh[6149]: ts=2024-12-20T06:53:21.934491Z lvl=info msg="Open store (start)" log_id=0t_iK2YW000 service=storage-engine service=store op_name=tsdb_open op_event=start
Dec 20 06:53:21 debian-instance influxd-systemd-start.sh[6149]: ts=2024-12-20T06:53:21.934552Z lvl=info msg="Open store (end)" log_id=0t_iK2YW000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.063ms
Dec 20 06:53:21 debian-instance influxd-systemd-start.sh[6149]: ts=2024-12-20T06:53:21.934592Z lvl=info msg="Starting retention policy enforcement service" log_id=0t_iK2YW000 service=retention check_interval=30m
Dec 20 06:53:21 debian-instance influxd-systemd-start.sh[6149]: ts=2024-12-20T06:53:21.934610Z lvl=info msg="Starting precreation service" log_id=0t_iK2YW000 service=shard-precreation check_interval=10m advance_period=30m
Dec 20 06:53:21 debian-instance influxd-systemd-start.sh[6149]: ts=2024-12-20T06:53:21.935758Z lvl=info msg="Starting query controller" log_id=0t_iK2YW000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Dec 20 06:53:21 debian-instance influxd-systemd-start.sh[6149]: ts=2024-12-20T06:53:21.939124Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0t_iK2YW000 max_select_point=0 max_select_series=0 max_select_buckets=0
Dec 20 06:53:21 debian-instance influxd-systemd-start.sh[6149]: ts=2024-12-20T06:53:21.943529Z lvl=info msg=Listening log_id=0t_iK2YW000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Dec 20 06:53:21 debian-instance influxd-systemd-start.sh[6164]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 20 06:53:22 debian-instance influxd-systemd-start.sh[6175]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 20 06:53:22 debian-instance influxd-systemd-start.sh[6148]: InfluxDB started
Dec 20 06:53:22 debian-instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 20 06:53:23 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 06:53:32 debian-instance influxd-systemd-start.sh[6149]: ts=2024-12-20T06:53:32.734218Z lvl=info msg="index opened with 8 partitions" log_id=0t_iK2YW000 service=storage-engine index=tsi
Dec 20 06:53:32 debian-instance influxd-systemd-start.sh[6149]: ts=2024-12-20T06:53:32.734523Z lvl=info msg="loading changes (start)" log_id=0t_iK2YW000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/c14edf245f9f35a6/autogen/1/fields.idxl op_event=start
Dec 20 06:53:32 debian-instance influxd-systemd-start.sh[6149]: ts=2024-12-20T06:53:32.734557Z lvl=info msg="loading changes (end)" log_id=0t_iK2YW000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/c14edf245f9f35a6/autogen/1/fields.idxl op_event=end op_elapsed=0.036ms
Dec 20 06:53:32 debian-instance influxd-systemd-start.sh[6149]: ts=2024-12-20T06:53:32.735348Z lvl=info msg="Reindexing TSM data" log_id=0t_iK2YW000 service=storage-engine engine=tsm1 db_shard_id=1
Dec 20 06:53:32 debian-instance influxd-systemd-start.sh[6149]: ts=2024-12-20T06:53:32.735366Z lvl=info msg="Reindexing WAL data" log_id=0t_iK2YW000 service=storage-engine engine=tsm1 db_shard_id=1
Dec 20 06:53:32 debian-instance influxd-systemd-start.sh[6149]: ts=2024-12-20T06:53:32.745653Z lvl=info msg="saving field index changes (start)" log_id=0t_iK2YW000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Dec 20 06:53:32 debian-instance influxd-systemd-start.sh[6149]: ts=2024-12-20T06:53:32.746643Z lvl=info msg="saving field index changes (end)" log_id=0t_iK2YW000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.998ms
Dec 20 06:53:42 debian-instance influxd-systemd-start.sh[6149]: ts=2024-12-20T06:53:42.721240Z lvl=info msg="saving field index changes (start)" log_id=0t_iK2YW000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Dec 20 06:53:42 debian-instance influxd-systemd-start.sh[6149]: ts=2024-12-20T06:53:42.721827Z lvl=info msg="saving field index changes (end)" log_id=0t_iK2YW000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.590ms
Dec 20 06:53:44 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 06:53:44 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring:
```
</details>

<details>
<summary><b>TELEGRAF Logs</b></summary>

```
Dec 20 06:52:02 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 06:52:02 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 06:52:27 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 06:52:27 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 06:52:27 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 06:52:27 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 06:53:22 debian-instance systemd[1]: Starting telegraf.service - Telegraf...
Dec 20 06:53:22 debian-instance telegraf[6234]: 2024-12-20T06:53:22Z I! Loading config: /etc/telegraf/telegraf.conf
Dec 20 06:53:22 debian-instance telegraf[6234]: 2024-12-20T06:53:22Z I! Loading config: /etc/telegraf/telegraf.d/inputs.conf
Dec 20 06:53:22 debian-instance telegraf[6234]: 2024-12-20T06:53:22Z I! Loading config: /etc/telegraf/telegraf.d/output-localhost.conf
Dec 20 06:53:22 debian-instance telegraf[6234]: 2024-12-20T06:53:22Z I! Starting Telegraf 1.33.0 brought to you by InfluxData the makers of InfluxDB
Dec 20 06:53:22 debian-instance telegraf[6234]: 2024-12-20T06:53:22Z I! Available plugins: 236 inputs, 9 aggregators, 33 processors, 26 parsers, 63 outputs, 6 secret-stores
Dec 20 06:53:22 debian-instance telegraf[6234]: 2024-12-20T06:53:22Z I! Loaded inputs: cpu (2x) disk (2x) diskio (2x) interrupts kernel (2x) linux_sysctl_fs mem (2x) net netstat nstat processes (2x) swap (2x) system (2x)
Dec 20 06:53:22 debian-instance telegraf[6234]: 2024-12-20T06:53:22Z I! Loaded aggregators:
Dec 20 06:53:22 debian-instance telegraf[6234]: 2024-12-20T06:53:22Z I! Loaded processors:
Dec 20 06:53:22 debian-instance telegraf[6234]: 2024-12-20T06:53:22Z I! Loaded secretstores:
Dec 20 06:53:22 debian-instance telegraf[6234]: 2024-12-20T06:53:22Z I! Loaded outputs: influxdb_v2
Dec 20 06:53:22 debian-instance telegraf[6234]: 2024-12-20T06:53:22Z I! Tags enabled: host=debian-instance
Dec 20 06:53:22 debian-instance systemd[1]: Started telegraf.service - Telegraf.
Dec 20 06:53:22 debian-instance telegraf[6234]: 2024-12-20T06:53:22Z I! [agent] Config: Interval:10s, Quiet:false, Hostname:"debian-instance", Flush Interval:10s
Dec 20 06:53:22 debian-instance telegraf[6234]: 2024-12-20T06:53:22Z W! DeprecationWarning: Value "false" for option "ignore_protocol_stats" of plugin "inputs.net" deprecated since version 1.27.3 and will be removed in 1.36.0: use the 'inputs.nstat' plugin instead for protocol stats
Dec 20 06:53:23 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 06:53:30 debian-instance telegraf[6234]: 2024-12-20T06:53:30Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Dec 20 06:53:30 debian-instance telegraf[6234]: 2024-12-20T06:53:30Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Dec 20 06:53:30 debian-instance telegraf[6234]: 2024-12-20T06:53:30Z W! [inputs.diskio] Unable to gather disk name for "sdb15": error reading /dev/.udev/db/block:sdb15: stat /dev/.udev/db/block:sdb15: no such file or directory
Dec 20 06:53:30 debian-instance telegraf[6234]: 2024-12-20T06:53:30Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Dec 20 06:53:30 debian-instance telegraf[6234]: 2024-12-20T06:53:30Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Dec 20 06:53:30 debian-instance telegraf[6234]: 2024-12-20T06:53:30Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Dec 20 06:53:30 debian-instance telegraf[6234]: 2024-12-20T06:53:30Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Dec 20 06:53:30 debian-instance telegraf[6234]: 2024-12-20T06:53:30Z W! [inputs.diskio] Unable to gather disk name for "sdb14": error reading /dev/.udev/db/block:sdb14: stat /dev/.udev/db/block:sdb14: no such file or directory
Dec 20 06:53:30 debian-instance telegraf[6234]: 2024-12-20T06:53:30Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Dec 20 06:53:30 debian-instance telegraf[6234]: 2024-12-20T06:53:30Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Dec 20 06:53:30 debian-instance telegraf[6234]: 2024-12-20T06:53:30Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Dec 20 06:53:30 debian-instance telegraf[6234]: 2024-12-20T06:53:30Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Dec 20 06:53:30 debian-instance telegraf[6234]: 2024-12-20T06:53:30Z W! [inputs.diskio] Unable to gather disk name for "sdb14": error reading /dev/.udev/db/block:sdb14: stat /dev/.udev/db/block:sdb14: no such file or directory
Dec 20 06:53:30 debian-instance telegraf[6234]: 2024-12-20T06:53:30Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Dec 20 06:53:30 debian-instance telegraf[6234]: 2024-12-20T06:53:30Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Dec 20 06:53:30 debian-instance telegraf[6234]: 2024-12-20T06:53:30Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Dec 20 06:53:30 debian-instance telegraf[6234]: 2024-12-20T06:53:30Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Dec 20 06:53:30 debian-instance telegraf[6234]: 2024-12-20T06:53:30Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Dec 20 06:53:30 debian-instance telegraf[6234]: 2024-12-20T06:53:30Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Dec 20 06:53:30 debian-instance telegraf[6234]: 2024-12-20T06:53:30Z W! [inputs.diskio] Unable to gather disk name for "sdb15": error reading /dev/.udev/db/block:sdb15: stat /dev/.udev/db/block:sdb15: no such file or directory
Dec 20 06:53:44 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 06:53:44 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
```
</details>

<details>
<summary><b>LOKI Logs</b></summary>

```
Dec 20 06:52:27 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:52:27 debian-instance loki[5217]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:52:27 debian-instance loki[5217]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:52:27 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:52:27 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:52:30 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 1.
Dec 20 06:52:30 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:52:30 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:52:30 debian-instance loki[5241]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:52:30 debian-instance loki[5241]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:52:30 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:52:30 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:52:32 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 2.
Dec 20 06:52:32 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:52:32 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:52:32 debian-instance loki[5248]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:52:32 debian-instance loki[5248]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:52:32 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:52:32 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:52:34 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 3.
Dec 20 06:52:34 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:52:34 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:52:34 debian-instance loki[5255]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:52:34 debian-instance loki[5255]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:52:34 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:52:34 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:52:36 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 4.
Dec 20 06:52:36 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:52:36 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:52:36 debian-instance loki[5262]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:52:36 debian-instance loki[5262]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:52:36 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:52:36 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:52:39 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 5.
Dec 20 06:52:39 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:52:39 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:52:39 debian-instance loki[5270]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:52:39 debian-instance loki[5270]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:52:39 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:52:39 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:52:41 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 6.
Dec 20 06:52:41 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:52:41 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:52:41 debian-instance loki[5278]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:52:41 debian-instance loki[5278]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:52:41 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:52:41 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:52:43 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 7.
Dec 20 06:52:43 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:52:43 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:52:43 debian-instance loki[5285]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:52:43 debian-instance loki[5285]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:52:43 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:52:43 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:52:45 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 8.
Dec 20 06:52:45 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:52:45 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:52:45 debian-instance loki[5292]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:52:45 debian-instance loki[5292]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:52:45 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:52:45 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:52:48 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 9.
Dec 20 06:52:48 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:52:48 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:52:48 debian-instance loki[5299]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:52:48 debian-instance loki[5299]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:52:48 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:52:48 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:52:50 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 10.
Dec 20 06:52:50 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:52:50 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:52:50 debian-instance loki[5307]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:52:50 debian-instance loki[5307]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:52:50 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:52:50 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:52:52 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 11.
Dec 20 06:52:52 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:52:52 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:52:52 debian-instance loki[5314]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:52:52 debian-instance loki[5314]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:52:52 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:52:52 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:52:54 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 12.
Dec 20 06:52:54 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:52:54 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:52:54 debian-instance loki[5321]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:52:54 debian-instance loki[5321]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:52:54 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:52:54 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:52:57 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 13.
Dec 20 06:52:57 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:52:57 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:52:57 debian-instance loki[5328]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:52:57 debian-instance loki[5328]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:52:57 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:52:57 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:52:59 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 14.
Dec 20 06:52:59 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:52:59 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:52:59 debian-instance loki[5335]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:52:59 debian-instance loki[5335]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:52:59 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:52:59 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:53:01 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 15.
Dec 20 06:53:01 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:53:01 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:53:01 debian-instance loki[5342]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 06:53:01 debian-instance loki[5342]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 06:53:01 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 06:53:01 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 06:53:03 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 16.
Dec 20 06:53:03 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:53:03 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.862011318Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.1, branch=release-3.3.x, revision=60f2af32)"
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.862245595Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.864703616Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.86853814Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.868623374Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.683µs distinct_users_len=0 distinct_users=
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.868671854Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.869304784Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.86935636Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.869380656Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.873814034Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.874240619Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.878017238Z caller=module_service.go:82 msg=starting module=server
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.878117978Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.878139388Z caller=module_service.go:82 msg=starting module=memberlist-kv
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.87815221Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.878158374Z caller=module_service.go:82 msg=starting module=store
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.878166406Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.878172089Z caller=module_service.go:82 msg=starting module=ring
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.878236196Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.878277195Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=scheduler
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.878290019Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.878340814Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.878390697Z caller=module_service.go:82 msg=starting module=ingester-querier
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.878405875Z caller=module_service.go:82 msg=starting module=analytics
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.87845157Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.878502876Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.878554332Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.878571217Z caller=module_service.go:82 msg=starting module=ingester
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.878589187Z caller=module_service.go:82 msg=starting module=distributor
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.878594169Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Dec 20 06:53:03 debian-instance loki[5486]: level=error ts=2024-12-20T06:53:03.87862299Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.878628533Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.878659738Z caller=module_service.go:82 msg=starting module=ruler
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.878677381Z caller=ruler.go:533 msg="ruler up and running"
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.878673384Z caller=ring.go:316 component=distributor msg="ring doesn't exist in KV store yet"
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.878694146Z caller=module_service.go:82 msg=starting module=compactor
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.87875185Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=158.922µs errors=false
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.8787573Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=debian-instance ring=distributor
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.878764463Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.879023497Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=430.529µs errors=false
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.879036972Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.879044506Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=451.097µs
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.879049438Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.87909504Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.879138621Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.879151499Z caller=wal.go:156 msg=started component=wal
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.879183324Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.879281077Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=16.330692254s
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.879392688Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=compactor
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.879401785Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.879518613Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.879525245Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.879590958Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.879614652Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.981720933Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.981813295Z caller=module_service.go:82 msg=starting module=query-scheduler
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.981929682Z caller=module_service.go:82 msg=starting module=query-frontend
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.982021974Z caller=module_service.go:82 msg=starting module=querier
Dec 20 06:53:03 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:03.982072619Z caller=loki.go:542 msg="Loki started" startup_time=131.748077ms
Dec 20 06:53:07 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:06.982329228Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Dec 20 06:53:07 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:06.982349423Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Dec 20 06:53:08 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:08.879753461Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Dec 20 06:53:08 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:08.879792243Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Dec 20 06:53:14 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:13.98202253Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Dec 20 06:53:23 debian-instance systemd[1]: Stopping loki.service - Loki service...
Dec 20 06:53:23 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.484955104Z caller=signals.go:62 msg="=== received SIGINT/SIGTERM ===\n*** exiting"
Dec 20 06:53:23 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.485255073Z caller=manager.go:267 msg="stopping user managers"
Dec 20 06:53:23 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.485269009Z caller=manager.go:281 msg="all user managers stopped"
Dec 20 06:53:23 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.485276202Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Dec 20 06:53:23 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.485299395Z caller=module_service.go:120 msg="module stopped" module=ruler
Dec 20 06:53:23 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.485406425Z caller=basic_lifecycler.go:240 component=distributor msg="ring lifecycler is shutting down" ring=distributor
Dec 20 06:53:23 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.485493337Z caller=wal.go:144 msg=stopped component=wal
Dec 20 06:53:23 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.485508696Z caller=lifecycler.go:594 component=ingester msg="lifecycler loop() exited gracefully" ring=ingester
Dec 20 06:53:23 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.485528643Z caller=basic_lifecycler.go:405 component=distributor msg="unregistering instance from ring" ring=distributor
Dec 20 06:53:23 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.485522361Z caller=lifecycler.go:977 component=ingester msg="changing instance state from" old_state=ACTIVE new_state=LEAVING ring=ingester
Dec 20 06:53:23 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.485566834Z caller=basic_lifecycler.go:280 component=distributor msg="instance removed from the ring" ring=distributor
Dec 20 06:53:23 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.485570624Z caller=compactor.go:475 msg="compactor exiting"
Dec 20 06:53:23 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.485585362Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=compactor
Dec 20 06:53:23 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.485612569Z caller=lifecycler.go:1056 component=ingester msg="transfers are disabled"
Dec 20 06:53:23 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.485619743Z caller=lifecycler.go:1073 component=ingester msg="lifecycler entering final sleep before shutdown" final_sleep=0s
Dec 20 06:53:23 debian-instance loki[5486]: level=error ts=2024-12-20T06:53:23.485624234Z caller=compactor.go:534 msg="failed to run compaction" err="context canceled"
Dec 20 06:53:23 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.485632209Z caller=compactor.go:592 msg="compactor started"
Dec 20 06:53:23 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.485677721Z caller=lifecycler.go:646 component=ingester msg="instance removed from the KV store" ring=ingester
Dec 20 06:53:23 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.48570751Z caller=module_service.go:120 msg="module stopped" module=distributor
Dec 20 06:53:23 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.48573638Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=compactor
Dec 20 06:53:23 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.485764713Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=compactor
Dec 20 06:53:23 debian-instance loki[5486]: level=error ts=2024-12-20T06:53:23.485814355Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Dec 20 06:53:23 debian-instance loki[5486]: level=error ts=2024-12-20T06:53:23.485868717Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Dec 20 06:53:23 debian-instance loki[5486]: level=error ts=2024-12-20T06:53:23.485887812Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Dec 20 06:53:23 debian-instance loki[5486]: level=error ts=2024-12-20T06:53:23.485901257Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Dec 20 06:53:23 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.485924491Z caller=module_service.go:120 msg="module stopped" module=compactor
Dec 20 06:53:23 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.485927797Z caller=module_service.go:120 msg="module stopped" module=ingester
Dec 20 06:53:23 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.486404175Z caller=module_service.go:120 msg="module stopped" module=querier
Dec 20 06:53:23 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.486453898Z caller=module_service.go:120 msg="module stopped" module=ingester-querier
Dec 20 06:53:23 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.486721597Z caller=table_manager.go:77 index-store=tsdb-2024-05-30 msg="stopping table manager"
Dec 20 06:53:23 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.486744509Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Dec 20 06:53:23 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.486763545Z caller=module_service.go:120 msg="module stopped" module=store
Dec 20 06:53:24 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.985636049Z caller=module_service.go:120 msg="module stopped" module=query-frontend
Dec 20 06:53:24 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.985694077Z caller=module_service.go:120 msg="module stopped" module=query-frontend-tripperware
Dec 20 06:53:24 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.985696976Z caller=module_service.go:120 msg="module stopped" module=query-scheduler
Dec 20 06:53:24 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.985718586Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=scheduler
Dec 20 06:53:24 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.985825392Z caller=module_service.go:120 msg="module stopped" module=cache-generation-loader
Dec 20 06:53:24 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.985837167Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=scheduler
Dec 20 06:53:24 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.985899491Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=scheduler
Dec 20 06:53:24 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:23.985911162Z caller=module_service.go:120 msg="module stopped" module=query-scheduler-ring
Dec 20 06:53:43 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:43.884295489Z caller=module_service.go:120 msg="module stopped" module=analytics
Dec 20 06:53:43 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:43.895424753Z caller=module_service.go:120 msg="module stopped" module=ring
Dec 20 06:53:43 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:43.895476429Z caller=module_service.go:120 msg="module stopped" module=memberlist-kv
Dec 20 06:53:43 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:43.895823067Z caller=modules.go:1917 msg="server stopped"
Dec 20 06:53:43 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:43.895835581Z caller=module_service.go:120 msg="module stopped" module=server
Dec 20 06:53:43 debian-instance loki[5486]: level=info ts=2024-12-20T06:53:43.89585093Z caller=loki.go:542 msg="Loki stopped" running_time=40.045525286s
Dec 20 06:53:43 debian-instance systemd[1]: loki.service: Deactivated successfully.
Dec 20 06:53:43 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 06:53:43 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.972047772Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.1, branch=release-3.3.x, revision=60f2af32)"
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.972276238Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.973805607Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.979870825Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.332µs distinct_users_len=0 distinct_users=
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.979896724Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.979940125Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.980092829Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.980124408Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.980143504Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.982025412Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.982514053Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.985073552Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.985212874Z caller=module_service.go:82 msg=starting module=server
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.98537292Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.985418961Z caller=module_service.go:82 msg=starting module=memberlist-kv
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.985483422Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.985676889Z caller=module_service.go:82 msg=starting module=ring
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.985726622Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.985746372Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.985799511Z caller=module_service.go:82 msg=starting module=ingester-querier
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.985842147Z caller=module_service.go:82 msg=starting module=analytics
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.98584359Z caller=module_service.go:82 msg=starting module=store
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.985902052Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=scheduler
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.985909185Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.985971206Z caller=module_service.go:82 msg=starting module=distributor
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.985986997Z caller=module_service.go:82 msg=starting module=ruler
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.986004299Z caller=ruler.go:533 msg="ruler up and running"
Dec 20 06:53:44 debian-instance loki[6313]: level=error ts=2024-12-20T06:53:43.986012142Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.986040835Z caller=module_service.go:82 msg=starting module=compactor
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.986066505Z caller=module_service.go:82 msg=starting module=ingester
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.986089398Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.986114573Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.986124817Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.986130695Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.986138342Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.986172363Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=86.481µs errors=false
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.986182234Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.98618172Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.986181397Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=debian-instance ring=distributor
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.986245589Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=compactor
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.986248538Z caller=ring.go:316 component=distributor msg="ring doesn't exist in KV store yet"
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.986253905Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.986360383Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=274.452µs errors=false
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.986373487Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.986382344Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=296.142µs
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.986382875Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.986398608Z caller=wal.go:156 msg=started component=wal
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.986400307Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.986457835Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.986481619Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.986523377Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.986538535Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=23.716206296s
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:43.986582507Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:44.129159532Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:44.156388621Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:44.156459694Z caller=module_service.go:82 msg=starting module=query-scheduler
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:44.156532497Z caller=module_service.go:82 msg=starting module=querier
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:44.156560792Z caller=module_service.go:82 msg=starting module=query-frontend
Dec 20 06:53:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:44.156627787Z caller=loki.go:542 msg="Loki started" startup_time=195.007996ms
Dec 20 06:53:47 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:47.157249355Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Dec 20 06:53:47 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:47.158729604Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Dec 20 06:53:49 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:49.130229246Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Dec 20 06:53:49 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:49.130299225Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Dec 20 06:53:54 debian-instance loki[6313]: level=info ts=2024-12-20T06:53:54.156682874Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Dec 20 06:54:14 debian-instance loki[6313]: level=info ts=2024-12-20T06:54:13.987122679Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Dec 20 06:54:14 debian-instance loki[6313]: level=info ts=2024-12-20T06:54:13.987146904Z caller=recalculate_owned_streams.go:63 msg="detected ring changes, re-evaluating streams ownership"
Dec 20 06:54:14 debian-instance loki[6313]: level=info ts=2024-12-20T06:54:13.987158876Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Dec 20 06:54:43 debian-instance loki[6313]: level=info ts=2024-12-20T06:54:43.884895974Z caller=roundtrip.go:359 org_id=fake traceID=1a18cec619a51541 msg="executing query" type=range query="{job=\"loki.source.journal.read\"}" start=2024-12-20T06:49:43.88385532Z end=2024-12-20T06:54:43.88385532Z start_delta=5m0.001038841s end_delta=1.038971ms length=5m0s step=1000 query_hash=1494052604
Dec 20 06:54:43 debian-instance loki[6313]: level=info ts=2024-12-20T06:54:43.885776199Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=false table=index_20077 wait_for_lock=1.113µs
Dec 20 06:54:43 debian-instance loki[6313]: level=info ts=2024-12-20T06:54:43.885802138Z caller=table_manager.go:204 index-store=tsdb-2024-05-30 msg="downloading all files for table" table=index_20077
Dec 20 06:54:43 debian-instance loki[6313]: ts=2024-12-20T06:54:43.886082332Z caller=spanlogger.go:111 table-name=index_20077 user=fake caller=log.go:168 level=info msg="init index set" duration=154.668µs success=true
Dec 20 06:54:43 debian-instance loki[6313]: ts=2024-12-20T06:54:43.886088862Z caller=spanlogger.go:111 table-name=index_20077 user-id=fake user=fake caller=log.go:168 level=info msg="init index set" duration=97.992µs success=true
Dec 20 06:54:43 debian-instance loki[6313]: ts=2024-12-20T06:54:43.886104994Z caller=spanlogger.go:111 table-name=index_20077 user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=154.668µs
Dec 20 06:54:43 debian-instance loki[6313]: ts=2024-12-20T06:54:43.886114382Z caller=spanlogger.go:111 table-name=index_20077 user-id=fake user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=97.992µs
Dec 20 06:54:43 debian-instance loki[6313]: level=info ts=2024-12-20T06:54:43.886354807Z caller=metrics.go:409 org_id=fake traceID=1a18cec619a51541 latency=fast query_type=stats start=2024-12-20T06:49:13Z end=2024-12-20T06:54:43Z start_delta=5m30.886352012s end_delta=886.352203ms length=5m30s duration=681.41µs status=200 query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 total_entries=1
Dec 20 06:54:43 debian-instance loki[6313]: level=info ts=2024-12-20T06:54:43.88782551Z caller=engine.go:263 component=querier org_id=fake traceID=1a18cec619a51541 msg="executing query" query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 type=range length=5m0s step=1s
Dec 20 06:54:43 debian-instance loki[6313]: level=info ts=2024-12-20T06:54:43.890271391Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20077 wait_for_lock=781ns
Dec 20 06:54:43 debian-instance loki[6313]: level=info ts=2024-12-20T06:54:43.89060101Z caller=metrics.go:237 component=querier org_id=fake traceID=1a18cec619a51541 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.006731233s end_delta=6.731393ms step=1s duration=2.729583ms status=200 limit=2 returned_lines=2 throughput=47MB total_bytes=129kB total_bytes_structured_metadata=9.9kB lines_per_second=455014 total_lines=1242 post_filter_lines=1242 total_entries=2 store_chunks_download_time=0s queue_time=25.435µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=112.174µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=129kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1242 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Dec 20 06:54:43 debian-instance loki[6313]: level=info ts=2024-12-20T06:54:43.891847047Z caller=metrics.go:237 component=frontend org_id=fake traceID=1a18cec619a51541 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.007978091s end_delta=7.978242ms step=1s duration=6.806843ms status=200 limit=2 returned_lines=0 throughput=19MB total_bytes=129kB total_bytes_structured_metadata=9.9kB lines_per_second=182463 total_lines=1242 post_filter_lines=1242 total_entries=2 store_chunks_download_time=0s queue_time=25µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=112.174µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=129kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1242 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Dec 20 06:54:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:54:43.979985574Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Dec 20 06:54:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:54:43.987661597Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Dec 20 06:54:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:54:43.987683297Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Dec 20 06:54:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:54:44.783776585Z caller=roundtrip.go:359 org_id=fake traceID=1767497750944488 msg="executing query" type=range query="{job=~\"loki.*|systemd-journal|alloy.*\"}" start=2024-12-20T06:49:44Z end=2024-12-20T06:54:44.782821054Z start_delta=5m0.783774792s end_delta=953.848µs length=5m0.782821054s step=1000 query_hash=678938088
Dec 20 06:54:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:54:44.784459999Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20077 wait_for_lock=1.523µs
Dec 20 06:54:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:54:44.784803426Z caller=metrics.go:409 org_id=fake traceID=1767497750944488 latency=fast query_type=stats start=2024-12-20T06:49:14Z end=2024-12-20T06:54:44Z start_delta=5m30.78480026s end_delta=784.800471ms length=5m30s duration=525.359µs status=200 query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 total_entries=1
Dec 20 06:54:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:54:44.785594332Z caller=engine.go:263 component=querier org_id=fake traceID=1767497750944488 msg="executing query" query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 type=range length=5m0.782821054s step=1s
Dec 20 06:54:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:54:44.787180799Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20077 wait_for_lock=1.082µs
Dec 20 06:54:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:54:44.787490025Z caller=metrics.go:237 component=querier org_id=fake traceID=1767497750944488 latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m0.782821054s start_delta=5m0.787481809s end_delta=4.660885ms step=1s duration=1.852812ms status=200 limit=10 returned_lines=10 throughput=70MB total_bytes=129kB total_bytes_structured_metadata=9.9kB lines_per_second=670332 total_lines=1242 post_filter_lines=1242 total_entries=10 store_chunks_download_time=0s queue_time=38.186µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=111.28µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=129kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1242 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Dec 20 06:54:44 debian-instance loki[6313]: level=info ts=2024-12-20T06:54:44.788076137Z caller=metrics.go:237 component=frontend org_id=fake traceID=1767497750944488 latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m0.782821054s start_delta=5m0.788059616s end_delta=5.238712ms step=1s duration=4.101853ms status=200 limit=10 returned_lines=0 throughput=31MB total_bytes=129kB total_bytes_structured_metadata=9.9kB lines_per_second=302789 total_lines=1242 post_filter_lines=1242 total_entries=10 store_chunks_download_time=0s queue_time=38µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=111.28µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=129kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1242 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
```
</details>

<details>
<summary><b>ALLOY Logs</b></summary>

```
Dec 20 06:53:44 debian-instance systemd[1]: Started alloy.service - Vendor-agnostic OpenTelemetry Collector distribution with programmable pipelines.
Dec 20 06:53:44 debian-instance alloy[6403]: ts=2024-12-20T06:53:44.936564293Z level=info "boringcrypto enabled"=false
Dec 20 06:53:44 debian-instance alloy[6403]: ts=2024-12-20T06:53:44.935743585Z level=info source=/go/pkg/mod/github.com/!kim!machine!gun/automemlimit@v0.6.0/memlimit/memlimit.go:170 msg="memory is not limited, skipping: %v" package=github.com/KimMachineGun/automemlimit/memlimit !BADKEY="memory is not limited"
Dec 20 06:53:44 debian-instance alloy[6403]: ts=2024-12-20T06:53:44.936616871Z level=info msg="no peer discovery configured: both join and discover peers are empty" service=cluster
Dec 20 06:53:44 debian-instance alloy[6403]: ts=2024-12-20T06:53:44.936622121Z level=info msg="starting complete graph evaluation" controller_path=/ controller_id="" trace_id=6da7f877cd0827ffe6059485962bb45b
Dec 20 06:53:44 debian-instance alloy[6403]: ts=2024-12-20T06:53:44.936636508Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=6da7f877cd0827ffe6059485962bb45b node_id=logging duration=91.029µs
Dec 20 06:53:44 debian-instance alloy[6403]: ts=2024-12-20T06:53:44.936646737Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=6da7f877cd0827ffe6059485962bb45b node_id=otel duration=1.423µs
Dec 20 06:53:44 debian-instance alloy[6403]: ts=2024-12-20T06:53:44.936658559Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=6da7f877cd0827ffe6059485962bb45b node_id=labelstore duration=4.468µs
Dec 20 06:53:44 debian-instance alloy[6403]: ts=2024-12-20T06:53:44.936668437Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=6da7f877cd0827ffe6059485962bb45b node_id=tracing duration=2.845µs
Dec 20 06:53:44 debian-instance alloy[6403]: ts=2024-12-20T06:53:44.936864783Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=6da7f877cd0827ffe6059485962bb45b node_id=loki.relabel.journal duration=189.583µs
Dec 20 06:53:44 debian-instance alloy[6403]: ts=2024-12-20T06:53:44.936907162Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=6da7f877cd0827ffe6059485962bb45b node_id=remotecfg duration=26.87µs
Dec 20 06:53:44 debian-instance alloy[6403]: ts=2024-12-20T06:53:44.93692233Z level=info msg="applying non-TLS config to HTTP server" service=http
Dec 20 06:53:44 debian-instance alloy[6403]: ts=2024-12-20T06:53:44.936927751Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=6da7f877cd0827ffe6059485962bb45b node_id=http duration=9.768µs
Dec 20 06:53:44 debian-instance alloy[6403]: ts=2024-12-20T06:53:44.936936226Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=6da7f877cd0827ffe6059485962bb45b node_id=cluster duration=1.242µs
Dec 20 06:53:44 debian-instance alloy[6403]: ts=2024-12-20T06:53:44.936947417Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=6da7f877cd0827ffe6059485962bb45b node_id=livedebugging duration=3.958µs
Dec 20 06:53:44 debian-instance alloy[6403]: ts=2024-12-20T06:53:44.936955833Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=6da7f877cd0827ffe6059485962bb45b node_id=ui duration=1.153µs
Dec 20 06:53:44 debian-instance alloy[6403]: ts=2024-12-20T06:53:44.93729768Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=6da7f877cd0827ffe6059485962bb45b node_id=loki.write.localhost duration=334.754µs
Dec 20 06:53:44 debian-instance alloy[6403]: ts=2024-12-20T06:53:44.939021093Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=6da7f877cd0827ffe6059485962bb45b node_id=loki.source.journal.read duration=1.707975ms
Dec 20 06:53:44 debian-instance alloy[6403]: ts=2024-12-20T06:53:44.939040118Z level=info msg="finished complete graph evaluation" controller_path=/ controller_id="" trace_id=6da7f877cd0827ffe6059485962bb45b duration=2.557347ms
Dec 20 06:53:44 debian-instance alloy[6403]: ts=2024-12-20T06:53:44.939185625Z level=info msg="scheduling loaded components and services"
Dec 20 06:53:44 debian-instance alloy[6403]: ts=2024-12-20T06:53:44.939285889Z level=info msg="starting cluster node" service=cluster peers_count=0 peers="" advertise_addr=127.0.0.1:12345
Dec 20 06:53:44 debian-instance alloy[6403]: ts=2024-12-20T06:53:44.939524384Z level=info msg="peers changed" service=cluster peers_count=1 peers=debian-instance
Dec 20 06:53:44 debian-instance alloy[6403]: ts=2024-12-20T06:53:44.940071316Z level=info msg="now listening for http traffic" service=http addr=0.0.0.0:12345
```
</details>


## Process Information

<details>
<summary><b>INFLUXD Processes</b></summary>

```
COMMAND  PID     USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
influxd 6149 influxdb  cwd       DIR               0,48      4096 4998787 /
influxd 6149 influxdb  rtd       DIR               0,48      4096 4998787 /
influxd 6149 influxdb  txt       REG               0,48 121321064 4999757 /usr/bin/influxd
influxd 6149 influxdb  mem       REG               8,17           4999933 /var/lib/influxdb/engine/data/c14edf245f9f35a6/_series/07/0000 (path dev=0,48)
influxd 6149 influxdb  mem       REG               8,17           4999929 /var/lib/influxdb/engine/data/c14edf245f9f35a6/_series/06/0000 (path dev=0,48)
influxd 6149 influxdb  mem       REG               8,17           4999925 /var/lib/influxdb/engine/data/c14edf245f9f35a6/_series/05/0000 (path dev=0,48)
influxd 6149 influxdb  mem       REG               8,17           4999921 /var/lib/influxdb/engine/data/c14edf245f9f35a6/_series/04/0000 (path dev=0,48)
influxd 6149 influxdb  mem       REG               8,17           4999917 /var/lib/influxdb/engine/data/c14edf245f9f35a6/_series/03/0000 (path dev=0,48)
influxd 6149 influxdb  mem       REG               8,17           4999913 /var/lib/influxdb/engine/data/c14edf245f9f35a6/_series/02/0000 (path dev=0,48)
influxd 6149 influxdb  mem       REG               8,17           4999910 /var/lib/influxdb/engine/data/c14edf245f9f35a6/_series/01/0000 (path dev=0,48)
influxd 6149 influxdb  mem       REG               8,17           4999906 /var/lib/influxdb/engine/data/c14edf245f9f35a6/_series/00/0000 (path dev=0,48)
influxd 6149 influxdb  mem       REG               8,17           4999766 /var/lib/influxdb/influxd.bolt (path dev=0,48)
influxd 6149 influxdb  mem       REG               8,17           4999757 /usr/bin/influxd (path dev=0,48)
influxd 6149 influxdb    0r      CHR                1,3       0t0      47 /dev/null
influxd 6149 influxdb    1u     unix 0xffff9ad8d957b740       0t0  109806 type=STREAM (CONNECTED)
influxd 6149 influxdb    2u     unix 0xffff9ad8d957b740       0t0  109806 type=STREAM (CONNECTED)
influxd 6149 influxdb    3uW     REG               0,48    131072 4999766 /var/lib/influxdb/influxd.bolt
influxd 6149 influxdb    4u  a_inode               0,15         0    2078 [eventpoll:5,8,9]
influxd 6149 influxdb    5r     FIFO               0,14       0t0  107067 pipe
influxd 6149 influxdb    6w     FIFO               0,14       0t0  107067 pipe
influxd 6149 influxdb    7u      REG               0,48    122880 4999782 /var/lib/influxdb/influxd.sqlite
influxd 6149 influxdb    8u     IPv6             109826       0t0     TCP *:8086 (LISTEN)
influxd 6149 influxdb    9u     IPv6             113867       0t0     TCP localhost:8086->localhost:43588 (ESTABLISHED)
influxd 6149 influxdb   10w      REG               0,48   4194304 4999906 /var/lib/influxdb/engine/data/c14edf245f9f35a6/_series/00/0000
influxd 6149 influxdb   11w      REG               0,48   4194304 4999910 /var/lib/influxdb/engine/data/c14edf245f9f35a6/_series/01/0000
influxd 6149 influxdb   12w      REG               0,48   4194304 4999913 /var/lib/influxdb/engine/data/c14edf245f9f35a6/_series/02/0000
influxd 6149 influxdb   13w      REG               0,48   4194304 4999917 /var/lib/influxdb/engine/data/c14edf245f9f35a6/_series/03/0000
influxd 6149 influxdb   14w      REG               0,48   4194304 4999921 /var/lib/influxdb/engine/data/c14edf245f9f35a6/_series/04/0000
influxd 6149 influxdb   15w      REG               0,48   4194304 4999925 /var/lib/influxdb/engine/data/c14edf245f9f35a6/_series/05/0000
influxd 6149 influxdb   16w      REG               0,48   4194304 4999929 /var/lib/influxdb/engine/data/c14edf245f9f35a6/_series/06/0000
influxd 6149 influxdb   17w      REG               0,48   4194304 4999933 /var/lib/influxdb/engine/data/c14edf245f9f35a6/_series/07/0000
influxd 6149 influxdb   18w      REG               0,48        27 4999940 /var/lib/influxdb/engine/data/c14edf245f9f35a6/autogen/1/index/3/L0-00000001.tsl
influxd 6149 influxdb   19w      REG               0,48       117 4999945 /var/lib/influxdb/engine/data/c14edf245f9f35a6/autogen/1/index/1/L0-00000001.tsl
influxd 6149 influxdb   20w      REG               0,48       117 4999943 /var/lib/influxdb/engine/data/c14edf245f9f35a6/autogen/1/index/0/L0-00000001.tsl
influxd 6149 influxdb   21w      REG               0,48        81 4999960 /var/lib/influxdb/engine/data/c14edf245f9f35a6/autogen/1/index/4/L0-00000001.tsl
influxd 6149 influxdb   22w      REG               0,48        72 4999959 /var/lib/influxdb/engine/data/c14edf245f9f35a6/autogen/1/index/6/L0-00000001.tsl
influxd 6149 influxdb   23u      REG               0,48     88084 4999990 /var/lib/influxdb/engine/wal/c14edf245f9f35a6/autogen/1/_00001.wal
influxd 6149 influxdb   24w      REG               0,48        36 4999947 /var/lib/influxdb/engine/data/c14edf245f9f35a6/autogen/1/index/2/L0-00000001.tsl
influxd 6149 influxdb   26w      REG               0,48       117 4999969 /var/lib/influxdb/engine/data/c14edf245f9f35a6/autogen/1/index/5/L0-00000001.tsl
influxd 6149 influxdb   27w      REG               0,48        72 4999972 /var/lib/influxdb/engine/data/c14edf245f9f35a6/autogen/1/index/7/L0-00000001.tsl
```
</details>

<details>
<summary><b>TELEGRAF Processes</b></summary>

```
COMMAND   PID     USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
telegraf 6234 telegraf  cwd       DIR               0,48      4096 4998787 /
telegraf 6234 telegraf  rtd       DIR               0,48      4096 4998787 /
telegraf 6234 telegraf  txt       REG               0,48 268763288 4999806 /usr/bin/telegraf
telegraf 6234 telegraf  mem       REG               8,17           4999806 /usr/bin/telegraf (path dev=0,48)
telegraf 6234 telegraf    0r      CHR                1,3       0t0      47 /dev/null
telegraf 6234 telegraf    1u     unix 0xffff9ad8638a6600       0t0  108360 type=STREAM (CONNECTED)
telegraf 6234 telegraf    2u     unix 0xffff9ad8638a6600       0t0  108360 type=STREAM (CONNECTED)
telegraf 6234 telegraf    3u     unix 0xffff9ad83dd50000       0t0  107335 type=DGRAM (CONNECTED)
telegraf 6234 telegraf    4u  a_inode               0,15         0    2078 [eventpoll:3,5,15]
telegraf 6234 telegraf    5u  a_inode               0,15         0    2078 [eventfd:15]
telegraf 6234 telegraf    6u  a_inode               0,15         0    2078 [pidfd:1]
telegraf 6234 telegraf    7u  a_inode               0,15         0    2078 [pidfd:28]
telegraf 6234 telegraf    8u  a_inode               0,15         0    2078 [pidfd]
telegraf 6234 telegraf    9u  a_inode               0,15         0    2078 [pidfd:6149]
telegraf 6234 telegraf   10u  a_inode               0,15         0    2078 [pidfd]
telegraf 6234 telegraf   11u  a_inode               0,15         0    2078 [pidfd]
telegraf 6234 telegraf   12u  a_inode               0,15         0    2078 [pidfd]
telegraf 6234 telegraf   13u  a_inode               0,15         0    2078 [pidfd]
telegraf 6234 telegraf   14u  a_inode               0,15         0    2078 [pidfd:6234]
telegraf 6234 telegraf   15u     IPv4             113093       0t0     TCP localhost:43588->localhost:8086 (ESTABLISHED)
```
</details>

<details>
<summary><b>LOKI Processes</b></summary>

```
COMMAND  PID USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
loki    6313 loki  cwd       DIR               0,48      4096 4998787 /
loki    6313 loki  rtd       DIR               0,48      4096 4998787 /
loki    6313 loki  txt       REG               0,48 102408344 4999858 /usr/bin/loki
loki    6313 loki  mem       REG               8,17           4999858 /usr/bin/loki (path dev=0,48)
loki    6313 loki    0r      CHR                1,3       0t0      47 /dev/null
loki    6313 loki    1u     unix 0xffff9ad891302200       0t0  113110 type=STREAM (CONNECTED)
loki    6313 loki    2u     unix 0xffff9ad891302200       0t0  113110 type=STREAM (CONNECTED)
loki    6313 loki    3u     unix 0xffff9ad83dd50440       0t0  111878 @8fd07 type=DGRAM (UNCONNECTED)
loki    6313 loki    4u  a_inode               0,15         0    2078 [eventpoll:3,5,6,7,8,9,10,13,14,15,16,17,18,19,20,21,22,25,26,27,28]
loki    6313 loki    5u  a_inode               0,15         0    2078 [eventfd:14]
loki    6313 loki    6u     IPv4             114015       0t0     UDP localhost:45517->localhost:6831 
loki    6313 loki    7u     unix 0xffff9ad891300000       0t0  113114 type=DGRAM (CONNECTED)
loki    6313 loki    8u     IPv6             114022       0t0     TCP *:3100 (LISTEN)
loki    6313 loki    9u     IPv6             114023       0t0     TCP *:9095 (LISTEN)
loki    6313 loki   10u     IPv4             111916       0t0     TCP localhost:33822->localhost:9095 (ESTABLISHED)
loki    6313 loki   11w      REG               8,17         0    7097 /tmp/loki/tsdb-shipper-active/wal/filesystem_2024-05-30/1734677623/00000000
loki    6313 loki   12w      REG               8,17    169908    7100 /tmp/loki/wal/00000001
loki    6313 loki   13u     IPv6             111211       0t0     TCP localhost:9095->localhost:33822 (ESTABLISHED)
loki    6313 loki   14u     IPv4             111539       0t0     TCP localhost:33838->localhost:9095 (ESTABLISHED)
loki    6313 loki   15u     IPv6             113395       0t0     TCP localhost:9095->localhost:33838 (ESTABLISHED)
loki    6313 loki   16u     IPv6             114854       0t0     TCP localhost:3100->localhost:58596 (ESTABLISHED)
loki    6313 loki   17u     IPv4             115785       0t0     TCP localhost:59332->localhost:9095 (ESTABLISHED)
loki    6313 loki   18u     IPv6             114545       0t0     TCP localhost:9095->localhost:59332 (ESTABLISHED)
loki    6313 loki   19u     IPv4             116886       0t0     TCP localhost:59334->localhost:9095 (ESTABLISHED)
loki    6313 loki   20u     IPv6             116887       0t0     TCP localhost:9095->localhost:59334 (ESTABLISHED)
loki    6313 loki   21u     IPv4             117699       0t0     TCP localhost:59350->localhost:9095 (ESTABLISHED)
loki    6313 loki   22u     IPv6             117700       0t0     TCP localhost:9095->localhost:59350 (ESTABLISHED)
loki    6313 loki   23u  a_inode               0,15         0    2078 [pidfd:6313]
loki    6313 loki   25u     IPv4             154384       0t0     TCP debian-instance:52116->debian-instance:9095 (ESTABLISHED)
loki    6313 loki   26u     IPv6             154955       0t0     TCP debian-instance:9095->debian-instance:52116 (ESTABLISHED)
loki    6313 loki   27u     IPv4             153490       0t0     TCP localhost:45572->localhost:9095 (ESTABLISHED)
loki    6313 loki   28u     IPv6             154385       0t0     TCP localhost:9095->localhost:45572 (ESTABLISHED)
```
</details>

<details>
<summary><b>ALLOY Processes</b></summary>

```
COMMAND  PID  USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
alloy   6403 alloy  cwd       DIR               0,48      4096 4999751 /var/lib/alloy
alloy   6403 alloy  rtd       DIR               0,48      4096 4998787 /
alloy   6403 alloy  txt       REG               0,48 303806752 4999874 /usr/bin/alloy
alloy   6403 alloy  mem       REG               8,17           4999874 /usr/bin/alloy (path dev=0,48)
alloy   6403 alloy  mem       REG               8,17           4998858 /var/log/journal/210fde3b3daa48d7a07704c9e990c5d5/system.journal (path dev=0,48)
alloy   6403 alloy  mem       REG               8,17           4487081 /usr/lib/x86_64-linux-gnu/libgpg-error.so.0.33.1 (path dev=0,48)
alloy   6403 alloy  mem       REG               8,17           4487087 /usr/lib/x86_64-linux-gnu/liblz4.so.1.9.4 (path dev=0,48)
alloy   6403 alloy  mem       REG               8,17           4487152 /usr/lib/x86_64-linux-gnu/libzstd.so.1.5.4 (path dev=0,48)
alloy   6403 alloy  mem       REG               8,17           4487089 /usr/lib/x86_64-linux-gnu/liblzma.so.5.4.1 (path dev=0,48)
alloy   6403 alloy  mem       REG               8,17           4487075 /usr/lib/x86_64-linux-gnu/libgcrypt.so.20.4.1 (path dev=0,48)
alloy   6403 alloy  mem       REG               8,17           4487056 /usr/lib/x86_64-linux-gnu/libcap.so.2.66 (path dev=0,48)
alloy   6403 alloy  mem       REG               8,17           4487132 /usr/lib/x86_64-linux-gnu/libsystemd.so.0.35.0 (path dev=0,48)
alloy   6403 alloy  mem       REG               8,17           4487051 /usr/lib/x86_64-linux-gnu/libc.so.6 (path dev=0,48)
alloy   6403 alloy  mem       REG               8,17           4487064 /usr/lib/x86_64-linux-gnu/libdl.so.2 (path dev=0,48)
alloy   6403 alloy  mem       REG               8,17           4487117 /usr/lib/x86_64-linux-gnu/libpthread.so.0 (path dev=0,48)
alloy   6403 alloy  mem       REG               8,17           4487033 /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2 (path dev=0,48)
alloy   6403 alloy    0r      CHR                1,3       0t0      47 /dev/null
alloy   6403 alloy    1u     unix 0xffff9ad891302640       0t0  113372 type=STREAM (CONNECTED)
alloy   6403 alloy    2u     unix 0xffff9ad891302640       0t0  113372 type=STREAM (CONNECTED)
alloy   6403 alloy    3u     IPv6             111530       0t0     TCP *:12345 (LISTEN)
alloy   6403 alloy    4u  a_inode               0,15         0    2078 [eventpoll:3,5,9]
alloy   6403 alloy    5r     FIFO               0,14       0t0  113376 pipe
alloy   6403 alloy    6w     FIFO               0,14       0t0  113376 pipe
alloy   6403 alloy    7r  a_inode               0,15         0    2078 inotify
alloy   6403 alloy    8r      REG               0,48   8388608 4998858 /var/log/journal/210fde3b3daa48d7a07704c9e990c5d5/system.journal
alloy   6403 alloy    9u     IPv4             115784       0t0     TCP localhost:58596->localhost:3100 (ESTABLISHED)
```
</details>

