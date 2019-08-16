Broadly speaking, any terminal utility can be integrated with `nnn` easily. For remote file transfers, `lftp` is the preferred tool. Let's dicuss how the workflow can be simplified with `nnn`'s capabilities and `lftp` combined together.

#### automation using an lftp script

Use the `open with` key and type `lftp -f` to connect and transfer files to/from a remote system using a lftp script file. Note that you need to press <kbd>c</kbd> at the `press 'c' for cli mode` prompt.

Sample file:

```
# lftp script_file to transfer files to/from a server
# server has sshd service running and support scp

# open connection
open -u user,password -p port sftp://server_ip_address

# list files on server
ls

# create a directory
mkdir uploads

# upload some files to the directory uploads
put -O uploads file1 file2

# download some files to the current directory
pget -O downloads file3 file4
```

#### connect to server and and copy selection manually

We will use a generic lftp setup example using lftp aliases which you can follow to connect to a SSH server and transfer your `nnn` selection to it.

1. Create an alias for this server in `~/.lftprc`:

       alias mob open -u username,password sftp://server_ip_address:port

2. Create aliases in `~/.lftprc` to transfer files:

       # get nnn selection and write the `put` command in a file
       alias lst "!cat ${XDG_CONFIG_HOME:-$HOME/.config}/nnn/.selection | xargs -0 -I fname echo "put" \'fname\' > files.lftp"

       # upload the files to the directory uploads
       alias mv "source files.lftp; !rm files.lftp"

3. Use the `command prompt` key and type `lftp` to connect to this server.

4. Use the aliases to get the selection list and transfer the files. Sample operation:

       lftp :~> mob
       lftp :~> lst
       lftp :~> mv
       lftp :~> bye

#### more help at lftp prompt

list of supported commands:

    lftp :~> ?

help on a particular command:

    lftp :~> help put