```yml
message:
  prefix: "&6[IPAuth] "
  nopermission: "&cNo tienes permisos para usar este comando."
  noconsole: "&cNo puedes ejecutar este comando."
  alert: "&cLa ip: %ip% , esta intentando entrar con la cuenta: %account%"
  kick: "&cNo puedes entrar al servidor"
  reload: "&aPlugin recargado correctamente"
  ips: "&a%ip_int% IP's agregadas a la lista."
  default_banned_message: "&cTu ip no está permitida en el servidor"
  added:
    arguments: "&cArgumentos insuficientes usa: /ipauth add <ip>"
    success: "&aJugador: %player% agregado a la lista con la ip: %ip%"
  remove:
    arguments: "&cArgumentos insuficientes usa: /ipauth remove <ip>"
    success: "&cJugador %player% ha sido removido de la lista."
    error: "&cEste jugador no se encuentra en la lista."
  ban:
    arguments: "&cArgumentos insuficientes usa: /ipauth ban <ip>"
    success:  "&aHas baneado la ip: %ip%"
    already: "&aEsta ip ya se encuentra baneada"
  unban:
    arguments: "&cArgumentos insuficientes usa: /ipauth unban <ip>"
    success:  "&aHas unbaneado la ip: %ip%"
    error: "&aEsta ip no se encuentra baneada."
  addip:
    arguments: "&cArgumentos insuficientes usa: /ipauth addip <player> <ip>"
    success: "&aHas agregado la IP: %ip% a la cuenta de %player%"
    already: "&cEsta IP ya se encuentra en la lista."
    error: "&cEste usuario no es encuentra en la lista de cuentas protegidas."
  removeip:
    arguments: "&cArgumentos insuficientes usa: /ipauth removeip <player> <ip>"
    success:  "&aLa IP: %ip% fue removida de la cuenta de %player%"
    error: "&aEsta IP no esta en la lista, usa: /ipauth listip %player%"
    errorv2: "&aEste usuario no es encuentra en la lista de cuentas protegidas.."
  listip:
    arguments: "&cnot enough arguments, use: /ipauth listip <player>"
    header: "&a================="
    rows: "&a%ip%"
    footer: "&a================="
    error: "&cThis user is not in the list of protected accounts."
  purge:
    arguments: "&cArgumentos insuficientes usa: /ipauth purge <player>"
    success: "&aHas limpiado el historial de %player%"
    error: "&cEste jugador no esta en la lista de usuarios protegidos."
  history:
    notenable: "&cHabilita el logger en la configuración."
    arguments: "&cArgumentos insuficientes usa: /ipauth history <player>"
    error: "&cEste usuario no esta en la lista de cuentas protegidas."
    nohistory: "&cAun no hay historial de este jugador."
    header: "&a=================="
    footer: "&a=================="
  list:
    header: "&a================="
    rows: "%player% , %ip%"
    footer: "&a================="



```