# FTP en XAMPP con Linux

**Autor:** Paco Aldarias  
**Módulo:** SRI  
**Curso:** 2025-26  
**Fecha:** 9/12/2026

Esta guía explica cómo iniciar el servidor FTP (**ProFTPD**) integrado en XAMPP sobre Ubuntu, cómo automatizar el arranque de todo el entorno mediante un servicio de `systemd` y cómo conectarse tanto desde la terminal como mediante un cliente gráfico.

## 1. Cómo activar el servicio ProFTPD en XAMPP (Ubuntu)

En Ubuntu, XAMPP no se gestiona de forma nativa con `systemd` por defecto, sino a través de su propio script de administración ubicado en `/opt/lampp/lampp`.

### Pasos para iniciar ProFTPD

1. **Iniciar únicamente el servicio ProFTPD:**
   Abre una terminal y ejecuta:

   ```bash
   sudo /opt/lampp/lampp startftp
   ```

   *Verificación:* La consola devolverá `XAMPP: Starting ProFTPD...ok.`.

2. **Iniciar todos los servicios de XAMPP (Apache, MySQL y ProFTPD):**
   Si deseas levantar todo el entorno completo a la vez:

   ```bash
   sudo /opt/lampp/lampp start
   ```

   *Verificación:* Verás en pantalla `XAMPP: Starting ProFTPD...ok.` junto con el arranque de Apache y MySQL.

3. **Comprobar el estado del servicio:**
   Para asegurarte de que ProFTPD está activo y escuchando en el puerto 21:

   ```bash
   sudo /opt/lampp/lampp status
   ```

   *Verificación:* Debe aparecer `ProFTPD is running.` en la lista.

### Datos por defecto y consideraciones

* **Credenciales iniciales:** Por defecto, XAMPP utiliza el usuario `daemon` y la contraseña `xampp`, con acceso directo al directorio `/opt/lampp/htdocs`.
* **Conflictos con el puerto 21:** Si tienes instalado otro servidor FTP nativo en Ubuntu (como `vsftpd` o `proftpd-basic`), bloqueará el puerto 21. Detén el servicio del sistema antes de iniciar el de XAMPP:

  ```bash
  sudo systemctl stop vsftpd
  ```

## 2. Cómo crear un servicio `systemd` para el arranque automático

Para que XAMPP y ProFTPD se inicien automáticamente cada vez que enciendas o reinicies Ubuntu, puedes registrar una unidad personalizada en `systemd`.

### Pasos para configurar `xampp.service`

1. **Crear el archivo de unidad:**
   Crea y abre el archivo `/etc/systemd/system/xampp.service` con permisos de administrador:

   ```bash
   sudo nano /etc/systemd/system/xampp.service
   ```

2. **Añadir la configuración del servicio:**
   Copia y pega el siguiente contenido dentro del archivo, guarda los cambios (`Ctrl + O`, `Enter`) y cierra el editor (`Ctrl + X`):

   ```ini
   [Unit]
   Description=XAMPP (Apache, MySQL y ProFTPD)
   After=network.target

   [Service]
   Type=forking
   ExecStart=/opt/lampp/lampp start
   ExecStartPost=/opt/lampp/lampp startftp
   ExecStop=/opt/lampp/lampp stop
   RemainAfterExit=yes

   [Install]
   WantedBy=multi-user.target
   ```

