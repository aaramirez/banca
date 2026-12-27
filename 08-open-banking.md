---
titulo: "Open banking: el banco que abre sus puertas por APIs"
curso: "Cómo funciona un banco"
posicion: "Capítulo 08 de 24"
url: https://aaramirez.github.io/banca/08-open-banking.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Open banking: el banco que abre sus puertas por APIs

*Patricia quiere ver en una sola app cuánto gasta, aunque sus cuentas estén en el banco. En lugar de darle su clave a esa app, le da un permiso: qué puede leer, por cuánto tiempo, y que puede quitarle cuando quiera.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/08-open-banking.html.

Sábado, 10:15. Patricia instala **Bolsillo Claro**, una app de finanzas personales que promete juntar sus gastos en un gráfico. En la primera pantalla la app pregunta: «¿Con qué banco quieres conectar?». Ella elige Banco Ejemplo. Lo que no pasa es lo que ella teme: Bolsillo Claro nunca le pide la clave de su banco. En cambio, la manda a la app de Banco Ejemplo, donde ella se identifica como siempre, lee una lista de permisos y aprieta «Autorizar».

Esa es la promesa de este capítulo: **compartir datos sin compartir la llave**.

## La idea: los datos del cliente son del cliente

> **Imagínalo así.** Imagina que vas a pedirle a un contador que revise tus extractos. La mala forma es darle tu carné, tu tarjeta y la clave. La buena es firmar una autorización: «este contador puede ver los movimientos de mi cuenta de ahorro durante seis meses», y el banco le entrega solo eso. Si cambias de opinión, rompes la autorización.

El **open banking** (banca abierta) es el conjunto de reglas y **APIs** (*Application Programming Interfaces*, interfaces de programación de aplicaciones, la lista de cosas que un programa puede pedirle a otro) con que un banco deja que **terceros** (*third parties*), con el permiso del cliente, lean sus datos o inicien pagos. La idea de fondo es que los datos financieros pertenecen a la persona, no a la institución que los custodia, y que ella puede llevarlos a donde quiera. El paso siguiente se llama **open finance** (finanzas abiertas): lo mismo para seguros, inversiones, créditos y pensiones.

Antes de las APIs, muchas apps de finanzas pedían la clave del banco y entraban a la banca por internet como si fueran el cliente, copiando lo que veían. Se llama **lectura de pantalla** (*screen scraping*). Funciona, pero la app puede hacer todo lo que hace el cliente, no hay forma de limitarla, y el banco no distingue entre ella y la persona. Las APIs con consentimiento vienen a reemplazar eso.

Dos referencias públicas marcan el camino:

- **PSD2** (*Payment Services Directive 2*, segunda directiva de servicios de pago de la **UE** (Unión Europea), Directiva (UE) 2015/2366): obliga a los bancos a dar acceso a las cuentas a terceros autorizados, con consentimiento del cliente y **autenticación reforzada** (**SCA**, *Strong Customer Authentication*, dos factores distintos). Se aplica desde enero de 2018, y sus reglas técnicas de autenticación desde septiembre de 2019. En 2023 la Comisión Europea propuso reemplazarla con una **PSD3** (tercera directiva de servicios de pago) y un **PSR** (*Payment Services Regulation*, reglamento de servicios de pago). A fines de 2026, el Parlamento Europeo había aprobado la PSD3 en segunda lectura (15 de diciembre), pendiente del Consejo, y el PSR estaba firmado (16 de diciembre), pendiente de publicación en el Diario Oficial de la UE: revisa su estado antes de citarlos.
- **Open Finance Brasil**: el ecosistema que regula el Banco Central de Brasil. Empezó en 2021 como Open Banking y después se amplió a otros productos financieros. Publica sus APIs y su especificación para que cualquiera las lea.

Cada país decide si es obligatorio, voluntario o una mezcla, y quién puede participar.

