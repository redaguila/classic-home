# Classic Home

A custom dashboard for [Home Assistant](https://www.home-assistant.io/) styled after 2011-era skeuomorphic mobile UI: pinstripe and linen backgrounds, glossy navigation bars, ON/OFF pill switches, grouped table rows, "slide to turn off", and glossy app-icon scenes.

It's a single HTML file with no dependencies or build step. It talks to Home Assistant directly over the WebSocket API.

| Light (pinstripe) | Dark (linen) | Phone |
|---|---|---|
| ![Light](screenshots/desktop-light.png) | ![Dark](screenshots/desktop-dark.png) | ![Phone](screenshots/phone.png) |

## Features

- **Lights:** a quick-toggle tile, room buttons, a detail card with brightness and warmth sliders plus Relax/Focus presets, and a list of all lights.
- **Slide to turn off:** drag the arrow to turn off every light. A tap only shows a hint, so it's hard to trigger by accident.
- **Climate:** a clock-face gauge with a needle. It controls a thermostat, or shows room temperature and humidity sensors if you don't have one.
- **Weather:** a classic blue widget with a 5-day forecast.
- **Security:** an Arm/Disarm segmented control for an `alarm_control_panel` (Disarm needs a second tap), with live motion-sensor rows.
- **Cameras:** framed snapshots that refresh every 30 seconds. Motion shows a red badge, and tapping a snapshot opens it full screen.
- **Scenes:** glossy app-icon tiles. The active scene gets a red ✓ badge.
- **Media:** a pocket-player-style card with power, transport and volume controls. It shows the current app for Android TV Remote devices, such as "Stremio".
- **Day/Night Mode:** toggles backed by `input_boolean` helpers.
- **Automations:** a list with on/off switches and when each last ran.
- **Theme:** Auto / Light / Dark. Auto follows Home Assistant's own dark-mode setting.
- **Layouts:** desktop, iPad and phone. On phones it uses a bottom tab bar.
- **Demo mode:** with no connection, it runs on sample data so you can try it.

## Install

1. Copy `index.html` to your Home Assistant config folder as `/config/www/classic-home.html`. Any file editor add-on, Samba or SSH works. If you've just created the `www` folder, restart Home Assistant once so it serves `/local/`.
2. Go to **Settings → Dashboards → Add dashboard → Webpage**, and set the URL to `/local/classic-home.html`.
3. Open it from the sidebar.

### Signing in

When the page is opened inside Home Assistant (browser or the iOS/Android companion app), it reuses your existing Home Assistant login, so you don't need a token.

If you open it some other way, tap the first gear icon and enter your Home Assistant URL and a long-lived access token (Profile → Security). The token is stored only in that browser's `localStorage`, never in the file.

## Configure

Edit the `CONFIG` object near the top of the `<script>` section to match your entity IDs (find them under Settings → Devices & services → Entities):

```js
const CONFIG = {
  userName: 'USER',
  quickLight: 'light.your_light',
  rooms: [{ name: 'Lamp', entity: 'light.your_lamp' }, /* … */],
  lights: ['light.a', 'light.b'],
  dayMode: 'input_boolean.day_mode',
  nightMode: 'input_boolean.night_mode',
  scenes: [{ id: 'scene.reading', name: 'Reading', icon: 'book' }, /* book | reel | moon */],
  climate: null,               // 'climate.thermostat', or null to show room sensors instead
  climateRooms: [{ name: 'LIVING', temp: 'sensor.x_temperature', hum: 'sensor.x_humidity' }],
  weather: 'weather.home',
  alarm: 'alarm_control_panel.your_alarm',
  cameras: [{ id: 'camera.front', name: 'Front', motion: 'binary_sensor.front_motion' }],
  media: [{ id: 'media_player.your_tv', name: 'TV', kind: 'movie' }],   // kind: movie | music
  automations: ['automation.x'],
};
```

Entities that don't exist show as "Unavailable", and the bell icon tells you how many configured entities weren't found.

---

The style is inspired by classic iOS. All artwork is original CSS/SVG, and this project is not affiliated with or endorsed by Apple Inc.
