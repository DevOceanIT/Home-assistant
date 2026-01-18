# Phase 2 Deployment: Manual Override, Verification & Dashboard

## 🎯 What We're Adding

1. **Manual Override Detection** - Pauses automations for 2 hours when you manually adjust lights
2. **Automation Verification** - Checks that commands worked and retries if needed
3. **Complete Dashboard** - Beautiful UI with all controls in one place

---

## 📋 Deployment Steps

### Step 1: Add Input Boolean Configuration

**Give Claude in Chrome this prompt:**
```
Open File Editor and add this line to configuration.yaml (right after the line "automation: !include automations.yaml"):

input_boolean: !include input_boolean.yaml

Then create a new file called "input_boolean.yaml" and paste the contents I'll provide next.
```

**Then paste this for input_boolean.yaml:**

```yaml
###############################################################################
# Input Booleans for Lighting System
###############################################################################

lighting_manual_override:
  name: Manual Lighting Override
  initial: off
  icon: mdi:hand-back-right

vacation_mode:
  name: Vacation Mode
  initial: off
  icon: mdi:beach

guest_mode:
  name: Guest Mode
  initial: off
  icon: mdi:account-multiple
```

---

### Step 2: Replace automations.yaml with Override Protection

**Give Claude in Chrome this prompt:**
```
Replace the entire contents of automations.yaml with the new version that includes manual override protection. I'll paste it next.
```

**Then paste the entire contents of `automations_updated.yaml`**

