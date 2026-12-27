---
titulo: "El banco por dentro: áreas y mapa de sistemas"
curso: "Cómo funciona un banco"
posicion: "Capítulo 02 de 24"
url: https://aaramirez.github.io/banca/02-el-banco-por-dentro.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El banco por dentro: áreas y mapa de sistemas

*Patricia toca un botón y algo pasa en una docena de sistemas que ella nunca verá. Fidel Ledezma, arquitecto de Banco Ejemplo, dibuja el mapa: quién hace qué en el banco, qué capas tiene la tecnología y por dónde viaja cada uno de sus movimientos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/02-el-banco-por-dentro.html.

Sábado 6 de marzo de 2027. En la caja de Supermercados La Plaza, Patricia inserta su tarjeta de débito, marca el PIN y en un par de segundos el terminal dice **aprobado**: **86,40** dólares. Para ella fue un gesto. Para Banco Ejemplo, ese gesto pasó por un terminal, un adquirente, una red de tarjetas, el sistema de tarjetas, el motor de fraude y el sistema que lleva su saldo, y dejó una anotación que la contabilidad verá esa noche.

**Fidel Ledezma**, arquitecto de sistemas del banco, lo resume así cuando alguien nuevo entra al equipo: «Ninguna operación vive en un solo sistema. Si no sabes por qué capas pasa, no sabes a quién llamar cuando falla». Este capítulo es su mapa. Los siguientes lo recorren sistema por sistema.

## Las áreas de negocio y de soporte

> **Imagínalo así.** Un banco se parece a un aeropuerto. Unas personas atienden al pasajero (mostrador, puerta de embarque), otras mueven aviones y equipajes, y otras cuidan la seguridad y las reglas sin las que nada despegaría. Todas trabajan sobre los mismos vuelos, con distintas pantallas.

Las áreas de **negocio** son las que tratan con clientes o mueven dinero para ganarlo:

| Área | Qué hace |
|---|---|
| Banca de personas | Cuentas, ahorro, créditos de consumo e hipotecas, tarjetas |
| Banca de empresas | Cuentas, cobros, pagos masivos como la nómina, crédito comercial |
| Tesorería | Administra el efectivo del banco, invierte, compra y vende divisas (en Banco Ejemplo, Nieves Landaeta) |
| Medios de pago | Tarjetas, cajeros, puntos de venta, transferencias |

Las áreas de **soporte** hacen posible las otras: **operaciones** (ejecuta, concilia y corrige lo que las máquinas no resuelven solas), **tecnología** (sistemas, redes y seguridad), **riesgo** (cuánto puede perder el banco y de qué; en Banco Ejemplo, Fausto Arismendi), **cumplimiento** (que se respeten las leyes; Ramona Iturbe), finanzas y contabilidad, personas, legal y auditoría interna.

## Oficina de frente, de medio y de fondo

En los bancos se habla mucho de tres «oficinas», que no son lugares sino distancias al cliente:

- **Oficina de frente** (**front office**): vende y atiende. La cajera de la oficina, el ejecutivo comercial, el agente del centro de contacto, la app.
- **Oficina de medio** (**middle office**): valida y controla antes o después de decidir. Analistas de crédito, riesgo, cumplimiento.
- **Oficina de fondo** (**back office**): hace que lo prometido ocurra de verdad. Operaciones, conciliaciones, contabilidad, liquidación de pagos.

