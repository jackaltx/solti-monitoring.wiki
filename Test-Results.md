# Test Results: 2024-12-17T03:05:02Z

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

## Details
<details>
<summary>Latest Log Entries</summary>

```
=== influxdb ===
Dec 17 03:02:54 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 03:02:57 instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 17 03:02:57 instance influxd-systemd-start.sh[2406]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 17 03:02:57 instance influxd-systemd-start.sh[2405]: ts=2024-12-17T03:02:57.255209Z lvl=info msg="Welcome to InfluxDB" log_id=0tWdwwul000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Dec 17 03:02:57 instance influxd-systemd-start.sh[2405]: ts=2024-12-17T03:02:57.257633Z lvl=info msg="Resources opened" log_id=0tWdwwul000 service=bolt path=/var/lib/influxdb/influxd.bolt
Dec 17 03:02:57 instance influxd-systemd-start.sh[2405]: ts=2024-12-17T03:02:57.257699Z lvl=info msg="Resources opened" log_id=0tWdwwul000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Dec 17 03:02:57 instance influxd-systemd-start.sh[2405]: ts=2024-12-17T03:02:57.258217Z lvl=info msg="Bringing up metadata migrations" log_id=0tWdwwul000 service="KV migrations" migration_count=20
Dec 17 03:02:57 instance influxd-systemd-start.sh[2420]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 17 03:02:57 instance influxd-systemd-start.sh[2405]: ts=2024-12-17T03:02:57.303231Z lvl=info msg="Bringing up metadata migrations" log_id=0tWdwwul000 service="SQL migrations" migration_count=8
Dec 17 03:02:57 instance influxd-systemd-start.sh[2405]: ts=2024-12-17T03:02:57.334559Z lvl=info msg="Using data dir" log_id=0tWdwwul000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Dec 17 03:02:57 instance influxd-systemd-start.sh[2405]: ts=2024-12-17T03:02:57.334721Z lvl=info msg="Compaction settings" log_id=0tWdwwul000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Dec 17 03:02:57 instance influxd-systemd-start.sh[2405]: ts=2024-12-17T03:02:57.334734Z lvl=info msg="Open store (start)" log_id=0tWdwwul000 service=storage-engine service=store op_name=tsdb_open op_event=start
Dec 17 03:02:57 instance influxd-systemd-start.sh[2405]: ts=2024-12-17T03:02:57.334815Z lvl=info msg="Open store (end)" log_id=0tWdwwul000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.081ms
Dec 17 03:02:57 instance influxd-systemd-start.sh[2405]: ts=2024-12-17T03:02:57.334864Z lvl=info msg="Starting retention policy enforcement service" log_id=0tWdwwul000 service=retention check_interval=30m
Dec 17 03:02:57 instance influxd-systemd-start.sh[2405]: ts=2024-12-17T03:02:57.334877Z lvl=info msg="Starting precreation service" log_id=0tWdwwul000 service=shard-precreation check_interval=10m advance_period=30m
Dec 17 03:02:57 instance influxd-systemd-start.sh[2405]: ts=2024-12-17T03:02:57.335551Z lvl=info msg="Starting query controller" log_id=0tWdwwul000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Dec 17 03:02:57 instance influxd-systemd-start.sh[2405]: ts=2024-12-17T03:02:57.336926Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0tWdwwul000 max_select_point=0 max_select_series=0 max_select_buckets=0
Dec 17 03:02:57 instance influxd-systemd-start.sh[2430]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 17 03:02:57 instance influxd-systemd-start.sh[2405]: ts=2024-12-17T03:02:57.340686Z lvl=info msg=Listening log_id=0tWdwwul000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Dec 17 03:02:57 instance influxd-systemd-start.sh[2404]: InfluxDB started
Dec 17 03:02:57 instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 17 03:03:21 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 03:03:21 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 03:03:39 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 03:03:39 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 03:03:39 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 03:03:39 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 03:03:52 instance systemd[1]: Stopping influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 17 03:03:52 instance systemd[1]: influxdb.service: Deactivated successfully.
Dec 17 03:03:52 instance systemd[1]: Stopped influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 17 03:03:52 instance systemd[1]: Starting influxdb.service - InfluxDB is an open-source, distributed, time series database...
Dec 17 03:03:52 instance influxd-systemd-start.sh[6571]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 17 03:03:52 instance influxd-systemd-start.sh[6570]: ts=2024-12-17T03:03:52.536045Z lvl=info msg="Welcome to InfluxDB" log_id=0tWd~Jql000 version=v2.7.11 commit=fbf5d4ab5e build_date=2024-12-02T17:48:15Z log_level=info
Dec 17 03:03:52 instance influxd-systemd-start.sh[6570]: ts=2024-12-17T03:03:52.536670Z lvl=info msg="Resources opened" log_id=0tWd~Jql000 service=bolt path=/var/lib/influxdb/influxd.bolt
Dec 17 03:03:52 instance influxd-systemd-start.sh[6570]: ts=2024-12-17T03:03:52.536737Z lvl=info msg="Resources opened" log_id=0tWd~Jql000 service=sqlite path=/var/lib/influxdb/influxd.sqlite
Dec 17 03:03:52 instance influxd-systemd-start.sh[6570]: ts=2024-12-17T03:03:52.539050Z lvl=info msg="Checking InfluxDB metadata for prior version." log_id=0tWd~Jql000 bolt_path=/var/lib/influxdb/influxd.bolt
Dec 17 03:03:52 instance influxd-systemd-start.sh[6570]: ts=2024-12-17T03:03:52.539149Z lvl=info msg="Using data dir" log_id=0tWd~Jql000 service=storage-engine service=store path=/var/lib/influxdb/engine/data
Dec 17 03:03:52 instance influxd-systemd-start.sh[6570]: ts=2024-12-17T03:03:52.539165Z lvl=info msg="Compaction settings" log_id=0tWd~Jql000 service=storage-engine service=store max_concurrent_compactions=2 throughput_bytes_per_second=50331648 throughput_bytes_per_second_burst=50331648
Dec 17 03:03:52 instance influxd-systemd-start.sh[6570]: ts=2024-12-17T03:03:52.539173Z lvl=info msg="Open store (start)" log_id=0tWd~Jql000 service=storage-engine service=store op_name=tsdb_open op_event=start
Dec 17 03:03:52 instance influxd-systemd-start.sh[6570]: ts=2024-12-17T03:03:52.539213Z lvl=info msg="Open store (end)" log_id=0tWd~Jql000 service=storage-engine service=store op_name=tsdb_open op_event=end op_elapsed=0.041ms
Dec 17 03:03:52 instance influxd-systemd-start.sh[6570]: ts=2024-12-17T03:03:52.539239Z lvl=info msg="Starting retention policy enforcement service" log_id=0tWd~Jql000 service=retention check_interval=30m
Dec 17 03:03:52 instance influxd-systemd-start.sh[6570]: ts=2024-12-17T03:03:52.539249Z lvl=info msg="Starting precreation service" log_id=0tWd~Jql000 service=shard-precreation check_interval=10m advance_period=30m
Dec 17 03:03:52 instance influxd-systemd-start.sh[6570]: ts=2024-12-17T03:03:52.539813Z lvl=info msg="Starting query controller" log_id=0tWd~Jql000 service=storage-reads concurrency_quota=1024 initial_memory_bytes_quota_per_query=9223372036854775807 memory_bytes_quota_per_query=9223372036854775807 max_memory_bytes=0 queue_size=1024
Dec 17 03:03:52 instance influxd-systemd-start.sh[6570]: ts=2024-12-17T03:03:52.541245Z lvl=info msg="Configuring InfluxQL statement executor (zeros indicate unlimited)." log_id=0tWd~Jql000 max_select_point=0 max_select_series=0 max_select_buckets=0
Dec 17 03:03:52 instance influxd-systemd-start.sh[6570]: ts=2024-12-17T03:03:52.544654Z lvl=info msg=Listening log_id=0tWd~Jql000 service=tcp-listener transport=http addr=0.0.0.0:8086 port=8086
Dec 17 03:03:52 instance influxd-systemd-start.sh[6585]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 17 03:03:52 instance influxd-systemd-start.sh[6596]: Command "print-config" is deprecated, use the influx-cli command server-config to display the configuration values from the running server
Dec 17 03:03:52 instance influxd-systemd-start.sh[6569]: InfluxDB started
Dec 17 03:03:52 instance systemd[1]: Started influxdb.service - InfluxDB is an open-source, distributed, time series database.
Dec 17 03:03:53 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 03:04:03 instance influxd-systemd-start.sh[6570]: ts=2024-12-17T03:04:03.313158Z lvl=info msg="index opened with 8 partitions" log_id=0tWd~Jql000 service=storage-engine index=tsi
Dec 17 03:04:03 instance influxd-systemd-start.sh[6570]: ts=2024-12-17T03:04:03.313532Z lvl=info msg="loading changes (start)" log_id=0tWd~Jql000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/6c15e6cd536a4b35/autogen/1/fields.idxl op_event=start
Dec 17 03:04:03 instance influxd-systemd-start.sh[6570]: ts=2024-12-17T03:04:03.313574Z lvl=info msg="loading changes (end)" log_id=0tWd~Jql000 service=storage-engine engine=tsm1 op_name="field indices" path=/var/lib/influxdb/engine/data/6c15e6cd536a4b35/autogen/1/fields.idxl op_event=end op_elapsed=0.052ms
Dec 17 03:04:03 instance influxd-systemd-start.sh[6570]: ts=2024-12-17T03:04:03.313772Z lvl=info msg="Reindexing TSM data" log_id=0tWd~Jql000 service=storage-engine engine=tsm1 db_shard_id=1
Dec 17 03:04:03 instance influxd-systemd-start.sh[6570]: ts=2024-12-17T03:04:03.313783Z lvl=info msg="Reindexing WAL data" log_id=0tWd~Jql000 service=storage-engine engine=tsm1 db_shard_id=1
Dec 17 03:04:03 instance influxd-systemd-start.sh[6570]: ts=2024-12-17T03:04:03.321615Z lvl=info msg="saving field index changes (start)" log_id=0tWd~Jql000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Dec 17 03:04:03 instance influxd-systemd-start.sh[6570]: ts=2024-12-17T03:04:03.322726Z lvl=info msg="saving field index changes (end)" log_id=0tWd~Jql000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=1.127ms
Dec 17 03:04:13 instance influxd-systemd-start.sh[6570]: ts=2024-12-17T03:04:13.300586Z lvl=info msg="saving field index changes (start)" log_id=0tWd~Jql000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=start
Dec 17 03:04:13 instance influxd-systemd-start.sh[6570]: ts=2024-12-17T03:04:13.301317Z lvl=info msg="saving field index changes (end)" log_id=0tWd~Jql000 service=storage-engine engine=tsm1 op_name=MeasurementFieldSet op_event=end op_elapsed=0.740ms
Dec 17 03:04:22 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring: 
Dec 17 03:04:23 instance systemd[1]: /etc/systemd/system/influxdb.service.d/override.conf:3: Failed to parse mode value, ignoring:

=== telegraf ===
Dec 17 03:03:21 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 03:03:21 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 03:03:39 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 03:03:39 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 03:03:39 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 03:03:39 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 03:03:53 instance systemd[1]: Starting telegraf.service - Telegraf...
Dec 17 03:03:53 instance telegraf[6665]: 2024-12-17T03:03:53Z I! Loading config: /etc/telegraf/telegraf.conf
Dec 17 03:03:53 instance telegraf[6665]: 2024-12-17T03:03:53Z I! Loading config: /etc/telegraf/telegraf.d/inputs.conf
Dec 17 03:03:53 instance telegraf[6665]: 2024-12-17T03:03:53Z I! Loading config: /etc/telegraf/telegraf.d/output-localhost.conf
Dec 17 03:03:53 instance telegraf[6665]: 2024-12-17T03:03:53Z I! Loading config: /etc/telegraf/telegraf.d/ping.conf
Dec 17 03:03:53 instance telegraf[6665]: 2024-12-17T03:03:53Z I! Starting Telegraf 1.33.0 brought to you by InfluxData the makers of InfluxDB
Dec 17 03:03:53 instance telegraf[6665]: 2024-12-17T03:03:53Z I! Available plugins: 236 inputs, 9 aggregators, 33 processors, 26 parsers, 63 outputs, 6 secret-stores
Dec 17 03:03:53 instance telegraf[6665]: 2024-12-17T03:03:53Z I! Loaded inputs: cpu (2x) disk (2x) diskio (2x) interrupts kernel (2x) linux_sysctl_fs mem (2x) net netstat nstat ping processes (2x) swap (2x) system (2x)
Dec 17 03:03:53 instance telegraf[6665]: 2024-12-17T03:03:53Z I! Loaded aggregators:
Dec 17 03:03:53 instance telegraf[6665]: 2024-12-17T03:03:53Z I! Loaded processors:
Dec 17 03:03:53 instance telegraf[6665]: 2024-12-17T03:03:53Z I! Loaded secretstores:
Dec 17 03:03:53 instance telegraf[6665]: 2024-12-17T03:03:53Z I! Loaded outputs: influxdb_v2
Dec 17 03:03:53 instance telegraf[6665]: 2024-12-17T03:03:53Z I! Tags enabled: host=instance
Dec 17 03:03:53 instance telegraf[6665]: 2024-12-17T03:03:53Z I! [agent] Config: Interval:10s, Quiet:false, Hostname:"instance", Flush Interval:10s
Dec 17 03:03:53 instance telegraf[6665]: 2024-12-17T03:03:53Z W! DeprecationWarning: Value "false" for option "ignore_protocol_stats" of plugin "inputs.net" deprecated since version 1.27.3 and will be removed in 1.36.0: use the 'inputs.nstat' plugin instead for protocol stats
Dec 17 03:03:53 instance systemd[1]: Started telegraf.service - Telegraf.
Dec 17 03:03:53 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 03:04:00 instance telegraf[6665]: 2024-12-17T03:04:00Z E! [inputs.ping] Error in plugin: host "www.google.com": exec: "ping": executable file not found in $PATH
Dec 17 03:04:00 instance telegraf[6665]: 2024-12-17T03:04:00Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Dec 17 03:04:00 instance telegraf[6665]: 2024-12-17T03:04:00Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Dec 17 03:04:00 instance telegraf[6665]: 2024-12-17T03:04:00Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Dec 17 03:04:00 instance telegraf[6665]: 2024-12-17T03:04:00Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Dec 17 03:04:00 instance telegraf[6665]: 2024-12-17T03:04:00Z W! [inputs.diskio] Unable to gather disk name for "sdb15": error reading /dev/.udev/db/block:sdb15: stat /dev/.udev/db/block:sdb15: no such file or directory
Dec 17 03:04:00 instance telegraf[6665]: 2024-12-17T03:04:00Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Dec 17 03:04:00 instance telegraf[6665]: 2024-12-17T03:04:00Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Dec 17 03:04:00 instance telegraf[6665]: 2024-12-17T03:04:00Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Dec 17 03:04:00 instance telegraf[6665]: 2024-12-17T03:04:00Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Dec 17 03:04:00 instance telegraf[6665]: 2024-12-17T03:04:00Z W! [inputs.diskio] Unable to gather disk name for "sdb14": error reading /dev/.udev/db/block:sdb14: stat /dev/.udev/db/block:sdb14: no such file or directory
Dec 17 03:04:00 instance telegraf[6665]: 2024-12-17T03:04:00Z E! [inputs.ping] Error in plugin: host "8.8.8.8": exec: "ping": executable file not found in $PATH
Dec 17 03:04:00 instance telegraf[6665]: 2024-12-17T03:04:00Z E! [inputs.ping] Error in plugin: host "angela.lavnet.net": exec: "ping": executable file not found in $PATH
Dec 17 03:04:00 instance telegraf[6665]: 2024-12-17T03:04:00Z E! [inputs.ping] Error in plugin: host "1.1.1.1": exec: "ping": executable file not found in $PATH
Dec 17 03:04:00 instance telegraf[6665]: 2024-12-17T03:04:00Z E! [inputs.ping] Error in plugin: host "192.168.101.254": exec: "ping": executable file not found in $PATH
Dec 17 03:04:00 instance telegraf[6665]: 2024-12-17T03:04:00Z E! [inputs.ping] Error in plugin: host "192.168.101.80": exec: "ping": executable file not found in $PATH
Dec 17 03:04:00 instance telegraf[6665]: 2024-12-17T03:04:00Z W! [inputs.diskio] Unable to gather disk name for "loop0": error reading /dev/.udev/db/block:loop0: stat /dev/.udev/db/block:loop0: no such file or directory
Dec 17 03:04:00 instance telegraf[6665]: 2024-12-17T03:04:00Z W! [inputs.diskio] Unable to gather disk name for "loop1": error reading /dev/.udev/db/block:loop1: stat /dev/.udev/db/block:loop1: no such file or directory
Dec 17 03:04:00 instance telegraf[6665]: 2024-12-17T03:04:00Z W! [inputs.diskio] Unable to gather disk name for "loop2": error reading /dev/.udev/db/block:loop2: stat /dev/.udev/db/block:loop2: no such file or directory
Dec 17 03:04:00 instance telegraf[6665]: 2024-12-17T03:04:00Z W! [inputs.diskio] Unable to gather disk name for "sdb15": error reading /dev/.udev/db/block:sdb15: stat /dev/.udev/db/block:sdb15: no such file or directory
Dec 17 03:04:00 instance telegraf[6665]: 2024-12-17T03:04:00Z W! [inputs.diskio] Unable to gather disk name for "loop3": error reading /dev/.udev/db/block:loop3: stat /dev/.udev/db/block:loop3: no such file or directory
Dec 17 03:04:00 instance telegraf[6665]: 2024-12-17T03:04:00Z W! [inputs.diskio] Unable to gather disk name for "sda": error reading /dev/.udev/db/block:sda: stat /dev/.udev/db/block:sda: no such file or directory
Dec 17 03:04:00 instance telegraf[6665]: 2024-12-17T03:04:00Z W! [inputs.diskio] Unable to gather disk name for "sda1": error reading /dev/.udev/db/block:sda1: stat /dev/.udev/db/block:sda1: no such file or directory
Dec 17 03:04:00 instance telegraf[6665]: 2024-12-17T03:04:00Z W! [inputs.diskio] Unable to gather disk name for "sdb": error reading /dev/.udev/db/block:sdb: stat /dev/.udev/db/block:sdb: no such file or directory
Dec 17 03:04:00 instance telegraf[6665]: 2024-12-17T03:04:00Z W! [inputs.diskio] Unable to gather disk name for "sdb1": error reading /dev/.udev/db/block:sdb1: stat /dev/.udev/db/block:sdb1: no such file or directory
Dec 17 03:04:00 instance telegraf[6665]: 2024-12-17T03:04:00Z W! [inputs.diskio] Unable to gather disk name for "sdb14": error reading /dev/.udev/db/block:sdb14: stat /dev/.udev/db/block:sdb14: no such file or directory
Dec 17 03:04:10 instance telegraf[6665]: 2024-12-17T03:04:10Z E! [inputs.ping] Error in plugin: host "www.google.com": exec: "ping": executable file not found in $PATH
Dec 17 03:04:10 instance telegraf[6665]: 2024-12-17T03:04:10Z E! [inputs.ping] Error in plugin: host "angela.lavnet.net": exec: "ping": executable file not found in $PATH
Dec 17 03:04:10 instance telegraf[6665]: 2024-12-17T03:04:10Z E! [inputs.ping] Error in plugin: host "1.1.1.1": exec: "ping": executable file not found in $PATH
Dec 17 03:04:10 instance telegraf[6665]: 2024-12-17T03:04:10Z E! [inputs.ping] Error in plugin: host "8.8.8.8": exec: "ping": executable file not found in $PATH
Dec 17 03:04:10 instance telegraf[6665]: 2024-12-17T03:04:10Z E! [inputs.ping] Error in plugin: host "192.168.101.254": exec: "ping": executable file not found in $PATH
Dec 17 03:04:10 instance telegraf[6665]: 2024-12-17T03:04:10Z E! [inputs.ping] Error in plugin: host "192.168.101.80": exec: "ping": executable file not found in $PATH
Dec 17 03:04:20 instance telegraf[6665]: 2024-12-17T03:04:20Z E! [inputs.ping] Error in plugin: host "www.google.com": exec: "ping": executable file not found in $PATH
Dec 17 03:04:20 instance telegraf[6665]: 2024-12-17T03:04:20Z E! [inputs.ping] Error in plugin: host "8.8.8.8": exec: "ping": executable file not found in $PATH
Dec 17 03:04:20 instance telegraf[6665]: 2024-12-17T03:04:20Z E! [inputs.ping] Error in plugin: host "angela.lavnet.net": exec: "ping": executable file not found in $PATH
Dec 17 03:04:20 instance telegraf[6665]: 2024-12-17T03:04:20Z E! [inputs.ping] Error in plugin: host "192.168.101.254": exec: "ping": executable file not found in $PATH
Dec 17 03:04:20 instance telegraf[6665]: 2024-12-17T03:04:20Z E! [inputs.ping] Error in plugin: host "1.1.1.1": exec: "ping": executable file not found in $PATH
Dec 17 03:04:20 instance telegraf[6665]: 2024-12-17T03:04:20Z E! [inputs.ping] Error in plugin: host "192.168.101.80": exec: "ping": executable file not found in $PATH
Dec 17 03:04:22 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 03:04:23 instance systemd[1]: /lib/systemd/system/telegraf.service:12: Unknown key 'ImportCredential' in section [Service], ignoring.
Dec 17 03:04:30 instance telegraf[6665]: 2024-12-17T03:04:30Z E! [inputs.ping] Error in plugin: host "www.google.com": exec: "ping": executable file not found in $PATH
Dec 17 03:04:30 instance telegraf[6665]: 2024-12-17T03:04:30Z E! [inputs.ping] Error in plugin: host "angela.lavnet.net": exec: "ping": executable file not found in $PATH
Dec 17 03:04:30 instance telegraf[6665]: 2024-12-17T03:04:30Z E! [inputs.ping] Error in plugin: host "1.1.1.1": exec: "ping": executable file not found in $PATH
Dec 17 03:04:30 instance telegraf[6665]: 2024-12-17T03:04:30Z E! [inputs.ping] Error in plugin: host "192.168.101.254": exec: "ping": executable file not found in $PATH
Dec 17 03:04:30 instance telegraf[6665]: 2024-12-17T03:04:30Z E! [inputs.ping] Error in plugin: host "8.8.8.8": exec: "ping": executable file not found in $PATH
Dec 17 03:04:30 instance telegraf[6665]: 2024-12-17T03:04:30Z E! [inputs.ping] Error in plugin: host "192.168.101.80": exec: "ping": executable file not found in $PATH
Dec 17 03:04:40 instance telegraf[6665]: 2024-12-17T03:04:40Z E! [inputs.ping] Error in plugin: host "www.google.com": exec: "ping": executable file not found in $PATH
Dec 17 03:04:40 instance telegraf[6665]: 2024-12-17T03:04:40Z E! [inputs.ping] Error in plugin: host "angela.lavnet.net": exec: "ping": executable file not found in $PATH
Dec 17 03:04:40 instance telegraf[6665]: 2024-12-17T03:04:40Z E! [inputs.ping] Error in plugin: host "1.1.1.1": exec: "ping": executable file not found in $PATH
Dec 17 03:04:40 instance telegraf[6665]: 2024-12-17T03:04:40Z E! [inputs.ping] Error in plugin: host "8.8.8.8": exec: "ping": executable file not found in $PATH
Dec 17 03:04:40 instance telegraf[6665]: 2024-12-17T03:04:40Z E! [inputs.ping] Error in plugin: host "192.168.101.254": exec: "ping": executable file not found in $PATH
Dec 17 03:04:40 instance telegraf[6665]: 2024-12-17T03:04:40Z E! [inputs.ping] Error in plugin: host "192.168.101.80": exec: "ping": executable file not found in $PATH
Dec 17 03:04:50 instance telegraf[6665]: 2024-12-17T03:04:50Z E! [inputs.ping] Error in plugin: host "www.google.com": exec: "ping": executable file not found in $PATH
Dec 17 03:04:50 instance telegraf[6665]: 2024-12-17T03:04:50Z E! [inputs.ping] Error in plugin: host "angela.lavnet.net": exec: "ping": executable file not found in $PATH
Dec 17 03:04:50 instance telegraf[6665]: 2024-12-17T03:04:50Z E! [inputs.ping] Error in plugin: host "1.1.1.1": exec: "ping": executable file not found in $PATH
Dec 17 03:04:50 instance telegraf[6665]: 2024-12-17T03:04:50Z E! [inputs.ping] Error in plugin: host "8.8.8.8": exec: "ping": executable file not found in $PATH
Dec 17 03:04:50 instance telegraf[6665]: 2024-12-17T03:04:50Z E! [inputs.ping] Error in plugin: host "192.168.101.254": exec: "ping": executable file not found in $PATH
Dec 17 03:04:50 instance telegraf[6665]: 2024-12-17T03:04:50Z E! [inputs.ping] Error in plugin: host "192.168.101.80": exec: "ping": executable file not found in $PATH
Dec 17 03:05:00 instance telegraf[6665]: 2024-12-17T03:05:00Z E! [inputs.ping] Error in plugin: host "www.google.com": exec: "ping": executable file not found in $PATH
Dec 17 03:05:00 instance telegraf[6665]: 2024-12-17T03:05:00Z E! [inputs.ping] Error in plugin: host "8.8.8.8": exec: "ping": executable file not found in $PATH
Dec 17 03:05:00 instance telegraf[6665]: 2024-12-17T03:05:00Z E! [inputs.ping] Error in plugin: host "angela.lavnet.net": exec: "ping": executable file not found in $PATH
Dec 17 03:05:00 instance telegraf[6665]: 2024-12-17T03:05:00Z E! [inputs.ping] Error in plugin: host "1.1.1.1": exec: "ping": executable file not found in $PATH
Dec 17 03:05:00 instance telegraf[6665]: 2024-12-17T03:05:00Z E! [inputs.ping] Error in plugin: host "192.168.101.254": exec: "ping": executable file not found in $PATH
Dec 17 03:05:00 instance telegraf[6665]: 2024-12-17T03:05:00Z E! [inputs.ping] Error in plugin: host "192.168.101.80": exec: "ping": executable file not found in $PATH
Dec 17 03:05:10 instance telegraf[6665]: 2024-12-17T03:05:10Z E! [inputs.ping] Error in plugin: host "www.google.com": exec: "ping": executable file not found in $PATH
Dec 17 03:05:10 instance telegraf[6665]: 2024-12-17T03:05:10Z E! [inputs.ping] Error in plugin: host "angela.lavnet.net": exec: "ping": executable file not found in $PATH
Dec 17 03:05:10 instance telegraf[6665]: 2024-12-17T03:05:10Z E! [inputs.ping] Error in plugin: host "1.1.1.1": exec: "ping": executable file not found in $PATH
Dec 17 03:05:10 instance telegraf[6665]: 2024-12-17T03:05:10Z E! [inputs.ping] Error in plugin: host "8.8.8.8": exec: "ping": executable file not found in $PATH
Dec 17 03:05:10 instance telegraf[6665]: 2024-12-17T03:05:10Z E! [inputs.ping] Error in plugin: host "192.168.101.254": exec: "ping": executable file not found in $PATH
Dec 17 03:05:10 instance telegraf[6665]: 2024-12-17T03:05:10Z E! [inputs.ping] Error in plugin: host "192.168.101.80": exec: "ping": executable file not found in $PATH

=== loki ===
Dec 17 03:03:39 instance systemd[1]: Started loki.service - Loki service.
Dec 17 03:03:39 instance loki[5656]: failed parsing config: /etc/loki/config.yml: yaml: unmarshal errors:
Dec 17 03:03:39 instance loki[5656]:   line 41: field enabled not found in type aggregation.Config. Use `-config.expand-env=true` flag if you want to expand environment variables in your config file
Dec 17 03:03:39 instance systemd[1]: loki.service: Main process exited, code=exited, status=1/FAILURE
Dec 17 03:03:39 instance systemd[1]: loki.service: Failed with result 'exit-code'.
Dec 17 03:03:42 instance systemd[1]: loki.service: Scheduled restart job, restart counter is at 1.
Dec 17 03:03:42 instance systemd[1]: Stopped loki.service - Loki service.
Dec 17 03:03:42 instance systemd[1]: Started loki.service - Loki service.
Dec 17 03:03:42 instance loki[5885]: level=error ts=2024-12-17T03:03:42.294350407Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"
Dec 17 03:03:53 instance systemd[1]: Stopping loki.service - Loki service...
Dec 17 03:03:54 instance loki[5885]: level=error ts=2024-12-17T03:03:53.99480623Z caller=compactor.go:534 msg="failed to run compaction" err="context canceled"
Dec 17 03:03:54 instance loki[5885]: level=error ts=2024-12-17T03:03:53.995151664Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9096
Dec 17 03:03:54 instance loki[5885]: level=error ts=2024-12-17T03:03:53.995151855Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9096
Dec 17 03:03:54 instance loki[5885]: level=error ts=2024-12-17T03:03:53.995169797Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9096
Dec 17 03:03:54 instance loki[5885]: level=error ts=2024-12-17T03:03:53.995181208Z caller=scheduler_processor.go:111 component=querier msg="error processing requests from scheduler" err="rpc error: code = Canceled desc = context canceled" addr=127.0.0.1:9096
Dec 17 03:04:22 instance systemd[1]: loki.service: Deactivated successfully.
Dec 17 03:04:22 instance systemd[1]: Stopped loki.service - Loki service.
Dec 17 03:04:22 instance systemd[1]: Started loki.service - Loki service.
Dec 17 03:04:22 instance loki[6754]: level=error ts=2024-12-17T03:04:22.408472459Z caller=ratestore.go:109 msg="error getting ingester clients" err="empty ring"

=== alloy ===
Dec 17 03:04:23 instance systemd[1]: Started alloy.service - Vendor-agnostic OpenTelemetry Collector distribution with programmable pipelines.
Dec 17 03:04:23 instance alloy[6854]: ts=2024-12-17T03:04:23.298838392Z level=info "boringcrypto enabled"=false
Dec 17 03:04:23 instance alloy[6854]: ts=2024-12-17T03:04:23.297900285Z level=info source=/go/pkg/mod/github.com/!kim!machine!gun/automemlimit@v0.6.0/memlimit/memlimit.go:170 msg="memory is not limited, skipping: %v" package=github.com/KimMachineGun/automemlimit/memlimit !BADKEY="memory is not limited"
Dec 17 03:04:23 instance alloy[6854]: ts=2024-12-17T03:04:23.299406079Z level=info msg="no peer discovery configured: both join and discover peers are empty" service=cluster
Dec 17 03:04:23 instance alloy[6854]: ts=2024-12-17T03:04:23.299464007Z level=info msg="starting complete graph evaluation" controller_path=/ controller_id="" trace_id=f8a909864e4cc7617a3b2c303ad3c95f
Dec 17 03:04:23 instance alloy[6854]: ts=2024-12-17T03:04:23.299532385Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=f8a909864e4cc7617a3b2c303ad3c95f node_id=logging duration=717.297µs
Dec 17 03:04:23 instance alloy[6854]: ts=2024-12-17T03:04:23.299660664Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=f8a909864e4cc7617a3b2c303ad3c95f node_id=remotecfg duration=53.79µs
Dec 17 03:04:23 instance alloy[6854]: ts=2024-12-17T03:04:23.299690109Z level=info msg="applying non-TLS config to HTTP server" service=http
Dec 17 03:04:23 instance alloy[6854]: ts=2024-12-17T03:04:23.299699807Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=f8a909864e4cc7617a3b2c303ad3c95f node_id=http duration=15.509µs
Dec 17 03:04:23 instance alloy[6854]: ts=2024-12-17T03:04:23.299713091Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=f8a909864e4cc7617a3b2c303ad3c95f node_id=cluster duration=762ns
Dec 17 03:04:23 instance alloy[6854]: ts=2024-12-17T03:04:23.299729372Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=f8a909864e4cc7617a3b2c303ad3c95f node_id=livedebugging duration=6.032µs
Dec 17 03:04:23 instance alloy[6854]: ts=2024-12-17T03:04:23.299740974Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=f8a909864e4cc7617a3b2c303ad3c95f node_id=ui duration=722ns
Dec 17 03:04:23 instance alloy[6854]: ts=2024-12-17T03:04:23.299751974Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=f8a909864e4cc7617a3b2c303ad3c95f node_id=otel duration=621ns
Dec 17 03:04:23 instance alloy[6854]: ts=2024-12-17T03:04:23.299765599Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=f8a909864e4cc7617a3b2c303ad3c95f node_id=labelstore duration=3.777µs
Dec 17 03:04:23 instance alloy[6854]: ts=2024-12-17T03:04:23.300596968Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=f8a909864e4cc7617a3b2c303ad3c95f node_id=loki.write.monitor0 duration=819.777µs
Dec 17 03:04:23 instance alloy[6854]: ts=2024-12-17T03:04:23.300865759Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=f8a909864e4cc7617a3b2c303ad3c95f node_id=loki.relabel.journal duration=243.173µs
Dec 17 03:04:23 instance alloy[6854]: ts=2024-12-17T03:04:23.302847129Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=f8a909864e4cc7617a3b2c303ad3c95f node_id=loki.source.journal.read duration=1.956896ms
Dec 17 03:04:23 instance alloy[6854]: ts=2024-12-17T03:04:23.302883307Z level=info msg="finished node evaluation" controller_path=/ controller_id="" trace_id=f8a909864e4cc7617a3b2c303ad3c95f node_id=tracing duration=10.47µs
Dec 17 03:04:23 instance alloy[6854]: ts=2024-12-17T03:04:23.302897203Z level=info msg="finished complete graph evaluation" controller_path=/ controller_id="" trace_id=f8a909864e4cc7617a3b2c303ad3c95f duration=4.16593ms
Dec 17 03:04:23 instance alloy[6854]: ts=2024-12-17T03:04:23.303066337Z level=info msg="scheduling loaded components and services"
Dec 17 03:04:23 instance alloy[6854]: ts=2024-12-17T03:04:23.303203594Z level=info msg="starting cluster node" service=cluster peers_count=0 peers="" advertise_addr=127.0.0.1:12345
Dec 17 03:04:23 instance alloy[6854]: ts=2024-12-17T03:04:23.303428573Z level=info msg="peers changed" service=cluster peers_count=1 peers=instance
Dec 17 03:04:23 instance alloy[6854]: ts=2024-12-17T03:04:23.303604579Z level=info msg="now listening for http traffic" service=http addr=0.0.0.0:12345

```
</details>

