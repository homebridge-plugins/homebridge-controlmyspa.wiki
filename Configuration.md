⚠️ It is recommended (and easier) to use the Homebridge UI plugin settings screen to configure the plugin. The settings screen is generated from the same source as this page, and always reflects the full, current set of options.

This page is for reference and for users who edit their configuration JSON manually.

## Required Settings

Add the following to your configuration file inside the `platforms` array.

```json
{
   "name": "ControlMySpa",
   "credentials": {
      "email": "your-controlmyspa-email",
      "password": "your-controlmyspa-password"
   },
   "platform": "ControlMySpa"
}
```

- ⚠️ The `"platform": "ControlMySpa"` line **must not** be changed
- Use the same credentials as the ControlMySpa mobile app - your spa must already be registered there.

## Credentials (`credentials`)

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `email` | `string` | - | The email for your ControlMySpa account. |
| `password` | `string` | - | The password for your ControlMySpa account. |

## Options (`options`)

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `devices` | `array` | - |  |
| `refreshRate` | `number` | - | How often, in seconds, the plugin fetches the latest spa state from the ControlMySpa cloud. Default is 60, minimum is 30. |
| `recordHistory` | `boolean` | `true` | Keep 30 days of water temperature, estimated energy, and when the jets, blower, heater and filter cycles ran, for the Dashboard tab on this page. Turn off to stop recording; the history already kept stays until it ages out. |
| `logging` | `string` | `default` | None turns off all messages from this plugin. Standard shows normal activity, warnings and errors. Debug adds detailed messages, and is what to use when reporting a problem. Default behaves the same as Standard, and also shows debug messages when Homebridge's own debug mode is on. |
