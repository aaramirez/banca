---
titulo: "Puntos de venta: terminales y redes"
curso: "Cómo funciona un banco"
posicion: "Capítulo 15 de 24"
url: https://aaramirez.github.io/banca/15-puntos-de-venta.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Puntos de venta: terminales y redes

*En la caja del supermercado, Patricia mete su tarjeta en un aparato del tamaño de un teléfono. Este capítulo abre ese aparato, escucha lo que se dicen el chip y el terminal, explica por qué la banda se puede copiar y el chip no, y sigue el camino hasta el adquirente.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/15-puntos-de-venta.html.

Sábado 6 de marzo de 2027, 11:24, caja de Supermercados La Plaza. La cajera teclea **86,40** y el terminal de **Adquirencia Ejemplo** pide la tarjeta. Patricia Rojas la inserta por la ranura de abajo, marca su **PIN** (*Personal Identification Number*, número de identificación personal: su clave secreta) mientras cubre el teclado con la otra mano y espera. En la pantalla pasa «Leyendo tarjeta», «Ingrese PIN», «Conectando» y «Aprobada».

En esos dos segundos el terminal y el chip de la tarjeta mantuvieron una conversación de una decena de preguntas y respuestas, y el chip firmó la compra con un número que no se repetirá nunca. El mensaje que salió hacia el banco es el del capítulo [ISO 8583](https://aaramirez.github.io/banca/13-iso-8583.html).

## El terminal (POS) por dentro: lector, teclado de PIN, módulo seguro y comunicaciones

Un **POS** (*Point of Sale*, punto de venta) es la caja donde se cierra una venta; en el habla común, también el aparato que cobra con tarjeta, el **terminal de pago** (*payment terminal*). Por fuera parece un teléfono grueso; por dentro es un computador pequeño con mucha desconfianza.

> **Imagínalo así.** Es un notario de bolsillo: recoge la firma de la tarjeta, comprueba que quien la usa es quien dice y manda el acta al banco. Si alguien intenta abrirlo para mirar, destruye sus sellos antes de entregar nada.

*Diagrama: **El terminal por dentro.** Arriba, lo que toca el cliente: la antena sin contacto, la pantalla y el teclado de PIN. En el centro, el procesador con las aplicaciones y el módulo seguro, que guarda las claves. Abajo, el lector de chip y de banda y los radios de comunicación. El recinto seguro, de línea gruesa, se autodestruye si alguien lo abre.* ([ver el diagrama](https://aaramirez.github.io/banca/15-puntos-de-venta.html#15-diagrama-1))

- **Lectores**: el de **chip** (ranura), el de **banda** (la pista magnética que se desliza) y la **antena sin contacto** (*contactless*).
- **Teclado de PIN** (*PIN pad*): físico o en la pantalla. El PIN se cifra apenas se teclea.
- **Módulo seguro**: un circuito protegido que guarda las claves y hace el cifrado. Es el pariente pequeño del **HSM** (*Hardware Security Module*, módulo de seguridad de hardware) del banco, que se ve en [Criptografía bancaria](https://aaramirez.github.io/banca/21-criptografia-bancaria.html).
- **Comunicaciones**: cable, wifi o datos móviles (abajo).

Estos aparatos se certifican con **PCI PTS POI** (*PIN Transaction Security, Point of Interaction*, seguridad del punto de interacción), del consejo de seguridad de la industria de tarjetas, el **PCI SSC** (*Payment Card Industry Security Standards Council*). Exige, entre otras cosas, que el aparato borre sus claves si alguien lo manipula. Los estándares se ven en [Estándares de seguridad](https://aaramirez.github.io/banca/22-estandares-de-seguridad.html).

## Chip, banda y sin contacto: por qué la banda se copia y el chip no

La **banda magnética** (*magnetic stripe*) es una cinta con datos grabados: número, vencimiento, nombre y un código de verificación. Siempre los mismos. Quien lee la cinta una vez tiene todo y puede grabarlo en otra tarjeta. Es como escribir la contraseña en un papel y mostrarlo cada vez que se paga.

El **chip** es un computador diminuto con una clave secreta que **nunca sale** de él. En cada compra recibe datos nuevos (monto, fecha, un número al azar del terminal y su propio contador) y calcula con su clave un **criptograma** (*cryptogram*), una especie de sello que solo él puede producir para esa combinación. El banco, que conoce la clave, lo recalcula y compara.

*Diagrama: **Qué entrega cada tarjeta.** Arriba, la banda entrega los mismos datos en cada compra: copiarlos basta. Abajo, el chip entrega un sello distinto cada vez, calculado con una clave que no sale de la tarjeta: copiar un sello no sirve para la compra siguiente.* ([ver el diagrama](https://aaramirez.github.io/banca/15-puntos-de-venta.html#15-diagrama-2))

Los emisores refuerzan la diferencia con un detalle: el código de verificación que va en la banda no es el mismo que el que se guarda en el chip (este último se llama **iCVV**, *integrated circuit Card Verification Value*, valor de verificación del chip). Así, los datos que viajan por el chip no sirven para fabricar una banda que el banco acepte. Además, la banda lleva un **código de servicio** (*service code*) que anuncia si la tarjeta tiene chip: un terminal que lo lee y ve que sí pide insertarla en vez de deslizarla.

No todo es perfecto. Si el chip no se puede leer, muchos terminales permiten el **repliegue** (*fallback*) a la banda, y los ladrones intentan forzarlo. Los emisores lo vigilan comparando el modo de entrada del mensaje (campo 22) con lo que la tarjeta declara.

## EMV y el *kernel*: el diálogo entre la tarjeta y el terminal, verificación del tarjetahabiente (CVM) y decisión en línea o fuera de línea

**EMV** (de *Europay, Mastercard y Visa*, sus creadores) es el conjunto de especificaciones, hoy de la organización **EMVCo**, para que cualquier tarjeta con chip funcione en cualquier terminal. Dentro del terminal, la parte que ejecuta ese diálogo se llama **kernel** (núcleo): el programa certificado que sigue las reglas paso a paso. En sin contacto ha habido un kernel distinto por red de tarjetas, y en 2022 EMVCo publicó uno común, el **kernel 8** (*Book C-8*), para que todos puedan usarlo.

El diálogo de una compra con chip, resumido:

1. **Selección de la aplicación**: el terminal pregunta qué aplicaciones lleva la tarjeta (débito, crédito) y elige una, identificada por su **AID** (*Application Identifier*, identificador de la aplicación).
2. **Lectura de datos**: lee número, vencimiento y las capacidades de la tarjeta.
3. **Autenticación fuera de línea** (*offline data authentication*): con criptografía de clave pública comprueba que la tarjeta no es una copia burda.
4. **Verificación del tarjetahabiente** (**CVM**, *Cardholder Verification Method*, método de verificación): ¿es la persona?
5. **Gestión de riesgo del terminal**: mira montos y reglas para decidir si hay que preguntar al banco.
6. **Criptograma**: el chip decide y firma. Pide aprobar sin conexión, rechazar, o **ir en línea**.
7. **Respuesta del emisor**: si fue en línea, el banco contesta y puede devolver su propia firma para que el chip verifique que habló con el banco de verdad.

*Diagrama: **El diálogo EMV.** Tres participantes: la tarjeta, el terminal y el emisor. Los pasos numerados bajan en el tiempo: elegir aplicación, leer datos, comprobar la tarjeta, verificar a la persona, pedir el criptograma (ARQC), autorizar en línea y confirmar con el criptograma final.* ([ver el diagrama](https://aaramirez.github.io/banca/15-puntos-de-venta.html#15-diagrama-3))

Las siglas del criptograma dicen qué decidió el chip:

| Sigla | Nombre | Significa |
|---|---|---|
| **ARQC** | *Authorisation Request Cryptogram* | «Pregúntale al banco» |
| **ARPC** | *Authorisation Response Cryptogram* | La firma que devuelve el banco |
| **TC** | *Transaction Certificate* | Aprobada: el comprobante definitivo |
| **AAC** | *Application Authentication Cryptogram* | Rechazada |

Los métodos de verificación más usados son **PIN en línea** (se cifra y viaja al banco), **PIN fuera de línea** (lo verifica el propio chip), **firma** (cada vez menos) y **sin verificación** en montos pequeños. Con el teléfono, la verificación la hace el propio teléfono (huella o cara): se llama **CDCVM** (*Consumer Device CVM*). En la compra de Patricia se usó **PIN en línea**, y por eso su mensaje lleva el bloque de PIN en el campo 52.

La decisión **en línea o fuera de línea** importa. En línea, el banco ve cada compra en el momento. Fuera de línea (transporte, aviones), el chip y el terminal deciden solos con límites acumulados, y la compra se informa después; el riesgo lo asumen las reglas de la red. En los mercados de débito con buena conexión, casi todo va en línea.

> **Laboratorio interactivo: La compra con chip**
>
> Elige cómo se presenta la tarjeta (insertar, acercar o deslizar), el monto y el límite sin PIN del ejemplo. Avanza paso a paso y mira qué método de verificación se elige y si el terminal consulta al banco. Antes de cambiar el monto, apuesta: ¿pedirá PIN al acercar la tarjeta?
>
> Se usa en la página: https://aaramirez.github.io/banca/15-puntos-de-venta.html#15-lab-1

El sello de la compra de Patricia viaja en el campo 55 como datos **TLV** (*Tag-Length-Value*, etiqueta, longitud, valor). Los principales:

| Etiqueta | Dato | Valor |
|---|---|---|
| `9F02` | Monto | `000000008640` |
| `5F2A` | Moneda | `0840` (dólar) |
| `9A` | Fecha | `270306` |
| `9F36` | **ATC** (*Application Transaction Counter*, contador de compras de la tarjeta) | `0119`, es decir la 281.ª |
| `9F37` | Número impredecible del terminal | `7B2E91C4` |
| `9F27` | Tipo de criptograma | `80`: es un ARQC |
| `9F26` | El criptograma | `3A9F1C7B52D0E864` (ficticio) |

El ATC solo sube. Si llega un sello con un contador que ya se usó, el banco sabe que alguien está repitiendo una compra.

Ahora intenta engañar al banco: copia los datos de una compra con banda y de una con chip.

> **Laboratorio interactivo: Clonar la banda**
>
> Copia los datos de una compra hecha con banda y de una hecha con chip (datos simulados) e intenta usarlos en una compra nueva. Antes de pulsar, decide qué va a aceptar el banco.
>
> Se usa en la página: https://aaramirez.github.io/banca/15-puntos-de-venta.html#15-lab-2

### Práctica (en la terminal): Decodifica los datos de chip de una compra publicada

Vas a leer los datos de chip de una transacción de ejemplo que un usuario compartió en el foro de **jPOS** (una biblioteca de código abierto para mensajes de pago), con la biblioteca de código abierto **ber-tlv**. Son datos de ejemplo, sin número de tarjeta. Crea un entorno virtual e instala la biblioteca:

```
# Windows (PowerShell)
py -m venv emv
.\emv\Scripts\Activate.ps1
python -m pip install ber-tlv

# macOS y Linux
python3 -m venv emv
source emv/bin/activate
python -m pip install ber-tlv
```

Dos de los datos traen siglas nuevas: **TVR** (*Terminal Verification Results*, resultados de las verificaciones que hizo el terminal) y **AIP** (*Application Interchange Profile*, las capacidades que declara la tarjeta). Guarda esto como `chip.py` y ejecútalo con `python chip.py`:

```
from ber_tlv.tlv import Tlv

datos = ("9F26085C2B1447476C64A7" "9F270180" "9F1012" "0110A080002A0000C32700000000000000FF"
         "9F370456B7BFA0" "9F36021080" "95050080248800" "9A03220704" "9C0100"
         "9F0206000000002000" "5F2A020566" "82023800")
nombres = {0x9F26: "criptograma", 0x9F27: "tipo de criptograma", 0x9F10: "datos del emisor",
           0x9F37: "número impredecible", 0x9F36: "contador (ATC)", 0x95: "verificaciones (TVR)",
           0x9A: "fecha", 0x9C: "tipo de operación", 0x9F02: "monto", 0x5F2A: "moneda",
           0x82: "capacidades (AIP)"}

for etiqueta, valor in Tlv.parse(bytes.fromhex(datos)):
    print(f"{etiqueta:>4X}  {len(valor):2} bytes  {valor.hex().upper():36} {nombres[etiqueta]}")
```

1. Anota el monto, la moneda, el contador y el criptograma.
2. Cambia un carácter del monto y vuelve a correrlo. ¿Algo detecta el cambio?

**Qué observar:** el monto `000000002000` son 20,00; la moneda `0566` es el naira de Nigeria (ISO 4217); el contador `1080` en hexadecimal es la compra número 4 224 de la tarjeta; y el criptograma son 8 bytes. El decodificador no detecta nada al cambiar el monto: solo el emisor, que recalcula el criptograma con la clave del chip, podría descubrirlo.

## Sin contacto y billeteras del teléfono: NFC, límites sin PIN y tokens

Acercar la tarjeta usa **NFC** (*Near Field Communication*, comunicación de campo cercano), un radio que funciona a pocos centímetros. El chip es el mismo y sigue firmando cada compra; lo que cambia es el canal. Para agilizar, muchos países fijan un **límite sin PIN** (*contactless limit*): por debajo no se pide verificación; por encima, PIN o el teléfono. El valor lo define cada país y red, y además el emisor lleva la cuenta de compras sin PIN seguidas para pedirlo de vez en cuando.

Las **billeteras** del teléfono (Apple Pay, Google Wallet) agregan una capa: la tarjeta real no se guarda en el teléfono. Se guarda un **token**, un número sustituto que solo sirve desde ese aparato, y claves que generan un criptograma por compra. La red traduce el token al número real en el camino al banco. Si te roban el teléfono, el banco anula el token sin reemplazar el plástico.

*Diagrama: **El pago con el teléfono.** El teléfono presenta un token al terminal; el mensaje pasa por el adquirente y llega a la red, que consulta su bóveda de tokens, lo cambia por el número de la tarjeta y lo manda al emisor. El terminal y el comercio nunca ven el número real.* ([ver el diagrama](https://aaramirez.github.io/banca/15-puntos-de-venta.html#15-diagrama-4))

El comercio electrónico usa la misma idea con otros tokens: se ve en [Pasarelas de pago](https://aaramirez.github.io/banca/16-pasarelas-de-pago.html).

## SoftPOS y *Tap to Phone*: el teléfono del comercio como terminal

Si el terminal es un computador con antena NFC, un teléfono también puede serlo. Con **SoftPOS** o **Tap to Phone**, el comerciante instala una aplicación y cobra acercando la tarjeta a su propio teléfono. Apple lo anunció para el iPhone en febrero de 2022 (*Tap to Pay on iPhone*), y hay equivalentes en Android.

El problema es que un teléfono de uso general no es un aparato blindado. El PCI SSC publicó en noviembre de 2022 el estándar **MPoC** (*Mobile Payments on COTS*, pagos móviles en equipos comerciales de uso general), que combina dos anteriores: el de ingresar el PIN en la pantalla y el de cobrar sin contacto. Se apoya en la seguridad del software, en comprobaciones del teléfono desde un servidor y en las reglas de la red; un teléfono alterado debe quedar bloqueado.

Sirve sobre todo para quien no justifica un terminal: un vendedor ambulante, un técnico a domicilio o la segunda caja en temporada alta.

## La gestión de terminales (TMS): carga de aplicaciones, parámetros, claves y actualizaciones a distancia

Un adquirente puede tener decenas de miles de terminales. Los administra un **TMS** (*Terminal Management System*, sistema de gestión de terminales), que, a distancia:

- carga y actualiza **aplicaciones** y *kernels*;
- cambia **parámetros**: límites, tablas de **BIN** (*Bank Identification Number*, los primeros dígitos de la tarjeta, que identifican al emisor), redes aceptadas, textos de pantalla, horario de cierre;
- instala **claves**, con protocolos que evitan que viajen en claro (ver [Criptografía bancaria](https://aaramirez.github.io/banca/21-criptografia-bancaria.html));
- junta **estado**: batería, señal, versión, errores, y avisa cuando uno deja de reportarse.

*Diagrama: **La gestión a distancia.** A la izquierda, el TMS del adquirente; en el centro, la red; a la derecha, los terminales. Flechas de bajada: aplicaciones, parámetros y claves. Flechas de subida: inventario, estado y alertas.* ([ver el diagrama](https://aaramirez.github.io/banca/15-puntos-de-venta.html#15-diagrama-5))

Un detalle práctico: una actualización de parámetros mal hecha puede dejar a miles de comercios sin cobrar a la vez. Por eso se despliega por grupos, con vuelta atrás.

## Comunicaciones del POS: telefonía, Ethernet, wifi, datos móviles y la red privada del adquirente

El terminal necesita un camino hasta el adquirente, y la elección depende del local:

| Medio | Cuándo | A cuidar |
|---|---|---|
| **Línea telefónica** (marcado, *dial-up*) | equipos antiguos o zonas sin otra cosa | lento: conecta en cada venta; en retirada |
| **Ethernet** (cable de red) | cajas fijas de supermercados | separar la red de pagos del resto |
| **Wifi** | restaurantes y tiendas | contraseña, red aparte para pagos |
| **Datos móviles** (4G/5G con **SIM** propia, *Subscriber Identity Module*, la tarjeta que identifica la línea móvil) | terminales portátiles, ferias, taxis | cobertura y plan de datos |
| **Red privada del adquirente** (**APN** privado, *Access Point Name*, nombre del punto de acceso a la red de datos; enlaces dedicados) | cadenas grandes | costo y redundancia |

En todos los casos, los datos van cifrados desde el terminal (el estándar **TLS**, *Transport Layer Security*, seguridad de la capa de transporte, y a menudo cifrado de punta a punta propio de pagos), de modo que la red del comercio solo transporta un sobre cerrado. Muchos terminales tienen dos caminos y pasan al segundo si el primero cae. La red por dentro está en [Redes de computadoras](https://aaramirez.github.io/redes-de-computadoras/temario.html).

## La red del adquirente, los agregadores de pago y los facilitadores para pequeños comercios

El terminal no habla con los bancos: habla con su **adquirente** (*acquirer*), el que tiene el contrato con el comercio. El adquirente agrupa a todos sus terminales, enruta cada venta a la red que corresponde (como las de [Tarjetas y redes](https://aaramirez.github.io/banca/12-tarjetas-y-redes.html)), responde por el comercio ante las redes y le deposita el dinero menos la comisión.

Para un puesto pequeño, firmar directo con un adquirente puede ser demasiado papeleo. De ahí los **agregadores de pago** y **facilitadores** (*payment facilitators*, o *PayFac*): ellos tienen el contrato con el adquirente y dan de alta a cientos de miles de comercios pequeños bajo su paraguas, a menudo en minutos y con un lector barato. El precio de esa comodidad es que responden por ellos y, por tanto, los vigilan y pueden retener fondos.

*Diagrama: **Dos caminos hasta las redes.** Arriba, el supermercado firma directo con Adquirencia Ejemplo, con su red privada. Abajo, muchos comercios pequeños entran por un facilitador, que tiene un solo contrato con el adquirente. Los dos terminan en la red de tarjetas y en el emisor.* ([ver el diagrama](https://aaramirez.github.io/banca/15-puntos-de-venta.html#15-diagrama-6))

Sigue más allá en [Puntos de venta](https://aaramirez.github.io/puntos-de-venta/temario.html): aquí te llevas qué pasa entre la tarjeta y el adquirente; allá está el terminal a fondo, su certificación y la operación de un parque completo.

> **Un caso real.** Un comercio de la región descubrió que un empleado había reemplazado un terminal de la barra por uno casi idéntico, para capturar tarjetas. Lo delató el inventario: el número de serie del equipo conectado no coincidía con el registrado en el TMS. Desde entonces revisa los sellos y los números de serie al abrir cada turno.

> **En la práctica.** Si eres comerciante o atiendes a uno: no dejes un terminal sin vigilancia, revisa que no tenga piezas añadidas, no permitas que un «técnico» no anunciado se lo lleve y pide siempre que el cliente marque su PIN sin que lo veas. Si un chip no lee, desconfía antes de deslizar.

**Lo que te llevas:** el chip firma cada compra con una clave que no sale de la tarjeta; el terminal dialoga con él, cifra lo que viaja y entrega la venta a su adquirente.

### Pruébate

- **¿Por qué la banda magnética se puede copiar y el chip no?**
  Respuesta: La banda entrega los mismos datos cada vez; el chip calcula con una clave que no sale de la tarjeta un sello distinto para cada compra.
- **¿Qué es el CVM y cuáles son los más comunes?**
  Respuesta: El método para verificar a la persona: PIN en línea, PIN fuera de línea, firma, sin verificación y el del teléfono (CDCVM).
- **¿Qué quiere decir un criptograma de tipo ARQC?**
  Respuesta: Que el chip pide que el terminal consulte al emisor en línea.
- **¿Para qué sirve el contador de transacciones (ATC)?**
  Respuesta: Sube en cada compra; un valor repetido delata que alguien está reutilizando datos.
- **¿Qué se guarda en la billetera del teléfono en lugar de la tarjeta?**
  Respuesta: Un token, un número sustituto ligado a ese aparato, con claves para generar criptogramas.
- **¿Qué hace un facilitador de pagos?**
  Respuesta: Tiene el contrato con el adquirente y da de alta a muchos comercios pequeños bajo su propio nombre, asumiendo parte del riesgo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué pasa en la caja si la tabla de BIN del terminal está desactualizada y llega una tarjeta de un rango nuevo?
   Pista: busca «BIN table update payment terminal».
2. ¿Cuál es hoy el límite de compra sin PIN en tu país y después de cuántas compras seguidas te vuelve a pedir el PIN tu emisor?
   Pista: mira el sitio de tu banco o de la red de tarjetas.
3. ¿Qué es la autenticación dinámica de datos (DDA y CDA) frente a la estática?
   Pista: busca «EMV SDA DDA CDA».
4. ¿Cómo se protegen las claves de un terminal con DUKPT?
   Pista: busca «DUKPT ANSI X9.24» o lee el capítulo de criptografía bancaria.
5. ¿Qué es la emulación de tarjeta por servidor (HCE) en Android?
   Pista: busca «Android host-based card emulation».

### Para saber más

- [EMVCo: la tecnología del chip de contacto (inglés)](https://www.emvco.com/emv-technologies/emv-contact-chip/) · norma
- [EMVCo: publicación del kernel 8 sin contacto (inglés)](https://www.emvco.com/news/emvco-publishes-emv-contactless-kernel-specification/) · lectura
- [PCI SSC: pagos en teléfonos comerciales, MPoC (inglés)](https://www.pcisecuritystandards.org/standards/mobile-payments-on-cots/) · norma
- [Apple: Tap to Pay on iPhone (inglés)](https://www.apple.com/newsroom/2022/02/apple-unveils-contactless-payments-via-tap-to-pay-on-iphone/) · lectura
- [El foro de jPOS con los datos de chip de la práctica (inglés)](https://groups.google.com/g/jpos-users/c/Zl1vDxzgT28) · lectura
- [ber-tlv: el decodificador de la práctica (inglés)](https://github.com/toumilov/python-ber-tlv) · código
