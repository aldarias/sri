---
author: Paco Aldarias
title: "Correo Electrónico"
module: SRI
date: "12/12/2026"
unidad: 5
tema: Correo Electrónico
---

# Correo Electrónico

## 1. Introducción al Servicio de Correo Electrónico

El servicio de correo electrónico (*e-mail*) es uno de los pilares fundamentales en las redes de comunicaciones corporativas e interpersonales. Aunque muchas organizaciones externalizan la mensajería en proveedores cloud, la comprensión y administración de un servidor de correo local resulta crítica para entender la arquitectura cliente-servidor subyacente.

El correo electrónico se caracteriza por ser un servicio **asíncrono**: permite el intercambio de mensajes entre un emisor y uno o varios receptores sin necesidad de que establezcan una conexión previa simultánea. En sus especificaciones originales, el servicio no garantiza de forma nativa ni la entrega inmediata ni la autenticidad absoluta de la identidad del remitente.

## 2. Componentes Fundamentales del Servicio

La arquitectura global del servicio de correo electrónico se compone de los siguientes elementos interconectados:

1. **Mensajes de Correo:** Bloques de información estructurada compuestos por texto plano o enriquecido y posibles archivos adjuntos.
2. **Direcciones y Cuentas de Correo:** Identificadores únicos que relacionan a un usuario con su buzón y su dominio de red.
3. **Servidores de Correo:** Conjunto de elementos hardware y software encargados de almacenar, enrutar y transferir mensajes. Integran los siguientes subsistemas:
   - **MTA (*Mail Transfer Agent*):** Procesos encargados de enviar y retransmitir mensajes entre servidores a través del protocolo SMTP. Pueden actuar como clientes SMTP (al enviar) o como servidores SMTP (al recibir).
   - **MDA (*Mail Delivery Agent*):** Procesos que reciben los mensajes entregados por el MTA local y los depositan físicamente en el buzón (*mailbox*) del destinatario.
   - **Buzón de Correo (*Mailbox*):** Espacio de almacenamiento local o remoto donde se guardan los mensajes recibidos por cada usuario (formatos habituales: `mbox` y `Maildir`).
   - **Servidores POP / IMAP:** Procesos que permiten a los clientes finales acceder de forma remota a sus buzones para consultar y gestionar los correos.
4. **Clientes de Correo o MUA (*Mail User Agent*):** Aplicaciones cliente que permiten redactar y enviar correos mediante SMTP, así como leerlos mediante POP3 o IMAP.
5. **Protocolos de Red:** Conjunto de reglas estandarizadas (SMTP/ESMTP para transferencia; POP3/IMAP para acceso y entrega).

## 3. Cuentas, Direcciones, Alias y Redirecciones

Una dirección de correo electrónico estándar se compone de dos cadenas unidas por el símbolo `@`:

`usuario@dominio.ext`

- **Usuario:** Identificador único de la cuenta en el servidor de correo local.
- **Dominio:** Nombre de dominio del servidor responsable de gestionar los correos de dicho usuario.

### Tipos Especiales de Cuentas

- **Cuentas Redirigidas:** Cuentas sin buzón propio asociado. Todo correo entrante dirigido a estas cuentas se reenvía automáticamente a otra dirección externa o interna.
- **Alias de Correo:** Direcciones alternativas que apuntan a un mismo buzón existente dentro del mismo dominio.

**Utilidades principales de alias y redirecciones:**

- Gestión de múltiples identidades (personal, profesional) bajo un único buzón físico.
- Suscripción a servicios temporales o foros sin exponer la dirección principal.
- Clasificación y filtrado de mensajes entrantes.

## 4. Formato de los Mensajes

Los mensajes de correo electrónico siguen el estándar **IMF (*Internet Mail Format*)**, definido en RFC 5322, y se dividen en tres partes claramente delimitadas:

1. **Cabecera (*Header*):** Conjunto de líneas de texto con metadatos esenciales para el encaminamiento, seguimiento y clasificación del mensaje.
   - `From:` Dirección del remitente.
   - `To:` Destinatario(s) principal(es).
   - `CC:` Destinatario(s) en copia pública (*Carbon Copy*).
   - `BCC / CCO:` Destinatarios en copia oculta (*Blind Carbon Copy*).
   - `Subject:` Asunto del mensaje.
   - `Date:` Fecha y hora exacta de emisión.
   - `Message-ID:` Identificador único asignado al mensaje.
   - `Reply-To:` Dirección especificada para recibir las respuestas.
   - `Received:` Metadato añadido por cada MTA que procesa y reenvía el correo.
   - `Delivered-To:` Dirección real del buzón donde se entregó finalmente el mensaje.
   - `Return-Path:` Indicada por el MTA final para señalar el origen real ante posibles rebotes.
2. **Línea en Blanco:** Separador obligatorio que marca la frontera entre las cabeceras y el cuerpo del mensaje.
3. **Cuerpo del Mensaje (*Body*):** Contenido propiamente dicho. Originalmente limitado a caracteres ASCII de 7 bits. Mediante la extensión **MIME (*Multipurpose Internet Mail Extensions*)** se permite el envío de texto formateado (HTML), imágenes, audio y archivos adjuntos binarios.

