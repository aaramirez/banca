---
titulo: "Banca para empresas: cash management y pagos masivos"
curso: "Cómo funciona un banco"
posicion: "Capítulo 10 de 24"
url: https://aaramirez.github.io/banca/10-banca-para-empresas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Banca para empresas: cash management y pagos masivos

*El sueldo de Patricia no llega porque alguien pagó una transferencia: llega porque su empresa cargó un archivo con 500 líneas, el banco lo validó, dos personas lo firmaron y el core lo abonó. Este capítulo sigue ese archivo y los controles que evitan que una empresa pague dos veces, pague mal o pague a un estafador.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/10-banca-para-empresas.html.

Miércoles 31 de marzo de 2027, el último día hábil del mes. A media mañana, a Patricia Rojas le vibra el celular en el mostrador de la farmacia: un abono de **1 450** dólares en su cuenta de ahorro `21-0045871-3`, con la leyenda «Nómina marzo 2027». Nadie en la farmacia fue a una oficina del banco ni escribió su número de cuenta a mano. Dos días antes, **Leticia Valdés**, la tesorera de Farmacias Ejemplo, subió un archivo con los sueldos de los 500 empleados; la mañana del 31, el gerente general, **Wilfredo Arenas**, le puso la segunda firma. El banco hizo el resto.

Para el banco, Farmacias Ejemplo es un cliente muy distinto de Patricia. No pide una tarjeta ni revisa el saldo en el bus: mueve cientos de pagos a la vez, tiene varias personas con distintos permisos y un sistema contable propio. La banca para empresas se diseña alrededor de eso, y el canal deja de ser una pantalla para convertirse en un **proceso**.

