---
titulo: "Pagos locales: cámaras, LBTR y pagos inmediatos"
curso: "Cómo funciona un banco"
posicion: "Capítulo 18 de 24"
url: https://aaramirez.github.io/banca/18-pagos-locales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Pagos locales: cámaras, LBTR y pagos inmediatos

*Un sábado por la mañana Patricia paga el arriendo a Rosendo, que es cliente de otro banco, y él lo ve al instante. Este capítulo sigue esos 650 dólares por los tres caminos que un país tiene para mover dinero entre bancos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/18-pagos-locales.html.

Sábado 1 de mayo de 2027, 8:10 de la mañana. Toca pagar el arriendo: **650** dólares. Patricia Rojas abre la app de Banco Ejemplo, elige «Pagar con PagoAhora», escribe el celular de su arrendador, **Rosendo Cornejo**, y confirma. La app le muestra el nombre antes de mandar («Rosendo C., Banco Austral»), ella revisa, confirma, y diez segundos después Rosendo recibe el aviso. Es sábado, es feriado y los bancos están cerrados.

Hace pocos años ese mismo pago habría esperado al lunes. Este capítulo explica por qué: qué pasa dentro de un banco, qué pasa entre dos bancos y qué tres caminos existen.

## Dentro del mismo banco y entre bancos: por qué no es lo mismo

> **Imagínalo así.** Si dos personas guardan su dinero en la misma caja de ahorros de un pueblo y una le paga a la otra, basta con cambiar dos anotaciones en el mismo cuaderno. Si cada una guarda en una caja distinta, además del cuaderno hay que mover monedas de una caja a la otra, o anotar que una le debe a la otra.

Una transferencia **dentro del mismo banco** (*on-us*) es un asiento en el *core*: se resta de una cuenta y se suma a otra, en el mismo instante y en el mismo libro. No sale dinero del banco.

Una transferencia **entre bancos** (*off-us* o interbancaria) necesita dos cosas distintas: un **mensaje** que avise «abona 650 a la cuenta de Rosendo» y una **liquidación** (*settlement*) que mueva fondos de Banco Ejemplo a Banco Austral. Esa liquidación se hace en el banco central, donde cada banco tiene una cuenta. El saldo que Banco Ejemplo tiene ahí es parte de su **efectivo y encaje**.