*Diagrama: **El mismo crédito visto desde las tres oficinas.** Patricia pide un crédito en la app (frente); el motor de decisión y, si hace falta, un analista revisan capacidad de pago y listas (medio); operaciones desembolsa, el **core** (*core banking system*, el sistema central que lleva las cuentas y los saldos) anota la deuda y la contabilidad registra el asiento (fondo). Las flechas de vuelta son lo que Patricia ve: la respuesta y el dinero en su cuenta.* ([ver el diagrama](https://aaramirez.github.io/banca/02-el-banco-por-dentro.html#02-diagrama-1))

## El mapa de sistemas en capas

Fidel dibuja el banco como un edificio de capas. Cada capa solo debería hablar con la de arriba y la de abajo, para que cambiar una no obligue a reescribir las demás.

*Diagrama: **El mapa de Banco Ejemplo.** Arriba, los **canales** por donde entran las órdenes. Debajo, la **integración**, que las traduce y reparte. En el medio, el **core** y los sistemas que deciden: tarjetas, pagos, fraude y cumplimiento. Abajo, **contabilidad y datos**, donde todo termina registrado. A la derecha, lo que está fuera del banco: redes de tarjetas, cámara, banco central, SWIFT y remesadoras.* ([ver el diagrama](https://aaramirez.github.io/banca/02-el-banco-por-dentro.html#02-diagrama-2))

- **Canales** (*channels*): la app y la banca por internet, la banca para empresas, las oficinas (40), los cajeros propios (220), el centro de contacto **Contacto Uno** y los mensajes. La app tiene unos 480 000 usuarios activos.
- **Integración** (*middleware*): la central que conecta canales con sistemas. Traduce formatos, enruta mensajes y cuida que un pago no se haga dos veces. Vive en [Integración](https://aaramirez.github.io/banca/07-integracion.html).
- **Core bancario**: el libro mayor. Sabe quién es cada cliente, cuánto tiene cada cuenta y cuánto debe cada crédito. El de Banco Ejemplo se compró a un proveedor en 2006 y corre en servidores propios, con un **sitio alterno** para continuar si el principal cae. Vive en [El core bancario](https://aaramirez.github.io/banca/06-core-bancario.html).
- **Sistema de tarjetas** (*card management system*): emite las tarjetas, guarda sus límites y aprueba o rechaza cada compra. En Banco Ejemplo lo opera **Procesadora Ejemplo**.
- **Sistema de pagos**: conecta con las transferencias locales, la cámara de compensación, el pago inmediato y SWIFT.
- **Antifraude** (*fraud engine*): puntúa cada operación en tiempo real; tiene **50 milisegundos** dentro de una autorización.
- **Cumplimiento**: identifica clientes, revisa listas de sanciones y vigila patrones de lavado.
- **Originación de crédito** (*loan origination*): recibe solicitudes y aplica las reglas de decisión.
- **Contabilidad** (*general ledger*, libro mayor contable): convierte cada operación en un asiento.
- **Datos** (*data warehouse*, almacén de datos): junta la historia de todo para reportes, riesgo y analítica.

Aquí hay una idea que ahorra muchas discusiones: el saldo de una cuenta tiene **un solo dueño**, el core. Los demás sistemas lo consultan. El límite de la tarjeta de crédito, en cambio, lo lleva el sistema de tarjetas, y el core recibe los movimientos después. Si dos sistemas guardaran el mismo número, tarde o temprano no coincidirían.

> **Laboratorio interactivo: El mapa de sistemas**
>
> Toca cada sistema para ver quién lo usa, qué recibe y a quién le entrega. Luego pulsa «Apagar este sistema» y mira qué operaciones de Patricia dejan de funcionar y cuáles siguen a medias.
>
> Simulado y simplificado: supone que cada operación necesita cada sistema de su ruta.
>
> Se usa en la página: https://aaramirez.github.io/banca/02-el-banco-por-dentro.html#02-lab-1

## Lo que se construye, lo que se compra y lo que se contrata

Casi ningún banco escribe todo su software. Hay tres opciones, y la respuesta de Banco Ejemplo cambia según el sistema:

| Opción | Qué significa | Ejemplo en Banco Ejemplo | Ventaja y costo |
|---|---|---|---|
| Construir (*build*) | Lo escribe el equipo propio | Partes de la app y de la integración | Se adapta a la medida, pero hay que mantenerlo |
| Comprar (*buy*) | Se licencia a un proveedor y se instala | El core | Rápido y probado, pero con dependencia del proveedor |
| Contratar el servicio (*outsourcing*) | Otra empresa lo opera | Las tarjetas con Procesadora Ejemplo; la atención con Contacto Uno | Menos inversión, pero la responsabilidad ante el regulador sigue siendo del banco |

La última fila es la clave. El banco puede contratar el trabajo, pero **no puede contratar la responsabilidad**: si el procesador falla, quien responde ante el cliente y ante el supervisor es el banco. Por eso hay contratos con niveles de servicio, auditorías y planes de salida. En el mercado hay plataformas de core, de fraude y de procesamiento de tarjetas de muchos proveedores; el curso no recomienda ninguna.

## Las conexiones hacia afuera

Un banco solo no sirve: el dinero tiene que poder salir y entrar.

- **Redes de tarjetas**: Visa y Mastercard como ejemplos del mercado. Conectan comercios de cualquier país con el banco que emitió la tarjeta.
- **Red Enlace**: la red interbancaria y **switch** (conmutador de mensajes) nacional de cajeros y débito del país del curso.
- **Cámara de compensación** (**ACH**, *Automated Clearing House*): procesa lotes de transferencias, como pagos de sueldos hacia otros bancos, y salda el neto.
- **LBTR** (liquidación bruta en tiempo real; en inglés **RTGS**, *Real-Time Gross Settlement*): el sistema del banco central para pagos grandes, uno por uno y de forma definitiva.
- **PagoAhora**: el sistema de pagos inmediatos del banco central, a toda hora, con alias por número de celular.
- **SWIFT** (*Society for Worldwide Interbank Financial Telecommunication*): la red de mensajes entre bancos del mundo. No mueve el dinero, lleva las instrucciones. Banco Ejemplo se identifica con su código **BIC** (*Business Identifier Code*) `BCEJZZ2X`, ficticio.
- **Remesadoras**, como **Envíos Puente**: cobran en un país y entregan en otro.

*Diagrama: **El banco y sus puertas al mundo.** Banco Ejemplo en el centro. A cada lado, sus conexiones: redes de tarjetas, Red Enlace, la cámara, el LBTR y PagoAhora, SWIFT y las remesadoras. Banco Austral es otro banco de la región: se llega a él por cualquiera de estas vías según el tipo de pago.* ([ver el diagrama](https://aaramirez.github.io/banca/02-el-banco-por-dentro.html#02-diagrama-3))

Cada conexión tiene su idioma. Las tarjetas suelen hablar **ISO 8583** y los pagos modernos **ISO 20022**, dos estándares que el curso desarrolla más adelante en [El mensaje ISO 8583](https://aaramirez.github.io/banca/13-iso-8583.html) y [Transferencias internacionales](https://aaramirez.github.io/banca/19-transferencias-internacionales.html).

## En línea y en lote

Algunas cosas pasan **en línea** (*online*): el cliente espera la respuesta, así que tiene que llegar en segundos o menos. Otras pasan **en lote** (*batch*): se juntan y se procesan en bloque, casi siempre de noche.

| En línea (milisegundos a segundos) | En lote (horas) |
|---|---|
| Aprobar la compra del supermercado | Calcular los intereses del día |
| Retirar en un cajero | Cobrar comisiones y cuotas |
| Puntuar el fraude en 50 ms | Enviar los extractos |
| Pagar el arriendo por PagoAhora | Conciliar con redes y cámara |

La noche tiene nombre: **cierre del día** (*end of day*). En Banco Ejemplo corre de **23:30 a 03:30**. Mientras corre, el banco sigue atendiendo; por ejemplo, el sistema de tarjetas puede aprobar compras con un saldo de respaldo que recibió antes, con límites, y ponerse al día después. El [capítulo del core](https://aaramirez.github.io/banca/06-core-bancario.html) lo cuenta por dentro.

*Diagrama: **Un día en línea y en lote.** Las 24 horas en una línea. De día llegan operaciones en línea a toda hora, con un pico de 350 transacciones de tarjeta por segundo un viernes de quincena a las 19:00. De 23:30 a 03:30 corre el cierre: intereses, comisiones, cuotas, extractos, conciliaciones y el cambio de fecha contable.* ([ver el diagrama](https://aaramirez.github.io/banca/02-el-banco-por-dentro.html#02-diagrama-4))

Para la tecnología hay dos consecuencias. El banco necesita que la respuesta en línea sea rápida y que no se pierda ninguna operación aunque caiga un servidor: el **RPO** (*Recovery Point Objective*, cuántos datos se pueden perder) de Banco Ejemplo es **0**, con réplica síncrona, y su **RTO** (*Recovery Time Objective*, cuánto puede tardar en volver) es **2 horas**.

## Las tres líneas de defensa

Los bancos separan quién hace, quién vigila y quién comprueba. El **modelo de las tres líneas** del Instituto de Auditores Internos, actualizado en 2020, lo describe así:

1. **Primera línea: el negocio y la operación.** Son los dueños del riesgo: quien abre una cuenta comprueba la identidad; quien escribe el código protege los datos.
2. **Segunda línea: riesgo y cumplimiento.** Fijan las reglas y los límites, vigilan y desafían a la primera.
3. **Tercera línea: auditoría interna.** Independiente, revisa que las dos anteriores funcionen y lo informa al directorio.

Antes se hablaba de las tres líneas «de defensa». La actualización de 2020 quitó esas dos palabras: ahora es el modelo de las tres líneas (*Three Lines Model*), porque su función no es solo defender, sino también ayudar a crear valor.

*Diagrama: **Tres líneas, tres preguntas.** Cada columna muestra quién está, qué pregunta se hace y un ejemplo en una cuenta nueva: la primera pregunta «¿lo estoy haciendo bien?», la segunda «¿las reglas y límites alcanzan?» y la tercera «¿de verdad funciona lo que dicen?». Por encima de todas, el directorio; por fuera, el supervisor y los auditores externos.* ([ver el diagrama](https://aaramirez.github.io/banca/02-el-banco-por-dentro.html#02-diagrama-5))

## La clienta del curso y el viaje de su dinero

Patricia Rojas tiene 34 años y es farmacéutica en una sucursal de Farmacias Ejemplo. Abre su cuenta de ahorro desde la app, recibe su sueldo de **1 450** dólares por la nómina que carga su empresa en la banca para empresas y con eso vive su mes.

En los recorridos aparecen dos nombres nuevos: **3-D Secure** (*Three-Domain Secure*, seguro de tres dominios), la comprobación adicional con la que el emisor de la tarjeta confirma que quien compra en línea es el titular, e **IBAN** (*International Bank Account Number*, número internacional de cuenta bancaria), la forma estándar de escribir una cuenta para pagos entre países.

> **Laboratorio interactivo: Ocho operaciones de Patricia**
>
> Elige una operación y avanza paso a paso: se encienden los sistemas en el orden en que intervienen. Antes de avanzar, intenta adivinar el siguiente.
>
> Se usa en la página: https://aaramirez.github.io/banca/02-el-banco-por-dentro.html#02-lab-2

Cada movimiento de Patricia es el hilo de un capítulo. Esta tabla resume por dónde pasa y dónde se cuenta a fondo:

| Lo que hace | Por dónde pasa | Capítulo |
|---|---|---|
| Abre su cuenta desde el celular (4-1-2027) | App, integración, identidad, cumplimiento, maestro de clientes, core, tarjetas, fraude | [3](https://aaramirez.github.io/banca/03-clientes-y-cuentas.html) |
| Recibe el sueldo por nómina | Banca para empresas, integración, fraude, core, contabilidad | [10](https://aaramirez.github.io/banca/10-banca-para-empresas.html) |
| Paga 86,40 en el supermercado | Terminal, adquirente, red internacional de tarjetas, tarjetas, fraude, core | [12](https://aaramirez.github.io/banca/12-tarjetas-y-redes.html), [15](https://aaramirez.github.io/banca/15-puntos-de-venta.html) |
| Retira 100 en un cajero de Banco Austral | Cajero, Red Enlace, tarjetas, fraude, core | [14](https://aaramirez.github.io/banca/14-cajeros-automaticos.html) |
| Compra 129,90 en Hogar Ejemplo | Pasarela Ejemplo con 3-D Secure, adquirente, red de tarjetas, tarjetas, fraude | [16](https://aaramirez.github.io/banca/16-pasarelas-de-pago.html) |
| Recibe 300 euros de su hermano Agustín | Envíos Puente, integración, cumplimiento, core, app | [20](https://aaramirez.github.io/banca/20-remesas.html) |
| Paga 650 de arriendo a Rosendo Cornejo | App, integración, fraude, core, pagos, PagoAhora, Banco Austral | [18](https://aaramirez.github.io/banca/18-pagos-locales.html) |
| Paga 1 200 euros a la Universidad del Mediterráneo | App, integración, cumplimiento, fraude, core, pagos, SWIFT y bancos corresponsales | [19](https://aaramirez.github.io/banca/19-transferencias-internacionales.html) |
| Le roban la cartera (18-4-2027) | Centro de contacto, tarjetas, fraude | [11](https://aaramirez.github.io/banca/11-voz-mensajeria-y-agentes.html) |

### Práctica (en la terminal): Escribe tu propio mapa como datos

Un mapa de sistemas sirve más si se puede preguntar. Con este programa pequeño (solo Python, sin bibliotecas) describes qué sistemas usa cada operación y preguntas qué se cae si apagas uno.

1. Guarda como `mapa.py`:

```
RUTAS = {
    "pagar en el supermercado": ["terminal", "adquirente", "red_internacional", "tarjetas", "fraude", "core"],
    "retirar en cajero de otro banco": ["cajero", "red_enlace", "tarjetas", "fraude", "core"],
    "recibir una remesa": ["remesadora", "integracion", "cumplimiento", "core"],
    "pagar el arriendo": ["app", "integracion", "fraude", "core", "pagos", "pagoahora", "banco_austral"],
    "pagar la universidad": ["app", "integracion", "cumplimiento", "fraude", "core", "pagos", "swift"],
}

def caidas(sistema):
    return [op for op, pasos in RUTAS.items() if sistema in pasos]

for s in ["core", "integracion", "cumplimiento"]:
    print(f"Si se apaga {s}: {caidas(s)}")
```

2. Ejecútalo:

```
# Windows
python mapa.py

# macOS y Linux
python3 mapa.py
```

3. Agrega una operación de tu área y busca el sistema que aparece en más rutas.

**Qué observar:** al apagar `core` caen las cinco operaciones, y al apagar `integracion` caen tres. Los sistemas compartidos son los que exigen más redundancia y los que más se vigilan.

> **Un caso real.** En un banco de la región, el equipo de operaciones recibía reclamos de «el débito no funciona» un sábado. Todos los tableros de cada sistema estaban en verde. El problema estaba entre dos de ellos: la integración respondía, pero con una demora que hacía vencer el tiempo de espera del sistema de tarjetas. La solución no fue un sistema nuevo, sino un identificador de operación que se sigue de punta a punta y un tablero por **viaje del cliente**, no por máquina.

> **En la práctica.** Elige algo que tu área haga todos los días y escribe las capas por las que pasa: qué canal lo origina, quién lo traduce, qué sistema guarda la verdad y qué registro queda. Si no puedes nombrar quién responde en cada capa, ya encontraste una pregunta para tu equipo.

**Lo que te llevas:** ninguna operación vive en un solo sistema: entenderla es saber por qué capas pasa y quién responde en cada una.

### Pruébate

- **¿Qué diferencia hay entre front, middle y back office?**
  Respuesta: El frente atiende y vende, el medio valida y controla, y el fondo ejecuta, concilia y registra.
- **¿Qué sistema tiene la verdad del saldo de la cuenta de ahorro?**
  Respuesta: El core bancario; los demás lo consultan.
- **¿Qué responsabilidad no se puede contratar a un proveedor?**
  Respuesta: La responsabilidad ante el cliente y el supervisor: sigue siendo del banco.
- **¿Cuál es la diferencia entre una operación en línea y una en lote?**
  Respuesta: En la primera el cliente espera la respuesta en segundos; la segunda se junta y se procesa en bloque, muchas veces de noche.
- **¿Qué significa un RPO de 0?**
  Respuesta: Que no se acepta perder ningún dato confirmado: cada operación se replica en el momento.
- **¿Quién forma la tercera línea de defensa y qué hace?**
  Respuesta: La auditoría interna: revisa de forma independiente que el negocio y el control funcionen, y lo informa al directorio.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se arma un BIC, letra por letra?
   Pista: busca «ISO 9362».
2. ¿Qué es la arquitectura orientada a dominios de un banco que propone BIAN?
   Pista: busca «BIAN service landscape».
3. ¿Por qué algunos sistemas responden en menos de un segundo y otros tardan minutos en confirmar?
   Pista: compara una consulta con una escritura que se replica.
4. ¿Qué es una réplica síncrona y por qué se limita a sitios cercanos?
   Pista: busca «latencia réplica síncrona».
5. ¿Qué norma de tu país regula a los proveedores críticos de un banco?
   Pista: busca «tercerización» en el supervisor bancario.

### Para saber más

- [Instituto de Auditores Internos: el modelo de las tres líneas (inglés)](https://www.theiia.org/en/content/position-papers/2020/the-iias-three-lines-model-an-update-of-the-three-lines-of-defense/) · documento
- [BIAN: red de arquitectura de la industria bancaria (inglés)](https://bian.org/) · referencia
- [Comité de Basilea: principios de resiliencia operativa (inglés)](https://www.bis.org/bcbs/publ/d516.htm) · norma sobre seguir operando cuando algo falla
