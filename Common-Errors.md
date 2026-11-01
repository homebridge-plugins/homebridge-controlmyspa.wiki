Here are some of the common problems you may experience with the plugin and how to resolve them.

## Login/Startup Errors

If the plugin cannot start or log in:

- Check the credentials match the ControlMySpa mobile app, and that your spa is registered there
- The log usually contains the exact reason - for more detail, set **Plugin Logging Level** to **Debug** in the plugin settings, or turn on **Homebridge Debug Mode** (Homebridge UI → Settings → Startup & Environment; a child bridge has its own Debug Mode in its child bridge settings), then restart

## Log Messages

- `Verify Config, Error Message: Email not provided in the plugin config` (or `Password not provided`)
  - The email or password is missing from the plugin settings, so the plugin stops
  - Enter both in the plugin settings and restart Homebridge
- `Failed to Discover Spas: login failed with status 401 — please check your email and password`
  - ControlMySpa did not accept the login (status 400 or 401)
  - Check the email and password are the ones you use in the ControlMySpa app
- `No spas were found on this ControlMySpa account, so the existing accessories have been left alone`
  - The cloud returned no spas. This can be a real empty account, or a ControlMySpa reply the plugin could not read (for example during maintenance)
  - Your existing accessories are kept, so your rooms, scenes and automations are not lost
  - Check the spa shows in the ControlMySpa app, then restart Homebridge
- `... The ControlMySpa cloud is not responding, which is at their end rather than yours - this will not be repeated until it is back.`
  - A request timed out or the ControlMySpa cloud returned a server error (status 5xx)
  - Nothing to change on your side - the plugin keeps trying at every refresh, and logs `The ControlMySpa cloud is responding again after ... minute(s)` once it is back
- `Configured refreshRate of ...s is below the minimum of 30s, using 60s` (or `is above the maximum`)
  - The **Refresh Rate** setting is out of range, so the default of 60 seconds is used instead
  - Set a value of 30 seconds or more

## Devices Not Appearing or Not Responding

- Restart Homebridge after any configuration change
- Check the spa works in the ControlMySpa app first - the plugin can only see what the account sees

## Getting More Help

- Search the [existing issues](https://github.com/homebridge-plugins/homebridge-controlmyspa/issues?q=is%3Aissue) - someone may have had the same problem
- If not, please [open a support request](https://github.com/homebridge-plugins/homebridge-controlmyspa/issues/new/choose) and include your Homebridge log