*Diagrama: **Un pago o dos.** Arriba, dentro de Banco Ejemplo: el *core* resta a una cuenta y suma a otra. Abajo, hacia Banco Austral: ① el mensaje de pago viaja de un banco al otro; ② el banco central resta a la cuenta de Banco Ejemplo y suma a la de Banco Austral; ③ cada *core* anota la parte de su cliente. El mensaje y la liquidación son cosas distintas, aunque en pagos inmediatos parezcan una sola.* ([ver el diagrama](https://aaramirez.github.io/banca/18-pagos-locales.html#18-diagrama-1))

## Compensación y liquidación: anotar quién le debe a quién y después pagar la diferencia

Imagina diez bancos que se mandan miles de pagos en el día. Moverlos todos uno por uno obliga a cada banco a tener muchísimo dinero disponible. Pero gran parte se cancela entre sí: si Ejemplo le debe 100 a Austral y Austral le debe 80 a Ejemplo, basta con que Ejemplo pague 20.

Eso es la **compensación neta** (*netting*): sumar todo lo que cada banco paga y recibe y mover solo la diferencia. Primero se **compensa** (*clearing*: se calculan las posiciones) y luego se **liquida** (*settlement*: se mueve el dinero). Ahorra dinero circulante, pero tiene un riesgo: si un banco no puede pagar su posición neta, hay que deshacer pagos que otros ya contaban como recibidos, y el problema puede contagiarse. Por eso las cámaras exigen **garantías** (*collateral*), límites a la posición de cada banco y un fondo para cubrir el peor caso.

*Diagrama: **Compensación neta.** Izquierda: cuatro bancos con todos sus pagos cruzados, como una maraña de flechas. Derecha: los mismos bancos con sus posiciones netas; unos pagan a la cámara y otros cobran, y los totales a pagar y a cobrar son iguales. Se mueve mucho menos dinero.* ([ver el diagrama](https://aaramirez.github.io/banca/18-pagos-locales.html#18-diagrama-2))

Juega con diez bancos.

> **Laboratorio interactivo: Compensación**
>
> Diez bancos se pagan cien transferencias. Apuesta cuánto del total habrá que mover con compensación neta y compruébalo. Después deja a un banco sin fondos y mira qué pasa con los demás.
>
> Se usa en la página: https://aaramirez.github.io/banca/18-pagos-locales.html#18-lab-1

## La cámara de compensación automatizada (ACH): lotes, ventanas y archivos

La **cámara de compensación automatizada** (*Automated Clearing House*, **ACH**) es el caballo de carga de los pagos de bajo monto y gran volumen: nóminas, pagos a proveedores, débitos automáticos de servicios. Una empresa como Farmacias Ejemplo la usaría, por ejemplo, para pagar sueldos o proveedores que tienen cuenta en otros bancos (la carga de la nómina se ve en [Banca para empresas](https://aaramirez.github.io/banca/10-banca-para-empresas.html)).

Funciona por **lotes** (*batches*). Los bancos juntan las órdenes en un **archivo** (*file*) y lo envían antes de una hora de corte; la cámara las procesa en **ventanas** (*windows* o ciclos) a horas fijas, calcula las posiciones netas y manda a cada banco lo que debe acreditar. Es barata porque agrupa, y lenta porque espera la ventana: un pago enviado el viernes después del último corte se abona el lunes. En el caso, con cifras simuladas, hay ventanas a las 10:00 y a las 15:00 de los días hábiles.

*Diagrama: **Un lote por la cámara.** Participantes: la empresa, Banco Ejemplo, la cámara (ACH), el banco central y Banco Austral. ① La empresa carga sus órdenes; ② Banco Ejemplo las junta en un archivo y lo envía antes del corte; ③ en la ventana, la cámara calcula las posiciones netas; ④ el banco central liquida esas netas; ⑤ la cámara manda a Banco Austral los abonos que le tocan; ⑥ Banco Austral los acredita. Lo que llega después del último corte del día espera a la primera ventana del siguiente día hábil.* ([ver el diagrama](https://aaramirez.github.io/banca/18-pagos-locales.html#18-diagrama-6))

También tiene **débitos** (*direct debit*): el cobrador presenta la orden y el banco del deudor la carga; el cliente tiene un plazo para devolverla (*return*).

## La liquidación bruta en tiempo real (LBTR o RTGS) del banco central: pagos grandes, uno por uno y sin vuelta atrás

La **liquidación bruta en tiempo real**, **LBTR** (*Real-Time Gross Settlement*, **RTGS**), es el sistema del banco central que liquida cada pago **uno por uno y al momento**, sin compensar. «Bruta» significa sin netear; «en tiempo real», que no espera un ciclo. Cuando se liquida, el pago es **definitivo** (*final*, con **firmeza de liquidación**): no se puede deshacer ni aunque después quiebre el banco que pagó. Un error se corrige con otro pago en sentido contrario, y solo si quien recibió acepta.

Por eso se usa para montos grandes y urgentes: liquidaciones entre bancos, compraventa de valores, las posiciones netas de la cámara y de las tarjetas. El precio es que necesita mucha liquidez: cada pago exige el dinero completo en la cuenta, o un préstamo del banco central durante el día (**facilidad intradía**, *intraday liquidity*). Suele funcionar en horario hábil, aunque varios países lo han ido extendiendo. Europa usa para esto su sistema T2.

La tesorera del banco, **Nieves Landaeta**, mira esa cuenta todo el día: si se queda corta, los pagos se detienen. Cómo se gestiona esa liquidez se ve en [Gestión de riesgos](https://aaramirez.github.io/gestion-de-riesgos/temario.html).

## Pagos inmediatos: segundos, a toda hora, con alias y directorio central

Un **pago inmediato** (*instant payment* o *fast payment*) es una transferencia que llega en segundos, a cualquier hora de cualquier día, con confirmación a ambos lados. En el caso es **PagoAhora**, el sistema del banco central.

Cómo se compone:

- **Disponibilidad 24/7**: no hay ventanas ni cierres. El banco tiene que responder aunque su *core* esté en el cierre del día (de 23:30 a 03:30 en Banco Ejemplo); muchos lo resuelven con una copia de saldos en línea.
- **Alias** (*alias* o *proxy*): en vez de un número de cuenta se usa el celular, el correo o un documento. Un **directorio central** (*central directory*) guarda a qué banco y cuenta apunta cada alias. Antes de pagar, la app muestra el nombre, para que no se equivoque ni te engañen con un número ajeno.
- **Límites y riesgo**: como el dinero llega al instante y no vuelve solo, se ponen límites por monto y por hora, y el motor de fraude revisa antes de enviar (capítulo [Detección de fraude](https://aaramirez.github.io/banca/23-deteccion-de-fraude.html)).
- **Liquidación**: varía por país. Algunos sistemas liquidan cada pago al instante en cuentas del banco central; otros compensan y liquidan varias veces al día, con garantías. En el caso, PagoAhora liquida cada pago al momento.

El ejemplo público más conocido es **Pix**, el sistema de pagos inmediatos del Banco Central de Brasil, en marcha desde noviembre de 2020: funciona a toda hora, permite pagar con claves (el CPF, *Cadastro de Pessoas Físicas* o registro de personas físicas, el número de contribuyente en Brasil; el celular, el correo o una clave aleatoria) guardadas en un directorio llamado DICT (*Diretório de Identificadores de Contas Transacionais*, directorio de identificadores de cuentas), y con QR.

*Diagrama: **El arriendo de Patricia.** Participantes: Patricia en su app, Banco Ejemplo, PagoAhora (con su directorio) y Banco Austral con Rosendo. ① La app pregunta por el alias, ② el directorio responde banco, cuenta y nombre, ③ Patricia confirma, ④ Banco Ejemplo envía el pago `pacs.008` (la familia `pacs`, *payments clearing and settlement*, compensación y liquidación de pagos, reúne los mensajes de pago entre bancos), ⑤ PagoAhora liquida en el banco central y lo entrega a Banco Austral, que abona a Rosendo y responde ⑥ con `pacs.002` aceptado; ⑦ Banco Ejemplo avisa a Patricia.* ([ver el diagrama](https://aaramirez.github.io/banca/18-pagos-locales.html#18-diagrama-3))

> **Laboratorio interactivo: Transferencia al arrendador**
>
> Patricia paga el arriendo por alias. Mira la consulta al directorio, el mensaje `pacs.008`, la respuesta `pacs.002` y el saldo de cada banco en el banco central. Prueba con un alias que no existe y con un monto mayor que su saldo.
>
> Saldos simulados. PagoAhora liquida cada pago al momento.
>
> Se usa en la página: https://aaramirez.github.io/banca/18-pagos-locales.html#18-lab-2

Y el mismo pago, ¿por dónde conviene mandarlo?

> **Laboratorio interactivo: Elige el riel**
>
> Elige monto, día y hora, apuesta qué camino conviene y envía el mismo pago por la cámara, el LBTR y el inmediato. Compara tiempo, costo, horario y riesgo.
>
> ¿Cuál camino conviene? Elige y envía.
>
> Cifras simuladas: cámara USD 0,25 con ventanas 10:00 y 15:00 de días hábiles; LBTR USD 8,00, de 8:30 a 17:00 de días hábiles; inmediato USD 0,40, siempre, hasta 10 000.
>
> Se usa en la página: https://aaramirez.github.io/banca/18-pagos-locales.html#18-lab-3

## El QR interoperable: el estándar de EMVCo y lo que lleva adentro

Un **código QR** (*Quick Response*) es un dibujo que guarda texto. Para pagos, **EMVCo** (el organismo que mantienen las grandes redes de tarjetas y que publica las especificaciones EMV) publicó el estándar de QR que muestra el comercio, para que la app de cualquier banco pueda leerlo. Ese **texto** está organizado en campos **TLV** (*Tag-Length-Value*): dos dígitos de **etiqueta**, dos de **longitud** y luego el **valor**.

Este es el QR de una compra de 12,50 en Farmacias Ejemplo (los saltos de línea se añaden para que se lea):

```
000201
010212
26320012zz.pagoahora011211-0000820-5
52045912
5303840
540512.50
5802ZZ
5917FARMACIAS EJEMPLO
6014CIUDAD EJEMPLO
62130109FE-004518
63042DE9
```

*Diagrama: **Anatomía de un campo.** El campo `540512.50` se parte en tres: `54` es la etiqueta (monto), `05` la longitud (cinco caracteres) y `12.50` el valor. Debajo, los campos principales del QR de la farmacia en orden: formato, tipo (estático o dinámico), cuenta del comercio con su propio TLV anidado, categoría del comercio (MCC, *Merchant Category Code*, código de categoría del comercio), moneda, monto, país, nombre, ciudad, datos adicionales y el control CRC al final.* ([ver el diagrama](https://aaramirez.github.io/banca/18-pagos-locales.html#18-diagrama-4))

Lo que dicen los campos principales:

| Etiqueta | Contenido | En el ejemplo |
|---|---|---|
| `00` | Versión del formato | `01` |
| `01` | `11` estático (se reutiliza), `12` dinámico (una sola compra) | `12` |
| `26`–`51` | Datos de la cuenta del comercio, con su propio identificador | `zz.pagoahora` y la cuenta |
| `52` | Categoría del comercio (MCC) | `5912`, farmacias |
| `53` | Moneda (ISO 4217 numérico) | `840`, dólar |
| `54` | Monto | `12.50` |
| `58`, `59`, `60` | País, nombre y ciudad del comercio | `ZZ`, `FARMACIAS EJEMPLO`, `CIUDAD EJEMPLO` |
| `62` | Datos adicionales, como el número de factura | `FE-004518` |
| `63` | **CRC**, control de integridad | `2DE9` |

El **CRC** (*Cyclic Redundancy Check*, verificación por redundancia cíclica) usado es el CRC-16/CCITT-FALSE: se calcula sobre todo el texto, incluido `6304`, y el resultado se escribe en 4 caracteres hexadecimales. Detecta errores de lectura o una alteración descuidada. **No es una firma**: quien cambia el monto puede recalcularlo, y por eso un QR pegado encima de otro en un local es un fraude real. La app muestra el nombre del comercio para que lo compares.

### Práctica (en la terminal): Lee un QR de pago y arma uno nuevo

Con Python (solo la biblioteca estándar) vas a separar los campos del QR, comprobar su CRC y generar otro con un monto distinto. Crea el entorno virtual y el archivo:

```
# Windows (PowerShell)
mkdir qr-pago
cd qr-pago
python -m venv .venv
.\.venv\Scripts\Activate.ps1
notepad qr.py

# macOS y Linux
mkdir qr-pago
cd qr-pago
python3 -m venv .venv
source .venv/bin/activate
nano qr.py
```

Pega este programa en `qr.py`:

```
QR = ("00020101021226320012zz.pagoahora011211-0000820-5"
      "520459125303840540512.505802ZZ5917FARMACIAS EJEMPLO"
      "6014CIUDAD EJEMPLO62130109FE-00451863042DE9")

def crc16(texto):
    c = 0xFFFF
    for byte in texto.encode():
        c ^= byte << 8
        for _ in range(8):
            c = ((c << 1) ^ 0x1021 if c & 0x8000 else c << 1) & 0xFFFF
    return f"{c:04X}"

def campos(texto):
    i = 0
    while i < len(texto):
        etiqueta, largo = texto[i:i+2], int(texto[i+2:i+4])
        yield etiqueta, texto[i+4:i+4+largo]
        i += 4 + largo

def armar(pares):
    cuerpo = "".join(f"{e}{len(v):02d}{v}" for e, v in pares if e != "63")
    cuerpo += "6304"
    return cuerpo + crc16(cuerpo)

for etiqueta, valor in campos(QR):
    print(etiqueta, len(valor), valor)
print("CRC correcto:", crc16(QR[:-4]) == QR[-4:])

nuevo = armar([(e, "99.90" if e == "54" else v) for e, v in campos(QR)])
print(nuevo)
alterado = QR.replace("12.50", "92.50")
print("CRC del alterado:", crc16(alterado[:-4]) == alterado[-4:])
```

```
# Windows (PowerShell)
python qr.py

# macOS y Linux
python3 qr.py
```

1. Busca en la salida la etiqueta `59` (comercio), la `53` (moneda) y la `54` (monto).
2. Compara el CRC del QR nuevo (monto 99,90) con el original.
3. Cambia a mano un carácter del texto `QR` y vuelve a ejecutar.

**Qué observar:** el nombre del comercio está en `59`, la moneda en `53` (`840` es el dólar) y el monto en `54`; al cambiar el monto sin recalcular, el CRC no coincide y la app rechazaría el código, pero al recalcularlo coincide de nuevo: el CRC detecta errores, no impide el fraude.

## ISO 20022 en lo local: pacs.008, pacs.002 y camt, y los datos que viajan con el pago

**ISO 20022** es la norma de mensajes financieros que muchos países usan para sus pagos, escritos en **XML** (*Extensible Markup Language*, lenguaje de marcado extensible). Los nombres son de familia y número:

- `pacs.008`: transferencia de un cliente, de banco a banco. Lleva ordenante, beneficiario, monto, moneda, identificadores y un texto de referencia.
- `pacs.002`: respuesta de estado (aceptado `ACCP`, liquidación completada `ACSC`, rechazado `RJCT` con un motivo, o pendiente).
- `pacs.009`: transferencia entre instituciones por cuenta propia.
- `camt.053`: extracto de cuenta del día; `camt.054`: aviso de un abono o un débito. Son de la familia de gestión de efectivo (*cash management*) y sirven para conciliar.

La ventaja frente a los formatos antiguos de campos cortos es que viajan **datos estructurados**: factura, concepto, identificadores, sin recortes. Eso ayuda a conciliar y a filtrar contra listas de sanciones. Un fragmento simplificado del pago de Patricia (no es un mensaje completo):

```
<CdtTrfTxInf>
  <PmtId><EndToEndId>ARR-2027-05</EndToEndId></PmtId>
  <IntrBkSttlmAmt Ccy="USD">650.00</IntrBkSttlmAmt>
  <Dbtr><Nm>Patricia Rojas</Nm></Dbtr>
  <DbtrAgt><FinInstnId><BICFI>BCEJZZ2X</BICFI></FinInstnId></DbtrAgt>
  <CdtrAgt><FinInstnId><BICFI>BAUSZZ2X</BICFI></FinInstnId></CdtrAgt>
  <Cdtr><Nm>Rosendo Cornejo</Nm></Cdtr>
  <RmtInf><Ustrd>Arriendo mayo 2027</Ustrd></RmtInf>
</CdtTrfTxInf>
```

El **BIC** (*Business Identifier Code*, código identificador de entidad) identifica a cada banco. El `EndToEndId` acompaña al pago de punta a punta: con él se busca en los dos bancos.

## Conciliación: que lo que salió, lo que llegó y lo que dice la contabilidad cuadren

Un pago deja huellas en al menos cuatro libros: el *core* de Banco Ejemplo, el sistema de PagoAhora, la cuenta en el banco central y el *core* de Banco Austral. **Conciliar** es comprobar cada noche que las cuatro versiones coinciden. Se compara la lista de pagos enviados y recibidos con el extracto de la cuenta en el banco central (`camt.053`) y con los asientos contables.

Los casos que no cuadran se apartan para investigar (**partidas pendientes**, *exceptions*): un pago enviado sin respuesta `pacs.002`, un abono sin cuenta válida, un duplicado, una diferencia de centavos. Mientras no se aclaran, quedan en una cuenta transitoria, que se vigila para que no crezca. La contabilidad del banco está en el capítulo [Contabilidad y regulación](https://aaramirez.github.io/banca/05-contabilidad-y-regulacion.html). Cuando lo que se entrega son valores a cambio de dinero, hay además una regla de «entrega contra pago», que se explica en [Corretaje](https://aaramirez.github.io/corretaje/temario.html).

*Diagrama: **Cuatro libros que deben cuadrar.** Cuatro columnas: el *core* de Banco Ejemplo, PagoAhora, la cuenta en el banco central y el *core* de Banco Austral. Una fila por pago; las filas completas están conciliadas y la que tiene un hueco (sin `pacs.002`) se aparta como excepción.* ([ver el diagrama](https://aaramirez.github.io/banca/18-pagos-locales.html#18-diagrama-5))

Los pagos inmediatos a fondo (directorio, mensajería, liquidación y riesgos del riel) están en [Switch transaccional y pagos inmediatos](https://aaramirez.github.io/switch-transaccional/temario.html). Aquí te llevas los tres caminos y por qué un pago inmediato sigue siendo un mensaje más una liquidación.

> **Un caso real.** En varios países, al lanzar pagos inmediatos con alias, los bancos vieron subir las estafas en las que alguien convence a la víctima de enviar dinero a «su cuenta segura». El pago es legítimo para el sistema, porque la persona lo confirmó, y el dinero sale en segundos. Las respuestas han sido mostrar el nombre del destinatario antes de confirmar, poner límites a las transferencias nuevas y cuentas recién dadas de alta, y compartir entre bancos las cuentas señaladas como receptoras de fraude.

> **En la práctica.** Si un cliente pregunta «¿por qué no llegó?», averigua por qué camino salió, a qué hora y si fue antes del corte; con el pago inmediato, busca el identificador de punta a punta y la respuesta `pacs.002`. Antes de enviar, pide al cliente que lea el nombre que muestra la app.

**Lo que te llevas:** un pago es un mensaje más una liquidación; los pagos inmediatos solo cambian la velocidad, no la necesidad de que ambos coincidan.

### Pruébate

- **¿Qué diferencia hay entre una transferencia dentro del mismo banco y una entre bancos?**
  Respuesta: La primera es un asiento en el mismo libro; la segunda necesita un mensaje y una liquidación en las cuentas de los bancos en el banco central.
- **¿Para qué sirve la compensación neta y qué riesgo trae?**
  Respuesta: Reduce el dinero que se mueve; si un banco no puede pagar su posición neta hay que deshacer pagos, por eso se exigen garantías y límites.
- **¿Qué significa que un pago por LBTR sea definitivo?**
  Respuesta: Que no se puede deshacer; un error se corrige con otro pago en sentido contrario.
- **¿Qué hace el directorio en un pago por alias?**
  Respuesta: Traduce el celular o correo a banco y cuenta, y permite mostrar el nombre del destinatario antes de confirmar.
- **En un campo `540512.50`, ¿qué significan 54, 05 y 12.50?**
  Respuesta: Etiqueta del monto, longitud de cinco caracteres y el valor.
- **¿Por qué el CRC de un QR no impide un fraude?**
  Respuesta: Porque cualquiera puede recalcularlo; solo detecta errores o alteraciones hechas sin recalcular.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el encaje y por qué parte del dinero de un banco está en el banco central?
   Pista: busca «encaje legal reserva bancaria».
2. ¿Qué normas internacionales fijan cuántos incumplimientos a la vez debe poder cubrir el fondo de garantía de una cámara?
   Pista: busca «PFMI credit risk deferred net settlement».
3. ¿Qué sistema de pagos inmediatos tiene tu país y cuál es su límite por transferencia?
   Pista: busca en el sitio del banco central.
4. ¿Cómo funciona la iniciación de pagos por terceros en *open banking*?
   Pista: busca «payment initiation service provider».
5. ¿Qué es el ISO 4217 y por qué hay códigos de moneda de tres letras y de tres números?
   Pista: busca «ISO 4217 currency codes».

### Para saber más

- [EMVCo: códigos QR de pago (inglés)](https://www.emvco.com/emv-technologies/qr-codes/) · norma
- [Wikipedia: Pix, el sistema de pagos inmediatos de Brasil (inglés)](https://en.wikipedia.org/wiki/Pix_(payment_system)) · lectura
- [BPI: Fast payments, enhancing speed and availability (CPMI, inglés)](https://www.bis.org/cpmi/publ/d154.htm) · informe
- [BPI: Principios para las infraestructuras del mercado financiero (inglés)](https://www.bis.org/cpmi/publ/d101.htm) · norma
- [Banco Central Europeo: T2, el sistema LBTR del euro (inglés)](https://www.ecb.europa.eu/paym/target/t2/html/index.en.html) · referencia
