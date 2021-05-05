# Setting up ESXI host
* The script to be used makes use of the ESXI CIM Server
* The best way to enable this is via ssh
* When in the host run `/etc/init.d/wsman status`
* If it says `openwsmand is not running` then try `/etc/init.d/wsman start`
* If you get a message saying `openwsman is administratively disabled, enable sfcbd` then run `esxcli system wbem set --enable true` to enable it
* Again run `/etc/init.d/wsman start` and `/etc/init.d/wsman status` and check if it is running
* If it is then the server is all set
[More on this](https://kb.vmware.com/s/article/1025757)

# Installing Nagios
* Requirements - CentOS server with internet connection
#### Disable SELinux 
* We will need to stop enforcing SELinux: ` setenforce 0 `
* And modify the config file: `vim /etc/selinux/config `
  * Change the line ` enforcing ` to ` permissive `

#### Prepare the System 
* Nagios requires a few other services to run properly, these can be installed: ` yum install httpd php php-cli gcc glibc glibc-common gd gd-devel net-snmp openssl-devel wget unzip
-y `
* The service will also need a new user: ` useradd nagios `
* Change the password of this user using `passwd nagios`
* And its own group: ` groupadd nagcmd `
* Modify the group to add nagios: ` usermod -a -G nagcmd nagios `
* And modify the group to add apache: ` usermod -a -G nagcmd apache `

#### Download and Compile Nagios
* We will install the Nagios file to our temp directory: ` cd /tmp `
* Download Nagios: ` wget https://assets.nagios.com/downloads/nagioscore/releases/nagios-4.1.1.tar.gz `
* And the accompanying assets: ` wget http://www.nagios-plugins.org/download/nagios-plugins-2.1.1.tar.gz `
* Extract the program: ` tar zxf nagios-4.1.1.tar.gz `
* And extract the assets: ` tar zxf nagios-plugins-2.1.1.tar.gz `
* Navigate to the new Nagios directory: ` cd nagios-4.1.1 `
* Compile Nagios using the newly created group: ` ./configure --with-command-group=nagcmd `
  * ` make all `
  * ` make install `
  * ` make install-init `
  * ` make install-config `
  * ` make install-commandmode `
  * ` make install-webconf `

#### Create a password for the web GUI admin
* You will be prompted to create a password for the nagiosadmin: ` htpasswd -c /usr/local/nagios/etc/htpasswd.users nagiosadmin `

#### Compile the Nagios Plugins
* Navigate to the Nagios plugins in the temp directory: ` cd /tmp/nagios-plugins-2.1.1 `
* And compile the plugins using the nagios user and group: `./configure --with-nagios-user=nagios --with-nagios-group=nagios --with-openssl `
  * ` make all `
  * ` make install `

#### Start Nagios
* Configure your local firewall to allow http traffic: ` firewall-cmd --add-port=80/tcp --permanent `
* Then reload the firewall: ` firewall-cmd --reload `
* Additionally edit `/etc/httpd/conf/httpd.conf` changing `Listen 80` to `Listen 0.0.0.0:80` this forces use of ipv4
* Now start http for Nagios's web GUI: ` systemctl start httpd `  
* Then Start Nagios: `service nagios start` After doing this it will be usable with systemctl

#### Connect to the Nagios Web Interface
* If Nagios started properly you should now be able to connect to the interface at: ` 172.16.150.14/nagios `
* You will receive a popup to login, this will be to your nagios admin account you assigned a password to previously: Username ` nagiosadmin ` Password 
` previously created `

#### ESXI Script installation
* This script needs a special python module so to install it first install python pip with `yum install python3-pip -y`
* To install the moduel run `pip3 install pywbem`
* Now to download the script run these commands, these download it to the appropriate file path and make sure it can executed by the nagios service
```
cd /usr/local/nagios/libexec/
wget https://www.claudiokuenzler.com/nagios-plugins/check_esxi_hardware.py
chown nagios:nagios check_esxi_hardware.py
chmod 755 check_esxi_hardware.py
```
* First test the script with `python3 check_esxi_hardware.py -H 10.0.17.20 -U root -P StrongPassword123 -V auto -v`
    * `-H` is the system hostname/IP
    * `-U` is the user to authenticate as, in our case root
    * `-P` is the password to the aforementioned user
    * `-V` is the vendor flag, by running auto it will do the hard work for us
    * `-v` is verbose output
* My output looks something like this

![](https://github.com/colinChamp/SYS350-Final/blob/main/Pictures/PythonScriptOutput.png)

* After confirming this works we need to add appropriate nagios config files

#### Custom config files

* Create a file called `/usr/local/nagios/etc/objects/esxi.cfg`
* Add this to the file
```
define hostgroup {
    hostgroup_name nestedESXI
    alias ALL nested instances of ESXI
    members esxi
}

define host {
    use linux-server
    host_name esxi
    alias esxi
    address 10.0.17.20
}

define service {
    use local-service
    host_name esxi
    service_description PING
    check_command check_ping!100.0,20%!500.0,60%
}

define service {
    use generic-service
    host_name esxi
    service_description ESXI Hardware Check
    check_command check_esxi_hardware!root!StrongPassword123!auto
}
```
* So what does this all do?
* `define hostgroup`
    * `hostgroup_name` is name of hostgroup to be made
    * `alias` is longer description of hostgroup
    * `members` is which defined hosts are part of this group
* `define host`
    * `use` is the template it uses in this case `linux_server`
    * `host_name` is the servers hostname to be used later in this config file
    * `alias` is the description of the host
    * `address` is the hosts IP
* `define service`
    * `use` is the template it uses in this case `local-service` and `generic-service`
    * `host_name` is the server to execute the command on
    * `service_description` is the description of the command
    * `check_command` is the command to run
* Next we are editing `/usr/local/nagios/etc/objects/commands.cfg` by adding our custom command
* Add this to the bottom of the file
```

define command{
    command_name check_esxi_hardware
    command_line python3 $USER1$/check_esxi_hardware.py -H $HOSTADDRESS$ -U $ARG1$ -P $ARG2$ -V $ARG3$ -v
}
```
* This makes it so when the service is called from esxi.cfg it will actually run the python script
* Next up is `/usr/local/nagios/etc/nagios.cfg`
* Simply add `cfg_file=/usr/local/nagios/etc/objects/esxi.cfg` below the other cfg files
* This makes it so the nagios daemon will actually initialize and check the esxi.cfg file
* Confirm everything is set by running `/usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg`
* If this returns no errors then simply restart nagios with `systemctl restart nagios`

#### Confirming this works in the nagios web ui
* Navigate to the nagios web ui and click on the services tab on the left
* You should see a screen like this
![](https://github.com/colinChamp/SYS350-Final/blob/main/Pictures/NagiosServices.png)
* You can see the esxi commands and click on it to see more information
![](https://github.com/colinChamp/SYS350-Final/blob/main/Pictures/ESXICommand.png)
#### Sources
https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/quickstart.html

https://www.altaro.com/vmware/how-to-monitor-esxi-with-nagios-core-part-2/

https://kb.vmware.com/s/article/1025757

https://www.claudiokuenzler.com/monitoring-plugins/check_esxi_hardware.php