(I'll provide this separately below)

---

### Step 3: Add Override Detection Automations

**Give Claude in Chrome this prompt:**
```
Create a new file called "automations_override.yaml" and paste the contents I provide. This detects when you manually change lights and pauses automations for 2 hours.
```

**Then paste this:**

```yaml
###############################################################################
# Manual Override Detection Automations
###############################################################################

- id: detect_manual_override
  alias: "🖐️ Detect Manual Light Override"
  description: "Pause automations for 2 hours when lights manually adjusted"
  trigger:
    - platform: state
      entity_id:
        - light.living_room
        - light.smart_rgbtw_bulb
        - light.smart_rgbtw_bulb_2
        - light.kitchen_counter
        - light.stove_lights
        - light.tool_rack_in_living_room
        - light.glass_sculpture
        - light.lr_wall_fixture
        - light.bahai_star
  condition:
    - condition: template
      value_template: >
        {{ trigger.to_state.context.user_id != none and
           trigger.from_state.state != trigger.to_state.state }}
    - condition: state
      entity_id: input_boolean.lighting_manual_override
      state: "off"
  action:
    - service: input_boolean.turn_on
      target:
        entity_id: input_boolean.lighting_manual_override
    - service: persistent_notification.create
      data:
        title: "Manual Override Active"
        message: "Lighting automations paused for 2 hours"
        notification_id: manual_override_active
    - delay:
        hours: 2
    - service: input_boolean.turn_off
      target:
        entity_id: input_boolean.lighting_manual_override
    - service: persistent_notification.dismiss
      data:
        notification_id: manual_override_active
  mode: restart

- id: manual_override_button_reset
  alias: "🔄 Manual Override - Quick Reset Button"
  description: "Immediately end override mode when toggled off"
  trigger:
    - platform: state
      entity_id: input_boolean.lighting_manual_override
      to: "off"
  action:
    - service: persistent_notification.dismiss
      data:
        notification_id: manual_override_active
  mode: single
```

---

### Step 4: Add Verification Automations

**Give Claude in Chrome this prompt:**
```
Create a new file called "automations_verification.yaml" and paste the verification automations that check if lights are responding correctly.
```

**Then paste the entire contents of `automations_verification.yaml`**

(Provided separately below)

---

### Step 5: Update configuration.yaml to Include New Files

**Give Claude in Chrome this prompt:**
```
Update configuration.yaml to include the new automation files. Add these two lines after "automation: !include automations.yaml":

automation manual_override: !include automations_override.yaml
automation verification: !include automations_verification.yaml
```

**NOTE:** Actually, Home Assistant only allows ONE automation include, so we need a different approach...

**CORRECTED Step 5:**

**Give Claude in Chrome this prompt:**
```
We need to merge all automation files into one. Copy the contents of:
1. automations.yaml
2. automations_override.yaml
3. automations_verification.yaml

And paste them all into a single automations.yaml file (append override and verification automations to the end).
```

---

### Step 6: Validate and Restart

**Give Claude in Chrome:**
```
Go to Developer Tools → YAML → Check Configuration

If valid, restart Home Assistant.

After restart, verify these new entities exist:
- input_boolean.lighting_manual_override
- automation.detect_manual_override
- automation.verify_workday_activation
```

---

### Step 7: Install the Dashboard

**Manual steps (you'll do this):**

1. Go to **Settings** → **Dashboards**
2. Click **"+ Add Dashboard"**
3. Name it **"Lighting Control"**
4. Click the **⋮ menu** → **"Edit Dashboard"**
5. Click **⋮ menu** again → **"Raw Configuration Editor"**
6. **Delete everything** in the editor
7. **Paste the entire contents** of `dashboard_lighting.yaml`
8. Click **Save**

You'll now have a beautiful lighting dashboard with all controls!

---

## 📱 Dashboard Features

Your new dashboard includes:

### Quick Scene Buttons
- Movie Mode
- Reading Mode
- Night Mode
- Party Mode
- All Off

### Main Light Controls
- All Main Lights (master control)
- Individual room lights
- Kitchen lights section
- WLED devices section

### Automation Status
- Manual Override toggle (pause automations instantly)
- Vacation Mode toggle
- Guest Mode toggle
- List of all active automations (enable/disable)

### Transition Scripts
- Manual sunset crossfade trigger
- Manual sunrise transition trigger

### Sensors & Status
- Presence detection states
- Sun elevation and next sunrise/sunset
- Kitchen motion sensor

### System Health
- Shows any offline/unavailable devices
- Quick actions to restart automations
- Clear manual override button

---

## ✅ How Manual Override Works

1. **You manually adjust any light** (via app, voice, physical switch)
2. **System detects the change** within seconds
3. **All automations pause** for 2 hours
4. **You get a notification** saying "Manual Override Active"
5. **After 2 hours**, automations resume automatically
6. **OR** toggle off `input_boolean.lighting_manual_override` to resume immediately

**Automations that are paused:**
- Work schedule activation/deactivation
- Sunset/sunrise transitions
- Presence-based brightness
- Kitchen motion control
- WLED synchronization

**Automations that still work:**
- Manual override detection itself
- Verification checks
- Health monitoring

---

## ✅ How Verification Works

### Work Mode Verification
- 10 seconds after 8 AM on weekdays
- Checks if living room is at 3500K and high brightness
- If NOT, retries the command
- If retry fails, sends notification

### Periodic Health Checks
- Every 3 hours: Tests if lights respond to commands
- Every 6 hours: Checks WLED connection status
- Every 24 hours: Verifies motion sensor is changing states
- Every 12 hours: Checks presence sensor is functioning

### Sunset Verification
- 2 minutes after sunset script starts
- Verifies lights have begun transitioning
- Logs if brightness is still too high

### Failure Alerts
If devices go offline or stop responding, you'll get:
- Persistent notification in Home Assistant
- Entry in logbook for troubleshooting
- Specific device name in the alert

---

## 🧪 Testing

### Test Manual Override:
1. Use your phone app to manually change living room brightness
2. Within seconds, check if `input_boolean.lighting_manual_override` turns ON
3. You should see a notification "Manual Override Active"
4. Try triggering an automation manually - it should NOT execute
5. Toggle off the manual override
6. Automation should work again

### Test Verification:
1. Tomorrow at 8:05 AM, check the logbook
2. Look for "Work Mode Verification" entries
3. If lights weren't at correct settings, you'll see a retry logged

### Test Dashboard:
1. Open the new "Lighting Control" dashboard
2. Tap "Movie Mode" button - lights should dim warmly
3. Tap "All Off" - all lights should fade off smoothly
4. Use the light controls to adjust individual lights
5. Check that automation status shows correctly

---

## 🐛 Troubleshooting

### Manual Override Not Triggering
**Check:** Is the light change coming from automation vs. manual?
**Fix:** The detection looks for `trigger.to_state.context.user_id != none`

### Automations Still Running During Override
**Check:** Did you add the condition to ALL automations?
**Fix:** Every automation needs this condition:
```yaml
condition:
  - condition: state
    entity_id: input_boolean.lighting_manual_override
    state: "off"
```

### Dashboard Not Loading
**Check:** YAML syntax errors
**Fix:** Use the raw configuration editor's built-in validator

### Verification Notifications Too Frequent
**Adjust:** Change the frequency in `automations_verification.yaml`
**Example:** Change `hours: "/3"` to `hours: "/6"`

---

## 📊 Monitoring Your System

### View Manual Override Events
1. Settings → Automations → "Detect Manual Light Override"
2. Click "Traces" tab
3. See every time it was triggered and why

### View Verification Results
1. Settings → System → Logbook
2. Filter by "Verification" or "Health Check"
3. See all automated checks and their results

### View Light Command Failures
1. Settings → System → Logs
2. Look for errors from `light.turn_on` service calls
3. Identify which devices aren't responding

---

## 🎨 Customizing the Dashboard

### Change Colors
Edit `dashboard_lighting.yaml` and add:
```yaml
theme: your_theme_name
```

### Rearrange Cards
In the dashboard editor, drag and drop cards to reorder

### Add More Buttons
Copy an existing button block and change:
- `entity:` to your script
- `name:` to display name
- `icon:` to desired icon

### Remove Sections
Delete entire card blocks you don't need

---

## 💡 Pro Tips

1. **Use the Manual Override toggle** in the dashboard to pause automations before hosting guests
2. **Check System Health card** weekly to catch failing devices early
3. **Review Traces** for any automation that seems not to work
4. **Customize notification duration** - change the 2-hour delay to your preference
5. **Add the dashboard to your phone home screen** for quick access

---

## Next Steps

After deployment:
1. Use the system for a week and observe behavior
2. Adjust timing and thresholds as needed
3. Add more quick scenes based on your usage
4. Consider adding adaptive brightness from IMPROVEMENTS.md
5. Set up automated backups

---

**Ready to deploy? Start with Step 1 and work through each step with Claude in Chrome!**
