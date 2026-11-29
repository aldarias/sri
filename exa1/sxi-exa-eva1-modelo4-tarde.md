# Examen de Servicios de Red e Internet (SRI)
# 1ª Evaluación (Modelo 4)

**Datos del Alumno/a:**

* **Nombre y Apellidos:** __________________________________________________
* **Fecha:** ________________________

* **Módulo Profesional:** Servicios de Red e Internet (ASIR 2º Curso)
* **Duración total:** 1 hora y 30 minutos (90 minutos)

---

### Normas e Instrucciones del Examen

1. **Permanencia en el aula:** No se podrá abandonar el aula ni salir del examen hasta transcurridos **15 minutos** desde el inicio de la prueba.
2. **Control de asistencia:** Al entregar el examen, el alumno/a deberá **firmar obligatoriamente la hoja de registro de asistencia**.
3. **Organización del examen y Criterios de Evaluación:**
   * El examen evalúa los tres Resultados de Aprendizaje de la primera evaluación de la Guía Didáctica: **RA1**, **RA2** y **RA3**.
   * Cada RA se organiza internamente en dos bloques y se califica de **0 a 10 puntos**:
     * **Apartado X.1 - Preguntas de Tipo Test (5 Puntos del RA):** Consta de 10 preguntas de opción múltiple (4 opciones, 1 única verdadera y 3 falsas). Cada respuesta correcta suma **+0,5 puntos**. Una respuesta incorrecta resta la cuarta parte de un acierto (**-0,125 puntos**). Las preguntas no contestadas no puntúan ni penalizan.
     * **Apartado X.2 - Preguntas Cortas de Desarrollo (5 Puntos del RA):** Preguntas técnicas de desarrollo escrito corto.
   * **Nota Final del Examen:** Se obtendrá mediante la media aritmética de las notas individuales de los tres RA.

---

## Tablas de Respuestas para el Alumno

### 1. Tabla de Respuestas - Preguntas de Tipo Test (Marca la letra A, B, C o D)

Contestar en esta tabla.

| RA | P1 | P2 | P3 | P4 | P5 | P6 | P7 | P8 | P9 | P10 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **RA1 (DNS)** | | | | | | | | | | |
| **RA2 (DHCP)** | | | | | | | | | | |
| **RA3 (WEB/NAT)** | | | | | | | | | | |

---

### 2. Tabla de Respuestas - Preguntas Escritas Cortas de Desarrollo

| Nº Pregunta | RA Asociado | Espacio para la Respuesta del Alumno/a será una hoja aparte.|
| :---: | :---: | :--- |
| **Q-DEV 1.1** | **RA1 (DNS)** | |
| **Q-DEV 1.2** | **RA1 (DNS)** | |
| **Q-DEV 2.1** | **RA2 (DHCP)** | |
| **Q-DEV 2.2** | **RA2 (DHCP)** | |
| **Q-DEV 3.1** | **RA3 (WEB/NAT)** | |
| **Q-DEV 3.2** | **RA3 (WEB/NAT)** | |

---

## 1. Resultado de Aprendizaje 1 (RA1): Servicios de resolución de nombres (DNS)

### 1.1. Preguntas de Tipo Test (RA1 - DNS) [5 Puntos - 10 Preguntas]

**1.** [RA1] ¿Cuál es la función principal del registro de recurso SOA (*Start of Authority*) en un archivo de zona de BIND9?
* A) Definir una dirección IPv6 para un servidor de nombres primario.
* B) Establecer los datos de autoridad del dominio, como el servidor maestro, el correo del administrador y los temporizadores de zona (refresh, retry, expire, TTL).
* C) Mapear un alias al nombre canónico de un equipo.
* D) Configurar los servidores de reenvío (*forwarders*) globales del servicio DNS.

**2.** [RA1] En la sintaxis de los archivos de zona de BIND9, ¿qué indica el símbolo `@`?
* A) Hace referencia directa a la dirección IP de loopback `127.0.0.1`.
* B) Representa el dominio de origen o zona actual definido previamente en la directiva `$ORIGIN` o en `named.conf.local`.
* C) Indica que el registro es de tipo reenvío (*forwarder*).
* D) Actúa como un comodín para coincidir con cualquier subdominio inexistente.

