# Troubleshooting

This guide covers common issues and solutions for the NetBox vCenter Server plugin.

## Connection Issues

### "Connection refused" or "Unable to connect"

**Symptoms:**
- Error message about connection refused
- Timeout errors when connecting

**Solutions:**
1. Verify the vCenter hostname is correct
2. Check network connectivity from the NetBox server:
   ```bash
   ping vcenter.example.com
   telnet vcenter.example.com 443
   ```
3. Verify no firewall is blocking port 443
4. Try the FQDN instead of short hostname

### SSL Certificate Errors

**Symptoms:**
- "SSL: CERTIFICATE_VERIFY_FAILED"
- Certificate-related error messages

**Solutions:**
1. Set `verify_ssl: False` in configuration for self-signed certificates:
   ```python
   'verify_ssl': False,
   ```
2. If you need SSL verification, install the CA certificate on the NetBox server

### MFA/2FA Timeout

**Symptoms:**
- Connection times out before you can approve MFA
- "Authentication failed" after MFA prompt

**Solutions:**
1. Increase the timeout setting:
   ```python
   'timeout': 120,  # 2 minutes for MFA
   ```
2. Have your authenticator app ready before clicking Connect
3. Ensure your MFA device has network connectivity

## Authentication Issues

### "Invalid credentials" or "Login failed"

**Symptoms:**
- Authentication error even with correct password
- "Cannot complete login" message

**Solutions:**
1. Try different username formats:
   - `DOMAIN\username`
   - `username@domain.com`
   - `username` (if domain is configured in vCenter)

2. Verify the account has vCenter access:
   - Log into vCenter web client directly
   - Check permissions are assigned

3. Check for special characters in password that may need escaping

### "Insufficient privileges"

**Symptoms:**
- Connection succeeds but no VMs shown
- Permission denied errors

**Solutions:**
1. Verify the account has at least read-only access to:
   - Virtual Machines
   - Clusters
   - Datacenters
2. Check vCenter role assignments
3. Try with an admin account to verify it's a permissions issue

## Import Issues

### "VM already exists"

**Symptoms:**
- Import fails with duplicate VM error
- VMs skipped during import

**Solutions:**
1. Check if VM already exists in NetBox with a different name
2. Adjust `name_match_mode` setting:
   ```python
   'name_match_mode': 'hostname',  # Match without domain
   ```
3. Review the Compare view to see matched VMs

### "Cluster not found"

**Symptoms:**
- Import fails because target cluster doesn't exist

**Solutions:**
1. Create the cluster in NetBox before importing:
   - Navigate to **Virtualization > Clusters**
   - Add the cluster that matches your vCenter cluster
2. Ensure the cluster type exists in NetBox

### "Tag/Role/Platform not found"

**Symptoms:**
- Import fails with "object not found" error

**Solutions:**
1. Create the missing objects in NetBox before importing:
   - Tags: **Organization > Tags**
   - Roles: **Devices > Device Roles** (check "VM Role")
   - Platforms: **Devices > Platforms**
2. Verify the slug matches exactly (case-sensitive)
3. Leave the setting empty to skip applying that attribute

### VMs Not Appearing After Import

**Symptoms:**
- Import shows success but VMs aren't visible

**Solutions:**
1. Check you have permission to view Virtual Machines
2. Look in the correct cluster
3. Check the VM status filter (Active vs All)
4. Verify import actually completed (check NetBox logs)

## Compare View Issues

### "Only in NetBox" Shows VMs That Exist in vCenter

**Symptoms:**
- VMs appear in "Only in NetBox" but you know they're in vCenter

**Solutions:**
1. Check `name_match_mode` setting - names may not be matching
2. Verify you're comparing against the correct vCenter
3. VM might be in a different vCenter server
4. Names might differ:
   - vCenter: `webserver01.example.com`
   - NetBox: `webserver01`
   - Use `hostname` mode to match these

### Spec Differences Not Detected

**Symptoms:**
- Compare shows no differences but specs clearly differ

**Solutions:**
1. Refresh the vCenter cache to get latest data
2. Check that the VM was matched (not in "Only in" lists)
3. Only vCPUs, memory, and disk are compared

## Performance Issues

### Slow vCenter Sync

**Symptoms:**
- Sync takes very long time
- Timeout during large syncs

**Solutions:**
1. Increase timeout setting:
   ```python
   'timeout': 120,
   ```
2. For very large environments, consider:
   - Syncing during off-peak hours
   - Using a dedicated NetBox worker
3. Check vCenter API performance

### Cache Not Persisting

**Symptoms:**
- Have to re-sync after every page load

**Solutions:**
1. Verify Django cache backend is configured
2. Check NetBox worker process is running
3. Cache should persist until explicit refresh

## Debug Mode

To enable detailed logging for troubleshooting:

1. Add to your NetBox configuration:
   ```python
   LOGGING = {
       'version': 1,
       'handlers': {
           'console': {
               'class': 'logging.StreamHandler',
           },
       },
       'loggers': {
           'netbox_vcenter': {
               'handlers': ['console'],
               'level': 'DEBUG',
           },
       },
   }
   ```

2. Check logs for detailed error messages

## Getting Help

If you can't resolve an issue:

1. Check [GitHub Issues](https://github.com/sieteunoseis/netbox-vcenter-server/issues) for similar problems
2. Create a new issue with:
   - NetBox version
   - Plugin version
   - vSphere version
   - Error messages
   - Steps to reproduce
3. Join [GitHub Discussions](https://github.com/sieteunoseis/netbox-vcenter-server/discussions) for questions

## Common Error Messages

| Error | Cause | Solution |
|-------|-------|----------|
| `vim.fault.InvalidLogin` | Bad credentials | Check username/password format |
| `ssl.SSLCertVerificationError` | SSL cert issue | Set `verify_ssl: False` |
| `socket.timeout` | Connection timeout | Increase `timeout` setting |
| `vim.fault.NoPermission` | Insufficient rights | Grant vCenter permissions |
| `ObjectDoesNotExist` | Missing NetBox object | Create tag/role/platform first |
