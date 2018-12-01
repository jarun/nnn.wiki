- Install the Termux:API app from Google Play
- On Android 7 you have to "protect" Termux:API by going into the settings / protected apps menu otherwise calls to the API like termux-battery-status will hang forever
- Run: `pkg install termux-api`
- Edit and save copier script `copier.sh`

      #!/bin/sh
      # Termux copier script

      cat /data/data/com.termux/files/home/.nnncp | xargs -0 | termux-clipboard-set
- export `NNN_COPIER`:

      export NNN_COPIER="/path/to/copier.sh"