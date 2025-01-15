# Test Results: 2025-01-15T15:57:17Z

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
Jan 15 15:54:26 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 15 15:54:28 debian-instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 15 15:54:28 debian-instance influxd-systemd-start.sh[2258]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 15 15:54:28 debian-instance influxd-systemd-start.sh[2257]: ts=2025-01-15T15:54:28.280282Z lvl=info msg="Welcome to InfluxDB" log_id=0u6fc0E0000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Jan 15 15:54:28 debian-instance influxd-systemd-start.sh[2257]: ts=2025-01-15T15:54:28.285030Z lvl=info msg="Resources opened" log_id=0u6fc0E0000 service=bolt path=/var/lib/influxdb/influxd.bolt
Jan 15 15:54:28 debian-instance influxd-systemd-start.sh[2257]: ts=2025-01-15T15:54:28.285120Z lvl=info msg="Resources opened" log_id=0u6fc0E0000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Jan 15 15:54:28 debian-instance influxd-systemd-start.sh[2257]: ts=2025-01-15T15:54:28.285814Z lvl=info msg="Bringing up metadata migrations" log_id=0u6fc0E0000 service="KV migrations" migration_count=20
Jan 15 15:54:28 debian-instance influxd-systemd-start.sh[2272]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 15 15:54:28 debian-instance influxd-systemd-start.sh[2257]: ts=2025-01-15T15:54:28.340654Z lvl=info msg="Bringing up metadata migrations" log_id=0u6fc0E0000 service="SQL migrations" migration_count=8
Jan 15 15:54:28 debian-instance influxd-systemd-start.sh[2283]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 15 15:54:28 debian-instance influxd-systemd-start.sh[2256]: InfluxDB API at http://0.0.0.0:8086/ready unavailable after 1 attempts...
Jan 15 15:54:28 debian-instance influxd-systemd-start.sh[2257]: ts=2025-01-15T15:54:28.379754Z lvl=info msg="Using data dir" log_id=0u6fc0E0000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Jan 15 15:54:28 debian-instance influxd-systemd-start.sh[2257]: ts=2025-01-15T15:54:28.379895Z lvl=info msg="Compaction settings" log_id=0u6fc0E0000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Jan 15 15:54:28 debian-instance influxd-systemd-start.sh[2257]: ts=2025-01-15T15:54:28.379914Z lvl=info msg="Open store (start)" log_id=0u6fc0E0000 service=storage-engine service=store op_name=tsdb_open op_event=start
Jan 15 15:54:28 debian-instance influxd-systemd-start.sh[2257]: ts=2025-01-15T15:54:28.379958Z lvl=info msg="Open store (end)" log_id=0u6fc0E0000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.045ms
Jan 15 15:54:28 debian-instance influxd-systemd-start.sh[2257]: ts=2025-01-15T15:54:28.380009Z lvl=info msg="Starting retention policy enforcement service" log_id=0u6fc0E0000 service=retention check_interval=30m
Jan 15 15:54:28 debian-instance influxd-systemd-start.sh[2257]: ts=2025-01-15T15:54:28.380020Z lvl=info msg="Starting precreation service" log_id=0u6fc0E0000 service=shard-precreation check_interval=10m advance_period=30m
Jan 15 15:54:28 debian-instance influxd-systemd-start.sh[2257]: ts=2025-01-15T15:54:28.380608Z lvl=info msg="Starting query controller" log_id=0u6fc0E0000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Jan 15 15:54:28 debian-instance influxd-systemd-start.sh[2257]: ts=2025-01-15T15:54:28.382664Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0u6fc0E0000 max_select_point=0 max_select_series=0 max_select_buckets=0
Jan 15 15:54:28 debian-instance influxd-systemd-start.sh[2257]: ts=2025-01-15T15:54:28.387803Z lvl=info msg=Listening log_id=0u6fc0E0000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Jan 15 15:54:29 debian-instance influxd-systemd-start.sh[2256]: InfluxDB started
Jan 15 15:54:29 debian-instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 15 15:54:51 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 15 15:54:51 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 15 15:55:16 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 15 15:55:16 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 15 15:55:16 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 15 15:55:16 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 15 15:56:04 debian-instance systemd[1]: Stopping influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 15 15:56:04 debian-instance systemd[1]: influxdb.service: Deactivated successfully.
Jan 15 15:56:04 debian-instance systemd[1]: Stopped influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 15 15:56:04 debian-instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 15 15:56:05 debian-instance influxd-systemd-start.sh[6100]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 15 15:56:05 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:56:05.069832Z lvl=info msg="Welcome to InfluxDB" log_id=0u6fhvJG000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Jan 15 15:56:05 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:56:05.071185Z lvl=info msg="Resources opened" log_id=0u6fhvJG000 service=bolt path=/var/lib/influxdb/influxd.bolt
Jan 15 15:56:05 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:56:05.071276Z lvl=info msg="Resources opened" log_id=0u6fhvJG000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Jan 15 15:56:05 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:56:05.074416Z lvl=info msg="Checking InfluxDB metadata for prior version." log_id=0u6fhvJG000 bolt_path=/var/lib/influxdb/influxd.bolt
Jan 15 15:56:05 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:56:05.074569Z lvl=info msg="Using data dir" log_id=0u6fhvJG000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Jan 15 15:56:05 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:56:05.074591Z lvl=info msg="Compaction settings" log_id=0u6fhvJG000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Jan 15 15:56:05 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:56:05.074601Z lvl=info msg="Open store (start)" log_id=0u6fhvJG000 service=storage-engine service=store op_name=tsdb_open op_event=start
Jan 15 15:56:05 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:56:05.074663Z lvl=info msg="Open store (end)" log_id=0u6fhvJG000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.063ms
Jan 15 15:56:05 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:56:05.074689Z lvl=info msg="Starting retention policy enforcement service" log_id=0u6fhvJG000 service=retention check_interval=30m
Jan 15 15:56:05 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:56:05.074699Z lvl=info msg="Starting precreation service" log_id=0u6fhvJG000 service=shard-precreation check_interval=10m advance_period=30m
Jan 15 15:56:05 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:56:05.075476Z lvl=info msg="Starting query controller" log_id=0u6fhvJG000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Jan 15 15:56:05 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:56:05.078811Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0u6fhvJG000 max_select_point=0 max_select_series=0 max_select_buckets=0
Jan 15 15:56:05 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:56:05.083955Z lvl=info msg=Listening log_id=0u6fhvJG000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Jan 15 15:56:05 debian-instance influxd-systemd-start.sh[6114]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 15 15:56:05 debian-instance influxd-systemd-start.sh[6125]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 15 15:56:05 debian-instance influxd-systemd-start.sh[6098]: InfluxDB started
Jan 15 15:56:05 debian-instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 15 15:56:06 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 15 15:56:15 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:56:15.782448Z lvl=info msg="index opened with 8 partitions" log_id=0u6fhvJG000 service=storage-engine index=tsi
Jan 15 15:56:15 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:56:15.782836Z lvl=info msg="loading changes (start)" log_id=0u6fhvJG000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/9fc57f81ed1e225d/autogen/1/fields.idxl op_event=start
Jan 15 15:56:15 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:56:15.782872Z lvl=info msg="loading changes (end)" log_id=0u6fhvJG000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/9fc57f81ed1e225d/autogen/1/fields.idxl op_event=end op_elapsed=0.045ms
Jan 15 15:56:15 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:56:15.783121Z lvl=info msg="Reindexing TSM data" log_id=0u6fhvJG000 service=storage-engine engine=tsm1 db_shard_id=1
Jan 15 15:56:15 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:56:15.783138Z lvl=info msg="Reindexing WAL data" log_id=0u6fhvJG000 service=storage-engine engine=tsm1 db_shard_id=1
Jan 15 15:56:15 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:56:15.796512Z lvl=info msg="saving field index changes (start)" log_id=0u6fhvJG000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 15 15:56:15 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:56:15.798190Z lvl=info msg="saving field index changes (end)" log_id=0u6fhvJG000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=1.696ms
Jan 15 15:56:25 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:56:25.767956Z lvl=info msg="saving field index changes (start)" log_id=0u6fhvJG000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 15 15:56:25 debian-instance influxd-systemd-start.sh[6099]: ts=2025-01-15T15:56:25.768661Z lvl=info msg="saving field index changes (end)" log_id=0u6fhvJG000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.711ms
Jan 15 15:56:28 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 15 15:56:28 debian-instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring:
```
</details>

<details>
<summary><b>TELEGRAF Logs</b></summary>

```
Jan 15 15:54:51 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 15 15:54:51 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 15 15:55:16 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 15 15:55:16 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 15 15:55:16 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 15 15:55:16 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 15 15:56:05 debian-instance systemd[1]: Starting telegraf.service - Telegraf...
Jan 15 15:56:05 debian-instance telegraf[6184]: 2025-01-15T15:56:05Z I! Loading config: /etc/telegraf/telegraf.conf
Jan 15 15:56:05 debian-instance telegraf[6184]: 2025-01-15T15:56:05Z I! Loading config: /etc/telegraf/telegraf.d/inputs.conf
Jan 15 15:56:05 debian-instance telegraf[6184]: 2025-01-15T15:56:05Z I! Loading config: /etc/telegraf/telegraf.d/output-localhost.conf
Jan 15 15:56:05 debian-instance telegraf[6184]: 2025-01-15T15:56:05Z I! Starting Telegraf 1.33.1 brought to you by InfluxData the makers of InfluxDB
Jan 15 15:56:05 debian-instance telegraf[6184]: 2025-01-15T15:56:05Z I! Available plugins: 236 inputs, 9 aggregators, 33 processors, 26 parsers, 63 outputs, 6 secret-stores
Jan 15 15:56:05 debian-instance telegraf[6184]: 2025-01-15T15:56:05Z I! Loaded inputs: cpu (2x) disk (2x) diskio (2x) interrupts kernel (2x) linux_sysctl_fs mem (2x) net netstat nstat processes (2x) swap (2x) system (2x)
Jan 15 15:56:05 debian-instance telegraf[6184]: 2025-01-15T15:56:05Z I! Loaded aggregators:
Jan 15 15:56:05 debian-instance telegraf[6184]: 2025-01-15T15:56:05Z I! Loaded processors:
Jan 15 15:56:05 debian-instance telegraf[6184]: 2025-01-15T15:56:05Z I! Loaded secretstores:
Jan 15 15:56:05 debian-instance telegraf[6184]: 2025-01-15T15:56:05Z I! Loaded outputs: influxdb_v2
Jan 15 15:56:05 debian-instance telegraf[6184]: 2025-01-15T15:56:05Z I! Tags enabled: host=debian-instance
Jan 15 15:56:05 debian-instance telegraf[6184]: 2025-01-15T15:56:05Z I! [agent] Config: Interval:10s, Quiet:false, Hostname:"debian-instance", Flush Interval:10s
Jan 15 15:56:05 debian-instance telegraf[6184]: 2025-01-15T15:56:05Z W! [agent] The default value of 'skip_processors_after_aggregators' will change to 'true' with Telegraf v1.40.0! If you need the current default behavior, please explicitly set the option to 'false'!
Jan 15 15:56:05 debian-instance telegraf[6184]: 2025-01-15T15:56:05Z W! DeprecationWarning: Value "false" for option "ignore_protocol_stats" of plugin "inputs.net" deprecated since version 1.27.3 and will be removed in 1.36.0: use the 'inputs.nstat' plugin instead for protocol stats
Jan 15 15:56:05 debian-instance systemd[1]: Started telegraf.service - Telegraf.
Jan 15 15:56:06 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 15 15:56:10 debian-instance telegraf[6184]: 2025-01-15T15:56:10Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Jan 15 15:56:10 debian-instance telegraf[6184]: 2025-01-15T15:56:10Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Jan 15 15:56:10 debian-instance telegraf[6184]: 2025-01-15T15:56:10Z W! [inputs.diskio] Unable to gather disk name for "sdb14": error reading /dev/.udev/db/block:sdb14: stat /dev/.udev/db/block:sdb14: no such file or directory
Jan 15 15:56:10 debian-instance telegraf[6184]: 2025-01-15T15:56:10Z W! [inputs.diskio] Unable to gather disk name for "sdb15": error reading /dev/.udev/db/block:sdb15: stat /dev/.udev/db/block:sdb15: no such file or directory
Jan 15 15:56:10 debian-instance telegraf[6184]: 2025-01-15T15:56:10Z W! [inputs.diskio] Unable to gather disk name for "sdb16": error reading /dev/.udev/db/block:sdb16: stat /dev/.udev/db/block:sdb16: no such file or directory
Jan 15 15:56:10 debian-instance telegraf[6184]: 2025-01-15T15:56:10Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Jan 15 15:56:10 debian-instance telegraf[6184]: 2025-01-15T15:56:10Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Jan 15 15:56:10 debian-instance telegraf[6184]: 2025-01-15T15:56:10Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Jan 15 15:56:10 debian-instance telegraf[6184]: 2025-01-15T15:56:10Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Jan 15 15:56:10 debian-instance telegraf[6184]: 2025-01-15T15:56:10Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Jan 15 15:56:10 debian-instance telegraf[6184]: 2025-01-15T15:56:10Z W! [inputs.diskio] Unable to gather disk name for "sdb14": error reading /dev/.udev/db/block:sdb14: stat /dev/.udev/db/block:sdb14: no such file or directory
Jan 15 15:56:10 debian-instance telegraf[6184]: 2025-01-15T15:56:10Z W! [inputs.diskio] Unable to gather disk name for "sdb15": error reading /dev/.udev/db/block:sdb15: stat /dev/.udev/db/block:sdb15: no such file or directory
Jan 15 15:56:10 debian-instance telegraf[6184]: 2025-01-15T15:56:10Z W! [inputs.diskio] Unable to gather disk name for "sdb16": error reading /dev/.udev/db/block:sdb16: stat /dev/.udev/db/block:sdb16: no such file or directory
Jan 15 15:56:10 debian-instance telegraf[6184]: 2025-01-15T15:56:10Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Jan 15 15:56:10 debian-instance telegraf[6184]: 2025-01-15T15:56:10Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Jan 15 15:56:10 debian-instance telegraf[6184]: 2025-01-15T15:56:10Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Jan 15 15:56:28 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 15 15:56:28 debian-instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
```
</details>

<details>
<summary><b>LOKI Logs</b></summary>

```
Jan 15 15:55:16 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:55:16 debian-instance loki[5184]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:55:16 debian-instance loki[5184]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:55:16 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:55:16 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:55:18 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 1.
Jan 15 15:55:18 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:55:18 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:55:18 debian-instance loki[5209]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:55:18 debian-instance loki[5209]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:55:18 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:55:18 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:55:21 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 2.
Jan 15 15:55:21 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:55:21 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:55:21 debian-instance loki[5216]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:55:21 debian-instance loki[5216]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:55:21 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:55:21 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:55:23 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 3.
Jan 15 15:55:23 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:55:23 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:55:23 debian-instance loki[5224]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:55:23 debian-instance loki[5224]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:55:23 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:55:23 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:55:25 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 4.
Jan 15 15:55:25 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:55:25 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:55:25 debian-instance loki[5232]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:55:25 debian-instance loki[5232]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:55:25 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:55:25 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:55:27 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 5.
Jan 15 15:55:27 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:55:27 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:55:27 debian-instance loki[5239]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:55:27 debian-instance loki[5239]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:55:27 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:55:27 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:55:30 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 6.
Jan 15 15:55:30 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:55:30 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:55:30 debian-instance loki[5246]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:55:30 debian-instance loki[5246]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:55:30 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:55:30 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:55:32 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 7.
Jan 15 15:55:32 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:55:32 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:55:32 debian-instance loki[5253]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:55:32 debian-instance loki[5253]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:55:32 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:55:32 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:55:34 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 8.
Jan 15 15:55:34 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:55:34 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:55:34 debian-instance loki[5261]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:55:34 debian-instance loki[5261]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:55:34 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:55:34 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:55:36 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 9.
Jan 15 15:55:36 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:55:36 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:55:36 debian-instance loki[5269]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:55:36 debian-instance loki[5269]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:55:36 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:55:36 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:55:39 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 10.
Jan 15 15:55:39 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:55:39 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:55:39 debian-instance loki[5278]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:55:39 debian-instance loki[5278]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:55:39 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:55:39 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:55:41 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 11.
Jan 15 15:55:41 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:55:41 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:55:41 debian-instance loki[5285]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:55:41 debian-instance loki[5285]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:55:41 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:55:41 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:55:43 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 12.
Jan 15 15:55:43 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:55:43 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:55:43 debian-instance loki[5293]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:55:43 debian-instance loki[5293]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:55:43 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:55:43 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:55:45 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 13.
Jan 15 15:55:45 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:55:45 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:55:45 debian-instance loki[5300]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 15 15:55:45 debian-instance loki[5300]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 15 15:55:45 debian-instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 15 15:55:45 debian-instance systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 15 15:55:48 debian-instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 14.
Jan 15 15:55:48 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:55:48 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.127406248Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.127636959Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.13005109Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.134141164Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.603µs distinct_users_len=0 distinct_users=
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.134116524Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.13417134Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.134577349Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.134612164Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.134641208Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.137755434Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.138851626Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.143278936Z caller=module_service.go:82 msg=starting module=server
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.143294559Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.143352707Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.143354137Z caller=module_service.go:82 msg=starting module=memberlist-kv
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.14337699Z caller=module_service.go:82 msg=starting module=ring
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.143386567Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.143404124Z caller=module_service.go:82 msg=starting module=store
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.143463191Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.143458973Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.14348787Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=scheduler
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.143496356Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.143530657Z caller=module_service.go:82 msg=starting module=ingester-querier
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.143549592Z caller=module_service.go:82 msg=starting module=analytics
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.143645825Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.143662236Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.143685536Z caller=module_service.go:82 msg=starting module=ingester
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.143704395Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.143705564Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.143747375Z caller=module_service.go:82 msg=starting module=ruler
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.143759093Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.143762674Z caller=ruler.go:533 msg="ruler up and running"
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.143764904Z caller=module_service.go:82 msg=starting module=distributor
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.143798587Z caller=module_service.go:82 msg=starting module=compactor
Jan 15 15:55:48 debian-instance loki[5553]: level=error ts=2025-01-15T15:55:48.143802675Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.143850688Z caller=ring.go:316 component=distributor msg="ring doesn't exist in KV store yet"
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.143850284Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=debian-instance ring=distributor
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.14386933Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=compactor
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.143876513Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.143909955Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.143931346Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=228.747µs errors=false
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.143941164Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.144027445Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.144036231Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.14407831Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.144179229Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=476.35µs errors=false
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.144193926Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.14420153Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=498.481µs
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.144266502Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.144275388Z caller=wal.go:156 msg=started component=wal
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.144293973Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.144343345Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.144371602Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=20.406258353s
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.28866469Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.343975412Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.344063312Z caller=module_service.go:82 msg=starting module=query-scheduler
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.344195172Z caller=module_service.go:82 msg=starting module=querier
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.344193329Z caller=module_service.go:82 msg=starting module=query-frontend
Jan 15 15:55:48 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:48.344261667Z caller=loki.go:542 msg="Loki started" startup_time=228.990696ms
Jan 15 15:55:51 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:51.344533588Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Jan 15 15:55:51 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:51.344553171Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Jan 15 15:55:53 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:53.289032209Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Jan 15 15:55:53 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:53.289094335Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Jan 15 15:55:58 debian-instance loki[5553]: level=info ts=2025-01-15T15:55:58.344547982Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Jan 15 15:56:06 debian-instance systemd[1]: Stopping loki.service - Loki service...
Jan 15 15:56:06 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.446092704Z caller=signals.go:62 msg="=== received SIGINT/SIGTERM ===\n*** exiting"
Jan 15 15:56:06 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.446268161Z caller=manager.go:267 msg="stopping user managers"
Jan 15 15:56:06 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.446280515Z caller=manager.go:281 msg="all user managers stopped"
Jan 15 15:56:06 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.446287417Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 15 15:56:06 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.446310721Z caller=module_service.go:120 msg="module stopped" module=ruler
Jan 15 15:56:06 debian-instance loki[5553]: level=error ts=2025-01-15T15:56:06.446560718Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 15 15:56:06 debian-instance loki[5553]: level=error ts=2025-01-15T15:56:06.446589752Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 15 15:56:06 debian-instance loki[5553]: level=error ts=2025-01-15T15:56:06.446603278Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 15 15:56:06 debian-instance loki[5553]: level=error ts=2025-01-15T15:56:06.446623796Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 15 15:56:06 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.446656557Z caller=compactor.go:475 msg="compactor exiting"
Jan 15 15:56:06 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.446672627Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=compactor
Jan 15 15:56:06 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.446787051Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=compactor
Jan 15 15:56:06 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.446820704Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=compactor
Jan 15 15:56:06 debian-instance loki[5553]: level=error ts=2025-01-15T15:56:06.446833628Z caller=compactor.go:534 msg="failed to run compaction" err="context canceled"
Jan 15 15:56:06 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.446841042Z caller=compactor.go:592 msg="compactor started"
Jan 15 15:56:06 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.446899701Z caller=module_service.go:120 msg="module stopped" module=compactor
Jan 15 15:56:06 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.446913137Z caller=basic_lifecycler.go:240 component=distributor msg="ring lifecycler is shutting down" ring=distributor
Jan 15 15:56:06 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.446913804Z caller=wal.go:144 msg=stopped component=wal
Jan 15 15:56:06 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.446925817Z caller=lifecycler.go:594 component=ingester msg="lifecycler loop() exited gracefully" ring=ingester
Jan 15 15:56:06 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.446939282Z caller=lifecycler.go:977 component=ingester msg="changing instance state from" old_state=ACTIVE new_state=LEAVING ring=ingester
Jan 15 15:56:06 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.447163074Z caller=lifecycler.go:1056 component=ingester msg="transfers are disabled"
Jan 15 15:56:06 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.447172371Z caller=lifecycler.go:1073 component=ingester msg="lifecycler entering final sleep before shutdown" final_sleep=0s
Jan 15 15:56:06 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.447232884Z caller=lifecycler.go:646 component=ingester msg="instance removed from the KV store" ring=ingester
Jan 15 15:56:06 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.447335292Z caller=basic_lifecycler.go:405 component=distributor msg="unregistering instance from ring" ring=distributor
Jan 15 15:56:06 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.447368704Z caller=basic_lifecycler.go:280 component=distributor msg="instance removed from the ring" ring=distributor
Jan 15 15:56:06 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.447405553Z caller=module_service.go:120 msg="module stopped" module=distributor
Jan 15 15:56:06 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.447466527Z caller=module_service.go:120 msg="module stopped" module=ingester
Jan 15 15:56:06 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.447946989Z caller=module_service.go:120 msg="module stopped" module=querier
Jan 15 15:56:06 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.448011626Z caller=module_service.go:120 msg="module stopped" module=ingester-querier
Jan 15 15:56:06 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.448304898Z caller=table_manager.go:77 index-store=tsdb-2024-05-30 msg="stopping table manager"
Jan 15 15:56:06 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.448326788Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 15 15:56:06 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.448347397Z caller=module_service.go:120 msg="module stopped" module=store
Jan 15 15:56:07 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.946790055Z caller=module_service.go:120 msg="module stopped" module=query-frontend
Jan 15 15:56:07 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.946859585Z caller=module_service.go:120 msg="module stopped" module=query-frontend-tripperware
Jan 15 15:56:07 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.946894136Z caller=module_service.go:120 msg="module stopped" module=query-scheduler
Jan 15 15:56:07 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.946951677Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=scheduler
Jan 15 15:56:07 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.946959869Z caller=module_service.go:120 msg="module stopped" module=cache-generation-loader
Jan 15 15:56:07 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.947071081Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=scheduler
Jan 15 15:56:07 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.947139936Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=scheduler
Jan 15 15:56:07 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:06.947156587Z caller=module_service.go:120 msg="module stopped" module=query-scheduler-ring
Jan 15 15:56:28 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:28.149123969Z caller=module_service.go:120 msg="module stopped" module=analytics
Jan 15 15:56:28 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:28.155291005Z caller=module_service.go:120 msg="module stopped" module=ring
Jan 15 15:56:28 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:28.155327634Z caller=module_service.go:120 msg="module stopped" module=memberlist-kv
Jan 15 15:56:28 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:28.15575366Z caller=modules.go:1917 msg="server stopped"
Jan 15 15:56:28 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:28.155767806Z caller=module_service.go:120 msg="module stopped" module=server
Jan 15 15:56:28 debian-instance loki[5553]: level=info ts=2025-01-15T15:56:28.15578049Z caller=loki.go:542 msg="Loki stopped" running_time=40.04050985s
Jan 15 15:56:28 debian-instance systemd[1]: loki.service: Deactivated successfully.
Jan 15 15:56:28 debian-instance systemd[1]: Stopped loki.service - Loki service.
Jan 15 15:56:28 debian-instance systemd[1]: Started loki.service - Loki service.
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.218185376Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.218218538Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.219975517Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.224188649Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.904µs distinct_users_len=0 distinct_users=
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.224224115Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.224240178Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.22450477Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.224554543Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.224589057Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.226931994Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.228460911Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.231629655Z caller=module_service.go:82 msg=starting module=server
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.231718898Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.231922639Z caller=module_service.go:82 msg=starting module=memberlist-kv
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.231948447Z caller=module_service.go:82 msg=starting module=ring
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.232017606Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.232042402Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.232102896Z caller=module_service.go:82 msg=starting module=store
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.232112754Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.232147178Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.232161716Z caller=module_service.go:82 msg=starting module=ingester-querier
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.232176954Z caller=module_service.go:82 msg=starting module=analytics
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.23219609Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=scheduler
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.232203213Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.232298966Z caller=module_service.go:82 msg=starting module=compactor
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.23234584Z caller=module_service.go:82 msg=starting module=distributor
Jan 15 15:56:28 debian-instance loki[6267]: level=error ts=2025-01-15T15:56:28.232364705Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.232368806Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.232386576Z caller=module_service.go:82 msg=starting module=ingester
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.232396594Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.232432281Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.232433807Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=debian-instance ring=compactor
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.232441512Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.232468288Z caller=module_service.go:82 msg=starting module=ruler
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.232481453Z caller=ruler.go:533 msg="ruler up and running"
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.232558968Z caller=ring.go:316 component=distributor msg="ring doesn't exist in KV store yet"
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.232593723Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=198.311µs errors=false
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.232601467Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.232619454Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=debian-instance ring=distributor
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.232736479Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.2327474Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.232794738Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.232792778Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.23280457Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.232798846Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=402.963µs errors=false
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.23281187Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.232819104Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=422.961µs
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.232869932Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.232876591Z caller=wal.go:156 msg=started component=wal
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.233588856Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=10.8374202s
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.233598694Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.233633098Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.233681959Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.366545429Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.366622479Z caller=module_service.go:82 msg=starting module=query-scheduler
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.366738436Z caller=module_service.go:82 msg=starting module=query-frontend
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.366750472Z caller=module_service.go:82 msg=starting module=querier
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.415740374Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Jan 15 15:56:28 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:28.415798833Z caller=loki.go:542 msg="Loki started" startup_time=209.296716ms
Jan 15 15:56:31 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:31.36748906Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Jan 15 15:56:31 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:31.367507344Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Jan 15 15:56:33 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:33.416121745Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Jan 15 15:56:33 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:33.416176297Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Jan 15 15:56:38 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:38.36702356Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Jan 15 15:56:58 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:58.23370525Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Jan 15 15:56:58 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:58.233729274Z caller=recalculate_owned_streams.go:63 msg="detected ring changes, re-evaluating streams ownership"
Jan 15 15:56:58 debian-instance loki[6267]: level=info ts=2025-01-15T15:56:58.233740405Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Jan 15 15:57:22 debian-instance loki[6267]: level=info ts=2025-01-15T15:57:22.223638496Z caller=roundtrip.go:359 org_id=fake traceID=25327baba16dd61d msg="executing query" type=range query="{job=\"loki.source.journal.read\"}" start=2025-01-15T15:52:22.222431049Z end=2025-01-15T15:57:22.222431049Z start_delta=5m0.001205353s end_delta=1.205493ms length=5m0s step=1000 query_hash=1494052604
Jan 15 15:57:22 debian-instance loki[6267]: level=info ts=2025-01-15T15:57:22.224406761Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=false table=index_20103 wait_for_lock=741ns
Jan 15 15:57:22 debian-instance loki[6267]: level=info ts=2025-01-15T15:57:22.224430857Z caller=table_manager.go:204 index-store=tsdb-2024-05-30 msg="downloading all files for table" table=index_20103
Jan 15 15:57:22 debian-instance loki[6267]: ts=2025-01-15T15:57:22.224718801Z caller=spanlogger.go:111 table-name=index_20103 user=fake caller=log.go:168 level=info msg="init index set" duration=92.182µs success=true
Jan 15 15:57:22 debian-instance loki[6267]: ts=2025-01-15T15:57:22.224717472Z caller=spanlogger.go:111 table-name=index_20103 user-id=fake user=fake caller=log.go:168 level=info msg="init index set" duration=100.688µs success=true
Jan 15 15:57:22 debian-instance loki[6267]: ts=2025-01-15T15:57:22.224737546Z caller=spanlogger.go:111 table-name=index_20103 user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=92.182µs
Jan 15 15:57:22 debian-instance loki[6267]: ts=2025-01-15T15:57:22.224750501Z caller=spanlogger.go:111 table-name=index_20103 user-id=fake user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=100.688µs
Jan 15 15:57:22 debian-instance loki[6267]: level=info ts=2025-01-15T15:57:22.22501617Z caller=metrics.go:409 org_id=fake traceID=25327baba16dd61d latency=fast query_type=stats start=2025-01-15T15:51:52Z end=2025-01-15T15:57:22Z start_delta=5m30.225014247s end_delta=225.014457ms length=5m30s duration=669.32µs status=200 query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 total_entries=1
Jan 15 15:57:22 debian-instance loki[6267]: level=info ts=2025-01-15T15:57:22.226574429Z caller=engine.go:263 component=querier org_id=fake traceID=25327baba16dd61d msg="executing query" query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 type=range length=5m0s step=1s
Jan 15 15:57:22 debian-instance loki[6267]: level=info ts=2025-01-15T15:57:22.228665039Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20103 wait_for_lock=892ns
Jan 15 15:57:22 debian-instance loki[6267]: level=info ts=2025-01-15T15:57:22.22900993Z caller=metrics.go:237 component=querier org_id=fake traceID=25327baba16dd61d latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.006564755s end_delta=6.564915ms step=1s duration=2.369067ms status=200 limit=2 returned_lines=2 throughput=55MB total_bytes=130kB total_bytes_structured_metadata=9.9kB lines_per_second=523834 total_lines=1241 post_filter_lines=1241 total_entries=2 store_chunks_download_time=0s queue_time=54.322µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=136.074µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=130kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1241 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 15 15:57:22 debian-instance loki[6267]: level=info ts=2025-01-15T15:57:22.230121858Z caller=metrics.go:237 component=frontend org_id=fake traceID=25327baba16dd61d latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.007682113s end_delta=7.682243ms step=1s duration=6.350484ms status=200 limit=2 returned_lines=0 throughput=20MB total_bytes=130kB total_bytes_structured_metadata=9.9kB lines_per_second=195418 total_lines=1241 post_filter_lines=1241 total_entries=2 store_chunks_download_time=0s queue_time=54µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=136.074µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=130kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1241 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 15 15:57:23 debian-instance loki[6267]: level=info ts=2025-01-15T15:57:23.046892865Z caller=roundtrip.go:359 org_id=fake traceID=254f20a9865deb08 msg="executing query" type=range query="{job=~\"loki.*|systemd-journal|alloy.*\"}" start=2025-01-15T15:52:22Z end=2025-01-15T15:57:23.045828636Z start_delta=5m1.046889749s end_delta=1.061344ms length=5m1.045828636s step=1000 query_hash=678938088
Jan 15 15:57:23 debian-instance loki[6267]: level=info ts=2025-01-15T15:57:23.047738014Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20103 wait_for_lock=1.663µs
Jan 15 15:57:23 debian-instance loki[6267]: level=info ts=2025-01-15T15:57:23.048082682Z caller=metrics.go:409 org_id=fake traceID=254f20a9865deb08 latency=fast query_type=stats start=2025-01-15T15:51:52Z end=2025-01-15T15:57:23Z start_delta=5m31.048080688s end_delta=48.080919ms length=5m31s duration=566.462µs status=200 query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 total_entries=1
Jan 15 15:57:23 debian-instance loki[6267]: level=info ts=2025-01-15T15:57:23.048872825Z caller=engine.go:263 component=querier org_id=fake traceID=254f20a9865deb08 msg="executing query" query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 type=range length=5m1.045828636s step=1s
Jan 15 15:57:23 debian-instance loki[6267]: level=info ts=2025-01-15T15:57:23.05065524Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20103 wait_for_lock=952ns
Jan 15 15:57:23 debian-instance loki[6267]: level=info ts=2025-01-15T15:57:23.050933209Z caller=metrics.go:237 component=querier org_id=fake traceID=254f20a9865deb08 latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m1.045828636s start_delta=5m1.050921527s end_delta=5.093032ms step=1s duration=2.014418ms status=200 limit=10 returned_lines=10 throughput=65MB total_bytes=130kB total_bytes_structured_metadata=9.9kB lines_per_second=616058 total_lines=1241 post_filter_lines=1241 total_entries=10 store_chunks_download_time=0s queue_time=30.116µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=106.045µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=130kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1241 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 15 15:57:23 debian-instance loki[6267]: level=info ts=2025-01-15T15:57:23.051557215Z caller=metrics.go:237 component=frontend org_id=fake traceID=254f20a9865deb08 latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m1.045828636s start_delta=5m1.051542308s end_delta=5.713822ms step=1s duration=4.476249ms status=200 limit=10 returned_lines=0 throughput=29MB total_bytes=130kB total_bytes_structured_metadata=9.9kB lines_per_second=277241 total_lines=1241 post_filter_lines=1241 total_entries=10 store_chunks_download_time=0s queue_time=30µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=106.045µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=17 ingester_requests=1 ingester_chunk_head_bytes=130kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1241 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
```
</details>

<details>
<summary><b>ALLOY Logs</b></summary>

```
Jan 15 15:56:29 debian-instance systemd[1]: Started alloy.service - Vendor-agnostic OpenTelemetry Collector distribution with programmable pipelines.
Jan 15 15:56:29 debian-instance alloy[6355]: ts=2025-01-15T15:56:29.139259723Z level=info "boringcrypto enabled"=false
Jan 15 15:56:29 debian-instance alloy[6355]: ts=2025-01-15T15:56:29.135911874Z level=info source=/go/pkg/mod/github.com/!kim!machine!gun/automemlimit@v0.6.0/memlimit/memlimit.go:170 msg="memory is not limited, skipping: %v" package=github.com/KimMachineGun/automemlimit/memlimit !BADKEY="memory is not limited"
Jan 15 15:56:29 debian-instance alloy[6355]: ts=2025-01-15T15:56:29.139323612Z level=info msg="no peer discovery configured: both join and discover peers are empty" service=cluster
Jan 15 15:56:29 debian-instance alloy[6355]: ts=2025-01-15T15:56:29.139332058Z level=info msg="starting complete graph evaluation" controller_path=/ controller_id="" trace_id=0baac32b6e5057649e1194725fcca7bb
Jan 15 15:56:29 debian-instance alloy[6355]: ts=2025-01-15T15:56:29.139343499Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=0baac32b6e5057649e1194725fcca7bb node_id=otel duration=2.525µs
Jan 15 15:56:29 debian-instance alloy[6355]: ts=2025-01-15T15:56:29.139352176Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=0baac32b6e5057649e1194725fcca7bb node_id=labelstore duration=5.44µs
Jan 15 15:56:29 debian-instance alloy[6355]: ts=2025-01-15T15:56:29.13935996Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=0baac32b6e5057649e1194725fcca7bb node_id=loki.write.localhost duration=692.337µs
Jan 15 15:56:29 debian-instance alloy[6355]: ts=2025-01-15T15:56:29.139368506Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=0baac32b6e5057649e1194725fcca7bb node_id=loki.relabel.journal duration=183.052µs
Jan 15 15:56:29 debian-instance alloy[6355]: ts=2025-01-15T15:56:29.139377423Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=0baac32b6e5057649e1194725fcca7bb node_id=loki.source.journal.read duration=1.561488ms
Jan 15 15:56:29 debian-instance alloy[6355]: ts=2025-01-15T15:56:29.139386089Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=0baac32b6e5057649e1194725fcca7bb node_id=tracing duration=12.043µs
Jan 15 15:56:29 debian-instance alloy[6355]: ts=2025-01-15T15:56:29.139395787Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=0baac32b6e5057649e1194725fcca7bb node_id=logging duration=155.581µs
Jan 15 15:56:29 debian-instance alloy[6355]: ts=2025-01-15T15:56:29.13945078Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=0baac32b6e5057649e1194725fcca7bb node_id=remotecfg duration=41.818µs
Jan 15 15:56:29 debian-instance alloy[6355]: ts=2025-01-15T15:56:29.139478883Z level=info msg="applying non-TLS config to HTTP server" service=http
Jan 15 15:56:29 debian-instance alloy[6355]: ts=2025-01-15T15:56:29.139487829Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=0baac32b6e5057649e1194725fcca7bb node_id=http duration=19.657µs
Jan 15 15:56:29 debian-instance alloy[6355]: ts=2025-01-15T15:56:29.139505472Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=0baac32b6e5057649e1194725fcca7bb node_id=cluster duration=5.05µs
Jan 15 15:56:29 debian-instance alloy[6355]: ts=2025-01-15T15:56:29.139530629Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=0baac32b6e5057649e1194725fcca7bb node_id=livedebugging duration=12.363µs
Jan 15 15:56:29 debian-instance alloy[6355]: ts=2025-01-15T15:56:29.139549244Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=0baac32b6e5057649e1194725fcca7bb node_id=ui duration=4.829µs
Jan 15 15:56:29 debian-instance alloy[6355]: ts=2025-01-15T15:56:29.139561136Z level=info msg="finished complete graph evaluation" controller_path=/ controller_id="" trace_id=0baac32b6e5057649e1194725fcca7bb duration=2.858554ms
Jan 15 15:56:29 debian-instance alloy[6355]: ts=2025-01-15T15:56:29.140034831Z level=info msg="scheduling loaded components and services"
Jan 15 15:56:29 debian-instance alloy[6355]: ts=2025-01-15T15:56:29.140449586Z level=info msg="starting cluster node" service=cluster peers_count=0 peers="" advertise_addr=127.0.0.1:12345
Jan 15 15:56:29 debian-instance alloy[6355]: ts=2025-01-15T15:56:29.140702028Z level=info msg="peers changed" service=cluster peers_count=1 peers=debian-instance
Jan 15 15:56:29 debian-instance alloy[6355]: ts=2025-01-15T15:56:29.140820957Z level=info msg="now listening for http traffic" service=http addr=0.0.0.0:12345
```
</details>


## Process Information

<details>
<summary><b>INFLUXD Processes</b></summary>

```
COMMAND  PID     USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
influxd 6099 influxdb  cwd       DIR               0,49      4096 5004599 /
influxd 6099 influxdb  rtd       DIR               0,49      4096 5004599 /
influxd 6099 influxdb  txt       REG               0,49 121321064 5005684 /usr/bin/influxd
influxd 6099 influxdb  mem       REG               0,49   4194304 5005901 /var/lib/influxdb/engine/data/9fc57f81ed1e225d/_series/07/0000
influxd 6099 influxdb  mem       REG               0,49   4194304 5005891 /var/lib/influxdb/engine/data/9fc57f81ed1e225d/_series/06/0000
influxd 6099 influxdb  mem       REG               0,49   4194304 5005888 /var/lib/influxdb/engine/data/9fc57f81ed1e225d/_series/05/0000
influxd 6099 influxdb  mem       REG               0,49   4194304 5005886 /var/lib/influxdb/engine/data/9fc57f81ed1e225d/_series/04/0000
influxd 6099 influxdb  mem       REG               0,49   4194304 5005884 /var/lib/influxdb/engine/data/9fc57f81ed1e225d/_series/03/0000
influxd 6099 influxdb  mem       REG               0,49   4194304 5005882 /var/lib/influxdb/engine/data/9fc57f81ed1e225d/_series/02/0000
influxd 6099 influxdb  mem       REG               0,49   4194304 5005880 /var/lib/influxdb/engine/data/9fc57f81ed1e225d/_series/01/0000
influxd 6099 influxdb  mem       REG               0,49   4194304 5005878 /var/lib/influxdb/engine/data/9fc57f81ed1e225d/_series/00/0000
influxd 6099 influxdb  mem-W     REG               0,49    131072 5005734 /var/lib/influxdb/influxd.bolt
influxd 6099 influxdb    0r      CHR                1,3       0t0      56 /dev/null
influxd 6099 influxdb    1u     unix 0xffff8ee1aca0c800       0t0   93994 type=STREAM (CONNECTED)
influxd 6099 influxdb    2u     unix 0xffff8ee1aca0c800       0t0   93994 type=STREAM (CONNECTED)
influxd 6099 influxdb    3uW     REG               0,49    131072 5005734 /var/lib/influxdb/influxd.bolt
influxd 6099 influxdb    4u  a_inode               0,15         0    2081 [eventpoll:5,8,9]
influxd 6099 influxdb    5r     FIFO               0,14       0t0   95236 pipe
influxd 6099 influxdb    6w     FIFO               0,14       0t0   95236 pipe
influxd 6099 influxdb    7u      REG               0,49    122880 5005736 /var/lib/influxdb/influxd.sqlite
influxd 6099 influxdb    8u     IPv6              94653       0t0     TCP *:8086 (LISTEN)
influxd 6099 influxdb    9u     IPv6              99598       0t0     TCP localhost:8086->localhost:58842 (ESTABLISHED)
influxd 6099 influxdb   10w      REG               0,49   4194304 5005878 /var/lib/influxdb/engine/data/9fc57f81ed1e225d/_series/00/0000
influxd 6099 influxdb   11w      REG               0,49   4194304 5005880 /var/lib/influxdb/engine/data/9fc57f81ed1e225d/_series/01/0000
influxd 6099 influxdb   12w      REG               0,49   4194304 5005882 /var/lib/influxdb/engine/data/9fc57f81ed1e225d/_series/02/0000
influxd 6099 influxdb   13w      REG               0,49   4194304 5005884 /var/lib/influxdb/engine/data/9fc57f81ed1e225d/_series/03/0000
influxd 6099 influxdb   14w      REG               0,49   4194304 5005886 /var/lib/influxdb/engine/data/9fc57f81ed1e225d/_series/04/0000
influxd 6099 influxdb   15w      REG               0,49   4194304 5005888 /var/lib/influxdb/engine/data/9fc57f81ed1e225d/_series/05/0000
influxd 6099 influxdb   16w      REG               0,49   4194304 5005891 /var/lib/influxdb/engine/data/9fc57f81ed1e225d/_series/06/0000
influxd 6099 influxdb   17w      REG               0,49   4194304 5005901 /var/lib/influxdb/engine/data/9fc57f81ed1e225d/_series/07/0000
influxd 6099 influxdb   18w      REG               0,49       108 5005911 /var/lib/influxdb/engine/data/9fc57f81ed1e225d/autogen/1/index/1/L0-00000001.tsl
influxd 6099 influxdb   19w      REG               0,49        27 5005910 /var/lib/influxdb/engine/data/9fc57f81ed1e225d/autogen/1/index/3/L0-00000001.tsl
influxd 6099 influxdb   20w      REG               0,49       117 5005924 /var/lib/influxdb/engine/data/9fc57f81ed1e225d/autogen/1/index/5/L0-00000001.tsl
influxd 6099 influxdb   21w      REG               0,49        36 5005915 /var/lib/influxdb/engine/data/9fc57f81ed1e225d/autogen/1/index/2/L0-00000001.tsl
influxd 6099 influxdb   22w      REG               0,49        81 5005925 /var/lib/influxdb/engine/data/9fc57f81ed1e225d/autogen/1/index/4/L0-00000001.tsl
influxd 6099 influxdb   23w      REG               0,49       108 5005917 /var/lib/influxdb/engine/data/9fc57f81ed1e225d/autogen/1/index/0/L0-00000001.tsl
influxd 6099 influxdb   24u      REG               0,49     74186 5005968 /var/lib/influxdb/engine/wal/9fc57f81ed1e225d/autogen/1/_00001.wal
influxd 6099 influxdb   27w      REG               0,49        72 5005929 /var/lib/influxdb/engine/data/9fc57f81ed1e225d/autogen/1/index/6/L0-00000001.tsl
influxd 6099 influxdb   28w      REG               0,49        72 5005932 /var/lib/influxdb/engine/data/9fc57f81ed1e225d/autogen/1/index/7/L0-00000001.tsl
```
</details>

<details>
<summary><b>TELEGRAF Processes</b></summary>

```
COMMAND   PID     USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
telegraf 6184 telegraf  cwd       DIR               0,49      4096 5004599 /
telegraf 6184 telegraf  rtd       DIR               0,49      4096 5004599 /
telegraf 6184 telegraf  txt       REG               0,49 277479576 5005762 /usr/bin/telegraf
telegraf 6184 telegraf    0r      CHR                1,3       0t0      56 /dev/null
telegraf 6184 telegraf    1u     unix 0xffff8ee1aca0d800       0t0   97317 type=STREAM (CONNECTED)
telegraf 6184 telegraf    2u     unix 0xffff8ee1aca0d800       0t0   97317 type=STREAM (CONNECTED)
telegraf 6184 telegraf    3u     unix 0xffff8ee1aca0d000       0t0   97323 type=DGRAM (CONNECTED)
telegraf 6184 telegraf    4u  a_inode               0,15         0    2081 [eventpoll:3,5,15]
telegraf 6184 telegraf    5u  a_inode               0,15         0    2081 [eventfd:23]
telegraf 6184 telegraf    6u  a_inode               0,15         0    2081 [pidfd:1]
telegraf 6184 telegraf    7u  a_inode               0,15         0    2081 [pidfd:28]
telegraf 6184 telegraf    8u  a_inode               0,15         0    2081 [pidfd]
telegraf 6184 telegraf    9u  a_inode               0,15         0    2081 [pidfd:6099]
telegraf 6184 telegraf   10u  a_inode               0,15         0    2081 [pidfd]
telegraf 6184 telegraf   11u  a_inode               0,15         0    2081 [pidfd]
telegraf 6184 telegraf   12u  a_inode               0,15         0    2081 [pidfd]
telegraf 6184 telegraf   13u  a_inode               0,15         0    2081 [pidfd]
telegraf 6184 telegraf   14u  a_inode               0,15         0    2081 [pidfd:6184]
telegraf 6184 telegraf   15u     IPv4              98508       0t0     TCP localhost:58842->localhost:8086 (ESTABLISHED)
```
</details>

<details>
<summary><b>LOKI Processes</b></summary>

```
COMMAND  PID USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
loki    6267 loki  cwd       DIR               0,49      4096 5004599 /
loki    6267 loki  rtd       DIR               0,49      4096 5004599 /
loki    6267 loki  txt       REG               0,49 102408344 5005820 /usr/bin/loki
loki    6267 loki    0r      CHR                1,3       0t0      56 /dev/null
loki    6267 loki    1u     unix 0xffff8ee2b4531400       0t0   97705 type=STREAM (CONNECTED)
loki    6267 loki    2u     unix 0xffff8ee2b4531400       0t0   97705 type=STREAM (CONNECTED)
loki    6267 loki    3u     unix 0xffff8ee043498c00       0t0   99607 @663b6 type=DGRAM (UNCONNECTED)
loki    6267 loki    4u  a_inode               0,15         0    2081 [eventpoll:3,5,6,7,8,9,10,13,14,15,16,17,18,19,20,21,22,25,26,27,28]
loki    6267 loki    5u  a_inode               0,15         0    2081 [eventfd:22]
loki    6267 loki    6u     IPv4             100544       0t0     UDP localhost:35136->localhost:6831 
loki    6267 loki    7u     unix 0xffff8ee0415cc400       0t0   99609 type=DGRAM (CONNECTED)
loki    6267 loki    8u     IPv6              97714       0t0     TCP *:3100 (LISTEN)
loki    6267 loki    9u     IPv6              97715       0t0     TCP *:9095 (LISTEN)
loki    6267 loki   10u     IPv4              98649       0t0     TCP localhost:55028->localhost:9095 (ESTABLISHED)
loki    6267 loki   11w      REG               8,17         0  281269 /tmp/loki/tsdb-shipper-active/wal/filesystem_2024-05-30/1736956588/00000000
loki    6267 loki   12w      REG               8,17    170877  281270 /tmp/loki/wal/00000001
loki    6267 loki   13u     IPv6              98650       0t0     TCP localhost:9095->localhost:55028 (ESTABLISHED)
loki    6267 loki   14u     IPv4              98033       0t0     TCP localhost:55032->localhost:9095 (ESTABLISHED)
loki    6267 loki   15u     IPv6              99070       0t0     TCP localhost:9095->localhost:55032 (ESTABLISHED)
loki    6267 loki   16u     IPv6              99315       0t0     TCP localhost:3100->localhost:40818 (ESTABLISHED)
loki    6267 loki   17u     IPv4             100238       0t0     TCP localhost:55042->localhost:9095 (ESTABLISHED)
loki    6267 loki   18u     IPv6             100239       0t0     TCP localhost:9095->localhost:55042 (ESTABLISHED)
loki    6267 loki   19u     IPv4             104503       0t0     TCP localhost:43462->localhost:9095 (ESTABLISHED)
loki    6267 loki   20u     IPv6             104504       0t0     TCP localhost:9095->localhost:43462 (ESTABLISHED)
loki    6267 loki   21u     IPv4             104158       0t0     TCP localhost:43472->localhost:9095 (ESTABLISHED)
loki    6267 loki   22u     IPv6             104159       0t0     TCP localhost:9095->localhost:43472 (ESTABLISHED)
loki    6267 loki   23u  a_inode               0,15         0    2081 [pidfd:6267]
loki    6267 loki   25u     IPv4             141116       0t0     TCP debian-instance:38250->debian-instance:9095 (ESTABLISHED)
loki    6267 loki   26u     IPv6             142623       0t0     TCP debian-instance:9095->debian-instance:38250 (ESTABLISHED)
loki    6267 loki   27u     IPv4             139797       0t0     TCP localhost:44114->localhost:9095 (ESTABLISHED)
loki    6267 loki   28u     IPv6             142625       0t0     TCP localhost:9095->localhost:44114 (ESTABLISHED)
```
</details>

<details>
<summary><b>ALLOY Processes</b></summary>

```
COMMAND  PID  USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
alloy   6355 alloy  cwd       DIR               0,49      4096 5005678 /var/lib/alloy
alloy   6355 alloy  rtd       DIR               0,49      4096 5004599 /
alloy   6355 alloy  txt       REG               0,49 303806752 5005853 /usr/bin/alloy
alloy   6355 alloy  mem       REG               0,49   8388608 5004652 /var/log/journal/07e1a67a2a9c4d2f8a98b17f02ec3fdd/system.journal
alloy   6355 alloy  mem       REG               0,49    157768 4457397 /usr/lib/x86_64-linux-gnu/libgpg-error.so.0.33.1
alloy   6355 alloy  mem       REG               0,49    149952 4457403 /usr/lib/x86_64-linux-gnu/liblz4.so.1.9.4
alloy   6355 alloy  mem       REG               0,49    763816 4457468 /usr/lib/x86_64-linux-gnu/libzstd.so.1.5.4
alloy   6355 alloy  mem       REG               0,49    190456 4457405 /usr/lib/x86_64-linux-gnu/liblzma.so.5.4.1
alloy   6355 alloy  mem       REG               0,49   1332480 4457391 /usr/lib/x86_64-linux-gnu/libgcrypt.so.20.4.1
alloy   6355 alloy  mem       REG               0,49    844736 4470795 /usr/lib/x86_64-linux-gnu/libsystemd.so.0.35.0
alloy   6355 alloy  mem       REG               0,49     47288 4457372 /usr/lib/x86_64-linux-gnu/libcap.so.2.66
alloy   6355 alloy  mem       REG               0,49   1922136 4457367 /usr/lib/x86_64-linux-gnu/libc.so.6
alloy   6355 alloy  mem       REG               0,49     14480 4457380 /usr/lib/x86_64-linux-gnu/libdl.so.2
alloy   6355 alloy  mem       REG               0,49     14480 4457433 /usr/lib/x86_64-linux-gnu/libpthread.so.0
alloy   6355 alloy  mem       REG               0,49    210904 4457349 /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2
alloy   6355 alloy    0r      CHR                1,3       0t0      56 /dev/null
alloy   6355 alloy    1u     unix 0xffff8ee1aca0c000       0t0   97995 type=STREAM (CONNECTED)
alloy   6355 alloy    2u     unix 0xffff8ee1aca0c000       0t0   97995 type=STREAM (CONNECTED)
alloy   6355 alloy    3u     IPv6              99066       0t0     TCP *:12345 (LISTEN)
alloy   6355 alloy    4u  a_inode               0,15         0    2081 [eventpoll:3,5,9]
alloy   6355 alloy    5r     FIFO               0,14       0t0   98000 pipe
alloy   6355 alloy    6w     FIFO               0,14       0t0   98000 pipe
alloy   6355 alloy    7r  a_inode               0,15         0    2081 inotify
alloy   6355 alloy    8r      REG               0,49   8388608 5004652 /var/log/journal/07e1a67a2a9c4d2f8a98b17f02ec3fdd/system.journal
alloy   6355 alloy    9u     IPv4             100237       0t0     TCP localhost:40818->localhost:3100 (ESTABLISHED)
```
</details>

