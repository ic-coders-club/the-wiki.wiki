SSH stands for Secure SHell.  It represent the most common way of connecting to remote machines in HEP.  Most people are familiar with its basic usage but there are many techniques which will make your life a lot quicker and easier.

### Tips
* Use sshfs to mount remote drives as if they were local e.g. after creating a folder in your local computer home directory called 'lx_home':
```
sshfs -o workaround=rename remote_server_name:/home/hep/jbloggs ~/lx_home
```
where remote_server_name represents the full remote server name. This will mount your lx home directory such that it appears to be a local folder on your personal machine.  The folder can be unmounted with:
```
fusermount -u lx_home
```
* Use the config file.  Creating a file called ~/.ssh/config allows you to create a great many labour saving devices, including host aliases, automatic tunnels and port redirections, keep alive pings, multiplexing, and so. See the links below for an introduction. A simple example providing aliases: 
```
# ~/.ssh/config
Host lx04
	HostName remote_server_name04
	User bloggs
Host lx05
	HostName remote_server_name05
	User jbloggs
```
would provide short aliases instead of the full long user name (recognised by both ssh and scp).

### Links
* A great description of creating ssh tunnels easily using the ssh config file can be found at http://magazine.redhat.com/2007/11/27/advanced-ssh-configuration-and-tunneling-we-dont-need-no-stinking-vpn-software/