*Diagrama: **Quién es quién.** El cliente (Patricia) autoriza. El tercero (Bolsillo Claro) pide. Entre ambos y el banco está la pasarela de APIs, la única puerta. Detrás, los sistemas que ya conoces: core, tarjetas y pagos. Arriba, el regulador y el directorio dicen quién puede participar.* ([ver el diagrama](https://aaramirez.github.io/banca/08-open-banking.html#08-diagrama-1))

## Leer cuentas e iniciar pagos: los dos servicios clásicos

PSD2 ordenó dos oficios que hoy se usan en muchos países:

- **Proveedor de información de cuentas** (**AISP**, *Account Information Service Provider*): **lee**. Junta saldos y movimientos de varios bancos en una pantalla, arma presupuestos o, con permiso, evalúa la capacidad de pago para un crédito.
- **Proveedor de iniciación de pagos** (**PISP**, *Payment Initiation Service Provider*): **ordena un pago** desde la cuenta del cliente. No toca el dinero: le pide al banco que lo mueva. Es el que usa un comercio que ofrece «paga desde tu banco» sin tarjeta.

El banco que guarda las cuentas se llama en PSD2 **proveedor de servicios de pago gestor de cuentas** (**ASPSP**, *Account Servicing Payment Service Provider*); en Brasil, institución **transmisora** de datos (quien pide es la **receptora**).

Para el banco, las mismas APIs abren un negocio: la **banca como plataforma** (*banking as a platform*). En lugar de ofrecer todo en su app, deja que **fintech** (empresas de tecnología financiera) y aliados armen productos encima: una tienda que ofrece cuotas, una app de nómina que adelanta sueldo, un **ERP** (*Enterprise Resource Planning*, el sistema de gestión de la empresa) que concilia solo. Banco Ejemplo cobra, gana clientes o cumple la ley, según el caso.

## La pasarela de APIs (*API gateway*)

Un banco no le abre el core a internet. Pone delante una **pasarela de APIs** (*API gateway*), el único punto donde llegan las llamadas de afuera. Hace, para cada una:

1. **Autenticar** al tercero con su certificado (la sección de abajo).
2. **Comprobar el permiso**: que el **token** (el pase de acceso) esté vigente, que corresponda a ese cliente y que incluya lo que pide.
3. **Limitar el uso** (*rate limiting*): no más de tantas llamadas por minuto, para que un tercero con un error no tumbe el servicio.
4. **Manejar versiones** (*versioning*): la versión 2 de «cuentas» convive con la 3 mientras los terceros se actualizan.
5. **Registrar cada llamada**: quién, qué, cuándo, con qué consentimiento. Es la prueba ante un reclamo.
6. **Pasar la petición** a los sistemas internos por la capa de integración ([capítulo anterior](https://aaramirez.github.io/banca/07-integracion.html)) y devolver la respuesta, filtrada a lo permitido.

Las pasarelas del mercado (Apigee, Kong, la de Amazon Web Services, Azure API Management, entre otras) traen estas funciones; la diferencia está en las reglas que cada banco configura.

*Diagrama: **Lo que revisa la pasarela.** La llamada de Bolsillo Claro pasa por cinco controles en fila antes de llegar al core. Si uno falla, la pasarela responde con un código de error de **HTTP** (*HyperText Transfer Protocol*, el protocolo de la web) y la petición no entra: certificado no válido (rechazo en la conexión), token vencido o revocado (401), permiso que no incluye lo pedido (403) o demasiadas llamadas (429).* ([ver el diagrama](https://aaramirez.github.io/banca/08-open-banking.html#08-diagrama-2))

## El consentimiento: qué, a quién, por cuánto tiempo y cómo se revoca

El **consentimiento** (*consent*) es el corazón del sistema. No es un «acepto» al final de un texto largo: es un registro con datos que la máquina puede leer:

- **A quién**: el tercero, identificado.
- **Qué**: una lista de **permisos** concretos, por ejemplo «ver cuentas» y «ver saldos», pero no «iniciar pagos».
- **De qué**: cuáles cuentas.
- **Hasta cuándo**: una fecha de vencimiento, o la indicación de que no tiene una.
- **En qué estado está**.

En la especificación de Open Finance Brasil el consentimiento nace en `AWAITING_AUTHORISATION` (esperando autorización), pasa a `AUTHORISED` solo después de que el cliente se autentica y confirma en su banco, y pasa a `REJECTED` si se rechaza, se revoca, vence o el cliente no confirma a tiempo (la especificación vigente da 60 minutos). Los permisos tienen nombres como `ACCOUNTS_READ`, `ACCOUNTS_BALANCES_READ` o `CREDIT_CARDS_ACCOUNTS_READ`, y el vencimiento es una fecha y hora en **UTC** (*Coordinated Universal Time*, tiempo universal coordinado), en el campo `expirationDateTime`; si el plazo es indefinido, el campo no se envía.

El cliente debe poder ver sus consentimientos vigentes y revocarlos tanto en la app del tercero como en la de su banco. Al revocarlo, **los tokens dejan de servir**: la siguiente llamada se rechaza, aunque el tercero haya guardado una copia de los datos anteriores (para eso están las reglas de protección de datos y los contratos).

*Diagrama: **La vida de un consentimiento.** Nace pendiente de autorización. Si Patricia confirma en su banco, queda autorizado. De ahí pasa a `REJECTED`, y el motivo dice por qué: ella lo revoca, vence la fecha (`CONSENT_MAX_DATE_REACHED`) o el banco lo corta por seguridad (`INTERNAL_SECURITY_REASON`). Si no confirma a tiempo, también termina en `REJECTED`.* ([ver el diagrama](https://aaramirez.github.io/banca/08-open-banking.html#08-diagrama-3))

## OAuth 2.0 y OpenID Connect: el permiso sin entregar la clave

**OAuth 2.0** (**RFC** 6749, *Request for Comments*, así se llaman las normas de Internet) es el estándar para **delegar acceso**: una app recibe un pase limitado sin conocer la clave. **OpenID Connect** (**OIDC**) es una capa encima que además dice **quién** se autenticó, con un **token de identidad** (*ID token*).

El flujo recomendado, con **código de autorización** (*authorization code*) y **PKCE** (*Proof Key for Code Exchange*, prueba de clave para el canje del código, [RFC 7636](https://www.rfc-editor.org/rfc/rfc7636)), es este baile:

1. Bolsillo Claro crea un secreto de un solo uso y calcula su huella (*code challenge*).
2. Manda el navegador de Patricia al banco con la huella y los permisos pedidos.
3. **Patricia se autentica en el banco**, no en la app, y elige qué compartir.
4. El banco la devuelve a la app con un **código** de corta vida.
5. La app canjea el código por los tokens, presentando el secreto original: quien robe el código no puede canjearlo sin ese secreto.
6. Recibe un **token de acceso** (*access token*, de corta duración) y, si el consentimiento lo permite, un **token de renovación** (*refresh token*).
7. Con el token de acceso llama a las APIs.

La app nunca ve la clave de Patricia. El banco sí ve quién pide, qué pide y cuándo.

*Diagrama: **El baile de OAuth con PKCE.** Los tres participantes son Patricia, Bolsillo Claro y Banco Ejemplo (servidor de autorización y APIs). Las flechas numeradas siguen los siete pasos de la lista: la clave solo viaja entre Patricia y su banco.* ([ver el diagrama](https://aaramirez.github.io/banca/08-open-banking.html#08-diagrama-4))

En el mundo financiero se usa un perfil más estricto de OAuth llamado **FAPI** (*Financial-grade API*, hoy FAPI 2.0, de la OpenID Foundation), que exige entre otras cosas tokens atados al que los pidió y peticiones de autorización enviadas por canal seguro. El **[RFC 9700](https://www.rfc-editor.org/rfc/rfc9700)** recoge las buenas prácticas actuales de seguridad de OAuth.

Recorre el flujo tú mismo, incluida la revocación.

> **Laboratorio interactivo: Flujo de consentimiento**
>
> Conecta la cuenta de Patricia con Bolsillo Claro: elige qué permisos compartir y por cuánto tiempo, avanza paso a paso por el baile de OAuth, pide datos y después revoca. Antes de cada petición, apuesta si el banco la va a aceptar.
>
> Se usa en la página: https://aaramirez.github.io/banca/08-open-banking.html#08-lab-1

## Certificados de los terceros, directorio de participantes y TLS mutuo

El cliente prueba quién es con su clave y su celular. ¿Y la app? Con **certificados digitales** (*digital certificates*): archivos firmados por una autoridad de confianza que dicen «esta clave pública pertenece a esta empresa» (qué es una firma está en [Firmas digitales](https://aaramirez.github.io/criptografia/09-firmas-digitales.html)).

La conexión con la pasarela usa **TLS mutuo** (**mTLS**, *mutual Transport Layer Security*): en una web normal solo el servidor muestra certificado; aquí **los dos** lo muestran y se verifican antes de enviar un solo dato. Además, los tokens pueden quedar atados al certificado del tercero ([RFC 8705](https://www.rfc-editor.org/rfc/rfc8705)), así un token robado no sirve sin la clave privada correspondiente. El funcionamiento de TLS está en [TLS 1.3](https://aaramirez.github.io/criptografia/10-tls-13.html).

El **directorio de participantes** (*participant directory*) es la lista oficial de quién está autorizado, con qué papeles y con qué certificados. En Brasil existe uno central; en Europa los terceros usan certificados cualificados bajo el reglamento **eIDAS** (*electronic IDentification, Authentication and trust Services*, identificación electrónica, autenticación y servicios de confianza) y los bancos consultan los registros de las autoridades nacionales. Si una empresa pierde su autorización, sale del directorio y sus llamadas empiezan a rechazarse.

*Diagrama: **Dos identidades, dos pruebas.** El tercero demuestra quién es con su certificado (mTLS, verificado contra el directorio); el cliente demuestra quién es en el banco con sus factores. Solo cuando las dos pruebas y el consentimiento coinciden se entrega el dato.* ([ver el diagrama](https://aaramirez.github.io/banca/08-open-banking.html#08-diagrama-5))

> **Laboratorio interactivo: Mapa de participantes**
>
> Arrastra (o toca) a un participante sobre Banco Ejemplo, elige qué dato quiere pedir y si tiene un certificado válido, y mira si la pasarela lo deja pasar, con qué certificado y por qué.
>
> Se usa en la página: https://aaramirez.github.io/banca/08-open-banking.html#08-lab-2

## Riesgos: APIs expuestas, fraude por terceros y quién responde

Abrir puertas trae riesgos nuevos, y todos tienen un control conocido:

| Riesgo | Cómo se presenta | Control habitual |
|---|---|---|
| Permiso de más (*broken object level authorization*) | Un token pide la cuenta de otro cliente cambiando un número | Verificar en cada llamada que el recurso es de quien consintió |
| Token robado | Se filtra en un registro o en el celular | Vida corta, atado al certificado, revocable |
| Tercero falso | Una app que imita a una conocida | Directorio, mTLS, revisión de marcas y alertas |
| Engaño al cliente | Le piden autorizar algo que no entiende | Pantalla clara en el banco, con nombre y permisos |
| Saturación | Un tercero pide miles de veces | Límites de uso y cortes |

La organización **OWASP** (*Open Worldwide Application Security Project*, proyecto abierto mundial de seguridad de aplicaciones) publica una lista de los diez riesgos principales de las APIs, con la autorización a nivel de objeto en primer lugar.

¿**Quién responde** si algo sale mal? Depende de la ley de cada país. En la lógica de PSD2, ante una operación no autorizada el banco que guarda la cuenta devuelve primero el dinero al cliente y después reclama al tercero si la falla fue de este. La regla práctica para el diseño: cada llamada deja rastro suficiente (quién, con qué consentimiento, a qué hora) para saber de quién fue el error.

### Práctica (en el navegador): Lee el consentimiento de Open Finance Brasil

Vas a abrir la especificación pública de la API de consentimientos en el visor de OpenAPI, sin registro. Entra a [editor.swagger.io](https://editor.swagger.io/) (cierra el anuncio y el aviso de cookies si aparecen), abre el menú *File*, elige *Import URL* y pega esta dirección (es la versión 3.3.1; si hay una más nueva, está en el repositorio público `OpenBanking-Brasil/openapi`).

```
https://raw.githubusercontent.com/OpenBanking-Brasil/openapi/main/swagger-apis/consents/3.3.1.yml
```

1. En el panel de la derecha, busca las operaciones de `/consents`. ¿Cuál crea, cuál consulta y cuál borra?
2. Abre `POST /consents` y mira la lista de `permissions`. Ubica los de cuentas y los de tarjetas de crédito.
3. Busca `expirationDateTime` y lee su descripción.

**Qué observar:** la creación pide una lista de permisos y, si hay plazo, una fecha y hora en UTC (formato `AAAA-MM-DDThh:mm:ssZ`); sin plazo, el campo no se envía. El texto de la especificación (en portugués) explica que un consentimiento nuevo queda `AWAITING_AUTHORISATION` y que solo pasa a `AUTHORISED` cuando el cliente confirma en su banco.

Este capítulo cuenta la idea y sus piezas. El diseño de las APIs, los portales para desarrolladores y la experiencia de los canales abiertos están en [Banca digital y omnicanal](https://aaramirez.github.io/banca-digital/temario.html).

> **En la práctica.** Cuando un área quiera compartir un dato con una empresa aliada, no preguntes solo «¿se puede conectar?». Pregunta: ¿qué permiso dio el cliente, por cuánto tiempo, dónde lo revoca y cómo se prueba después quién pidió qué? Si la respuesta es «nos comparten un usuario y una clave», no es banca abierta.

**Lo que te llevas:** el dato se comparte solo por una API controlada y con consentimiento explícito, revocable y registrado.

### Pruébate

- **¿Qué diferencia hay entre la lectura de pantalla y una API con consentimiento?**
  Respuesta: En la lectura de pantalla la app usa la clave del cliente y puede hacer todo lo que él; con la API recibe un permiso limitado, sin la clave, revocable y registrado.
- **¿Qué hace un AISP y qué hace un PISP?**
  Respuesta: El AISP lee datos de cuentas; el PISP inicia un pago desde la cuenta del cliente sin tener el dinero en ningún momento.
- **¿Qué datos describen un consentimiento?**
  Respuesta: A quién se autoriza, qué permisos, sobre qué cuentas, hasta cuándo y en qué estado está.
- **¿Para qué sirve PKCE?**
  Respuesta: Para que un código de autorización robado no sirva: hay que presentar el secreto original al canjearlo.
- **¿Qué agrega el TLS mutuo al TLS normal?**
  Respuesta: Que el tercero también presenta un certificado, no solo el servidor.
- **Patricia revoca el permiso. ¿Qué pasa con la siguiente llamada de la app?**
  Respuesta: Se rechaza: el token deja de servir. Los datos que la app ya copió siguen sujetos a las reglas de protección de datos.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Cuando la pasarela responde 429 (demasiadas llamadas), ¿cómo sabe el tercero cuándo puede volver a intentar?
   Pista: busca los encabezados HTTP que acompañan al código 429.
2. ¿Tiene tu país una norma de banca o finanzas abiertas, y es obligatoria o voluntaria?
   Pista: busca en el sitio del regulador bancario «finanzas abiertas».
3. ¿Qué exige el reglamento eIDAS para que un certificado sea «cualificado»?
   Pista: busca «qualified certificate eIDAS PSD2».
4. ¿Qué es el riesgo de «confused deputy» y cómo se relaciona con los permisos delegados?
   Pista: busca «confused deputy problem OAuth».

### Para saber más

- [RFC 6749: el marco de autorización OAuth 2.0 (inglés)](https://www.rfc-editor.org/rfc/rfc6749) · norma
- [RFC 7636: PKCE (inglés)](https://www.rfc-editor.org/rfc/rfc7636) · norma
- [RFC 9700: buenas prácticas de seguridad para OAuth 2.0 (inglés)](https://www.rfc-editor.org/rfc/rfc9700) · norma
- [OpenID Connect Core 1.0 (inglés)](https://openid.net/specs/openid-connect-core-1_0.html) · norma
- [FAPI 2.0 Security Profile (inglés)](https://openid.net/specs/fapi-security-profile-2_0-final.html) · norma
- [OWASP API Security Top 10, edición 2023 (inglés)](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) · referencia
- [Open Finance Brasil: repositorio de APIs (portugués)](https://github.com/OpenBanking-Brasil/openapi) · referencia
