# Test Results: 2024-12-20T20:05:25Z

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
Dec 20 20:02:18 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 20:02:20 debian-instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 20 20:02:20 debian-instance influxd-systemd-start.sh[2273]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 20 20:02:20 debian-instance influxd-systemd-start.sh[2272]: ts=2024-12-20T20:02:20.629615Z lvl=info msg="Welcome to InfluxDB" log_id=0taQTNLG000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Dec 20 20:02:20 debian-instance influxd-systemd-start.sh[2272]: ts=2024-12-20T20:02:20.631628Z lvl=info msg="Resources opened" log_id=0taQTNLG000 service=bolt path=/var/lib/influxdb/influxd.bolt
Dec 20 20:02:20 debian-instance influxd-systemd-start.sh[2272]: ts=2024-12-20T20:02:20.631697Z lvl=info msg="Resources opened" log_id=0taQTNLG000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Dec 20 20:02:20 debian-instance influxd-systemd-start.sh[2272]: ts=2024-12-20T20:02:20.632050Z lvl=info msg="Bringing up metadata migrations" log_id=0taQTNLG000 service="KV migrations" migration_count=20
Dec 20 20:02:20 debian-instance influxd-systemd-start.sh[2272]: ts=2024-12-20T20:02:20.662237Z lvl=info msg="Bringing up metadata migrations" log_id=0taQTNLG000 service="SQL migrations" migration_count=8
Dec 20 20:02:20 debian-instance influxd-systemd-start.sh[2287]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 20 20:02:20 debian-instance influxd-systemd-start.sh[2272]: ts=2024-12-20T20:02:20.695086Z lvl=info msg="Using data dir" log_id=0taQTNLG000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Dec 20 20:02:20 debian-instance influxd-systemd-start.sh[2272]: ts=2024-12-20T20:02:20.695248Z lvl=info msg="Compaction settings" log_id=0taQTNLG000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Dec 20 20:02:20 debian-instance influxd-systemd-start.sh[2272]: ts=2024-12-20T20:02:20.695262Z lvl=info msg="Open store (start)" log_id=0taQTNLG000 service=storage-engine service=store op_name=tsdb_open op_event=start
Dec 20 20:02:20 debian-instance influxd-systemd-start.sh[2272]: ts=2024-12-20T20:02:20.695304Z lvl=info msg="Open store (end)" log_id=0taQTNLG000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.043ms
Dec 20 20:02:20 debian-instance influxd-systemd-start.sh[2272]: ts=2024-12-20T20:02:20.695338Z lvl=info msg="Starting retention policy enforcement service" log_id=0taQTNLG000 service=retention check_interval=30m
Dec 20 20:02:20 debian-instance influxd-systemd-start.sh[2272]: ts=2024-12-20T20:02:20.695352Z lvl=info msg="Starting precreation service" log_id=0taQTNLG000 service=shard-precreation check_interval=10m advance_period=30m
Dec 20 20:02:20 debian-instance influxd-systemd-start.sh[2272]: ts=2024-12-20T20:02:20.695929Z lvl=info msg="Starting query controller" log_id=0taQTNLG000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Dec 20 20:02:20 debian-instance influxd-systemd-start.sh[2272]: ts=2024-12-20T20:02:20.698009Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0taQTNLG000 max_select_point=0 max_select_series=0 max_select_buckets=0
Dec 20 20:02:20 debian-instance influxd-systemd-start.sh[2272]: ts=2024-12-20T20:02:20.702747Z lvl=info msg=Listening log_id=0taQTNLG000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Dec 20 20:02:20 debian-instance influxd-systemd-start.sh[2297]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 20 20:02:20 debian-instance influxd-systemd-start.sh[2271]: InfluxDB started
Dec 20 20:02:20 debian-instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 20 20:02:45 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 20:02:45 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 20:03:13 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 20:03:13 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 20:03:13 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 20:03:13 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 20:04:06 debian-instance systemd[1]: Stopping influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 20 20:04:06 debian-instance systemd[1]: influxdb.service: Deactivated successfully.
Dec 20 20:04:06 debian-instance systemd[1]: Stopped influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 20 20:04:06 debian-instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 20 20:04:06 debian-instance influxd-systemd-start.sh[6146]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 20 20:04:06 debian-instance influxd-systemd-start.sh[6145]: ts=2024-12-20T20:04:06.696000Z lvl=info msg="Welcome to InfluxDB" log_id=0taQZqel000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Dec 20 20:04:06 debian-instance influxd-systemd-start.sh[6145]: ts=2024-12-20T20:04:06.696879Z lvl=info msg="Resources opened" log_id=0taQZqel000 service=bolt path=/var/lib/influxdb/influxd.bolt
Dec 20 20:04:06 debian-instance influxd-systemd-start.sh[6145]: ts=2024-12-20T20:04:06.696949Z lvl=info msg="Resources opened" log_id=0taQZqel000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Dec 20 20:04:06 debian-instance influxd-systemd-start.sh[6145]: ts=2024-12-20T20:04:06.699199Z lvl=info msg="Checking InfluxDB metadata for prior version." log_id=0taQZqel000 bolt_path=/var/lib/influxdb/influxd.bolt
Dec 20 20:04:06 debian-instance influxd-systemd-start.sh[6145]: ts=2024-12-20T20:04:06.699308Z lvl=info msg="Using data dir" log_id=0taQZqel000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Dec 20 20:04:06 debian-instance influxd-systemd-start.sh[6145]: ts=2024-12-20T20:04:06.699327Z lvl=info msg="Compaction settings" log_id=0taQZqel000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Dec 20 20:04:06 debian-instance influxd-systemd-start.sh[6145]: ts=2024-12-20T20:04:06.699336Z lvl=info msg="Open store (start)" log_id=0taQZqel000 service=storage-engine service=store op_name=tsdb_open op_event=start
Dec 20 20:04:06 debian-instance influxd-systemd-start.sh[6145]: ts=2024-12-20T20:04:06.699624Z lvl=info msg="Open store (end)" log_id=0taQZqel000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.288ms
Dec 20 20:04:06 debian-instance influxd-systemd-start.sh[6145]: ts=2024-12-20T20:04:06.699649Z lvl=info msg="Starting retention policy enforcement service" log_id=0taQZqel000 service=retention check_interval=30m
Dec 20 20:04:06 debian-instance influxd-systemd-start.sh[6145]: ts=2024-12-20T20:04:06.699658Z lvl=info msg="Starting precreation service" log_id=0taQZqel000 service=shard-precreation check_interval=10m advance_period=30m
Dec 20 20:04:06 debian-instance influxd-systemd-start.sh[6145]: ts=2024-12-20T20:04:06.700152Z lvl=info msg="Starting query controller" log_id=0taQZqel000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Dec 20 20:04:06 debian-instance influxd-systemd-start.sh[6145]: ts=2024-12-20T20:04:06.701097Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0taQZqel000 max_select_point=0 max_select_series=0 max_select_buckets=0
Dec 20 20:04:06 debian-instance influxd-systemd-start.sh[6145]: ts=2024-12-20T20:04:06.704075Z lvl=info msg=Listening log_id=0taQZqel000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Dec 20 20:04:06 debian-instance influxd-systemd-start.sh[6160]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 20 20:04:06 debian-instance influxd-systemd-start.sh[6171]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 20 20:04:06 debian-instance influxd-systemd-start.sh[6144]: InfluxDB started
Dec 20 20:04:06 debian-instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 20 20:04:08 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 20:04:17 debian-instance influxd-systemd-start.sh[6145]: ts=2024-12-20T20:04:17.492204Z lvl=info msg="index opened with 8 partitions" log_id=0taQZqel000 service=storage-engine index=tsi
Dec 20 20:04:17 debian-instance influxd-systemd-start.sh[6145]: ts=2024-12-20T20:04:17.492903Z lvl=info msg="loading changes (start)" log_id=0taQZqel000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/dfc6f13a88e20c18/autogen/1/fields.idxl op_event=start
Dec 20 20:04:17 debian-instance influxd-systemd-start.sh[6145]: ts=2024-12-20T20:04:17.493029Z lvl=info msg="loading changes (end)" log_id=0taQZqel000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/dfc6f13a88e20c18/autogen/1/fields.idxl op_event=end op_elapsed=0.133ms
Dec 20 20:04:17 debian-instance influxd-systemd-start.sh[6145]: ts=2024-12-20T20:04:17.493329Z lvl=info msg="Reindexing TSM data" log_id=0taQZqel000 service=storage-engine engine=tsm1 db_shard_id=1
Dec 20 20:04:17 debian-instance influxd-systemd-start.sh[6145]: ts=2024-12-20T20:04:17.493354Z lvl=info msg="Reindexing WAL data" log_id=0taQZqel000 service=storage-engine engine=tsm1 db_shard_id=1
Dec 20 20:04:17 debian-instance influxd-systemd-start.sh[6145]: ts=2024-12-20T20:04:17.499718Z lvl=info msg="saving field index changes (start)" log_id=0taQZqel000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Dec 20 20:04:17 debian-instance influxd-systemd-start.sh[6145]: ts=2024-12-20T20:04:17.500753Z lvl=info msg="saving field index changes (end)" log_id=0taQZqel000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=1.049ms
Dec 20 20:04:27 debian-instance influxd-systemd-start.sh[6145]: ts=2024-12-20T20:04:27.481842Z lvl=info msg="saving field index changes (start)" log_id=0taQZqel000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Dec 20 20:04:27 debian-instance influxd-systemd-start.sh[6145]: ts=2024-12-20T20:04:27.482413Z lvl=info msg="saving field index changes (end)" log_id=0taQZqel000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.579ms
Dec 20 20:04:28 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 20 20:04:28 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring:
```
</details>

<details>
<summary><b>TELEGRAF Logs</b></summary>

```
Dec 20 20:02:45 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 20:02:45 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 20:03:13 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 20:03:13 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 20:03:13 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 20:03:13 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 20:04:07 debian-instance systemd[1]: Starting telegraf.service - Telegraf...
Dec 20 20:04:07 debian-instance telegraf[6230]: 2024-12-20T20:04:07Z I! Loading config: /etc/telegraf/telegraf.conf
Dec 20 20:04:07 debian-instance telegraf[6230]: 2024-12-20T20:04:07Z I! Loading config: /etc/telegraf/telegraf.d/inputs.conf
Dec 20 20:04:07 debian-instance telegraf[6230]: 2024-12-20T20:04:07Z I! Loading config: /etc/telegraf/telegraf.d/output-localhost.conf
Dec 20 20:04:07 debian-instance telegraf[6230]: 2024-12-20T20:04:07Z I! Starting Telegraf 1.33.0 brought to you by InfluxData the makers of InfluxDB
Dec 20 20:04:07 debian-instance telegraf[6230]: 2024-12-20T20:04:07Z I! Available plugins: 236 inputs, 9 aggregators, 33 processors, 26 parsers, 63 outputs, 6 secret-stores
Dec 20 20:04:07 debian-instance telegraf[6230]: 2024-12-20T20:04:07Z I! Loaded inputs: cpu (2x) disk (2x) diskio (2x) interrupts kernel (2x) linux_sysctl_fs mem (2x) net netstat nstat processes (2x) swap (2x) system (2x)
Dec 20 20:04:07 debian-instance telegraf[6230]: 2024-12-20T20:04:07Z I! Loaded aggregators:
Dec 20 20:04:07 debian-instance telegraf[6230]: 2024-12-20T20:04:07Z I! Loaded processors:
Dec 20 20:04:07 debian-instance telegraf[6230]: 2024-12-20T20:04:07Z I! Loaded secretstores:
Dec 20 20:04:07 debian-instance telegraf[6230]: 2024-12-20T20:04:07Z I! Loaded outputs: influxdb_v2
Dec 20 20:04:07 debian-instance telegraf[6230]: 2024-12-20T20:04:07Z I! Tags enabled: host=debian-instance
Dec 20 20:04:07 debian-instance telegraf[6230]: 2024-12-20T20:04:07Z I! [agent] Config: Interval:10s, Quiet:false, Hostname:"debian-instance", Flush Interval:10s
Dec 20 20:04:07 debian-instance telegraf[6230]: 2024-12-20T20:04:07Z W! DeprecationWarning: Value "false" for option "ignore_protocol_stats" of plugin "inputs.net" deprecated since version 1.27.3 and will be removed in 1.36.0: use the 'inputs.nstat' plugin instead for protocol stats
Dec 20 20:04:07 debian-instance systemd[1]: Started telegraf.service - Telegraf.
Dec 20 20:04:08 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 20:04:10 debian-instance telegraf[6230]: 2024-12-20T20:04:10Z W! [inputs.diskio] Unable to gather disk name for "sda15": error reading /dev/.udev/db/block:sda15: stat /dev/.udev/db/block:sda15: no such file or directory
Dec 20 20:04:10 debian-instance telegraf[6230]: 2024-12-20T20:04:10Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Dec 20 20:04:10 debian-instance telegraf[6230]: 2024-12-20T20:04:10Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Dec 20 20:04:10 debian-instance telegraf[6230]: 2024-12-20T20:04:10Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Dec 20 20:04:10 debian-instance telegraf[6230]: 2024-12-20T20:04:10Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Dec 20 20:04:10 debian-instance telegraf[6230]: 2024-12-20T20:04:10Z W! [inputs.diskio] Unable to gather disk name for "sda14": error reading /dev/.udev/db/block:sda14: stat /dev/.udev/db/block:sda14: no such file or directory
Dec 20 20:04:10 debian-instance telegraf[6230]: 2024-12-20T20:04:10Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Dec 20 20:04:10 debian-instance telegraf[6230]: 2024-12-20T20:04:10Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Dec 20 20:04:10 debian-instance telegraf[6230]: 2024-12-20T20:04:10Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Dec 20 20:04:10 debian-instance telegraf[6230]: 2024-12-20T20:04:10Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Dec 20 20:04:10 debian-instance telegraf[6230]: 2024-12-20T20:04:10Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Dec 20 20:04:10 debian-instance telegraf[6230]: 2024-12-20T20:04:10Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Dec 20 20:04:10 debian-instance telegraf[6230]: 2024-12-20T20:04:10Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Dec 20 20:04:10 debian-instance telegraf[6230]: 2024-12-20T20:04:10Z W! [inputs.diskio] Unable to gather disk name for "sda14": error reading /dev/.udev/db/block:sda14: stat /dev/.udev/db/block:sda14: no such file or directory
Dec 20 20:04:10 debian-instance telegraf[6230]: 2024-12-20T20:04:10Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Dec 20 20:04:10 debian-instance telegraf[6230]: 2024-12-20T20:04:10Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Dec 20 20:04:10 debian-instance telegraf[6230]: 2024-12-20T20:04:10Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Dec 20 20:04:10 debian-instance telegraf[6230]: 2024-12-20T20:04:10Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Dec 20 20:04:10 debian-instance telegraf[6230]: 2024-12-20T20:04:10Z W! [inputs.diskio] Unable to gather disk name for "sda15": error reading /dev/.udev/db/block:sda15: stat /dev/.udev/db/block:sda15: no such file or directory
Dec 20 20:04:10 debian-instance telegraf[6230]: 2024-12-20T20:04:10Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Dec 20 20:04:28 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 20 20:04:28 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
```
</details>

<details>
<summary><b>LOKI Logs</b></summary>

```
Dec 20 20:03:13 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 20:03:13 debian-instance loki[5221]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 20:03:13 debian-instance loki[5221]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 20:03:13 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 20:03:13 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 20:03:16 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 1.
Dec 20 20:03:16 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 20:03:16 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 20:03:16 debian-instance loki[5245]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 20:03:16 debian-instance loki[5245]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 20:03:16 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 20:03:16 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 20:03:18 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 2.
Dec 20 20:03:18 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 20:03:18 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 20:03:18 debian-instance loki[5252]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 20:03:18 debian-instance loki[5252]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 20:03:18 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 20:03:18 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 20:03:20 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 3.
Dec 20 20:03:20 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 20:03:20 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 20:03:20 debian-instance loki[5259]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 20:03:20 debian-instance loki[5259]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 20:03:20 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 20:03:20 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 20:03:22 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 4.
Dec 20 20:03:22 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 20:03:22 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 20:03:22 debian-instance loki[5266]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 20:03:22 debian-instance loki[5266]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 20:03:22 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 20:03:22 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 20:03:25 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 5.
Dec 20 20:03:25 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 20:03:25 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 20:03:25 debian-instance loki[5273]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 20:03:25 debian-instance loki[5273]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 20:03:25 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 20:03:25 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 20:03:27 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 6.
Dec 20 20:03:27 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 20:03:27 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 20:03:27 debian-instance loki[5280]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 20:03:27 debian-instance loki[5280]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 20:03:27 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 20:03:27 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 20:03:29 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 7.
Dec 20 20:03:29 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 20:03:29 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 20:03:29 debian-instance loki[5287]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 20:03:29 debian-instance loki[5287]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 20:03:29 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 20:03:29 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 20:03:31 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 8.
Dec 20 20:03:31 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 20:03:31 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 20:03:31 debian-instance loki[5296]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 20:03:31 debian-instance loki[5296]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 20:03:31 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 20:03:31 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 20:03:34 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 9.
Dec 20 20:03:34 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 20:03:34 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 20:03:34 debian-instance loki[5303]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 20:03:34 debian-instance loki[5303]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 20:03:34 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 20:03:34 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 20:03:36 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 10.
Dec 20 20:03:36 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 20:03:36 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 20:03:36 debian-instance loki[5310]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 20:03:36 debian-instance loki[5310]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 20:03:36 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 20:03:36 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 20:03:38 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 11.
Dec 20 20:03:38 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 20:03:38 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 20:03:38 debian-instance loki[5318]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 20:03:38 debian-instance loki[5318]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 20:03:38 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 20:03:38 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 20:03:40 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 12.
Dec 20 20:03:40 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 20:03:40 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 20:03:40 debian-instance loki[5325]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 20:03:40 debian-instance loki[5325]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 20:03:40 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 20:03:40 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 20:03:43 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 13.
Dec 20 20:03:43 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 20:03:43 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 20:03:43 debian-instance loki[5332]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 20:03:43 debian-instance loki[5332]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 20:03:43 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 20:03:43 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 20:03:45 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 14.
Dec 20 20:03:45 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 20:03:45 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 20:03:45 debian-instance loki[5361]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 20 20:03:45 debian-instance loki[5361]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 20 20:03:45 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 20 20:03:45 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 20 20:03:47 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 15.
Dec 20 20:03:47 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 20:03:47 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.672109679Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.1, branch=release-3.3.x, revision=60f2af32)"
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.672334622Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.675853764Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.679658762Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.843µs distinct_users_len=0 distinct_users=
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.679693086Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.679705729Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.680158091Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.680192095Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.680210981Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.684501262Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.68526566Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.689109762Z caller=module_service.go:82 msg=starting module=server
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.689317653Z caller=module_service.go:82 msg=starting module=memberlist-kv
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.689346818Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.689394838Z caller=module_service.go:82 msg=starting module=ring
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.689386361Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.689477522Z caller=module_service.go:82 msg=starting module=store
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.689581339Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.689617596Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.68971041Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.689718686Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=scheduler
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.689730619Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.689735489Z caller=module_service.go:82 msg=starting module=ingester-querier
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.689752441Z caller=module_service.go:82 msg=starting module=analytics
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.689830999Z caller=module_service.go:82 msg=starting module=ruler
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.689849063Z caller=ruler.go:533 msg="ruler up and running"
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.689865412Z caller=module_service.go:82 msg=starting module=distributor
Dec 20 20:03:47 debian-instance loki[5583]: level=error ts=2024-12-20T20:03:47.689902812Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.68994951Z caller=module_service.go:82 msg=starting module=ingester
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.689956145Z caller=module_service.go:82 msg=starting module=compactor
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.689964989Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.690003883Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.690050651Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.690072101Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.69008633Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.690116294Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=debian-instance ring=distributor
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.690137344Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.690180186Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=compactor
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.690188341Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.690208818Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=245.272µs errors=false
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.690222053Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.690242804Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.691251841Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=1.288375ms errors=false
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.691266178Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.691271938Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=1.308623ms
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.691318356Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.691349645Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.691369393Z caller=wal.go:156 msg=started component=wal
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.691384671Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.691437662Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=6.622442763s
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.812035709Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.812165934Z caller=module_service.go:82 msg=starting module=query-scheduler
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.812288064Z caller=module_service.go:82 msg=starting module=query-frontend
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.812320425Z caller=module_service.go:82 msg=starting module=querier
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.890380017Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Dec 20 20:03:47 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:47.89052029Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Dec 20 20:03:48 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:48.069954739Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Dec 20 20:03:48 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:48.070016325Z caller=loki.go:542 msg="Loki started" startup_time=410.935427ms
Dec 20 20:03:50 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:50.813069737Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Dec 20 20:03:50 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:50.813090957Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Dec 20 20:03:53 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:53.070426239Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Dec 20 20:03:53 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:53.070483086Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Dec 20 20:03:57 debian-instance loki[5583]: level=info ts=2024-12-20T20:03:57.812464914Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Dec 20 20:04:08 debian-instance systemd[1]: Stopping loki.service - Loki service...
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.261313919Z caller=signals.go:62 msg="=== received SIGINT/SIGTERM ===\n*** exiting"
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.261522111Z caller=manager.go:267 msg="stopping user managers"
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.26153225Z caller=manager.go:281 msg="all user managers stopped"
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.261539022Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.261563428Z caller=module_service.go:120 msg="module stopped" module=ruler
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.261637005Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=compactor
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.261694114Z caller=wal.go:144 msg=stopped component=wal
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.261706317Z caller=lifecycler.go:594 component=ingester msg="lifecycler loop() exited gracefully" ring=ingester
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.261719291Z caller=lifecycler.go:977 component=ingester msg="changing instance state from" old_state=ACTIVE new_state=LEAVING ring=ingester
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.261765507Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=compactor
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.261799711Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=compactor
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.261805364Z caller=lifecycler.go:1056 component=ingester msg="transfers are disabled"
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.261812507Z caller=lifecycler.go:1073 component=ingester msg="lifecycler entering final sleep before shutdown" final_sleep=0s
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.261854847Z caller=lifecycler.go:646 component=ingester msg="instance removed from the KV store" ring=ingester
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.261873801Z caller=basic_lifecycler.go:240 component=distributor msg="ring lifecycler is shutting down" ring=distributor
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.261932812Z caller=basic_lifecycler.go:405 component=distributor msg="unregistering instance from ring" ring=distributor
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.26195851Z caller=basic_lifecycler.go:280 component=distributor msg="instance removed from the ring" ring=distributor
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.261967858Z caller=compactor.go:475 msg="compactor exiting"
Dec 20 20:04:08 debian-instance loki[5583]: level=error ts=2024-12-20T20:04:08.26213907Z caller=compactor.go:534 msg="failed to run compaction" err="context canceled"
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.262148218Z caller=compactor.go:592 msg="compactor started"
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.262156092Z caller=module_service.go:120 msg="module stopped" module=compactor
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.262268805Z caller=module_service.go:120 msg="module stopped" module=distributor
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.262315263Z caller=module_service.go:120 msg="module stopped" module=ingester
Dec 20 20:04:08 debian-instance loki[5583]: level=error ts=2024-12-20T20:04:08.262344799Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Dec 20 20:04:08 debian-instance loki[5583]: level=error ts=2024-12-20T20:04:08.262350228Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Dec 20 20:04:08 debian-instance loki[5583]: level=error ts=2024-12-20T20:04:08.26237256Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Dec 20 20:04:08 debian-instance loki[5583]: level=error ts=2024-12-20T20:04:08.262380336Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.262867393Z caller=module_service.go:120 msg="module stopped" module=querier
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.262906605Z caller=module_service.go:120 msg="module stopped" module=ingester-querier
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.263208465Z caller=table_manager.go:77 index-store=tsdb-2024-05-30 msg="stopping table manager"
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.26323256Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.263248219Z caller=module_service.go:120 msg="module stopped" module=store
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.762386617Z caller=module_service.go:120 msg="module stopped" module=query-frontend
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.76244149Z caller=module_service.go:120 msg="module stopped" module=query-frontend-tripperware
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.762468872Z caller=module_service.go:120 msg="module stopped" module=query-scheduler
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.762491053Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=scheduler
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.762549927Z caller=module_service.go:120 msg="module stopped" module=cache-generation-loader
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.762621058Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=scheduler
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.762662145Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=scheduler
Dec 20 20:04:08 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:08.762677404Z caller=module_service.go:120 msg="module stopped" module=query-scheduler-ring
Dec 20 20:04:27 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:27.694704138Z caller=module_service.go:120 msg="module stopped" module=analytics
Dec 20 20:04:27 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:27.701833698Z caller=module_service.go:120 msg="module stopped" module=ring
Dec 20 20:04:27 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:27.701868264Z caller=module_service.go:120 msg="module stopped" module=memberlist-kv
Dec 20 20:04:27 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:27.702280922Z caller=modules.go:1917 msg="server stopped"
Dec 20 20:04:27 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:27.702291262Z caller=module_service.go:120 msg="module stopped" module=server
Dec 20 20:04:27 debian-instance loki[5583]: level=info ts=2024-12-20T20:04:27.702302112Z caller=loki.go:542 msg="Loki stopped" running_time=40.043222096s
Dec 20 20:04:27 debian-instance systemd[1]: loki.service: Deactivated successfully.
Dec 20 20:04:27 debian-instance systemd[1]: Stopped loki.service - Loki service.
Dec 20 20:04:27 debian-instance systemd[1]: Started loki.service - Loki service.
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.781804203Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.1, branch=release-3.3.x, revision=60f2af32)"
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.781839489Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.783270799Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.788564065Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.764µs distinct_users_len=0 distinct_users=
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.788600474Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.788744205Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.788901802Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.788946747Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.78911291Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.791748633Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.79207579Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.794905228Z caller=module_service.go:82 msg=starting module=server
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.794951157Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.79499531Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.794998805Z caller=module_service.go:82 msg=starting module=memberlist-kv
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.795031597Z caller=module_service.go:82 msg=starting module=ring
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.795032901Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.795034252Z caller=module_service.go:82 msg=starting module=store
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.795130013Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=scheduler
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.795134362Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.795145332Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.795214953Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.795253726Z caller=module_service.go:82 msg=starting module=ingester-querier
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.795257243Z caller=module_service.go:82 msg=starting module=analytics
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.795253828Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.795269778Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.795299402Z caller=module_service.go:82 msg=starting module=distributor
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.79530827Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Dec 20 20:04:27 debian-instance loki[6310]: level=error ts=2024-12-20T20:04:27.795326874Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.795371288Z caller=ring.go:316 component=distributor msg="ring doesn't exist in KV store yet"
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.795375466Z caller=module_service.go:82 msg=starting module=ingester
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.795380798Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=debian-instance ring=distributor
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.795388691Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.795418797Z caller=module_service.go:82 msg=starting module=compactor
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.79556245Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=compactor
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.795575294Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.795708335Z caller=module_service.go:82 msg=starting module=ruler
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.795735727Z caller=ruler.go:533 msg="ruler up and running"
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.795774829Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.795813352Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=425.633µs errors=false
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.795824565Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.795825124Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.795831488Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.795873477Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.796048635Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=660.616µs errors=false
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.796068012Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.796082359Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=693.448µs
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.79610389Z caller=wal.go:156 msg=started component=wal
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.796322262Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.796334226Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=20.588572517s
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.796355214Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.796388487Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.907584823Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.968811027Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.968887808Z caller=module_service.go:82 msg=starting module=query-scheduler
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.96897176Z caller=module_service.go:82 msg=starting module=query-frontend
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.96904046Z caller=module_service.go:82 msg=starting module=querier
Dec 20 20:04:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:27.969083568Z caller=loki.go:542 msg="Loki started" startup_time=202.86109ms
Dec 20 20:04:30 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:30.96929577Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Dec 20 20:04:30 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:30.969273298Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Dec 20 20:04:32 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:32.908095418Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Dec 20 20:04:32 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:32.908162565Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Dec 20 20:04:37 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:37.969229014Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Dec 20 20:04:57 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:57.796493819Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Dec 20 20:04:57 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:57.79651541Z caller=recalculate_owned_streams.go:63 msg="detected ring changes, re-evaluating streams ownership"
Dec 20 20:04:57 debian-instance loki[6310]: level=info ts=2024-12-20T20:04:57.796527112Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Dec 20 20:05:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:05:27.78878838Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Dec 20 20:05:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:05:27.796502134Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Dec 20 20:05:27 debian-instance loki[6310]: level=info ts=2024-12-20T20:05:27.796532932Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Dec 20 20:05:29 debian-instance loki[6310]: level=info ts=2024-12-20T20:05:29.612910068Z caller=roundtrip.go:359 org_id=fake traceID=1b3cf3398334287a msg="executing query" type=range query="{job=\"loki.source.journal.read\"}" start=2024-12-20T20:00:29.611630625Z end=2024-12-20T20:05:29.611630625Z start_delta=5m0.001277749s end_delta=1.277869ms length=5m0s step=1000 query_hash=1494052604
Dec 20 20:05:29 debian-instance loki[6310]: level=info ts=2024-12-20T20:05:29.613939757Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=false table=index_20077 wait_for_lock=762ns
Dec 20 20:05:29 debian-instance loki[6310]: level=info ts=2024-12-20T20:05:29.613958432Z caller=table_manager.go:204 index-store=tsdb-2024-05-30 msg="downloading all files for table" table=index_20077
Dec 20 20:05:29 debian-instance loki[6310]: ts=2024-12-20T20:05:29.61426459Z caller=spanlogger.go:111 table-name=index_20077 user=fake caller=log.go:168 level=info msg="init index set" duration=164.56µs success=true
Dec 20 20:05:29 debian-instance loki[6310]: ts=2024-12-20T20:05:29.614269891Z caller=spanlogger.go:111 table-name=index_20077 user-id=fake user=fake caller=log.go:168 level=info msg="init index set" duration=85.271µs success=true
Dec 20 20:05:29 debian-instance loki[6310]: ts=2024-12-20T20:05:29.614284237Z caller=spanlogger.go:111 table-name=index_20077 user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=164.56µs
Dec 20 20:05:29 debian-instance loki[6310]: ts=2024-12-20T20:05:29.614293404Z caller=spanlogger.go:111 table-name=index_20077 user-id=fake user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=85.271µs
Dec 20 20:05:29 debian-instance loki[6310]: level=info ts=2024-12-20T20:05:29.614369249Z caller=metrics.go:409 org_id=fake traceID=1b3cf3398334287a latency=fast query_type=stats start=2024-12-20T19:59:59Z end=2024-12-20T20:05:29Z start_delta=5m30.614367435s end_delta=614.367626ms length=5m30s duration=721.471µs status=200 query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 total_entries=1
Dec 20 20:05:29 debian-instance loki[6310]: level=info ts=2024-12-20T20:05:29.615817018Z caller=engine.go:263 component=querier org_id=fake traceID=1b3cf3398334287a msg="executing query" query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 type=range length=5m0s step=1s
Dec 20 20:05:29 debian-instance loki[6310]: level=info ts=2024-12-20T20:05:29.618131371Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20077 wait_for_lock=701ns
Dec 20 20:05:29 debian-instance loki[6310]: level=info ts=2024-12-20T20:05:29.618435664Z caller=metrics.go:237 component=querier org_id=fake traceID=1b3cf3398334287a latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.006789039s end_delta=6.789199ms step=1s duration=2.564755ms status=200 limit=2 returned_lines=2 throughput=50MB total_bytes=129kB total_bytes_structured_metadata=10kB lines_per_second=485426 total_lines=1245 post_filter_lines=1245 total_entries=2 store_chunks_download_time=0s queue_time=46.757µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=117.01µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=129kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1245 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Dec 20 20:05:29 debian-instance loki[6310]: level=info ts=2024-12-20T20:05:29.619609589Z caller=metrics.go:237 component=frontend org_id=fake traceID=1b3cf3398334287a latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.007970608s end_delta=7.970739ms step=1s duration=6.52877ms status=200 limit=2 returned_lines=0 throughput=20MB total_bytes=129kB total_bytes_structured_metadata=10kB lines_per_second=190694 total_lines=1245 post_filter_lines=1245 total_entries=2 store_chunks_download_time=0s queue_time=47µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=117.01µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=129kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1245 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Dec 20 20:05:30 debian-instance loki[6310]: level=info ts=2024-12-20T20:05:30.627223128Z caller=roundtrip.go:359 org_id=fake traceID=16a50018c4cf4bc6 msg="executing query" type=range query="{job=~\"loki.*|systemd-journal|alloy.*\"}" start=2024-12-20T20:00:30Z end=2024-12-20T20:05:30.626292634Z start_delta=5m0.627221004s end_delta=928.53µs length=5m0.626292634s step=1000 query_hash=678938088
Dec 20 20:05:30 debian-instance loki[6310]: level=info ts=2024-12-20T20:05:30.627889713Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20077 wait_for_lock=1.453µs
Dec 20 20:05:30 debian-instance loki[6310]: level=info ts=2024-12-20T20:05:30.628294977Z caller=metrics.go:409 org_id=fake traceID=16a50018c4cf4bc6 latency=fast query_type=stats start=2024-12-20T20:00:00Z end=2024-12-20T20:05:30Z start_delta=5m30.628292713s end_delta=628.292913ms length=5m30s duration=511.114µs status=200 query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 total_entries=1
Dec 20 20:05:30 debian-instance loki[6310]: level=info ts=2024-12-20T20:05:30.629043119Z caller=engine.go:263 component=querier org_id=fake traceID=16a50018c4cf4bc6 msg="executing query" query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 type=range length=5m0.626292634s step=1s
Dec 20 20:05:30 debian-instance loki[6310]: level=info ts=2024-12-20T20:05:30.630619129Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20077 wait_for_lock=541ns
Dec 20 20:05:30 debian-instance loki[6310]: level=info ts=2024-12-20T20:05:30.630903987Z caller=metrics.go:237 component=querier org_id=fake traceID=16a50018c4cf4bc6 latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m0.626292634s start_delta=5m0.630888659s end_delta=4.596165ms step=1s duration=1.810653ms status=200 limit=10 returned_lines=10 throughput=75MB total_bytes=136kB total_bytes_structured_metadata=10kB lines_per_second=695881 total_lines=1260 post_filter_lines=1260 total_entries=10 store_chunks_download_time=0s queue_time=31.8µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=98.916µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=136kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1260 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Dec 20 20:05:30 debian-instance loki[6310]: level=info ts=2024-12-20T20:05:30.631565714Z caller=metrics.go:237 component=frontend org_id=fake traceID=16a50018c4cf4bc6 latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m0.626292634s start_delta=5m0.631556648s end_delta=5.264144ms step=1s duration=4.167156ms status=200 limit=10 returned_lines=0 throughput=33MB total_bytes=136kB total_bytes_structured_metadata=10kB lines_per_second=302364 total_lines=1260 post_filter_lines=1260 total_entries=10 store_chunks_download_time=0s queue_time=32µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=98.916µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=136kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1260 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
```
</details>

<details>
<summary><b>ALLOY Logs</b></summary>

```
Dec 20 20:04:28 debian-instance systemd[1]: Started alloy.service - Vendor-agnostic OpenTelemetry Collector distribution with programmable pipelines.
Dec 20 20:04:28 debian-instance alloy[6397]: ts=2024-12-20T20:04:28.811335803Z level=info "boringcrypto enabled"=false
Dec 20 20:04:28 debian-instance alloy[6397]: ts=2024-12-20T20:04:28.807063934Z level=info source=/go/pkg/mod/github.com/!kim!machine!gun/automemlimit@v0.6.0/memlimit/memlimit.go:170 msg="memory is not limited, skipping: %v" package=github.com/KimMachineGun/automemlimit/memlimit !BADKEY="memory is not limited"
Dec 20 20:04:28 debian-instance alloy[6397]: ts=2024-12-20T20:04:28.811403922Z level=info msg="no peer discovery configured: both join and discover peers are empty" service=cluster
Dec 20 20:04:28 debian-instance alloy[6397]: ts=2024-12-20T20:04:28.811412067Z level=info msg="starting complete graph evaluation" controller_path=/ controller_id="" trace_id=0438ef432c2cdf33cde3da923b6c14e2
Dec 20 20:04:28 debian-instance alloy[6397]: ts=2024-12-20T20:04:28.811425893Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=0438ef432c2cdf33cde3da923b6c14e2 node_id=labelstore duration=7.945µs
Dec 20 20:04:28 debian-instance alloy[6397]: ts=2024-12-20T20:04:28.811437635Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=0438ef432c2cdf33cde3da923b6c14e2 node_id=loki.write.localhost duration=1.045913ms
Dec 20 20:04:28 debian-instance alloy[6397]: ts=2024-12-20T20:04:28.811446402Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=0438ef432c2cdf33cde3da923b6c14e2 node_id=loki.relabel.journal duration=344.29µs
Dec 20 20:04:28 debian-instance alloy[6397]: ts=2024-12-20T20:04:28.811454567Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=0438ef432c2cdf33cde3da923b6c14e2 node_id=loki.source.journal.read duration=1.788955ms
Dec 20 20:04:28 debian-instance alloy[6397]: ts=2024-12-20T20:04:28.811463785Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=0438ef432c2cdf33cde3da923b6c14e2 node_id=remotecfg duration=34.314µs
Dec 20 20:04:28 debian-instance alloy[6397]: ts=2024-12-20T20:04:28.811471609Z level=info msg="applying non-TLS config to HTTP server" service=http
Dec 20 20:04:28 debian-instance alloy[6397]: ts=2024-12-20T20:04:28.811477781Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=0438ef432c2cdf33cde3da923b6c14e2 node_id=http duration=10.219µs
Dec 20 20:04:28 debian-instance alloy[6397]: ts=2024-12-20T20:04:28.811487029Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=0438ef432c2cdf33cde3da923b6c14e2 node_id=cluster duration=5.38µs
Dec 20 20:04:28 debian-instance alloy[6397]: ts=2024-12-20T20:04:28.811496306Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=0438ef432c2cdf33cde3da923b6c14e2 node_id=livedebugging duration=10.61µs
Dec 20 20:04:28 debian-instance alloy[6397]: ts=2024-12-20T20:04:28.811504401Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=0438ef432c2cdf33cde3da923b6c14e2 node_id=ui duration=4.198µs
Dec 20 20:04:28 debian-instance alloy[6397]: ts=2024-12-20T20:04:28.811512687Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=0438ef432c2cdf33cde3da923b6c14e2 node_id=tracing duration=9.969µs
Dec 20 20:04:28 debian-instance alloy[6397]: ts=2024-12-20T20:04:28.811523417Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=0438ef432c2cdf33cde3da923b6c14e2 node_id=logging duration=207.432µs
Dec 20 20:04:28 debian-instance alloy[6397]: ts=2024-12-20T20:04:28.811542884Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=0438ef432c2cdf33cde3da923b6c14e2 node_id=otel duration=7.424µs
Dec 20 20:04:28 debian-instance alloy[6397]: ts=2024-12-20T20:04:28.811559976Z level=info msg="finished complete graph evaluation" controller_path=/ controller_id="" trace_id=0438ef432c2cdf33cde3da923b6c14e2 duration=3.621893ms
Dec 20 20:04:28 debian-instance alloy[6397]: ts=2024-12-20T20:04:28.812118558Z level=info msg="scheduling loaded components and services"
Dec 20 20:04:28 debian-instance alloy[6397]: ts=2024-12-20T20:04:28.812295022Z level=info msg="starting cluster node" service=cluster peers_count=0 peers="" advertise_addr=127.0.0.1:12345
Dec 20 20:04:28 debian-instance alloy[6397]: ts=2024-12-20T20:04:28.812550584Z level=info msg="peers changed" service=cluster peers_count=1 peers=debian-instance
Dec 20 20:04:28 debian-instance alloy[6397]: ts=2024-12-20T20:04:28.81303641Z level=info msg="now listening for http traffic" service=http addr=0.0.0.0:12345
```
</details>


## Process Information

<details>
<summary><b>INFLUXD Processes</b></summary>

```
COMMAND  PID     USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
influxd 6145 influxdb  cwd       DIR               0,48      4096 4998759 /
influxd 6145 influxdb  rtd       DIR               0,48      4096 4998759 /
influxd 6145 influxdb  txt       REG               0,48 121321064 4999723 /usr/bin/influxd
influxd 6145 influxdb  mem       REG                8,1           4999878 /var/lib/influxdb/engine/data/dfc6f13a88e20c18/_series/07/0000 (path dev=0,48)
influxd 6145 influxdb  mem       REG                8,1           4999876 /var/lib/influxdb/engine/data/dfc6f13a88e20c18/_series/06/0000 (path dev=0,48)
influxd 6145 influxdb  mem       REG                8,1           4999874 /var/lib/influxdb/engine/data/dfc6f13a88e20c18/_series/05/0000 (path dev=0,48)
influxd 6145 influxdb  mem       REG                8,1           4999872 /var/lib/influxdb/engine/data/dfc6f13a88e20c18/_series/04/0000 (path dev=0,48)
influxd 6145 influxdb  mem       REG                8,1           4999870 /var/lib/influxdb/engine/data/dfc6f13a88e20c18/_series/03/0000 (path dev=0,48)
influxd 6145 influxdb  mem       REG                8,1           4999868 /var/lib/influxdb/engine/data/dfc6f13a88e20c18/_series/02/0000 (path dev=0,48)
influxd 6145 influxdb  mem       REG                8,1           4999866 /var/lib/influxdb/engine/data/dfc6f13a88e20c18/_series/01/0000 (path dev=0,48)
influxd 6145 influxdb  mem       REG                8,1           4999864 /var/lib/influxdb/engine/data/dfc6f13a88e20c18/_series/00/0000 (path dev=0,48)
influxd 6145 influxdb  mem       REG                8,1           4999648 /var/lib/influxdb/influxd.bolt (path dev=0,48)
influxd 6145 influxdb  mem       REG                8,1           4999723 /usr/bin/influxd (path dev=0,48)
influxd 6145 influxdb    0r      CHR                1,3       0t0      47 /dev/null
influxd 6145 influxdb    1u     unix 0xffff9bd5a87c0000       0t0  107476 type=STREAM (CONNECTED)
influxd 6145 influxdb    2u     unix 0xffff9bd5a87c0000       0t0  107476 type=STREAM (CONNECTED)
influxd 6145 influxdb    3uW     REG               0,48    131072 4999648 /var/lib/influxdb/influxd.bolt
influxd 6145 influxdb    4u  a_inode               0,15         0      59 [eventpoll:5,8,9]
influxd 6145 influxdb    5r     FIFO               0,14       0t0  107480 pipe
influxd 6145 influxdb    6w     FIFO               0,14       0t0  107480 pipe
influxd 6145 influxdb    7u      REG               0,48    122880 4999657 /var/lib/influxdb/influxd.sqlite
influxd 6145 influxdb    8u     IPv6             109772       0t0     TCP *:8086 (LISTEN)
influxd 6145 influxdb    9u     IPv6             113900       0t0     TCP localhost:8086->localhost:35278 (ESTABLISHED)
influxd 6145 influxdb   10w      REG               0,48   4194304 4999864 /var/lib/influxdb/engine/data/dfc6f13a88e20c18/_series/00/0000
influxd 6145 influxdb   11w      REG               0,48   4194304 4999866 /var/lib/influxdb/engine/data/dfc6f13a88e20c18/_series/01/0000
influxd 6145 influxdb   12w      REG               0,48   4194304 4999868 /var/lib/influxdb/engine/data/dfc6f13a88e20c18/_series/02/0000
influxd 6145 influxdb   13w      REG               0,48   4194304 4999870 /var/lib/influxdb/engine/data/dfc6f13a88e20c18/_series/03/0000
influxd 6145 influxdb   14w      REG               0,48   4194304 4999872 /var/lib/influxdb/engine/data/dfc6f13a88e20c18/_series/04/0000
influxd 6145 influxdb   15w      REG               0,48   4194304 4999874 /var/lib/influxdb/engine/data/dfc6f13a88e20c18/_series/05/0000
influxd 6145 influxdb   16w      REG               0,48   4194304 4999876 /var/lib/influxdb/engine/data/dfc6f13a88e20c18/_series/06/0000
influxd 6145 influxdb   17w      REG               0,48   4194304 4999878 /var/lib/influxdb/engine/data/dfc6f13a88e20c18/_series/07/0000
influxd 6145 influxdb   18w      REG               0,48        27 4999883 /var/lib/influxdb/engine/data/dfc6f13a88e20c18/autogen/1/index/3/L0-00000001.tsl
influxd 6145 influxdb   19w      REG               0,48       117 4999885 /var/lib/influxdb/engine/data/dfc6f13a88e20c18/autogen/1/index/1/L0-00000001.tsl
influxd 6145 influxdb   20w      REG               0,48        27 4999887 /var/lib/influxdb/engine/data/dfc6f13a88e20c18/autogen/1/index/2/L0-00000001.tsl
influxd 6145 influxdb   21w      REG               0,48       108 4999888 /var/lib/influxdb/engine/data/dfc6f13a88e20c18/autogen/1/index/0/L0-00000001.tsl
influxd 6145 influxdb   22w      REG               0,48        90 4999895 /var/lib/influxdb/engine/data/dfc6f13a88e20c18/autogen/1/index/6/L0-00000001.tsl
influxd 6145 influxdb   23w      REG               0,48        81 4999897 /var/lib/influxdb/engine/data/dfc6f13a88e20c18/autogen/1/index/4/L0-00000001.tsl
influxd 6145 influxdb   24w      REG               0,48        63 4999900 /var/lib/influxdb/engine/data/dfc6f13a88e20c18/autogen/1/index/7/L0-00000001.tsl
influxd 6145 influxdb   25u      REG               0,48     86715 4999906 /var/lib/influxdb/engine/wal/dfc6f13a88e20c18/autogen/1/_00001.wal
influxd 6145 influxdb   27w      REG               0,48       126 4999902 /var/lib/influxdb/engine/data/dfc6f13a88e20c18/autogen/1/index/5/L0-00000001.tsl
```
</details>

<details>
<summary><b>TELEGRAF Processes</b></summary>

```
COMMAND   PID     USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
telegraf 6230 telegraf  cwd       DIR               0,48      4096 4998759 /
telegraf 6230 telegraf  rtd       DIR               0,48      4096 4998759 /
telegraf 6230 telegraf  txt       REG               0,48 268763288 4999772 /usr/bin/telegraf
telegraf 6230 telegraf  mem       REG                8,1           4999772 /usr/bin/telegraf (path dev=0,48)
telegraf 6230 telegraf    0r      CHR                1,3       0t0      47 /dev/null
telegraf 6230 telegraf    1u     unix 0xffff9bd6519eaa80       0t0  109360 type=STREAM (CONNECTED)
telegraf 6230 telegraf    2u     unix 0xffff9bd6519eaa80       0t0  109360 type=STREAM (CONNECTED)
telegraf 6230 telegraf    3u     unix 0xffff9bd5876fa200       0t0  111641 type=DGRAM (CONNECTED)
telegraf 6230 telegraf    4u  a_inode               0,15         0      59 [eventpoll:3,5,15]
telegraf 6230 telegraf    5u  a_inode               0,15         0      59 [eventfd:15]
telegraf 6230 telegraf    6u  a_inode               0,15         0      59 [pidfd:1]
telegraf 6230 telegraf    7u  a_inode               0,15         0      59 [pidfd:28]
telegraf 6230 telegraf    8u  a_inode               0,15         0      59 [pidfd]
telegraf 6230 telegraf    9u  a_inode               0,15         0      59 [pidfd:6145]
telegraf 6230 telegraf   10u  a_inode               0,15         0      59 [pidfd]
telegraf 6230 telegraf   11u  a_inode               0,15         0      59 [pidfd]
telegraf 6230 telegraf   12u  a_inode               0,15         0      59 [pidfd]
telegraf 6230 telegraf   13u  a_inode               0,15         0      59 [pidfd]
telegraf 6230 telegraf   14u  a_inode               0,15         0      59 [pidfd:6230]
telegraf 6230 telegraf   15u     IPv4             112375       0t0     TCP localhost:35278->localhost:8086 (ESTABLISHED)
```
</details>

<details>
<summary><b>LOKI Processes</b></summary>

```
COMMAND  PID USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
loki    6310 loki  cwd       DIR               0,48      4096 4998759 /
loki    6310 loki  rtd       DIR               0,48      4096 4998759 /
loki    6310 loki  txt       REG               0,48 102408344 4999824 /usr/bin/loki
loki    6310 loki  mem       REG                8,1           4999824 /usr/bin/loki (path dev=0,48)
loki    6310 loki    0r      CHR                1,3       0t0      47 /dev/null
loki    6310 loki    1u     unix 0xffff9bd6513af700       0t0  115772 type=STREAM (CONNECTED)
loki    6310 loki    2u     unix 0xffff9bd6513af700       0t0  115772 type=STREAM (CONNECTED)
loki    6310 loki    3u     unix 0xffff9bd651548cc0       0t0  114738 @80938 type=DGRAM (UNCONNECTED)
loki    6310 loki    4u  a_inode               0,15         0      59 [eventpoll:3,5,6,7,8,9,12,13,14,15,16,17,18,19,20,21,22,25,26,27,28]
loki    6310 loki    5u  a_inode               0,15         0      59 [eventfd:14]
loki    6310 loki    6u     IPv4             114856       0t0     UDP localhost:55310->localhost:6831 
loki    6310 loki    7u     unix 0xffff9bd65154a200       0t0  114740 type=DGRAM (CONNECTED)
loki    6310 loki    8u     IPv6             114863       0t0     TCP *:3100 (LISTEN)
loki    6310 loki    9u     IPv6             114864       0t0     TCP *:9095 (LISTEN)
loki    6310 loki   10w      REG                8,1         0    7096 /tmp/loki/tsdb-shipper-active/wal/filesystem_2024-05-30/1734725067/00000000
loki    6310 loki   11w      REG                8,1    169925    7101 /tmp/loki/wal/00000001
loki    6310 loki   12u     IPv4             113656       0t0     TCP localhost:56386->localhost:9095 (ESTABLISHED)
loki    6310 loki   13u     IPv6             113657       0t0     TCP localhost:9095->localhost:56386 (ESTABLISHED)
loki    6310 loki   14u     IPv4             116744       0t0     TCP localhost:56394->localhost:9095 (ESTABLISHED)
loki    6310 loki   15u     IPv6             115190       0t0     TCP localhost:9095->localhost:56394 (ESTABLISHED)
loki    6310 loki   16u     IPv6             117031       0t0     TCP localhost:3100->localhost:36918 (ESTABLISHED)
loki    6310 loki   17u     IPv4             116380       0t0     TCP localhost:56410->localhost:9095 (ESTABLISHED)
loki    6310 loki   18u     IPv6             116381       0t0     TCP localhost:9095->localhost:56410 (ESTABLISHED)
loki    6310 loki   19u     IPv4             117421       0t0     TCP localhost:56438->localhost:9095 (ESTABLISHED)
loki    6310 loki   20u     IPv6             117422       0t0     TCP localhost:9095->localhost:56438 (ESTABLISHED)
loki    6310 loki   21u     IPv4             120689       0t0     TCP localhost:37890->localhost:9095 (ESTABLISHED)
loki    6310 loki   22u     IPv6             119696       0t0     TCP localhost:9095->localhost:37890 (ESTABLISHED)
loki    6310 loki   23u  a_inode               0,15         0      59 [pidfd:6310]
loki    6310 loki   25u     IPv4             162306       0t0     TCP debian-instance:53038->debian-instance:9095 (ESTABLISHED)
loki    6310 loki   26u     IPv6             163012       0t0     TCP debian-instance:9095->debian-instance:53038 (ESTABLISHED)
loki    6310 loki   27u     IPv4             161310       0t0     TCP localhost:57050->localhost:9095 (ESTABLISHED)
loki    6310 loki   28u     IPv6             163842       0t0     TCP localhost:9095->localhost:57050 (ESTABLISHED)
```
</details>

<details>
<summary><b>ALLOY Processes</b></summary>

```
COMMAND  PID  USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
alloy   6397 alloy  cwd       DIR               0,48      4096 4999717 /var/lib/alloy
alloy   6397 alloy  rtd       DIR               0,48      4096 4998759 /
alloy   6397 alloy  txt       REG               0,48 303806752 4999840 /usr/bin/alloy
alloy   6397 alloy  mem       REG                8,1           4999840 /usr/bin/alloy (path dev=0,48)
alloy   6397 alloy  mem       REG                8,1           4998830 /var/log/journal/210fde3b3daa48d7a07704c9e990c5d5/system.journal (path dev=0,48)
alloy   6397 alloy  mem       REG                8,1           4487152 /usr/lib/x86_64-linux-gnu/libzstd.so.1.5.4 (path dev=0,48)
alloy   6397 alloy  mem       REG                8,1           4487075 /usr/lib/x86_64-linux-gnu/libgcrypt.so.20.4.1 (path dev=0,48)
alloy   6397 alloy  mem       REG                8,1           4487132 /usr/lib/x86_64-linux-gnu/libsystemd.so.0.35.0 (path dev=0,48)
alloy   6397 alloy  mem       REG                8,1           4487081 /usr/lib/x86_64-linux-gnu/libgpg-error.so.0.33.1 (path dev=0,48)
alloy   6397 alloy  mem       REG                8,1           4487087 /usr/lib/x86_64-linux-gnu/liblz4.so.1.9.4 (path dev=0,48)
alloy   6397 alloy  mem       REG                8,1           4487089 /usr/lib/x86_64-linux-gnu/liblzma.so.5.4.1 (path dev=0,48)
alloy   6397 alloy  mem       REG                8,1           4487056 /usr/lib/x86_64-linux-gnu/libcap.so.2.66 (path dev=0,48)
alloy   6397 alloy  mem       REG                8,1           4487051 /usr/lib/x86_64-linux-gnu/libc.so.6 (path dev=0,48)
alloy   6397 alloy  mem       REG                8,1           4487064 /usr/lib/x86_64-linux-gnu/libdl.so.2 (path dev=0,48)
alloy   6397 alloy  mem       REG                8,1           4487117 /usr/lib/x86_64-linux-gnu/libpthread.so.0 (path dev=0,48)
alloy   6397 alloy  mem       REG                8,1           4487033 /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2 (path dev=0,48)
alloy   6397 alloy    0r      CHR                1,3       0t0      47 /dev/null
alloy   6397 alloy    1u     unix 0xffff9bd583b80cc0       0t0  114164 type=STREAM (CONNECTED)
alloy   6397 alloy    2u     unix 0xffff9bd583b80cc0       0t0  114164 type=STREAM (CONNECTED)
alloy   6397 alloy    3u     IPv6             116759       0t0     TCP *:12345 (LISTEN)
alloy   6397 alloy    4u  a_inode               0,15         0      59 [eventpoll:3,5,9]
alloy   6397 alloy    5r     FIFO               0,14       0t0  113655 pipe
alloy   6397 alloy    6w     FIFO               0,14       0t0  113655 pipe
alloy   6397 alloy    7r  a_inode               0,15         0      59 inotify
alloy   6397 alloy    8r      REG               0,48   8388608 4998830 /var/log/journal/210fde3b3daa48d7a07704c9e990c5d5/system.journal
alloy   6397 alloy    9u     IPv4             114465       0t0     TCP localhost:36918->localhost:3100 (ESTABLISHED)
```
</details>

