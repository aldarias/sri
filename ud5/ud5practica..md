---
author: Paco Aldarias
title: "Guía Práctica - Configuración del Servicio de Correo Electrónico en Ubuntu"
module: SRI
date: "11/12/2026"
unidad: 5
tema: Correo Electrónico
---

# Guía Práctica de Configuración del Servicio de Correo Electrónico en Ubuntu (Postfix, Dovecot, DNS y Roundcube)

Esta guía práctica detalla el procedimiento paso a paso para desplegar y configurar un entorno completo de correo electrónico en un sistema operativo Ubuntu Linux, basándose en la documentación de instrucciones del laboratorio. Se abordan desde la preparación del nombre de host hasta la integración de un servidor webmail accesible mediante interfaz gráfica.

---

## 1. Introducción y Arquitectura del Servicio

El objetivo de esta práctica es implementar una infraestructura completa de correo electrónico local que incluya:
* **MTA (Mail Transfer Agent)**: **Postfix**, encargado del transporte y envío de correo mediante el protocolo SMTP.
* **MDA / Servidor POP3/IMAP**: **Dovecot**, responsable del almacenamiento de mensajes y del acceso remoto a los buzones.
* **Servicio de Nombres (DNS)**: **Bind9**, para la resolución de nombres FQDN y la definición de registros de intercambio de correo (`MX`) y alias (`CNAME`).
* **Webmail**: **Roundcube** sobre un servidor web **Apache2** y base de datos **MySQL**, permitiendo la gestión de correo desde el navegador web.

---

## 2. Fase 1: Configuración Previa del Nombre de Host (Hostname)

Para evitar problemas en la entrega de correo y en la identificación del servidor SMTP frente a otros agentes de transferencia, es indispensable fijar un FQDN (*Fully Qualified Domain Name*) adecuado.

### Pasos de ejecución:
1. Comprobar el nombre actual del sistema:
   ```bash
   hostname
   ```
2. Modificar el nombre de host de forma temporal/inmediata a `sri.local`:
   ```bash
   sudo hostname -b sri.local
   ```
3. Editar el fichero `/etc/hostname` para establecer el nombre permanente:
   ```bash
   sudo nano /etc/hostname
   ```
   *Contenido:* Reemplazar la línea existente por `sri.local`.

4. Configurar la resolución de bucle local en `/etc/hosts`:
   ```bash
   sudo nano /etc/hosts
   ```
   *Configuración:* Asegurarse de que la IP local (`127.0.0.1` o la IP de interfaz) apunte al nombre FQDN `sri.local`.

---

## 3. Fase 2: Instalación del MTA (Postfix) y Pruebas en CLI

### Pasos de ejecución:
1. Actualizar los repositorios del sistema e instalar Postfix:
   ```bash
   sudo apt update
   sudo apt install postfix
   ```
   *(Durante la instalación, seleccionar "Sitio Internet" como tipo de configuración e indicar `sri.local` como nombre del sistema de correo).*

2. Crear usuarios locales del sistema para las pruebas de envío:
   ```bash
   sudo adduser user1
   sudo adduser user2
   ```

3. Realizar prueba inicial de envío en línea de comandos:
   ```bash
   su user1
   mail user2
   ```
   *Escribir el asunto, cuerpo del mensaje y finalizar con `Ctrl+D` o punto (`.`).*

4. Comprobar la recepción del mensaje con el usuario destinatario:
   ```bash
   su user2
   mail
   ```
   *Verificar que el mensaje enviado por `user1` se encuentra en la bandeja de entrada local.*

---

## 4. Fase 3: Instalación de Dovecot y Configuración de Buzones Maildir

Por defecto, los entornos Linux tradicionales almacenan los mensajes en un único archivo por usuario (`mbox`). Para mejorar el rendimiento y la compatibilidad con servidores IMAP/POP3 modernos, se configura el formato **Maildir** (un archivo por mensaje dentro del directorio del usuario).

### Pasos de ejecución:
1. Volver al usuario administrador (por ejemplo, `ceedcv`) e instalar los agentes de entrega Dovecot para POP3 e IMAP:
   ```bash
   su ceedcv
   sudo apt install dovecot-pop3d dovecot-imap3d
   ```

2. Configurar Postfix para utilizar el formato de almacenamiento `Maildir/`:
   ```bash
   sudo nano /etc/postfix/main.cf
   ```
   Añadir o modificar las siguientes líneas al final del fichero:
   ```ini
   home_mailbox = Maildir/
   mailbox_command =
   ```

