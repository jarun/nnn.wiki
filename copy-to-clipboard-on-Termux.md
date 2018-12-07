- Install the [Termux:API](https://play.google.com/store/apps/details?id=com.termux.api) app from Google Play
- On Android 7 you have to "protect" Termux:API by going into the settings / protected apps menu otherwise calls to the API like termux-battery-status will hang forever
- Install the `termux-api` package

      pkg in termux-api
- Edit and save copier script `copier.sh`

      #!/bin/sh
      # Termux copier script

      cat /data/data/com.termux/files/home/.nnncp | xargs -0 | termux-clipboard-set
- Make the script executable:

      chmod +x /path/to/copier.sh
- export `NNN_COPIER`:

      export NNN_COPIER="/path/to/copier.sh"