3. **Recargar `systemd` y habilitar el servicio:**
   Notifica a `systemd` sobre el nuevo archivo y actívalo para el inicio del sistema:

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable xampp.service
   ```

   *Verificación:* El comando `enable` creará el enlace simbólico en `/etc/systemd/system/multi-user.target.wants/xampp.service`.

4. **Probar el servicio y verificar su funcionamiento:**
   Arranca el servicio manualmente para confirmar que no hay errores de sintaxis ni conflictos de puertos:

   ```bash
   sudo systemctl start xampp.service
   sudo systemctl status xampp.service
   sudo /opt/lampp/lampp status
   ```

   *Verificación:* `systemctl status xampp.service` debe mostrarse como `active (exited)` o `active (running)` y `lampp status` confirmará que `ProFTPD is running.`.

### Solución de problemas habituales

* **Aviso de que ProFTPD ya está en ejecución:** Como `/opt/lampp/lampp start` suele arrancar ProFTPD automáticamente, si `ExecStartPost` muestra un aviso indicando que ya está corriendo, puedes eliminar la línea `ExecStartPost=/opt/lampp/lampp startftp` y ejecutar `sudo systemctl daemon-reload`.
* **Diagnóstico de fallos:** Si el servicio marca `failed`, consulta los últimos registros con:

  ```bash
  sudo journalctl -u xampp.service -n 30 --no-pager
  ```

## 3. Comandos del cliente `ftp` en terminal

Para conectarte y transferir archivos al servidor desde la consola, puedes utilizar el cliente clásico `ftp`.

### Conexión e inicio de sesión

1. **Conectar al servidor (puerto 21 por defecto):**

   ```bash
   ftp localhost
   ```

   *(Sustituye `localhost` por la dirección IP del servidor o añade `-p` si necesitas forzar el modo pasivo: `ftp -p 192.168.1.50`).*
   *Verificación:* El servidor responderá con `220 ProFTPD ...` y solicitará usuario (`daemon`) y contraseña (`xampp`).

2. **Instalar el cliente si no está disponible:**
   Si la terminal indica `ftp: command not found`, instálalo con:

   ```bash
   sudo apt update && sudo apt install ftp
   ```

### Comandos principales dentro de la sesión `ftp>`

Una vez iniciada la sesión, dispones de los siguientes comandos interactivos:

* **Navegación remota y local:**
  * `ls` o `dir`: Lista los archivos y carpetas en el servidor remoto.
  * `cd ruta`: Cambia de directorio en el servidor remoto (por ejemplo, `cd htdocs`).
  * `pwd`: Muestra la ruta actual en el servidor remoto.
  * `lcd ruta`: Cambia el directorio local en tu equipo (donde se guardarán o desde donde se subirán los archivos).

* **Transferencia de archivos:**
  * `binary` (o `bin`): Activa el modo binario (recomendado antes de transferir imágenes, archivos `.zip` o ejecutables para evitar que se corrompan).
  * `ascii`: Activa el modo texto plano.
  * `get archivo_remoto`: Descarga un archivo del servidor a tu directorio local.
  * `mget *.php`: Descarga múltiples archivos que coincidan con el patrón.
  * `put archivo_local`: Sube un archivo de tu equipo al directorio remoto actual.
  * `mput *.html`: Sube múltiples archivos a la vez.

* **Gestión de archivos y cierre:**
  * `mkdir carpeta`: Crea un nuevo directorio en el servidor remoto.
  * `delete archivo`: Elimina un archivo en el servidor remoto.
  * `rmdir carpeta`: Elimina un directorio vacío en el servidor remoto.
  * `bye` o `quit`: Cierra la conexión FTP y sale del cliente.

### Alternativas recomendadas en consola

* **`lftp`:** Cliente FTP avanzado en consola que permite transferir carpetas completas de forma recursiva (`mirror` y `mirror -R`).
* **`sftp`:** Protocolo seguro sobre SSH (`sftp usuario@host`) que cifra tanto las credenciales como los datos transferidos, a diferencia del FTP tradicional que viaja en texto plano.

## 4. Cliente gráfico: sFTP Client (Broadbent) en Ubuntu

Si prefieres gestionar tus transferencias mediante una interfaz visual moderna en Ubuntu, **sFTP Client** (desarrollado por *Broadbent Group Ltd*) es una aplicación de escritorio compatible con FTP estándar, FTPS y SFTP (el plan gratuito permite conexiones FTP sin coste).

### Instalación en Ubuntu

1. **Mediante Snap Store (método recomendado):**
   Ejecuta el siguiente comando en la terminal:

   ```bash
   sudo snap install sftpclient
   ```

   *Verificación:* Una vez finalizada la instalación, puedes abrir la aplicación desde el menú de aplicaciones de Ubuntu o ejecutando `sftpclient` en la terminal.

2. **Mediante paquete `.deb` oficial:**
   Si prefieres evitar Snap (por ejemplo, para evitar restricciones de permisos de acceso a carpetas fuera de `/home`), descarga el instalador `.deb` de 64 bits desde la web oficial (`sftpapp.com/client/download/linux`) e instálalo con:

   ```bash
   sudo apt install ./sftpclient_*.deb
   ```

### Configuración de la conexión con XAMPP (ProFTPD)

1. Abre **sFTP Client** y haz clic en **New Connection** (Nueva conexión) o utiliza **Quick Connect** (Conexión rápida).
2. Selecciona como protocolo **FTP** (Standard File Transfer).
3. Rellena los parámetros del servidor de XAMPP:
   * **Host / IP:** `localhost` (si estás en el mismo equipo) o la IP del servidor Ubuntu.
   * **Port (Puerto):** `21`
   * **Username (Usuario):** `daemon`
   * **Password (Contraseña):** `xampp`
   * **Passive Mode (Modo pasivo):** Activado (recomendado si te conectas desde otro equipo en la red o detrás de un firewall).
4. Guarda y pulsa **Connect**. Verás el panel dividido con tus archivos locales a la izquierda y el directorio `/opt/lampp/htdocs` a la derecha, permitiendo arrastrar y soltar archivos (*Drag & Drop*), editar código directamente y gestionar permisos.