3. Permitir la autenticación en texto plano dentro de la red local en Dovecot:
   ```bash
   sudo nano /etc/dovecot/conf.d/10-auth.conf
   ```
   Modificar el parámetro:
   ```ini
   disable_plaintext_auth = no
   ```

4. Definir la ruta de los buzones `Maildir` en Dovecot:
   ```bash
   sudo nano /etc/dovecot/conf.d/10-mail.conf
   ```
   * Modificar la línea `mail_location` activa o comentar la ruta antigua `mbox` y descomentar/activar:
   ```ini
   mail_location = maildir:~/Maildir
   ```

5. Reiniciar los servicios para aplicar los cambios:
   ```bash
   sudo systemctl restart postfix dovecot
   ```

---

## 5. Fase 4: Integración del Servicio DNS (Bind9)

Para que los clientes y servidores de correo localicen la infraestructura de `sri.local`, se deben añadir los registros de recursos (`RR`) correspondientes en la zona DNS.

### Pasos de ejecución:
1. Editar el archivo de zona del dominio `sri.local`:
   ```bash
   sudo nano /etc/bind/zonas/db.sri.local
   ```

2. Añadir los registros MX, CNAME y A en el archivo de zona:
   ```zone
   @       IN  MX  10  correo.sri.local.
   pop3    IN  CNAME   correo
   smtp    IN  CNAME   correo
   correo  IN  A       29.168.0.1
   ```
   * **Registro MX (`MX 10`)**: Indica que el servidor principal de correo es `correo.sri.local`.
   * **Registros CNAME**: Crean los alias `pop3.sri.local` y `smtp.sri.local` apuntando al host `correo`.
   * **Registro A**: Asocia el nombre `correo.sri.local` con la dirección IP del servidor (e.g. `29.168.0.1`).

3. Verificar el estado y recargar el servicio Bind9:
   ```bash
   sudo service bind9 status
   sudo systemctl reload bind9
   ```

---

## 6. Fase 5: Despliegue de la Interfaz Webmail (Roundcube, MySQL y Apache)

Roundcube ofrece una interfaz web cómoda e intuitiva para que los usuarios gestionen sus mensajes mediante un navegador.

### Pasos de ejecución:
1. Instalar el gestor de base de datos y la aplicación Roundcube:
   ```bash
   sudo apt install mysql-server
   sudo apt install roundcube
   ```
   *(Completar el asistente dbconfig-common para crear la base de datos de Roundcube).*

2. Crear y configurar el Host Virtual en Apache2:
   ```bash
   sudo nano /etc/apache2/sites-available/round.conf
   ```
   Añadir la siguiente estructura de VirtualHost:
   ```apache
   <VirtualHost *:80>
       ServerName correo.sri.local
       ServerAlias www.correo.sri.local
       ServerAdmin soporte@sri.local
       DocumentRoot /var/lib/roundcube

       ErrorLog ${APACHE_LOG_DIR}/roundcube.error.log
       CustomLog ${APACHE_LOG_DIR}/roundcube.access.log combined
   </VirtualHost>

   <Directory /var/lib/roundcube>
       Require all granted
   </Directory>
   ```

3. Verificar la sintaxis de Apache y activar el nuevo sitio web:
   ```bash
   sudo apache2ctl configtest
   sudo a2ensite round.conf
   sudo service apache2 status
   sudo systemctl reload apache2
   ```

4. Configurar los parámetros de conexión de Roundcube con los servidores locales:
   ```bash
   sudo nano /etc/roundcube/config.inc.php
   ```
   Establecer las directivas de servidor de correo:
   ```php
   $config['default_host'] = 'sri.local';
   $config['smtp_host'] = 'sri.local:25';
   $config['imap_host'] = ["sri.local:143"];
   $config['smtp_user'] = '';
   ```

---

## 7. Fase 6: Verificación Global del Entorno

1. **Prueba DNS**: Verificar la resolución del registro MX desde una terminal cliente:
   ```bash
   dig sri.local MX
   ```
2. **Acceso Webmail**: Abrir un navegador e ingresar a `http://correo.sri.local`.
3. **Inicio de sesión y envío**: Iniciar sesión como `user1` (con la contraseña del sistema) y enviar un mensaje a `user2@sri.local`.
4. **Comprobación**: Cerrar sesión, ingresar como `user2` y verificar que el mensaje recibido aparece correctamente organizado dentro de la interfaz webmail de Roundcube.
