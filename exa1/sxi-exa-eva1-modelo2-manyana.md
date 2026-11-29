# EXAMEN DE LA 1ª EVALUACIÓN: SERVICIOS DE RED E INTERNET (SRI / SXI)
**Ciclo Formativo:** 2º Curso - Grado Superior en Administración de Sistemas Informáticos en Red (ASIR)  
**Módulo:** Servicios de Red e Internet (SRI)  
**Modelo de Examen:** MODELO 2  
**Duración:** 1 hora y 30 minutos (90 minutos)  

---

### DATOS DEL ALUMNO/A
* **Nombre y Apellidos:** __________________________________________________________________
* **Fecha del Examen:** ________________________________________

---

### INSTRUCCIONES GENERALES Y CRITERIOS DE CALIFICACIÓN
1. **Normas de aula y permanencia:**
   * No se podrá abandonar el aula hasta transcurridos **15 minutos** desde el inicio del examen.
   * Al finalizar y entregar el examen, el alumno/a deberá **firmar obligatoriamente la hoja de asistencia**.
2. **Estructura de la prueba y Puntuación:**
   * **Parte 1: Preguntas Tipo Test (15 preguntas):** Puntuación total de **5 puntos**. Cada respuesta correcta suma +0,333 puntos. **Penalización:** 4 preguntas incorrectas restan 1 correcta (-0,0833 puntos por respuesta fallida). Las preguntas no contestadas o en blanco no penalizan.
   * **Parte 2: Preguntas Cortas de Desarrollo (6 preguntas):** Puntuación total de **5 puntos**. Cada pregunta de desarrollo se valora hasta 0,833 puntos.
3. **Evaluación por Resultados de Aprendizaje (RA):**
   * El examen evalúa los contenidos pertenecientes a los tres primeros Resultados de Aprendizaje de la Guía Didáctica:
     * **RA1:** Administra servicios de resolución de nombres (DNS / BIND9). *(Preguntas Test 1 a 5 | Preguntas Desarrollo D1 y D2)*
     * **RA2:** Administra servicios de configuración automática de red (DHCP / isc-dhcp-server). *(Preguntas Test 6 a 10 | Preguntas Desarrollo D3 y D4)*
     * **RA3:** Administra servidores Web (Apache2 / Nginx / HTTP / HTTPS / VirtualHosts / NAT). *(Preguntas Test 11 a 15 | Preguntas Desarrollo D5 y D6)*
   * **Calificación final:** Cada RA se evalúa de **0 a 10 puntos**. La nota final del examen se obtiene mediante la media aritmética simple de la nota de los tres Resultados de Aprendizaje:
     $$\text{Nota Final Examen} = \frac{\text{Nota RA1} + \text{Nota RA2} + \text{Nota RA3}}{3}$$

---

## HOJA DE RESPUESTAS

### PARTE 1: TABLA DE RESPUESTAS DEL TEST
*Instrucciones: Marque con una X o escriba la letra (A, B, C o D) correspondiente a la opción elegida.*

| Pregunta | RA Asignado | Respuesta (A / B / C / D) |
| :---: | :---: | :---: |
| **1** | RA1 | |
| **2** | RA1 | |
| **3** | RA1 | |
| **4** | RA1 | |
| **5** | RA1 | |
| **6** | RA2 | |
| **7** | RA2 | |
| **8** | RA2 | |
| **9** | RA2 | |
| **10** | RA2 | |
| **11** | RA3 | |
| **12** | RA3 | |
| **13** | RA3 | |
| **14** | RA3 | |
| **15** | RA3 | |

---

### PARTE 2: ESPACIO PARA RESPUESTAS DE DESARROLLO

| Pregunta | RA | Espacio Reservado para Respuesta |
| :---: | :---: | :--- |
| **D1** | RA1 | |
| **D2** | RA1 | |
| **D3** | RA2 | |
| **D4** | RA2 | |
| **D5** | RA3 | |
| **D6** | RA3 | |

---

## ENUNCIADO DEL EXAMEN

### BLOQUE I: RESULTADO DE APRENDIZAJE 1 (RA1)
*RA1: Administra servicios de resolución de nombres, analizándolos y garantizando la seguridad del servicio.*

#### Preguntas Tipo Test (RA1)

