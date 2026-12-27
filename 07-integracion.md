---
titulo: "Integración: middleware, bus de servicios, APIs y mensajería"
curso: "Cómo funciona un banco"
posicion: "Capítulo 07 de 24"
url: https://aaramirez.github.io/banca/07-integracion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Integración: middleware, bus de servicios, APIs y mensajería

*Patricia paga el arriendo desde la app, se le corta la señal y toca «reintentar». Que ese dinero salga una sola vez depende de la capa que conecta a todos los sistemas del banco: traduce, enruta, hace fila cuando alguien no contesta y recuerda lo que ya hizo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/07-integracion.html.

Jueves 1 de abril de 2027, 7:40. Patricia Rojas va en el autobús y, como cada mes, le paga el arriendo a Rosendo Cornejo: 650 dólares por **PagoAhora**, el sistema de pagos inmediatos del banco central, con el número de celular de él como alias. Toca «Enviar», el autobús entra en un túnel y la app se queda girando. Al salir aparece un mensaje: «No pudimos confirmar el pago». ¿Lo mando otra vez?, se pregunta. Si el banco ya lo había debitado, un segundo toque podría costarle otros 650.

Fidel Ledezma, arquitecto de sistemas de Banco Ejemplo, dice que esa duda es el problema central de su trabajo. Entre el dedo de Patricia y la cuenta de Rosendo hay una docena de sistemas que hablan idiomas distintos, fallan cada tanto y no se enteran solos de lo que hicieron los demás. Este capítulo trata de la capa que los une.

## El problema: veinte sistemas que se hablan entre todos son cientos de conexiones

> **Imagínalo así.** Imagina una oficina donde, para pedir algo, cada persona tiene que ir en persona a hablar con cada una de las otras, en el idioma de cada una. Con 3 personas se puede. Con 20, nadie hace otra cosa que caminar. Y si una se cambia de escritorio, los otros 19 tienen que aprender el camino nuevo.

Un banco como Banco Ejemplo tiene, en una cuenta rápida, el **core** (el sistema que guarda los saldos), la app, la banca para empresas, el centro de llamadas, los cajeros, el procesador de tarjetas, los pagos inmediatos, la cámara de compensación, el enlace con el **LBTR** (liquidación bruta en tiempo real; en inglés **RTGS**, *Real-Time Gross Settlement*, el sistema del banco central que liquida los pagos grandes uno por uno), la plataforma de fraude, el sistema de cumplimiento, el motor contable, el de créditos, el de notificaciones y varios más. La forma más natural de conectarlos es **punto a punto** (*point-to-point*, de un sistema directo a otro): la app aprende a llamar al core, el cajero también, el fraude lee del procesador de tarjetas, y así.

El número de conexiones crece mucho más rápido que el número de sistemas: entre 5 puede haber hasta 10 parejas y entre 10, hasta 45. En un banco real no se conectan todos con todos, pero cada conexión que existe es un contrato propio: un formato, una manera de autenticarse, un tiempo de espera, un equipo que la mantiene. Cambiar un campo en el core obliga a revisar todas las que llegan a él.

