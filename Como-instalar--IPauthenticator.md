Esta es una guía sobre como instalar el plugin IPauthenticator con o sin el código fuente.

# Source Code
Para poder compilar el plugin debes cumplir con los siguientes requerimientos:
 * **Tener instalado Maven**
 * **Java 8**
 ### Pasos a seguir: 
```bash 
git clone https://github.com/ObedMz/IPauthenticator.git
cd IPauthenticator
mvn clean install
```


Una vez ejecutado el comando, encontrarás el **.jar** en el directorio **/target** de la misma carpeta.

# Instalación rápida
Si lo que buscas es ir directo al grano, puedes descargar la ultima versión del plugin en el apartado de [Releases](https://github.com/ObedMz/IPauthenticator/releases)

# Integrando al servidor

Una vez obtenido el .jar del plugin, debes agregarlo a la carpeta **/plugins** del servidor **BungeeCord**.

A continuación procede a iniciar el servidor.
