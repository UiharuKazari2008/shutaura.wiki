# Prerequisite Installations
On all hosts that will be running Kanmi or Sequenzia run this command: <br/>
```shell
sudo apt install -y git curl core-utils ffmpeg build-essential libcairo2-dev libpango1.0-dev libjpeg-dev libgif-dev librsvg2-dev
```

## MySQL
### Install
[Install MySQL](https://www.digitalocean.com/community/tutorials/how-to-install-the-latest-mysql-on-debian-10), Please note that Sequenzia uses some features specific to Oracle MySQL and if you use MariaDB there may be issues storing Unicode data<br/>
**Please write down your MySQL password so you don't forget them**

```shell
sudo apt update
sudo apt install gnupg
cd /tmp
wget https://dev.mysql.com/get/mysql-apt-config_0.8.13-1_all.deb
sudo dpkg -i mysql-apt-config*
sudo apt install mysql-server
sudo systemctl status mysql
```
Now do the secure setup to do the base level security updates **This is not required but is extremely recommended! so just do it...**<br/>
```shell
sudo mysql_secure_installation
```
```shell
Securing the MySQL server deployment.

Enter password for user root: 

VALIDATE PASSWORD COMPONENT can be used to test passwords
and improve security. It checks the strength of password
and allows the users to set only those passwords which are
secure enough. Would you like to setup VALIDATE PASSWORD component?

Press y|Y for Yes, any other key for No: y
Change the password for root ? ((Press y|Y for Yes, any other key for No) : n
Remove anonymous users? (Press y|Y for Yes, any other key for No) : y
Disallow root login remotely? (Press y|Y for Yes, any other key for No) : n
Remove test database and access to it? (Press y|Y for Yes, any other key for No) : y
Reload privilege tables now? (Press y|Y for Yes, any other key for No) : y</pre>
```
### Import Database Structure
Download the latest database structure file from Komoe Code, replace v17 with the latest version:<br>
```shell
wget https://code.acr.moe/kazari/sequenzia-framework/-/raw/main/install/kanmi_database_mysql_v19.sql?inline=false
```
Load the base database structure into the server:<br/>
```shell
mysql -u root -p < kanmi_database_mysql_*.sql
```

**Apply any SQL Patches that have been released in the CHANGELOG.md sense the base structure version, Failure to do so will result in errors or data integrity issues**

### Create user accounts
```shell
mysql -u root -p
```
**Obviously change the password before running these lines**
```mysql
CREATE USER 'remote-admin'@'%' IDENTIFIED BY 'MySecurePassword';
GRANT ALL PRIVILEGES ON *.* TO 'remote-admin'@'%';
CREATE USER 'kanmi'@'%' IDENTIFIED WITH mysql_native_password BY 'MySecurePassword';
CREATE USER 'sequenzia'@'%' IDENTIFIED WITH mysql_native_password BY 'MySecurePassword';
GRANT ALL PRIVILEGES ON kanmi_system.* TO 'kanmi'@'%';
GRANT ALL PRIVILEGES ON kanmi_system.* TO 'sequenzia'@'%';
FLUSH PRIVILEGES;
QUIT;
```
**MariaDB Users need to remove "IDENTIFIED WITH mysql_native_password" from theses commands**


## RabbitMQ
### Install
[Install RabbitMQ](https://www.digitalocean.com/community/tutorials/how-to-install-and-manage-rabbitmq)
```shell
sudo echo "deb http://www.rabbitmq.com/debian/ testing main" >> /etc/apt/sources.list
sudo curl http://www.rabbitmq.com/rabbitmq-signing-key-public.asc | sudo apt-key add -
sudo apt-get update
sudo apt-get install rabbitmq-server
```
* Uncomment ulimit `nano /etc/default/rabbitmq-server`
* Enable Management `rabbitmq-plugins enable rabbitmq_management`
* Enable RabbitMQ Service `service rabbitmq-server start`

### Create Accounts
```shell
rabbitmq-plugins enable rabbitmq_management
rabbitmq-plugins enable rabbitmq_shovel rabbitmq_shovel_management
rabbitmqctl add_user admin MySecurePassword
rabbitmqctl delete_user guest
rabbitmqctl set_permissions -p / admin ".*" ".*" ".*"
rabbitmqctl set_user_tags admin administrator
rabbitmqctl add_user kanmi MySecurePassword
rabbitmqctl set_permissions -p / kanmi ".*" ".*" ".*"
rabbitmqctl add_user sequenzia MySecurePassword
rabbitmqctl set_permissions -p / sequenzia ".*" ".*" ".*"
```
* Please do not use special characters in server accounts passwords

Verify your login to the RabbitMQ Interface: `https://hostname:15672`

## NodeJS
[Install NodeJS 14 LTS](https://tecadmin.net/install-latest-nodejs-npm-on-debian) should be installed on all Kanmi and Sequenzia Servers:<br/>

```shell
apt-get install curl software-properties-common
curl -sL https://deb.nodesource.com/setup_14.x | bash -
apt-get install nodejs
node -v
```

If you run into issue with installation due to a 404 of the RabbitMQ repo, just comment out the line to disable it `nano /etc/apt/sources.list` as we wont need it after installation.

# Discord
Required steps to setup discord:<br/>
Suggestion: Create a new discord account that will be the owner of the Bots and Storage Servers<br/>
* This keeps them out of your server list
* Prevents data loss in the event someone could gains access to your account
* There is a built in Elevation commands in AuthWare to get permissions when you need it

## Storage Server
Now create your first data storage server, This is where data will be stored. You can create additional servers later.<br/>

Here are some important things to consider:<br/>
- Data Storage servers should be separate from end users for privacy and security reason
  - Community members and administrators that are not actual sequenzia server administrators should NEVER have access to data storage servers.
  - There is very little administration that can be done outside of Sequenzia due to the sheer amount of data that can add up and become burred into the channels.
- There should always be a "Home Server" that all logging and commands will occur in, this first server should be it
- Users that will login and access Sequenzia will be in a separate "AuthWare Enabled" server.
  - You do not have to but if you want to add other users its easier to just add roles in a existing community
  - To start your first servers will have AuthWare enabled, please disable it after you have setup AuthWare on a server.

**Make sure your Discord client is in Developer Mode to be able to Copy IDs: User Settings > Advanced > Developer Mode**<br/>

[Create a new Discord server based on Server Template](https://discord.new/24abfE2KTdd9)<br/>
**It is not suggested that you make a new server if this is your first time and are new to the structure of JuneFS.**<br/>

* Add a image to your server, If you want to use the default there is one provided in /assets/seq.png and /assets/datastore.png
* Set a name for your server
* Import the emojis into your server from /assets/emojis/, **Do not change there names**
  - If you don't, the automatic setup will not setup reaction actions and CMS will not work out the box.

Your new server should look like the one bellow, Do not do anything with the server yet<br>
[[/images/Web_capture_15-7-2021_14341_discord.jpeg|Bland Template Server]]

## AuthWare
Next, You will want to enable a server that contains members to be AuthWare enabled, this will provision users with the appropriate roles to access Sequenzia and its contents.
Here are some important things to consider:<br/>

* You can add this bot to any any existing server as long as you create the required roles
* New servers must be registered with the database manually
* Each AuthWare Server should each have similar Roles like bellow
  * Framework - Bot Role that contains the AuthWare and Sequenzia Bots
  * Admin Mode - Elevated User Status for Administration Tasks (For Elevation Feature) - Required for Data Storage Servers
  * Manager - Elevate to Administrator Mode, and other admin functions - Required for Data Storage Servers
  * Access - Allowed to Login - REQUIRED
    * The named permissions that you would like to assign
    * "Some Permission" Read - Read/View a group of channels
    * "Some Permission" Write - Upload to a group of channels
    * "Some Permission" Manage - Move/Delete from a group of channels
  * The bot must have permissions above the administrator mode in order to elevation
    * If you do not want the security of elevation then "Admin Mode" but Manager Role is still required

Example of the Roles Layout:<br/>
Use the Template Roles for permissions required<br/>
[[/images/Web_capture_15-7-2021_15251_discord.jpeg|Auth Roles]]

* Create the Discord Application for AuthWare - https://ptb.discord.com/developers/applications
  * Set a name, Users will see this when they login
  * Set a image, You can use the /assets/authware.png image for the application
  * Set a description, users will see this in there Applications section of there account
    * Example: Sequenzia-compatible Single Sign-on Authentication Interface
    * [[/images/Web_capture_15-7-2021_1394_ptb.discord.jpeg|AuthWare Bot]]
* Go to OAuth2
  * Add Redirect
  * https://<Public Domain Name or Local Server Hostname>/discord/callback
  * If this is a local installation, add the port number (3000 is default)
* Go to Bot
  * Add Bot
  * Copy Token to a notepad
  * Disable Public Bot
  * <b>You must enable both Privileged Gateway Intents</b>
    * You are responsible for getting you instance of the Bot verified if you are installing this on more then 100 servers
* Add the Bot to your Community Servers or your Data Server (for small deployments)
  * Open a new tab and add the bot to your new data storage server: `https://discord.com/oauth2/authorize?client_id=123456789012345678&scope=bot+applications.commands`<br/>
  * Replace `123456789012345678` with your Application ID<br/>
  * [[/images/Web_capture_15-7-2021_151255_discord.jpeg|Autherise Bot]]
Once Added to the Server add the bot to the Framework Role: Server Settings > Roles > Framework > Add Members > Select the Bot<br/>

