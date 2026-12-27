---
titulo: "El crédito de punta a punta: de la solicitud a la cobranza"
curso: "Cómo funciona un banco"
posicion: "Capítulo 04 de 24"
url: https://aaramirez.github.io/banca/04-el-credito-de-punta-a-punta.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El crédito de punta a punta: de la solicitud a la cobranza

*Patricia pide 6 000 dólares desde la app y en unos segundos tiene una respuesta. Detrás hay un proceso con etapas, dueños y reglas escritas: este capítulo lo recorre desde la solicitud hasta la cobranza de quien no paga.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/04-el-credito-de-punta-a-punta.html.

Lunes 15 de marzo de 2027, hora del almuerzo. Patricia Rojas, farmacéutica en una sucursal de Farmacias Ejemplo, abre la app de Banco Ejemplo, toca «Créditos» y pide **6 000 dólares a 36 meses**. La app le muestra una cuota de 216,91 dólares al mes y le pregunta si autoriza consultar su historial. Toca «Autorizo». Antes de que termine su café, la pantalla dice «Aprobado».

Para ella fueron dos toques. Para el banco pasaron, en orden, una solicitud, una consulta a un buró, un cálculo de su capacidad de pago, una decisión tomada por un motor de reglas, un contrato firmado, un desembolso en su cuenta y el inicio de una deuda que durará tres años. Y si algún mes no paga, hay otro proceso esperando. Un banco presta dinero ajeno (sobre todo depósitos), así que cada etapa tiene un sistema responsable y una regla escrita.

> **Imagínalo así.** Un crédito es como un viaje en avión. Primero compras el pasaje (la solicitud), después pasas por un control que revisa que seas quien dices y que puedas volar (la evaluación), luego alguien decide si abordas (la decisión), el avión despega (el desembolso) y todo el vuelo hay instrumentos vigilando (el cobro y la cobranza). Nadie despega sin pasar por las puertas anteriores, y cada puerta tiene su propio encargado.

