# 📖 Quick Reference Guide

Fast reference for common tasks and configurations.

## 🚨 Emergency Commands

### Create Manual Backup
```yaml
# Developer Tools → Services
service: script.manual_backup
```

### Restart Home Assistant
```yaml
service: homeassistant.restart
```

### Reload Automations
```yaml
service: automation.reload
```

### Check Configuration
```bash
ha core check
```

## 📂 Important File Locations

| File | Purpose |
|------|---------|
| `configuration.yaml` | Main configuration |
| `automations.yaml` | All automations |
| `scripts.yaml` | Helper scripts |
| `secrets.yaml` | Secret values (NEVER commit!) |
| `home-assistant.log` | System logs |

## 🔧 Common Tasks

### Add a New Light
1. Integrate device via Settings → Devices & Services
2. (Optional) Add to `lights/` directory for organization
3. (Optional) Add to groups in `groups.yaml`

### Create an Automation
```yaml
# In automations.yaml
- id: 'unique_id_here'
  alias: 'Human Readable Name'
  description: 'What this automation does'
  trigger:
    - platform: time
      at: '08:00:00'
  condition: []
  action:
    - service: light.turn_on
      target:
        entity_id: light.bedroom
```

### Add a Template Sensor
```yaml
# In templates/example.yaml
- sensor:
    - name: "My Custom Sensor"
      state: >
        {{ states('sensor.temperature') | float + 10 }}
      unit_of_measurement: "°C"
```

### Create a Script
```yaml
# In scripts.yaml
my_script:
  alias: 'My Script Name'
  sequence:
    - service: light.turn_on
      target:
        entity_id: light.living_room
    - delay:
        seconds: 5
    - service: light.turn_off
      target:
        entity_id: light.living_room
```

## 🎨 UI Customization

### Change Entity Icon
```yaml
# In customize.yaml
sensor.my_sensor:
  icon: mdi:home-thermometer
```

### Change Entity Name
```yaml
# In customize.yaml
light.bedroom_main:
  friendly_name: "Master Bedroom Light"
```

### Hide Entity
```yaml
# In customize.yaml
sensor.useless_data:
  hidden: true
```

## 🤖 Useful Services

### Notifications
```yaml
service: notify.persistent_notification
data:
  title: "Title Here"
  message: "Message here"
```

### Backups
```yaml
service: backup.create
data:
  name: "My Backup Name"
```

### Groups
```yaml
# Turn on all lights in a group
service: light.turn_on
target:
  entity_id: group.all_lights
```

## 📊 Useful Templates

### Check if anyone is home
```jinja
{{ is_state('person.john', 'home') or is_state('person.jane', 'home') }}
```

### Count lights that are on
```jinja
{{ states.light | selectattr('state','eq','on') | list | count }}
```

### Get time in 12-hour format
```jinja
{{ now().strftime('%I:%M %p') }}
```

### Average of multiple sensors
```jinja
{% set temps = [
  states('sensor.temp1') | float,
  states('sensor.temp2') | float,
  states('sensor.temp3') | float
] %}
{{ (temps | sum / temps | length) | round(1) }}
```

## 🔍 Troubleshooting Quick Checks

### Configuration Won't Load
```bash
# Check configuration
ha core check

# View logs
tail -f /config/home-assistant.log
```

### Find Errors in Log
```bash
grep -i error /config/home-assistant.log | tail -20
```

### Automation Not Firing
1. Check automation is enabled (toggle in UI)
2. Check triggers are correct
3. View automation traces: Settings → Automations → [Your Automation] → Traces
4. Check logs for errors

### Entity Not Showing
1. Check Developer Tools → States
2. Verify integration is loaded
3. Check configuration syntax
4. Restart Home Assistant

## 🔐 Security Best Practices

- [ ] Never commit `secrets.yaml`
- [ ] Use strong passwords
- [ ] Enable 2FA if using cloud/remote access
- [ ] Keep Home Assistant updated
- [ ] Review log files regularly
- [ ] Limit exposed ports
- [ ] Use HTTPS for remote access
- [ ] Regular backups (automatic + manual)

## 📱 Mobile App

### Actions
```yaml
# Send notification
service: notify.mobile_app_<device_name>
data:
  title: "Title"
  message: "Message"
```

### With Actions
```yaml
service: notify.mobile_app_<device_name>
data:
  title: "Title"
  message: "Message"
  data:
    actions:
      - action: "ACTION_NAME"
        title: "Button Title"
```

## 🌐 Useful URLs

- **Frontend**: `http://homeassistant.local:8123`
- **File Editor**: Settings → Add-ons → File Editor
- **Logs**: Settings → System → Logs
- **Backups**: Settings → System → Backups
- **Developer Tools**: Bottom of sidebar

## 📚 Documentation Links

- [Home Assistant Docs](https://www.home-assistant.io/docs/)
- [Integrations](https://www.home-assistant.io/integrations/)
- [Automation Triggers](https://www.home-assistant.io/docs/automation/trigger/)
- [Template Docs](https://www.home-assistant.io/docs/configuration/templating/)
- [Community Forum](https://community.home-assistant.io/)

---

**Tip**: Bookmark this file for quick access! 🔖
