# Home Assistant Lighting Automation System

Complete lighting automation system with workday schedules, sunset crossfades, and WLED coordination for Home Assistant.

## 🌟 Features

### Workday Lighting (8 AM - 5 PM)
- Automatically activates 3500K lighting at 100% brightness at 8 AM on weekdays
- Optimized for alertness and productivity during work hours
- Automatically deactivates at 5 PM and returns to normal lighting

### Sunset Crossfade
- **60-minute imperceptible transition** starting at 4° sun elevation
- Smoothly shifts from 5500K daylight to 2200K warm evening light
- Four-stage gradual transition for natural lighting feel
- Coordinates all light types (Hue, Shelly, WLED)

### Sunrise Gradual Brightening
- 30-minute gentle morning wake-up starting 30 minutes before sunrise
- Transitions from 2700K warm to 5000K daylight
- Gradually increases brightness for natural awakening

### Presence-Based Adjustments
- Automatically brightens when presence detected
- Dims to 30% after 15 minutes of no presence
- Context-aware based on time of day

### Motion-Activated Kitchen Lighting
- Kitchen lights auto-on when motion detected
- Auto-off after 5 minutes of no motion
- Smart enough not to turn on if already on

### WLED Scene Coordination
- Keeps WLED devices synchronized with main lighting
- Maintains consistent ambiance across different light types
- RGB color temperature matching for seamless integration

### Quick Scene Scripts
- **Movie Mode** - Dim warm lighting (2200K, 15%)
- **Reading Mode** - Bright neutral (4000K, 90%)
- **Night Mode** - Very dim red-orange (5%)
- **Party Mode** - Colorful WLED effects
- **All Off** - Smooth fade to off

## 📋 Hardware Requirements

### Lights
- **Philips Hue / Smart RGBTW Bulbs**
  - Front Window Lamp
  - Farmer lamp

- **Shelly Switches**
  - Kitchen Counter lights
  - Kitchen Stove lights
  - Kitchen Toe Kick

- **WLED Devices**
  - Tool rack in living room
  - Glass sculpture
  - LR Wall fixtures (with segments)
  - Bahai Star (with 5 segments)
  - Eternaglo Plus
  - JR's fixture
  - 16x32 grid

### Sensors
- **binary_sensor.presence_filtered** - Main presence detection
- **binary_sensor.living_room_presence_sensor** - Living room specific
- **binary_sensor.kitchen_motion_sensor** - Kitchen motion
- **Wenzhi 24GHz Presence Sensor** (if configured separately)

## 🚀 Installation

### Step 1: Backup Your Current Configuration
```bash
# In Home Assistant File Editor, download copies of:
- automations.yaml
- scripts.yaml
- configuration.yaml
```

### Step 2: Update configuration.yaml

Add these lines to your `configuration.yaml` (if not already present):

```yaml
automation: !include automations.yaml
script: !include scripts.yaml
scene: !include scenes.yaml
input_boolean: !include input_boolean.yaml

# Add workday sensor if you don't have it
binary_sensor:
  - platform: workday
    name: Workday Sensor
    country: US  # Change to your country
    workdays: [mon, tue, wed, thu, fri]
    excludes: [sat, sun, holiday]
```

### Step 3: Replace Files

1. **automations.yaml** - Replace with the new automations.yaml from this repo
2. **scripts.yaml** - Replace with the new scripts.yaml from this repo

### Step 4: Validate Configuration

1. Go to **Developer Tools** → **YAML**
2. Click **"Check Configuration"**
3. Ensure it shows "Configuration valid!"

### Step 5: Restart Home Assistant

1. Go to **Settings** → **System** → **Restart**
2. Wait for restart to complete

### Step 6: Verify Automations

1. Go to **Settings** → **Automations & Scenes**
2. You should see all automations listed with their emoji icons
3. Check that they're enabled

## 🔧 Customization

### Adjusting Color Temperatures

Edit the `color_temp_kelvin` values in automations.yaml:
- **5500K** - Cool daylight (energizing)
- **4000K** - Neutral white (balanced)
- **3500K** - Warm white (focus/productivity)
- **2700K** - Soft white (relaxing)
- **2200K** - Warm glow (evening/cozy)

