# Práctica (No evaluable): Servicios de Mensajería Instantánea (XMPP / Jabber)

* **Ciclo Formativo:** Administración de Sistemas Informáticos en Red (ASIR)
* **Módulo:** Servicios de Red e Internet (SRI)
* **Unidad Didáctica:** Unidad 6 - Servicios de Mensajería Instantánea
* **Profesor:** Paco Aldarias
* **Fecha:** 13 de diciembre de 2026
* **Carácter:** Práctica no evaluable (guiada de laboratorio)

---

## 1. Objetivos de la práctica

1. Conocer el funcionamiento básico de la arquitectura cliente-servidor en servicios de mensajería instantánea basados en estándares abiertos (**XMPP**).
2. Desplegar y configurar un servidor de mensajería instantánea en entorno Linux (**Ubuntu 26.04 LTS / 26.10**).
3. Instalar y configurar un cliente multiprotocolo (**Pidgin**) para conectar usuarios locales y comprobar la comunicación en tiempo real.

---

## 2. Introducción a Pidgin

**Pidgin** (anteriormente conocido como *Gaim*) es un cliente de mensajería instantánea **libre, gratuito y multiprotocolo** licenciado bajo GPLv2. Su principal característica es que permite conectarse de forma simultánea a múltiples redes y protocolos de chat desde una única interfaz gráfica unificada, sin necesidad de tener abiertas varias aplicaciones distintas.

Entre los protocolos que soporta de forma nativa o mediante complementos (*plugins*) destacan:
* **XMPP / Jabber** (estándar abierto utilizado en entornos corporativos y educativos).
* **IRC** (*Internet Relay Chat*).
* **Bonjour** (mensajería en red local sin servidor mediante mDNS).
* **Telegram, Matrix, Discord o Slack** (a través de *plugins* desarrollados por la comunidad).

### Sistemas operativos soportados

Al estar desarrollado sobre la biblioteca gráfica multiplataforma GTK y la librería `libpurple`, Pidgin puede instalarse en una amplia variedad de sistemas operativos:

* **GNU/Linux:** Disponible en los repositorios oficiales de prácticamente todas las distribuciones (Ubuntu, Debian, Fedora, Arch Linux, openSUSE, Linux Mint, etc.).
* **Microsoft Windows:** Cuenta con instalador oficial ejecutable (`.exe`) compatible con Windows 10 y Windows 11.
* **Sistemas tipo Unix / BSD:** FreeBSD, OpenBSD, NetBSD y Solaris.
* **macOS:** Aunque no dispone de paquete binario oficial mantenido directamente para versiones modernas de Apple Silicon, es posible instalarlo compilando desde fuentes o mediante gestores de paquetes como **MacPorts** o **Homebrew** (utilizando XQuartz), aunque en macOS suele recomendarse su alternativa basada en `libpurple` llamada *Adium*.

---

## 3. Escenario de la práctica

Para realizar esta práctica utilizaremos dos máquinas virtuales (o una máquina con entorno gráfico actuando como cliente y servidor a la vez, aunque se recomienda separar roles) sobre la última versión de Ubuntu (**Ubuntu 26.04 LTS *Resolute Raccoon*** / **Ubuntu 26.10 *Stonking Stingray***):

* **Servidor XMPP:** `servidor.asir.local` (IP estática recomendada, por ejemplo: `192.168.1.10`).
* **Cliente XMPP:** `cliente.asir.local` (IP en la misma subred, por ejemplo: `192.168.1.20`).

> **Nota de red:** Asegúrese de que ambas máquinas tienen conectividad (`ping`) y que el nombre de dominio se resuelve correctamente, ya sea mediante un servidor DNS local o añadiendo la entrada correspondiente en el archivo `/etc/hosts` de ambas máquinas:
> ```text
> 192.168.1.10    servidor.asir.local
> ```

---

## 4. Instalación y configuración del Servidor (Prosody en Ubuntu)

En sistemas Linux basados en Debian/Ubuntu, existen dos grandes servidores XMPP libres en los repositorios oficiales: **ejabberd** (muy potente para grandes despliegues) y **Prosody** (ligero, rápido, escrito en Lua y muy sencillo de configurar). Utilizaremos **Prosody**.

### Paso 4.1. Actualización e instalación del paquete

Abre una terminal en el equipo que actuará como servidor y ejecuta:

```bash
sudo apt update
sudo apt install prosody -y
```

Comprueba que el servicio se ha iniciado correctamente:

```bash
sudo systemctl status prosody
```

### Paso 4.2. Configuración del dominio virtual

El archivo principal de configuración de Prosody se encuentra en `/etc/prosody/prosody.cfg.lua`. Realiza una copia de seguridad antes de editarlo:

```bash
sudo cp /etc/prosody/prosody.cfg.lua /etc/prosody/prosody.cfg.lua.bak
sudo nano /etc/prosody/prosody.cfg.lua
```

Busca las siguientes directivas y ajústalas según nuestro escenario:

1. **Permitir conexiones desde cualquier interfaz de red** (por defecto suele escuchar en todas, verifica que no esté restringido solo a `127.0.0.1`):
   ```lua
   interfaces = { "*" }
   ```
2. **Desactivar temporalmente el cifrado obligatorio si no disponemos de certificados válidos** (útil en entornos de laboratorio local sin CA propia, o bien generar certificados autofirmados como veremos en el siguiente paso):
   ```lua
   c2s_require_encryption = false
   s2s_require_encryption = false
   ```
   *(Nota: En entornos de producción reales esto debe estar siempre en `true`).*