<details>
<summary>Process Information</summary>

```
=== influxd ===
COMMAND  PID     USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
influxd 6570 influxdb  cwd       DIR               0,47      4096 3170436 /
influxd 6570 influxdb  rtd       DIR               0,47      4096 3170436 /
influxd 6570 influxdb  txt       REG               0,47 121321064 3171390 /usr/bin/influxd
influxd 6570 influxdb  mem       REG               8,17           3171488 /var/lib/influxdb/engine/data/6c15e6cd536a4b35/_series/07/0000 (path dev=0,47)
influxd 6570 influxdb  mem       REG               8,17           3171486 /var/lib/influxdb/engine/data/6c15e6cd536a4b35/_series/06/0000 (path dev=0,47)
influxd 6570 influxdb  mem       REG               8,17           3171484 /var/lib/influxdb/engine/data/6c15e6cd536a4b35/_series/05/0000 (path dev=0,47)
influxd 6570 influxdb  mem       REG               8,17           3171482 /var/lib/influxdb/engine/data/6c15e6cd536a4b35/_series/04/0000 (path dev=0,47)
influxd 6570 influxdb  mem       REG               8,17           3171480 /var/lib/influxdb/engine/data/6c15e6cd536a4b35/_series/03/0000 (path dev=0,47)
influxd 6570 influxdb  mem       REG               8,17           3171478 /var/lib/influxdb/engine/data/6c15e6cd536a4b35/_series/02/0000 (path dev=0,47)
influxd 6570 influxdb  mem       REG               8,17           3171474 /var/lib/influxdb/engine/data/6c15e6cd536a4b35/_series/01/0000 (path dev=0,47)
influxd 6570 influxdb  mem       REG               8,17           3171468 /var/lib/influxdb/engine/data/6c15e6cd536a4b35/_series/00/0000 (path dev=0,47)
influxd 6570 influxdb  mem       REG               8,17           3170527 /var/lib/influxdb/influxd.bolt (path dev=0,47)
influxd 6570 influxdb  mem       REG               8,17           3171390 /usr/bin/influxd (path dev=0,47)
influxd 6570 influxdb    0r      CHR                1,3       0t0      47 /dev/null
influxd 6570 influxdb    1u     unix 0xffff88ecabfe5940       0t0   71570 type=STREAM (CONNECTED)
influxd 6570 influxdb    2u     unix 0xffff88ecabfe5940       0t0   71570 type=STREAM (CONNECTED)
influxd 6570 influxdb    3uW     REG               0,47    131072 3170527 /var/lib/influxdb/influxd.bolt
influxd 6570 influxdb    4u  a_inode               0,15         0      56 [eventpoll:5,8,9]
influxd 6570 influxdb    5r     FIFO               0,14       0t0   72573 pipe
influxd 6570 influxdb    6w     FIFO               0,14       0t0   72573 pipe
influxd 6570 influxdb    7u      REG               0,47    122880 3170535 /var/lib/influxdb/influxd.sqlite
influxd 6570 influxdb    8u     IPv6              72577       0t0     TCP *:8086 (LISTEN)
influxd 6570 influxdb    9u     IPv6              73178       0t0     TCP localhost:8086->localhost:51542 (ESTABLISHED)
influxd 6570 influxdb   10w      REG               0,47   4194304 3171468 /var/lib/influxdb/engine/data/6c15e6cd536a4b35/_series/00/0000
influxd 6570 influxdb   11w      REG               0,47   4194304 3171474 /var/lib/influxdb/engine/data/6c15e6cd536a4b35/_series/01/0000
influxd 6570 influxdb   12w      REG               0,47   4194304 3171478 /var/lib/influxdb/engine/data/6c15e6cd536a4b35/_series/02/0000
influxd 6570 influxdb   13w      REG               0,47   4194304 3171480 /var/lib/influxdb/engine/data/6c15e6cd536a4b35/_series/03/0000
influxd 6570 influxdb   14w      REG               0,47   4194304 3171482 /var/lib/influxdb/engine/data/6c15e6cd536a4b35/_series/04/0000
influxd 6570 influxdb   15w      REG               0,47   4194304 3171484 /var/lib/influxdb/engine/data/6c15e6cd536a4b35/_series/05/0000
influxd 6570 influxdb   16w      REG               0,47   4194304 3171486 /var/lib/influxdb/engine/data/6c15e6cd536a4b35/_series/06/0000
influxd 6570 influxdb   17w      REG               0,47   4194304 3171488 /var/lib/influxdb/engine/data/6c15e6cd536a4b35/_series/07/0000
influxd 6570 influxdb   18w      REG               0,47        81 3171493 /var/lib/influxdb/engine/data/6c15e6cd536a4b35/autogen/1/index/3/L0-00000001.tsl
influxd 6570 influxdb   19w      REG               0,47       108 3171497 /var/lib/influxdb/engine/data/6c15e6cd536a4b35/autogen/1/index/2/L0-00000001.tsl
influxd 6570 influxdb   20w      REG               0,47        72 3171496 /var/lib/influxdb/engine/data/6c15e6cd536a4b35/autogen/1/index/1/L0-00000001.tsl
influxd 6570 influxdb   21w      REG               0,47        99 3171498 /var/lib/influxdb/engine/data/6c15e6cd536a4b35/autogen/1/index/0/L0-00000001.tsl
influxd 6570 influxdb   22w      REG               0,47        81 3171505 /var/lib/influxdb/engine/data/6c15e6cd536a4b35/autogen/1/index/6/L0-00000001.tsl
influxd 6570 influxdb   23u      REG               0,47     74886 3171516 /var/lib/influxdb/engine/wal/6c15e6cd536a4b35/autogen/1/_00001.wal
influxd 6570 influxdb   24w      REG               0,47        72 3171509 /var/lib/influxdb/engine/data/6c15e6cd536a4b35/autogen/1/index/5/L0-00000001.tsl
influxd 6570 influxdb   25w      REG               0,47       108 3171508 /var/lib/influxdb/engine/data/6c15e6cd536a4b35/autogen/1/index/4/L0-00000001.tsl
influxd 6570 influxdb   28w      REG               0,47        63 3171513 /var/lib/influxdb/engine/data/6c15e6cd536a4b35/autogen/1/index/7/L0-00000001.tsl

=== telegraf ===
COMMAND   PID     USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
telegraf 6665 telegraf  cwd       DIR               0,47      4096 3170436 /
telegraf 6665 telegraf  rtd       DIR               0,47      4096 3170436 /
telegraf 6665 telegraf  txt       REG               0,47 268763288 3171338 /usr/bin/telegraf
telegraf 6665 telegraf  mem       REG               8,17           3171338 /usr/bin/telegraf (path dev=0,47)
telegraf 6665 telegraf    0r      CHR                1,3       0t0      47 /dev/null
telegraf 6665 telegraf    1u     unix 0xffff88ec56fca640       0t0   73024 type=STREAM (CONNECTED)
telegraf 6665 telegraf    2u     unix 0xffff88ec56fca640       0t0   73024 type=STREAM (CONNECTED)
telegraf 6665 telegraf    3u     unix 0xffff88ecabfbbb80       0t0   72653 type=DGRAM (CONNECTED)
telegraf 6665 telegraf    4u  a_inode               0,15         0      56 [eventpoll:3,5,17]
telegraf 6665 telegraf    5u  a_inode               0,15         0      56 [eventfd:15]
telegraf 6665 telegraf    6u  a_inode               0,15         0      56 [pidfd:1]
telegraf 6665 telegraf    7u  a_inode               0,15         0      56 [pidfd:28]
telegraf 6665 telegraf    8u  a_inode               0,15         0      56 [pidfd]
telegraf 6665 telegraf    9u  a_inode               0,15         0      56 [pidfd:6570]
telegraf 6665 telegraf   10u  a_inode               0,15         0      56 [pidfd]
telegraf 6665 telegraf   11u  a_inode               0,15         0      56 [pidfd]
telegraf 6665 telegraf   12u  a_inode               0,15         0      56 [pidfd]
telegraf 6665 telegraf   13u  a_inode               0,15         0      56 [pidfd]
telegraf 6665 telegraf   14u  a_inode               0,15         0      56 [pidfd]
telegraf 6665 telegraf   15u  a_inode               0,15         0      56 [pidfd]
telegraf 6665 telegraf   16u  a_inode               0,15         0      56 [pidfd:6665]
telegraf 6665 telegraf   17u     IPv4              75879       0t0     TCP localhost:51542->localhost:8086 (ESTABLISHED)

=== loki ===
COMMAND  PID USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
loki    6754 loki  cwd       DIR               0,47      4096 3170436 /
loki    6754 loki  rtd       DIR               0,47      4096 3170436 /
loki    6754 loki  txt       REG               0,47 102408344 3171439 /usr/bin/loki
loki    6754 loki  mem       REG               8,17           3171439 /usr/bin/loki (path dev=0,47)
loki    6754 loki    0r      CHR                1,3       0t0      47 /dev/null
loki    6754 loki    1u     unix 0xffff88ecabfe1540       0t0   75033 type=STREAM (CONNECTED)
loki    6754 loki    2u     unix 0xffff88ecabfe1540       0t0   75033 type=STREAM (CONNECTED)
loki    6754 loki    3u     unix 0xffff88ecabfe7700       0t0   75039 @a0d6f type=DGRAM (UNCONNECTED)
loki    6754 loki    4u  a_inode               0,15         0      56 [eventpoll:3,5,6,7,8,9,12,13,14,15,16,17,18,19,20,21,22,25,26,27,28]
loki    6754 loki    5u  a_inode               0,15         0      56 [eventfd:14]
loki    6754 loki    6u     IPv4              75913       0t0     UDP localhost:35536->localhost:6831 
loki    6754 loki    7u     unix 0xffff88ecabfbfb40       0t0   75903 type=DGRAM (CONNECTED)
loki    6754 loki    8u     IPv6              73228       0t0     TCP *:3100 (LISTEN)
loki    6754 loki    9u     IPv4              73229       0t0     TCP localhost:9096 (LISTEN)
loki    6754 loki   10w      REG               0,47         0 3171441 /tmp/loki/tsdb-shipper-active/wal/filesystem_2024-05-30/1734404662/00000000
loki    6754 loki   11w      REG               0,47    178157 3171517 /tmp/loki/wal/00000001
loki    6754 loki   12u     IPv4              75204       0t0     TCP localhost:36346->localhost:9096 (ESTABLISHED)
loki    6754 loki   13u     IPv4              75205       0t0     TCP localhost:9096->localhost:36346 (ESTABLISHED)
loki    6754 loki   14u     IPv4              73398       0t0     TCP localhost:36358->localhost:9096 (ESTABLISHED)
loki    6754 loki   15u     IPv4              76082       0t0     TCP localhost:9096->localhost:36358 (ESTABLISHED)
loki    6754 loki   16u     IPv6              76191       0t0     TCP localhost:3100->localhost:39192 (ESTABLISHED)
loki    6754 loki   17u     IPv4              75329       0t0     TCP localhost:36362->localhost:9096 (ESTABLISHED)
loki    6754 loki   18u     IPv4              75330       0t0     TCP localhost:9096->localhost:36362 (ESTABLISHED)
loki    6754 loki   19u     IPv4              75455       0t0     TCP localhost:36376->localhost:9096 (ESTABLISHED)
loki    6754 loki   20u     IPv4              77485       0t0     TCP localhost:9096->localhost:36376 (ESTABLISHED)
loki    6754 loki   21u     IPv4              78926       0t0     TCP localhost:34138->localhost:9096 (ESTABLISHED)
loki    6754 loki   22u     IPv4              81001       0t0     TCP localhost:9096->localhost:34138 (ESTABLISHED)
loki    6754 loki   23u  a_inode               0,15         0      56 [pidfd:6754]
loki    6754 loki   25u     IPv4              99700       0t0     TCP localhost:60086->localhost:9096 (ESTABLISHED)
loki    6754 loki   26u     IPv4              98902       0t0     TCP localhost:9096->localhost:60086 (ESTABLISHED)
loki    6754 loki   27u     IPv4              98098       0t0     TCP localhost:60088->localhost:9096 (ESTABLISHED)
loki    6754 loki   28u     IPv4              96907       0t0     TCP localhost:9096->localhost:60088 (ESTABLISHED)

=== alloy ===
COMMAND  PID  USER   FD      TYPE             DEVICE  SIZE/OFF    NODE NAME
alloy   6854 alloy  cwd       DIR               0,47      4096 3171204 /var/lib/alloy
alloy   6854 alloy  rtd       DIR               0,47      4096 3170436 /
alloy   6854 alloy  txt       REG               0,47 303806752 3171463 /usr/bin/alloy
alloy   6854 alloy  mem       REG               8,17           3171463 /usr/bin/alloy (path dev=0,47)
alloy   6854 alloy  mem       REG               8,17           3170467 /var/log/journal/210fde3b3daa48d7a07704c9e990c5d5/system.journal (path dev=0,47)
alloy   6854 alloy  mem       REG               8,17           2683921 /usr/lib/x86_64-linux-gnu/libgpg-error.so.0.33.1 (path dev=0,47)
alloy   6854 alloy  mem       REG               8,17           2683927 /usr/lib/x86_64-linux-gnu/liblz4.so.1.9.4 (path dev=0,47)
alloy   6854 alloy  mem       REG               8,17           2683992 /usr/lib/x86_64-linux-gnu/libzstd.so.1.5.4 (path dev=0,47)
alloy   6854 alloy  mem       REG               8,17           2683929 /usr/lib/x86_64-linux-gnu/liblzma.so.5.4.1 (path dev=0,47)
alloy   6854 alloy  mem       REG               8,17           2683915 /usr/lib/x86_64-linux-gnu/libgcrypt.so.20.4.1 (path dev=0,47)
alloy   6854 alloy  mem       REG               8,17           2683896 /usr/lib/x86_64-linux-gnu/libcap.so.2.66 (path dev=0,47)
alloy   6854 alloy  mem       REG               8,17           2683972 /usr/lib/x86_64-linux-gnu/libsystemd.so.0.35.0 (path dev=0,47)
alloy   6854 alloy  mem       REG               8,17           2683891 /usr/lib/x86_64-linux-gnu/libc.so.6 (path dev=0,47)
alloy   6854 alloy  mem       REG               8,17           2683904 /usr/lib/x86_64-linux-gnu/libdl.so.2 (path dev=0,47)
alloy   6854 alloy  mem       REG               8,17           2683957 /usr/lib/x86_64-linux-gnu/libpthread.so.0 (path dev=0,47)
alloy   6854 alloy  mem       REG               8,17           2683873 /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2 (path dev=0,47)
alloy   6854 alloy    0r      CHR                1,3       0t0      47 /dev/null
alloy   6854 alloy    1u     unix 0xffff88ecabfbd0c0       0t0   76044 type=STREAM (CONNECTED)
alloy   6854 alloy    2u     unix 0xffff88ecabfbd0c0       0t0   76044 type=STREAM (CONNECTED)
alloy   6854 alloy    3u     IPv6              75203       0t0     TCP *:12345 (LISTEN)
alloy   6854 alloy    4u  a_inode               0,15         0      56 [eventpoll:3,5,9]
alloy   6854 alloy    5r     FIFO               0,14       0t0   77189 pipe
alloy   6854 alloy    6w     FIFO               0,14       0t0   77189 pipe
alloy   6854 alloy    7r  a_inode               0,15         0      56 inotify
alloy   6854 alloy    8r      REG               0,47   8388608 3170467 /var/log/journal/210fde3b3daa48d7a07704c9e990c5d5/system.journal
alloy   6854 alloy    9u     IPv4              77343       0t0     TCP localhost:39192->localhost:3100 (ESTABLISHED)

```
</details>
