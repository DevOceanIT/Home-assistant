# 🔄 Home Assistant Upgrade Checklist

Use this checklist whenever you're upgrading Home Assistant to ensure a smooth process.

## Before Upgrading

- [ ] **Create a manual backup**
  - Go to Settings → System → Backups → Create Backup
  - Download the backup to your computer for safety

- [ ] **Check the release notes**
  - Visit [Home Assistant Release Notes](https://www.home-assistant.io/latest-release-notes/)
  - Look for breaking changes that affect your setup
  - Note any required configuration changes

- [ ] **Review breaking changes**
  - Check if any of your integrations are affected
  - Read the breaking changes section thoroughly
  - Plan necessary configuration updates

- [ ] **Check add-on compatibility**
  - Ensure your add-ons are compatible with the new version
  - Update add-ons if needed before core upgrade

- [ ] **Verify disk space**
  - Check you have enough disk space (at least 2GB free)
  - Clean up old backups if needed

## During Upgrade

- [ ] **Start the upgrade**
  - Settings → System → Updates
  - Click Update on Home Assistant Core

- [ ] **Monitor the process**
  - Watch the notification for progress
  - Don't interrupt the upgrade process
  - Wait for automatic restart

- [ ] **Be patient**
  - Large upgrades can take 10-20 minutes
  - Don't panic if UI becomes unresponsive during upgrade

## After Upgrading

- [ ] **Verify system is running**
  - Check the frontend loads properly
  - Verify current version in Settings → About

- [ ] **Check the logs**
  - Settings → System → Logs
  - Look for any errors or warnings
  - Address any deprecated feature warnings

- [ ] **Test critical functionality**
  - Verify backups still work (run manual backup)
  - Test important automations
  - Check critical integrations
  - Test mobile app connectivity

- [ ] **Update integrations if needed**
  - Check for integration updates
  - Apply any required configuration changes

- [ ] **Monitor for 24 hours**
  - Watch for unexpected behavior
  - Check automation logs
  - Verify scheduled tasks run correctly

## If Something Goes Wrong

### Option 1: Check Logs First
1. Settings → System → Logs
2. Look for specific error messages
3. Search Home Assistant forums for solutions
4. Try restarting: Settings → System → Restart

### Option 2: Restore from Backup
1. Settings → System → Backups
2. Find your pre-upgrade backup
3. Click Restore
4. Choose Full Restore
5. Confirm and wait for restore to complete
6. System will restart automatically

### Option 3: Seek Help
- Home Assistant Community Forums
- Discord Server
- GitHub Issues (for confirmed bugs)
- Include logs and error messages when asking for help

## Tips for Safe Upgrades

✅ **Best Practices:**
- Upgrade during low-usage times
- Don't skip multiple versions at once (upgrade sequentially if more than 2 releases behind)
- Keep add-ons updated
- Test after every upgrade
- Keep multiple backup generations

❌ **Avoid:**
- Upgrading without a backup
- Ignoring breaking changes
- Upgrading during critical automations (like security or climate control)
- Upgrading right before leaving home
- Interrupting the upgrade process

## Version-Specific Notes

### Major Version Upgrades (e.g., 2024.11 → 2024.12)
- More likely to have breaking changes
- May require configuration updates
- Allow extra time for testing

### Minor Version Upgrades (e.g., 2024.11.1 → 2024.11.2)
- Usually bug fixes and small improvements
- Lower risk but still backup first
- Check release notes for critical fixes

### Beta/Release Candidate
- Only for testing purposes
- Always backup before installing
- Expect bugs and issues
- Have a restore plan ready

---

**Remember: A 5-minute backup now can save hours of reconfiguration later!** 💾
