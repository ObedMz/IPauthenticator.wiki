# How to use

This is a guide with the steps to follow for the correct use of this plugin.


## Enabling Permissions
IPAuthenticator has a list of commands that is highly recommended to use only from the console.
However, If you think your account is completely safe, you can enable the option to use permissions from the server.
Check out [Commands & Permissions](https://github.com/ObedMz/IPauthenticator/wiki/Commands-&-Permissions) where you could find the list of permissions for each commands.

To enable / disable this option, you need to change the next values in **config.yml**

```yml
config:
  ##If its "true" only the console can execute all commands of the plugin, if its "false" players who has the correct permission can use the commands.
  onlyconsole: "true"
```



## Adding an account

In order to add an account to the list of protected accounts, you can use the following command.
* **/ipauth add (player) (ip)**

You must specify the user you want to add followed by their IP.


You can add an account directly from the **config.yml** of the plugin **(Not recommendable)**


To do this you must go to the file in question and add it to the list **config.players**


```yml
config:
  players:  ##list of players.
    - "notch"
  accounts-ip:
     notch:
       - "127.0.0.1"

```

**Note**:
* In order to use this command, you need to execute the command from the console, or from the server using the permission **ipauth.add**
 and disable the option of **onlyconsole** in **config.yml**

## Adding more IP's

If for any reason you want to add other IP's for an account, you can do it using this command:
* **/ipauth addip (player) (ip)**

**Note**:
* In order to use this command, you need to execute the command from the console or from the server using the permission **ipauth.ipadd**
 and disable the option of **onlyconsole** in **config.yml**


## Deleting an IP

In case you want to delete a certain IP of the IP list from the accounts,
you can do it executing the next command:
* **/ipauth removeip (player) (ip)**

**Nota**:
* Para usar este comando debes hacerlo desde consola, en caso de que quieras hacerlo
desde el servidor, debes tener el permiso **ipauth.ipremove** y la opción **onlyconsole** desactivada.


## Listing IP's

If you want to know what are the IP's 
Si deseas saber que IP's están associated to your account , use this command:
* **/ipauth listip (player)**

**Nota**:
* Para usar este comando debes hacerlo desde consola, en caso de que quieras hacerlo
desde el servidor, debes tener el permiso **ipauth.iplist** y la opción **onlyconsole** desactivada.

## Deleting an account

To remove an account of the list of protected accounts, yo need to use the command below:

* **/ipauth remove (player)**



You can remove an account directly from the **config.yml** of the plugin **(Not recommendable)**


To do this you must go to the file in question and remove it to the list **config.players**


```yml
config:
  players:  ##list of players.
    - "player,192.168.0.1"

```

**Note**:
* In order to use this command, you need to execute the command from the console or from the server using the permission **ipauth.remove**
 and disable the option of **onlyconsole** in **config.yml**


## Listing Accounts

If you want to know which accounts are protected by the plugin, you must use the following command:
* **/ipauth list**

**Note**:
* In order to use this command, you need to execute the command from the console or from the server using the permission **ipauth.list**
 and disable the option of **onlyconsole** in **config.yml**


## Enabling Logger

This plugin have the option to record failed login attempts for accounts that are in the list of protected accounts.
This option is enabled by default, in case you want to disable it you can do it from the **config.yml**.

```yml
config:
  logger: "true"

```

## Reading the Logger



If you want to see the history of one of the protected accounts you can use the command:
* **/ipauth history (player)**


**Note**:
* In order to use this command, you need to execute the command from the console or from the server using the permission **ipauth.history**
 and disable the option of **onlyconsole** in **config.yml**


## Cleaning the record

In case you want to delete a user's record, the plugin gives you the option to do it using the command:

* **/ipauth purge (player)**

**Note**:
* In order to use this command, you need to execute the command from the console or from the server using the permission **ipauth.purge**
 and disable the option of **onlyconsole** in **config.yml**

## Alerts

IPAuthenticator have the option to notify that someone is trying to enter with a protected account,
to receive this alert the players should have the permission **ip.alert** , this permission is configurable
and you can change it from the **config.yml**, in the section:

```yml
config:
  permission: "ip.alert"
```

The message of this alert is also customizable in **message.yml**.
```yml
message:
  alert: "&cThe IP: %ip% , is trying to log in with the account: %account%" 

```

## Actions and Configuration of maximum failed attempts

With IPAuthenticator you can set the maximum failed attempts for an IP who is trying to log in with a protected accounts.

The default value is  **5** you can change it from **config.yml**

```yml
config:
  ban_after: '5'

```
After the ip exceeds the maximum number of failed attempts, the plugin by default have a command to **ban** the incoming ip.

You can change it and put your own ban command,**remember** that it is without the **"/"**

```yml
config:
  ban_command: ipauth ban %ip%

```

## Ban an IP

IPAuthenticator gives you the option to ban IP's, for this you can use the command:

* **/ipauth ban (ip)** 

The Banned IP would be save in the **config.yml**.

**Note**:
* In order to use this command, you need to execute the command from the console or from the server using the permission **ipauth.ban**
 and disable the option of **onlyconsole** in **config.yml**



## Unban an IP
In case you want to unban an IP you can do it using this command:

* **/ipauth unban (ip)** 

The IP would be removed automatically from the list of banned IP's.

**Note**:
* In order to use this command, you need to execute the command from the console or from the server using the permission **ipauth.unban**
 and disable the option of **onlyconsole** in **config.yml**



## Ban list

Tho show all the list of banned IP's you can use the next command:

* **/ipauth banlist** 

**Note**:
* In order to use this command, you need to execute the command from the console or from the server using the permission **ipauth.banlist**
 and disable the option of **onlyconsole** in **config.yml**



## Available Commands 

To show the list of available commands, you have to use the next command:

* **/ipauth help** 

**Note**:
* In order to use this command, you need to execute the command from the console or from the server using the permission **ipauth.help**
 and disable the option of **onlyconsole** in **config.yml**



## Reloading Config

In order to reload the config.yml and the message.yml, use this command:

* **/ipauth reload** 

**Note**:
* In order to use this command, you need to execute the command from the console or from the server using the permission **ipauth.reload**
 and disable the option of **onlyconsole** in **config.yml**


