**3.** [RA1] ¿Qué directiva en el archivo de configuración global de BIND9 (`named.conf.options`) limita las consultas recursivas únicamente a las redes locales autorizadas?
* A) `allow-transfer { any; };`
* B) `allow-query { trusted; };` o `allow-recursion { 192.168.1.0/24; };`
* C) `listen-on-v6 { none; };`
* D) `forwarders { 8.8.8.8; };`

**4.** [RA1] Para la zona de resolución inversa de la red `192.168.10.0/24`, ¿cuál es el nombre estandarizado que debe asignarse a la zona en el archivo `named.conf.local`?
* A) `10.168.192.in-addr.arpa`
* B) `192.168.10.in-addr.arpa`
* C) `10.168.192.reverse.dns`
* D) `1.168.192.in-addr.arpa`

**5.** [RA1] ¿Qué comando de administración se utiliza para verificar la sintaxis de una zona concreta antes de reiniciar el servicio `bind9`?
* A) `named-checkconf /etc/bind/named.conf`
* B) `named-checkzone db.empresa.local /etc/bind/zones/db.empresa.local`
* C) `dig -x db.empresa.local`
* D) `systemctl status bind9 --check`

**6.** [RA1] Si se configura el registro `pc01 IN A 192.168.10.25` y se desea que `web.empresa.local` sea un alias de `pc01.empresa.local`, ¿cuál es la sintaxis correcta del registro CNAME?
* A) `web IN CNAME 192.168.10.25`
* B) `web IN CNAME pc01` (o `pc01.empresa.local.`)
* C) `pc01 IN CNAME web.empresa.local.`
* D) `192.168.10.25 IN CNAME web`

**7.** [RA1] ¿Qué ocurre si se omite el punto final (`.`) en el nombre FQDN de un registro MX o CNAME dentro del archivo de zona de `empresa.local` (por ejemplo, escribiendo `mail IN MX 10 mail.empresa.local`)?
* A) BIND9 ignora la línea y muestra una advertencia sin consecuencias.
* B) BIND9 añade automáticamente el dominio de origen, resultando en `mail.empresa.local.empresa.local.`.
* C) El registro se convierte automáticamente en una dirección de resolución inversa PTR.
* D) Se produce un error fatal de sintaxis que impide que el servidor inicie.

**8.** [RA1] En el protocolo DNS, ¿cuál es la diferencia fundamental entre una consulta recursiva y una consulta iterativa?
* A) En la recursiva el cliente responde al servidor, mientras que en la iterativa el servidor no responde.
* B) En la consulta recursiva el servidor consultado asume la responsabilidad de responder con la dirección final o un error, realizando las búsquedas necesarias; en la iterativa, devuelve la mejor respuesta que tiene (la referencia al siguiente servidor).
* C) La consulta recursiva solo se usa para direcciones IPv6, mientras que la iterativa es para IPv4.
* D) La consulta iterativa utiliza el puerto TCP 53 y la recursiva el puerto UDP 67.

**9.** [RA1] En una herramienta de diagnóstico como `dig`, ¿qué opción de línea de comandos se utiliza para solicitar una resolución inversa pasando directamente la IP?
* A) `dig -t PTR 192.168.10.5`
* B) `dig -x 192.168.10.5`
* C) `dig +reverse 192.168.10.5`
* D) `dig -d 192.168.10.5`

**10.** [RA1] ¿Cuál es el propósito del registro de recurso `NS` (*Name Server*) en un archivo de zona DNS?
* A) Asignar una IP pública a un nombre de dominio.
* B) Indicar los servidores de nombres autoritativos para el dominio o zona.
* C) Definir los servidores SMTP de correo electrónico de la organización.
* D) Especificar la dirección MAC del servidor DNS principal.

---

### 1.2. Preguntas Escritas Cortas de Desarrollo (RA1 - DNS) [5 Puntos]

* **Q-DEV 1.1 [RA1]:** Escribe las líneas exactas de configuración que se deben añadir al archivo `/etc/bind/named.conf.local` para declarar una zona directa autoritativa llamada `asir.local`, indicando que el tipo es `master` y que su archivo de datos se encuentra en `/etc/bind/db.asir.local`.
* **Q-DEV 1.2 [RA1]:** Explica brevemente la diferencia entre un registro `A` y un registro `PTR`, e indica en qué tipo de archivo de zona (directa o inversa) debe configurarse cada uno de ellos y cuál es la estructura típica de sus parámetros.

