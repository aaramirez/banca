---
titulo: "Transferencias internacionales: corresponsales y SWIFT"
curso: "Cómo funciona un banco"
posicion: "Capítulo 19 de 24"
url: https://aaramirez.github.io/banca/19-transferencias-internacionales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Transferencias internacionales: corresponsales y SWIFT

*Patricia le paga 1 200 euros a una universidad de Barcelona. El dinero no cruza el océano en un sobre: se mueven anotaciones entre cuentas que unos bancos tienen en otros, con mensajes que avisan qué anotar. Este capítulo sigue ese pago eslabón por eslabón.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/19-transferencias-internacionales.html.

Lunes 3 de mayo de 2027, 16:40. Patricia Rojas se inscribió en un curso de farmacia clínica en la **Universidad del Mediterráneo**, en Barcelona. La universidad le mandó una factura de **1 200 euros** y un número de cuenta: `ES85 0999 0001 7000 1234 5678`. Patricia tiene su dinero en dólares, en la cuenta de ahorro `21-0045871-3` de Banco Ejemplo. Abre la app, escribe los datos, confirma y aparece un mensaje: «Su transferencia internacional fue recibida. Se enviará el martes».

¿Por qué el martes y no ahora? ¿Por qué el banco le pregunta quién paga las comisiones? ¿Y por qué, si todo es digital, este pago tarda más que el arriendo que Patricia le manda a su arrendador en segundos, que viste en [Pagos locales](https://aaramirez.github.io/banca/18-pagos-locales.html)? Porque entre Banco Ejemplo y el banco de la universidad no hay una red común que mueva el dinero. Hay una **cadena** de bancos que se conocen entre sí.

## La banca corresponsal: ningún banco tiene cuenta en todos los demás

> **Imagínalo así.** Imagina que quieres hacerle llegar dinero a un primo en un pueblo lejano donde no tienes a nadie. Conoces a una comerciante que sí hace negocios allá. Tú le das el dinero a ella, ella le debe al comerciante del pueblo, y él le paga a tu primo. Nadie llevó billetes por el camino: se cambiaron deudas. Si no conoces a nadie que llegue hasta el pueblo, necesitas una segunda persona en medio, y cada una cobra por el favor.

Dentro de un país, los bancos se pagan entre sí usando las cuentas que todos tienen en el banco central, como viste con el **LBTR** (liquidación bruta en tiempo real, en inglés *Real-Time Gross Settlement*) del banco central y la cámara. Entre países no hay un banco central del mundo. Banco Ejemplo no puede tener cuenta en los miles de bancos que existen: cada una cuesta dinero, hay que revisarla y mantener en ella fondos quietos. La solución es la **banca corresponsal** (*correspondent banking*): un banco, el **corresponsal** (*correspondent bank*), le presta servicios de cuenta y pago a otro, llamado **respondiente** (*respondent bank*), en un país o en una moneda donde este no está.

Banco Ejemplo es un banco mediano. Para pagar en euros usa a un corresponsal de Fráncfort que aquí llamamos **Eurobanco Ejemplo** (BIC `EUEJDEFF`, ficticio). Eurobanco Ejemplo, a su vez, está conectado con el sistema de pagos en euros y conoce al banco de la universidad, **Banco del Puerto** (BIC `PUERESBB`, ficticio), en Barcelona.

*Diagrama: **El pago de Patricia: la cadena de bancos.** De arriba abajo, los participantes del viaje: Patricia, Banco Ejemplo, el corresponsal Eurobanco Ejemplo en Fráncfort, Banco del Puerto en Barcelona y la universidad. A la izquierda, por dónde va el dinero: en realidad son anotaciones en cuentas. A la derecha, los mensajes que le dicen a cada banco qué anotar.* ([ver el diagrama](https://aaramirez.github.io/banca/19-transferencias-internacionales.html#19-diagrama-1))

No todos los bancos consiguen corresponsal fácilmente. Cada corresponsal responde ante sus reguladores por lo que pasa por sus cuentas, y revisar a un banco pequeño de un país con riesgo alto puede costar más de lo que deja. Según datos del Comité de Pagos e Infraestructuras de Mercado (**CPMI**, *Committee on Payments and Market Infrastructures*) del Banco de Pagos Internacionales, citados por el banco central de Australia, las relaciones de corresponsalía activas en el mundo cayeron cerca de un 30 % entre 2011 y 2022. A ese abandono de clientes por precaución se le llama **de-risking** (reducción de riesgo por retirada). Para una región, perder corresponsales quiere decir pagos más caros y más lentos, y es una de las razones por las que la prevención de lavado importa tanto a un banco: lo verás en el [capítulo 24](https://aaramirez.github.io/banca/24-prevencion-de-lavado.html).

## Cuentas nostro y vostro: «nuestra cuenta en su banco» y «su cuenta en nuestro banco»

La relación entre Banco Ejemplo y Eurobanco Ejemplo se apoya en una cuenta. Vista desde Banco Ejemplo, es «**nuestra** cuenta en euros que está en **su** banco»: la cuenta **nostro** (del latín, «nuestro»). Vista desde Eurobanco Ejemplo, es «**su** cuenta (la de Banco Ejemplo) que está en **nuestro** banco»: la cuenta **vostro** (del latín, «vuestro»). Es **la misma cuenta** mirada desde los dos lados.

*Diagrama: **Una cuenta, dos miradas.** Banco Ejemplo anota en su contabilidad un activo: «mi cuenta en euros en Eurobanco». Eurobanco anota en la suya un pasivo: «le debo estos euros a Banco Ejemplo». Cuando Eurobanco descuenta 1 200 euros de esa cuenta, los dos libros deben cambiar igual; si no coinciden, hay una diferencia que alguien tiene que investigar.* ([ver el diagrama](https://aaramirez.github.io/banca/19-transferencias-internacionales.html#19-diagrama-2))

Para Banco Ejemplo, la cuenta nostro es un **activo**: dinero suyo que otro guarda. Para Eurobanco Ejemplo, es un **pasivo**: dinero que le debe a otro banco, como los depósitos de cualquier cliente. La tesorería de Banco Ejemplo, que dirige Nieves Landaeta, vigila que haya saldo suficiente en cada moneda, porque un pago no puede salir de una cuenta vacía, y que no haya de más, porque ese dinero quieto no gana casi nada.

Cada mañana, el corresponsal manda el extracto de la cuenta, hoy como un mensaje `camt.053` (de la familia `camt`, *cash management*, gestión de efectivo), y el área de operaciones lo compara línea por línea con lo que Banco Ejemplo cree que salió. Eso es la **conciliación** (*reconciliation*). El pago de Patricia, con su referencia propia, debe aparecer en ambos libros por el mismo monto. El detalle de cómo se asientan estas cuentas está en [Contabilidad y regulación](https://aaramirez.github.io/banca/05-contabilidad-y-regulacion.html).

## SWIFT: la red de mensajería, el BIC y el IBAN (SWIFT mueve mensajes, no dinero)

Cuando se habla de «mandar plata por SWIFT» se confunden dos cosas. **SWIFT** (*Society for Worldwide Interbank Financial Telecommunication*, sociedad para las telecomunicaciones financieras interbancarias mundiales) es una cooperativa con sede en Bélgica, fundada en 1973, que opera una **red de mensajería** segura entre más de 11 000 instituciones. SWIFT **no tiene cuentas** de tus bancos ni guarda tu dinero: lleva el mensaje que dice «anota esto». El dinero se mueve cuando los bancos cambian los saldos de las cuentas nostro y vostro, o a través de un sistema de pagos como los de los bancos centrales.

> **Imagínalo así.** SWIFT es el servicio de mensajería certificada entre bancos, no el camión que lleva la plata. Entrega un sobre firmado y sellado, con la garantía de que nadie lo cambió en el camino. Lo que hay dentro es una instrucción.

Para que el mensaje llegue, hay que identificar al banco y a la cuenta. Dos códigos hacen ese trabajo:

- El **BIC** (*Business Identifier Code*, código identificador de entidad), de la norma ISO 9362, identifica al banco. Tiene 8 u 11 caracteres: cuatro de la entidad, dos del país, dos de la ubicación y, opcionalmente, tres de la sucursal. El de Banco Ejemplo, `BCEJZZ2X`, es ficticio, como el código de país `ZZ`.
- El **IBAN** (*International Bank Account Number*, número internacional de cuenta bancaria), de la norma ISO 13616, identifica la cuenta. Empieza con el país, sigue con dos **dígitos de control** y termina con el banco, la sucursal y la cuenta. La longitud depende del país; en España son 24 caracteres. Algunos países, como Estados Unidos, no lo usan.

*Diagrama: **Anatomía del IBAN de la universidad y del BIC de Banco Ejemplo.** El IBAN se lee por bloques: `ES` es el país, `85` los dígitos de control, `0999` el banco, `0001` la sucursal, `70` el control nacional y el resto la cuenta. El BIC: `BCEJ` es la entidad, `ZZ` el país (ficticio) y `2X` la ubicación.* ([ver el diagrama](https://aaramirez.github.io/banca/19-transferencias-internacionales.html#19-diagrama-3))

Los dígitos de control no son adorno: permiten detectar un número mal copiado antes de enviar el dinero. El método es el **módulo 97**: se pasan los cuatro primeros caracteres al final, se cambia cada letra por un número (A = 10, B = 11, hasta Z = 35) y el número larguísimo que resulta, dividido entre 97, debe dejar **resto 1**. Si Patricia cambia un solo dígito, el resto deja de ser 1 y la app puede avisarle en el acto. Eso no prueba que la cuenta exista ni que sea de la universidad: solo que el número está bien formado.

### Práctica (en la terminal): Valida los dígitos de control de un IBAN

Vas a comprobar con Python el módulo 97 de un IBAN de ejemplo muy conocido y ver que un solo dígito cambiado lo delata. No necesitas instalar nada más que Python. Crea un archivo `iban.py` con este contenido:

```
def resto(iban):
    s = iban.replace(" ", "").upper()
    s = s[4:] + s[:4]
    numero = "".join(str(int(c, 36)) for c in s)
    return int(numero) % 97

for iban in ["GB82 WEST 1234 5698 7654 32",
             "GB82 WEST 1234 5698 7654 33",
             "ES85 0999 0001 7000 1234 5678",
             "ES85 0999 0001 7000 1234 5687"]:
    print(iban, "->", resto(iban), "OK" if resto(iban) == 1 else "MAL")
```

```
# Windows (PowerShell)
python iban.py

# macOS y Linux
python3 iban.py
```

**Qué observar:** el primer IBAN es el ejemplo británico que se publica en muchas guías y da resto 1; el segundo solo cambió el último dígito y falla. El tercero es el de la universidad ficticia y el cuarto intercambió dos dígitos: también falla. Así una app descarta un número mal escrito **antes** de que salga el pago.

## Los mensajes: MT103 y MT202 COV, y sus equivalentes MX (pacs.008 y pacs.009)

Los mensajes tienen formatos. Durante décadas se usaron los **MT** (*Message Type*, tipo de mensaje) de SWIFT, de texto con etiquetas numéricas. El más conocido es el **MT103**, «pago de un cliente»: lleva quién paga, a quién, cuánto, en qué fecha valor, por qué bancos y quién paga las comisiones.

Los formatos nuevos, llamados **MX**, pertenecen a la norma **ISO 20022**, un lenguaje común para mensajes financieros escrito en **XML** (*Extensible Markup Language*, lenguaje de marcado extensible). El equivalente del MT103 es el `pacs.008`. La sigla `pacs` viene de *payments clearing and settlement* (compensación y liquidación de pagos).

Hay dos maneras de pagar a través de corresponsales:

- **Método en serie** (*serial method*): el mensaje pasa de banco en banco, con el dinero. Banco Ejemplo le manda un `pacs.008` al corresponsal, el corresponsal le manda otro al banco de la universidad. Cada uno ve el pago completo.
- **Método de cobertura** (*cover method*): Banco Ejemplo le avisa **directamente** al banco de la universidad qué pago viene (el `pacs.008`, antes MT103) y, por separado, mueve la plata entre bancos con una **transferencia entre instituciones**, la cobertura, que en los MT era el **MT202 COV** y en MX es el `pacs.009 COV`.

*Diagrama: **En serie o con cobertura.** Arriba, el método en serie: un solo mensaje que viaja junto con el pago, salto por salto. Abajo, el método de cobertura: el aviso al banco de la universidad va directo y la plata se mueve aparte, por la cadena de corresponsales, con una cobertura que copia los datos del cliente. Es más rápido avisar, pero hay que casar dos mensajes.* ([ver el diagrama](https://aaramirez.github.io/banca/19-transferencias-internacionales.html#19-diagrama-4))

El «COV» del final es importante y nace de una lección de cumplimiento. Antes existía una cobertura, el MT202 a secas, que no decía quién era el cliente que había detrás: el corresponsal movía millones sin saber de quién eran ni para quién. En 2009 el Comité de Basilea publicó lineamientos de transparencia para los pagos de cobertura y SWIFT creó el **MT202 COV**, que obliga a llevar los datos del ordenante y del beneficiario. Así el corresponsal puede revisarlos contra las listas de sanciones.

## La migración a ISO 20022: datos estructurados, direcciones completas y qué ganan cumplimiento y conciliación

La comunidad de SWIFT migró los pagos entre instituciones de MT a MX. Hubo un período de **coexistencia** en el que convivían los dos, que terminó el **22 de noviembre de 2025**: desde entonces las instrucciones de pago entre instituciones viajan en formato ISO 20022, según las reglas llamadas **CBPR+** (*Cross-Border Payments and Reporting Plus*, pagos e informes transfronterizos), que afinan la norma para SWIFT.

¿Qué gana el banco? El MT103 guardaba muchas cosas como **texto libre** en líneas cortas: nombre y dirección mezclados en cuatro líneas de 35 caracteres, sin tildes ni eñes. Para una computadora, «Calle 10 Barcelona» podía ser una calle, una ciudad o parte del nombre. En el `pacs.008` cada dato tiene su casilla: el nombre en una, la calle en otra, el código postal en otra, la ciudad y el país en las suyas. Con eso:

- el área de cumplimiento puede filtrar **nombre contra nombre y país contra país**, con menos falsas alarmas;
- la conciliación cuadra sola más pagos, porque la referencia viaja completa;
- el banco receptor procesa sin que una persona tenga que interpretar.

Un detalle vivo: el plan original de CBPR+ era retirar en noviembre de 2026 las direcciones **no estructuradas** (texto libre). SWIFT revisó ese calendario, así que la fecha vigente se consulta en swift.com antes de planear un proyecto. En cualquier caso, conviene enviar ya las direcciones en sus casillas.

> **Laboratorio interactivo: Del MT103 al pacs.008: el mismo pago en dos idiomas**
>
> Escribe el nombre y la dirección del beneficiario y mira cómo quedan en el formato viejo y en el nuevo. Toca cualquier fila para resaltar el mismo dato en los dos mensajes. Prueba con una universidad de nombre largo o con tildes.
>
> Se usa en la página: https://aaramirez.github.io/banca/19-transferencias-internacionales.html#19-lab-2

### Práctica (en la terminal): Valida un pacs.008 contra el esquema público y luego rómpelo

La norma ISO 20022 publica, para cada mensaje, un **esquema XSD** (*XML Schema Definition*, definición de esquema XML): el molde que dice qué casillas son obligatorias y qué valores admiten. Necesitas Python y una carpeta nueva.

1. Entra con el navegador a [iso20022.org](https://www.iso20022.org/), busca en el catálogo de mensajes `pacs.008` y descarga el esquema XSD de la versión `pacs.008.001.08` (la que usa CBPR+). Las versiones anteriores están en el archivo de mensajes. Guárdalo en la carpeta como `pacs.008.001.08.xsd`.
2. Instala la biblioteca en un entorno virtual:

```
# Windows (PowerShell)
python -m venv venv
venv\Scripts\python -m pip install xmlschema

# macOS y Linux
python3 -m venv venv
venv/bin/python -m pip install xmlschema
```

3. Crea `pago.xml` con este mensaje de ejemplo, con datos ficticios:

```
<?xml version="1.0" encoding="UTF-8"?>
<Document xmlns="urn:iso:std:iso:20022:tech:xsd:pacs.008.001.08">
  <FIToFICstmrCdtTrf>
    <GrpHdr>
      <MsgId>BCEJ-20270503-0017</MsgId>
      <CreDtTm>2027-05-03T16:40:00-04:00</CreDtTm>
      <NbOfTxs>1</NbOfTxs>
      <SttlmInf><SttlmMtd>INDA</SttlmMtd></SttlmInf>
    </GrpHdr>
    <CdtTrfTxInf>
      <PmtId>
        <InstrId>BCEJ-TR-000017</InstrId>
        <EndToEndId>MATRICULA-2027-ROJAS</EndToEndId>
        <UETR>8d3f6c1a-2b47-4e9a-9c55-7a1f0b6d2e83</UETR>
      </PmtId>
      <IntrBkSttlmAmt Ccy="EUR">1200.00</IntrBkSttlmAmt>
      <IntrBkSttlmDt>2027-05-04</IntrBkSttlmDt>
      <ChrgBr>DEBT</ChrgBr>
      <InstgAgt><FinInstnId><BICFI>BCEJZZ2X</BICFI></FinInstnId></InstgAgt>
      <InstdAgt><FinInstnId><BICFI>EUEJDEFF</BICFI></FinInstnId></InstdAgt>
      <Dbtr>
        <Nm>Patricia Rojas</Nm>
        <PstlAdr><TwnNm>Ciudad Ejemplo</TwnNm><Ctry>ZZ</Ctry></PstlAdr>
      </Dbtr>
      <DbtrAcct><Id><Othr><Id>21-0045871-3</Id></Othr></Id></DbtrAcct>
      <DbtrAgt><FinInstnId><BICFI>BCEJZZ2X</BICFI></FinInstnId></DbtrAgt>
      <CdtrAgt><FinInstnId><BICFI>PUERESBB</BICFI></FinInstnId></CdtrAgt>
      <Cdtr>
        <Nm>Universidad del Mediterráneo</Nm>
        <PstlAdr><StrtNm>Carrer de la Universitat</StrtNm><BldgNb>10</BldgNb><PstCd>08007</PstCd><TwnNm>Barcelona</TwnNm><Ctry>ES</Ctry></PstlAdr>
      </Cdtr>
      <CdtrAcct><Id><IBAN>ES8509990001700012345678</IBAN></Id></CdtrAcct>
      <RmtInf><Ustrd>Curso de farmacia clinica, factura UM-2027-0412</Ustrd></RmtInf>
    </CdtTrfTxInf>
  </FIToFICstmrCdtTrf>
</Document>
```

4. Crea `validar.py`:

```
import sys
import xmlschema

esquema = xmlschema.XMLSchema("pacs.008.001.08.xsd")
errores = list(esquema.iter_errors(sys.argv[1]))
if not errores:
    print("VALIDO:", sys.argv[1])
for e in errores[:5]:
    print("ERROR en", e.path)
    print("  ", e.reason)
```

5. Valida el mensaje:

```
# Windows (PowerShell)
venv\Scripts\python validar.py pago.xml

# macOS y Linux
venv/bin/python validar.py pago.xml
```

6. Ahora rómpelo de cuatro formas, una por vez, guardando y volviendo a validar: borra la línea `<NbOfTxs>`, cambia `Ccy="EUR"` por `Ccy="Euros"`, escribe la fecha como `04/05/2027` y cambia `DEBT` por `OUR`.

**Qué observar:** el mensaje original dice `VALIDO`. Al romperlo, el validador dice **qué casilla** falla y por qué: falta un elemento obligatorio en el encabezado, la moneda no tiene tres letras, la fecha no está en formato año-mes-día y `OUR` no existe en ISO 20022 (allí se escribe `DEBT`, `CRED`, `SHAR` o `SLEV`). El esquema no sabe si el dinero existe ni si el IBAN es el de la universidad: solo comprueba la forma.

## SWIFT gpi: rastrear el pago como un paquete y saber quién cobró cuánto

Antes, después de enviar un pago internacional, nadie sabía dónde estaba. **SWIFT gpi** (*global payments innovation*, innovación global en pagos), lanzado en 2017, cambió eso con dos piezas. La primera es el **UETR** (*Unique End-to-end Transaction Reference*, referencia única de la transacción de punta a punta): un identificador de 36 caracteres, como `8d3f6c1a-2b47-4e9a-9c55-7a1f0b6d2e83`, que nace con el pago y que cada banco copia en los mensajes siguientes. Desde noviembre de 2018 es obligatorio en los MT103 y MT202, sea o no el banco miembro de gpi. La segunda es un **rastreador** (*tracker*) central donde los bancos miembros anotan el estado: recibido, en proceso, rechazado, acreditado, y cuánto descontaron.

*Diagrama: **El rastreo con UETR.** Cada banco que recibe el pago informa al rastreador, con el mismo identificador, la hora y lo que descontó. Banco Ejemplo consulta ahí y le puede decir a Patricia en qué eslabón está. Los tiempos son de ejemplo.* ([ver el diagrama](https://aaramirez.github.io/banca/19-transferencias-internacionales.html#19-diagrama-5))

Para Patricia, esto se ve en la app como el seguimiento de un paquete: «enviado», «en el corresponsal», «acreditado». Para el área de operaciones de Banco Ejemplo, es la diferencia entre escribir correos a tres bancos o ver la respuesta en una pantalla.

## El cambio de divisas: la tasa, el margen y quién la aplica (las divisas como instrumento están en Inversiones)

Patricia tiene dólares y la universidad quiere euros. Alguien tiene que cambiar. Lo normal es que lo haga **Banco Ejemplo** antes de enviar (puede hacerlo también el corresponsal o el banco receptor, según cómo se pida). La tasa que se anuncia en las noticias es la **tasa media** (*mid-market rate*): el punto entre lo que se paga por comprar y por vender esa moneda entre grandes bancos. A un cliente se le aplica una tasa de venta un poco peor. La diferencia es el **margen cambiario** (*FX markup*), y es un ingreso del banco aunque no aparezca como «comisión».

En este ejemplo, con datos simulados: la tasa media es **1,1000 dólares por euro** y Banco Ejemplo vende a **1,1220**, un margen del 2 %. Los 1 200 euros le cuestan a Patricia `1 200 × 1,1220 = 1 346,40` dólares. A la tasa media habrían sido 1 320,00: los 26,40 de diferencia son el margen, y no figuran en ninguna línea llamada «cargo». Siempre conviene comparar lo que sale de la cuenta con lo que llega al otro lado.

El mercado de divisas (quién cotiza, cómo se cubre el riesgo, qué es un contrato a plazo) está en el curso [Inversiones](https://aaramirez.github.io/inversiones/temario.html); aquí solo necesitas saber **quién aplica la tasa y cuándo**, porque la tasa de la tarde puede no ser la de la mañana siguiente.

## Por qué tarda y cuánto cuesta: horarios, controles de sanciones, comisiones OUR, SHA y BEN, y el reclamo de la plata que no llegó

Cuatro cosas alargan un pago internacional:

- **Los horarios de corte** (*cut-off times*): cada banco deja de procesar pagos del día a cierta hora. Patricia envió a las 16:40 de un lunes, después del corte de Banco Ejemplo: su pago sale el martes.
- **Las zonas horarias y los fines de semana**: cuando abre Fráncfort, aquí todavía es de madrugada, y los sistemas de liquidación de algunas monedas no operan los sábados.
- **Los controles de sanciones**: cada banco de la cadena revisa nombres, países y bancos contra listas. Un nombre parecido al de una persona sancionada detiene el pago hasta que un analista lo revise. Verás cómo se ajustan esos filtros en el [capítulo 24](https://aaramirez.github.io/banca/24-prevencion-de-lavado.html).
- **Los datos incompletos**: un IBAN mal formado o un nombre que no coincide obligan a preguntar y a esperar.

Y quién paga las comisiones se decide al enviar, con una de tres opciones. En los MT es el campo `71A`; en ISO 20022, el elemento `ChrgBr`:

| Opción | Quién paga | Qué recibe la universidad | En ISO 20022 |
|---|---|---|---|
| **OUR** | Quien envía paga todo | El monto completo | `DEBT` |
| **SHA** (*shared*, compartido) | Quien envía paga a su banco; los demás descuentan del monto | Menos que lo enviado | `SHAR` |
| **BEN** (*beneficiary*, beneficiario) | Todas las comisiones salen del monto | Bastante menos | `CRED` |

La universidad exige recibir **los 1 200 euros**: si llegan 1 175, la matrícula queda con saldo pendiente. Antes de decidir, arma la cadena y mira lo que descuenta cada banco.

> **Laboratorio interactivo: La cadena de corresponsales**
>
> Elige la ruta del pago, quién paga las comisiones y cuándo se envía. Mira cuánto sale de la cuenta de Patricia, cuánto descuenta cada banco, cuánto llega y cuándo. Todos los montos son simulados.
>
> Se usa en la página: https://aaramirez.github.io/banca/19-transferencias-internacionales.html#19-lab-1

¿Y si el dinero no llega? La universidad escribe que no lo ve. El área de operaciones de Banco Ejemplo busca el UETR en el rastreador. Puede encontrar tres situaciones: está detenido en un control (se responde lo que falte), llegó pero con un descuento que la universidad no esperaba, o fue devuelto por una cuenta mal escrita, con el dinero menos gastos. Para pedir una corrección o una devolución existen mensajes de investigación, que en ISO 20022 son de la misma familia `camt`, como el `camt.056` de solicitud de cancelación. Cuanto antes se reclame, más probable es recuperar la plata.

> **Un caso real.** En febrero de 2016, atacantes que habían entrado a los sistemas del banco central de Bangladés enviaron instrucciones por SWIFT a la Reserva Federal de Nueva York, donde el banco central tenía su cuenta en dólares: una vostro, vista desde Nueva York. Varias órdenes se ejecutaron y 81 millones de dólares terminaron en cuentas de Filipinas; otras se frenaron, en parte porque una tenía un error de escritura. SWIFT no fue vulnerada como red: el problema estaba en los equipos del banco que originaba los mensajes. De ahí nació el programa de controles obligatorios **SWIFT CSP** (*Customer Security Programme*, programa de seguridad de clientes), que se estudia en el [capítulo 22](https://aaramirez.github.io/banca/22-estandares-de-seguridad.html). La lección: un mensaje auténtico no significa una orden legítima.

> **En la práctica.** Si trabajas en atención y un cliente pregunta «¿ya llegó mi transferencia?», pide la referencia, busca el UETR y distingue tres cosas: si salió del banco, en qué eslabón está y cuánto se descontó. Si trabajas en ventas, explica antes de enviar la diferencia entre tasa media, margen y comisión: la mayoría de los reclamos vienen de que el cliente esperaba que llegara el monto exacto y eligió SHA sin saberlo.

**Lo que te llevas:** un pago internacional es una cadena de cuentas entre bancos y de mensajes entre ellos: cada eslabón agrega tiempo, costo y un control.

### Pruébate

- **¿Qué diferencia hay entre una cuenta nostro y una vostro?**
  Respuesta: Es la misma cuenta vista desde los dos lados: para el banco que tiene dinero allí es nostro («nuestra cuenta en su banco»); para el que la lleva es vostro («su cuenta en nuestro banco»).
- **¿SWIFT mueve dinero?**
  Respuesta: No. Mueve mensajes seguros entre instituciones. El dinero se mueve cuando los bancos cambian los saldos de las cuentas o liquidan por un sistema de pagos.
- **¿Para qué sirven los dígitos de control del IBAN?**
  Respuesta: Para detectar un número mal copiado antes de enviar, con la prueba del módulo 97. No prueban que la cuenta exista ni de quién es.
- **¿Por qué se creó el MT202 COV?**
  Respuesta: Porque el MT202 de cobertura no decía quién era el cliente detrás del pago. La versión COV obliga a llevar al ordenante y al beneficiario para que los corresponsales puedan controlarlos.
- **Patricia elige SHA para pagar una factura de 1 200 euros. ¿Qué puede salir mal?**
  Respuesta: Que los corresponsales descuenten sus comisiones del monto y la universidad reciba menos de 1 200; quedaría un saldo pendiente.
- **¿Qué es el UETR?**
  Respuesta: Un identificador único del pago que nace al enviarlo y que cada banco copia, para rastrearlo de punta a punta.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un sistema de liquidación en moneda extranjera como CLS y qué riesgo evita?
   Pista: busca «CLS settlement Herstatt risk».
2. ¿En qué horario opera T2, el sistema en el que los bancos liquidan sus pagos en euros?
   Pista: busca «T2 operating hours».
3. ¿Qué países no usan IBAN y qué identificador usan en su lugar?
   Pista: busca «routing number ABA» y «SWIFT IBAN registry».
4. ¿Por qué el XML es más pesado que un MT y qué costo de proceso implica para un banco?
   Pista: busca «XML schema validation performance payments».
5. ¿Qué norma de protección de datos aplica cuando los datos del ordenante cruzan fronteras?
   Pista: busca «transferencias internacionales de datos personales» en tu país.

### Para saber más

- [BIS: transparencia en los pagos de cobertura (el origen del MT202 COV, en inglés)](https://www.bis.org/publ/bcbs154.htm) · norma
- [CPMI: datos de la banca corresponsal (en inglés)](https://www.bis.org/cpmi/paysysinfo/corr_bank_data.htm) · referencia
- [Banco de la Reserva de Australia: la corresponsalía en el Pacífico Sur (en inglés)](https://www.rba.gov.au/publications/bulletin/2023/jun/correspondent-banking-in-the-south-pacific.html) · lectura
- [FSB: metas del G20 para los pagos transfronterizos (en inglés)](https://www.fsb.org/work-of-the-fsb/financial-innovation-and-structural-change/cross-border-payments/g20-targets-for-enhancing-cross-border-payments-2/) · referencia
- [IBAN: estructura por país (en inglés)](https://www.iban.com/structure) · referencia
