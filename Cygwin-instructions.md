### Installation

- Install the packages `libncurses-devel` and `libreadline-devel`
- Get `nnn` source
- Compile the package

      make strip install

### Copy to Windows clipboard

- Edit (for Cygwin) and save [copier script](https://github.com/jarun/nnn/blob/master/scripts/clipboard-copier/copier).
- Make the script executable:

      chmod +x /path/to/copier
- export `NNN_COPIER`:

      export NNN_COPIER="/path/to/copier"