---

## 2. Resultado de Aprendizaje 2 (RA2): Servicios de configuración automática de red (DHCP)

### 2.1. Preguntas de Tipo Test (RA2 - DHCP) [5 Puntos - 10 Preguntas]

**1.** [RA2] En el proceso de concesión de direcciones IP en DHCP (modelo DORA), ¿en qué orden exacto se intercambian los mensajes entre cliente y servidor?
* A) `DHCPREQUEST` -> `DHCPDISCOVER` -> `DHCPOFFER` -> `DHCPACK`
* B) `DHCPDISCOVER` -> `DHCPOFFER` -> `DHCPREQUEST` -> `DHCPACK`
* C) `DHCPOFFER` -> `DHCPDISCOVER` -> `DHCPACK` -> `DHCPREQUEST`
* D) `DHCPDISCOVER` -> `DHCPACK` -> `DHCPREQUEST` -> `DHCPOFFER`

**2.** [RA2] ¿Qué puertos de red UDP utiliza el protocolo DHCP para el tráfico entre cliente y servidor?
* A) UDP 53 para cliente y UDP 54 para servidor.
* B) UDP 67 para el servidor y UDP 68 para el cliente.
* C) TCP 80 para el servidor y TCP 443 para el cliente.
* D) UDP 123 para el servidor y UDP 124 para el cliente.

**3.** [RA2] En la configuración del servidor DHCP de Linux (`isc-dhcp-server`), ¿qué directiva dentro del bloque de `subnet` especifica la dirección IP de la puerta de enlace predeterminada que recibirán los clientes?
* A) `option domain-name-servers`
* B) `option routers`
* C) `option broadcast-address`
* D) `next-server`

**4.** [RA2] Para realizar una reserva estática de dirección IP basada en la dirección MAC del cliente en `/etc/dhcp/dhcpd.conf`, ¿cuál es la sintaxis correcta?
* A) `host servidor1 { hardware ethernet 00:11:22:33:44:55; fixed-address 192.168.1.50; }`
* B) `static-ip 192.168.1.50 { mac 00:11:22:33:44:55; }`
* C) `reservation servidor1 { mac-address 00:11:22:33:44:55; ip 192.168.1.50; }`
* D) `subnet 192.168.1.50 { hardware 00:11:22:33:44:55; }`

**5.** [RA2] ¿Qué ocurre cuando el tiempo de concesión de un cliente DHCP alcanza el 50% del valor total asignado (*T1*)?
* A) El cliente libera la IP inmediatamente y envía un `DHCPRELEASE`.
* B) El cliente envía un `DHCPREQUEST` unicast al servidor que le concedió la IP para renovar el alquiler.
* C) El cliente realiza un broadcast `DHCPDISCOVER` a toda la red local.
* D) El cliente cambia automáticamente su IP a una dirección del rango APIPA (`169.254.x.x`).

**6.** [RA2] En una arquitectura de red dividida en varias VLANs sin un servidor DHCP en cada una, ¿qué función cumple un Agente de Relevo DHCP (*DHCP Relay Agent*)?
* A) Asignar direcciones MAC virtuales a las interfaces de red.
* B) Recibir las peticiones de broadcast `DHCPDISCOVER` de los clientes en una subred y reenviarlas como tráfico unicast al servidor DHCP centralizado.
* C) Filtrar las peticiones DHCP por motivos de seguridad.
* D) Convertir paquetes IPv4 en paquetes IPv6 antes de enviarlos.

**7.** [RA2] En el archivo `/etc/default/isc-dhcp-server` de Ubuntu/Debian, ¿qué parámetro se debe configurar para definir por qué interfaz de red física prestará servicio el demonio `dhcpd`?
* A) `INTERFACESv4="eth0"` (o `INTERFACESv4="enp0s3"`)
* B) `DHCPD_INTERFACE="eth0"`
* C) `LISTEN_ON="eth0"`
* D) `BIND_INTERFACE="eth0"`

