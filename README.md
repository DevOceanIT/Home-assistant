# 🏠 Home Assistant Custom Configuration

**Custom dashboards and camera timelapse system for your Home Assistant setup**

---

## 📦 What's Included

### 🎨 Custom Dashboards

**1. Cameras & Security Dashboard** 📹
- Live camera feeds (Front Porch & West Window)
- Pan/Tilt/Zoom controls
- Motion & person detection toggles
- Timelapse controls (Start, Stop, Generate Video)
- Door/window sensors
- Motion sensor status
- Complete security overview

**2. Lighting Control Dashboard** 💡
- Master controls for all lights
- Room-by-room organization:
  - Living Room
  - Kitchen
  - Bedrooms (Fuzy's Room, JR's Room)
- WLED strip controls (10+ strips!):
  - Bahai Star
  - Glass Sculpture
  - JR's Crystal & Fixtures
  - LR Wall Fixture
  - 16x32 Grid
  - Tool Rack
  - And more!
- Scene selection
- WLED preset controls
- Speed, intensity, and color palette adjustments

**3. System Monitoring Dashboard** 📊
- Backup status
- System updates
- Power consumption monitoring:
  - 3D Printer
  - Computer Rack
  - Various lights and devices
- Temperature & humidity sensors:
  - Living Room
  - Outside
  - 3D Printer Chamber
  - Plant sensor
- Device tracking (FuzzBook II, WindShear II, Glass Cockpit II)

### 🎬 Camera Timelapse System

**Features:**
- Automated snapshot capture at configurable intervals
- Support for both TP-Link cameras
- Start/Stop controls via dashboard
- Automatic video generation (MP4)
- Snapshot management (view, count, clear)
- Adjustable settings (interval, quality, speed)

**Use Cases:**
- Construction/renovation progress
- Plant growth monitoring
- Weather/sky timelapses
- Daily activity monitoring
- Artistic projects

---

## 🚀 Quick Start

### Installation

1. **Read the Installation Guide**: [`INSTALLATION_GUIDE.md`](INSTALLATION_GUIDE.md)
2. **Follow step-by-step instructions** to:
   - Install dashboards
   - Configure timelapse system
   - Test everything

### Time Required
- **Dashboard installation**: 15-20 minutes
- **Timelapse setup**: 20-30 minutes
- **Testing**: 10-15 minutes
- **Total**: ~1 hour

---

## 📁 Repository Structure

```
.
├── INSTALLATION_GUIDE.md          # Complete installation instructions
├── README.md                      # This file
├── QUICK_REFERENCE.md            # Quick reference for common tasks
├── UPGRADE_CHECKLIST.md          # Guide for safe HA upgrades
│
├── dashboards_for_ha/            # Dashboard configurations
│   ├── cameras_security.yaml     # Cameras & security dashboard
│   ├── lighting_control.yaml     # Lighting control dashboard
│   └── system_monitoring.yaml    # System monitoring dashboard
│
├── automations_for_ha/           # Automation configurations
│   ├── timelapse_config.yaml     # Input booleans & sensors
│   ├── timelapse_automations.yaml # Timelapse capture automations
│   └── timelapse_shell_commands.yaml # Shell commands for video
│
└── scripts_for_ha/               # Script configurations
    └── timelapse_scripts.yaml    # All timelapse scripts
```

---

## 🎯 Features by Dashboard

### Cameras & Security

| Feature | Description |
|---------|-------------|
| Live Feeds | Real-time camera viewing |
| Pan/Tilt Control | Manual camera positioning |
| Motion Detection | Toggle detection on/off |
| Person Detection | AI person detection |
| Timelapse Controls | Start, stop, generate videos |
| Snapshot Management | Manual snapshots & clearing |
| Signal Strength | Monitor camera connectivity |
| Door/Window Sensors | Security sensor status |

### Lighting Control

| Feature | Description |
|---------|-------------|
| Master Controls | Control all lights at once |
| Room Organization | By-room light grouping |
| WLED Presets | Built-in effect presets |
| Speed & Intensity | Fine-tune animations |
| Color Palettes | Preset color schemes |
| Scenes | One-tap lighting scenes |
| Power Monitoring | Track energy usage |
| Quick Actions | Favorite light configurations |

### System Monitoring

| Feature | Description |
|---------|-------------|
| Backup Tracking | Monitor automatic backups |
| Update Alerts | Home Assistant updates |
| Power Usage | Real-time consumption |
| Energy Statistics | Daily/monthly tracking |
| Temperature Monitoring | Multi-room sensors |
| Device Tracking | Mac, iPhone, iPad presence |
| Battery Levels | All device batteries |
| Network Status | Wi-Fi & connectivity |

---

## 🎬 Timelapse System

### Quick Timelapse Workflow

1. **Navigate**: Cameras & Security dashboard
2. **Start**: Click "Start Timelapse" button
3. **Wait**: Let it capture (minutes to days)
4. **Stop**: Click "Stop Timelapse" button
5. **Generate**: Click "Generate Video" button
6. **Access**: `http://YOUR-HA-IP:8123/local/timelapses/`

### Settings

| Setting | Default | Adjustable Range |
|---------|---------|------------------|
| Snapshot Interval | 60 seconds | 10-3600 seconds |
| Video Framerate | 30 fps | 10-60 fps |
| Video Quality (CRF) | 23 | 18-28 |
| Format | MP4 (H.264) | - |

### Storage

