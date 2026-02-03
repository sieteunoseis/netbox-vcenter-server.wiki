# NetBox vCenter Server Plugin

Welcome to the NetBox vCenter Server Plugin documentation!

This plugin provides a dashboard for viewing and importing VMs from VMware vCenter servers directly into [NetBox](https://netbox.dev/). It supports multiple vCenter servers with per-server caching and bulk VM import capabilities.

## Quick Links

- [Installation](Installation)
- [Configuration](Configuration)
- [Usage](Usage)
- [Troubleshooting](Troubleshooting)
- [Changelog](https://github.com/sieteunoseis/netbox-vcenter-server/blob/main/CHANGELOG.md)

## Features

### Multi-vCenter Support
- **Server Selection**: Connect to multiple vCenter servers from a dropdown
- **Separate Caching**: Each vCenter's VM data is cached independently
- **Easy Switching**: Switch between vCenters without losing cached data

### Import Dashboard
- **VM List**: View all VMs with power state, vCPUs, memory, and disk
- **Checkbox Selection**: Select specific VMs to import
- **Bulk Import**: Import multiple VMs to NetBox with one click
- **Manual Refresh**: Data persists until you explicitly click Refresh

### Compare with NetBox
- **Only in vCenter**: VMs that exist in vCenter but not NetBox (can import)
- **Only in NetBox**: VMs in NetBox but not found in vCenter (orphaned?)
- **Spec Differences**: VMs with mismatched vCPUs, memory, or disk
- **Sync All Differences**: Bulk update all VMs with spec differences

### Name Matching
- **Exact Mode**: Case-insensitive full name comparison
- **Hostname Mode**: Strip domain before comparing (e.g., "server01.example.com" matches "server01")
- **Regex Mode**: Custom pattern for extracting match portion

### Import Settings
- **Name Normalization**: Optionally normalize VM names on import (strip domain, lowercase)
- **Default Tag**: Apply a tag slug to all imported VMs
- **Default Role**: Set a role for imported VMs
- **Default Platform**: Set a platform for imported VMs

### MFA/2FA Support
- **Authentication**: Works with environments requiring multi-factor authentication
- **Configurable Warning**: Show MFA reminder with customizable label and message
- **Longer Timeout**: Extended connection timeout for MFA approval

## Requirements

| Component | Version |
|-----------|---------|
| NetBox | 4.0+ |
| Python | 3.10+ |
| VMware vSphere | 7.0+ |

> **Note:** This plugin is developed and tested on NetBox 4.x and vSphere 8.0.3.

## Quick Start

1. Install the plugin:
   ```bash
   pip install netbox-vcenter-server
   ```

2. Add to NetBox configuration:
   ```python
   PLUGINS = ['netbox_vcenter']

   PLUGINS_CONFIG = {
       'netbox_vcenter': {
           'vcenter_servers': [
               'vcenter1.example.com',
               'vcenter2.example.com',
           ],
       }
   }
   ```

3. Restart NetBox

4. Navigate to **Plugins > vCenter > Import Dashboard**

## Support

- **Issues**: [GitHub Issues](https://github.com/sieteunoseis/netbox-vcenter-server/issues)
- **Discussions**: [GitHub Discussions](https://github.com/sieteunoseis/netbox-vcenter-server/discussions)

## Related Plugins

- [netbox-catalyst-center](https://github.com/sieteunoseis/netbox-catalyst-center) - Catalyst Center integration
- [netbox-graylog](https://github.com/sieteunoseis/netbox-graylog) - Graylog logs in NetBox
- [netbox-cisco-support](https://github.com/sieteunoseis/netbox-cisco-support) - Cisco Support API integration
- [netbox-atlassian](https://github.com/sieteunoseis/netbox-atlassian) - Jira and Confluence integration

## License

This plugin is licensed under the [Apache License 2.0](https://github.com/sieteunoseis/netbox-vcenter-server/blob/main/LICENSE).
