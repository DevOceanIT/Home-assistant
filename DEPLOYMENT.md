# Deployment Guide

## Quick Deployment Steps

### 1. Add automation include to configuration.yaml

Open File Editor in Home Assistant and add this line to your `configuration.yaml`:

```yaml
automation: !include automations.yaml
```

Place it near other includes like:
```yaml
script: !include scripts.yaml
scene: !include scenes.yaml
automation: !include automations.yaml  # <-- Add this
```

### 2. Replace automations.yaml

**Copy the entire contents of `automations.yaml` from this repo and paste it into your Home Assistant File Editor, replacing the current automations.yaml file.**

### 3. Replace scripts.yaml

**Copy the entire contents of `scripts.yaml` from this repo and paste it into your Home Assistant File Editor, replacing the current scripts.yaml file.**

### 4. Validate Configuration

1. Go to **Developer Tools** → **YAML**
2. Click **"Check Configuration"**
3. Wait for validation result
4. If errors appear, check the log details

### 5. Restart Home Assistant

1. **Settings** → **System** → **Restart**
2. Wait 2-3 minutes for full restart
3. Check that you can access the UI again

### 6. Verify Automations Loaded

1. **Settings** → **Automations & Scenes**
2. You should see these automations:
   - ⏰ Work Schedule - Activate (8 AM)
   - 🕔 Work Schedule - Deactivate (5 PM)
   - 👤 Presence - Brightness Boost
   - 👤 Presence - Dim After 15 Minutes
   - 🌅 Sunset Crossfade - Start at 4° Sun Elevation
   - 🌙 Sunset - Evening Final State
   - ☀️ Sunrise - Morning Gradual Brightening
   - 🍳 Kitchen - Motion On
   - 🍳 Kitchen - Motion Off After 5 Minutes
   - 💡 WLED - Sync with Main Lights

3. Verify they're all **enabled** (toggle should be on)

### 7. Test an Automation

1. Click on an automation (e.g., "Kitchen - Motion On")
2. Click **"Run"** in the top right
3. Verify the lights respond
4. Click **"Traces"** to see execution log

## Common Issues

### Issue: "Configuration invalid"

**Check for:**
- YAML indentation (must use spaces, not tabs)
- Entity IDs that don't exist on your system
- Missing files referenced by `!include`

**Fix:**
- Review the error message in the YAML validation
- Check entity IDs in Developer Tools → States
- Ensure all included files exist

### Issue: Automations still not appearing

**Verify:**
- `automation: !include automations.yaml` is in configuration.yaml
- File is named exactly `automations.yaml` (case sensitive on some systems)
- File is in the same directory as configuration.yaml

### Issue: Color temperature commands fail

**Check:**
- Your lights support `color_temp_kelvin` (requires HA 2023.6+)
- For older HA, change to `color_temp` and use mireds
- Some lights don't support color temperature at all

**Fix for older HA:**
Replace `color_temp_kelvin: 3500` with `color_temp: 285` (use mired calculator)

### Issue: WLED colors look wrong

**Adjust:**
- RGB values in automations.yaml
- WLED white balance settings
- WLED color correction in device settings

### Issue: Sunset crossfade triggers at wrong time

**Check:**
- Home Assistant timezone: Configuration → General → Time Zone
- Sun elevation: Developer Tools → States → sun.sun → elevation attribute
- Adjust trigger elevation in automation if needed

## Rollback Procedure

If something goes wrong:

1. **Restore your backup files** (you made backups, right?)
2. Replace automations.yaml with your backup
3. Replace scripts.yaml with your backup
4. Validate configuration
5. Restart Home Assistant

## Entity ID Mapping

Update these in the YAML files if your entity IDs are different:

### Main Lights
- `light.living_room` → Your main living room light
- `light.smart_rgbtw_bulb` → Your front window lamp
- `light.smart_rgbtw_bulb_2` → Your farmer lamp

### Kitchen Lights
- `light.kitchen_counter` → Your kitchen counter/stove lights
- `light.stove_lights` → Your stove lights

### WLED Devices
- `light.tool_rack_in_living_room`
- `light.glass_sculpture`
- `light.lr_wall_fixture`
- `light.bahai_star`

### Sensors
- `binary_sensor.presence_filtered` → Your main presence sensor
- `binary_sensor.kitchen_motion_sensor` → Kitchen motion
- `binary_sensor.living_room_presence_sensor` → Living room presence

### Groups
- `light.all_main_lights` → All non-WLED lights
- `light.all_wled` → All WLED devices

## Post-Deployment Testing

### Test 1: Manual Trigger
1. Go to Settings → Automations
2. Click "Work Schedule - Activate"
3. Click "Run"
4. Verify lights change to 3500K at 100%

### Test 2: Script Execution
1. Go to Developer Tools → Services
2. Service: `script.activate_movie_mode`
3. Click "Call Service"
4. Verify lights dim to movie mode settings

### Test 3: Presence Detection
1. Move away from presence sensor
2. Wait 15+ minutes
3. Verify lights dim to 30%
4. Return to presence sensor
5. Verify lights brighten

### Test 4: Kitchen Motion
1. Trigger kitchen motion sensor
2. Verify kitchen lights turn on
3. No motion for 5+ minutes
4. Verify kitchen lights turn off

## Monitoring

### View Recent Automation Executions
1. Settings → Automations
2. Click any automation
3. Click "Traces" tab
4. See last 5 executions with full details

### Check Current Light States
1. Developer Tools → States
2. Filter by `light.`
3. See current brightness, color temp, RGB values

### System Logs
1. Settings → System → Logs
2. Filter: "automation" or "script"
3. Look for errors or warnings

## Support

If you encounter issues:

1. Check logs first (Settings → System → Logs)
2. Verify entity IDs match your system
3. Test individual automations manually
4. Check automation traces for failure points
5. Validate YAML syntax carefully

## Next Steps

After successful deployment:

1. **Customize timing** - Adjust work hours to your schedule
2. **Fine-tune colors** - Adjust color temperatures to preference
3. **Add dashboards** - Create UI cards for quick scene activation
4. **Set up voice commands** - Integrate with Google/Alexa
5. **Monitor for a week** - Ensure automations trigger as expected
6. **Iterate and improve** - Adjust based on actual usage patterns