**Pregunta 1 [RA1]**  
¿Qué diferencia conceptual existe entre un servidor DNS recursivo y un servidor DNS autoritativo?  
A) El servidor recursivo almacena los archivos de zona locales y el autoritativo solo responde consultas in-addr.arpa.  
B) El servidor autoritativo tiene la información oficial de una zona, mientras que el recursivo consulta otros servidores en Internet si no conoce la respuesta.  
C) El servidor autoritativo trabaja en el puerto 80 y el recursivo en el puerto 53.  
D) No existe diferencia, ambos términos son sinónimos en BIND9.  

**Pregunta 2 [RA1]**  
En BIND9, ¿en qué archivo de configuración se realiza habitualmente la declaración formal de las zonas directas e inversas?  
A) `/etc/bind/named.conf.options`  
B) `/etc/bind/named.conf.local`  
C) `/etc/bind/bind.config`  
D) `/etc/hosts`  

**Pregunta 3 [RA1]**  
¿Qué indica la directiva `$TTL` al comienzo de un archivo de zona de BIND9 (por ejemplo, `$TTL 604800`)?  
A) El tiempo total de instalación de BIND9.  
B) El tiempo de vida por defecto en segundos que los servidores DNS remotos pueden guardar en caché los registros de dicha zona.  
C) El intervalo en segundos entre reinicios automáticos del demonio `named`.  
D) El límite de tamaño máximo del fichero de zona en bytes.  

**Pregunta 4 [RA1]**  
¿Qué tipo de registro DNS se utiliza específicamente para definir el servidor encargado del intercambio de correo electrónico de un dominio?  
A) Registro CNAME.  
B) Registro NS.  
C) Registro MX.  
D) Registro PTR.  

**Pregunta 5 [RA1]**  
Para realizar una consulta de resolución inversa (obtener el nombre a partir de la IP `192.168.100.20`) utilizando el comando `dig`, ¿cuál es la sintaxis correcta?  
A) `dig 192.168.100.20`  
B) `dig -x 192.168.100.20`  
C) `dig --reverse 192.168.100.20`  
D) `dig ptr 192.168.100.20`  

---

#### Preguntas Cortas de Desarrollo (RA1)

**Pregunta D1 [RA1]**  
Muestra cómo se declaran en el archivo `/etc/bind/named.conf.local` una zona directa llamada `techcorp.lan` (con archivo `/etc/bind/db.techcorp.lan`) y su correspondiente zona inversa para la red `192.168.100.0/24` (con archivo `/etc/bind/db.192.168.100`).

**Pregunta D2 [RA1]**  
Explica qué herramientas ofrece la suite BIND9 (`named-checkconf` y `named-checkzone`) para la comprobación de errores antes de reiniciar el servicio. Indica 3 errores sintácticos habituales que estos comandos detectan (por ejemplo, falta de punto final en FQDN, errores en corchetes o comillas).

---

### BLOQUE II: RESULTADO DE APRENDIZAJE 2 (RA2)
*RA2: Administra servicios de configuración automática, identificándolos y verificando la correcta asignación de los parámetros.*

#### Preguntas Tipo Test (RA2)

**Pregunta 6 [RA2]**  
¿En qué se diferencia la asignación dinámica de la asignación automática en un servidor DHCP?  
A) En la asignación automática el cliente elige la IP, mientras que en la dinámica el servidor la impone.  
B) En la asignación dinámica la IP se concede por un tiempo limitado (*lease time*), mientras que en la automática la IP se asigna de forma permanente al cliente la primera vez que se conecta.  
C) La asignación dinámica solo funciona en redes IPv6 y la automática en IPv4.  
D) La asignación automática requiere configurar manualmente la MAC en el servidor.  

**Pregunta 7 [RA2]**  
Cuando un cliente DHCP se apaga o decide abandonar voluntariamente la red antes de que expire su tiempo de concesión, ¿qué mensaje envía al servidor para liberar inmediatamente la IP?  
A) DHCPRELEASE  
B) DHCPDECLINE  
C) DHCPNAK  
D) DHCPINFORM  

**Pregunta 8 [RA2]**  
¿En qué archivo de configuración del sistema Debian/Ubuntu se especifica la interfaz o interfaces de red (`INTERFACESv4="enp0s8"`) sobre las cuales escuchará peticiones el servicio `isc-dhcp-server`?  
A) `/etc/dhcp/dhcpd.conf`  
B) `/etc/default/isc-dhcp-server`  
C) `/etc/network/interfaces`  
D) `/etc/sysctl.conf`  

