<<<<<<< HEAD
# Monitoring Stack

This repository contains an Ansible collection for deploying and managing a complete monitoring stack using industry-standard tools. The stack provides comprehensive metrics collection, log aggregation, and monitoring capabilities.

## Core Components

- **InfluxDB**: Time-series database for metrics storage
- **Telegraf**: Metrics collection agent
- **Loki**: Log aggregation and storage system
- **Alloy**: OpenTelemetry collector for logs and metrics

## Features

### Metrics Collection
- System metrics (CPU, memory, disk, network)
- Application metrics
- Custom metric collection support
- Configurable collection intervals
- Automatic metric tagging

### Log Management
- Centralized log collection
- Log parsing and structuring
- Label-based log querying
- Log retention management
- Multi-source log aggregation

### Storage Options
- NFS support for InfluxDB
- S3-compatible storage for Loki
- Local storage options for testing
- Configurable retention policies

### Integration Support
- OpenTelemetry support via Alloy
- Prometheus endpoint scraping
- Custom input plugins
- Multiple output destinations

## Platform Support

- **Primary**: Debian 11/12
- **In Development**: Rocky Linux 9
- Requirements: Ansible 2.9+, Python 3.6+

## Test Results

Current test status and results are maintained in the [Test-Results](Test-Results) page, which is automatically updated by our CI pipeline. The test suite covers:

- Component installation and configuration
- Integration testing between components
- Data collection verification
- Log ingestion verification
- Health checks and monitoring

## Quick Start

Basic installation using default settings:

```yaml
- hosts: monitoring_servers
  roles:
    - role: monitoring.influxdb
    - role: monitoring.telegraf
    - role: monitoring.loki
    - role: monitoring.alloy
```

## Documentation

- [Role Documentation](roles)
  - [InfluxDB Role](roles/influxdb)
  - [Telegraf Role](roles/telegraf)
  - [Loki Role](roles/loki)
  - [Alloy Role](roles/alloy)
- [Test Results](Test-Results)
- [Integration Guide](Integration-Guide)
- [Security Considerations](Security)
- [Troubleshooting Guide](Troubleshooting)

## Development Status

| Component | Status | Test Coverage |
|-----------|--------|---------------|
| InfluxDB  | Stable | ✅ |
| Telegraf  | Stable | ✅ |
| Loki      | Beta   | ✅ |
| Alloy     | Beta   | ✅ |

## Contributing

1. Fork the repository
2. Create a feature branch
3. Submit a Pull Request

All contributions are welcome! Please ensure you've run the test suite before submitting PRs.

## License

MIT License - See [LICENSE](LICENSE) for details

## Support

- Create an issue in the GitHub repository
- Check the [Troubleshooting Guide](Troubleshooting)
- Review existing [Issues](issues)

---
Last updated: {{ ansible_date_time.iso8601 if ansible_date_time is defined else "2024-12-16" }}
=======
Welcome to the solte_monitoring wiki!
>>>>>>> 14f57acbe6e547d82eecc08c5933aacebcd36d61
