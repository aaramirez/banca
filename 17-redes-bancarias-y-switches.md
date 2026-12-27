---
titulo: "Redes bancarias y switches: la tubería entre bancos"
curso: "Cómo funciona un banco"
posicion: "Capítulo 17 de 24"
url: https://aaramirez.github.io/banca/17-redes-bancarias-y-switches.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Redes bancarias y switches: la tubería entre bancos

*Viernes de quincena a las 19:00 y 350 transacciones de tarjeta por segundo. Este capítulo mira la tubería que las lleva: el switch que decide a dónde va cada mensaje, los enlaces duplicados, las claves de cada salto y qué pasa cuando algo se corta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/17-redes-bancarias-y-switches.html.

Viernes 30 de abril de 2027, 19:00. Es día de cobro: a Patricia Rojas le acaban de abonar su sueldo y, como a miles de personas, se le ocurre sacar efectivo. Mete su tarjeta de débito en un cajero de **Banco Austral** y pide 100 dólares. El cajero no es de su banco: no sabe quién es ella ni cuánto tiene. Tiene que preguntárselo a Banco Ejemplo, y la pregunta tiene que llegar, con su respuesta, en un par de segundos.

A esa hora Banco Ejemplo y sus redes llevan el **pico**: 350 transacciones de tarjeta por segundo. Ninguna puede perderse ni cobrarse dos veces. **Fidel Ledezma**, el arquitecto de sistemas del banco, lo resume así: «Nadie nota la tubería hasta que se tapa». Este capítulo es la tubería.

## La analogía de la central de correos: recibir, clasificar y enviar cada mensaje al destino correcto

> **Imagínalo así.** Una oficina central de correos no escribe las cartas ni las lee. Las recibe de muchos remitentes, mira el código postal, las clasifica y las manda por el camino que les toca. Si un camión se avería, usa otro. Si una dirección no existe, la devuelve con una nota. Un **switch transaccional** hace exactamente eso con mensajes de dinero.

