- Install the [Termux:API](https://play.google.com/store/apps/details?id=com.termux.api) app from Google Play
- On Android 7 you have to "protect" Termux:API by going into the settings / protected apps menu otherwise calls to the API like termux-battery-status will hang forever
- Install the `termux-api` package

      pkg in termux-api
- Edit (for Termux) and save the [copier script](https://github.com/jarun/nnn/blob/master/scripts/clipboard-copier/copier).
- Make the script executable:

      chmod +x /path/to/copier
- export `NNN_COPIER`:

      export NNN_COPIER="/path/to/copier"