*Diagrama: **La nómina de marzo, de punta a punta.** Cinco participantes: Leticia (tesorería de Farmacias Ejemplo), el portal de empresas de Banco Ejemplo, el motor de validaciones, Wilfredo (gerente general) y el **core** (*core banking system*, el sistema central que lleva las cuentas y los saldos). El tiempo corre hacia abajo. ① Leticia sube el archivo de 500 líneas. ② El portal lo pasa al motor, que revisa el formato, las cuentas y los totales. ③ Vuelve el resultado: líneas válidas y rechazadas. ④ Leticia firma. ⑤ Wilfredo firma como segunda persona. ⑥ El portal ordena el pago al *core*, que debita la cuenta de la farmacia y abona las cuentas. ⑦ El banco devuelve un archivo de respuesta con el resultado de cada línea.* ([ver el diagrama](https://aaramirez.github.io/banca/10-banca-para-empresas.html#10-diagrama-1))

## Qué necesita una tesorería: ver, pagar, cobrar y conciliar

**Cash management** (*cash management*, gestión de efectivo y cobros) es el conjunto de servicios con los que un banco ayuda a una empresa a saber cuánto dinero tiene, a moverlo y a saber de dónde vino. La palabra «efectivo» engaña: casi todo es dinero en cuentas.

> **Imagínalo así.** Una tesorería es como la cocina de un restaurante grande. No importa solo que haya comida en la despensa: hay que saber cuánta hay en cada cámara (los saldos), sacar platos a tiempo (los pagos), recibir las entregas (los cobros) y, al cerrar, que lo que salió coincida con lo que se anotó (la conciliación).

Leticia necesita cuatro cosas, y las cuatro son una función del banco:

| Necesidad | Qué hace el banco | Ejemplo en Farmacias Ejemplo |
|---|---|---|
| **Ver** | saldos y movimientos de sus cuentas, en línea y en un archivo diario | la cuenta corriente `11-0000820-5`, por donde entran las ventas y salen los sueldos y los pagos |
| **Pagar** | pagos uno por uno o masivos, con aprobación | sueldos, proveedores de medicamentos, impuestos |
| **Cobrar** | recaudo por varios canales con una referencia por pago | las ventas de las sucursales y los planes de fidelidad |
| **Conciliar** | decir qué movimiento corresponde a qué factura o cobro | que la factura `FAC-2027-0881` aparezca pagada en la contabilidad |

**Conciliar** (*reconcile*) es el verbo que más se repite: casar lo que dice el banco con lo que dice la contabilidad de la empresa. Si el banco solo informa «cargo 12 600,00», alguien tiene que adivinar qué fue. Si informa la referencia de la factura, la máquina lo casa sola.

Otras empresas, con una cuenta por sucursal o por filial, agregan una quinta función, la **concentración de saldos** (*cash pooling*): al final del día, el saldo de esas cuentas se barre a una cuenta principal para que el dinero no quede quieto en veinte lugares. El banco lo hace con reglas programadas: «a las 18:00, deja en cada cuenta 500 y mueve el resto». Farmacias Ejemplo no la necesita: todo entra y sale de su única cuenta corriente.

## Usuarios, perfiles y límites: quién carga, quién aprueba y hasta cuánto

En la banca personal hay un usuario: tú. En la de empresas hay muchos, y no todos pueden lo mismo. El banco arma esa estructura con tres piezas:

- **Usuario** (*user*): cada persona entra con su propia identidad. Nunca se comparte una clave entre dos personas: se perdería el rastro de quién hizo qué.
- **Perfil** o **rol** (*role*): el conjunto de permisos. Leticia consulta, carga y firma por tesorería; Wilfredo consulta y firma por gerencia; un auxiliar contable solo consulta y baja extractos.
- **Límite** (*limit*): cuánto puede autorizar cada perfil, por operación, por día y por tipo de pago.

La regla más importante se llama **segregación de funciones** (*segregation of duties*): quien prepara un pago no puede autorizarlo solo. Puede poner una firma, como Leticia con la nómina, pero hace falta otra persona; incluso cuando la regla pide una sola firma, es de alguien distinto de quien cargó el pago. Así, para robar hacen falta dos de acuerdo, o engañar a dos.

El banco guarda además un **rastro de auditoría** (*audit trail*): quién cargó, quién aprobó, desde qué equipo y red, y a qué hora. Cuando algo sale mal, ese registro es lo primero que se mira.

*Diagrama: **Perfiles y firmas en Farmacias Ejemplo.** Arriba, tres personas y lo que puede cada una: un auxiliar solo consulta, Leticia consulta, carga y pone la firma de tesorería (A), Wilfredo consulta y pone la firma de gerencia (B). Abajo, la regla de montos: un pago pequeño puede salir con una sola firma, de alguien distinto de quien lo cargó; uno mediano exige dos firmas distintas (una de tesorería y otra de gerencia) y uno grande exige además una tercera. Ejemplo ficticio con montos en dólares.* ([ver el diagrama](https://aaramirez.github.io/banca/10-banca-para-empresas.html#10-diagrama-2))

## Firmas múltiples y esquemas de aprobación: «A y B», «dos de tres» y por monto

La **firma** (*signature*) en banca de empresas es una aprobación con identidad comprobada: se hace con un segundo factor, como la app del banco o una llave física (ver [Banca en línea y app](https://aaramirez.github.io/banca/09-banca-en-linea-y-app.html)). No es una imagen de una rúbrica.

Los esquemas más comunes son tres, y se combinan:

- **«A y B»** (*joint signature*): hace falta una persona del grupo A y otra del grupo B. Dos personas del mismo grupo no sirven.
- **«M de N»** (*M-of-N*), como «dos de tres»: cualesquiera M de una lista de N. Sirve cuando alguien está de viaje.
- **Por monto** (*amount tiers*): el esquema cambia según la cantidad. Hasta cierto valor una firma; por encima, dos; muy por encima, tres o una aprobación del directorio.

Los montos se miran también **por tipo de pago** y por beneficiario: pagar impuestos al Estado es menos riesgoso que transferir a una cuenta que se creó ayer. Un buen esquema trata distinto al beneficiario nuevo, porque el fraude de empresas suele entrar justo por ahí.

Para la nómina de marzo, la matriz de Farmacias Ejemplo pide «A y B»: Leticia (tesorería) y Wilfredo (gerencia). Si Leticia intenta firmar dos veces, el sistema la rechaza, porque el segundo grupo sigue vacío.

> **Laboratorio interactivo: Arma la matriz de firmas y ponla a prueba**
>
> Define desde qué monto se exige más de una firma, qué esquema aplica en cada tramo y dos reglas extra. Antes de pulsar «Probar», apuesta cuál de los diez pagos saldrá mal con tu matriz. Hay dos pagos que se parecen mucho a un fraude: ¿los frena?
>
> Grupos de firma: **A** tesorería (Leticia), **B** gerencia (Wilfredo) y **C** contraloría. Cada pago tiene quién firmó ese día.
>
> Se usa en la página: https://aaramirez.github.io/banca/10-banca-para-empresas.html#10-lab-2

## Carga de archivos de nómina y pagos masivos: formatos, validaciones y rechazos parciales

Subir 500 pagos a mano llevaría un día. Por eso se suben en un **archivo por lotes** (*batch file*). Los formatos habituales son texto plano de columnas fijas, **CSV** (*Comma-Separated Values*, valores separados por comas), Excel con plantilla del banco y **ISO 20022** `pain.001` (*customer credit transfer initiation*, iniciación de transferencias por el cliente), el mensaje estándar para que una empresa ordene pagos. Cada línea lleva al menos: beneficiario, cuenta, monto, moneda y una referencia.

> **Laboratorio interactivo: La nómina de 500 empleados, con errores a propósito**
>
> El archivo declara aparte un total de control: la suma y el número de líneas que la empresa dice que trae. Elige qué errores meter en el archivo de marzo, cárgalo y mira qué rechaza el banco, por qué y en qué nivel. Antes de cargar, apuesta cuáles rechazan todo el archivo y cuáles solo una línea. Después, firma con Leticia y con Wilfredo.
>
> Errores para meter en el archivo (puedes marcar varios):
>
> Cabecera del archivo: 500 líneas · total de control 652 480,00 · fecha de valor 31-03-2027.
>
> Se usa en la página: https://aaramirez.github.io/banca/10-banca-para-empresas.html#10-lab-1

El archivo pasa por validaciones en dos niveles:

1. **Del archivo completo:** el formato se puede leer, no es un archivo que ya se cargó, el **total de control** (*control total*, la suma y el número de líneas que la empresa declara) coincide con el contenido y la cuenta de débito existe. Si falla algo aquí, se rechaza **todo**.
2. **De cada línea:** la cuenta existe y está activa, el nombre corresponde a la cuenta, el monto es positivo, la línea no está repetida. Si falla una línea, se rechaza **esa línea** y las demás pueden seguir: es el **rechazo parcial** (*partial rejection*).

Que el total de control se declare aparte parece redundante, pero es el truco que detecta un archivo cortado a la mitad: el contenido no suma lo que la empresa dijo.

Después de pagar, el banco genera el **archivo de respuesta** (*response file*; en ISO 20022, `pain.002`), con el resultado de cada línea: pagada, rechazada y por qué. La empresa lo lee con su **ERP** (*Enterprise Resource Planning*, sistema de planificación de recursos, el programa que lleva la contabilidad y la nómina) y marca qué sueldos quedaron pendientes.

Un detalle que se olvida: la cuenta de la empresa necesita **saldo suficiente** en el momento del débito, y si el archivo pide 652 480,00 y hay 600 000,00, no se paga a «casi todos»: se avisa antes. Muchas empresas fijan la **fecha de valor** (*value date*) del pago para que el abono caiga exactamente el último día hábil, aunque el archivo se cargue antes.

## Conexión host a host: el ERP de la empresa habla directo con el banco

Para una farmacia grande, entrar al portal y subir un archivo ya es mucho trabajo si son varios al día. La conexión **host a host** (*host-to-host*, de sistema a sistema) conecta el ERP de la empresa con el banco sin que nadie toque una pantalla. Hay tres caminos habituales:

- **SFTP** (*SSH File Transfer Protocol*, protocolo de transferencia de archivos sobre SSH): la empresa deja el archivo cifrado en una carpeta del banco y recoge la respuesta en otra. Es el más antiguo y sigue siendo muy común.
- **API** (*Application Programming Interface*, interfaz de programación): el ERP llama al banco cada vez que necesita pagar o consultar. Permite respuestas en segundos.
- **SWIFT para empresas** (*SWIFT for Corporates*): **SWIFT** (*Society for Worldwide Interbank Financial Telecommunication*) es la red cooperativa de mensajería entre bancos; la empresa grande la usa para hablar con todos sus bancos por un solo canal y con el mismo formato (más en [Transferencias internacionales](https://aaramirez.github.io/banca/19-transferencias-internacionales.html)).

*Diagrama: **Tres formas de llegar al mismo motor de pagos.** A la izquierda, la tesorería de la empresa: una persona con el portal y un ERP automático. En el medio, las puertas del banco: el portal web, la carpeta SFTP, la API y SWIFT. Todas desembocan en el mismo motor de validaciones y firmas, que ordena el pago al *core*. La puerta cambia; las reglas no.* ([ver el diagrama](https://aaramirez.github.io/banca/10-banca-para-empresas.html#10-diagrama-3))

Con una conexión automática, la persona ya no mira cada pago, así que los controles tienen que estar en las reglas: certificados para identificar a la empresa (la conexión se autentica con un **certificado digital**, no con una clave escrita), cifrado, firma del archivo, listas de cuentas autorizadas y alertas cuando un monto se sale de lo normal. Los protocolos de cifrado están en [Criptografía](https://aaramirez.github.io/criptografia/temario.html).

## Cobranza para empresas: recaudo, domiciliación, referencias y conciliación

Pagar es la mitad. La otra mitad es cobrar y saber quién pagó.

- **Recaudo** (*collection*): los clientes de la empresa pagan en la app del banco, en un cajero, en una oficina, en un **corresponsal** o por transferencia. El banco reúne todos esos cobros y los abona a la cuenta de la empresa.
- **Referencia** (*reference*): el número que identifica cada cobro, como el número de factura o de cliente. Muchas referencias llevan un **dígito verificador** (*check digit*) para que un error de tecleo se detecte en el momento.
- **Domiciliación** o **débito automático** (*direct debit*): el pagador autoriza a la empresa a cobrarle cada mes de su cuenta. La autorización (*mandate*) se guarda y se puede revocar.
- **Archivo de conciliación:** al día siguiente, la empresa recibe la lista de cobros, uno por uno, con su referencia, fecha, monto y canal. El ERP marca las facturas pagadas sin intervención.

*Diagrama: **Cobrar por débito automático y conciliar.** Tres participantes: un cliente de Farmacias Ejemplo que paga un plan mensual, Banco Ejemplo y el ERP de la farmacia. ① El cliente firma la autorización una sola vez. ② Cada mes el ERP manda al banco la orden de cobro con una referencia. ③ El banco debita al cliente y ④ abona a la cuenta `11-0000820-5`. ⑤ Al día siguiente envía el archivo de conciliación y ⑥ el ERP marca la factura como pagada. En el recaudo cambia el comienzo: el cliente paga por su cuenta, con la referencia, y desde el abono el camino es el mismo.* ([ver el diagrama](https://aaramirez.github.io/banca/10-banca-para-empresas.html#10-diagrama-6))

Un truco muy usado son las **cuentas virtuales** (*virtual accounts*): el banco le da a cada cliente de la empresa un número de cuenta propio que en realidad es un alias de la cuenta principal. Así basta mirar a qué número llegó el dinero para saber quién pagó.

## Estados de cuenta electrónicos y los mensajes camt.053 de ISO 20022

**ISO 20022** es un estándar internacional de mensajes financieros en **XML** (*Extensible Markup Language*, texto organizado con etiquetas), y también en **JSON** (*JavaScript Object Notation*, otro formato de texto para datos), con un diccionario común de datos. La familia **camt** (*cash management*) lleva información de cuentas: `camt.052` es el reporte intradía, `camt.053` el **estado de cuenta** del cliente (*BankToCustomerStatement*) al cierre y `camt.054` el aviso de un movimiento concreto. Los especialistas la comparan con los extractos MT940 de SWIFT, que esta familia va reemplazando.

Un `camt.053` tiene un saldo inicial, los movimientos (*entries*) y un saldo final; en el XML, los dos saldos van antes de los movimientos. Cada movimiento puede traer su monto, si es abono o cargo (`CRDT` o `DBIT`), la fecha, la referencia del banco, la referencia de punta a punta que puso quien pagó (`EndToEndId`) y un texto libre (`Ustrd`). El estado cuadra cuando el saldo inicial, más los abonos, menos los cargos, da el saldo final.

*Diagrama: **Cómo está armado un camt.053.** Tres cajas anidadas. La de fuera es el documento. Dentro, el estado (`Stmt`) con la cuenta y dos saldos, el inicial (`OPBD`) y el final (`CLBD`). Dentro del estado, tres movimientos (`Ntry`) de Farmacias Ejemplo del 31 de marzo: la nómina, un cobro de ventas y un pago a un proveedor. Abajo, la cuenta que comprueba que todo cuadra.* ([ver el diagrama](https://aaramirez.github.io/banca/10-banca-para-empresas.html#10-diagrama-4))

### Práctica (en la terminal): Abre un estado de cuenta camt.053 y concílialo

Necesitas un editor de texto (el Bloc de notas sirve) y, para la segunda parte, Python 3 sin librerías adicionales. Los datos son ficticios. Copia el bloque y guárdalo como `extracto.xml`.

```
<?xml version="1.0" encoding="UTF-8"?>
<Document xmlns="urn:iso:std:iso:20022:tech:xsd:camt.053.001.08">
 <BkToCstmrStmt>
  <GrpHdr><MsgId>BCEJ-20270331-001</MsgId><CreDtTm>2027-03-31T23:45:00</CreDtTm></GrpHdr>
  <Stmt>
   <Id>STMT-20270331</Id>
   <Acct><Id><Othr><Id>11-0000820-5</Id></Othr></Id><Ccy>USD</Ccy></Acct>
   <Bal><Tp><CdOrPrtry><Cd>OPBD</Cd></CdOrPrtry></Tp><Amt Ccy="USD">912350.00</Amt><CdtDbtInd>CRDT</CdtDbtInd><Dt><Dt>2027-03-31</Dt></Dt></Bal>
   <Bal><Tp><CdOrPrtry><Cd>CLBD</Cd></CdOrPrtry></Tp><Amt Ccy="USD">265510.00</Amt><CdtDbtInd>CRDT</CdtDbtInd><Dt><Dt>2027-03-31</Dt></Dt></Bal>
   <Ntry><Amt Ccy="USD">652480.00</Amt><CdtDbtInd>DBIT</CdtDbtInd><Sts><Cd>BOOK</Cd></Sts><AcctSvcrRef>BCEJ-NOM-000731</AcctSvcrRef><BkTxCd><Prtry><Cd>TRF</Cd></Prtry></BkTxCd>
     <NtryDtls><Btch><NbOfTxs>500</NbOfTxs></Btch><TxDtls><Refs><EndToEndId>NOMINA-2027-03</EndToEndId></Refs><RmtInf><Ustrd>Nomina marzo 2027</Ustrd></RmtInf></TxDtls></NtryDtls></Ntry>
   <Ntry><Amt Ccy="USD">18240.00</Amt><CdtDbtInd>CRDT</CdtDbtInd><Sts><Cd>BOOK</Cd></Sts><AcctSvcrRef>BCEJ-REC-004118</AcctSvcrRef><BkTxCd><Prtry><Cd>TRF</Cd></Prtry></BkTxCd>
     <NtryDtls><TxDtls><Refs><EndToEndId>RECAUDO-SUC-07</EndToEndId></Refs><RmtInf><Ustrd>Recaudo sucursal 07</Ustrd></RmtInf></TxDtls></NtryDtls></Ntry>
   <Ntry><Amt Ccy="USD">12600.00</Amt><CdtDbtInd>DBIT</CdtDbtInd><Sts><Cd>BOOK</Cd></Sts><AcctSvcrRef>BCEJ-TRF-009552</AcctSvcrRef><BkTxCd><Prtry><Cd>TRF</Cd></Prtry></BkTxCd>
     <NtryDtls><TxDtls><Refs><EndToEndId>FAC-2027-0881</EndToEndId></Refs><RmtInf><Ustrd>Laboratorios Ejemplo, factura 0881</Ustrd></RmtInf></TxDtls></NtryDtls></Ntry>
  </Stmt>
 </BkToCstmrStmt>
</Document>
```

1. Ábrelo en el editor y localiza los tres movimientos (`Ntry`). Anota de cada uno el monto, si es `DBIT` o `CRDT`, la `AcctSvcrRef` (la referencia del banco) y el `EndToEndId` (la que puso quien pagó).
2. Comprueba a mano: saldo inicial, menos cargos, más abonos.
3. Para que la máquina lo haga, guarda junto al archivo un `leer.py` con este código y ejecútalo desde esa carpeta.

```
import xml.etree.ElementTree as ET
ns = {"c": "urn:iso:std:iso:20022:tech:xsd:camt.053.001.08"}
st = ET.parse("extracto.xml").find(".//c:Stmt", ns)
saldos = {b.findtext(".//c:Cd", namespaces=ns): float(b.findtext("c:Amt", namespaces=ns)) for b in st.findall("c:Bal", ns)}
total = saldos["OPBD"]
for n in st.findall("c:Ntry", ns):
    monto = float(n.findtext("c:Amt", namespaces=ns))
    signo = 1 if n.findtext("c:CdtDbtInd", namespaces=ns) == "CRDT" else -1
    total += signo * monto
    print(n.findtext("c:AcctSvcrRef", namespaces=ns), n.findtext(".//c:EndToEndId", namespaces=ns), signo * monto)
print("calculado", round(total, 2), "| declarado", saldos["CLBD"])
```

```
# Windows
py leer.py

# macOS y Linux
python3 leer.py
```

**Qué observar:** con el `EndToEndId` la empresa sabe que el cargo de 12 600,00 es la factura 0881 sin abrir el portal del banco, y el recaudo dice de qué sucursal vino. La nómina aparece como un solo cargo agrupado (500 operaciones), así que el detalle de cada sueldo vive en el archivo de respuesta. Cambia un monto y vuelve a ejecutar: el calculado deja de coincidir con el declarado.

## Fraude en empresas: el correo falso del proveedor que cambió de cuenta

El fraude que más dinero hace perder a las empresas no suele romper ningún cifrado. Se llama **compromiso del correo empresarial** (*business email compromise*, BEC): alguien se hace pasar por un proveedor, un jefe o un abogado, muchas veces desde un buzón robado, y pide pagar a una cuenta nueva. El **IC3** (*Internet Crime Complaint Center*, centro de denuncias de delitos por Internet) del **FBI** (*Federal Bureau of Investigation*, la policía federal de Estados Unidos) registró pérdidas denunciadas por unos **US$3 047 millones** por BEC en 2025 en Estados Unidos, y aclara que las cifras reales pueden ser mayores porque no todo se denuncia.

*Diagrama: **El proveedor que «cambió de cuenta».** ① El estafador lee o imita el correo de Laboratorios Ejemplo. ② Envía a Leticia un correo con los datos de la factura real y una cuenta distinta. ③ Sin controles, Leticia cambia el beneficiario y el pago sale a la cuenta del estafador. Con controles, el sistema marca el beneficiario nuevo (④), alguien llama al proveedor a un número que ya tenía guardado (⑤), no al que trae el correo, y el pago se detiene.* ([ver el diagrama](https://aaramirez.github.io/banca/10-banca-para-empresas.html#10-diagrama-5))

Las defensas son de proceso más que de tecnología:

- Verificar todo cambio de cuenta **por otro canal**, con un número que la empresa ya tenía, nunca con el del correo.
- Tratar el beneficiario nuevo o modificado con más firmas y, si se puede, con una **espera** antes del primer pago.
- Comprobar que el nombre corresponde a la cuenta de destino (algunos países tienen un servicio para eso, como la *Confirmation of Payee* del Reino Unido).
- Proteger el correo de la empresa con un segundo factor y configurar los registros que dificultan suplantar el dominio (más en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html)).

Si el pago ya salió, las horas cuentan: avisar al banco de inmediato permite pedir la retención o el retorno antes de que el dinero salte a otras cuentas. Cómo vigila el banco esas cuentas de destino se ve en [Detección de fraude](https://aaramirez.github.io/banca/23-deteccion-de-fraude.html).

> **Un caso real.** Una empresa distribuidora de la región pagó a un proveedor habitual a una cuenta que había llegado por correo, con el mismo logo y la misma firma de siempre. El pago salió con dos firmas: las dos personas habían visto la factura, ninguna había verificado la cuenta. Lo que cambió después no fue la tecnología del banco, sino la regla de la empresa: un cambio de cuenta de un proveedor exige una llamada a un contacto guardado y una tercera firma antes del primer pago.

> **En la práctica.** Si tu área pide pagos (compras, administración, recursos humanos), pregunta antes de mandar el primer lote: ¿quién puede cargar y quién aprobar?, ¿qué pasa con una línea rechazada y quién se entera?, ¿qué referencia va en cada línea para poder conciliar?, ¿cómo se cambia la cuenta de un proveedor y quién lo verifica? Si las respuestas son «depende de quién esté», el proceso es la debilidad.

**Lo que te llevas:** en banca para empresas el canal es un proceso: cargar, validar, aprobar con varias firmas y conciliar, todo con rastro.

### Pruébate

- **¿Qué diferencia hay entre rechazar un archivo entero y un rechazo parcial?**
  Respuesta: Se rechaza todo cuando falla algo del archivo (formato, total de control, archivo repetido). Se rechaza parcialmente cuando fallan líneas concretas, como una cuenta cerrada o un monto en cero, y las demás pueden seguir.
- **¿Para qué sirve un esquema «A y B»?**
  Respuesta: Para que hagan falta dos personas de grupos distintos; una sola, aunque firme dos veces, no basta. Así una clave robada no alcanza para pagar.
- **¿Qué tiene un camt.053 que permite conciliar sin abrir el portal?**
  Respuesta: Saldos inicial y final y, por cada movimiento, monto, cargo o abono, fecha, referencia del banco y la referencia de punta a punta y el texto del pago.
- **¿Qué es BEC y cuál es la defensa más sencilla?**
  Respuesta: El engaño por correo para que se pague a una cuenta del estafador. La defensa más sencilla es confirmar el cambio de cuenta por otro canal, con un contacto que la empresa ya tenía.
- **¿Qué gana una empresa con una conexión host a host y qué control se vuelve más importante?**
  Respuesta: No hay que cargar archivos a mano y las respuestas llegan solas. Como nadie mira cada pago, importan la identidad de la conexión con certificados, las listas de cuentas autorizadas y las alertas.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué ordena un mensaje `pain.008` de ISO 20022 y quién lo envía?
   Pista: busca «ISO 20022 pain.008 customer direct debit initiation».
2. ¿Cómo se revoca en tu país una domiciliación (débito automático) y en qué plazo puede el pagador pedir la devolución?
   Pista: busca la norma del banco central sobre débito directo.
3. ¿Qué son SPF, DKIM y DMARC y por qué ayudan contra el correo falso?
   Pista: busca «DMARC explicación».
4. ¿Qué limitaciones tiene la *Confirmation of Payee* del Reino Unido?
   Pista: busca «Confirmation of Payee Pay.UK».

### Para saber más

- [Guía suiza de implementación de mensajes de cash management, con camt.053 (SIX, inglés)](https://www.six-group.com/dam/download/banking-services/standardization/sps/ig-cash-management-v2.0.2-en.pdf) · referencia
- [Informe de delitos por Internet 2025 del IC3, con las cifras de BEC (FBI, inglés)](https://www.ic3.gov/AnnualReport/Reports/2025_IC3Report.pdf) · lectura
- [Qué es el compromiso del correo empresarial (FBI, inglés)](https://www.ic3.gov/CrimeInfo/BEC) · lectura
- [Banca digital y omnicanal: tabla de contenido](https://aaramirez.github.io/banca-digital/temario.html) · curso
- [Core bancario: tabla de contenido](https://aaramirez.github.io/core-bancario/temario.html) · curso
