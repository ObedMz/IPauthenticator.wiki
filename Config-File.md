```yml
config:
##If its "true" only the console can execute all commands of the plugin, if its "false" players who has the correct permission can use the commands.
  onlyconsole: "true"
##If its "true" you can use the history command and store failed attempts from protected accounts.
  logger: "true" 
##Set your own permission, players who have it will be notified when someone fails to log in.
  permission: "ip.alert"
##Set the number of failed attempts per IP.
  ban_after: "5
## Execute a customizable command when the ip reaches the maximum number of attempts, remember that its without the "/"
  ban_command: "ipauth ban %ip%" 
## List of protected accounts
  players:
    - "player,192.168.0.1"
## List of banned accounts
  banned_ips:
    - "12.12.12.12"


```