## 5. Arquitectura de Servidores en Organizaciones

Para garantizar la escalabilidad, el rendimiento y la seguridad perimetral, las medianas y grandes empresas suelen estructurar sus servidores de correo en una arquitectura jerárquica de dos niveles:

- **Servidores de Primer Nivel (Frontera / DMZ):**
  - Reciben el correo procedente de Internet y reenvían el correo saliente hacia el exterior.
  - Implementan políticas estrictas de seguridad (antispam, antivirus y cortafuegos).
  - Reenvían los mensajes validados hacia los servidores de segundo nivel internos.
- **Servidores de Segundo Nivel (Internos / Intranet):**
  - Proporcionan servicio directo a los usuarios finales.
  - Albergan los buzones de correo y gestionan la autenticación de usuarios.
  - Reciben los mensajes enviados por los clientes y los entregan internamente o los escalan a los servidores de primer nivel para su salida.

## 6. Modelo Cliente/Servidor y Flujo General de Correo

El servicio de correo funciona mediante la interacción coordinada entre clientes (MUA) y servidores (MTA/MDA), siguiendo el modelo cliente-servidor.

### Flujo de Envío y Entrega

1. **Redacción:** El usuario redacta el correo mediante su MUA.
2. **Envío Inicial:** El MUA transmite el mensaje al servidor SMTP local mediante SMTP o ESMTP.
3. **Resolución del Destino:** El MTA de origen consulta los registros DNS **MX (*Mail Exchanger*)** del dominio del destinatario.
4. **Encaminamiento:** El MTA origen establece una conexión SMTP con el MTA destino y le transmite el mensaje.
5. **Recepción Local:** El MTA destino recibe el correo y, si el destinatario pertenece a sus dominios gestionados, el MDA deposita el mensaje en el buzón correspondiente.
6. **Lectura:** El usuario receptor inicia sesión con su MUA y descarga o consulta sus mensajes mediante POP3 o IMAP.

## 7. Integración con el DNS

El servicio DNS es imprescindible para el correcto funcionamiento del correo en Internet. Los servidores MTA consultan los registros tipo **MX** para localizar el servidor de correo autorizado para un dominio concreto.

Ejemplo de zona DNS para el dominio `sri.es`:

```dns
sri.es.        IN MX 10 mail1.asir.es.
sri.es.        IN MX 20 mail2.asir.es.
mail1.asir.es. IN A  193.100.200.221
mail2.asir.es. IN A  193.100.200.222
```

El valor numérico indica la prioridad: el MTA intentará entregar primero el correo en el servidor con el menor valor.

## 8. Protocolo de Transferencia SMTP

**SMTP (*Simple Mail Transfer Protocol*)** opera en la capa de aplicación sobre TCP. De forma predeterminada, utiliza el puerto 25/TCP y emplea comandos basados en texto ASCII.

### Fases de una Sesión SMTP

1. **Establecimiento de la Conexión TCP:** El cliente establece conexión con el puerto 25 del servidor y recibe el código `220`.
2. **Saludo Inicial:** El cliente se identifica con el comando `HELO nombre_dominio`. ESMTP utiliza `EHLO`.
3. **Transferencia del Mensaje:**
   - `MAIL FROM: <remitente@dominio.com>` identifica al emisor.
   - `RCPT TO: <destino@dominio.com>` identifica al receptor.
   - `DATA` inicia la transmisión de las cabeceras y del cuerpo.
   - Un punto `.` aislado en una línea finaliza la transmisión.
4. **Cierre de Conexión:** El cliente envía `QUIT` y el servidor responde con el código `221`.

### ESMTP

**ESMTP (*Extended SMTP*)** amplía SMTP para admitir autenticación, cifrado TLS, tamaños máximos de mensaje y otras extensiones. Mediante `EHLO`, el servidor anuncia las extensiones disponibles, como `AUTH`, `SIZE` y `STARTTLS`.

## 9. Protocolos de Entrega y Acceso a Buzones

Una vez almacenado el correo en el buzón del servidor, el MUA utiliza POP3 o IMAP para consultar los mensajes.

| Característica | POP3 (*Post Office Protocol v3*) | IMAP (*Internet Message Access Protocol*) |
| :--- | :--- | :--- |
| Puerto por defecto | `110/TCP` | `143/TCP` |
| Modo de operación | Principalmente *offline*; descarga y puede eliminar los mensajes del servidor. | *Online* y *offline*; sincroniza el estado entre el servidor y los clientes. |
| Ubicación de los correos | Principalmente en el disco local del cliente. | En el servidor remoto. |
| Gestión de carpetas | Local y no sincronizada con el servidor. | Remota y sincronizada. |
| Acceso parcial | Obliga a descargar el mensaje completo. | Permite descargar solo cabeceras o partes del mensaje. |
| Acceso simultáneo | No está diseñado para varios clientes concurrentes. | Permite el acceso simultáneo desde varios dispositivos. |

