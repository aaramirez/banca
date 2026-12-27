---
titulo: "Redes de remesas: el dinero que manda la familia"
curso: "Cómo funciona un banco"
posicion: "Capítulo 20 de 24"
url: https://aaramirez.github.io/banca/20-remesas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Redes de remesas: el dinero que manda la familia

*Agustín, el hermano de Patricia, trabaja en Madrid y le manda 300 euros al mes. Este capítulo sigue ese envío: quién recibe los euros, cómo aparecen dólares del otro lado, cuánto cuesta de verdad y qué se controla en el camino.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/20-remesas.html.

Es la primera semana del mes. En Madrid, Agustín Rojas abre en el celular la aplicación de **Envíos Puente**, escribe `300`, elige a su hermana y confirma. En unos minutos, Patricia ve en la app de Banco Ejemplo un abono en su cuenta de ahorro `21-0045871-3`: «Remesa recibida de Envíos Puente». No hubo un viaje de billetes ni, casi seguro, un mensaje por **SWIFT** (*Society for Worldwide Interbank Financial Telecommunication*, la red de mensajería entre bancos) por esos 300 euros. Lo que pasó es distinto de la transferencia a la universidad del [capítulo anterior](https://aaramirez.github.io/banca/19-transferencias-internacionales.html), y por eso cuesta menos.

Una **remesa** (*remittance*) es dinero que una persona que trabaja en un país le manda a su familia en otro. Son montos chicos, frecuentes y muy sensibles al costo: unos pocos dólares de más son una compra del supermercado.

## Por qué importan: para muchos países de la región, las remesas pesan más que la inversión extranjera

La **inversión extranjera directa** (**IED**, *foreign direct investment*, FDI) es la plata que empresas de otros países ponen en un país para abrir o comprar negocios. Los gobiernos la celebran. En varios países de América Latina, sin embargo, lo que mandan las familias desde fuera es varias veces más grande. Estos son datos públicos del Banco Mundial para 2024, como porcentaje del **PIB** (producto interno bruto, *gross domestic product*, GDP: el valor de todo lo que produce un país en un año):

| País | Remesas recibidas (% del PIB) | Inversión extranjera directa (% del PIB) |
|---|---|---|
| Nicaragua | 26,6 | 6,9 |
| Honduras | 25,7 | 1,8 |
| El Salvador | 24,3 | 3,0 |
| Guatemala | 19,1 | 1,7 |
| Colombia | 2,8 | 3,3 |
| Perú | 1,7 | 2,3 |

La tabla tiene una lección de lectura: **no en toda la región** pesan más las remesas. En Colombia y Perú la inversión sigue siendo mayor. Para Centroamérica, en cambio, las remesas son uno de los sostenes de la economía, y por eso los bancos centrales las siguen mes a mes.

*Diagrama: **Remesas frente a inversión extranjera, 2024.** Barras de porcentaje del PIB para cuatro países de Centroamérica y dos de Sudamérica. Fuente: indicadores del Banco Mundial (remesas recibidas e inversión extranjera directa, entradas netas).* ([ver el diagrama](https://aaramirez.github.io/banca/20-remesas.html#20-diagrama-1))

## Los operadores de transferencia de dinero (MTO) y sus redes: agentes de envío y agentes de pago

Quien organiza el viaje de una remesa suele ser un **operador de transferencia de dinero** (**MTO**, *money transfer operator*): una empresa autorizada para recibir dinero en un país y entregarlo en otro. Hay MTO con miles de puntos físicos y otros que son solo una aplicación. Envíos Puente es el operador ficticio de este curso.

Un MTO no tiene oficinas en todas partes. Trabaja con dos tipos de **agentes**:

- el **agente de envío** (*send agent*) recibe el dinero del remitente: un locutorio, una tienda, una farmacia o la propia aplicación;
- el **agente de pago** o **pagador** (*payout agent*, *paying partner*) entrega el dinero al destinatario: un banco, una cadena de tiendas, una billetera móvil.

En el país de Patricia, Envíos Puente paga a cuenta a través de Banco Ejemplo, donde mantiene una cuenta, y en efectivo en las sucursales de Farmacias Ejemplo, que ya funcionan como **corresponsal no bancario** (un comercio que presta servicios de banco) y que ya conoces del [capítulo de canales](https://aaramirez.github.io/banca/11-voz-mensajeria-y-agentes.html).

*Diagrama: **La red de Envíos Puente.** A la izquierda, el país de envío: Agustín paga con la aplicación o en un agente. En el centro, los sistemas del operador, que validan, convierten y asignan el pagador. A la derecha, el país de destino: la cuenta de Patricia en Banco Ejemplo, el efectivo en una sucursal de Farmacias Ejemplo o una billetera.* ([ver el diagrama](https://aaramirez.github.io/banca/20-remesas.html#20-diagrama-2))

## El corredor: un par de países con su demanda, sus competidores y sus precios

No existe un precio de «mandar dinero al extranjero». Existe el precio de un **corredor** (*corridor*): un país de origen y otro de destino, como España y el país de Patricia. En cada corredor cambian cuánta gente envía, qué operadores compiten, qué formas de pago hay y qué tan estable es la moneda. Un corredor con mucho volumen y muchos competidores suele ser barato; uno chico, con uno o dos operadores, caro. El Banco Mundial publica los precios por corredor en su base **Remittance Prices Worldwide** (precios mundiales de las remesas), que usarás en la práctica.

## Cómo se mueve el dinero de verdad: prefondeo, liquidación neta entre operador y pagador, y cambio de divisas

Aquí está el truco que hace que la remesa llegue en minutos: **los dólares ya estaban en el país de destino antes de que Agustín enviara los euros**.

> **Imagínalo así.** Es como un quiosco que vende recargas telefónicas. La operadora no manda dinero cada vez que alguien compra: el quiosco le adelantó un saldo, va descontando cada recarga y, cuando se acaba, vuelve a cargar. La recarga es instantánea porque el dinero ya estaba depositado.

A ese adelanto se le llama **prefondeo** (*prefunding*). Envíos Puente mantiene en Banco Ejemplo una cuenta en dólares con un saldo calculado para uno o dos días de pagos. Cuando llega la orden de Agustín:

1. Envíos Puente cobra 300 euros (más su comisión) en España y los guarda en su cuenta de allá.
2. Manda a Banco Ejemplo, por una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones: la puerta por la que un sistema le pide algo a otro) o por un archivo, la orden: «paga a Patricia Rojas tantos dólares».
3. Banco Ejemplo revisa la orden, **descuenta de la cuenta prefondeada** y abona a Patricia. Si la cuenta de Envíos Puente es del mismo banco, ni siquiera sale de sus libros.
4. Al final del día, Envíos Puente y sus pagadores hacen **liquidación neta** (*net settlement*): suman todo lo pagado (y, si el pagador también recibe envíos, restan lo recibido) y transfieren una sola diferencia. Con ella se **repone** el prefondeo.

*Diagrama: **La remesa de Agustín, mensaje por mensaje.** Participantes: Agustín, Envíos Puente, Banco Ejemplo y Patricia. ① Agustín envía 300 euros y paga 3 de comisión; ② el operador lo identifica, filtra listas y calcula los dólares; ③ manda la orden por API; ④ el banco la revisa y descuenta la cuenta prefondeada; ⑤ abona a Patricia; ⑥ confirma al operador, que ⑦ avisa a Agustín. ⑧ Al cierre del día, una sola transferencia por el neto repone la cuenta.* ([ver el diagrama](https://aaramirez.github.io/banca/20-remesas.html#20-diagrama-6))

El cambio de euros a dólares ocurre en algún punto: normalmente lo hace Envíos Puente, que compra dólares en grandes cantidades a una tasa cercana a la media y aplica al cliente una tasa un poco peor. Ahí está una parte de su ganancia.

*Diagrama: **Prefondeo y liquidación neta.** La cuenta prefondeada de Envíos Puente en el banco pagador baja con cada remesa del día. Al cierre, una sola transferencia internacional por el neto la repone. Los montos son de ejemplo.* ([ver el diagrama](https://aaramirez.github.io/banca/20-remesas.html#20-diagrama-3))

El riesgo del operador es claro: si el prefondeo se acaba un viernes, el pago no sale hasta que entre la reposición, y esa transferencia puede tardar días. Por eso el operador vigila el saldo y pronostica los días fuertes, como los de quincena y los anteriores a las fiestas. El riesgo del pagador es el inverso: pagar sin fondos suficientes.

## Pago en efectivo, a cuenta y a billetera: lo que cambia para el que recibe

La forma de cobro cambia la experiencia y el costo:

| Forma | Lo que necesita el destinatario | A favor | En contra |
|---|---|---|---|
| **A cuenta** (*account deposit*) | Cuenta bancaria | Llega sola, queda registro | No sirve sin cuenta |
| **En efectivo** (*cash pickup*) | Documento y código de retiro | Sirve sin banco | Hay que viajar, hacer fila y puede faltar efectivo en el punto |
| **A billetera móvil** (*mobile wallet*) | Celular y billetera | Rápido, se gasta o se retira | Depende de que la billetera se use en la zona |

Patricia la recibe en su cuenta. Si prefiriera efectivo, Agustín le mandaría un código y ella iría a una sucursal de Farmacias Ejemplo, donde el vendedor le pediría el documento, compararía el nombre y le entregaría los billetes. Fíjate que en ese caso **la sucursal necesita efectivo**: es la misma logística que verás en los [cajeros](https://aaramirez.github.io/banca/14-cajeros-automaticos.html).

## El costo: comisión más margen cambiario, y la meta del 3 % de los Objetivos de Desarrollo Sostenible de la ONU

El precio de una remesa tiene dos partes:

- la **comisión** (*fee*): un cargo visible, fijo o por tramos;
- el **margen cambiario** (*FX margin*): la diferencia entre la tasa media y la tasa que te aplican, que no aparece como cargo.

Sumadas, expresadas como porcentaje del monto enviado, forman el costo total. Agustín paga 303 euros (300 más 3 de comisión). Si la tasa media fuera 1,1000 dólares por euro y Envíos Puente le aplica 1,0835 (1,5 % peor), Patricia recibe **325,05 dólares**. A la tasa media habrían sido 330,00: los 4,95 de diferencia son el margen, unos 4,50 euros. El costo total es 3 + 4,50 = 7,50 euros, el **2,5 %** de los 300. Los datos son simulados.

Los Objetivos de Desarrollo Sostenible (**ODS**, *Sustainable Development Goals*) de la ONU incluyen la meta **10.c**: para 2030, reducir a menos del **3 %** el costo de las remesas de los migrantes y eliminar los corredores que cuesten más del 5 %. La base del Banco Mundial mostraba, en el tercer trimestre de 2025, un promedio mundial por encima del 6 %, según el seguimiento del Banco Mundial, para enviar 200 dólares: más del doble de la meta. Envíos chicos sufren más, porque una comisión fija de 5 dólares es el 2,5 % de 200 pero el 10 % de 50.

*Diagrama: **Las dos capas del precio.** La barra muestra los euros que paga Agustín: la parte que llega a Patricia, el margen cambiario y la comisión. La comisión se ve en la pantalla; el margen se descubre comparando la tasa aplicada con la tasa media.* ([ver el diagrama](https://aaramirez.github.io/banca/20-remesas.html#20-diagrama-4))

> **Laboratorio interactivo: La remesa del hermano**
>
> Elige cómo envía Agustín, cómo y en qué moneda recibe Patricia y cuánto manda. Mira cuánto paga él, cuánto recibe ella, en cuánto tiempo y qué parte del monto se quedó en el camino.
>
> Se usa en la página: https://aaramirez.github.io/banca/20-remesas.html#20-lab-1

> **Laboratorio interactivo: Compara corredores**
>
> Cinco operadores ficticios del mismo corredor. Mueve el monto, la comisión y el margen de cada uno y mira cuáles quedan debajo de la meta del 3 %. Activa la casilla «mostrar solo comisión» para ver lo que anuncia la publicidad.
>
> Se usa en la página: https://aaramirez.github.io/banca/20-remesas.html#20-lab-2

### Práctica (en el navegador): Busca tu corredor en Remittance Prices Worldwide

Vas a consultar la base pública del Banco Mundial para ver los precios reales de enviar dinero a tu país. No necesitas registro.

1. Entra a [remittanceprices.worldbank.org](https://remittanceprices.worldbank.org/).
2. Busca la sección de corredores, elige un país emisor (por ejemplo, España o Estados Unidos) y como destino el tuyo (o el más cercano que aparezca).
3. Elige el monto de **200 dólares** (o su equivalente) y mira la lista de servicios.
4. Anota de tres operadores la comisión, el margen cambiario, el costo total y la velocidad. Fíjate si son banco, operador o aplicación.

**Qué observar:** cuánto del costo es comisión y cuánto margen cambiario, qué tipo de operador es más barato y si algún corredor cumple la meta del 3 %. Compara dos corredores: el de mayor volumen suele tener más competencia y menor precio.

## Cumplimiento: KYC del que envía y del que recibe, límites, listas y fraccionamiento

Mover dinero por fuera de una cuenta bancaria tradicional atrae a quienes quieren esconder su origen. Por eso las remesas se vigilan como parte de la [prevención de lavado](https://aaramirez.github.io/banca/24-prevencion-de-lavado.html):

- **KYC** (*Know Your Customer*, conozca a su cliente) del remitente: documento, dirección y, según el monto, el origen del dinero.
- **Identificación del destinatario** al pagar, sobre todo en efectivo.
- **Límites** por envío, por mes y por persona.
- **Filtrado contra listas** de sanciones de remitente y destinatario.
- **Detección del fraccionamiento** (*structuring*, *smurfing*): partir un envío grande en varios pequeños para quedar por debajo de un umbral que exigiría más datos. El operador suma los envíos de la misma persona, del mismo destinatario o del mismo dispositivo para detectarlo.
- **Regla de viaje** (*travel rule*): los datos del ordenante y del beneficiario viajan con el dinero. El estándar internacional lo fija el **GAFI** (Grupo de Acción Financiera, *Financial Action Task Force*, FATF), que también pide que los operadores de remesas estén registrados o autorizados y que respondan por sus agentes.

También hay un riesgo del otro lado: estafas que piden mandar una remesa a un desconocido, o que usan a alguien como **mula** para recibir y reenviar dinero. Lo que el pagador puede hacer es comparar cada envío con el historial del cliente y preguntar cuando no cuadra.

*Diagrama: **Los controles de una remesa, en orden.** Antes de cobrar: identificar al remitente, filtrar listas y sumar los envíos anteriores. Antes de pagar: filtrar de nuevo y comprobar que quien cobra es quien dice ser. Una alerta en cualquier punto detiene el envío para que alguien lo revise.* ([ver el diagrama](https://aaramirez.github.io/banca/20-remesas.html#20-diagrama-5))

## Remesas con criptoactivos y monedas estables: la promesa, los riesgos de volatilidad, custodia, fraude y lavado

Un **criptoactivo** (*crypto-asset*) es un activo digital que se registra en una **cadena de bloques** (*blockchain*), un libro contable compartido entre muchas computadoras. Una **moneda estable** (*stablecoin*) es un criptoactivo que promete valer siempre lo mismo que una moneda, por ejemplo un dólar, respaldado (cuando la promesa es seria) por reservas en efectivo y deuda de corto plazo.

La **promesa**: transferir a toda hora, en minutos, con una comisión de red baja y sin corresponsales. La trampa está en los extremos. Agustín tiene que **comprar** la moneda estable con euros y Patricia tiene que **venderla** por dólares, y en esas dos puertas hay comisiones y márgenes. Si el destino no tiene un buen servicio de cambio, el ahorro de la red se esfuma.

Los **riesgos**:

- **Volatilidad**: un criptoactivo sin respaldo puede caer mucho en horas. Una moneda estable también puede perder su paridad: en marzo de 2023, cuando quebró un banco regional de Estados Unidos donde su emisor guardaba 3 300 millones de dólares de reservas, la moneda estable USDC, que emite una empresa privada y promete valer un dólar, llegó a cotizar cerca de 0,88 dólares, antes de recuperarse. En mayo de 2022 otra, TerraUSD, que se sostenía con un algoritmo y no con reservas, colapsó.
- **Custodia**: quien tiene la clave privada controla el dinero. Si se pierde o la roban, no hay un banco que la reponga; si la guarda una plataforma, el riesgo es el de esa plataforma.
- **Fraude**: las transferencias son prácticamente irreversibles, lo que las hace atractivas para las estafas.
- **Lavado**: las direcciones no tienen nombre. Por eso el GAFI exige que los **proveedores de servicios de activos virtuales** (**VASP**, *virtual asset service providers*) cumplan las mismas obligaciones, incluida la regla de viaje, y varios países han dictado leyes propias para las monedas estables.

La pregunta útil para un operador o un banco no es si la tecnología es nueva, sino **quién responde** si algo falla y cuánto le cuesta al que recibe, con las dos puertas incluidas.

> **Un caso real.** Varios operadores de remesas del mundo han recibido multas importantes por controles de prevención de lavado insuficientes en sus agentes: agentes que aceptaban envíos fraccionados, documentos dudosos o montos que no cuadraban con el cliente. La lección, que se repite en los casos públicos, es que el operador responde por lo que hacen sus agentes, y que sumar los envíos de una misma persona en toda la red es más eficaz que revisar cada punto por separado.

> **En la práctica.** Si atiendes a clientes que reciben remesas, no compares solo la comisión: calcula cuánto recibirá la persona con cada opción. Si trabajas en operaciones de un banco pagador, revisa la conciliación diaria con el operador (lo pagado contra lo liquidado) y vigila el saldo prefondeado antes de los fines de semana largos.

**Lo que te llevas:** el precio real de una remesa es la comisión más el margen cambiario: comparar solo la comisión engaña.

### Pruébate

- **¿Qué es el prefondeo y por qué hace que una remesa llegue en minutos?**
  Respuesta: Es el saldo que el operador deja por adelantado donde va a pagar. El dinero ya está en el destino; la orden solo lo descuenta y lo abona.
- **¿Qué es la liquidación neta entre operador y pagador?**
  Respuesta: Sumar lo pagado (y restar lo recibido, si hay) en un período y transferir una sola diferencia, en lugar de una por remesa.
- **Un operador anuncia «comisión cero». ¿Cómo sabes si es barato?**
  Respuesta: Compara la tasa que aplica con la tasa media: el costo está en el margen cambiario. Calcula cuánto recibe la persona.
- **¿Qué dice la meta 10.c de la ONU?**
  Respuesta: Reducir para 2030 el costo de las remesas a menos del 3 % y eliminar corredores con costos superiores al 5 %.
- **¿Qué es fraccionar un envío y cómo se detecta?**
  Respuesta: Partirlo en varios pequeños para quedar debajo de un umbral; se detecta sumando los envíos por persona, destinatario o dispositivo.
- **¿Por qué una moneda estable puede no ser estable?**
  Respuesta: Porque su valor depende de las reservas y de que la gente confíe en que se canjean; si esas reservas se ven en riesgo, el precio se despega.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cuánto pesan las remesas en el PIB de tu país y cómo cambiaron en los últimos cinco años?
   Pista: indicadores del Banco Mundial, «personal remittances received».
2. ¿Qué autoridad autoriza a los operadores de remesas en tu país y qué exige a sus agentes?
   Pista: busca en el supervisor financiero «transferencia de dinero».
3. ¿Qué es una billetera móvil como las de África oriental y qué hizo distinta la experiencia de M-Pesa?
   Pista: busca «M-Pesa history».
4. ¿Qué impuestos o retenciones se aplican a las remesas en el país emisor o receptor?
   Pista: busca «remittance tax» con el nombre del país.
5. ¿Cómo comprueba una app que el dispositivo que envía es el mismo de siempre?
   Pista: busca «device fingerprinting».

### Para saber más

- [ONU: Objetivo 10, meta 10.c sobre el costo de las remesas (en inglés)](https://sdgs.un.org/goals/goal10) · norma
- [Banco Mundial: datos de remesas como % del PIB (Honduras, en JSON)](https://api.worldbank.org/v2/country/HND/indicator/BX.TRF.PWKR.DT.GD.ZS?format=json) · datos
- [Banco Mundial: migración y remesas (en inglés)](https://www.worldbank.org/en/topic/migration) · referencia
- [FSB: recomendaciones sobre monedas estables globales (en inglés)](https://www.fsb.org/2023/07/high-level-recommendations-for-the-regulation-supervision-and-oversight-of-global-stablecoin-arrangements-final-report/) · norma
- [Reserva Federal: la quiebra de un banco y las monedas estables (en inglés)](https://www.federalreserve.gov/econres/notes/feds-notes/in-the-shadow-of-bank-run-lessons-from-the-silicon-valley-bank-failure-and-its-impact-on-stablecoins-20251217.html) · lectura