**8.** [RA2] ¿Cuál es el propósito de la directiva `authoritative;` en el archivo de configuración `dhcpd.conf`?
* A) Indicar que el servidor DHCP es el servidor maestro del dominio DNS.
* B) Indicar que este servidor es la autoridad oficial para la subred y debe rechazar de forma activa las peticiones de clientes con direcciones o configuraciones no válidas.
* C) Exigir que los clientes se autentiquen mediante usuario y contraseña antes de recibir una IP.
* D) Habilitar el cifrado SSL en las comunicaciones del protocolo DHCP.

**9.** [RA2] ¿En qué archivo del sistema Linux guarda el demonio `isc-dhcp-server` el registro activo de las concesiones (*leases*) otorgadas a los clientes?
* A) `/etc/dhcp/dhcpd.leases`
* B) `/var/lib/dhcp/dhcpd.leases`
* C) `/var/log/dhcp.log`
* D) `/run/dhcpd.leases`

**10.** [RA2] Si se desea excluir un grupo específico de IPs dentro de una declaración de `subnet` en `dhcpd.conf`, ¿cómo se logra limitar el rango de direcciones dinámicas asignables?
* A) Mediante la sintaxis `exclude 192.168.1.1 192.168.1.10;`
* B) Definiendo la directiva `range` únicamente con el intervalo de IPs libres que se desean ofrecer (ej. `range 192.168.1.11 192.168.1.254;`).
* C) Usando la opción `option deny-ip`.
* D) Desactivando la opción `authoritative`.

---

### 2.2. Preguntas Escritas Cortas de Desarrollo (RA2 - DHCP) [5 Puntos]

* **Q-DEV 2.1 [RA2]:** Muestra el bloque completo de configuración de una subred `192.168.20.0/24` para `/etc/dhcp/dhcpd.conf` que defina: rango de IPs dinámicas de la `.100` a la `.200`, máscara `255.255.255.0`, puerta de enlace `192.168.20.1`, servidor DNS `192.168.20.2` y tiempo de concesión por defecto de 7200 segundos.
* **Q-DEV 2.2 [RA2]:** Describe el significado y la función de los mensajes `DHCPDISCOVER`, `DHCPOFFER`, `DHCPREQUEST` y `DHCPACK` durante el proceso de configuración dinámica de un cliente.

---

## 3. Resultado de Aprendizaje 3 (RA3): Servidores Web, Alojamientos Virtuales y Seguridad (HTTP/HTTPS/NAT)

### 3.1. Preguntas de Tipo Test (RA3 - Servidores Web y NAT) [5 Puntos - 10 Preguntas]

**1.** [RA3] En el servidor web Apache2 en Ubuntu, ¿cuál es el directorio oficial recomendado para almacenar los archivos de configuración de los sitios web disponibles antes de habilitarlos?
* A) `/etc/apache2/sites-enabled/`
* B) `/etc/apache2/sites-available/`
* C) `/var/www/html/sites/`
* D) `/etc/apache2/conf.d/`

**2.** [RA3] ¿Qué comando oficial de Apache2 en sistemas Debian/Ubuntu habilita un sitio web creando un enlace simbólico desde `sites-available` hacia `sites-enabled`?
* A) `a2enmod nombre_sitio`
* B) `a2ensite nombre_sitio.conf`
* C) `apache2ctl enable nombre_sitio`
* D) `systemctl enable apache2-site`

**3.** [RA3] Cuando se desean alojar dos dominios diferentes (`empresa.org` y `tienda.com`) en la misma dirección IP y en el mismo puerto 80 utilizando Apache2, ¿qué directiva es imprescindible configurar dentro de cada contenedor `<VirtualHost *:80>` para distinguirlos?
* A) `DocumentRoot`
* B) `ServerName`
* C) `DirectoryIndex`
* D) `ServerAlias`

**4.** [RA3] En la configuración de seguridad SSL/TLS en Apache2, ¿qué directiva especifica la ruta al archivo que contiene la clave privada del certificado servidor?
* A) `SSLCertificateFile`
* B) `SSLCertificateKeyFile`
* C) `SSLCACertificateFile`
* D) `SSLKeyEngine`

**5.** [RA3] En el servidor web Nginx, ¿cuál es la estructura equivalente al bloque `<VirtualHost>` de Apache2 para declarar un sitio web?
* A) El bloque `server { ... }`
* B) El bloque `virtual_host { ... }`
* C) El bloque `location / { ... }`
* D) El bloque `http_site { ... }`

