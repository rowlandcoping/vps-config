# The Headless Server
[Return to Main Directory](README.md)

The VPS is run on an Ubuntu service without any kind of graphical UI.  Most interaction is via the command line so it's important to be able to run basic commands.

## Contents:

[Connecting to the Server](#connecting-to-the-server)\
[Basic Server Commands](#basic-server-commands)

## Connecting to the Server
([back to top](#the-headless-server))

You can connect direct to the server from the command line in a Linux or Windowns terminal.  In Ubuntu distros:

```
ssh root@<server_ip>
```
You can also connect using VS Code.  Once you are connected you can use it in exactly the same way as you do on your local machine.

1) Install 'Remote-SSH extension in VS Code.
2) Click "Connect to Host".
3) Add: root@<server_ip>
4) Enter the password your VPS provider gave you.

For better security / convenience it's worth taking the time to set up key-based authentication.  Which I have not done yet.  Watch this space.

## Basic Server Commands
([back to top](#the-headless-server))

List files in the current directory (-a includes hidden files):
```
ls -a
```
Show the current directory:
```
pwd
```
Show disk space:
```
df -h
```
Show memory usage:
```
free -h
```
Show running processes:
```
top
htop
```
Show system info:
```
uname -a
```
Show network info:
```
ip -a
```
List all processes:
```
ps aux
```
Show path to program if installed:
```
which <program_name>
```
Show file structure (top level):
```
ls -la
```
Show file structure (directory):
```
ls -la/<directory>
```
([back to top](#the-headless-server))