*Diagrama: **Punto a punto contra una capa en el medio.** A la izquierda, ocho sistemas unidos entre sí por líneas: una maraña de 28 conexiones. A la derecha, los mismos ocho, cada uno con una sola línea hacia una capa de integración en el centro: 8 conexiones. Agregar el noveno sistema cuesta 8 líneas nuevas a la izquierda y 1 a la derecha.* ([ver el diagrama](https://aaramirez.github.io/banca/07-integracion.html#07-diagrama-1))

Antes de seguir, pruébalo con números.

> **Laboratorio interactivo: Punto a punto o bus**
>
> Agrega sistemas uno por uno y mira cuántas conexiones hay en cada modelo. Antes de llegar a 20, apuesta: ¿cuántas tendrá el modelo punto a punto? Luego cambia un formato en el core y mira cuántas conexiones hay que tocar en cada caso.
>
> Se usa en la página: https://aaramirez.github.io/banca/07-integracion.html#07-lab-1

La cuenta, ahora que apostaste: entre *n* sistemas hay como máximo *n × (n − 1) ÷ 2* parejas, así que con 20 son 190. Con una capa en el medio son 20: una por sistema.

## El *middleware* como central telefónica: traducir formatos y enrutar mensajes

El **middleware** (*middleware*, software de en medio) es la capa que se pone entre los sistemas para que no se llamen directamente. Como una central telefónica: tú marcas un número, la central sabe dónde suena y conecta, y ni tú ni el otro necesitan un cable propio. El *middleware* hace además algo que una central no hace: **traduce**.

Cuando Patricia paga en el supermercado, el terminal habla **ISO 8583** (la norma de los mensajes de tarjeta, capítulo [ISO 8583](https://aaramirez.github.io/banca/13-iso-8583.html)), un formulario de casillas numeradas, y el mensaje llega al banco a través del adquirente, la red de tarjetas (Visa como ejemplo del mercado) y Procesadora Ejemplo. El core de Banco Ejemplo, comprado en 2006, espera su propio formato de registro, y la plataforma de fraude recibe **JSON** (*JavaScript Object Notation*, notación de objetos de JavaScript, texto con nombres y valores). Ninguno aprende el idioma de los otros: el *middleware* convierte a un formato interno común, el **modelo canónico** (*canonical data model*), y desde ahí convierte al que pide cada destino.

Sus cuatro trabajos habituales son:

- **Traducir** (*transformation*): cambiar el formato y a veces el contenido, por ejemplo convertir `000000008640` del campo de monto en `86.40` con su moneda.
- **Enrutar** (*routing*): decidir a quién va cada mensaje según su contenido: un débito propio va al core, un cajero de otro banco va a Red Enlace.
- **Orquestar** (*orchestration*): encadenar pasos en orden (validar, consultar fraude, debitar, avisar) y deshacer lo hecho si uno falla.
- **Proteger**: autenticar, limitar el volumen, registrar y reintentar de forma ordenada.

El peligro de esta capa es el opuesto al anterior: si acumula las reglas del negocio, se vuelve un sistema enorme que solo dos personas entienden y por el que todo debe pasar. La regla de Fidel es que el *middleware* **traduce y entrega**; las decisiones de negocio (cuánto puede sacar un cliente, si una compra es sospechosa) viven en el sistema que es dueño de ese dato.

*Diagrama: **Un mensaje, tres idiomas.** Se lee de arriba abajo. ① a ③: la compra de Patricia viaja en ISO 8583 del adquirente a la red de tarjetas, a Procesadora Ejemplo y a la capa de integración, que la convierte a su modelo canónico. ④ y ⑤: pregunta por el riesgo a la plataforma de fraude en JSON. ⑥ y ⑦: pide al core, en el formato de registro que este espera, **retener** los 86,40 (no es todavía un débito: capítulo [El core bancario](https://aaramirez.github.io/banca/06-core-bancario.html)). ⑧: la respuesta recorre el camino al revés.* ([ver el diagrama](https://aaramirez.github.io/banca/07-integracion.html#07-diagrama-2))

## El bus de servicios empresarial (ESB) y la arquitectura orientada a servicios (SOA)

Con los años, la industria le puso nombre a una forma ordenada de armar esa capa. La **arquitectura orientada a servicios** (**SOA**, *Service-Oriented Architecture*) propone que cada capacidad del banco se ofrezca como un **servicio** (*service*) con un contrato claro y reutilizable: «consultar saldo», «bloquear tarjeta», «verificar cliente». El canal no sabe ni le importa en qué sistema vive; solo conoce el contrato.

El **bus de servicios empresarial** (**ESB**, *Enterprise Service Bus*) es el producto que suele sostener esa idea: una tubería común a la que se conectan todos, que hace traducción, enrutamiento, seguridad y registro. Hay ESB comerciales y de código abierto, y muchos bancos los usan desde los años dos mil como capa delante del core. Su gran virtud es que un core viejo puede seguir hablando su idioma mientras el resto del banco habla el suyo; en una migración de core (capítulo [El core bancario](https://aaramirez.github.io/banca/06-core-bancario.html)) esa fachada permite cambiar lo de atrás sin que los canales se enteren.

Su defecto es el ya dicho: un bus muy cargado se vuelve el cuello de botella de todos los cambios. Por eso hoy muchos bancos conservan el bus para los sistemas antiguos y construyen lo nuevo con APIs y eventos.

## APIs REST y microservicios: el banco por piezas pequeñas

Una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) es el menú de un sistema: la lista de cosas que se le pueden pedir, cómo pedirlas y qué contesta. Una **API REST** (*Representational State Transfer*, transferencia de estado representacional) usa los mismos verbos de la web: `GET` para leer, `POST` para crear, sobre direcciones como `/cuentas/21-0045871-3/saldo`, con respuestas en JSON.

Un **microservicio** (*microservice*) es un programa pequeño que hace una sola cosa del negocio, con su propio código, su propia base de datos y su propio ritmo de cambios: el de límites de transferencia, el de alias de PagoAhora, el de notificaciones. El equipo que lo cuida puede publicar una versión nueva sin pedir permiso al resto. A cambio hay más piezas, más red entre ellas y más lugares donde algo falla, así que el catálogo, las versiones y la observación (más abajo) dejan de ser opcionales.

La **pasarela de APIs** (*API gateway*) es la puerta de entrada de esas piezas; la veremos a fondo en [Open banking](https://aaramirez.github.io/banca/08-open-banking.html), donde la usan terceros.

| Estilo | Cómo se conectan | Sirve para | Cuidado |
|---|---|---|---|
| Punto a punto | Cada uno llama al otro | Dos o tres sistemas | Crece sin control |
| ESB / SOA | Todos a un bus común | Envolver sistemas antiguos | El bus se vuelve cuello de botella |
| APIs y microservicios | Contratos pequeños detrás de una pasarela | Lo nuevo y los canales | Muchas piezas que vigilar |
| Eventos | Se publica lo que pasó y quien quiera escucha | Avisos, fraude, datos | El orden y los duplicados |

## Mensajería y colas: síncrono frente a asíncrono, eventos y lo que pasa cuando el destino no contesta

Hay dos formas de pedir algo. En la **síncrona** (*synchronous*) el que pide espera la respuesta, como en una llamada telefónica: autorizar una compra es así, porque Patricia está frente a la caja. En la **asíncrona** (*asynchronous*) se deja el mensaje y se sigue, como un correo: mandar la notificación del pago puede esperar unos segundos.

Para lo asíncrono se usan **colas** (*message queues*), por donde pasan los mensajes en orden hasta que alguien los recoge, y **flujos de eventos** (*event streams*), donde un sistema publica «se hizo un pago» y varios interesados lo leen: notificaciones, fraude, contabilidad, el almacén de datos. Los intermediarios más conocidos del mercado son RabbitMQ, Apache Kafka y los de mensajería de las grandes nubes.

La cola resuelve un problema grande: si el sistema de notificaciones está caído, los avisos se guardan y salen cuando vuelve, sin que el pago se detenga. Pero crea otro: los mensajes pueden **llegar dos veces** (el que recoge confirma tarde y la cola reenvía) o en otro orden. La garantía habitual es «al menos una vez» (*at-least-once delivery*), no «exactamente una». La consecuencia práctica es que el receptor tiene que poder procesar el mismo mensaje dos veces sin efecto doble. Volvemos a eso en la siguiente sección.

Cuando un mensaje falla varias veces se aparta a una **cola de mensajes muertos** (*dead-letter queue*) para que una persona lo mire; si no se vigila, es el lugar donde se pierde el dinero de los clientes en silencio. Y cuando un destino no contesta, el que llama debe tener un **tiempo de espera** (*timeout*) y un **cortacircuito** (*circuit breaker*): tras varios fallos seguidos deja de insistir un rato, para no hundir más a quien ya está mal.

*Diagrama: **Síncrono y asíncrono en el mismo pago.** Arriba, lo síncrono: la app pide el pago, la integración consulta al fraude y debita en el core, y Patricia recibe «listo» en segundos. Abajo, lo asíncrono: un evento «pago realizado» entra en la cola y de ahí lo leen las notificaciones, la contabilidad y el almacén de datos, cada uno a su ritmo, aunque uno esté caído.* ([ver el diagrama](https://aaramirez.github.io/banca/07-integracion.html#07-diagrama-3))

## Formatos que conviven: ISO 8583, ISO 20022, XML, JSON y archivos planos de lote

Un banco no tiene un solo idioma. Los más comunes son:

- **ISO 8583**: mensajes binarios o de texto compactos, con un mapa de bits que dice qué campos vienen. Es el de las tarjetas y los cajeros.
- **ISO 20022**: la norma de mensajes financieros basada sobre todo en **XML** (*Extensible Markup Language*, lenguaje de marcado extensible), rica y muy estructurada. Es la de los pagos entre bancos; `pacs.008` es una transferencia de cliente y `camt.053` un estado de cuenta (capítulo [Transferencias internacionales](https://aaramirez.github.io/banca/19-transferencias-internacionales.html)).
- **JSON**: el de las APIs modernas y los eventos.
- **Archivos planos de lote** (*batch files*): texto con posiciones fijas o separadores, con un encabezado y un total, que viajan de noche. Las nóminas y la compensación todavía usan muchos.

El mismo pago se ve distinto en cada uno. Este es el de Patricia en tres formas simplificadas e ilustrativas:

```
JSON (API)        {"monto":"650.00","moneda":"USD","destino":{"alias":"cel-de-Rosendo"}}
ISO 20022 (XML)   <IntrBkSttlmAmt Ccy="USD">650.00</IntrBkSttlmAmt>
Lote (ancho fijo) D0210045871 3000000065000USD PAGO ARRIENDO ABRIL
```

La trampa de la traducción son las pérdidas silenciosas: un campo que admite 140 caracteres en uno y 30 en otro, una fecha en otra zona horaria, un monto sin decimales. Por eso cada conversión tiene pruebas con casos raros (acentos, nombres largos, montos con centavos) y el modelo canónico guarda todos los datos aunque un destino no los use.

## Idempotencia, tiempos de espera y reversos: que un pago no se haga dos veces ni se pierda

Aquí se resuelve la duda del autobús. Cuando una respuesta no llega, hay tres explicaciones posibles y desde fuera son idénticas: la petición no llegó, llegó y todavía se está procesando, o se procesó y lo que se perdió fue la respuesta. Reintentar a ciegas puede salir muy caro.

> **Laboratorio interactivo: La transferencia que se repite**
>
> Manda el pago de 650, corta la respuesta y vuelve a intentarlo. Hazlo con la protección apagada y encendida (una **clave de idempotencia**, *idempotency key*, es un identificador único del intento de pago; se explica abajo), y también cuando lo que se pierde es la petición. Antes de cada reintento, apuesta cuántas veces quedará debitada la cuenta.
>
> Se usa en la página: https://aaramirez.github.io/banca/07-integracion.html#07-lab-2

La solución es la **idempotencia** (*idempotency*): que repetir la misma petición tenga el mismo efecto que hacerla una vez. La app genera una clave de idempotencia, ese identificador único del intento de pago, y la manda junto con la petición. El servidor guarda, para cada clave, el resultado. Si la misma clave vuelve, **no ejecuta otra vez**: devuelve lo que ya contestó. Lo importante es que la clave nace cuando Patricia decide pagar y viaja igual en cada reintento; si la app inventa una nueva en cada toque, no sirve de nada. Muchas pasarelas de pago publican esta regla y el grupo HTTPAPI del **IETF** (*Internet Engineering Task Force*, el grupo que publica las normas de Internet) tiene un borrador que normaliza el encabezado `Idempotency-Key`.

*Diagrama: **El pago que se repite.** La app manda el pago con la clave `K-91F4`. El banco debita y responde, pero la respuesta se pierde en el túnel. La app reintenta con la misma clave. El banco la reconoce, no debita de nuevo y devuelve el mismo resultado. Sin la clave, el segundo mensaje parecería un pago nuevo y saldrían otros 650.* ([ver el diagrama](https://aaramirez.github.io/banca/07-integracion.html#07-diagrama-4))

Cuando el destino es otro banco o una red, hace falta además una forma de salir de la duda:

- **Consultar el estado** (*status inquiry*): preguntar «¿qué pasó con la operación X?» antes de repetirla. PagoAhora, como otros sistemas de pago inmediato, permite consultar por identificador.
- **Reversar** (*reversal*): deshacer lo autorizado cuando no llegó confirmación. Es lo que hace un terminal de tarjetas (ver [ISO 8583](https://aaramirez.github.io/banca/13-iso-8583.html)).
- **Conciliar** (*reconciliation*): comparar al final del día lo que cada parte cree que pasó y arreglar las diferencias. Es la red de seguridad de todo lo anterior.

Y un estado que casi todos olvidan: **pendiente**. Si el banco no sabe si el pago salió, lo honesto es decir «lo estamos confirmando» y no «falló». Un «falló» falso es la forma más segura de que el cliente pague dos veces.

### Práctica (en la terminal): Un servidor de pagos idempotente en unas 20 líneas

Vas a simular el pago de Patricia con Python (sin instalar nada más). Guarda este programa como `pago.py`.

```
import uuid

saldo = 2500.00
vistos = {}

def pagar(clave, monto):
    global saldo
    if clave and clave in vistos:
        return "repetida: " + vistos[clave]
    saldo -= monto
    resultado = "pagado, saldo %.2f" % saldo
    if clave:
        vistos[clave] = resultado
    return resultado

clave = str(uuid.uuid4())
print("1. envio      :", pagar(clave, 650))
print("2. reintento  :", pagar(clave, 650))
print("3. sin clave  :", pagar(None, 650))
print("4. sin clave  :", pagar(None, 650))
print("saldo final   : %.2f" % saldo)
```

```
# Windows
python pago.py

# macOS y Linux
python3 pago.py
```

1. Ejecútalo y cuenta cuántas veces bajó el saldo.
2. Cambia el programa para que la app genere una clave nueva en cada llamada (usa `str(uuid.uuid4())` dentro de la llamada) y vuelve a ejecutar.

**Qué observar:** con la misma clave, el segundo envío no toca el saldo y devuelve «repetida»; sin clave, cada llamada descuenta otros 650. Con una clave nueva por intento el resultado es igual de malo que sin clave: la clave identifica la decisión de pagar, no el mensaje.

## Observabilidad: seguir una transacción por todos los sistemas con un solo identificador

Cuando Patricia reclame, alguien tendrá que responder en qué sistema se quedó su pago. Con doce sistemas y millones de operaciones, buscar «un pago de 650 el 1 de abril» en doce registros es imposible. La solución es que cada operación lleve un **identificador de correlación** (*correlation ID* o *trace ID*) desde el primer sistema hasta el último, y que cada uno lo escriba en sus registros.

La **observabilidad** (*observability*) es la capacidad de entender qué pasa dentro de un sistema mirando lo que emite: **registros** (*logs*, lo que ocurrió), **métricas** (*metrics*, cuántas veces y cuánto tardó) y **trazas** (*traces*, el recorrido de una operación). El estándar **W3C Trace Context** define un encabezado `traceparent` para pasar el identificador entre servicios (**W3C**, *World Wide Web Consortium*, es el consorcio que publica las normas de la web), y **OpenTelemetry** es el conjunto de herramientas abiertas más usado para generar y enviar esos datos. En los pagos entre bancos, ISO 20022 lleva identificadores propios (por ejemplo, el **UETR**, *Unique End-to-end Transaction Reference*, que usa Swift) que cumplen el mismo papel fuera del banco.

*Diagrama: **Una traza del pago del arriendo.** Cada barra es un sistema y su largo, lo que tardó (milisegundos simulados), sobre una misma línea de tiempo. Todas comparten el identificador `4bf92f35…`. La barra de PagoAhora, y después la del core, dicen de un vistazo dónde se fue el tiempo, sin buscar en doce registros.* ([ver el diagrama](https://aaramirez.github.io/banca/07-integracion.html#07-diagrama-5))

Un identificador único también sirve para la conciliación y la auditoría. Y conviene una advertencia: los registros no deben guardar números de tarjeta, claves ni datos personales completos (capítulos [Estándares de seguridad](https://aaramirez.github.io/banca/22-estandares-de-seguridad.html) y el curso [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html)).

Este capítulo cuenta cómo se conectan los sistemas por dentro. El detalle de las APIs y de cómo los canales las consumen está en [Banca digital y omnicanal](https://aaramirez.github.io/banca-digital/temario.html), y el recorrido de los mensajes entre bancos y redes en [Switch transaccional](https://aaramirez.github.io/switch-transaccional/temario.html).

> **Un caso real.** En un banco de la región, un pago a un tercero tardaba más de lo que la app esperaba: el canal marcaba «error» a los 10 segundos, pero el core terminaba de debitar a los 14. Los clientes repetían y aparecían dobles cobros que se arreglaban a mano al día siguiente. La corrección fue triple: una clave de idempotencia generada en el canal, el estado «en proceso» en lugar de «error» cuando no hay respuesta, y una consulta de estado antes de permitir otro intento. Con el tiempo, los reclamos por duplicados dejaron de ser un tema frecuente, sin cambiar el core.

> **En la práctica.** Si escribes un requisito para un proceso que manda dinero o crea algo (un pago, una tarjeta, un desembolso), agrega estas preguntas: ¿qué pasa si no llega la respuesta?, ¿con qué identificador se reconoce un reintento?, ¿quién concilia y cuándo? Si nadie puede contestarlas, el problema aparecerá en producción.

**Lo que te llevas:** los sistemas no se llaman entre todos: se conectan por una capa que traduce, enruta y garantiza que cada mensaje produzca su efecto una sola vez.

### Pruébate

- **¿Cuántas parejas posibles hay entre 20 sistemas conectados punto a punto?**
  Respuesta: 190: 20 × 19 ÷ 2.
- **¿Qué tres trabajos hace el *middleware* además de conectar?**
  Respuesta: Traducir formatos, enrutar según el contenido y orquestar pasos (además de proteger y registrar).
- **¿Cuándo conviene una llamada síncrona y cuándo un mensaje en cola?**
  Respuesta: Síncrona cuando alguien espera la respuesta para seguir, como autorizar una compra; en cola cuando puede hacerse después, como una notificación o el asiento en el almacén de datos.
- **¿Por qué un reintento puede cobrar dos veces y cómo se evita?**
  Respuesta: Porque no se sabe si lo que se perdió fue la petición o la respuesta. Se evita con una clave de idempotencia que nace con la decisión de pagar y viaja en cada reintento.
- **¿Qué debe mostrar la app si no sabe si el pago salió?**
  Respuesta: Que está en proceso o pendiente de confirmación, no que falló, y permitir consultar el estado.
- **¿Para qué sirve un identificador de correlación?**
  Respuesta: Para seguir una misma operación por todos los sistemas, diagnosticar y conciliar.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el patrón *outbox* y qué problema de doble escritura resuelve?
   Pista: busca «transactional outbox pattern».
2. ¿Por qué garantizar «exactamente una vez» es tan difícil en una red?
   Pista: busca «two generals problem».
3. ¿Qué es el patrón *saga* y en qué se diferencia de una transacción de base de datos?
   Pista: busca «saga pattern compensating transaction».
4. ¿Qué formato de archivo usa la compensación de tu país para los pagos por lote?
   Pista: busca la documentación de la cámara de compensación de tu banco central.
5. ¿Qué es un catálogo de APIs y quién lo mantiene al día?
   Pista: busca «OpenAPI catalog governance».

### Para saber más

- [Enterprise Integration Patterns, el libro de referencia de patrones de mensajería (inglés)](https://www.enterpriseintegrationpatterns.com/) · referencia
- [Microservices, de James Lewis y Martin Fowler (inglés)](https://martinfowler.com/articles/microservices.html) · lectura
- [El encabezado Idempotency-Key, borrador del IETF (inglés)](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/) · norma
- [W3C Trace Context (inglés)](https://www.w3.org/TR/trace-context/) · norma
- [OpenTelemetry: qué es una traza (inglés)](https://opentelemetry.io/docs/concepts/signals/traces/) · referencia