**6.** [RA3] Para forzar que todo el tráfico entrante HTTP (puerto 80) sea redirigido automáticamente a HTTPS (puerto 443) mediante Apache2, ¿qué directiva o combinación se utiliza habitualmente?
* A) `Redirect permanent / https://tudominio.com/` o reglas con `RewriteEngine On` y `RewriteRule`.
* B) `SSLRequireSSL`
* C) `Port 443 Force`
* D) `HTTP2HTTPS Enable`

**7.** [RA3] En un servidor Linux que actúa como enrutador NAT, ¿qué parámetro del kernel debe activarse para permitir el reenvío de paquetes entre interfaces de red?
* A) `net.ipv4.ip_forward = 1` en `/etc/sysctl.conf`
* B) `net.ipv4.nat_enable = 1` en `/etc/network/interfaces`
* C) `iptables.forward = true` en `/etc/iptables.conf`
* D) `ip.routing = enabled` en `/etc/netplan/01-netcfg.yaml`

**8.** [RA3] ¿Qué regla de `iptables` se utiliza para configurar la traducción de direcciones de red (NAT Masquerade) sobre la interfaz de salida a Internet `eth0`?
* A) `iptables -t nat -A PREROUTING -i eth0 -j MASQUERADE`
* B) `iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE`
* C) `iptables -A FORWARD -i eth0 -j ACCEPT`
* D) `iptables -t filter -A INPUT -o eth0 -j NAT`

**9.** [RA3] ¿Qué código de estado HTTP devuelve un servidor web para indicar que el recurso solicitado no ha sido encontrado (*Not Found*)?
* A) 200 OK
* B) 301 Moved Permanently
* C) 404 Not Found
* D) 500 Internal Server Error

**10.** [RA3] En la directiva de Apache `<Directory /var/www/privado>`, ¿qué opción impide que los usuarios puedan ver el listado de archivos de la carpeta cuando no existe un archivo `index.html`?
* A) `Options -Indexes`
* B) `AllowOverride None`
* C) `Require all denied`
* D) `DirectoryIndex disabled`

---

### 3.2. Preguntas Escritas Cortas de Desarrollo (RA3 - WEB/NAT) [5 Puntos]

* **Q-DEV 3.1 [RA3]:** Escribe la estructura completa de un archivo de VirtualHost de Apache2 (`/etc/apache2/sites-available/asirweb.conf`) para el dominio `www.asirweb.local`, que escuche en el puerto 80, tenga los documentos en `/var/www/asirweb` y guarde los registros de error en `/var/log/apache2/asirweb_error.log`.
* **Q-DEV 3.2 [RA3]:** Enumera los dos comandos exactos de `iptables` necesarios para: (1) Activar SNAT/Masquerade en la interfaz de salida WAN `enp0s3`, y (2) Redirigir el tráfico entrante del puerto 80 de la IP pública hacia la IP privada `192.168.10.15` en el puerto 8080 (Port Forwarding / DNAT).

---

## Solucionario y Criterios de Corrección (Modelo 4)

### Solución RA1: Servicios de resolución de nombres (DNS)

#### 1.1. Tabla de Respuestas Correctas - Test RA1

| Pregunta | Respuesta | Justificación Técnica Breve |
| :---: | :---: | :--- |
| **P1** | **B** | El registro SOA especifica los datos de autoridad del dominio, el correo del administrador (con punto en vez de @) y parámetros de sincronización como Refresh, Retry, Expire y Minimum TTL. |
| **P2** | **B** | En BIND9, el carácter `@` sustituye a la directiva `$ORIGIN` o al nombre de zona definido en el archivo `named.conf.local`. |
| **P3** | **B** | `allow-query` y `allow-recursion` restringen qué clientes o redes tienen permiso para realizar consultas y resolución recursiva. |
| **P4** | **A** | La zona inversa para la red `192.168.10.0/24` se invierte de octeto y lleva el sufijo `.in-addr.arpa`: `10.168.192.in-addr.arpa`. |
| **P5** | **B** | `named-checkzone` verifica la sintaxis de un archivo de zona concreto especificando el nombre del dominio y la ruta al archivo. |
| **P6** | **B** | La sintaxis del CNAME asigna el alias a la izquierda (`web`) señalando al nombre canónico a la derecha (`pc01` o `pc01.empresa.local.`). |
| **P7** | **B** | En BIND9, cualquier nombre que no termine en punto relativo es completado automáticamente añadiéndole el nombre de la zona origen. |
| **P8** | **B** | En la consulta recursiva el servidor resuelve el nombre completo al cliente; en la iterativa da la respuesta referencial hacia otro servidor de nombres. |
| **P9** | **B** | La opción `-x` en `dig` simplifica las consultas de resolución inversa aceptando directamente la dirección IP. |
| **P10** | **B** | Los registros `NS` identifican los servidores DNS autoritativos que gestionan y responden por la zona. |