*Diagrama: **El ciclo de vida de un crédito.** De izquierda a derecha, las seis etapas: originación (la persona pide), evaluación (el banco investiga), decisión (alguien o algo dice sí o no), desembolso (la plata llega a la cuenta), servicio (las cuotas se cobran) y cobranza (si la cuota no llega). Debajo de cada una está el sistema que la sostiene; el ***core*** (*core banking system*) es el sistema central que lleva las cuentas, los saldos y las deudas. La flecha que vuelve de cobranza a evaluación recuerda que el comportamiento de pago alimenta la siguiente solicitud.* ([ver el diagrama](https://aaramirez.github.io/banca/04-el-credito-de-punta-a-punta.html#04-diagrama-1))

## La originación: cómo empieza un crédito

La **originación** (*loan origination*) es todo lo que ocurre desde que alguien quiere un crédito hasta que el crédito existe. Hay tres puertas de entrada habituales:

- **El cliente pide.** Entra a la app, la web o la oficina, elige monto y plazo y llena sus datos. Es el caso de Patricia.
- **El banco ofrece un preaprobado.** El banco ya conoce a sus clientes: cuánto ganan (la nómina cae en su cuenta), cómo pagan y cuánto deben. Un proceso por lotes calcula de noche quién podría recibir un crédito y le muestra la oferta en la app. El cliente solo acepta, y el banco confirma en ese momento que nada cambió.
- **Un comercio vende a crédito.** La tienda de electrodomésticos ofrece «paga en 12 cuotas» y por detrás pregunta al banco. La decisión llega mientras el cliente está en la caja, así que tiene que tardar segundos, no días.

El sistema que guarda la solicitud y la va moviendo de estado en estado se llama **LOS** (*Loan Origination System*, sistema de originación de créditos). Cada estado tiene una fecha y un responsable: recibida, en evaluación, aprobada, rechazada, firmada, desembolsada. Si la app se cierra a la mitad, la solicitud queda esperando y la persona la retoma donde la dejó.

*Diagrama: **La solicitud de Patricia, salto por salto.** Cinco participantes: Patricia con la app, el sistema de originación, el buró de crédito, el motor de decisión y el *core* bancario. El tiempo corre hacia abajo. ① Pide 6 000 a 36 meses. ② La originación consulta el buró, con su autorización. ③ Recibe un puntaje de 712 y las deudas que tiene con otros. ④ Manda todo al motor. ⑤ El motor responde «aprobado». ⑥ Ella firma en la app. ⑦ La originación crea el crédito en el *core*, que deposita el dinero en su cuenta y arma las 36 cuotas.* ([ver el diagrama](https://aaramirez.github.io/banca/04-el-credito-de-punta-a-punta.html#04-diagrama-2))

## Evaluar: ¿puede pagar y ha pagado antes?

Antes de prestar, el banco responde dos preguntas distintas: **si puede pagar** y **si suele pagar**. Y una tercera para los créditos grandes: **qué queda si no paga**.

**La capacidad de pago** (*ability to pay*) compara lo que entra con lo que ya está comprometido. La regla de Banco Ejemplo en este curso es que las cuotas de deudas no pasen del **35 % del ingreso neto**. Patricia gana 1 450 dólares al mes. La cuota nueva, 216,91, es el 15 % de su sueldo, así que hay espacio. Otro banco usa otro porcentaje: cada uno lo escribe en su política de crédito.

**El historial** se consulta en un **buró de crédito** (*credit bureau*, central de información crediticia), una empresa o registro que junta lo que cada persona debe a bancos, financieras y comercios, y cómo ha pagado. El banco solo puede consultarlo con autorización, y la persona tiene derecho a ver y corregir su información; los detalles dependen de cada país. El buró suele entregar además un **puntaje** (*credit score*), un número que resume la probabilidad de que la persona cumpla. El de Patricia es **712**, en una escala donde más alto es mejor.

**Las garantías** (*collateral*) son lo que el banco puede tomar si la deuda no se paga: la casa en una hipoteca, el vehículo en un crédito de auto, un aval de otra persona. Un crédito de consumo como el de Patricia suele ir sin garantía, y por eso cuesta más que una hipoteca.

La **calificación automática** (*scoring*) combina buró, ingresos, antigüedad, productos que ya tiene y comportamiento de la cuenta en un solo puntaje propio del banco. Cómo se construye y cómo se valida ese modelo es tema de [Gestión de riesgos](https://aaramirez.github.io/gestion-de-riesgos/temario.html); aquí importa que el resultado llega al motor de decisión.

## El motor de decisión: máquina, analista y comité

El **motor de decisión** (*decision engine*, o motor de reglas de crédito) es un programa que recibe los datos de la solicitud y aplica la política del banco: reglas como «rechazar si el puntaje es menor que el mínimo», «rechazar si la cuota supera el 35 % del ingreso» o «pasar a un analista si el monto supera cierto tope». Las reglas viven en tablas que el área de riesgo puede cambiar sin escribir código, y cada decisión queda guardada con la versión de las reglas que se usó. Eso permite responder, un año después, por qué alguien fue rechazado.

En Banco Ejemplo el motor de consumo trabaja así (valores ilustrativos de este curso):

| Situación | Quién decide |
|---|---|
| Puntaje de 640 o más, cuota dentro del límite, datos coherentes y monto hasta 10 000 | El motor aprueba solo |
| Datos que no cuadran, o monto de más de 10 000 y hasta 100 000 | Un analista revisa el caso |
| Monto mayor, o excepción a la política | Un comité de crédito decide y firma |
| Puntaje menor que 640 o cuota sobre el límite | El motor rechaza |

*Diagrama: **Quién decide según el caso.** Una solicitud entra por la izquierda. El motor la compara con las reglas: con puntaje bajo o cuota excesiva la rechaza; si cumple todo y el monto es chico la aprueba sola; si hay dudas la pasa a un analista, y si es grande o pide una excepción, al comité. Patricia sigue el camino de arriba: puntaje 712 contra un corte de 640.* ([ver el diagrama](https://aaramirez.github.io/banca/04-el-credito-de-punta-a-punta.html#04-diagrama-3))

El corte de 640 no es un número mágico. Si el banco lo baja, aprueba más solicitudes y gana más intereses, pero también presta a más gente que no pagará. Si lo sube, pierde menos pero deja ir a buenos clientes que irán a otro banco. El siguiente laboratorio deja ver ese intercambio con 1 000 solicitudes simuladas.

> **Laboratorio interactivo: Embudo de crédito: mueve el corte y mira quién entra**
>
> Cambia el puntaje mínimo de aprobación y observa cuántas solicitudes se aprueban, cuántas se pierden y cuántas terminarían en mora. Las cifras son simuladas y los supuestos están escritos debajo.
>
> Supuestos simulados: puntajes repartidos en campana alrededor de 660; la probabilidad de caer en mora baja cuando el puntaje sube; cada crédito bueno deja 900 dólares de margen y cada crédito en mora cuesta 4 000.
>
> Se usa en la página: https://aaramirez.github.io/banca/04-el-credito-de-punta-a-punta.html#04-lab-1

## Los productos: el mismo proceso, distintas reglas

| Producto | Para qué | Plazo típico | Garantía | Lo que cambia |
|---|---|---|---|---|
| **Consumo** | Gastos personales, como el de Patricia | 1 a 5 años | Normalmente ninguna | Decisión casi siempre automática |
| **Hipotecario** | Comprar o construir vivienda | 15 a 30 años | La propia vivienda | Tasación, seguros, notaría y muchos documentos |
| **Comercial** | Capital de trabajo o inversión de una empresa | Desde meses hasta años | Inmuebles, inventario, avales | Analista lee los estados financieros de la empresa |
| **Microcrédito** | Pequeños negocios, a menudo sin historial formal | Meses | Aval o grupo solidario | El asesor visita el negocio y estima el flujo de caja |
| **Tarjeta de crédito** | Compras del día a día | Rotativo | Ninguna | No tiene plazo fijo: el cupo se libera al pagar |

La tarjeta es especial. No entrega un monto y unas cuotas, sino un **cupo** (*credit limit*) que se usa y se repone: es un **crédito rotativo** (*revolving credit*). Patricia tiene desde febrero la suya, terminada en **4417**, con un límite de 3 000. Si paga el total del estado de cuenta, en muchos bancos no hay interés; si paga solo el mínimo, el saldo pasa al mes siguiente y genera intereses.

## La tabla de amortización: cuota, capital e intereses

Al firmar, el banco genera la **tabla de amortización** (*amortization schedule*): la lista de las cuotas con su fecha, cuánto de cada una es **interés** (el precio de usar el dinero ese mes) y cuánto es **capital** (lo que baja la deuda). El sistema de cuota fija, el más común en consumo, deja la cuota igual todos los meses y cambia la mezcla por dentro.

El crédito de Patricia son 6 000 a 36 meses al **18 % nominal anual**, es decir 1,5 % al mes:

| Mes | Cuota | Interés | Capital | Saldo que queda |
|---|---|---|---|---|
| 1 | 216,91 | 90,00 | 126,91 | 5 873,09 |
| 2 | 216,91 | 88,10 | 128,81 | 5 744,28 |
| 12 | 216,91 | 67,42 | 149,49 | 4 344,94 |
| 24 | 216,91 | 38,17 | 178,74 | 2 366,12 |
| 36 | 217,11 | 3,21 | 213,90 | 0,00 |

El interés del primer mes es 6 000 × 1,5 % = 90. Como cada cuota reduce el saldo, el interés del mes siguiente es un poco menor y sobra más para el capital. En total paga **7 808,96** dólares: los 6 000 prestados más 1 808,96 de intereses, sin contar seguros ni comisiones. Como la tabla redondea a centavos, la última cuota se ajusta a **217,11** para dejar el saldo en cero. La fórmula y sus variantes están en [Finanzas](https://aaramirez.github.io/finanzas/temario.html) y en [Matemática financiera](https://aaramirez.github.io/mate-matematica-financiera/temario.html).

*Diagrama: **La cuota por dentro en cuatro momentos.** Cada barra es una cuota de 216,91 dólares partida en interés (arriba) y capital (abajo). En el mes 1 el interés se lleva 90; en el mes 36, apenas 3,21. La altura casi no cambia (la última cuota se ajusta a 217,11): cambia la mezcla.* ([ver el diagrama](https://aaramirez.github.io/banca/04-el-credito-de-punta-a-punta.html#04-diagrama-4))

> **Laboratorio interactivo: Tabla de amortización: mueve monto, tasa y plazo**
>
> Cambia las tres palancas y mira la cuota, el costo total y cuánto de cada mes es interés y cuánto capital. Elige un mes para ver su fila.
>
> Se usa en la página: https://aaramirez.github.io/banca/04-el-credito-de-punta-a-punta.html#04-lab-2

### Práctica (en el navegador): Arma la tabla de amortización en una hoja de cálculo

En una hoja de cálculo (Google Sheets, LibreOffice Calc o Excel) vas a reconstruir el crédito de Patricia y compararlo con un simulador público. Usa solo datos inventados: nunca pongas tu documento ni tus ingresos reales.

1. En una celda escribe `=PAGO(18%/12; 36; -6000)`. En Excel y Sheets en inglés la función se llama `PMT` y se separa con comas. Debe dar 216,91.
2. Arma las columnas Mes, Saldo inicial, Interés (`saldo × 1,5 %`), Capital (`cuota − interés`) y Saldo final. Arrastra hasta el mes 36.
3. Suma las columnas de interés y de capital.
4. Abre el [simulador de préstamos del Portal del Cliente Bancario del Banco de España](https://app.bde.es/asb_www/es/cuota.html) y pon el mismo monto, tasa y plazo (está en euros, los números son los mismos).

**Qué observar:** la cuota debe coincidir al centavo y el capital sumado debe dar 6 000 (salvo el redondeo). Fíjate si el simulador pide o agrega comisiones o seguros: con ellos la cuota o el costo total suben aunque la tasa sea la misma, y por eso muchas normas exigen informar el costo total.

## Cobranza: cuando la cuota no llega

La fecha de Patricia es el 15 de cada mes, desde el 15 de abril, con **débito automático** (*direct debit*): el *core* toma la cuota de su cuenta. Si el dinero no está, la cuota queda **en mora** (*delinquency*, atraso) y empieza la **cobranza** (*collections*). Los bancos la organizan por **tramos** según los días de atraso, porque no es lo mismo un olvido de tres días que seis meses sin pagar:

| Tramo | Atraso | Qué hace el banco |
|---|---|---|
| Preventiva | Antes del vencimiento | Recordatorio por mensaje o aviso en la app |
| Temprana | 1 a 30 días | Mensajes, llamadas con marcador automático, fecha acordada |
| Tardía | 31 a 90 días | Gestor asignado, refinanciación o plan de pagos |
| Judicial o recuperación | Más de 90 días | Abogados o empresa de cobranza, ejecución de garantías |

Los límites varían con cada banco y cada producto. El **marcador automático** (*auto dialer*) llama a muchas personas a la vez y solo pasa a un agente las que contestan; cómo funciona está en el [capítulo de marcadores salientes de Cómo funciona un call center](https://aaramirez.github.io/call-center/09-marcadores-salientes.html). Cuando el cliente se compromete a pagar en una fecha, el sistema registra una **promesa de pago** (*promise to pay*) y, si vence sin pago, el caso vuelve a la cola con más prioridad. La cobranza tiene límites legales en muchos países: a qué horas llamar, cuántas veces y qué no se puede decir.

*Diagrama: **Los tramos de mora.** Una línea de tiempo en días de atraso: cuanto más a la derecha, menos probable es recuperar el dinero y más costosa es la gestión. Las flechas cortas hacia arriba muestran que desde cualquier tramo un pago devuelve la cuenta a «al día».* ([ver el diagrama](https://aaramirez.github.io/banca/04-el-credito-de-punta-a-punta.html#04-diagrama-5))

## Provisiones, castigo y recuperación

Tres ideas que aparecen en cualquier conversación sobre mora, una línea cada una:

- **Provisión** (*loan loss provision*): dinero que el banco aparta como gasto, antes de saber si perderá, porque sabe que algunos créditos no se pagarán. La norma contable internacional **NIIF 9** (la número 9 de las Normas Internacionales de Información Financiera, *IFRS*, dedicada a los instrumentos financieros) pide calcular la pérdida esperada; el detalle está en [Gestión de riesgos](https://aaramirez.github.io/gestion-de-riesgos/temario.html).
- **Castigo** (*write-off*): cuando la deuda se considera irrecuperable, se saca del balance. No se perdona: el cliente sigue debiendo.
- **Recuperación** (*recovery*): lo que se cobra después del castigo, que vuelve como ingreso.

Cada tramo es un porcentaje de la cartera, y la pregunta que más le importa a Fausto Arismendi, el director de riesgos de Banco Ejemplo, es cómo se mueve la cartera de un tramo al siguiente mes a mes. Eso se llama **matriz de rodamiento** (*roll rate matrix*): de cada 100 cuentas en un tramo, cuántas vuelven a estar al día y cuántas pasan al siguiente. El laboratorio deja correr doce meses.

> **Laboratorio interactivo: Matriz de rodamiento: de «al día» a «castigada» en doce meses**
>
> Mueve la tasa de pago en cada tramo y la entrada en mora, y observa cómo cambia la cartera mes a mes. Parte con 1 000 cuentas al día y sin créditos nuevos.
>
> Quien paga vuelve a «al día»; quien no, pasa al tramo siguiente. En «más de 90», cada mes se castiga además el 25 % de los que no recuperan. No entran créditos nuevos ni se amortiza.
>
> Se usa en la página: https://aaramirez.github.io/banca/04-el-credito-de-punta-a-punta.html#04-lab-3

> **Un caso real.** Un banco mediano de la región descubrió que la mayor parte de sus clientes que caían en mora de 31 a 60 días habían tenido ya un atraso corto, pagado sin problema, tres meses antes. El aviso estaba en sus datos pero nadie lo miraba: la cobranza temprana se dirigía solo por días de atraso. Empezó a priorizar la gestión de la primera quincena con esa señal, y a ofrecer cambiar la fecha de la cuota a quienes cobran el sueldo después del vencimiento. Muchas moras eran de calendario, no de dinero.

> **En la práctica.** Si trabajas en atención o en una oficina y un cliente pregunta «¿por qué me rechazaron?», la respuesta útil está en el motor de decisión: qué regla no se cumplió y con qué dato. Si trabajas en ventas, recuerda que cada preaprobado tiene una fecha de cálculo y que el cliente puede haber cambiado desde entonces. Si trabajas en tecnología, los dos puntos frágiles son la consulta al buró (una dependencia externa que puede fallar) y la creación del crédito en el *core* (que no puede ocurrir dos veces).

**Lo que te llevas:** un crédito se decide en un proceso con etapas, dueños, límites escritos y un motor que los aplica igual a todos. Lo que pasa después del desembolso, cuota por cuota, se convierte en asientos contables: eso es el [capítulo siguiente](https://aaramirez.github.io/banca/05-contabilidad-y-regulacion.html).

### Pruébate

- **¿Por qué el interés de la primera cuota de Patricia es 90 dólares y el de la última apenas 3,21?**
  Respuesta: Porque el interés se calcula sobre el saldo que queda. Al inicio debe 6 000 (6 000 × 1,5 % = 90); al final debe poco, así que el interés es poco y casi toda la cuota es capital.
- **¿Qué dos preguntas responde la evaluación, y qué aporta una garantía?**
  Respuesta: Si la persona puede pagar (capacidad) y si suele pagar (historial). La garantía es lo que el banco puede tomar si no paga.
- **¿En qué casos decide un comité y no el motor?**
  Respuesta: Montos grandes o excepciones a la política; quedan firmados por personas con nombre.
- **¿Qué pasa si el banco sube el puntaje mínimo de 640 a 700?**
  Respuesta: Aprueba menos solicitudes, cae la mora de lo aprobado, pero también rechaza a muchos que habrían pagado y pierde esos intereses.
- **¿Castigar un crédito es perdonarlo?**
  Respuesta: No. Se retira del balance por irrecuperable, pero el cliente sigue debiendo y lo que se cobre después es una recuperación.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué buró o central de riesgo existe en tu país y cómo puede una persona pedir su propio reporte?
   Pista: busca «consultar mi reporte de crédito» junto al nombre de tu país.
2. ¿En qué se diferencia una tasa nominal anual de una tasa efectiva anual?
   Pista: busca «tasa efectiva anual frente a nominal».
3. ¿Existe en tu país un tope legal a la tasa de interés que puede cobrar un banco?
   Pista: busca «tasa de usura» o «tasa máxima» y el nombre del regulador.
4. ¿Cómo funciona el sistema de amortización alemán, donde el capital es igual cada mes?
   Pista: busca «amortización alemana frente a francesa».
5. ¿Qué es un seguro de desgravamen y por qué muchos créditos lo incluyen?
   Pista: busca «seguro de desgravamen hipotecario».

### Para saber más

- [Comité de Basilea: principios para la gestión del riesgo de crédito (inglés)](https://www.bis.org/bcbs/publ/d595.htm) · norma
- [Banco Mundial: la información de crédito (inglés)](https://www.worldbank.org/en/topic/financialsector/brief/credit-reporting) · lectura
- [Banco de España: simulador de préstamos](https://app.bde.es/asb_www/es/cuota.html) · herramienta
- [Fundación IFRS: NIIF 9, instrumentos financieros (inglés)](https://www.ifrs.org/issued-standards/list-of-standards/ifrs-9-financial-instruments/) · norma
- [LibreOffice: la función PAGO y otras funciones financieras](https://help.libreoffice.org/latest/es/text/scalc/01/04060119.html) · referencia
