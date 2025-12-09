# 🏠 Home Assistant Configuration

A well-organized Home Assistant configuration with **automatic backups** and system monitoring.

## 📋 Table of Contents

- [Features](#-features)
- [Directory Structure](#-directory-structure)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Backups](#-backups)
- [Customization](#-customization)
- [Troubleshooting](#-troubleshooting)

## ✨ Features

### 🔄 Automatic Backups (Priority #1!)
- **Daily automatic backups** at 3:00 AM
- Success/failure notifications
- Weekly backup check reminders
- Manual backup script available

### 📊 System Monitoring
- CPU, Memory, and Disk usage tracking
- Database size monitoring
- Uptime tracking
- Home statistics (lights, devices, automations)

### 🤖 Automations
- Backup automation and notifications
- System startup/shutdown notifications
- Low battery alerts
- Update availability notifications
- Example home automations (ready to customize)

### 🎨 Organized Structure
- Modular configuration files
- Separate directories for sensors, switches, lights, etc.
- Pre-configured dashboards
- Theme support

## 📁 Directory Structure

```
.
├── configuration.yaml           # Main configuration file
├── automations.yaml             # All automations
├── scripts.yaml                 # Useful scripts
├── scenes.yaml                  # Scene definitions
├── groups.yaml                  # Entity groups
├── customize.yaml               # Entity customizations
├── secrets.yaml                 # Secret values (NEVER commit!)
├── secrets.yaml.example         # Template for secrets
│
├── input_boolean.yaml           # Toggle switches
├── input_number.yaml            # Number sliders
├── input_select.yaml            # Dropdown menus
├── input_text.yaml              # Text inputs
├── input_datetime.yaml          # Date/time pickers
│
├── sensors/                     # Sensor configurations
│   ├── system.yaml              # System monitoring sensors
│   └── home_stats.yaml          # Home statistics
│
├── binary_sensors/              # Binary sensor configurations
│   └── system.yaml
│
├── switches/                    # Switch configurations
│   └── example.yaml
│
├── lights/                      # Light configurations
│   └── example.yaml
│
├── templates/                   # Template sensors
│   └── example.yaml
│
├── themes/                      # UI themes
│   └── default.yaml
│
└── dashboards/                  # Lovelace dashboards
    ├── system_dashboard.yaml    # System monitoring
    └── home_dashboard.yaml      # Main dashboard
```

## 🚀 Installation

### 1. Clone this repository

If you haven't already, clone this repository to your Home Assistant config directory:

```bash
cd /config
git clone <your-repo-url> .
```

### 2. Create secrets.yaml

Copy the example secrets file and fill in your values:

```bash
cp secrets.yaml.example secrets.yaml
nano secrets.yaml  # or use your preferred editor
```

**Required secrets:**
- `latitude`, `longitude`, `elevation`: Your location
- `timezone`: Your timezone (e.g., `America/New_York`)
- `country`: Your country code (e.g., `US`)
- `db_url`: Database URL (default: `sqlite:////config/home-assistant_v2.db`)

### 3. Validate configuration

Before restarting Home Assistant, validate your configuration:

```bash
ha core check
```

Or from the UI: **Developer Tools** → **YAML** → **Check Configuration**

### 4. Restart Home Assistant

```bash
ha core restart
```

Or from the UI: **Settings** → **System** → **Restart**

## ⚙️ Configuration

### Setting up Backups

Backups are configured in `automations.yaml` with the `daily_backup` automation.

**To test your backup setup:**

1. Go to **Developer Tools** → **Services**
2. Select `script.manual_backup`
3. Click **Call Service**
4. Check **Settings** → **System** → **Backups** to verify

**Backup schedule:**
- Daily automatic backup at 3:00 AM
- Notifications on success/failure
- Weekly reminder on Sundays at 10:00 AM

**To change backup time:**
Edit `automations.yaml` and modify the `daily_backup` automation trigger time.

### Customizing Automations

All automations are in `automations.yaml`. Examples provided are:

- Backup automations (active)
- System monitoring (active)
- Example home automations (commented out)

To add your own automations:
1. Edit `automations.yaml` or use the UI
2. Uncomment and customize example automations
3. Test thoroughly before relying on them

### Adding Integrations

To add new integrations:

1. Go to **Settings** → **Devices & Services**
2. Click **Add Integration**
3. Search for and configure your device/service
4. Some integrations may require configuration.yaml entries

### Setting up Dashboards

Two example dashboards are provided in `dashboards/`:

**To use them:**

1. Go to **Settings** → **Dashboards**
2. Click **Add Dashboard**
3. Choose **From Scratch**
4. Switch to **YAML mode**
5. Paste content from dashboard files

Or use the UI editor to create custom dashboards.

## 💾 Backups

### Automatic Backups

Automatic daily backups are **enabled by default** and run at 3:00 AM.

**What gets backed up:**
- Configuration files
- Add-ons and their configuration
- Home Assistant settings
- Snapshots

**What doesn't get backed up:**
- Large database history (configure retention in `recorder`)
- Media files
- Custom components (version-controlled separately)

### Manual Backups

**From the UI:**
- **Settings** → **System** → **Backups** → **Create Backup**

**Using the script:**
- **Developer Tools** → **Services** → `script.manual_backup`

**Before major changes, always:**
1. Create a manual backup
2. Download it to your computer
3. Make your changes
4. Test thoroughly

### Backup Best Practices

✅ **DO:**
- Keep multiple backup versions
- Store backups off-site (download important ones)
- Test restore procedures quarterly
- Monitor backup notifications
- Check backup sizes regularly

❌ **DON'T:**
- Rely on a single backup
- Ignore backup failure notifications
- Skip testing restore procedures
- Store backups only on the same device

### Restoring from Backup

1. Go to **Settings** → **System** → **Backups**
2. Select the backup to restore
3. Choose what to restore (full or partial)
4. Confirm and wait for the restore to complete
5. Home Assistant will restart automatically

## 🎨 Customization

### Adding Devices

As you add devices, organize them in the appropriate files:

- **Sensors:** Create files in `sensors/` (e.g., `sensors/climate.yaml`)
- **Lights:** Add to `lights/` directory
- **Switches:** Add to `switches/` directory
- **Automations:** Add to `automations.yaml` or create includes

### Customizing Entities

Edit `customize.yaml` to change entity names, icons, and attributes:

```yaml
light.bedroom:
  friendly_name: "Main Bedroom Light"
  icon: mdi:ceiling-light
```

### Creating Groups

Edit `groups.yaml` to group entities together:

```yaml
living_room:
  name: Living Room
  entities:
    - light.living_room
    - media_player.tv
    - sensor.temperature
```

### Themes

A default theme is provided in `themes/default.yaml`. To create more themes:

1. Copy `themes/default.yaml` to a new file
2. Modify colors
3. Select theme from your profile in the UI

## 🔧 Troubleshooting

### Configuration Won't Load

1. Check configuration validation: `ha core check`
2. Review `home-assistant.log` for errors
3. Ensure all required files exist
4. Verify YAML syntax (indentation matters!)

### Backups Not Running

1. Check automation is enabled: **Settings** → **Automations & Scenes**
2. Look for `daily_backup` automation
3. Check Home Assistant log for errors
4. Manually trigger test: `script.manual_backup`

### Sensors Not Showing Up

1. Verify file syntax in sensor YAML files
2. Check configuration validation
3. Restart Home Assistant
4. Look for errors in logs

### Missing Secrets Errors

1. Ensure `secrets.yaml` exists
2. Verify all required secrets are defined
3. Check secret names match exactly
4. No spaces around colons in YAML

## 📚 Additional Resources

- [Home Assistant Documentation](https://www.home-assistant.io/docs/)
- [Home Assistant Community](https://community.home-assistant.io/)
- [Example Configurations](https://github.com/home-assistant/example-configs)
- [Awesome Home Assistant](https://www.awesome-ha.com/)

## 🤝 Contributing

Feel free to customize this configuration for your needs! If you make improvements:

1. Create a feature branch
2. Test thoroughly
3. Commit with clear messages
4. Document changes in this README

## 📝 Notes

- **Never commit `secrets.yaml`** to version control
- Always backup before major changes
- Test automations thoroughly
- Keep Home Assistant updated
- Monitor system resources

---

**Happy Home Automating! 🎉**

*Last updated: December 2025*