**Puntuación del Test RA1:**
* Puntuación máxima: 5,0 puntos.

---

#### 1.2. Solución Preguntas Cortas de Desarrollo - RA1

* **Q-DEV 1.1:**
  ```bind
  zone "asir.local" {
      type master;
      file "/etc/bind/db.asir.local";
  };
  ```
  *(Criterio: 2,5 Puntos. 1 pto por sintaxis de `zone` y corchetes, 0,75 ptos por `type master;`, 0,75 ptos por `file` correcto y punto y coma final).*

* **Q-DEV 1.2:**
  * Un registro **A** (*Address*) mapea un nombre de dominio (FQDN) a una dirección IPv4 y se configura en los archivos de **zona directa** (ej. `pc1 IN A 192.168.1.10`).
  * Un registro **PTR** (*Pointer*) realiza la función inversa, mapeando el último octeto de una dirección IP a un nombre FQDN, y se configura en los archivos de **zona inversa** (ej. `10 IN PTR pc1.asir.local.`).
  *(Criterio: 2,5 Puntos. 1,25 ptos por explicación del registro A y su zona; 1,25 ptos por explicación del registro PTR y su zona).*

---

### Solución RA2: Servicios de configuración automática de red (DHCP)

#### 2.1. Tabla de Respuestas Correctas - Test RA2

| Pregunta | Respuesta | Justificación Técnica Breve |
| :---: | :---: | :--- |
| **P1** | **B** | El cliente transmite `DHCPDISCOVER`, el servidor responde `DHCPOFFER`, el cliente solicita `DHCPREQUEST` y el servidor confirma con `DHCPACK`. |
| **P2** | **B** | DHCP utiliza UDP 67 para la recepción de solicitudes en el servidor y UDP 68 para la recepción en el cliente. |
| **P3** | **B** | La opción `option routers` indica la IP del enrutador o puerta de enlace por defecto entregada a los clientes. |
| **P4** | **A** | La sintaxis oficial en `dhcpd.conf` requiere `host <nombre> { hardware ethernet <MAC>; fixed-address <IP>; }`. |
| **P5** | **B** | Al alcanzar el 50% del tiempo de alquiler (temporizador T1), el cliente envía un `DHCPREQUEST` unicast para renovar la concesión. |
| **P6** | **B** | El DHCP Relay convierte el tráfico broadcast local en paquetes unicast dirigidos a la IP del servidor DHCP remoto. |
| **P7** | **A** | En Ubuntu/Debian, `/etc/default/isc-dhcp-server` define las interfaces de escucha mediante `INTERFACESv4`. |
| **P8** | **B** | La directiva `authoritative;` declara que el servidor es oficial para el rango y enviará `DHCPNAK` a clientes con asignaciones no válidas. |
| **P9** | **B** | El registro de concesiones activas y base de datos de leasings se guarda en `/var/lib/dhcp/dhcpd.leases`. |
| **P10** | **B** | En `isc-dhcp-server` no existe una cláusula `exclude`; la exclusión se hace ajustando la directiva `range` a las IPs a repartir. |

**Puntuación del Test RA2:**
* Puntuación máxima: 5,0 puntos.


---

#### 2.2. Solución Preguntas Cortas de Desarrollo - RA2