## 10. Retransmisión y Servidores Open Relay

Un MTA realiza dos tareas operativas principales:

- **Almacenamiento Local:** Si el destinatario pertenece al dominio gestionado por el servidor, deposita el mensaje en el buzón correspondiente.
- **Retransmisión (*Relay*):** Si el destinatario pertenece a un dominio externo, reenvía el correo a otro MTA.

Un servidor **Open Relay** es un MTA mal configurado que permite a cualquier usuario de Internet retransmitir correos hacia destinos externos sin autenticación ni restricciones. Los *spammers* pueden abusar de estos servidores para enviar correo masivo y ocultar su identidad.

Las consecuencias incluyen la inclusión de la dirección IP del servidor en listas de bloqueo públicas (*Blacklists* o RBL) y el rechazo de correos legítimos. Para evitarlo, el MTA debe exigir autenticación (`SMTP AUTH`) y filtrar las conexiones según direcciones o rangos autorizados.

## 11. Problemática y Vulnerabilidades de los Protocolos Tradicionales

Los protocolos clásicos de correo fueron diseñados en entornos de red basados en la confianza mutua y omitieron mecanismos nativos de seguridad.

### Principales Debilidades

1. **Tráfico en texto plano:** Las credenciales de acceso y el contenido de los correos pueden circular sin cifrar.
2. **Ausencia de autenticación en SMTP:** Cualquier usuario podía conectarse al puerto 25/TCP y enviar correos falsificando la cabecera `From:` (*email spoofing*).
3. **Falta de integridad y confidencialidad:** Los mensajes podían ser interceptados o modificados en tránsito sin que emisor o receptor lo detectaran.

## 12. Autenticación en SMTP

Para evitar el abuso de los MTAs y prevenir el *Open Relay*, se utilizan mecanismos de autenticación:

- **SASL (*Simple Authentication and Security Layer*):** Marco estandarizado que añade soporte para varios métodos de verificación de credenciales.
- **SPA (*Secure Password Authentication*):** Mecanismo propietario de Microsoft basado en un protocolo de desafío/respuesta para evitar transmitir la contraseña en texto claro.
- **SMTP AUTH:** Extensión de ESMTP mediante el comando `AUTH`. Obliga al MUA a autenticarse con usuario y contraseña ante el MTA saliente antes de aceptar y retransmitir el mensaje.

## 13. Transporte Seguro mediante SSL/TLS

Para proteger la confidencialidad e integridad durante el transporte, los protocolos tradicionales pueden encapsularse sobre SSL/TLS:

- **SMTPS (*SMTP Secure*):**
  - Puerto `465/TCP` para TLS implícito.
  - Puerto `587/TCP` para STARTTLS o TLS explícito.
- **POP3S (*POP3 Secure*):** Puerto `995/TCP`.
- **IMAPS (*IMAP Secure*):** Puerto `993/TCP`.

SSL/TLS protege el canal de comunicación, pero no garantiza por sí solo la privacidad del contenido después de que el mensaje llegue a otros servidores o buzones.

## 14. Cifrado y Firma Digital Extremo a Extremo

Para proteger integralmente un mensaje de extremo a extremo se utilizan tecnologías criptográficas sobre el propio correo:

- **PGP (*Pretty Good Privacy*) / GPG (*GNU Privacy Guard*):** Esquema de criptografía de clave pública que permite cifrar el cuerpo del mensaje y firmarlo digitalmente.
- **S/MIME (*Secure/Multipurpose Internet Mail Extensions*):** Estándar basado en certificados digitales emitidos por autoridades de certificación (CA), integrado en muchos clientes MUA.

El cifrado garantiza la confidencialidad; la firma digital aporta autenticidad, integridad y no repudio.

## 15. Gestión del Spam y Filtrado de Contenidos

El **spam** es correo electrónico no deseado, no solicitado y habitualmente enviado de forma masiva con fines publicitarios, engañosos o maliciosos, como *phishing* o distribución de malware.

### Métodos Preventivos

- Concienciación y formación de los usuarios finales.
- Enmascaramiento de las direcciones de correo en sitios web públicos.
- Aplicación de marcos legislativos de protección de datos y sanciones.

### Métodos Correctivos en Servidores

- **Filtros de cabecera y contenido:** Análisis de patrones en las cabeceras IMF y en el cuerpo del mensaje mediante reglas de palabras clave y motores heurísticos.
- **Filtros OCR:** Análisis visual del texto incrustado en imágenes adjuntas.
- **Listas negras públicas (RBL / DNSBL):** Consultas en tiempo real de direcciones IP conocidas por emitir spam.
- **Esquemas de autenticación de dominio:** Implementación de registros DNS como SPF (*Sender Policy Framework*), DKIM (*DomainKeys Identified Mail*) y DMARC.
- **Integración con antivirus:** Escaneo automático de mensajes y adjuntos en busca de código malicioso antes de depositarlos en los buzones.