3. **Definir nuestro VirtualHost:** Al final del archivo, sustituye `VirtualHost "localhost"` (o añade debajo) nuestro dominio local:
   ```lua
   VirtualHost "servidor.asir.local"
   ```

Guarda los cambios (`Ctrl + O`, `Enter`) y sal del editor (`Ctrl + X`).

### Paso 4.3. Generación de certificado autofirmado y reinicio

Para que el servidor pueda negociar conexiones TLS seguras si el cliente lo solicita, generamos un certificado autofirmado para el dominio:

```bash
sudo prosodyctl cert generate servidor.asir.local
```
*(Pulsa `Enter` en todas las preguntas para aceptar los valores por defecto).*

A continuación, reinicia el demonio de Prosody para aplicar la nueva configuración:

```bash
sudo systemctl restart prosody
```

### Paso 4.4. Creación de usuarios XMPP

Crearemos dos cuentas de usuario en el servidor (`alumno1` y `alumno2`) para poder probar la comunicación entre ellos:

```bash
sudo prosodyctl adduser alumno1@servidor.asir.local
sudo prosodyctl adduser alumno2@servidor.asir.local
```
*(El sistema solicitará introducir y confirmar una contraseña para cada usuario).*

### Paso 4.5. Apertura de puertos en el cortafuegos (UFW)

Si tienes activo el cortafuegos `ufw` en Ubuntu, permite el tráfico XMPP cliente-servidor (puerto **5222/TCP**):

```bash
sudo ufw allow 5222/tcp
```

---

## 5. Instalación y configuración del Cliente (Pidgin en Ubuntu)

En la máquina cliente (con entorno de escritorio GNOME/Wayland o X11 en Ubuntu 26.04/26.10), procederemos a instalar **Pidgin**.

### Paso 5.1. Instalación desde los repositorios oficiales

Abre una terminal en el equipo cliente y ejecuta:

```bash
sudo apt update
sudo apt install pidgin -y
```

*(Opcional)* Si deseas instalar complementos adicionales habituales (como notificaciones en el escritorio o soporte extra), puedes instalar el paquete de plugins:

```bash
sudo apt install pidgin-plugin-pack -y
```

### Paso 5.2. Ejecución y configuración de la cuenta XMPP

1. Inicia Pidgin desde el menú de aplicaciones de Ubuntu o escribiendo `pidgin` en la terminal.
2. En la ventana de bienvenida (*Cuentas*), haz clic en **Añadir...**.
3. En la pestaña **Básica**, rellena los siguientes campos:
   * **Protocolo:** Selecciona `XMPP`.
   * **Nombre de usuario:** `alumno1`
   * **Dominio:** `servidor.asir.local`
   * **Recurso:** `ubuntu` *(identificador del dispositivo desde el que te conectas, opcional)*.
   * **Contraseña:** La contraseña asignada al crear el usuario en Prosody.
   * Marca la casilla **Recordar contraseña**.
4. Haz clic en la pestaña **Avanzadas**:
   * **Seguridad de la conexión:** Selecciona *"Usar cifrado si está disponible"* (o *"Requerir cifrado"* si generaste el certificado en el Paso 4.3; en ese caso deberás aceptar la advertencia de certificado autofirmado al conectar).
   * **Puerto de conexión:** `5222`
   * **Conectar con el servidor:** `192.168.1.10` *(indica la IP del servidor si no tienes configurado un servidor DNS que resuelva `servidor.asir.local`)*.
5. Haz clic en **Añadir**.

Si todo es correcto, el estado en la ventana principal (*Lista de amigos*) cambiará a **Disponible** con un icono verde.

---

## 6. Comprobación y pruebas de funcionamiento

Para verificar que el servicio funciona correctamente:

1. **Inicia sesión con un segundo usuario:** Abre otra instancia de Pidgin en un segundo equipo cliente (o crea una segunda cuenta dentro del mismo Pidgin desde *Cuentas -> Gestionar cuentas -> Añadir*) utilizando las credenciales de `alumno2@servidor.asir.local`.
2. **Agregar contacto:**
   * Desde la sesión de `alumno1`, ve al menú **Amigos -> Añadir amigo...**.
   * En *Nombre de usuario del amigo*, escribe: `alumno2@servidor.asir.local`.
   * Haz clic en **Añadir**.
3. **Autorización y chat:**
   * En la ventana de `alumno2` aparecerá una solicitud de autorización. Pulsa en **Autorizar** (y opcionalmente añade a `alumno1` a su propia lista).
   * Haz doble clic sobre el contacto para abrir una ventana de conversación y envía un mensaje de prueba.
4. **Verificación en el servidor:** En la terminal del servidor, puedes comprobar los registros en tiempo real para verificar la autenticación y las sesiones activas:
   ```bash
   sudo tail -f /var/log/prosody/prosody.log
   ```

---

## 7. Cuestiones de repaso (Autoevaluación)

1. ¿Qué puerto TCP estándar utiliza el protocolo XMPP para la comunicación entre cliente y servidor (*c2s*) y cuál utiliza para la comunicación entre servidores (*s2s*)?
2. ¿Qué formato tiene un identificador de usuario en XMPP (JID - *Jabber ID*) y qué papel juega el campo *Recurso*?
3. ¿Qué ventaja ofrece utilizar un servidor XMPP propio frente a soluciones comerciales en la nube dentro de una empresa?