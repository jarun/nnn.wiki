#### automation using an lftp script

Use the `open with` key and type `lftp -f` to connect and transfer files to/from a remote system using a lftp script file. Sample file:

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

We will use a generic lftp setup example which you can follow to lftp to a SSH server and transfer your `nnn` selection to it.

1. Save your server and connection details in `~/.netrc`:

       # this happens to be my mobile with sshd service running
       machine sftp://server_ip_address:port login your_login password your_password

2. Create an alias for this server in `~/.lftprc`:

       alias mob open sftp://server_ip_address:port

3. Create aliases in `~/.lftprc` to transfer files:

       # get nnn selection and write the `put` command in a file
       alias lst "!cat ~/.nnncp | xargs -0 echo "put -O uploads" > files.lftp"

       # upload the files to the directory uploads
       alias mv "source files.lftp; !rm files.lftp"

4. Use the `open app` key and type `lftp` to connect to this server.

5. Use the aliases to get the selection list and transfer the files. Sample operation:

       lftp :~> mob
       lftp :~> lst
       lftp :~> mv
       lftp :~> bye

#### more help at lftp prompt

list of supported commands:

    lftp :~> ?

help on a particular command:

    lftp :~> help put