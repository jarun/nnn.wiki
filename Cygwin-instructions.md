### Installation

- Install the packages `libncurses-devel` and `libreadline-devel`
- Get `nnn` source
- Compile the package

      make strip install

### Copy to Windows clipboard

- Edit and save copier script `copier.sh`

      #!/bin/sh
      # Cygwin copier script

      cat ~/.nnncp | xargs -0 | clip
- Make the script executable:

      chmod +x /path/to/copier.sh
- export `NNN_COPIER`:

      export NNN_COPIER="/path/to/copier.sh"