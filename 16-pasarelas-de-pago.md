---
titulo: "Pasarelas de pago y comercio electrónico"
curso: "Cómo funciona un banco"
posicion: "Capítulo 16 de 24"
url: https://aaramirez.github.io/banca/16-pasarelas-de-pago.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Pasarelas de pago y comercio electrónico

*Patricia compra una licuadora en una tienda en línea y nadie ve su tarjeta. Este capítulo sigue ese pago de 129,90: quién recibe el número, cómo comprueba su banco que es ella, qué queda guardado en la tienda y cómo sabe el comercio que de verdad le pagaron.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/16-pasarelas-de-pago.html.

Miércoles 10 de marzo de 2027, 20:15. Patricia Rojas está en el sofá con el teléfono. En **Hogar Ejemplo**, una tienda en línea, encontró una licuadora por **129,90** dólares. Toca «Pagar», escribe los datos de su tarjeta de crédito terminada en **4417**, el banco le pide que apruebe en la app y en pocos segundos aparece «Pago aprobado. Pedido confirmado». El cobro quedó registrado en la pasarela con el identificador `PE-7F3A21`.

En el supermercado, el sábado anterior, Patricia metió la tarjeta en un aparato, marcó su **PIN** (*Personal Identification Number*, número de identificación personal: su clave secreta) y el chip firmó la compra. Aquí no hay aparato, ni chip, ni PIN. La tienda no la ve, y quien escribe los datos podría ser cualquiera que los haya copiado. Todo lo que este capítulo cuenta nace de ese hueco: cómo llega el dinero y cómo se sabe que la compra la hizo quien dice haberla hecho.

