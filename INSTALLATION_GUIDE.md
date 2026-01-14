# 📦 Installation Guide - Dashboards & Timelapse System

Complete guide to install your custom dashboards and camera timelapse system.

---

## 📋 Table of Contents

1. [Dashboard Installation](#-dashboard-installation)
2. [Timelapse System Setup](#-timelapse-system-setup)
3. [Testing](#-testing)
4. [Troubleshooting](#-troubleshooting)
5. [Usage Guide](#-usage-guide)

---

## 🎨 Dashboard Installation

### Step 1: Add New Dashboards

For each dashboard you want to add:

1. Go to **Settings → Dashboards**
2. Click **+ Add Dashboard** (bottom right)
3. Fill in:
   - **Name**: `Cameras & Security` (or appropriate name)
   - **Icon**: `mdi:cctv` (or appropriate icon)
   - **Show in sidebar**: ✅ (checked)
   - **Admin only**: ☐ (unchecked unless you want to restrict it)
4. Click **Create**
5. Click on the new dashboard in the list
6. Click the **✏️ Edit** button (top right, may need to click the three dots)
7. Click the three dots menu → **Raw configuration editor**
8. **Delete all existing content**
9. **Copy the entire contents** from the corresponding file:

| Dashboard | File to Copy From |
|-----------|------------------|
| **Cameras & Security** | `dashboards_for_ha/cameras_security.yaml` |
| **Lighting Control** | `dashboards_for_ha/lighting_control.yaml` |
| **System Monitoring** | `dashboards_for_ha/system_monitoring.yaml` |

10. **Paste** into the editor
11. Click **Save** (top right)
12. Exit edit mode

### Repeat for All 3 Dashboards

Do the above for:
- ✅ Cameras & Security
- ✅ Lighting Control
- ✅ System Monitoring

---

## 🎬 Timelapse System Setup

The timelapse system requires adding configuration to several files. Follow carefully:

### Step 1: Add Input Booleans & Sensors

1. Go to **File Editor** (in sidebar)
2. Open `configuration.yaml`
3. **Scroll to the bottom** of the file
4. **Add a blank line**
5. **Copy the entire contents** of `automations_for_ha/timelapse_config.yaml`
6. **Paste** at the bottom of `configuration.yaml`
7. Click **Save** (💾 icon top right)

### Step 2: Add Scripts

1. In File Editor, open `scripts.yaml`
2. **Scroll to the bottom** of the file
3. **Add a blank line**
4. **Copy the entire contents** of `scripts_for_ha/timelapse_scripts.yaml`
5. **Paste** at the bottom of `scripts.yaml`
6. Click **Save**

### Step 3: Add Automations

1. In File Editor, open `automations.yaml`
2. **Scroll to the bottom** of the file
3. **Add a blank line**
4. **Copy the entire contents** of `automations_for_ha/timelapse_automations.yaml`
5. **Paste** at the bottom of `automations.yaml`
6. Click **Save**

### Step 4: Add Shell Commands

1. In File Editor, open `configuration.yaml`
2. **Look for existing `shell_command:` section**
   - If it exists, add the commands under it
   - If it doesn't exist, add to the bottom

3. **Copy the entire contents** of `automations_for_ha/timelapse_shell_commands.yaml`
4. **Paste** appropriately:

**If you DON'T have a `shell_command:` section yet:**
```yaml
# Paste the entire thing at the bottom of configuration.yaml
```

**If you ALREADY have a `shell_command:` section:**
```yaml
# Only copy the commands inside (without the "shell_command:" line)
# Add them under your existing shell_command: section
```

5. Click **Save**

### Step 5: Check Configuration

1. Go to **Developer Tools** → **YAML**
2. Click **Check Configuration**
3. Wait for the check to complete
4. ✅ If it says "Configuration valid" - proceed!
5. ❌ If there are errors - check the error message and fix the YAML syntax

**Common issues:**
- Indentation (YAML is picky about spaces!)
- Missing colons
- Duplicate keys

### Step 6: Restart Home Assistant

1. Go to **Settings** → **System**
2. Click **Restart** (top right three dots menu)
3. Confirm restart
4. Wait 2-3 minutes for Home Assistant to fully restart

---

## 🧪 Testing

### Test Dashboards

1. Check your sidebar - you should see:
   - 📹 Cameras & Security
   - 💡 Lighting Control
   - 📊 System (or whatever you named it)

2. Click on each dashboard and verify:
   - Cards load properly
   - Entities show up
   - No "entity not found" errors (some are expected if you don't have those devices)

### Test Timelapse System

#### Test 1: Take a Manual Snapshot

1. Go to **Developer Tools** → **Services**
2. Select service: `script.camera_snapshot_front_porch`
3. Click **Call Service**
4. Check for notification confirming snapshot saved

#### Test 2: Start Timelapse (SHORT TEST!)

1. Go to **Cameras & Security** dashboard
2. Under **Front Porch Camera**, click **Start Timelapse**
3. Wait 2 minutes (let it capture 2-3 snapshots)
4. Click **Stop Timelapse**

#### Test 3: Check Snapshots Were Saved

**Via File Editor:**
1. File Editor → Navigate to `/config/www/timelapses/front_porch/`
2. You should see JPEG files with timestamps

**Via Terminal (if you have Terminal add-on):**
```bash
ls -lh /config/www/timelapses/front_porch/
```

#### Test 4: Generate Video (Optional - requires ffmpeg)

1. Click **Generate Front Porch Video** button
2. Wait a few minutes
3. Check `/config/www/timelapses/` for MP4 file
4. Access at: `http://YOUR-HA-IP:8123/local/timelapses/`

**Note:** Video generation requires ffmpeg. See troubleshooting if this fails.

---

## 🔧 Troubleshooting

### Dashboard Issues

**"Entity not available" errors:**
- Normal if you don't have those specific devices
- You can edit the dashboard to remove cards for devices you don't have

**Dashboard won't save:**
- Check YAML syntax
- Make sure indentation is correct (use spaces, not tabs)
- Copy/paste the raw YAML again

**Dashboard is blank:**
- Check that you pasted the entire content
- Make sure you're not in edit mode
- Refresh your browser (Ctrl+F5 or Cmd+Shift+R)

### Timelapse Issues

**"Configuration invalid" error:**
- Check indentation in configuration.yaml
- Make sure you didn't duplicate any section headers
- Look at the specific error message - it usually points to the line number

**Scripts don't appear:**
- Make sure you restarted Home Assistant
- Check Developer Tools → States for `script.timelapse_start_front_porch`
- Verify scripts.yaml syntax

**Automations don't work:**
- Check Settings → Automations & Scenes
- Look for "Timelapse Capture" automations
- They should be disabled initially (this is correct!)
- They auto-enable when you click "Start Timelapse"

**No snapshots being saved:**
- Check automation is enabled when timelapse is running
- Check `/config/www/timelapses/` directory exists
- Check camera entities are working (view live feed first)
- Check Home Assistant log for errors

**Video generation fails:**
- **Most common issue**: ffmpeg not installed
- Install ffmpeg:
  - **Home Assistant OS**: Usually pre-installed
  - **If missing**: Terminal & SSH add-on → `apk add ffmpeg`
  - **Docker**: May need custom image with ffmpeg
- Check for errors in Home Assistant log
- Try generating manually via Terminal:
  ```bash
  ffmpeg -framerate 30 -pattern_type glob -i '/config/www/timelapses/front_porch/*.jpg' \
  -c:v libx264 -pix_fmt yuv420p /config/www/timelapses/test.mp4
  ```

**Can't access videos:**
- Make sure you're using the correct URL: `http://YOUR-HA-IP:8123/local/timelapses/`
- The `/config/www/` directory maps to `/local/` in the browser
- Check file permissions if using Docker
- Try accessing: `http://YOUR-HA-IP:8123/local/` first to see directory

---

## 📖 Usage Guide

### Creating a Timelapse

**Quick Start:**

1. Go to **Cameras & Security** dashboard
2. Choose your camera
3. Click **Start Timelapse**
4. Leave it running (minutes, hours, or days!)
5. Click **Stop Timelapse** when done
6. Click **Generate Video**
7. Wait a few minutes
8. Access video at: `http://YOUR-HA-IP:8123/local/timelapses/`

### Timelapse Best Practices

**For Construction/Project Timelapses:**
- Interval: 5-10 minutes
- Duration: Days to weeks
- Result: Smooth progress video

**For Weather/Sky Timelapses:**
- Interval: 30-60 seconds
- Duration: 12-24 hours
- Result: Fast-moving clouds/sunset

**For Plant Growth:**
- Interval: 1 hour
- Duration: Weeks to months
- Result: Slow growth visualization

**For Activity Monitoring:**
- Interval: 10-30 seconds
- Duration: Few hours
- Result: Sped-up activity

### Adjusting Settings

**Change Snapshot Interval:**
1. Go to **Cameras & Security** → **Timelapse Settings** tab
2. Adjust **Snapshot Interval** slider
3. Stop and restart timelapse for changes to take effect

**Change Video Speed:**
1. Edit the shell command in `configuration.yaml`
2. Change `-framerate 30` to:
   - `10` = slower playback
   - `60` = faster playback
3. Restart Home Assistant

**Change Video Quality:**
1. Edit the shell command in `configuration.yaml`
2. Change `-crf 23` to:
   - `18` = higher quality (larger file)
   - `28` = lower quality (smaller file)
3. Restart Home Assistant

### Managing Storage

**Snapshots Location:**
- Stored in: `/config/www/timelapses/[camera_name]/`
- Format: JPEG files with timestamps
- Can be viewed individually

**Videos Location:**
- Stored in: `/config/www/timelapses/`
- Format: MP4 files with timestamps
- Can be downloaded/shared

**Cleaning Up:**
- Use **Clear Snapshots** button on dashboard
- Or manually delete via File Editor
- Videos must be deleted manually (not auto-cleared)

**Storage Tips:**
- 1 minute interval for 24 hours ≈ 1440 images ≈ 500MB-2GB
- Generated video ≈ 50-200MB depending on quality
- Monitor `/config` disk space regularly
- Delete old timelapses periodically

---

## 🎯 Quick Reference

### Important Paths

| Item | Path |
|------|------|
| Snapshots | `/config/www/timelapses/[camera]/` |
| Videos | `/config/www/timelapses/` |
| Web Access | `http://YOUR-IP:8123/local/timelapses/` |
| Config | `/config/` |

### Services

| Service | Purpose |
|---------|---------|
| `script.timelapse_start_front_porch` | Start Front Porch timelapse |
| `script.timelapse_stop_front_porch` | Stop Front Porch timelapse |
| `script.timelapse_start_west_window` | Start West Window timelapse |
| `script.timelapse_stop_west_window` | Stop West Window timelapse |
| `script.camera_snapshot_front_porch` | Take single Front Porch snapshot |
| `script.camera_snapshot_west_window` | Take single West Window snapshot |
| `script.timelapse_generate_video_front_porch` | Generate Front Porch video |
| `script.timelapse_generate_video_west_window` | Generate West Window video |

---

## 🆘 Need Help?

1. Check Home Assistant logs: **Settings** → **System** → **Logs**
2. Look for red errors related to cameras, scripts, or automations
3. Test individual components:
   - Camera snapshot
   - Directory creation
   - ffmpeg installation
4. Check the Home Assistant community forums
5. Verify your cameras are working (can you view live feed?)

---

## ✅ Installation Checklist

Use this to track your progress:

### Dashboards
- [ ] Cameras & Security dashboard added
- [ ] Lighting Control dashboard added
- [ ] System Monitoring dashboard added
- [ ] All dashboards visible in sidebar
- [ ] Cards load without major errors

### Timelapse Configuration
- [ ] Added input_booleans to configuration.yaml
- [ ] Added template sensors to configuration.yaml
- [ ] Added scripts to scripts.yaml
- [ ] Added automations to automations.yaml
- [ ] Added shell commands to configuration.yaml
- [ ] Configuration check passed
- [ ] Home Assistant restarted
- [ ] Tested manual snapshot
- [ ] Tested timelapse start/stop
- [ ] Snapshots saving correctly
- [ ] (Optional) Video generation working

### Final Steps
- [ ] Bookmarked timelapse video URL
- [ ] Tested all camera controls
- [ ] Adjusted snapshot interval if needed
- [ ] Created test timelapse
- [ ] Cleaned up test files
- [ ] Ready to use! 🎉

---

**You're all set! Enjoy your pimped out Home Assistant setup! 🚀**
