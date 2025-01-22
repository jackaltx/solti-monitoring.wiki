# Test Results: 2025-01-22T01:57:45Z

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
Jan 22 01:55:47 uut-ct0 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 01:55:49 uut-ct0 systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 22 01:55:49 uut-ct0 influxd-systemd-start.sh[2000]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 01:55:49 uut-ct0 influxd-systemd-start.sh[1999]: ts=2025-01-22T01:55:49.436597Z lvl=info msg="Welcome to InfluxDB" log_id=0uEwPrF0000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Jan 22 01:55:49 uut-ct0 influxd-systemd-start.sh[1999]: ts=2025-01-22T01:55:49.439024Z lvl=info msg="Resources opened" log_id=0uEwPrF0000 service=bolt path=/var/lib/influxdb/influxd.bolt
Jan 22 01:55:49 uut-ct0 influxd-systemd-start.sh[1999]: ts=2025-01-22T01:55:49.439087Z lvl=info msg="Resources opened" log_id=0uEwPrF0000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Jan 22 01:55:49 uut-ct0 influxd-systemd-start.sh[1999]: ts=2025-01-22T01:55:49.439403Z lvl=info msg="Bringing up metadata migrations" log_id=0uEwPrF0000 service="KV migrations" migration_count=20
Jan 22 01:55:49 uut-ct0 influxd-systemd-start.sh[2014]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 01:55:49 uut-ct0 influxd-systemd-start.sh[1999]: ts=2025-01-22T01:55:49.474045Z lvl=info msg="Bringing up metadata migrations" log_id=0uEwPrF0000 service="SQL migrations" migration_count=8
Jan 22 01:55:49 uut-ct0 influxd-systemd-start.sh[1999]: ts=2025-01-22T01:55:49.499691Z lvl=info msg="Using data dir" log_id=0uEwPrF0000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Jan 22 01:55:49 uut-ct0 influxd-systemd-start.sh[1999]: ts=2025-01-22T01:55:49.499844Z lvl=info msg="Compaction settings" log_id=0uEwPrF0000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Jan 22 01:55:49 uut-ct0 influxd-systemd-start.sh[1999]: ts=2025-01-22T01:55:49.499865Z lvl=info msg="Open store (start)" log_id=0uEwPrF0000 service=storage-engine service=store op_name=tsdb_open op_event=start
Jan 22 01:55:49 uut-ct0 influxd-systemd-start.sh[1999]: ts=2025-01-22T01:55:49.499961Z lvl=info msg="Open store (end)" log_id=0uEwPrF0000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.097ms
Jan 22 01:55:49 uut-ct0 influxd-systemd-start.sh[1999]: ts=2025-01-22T01:55:49.500006Z lvl=info msg="Starting retention policy enforcement service" log_id=0uEwPrF0000 service=retention check_interval=30m
Jan 22 01:55:49 uut-ct0 influxd-systemd-start.sh[1999]: ts=2025-01-22T01:55:49.500028Z lvl=info msg="Starting precreation service" log_id=0uEwPrF0000 service=shard-precreation check_interval=10m advance_period=30m
Jan 22 01:55:49 uut-ct0 influxd-systemd-start.sh[1999]: ts=2025-01-22T01:55:49.501214Z lvl=info msg="Starting query controller" log_id=0uEwPrF0000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Jan 22 01:55:49 uut-ct0 influxd-systemd-start.sh[1999]: ts=2025-01-22T01:55:49.502814Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0uEwPrF0000 max_select_point=0 max_select_series=0 max_select_buckets=0
Jan 22 01:55:49 uut-ct0 influxd-systemd-start.sh[1999]: ts=2025-01-22T01:55:49.507912Z lvl=info msg=Listening log_id=0uEwPrF0000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Jan 22 01:55:49 uut-ct0 influxd-systemd-start.sh[2024]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 01:55:49 uut-ct0 influxd-systemd-start.sh[1998]: InfluxDB started
Jan 22 01:55:49 uut-ct0 systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 22 01:56:10 uut-ct0 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 01:56:10 uut-ct0 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 01:56:25 uut-ct0 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 01:56:25 uut-ct0 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 01:56:26 uut-ct0 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 01:56:26 uut-ct0 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 01:56:38 uut-ct0 systemd[1]: Stopping influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 22 01:56:38 uut-ct0 systemd[1]: influxdb.service: Deactivated successfully.
Jan 22 01:56:38 uut-ct0 systemd[1]: Stopped influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 22 01:56:38 uut-ct0 systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Jan 22 01:56:38 uut-ct0 influxd-systemd-start.sh[6095]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 01:56:38 uut-ct0 influxd-systemd-start.sh[6094]: ts=2025-01-22T01:56:38.197851Z lvl=info msg="Welcome to InfluxDB" log_id=0uEwSpiG000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Jan 22 01:56:38 uut-ct0 influxd-systemd-start.sh[6094]: ts=2025-01-22T01:56:38.198717Z lvl=info msg="Resources opened" log_id=0uEwSpiG000 service=bolt path=/var/lib/influxdb/influxd.bolt
Jan 22 01:56:38 uut-ct0 influxd-systemd-start.sh[6094]: ts=2025-01-22T01:56:38.198834Z lvl=info msg="Resources opened" log_id=0uEwSpiG000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Jan 22 01:56:38 uut-ct0 influxd-systemd-start.sh[6094]: ts=2025-01-22T01:56:38.200964Z lvl=info msg="Checking InfluxDB metadata for prior version." log_id=0uEwSpiG000 bolt_path=/var/lib/influxdb/influxd.bolt
Jan 22 01:56:38 uut-ct0 influxd-systemd-start.sh[6094]: ts=2025-01-22T01:56:38.201057Z lvl=info msg="Using data dir" log_id=0uEwSpiG000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Jan 22 01:56:38 uut-ct0 influxd-systemd-start.sh[6094]: ts=2025-01-22T01:56:38.201099Z lvl=info msg="Compaction settings" log_id=0uEwSpiG000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Jan 22 01:56:38 uut-ct0 influxd-systemd-start.sh[6094]: ts=2025-01-22T01:56:38.201106Z lvl=info msg="Open store (start)" log_id=0uEwSpiG000 service=storage-engine service=store op_name=tsdb_open op_event=start
Jan 22 01:56:38 uut-ct0 influxd-systemd-start.sh[6094]: ts=2025-01-22T01:56:38.201161Z lvl=info msg="Open store (end)" log_id=0uEwSpiG000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.056ms
Jan 22 01:56:38 uut-ct0 influxd-systemd-start.sh[6094]: ts=2025-01-22T01:56:38.201182Z lvl=info msg="Starting retention policy enforcement service" log_id=0uEwSpiG000 service=retention check_interval=30m
Jan 22 01:56:38 uut-ct0 influxd-systemd-start.sh[6094]: ts=2025-01-22T01:56:38.201194Z lvl=info msg="Starting precreation service" log_id=0uEwSpiG000 service=shard-precreation check_interval=10m advance_period=30m
Jan 22 01:56:38 uut-ct0 influxd-systemd-start.sh[6094]: ts=2025-01-22T01:56:38.201664Z lvl=info msg="Starting query controller" log_id=0uEwSpiG000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Jan 22 01:56:38 uut-ct0 influxd-systemd-start.sh[6094]: ts=2025-01-22T01:56:38.202535Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0uEwSpiG000 max_select_point=0 max_select_series=0 max_select_buckets=0
Jan 22 01:56:38 uut-ct0 influxd-systemd-start.sh[6094]: ts=2025-01-22T01:56:38.205921Z lvl=info msg=Listening log_id=0uEwSpiG000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Jan 22 01:56:38 uut-ct0 influxd-systemd-start.sh[6109]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 01:56:38 uut-ct0 influxd-systemd-start.sh[6119]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Jan 22 01:56:38 uut-ct0 influxd-systemd-start.sh[6093]: InfluxDB started
Jan 22 01:56:38 uut-ct0 systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Jan 22 01:56:39 uut-ct0 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 01:56:48 uut-ct0 influxd-systemd-start.sh[6094]: ts=2025-01-22T01:56:48.826001Z lvl=info msg="index opened with 8 partitions" log_id=0uEwSpiG000 service=storage-engine index=tsi
Jan 22 01:56:48 uut-ct0 influxd-systemd-start.sh[6094]: ts=2025-01-22T01:56:48.826468Z lvl=info msg="loading changes (start)" log_id=0uEwSpiG000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/e2a81f9245e8ce58/autogen/1/fields.idxl op_event=start
Jan 22 01:56:48 uut-ct0 influxd-systemd-start.sh[6094]: ts=2025-01-22T01:56:48.826512Z lvl=info msg="loading changes (end)" log_id=0uEwSpiG000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/e2a81f9245e8ce58/autogen/1/fields.idxl op_event=end op_elapsed=0.052ms
Jan 22 01:56:48 uut-ct0 influxd-systemd-start.sh[6094]: ts=2025-01-22T01:56:48.826748Z lvl=info msg="Reindexing TSM data" log_id=0uEwSpiG000 service=storage-engine engine=tsm1 db_shard_id=1
Jan 22 01:56:48 uut-ct0 influxd-systemd-start.sh[6094]: ts=2025-01-22T01:56:48.826758Z lvl=info msg="Reindexing WAL data" log_id=0uEwSpiG000 service=storage-engine engine=tsm1 db_shard_id=1
Jan 22 01:56:48 uut-ct0 influxd-systemd-start.sh[6094]: ts=2025-01-22T01:56:48.834410Z lvl=info msg="saving field index changes (start)" log_id=0uEwSpiG000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 22 01:56:48 uut-ct0 influxd-systemd-start.sh[6094]: ts=2025-01-22T01:56:48.835748Z lvl=info msg="saving field index changes (end)" log_id=0uEwSpiG000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=1.351ms
Jan 22 01:56:58 uut-ct0 influxd-systemd-start.sh[6094]: ts=2025-01-22T01:56:58.809476Z lvl=info msg="saving field index changes (start)" log_id=0uEwSpiG000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 22 01:56:58 uut-ct0 influxd-systemd-start.sh[6094]: ts=2025-01-22T01:56:58.810270Z lvl=info msg="saving field index changes (end)" log_id=0uEwSpiG000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.801ms
Jan 22 01:57:08 uut-ct0 influxd-systemd-start.sh[6094]: ts=2025-01-22T01:57:08.807005Z lvl=info msg="saving field index changes (start)" log_id=0uEwSpiG000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Jan 22 01:57:08 uut-ct0 influxd-systemd-start.sh[6094]: ts=2025-01-22T01:57:08.807763Z lvl=info msg="saving field index changes (end)" log_id=0uEwSpiG000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.763ms
Jan 22 01:57:11 uut-ct0 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Jan 22 01:57:11 uut-ct0 systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring:
```
</details>

<details>
<summary><b>TELEGRAF Logs</b></summary>

```
Jan 22 01:56:10 uut-ct0 systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 22 01:56:10 uut-ct0 systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 22 01:56:25 uut-ct0 systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 22 01:56:25 uut-ct0 systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 22 01:56:26 uut-ct0 systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 22 01:56:26 uut-ct0 systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 22 01:56:38 uut-ct0 systemd[1]: Starting telegraf.service - Telegraf...
Jan 22 01:56:38 uut-ct0 telegraf[6180]: 2025-01-22T01:56:38Z I! Loading config: /etc/telegraf/telegraf.conf
Jan 22 01:56:38 uut-ct0 telegraf[6180]: 2025-01-22T01:56:38Z I! Loading config: /etc/telegraf/telegraf.d/inputs.conf
Jan 22 01:56:38 uut-ct0 telegraf[6180]: 2025-01-22T01:56:38Z I! Loading config: /etc/telegraf/telegraf.d/output-localhost.conf
Jan 22 01:56:38 uut-ct0 telegraf[6180]: 2025-01-22T01:56:38Z I! Starting Telegraf 1.33.1 brought to you by InfluxData the makers of InfluxDB
Jan 22 01:56:38 uut-ct0 telegraf[6180]: 2025-01-22T01:56:38Z I! Available plugins: 236 inputs, 9 aggregators, 33 processors, 26 parsers, 63 outputs, 6 secret-stores
Jan 22 01:56:38 uut-ct0 telegraf[6180]: 2025-01-22T01:56:38Z I! Loaded inputs: cpu (2x) disk (2x) diskio (2x) interrupts kernel (2x) linux_sysctl_fs mem (2x) net netstat nstat processes (2x) swap (2x) system (2x)
Jan 22 01:56:38 uut-ct0 telegraf[6180]: 2025-01-22T01:56:38Z I! Loaded aggregators:
Jan 22 01:56:38 uut-ct0 telegraf[6180]: 2025-01-22T01:56:38Z I! Loaded processors:
Jan 22 01:56:38 uut-ct0 telegraf[6180]: 2025-01-22T01:56:38Z I! Loaded secretstores:
Jan 22 01:56:38 uut-ct0 telegraf[6180]: 2025-01-22T01:56:38Z I! Loaded outputs: influxdb_v2
Jan 22 01:56:38 uut-ct0 telegraf[6180]: 2025-01-22T01:56:38Z I! Tags enabled: host=uut-ct0
Jan 22 01:56:38 uut-ct0 telegraf[6180]: 2025-01-22T01:56:38Z I! [agent] Config: Interval:10s, Quiet:false, Hostname:"uut-ct0", Flush Interval:10s
Jan 22 01:56:38 uut-ct0 telegraf[6180]: 2025-01-22T01:56:38Z W! [agent] The default value of 'skip_processors_after_aggregators' will change to 'true' with Telegraf v1.40.0! If you need the current default behavior, please explicitly set the option to 'false'!
Jan 22 01:56:38 uut-ct0 telegraf[6180]: 2025-01-22T01:56:38Z W! DeprecationWarning: Value "false" for option "ignore_protocol_stats" of plugin "inputs.net" deprecated since version 1.27.3 and will be removed in 1.36.0: use the 'inputs.nstat' plugin instead for protocol stats
Jan 22 01:56:38 uut-ct0 systemd[1]: Started telegraf.service - Telegraf.
Jan 22 01:56:39 uut-ct0 systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 22 01:56:40 uut-ct0 telegraf[6180]: 2025-01-22T01:56:40Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Jan 22 01:56:40 uut-ct0 telegraf[6180]: 2025-01-22T01:56:40Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Jan 22 01:56:40 uut-ct0 telegraf[6180]: 2025-01-22T01:56:40Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Jan 22 01:56:40 uut-ct0 telegraf[6180]: 2025-01-22T01:56:40Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Jan 22 01:56:40 uut-ct0 telegraf[6180]: 2025-01-22T01:56:40Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Jan 22 01:56:40 uut-ct0 telegraf[6180]: 2025-01-22T01:56:40Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Jan 22 01:56:40 uut-ct0 telegraf[6180]: 2025-01-22T01:56:40Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Jan 22 01:56:40 uut-ct0 telegraf[6180]: 2025-01-22T01:56:40Z W! [inputs.diskio] Unable to gather disk name for "sdb14": error reading /dev/.udev/db/block:sdb14: stat /dev/.udev/db/block:sdb14: no such file or directory
Jan 22 01:56:40 uut-ct0 telegraf[6180]: 2025-01-22T01:56:40Z W! [inputs.diskio] Unable to gather disk name for "sdb15": error reading /dev/.udev/db/block:sdb15: stat /dev/.udev/db/block:sdb15: no such file or directory
Jan 22 01:56:40 uut-ct0 telegraf[6180]: 2025-01-22T01:56:40Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Jan 22 01:56:40 uut-ct0 telegraf[6180]: 2025-01-22T01:56:40Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Jan 22 01:56:40 uut-ct0 telegraf[6180]: 2025-01-22T01:56:40Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Jan 22 01:56:40 uut-ct0 telegraf[6180]: 2025-01-22T01:56:40Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Jan 22 01:56:40 uut-ct0 telegraf[6180]: 2025-01-22T01:56:40Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Jan 22 01:56:40 uut-ct0 telegraf[6180]: 2025-01-22T01:56:40Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Jan 22 01:56:40 uut-ct0 telegraf[6180]: 2025-01-22T01:56:40Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Jan 22 01:56:40 uut-ct0 telegraf[6180]: 2025-01-22T01:56:40Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Jan 22 01:56:40 uut-ct0 telegraf[6180]: 2025-01-22T01:56:40Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Jan 22 01:56:40 uut-ct0 telegraf[6180]: 2025-01-22T01:56:40Z W! [inputs.diskio] Unable to gather disk name for "sdb14": error reading /dev/.udev/db/block:sdb14: stat /dev/.udev/db/block:sdb14: no such file or directory
Jan 22 01:56:40 uut-ct0 telegraf[6180]: 2025-01-22T01:56:40Z W! [inputs.diskio] Unable to gather disk name for "sdb15": error reading /dev/.udev/db/block:sdb15: stat /dev/.udev/db/block:sdb15: no such file or directory
Jan 22 01:57:11 uut-ct0 systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Jan 22 01:57:11 uut-ct0 systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
```
</details>

<details>
<summary><b>LOKI Logs</b></summary>

```
Jan 22 01:56:26 uut-ct0 systemd[1]: Started loki.service - Loki service.
Jan 22 01:56:26 uut-ct0 loki[5051]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Jan 22 01:56:26 uut-ct0 loki[5051]:   line 44: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Jan 22 01:56:26 uut-ct0 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 01:56:26 uut-ct0 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 01:56:28 uut-ct0 systemd[1]: loki.service: Scheduled restart job, restart counter is at 1.
Jan 22 01:56:28 uut-ct0 systemd[1]: Stopped loki.service - Loki service.
Jan 22 01:56:28 uut-ct0 systemd[1]: Started loki.service - Loki service.
Jan 22 01:56:28 uut-ct0 loki[5285]: mkdir /var/lib/loki: permission denied
Jan 22 01:56:28 uut-ct0 loki[5285]: error initialising module: ruler-storage
Jan 22 01:56:28 uut-ct0 loki[5285]: github.com/grafana/dskit/modules.(*Manager).initModule
Jan 22 01:56:28 uut-ct0 loki[5285]:         /src/loki/vendor/github.com/grafana/dskit/modules/modules.go:138
Jan 22 01:56:28 uut-ct0 loki[5285]: github.com/grafana/dskit/modules.(*Manager).InitModuleServices
Jan 22 01:56:28 uut-ct0 loki[5285]:         /src/loki/vendor/github.com/grafana/dskit/modules/modules.go:108
Jan 22 01:56:28 uut-ct0 loki[5285]: github.com/grafana/loki/v3/pkg/loki.(*Loki).Run
Jan 22 01:56:28 uut-ct0 loki[5285]:         /src/loki/pkg/loki/loki.go:492
Jan 22 01:56:28 uut-ct0 loki[5285]: main.main
Jan 22 01:56:28 uut-ct0 loki[5285]:         /src/loki/cmd/loki/main.go:129
Jan 22 01:56:28 uut-ct0 loki[5285]: runtime.main
Jan 22 01:56:28 uut-ct0 loki[5285]:         /usr/local/go/src/runtime/proc.go:272
Jan 22 01:56:28 uut-ct0 loki[5285]: runtime.goexit
Jan 22 01:56:28 uut-ct0 loki[5285]:         /usr/local/go/src/runtime/asm_amd64.s:1700
Jan 22 01:56:28 uut-ct0 loki[5285]: level=info ts=2025-01-22T01:56:28.454122116Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 22 01:56:28 uut-ct0 loki[5285]: level=info ts=2025-01-22T01:56:28.454165838Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 22 01:56:28 uut-ct0 loki[5285]: level=error ts=2025-01-22T01:56:28.455446931Z caller=log.go:216 msg="error running loki" err="mkdir /var/lib/loki: permission denied\nerror initialising module: ruler-storage\ngithub.com/grafana/dskit/modules.(*Manager).initModule\n\t/src/loki/vendor/github.com/grafana/dskit/modules/modules.go:138\ngithub.com/grafana/dskit/modules.(*Manager).InitModuleServices\n\t/src/loki/vendor/github.com/grafana/dskit/modules/modules.go:108\ngithub.com/grafana/loki/v3/pkg/loki.(*Loki).Run\n\t/src/loki/pkg/loki/loki.go:492\nmain.main\n\t/src/loki/cmd/loki/main.go:129\nruntime.main\n\t/usr/local/go/src/runtime/proc.go:272\nruntime.goexit\n\t/usr/local/go/src/runtime/asm_amd64.s:1700"
Jan 22 01:56:28 uut-ct0 systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Jan 22 01:56:28 uut-ct0 systemd[1]: loki.service: Failed with result 'exit-code'.
Jan 22 01:56:30 uut-ct0 systemd[1]: loki.service: Scheduled restart job, restart counter is at 2.
Jan 22 01:56:30 uut-ct0 systemd[1]: Stopped loki.service - Loki service.
Jan 22 01:56:30 uut-ct0 systemd[1]: Started loki.service - Loki service.
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.693325735Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.69336638Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.696153168Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.698939579Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.699064926Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.232µs distinct_users_len=0 distinct_users=
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.699088881Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.699588655Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.69962361Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.69964474Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.703344673Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.704111917Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.707319683Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.707357714Z caller=module_service.go:82 msg=starting module=server
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.707464301Z caller=module_service.go:82 msg=starting module=memberlist-kv
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.707534073Z caller=module_service.go:82 msg=starting module=store
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.70755371Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.707553979Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.707749796Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.707946622Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=uut-ct0 ring=scheduler
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.707955299Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.708086494Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.708103265Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.708156014Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.708193974Z caller=module_service.go:82 msg=starting module=ring
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.708242816Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.708285055Z caller=module_service.go:82 msg=starting module=analytics
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.708360903Z caller=module_service.go:82 msg=starting module=ingester-querier
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.70843688Z caller=module_service.go:82 msg=starting module=distributor
Jan 22 01:56:30 uut-ct0 loki[5615]: level=error ts=2025-01-22T01:56:30.708483487Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.708488852Z caller=module_service.go:82 msg=starting module=ruler
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.708496971Z caller=module_service.go:82 msg=starting module=ingester
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.70850379Z caller=ruler.go:533 msg="ruler up and running"
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.708527257Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.708530996Z caller=ring.go:316 component=distributor msg="ring doesn't exist in KV store yet"
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.708573874Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.708587587Z caller=module_service.go:82 msg=starting module=compactor
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.708605363Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=97.492µs errors=false
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.708632193Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.708656465Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.70866157Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=uut-ct0 ring=distributor
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.708741063Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=uut-ct0 ring=compactor
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.70875008Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.708962006Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.708970242Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.708977599Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=469.687µs errors=false
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.708987717Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.708996474Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=488.342µs
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.709020636Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.709104558Z caller=wal.go:156 msg=started component=wal
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.709216307Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=1.922242256s
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.709237134Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.709282398Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.709511336Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.825486131Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.8255739Z caller=module_service.go:82 msg=starting module=query-scheduler
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.825664484Z caller=module_service.go:82 msg=starting module=query-frontend
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.825671485Z caller=module_service.go:82 msg=starting module=querier
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.905819897Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Jan 22 01:56:30 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:30.905879048Z caller=loki.go:542 msg="Loki started" startup_time=226.774797ms
Jan 22 01:56:33 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:33.825766105Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Jan 22 01:56:33 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:33.825812961Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Jan 22 01:56:35 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:35.906592054Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Jan 22 01:56:35 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:35.906647397Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Jan 22 01:56:39 uut-ct0 systemd[1]: Stopping loki.service - Loki service...
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.37754168Z caller=signals.go:62 msg="=== received SIGINT/SIGTERM ===\n*** exiting"
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.37778771Z caller=manager.go:267 msg="stopping user managers"
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.377800544Z caller=manager.go:281 msg="all user managers stopped"
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.377807767Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.377832814Z caller=module_service.go:120 msg="module stopped" module=ruler
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.377977224Z caller=basic_lifecycler.go:240 component=distributor msg="ring lifecycler is shutting down" ring=distributor
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.377991971Z caller=wal.go:144 msg=stopped component=wal
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.378006499Z caller=lifecycler.go:594 component=ingester msg="lifecycler loop() exited gracefully" ring=ingester
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.378021837Z caller=lifecycler.go:977 component=ingester msg="changing instance state from" old_state=ACTIVE new_state=LEAVING ring=ingester
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.378097739Z caller=basic_lifecycler.go:405 component=distributor msg="unregistering instance from ring" ring=distributor
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.378109181Z caller=lifecycler.go:1056 component=ingester msg="transfers are disabled"
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.378114741Z caller=lifecycler.go:1073 component=ingester msg="lifecycler entering final sleep before shutdown" final_sleep=0s
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.378125781Z caller=basic_lifecycler.go:280 component=distributor msg="instance removed from the ring" ring=distributor
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.378160005Z caller=lifecycler.go:646 component=ingester msg="instance removed from the KV store" ring=ingester
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.378276226Z caller=module_service.go:120 msg="module stopped" module=distributor
Jan 22 01:56:39 uut-ct0 loki[5615]: level=error ts=2025-01-22T01:56:39.378372943Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 22 01:56:39 uut-ct0 loki[5615]: level=error ts=2025-01-22T01:56:39.378392901Z caller=compactor.go:534 msg="failed to run compaction" err="context canceled"
Jan 22 01:56:39 uut-ct0 loki[5615]: level=error ts=2025-01-22T01:56:39.378397342Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.37840295Z caller=compactor.go:592 msg="compactor started"
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.378406105Z caller=module_service.go:120 msg="module stopped" module=ingester
Jan 22 01:56:39 uut-ct0 loki[5615]: level=error ts=2025-01-22T01:56:39.378402472Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 22 01:56:39 uut-ct0 loki[5615]: level=error ts=2025-01-22T01:56:39.378413032Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9095
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.378415763Z caller=compactor.go:475 msg="compactor exiting"
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.378423167Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=compactor
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.378506984Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=compactor
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.378538352Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=compactor
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.378605949Z caller=module_service.go:120 msg="module stopped" module=compactor
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.378853541Z caller=module_service.go:120 msg="module stopped" module=querier
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.378895019Z caller=module_service.go:120 msg="module stopped" module=ingester-querier
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.379143493Z caller=table_manager.go:77 index-store=tsdb-2024-05-30 msg="stopping table manager"
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.379164032Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.37918479Z caller=module_service.go:120 msg="module stopped" module=store
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.877821352Z caller=module_service.go:120 msg="module stopped" module=query-frontend
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.877897544Z caller=module_service.go:120 msg="module stopped" module=query-scheduler
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.877909902Z caller=module_service.go:120 msg="module stopped" module=query-frontend-tripperware
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.877918554Z caller=basic_lifecycler.go:240 msg="ring lifecycler is shutting down" ring=scheduler
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.878047835Z caller=basic_lifecycler.go:405 msg="unregistering instance from ring" ring=scheduler
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.878092114Z caller=module_service.go:120 msg="module stopped" module=cache-generation-loader
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.878114199Z caller=basic_lifecycler.go:280 msg="instance removed from the ring" ring=scheduler
Jan 22 01:56:39 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:56:39.878127073Z caller=module_service.go:120 msg="module stopped" module=query-scheduler-ring
Jan 22 01:57:10 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:57:10.713966873Z caller=module_service.go:120 msg="module stopped" module=analytics
Jan 22 01:57:10 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:57:10.724086664Z caller=module_service.go:120 msg="module stopped" module=ring
Jan 22 01:57:10 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:57:10.724146058Z caller=module_service.go:120 msg="module stopped" module=memberlist-kv
Jan 22 01:57:10 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:57:10.724531698Z caller=modules.go:1917 msg="server stopped"
Jan 22 01:57:10 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:57:10.724542738Z caller=module_service.go:120 msg="module stopped" module=server
Jan 22 01:57:10 uut-ct0 loki[5615]: level=info ts=2025-01-22T01:57:10.724553739Z caller=loki.go:542 msg="Loki stopped" running_time=40.045450079s
Jan 22 01:57:10 uut-ct0 systemd[1]: loki.service: Deactivated successfully.
Jan 22 01:57:10 uut-ct0 systemd[1]: Stopped loki.service - Loki service.
Jan 22 01:57:10 uut-ct0 systemd[1]: Started loki.service - Loki service.
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.788225494Z caller=main.go:126 msg="Starting Loki" version="(version=3.3.2, branch=release-3.3.x, revision=23b5fc2c)"
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.788455513Z caller=main.go:127 msg="Loading configuration file" filename=/etc/loki/config.yml
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.791358102Z caller=server.go:351 msg="server listening on addresses" http=[::]:3100 grpc=[::]:9095
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.795437569Z caller=table_manager.go:299 index-store=tsdb-2024-05-30 msg="query readiness setup completed" duration=1.603µs distinct_users_len=0 distinct_users=
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.795465732Z caller=shipper.go:160 index-store=tsdb-2024-05-30 msg="starting index shipper in RW mode"
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.796869893Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.797044419Z caller=manager.go:86 index-store=tsdb-2024-05-30 component=tsdb-manager msg="loaded leftover local indices" err=null successful=true buckets=0 indices=0 failures=0
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.797089413Z caller=head_manager.go:308 index-store=tsdb-2024-05-30 component=tsdb-head-manager msg="loaded wals by period" groups=0
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.798867086Z caller=table_manager.go:136 index-store=tsdb-2024-05-30 msg="uploading tables"
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.801011376Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/tmp/loki/rules-temp
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.801786923Z caller=worker.go:130 component=querier msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.806692783Z caller=module_service.go:82 msg=starting module=server
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.806800144Z caller=module_service.go:82 msg=starting module=cache-generation-loader
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.807183653Z caller=module_service.go:82 msg=starting module=query-frontend-tripperware
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.807199272Z caller=module_service.go:82 msg=starting module=memberlist-kv
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.80720881Z caller=module_service.go:82 msg=starting module=store
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.807214079Z caller=module_service.go:82 msg=starting module=ring
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.807260957Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.807306141Z caller=module_service.go:82 msg=starting module=ingester-querier
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.807315479Z caller=module_service.go:82 msg=starting module=analytics
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.807460229Z caller=module_service.go:82 msg=starting module=query-scheduler-ring
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.807489834Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.807554966Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=uut-ct0 ring=scheduler
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.807560677Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.807623323Z caller=module_service.go:82 msg=starting module=compactor
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.807646136Z caller=ring.go:316 msg="ring doesn't exist in KV store yet"
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.807671533Z caller=module_service.go:82 msg=starting module=ingester
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.80768065Z caller=ingester.go:552 component=ingester msg="recovering from checkpoint"
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.807714995Z caller=recovery.go:41 component=ingester msg="no checkpoint found, treating as no-op"
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.807732077Z caller=module_service.go:82 msg=starting module=ruler
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.807741584Z caller=ruler.go:533 msg="ruler up and running"
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.807781619Z caller=module_service.go:82 msg=starting module=distributor
Jan 22 01:57:10 uut-ct0 loki[6265]: level=error ts=2025-01-22T01:57:10.807800645Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.807843986Z caller=ringmanager.go:186 msg="waiting until scheduler is JOINING in the ring"
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.807853894Z caller=ringmanager.go:190 msg="scheduler is JOINING in the ring"
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.80787838Z caller=ringmanager.go:199 msg="waiting until scheduler is ACTIVE in the ring"
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.807900421Z caller=basic_lifecycler.go:299 msg="instance not found in the ring" instance=uut-ct0 ring=compactor
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.807904889Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.807956456Z caller=basic_lifecycler.go:299 component=distributor msg="instance not found in the ring" instance=uut-ct0 ring=distributor
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.80804999Z caller=compactor.go:414 msg="waiting until compactor is JOINING in the ring"
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.808054088Z caller=compactor.go:418 msg="compactor is JOINING in the ring"
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.808074456Z caller=compactor.go:428 msg="waiting until compactor is ACTIVE in the ring"
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.808081759Z caller=ingester.go:568 component=ingester msg="recovered WAL checkpoint recovery finished" elapsed=401.78µs errors=false
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.80808742Z caller=ingester.go:574 component=ingester msg="recovering from WAL"
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.808554692Z caller=ingester.go:590 component=ingester msg="WAL segment recovery finished" elapsed=874.943µs errors=false
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.808562737Z caller=ingester.go:538 component=ingester msg="closing recoverer"
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.808567847Z caller=ingester.go:546 component=ingester msg="WAL recovery finished" time=887.467µs
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.808595198Z caller=lifecycler.go:675 component=ingester msg="not loading tokens from file, tokens file path is empty"
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.808613262Z caller=lifecycler.go:702 component=ingester msg="instance not found in ring, adding with no tokens" ring=ingester
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.808641735Z caller=lifecycler.go:544 component=ingester msg="auto-joining cluster after timeout" ring=ingester
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.80869278Z caller=wal.go:156 msg=started component=wal
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.808707979Z caller=ingester.go:759 component=ingester msg="sleeping for initial delay before starting periodic flushing" delay=12.321920988s
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.910868694Z caller=ringmanager.go:203 msg="scheduler is ACTIVE in the ring"
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.910929527Z caller=module_service.go:82 msg=starting module=query-scheduler
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.911037473Z caller=module_service.go:82 msg=starting module=querier
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.911070564Z caller=module_service.go:82 msg=starting module=query-frontend
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.988284867Z caller=compactor.go:432 msg="compactor is ACTIVE in the ring"
Jan 22 01:57:10 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:10.988341733Z caller=loki.go:542 msg="Loki started" startup_time=212.22824ms
Jan 22 01:57:13 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:13.9115103Z caller=scheduler.go:653 msg="this scheduler is in the ReplicationSet, will now accept requests."
Jan 22 01:57:13 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:13.911513611Z caller=worker.go:231 component=querier msg="adding connection" addr=127.0.0.1:9095
Jan 22 01:57:16 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:15.989078055Z caller=compactor.go:493 msg="this instance has been chosen to run the compactor, starting compactor"
Jan 22 01:57:16 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:15.989119122Z caller=compactor.go:522 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
Jan 22 01:57:20 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:20.9118384Z caller=frontend_scheduler_worker.go:106 msg="adding connection to scheduler" addr=127.0.0.1:9095
Jan 22 01:57:40 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:40.80952354Z caller=recalculate_owned_streams.go:49 msg="starting recalculate owned streams job"
Jan 22 01:57:40 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:40.809548477Z caller=recalculate_owned_streams.go:63 msg="detected ring changes, re-evaluating streams ownership"
Jan 22 01:57:40 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:40.809558816Z caller=recalculate_owned_streams.go:52 msg="completed recalculate owned streams job"
Jan 22 01:57:53 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:53.354114971Z caller=roundtrip.go:359 org_id=fake traceID=346ea8fefd904e88 msg="executing query" type=range query="{job=\"loki.source.journal.read\"}" start=2025-01-22T01:52:53.353013738Z end=2025-01-22T01:57:53.353013738Z start_delta=5m0.001099199s end_delta=1.099309ms length=5m0s step=1000 query_hash=1494052604
Jan 22 01:57:53 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:53.35494722Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=false table=index_20110 wait_for_lock=12.133µs
Jan 22 01:57:53 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:53.35496327Z caller=table_manager.go:204 index-store=tsdb-2024-05-30 msg="downloading all files for table" table=index_20110
Jan 22 01:57:53 uut-ct0 loki[6265]: ts=2025-01-22T01:57:53.355298292Z caller=spanlogger.go:111 table-name=index_20110 user=fake caller=log.go:168 level=info msg="init index set" duration=166.121µs success=true
Jan 22 01:57:53 uut-ct0 loki[6265]: ts=2025-01-22T01:57:53.355304197Z caller=spanlogger.go:111 table-name=index_20110 user-id=fake user=fake caller=log.go:168 level=info msg="init index set" duration=94.236µs success=true
Jan 22 01:57:53 uut-ct0 loki[6265]: ts=2025-01-22T01:57:53.355319432Z caller=spanlogger.go:111 table-name=index_20110 user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=166.121µs
Jan 22 01:57:53 uut-ct0 loki[6265]: ts=2025-01-22T01:57:53.355329761Z caller=spanlogger.go:111 table-name=index_20110 user-id=fake user=fake caller=log.go:168 level=info msg="downloaded index set at query time" duration=94.236µs
Jan 22 01:57:53 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:53.355581966Z caller=metrics.go:409 org_id=fake traceID=346ea8fefd904e88 latency=fast query_type=stats start=2025-01-22T01:52:23Z end=2025-01-22T01:57:53Z start_delta=5m30.355580263s end_delta=355.580463ms length=5m30s duration=775.209µs status=200 query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 total_entries=1
Jan 22 01:57:53 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:53.356967481Z caller=engine.go:263 component=querier org_id=fake traceID=346ea8fefd904e88 msg="executing query" query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 type=range length=5m0s step=1s
Jan 22 01:57:53 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:53.359291386Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20110 wait_for_lock=551ns
Jan 22 01:57:53 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:53.359591657Z caller=metrics.go:237 component=querier org_id=fake traceID=346ea8fefd904e88 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.006564093s end_delta=6.564243ms step=1s duration=2.576897ms status=200 limit=2 returned_lines=2 throughput=68MB total_bytes=176kB total_bytes_structured_metadata=13kB lines_per_second=617021 total_lines=1590 post_filter_lines=1590 total_entries=2 store_chunks_download_time=0s queue_time=37.35µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=107.98µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=20 ingester_requests=1 ingester_chunk_head_bytes=176kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1590 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 22 01:57:53 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:53.360841722Z caller=metrics.go:237 component=frontend org_id=fake traceID=346ea8fefd904e88 latency=fast query="{job=\"loki.source.journal.read\"}" query_hash=1494052604 query_type=limited range_type=range length=5m0s start_delta=5m0.007820279s end_delta=7.82041ms step=1s duration=6.601137ms status=200 limit=2 returned_lines=0 throughput=27MB total_bytes=176kB total_bytes_structured_metadata=13kB lines_per_second=240867 total_lines=1590 post_filter_lines=1590 total_entries=2 store_chunks_download_time=0s queue_time=37µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=107.98µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=20 ingester_requests=1 ingester_chunk_head_bytes=176kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1590 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 22 01:57:54 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:54.067678925Z caller=roundtrip.go:359 org_id=fake traceID=49a13003a711925f msg="executing query" type=range query="{job=~\"loki.*|systemd-journal|alloy.*\"}" start=2025-01-22T01:52:53Z end=2025-01-22T01:57:54.066554205Z start_delta=5m1.067676761s end_delta=1.122716ms length=5m1.066554205s step=1000 query_hash=678938088
Jan 22 01:57:54 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:54.068301995Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20110 wait_for_lock=1.312µs
Jan 22 01:57:54 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:54.068448759Z caller=metrics.go:409 org_id=fake traceID=49a13003a711925f latency=fast query_type=stats start=2025-01-22T01:52:23Z end=2025-01-22T01:57:54Z start_delta=5m31.068446926s end_delta=68.447076ms length=5m31s duration=241.561µs status=200 query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 total_entries=1
Jan 22 01:57:54 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:54.069202828Z caller=engine.go:263 component=querier org_id=fake traceID=49a13003a711925f msg="executing query" query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 type=range length=5m1.066554205s step=1s
Jan 22 01:57:54 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:54.071334548Z caller=table_manager.go:194 index-store=tsdb-2024-05-30 msg="get or create table" found=true table=index_20110 wait_for_lock=672ns
Jan 22 01:57:54 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:54.071616679Z caller=metrics.go:237 component=querier org_id=fake traceID=49a13003a711925f latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m1.066554205s start_delta=5m1.071607332s end_delta=5.053267ms step=1s duration=2.375199ms status=200 limit=10 returned_lines=10 throughput=77MB total_bytes=184kB total_bytes_structured_metadata=13kB lines_per_second=680785 total_lines=1617 post_filter_lines=1617 total_entries=10 store_chunks_download_time=0s queue_time=58.531µs splits=0 shards=0 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=105.422µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=20 ingester_requests=1 ingester_chunk_head_bytes=184kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1617 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
Jan 22 01:57:54 uut-ct0 loki[6265]: level=info ts=2025-01-22T01:57:54.072294369Z caller=metrics.go:237 component=frontend org_id=fake traceID=49a13003a711925f latency=fast query="{job=~\"loki.*|systemd-journal|alloy.*\"}" query_hash=678938088 query_type=limited range_type=range length=5m1.066554205s start_delta=5m1.072281405s end_delta=5.72735ms step=1s duration=4.421682ms status=200 limit=10 returned_lines=0 throughput=42MB total_bytes=184kB total_bytes_structured_metadata=13kB lines_per_second=365697 total_lines=1617 post_filter_lines=1617 total_entries=10 store_chunks_download_time=0s queue_time=59µs splits=0 shards=1 query_referenced_structured_metadata=false pipeline_wrapper_filtered_lines=0 chunk_refs_fetch_time=105.422µs cache_chunk_req=0 cache_chunk_hit=0 cache_chunk_bytes_stored=0 cache_chunk_bytes_fetched=0 cache_chunk_download_time=0s cache_index_req=0 cache_index_hit=0 cache_index_download_time=0s cache_stats_results_req=0 cache_stats_results_hit=0 cache_stats_results_download_time=0s cache_volume_results_req=0 cache_volume_results_hit=0 cache_volume_results_download_time=0s cache_result_req=0 cache_result_hit=0 cache_result_download_time=0s cache_result_query_length_served=0s cardinality_estimate=0 ingester_chunk_refs=0 ingester_chunk_downloaded=0 ingester_chunk_matches=20 ingester_requests=1 ingester_chunk_head_bytes=184kB ingester_chunk_compressed_bytes=0B ingester_chunk_decompressed_bytes=0B ingester_post_filter_lines=1617 congestion_control_latency=0s index_total_chunks=0 index_post_bloom_filter_chunks=0 index_bloom_filter_ratio=0.00 index_used_bloom_filters=false index_shard_resolver_duration=0s disable_pipeline_wrappers=false has_labelfilter_before_parser=false
```
</details>

<details>
<summary><b>ALLOY Logs</b></summary>

```
Jan 22 01:57:11 uut-ct0 systemd[1]: Started alloy.service - Vendor-agnostic OpenTelemetry Collector distribution with programmable pipelines.
Jan 22 01:57:11 uut-ct0 alloy[6355]: ts=2025-01-22T01:57:11.563947461Z level=info "boringcrypto enabled"=false
Jan 22 01:57:11 uut-ct0 alloy[6355]: ts=2025-01-22T01:57:11.56087264Z level=info source=/go/pkg/mod/github.com/!kim!machine!gun/automemlimit@v0.6.0/memlimit/memlimit.go:170 msg="memory is not limited, skipping: %v" package=github.com/KimMachineGun/automemlimit/memlimit !BADKEY="memory is not limited"
Jan 22 01:57:11 uut-ct0 alloy[6355]: ts=2025-01-22T01:57:11.56401099Z level=info msg="no peer discovery configured: both join and discover peers are empty" service=cluster
Jan 22 01:57:11 uut-ct0 alloy[6355]: ts=2025-01-22T01:57:11.564018765Z level=info msg="starting complete graph evaluation" controller_path=/ controller_id="" trace_id=5f3a20ce5bc65af6a898412b4945c75d
Jan 22 01:57:11 uut-ct0 alloy[6355]: ts=2025-01-22T01:57:11.564031318Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=5f3a20ce5bc65af6a898412b4945c75d node_id=loki.relabel.journal duration=202.619µs
Jan 22 01:57:11 uut-ct0 alloy[6355]: ts=2025-01-22T01:57:11.564041697Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=5f3a20ce5bc65af6a898412b4945c75d node_id=tracing duration=5.01µs
Jan 22 01:57:11 uut-ct0 alloy[6355]: ts=2025-01-22T01:57:11.564050093Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=5f3a20ce5bc65af6a898412b4945c75d node_id=otel duration=1.854µs
Jan 22 01:57:11 uut-ct0 alloy[6355]: ts=2025-01-22T01:57:11.564058148Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=5f3a20ce5bc65af6a898412b4945c75d node_id=loki.write.localhost duration=543.815µs
Jan 22 01:57:11 uut-ct0 alloy[6355]: ts=2025-01-22T01:57:11.564066644Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=5f3a20ce5bc65af6a898412b4945c75d node_id=loki.source.journal.read duration=1.427476ms
Jan 22 01:57:11 uut-ct0 alloy[6355]: ts=2025-01-22T01:57:11.564127928Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=5f3a20ce5bc65af6a898412b4945c75d node_id=logging duration=203.81µs
Jan 22 01:57:11 uut-ct0 alloy[6355]: ts=2025-01-22T01:57:11.564183452Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=5f3a20ce5bc65af6a898412b4945c75d node_id=remotecfg duration=40.986µs
Jan 22 01:57:11 uut-ct0 alloy[6355]: ts=2025-01-22T01:57:11.564209611Z level=info msg="applying non-TLS config to HTTP server" service=http
Jan 22 01:57:11 uut-ct0 alloy[6355]: ts=2025-01-22T01:57:11.564218237Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=5f3a20ce5bc65af6a898412b4945c75d node_id=http duration=17.814µs
Jan 22 01:57:11 uut-ct0 alloy[6355]: ts=2025-01-22T01:57:11.564236992Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=5f3a20ce5bc65af6a898412b4945c75d node_id=cluster duration=4.559µs
Jan 22 01:57:11 uut-ct0 alloy[6355]: ts=2025-01-22T01:57:11.564260756Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=5f3a20ce5bc65af6a898412b4945c75d node_id=livedebugging duration=11.892µs
Jan 22 01:57:11 uut-ct0 alloy[6355]: ts=2025-01-22T01:57:11.564285362Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=5f3a20ce5bc65af6a898412b4945c75d node_id=ui duration=4.839µs
Jan 22 01:57:11 uut-ct0 alloy[6355]: ts=2025-01-22T01:57:11.564304057Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=5f3a20ce5bc65af6a898412b4945c75d node_id=labelstore duration=6.953µs
Jan 22 01:57:11 uut-ct0 alloy[6355]: ts=2025-01-22T01:57:11.564315589Z level=info msg="finished complete graph evaluation" controller_path=/ controller_id="" trace_id=5f3a20ce5bc65af6a898412b4945c75d duration=2.654136ms
Jan 22 01:57:11 uut-ct0 alloy[6355]: ts=2025-01-22T01:57:11.564752655Z level=info msg="scheduling loaded components and services"
Jan 22 01:57:11 uut-ct0 alloy[6355]: ts=2025-01-22T01:57:11.565503477Z level=info msg="now listening for http traffic" service=http addr=0.0.0.0:12345
Jan 22 01:57:11 uut-ct0 alloy[6355]: ts=2025-01-22T01:57:11.565631285Z level=info msg="starting cluster node" service=cluster peers_count=0 peers="" advertise_addr=127.0.0.1:12345
Jan 22 01:57:11 uut-ct0 alloy[6355]: ts=2025-01-22T01:57:11.5658947Z level=info msg="peers changed" service=cluster peers_count=1 peers=uut-ct0
```
</details>


## Process Information

<details>
<summary><b>INFLUXD Processes</b></summary>

```
COMMAND  PID     USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
influxd 6094 influxdb  cwd       DIR               0,57      4096 227623 /
influxd 6094 influxdb  rtd       DIR               0,57      4096 227623 /
influxd 6094 influxdb  txt       REG               0,57 121321064 626705 /usr/bin/influxd
influxd 6094 influxdb  mem       REG               0,57   4194304 626767 /var/lib/influxdb/engine/data/e2a81f9245e8ce58/_series/07/0000
influxd 6094 influxdb  mem       REG               0,57   4194304 626766 /var/lib/influxdb/engine/data/e2a81f9245e8ce58/_series/06/0000
influxd 6094 influxdb  mem       REG               0,57   4194304 626765 /var/lib/influxdb/engine/data/e2a81f9245e8ce58/_series/05/0000
influxd 6094 influxdb  mem       REG               0,57   4194304 626764 /var/lib/influxdb/engine/data/e2a81f9245e8ce58/_series/04/0000
influxd 6094 influxdb  mem       REG               0,57   4194304 626743 /var/lib/influxdb/engine/data/e2a81f9245e8ce58/_series/03/0000
influxd 6094 influxdb  mem       REG               0,57   4194304 626742 /var/lib/influxdb/engine/data/e2a81f9245e8ce58/_series/02/0000
influxd 6094 influxdb  mem       REG               0,57   4194304 626741 /var/lib/influxdb/engine/data/e2a81f9245e8ce58/_series/01/0000
influxd 6094 influxdb  mem       REG               0,57   4194304 626606 /var/lib/influxdb/engine/data/e2a81f9245e8ce58/_series/00/0000
influxd 6094 influxdb  mem-W     REG               0,57    131072 626636 /var/lib/influxdb/influxd.bolt
influxd 6094 influxdb    0r      CHR                1,3       0t0     56 /dev/null
influxd 6094 influxdb    1u     unix 0xffff8c24c40d6a40       0t0  91081 type=STREAM (CONNECTED)
influxd 6094 influxdb    2u     unix 0xffff8c24c40d6a40       0t0  91081 type=STREAM (CONNECTED)
influxd 6094 influxdb    3uW     REG               0,57    131072 626636 /var/lib/influxdb/influxd.bolt
influxd 6094 influxdb    4u  a_inode               0,14         0  14426 [eventpoll:5,8,9]
influxd 6094 influxdb    5r     FIFO               0,13       0t0  93423 pipe
influxd 6094 influxdb    6w     FIFO               0,13       0t0  93423 pipe
influxd 6094 influxdb    7u      REG               0,57    122880 626662 /var/lib/influxdb/influxd.sqlite
influxd 6094 influxdb    8u     IPv6              92498       0t0    TCP *:8086 (LISTEN)
influxd 6094 influxdb    9u     IPv6              95275       0t0    TCP localhost:8086->localhost:51282 (ESTABLISHED)
influxd 6094 influxdb   10w      REG               0,57   4194304 626606 /var/lib/influxdb/engine/data/e2a81f9245e8ce58/_series/00/0000
influxd 6094 influxdb   11w      REG               0,57   4194304 626741 /var/lib/influxdb/engine/data/e2a81f9245e8ce58/_series/01/0000
influxd 6094 influxdb   12w      REG               0,57   4194304 626742 /var/lib/influxdb/engine/data/e2a81f9245e8ce58/_series/02/0000
influxd 6094 influxdb   13w      REG               0,57   4194304 626743 /var/lib/influxdb/engine/data/e2a81f9245e8ce58/_series/03/0000
influxd 6094 influxdb   14w      REG               0,57   4194304 626764 /var/lib/influxdb/engine/data/e2a81f9245e8ce58/_series/04/0000
influxd 6094 influxdb   15w      REG               0,57   4194304 626765 /var/lib/influxdb/engine/data/e2a81f9245e8ce58/_series/05/0000
influxd 6094 influxdb   16w      REG               0,57   4194304 626766 /var/lib/influxdb/engine/data/e2a81f9245e8ce58/_series/06/0000
influxd 6094 influxdb   17w      REG               0,57   4194304 626767 /var/lib/influxdb/engine/data/e2a81f9245e8ce58/_series/07/0000
influxd 6094 influxdb   18w      REG               0,57        99 626772 /var/lib/influxdb/engine/data/e2a81f9245e8ce58/autogen/1/index/3/L0-00000001.tsl
influxd 6094 influxdb   19w      REG               0,57        81 626773 /var/lib/influxdb/engine/data/e2a81f9245e8ce58/autogen/1/index/1/L0-00000001.tsl
influxd 6094 influxdb   20w      REG               0,57        90 626784 /var/lib/influxdb/engine/data/e2a81f9245e8ce58/autogen/1/index/4/L0-00000001.tsl
influxd 6094 influxdb   21w      REG               0,57        54 626779 /var/lib/influxdb/engine/data/e2a81f9245e8ce58/autogen/1/index/2/L0-00000001.tsl
influxd 6094 influxdb   22w      REG               0,57        81 626781 /var/lib/influxdb/engine/data/e2a81f9245e8ce58/autogen/1/index/0/L0-00000001.tsl
influxd 6094 influxdb   23w      REG               0,57        63 626786 /var/lib/influxdb/engine/data/e2a81f9245e8ce58/autogen/1/index/5/L0-00000001.tsl
influxd 6094 influxdb   24u      REG               0,57     73169 626793 /var/lib/influxdb/engine/wal/e2a81f9245e8ce58/autogen/1/_00001.wal
influxd 6094 influxdb   25w      REG               0,57        72 626790 /var/lib/influxdb/engine/data/e2a81f9245e8ce58/autogen/1/index/7/L0-00000001.tsl
influxd 6094 influxdb   26w      REG               0,57        90 626787 /var/lib/influxdb/engine/data/e2a81f9245e8ce58/autogen/1/index/6/L0-00000001.tsl
```
</details>

<details>
<summary><b>TELEGRAF Processes</b></summary>

```
COMMAND   PID     USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
telegraf 6180 telegraf  cwd       DIR               0,57      4096 227623 /
telegraf 6180 telegraf  rtd       DIR               0,57      4096 227623 /
telegraf 6180 telegraf  txt       REG               0,57 277479576 626735 /usr/bin/telegraf
telegraf 6180 telegraf    0r      CHR                1,3       0t0     56 /dev/null
telegraf 6180 telegraf    1u     unix 0xffff8c24c62e9dc0       0t0  91892 type=STREAM (CONNECTED)
telegraf 6180 telegraf    2u     unix 0xffff8c24c62e9dc0       0t0  91892 type=STREAM (CONNECTED)
telegraf 6180 telegraf    3u     unix 0xffff8c24c62ef700       0t0  91898 type=DGRAM (CONNECTED)
telegraf 6180 telegraf    4u  a_inode               0,14         0  14426 [eventpoll:3,5,20]
telegraf 6180 telegraf    5u  a_inode               0,14         0  14426 [eventfd:31]
telegraf 6180 telegraf    6u  a_inode               0,14         0  14426 [pidfd:1]
telegraf 6180 telegraf    7u  a_inode               0,14         0  14426 [pidfd:29]
telegraf 6180 telegraf    8u  a_inode               0,14         0  14426 [pidfd:47]
telegraf 6180 telegraf    9u  a_inode               0,14         0  14426 [pidfd:50]
telegraf 6180 telegraf   10u  a_inode               0,14         0  14426 [pidfd:53]
telegraf 6180 telegraf   11u  a_inode               0,14         0  14426 [pidfd]
telegraf 6180 telegraf   12u  a_inode               0,14         0  14426 [pidfd:6094]
telegraf 6180 telegraf   13u  a_inode               0,14         0  14426 [pidfd]
telegraf 6180 telegraf   14u  a_inode               0,14         0  14426 [pidfd]
telegraf 6180 telegraf   15u  a_inode               0,14         0  14426 [pidfd]
telegraf 6180 telegraf   16u  a_inode               0,14         0  14426 [pidfd]
telegraf 6180 telegraf   17u  a_inode               0,14         0  14426 [pidfd]
telegraf 6180 telegraf   18u  a_inode               0,14         0  14426 [pidfd]
telegraf 6180 telegraf   19u  a_inode               0,14         0  14426 [pidfd:6180]
telegraf 6180 telegraf   20u     IPv4              94421       0t0    TCP localhost:51282->localhost:8086 (ESTABLISHED)
```
</details>

<details>
<summary><b>LOKI Processes</b></summary>

```
COMMAND  PID USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
loki    6265 loki  cwd       DIR               0,57      4096 227623 /
loki    6265 loki  rtd       DIR               0,57      4096 227623 /
loki    6265 loki  txt       REG               0,57 102408344 626761 /usr/bin/loki
loki    6265 loki    0r      CHR                1,3       0t0     56 /dev/null
loki    6265 loki    1u     unix 0xffff8c24c62eea40       0t0  95306 type=STREAM (CONNECTED)
loki    6265 loki    2u     unix 0xffff8c24c62eea40       0t0  95306 type=STREAM (CONNECTED)
loki    6265 loki    3u     unix 0xffff8c252ff5d940       0t0  93824 @0002b type=DGRAM (UNCONNECTED)
loki    6265 loki    4u  a_inode               0,14         0  14426 [eventpoll:3,5,6,7,8,9,12,13,14,15,16,17,18,19,20,21,22,25,26,27,28]
loki    6265 loki    5u  a_inode               0,14         0  14426 [eventfd:30]
loki    6265 loki    6u     IPv4              94465       0t0    UDP localhost:36283->localhost:6831 
loki    6265 loki    7u     unix 0xffff8c252ff5d0c0       0t0  93826 type=DGRAM (CONNECTED)
loki    6265 loki    8u     IPv6              95330       0t0    TCP *:3100 (LISTEN)
loki    6265 loki    9u     IPv6              95331       0t0    TCP *:9095 (LISTEN)
loki    6265 loki   10w      REG               0,57         0 626794 /tmp/loki/tsdb-shipper-active/wal/filesystem_2024-05-30/1737511030/00000000
loki    6265 loki   11w      REG               0,57    227687 626795 /tmp/loki/wal/00000001
loki    6265 loki   12u     IPv4              95524       0t0    TCP localhost:50156->localhost:9095 (ESTABLISHED)
loki    6265 loki   13u     IPv6              94656       0t0    TCP localhost:9095->localhost:50156 (ESTABLISHED)
loki    6265 loki   14u     IPv4              94667       0t0    TCP localhost:50162->localhost:9095 (ESTABLISHED)
loki    6265 loki   15u     IPv6              96491       0t0    TCP localhost:9095->localhost:50162 (ESTABLISHED)
loki    6265 loki   16u     IPv6              94821       0t0    TCP localhost:3100->localhost:60086 (ESTABLISHED)
loki    6265 loki   17u     IPv4              97322       0t0    TCP localhost:50174->localhost:9095 (ESTABLISHED)
loki    6265 loki   18u     IPv6              94823       0t0    TCP localhost:9095->localhost:50174 (ESTABLISHED)
loki    6265 loki   19u     IPv4              96887       0t0    TCP localhost:36758->localhost:9095 (ESTABLISHED)
loki    6265 loki   20u     IPv6              95850       0t0    TCP localhost:9095->localhost:36758 (ESTABLISHED)
loki    6265 loki   21u     IPv4              98071       0t0    TCP localhost:36766->localhost:9095 (ESTABLISHED)
loki    6265 loki   22u     IPv6              98372       0t0    TCP localhost:9095->localhost:36766 (ESTABLISHED)
loki    6265 loki   23u  a_inode               0,14         0  14426 [pidfd:6265]
loki    6265 loki   25u     IPv4             125609       0t0    TCP uut-ct0:39754->uut-ct0:9095 (ESTABLISHED)
loki    6265 loki   26u     IPv6             125610       0t0    TCP uut-ct0:9095->uut-ct0:39754 (ESTABLISHED)
loki    6265 loki   27u     IPv4             125612       0t0    TCP localhost:49948->localhost:9095 (ESTABLISHED)
loki    6265 loki   28u     IPv6             126087       0t0    TCP localhost:9095->localhost:49948 (ESTABLISHED)
```
</details>

<details>
<summary><b>ALLOY Processes</b></summary>

```
COMMAND  PID  USER   FD      TYPE             DEVICE  SIZE/OFF   NODE NAME
alloy   6355 alloy  cwd       DIR               0,57      4096 661296 /var/lib/alloy
alloy   6355 alloy  rtd       DIR               0,57      4096 227623 /
alloy   6355 alloy  txt       REG               0,57 303806752 626768 /usr/bin/alloy
alloy   6355 alloy  mem       REG               0,57   8388608 204994 /var/log/journal/3524fbc5ac87493c8aaf1be0cf2f87da/system.journal
alloy   6355 alloy  mem       REG               0,57    157768 543282 /usr/lib/x86_64-linux-gnu/libgpg-error.so.0.33.1
alloy   6355 alloy  mem       REG               0,57    149952 543288 /usr/lib/x86_64-linux-gnu/liblz4.so.1.9.4
alloy   6355 alloy  mem       REG               0,57    763816 543354 /usr/lib/x86_64-linux-gnu/libzstd.so.1.5.4
alloy   6355 alloy  mem       REG               0,57    190456 543290 /usr/lib/x86_64-linux-gnu/liblzma.so.5.4.1
alloy   6355 alloy  mem       REG               0,57   1332480 543276 /usr/lib/x86_64-linux-gnu/libgcrypt.so.20.4.1
alloy   6355 alloy  mem       REG               0,57     47288 543256 /usr/lib/x86_64-linux-gnu/libcap.so.2.66
alloy   6355 alloy  mem       REG               0,57    844736 543333 /usr/lib/x86_64-linux-gnu/libsystemd.so.0.35.0
alloy   6355 alloy  mem       REG               0,57   1922136 543250 /usr/lib/x86_64-linux-gnu/libc.so.6
alloy   6355 alloy  mem       REG               0,57     14480 543264 /usr/lib/x86_64-linux-gnu/libdl.so.2
alloy   6355 alloy  mem       REG               0,57     14480 543318 /usr/lib/x86_64-linux-gnu/libpthread.so.0
alloy   6355 alloy  mem       REG               0,57    210904 543232 /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2
alloy   6355 alloy    0r      CHR                1,3       0t0     56 /dev/null
alloy   6355 alloy    1u     unix 0xffff8c24c62e9100       0t0  95500 type=STREAM (CONNECTED)
alloy   6355 alloy    2u     unix 0xffff8c24c62e9100       0t0  95500 type=STREAM (CONNECTED)
alloy   6355 alloy    3u     IPv6              95521       0t0    TCP *:12345 (LISTEN)
alloy   6355 alloy    4u  a_inode               0,14         0  14426 [eventpoll:3,5,9]
alloy   6355 alloy    5r     FIFO               0,13       0t0  95505 pipe
alloy   6355 alloy    6w     FIFO               0,13       0t0  95505 pipe
alloy   6355 alloy    7r  a_inode               0,14         0  14426 inotify
alloy   6355 alloy    8r      REG               0,57   8388608 204994 /var/log/journal/3524fbc5ac87493c8aaf1be0cf2f87da/system.journal
alloy   6355 alloy    9u     IPv4              97321       0t0    TCP localhost:60086->localhost:3100 (ESTABLISHED)
```
</details>