**Pregunta 9 [RA2]**  
¿En qué consiste el servicio de asignación automática de parámetros de red mediante DHCP?  
A) Un cliente solicita parámetros de red hasta agotar la capacidad.  
B) El servidor asigna de manera unificada los parámetros TCP/IP (IP, máscara, gateway, DNS) a todos los clientes de la red.  
C) Se gestiona la configuración del servidor DHCP.  
D) Se fuerza el reinicio del servidor mediante mensajes.  

**Pregunta 10 [RA2]**  
¿Qué protocolo histórico antecedió a DHCP para la configuración estática de equipos cliente basándose en tablas de asociación MAC-IP prefijadas?  
A) BOOTP  
B) RARP  
C) ICMP  
D) WINS  

---

#### Preguntas Cortas de Desarrollo (RA2)

**Pregunta D3 [RA2]**  
Describe detalladamente las 4 fases del proceso DORA de negociación DHCP (DHCPDISCOVER, DHCPOFFER, DHCPREQUEST, DHCPACK). Especifica para cada mensaje si se envía desde el cliente o el servidor, y si se realiza por difusión (*broadcast*) u unicast.

**Pregunta D4 [RA2]**  
Explica el concepto de *DHCP Failover Protocol* en entornos de alta disponibilidad. Compara su comportamiento cuando funciona en modo Activo/Pasivo (Conmutación por error) frente al modo Activo/Activo (Balanceo de carga).

---

### BLOQUE III: RESULTADO DE APRENDIZAJE 3 (RA3)
*RA3: Administra servidores Web aplicando criterios de configuración y asegurando el funcionamiento del servicio.*

#### Preguntas Tipo Test (RA3)

**Pregunta 11 [RA3]**  
¿Cuál es la diferencia principal entre el método de petición HTTP `GET` y el método `HEAD`?  
A) `GET` solo funciona en HTTPS y `HEAD` en HTTP.  
B) `GET` recupera el recurso completo junto con sus cabeceras, mientras que `HEAD` solicita únicamente las cabeceras del recurso sin transferir el cuerpo del mensaje.  
C) `HEAD` permite subir archivos y `GET` borrarlos.  
D) `GET` modifica datos en el servidor y `HEAD` es de lectura.  

**Pregunta 12 [RA3]**  
¿Qué herramienta de linea de comandos se utiliza para generar un certificado digital X.509 autofirmado y su correspondiente clave privada en Linux?  
A) `apache2ctl`  
B) `openssl`  
C) `bind9-keygen`  
D) `netfilter-persistent`  

**Pregunta 13 [RA3]**  
¿En qué consiste el alojamiento virtual (*Virtual Hosting*) basado en nombres en un servidor web como Apache2 o Nginx?  
A) En asignar una tarjeta de red física independiente a cada sitio web.  
B) En permitir alojar múltiples nombres de dominio sobre una misma dirección IP y puerto, diferenciando el sitio mediante la cabecera HTTP `Host` / `ServerName`.  
C) En cambiar el puerto de escucha (8080, 8081) para cada dominio.  
D) En redirigir el tráfico a servidores situados en la nube de forma transparente.  

**Pregunta 14 [RA3]**  
¿Qué diferencia existe entre un *Forward Proxy* (Proxy directo) y un *Reverse Proxy* (Proxy inverso)?  
A) El Proxy directo representa al servidor web y el Proxy inverso representa a la base de datos.  
B) El Proxy directo atiende peticiones de clientes de una LAN hacia Internet (control/caché), mientras que el Proxy inverso se sitúa delante de servidores web para balancear carga.  
C) El Proxy directo solo funciona con protocolo FTP y el inverso con HTTP.  
D) Ambas configuraciones son idénticas y se usan indiferentemente.  

**Pregunta 15 [RA3]**  
En Nginx, ¿qué directiva dentro de un bloque `server` del puerto 80 realiza una redirección permanente de todo el tráfico entrante hacia HTTPS manteniendo la URL solicitada?  
A) `redirect 301 https://example.com;`  
B) `return 301 https://$host$request_uri;`  
C) `rewrite permanent https://$server_name;`  
D) `proxy_pass https://localhost:443;`  

---

#### Preguntas Cortas de Desarrollo (RA3)

**Pregunta D5 [RA3]**  
Redacta el contenido de un archivo de configuración de bloque de servidor (*server block*) en Nginx (`/etc/nginx/conf.d/shop.sri.local.conf`) para el sitio `shop.sri.local`. Debe incluir:  
1. Servidor HTTP (puerto 80) que retorne una redirección permanente 301 hacia HTTPS.  
2. Servidor HTTPS (puerto 443 ssl) con `root /var/www/sri.local/shop`, directiva `index index.html`, e indicación de las rutas del certificado SSL y clave privada.

