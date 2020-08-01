# Cómo usar el plugin

A continuación te presento una guía detallada con los pasos a seguir para el correcto uso de este plugin.

## Habilitando Permisos

IPAuthenticator cuenta con una lista de comandos los cuales por su función se recomienda ejecutarlos únicamente desde consola.
Sin embargo, si crees que tu cuenta es del todo segura, puedes habilitar la opción de usar permisos desde el servidor.
Revisa [Permisos del plugin](https://github.com/ObedMz/IPauthenticator/wiki/Comandos-&-Permisos) donde encontrarás la lista de permisos para cada comando.

Para habilitar / deshabilitar esta opción debes hacerlo desde la config.yml del plugin.
```yml
config:
  #Si es "true" solo la consola podrá ejecutar los comandos del plugin.
  #Si es "false" los jugadores con los permisos correctos podrán usar los comandos del plugin. 
  onlyconsole: "true"
```


## Agregando una cuenta

Para poder agregar una cuenta a la lista de cuentas protegidas, puedes usar el siguiente comando.
* **/ipauth add (player) (ip)**

Deberás de especificar el usuario al que deseas agregar seguido de su IP.


```yml
config:
  players:  ##list of players.
    - "notch"
  accounts-ip:
    notch:
      - "1.27.0.01"

```

**Nota**:
* Para usar este comando debes hacerlo desde consola, en caso de que quieras hacerlo
desde el servidor, debes tener el permiso **ipauth.add** y la opción **onlyconsole** desactivada.


## Agregando más IP's

Si por alguna razón deseas agregar más IP's con las que tu cuenta pueda ingresar,
IPAuthenticator te da la opción de hacerlo mediante el siguiente comando:
* **/ipauth addip (player) (ip)**

**Nota**:
* Para usar este comando debes hacerlo desde consola, en caso de que quieras hacerlo
desde el servidor, debes tener el permiso **ipauth.addip** y la opción **onlyconsole** desactivada.


## Eliminando una IP

En el caso de que te hayas equivocado o que ya no necesites tener cierta IP asociada a tu cuenta,
puedes fácilmente eliminarla ejecutando el siguiente comando:
* **/ipauth removeip (player) (ip)**

**Nota**:
* Para usar este comando debes hacerlo desde consola, en caso de que quieras hacerlo
desde el servidor, debes tener el permiso **ipauth.removeip** y la opción **onlyconsole** desactivada.


## Listando IP's

Si deseas saber que IP's están asociadas a tu cuenta, usa el comando:
* **/ipauth listip (player) (ip)**

**Nota**:
* Para usar este comando debes hacerlo desde consola, en caso de que quieras hacerlo
desde el servidor, debes tener el permiso **ipauth.listip** y la opción **onlyconsole** desactivada.


## Eliminando una cuenta

Para poder eliminar una cuenta a la lista de cuentas protegidas, puedes usar el siguiente comando.
* **/ipauth remove (player)**

Deberás de especificar el usuario al que deseas eliminar.

Puedes eliminar un jugador directamente desde la **config.yml** del plugin **(No recomendable)**

para hacerlo debes ir al archivo en cuestión y removerlo de la lista **config.players**


```yml
config:
  players:  ##list of players.
    - "player"

```

**Nota**:
* Para usar este comando debes hacerlo desde consola, en caso de que quieras hacerlo
desde el servidor, debes tener el permiso **ipauth.remove** y la opción **onlyconsole** desactivada.


## Listando Cuentas

Si deseas saber cuales son las cuentas protegidas por el plugin, deberás usar el siguiente comando:
* **/ipauth list**

**Nota**:
* Para usar este comando debes hacerlo desde consola, en caso de que quieras hacerlo
desde el servidor, debes tener el permiso **ipauth.list** y la opción **onlyconsole** desactivada.


## Activación del Historial

Este plugin trae la opción de registrar los intentos de inicio de sesión para las cuentas que se encuentren en la lista de cuentas protegidas.
Esta opción viene por defecto habilitada, en caso de que quieras deshabilitarla puedes hacerlo desde la **config.yml** del plugin.

```yml
config:
  logger: "true"

```

## Viendo el Historial

Si deseas ver el historial de una de las cuentas protegidas puedes usar el comando:
* **/ipauth history (player)**

**Nota**:
* Para usar este comando debes hacerlo desde consola, en caso de que quieras hacerlo
desde el servidor, debes tener el permiso **ipauth.history** y la opción **onlyconsole** desactivada.


## Limpiando el historial

En el caso de que desees eliminar el historial de un usuario, el plugin te brinda la opción de hacerlo mediante el comando:
* **/ipauth purge (player)**

**Nota**:
* Para usar este comando debes hacerlo desde consola, en caso de que quieras hacerlo
desde el servidor, debes tener el permiso **ipauth.purge** y la opción **onlyconsole** desactivada.

## Alertas

IPAuthenticator trae la opción de comunicarte que alguien está intentando ingresar con una cuenta protegida,
si deseas que los owners/admins del servidor revisan este mensaje deben tener el permiso **ip.alert** , este permiso es configurable 
y puedes cambiarlo desde la **config.yml** del plugin, en la sección:

```yml
config:
  permission: "ip.alert"
```

El mensaje que se muestre puede ser editado desde el archivo **message.yml** del plugin.
```yml
message:
  alert: "&cLa IP: %ip% , esta intentando ingresar con la cuenta: %account%" 

```

## Acciones y Configuración de máximos intentos fallidos

Con IPAuthenticator puedes establecer la cantidad máxima de intentos en la que una ip pueda fallar al ingresar erroneamente a una cuenta protegida.


el valor por defecto es **5** puedes cambiarlo en el **config.yml** del plugin.

```yml
config:
  ban_after: '5'

```

Después de que el usuario sobrepase la cantidad máxima de intentos fallidos, este plugin por defecto trae un comando para **banear** la ip entrante.


puedes cambiar esto y poner tu propio comando para banear la ip, **recuerda** que es sin el "/"

```yml
config:
  ban_command: ipauth ban %ip%

```

## Baneando una IP

IPAuthenticator te da la opción de banear IP's para que ya no vuelvan a ingresar al servidor, para ello puedes usar el comando:
* **/ipauth ban (ip)** 

La IP baneada se almacenará en una lista en la **config.yml** del plugin.

**Nota**:
* Para usar este comando debes hacerlo desde consola, en caso de que quieras hacerlo
desde el servidor, debes tener el permiso **ipauth.ban** y la opción **onlyconsole** desactivada.


## Unbaneando una IP

En el caso de que desees eliminar una IP de la lista de baneos, puedes ejecutar el siguiente comando:

* **/ipauth unban (ip)** 

La IP baneada será eliminada automáticamente de la lista.

**Nota**:
* Para usar este comando debes hacerlo desde consola, en caso de que quieras hacerlo
desde el servidor, debes tener el permiso **ipauth.unban** y la opción **onlyconsole** desactivada.


## Lista de Baneos

Para mostrar la lista de IP's baneadas por el plugin, puedes usar el comando:

* **/ipauth banlist** 

**Nota**:
* Para usar este comando debes hacerlo desde consola, en caso de que quieras hacerlo
desde el servidor, debes tener el permiso **ipauth.banlist** y la opción **onlyconsole** desactivada.


## Comandos disponibles

Para mostrar la lista de comandos disponibles y su uso correspondiente, usa el siguiente comando:

* **/ipauth help** 

**Nota**:
* Para usar este comando debes hacerlo desde consola, en caso de que quieras hacerlo
desde el servidor, debes tener el permiso **ipauth.help** y la opción **onlyconsole** desactivada.


## Recargando Configuración

Para recargar los archivos de configuración y de mensajes usa el siguiente comando:

* **/ipauth reload** 

**Nota**:
* Para usar este comando debes hacerlo desde consola, en caso de que quieras hacerlo
desde el servidor, debes tener el permiso **ipauth.reload** y la opción **onlyconsole** desactivada.





