*Diagrama: **El pago de la licuadora, de punta a punta.** Participantes de izquierda a derecha: Patricia en su teléfono, la tienda Hogar Ejemplo, **Pasarela Ejemplo**, el adquirente **Adquirencia Ejemplo**, la red de tarjetas (Visa, como ejemplo del mercado) y el emisor, que es Banco Ejemplo con su procesador. El tiempo corre hacia abajo. ① Patricia compra la licuadora en la tienda; ② escribe la tarjeta en el formulario de la pasarela; ③ la pasarela la autentica con su banco (3-D Secure); ④ pide la autorización al adquirente, que la manda a la red y esta al emisor (mensaje `0100`); ⑤ el emisor decide y contesta (`0110`) por la red y el adquirente hasta la pasarela; ⑥ la pasarela avisa a la tienda, que confirma el pedido. El dinero todavía no se movió: eso llega con la liquidación.* ([ver el diagrama](https://aaramirez.github.io/banca/16-pasarelas-de-pago.html#16-diagrama-1))

## Pasarela, procesador, proveedor de servicios de pago (PSP) y adquirente: quién es quién en una compra en línea

> **Imagínalo así.** Imagina un restaurante que no quiere manejar efectivo. Contrata a alguien que recibe el pago en la mesa (la pasarela), a una oficina que hace las gestiones y lleva las cuentas (el procesador) y a un banco que responde por el restaurante ante las redes y le deposita el dinero (el adquirente). El restaurante solo cocina.

Cuatro palabras aparecen mezcladas en los contratos y conviene separarlas:

- La **pasarela de pagos** (*payment gateway*) es la puerta de entrada técnica: recibe los datos de pago de la tienda, los protege, los envía a quien debe autorizarlos y devuelve la respuesta. En este capítulo es Pasarela Ejemplo.
- El **procesador** (*processor*) es quien mueve los mensajes y lleva los registros de las transacciones por cuenta de un banco: hay procesadores del lado del comercio y del lado del emisor. En el caso, Procesadora Ejemplo procesa las tarjetas de Banco Ejemplo.
- El **adquirente** (*acquirer*) es la entidad que tiene el contrato con el comercio, responde ante las redes por lo que ese comercio hace y le deposita el dinero. Aquí es Adquirencia Ejemplo.
- El **proveedor de servicios de pago**, o **PSP** (*payment service provider*), es una empresa que junta varias de esas funciones en un solo contrato. Un tipo de PSP, el **facilitador de pagos** (*payment facilitator*), agrupa a muchos comercios pequeños bajo su propia afiliación con el adquirente, para que una tienda nueva venda el mismo día.

En el mercado las fronteras se borran: una misma empresa puede ser pasarela, procesador y PSP. Lo que no cambia es la pregunta que hay que hacerle a cada proveedor: **¿quién responde ante la red si algo sale mal y en qué cuenta se deposita el dinero?**

Del otro lado está el **emisor** (*issuer*), el banco que entregó la tarjeta, y la **red de tarjetas** (*card network*), que conecta adquirentes y emisores. El capítulo [Tarjetas y redes](https://aaramirez.github.io/banca/12-tarjetas-y-redes.html) explica esos papeles, y el capítulo [ISO 8583](https://aaramirez.github.io/banca/13-iso-8583.html) el mensaje con que se pide la autorización: la compra en línea termina hablando el mismo idioma que la de la tienda física.

## Tarjeta no presente: por qué es más riesgosa y quién paga el fraude

Una compra con **tarjeta presente** (*card present*, CP) deja una prueba fuerte: el chip genera un código único para esa compra y el PIN demuestra que quien la usa lo conoce. En una compra con **tarjeta no presente** (*card not present*, CNP), que incluye internet, teléfono y correo, solo viajan datos que se pueden copiar: número, fecha de vencimiento y el **código de seguridad**, los tres dígitos del reverso (**CVV2**, *Card Verification Value 2*, o **CVC2**, *Card Validation Code 2*: valor de verificación de la tarjeta). Quien roba una base de datos o engaña a alguien con una página falsa tiene todo lo que hace falta.

De ahí que las compras remotas sean el blanco preferido del fraude: se hacen a distancia, a gran escala y sin mostrar la cara.

¿Y quién pierde el dinero? Si Patricia ve en su estado de cuenta una compra que no hizo, la reclama al emisor y empieza un **contracargo** (*chargeback*): el emisor le devuelve el dinero y pide que se lo devuelvan del otro lado. Las reglas de las redes deciden quién lo asume, y en línea la respuesta suele ser dura para el comercio:

| Situación | ¿Quién suele pagar el fraude? |
|---|---|
| Compra con chip y PIN en el comercio | El emisor |
| Compra en línea sin autenticación del cliente | El comercio, a través del adquirente |
| Compra en línea autenticada con 3-D Secure | El emisor |

La tabla es una simplificación: las reglas cambian por red, país y tipo de tarjeta, y hay reclamos (mercadería que no llegó, cobro duplicado) que no dependen de la autenticación. La idea que queda es esta: **quien no autentica, se queda con la pérdida**. Por eso el comercio en línea tiene un interés económico en preguntar «¿eres tú?».

## El formulario de pago: página alojada, campos incrustados y el alcance de PCI que cada uno trae

La norma **PCI DSS** (*Payment Card Industry Data Security Standard*, estándar de seguridad de datos de la industria de tarjetas de pago), que mantiene el consejo **PCI SSC** (*PCI Security Standards Council*), se aplica a todo sistema que guarde, procese o transmita datos de tarjeta. Esos sistemas forman su **alcance** (*scope*): más sistemas dentro, más controles y más auditoría. La forma de poner el formulario de pago decide cuánto cae dentro.

*Diagrama: **Tres formas de pedir la tarjeta.** Tres columnas. En la **página alojada** la tienda manda al cliente a una página de la pasarela y la tarjeta nunca toca la tienda. En los **campos incrustados** la página es de la tienda, pero cada casilla de la tarjeta vive en un marco (*iframe*) servido por la pasarela. En el **formulario propio** la tienda recibe los datos y los reenvía. La barra de abajo de cada columna muestra cuánto del sistema de la tienda entra al alcance de PCI: poco, algo más y todo.* ([ver el diagrama](https://aaramirez.github.io/banca/16-pasarelas-de-pago.html#16-diagrama-2))

- **Página alojada** (*hosted payment page*). El cliente sale de la tienda hacia una página de la pasarela, paga y vuelve. La tienda nunca ve el número. Es la forma más simple y la que menos control del diseño da.
- **Campos incrustados** (*hosted fields* o *iframe*). La tienda diseña la página, pero las casillas de la tarjeta se cargan desde la pasarela en un marco aislado. El navegador impide que el código de la tienda lea lo que se escribe dentro.
- **Formulario propio con envío directo** (*direct post*) o **API** (*Application Programming Interface*, interfaz de programación de aplicaciones). La página de la tienda construye el formulario. Aunque los datos vayan directo a la pasarela desde el navegador, quien controle la página puede robarlos; y si pasan por el servidor de la tienda, todo ese servidor entra en el alcance.

PCI DSS permite a muchos comercios validarse con un **cuestionario de autoevaluación** (*Self-Assessment Questionnaire*, SAQ). El **SAQ A** es para quien delega por completo los datos a un proveedor certificado (página alojada o marco); el **SAQ A-EP**, para quien no toca los datos pero cuya página puede afectar la seguridad del pago; el **SAQ D**, para quien los maneja.

Hay un detalle reciente que importa para quien tiene una tienda. PCI DSS 4.0.1 obliga desde el 31 de marzo de 2025 a controlar los **scripts** (programas) que corren en la página de pago, porque un atacante que logra inyectar uno puede copiar la tarjeta mientras el cliente la escribe (se conoce como *e-skimming*). En enero de 2025 el PCI SSC quitó dos de esos requisitos del SAQ A y, a cambio, añadió una condición para usarlo: el comercio debe confirmar que su sitio no es susceptible a ataques de scripts que puedan afectar el sistema de pago. Traducido: poner un marco de la pasarela no exime a la tienda de cuidar su página. La defensa contra inyecciones en páginas web se ve en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/07-inyeccion-y-web.html) y los estándares de tarjetas, en el capítulo [Estándares de seguridad](https://aaramirez.github.io/banca/22-estandares-de-seguridad.html).

## 3-D Secure 2: autenticación sin fricción, desafío y el cambio de responsabilidad

**3-D Secure** (3DS) es el protocolo con el que el emisor comprueba, antes de autorizar, que quien compra es el titular. Lo publica **EMVCo** (la organización de las redes que mantiene las especificaciones **EMV**, de *Europay, Mastercard y Visa*, para tarjetas y pagos) y las redes lo ofrecen con nombres comerciales propios. «3-D» viene de tres dominios: el del comercio y el adquirente, el de la red y el del emisor.

> **Imagínalo así.** Un portero de un edificio deja pasar sin preguntar al vecino que reconoce y pide identificación al desconocido. 3-D Secure 2 hace lo mismo: mira pistas sobre quién llega y solo molesta cuando hay dudas.

La versión 2 cambia la experiencia. La primera versión sacaba al cliente a una página con una contraseña casi siempre olvidada. La segunda envía al emisor muchos datos del contexto (dispositivo, navegador, dirección de entrega, historial del cliente en la tienda) y deja que el emisor decida:

- **Sin fricción** (*frictionless*): el emisor autentica sin preguntar nada. El cliente solo ve una breve rueda girando.
- **Desafío** (*challenge*): el emisor pide una prueba, como aprobar en la app del banco, un código o huella.

Las piezas y los mensajes tienen nombre propio:

| Pieza | Quién la opera | Qué hace |
|---|---|---|
| Servidor 3DS (*3DS Server*) | La pasarela o el comercio | Arma y envía la petición |
| Servidor de directorio (*Directory Server*, DS) | La red de tarjetas | Sabe qué emisor tiene cada número y le pasa la petición |
| Servidor de control de acceso (*Access Control Server*, ACS) | El emisor (o su procesador) | Decide y, si hace falta, muestra el desafío |

*Diagrama: **Autenticación 3-D Secure 2.** Participantes: el teléfono de Patricia, el servidor 3DS de Pasarela Ejemplo, el directorio de la red y el ACS de Banco Ejemplo, operado por Procesadora Ejemplo. ① El servidor 3DS envía la petición de autenticación (**AReq**, *Authentication Request*) con los datos del contexto; ② el directorio la reenvía al ACS; ③ el ACS responde (**ARes**, *Authentication Response*, respuesta de autenticación) con un estado: `Y` autenticado sin fricción o `C` pide desafío. Si es `C`, ④ el teléfono abre el desafío (**CReq**, *Challenge Request*, petición de desafío) directo contra el ACS, Patricia aprueba en su app y el ACS le contesta (**CRes**, *Challenge Response*, respuesta del desafío); ⑤ el ACS confirma por el directorio el resultado (**RReq**, *Results Request*, mensaje de resultado). ⑥ La pasarela guarda la prueba criptográfica y pide la autorización con ella.* ([ver el diagrama](https://aaramirez.github.io/banca/16-pasarelas-de-pago.html#16-diagrama-3))

El estado que devuelve el emisor tiene varios valores posibles: `Y` (autenticado), `C` (requiere desafío), `N` (no autenticado), `R` (rechazado, no insistir), `A` (intento: se probó pero el emisor no participa) y `U` (no se pudo, por un fallo). Cuando hay éxito, el emisor entrega un **valor de autenticación** (*authentication value*, en Visa llamado **CAVV**, *Cardholder Authentication Verification Value*, valor de verificación de la autenticación del titular), un código ligado a esa compra, y un **indicador de comercio electrónico** (*Electronic Commerce Indicator*, ECI) que resume el resultado. Ambos viajan dentro del mensaje de autorización.

Ahí está el **cambio de responsabilidad** (*liability shift*): si la compra va autenticada y luego resulta fraudulenta, la pérdida pasa del comercio al emisor. No cubre reclamos por producto no recibido ni es automática en todos los casos (por ejemplo, con ciertas exenciones que el comercio pide). Y algunas normas vuelven obligatoria la autenticación: en Europa, la **autenticación reforzada del cliente** (*Strong Customer Authentication*, SCA) de la **PSD2** (*Second Payment Services Directive*, segunda directiva de servicios de pago de la Unión Europea) pide dos factores en muchas compras en línea, con excepciones, por ejemplo montos bajos o riesgo bajo.

Prueba los dos caminos, el que pasa sin preguntas y el que pide un desafío.

> **Laboratorio interactivo: La compra en línea**
>
> Elige las condiciones de la compra, apuesta si el banco pedirá un desafío y luego avanza mensaje por mensaje entre la tienda, la pasarela, el 3-D Secure, la red y el emisor. Cambia el monto, el dispositivo y el saldo para ver un caso sin fricción, uno con desafío y algunos rechazos.
>
> Antes de avanzar: ¿el banco de Patricia pedirá un desafío?
>
> Se usa en la página: https://aaramirez.github.io/banca/16-pasarelas-de-pago.html#16-lab-1

La tarjeta de Patricia es nueva (se emitió en febrero), es su primera compra en Hogar Ejemplo y la entrega va a una dirección que la tienda no había visto. El ACS de Banco Ejemplo responde con `C`, Patricia recibe un aviso en la app, aprueba con su huella y la compra sigue.

## Tokenización: el token del comercio, el token de la red y el del teléfono

Una tienda que quiere que Patricia no tenga que volver a escribir su tarjeta tiene que recordar algo. Guardar el número es guardar el botín. La **tokenización** (*tokenization*) reemplaza el número real, el **PAN** (*Primary Account Number*, número principal de la cuenta, los 16 dígitos), por un valor que no sirve fuera de su contexto.

> **Imagínalo así.** En un guardarropa entregas tu abrigo y recibes una ficha con un número. La ficha solo sirve en ese guardarropa: si la pierdes en la calle, nadie puede usarla para sacar abrigos de otro lugar.

Hay tres tokens distintos y se confunden con facilidad:

| Token | Quién lo crea | Dónde sirve | Qué protege |
|---|---|---|---|
| **Del comercio** (*merchant* o *gateway token*) | La pasarela, en su bóveda | Solo para ese comercio en esa pasarela | La base de datos de la tienda |
| **De red** (*network token*) | La red de tarjetas, como proveedor de tokens (*Token Service Provider*) | Para el comercio que lo pidió: en cada compra que hace el cliente va con un criptograma nuevo; en los cobros que inicia el comercio, con el dato que fije cada red | La tarjeta en todo el camino; sigue funcionando si se reemplaza la tarjeta física |
| **Del teléfono** (billetera) | La red, al agregar la tarjeta a la billetera del teléfono | Solo desde ese dispositivo | La tarjeta guardada en el teléfono |

El token de red y el del teléfono siguen la especificación **EMV de tokenización de pagos** (*EMV Payment Tokenisation*): parecen un número de tarjeta (pasan el algoritmo de Luhn, la comprobación de dígito que usan las tarjetas), pero son otro número, con límites propios. En la billetera, se llama a veces **DPAN** (*Device PAN*).

*Diagrama: **Qué número queda en cada sistema.** Filas: la tienda, la pasarela, la red y el emisor. Con el número guardado tal cual, todos ven el número real. Con token del comercio, la tienda solo guarda `tok_…` y la pasarela mantiene la correspondencia en su bóveda. Con token de red, la tienda y la pasarela guardan un número sustituto, la red sabe a cuál PAN corresponde y el emisor recibe el PAN real más el criptograma que lo acompaña. Con el token del teléfono pasa lo mismo, salvo que el sustituto está ligado a ese aparato.* ([ver el diagrama](https://aaramirez.github.io/banca/16-pasarelas-de-pago.html#16-diagrama-4))

> **Laboratorio interactivo: Tokens**
>
> Elige qué guarda la tienda, deja que Patricia guarde su tarjeta y luego «roba» la base de datos de la tienda. Mira qué número quedó en cada sistema y qué puede hacer el ladrón con lo que se llevó.
>
> Antes de robar: ¿qué crees que podrá hacer el ladrón con lo que se lleve?
>
> Se usa en la página: https://aaramirez.github.io/banca/16-pasarelas-de-pago.html#16-lab-2

## Pagos recurrentes, tarjeta guardada y actualización automática de tarjetas vencidas

Suscripciones de música, el seguro mensual, la membresía del gimnasio: cobros que ocurren sin que el cliente esté. Las redes distinguen quién dispara el cobro:

- **Iniciado por el cliente** (*cardholder-initiated transaction*, CIT): Patricia está ahí, aprieta «Pagar» y puede autenticarse. Así empieza casi toda suscripción: el primer cobro se autentica y la tienda pide permiso para guardar la tarjeta.
- **Iniciado por el comercio** (*merchant-initiated transaction*, MIT): la tienda cobra más tarde según lo acordado, sin el cliente. Se envía referencia al primer cobro autorizado, para que el emisor sepa que no es una compra sorpresa.

Las tarjetas vencen o se reemplazan, y el cobro recurrente se cae. Para evitarlo, las redes ofrecen servicios de **actualización de cuentas** (*account updater*), como Visa Account Updater o Mastercard Automatic Billing Updater: el emisor informa el número o la fecha nuevos y los comercios inscritos los reciben. Con tokens de red el efecto es todavía más directo: el token sigue siendo el mismo y la red lo apunta a la tarjeta nueva.

Para el cliente es cómodo y a veces desconcierta: tras el robo de la cartera, Patricia recibirá una tarjeta nueva, y algunos cobros automáticos seguirán llegando a ella. Para el banco y la tienda la regla es pedir consentimiento claro y dar una forma fácil de cancelar.

Un cobro recurrente debe además sobrevivir a fallas: si la tienda no recibe respuesta, ¿reintenta o no? La respuesta técnica es la **idempotencia** (*idempotency*): la tienda envía con cada cobro una clave única, y si repite la petición con la misma clave, la pasarela devuelve el resultado anterior en vez de cobrar dos veces.

## Conciliación del comercio: lo que vendió, lo que le autorizaron y lo que le depositaron

Para el comercio, «aprobado» no significa «en mi cuenta». Hay tres momentos:

1. **Autorización**: el emisor reserva el monto del límite de Patricia. No se mueve dinero.
2. **Captura** (*capture*): la tienda confirma que cobra (a veces al despachar) y la transacción entra a liquidación.
3. **Liquidación** (*settlement*) y **depósito**: el adquirente paga al comercio, menos las comisiones, uno o varios días después (**D+1**, **D+2**, día siguiente o dos días después).

**Conciliar** (*reconciliation*) es comprobar que las tres cuentas cuadran. Un día de Hogar Ejemplo, con cifras simuladas:

| Concepto | Monto (USD) |
|---|---|
| Pedidos registrados por la tienda | 12 450,00 |
| Autorizados y capturados (uno de 129,90 fue rechazado) | 12 320,10 |
| Reembolsos | −89,00 |
| Comisión del adquirente y la pasarela (2,5 % de 12 320,10) | −308,00 |
| Depósito esperado en D+2 | 11 923,10 |

*Diagrama: **Tres columnas que deben cuadrar.** A la izquierda, lo que dice la tienda; en el centro, lo que dice la pasarela; a la derecha, lo que dice el banco en el estado de cuenta. Cada flecha une la misma transacción por su identificador. Las que no encuentran pareja son las excepciones: un pedido sin cobro, un cobro sin pedido, un depósito que no llega.* ([ver el diagrama](https://aaramirez.github.io/banca/16-pasarelas-de-pago.html#16-diagrama-5))

Las excepciones típicas: el cliente cerró el navegador antes de volver a la tienda, pero el cobro sí se hizo; el aviso de la pasarela se perdió; hay un contracargo que se descontó de un depósito; el monto difiere por comisiones. Por eso la tienda no debe confiar en lo que le muestra el navegador del cliente. La fuente es el **webhook** (aviso que la pasarela envía a un servidor del comercio cuando algo cambia) y, detrás, los **archivos de liquidación** (*settlement files*) del adquirente.

Un webhook puede llegar tarde, repetido o en desorden. La tienda lo trata como idempotente (procesa cada evento una sola vez, por su identificador) y verifica su **firma** (*signature*), para que nadie pueda avisarle de un pago que no existe.

### Práctica (en el navegador): Paga en una pasarela de prueba y mira qué le llega al comercio

Usa el modo de prueba de Stripe, una pasarela pública, como ejemplo del mercado. **Pide registro**: necesitas crear una cuenta gratuita (no pide datos bancarios para el modo de prueba); si prefieres no registrarte, haz la práctica siguiente, que no usa ninguna cuenta. **Nunca uses una tarjeta real**: el modo de prueba solo acepta los números publicados en su documentación. Abre también [webhook.site](https://webhook.site), que te da una dirección desechable que muestra lo que recibe; úsala solo con datos de prueba.

1. En webhook.site copia tu URL única.
2. En tu panel de Stripe, en modo de prueba, crea un destino de eventos (*webhook*) con esa URL y elige los eventos `payment_intent.succeeded`, `payment_intent.payment_failed` y `charge.succeeded`.
3. Crea un **enlace de pago** (*payment link*) con un producto de 129,90 USD y ábrelo.
4. Paga con `4242 4242 4242 4242` (aprobada), fecha futura y cualquier CVC.
5. Repite con `4000 0000 0000 0002` (rechazada) y con `4000 0000 0000 9995` (sin fondos).
6. Paga con `4000 0000 0000 3220` (pide 3-D Secure): en la ventana de desafío de prueba, acéptalo una vez y falla otra.
7. En el panel abre cada pago y busca el estado, el código de rechazo (*decline code*) y el identificador de la forma de pago (`pm_…`). En webhook.site mira los eventos que llegaron.

**Qué observar:** el comercio nunca ve el número completo, solo un identificador (el token), la marca y los últimos cuatro dígitos; el rechazo llega con un código (`generic_decline`, `insufficient_funds`); el 3-D Secure aparece como una ventana aparte antes del resultado; y el webhook llega al «comercio» aunque cierres la pestaña, por eso es la fuente para marcar un pedido como pagado.

### Práctica (en la terminal): La misma prueba sin cuenta: una pasarela simulada en Python

Si no quieres registrarte en ningún servicio, este programa hace de pasarela y de tienda a la vez en tu computadora, solo con la biblioteca estándar. Entrega un **token**, rechaza con códigos, firma el aviso con **HMAC** (*Hash-based Message Authentication Code*, código de autenticación de mensajes basado en hash: un sello que solo puede calcular quien conoce el secreto) y no cobra dos veces la misma petición. Las tarjetas son los números de prueba de arriba: no escribas uno real. Guarda esto como `pasarela.py`:

```
import hashlib, hmac, json, secrets

SECRETO = secrets.token_bytes(32)          # lo comparten la pasarela y la tienda
TARJETAS = {"4242424242424242": None,
            "4000000000000002": "generic_decline",
            "4000000000009995": "insufficient_funds"}
cobros = {}                                 # clave de idempotencia -> resultado
tokens = {}                                 # token -> número (solo en la pasarela)
pedidos_pagados = set()

def tokenizar(numero):
    token = "tok_" + secrets.token_hex(6)
    tokens[token] = numero
    return token

def firmar(cuerpo):
    return hmac.new(SECRETO, cuerpo, hashlib.sha256).hexdigest()

def cobrar(token, centavos, pedido, clave):
    if clave in cobros:
        print("  (clave repetida: se devuelve el resultado anterior)")
        return cobros[clave]
    motivo = TARJETAS.get(tokens[token], "invalid_number")
    evento = {"id": "evt_" + secrets.token_hex(4), "pedido": pedido,
              "centavos": centavos, "ultimos4": tokens[token][-4:],
              "estado": "rechazado" if motivo else "aprobado", "codigo": motivo}
    cuerpo = json.dumps(evento).encode()
    cobros[clave] = (evento, cuerpo, firmar(cuerpo))
    return cobros[clave]

def tienda_recibe(cuerpo, firma):
    if not hmac.compare_digest(firmar(cuerpo), firma):
        print("  tienda: firma inválida, se ignora el aviso")
        return
    evento = json.loads(cuerpo)
    if evento["estado"] == "aprobado":
        pedidos_pagados.add(evento["pedido"])
    print("  tienda:", evento["pedido"], evento["estado"], evento["codigo"] or "")

for numero, pedido in zip(TARJETAS, ["A-1", "A-2", "A-3"]):
    token = tokenizar(numero)
    evento, cuerpo, firma = cobrar(token, 12990, pedido, "clave-" + pedido)
    print(pedido, token, "****" + evento["ultimos4"])
    tienda_recibe(cuerpo, firma)

print("Reintento del pedido A-1")
tienda_recibe(*cobrar(tokenizar("4242424242424242"), 12990, "A-1", "clave-A-1")[1:])

print("Aviso falsificado para A-2")
evento, cuerpo, firma = cobros["clave-A-2"]
tienda_recibe(cuerpo.replace(b"rechazado", b"aprobado"), firma)

print("Cobros creados:", len(cobros), " pedidos pagados:", sorted(pedidos_pagados))
```

Ejecútalo:

```
# Windows (PowerShell)
py pasarela.py

# macOS y Linux
python3 pasarela.py
```

1. Mira qué ve la tienda de cada tarjeta: el token y los últimos cuatro dígitos.
2. Cambia `"clave-A-1"` en el reintento por `"clave-nueva"` y vuelve a correrlo. ¿Cuántos cobros quedan?

**Qué observar:** salen tres pedidos (uno aprobado y dos rechazados, con `generic_decline` e `insufficient_funds`); el reintento con la misma clave no crea otro cobro, y por eso quedan 3; el aviso alterado se ignora porque la firma ya no coincide, así que solo A-1 queda pagado. Con la clave nueva aparecen 4 cobros: la misma compra se habría cobrado dos veces.

## Otros medios en la misma pasarela: transferencias, QR, billeteras y compra ahora, paga después

La página de pago de una tienda suele ofrecer más que la tarjeta. La pasarela conecta cada **medio de pago** (*payment method*) con su propia red:

- **Transferencia inmediata o desde la cuenta**: el cliente paga de su banco a la tienda, sin tarjeta. En el curso, por PagoAhora, el sistema de pagos inmediatos del banco central; lo ves en [Pagos locales](https://aaramirez.github.io/banca/18-pagos-locales.html).
- **QR** (*Quick Response*, respuesta rápida): la tienda muestra un código que el cliente escanea con la app de su banco.
- **Billeteras** (*wallets*): una app o el teléfono guarda la tarjeta con un token o mantiene un saldo propio.
- **Compra ahora, paga después** (*Buy Now, Pay Later*, BNPL): un proveedor paga a la tienda y el cliente le devuelve en cuotas. Es crédito, aunque parezca un medio de pago: hay que evaluar al cliente y avisarle el costo si no paga a tiempo.

Cada medio tiene su propio tiempo de confirmación, costo, forma de reembolso y riesgo de fraude. Una transferencia inmediata no tiene contracargo como las tarjetas, así que el comercio cobra con más certeza y el cliente tiene menos protección si algo sale mal. La pasarela esconde esas diferencias detrás de una sola **API** y un solo informe de conciliación.

El comercio electrónico a fondo (integración de una pasarela, facilitadores de pago, ruteo entre adquirentes, fraude del comercio y contracargos) está en [Pasarelas de pago](https://aaramirez.github.io/pasarelas-de-pago/temario.html). Aquí te llevas el mapa: quién recibe la tarjeta, cómo se autentica, qué queda guardado y cómo se cuadra el dinero.

> **Un caso real.** Una tienda en línea de la región marcaba los pedidos como pagados cuando el navegador del cliente volvía a la página de «gracias». Durante una campaña, miles de personas pagaron desde el teléfono y cerraron la pestaña antes de volver: se les cobró y sus pedidos quedaron «pendientes». Además, alguien descubrió que abrir la dirección de la página de «gracias» marcaba como pagado un pedido sin cobro. La corrección fue la de siempre: marcar como pagado solo cuando llega el aviso firmado de la pasarela, y conciliar cada noche contra los archivos del adquirente.

> **En la práctica.** Si atiendes reclamos en un banco, pide siempre el identificador del cobro, la fecha y los últimos cuatro dígitos; nunca el número completo ni el CVC. Si trabajas con comercios, pregunta cómo marcan un pedido como pagado y quién concilia cada día. Si eres de tecnología, revisa qué scripts corren en la página de pago.

**Lo que te llevas:** en línea no hay chip que firme: la seguridad la ponen la autenticación del cliente, los tokens y la regla de quién paga el fraude.

### Pruébate

- **¿Quién deposita el dinero al comercio: la pasarela, el adquirente o la red?**
  Respuesta: El adquirente (o el PSP que actúa en su lugar), que tiene el contrato con el comercio. La pasarela solo lleva los datos y la red conecta adquirentes con emisores.
- **¿Por qué un campo de tarjeta en un marco de la pasarela reduce el alcance de PCI pero no lo elimina?**
  Respuesta: Porque los datos no pasan por el sistema de la tienda, pero su página sigue pudiendo cargar un script malicioso que los copie, por eso hay requisitos sobre la integridad de la página.
- **En 3-D Secure 2, ¿qué diferencia hay entre sin fricción y desafío?**
  Respuesta: Sin fricción, el emisor autentica con los datos del contexto sin preguntar; con desafío, pide una prueba al cliente, como aprobar en la app.
- **¿Qué pasa con el fraude si la compra va autenticada?**
  Respuesta: La responsabilidad pasa en general del comercio al emisor (cambio de responsabilidad), aunque no cubre reclamos como mercadería no recibida.
- **¿Por qué un token de red sigue sirviendo si al cliente le reemplazan la tarjeta?**
  Respuesta: Porque el comercio guarda el token, no el número real, y la red actualiza la correspondencia con la tarjeta nueva.
- **¿Por qué la tienda no debe marcar el pedido como pagado porque el navegador volvió a la página de gracias?**
  Respuesta: Porque el navegador se puede cerrar o manipular; la confirmación confiable es el aviso firmado de la pasarela y la conciliación.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se calcula paso a paso el dígito de Luhn y qué errores de tecleo no detecta?
   Pista: busca «algoritmo de Luhn limitaciones».
2. ¿Qué es un código de categoría de comercio (MCC) y por qué cambia la comisión?
   Pista: busca «ISO 18245 merchant category code».
3. ¿Qué plazos fijan las redes para que un cliente reclame un contracargo?
   Pista: mira las reglas de reclamos que publica tu red de tarjetas.
4. ¿Qué hace en una página de pago una **CSP** (*Content Security Policy*, política de seguridad del contenido)?
   Pista: busca «CSP script-src payment page».
5. ¿Qué exenciones de la autenticación reforzada hay además del monto bajo y el riesgo bajo, y quién puede pedir cada una?
   Pista: busca «SCA exemptions trusted beneficiaries corporate payments».

### Para saber más

- [EMVCo: 3-D Secure (inglés)](https://www.emvco.com/emv-technologies/3-d-secure/) · norma
- [EMVCo: tokenización de pagos (inglés)](https://www.emvco.com/emv-technologies/payment-tokenisation/) · norma
- [PCI SSC: cambios al SAQ A de enero de 2025 (inglés)](https://blog.pcisecuritystandards.org/important-updates-announced-for-merchants-validating-to-self-assessment-questionnaire-a) · lectura
- [Stripe: tarjetas y escenarios de prueba (inglés)](https://docs.stripe.com/testing) · referencia
- [Stripe: cómo recibir webhooks (inglés)](https://docs.stripe.com/webhooks) · referencia
