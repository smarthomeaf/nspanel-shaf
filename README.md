![Three NSPanel screens: Lights, Home and AC](images/hero.png)

# NSPanel-shaf
NSPanel-shaf is based on marcfagers original work and MarkWattTech update.

Thank you to @MarkWattTech for putting a Tutorial togther on how to flash the the Sonoff NSPanel (https://youtu.be/p-AK4o5jOSI).  I have taken what he has put togther and simplified the code for easier editing.   Addtioanlly, I also have created a new HMI to add additional items to the the Main Page.   

**You edit one short list of entities, and the panel does the rest.** Weather, lights, a lock, music and your AC, all running locally through ESPHome and Home Assistant.

![Turning on a lamp, opening the AC page and changing the temperature](images/demo.gif)

## What's new

- **Taps land where you point.** The touch areas used to sit to the right of the pictures. On the Music, Lights and AC pages they now match the pictures exactly.
- **An AC page.** A full thermostat with a dial, mode and fan speed, opened from the Lights page.
- **Four lights** instead of three, each showing its name and on/off state.
- **Room temperature comes straight from the panel**, in °F or °C.
- **Works with current ESPHome.** The 2022 config no longer builds. This one builds with 2026.11.3.

Already have this on your wall? See [Updating](#updating-from-the-2022-version). You keep the same screen file.

## The pages

Swipe left or right to move between Home, Music and Lights.

### Home

![Home page with six numbered spots](images/home.png)

| | What it shows | Setting |
|---|---|---|
| 1 | Outside temperature, and the weather icon above it | `weather` |
| 2 | Outside temperature from your own sensor | `outside_temp` |
| 3 | Anything you want (here, the house mode) | `text1` |
| 4 | Anything you want (here, an indoor temperature) | `text2` |
| 5 | Room temperature, measured by the panel | `temp_unit` |
| 6 | A lock. Tapping it locks the door. | `lock` |

### Lights, Music and AC

| Lights | Music | AC |
|---|---|---|
| ![Lights page](images/lights.png) | ![Music page](images/music.png) | ![AC page](images/ac.png) |
| Tap a tile to toggle it. Lights, switches and fans all work. | Shows the song and artist. Play/pause works. | Tap − and + for temperature, or Mode and Fan to step through your AC's settings. |

## Exact touch areas

![Touch areas before and after, on the Lights and Music pages](images/touch.png)

The touch areas are baked into the screen file, and they sit too far right. Moving them there means rebuilding the screen in the Nextion Editor.

This config skips them. It asks the screen for the exact spot you tapped, then looks that spot up in a small table called `tap_areas` in `nspanel.yaml`:

```yaml
# page, left, top, width, height, button number
  2,   3,   3, 109, 109,  1,
  2, 115,   3, 109, 109,  2,
```

- **To move or resize a button,** change its numbers. The screen is 480 wide and 320 high.
- **To add a button,** add a row with a new number, then say what it does in `tap_check`.
- **To find a spot,** tap it and look at the **Last tap** sensor in Home Assistant.
- **If every tap lands too far to one side,** set **Tap shift** in Home Assistant. Most panels should be fine at 0.

If the screen never reports an exact tap, the old touch areas keep working as a backup. The lock on the Home page still uses its old one.

## Installation

You need a Sonoff NSPanel, Home Assistant with ESPHome, and a USB-to-serial adapter for the first flash.

> [!WARNING]
> The NSPanel is wired to house power. Turn off the breaker before you take it off the wall, and never connect the USB adapter while it has mains power.

1. **Get the panel ready to flash.** Follow the [MarkWattTech video](https://youtu.be/p-AK4o5jOSI), but use the files from this repo.
2. **Add your secrets** to ESPHome: Wi-Fi name, Wi-Fi password and `tft_upload_url`. See [secrets.yaml](secrets.yaml) for an example.
3. **Put [hmi.tft](hmi.tft) where the panel can download it.** The `www` folder in Home Assistant works well. `tft_upload_url` has to point to it.
4. **Copy [nspanel.yaml](nspanel.yaml) into ESPHome** and change the [settings](#settings) at the top.
5. **Click Validate, then Install.** The first install goes over USB. After that it's wireless.
6. **Add the panel to Home Assistant.** It usually shows up by itself under Devices & Services.
7. **Let it control things.** In the ESPHome integration, open the panel's options and turn on "Allow the device to perform Home Assistant actions". Without this, taps do nothing.
8. **Load the screen file.** Run the `esphome.nspanel_upload_tft` action in Home Assistant. The panel drops offline while it loads, so watch the progress on its screen. Restart it when it's done.

## Settings

Everything you need to change is at the top of `nspanel.yaml`:

```yaml
  device_name: masterpanel

  # Home page
  weather: weather.forecast_home
  outside_temp: sensor.outside_temperature
  temp_unit: °F

  # Lights page
  light0: light.ceiling
  light0_type: light
```

- **`device_name`** becomes part of every entity's name, so pick it once and keep it.
- **`light0_type`** is the part of the entity before the dot. For `switch.desk` it's `switch`.
- **Names on the tiles** come from Home Assistant. About 8 letters fit.

### Setting up the AC page

| Setting | What to put there |
|---|---|
| `ac` | Your `climate` entity |
| `ac_min`, `ac_max` | The coldest and warmest it accepts |
| `ac_mode_list` | Its modes, in the order the Mode button should step through them |
| `ac_fan_list` | Its fan speeds, spelled the way Home Assistant spells them |
| `show_ac` | `'false'` if you don't have an AC |

You'll find the modes and speeds in Developer Tools, States, under `hvac_modes` and `fan_modes`. Temperature changes one degree per tap.

## Actions you can use in automations

These start with `esphome.nspanel_`:

| Action | What it does |
|---|---|
| `notification` | Shows a message for 15 seconds, with a sound |
| `play_rtttl` | Plays a ringtone on the buzzer |
| `set_page` | Jumps to a page: 0 Home, 1 Music, 2 Lights |
| `wakeup_screen` | Wakes the screen |
| `send_command` | Sends a command straight to the screen, for testing |
| `upload_tft` | Loads the screen file again |

There's also a `display_qr` action, but it may show a blank page.

## Updating from the 2022 version

1. Save a copy of your current config.
2. Paste in the new `nspanel.yaml` and copy your own entities into the top section.
3. Keep your old `device_name` and `esphome: name:`, or Home Assistant will treat it as a new panel.
4. Fill in the new settings: `light3`, `light3_type` and the AC ones. `room_temp` is gone.
5. Validate, then Install. The screen file hasn't changed, so you don't need to load it again.

## Known limitations

- On the Music page, only play/pause does something. The other buttons have a spot ready, but no action yet.
- There's one page of lights. The AC page uses the second one.
- The physical buttons switch the relays, but don't wake the screen.

## To do

- [ ] Make previous, next, volume and the playlists work
- [ ] Wake the screen with the physical buttons
- [ ] More pages of lights, and all 8 buttons on each
- [ ] More icons for the Lights page, and an easier way to change them
- [ ] A portrait screen design
- [x] Fix play/pause and the song and artist
- [x] A fourth light

## Files

| File | What it is |
|---|---|
| `nspanel.yaml` | The ESPHome config |
| `hmi.tft` | The finished screen file the panel loads |
| `landscape.HMI` | The screen design, for the Nextion Editor (Windows) |
| `secrets.yaml` | Example secrets. Keep your real ones out of GitHub. |

The pictures on this page are drawn from the real screen file, with made-up entities.

## Credits

marcfagers - https://github.com/marcfager/nspanel-mf

MarkWattTech https://github.com/MarkWattTech/MWT-NSPanel

We will work on getting a video uploaded to our youtube Channel https://www.youtube.com/SmartHomeAF, but in the meantime use @MarkWattTech channel to get Started and use my nspanel.yaml and hmi.tft files instead.

Any information and/or code found here is used on your own risk.
