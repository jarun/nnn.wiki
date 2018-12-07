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

# upload some files
put -O uploads file1 file2

# download some files
pget -O downloads file3 file4
```

#### connect to server and and copy selection manually

We will use a generic lftp setup example which you can follow to lftp to a SSH server and transfer your `nnn` selection to it.

1. Save your server and connection details in `~/.netrc`:

       machine sftp://server_ip_address:port login user password password
       // you can have multiple such entries for multiple servers.

2. Create an alias for this server in `~/.lftprc`:

       alias mob open sftp://server_ip_address:port

3. Use the `open app` key and type `lftp` to connect to this server.

4. Use the alias [`ncp`](https://github.com/jarun/nnn#get-selection-manually) to easily print the selection list and transfer the files. Sample operation:

       lftp :~> mob
       lftp :~> !ncp
       /home/user/Documents/881607254535850.pdf /home/user/Documents/881608306531672.pdf /home/vaio/Documents/881609237671361.pdf
       lftp :~> put -O uploads /home/user/Documents/881607254535850.pdf /home/user/Documents/881608306531672.pdf /home/user/Documents/881609237671361.pdf
       lftp :~> bye

#### more help at lftp prompt

list of supported commands:

    lftp :~> ?

help on a particular command:

    lftp :~> help put