### Changing Work Hours

Edit the `work_schedule_activate` and `work_schedule_deactivate` automations:

```yaml
trigger:
  - platform: time
    at: "08:00:00"  # Change to your start time
```

### Modifying Sunset Crossfade Timing

Edit the script `sunset_crossfade_60min` transition times:
- Each stage has a `transition` value in seconds
- Default: 900 seconds (15 minutes) per stage
- Adjust delays between stages to match

### WLED RGB Color Temperature Equivalents

For WLED devices, use these RGB values for color temperature matching:
- **6500K** - [255, 249, 253] (Cool daylight)
- **5000K** - [255, 244, 229] (Daylight)
- **4000K** - [255, 240, 214] (Neutral white)
- **3500K** - [255, 227, 188] (Warm white)
- **2700K** - [255, 197, 143] (Soft white)
- **2200K** - [255, 147, 41] (Warm glow)
- **2000K** - [255, 138, 18] (Candlelight)

## 📱 Using the Quick Scenes

Activate scenes through:
- **Voice**: "Hey Google, activate Movie Mode"
- **UI**: Settings → Scripts → Run script
- **Automations**: Add as actions to your own automations
- **Dashboard**: Add script buttons to your dashboard

## 🐛 Troubleshooting

### Automations Not Appearing in UI
- Check that `automation: !include automations.yaml` is in configuration.yaml
- Validate configuration in Developer Tools
- Check logs for YAML syntax errors

### Color Temperature Not Working
- Ensure lights support `color_temp_kelvin` (HA 2023.6+)
- Older HA versions use `color_temp` (mireds)
- Check entity capabilities in Developer Tools → States

### WLED Colors Don't Match
- WLED uses RGB, not color temperature
- Adjust RGB values in automations.yaml
- Some WLED effects override color settings

### Sunset Crossfade Not Triggering
- Check sun elevation: Developer Tools → States → sun.sun
- Verify timezone is correct in HA settings
- Check automation traces in UI

### Presence Detection Not Working
- Verify sensor entity ID matches your configuration
- Check sensor state in Developer Tools → States
- Adjust timeout delays if too sensitive/insensitive

## 📊 Monitoring & Debugging

### View Automation Traces
1. Settings → Automations & Scenes
2. Click any automation
3. Click "Traces" to see execution history

### Check Script Progress
1. Developer Tools → States
2. Filter for `script.`
3. See which scripts are currently running

### View Logs
1. Settings → System → Logs
2. Filter by "automation" or "script"

## 🔮 Future Improvements

### Suggested Enhancements
- [ ] Add adaptive lighting based on outdoor brightness sensor
- [ ] Circadian rhythm integration with time-based color temperature
- [ ] Per-room presence tracking for localized control
- [ ] Manual override detection (don't auto-adjust if user changed)
- [ ] Seasonal adjustments (longer/shorter days)
- [ ] Weather-based brightness compensation
- [ ] Energy monitoring and usage optimization
- [ ] Voice command shortcuts via Assist
- [ ] Mobile app quick actions
- [ ] Guest mode (different schedules)

### WLED Advanced Features
- [ ] Synchronized effects across multiple WLED devices
- [ ] Music-reactive lighting integration
- [ ] Custom preset scenes stored in WLED
- [ ] Segment-based animations
- [ ] Notification alerts via light flashes

## 📝 Version History

### v1.0.0 (2026-01-18)
- Initial release
- Workday lighting automation (3500K, 8 AM-5 PM)
- 60-minute sunset crossfade starting at 4° sun elevation
- 30-minute sunrise gradual brightening
- Presence-based brightness adjustments
- Motion-activated kitchen lighting
- WLED scene coordination
- Quick scene scripts (Movie, Reading, Night, Party modes)
- Modern Home Assistant syntax (color_temp_kelvin)

## 🤝 Contributing

This is a personal lighting system, but feel free to:
- Fork and adapt to your hardware
- Submit issues for bugs
- Suggest improvements
- Share your customizations

## 📄 License

MIT License - Use freely, modify as needed, no warranty provided.

## 🙏 Acknowledgments

- Home Assistant community for inspiration
- WLED project for amazing LED control
- Philips Hue and Shelly for reliable hardware