- **Snapshots**: `/config/www/timelapses/[camera_name]/`
- **Videos**: `/config/www/timelapses/`
- **Web Access**: `http://YOUR-HA-IP:8123/local/timelapses/`

### Requirements

- ✅ Home Assistant with camera integration
- ✅ TP-Link cameras (or any camera entity)
- ✅ Sufficient storage space
- ✅ FFmpeg (for video generation)

---

## 📚 Documentation

| Document | Purpose |
|----------|---------|
| **INSTALLATION_GUIDE.md** | Complete installation instructions |
| **QUICK_REFERENCE.md** | Quick lookup for common tasks |
| **UPGRADE_CHECKLIST.md** | Safe Home Assistant upgrade process |
| **README.md** | Overview and features (this file) |

---

## 🔧 Configuration Files

### Your Home Assistant Devices

Based on your entity list, this configuration includes:

**Cameras:**
- Front Porch (TP-Link with Pan/Tilt)
- West Window (TP-Link)

**Lighting:**
- 10+ WLED strips
- Philips Hue bulbs
- TP-Link smart bulbs
- Various smart switches

**Sensors:**
- Govee temp/humidity (3 locations)
- Motion sensors (kitchen, living room)
- Door/window sensor (Shelly BLU)
- Plant sensor

**Smart Home:**
- Apple TV
- Sonos speaker
- Power monitoring plugs
- Presence detection

---

## 💡 Tips & Tricks

### Lighting

- **Save Scenes**: Use "Capture Current Scene" to save current light states
- **WLED Sync**: Enable sync between multiple WLED strips
- **Power Monitoring**: Track which lights use most energy
- **Automations**: Link with motion sensors for automatic lights

### Timelapses

- **Short Tests**: Always test with 2-3 minute timelapse first
- **Storage Check**: Monitor disk space for long captures
- **Interval Guide**:
  - Fast action (1-30 sec)
  - Normal activity (1-5 min)
  - Slow changes (10-60 min)
- **Video Quality**: Use CRF 18-20 for high quality, 24-28 for smaller files

### System

- **Auto Backups**: Already configured in your HA
- **Update Tracking**: Check System dashboard before updates
- **Power Usage**: Identify energy hogs
- **Temperature Alerts**: Set up automations for temperature thresholds

---

## 🆘 Troubleshooting

### Dashboard Issues

**Problem**: Entity not found errors
**Solution**: Normal if you don't have all entities. Edit dashboard to remove unused cards.

**Problem**: Dashboard won't load
**Solution**: Check YAML syntax, refresh browser (Ctrl+F5).

### Timelapse Issues

**Problem**: No snapshots captured
**Solution**: Check automation is enabled, camera is accessible, directories exist.

**Problem**: Video generation fails
**Solution**: Install ffmpeg (see INSTALLATION_GUIDE.md).

**Problem**: Can't access videos
**Solution**: Use `/local/timelapses/` not `/config/www/timelapses/`.

### General

- Check **Settings → System → Logs** for errors
- Verify configuration: **Developer Tools → YAML → Check Configuration**
- Restart Home Assistant if changes don't appear
- See INSTALLATION_GUIDE.md for detailed troubleshooting

---

## 🔄 Updates & Maintenance

### Keeping Your Setup Updated

1. **Backup First**: Always backup before making changes
2. **Test Changes**: Use YAML configuration checker
3. **Monitor Logs**: Check for errors after updates
4. **Clean Storage**: Periodically delete old timelapse files

### Before Home Assistant Updates

1. Read release notes for breaking changes
2. Create manual backup
3. Check add-on compatibility
4. See UPGRADE_CHECKLIST.md for full process

---

## 🎓 Learning Resources

- [Home Assistant Documentation](https://www.home-assistant.io/docs/)
- [WLED Documentation](https://kno.wled.ge/)
- [Home Assistant Community](https://community.home-assistant.io/)
- [FFmpeg Documentation](https://ffmpeg.org/documentation.html)

---

## 📝 Customization

These configurations are templates! Feel free to:

- ✏️ **Edit dashboards** to match your preferences
- 🎨 **Adjust colors** and themes
- 🔧 **Add/remove cards** for your devices
- ⚙️ **Modify timelapse settings** for your needs
- 📊 **Create new views** for additional organization

All files are heavily commented to guide customization.

---

## ✅ Quick Checklist

- [ ] Read INSTALLATION_GUIDE.md
- [ ] Install all 3 dashboards
- [ ] Configure timelapse system
- [ ] Test camera snapshots
- [ ] Run test timelapse (2-3 minutes)
- [ ] Generate test video
- [ ] Customize dashboards for your needs
- [ ] Set up automations
- [ ] Bookmark timelapse URL
- [ ] Enjoy your pimped out Home Assistant! 🎉

---

## 🚀 Your Setup

**What You Have:**
- 2 TP-Link cameras with pan/tilt
- 10+ WLED strips throughout the house
- Multiple Philips Hue bulbs
- Govee temperature sensors
- Motion & presence sensors
- Power monitoring
- Apple TV & Sonos
- Complete smart home ecosystem!

**What This Adds:**
- Professional dashboards
- Camera timelapse capability
- Better organization
- Quick controls
- Power monitoring views
- System health tracking

---

**Questions?** Check the INSTALLATION_GUIDE.md or Home Assistant community forums.

**Ready to start?** Head to [INSTALLATION_GUIDE.md](INSTALLATION_GUIDE.md)!

---

*Last Updated: January 2026*
*Compatible with: Home Assistant 2024.1+*
