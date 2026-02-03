# Usage

This guide covers how to use the NetBox vCenter Server plugin to sync and import VMs.

## Import Dashboard

The Import Dashboard is the main interface for viewing and importing VMs from vCenter.

### Accessing the Dashboard

1. Navigate to **Plugins > vCenter > Import Dashboard**

### Connecting to vCenter

1. **Select vCenter Server**: Choose a server from the dropdown
2. **Enter Credentials**:
   - Username: Use format `DOMAIN\username` or `username@domain`
   - Password: Your vCenter password
3. **SSL Verification**: Check if you want to verify SSL certificates
4. **Click Connect & Sync**
5. **MFA/2FA**: If enabled, approve the authentication prompt on your device

### Viewing VMs

After connecting, you'll see a table with all VMs from the selected vCenter:

| Column | Description |
|--------|-------------|
| Checkbox | Select VMs for import |
| VM Name | Name of the VM in vCenter |
| Power | Power state (On/Off) |
| vCPUs | Number of virtual CPUs |
| Memory | Memory in GB |
| Disk | Total disk space in GB |
| Cluster | vCenter cluster the VM belongs to |

### Selecting VMs

- **Individual Selection**: Click checkboxes next to specific VMs
- **Select All**: Use the checkbox in the header row
- **Deselect All**: Uncheck the header checkbox

### Importing VMs

1. Select the VMs you want to import
2. Click **Import Selected to NetBox**
3. Choose the target NetBox cluster
4. Review the import preview
5. Click **Import**

### Cache Behavior

- **Persistent Cache**: VM data persists until you manually refresh
- **Per-vCenter Caching**: Each vCenter server has its own cache
- **Refresh Button**: Click **Refresh** next to a vCenter to re-sync
- **Cache Status**: Shows when data was last synced

### Switching vCenters

Use the tabs at the top to switch between vCenter servers. Each maintains its own cached data.

## Compare with NetBox

The Compare view helps you identify differences between vCenter and NetBox.

### Accessing Compare

1. Navigate to **Plugins > vCenter > Compare with NetBox**
2. Select a vCenter server from the dropdown

### Understanding the Results

The compare view shows four categories:

#### Matched VMs
VMs that exist in both vCenter and NetBox with matching specs. These are shown in the summary count.

#### Only in vCenter (Green)
VMs that exist in vCenter but not in NetBox.

**Actions:**
- Select individual VMs and import them
- These are candidates for import

#### Only in NetBox (Gray)
VMs that exist in NetBox but not in the selected vCenter.

**Possible reasons:**
- VM was deleted from vCenter
- VM is on a different vCenter server
- Name doesn't match (check name_match_mode setting)

#### Spec Differences (Red)
VMs that exist in both but have different specifications.

| Field | Description |
|-------|-------------|
| vCPUs | Number of virtual CPUs differs |
| Memory | Memory allocation differs |
| Disk | Disk space differs |

**Actions:**
- **Sync All Differences**: Click to update all NetBox VMs with vCenter specs
- Review individual differences before syncing

### Sync All Differences

1. Review the list of VMs with spec differences
2. Click **Sync All Differences**
3. Confirm the action
4. NetBox VMs are updated to match vCenter specs

## Importing VMs in Detail

### What Gets Imported

When you import a VM to NetBox, the following data is transferred:

| vCenter | NetBox |
|---------|--------|
| VM Name | Name (optionally normalized) |
| vCPUs | vCPUs |
| Memory (MB) | Memory (MB) |
| Total Disk (GB) | Disk (GB) |
| Power State | Status (Active/Offline) |

### Import Settings Applied

Based on your configuration:

- **Name Normalization**: If enabled, names are lowercased and domains stripped
- **Default Tag**: Applied to all imported VMs
- **Default Role**: Set as the VM's role
- **Default Platform**: Set as the VM's platform

### Duplicate Detection

The plugin checks for existing VMs based on `name_match_mode`:

- **exact**: Full name must match (case-insensitive)
- **hostname**: First part of name (before dot) must match
- **regex**: Pattern-extracted portion must match

Duplicates are skipped with a warning.

### Comments

Imported VMs include a comment noting:
```
Imported from vCenter {server} on {date}
```

## Workflow Examples

### Initial Import

1. Go to Import Dashboard
2. Connect to vCenter
3. Select all VMs
4. Import to appropriate cluster
5. Review in NetBox

### Regular Sync

1. Go to Compare with NetBox
2. Select vCenter
3. Review "Only in vCenter" - import new VMs
4. Review "Spec Differences" - sync updates
5. Review "Only in NetBox" - investigate orphans

### Multiple vCenters

1. Import from first vCenter to Cluster A
2. Import from second vCenter to Cluster B
3. Use Compare view to track each vCenter separately

## Best Practices

### Credentials
- Create a read-only vCenter account for syncing
- Use format `domain\username` for Active Directory auth

### Name Matching
- Use `hostname` mode if your VMs have domain suffixes
- Use `exact` mode if names are consistent between systems

### Import Strategy
- Start with a test import of a few VMs
- Verify data accuracy before bulk import
- Use tags to identify imported VMs

### Regular Maintenance
- Check Compare view weekly for drift
- Sync spec differences to keep NetBox current
- Investigate "Only in NetBox" VMs that may be orphaned

## Next Steps

- [Configuration](Configuration) - Adjust settings for your environment
- [Troubleshooting](Troubleshooting) - Solve common issues
