---
titulo: "Banca en línea y app: la sucursal en el bolsillo"
curso: "Cómo funciona un banco"
posicion: "Capítulo 09 de 24"
url: https://aaramirez.github.io/banca/09-banca-en-linea-y-app.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Banca en línea y app: la sucursal en el bolsillo

*Patricia estrena celular un sábado. Para ella son dos minutos; para el banco es el momento más peligroso: alguien que se hace pasar por ella querría exactamente lo mismo. Así está hecha la app y así decide cuánto pedirte para creer que eres tú.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/09-banca-en-linea-y-app.html.

Sábado 15 de mayo de 2027. Patricia saca de la caja un teléfono nuevo, instala la app de Banco Ejemplo e intenta entrar. Antes podía hacerlo con una mirada. Ahora la app le pide su documento, una foto, una prueba de que no es una foto de otra persona, una aprobación desde el teléfono viejo y, al terminar, le avisa que durante unas horas algunas operaciones tendrán un tope. Le parece exagerado. No sabe que, pocas semanas antes, el domingo del robo, a las 23:05 alguien llamó al banco haciéndose pasar por ella para cambiar el celular registrado en su cuenta, y la aprobación en la app lo frenó.

La app es la sucursal que Patricia lleva en el bolsillo. Este capítulo la abre por dentro.

## Del mostrador al celular: los canales y lo que cuesta cada operación

> **Imagínalo así.** El banco es como un restaurante que empezó atendiendo solo en el salón. Luego puso ventanilla para llevar, después teléfono y al final una app de pedidos. La cocina es la misma; lo que cambia es cuánta gente hace falta para atender cada pedido y cuánto puede equivocarse cada uno.

Durante siglos el canal fue la oficina. El **cajero automático** (**ATM**, *Automated Teller Machine*) sacó el efectivo del mostrador desde finales de los años sesenta; después llegaron la banca por teléfono y, desde los noventa, la **banca por internet** (*online banking*); con los teléfonos inteligentes, la **banca móvil** (*mobile banking*). Ningún canal reemplazó del todo al anterior: conviven, y el cliente salta de uno a otro.

La razón de empujar lo digital es el costo por operación. Cada banco calcula el suyo; estos son **valores simulados de Banco Ejemplo**, solo para ver el orden de magnitud.

| Canal | Costo por consulta o pago simple (simulado) | Qué la hace cara |
|---|---|---|
| Oficina | 4,00 | Personas, local y fila |
| Centro de llamadas, con agente | 2,00 | Minutos de agente |
| Cajero automático | 0,60 | Equipo, efectivo y traslado de valores |
| Menú de voz (**IVR**, *Interactive Voice Response*) | 0,30 | Plataforma telefónica |
| App o banca por internet | 0,05 | Servidores, ya pagados casi todos |

Banco Ejemplo tiene 800 mil clientes, 40 oficinas, 220 cajeros y 480 mil usuarios activos de la app (60 %). El ahorro no es automático: si la app falla, las filas vuelven a la oficina y las llamadas al centro de contacto.

