---
titulo: "Tarjetas y redes de tarjetas: emisor, adquirente, procesador y red"
curso: "Cómo funciona un banco"
posicion: "Capítulo 12 de 24"
url: https://aaramirez.github.io/banca/12-tarjetas-y-redes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Tarjetas y redes de tarjetas: emisor, adquirente, procesador y red

*Patricia paga 86,40 en el supermercado y en un par de segundos el terminal dice «aprobada». En ese instante nadie movió dinero: solo hubo una promesa. Este capítulo presenta a quienes participan, cómo la red sabe a quién preguntar, quién cobra cada centavo y qué pasa cuando la clienta desconoce una compra.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/12-tarjetas-y-redes.html.

Sábado 6 de marzo de 2027. Patricia hace la compra de la semana en **Supermercados La Plaza**: 86,40 dólares. Introduce su tarjeta de débito, la `4555 0110 5862 2208`, teclea el **PIN** (*Personal Identification Number*, número de identificación personal) y, antes de que el cajero termine de guardar las bolsas, la pantalla dice **Aprobada**. El dinero no salió todavía de su banco hacia el supermercado. Lo que ocurrió es que una cadena de sistemas se preguntó, en menos de dos segundos, si podía confiar en esa compra, y apartó el monto de su saldo.

*Diagrama: **El modelo de cuatro partes en la compra de Patricia.** Abajo, las dos personas: la tarjetahabiente (Patricia) y el comercio (Supermercados La Plaza). Arriba, sus bancos: a la izquierda el emisor, Banco Ejemplo, con su procesador, Procesadora Ejemplo; a la derecha el adquirente, Adquirencia Ejemplo. En medio, la red de la tarjeta (Visa como ejemplo del mercado). Las flechas continuas son el mensaje de la autorización, que va del comercio al emisor y vuelve; las punteadas son el dinero, que viaja días después.* ([ver el diagrama](https://aaramirez.github.io/banca/12-tarjetas-y-redes.html#12-diagrama-1))

## El modelo de cuatro partes: tarjetahabiente, comercio, adquirente y emisor

Para pagar con tarjeta hacen falta cuatro participantes y alguien que los conecte:

| Participante | Qué hace | En la compra de Patricia |
|---|---|---|
| **Tarjetahabiente** (*cardholder*) | tiene la tarjeta y ordena el pago | Patricia |
| **Comercio** (*merchant*) | vende y recibe el pago | Supermercados La Plaza |
| **Emisor** (*issuer*) | el banco que dio la tarjeta; decide si aprueba | Banco Ejemplo |
| **Adquirente** (*acquirer*) | la entidad que da servicio al comercio y le paga | Adquirencia Ejemplo |
| **Red** (*card network* o *scheme*) | pone las reglas y conecta emisores con adquirentes | Visa, como ejemplo; Mastercard es otra |

Los dos bancos no se conocen necesariamente, y el comercio no sabe nada del emisor. La red resuelve eso: cada uno se conecta a ella una sola vez, sigue sus reglas y puede hacer negocios con millones de otros. No presta el dinero ni es dueña de la cuenta: define el formato de los mensajes, los plazos, las disputas y cuánto se cobra.

> **Imagínalo así.** La red es como el correo internacional. No necesitas un acuerdo con cada país para mandar una carta: entregas la tuya al correo local, que sigue reglas comunes, y la recibe el correo del destino. Cada uno cobra su parte del servicio.

## El modelo de tres partes y las redes locales de débito

En el **modelo de tres partes** (*three-party*), una misma empresa hace de red, de emisor y de adquirente: emite la tarjeta, firma con el comercio y cobra todo. American Express es el ejemplo público clásico, aunque hoy también trabaja con bancos asociados. Como hay un solo actor, no necesita un *intercambio* entre bancos.

Muchos países tienen además una **red local de débito** (*domestic debit network*): un ***switch*** (conmutador: el sistema que recibe cada pago y lo envía al banco que corresponde) nacional que mueve los pagos con débito entre bancos sin salir del país, con sus propias reglas y comisiones. En el mundo de este curso esa pieza es **Red Enlace**, la red interbancaria y de cajeros. Una tarjeta puede llevar el logo de una red local y el de una internacional, y el adquirente o el comercio elegir por cuál enrutar según las reglas del país. Para el curso, la compra de Patricia va por la red internacional.

*Diagrama: **Tres formas de conectar a las partes.** Cuatro partes: emisor y adquirente son entidades distintas que se hablan por una red. Tres partes: una sola empresa emite y adquiere. Red local de débito: emisor y adquirente se hablan por un switch nacional. En las tres, el comercio y la clienta ven lo mismo: acercan la tarjeta y reciben una respuesta.* ([ver el diagrama](https://aaramirez.github.io/banca/12-tarjetas-y-redes.html#12-diagrama-2))

## El procesador: quien opera la tecnología por cuenta del otro

Operar tarjetas exige sistemas que funcionen día y noche, certificados por las redes y protegidos según normas estrictas. Por eso muchos bancos contratan un **procesador** (*processor*): una empresa que opera la tecnología **por cuenta** del emisor o del adquirente. Banco Ejemplo usa **Procesadora Ejemplo**: es ella la que recibe el mensaje de la red, verifica el PIN y el chip, aplica límites y consulta el motor de fraude, antes de preguntarle al **core** (*core banking system*, el sistema central que lleva las cuentas) del banco si hay saldo.

Contratar no traspasa la responsabilidad: ante el regulador y ante Patricia sigue respondiendo Banco Ejemplo. El procesador del lado adquirente hace lo propio con los terminales y el comercio. Cómo se procesa por dentro está en [Procesadores de tarjetas](https://aaramirez.github.io/procesadores-de-tarjetas/temario.html).

## Débito, crédito y prepago: de dónde sale el dinero

La tarjeta puede parecer igual; lo que cambia es el dinero que hay detrás.

| Tipo | De dónde sale | Cuándo | Ejemplo |
|---|---|---|---|
| **Débito** (*debit*) | de tu cuenta | se aparta al autorizar y se carga al compensar | la compra de 86,40 |
| **Crédito** (*credit*) | de un préstamo del banco, hasta un límite | se paga después, con o sin intereses | la tarjeta 4417, límite 3 000 |
| **Prepago** (*prepaid*) | de un saldo que se cargó antes | se descuenta del saldo cargado | una tarjeta de regalo o de viaje |

Patricia tiene dos tarjetas: la de débito y la de crédito (terminada en **4417**, límite 3 000, emitida en febrero de 2027). La segunda es un préstamo rotativo: el producto y su cobro están en [El crédito de punta a punta](https://aaramirez.github.io/banca/04-el-credito-de-punta-a-punta.html).

## El número de la tarjeta: BIN o IIN, Luhn y cómo la red sabe a quién preguntar

El número impreso o guardado en el chip se llama **PAN** (*Primary Account Number*, número principal de cuenta). No es arbitrario:

- Los primeros dígitos son el **BIN** (*Bank Identification Number*, número de identificación del banco), que hoy se llama formalmente **IIN** (*Issuer Identification Number*, número de identificación del emisor, norma ISO/IEC 7812). Dicen quién emitió la tarjeta. La revisión de 2017 lo alargó de seis a ocho dígitos, y Visa y Mastercard adoptaron los ocho dígitos a partir de abril de 2022; muchas tarjetas siguen con seis.
- Los dígitos del medio identifican la cuenta dentro del emisor.
- El último es el **dígito verificador** (*check digit*), que se calcula con el **algoritmo de Luhn**.

El BIN de ejemplo de Banco Ejemplo es **455501** (ficticio). Cuando el adquirente recibe la tarjeta, mira el BIN en una tabla, sabe qué red corresponde y la red sabe qué emisor. El primer dígito ya da una pista: las tarjetas Visa empiezan con 4 y muchas Mastercard con 5.

**Luhn** detecta errores de tecleo, no fraudes. Se hace así, de derecha a izquierda: se deja el último dígito tal cual, se **duplica** el siguiente (si pasa de 9, se le restan 9), y así alternando; se suma todo y la suma debe terminar en 0.

*Diagrama: **El número de Patricia, por partes.** El BIN 455501, la cuenta en el medio y el dígito verificador 8 al final. Debajo, el cálculo de Luhn: los dígitos, cuáles se duplican (en las posiciones alternas contando desde la derecha) y la suma, que termina en cero. Un número de ejemplo, ficticio.* ([ver el diagrama](https://aaramirez.github.io/banca/12-tarjetas-y-redes.html#12-diagrama-3))

> **Laboratorio interactivo: Luhn y BIN: ¿a quién pregunta la red?**
>
> Escribe un número de tarjeta (usa los de ejemplo, nunca una tarjeta real), adivina si el dígito verificador cuadra y luego verifica. El laboratorio tiene una pequeña tabla de BIN ficticios.
>
> Usa los ejemplos o inventa dígitos. **Nunca escribas una tarjeta real.**
>
> Se usa en la página: https://aaramirez.github.io/banca/12-tarjetas-y-redes.html#12-lab-3

### Práctica (en la terminal): Calcula el dígito verificador de Luhn en Python

Con Python 3, sin librerías. Guarda este código como `luhn.py` en una carpeta vacía y ejecútalo.

```
def luhn_ok(pan):
    suma = 0
    for i, c in enumerate(reversed(pan)):
        d = int(c)
        if i % 2 == 1:
            d *= 2
            if d > 9:
                d -= 9
        suma += d
    return suma % 10 == 0

for pan in ["4555011058622208", "4555011356984417", "4555011356984418", "4555011356984471"]:
    print(pan, "ok" if luhn_ok(pan) else "NO")
```

```
# Windows
py luhn.py

# macOS y Linux
python3 luhn.py
```

**Qué observar:** las dos tarjetas de Patricia pasan; la tercera, con un solo dígito cambiado, falla, y la cuarta, con dos dígitos intercambiados, también. Luhn detecta todos los errores de un solo dígito y casi todos los intercambios de vecinos (no detecta el de `09` por `90`). Pasar Luhn no significa que la tarjeta exista ni que tenga fondos.

## Autorización, compensación y liquidación: decir que sí en línea y mover el dinero después

Una compra con tarjeta tiene tres tiempos distintos:

1. **Autorización** (*authorization*): en línea, en segundos. El emisor responde si aprueba y **aparta** el monto del saldo disponible.
2. **Compensación** (*clearing*): después, en lote. El adquirente envía a la red el detalle de las ventas confirmadas; la red se lo reparte a cada emisor y calcula lo que cada uno debe.
3. **Liquidación** (*settlement*): se mueve el dinero. Los emisores pagan a la red el neto, la red paga a los adquirentes y el adquirente abona al comercio, descontando su comisión, según su contrato (por ejemplo al día siguiente).

*Diagrama: **Autorizar hoy, cobrar después.** Cinco participantes: terminal, adquirente, red, procesador y core. El sábado, en segundos, ① a ④ la solicitud va hasta el emisor, se comprueba la tarjeta, el fraude y el saldo, y ⑤ vuelve «aprobada». El core aparta 86,40. Al cierre del día, ⑥ el comercio envía su lote y el adquirente lo manda a la red. El día hábil siguiente, ⑦ la red calcula el neto y ⑧ el dinero se mueve. Entonces el apartado de Patricia se convierte en cargo definitivo.* ([ver el diagrama](https://aaramirez.github.io/banca/12-tarjetas-y-redes.html#12-diagrama-4))

El mensaje que viaja se llama **ISO 8583**, y sus campos se ven uno por uno en [ISO 8583](https://aaramirez.github.io/banca/13-iso-8583.html). En el código de respuesta, `00` es aprobada y `51`, fondos insuficientes. El motor de fraude del banco tiene **50 milisegundos** para opinar dentro de la autorización (ver [Detección de fraude](https://aaramirez.github.io/banca/23-deteccion-de-fraude.html)). En el viernes de quincena a las 19:00, Banco Ejemplo y su procesador llegan a unas 350 transacciones por segundo.

Si el terminal no recibe la respuesta, manda un **reverso** (*reversal*) para que el banco no deje apartado un dinero que la compra no usó. El mensaje de autorización y el apartado no son el cargo: el cargo final llega en la compensación, y puede diferir (un hotel o una estación de gasolina apartan un monto estimado y luego cobran el real).

> **Laboratorio interactivo: Sigue la compra del supermercado**
>
> Avanza la compra paso a paso: terminal, adquirente, red, emisor, respuesta y, el día siguiente, el archivo de compensación. Cambia la situación (saldo insuficiente, sospecha de fraude) y adivina en qué paso se corta antes de avanzar.
>
> Saldos y tiempos de ejemplo. Antes de avanzar, di en qué paso crees que se cortará.
>
> Se usa en la página: https://aaramirez.github.io/banca/12-tarjetas-y-redes.html#12-lab-1

## Quién cobra qué: tasa de descuento, intercambio y comisión de la red

El comercio no recibe los 86,40 completos. Paga una **tasa de descuento** (*merchant discount rate*, MDR) a su adquirente, y esa comisión se reparte:

- **Intercambio** (*interchange fee*): va del adquirente al **emisor**. Lo fija la red o la ley. Paga el riesgo, la emisión y los beneficios del tarjetahabiente. Es la parte más grande en muchos mercados.
- **Comisión de la red** (*scheme fee*): lo que cobra la red por usarla.
- **Margen del adquirente:** lo que le queda.

*Diagrama: **El reparto de 86,40, con valores de ejemplo.** El comercio entrega la compra y paga una tasa de descuento del 1,50 % (1,30); recibe 85,10. De esos 1,30, el intercambio (0,80 %, 0,69) va al emisor, la comisión de red (0,15 %, 0,13) a la red y el resto (0,48) se queda con el adquirente. Los porcentajes son inventados: cada contrato y cada país tienen los suyos.* ([ver el diagrama](https://aaramirez.github.io/banca/12-tarjetas-y-redes.html#12-diagrama-5))

Muchos países ponen topes al intercambio. La Unión Europea, por ejemplo, lo limitó en 2015 a 0,2 % en débito y 0,3 % en crédito para tarjetas de consumo (Reglamento (UE) 2015/751), y en Estados Unidos hay un tope para los emisores grandes de débito (*Regulation II*). En países sin tope, el comercio pequeño suele pagar más y negocia con menos fuerza.

> **Laboratorio interactivo: ¿Quién se queda con qué?**
>
> Mueve el monto, la tasa de descuento y el intercambio. Antes de mover, apuesta: si el intercambio baja, ¿quién gana? Luego mira cuánto reciben el comercio, el adquirente, la red y el emisor.
>
> Modelo simplificado: la red cobra al adquirente; en la práctica también cobra al emisor y hay cargos fijos.
>
> Se usa en la página: https://aaramirez.github.io/banca/12-tarjetas-y-redes.html#12-lab-2

## Contracargos y disputas: cuando la clienta desconoce una compra

Si Patricia ve en su estado una compra que no hizo, o un cargo repetido, **disputa** (*dispute*). El emisor investiga y, si la queja tiene fundamento, inicia un **contracargo** (*chargeback*): devuelve el dinero tomándolo del adquirente, que a su vez lo cobra al comercio. El comercio puede responder con pruebas (la **representación**, *representment*), y si no hay acuerdo, decide la red (**arbitraje**, *arbitration*).

Los plazos y los códigos de motivo los pone cada red y suelen contarse en meses desde la compra; conviene reclamar apenas se ve el cargo. Hay motivos típicos: fraude (no reconozco la compra), error de procesamiento (cargo duplicado o por otro monto) y disputas del consumidor (no llegó lo que compré).

*Diagrama: **El camino de un contracargo.** ① Patricia desconoce la compra y avisa a su banco. ② El emisor la investiga y abre el contracargo. ③ La red lo entrega al adquirente. ④ El adquirente pide pruebas al comercio. ⑤ Si el comercio prueba la compra, devuelve el caso con la representación; si no, pierde el dinero. ⑥ Si siguen en desacuerdo, la red arbitra.* ([ver el diagrama](https://aaramirez.github.io/banca/12-tarjetas-y-redes.html#12-diagrama-6))

En el comercio en línea, donde no hay chip ni PIN, quien paga el fraude depende mucho de si hubo autenticación del tarjetahabiente; ese «cambio de responsabilidad» se ve en [Pasarelas de pago](https://aaramirez.github.io/banca/16-pasarelas-de-pago.html).

La emisión y el procesamiento de tarjetas a fondo están en [Procesadores de tarjetas](https://aaramirez.github.io/procesadores-de-tarjetas/temario.html): de aquí te llevas quién es quién, el número y el reparto; allá encontrarás cómo se emite una tarjeta y cómo funciona por dentro el sistema que autoriza.

> **Un caso real.** Un comercio de la región vio crecer los contracargos por «cargo duplicado» después de actualizar sus terminales. La causa no era fraude: cuando la respuesta del banco tardaba, el cajero repetía la venta y el primer intento, que también había sido aprobado, no se reversaba. Bastó con que el terminal mandara el reverso automático antes de permitir un nuevo intento.

> **En la práctica.** Si tu área negocia con un adquirente, pide el desglose de la comisión en tres partes (intercambio, red y margen) y el plazo de abono. Si atiendes reclamos, distingue un apartado que aún no se cobró de un cargo definitivo: muchos «me cobraron dos veces» son un apartado y un cargo del mismo pago, y se resuelven solos al compensar.

**Lo que te llevas:** autorizar es decir «sí» en tiempo real; cobrar y repartir el dinero pasa después, en lote, y cada parte cobra su tajada.

### Pruébate

- **¿Cuáles son las cuatro partes y quién es cada una en la compra de Patricia?**
  Respuesta: Tarjetahabiente (Patricia), comercio (Supermercados La Plaza), emisor (Banco Ejemplo) y adquirente (Adquirencia Ejemplo); la red las conecta.
- **¿Qué pasa con el saldo entre la autorización y la compensación?**
  Respuesta: El monto queda apartado y baja el saldo disponible, pero el cargo definitivo llega con la compensación.
- **¿Qué comprueba el algoritmo de Luhn y qué no?**
  Respuesta: Que no haya un error de tecleo en el número; no comprueba que la tarjeta exista, que tenga fondos ni que sea de quien la usa.
- **¿Quién recibe el intercambio y quién lo paga?**
  Respuesta: Lo paga el adquirente (con cargo a la tasa de descuento del comercio) y lo recibe el emisor.
- **¿Qué es un contracargo?**
  Respuesta: La devolución forzada de un pago que el emisor inicia cuando el tarjetahabiente lo disputa con fundamento; el adquirente la cobra al comercio, que puede responder con pruebas.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un código de categoría de comercio (MCC) y para qué lo usan la red, el emisor y el adquirente?
   Pista: busca «merchant category code ISO 18245».
2. ¿Qué es la conversión dinámica de moneda (DCC) en un terminal y por qué conviene rechazarla muchas veces?
   Pista: busca «dynamic currency conversion».
3. Después de la preautorización de un hotel, ¿cuánto tarda en liberarse lo que no se cobró?
   Pista: busca «preauthorization hold release card».
4. ¿Qué dice la regulación de algún país o región sobre quién elige la red en una tarjeta de marca compartida (*co-badged*)?
   Pista: busca «co-badged card choice of brand regulation».

### Para saber más

- [Reglamento (UE) 2015/751 sobre las comisiones de intercambio, texto conservado en el Reino Unido (inglés)](https://www.legislation.gov.uk/eur/2015/751) · norma
- [Regulation II: comisiones de débito en Estados Unidos (Reserva Federal, inglés)](https://www.federalreserve.gov/paymentsystems/regii-about.htm) · referencia
- [El paso a BIN de ocho dígitos (Deloitte, inglés)](https://www.deloitte.com/us/en/services/consulting/articles/8-digit-bin-expansion.html) · lectura
- [Algoritmo de Luhn (Wikipedia)](https://es.wikipedia.org/wiki/Algoritmo_de_Luhn) · lectura
- [Cómo disputar un cargo en una tarjeta de crédito (CFPB, inglés)](https://www.consumerfinance.gov/ask-cfpb/how-do-i-dispute-a-charge-on-my-credit-card-bill-en-61/) · lectura