* **Q-DEV 2.1:**
  ```dhcpd
  subnet 192.168.20.0 netmask 255.255.255.0 {
      range 192.168.20.100 192.168.20.200;
      option routers 192.168.20.1;
      option domain-name-servers 192.168.20.2;
      default-lease-time 7200;
  }
  ```
  *(Criterio: 2,5 Puntos. 0,5 ptos declaración subnet/netmask; 0,5 ptos range; 0,5 ptos option routers; 0,5 ptos option domain-name-servers; 0,5 ptos lease-time).*

* **Q-DEV 2.2:**
  * **DHCPDISCOVER:** Broadcast emitido por el cliente para localizar servidores DHCP disponibles en la red.
  * **DHCPOFFER:** Unicast/Broadcast enviado por el servidor ofreciendo una IP y parámetros de red.
  * **DHCPREQUEST:** Solicitud formal del cliente aceptando la IP ofrecida por un servidor concreto.
  * **DHCPACK:** Confirmación final del servidor al cliente otorgándole la concesión oficial del direccionamiento.
  *(Criterio: 2,5 Puntos. 0,625 ptos por cada mensaje explicado correctamente).*

---

### Solución RA3: Servidores Web, Alojamientos Virtuales y Seguridad (HTTP/HTTPS/NAT)

#### 3.1. Tabla de Respuestas Correctas - Test RA3

| Pregunta | Respuesta | Justificación Técnica Breve |
| :---: | :---: | :--- |
| **P1** | **B** | `/etc/apache2/sites-available/` almacena las plantillas y archivos de configuración de sitios web en Apache2. |
| **P2** | **B** | `a2ensite` (*Apache2 Enable Site*) crea el enlace simbólico en `sites-enabled` para activar el VirtualHost. |
| **P3** | **B** | La directiva `ServerName` permite a Apache diferenciar a qué VirtualHost dirigir la petición basada en la cabecera `Host` del cliente. |
| **P4** | **B** | `SSLCertificateKeyFile` especifica la ruta a la clave privada del servidor (ej. `.key`), mientras que `SSLCertificateFile` señala al certificado público (`.crt`). |
| **P5** | **A** | Nginx organiza los servidores virtuales mediante bloques `server { ... }` dentro de su archivo de configuración. |
| **P6** | **A** | Se utilizan directivas `Redirect permanent` o el módulo `mod_rewrite` con `RewriteEngine On` para redirigir tráfico del puerto 80 al 443. |
| **P7** | **A** | El parámetro de kernel `net.ipv4.ip_forward = 1` habilita la capacidad de encaminamiento y reenvío de paquetes en Linux. |
| **P8** | **B** | La regla en la tabla `nat` y cadena `POSTROUTING` con el objetivo `-j MASQUERADE` activa la traducción de IPs de origen (SNAT). |
| **P9** | **C** | El código de estado 404 indica que el servidor no encuentra la URL o el recurso solicitado por el cliente. |
| **P10** | **A** | La opción `-Indexes` inhabilita el indexado automático de directorios (*Directory Browsing*). |

**Puntuación del Test RA3:**
* Puntuación máxima: 5,0 puntos.


---

#### 3.2. Solución Preguntas Cortas de Desarrollo - RA3

* **Q-DEV 3.1:**
  ```apache
  <VirtualHost *:80>
      ServerName www.asirweb.local
      DocumentRoot /var/www/asirweb
      ErrorLog ${APACHE_LOG_DIR}/asirweb_error.log
      CustomLog ${APACHE_LOG_DIR}/asirweb_access.log combined
  </VirtualHost>
  ```
  *(Criterio: 2,5 Puntos. 0,5 ptos apertura/cierre `<VirtualHost *:80>`; 0,75 ptos `ServerName`; 0,75 ptos `DocumentRoot`; 0,5 ptos directiva de `ErrorLog`).*

* **Q-DEV 3.2:**
  1. **Regla de Masquerading (SNAT):**
     `iptables -t nat -A POSTROUTING -o enp0s3 -j MASQUERADE`
  2. **Regla de Redirección de Puertos (DNAT / Port Forwarding):**
     `iptables -t nat -A PREROUTING -p tcp --dport 80 -j DNAT --to-destination 192.168.10.15:8080`
  *(Criterio: 2,5 Puntos. 1,25 ptos por la regla POSTROUTING/MASQUERADE; 1,25 ptos por la regla PREROUTING/DNAT con puerto y destino correctos).*