**Pregunta D6 [RA3]**  
Explica las diferencias de arquitectura entre el servidor web Apache2 y Nginx. Detalla qué procedimiento se debe seguir en un servidor Linux si queremos detener Apache2 e instalar Nginx para evitar conflictos en los puertos 80 y 443.

---

## SOLUCIONARIO DETALLADO (MODELO 2)

### SOLUCIONES DEL BLOQUE I: RA1 (DNS / BIND9)

#### Respuestas Test RA1:
* **Pregunta 1: B) El servidor autoritativo tiene la información oficial de una zona, mientras que el recursivo consulta otros servidores en Internet si no conoce la respuesta.**  
  *Justificación:* Los servidores autoritativos albergan los archivos de zona oficiales (`db.*`), mientras que los recursivos buscan respuestas en la jerarquía DNS global.  
* **Pregunta 2: B) `/etc/bind/named.conf.local`**  
  *Justificación:* Es el archivo reservado en Debian/Ubuntu para las declaraciones locales de zonas autoritativas.  
* **Pregunta 3: B) El tiempo de vida por defecto en segundos que los servidores DNS remotos pueden guardar en caché los registros de dicha zona.**  
  *Justificación:* `$TTL` (*Time To Live*) establece la duración de validez del caché en respuestas DNS.  
* **Pregunta 4: C) Registro MX.**  
  *Justificación:* El registro MX (*Mail Exchange*) especifica los servidores de correo autoritativos para el dominio.  
* **Pregunta 5: B) `dig -x 192.168.100.20`**  
  *Justificación:* El parámetro `-x` le indica a `dig` que construya automáticamente la consulta de dirección inversa PTR.

#### Solución Preguntas de Desarrollo RA1:

* **Solución Pregunta D1 [RA1]:**  
  *Contenido del archivo `/etc/bind/named.conf.local`:*
  ```bind
  // Zona Directa
  zone "techcorp.lan" {
      type master;
      file "/etc/bind/db.techcorp.lan";
  };

  // Zona Inversa
  zone "100.168.192.in-addr.arpa" {
      type master;
      file "/etc/bind/db.192.168.100";
  };
  ```

* **Solución Pregunta D2 [RA1]:**  
  - `named-checkconf`: Comprueba los archivos de configuración global (`named.conf`, `named.conf.options`, `named.conf.local`).  
  - `named-checkzone <zona> <archivo>`: Comprueba la sintaxis interna y coherencia del fichero de zona dado.  
  - *3 errores sintácticos habituales:*  
    1. Faltar el punto final en los nombres FQDN (ej. `ns1.techcorp.lan` en lugar de `ns1.techcorp.lan.`), originando duplicación del dominio.  
    2. Olvidar el punto y coma `;` al final de una sentencia de directiva en `named.conf`.  
    3. Errores de formato en la estructura del bloque SOA (desbalanceo de paréntesis o números de serie sin formato adecuado).

---

### SOLUCIONES DEL BLOQUE II: RA2 (DHCP / isc-dhcp-server)

#### Respuestas Test RA2:
* **Pregunta 6: B) En la asignación dinámica la IP se concede por un tiempo limitado (*lease time*), mientras que en la automática la IP se asigna de forma permanente al cliente la primera vez que se conecta.**  
  *Justificación:* La asignación dinámica expira si no se renueva; la automática mantiene la concesión de forma indefinida hasta su liberación explícita.  
* **Pregunta 7: A) DHCPRELEASE**  
  *Justificación:* El cliente envía `DHCPRELEASE` al servidor para informar que renuncia a su concesión antes de tiempo.  
* **Pregunta 8: B) `/etc/default/isc-dhcp-server`**  
  *Justificación:* En este archivo de entorno de Ubuntu se define la variable `INTERFACESv4="enp0s8"`.  
* **Pregunta 9: B) El servidor asigna de manera unificada y automática los parámetros TCP/IP (IP, máscara, gateway, DNS) a todos los clientes de la red.**  
  *Justificación:* Es la función principal del servicio DHCP centralizado.  
* **Pregunta 10: A) BOOTP**  
  *Justificación:* BOOTP (*Bootstrap Protocol*) fue el antecesor directo sobre el que se diseñó la estructura de tramas de DHCP.

#### Solución Preguntas de Desarrollo RA2:

