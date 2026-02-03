# Installation

This guide covers installing the NetBox vCenter Server plugin.

## Requirements

- NetBox 4.0 or higher
- Python 3.10+
- VMware vSphere 7.0+ (tested with vSphere 8.0.3)

## Installation Methods

### From PyPI (Recommended)

The simplest way to install is from PyPI:

```bash
pip install netbox-vcenter-server
```

### From Source

For development or to get the latest changes:

```bash
git clone https://github.com/sieteunoseis/netbox-vcenter-server.git
cd netbox-vcenter-server
pip install -e .
```

### Docker Installation

For NetBox Docker deployments, add to your `requirements-extra.txt`:

```
netbox-vcenter-server
```

Then rebuild your containers:

```bash
docker-compose build --no-cache
docker-compose up -d
```

## Enable the Plugin

Add the plugin to your NetBox configuration file (`configuration.py` or `plugins.py`):

```python
PLUGINS = [
    'netbox_vcenter',
    # ... other plugins
]
```

## Basic Configuration

Add a minimal configuration to get started:

```python
PLUGINS_CONFIG = {
    'netbox_vcenter': {
        'vcenter_servers': [
            'vcenter1.example.com',
            'vcenter2.example.com',
        ],
    }
}
```

See the [Configuration](Configuration) page for all available options.

## Restart NetBox

After installation and configuration, restart NetBox:

### Standard Installation
```bash
sudo systemctl restart netbox netbox-rq
```

### Docker Installation
```bash
docker-compose restart netbox netbox-worker
```

## Verify Installation

1. Log into NetBox as an admin
2. Navigate to **Plugins** in the navigation menu
3. You should see **vCenter** with submenu items:
   - Import Dashboard
   - Compare with NetBox

## Dependencies

The plugin automatically installs these dependencies:

| Package | Version | Purpose |
|---------|---------|---------|
| pyvmomi | 8.0.0+ | VMware vSphere API client |

## Upgrading

To upgrade to the latest version:

### PyPI
```bash
pip install --upgrade netbox-vcenter-server
```

### Docker
Update your `requirements-extra.txt` with the new version (or leave it unpinned to get the latest), then:

```bash
docker-compose build --no-cache
docker-compose up -d
```

## Uninstalling

1. Remove `netbox_vcenter` from `PLUGINS` in your configuration
2. Remove the `netbox_vcenter` section from `PLUGINS_CONFIG`
3. Restart NetBox
4. Uninstall the package:
   ```bash
   pip uninstall netbox-vcenter-server
   ```

## Next Steps

- [Configuration](Configuration) - Configure vCenter servers and import settings
- [Usage](Usage) - Learn how to sync and import VMs
