## 1. Install

### Homebridge UI

Simply go to the 'Plugins' page, search `ControlMySpa` and install the `@homebridge-plugins/homebridge-controlmyspa` plugin.

### Manually

This will only work if you are using a platform which installs plugins globally.

```bash
sudo npm i -g @homebridge-plugins/homebridge-controlmyspa
```

## 2. Configure

If you use the Homebridge UI then a configuration screen will appear after installing the plugin where you can enter the same credentials you use for the ControlMySpa mobile app.

1. Your spa must already be set up and working in the ControlMySpa mobile app.
2. Enter your ControlMySpa account e-mail and password in the plugin settings.
3. Click **Save** and restart Homebridge.

See the [[Configuration]] page for JSON configuration templates and other optional settings if editing the configuration manually.

## 3. Restart

And voila, your spa *should* be added to your Homebridge instance with its thermostat, jets, blowers and lights.