El **switch transaccional** (*transaction switch*) es el sistema que recibe mensajes de pago de muchos orígenes (cajeros, terminales, app, pasarelas, redes, otros bancos), decide a dónde va cada uno, lo adapta al idioma del destino y vigila que la respuesta vuelva a tiempo. No guarda el dinero: eso es trabajo del *core* (el capítulo [Core bancario](https://aaramirez.github.io/banca/06-core-bancario.html)) y del sistema de tarjetas.

Cuidado con la palabra: en redes de computadoras, un *switch* es el aparato que reparte tramas dentro de una oficina (ver [Redes de computadoras](https://aaramirez.github.io/redes-de-computadoras/03-enlace-y-ethernet.html)). El switch transaccional es un programa que corre en servidores, muchas capas más arriba.

*Diagrama: **La central de correos de los pagos.** En el centro, el *switch* de Banco Ejemplo. A la izquierda, los orígenes: cajeros propios, terminales, la app y la pasarela. A la derecha, los destinos: la red internacional de tarjetas, **Red Enlace** (la red interbancaria y de cajeros del país), la cámara de compensación y el banco central, y el mundo por **SWIFT** (*Society for Worldwide Interbank Financial Telecommunication*, la red de mensajería entre bancos). Debajo, el *core*, el sistema de tarjetas y el motor de fraude a los que el switch consulta. El retiro de Patricia entra por el cajero de Banco Austral, llega por Red Enlace y termina en el sistema de tarjetas y el *core* de Banco Ejemplo.* ([ver el diagrama](https://aaramirez.github.io/banca/17-redes-bancarias-y-switches.html#17-diagrama-1))

El retiro de Patricia recorre este camino: el cajero de Banco Austral pide al switch de Austral; este ve que la tarjeta no es suya y la manda a Red Enlace; Red Enlace la entrega a Banco Ejemplo; el switch de Banco Ejemplo la pasa a Procesadora Ejemplo, que procesa sus tarjetas; se consulta el motor de fraude y el saldo en el *core*; y la respuesta vuelve por donde vino. En un día normal todo ocurre en menos de dos segundos.

## El *switch* transaccional: enrutamiento por BIN o por banco, traducción de formatos y control de tiempos

El switch hace tres trabajos.

### Enrutar

Las tarjetas empiezan con un **BIN** (*Bank Identification Number*, número de identificación del banco; la norma hoy lo llama IIN, *Issuer Identification Number*): los primeros dígitos, que dicen qué banco las emitió. El BIN ficticio de Banco Ejemplo es `455501`. El switch consulta una **tabla de enrutamiento** (*routing table*): para cada prefijo, qué ruta usar, con una ruta de respaldo. En una transferencia, en vez del BIN se enruta por el código del banco destino.

Si la tabla no tiene ese prefijo, el switch no lo descarta en silencio: contesta con un rechazo, que en **ISO 8583** (la norma de la Organización Internacional de Normalización para los mensajes de tarjetas) suele ser el código de respuesta `92` (no se encontró la ruta hacia la institución). Si el destino está caído, responde `91` (emisor o switch fuera de servicio). El origen recibe siempre una respuesta.

### Traducir

No todos hablan igual. El cajero usa un formato propio, la red de tarjetas ISO 8583 con sus propias variantes, el *core* puede pedir un mensaje **XML** (*Extensible Markup Language*, lenguaje de marcado extensible) o una llamada a una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) y los pagos entre bancos usan **ISO 20022**, el estándar de mensajes financieros en XML. El switch convierte de uno a otro, campo por campo, con tablas de mapeo. Un error aquí suele ser sutil: un monto que se interpreta con otro número de decimales o un campo que se trunca. El mensaje de autorización se ve en el capítulo [ISO 8583](https://aaramirez.github.io/banca/13-iso-8583.html).

### Controlar los tiempos

Cada petición lleva un reloj. Si el destino no contesta antes del límite, el switch decide qué hacer. Ojo: **no contestar no es lo mismo que rechazar**. Puede que el emisor haya aprobado y solo se perdiera la respuesta. Para que el dinero no quede descontado sin entregar, el switch envía un **reverso** (*reversal*, mensajes `0400` y `0420`), que anula la operación, y lo repite hasta que el otro lado confirma.

*Diagrama: **Cuando la respuesta no llega.** Participantes: el cajero, el switch y el emisor. ① El switch envía la solicitud financiera `0200` y arranca el reloj. ② El emisor aprueba, descuenta y contesta, pero la respuesta se pierde en la red. ③ Se cumple el límite de tiempo: el switch contesta al cajero que no se pudo (y el cajero no entrega el billete). ④ El switch envía el reverso `0400` al emisor, que devuelve el monto. ⑤ Si no hay acuse del reverso, lo reintenta. Lo que llega tarde (la respuesta original) se registra y se descarta.* ([ver el diagrama](https://aaramirez.github.io/banca/17-redes-bancarias-y-switches.html#17-diagrama-2))

El cajero usa mensajes `0200`/`0210` cuando la autorización y el cargo van en un solo paso, y `0100`/`0110` cuando solo reserva; el capítulo [ISO 8583](https://aaramirez.github.io/banca/13-iso-8583.html) lo explica. Los mensajes de gestión de la conexión, como el saludo y la comprobación de que el otro lado sigue vivo (`0800`/`0810`), los manda el propio switch cada cierto tiempo.

Ahora prueba tu propio switch.

> **Laboratorio interactivo: Enrutador**
>
> Manda veinte transacciones con distintos BIN y bancos destino. Antes de enviar cada una, elige a qué red crees que va. Quita rutas de la tabla y mira qué respuesta recibe el origen cuando el switch no tiene por dónde mandarla.
>
> Rutas cargadas en el switch de Banco Ejemplo (desmarca para quitarlas):
>
> ¿A dónde crees que la mandará?
>
> Se usa en la página: https://aaramirez.github.io/banca/17-redes-bancarias-y-switches.html#17-lab-1

## Interconexión: redes de tarjetas, *switch* nacional, cámara de compensación, banco central y SWIFT

Un banco se conecta con varios mundos distintos, cada uno con su contrato, su formato y su horario:

| Destino | Para qué | Cómo suele hablar |
|---|---|---|
| Redes de tarjetas (Visa, Mastercard) | Autorizar y liquidar compras y retiros con tarjeta | ISO 8583, en línea, a toda hora |
| *Switch* nacional (**Red Enlace**, en el caso) | Cajeros y débito entre bancos del país | ISO 8583 o su variante |
| **Cámara de compensación** (*Automated Clearing House*, ACH) | Lotes de transferencias y débitos | Archivos, en ventanas |
| Banco central: **LBTR** (liquidación bruta en tiempo real; en inglés, RTGS, *Real-Time Gross Settlement*) y pagos inmediatos (**PagoAhora**) | Liquidar entre bancos; pagos al instante | ISO 20022 u otros formatos definidos por el banco central |
| **SWIFT** | Mensajes a bancos de otros países | Mensajes MT (*Message Type*, el formato antiguo de SWIFT) y MX (los nuevos, en ISO 20022) sobre una red propia |

Los mensajes que llevan **información** (una autorización, una orden) y los que **liquidan** el dinero no siempre viajan juntos: en tarjetas, la autorización es inmediata y la liquidación ocurre después. La cámara, el LBTR y los pagos inmediatos se ven en [Pagos locales](https://aaramirez.github.io/banca/18-pagos-locales.html), y SWIFT en [Transferencias internacionales](https://aaramirez.github.io/banca/19-transferencias-internacionales.html).

Muchos bancos no se conectan a todo directamente: un **procesador** (Procesadora Ejemplo, para las tarjetas) o una **agencia de servicios** (*service bureau*) mantiene las conexiones por ellos. Se gana rapidez para arrancar y se pierde control: el contrato debe decir cuánto tiempo pueden estar caídos y qué datos ven.

## Redes privadas y enlaces: circuitos dedicados, MPLS y VPN, con doble proveedor

El dinero no viaja por «el internet normal», al menos no sin protección. Las conexiones usuales son:

- **Circuito dedicado** (*leased line*): una línea alquilada solo para ese banco, de ancho fijo y predecible, y cara.
- **MPLS** (*Multiprotocol Label Switching*, conmutación de etiquetas multiprotocolo): el proveedor de telecomunicaciones crea una red privada virtual dentro de su propia red, con prioridades para el tráfico de pagos.
- **VPN** (*Virtual Private Network*, red privada virtual): un túnel cifrado sobre internet. Es más barata y suele usarse como respaldo, o para conectar oficinas y comercios pequeños.

La regla que se repite es **doble proveedor y doble camino**: dos enlaces de dos empresas distintas, que además no compartan la misma zanja. Si los dos cables pasan por la misma calle, una excavadora los corta juntos. La red por dentro (enrutamiento, etiquetas, túneles) está en [Redes de computadoras](https://aaramirez.github.io/redes-de-computadoras/05-enrutamiento-intradominio.html), y cómo cambia de camino cuando algo falla, en su capítulo de [BGP](https://aaramirez.github.io/redes-de-computadoras/06-bgp.html) (*Border Gateway Protocol*, protocolo de pasarela de frontera, el que elige las rutas entre redes).

Aunque el enlace sea privado, los mensajes se cifran igual, casi siempre con **TLS** (*Transport Layer Security*, seguridad de la capa de transporte), que protege el trayecto entre dos sistemas; puedes ver cómo funciona en [TLS 1.3](https://aaramirez.github.io/criptografia/10-tls-13.html).

## Gestión de claves entre participantes: la clave de zona y por qué cada salto vuelve a cifrar

TLS protege el tubo, no los datos que se ven dentro de cada sistema. Para el **PIN** (*Personal Identification Number*, número de identificación personal) la regla es más estricta: nunca debe aparecer en claro fuera de un **HSM** (*Hardware Security Module*, módulo de seguridad de hardware), una caja blindada que guarda claves y hace las operaciones con ellas.

Cada enlace tiene su propia clave. El cajero con su banco usa una **clave de terminal** (*terminal key*); entre instituciones (Austral y Red Enlace, Red Enlace y Ejemplo), una **clave de zona** (*zone key*). Cuando el PIN cifrado llega a un intermediario, su HSM lo descifra con la clave del enlace de entrada y lo vuelve a cifrar con la de la siguiente. Se llama **traducción de PIN** (*PIN translation*) y sucede dentro del HSM, sin que el PIN quede visible.

*Diagrama: **Cada salto vuelve a cifrar.** De izquierda a derecha: el cajero de Banco Austral, el switch de Austral, Red Enlace y Banco Ejemplo. El PIN sale cifrado con la clave del primer tramo (candado A), cada HSM intermedio lo traduce a la clave del siguiente (candado B, candado C) y solo el HSM del emisor lo usa para verificarlo. La A es la clave de terminal del cajero; la B y la C son claves de zona entre instituciones. Ninguna sirve para otro tramo.* ([ver el diagrama](https://aaramirez.github.io/banca/17-redes-bancarias-y-switches.html#17-diagrama-3))

¿Por qué no una sola clave para todos? Porque si un participante fuera comprometido, expondría a toda la red; con claves por enlace el daño queda en un tramo. Las claves de zona se cambian cada cierto tiempo y se distribuyen protegidas por otra clave maestra de zona, a menudo entregada en partes a varias personas. El formato de los bloques de PIN, las claves derivadas y los HSM se ven en el capítulo [Criptografía bancaria](https://aaramirez.github.io/banca/21-criptografia-bancaria.html).

## Disponibilidad y contingencia: activo-activo, centros de datos alternos, procesamiento por delegación (*stand-in*) y pruebas de conmutación

El banco no puede prometer que nada fallará. Promete que un fallo no detiene los pagos. Para eso hay tres capas:

1. **Redundancia** de cada pieza: dos switches, dos HSM, dos enlaces, dos proveedores.
2. **Centros de datos alternos**. En **activo-pasivo** uno trabaja y el otro espera; al fallar, hay que encender y conmutar. En **activo-activo** los dos atienden tráfico a la vez y, si uno cae, el otro absorbe todo: se conmuta en segundos, pero es más difícil de diseñar porque dos sitios escriben al mismo tiempo. Banco Ejemplo tiene su *core* con un sitio alterno, **RTO** (*Recovery Time Objective*, tiempo objetivo de recuperación) de 2 horas y **RPO** (*Recovery Point Objective*, cuántos datos se aceptan perder) de 0, con réplica síncrona.
3. **Procesamiento por delegación** (*stand-in processing*). Cuando el emisor no contesta, la red (o su procesador) decide por él con reglas pactadas: aprueba montos pequeños hasta un límite y rechaza el resto. Después envía avisos (*advices*) para que el emisor anote lo que se aprobó en su nombre. Reduce los rechazos a costa de un riesgo: aprobar sin saber el saldo real.

*Diagrama: **Sin puntos únicos de fallo.** Dos centros de datos de Banco Ejemplo, A y B, cada uno con switch y HSM, unidos por réplica. Cada uno tiene dos enlaces de dos proveedores hacia Red Enlace y la red de tarjetas. A la derecha, la red con el procesamiento por delegación, que entra cuando ninguno de los dos caminos hacia el banco contesta.* ([ver el diagrama](https://aaramirez.github.io/banca/17-redes-bancarias-y-switches.html#17-diagrama-4))

Una contingencia que nunca se probó es un deseo. Por eso se hacen **pruebas de conmutación** (*failover tests*) planificadas: se apaga a propósito un enlace o un centro, en horas de bajo tráfico, y se mide cuánto tardó el cambio y qué se perdió.

Durante una conmutación hay transacciones «en vuelo», ya enviadas pero sin respuesta. Con 350 por segundo y respuestas de 0,8 segundos, hay unas 280 al mismo tiempo (lo dice la **ley de Little**: tasa por tiempo de respuesta). Las que se quedan sin respuesta necesitan reverso o consulta. Prueba qué pasa.

> **Laboratorio interactivo: Se cae un enlace**
>
> Corta el enlace principal o el centro de datos a las 19:00 de un viernes de cobro. Cambia el tiempo de conmutación, el respaldo y el límite de *stand-in* y mira cuántas transacciones se aprueban, se rechazan, las decide la red o se pierden en el camino.
>
> Modelo simplificado: 350 transacciones por segundo, respuesta de 0,8 s (al cortar un enlace, solo la mitad del tráfico en vuelo pasaba por él), ventana de 2 minutos desde el corte y 60 % de las compras menores que 50 dólares.
>
> Se usa en la página: https://aaramirez.github.io/banca/17-redes-bancarias-y-switches.html#17-lab-2

## Monitoreo en tiempo real: transacciones por segundo, tasa de aprobación, tiempo de respuesta y alertas

El centro de operaciones mira un tablero con pocas cifras y muchas veces por minuto:

- **TPS** (*transactions per second*, transacciones por segundo): cuánto entra. Una caída brusca es mala señal: a veces un canal entero se cortó.
- **Tasa de aprobación** (*approval rate*): de cada cien peticiones, cuántas se aprueban. Se mira por destino y por código de rechazo: si sube el `91`, un emisor está caído; si sube el `51` (fondos insuficientes), es quincena.
- **Tiempo de respuesta** (*response time*): no solo el promedio, sino el **percentil 95** o **99**: el tiempo por debajo del cual está el 95 % o el 99 % de las peticiones. Un promedio bueno esconde una cola de clientes esperando.
- **Alertas** (*alerts*): reglas como «aprobación de este destino bajo 80 % durante 5 minutos» que avisan antes de que llamen los clientes.

Las alertas demasiado sensibles se ignoran; las demasiado laxas llegan tarde. Se comparan con el comportamiento normal de ese día y hora, porque las 3:00 y las 19:00 de quincena no se parecen.

### Práctica (en la terminal): Construye un switch de juguete

Un script de Python enruta transacciones por BIN y mide la tasa de aprobación y el percentil 95 del tiempo de respuesta. Usa solo la biblioteca estándar y datos inventados. Crea la carpeta y el entorno virtual:

```
# Windows (PowerShell)
mkdir switch-juguete
cd switch-juguete
python -m venv .venv
.\.venv\Scripts\Activate.ps1
notepad switch.py

# macOS y Linux
mkdir switch-juguete
cd switch-juguete
python3 -m venv .venv
source .venv/bin/activate
nano switch.py
```

Pega este programa en `switch.py`:

```
import random

RUTAS = {"455501": "Banco Ejemplo", "990201": "Red Enlace",
         "411111": "Red internacional"}
LIMITE = 2.0  # segundos

random.seed(7)
tiempos, aprobadas, tarde, total = [], 0, 0, 0
for n in range(1000):
    bin_ = random.choice(["455501"] * 5 + ["990201"] * 3 + ["411111", "123456"])
    total += 1
    ruta = RUTAS.get(bin_)
    if ruta is None:
        codigo, t = "92", 0.01          # sin ruta
    else:
        t = random.lognormvariate(-0.7, 0.6)
        if t > LIMITE:
            codigo, t = "68", LIMITE    # se pasó de tiempo: habrá reverso
        else:
            codigo = "00" if random.random() < 0.93 else "51"
    aprobadas += codigo == "00"
    tarde += codigo == "68"
    tiempos.append(t)
    if n < 5:
        print(n + 1, bin_, ruta or "-", codigo, f"{t:.2f} s")

tiempos.sort()
print("tasa de aprobación:", f"{100 * aprobadas / total:.1f} %")
print("respuestas tardías (68):", tarde)
print("promedio:", f"{sum(tiempos) / total:.2f} s")
print("percentil 95:", f"{tiempos[int(0.95 * total) - 1]:.2f} s")
```

Ejecútalo:

```
# Windows (PowerShell)
python switch.py

# macOS y Linux
python3 switch.py
```

1. Anota la tasa de aprobación, el promedio y el percentil 95.
2. Baja `LIMITE` a `0.8` y vuelve a ejecutar.
3. Borra la línea de `455501` de `RUTAS` y ejecuta otra vez.

**Qué observar:** el percentil 95 es mucho mayor que el promedio (hay una cola lenta); con un límite corto baja la aprobación y aparecen los `68` (respuesta recibida tarde: el sistema real enviaría un reverso); sin la ruta del propio banco, más de la mitad de las transacciones contesta `92`.

El *switch* transaccional a fondo (tablas de enrutamiento grandes, mensajería, liquidación entre participantes y pagos inmediatos) está en [Switch transaccional y pagos inmediatos](https://aaramirez.github.io/switch-transaccional/temario.html). Aquí te llevas qué hace, con quién se conecta y cómo se mantiene en pie.

> **Un caso real.** En una red de la región, un banco cambió la configuración de sus rutas un viernes por la tarde y una regla mandó las transacciones de un grupo de tarjetas a un destino que no existía. La tasa de aprobación general bajó poco, porque esas tarjetas eran pocas, y la alerta global no se disparó: se enteraron por las llamadas de los clientes. Desde entonces miran la aprobación **por BIN y por destino**, y ningún cambio de rutas entra sin prueba ni plan de marcha atrás.

> **En la práctica.** Cuando un cliente diga «me cobraron y no salió el billete», recuerda que la respuesta pudo perderse: pide fecha, hora, cajero y monto, y sabrás que hay un reverso que revisar. Si trabajas en operaciones o tecnología, pregunta por el punto único de fallo que todavía existe y cuándo se probó la última conmutación.

**Lo que te llevas:** entre bancos todo pasa por un *switch* y por enlaces duplicados: la red bancaria se diseña para que ningún punto, al fallar, detenga los pagos.

### Pruébate

- **¿Qué tres trabajos hace un switch transaccional?**
  Respuesta: Enrutar cada mensaje al destino, traducirlo al formato de ese destino y controlar los tiempos (incluidos los reversos).
- **¿Cómo sabe el switch a dónde mandar una transacción de tarjeta?**
  Respuesta: Por el BIN, los primeros dígitos, consultando su tabla de enrutamiento; en transferencias, por el código del banco destino.
- **Si no llega respuesta a tiempo, ¿por qué se envía un reverso?**
  Respuesta: Porque el emisor pudo haber aprobado y descontado el dinero; el reverso anula la operación para que no quede cobrada sin entregar.
- **¿Por qué cada salto vuelve a cifrar el PIN con otra clave?**
  Respuesta: Para que la pérdida de una clave exponga solo un enlace; el HSM de cada intermediario traduce el PIN sin mostrarlo.
- **¿Qué gana y qué arriesga un banco con el procesamiento por delegación?**
  Respuesta: Gana que se sigan aprobando compras pequeñas cuando él está caído; arriesga aprobar sin saber el saldo real.
- **¿Por qué mirar el percentil 95 y no solo el promedio?**
  Respuesta: Porque un promedio bueno puede esconder a muchos clientes que esperan demasiado.
- **Con 350 transacciones por segundo y respuestas de 0,8 segundos, ¿cuántas hay en vuelo y qué ley lo dice?**
  Respuesta: Unas 280: la ley de Little, tasa por tiempo de respuesta.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo resuelve un sistema activo-activo dos cambios del mismo saldo hechos a la vez en dos sitios?
   Pista: busca «multi-master replication conflicts».
2. ¿Por qué algunos equipos miran el percentil 99,9 y no se quedan en el 99?
   Pista: busca «tail latency».
3. ¿Qué es un HSM de pagos y qué certificaciones se le piden?
   Pista: busca «FIPS 140-3» y «PCI PTS HSM».
4. ¿Qué es un acuerdo de nivel de servicio y qué significa un 99,99 % de disponibilidad en minutos al año?
   Pista: busca «SLA nueves disponibilidad».
5. ¿Cómo mide tu banco central la disponibilidad del sistema de pagos del país?
   Pista: busca su informe de sistemas de pago.

### Para saber más

- [BPI: Principios para las infraestructuras del mercado financiero (CPMI-IOSCO, inglés)](https://www.bis.org/cpmi/publ/d101.htm) · norma
- [RFC 4364: redes privadas virtuales sobre MPLS (inglés)](https://www.rfc-editor.org/info/rfc4364/) · norma
- [Redes de computadoras: enrutamiento intradominio](https://aaramirez.github.io/redes-de-computadoras/05-enrutamiento-intradominio.html) · lectura
- [Criptografía: TLS 1.3](https://aaramirez.github.io/criptografia/10-tls-13.html) · lectura
- [EMVCo: tokenización de pagos (inglés)](https://www.emvco.com/emv-technologies/payment-tokenisation/) · referencia
