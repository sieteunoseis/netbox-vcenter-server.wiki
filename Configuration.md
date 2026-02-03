# Configuration

This page documents all configuration options for the NetBox vCenter Server plugin.

## Full Configuration Example

```python
PLUGINS_CONFIG = {
    'netbox_vcenter': {
        # Required: List of vCenter servers
        'vcenter_servers': [
            'vcenter1.example.com',
            'vcenter2.example.com',
        ],

        # Connection settings
        'timeout': 60,
        'verify_ssl': False,

        # MFA/2FA settings
        'mfa_enabled': True,
        'mfa_label': 'MFA',
        'mfa_message': 'Check your authenticator after clicking Connect & Sync.',

        # Name matching for duplicate detection
        'name_match_mode': 'hostname',
        'name_match_pattern': r'^([^.]+)',

        # Import settings
        'normalize_imported_name': True,
        'default_tag': 'vcenter-import',
        'default_role': 'server',
        'default_platform': 'vmware',
    }
}
```

## Configuration Options

### vCenter Servers

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `vcenter_servers` | list | `[]` | List of vCenter server hostnames to connect to |

**Example:**
```python
'vcenter_servers': [
    'vcenter1.example.com',
    'vcenter2.example.com',
],
```

### Connection Settings

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `timeout` | int | `60` | Connection timeout in seconds. Increase for slow networks or MFA. |
| `verify_ssl` | bool | `False` | Whether to verify SSL certificates. Set `False` for self-signed certs. |

**Example:**
```python
'timeout': 60,
'verify_ssl': False,
```

### MFA/2FA Settings

These settings control the multi-factor authentication warning displayed in the UI.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `mfa_enabled` | bool | `False` | Show MFA warning message in the connection form |
| `mfa_label` | str | `"MFA"` | Short label shown in the UI (e.g., "Duo", "2FA", "MFA") |
| `mfa_message` | str | `"Check your authenticator..."` | Message displayed to users about MFA |

**Example:**
```python
'mfa_enabled': True,
'mfa_label': 'Duo',
'mfa_message': 'Check your Duo Mobile app after clicking Connect & Sync.',
```

### Name Matching

These settings control how the plugin matches vCenter VMs to NetBox VMs for duplicate detection.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `name_match_mode` | str | `"exact"` | How to match VM names: `exact`, `hostname`, or `regex` |
| `name_match_pattern` | str | `r"^([^.]+)"` | Regex pattern used when `name_match_mode` is `regex` |

#### Match Modes

**exact**: Case-insensitive full name comparison
- vCenter: `WebServer01.example.com` matches NetBox: `webserver01.example.com`
- vCenter: `WebServer01.example.com` does NOT match NetBox: `webserver01`

**hostname**: Strip domain suffix before comparing
- vCenter: `WebServer01.example.com` matches NetBox: `webserver01`
- vCenter: `WebServer01` matches NetBox: `webserver01`

**regex**: Use custom pattern to extract match portion
- With pattern `r"^([^.]+)"`: `WebServer01.example.com` → `WebServer01`
- With pattern `r"^(\w+\d+)"`: `prod-web-01.example.com` → `prod`

**Example:**
```python
'name_match_mode': 'hostname',
```

### Import Settings

These settings control how VMs are created in NetBox when imported.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `normalize_imported_name` | bool | `True` | Normalize VM names on import (strip domain, lowercase) |
| `default_tag` | str | `""` | Tag slug to apply to imported VMs (must exist in NetBox) |
| `default_role` | str | `""` | Device role slug for imported VMs (must exist in NetBox) |
| `default_platform` | str | `""` | Platform slug for imported VMs (must exist in NetBox) |

#### Name Normalization

When `normalize_imported_name` is `True`:
- `WebServer01.example.com` → `webserver01`
- `DB-Server-02.DOMAIN.LOCAL` → `db-server-02`

When `normalize_imported_name` is `False`:
- VM name is imported exactly as it appears in vCenter

**Example:**
```python
'normalize_imported_name': True,
'default_tag': 'vcenter-import',
'default_role': 'server',
'default_platform': 'vmware-esxi',
```

> **Note:** Tags, roles, and platforms must exist in NetBox before importing. Leave empty to skip.

## Minimal Configuration

The bare minimum configuration requires only the vCenter servers list:

```python
PLUGINS_CONFIG = {
    'netbox_vcenter': {
        'vcenter_servers': [
            'vcenter.example.com',
        ],
    }
}
```

All other settings will use their defaults.

## Creating Tags, Roles, and Platforms

Before using import settings, create the objects in NetBox:

### Create a Tag
1. Navigate to **Organization > Tags**
2. Click **Add**
3. Set name and slug (e.g., `vcenter-import`)
4. Save

### Create a Device Role
1. Navigate to **Devices > Device Roles**
2. Click **Add**
3. Set name and slug (e.g., `server`)
4. Check "VM Role" to make it available for virtual machines
5. Save

### Create a Platform
1. Navigate to **Devices > Platforms**
2. Click **Add**
3. Set name and slug (e.g., `vmware-esxi`)
4. Save

## Next Steps

- [Usage](Usage) - Learn how to sync and import VMs
- [Troubleshooting](Troubleshooting) - Common issues and solutions