*Diagrama: **Cinco canales, del más caro al más barato.** Las barras muestran el costo simulado por operación en Banco Ejemplo. La escala va de la oficina a la app: una operación en la oficina cuesta lo mismo que ochenta en la app.* ([ver el diagrama](https://aaramirez.github.io/banca/09-banca-en-linea-y-app.html#09-diagrama-1))

## La arquitectura: la app, la capa de canales y el *backend* para el *frontend*

La app y la web son la parte visible, el **frontend** (lo que corre en tu aparato). Todo lo que importa ocurre atrás, en el **backend** (los servidores del banco). Entre ambos está la **capa de canales** (*channel layer*), que sabe de sesiones, dispositivos y límites, y los servicios del banco que ya conoces: el **core** (*core banking system*, el sistema central que lleva las cuentas y los saldos), tarjetas, pagos y fraude.

Si la app llamara directo a cada sistema, tendría que conocer veinte contratos, hacer veinte idas y vueltas sobre una red móvil lenta y actualizarse cada vez que cambia uno. Para eso se usa el **BFF** (*Backend for Frontend*, *backend* para el *frontend*): un servidor intermedio hecho **a la medida de cada canal**. La app le pide «dame la pantalla de inicio» y el BFF llama a cinco servicios, junta lo que necesita y devuelve una sola respuesta, con el formato justo para el celular. La web puede tener su BFF propio, con más datos.

La pantalla de inicio de la app de Patricia junta:

1. **Perfil** (saludo y preferencias).
2. **Cuentas y saldos** (core).
3. **Tarjetas** (Procesadora Ejemplo).
4. **Movimientos recientes** (core y tarjetas).
5. **Ofertas y avisos** (comercial y notificaciones).

*Diagrama: **De la app a los sistemas.** La app del celular y la web hablan con su propio BFF. Detrás, la capa de canales maneja sesión, dispositivo y límites, y los servicios del banco (perfil, cuentas, tarjetas, pagos, fraude) hablan con el core y el procesador. Los canales nunca hablan directo con el core.* ([ver el diagrama](https://aaramirez.github.io/banca/09-banca-en-linea-y-app.html#09-diagrama-2))

> **Laboratorio interactivo: Una pantalla, cinco llamadas**
>
> Abre el inicio de la app y mira qué servicios consulta el BFF, en qué orden y cuánto tarda cada uno. Luego apaga un servicio y apuesta, antes de abrir, qué verá Patricia.
>
> Se usa en la página: https://aaramirez.github.io/banca/09-banca-en-linea-y-app.html#09-lab-2

No todas valen lo mismo. Si fallan las ofertas, se muestra la pantalla sin ellas; si falla el saldo, hay que decirlo con claridad y nunca mostrar un número viejo como si fuera actual. Eso se llama **degradación controlada** (*graceful degradation*). El BFF además pone **tiempos de espera**: cada llamada tiene un máximo y no puede colgar la pantalla entera.

## Autenticación fuerte: algo que sabes, que tienes y que eres

**Autenticar** (*authentication*) es comprobar que quien pide es quien dice ser. Los factores se agrupan en tres familias:

- **Algo que sabes** (*knowledge*): la clave o el **PIN** (*Personal Identification Number*, número de identificación personal).
- **Algo que tienes** (*possession*): el celular registrado, una tarjeta, una llave física.
- **Algo que eres** (*inherence*): la huella, el rostro.

La **autenticación fuerte** o **de dos factores** (**MFA**, *Multi-Factor Authentication*) exige dos de familias distintas. Dos claves son dos cosas que sabes: no cuentan como dos factores.

| Método | Cómo funciona | Punto débil |
|---|---|---|
| Clave de un solo uso por **SMS** (*Short Message Service*, mensaje de texto) | El banco manda un código al número | Se puede redirigir el número o engañar para que lo dicten |
| Clave de un solo uso generada (**OTP**, *One-Time Password*, **TOTP**, *Time-based One-Time Password*, en la variante por tiempo) | El celular calcula un código que cambia cada 30 segundos | Se puede pedir por engaño (*phishing*) |
| Aprobación por notificación (*push approval*) | La app pregunta «¿eres tú?» con los datos de la operación | Cansancio de tocar «sí» si se envían muchas |
| **Llaves de acceso** (*passkeys*) | Un par de claves guardado en el aparato firma un desafío del banco | Recuperar el acceso si se pierden los aparatos |

Las llaves de acceso usan el estándar **WebAuthn**, del **W3C** (*World Wide Web Consortium*, el organismo que estandariza la web), que forma parte de **FIDO2** (*Fast IDentity Online*, identidad rápida en línea), de la **FIDO Alliance**: WebAuthn más **CTAP** (*Client to Authenticator Protocol*, protocolo entre el navegador y el autenticador). El banco guarda solo la clave **pública**; la privada no sale del aparato (o de la nube de llaves del usuario, cifrada). Además la llave está atada al sitio web que la creó, así que una página falsa no puede usarla: por eso resiste el *phishing*. El **NIST** (*National Institute of Standards and Technology*, instituto de normas de Estados Unidos) clasifica el envío de códigos por la red telefónica como un autenticador **restringido** en su guía **SP** 800-63B-4 (*Special Publication*, publicación especial): se puede usar, pero avisando los riesgos y ofreciendo otra opción.

> **Laboratorio interactivo: Qué factor pide cada caso**
>
> Pide un saldo, una transferencia a un tercero nuevo y un cambio de clave, desde un celular conocido y desde uno nuevo. Antes de cada pedido, apuesta qué factores te va a exigir.
>
> Se usa en la página: https://aaramirez.github.io/banca/09-banca-en-linea-y-app.html#09-lab-1

Lo que casi todos los bancos hacen es **ajustar la prueba al riesgo** (*risk-based* o *step-up authentication*): ver el saldo pide poco; transferir a una persona nueva pide más; cambiar la clave o el celular pide lo máximo. También pesa el contexto: un aparato desconocido, un país nuevo, una hora rara.

*Diagrama: **La prueba sube con el riesgo.** Tres escalones: consultar (basta desbloquear la app en un celular conocido), mover dinero a alguien nuevo (biometría más aprobación de la operación), cambiar la clave o el celular (dos factores más revisión de identidad y espera). La altura del escalón es lo que se le pide a Patricia.* ([ver el diagrama](https://aaramirez.github.io/banca/09-banca-en-linea-y-app.html#09-diagrama-3))

### Práctica (en la terminal): Genera un código de un solo uso como lo hace tu celular

Con Python y solo su biblioteca estándar vas a calcular un código **TOTP** (**RFC** 6238; un **RFC**, *Request for Comments*, es un documento de norma de Internet) y compararlo con el ejemplo oficial. Guarda este programa como `totp.py`.

```
import hmac, struct, hashlib, time

def totp(secreto, t, digitos=8, paso=30):
    contador = struct.pack(">Q", t // paso)
    mac = hmac.new(secreto, contador, hashlib.sha1).digest()
    i = mac[-1] & 0x0F
    numero = struct.unpack(">I", mac[i:i + 4])[0] & 0x7FFFFFFF
    return str(numero % 10 ** digitos).zfill(digitos)

clave = b"12345678901234567890"
print("prueba del RFC :", totp(clave, 59))
print("ahora          :", totp(clave, int(time.time()), 6))
```

```
# Windows
python totp.py

# macOS y Linux
python3 totp.py
```

1. Ejecútalo: la primera línea debe coincidir con el vector del anexo B del [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238) para el segundo 59 (`94287082`).
2. Ejecútalo varias veces en un minuto y mira cuándo cambia el segundo código.

**Qué observar:** el secreto no viaja en cada uso: cada lado calcula el código por separado, con ese secreto y la hora, y el banco compara el que escribes. Cambia cada 30 segundos, y eso es lo que limita el daño si alguien lo ve. El secreto de este ejemplo es público: nunca uses uno de verdad en un archivo de prueba.

## Biometría del celular: por qué el banco nunca recibe tu cara

Cuando Patricia «entra con el rostro», su foto no viaja al banco. El celular compara lo que ve la cámara con una **plantilla** (*biometric template*) guardada en una zona protegida de su procesador (en los iPhone, el *Secure Enclave*; en Android, un entorno de ejecución seguro). Si coincide, el celular **desbloquea una clave** que sí sirve para firmar, y lo que llega al banco es la firma, no la cara. Apple documenta que esos datos no salen del aparato ni van en los respaldos.

*Diagrama: **El rostro abre la llave; la llave firma.** El banco manda un desafío. El celular compara el rostro contra la plantilla local, desbloquea la clave privada, firma el desafío y devuelve la firma. El banco la comprueba con la clave pública que guardó al enrolar. En ningún mensaje hay una imagen de la cara.* ([ver el diagrama](https://aaramirez.github.io/banca/09-banca-en-linea-y-app.html#09-diagrama-4))

Dos cosas que conviene distinguir. La biometría del celular confirma que quien sostiene el aparato es alguien enrolado **en ese aparato**, no que sea la persona que abrió la cuenta: si Patricia deja que su hermano registre su huella, él podría abrir su app, salvo que la app invalide la clave al añadirse una huella. Por eso, al enrolar un celular, el banco verifica la identidad de otra manera: con una **prueba de vida** (*liveness detection*), que detecta que hay una persona real presente y no una foto ni un video, y con la **verificación facial** (*face matching*), que compara esa cara con la foto del documento, con sus propias reglas de datos (capítulo [Clientes y cuentas](https://aaramirez.github.io/banca/03-clientes-y-cuentas.html)). Y la biometría no se puede cambiar como una clave si se filtra, por eso la que usa el celular no se centraliza.

## Sesiones, tokens y el dispositivo de confianza

Si la app pidiera el rostro en cada pantalla, nadie la usaría. Al identificarte, el banco crea una **sesión** (*session*) y la representa con un **token** (un pase firmado) de vida corta. Con él se hacen las consultas. Cuando vence, se renueva en silencio con otro token de vida más larga, guardado cifrado en el celular, siempre que el aparato sea el mismo.

El **dispositivo de confianza** (*trusted device*) es un celular que el banco ya conoce: tiene registrada la clave que se creó al enrolarlo y algunas señales de su estado (si está manipulado, por ejemplo). Desde él, las consultas piden poco; desde uno nuevo, casi todo. La app pide el rostro «a veces» por eso: cuando la sesión venció, cuando lleva un rato sin uso, o cuando la operación lo merece.

Las sesiones también se cierran solas por inactividad y se pueden cerrar todas desde otro aparato. Los ataques a sesiones están en [Autenticación y sesiones](https://aaramirez.github.io/seguridad-informatica/08-autenticacion-y-sesiones.html).

## El enrolamiento del celular y el robo de SIM

**Enrolar** (*device enrollment* o *binding*) es vincular un celular concreto a Patricia: la app crea un par de claves dentro del aparato y el banco guarda la pública junto con su ficha. A partir de ahí el número de teléfono es un dato de contacto, no la prueba de identidad.

Esa distinción es la defensa contra el **robo de SIM** (*SIM swap*): el estafador convence o soborna a alguien de la operadora para pasar el número de la víctima a una tarjeta **SIM** (*Subscriber Identity Module*, el chip que identifica la línea en el teléfono) suya (por eso el mismo riesgo aparece en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/07-segundo-factor-y-llaves-de-acceso.html)). Desde ese momento recibe sus llamadas y SMS.

> **Laboratorio interactivo: Cambio de teléfono**
>
> Recorre el reenrolamiento de Patricia y después intenta lo mismo como un estafador que duplicó su SIM. Cambia qué controles tiene el banco y mira cuándo el estafador entra.
>
> Se usa en la página: https://aaramirez.github.io/banca/09-banca-en-linea-y-app.html#09-lab-3

Si el banco confiara en el SMS para cambiar de teléfono, ahí se acaba todo. Con enrolamiento fuerte, el SMS no alcanza: hace falta además una prueba de identidad y, mejor, la aprobación del aparato anterior.

El reenrolamiento honesto de Patricia combina señales:

1. Documento y prueba de vida, comparados con los del alta.
2. Aprobación desde el celular viejo, si lo tiene.
3. Consulta a la operadora si el número cambió de SIM hace poco, donde esa consulta existe.
4. Una **espera** antes de permitir operaciones grandes o cambiar más datos.
5. Un aviso al aparato y correo anteriores: «se registró un teléfono nuevo, si no fuiste tú, avísanos».

Es lo que pasó la noche del robo: a las 23:05, quien encontró la cartera llamó al centro de contacto haciéndose pasar por Patricia para cambiar el celular registrado, y el cambio exigía aprobarlo en la app de su teléfono, que ella todavía tenía. La historia de esa llamada, con el agente Gabriel, está en [Seguridad, cumplimiento y continuidad](https://aaramirez.github.io/call-center/13-seguridad-cumplimiento-y-continuidad.html), de Cómo funciona un call center.

*Diagrama: **Cambiar de celular, con y sin trampa.** Arriba, Patricia: documento, prueba de vida y aprobación desde el teléfono anterior; el nuevo queda enrolado y empieza con un tope. Abajo, el estafador con el SIM duplicado: recibe el SMS, pero su cara no coincide con la del documento ni tiene el teléfono anterior, así que se rechaza y Patricia recibe un aviso.* ([ver el diagrama](https://aaramirez.github.io/banca/09-banca-en-linea-y-app.html#09-diagrama-5))

### Práctica (en el navegador): Crea una llave de acceso de prueba, sin usar tu huella

En Chrome o Edge puedes crear una llave de acceso de prueba con un autenticador virtual, sin registro y sin usar tu huella.

1. Abre [webauthn.io](https://webauthn.io/) y las herramientas de desarrollador (F12).
2. En el menú de las herramientas elige *More tools* (Más herramientas) y *WebAuthn*. Activa *Enable virtual authenticator environment* y agrega un autenticador (protocolo `ctap2`, transporte `internal`).
3. Escribe un nombre inventado en la página y pulsa *Register*; luego *Authenticate*.
4. Mira la tabla de credenciales del panel *WebAuthn* después de cada paso.

**Qué observar:** al registrar aparece una credencial atada al sitio `webauthn.io`, con su identificador y su contador de firmas, que sube al autenticar. El sitio recibió la clave pública; la privada quedó en el autenticador. Al terminar, desactiva el entorno virtual: la credencial desaparece.

## Notificaciones: de seguridad, transaccionales y de venta

El banco avisa por tres canales: **notificación push** (*push notification*, que llega a la app a través de los servicios de Apple (**APNs**, *Apple Push Notification service*) o de Google (**FCM**, *Firebase Cloud Messaging*)), **SMS** y **correo**. Los avisos son de tres tipos, y mezclarlos es un error:

| Tipo | Ejemplo | Regla de diseño |
|---|---|---|
| **De seguridad** | «Nuevo celular registrado», «intento de ingreso» | No se pueden apagar y llegan por más de un canal |
| **Transaccional** | «Compra de 86,40 en Supermercados La Plaza» | Al instante, con monto, comercio y hora |
| **De venta** | «Tienes un crédito preaprobado» | Con permiso y fácil de apagar |

Una notificación no es la prueba de nada: se puede imitar. El mensaje de seguridad nunca pide claves ni trae enlaces a formularios; invita a abrir la app. Patricia sabe que su banco nunca le pedirá la clave por SMS, y eso vale más que cualquier filtro. Que el aviso llegue tarde o no llegue no puede detener el pago: sale por una cola, como vimos en [Integración](https://aaramirez.github.io/banca/07-integracion.html).

## Disponibilidad y versiones: el banco que no puede cerrar los domingos

La app no tiene horario. Sin embargo, Banco Ejemplo cierra el día en su core de 23:30 a 03:30 (capítulo [El core bancario](https://aaramirez.github.io/banca/06-core-bancario.html)). Para que la app siga, los bancos separan lo que necesita el core de lo que puede atenderse con copias o con la capa de canales: se consulta un saldo «al corte», se autorizan compras contra una posición temporal y los asientos se registran después.

Las **ventanas de mantenimiento** (*maintenance windows*) se avisan antes, a horas de poco uso, y se prefieren los **despliegues progresivos** (*rolling* o *canary releases*): se actualiza una parte de los servidores, se mira que todo siga bien y se sigue con el resto. Si la disponibilidad fuera de 99,9 %, se pierden unos 44 minutos al mes; con 99,99 %, algo más de 4.

El otro problema es el de las **versiones viejas**: el celular de alguien todavía tiene la app de hace dos años. El BFF tiene que seguir entendiéndola, pero no para siempre: se define una versión mínima, y cuando una es insegura se **obliga a actualizar** (*forced update*). Por eso los cambios de las **API** (*Application Programming Interface*, la puerta de un programa para otros programas) agregan campos en vez de quitarlos, y las funciones nuevas se encienden con **interruptores** (*feature flags*) desde el servidor, sin publicar una app nueva.

De aquí te llevas cómo está armado el canal y cómo se prueba la identidad. El diseño de experiencias, el recorrido digital completo y la omnicanalidad de fondo están en [Banca digital y omnicanal](https://aaramirez.github.io/banca-digital/temario.html).

> **Un caso real.** Un banco de la región permitía reenrolar un celular con un código enviado por SMS al número registrado. Aparecieron casos en que el número había pasado a otra SIM pocos días antes. La respuesta fue exigir documento y prueba de vida para todo celular nuevo, avisar al correo anterior y bloquear durante un día las transferencias a destinatarios nuevos. Subieron las llamadas al centro de contacto las primeras semanas, así que el guion y las ayudas en pantalla se reescribieron antes de medir el resultado.

> **En la práctica.** Cuando pidas un cambio en la app, di para cada operación nueva qué riesgo tiene y qué pasa desde un celular desconocido. Y cuando diseñes un aviso, decide primero de qué tipo es: si es de seguridad, no puede depender de que el cliente lo tenga activado ni llevar un enlace.

**Lo que te llevas:** la misma identidad en todos los canales y más pruebas cuanto más riesgosa es la operación: la seguridad se ajusta al riesgo, no a la pantalla.

### Pruébate

- **¿Qué son las tres familias de factores? Da un ejemplo de cada una.**
  Respuesta: Algo que sabes (la clave), algo que tienes (el celular registrado) y algo que eres (la huella).
- **¿Por qué dos claves no son autenticación de dos factores?**
  Respuesta: Porque las dos son algo que sabes: quien obtiene una por engaño puede obtener la otra igual. Los factores deben ser de familias distintas.
- **¿Qué ventaja tiene un BFF para la app?**
  Respuesta: Junta las llamadas a varios servicios en una respuesta hecha para ese canal, aplica tiempos de espera y deja mostrar la pantalla aunque falle algo secundario.
- **¿Qué recibe el banco cuando entras con el rostro?**
  Respuesta: Una firma hecha con una clave del celular que se desbloqueó; no la imagen ni la plantilla del rostro.
- **¿Por qué duplicar la SIM no debería alcanzar para quedarse con la cuenta?**
  Respuesta: Porque el número no es la prueba de identidad: un celular nuevo exige documento y prueba de vida, aprobación desde el anterior y una espera, además del aviso.
- **¿Qué aviso no se debe poder apagar?**
  Respuesta: El de seguridad, como un celular nuevo registrado o un ingreso sospechoso.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre una llave de acceso sincronizada en la nube y una guardada en una llave física?
   Pista: busca «synced passkeys vs device-bound passkeys».
2. ¿Qué es la biometría de comportamiento y qué datos usa?
   Pista: mira el capítulo de biometría de comportamiento del curso de aprendizaje automático.
3. ¿Cómo sabe una app que el celular está «rooteado» o manipulado?
   Pista: busca «Play Integrity API» y «App Attest».
4. ¿Qué es el certificado fijado (*certificate pinning*) y qué riesgo tiene?
   Pista: busca «certificate pinning mobile apps».

### Para saber más

- [NIST SP 800-63B-4: autenticación y autenticadores (inglés)](https://pages.nist.gov/800-63-4/sp800-63b.html) · norma
- [Web Authentication, nivel 3, del W3C (inglés)](https://www.w3.org/TR/webauthn-3/) · norma
- [RFC 6238: contraseñas de un solo uso basadas en el tiempo (inglés)](https://www.rfc-editor.org/rfc/rfc6238) · norma
- [Seguridad de la biometría en Apple Platform Security (inglés)](https://support.apple.com/guide/security/sec067eb0c9e/web) · referencia
- [Autenticación biométrica en Android (inglés)](https://developer.android.com/identity/sign-in/biometric-auth) · referencia
- [El patrón Backends for Frontends (inglés)](https://learn.microsoft.com/en-us/azure/architecture/patterns/backends-for-frontends) · lectura
