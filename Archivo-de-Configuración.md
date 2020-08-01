```yml
config:
##Si es "true" solo la consola podrá ejecutar comandos del plugin, si es "false" los jugadores con permisos específicos podrán usar los comandos.
  onlyconsole: "true"
##Si es "true" podrás usar el historial y almacenar los intentos fallidos de las cuentas protegidas.
  logger: "true" 
##Establece tu propio permiso, los jugadores que lo tengan recibirán una notificación cuando alguien falle al iniciar sesión.
  permission: "ip.alert"
## Establece el numero de intentos fallidos por una ip.
  ban_after: "5
## Ejecuta un comando personalizable cuando la ip alcance el numero máximo de intentos, recuerda que es sin el "/"
  ban_command: "ipauth ban %ip%" 
## Lista de cuentas protegidas
 players:
    - "player"
## Lista de IP's de un jugador.
  accounts-ip:
    player:
        - "1.27.0.01"
## Lista de cuentas baneadas
  banned_ips:
    - "12.12.12.12"
```