* **Solución Pregunta D3 [RA2]:**  
  1. **DHCPDISCOVER:** Enviado por el **Cliente** hacia el Servidor mediante **Broadcast** (`255.255.255.255`) para localizar servidores DHCP activos.  
  2. **DHCPOFFER:** Enviado por el **Servidor** hacia el Cliente (Unicasting/Broadcasting) ofreciendo una IP, máscara y opciones.  
  3. **DHCPREQUEST:** Enviado por el **Cliente** en **Broadcast** confirmando que acepta la oferta de un servidor específico.  
  4. **DHCPACK:** Enviado por el **Servidor** al Cliente en **Unicast/Broadcast** confirmando la concesión e inicializando los parámetros de red.

* **Solución Pregunta D4 [RA2]:**  
  El *DHCP Failover* permite sincronizar dos servidores DHCP (primario y secundario) para mantener la continuidad del servicio:  
  - **Modo Activo/Pasivo (Conmutación por error):** El servidor primario atiende todas las peticiones de concesión. El secundario permanece a la escucha y sincronizando la base de datos de concesiones; sólo si detecta que el primario se ha caído, asume el control y otorga IPs.  
  - **Modo Activo/Activo (Balanceo de carga):** Ambos servidores atienden peticiones simultáneamente según una proporción fijada (ej. 50%/50%), duplicando la capacidad de respuesta y ofreciendo tolerancia a fallos.

---

### SOLUCIONES DEL BLOQUE III: RA3 (Servidores Web, HTTP/HTTPS, NAT)

#### Respuestas Test RA3:
* **Pregunta 11: B) `GET` recupera el recurso completo junto con sus cabeceras, mientras que `HEAD` solicita únicamente las cabeceras del recurso sin transferir el cuerpo del mensaje.**  
  *Justificación:* `HEAD` se usa para comprobar metadatos (tamaño, tipo MIME, modificaciones) rápidamente sin descargar el contenido.  
* **Pregunta 12: B) `openssl`**  
  *Justificación:* La herramienta de línea de comandos `openssl` permite gestionar certificados y claves.  
* **Pregunta 13: B) En permitir alojar múltiples nombres de dominio sobre una misma dirección IP y puerto, diferenciando el sitio mediante la cabecera HTTP `Host` / `ServerName`.**  
  *Justificación:* El Virtual Hosting basado en nombres optimiza el uso de direcciones IPv4 públicas.  
* **Pregunta 14: B) El Proxy directo atiende peticiones de clientes de una LAN hacia Internet (control/caché), mientras que el Proxy inverso se sitúa delante de servidores web para balancear carga.**  
  *Justificación:* El Forward Proxy representa a los clientes; el Reverse Proxy representa a los servidores de destino.  
* **Pregunta 15: B) `return 301 https://$host$request_uri;`**  
  *Justificación:* En Nginx, la sintaxis optimizada para redirección permanente 301 hacia HTTPS utiliza la instrucción `return`.

#### Solución Preguntas de Desarrollo RA3:

* **Solución Pregunta D5 [RA3]:**  
  *Fichero `/etc/nginx/conf.d/shop.sri.local.conf`:*
  ```nginx
  server {
      listen 80;
      listen [::]:80;
      server_name shop.sri.local www.shop.sri.local;

      return 301 https://$host$request_uri;
  }

  server {
      listen 443 ssl;
      listen [::]:443 ssl;
      server_name shop.sri.local www.shop.sri.local;

      root /var/www/sri.local/shop;
      index index.html index.htm;

      ssl_certificate /etc/ssl/certs/nginx-sri.local.crt;
      ssl_certificate_key /etc/ssl/certs/nginx-sri.local.key;

      ssl_protocols TLSv1.2 TLSv1.3;

      location / {
          try_files $uri $uri/ =404;
      }

      error_log /var/log/nginx/shop.sri.local.error.log;
      access_log /var/log/nginx/shop.sri.local.access.log;
  }
  ```

* **Solución Pregunta D6 [RA3]:**  
  - **Diferencia de arquitectura:** Apache2 es multiproceso/multihilo y utiliza módulos (`mod_ssl`, `mod_rewrite`), mientras que Nginx se basa en una arquitectura asíncrona orientada a eventos, ofreciendo mayor rendimiento con menor consumo de memoria.  
  - **Procedimiento para cambiar de Apache2 a Nginx sin conflictos de puerto:**  
    1. Detener e inhabilitar el servicio Apache2 en el sistema.  
    2. Instalar el paquete Nginx.  
    3. Comprobar la disponibilidad de los puertos 80 y 443 y arrancar Nginx.
