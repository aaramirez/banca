---
titulo: "Contabilidad y regulación: los números del banco y quién los mira"
curso: "Cómo funciona un banco"
posicion: "Capítulo 05 de 24"
url: https://aaramirez.github.io/banca/05-contabilidad-y-regulacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Contabilidad y regulación: los números del banco y quién los mira

*El crédito de Patricia es, en los libros de Banco Ejemplo, algo que el banco tiene; su cuenta de ahorro, algo que debe. Este capítulo sigue cada movimiento hasta su asiento y cada regla del regulador hasta el dato que un sistema tiene que producir.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/05-contabilidad-y-regulacion.html.

Lunes 15 de marzo de 2027, unos minutos después de que Patricia firma su crédito. En su app ve 6 000 dólares nuevos en su cuenta de ahorro y una deuda de 6 000. En los libros de Banco Ejemplo pasan dos cosas al mismo tiempo: aparece un crédito de 6 000, que es algo que **el banco tiene** (ella le debe), y sube el depósito de su cuenta en 6 000, que es algo que **el banco debe** (puede sacarlo cuando quiera).

Esa noche el crédito empieza a ganar intereses: 3,00 dólares por día. Nadie los cobra todavía, pero se anotan. Y a fin de mes, todo eso, junto con millones de movimientos más, se convierte en reportes que un regulador va a leer.

> **Imagínalo así.** La contabilidad del banco es como la caja de un edificio de apartamentos llevada por dos personas que no se pueden contradecir: cada peso que entra queda escrito dos veces, de dónde vino y a dónde fue. El regulador es el dueño del edificio que pide ver ese cuaderno cada mes, en un formato que él decidió, y puede preguntar por cualquier línea.

## Partida doble en un minuto y el plan de cuentas regulado

La **partida doble** (*double-entry bookkeeping*) anota cada operación en al menos dos cuentas, una al **debe** (*debit*) y otra al **haber** (*credit*), por el mismo monto total. El resultado es que la ecuación **activo = pasivo + patrimonio** se mantiene siempre. Cada anotación es un **asiento** (*journal entry*).

La regla que sorprende a quien no es contador es que en un banco el **depósito es un pasivo** (el banco debe ese dinero) y el **crédito es un activo** (el banco tiene derecho a cobrarlo). Por eso, cuando depositas 200 en efectivo, el banco suma 200 al efectivo (activo) y 200 a lo que te debe (pasivo).

*Diagrama: **El desembolso de Patricia en dos cuentas T.** Cada «cuenta T» tiene a la izquierda el debe y a la derecha el haber. El crédito (activo) sube por el debe; su depósito (pasivo) sube por el haber. Los dos lados suman 6 000 y la ecuación de abajo sigue cuadrando.* ([ver el diagrama](https://aaramirez.github.io/banca/05-contabilidad-y-regulacion.html#05-diagrama-1))

Cada banco no inventa sus cuentas. El supervisor suele publicar un **plan de cuentas** (*chart of accounts*) obligatorio: un catálogo numerado donde cada número significa lo mismo en todos los bancos, para que se puedan comparar y sumar. En una estructura habitual, el primer dígito dice la clase (activo, pasivo, patrimonio, ingresos, gastos) y los siguientes van bajando el detalle. Los nombres cambian: Colombia tiene su Catálogo Único de Información Financiera y Perú, su Manual de Contabilidad para las empresas del sistema financiero. Las normas contables generales (estado de situación financiera, resultados, flujo de caja) están en [Finanzas](https://aaramirez.github.io/finanzas/temario.html).

## El devengo: los intereses se ganan cada día aunque se cobren cada mes

El **devengo** (*accrual*) es reconocer un ingreso o un gasto cuando se genera, no cuando se paga. El banco ofrece el dinero a Patricia cada día, así que cada día gana una parte del interés, aunque ella pague el 15.

Para su crédito, el banco usa la convención **30/360** (todos los meses cuentan 30 días y el año, 360), así que del 15 de marzo al 15 de abril hay 30 días de interés, no los 31 del calendario: 6 000 × 18 % ÷ 360 = **3,00 dólares por día** (cada banco fija su convención, y algunos cuentan días reales sobre 365). El asiento de cada noche es: debe **intereses por cobrar** (activo), haber **ingresos por intereses** (resultado) por 3,00. El 15 de abril, cuando paga la cuota, el banco no registra un ingreso nuevo por esos intereses: cambia un activo «por cobrar» por dinero.

*Diagrama: **Devengar y cobrar.** Cada día del mes se anota un pedacito de interés (las barras que crecen). El día del vencimiento, todo lo acumulado se cobra de la cuenta de Patricia y la cuenta «intereses por cobrar» vuelve a cero.* ([ver el diagrama](https://aaramirez.github.io/banca/05-contabilidad-y-regulacion.html#05-diagrama-2))

El mismo principio vale al revés con los depósitos a plazo: el banco le debe cada día un poco más de interés a quien depositó, aunque se lo pague al vencimiento. Por eso el cierre de la noche del ***core*** (*core banking system*, el sistema central que guarda clientes, cuentas y saldos), que verás en [su capítulo](https://aaramirez.github.io/banca/06-core-bancario.html), corre el devengo de millones de cuentas antes de que abra el día siguiente. Y si un crédito cae en mora por mucho tiempo, muchas normas obligan a dejar de reconocer como ingreso los intereses que probablemente no llegarán.

## Del movimiento al asiento: el motor contable

El *core* entiende de clientes y cuentas; el sistema de tarjetas entiende de autorizaciones; el de pagos, de transferencias. Ninguno habla en «debe y haber». El **motor contable** (*accounting engine*, o motor de asientos) traduce cada evento en un asiento, con reglas escritas: si el evento es «desembolso de consumo», las cuentas son estas; si es «comisión de tarjeta», aquellas.

| Evento del negocio | Debe | Haber |
|---|---|---|
| Depósito en efectivo de 200 | Efectivo 200 | Depósitos 200 |
| Desembolso del crédito | Créditos 6 000 | Depósitos 6 000 |
| Devengo de un día | Intereses por cobrar 3,00 | Ingresos por intereses 3,00 |
| Comisión de tarjeta de 3,00 | Depósitos 3,00 | Ingresos por comisiones 3,00 |
| Remesa de Agustín: Envíos Puente paga 325,05 a Patricia (300 euros) | Depósitos (cuenta prefondeada de Envíos Puente) 325,05 | Depósitos (Patricia) 325,05 |

*Diagrama: **Del evento al libro mayor general.** A la izquierda, los sistemas de origen: *core*, tarjetas y pagos. Sus eventos entran al motor contable, que aplica las reglas y genera asientos. Los asientos van al **libro mayor general** (*General Ledger*, GL), y de ahí salen los estados financieros y los reportes. Debajo, la **conciliación** (*reconciliation*) compara el detalle de cada sistema con el saldo del GL: si no coinciden, algo se perdió o se duplicó.* ([ver el diagrama](https://aaramirez.github.io/banca/05-contabilidad-y-regulacion.html#05-diagrama-3))

El **libro mayor general** (*General Ledger*) es el resumen oficial: no guarda cada movimiento de cada cliente, sino los saldos por cuenta contable. La regla de oro de cualquier área de operaciones es que la suma del detalle de los sistemas coincida con el GL todos los días. Cuando no coincide, hay una **partida por conciliar** que alguien tiene que explicar.

> **Laboratorio interactivo: Asientos de un día**
>
> Aprieta las operaciones de un día, una por una, y mira el asiento que genera cada una, cómo cambia el balance (en variación, no en totales) y que la ecuación sigue cuadrando. Deposita, presta, devenga, cobra una comisión y recibe una remesa.
>
> Se usa en la página: https://aaramirez.github.io/banca/05-contabilidad-y-regulacion.html#05-lab-1

### Práctica (en la terminal): Lleva un libro mayor de juguete en Python

Vas a escribir un programa que registra asientos y se niega a guardar uno que no cuadre. Necesitas Python 3 instalado. Crea un entorno virtual (no hace falta instalar paquetes):

```
# Windows (PowerShell)
python -m venv libro
libro\Scripts\Activate.ps1

# macOS y Linux
python3 -m venv libro
source libro/bin/activate
```

Guarda este programa como `libro.py`:

```
from decimal import Decimal as D

saldos = {}

def asiento(texto, debe, haber):
    total_debe = sum(D(m) for m in debe.values())
    total_haber = sum(D(m) for m in haber.values())
    if total_debe != total_haber:
        raise ValueError(f"no cuadra: {texto} {total_debe} != {total_haber}")
    for cuenta, m in debe.items():
        saldos[cuenta] = saldos.get(cuenta, D(0)) + D(m)
    for cuenta, m in haber.items():
        saldos[cuenta] = saldos.get(cuenta, D(0)) - D(m)

asiento("deposito", {"efectivo": "200"}, {"depositos": "200"})
asiento("desembolso", {"creditos": "6000"}, {"depositos": "6000"})
asiento("devengo", {"intereses_por_cobrar": "3.00"}, {"ingresos_intereses": "3.00"})
for cuenta, saldo in sorted(saldos.items()):
    print(f"{cuenta:22} {saldo:>10}")
print("suma de saldos:", sum(saldos.values()))
```

Ejecútalo:

```
python libro.py
```

1. Mira que la suma de saldos sea 0,00: los saldos al debe son positivos y los de haber, negativos.
2. Cambia el devengo a `"3.00"` en el debe y `"2.00"` en el haber y vuelve a correrlo.

**Qué observar:** con el asiento descuadrado el programa se detiene con un error y no guarda nada; con los correctos la suma siempre da cero. Eso hace el motor contable a gran escala, y por eso un saldo que no cuadra es señal de un error en algún sistema. `Decimal` evita los errores de redondeo de los números de coma flotante, que en dinero no se aceptan.

## Indicadores que mira todo el mundo

Con los libros en orden salen los indicadores. Banco Ejemplo (simulado, en millones de dólares): activos 2 000, depósitos 1 600, patrimonio 200; en el año, margen financiero 110, comisiones 40, gastos operativos 90, provisiones 25 y utilidad neta 24,5.

| Indicador | Cómo se calcula | Banco Ejemplo | Qué dice |
|---|---|---|---|
| **ROE** (*Return on Equity*, rentabilidad sobre el patrimonio) | Utilidad neta ÷ patrimonio | 24,5 ÷ 200 = **12,3 %** | Cuánto rinde el dinero de los dueños |
| **ROA** (*Return on Assets*, rentabilidad sobre activos) | Utilidad neta ÷ activos | 24,5 ÷ 2 000 = 1,2 % | Qué tan bien usa lo que tiene |
| **Eficiencia** (*efficiency ratio*) | Gastos ÷ (margen + comisiones) | 90 ÷ 150 = **60 %** | Cuánto gasta para ganar un dólar; menos es mejor |
| **Morosidad** (*NPL ratio*, cartera vencida) | Cartera vencida ÷ cartera bruta | 40,8 ÷ 1 360 = **3,0 %** | Qué parte de lo prestado está atrasado |
| **Cobertura** (*coverage ratio*) | Provisiones acumuladas ÷ cartera vencida | 60 ÷ 40,8 = 147 % | Si lo apartado alcanza para lo atrasado |

La cartera bruta son los 1 300 de créditos netos del balance más 60 de provisiones ya apartadas. La definición exacta de «vencida» (a partir de cuántos días) la fija el supervisor, así que dos países pueden dar cifras distintas para la misma cartera.

## Por qué se regula a los bancos

Un banco trabaja con dinero de otros: si cae, pierden los depositantes, y si muchos bancos caen juntos se detienen los pagos de todo el país. A eso se le llama **riesgo sistémico** (*systemic risk*). Por eso existe un **supervisor** (*supervisor*) que autoriza abrir un banco, le pide capital propio para absorber pérdidas, le exige dinero líquido para aguantar una corrida y puede intervenirlo.

Las reglas internacionales de referencia son el marco de **Basilea** (*Basel Framework*, del Comité de Supervisión Bancaria de Basilea): capital, liquidez y apalancamiento. En una línea, Banco Ejemplo tiene 180 millones de capital de la mejor calidad (**CET1**, *Common Equity Tier 1*) sobre 1 350 millones de activos ponderados por riesgo (**RWA**, *Risk-Weighted Assets*), es decir 13,3 %. A fondo está en [Gestión de riesgos](https://aaramirez.github.io/gestion-de-riesgos/temario.html).

*Diagrama: **De la regla al sistema.** Cada fila es una exigencia del regulador (izquierda), el proceso que el banco tiene que montar para cumplirla, y el dato que algún sistema debe producir. La contabilidad aporta el número; la tecnología, la capacidad de entregarlo a tiempo.* ([ver el diagrama](https://aaramirez.github.io/banca/05-contabilidad-y-regulacion.html#05-diagrama-4))

## Reportes regulatorios: qué se envía, cada cuánto y de dónde sale

Un **reporte regulatorio** (*regulatory reporting*) es un archivo con un formato que fija el supervisor y una fecha límite. Cada país decide la lista, pero la forma es parecida en casi todos:

| Frecuencia | Ejemplo de contenido | De qué sistemas sale |
|---|---|---|
| Diaria | Liquidez, tasas, encaje | Tesorería, *core*, contabilidad |
| Mensual | Balance, cartera por días de atraso, provisiones | Libro mayor, *core*, cobranza |
| Trimestral | Capital, activos ponderados por riesgo, estados financieros | Contabilidad, riesgo |
| Por evento | Incidentes de tecnología, operaciones sospechosas | Operaciones, seguridad, cumplimiento |

Muchos supervisores piden archivos **XML** (*eXtensible Markup Language*, formato de texto con etiquetas) o **XBRL** (*eXtensible Business Reporting Language*, XML pensado para estados financieros, donde cada número tiene un nombre definido), además de planillas y portales. El dato nace en una transacción y viaja por varias manos: se extrae del *core* de noche, se carga en un **almacén de datos** (*data warehouse*), se calcula, se valida y se envía. El Comité de Basilea publicó en 2013 los principios **BCBS 239** (el documento 239 del **BCBS**, *Basel Committee on Banking Supervision*, el Comité de Supervisión Bancaria de Basilea) para que los bancos grandes puedan juntar sus datos de riesgo con exactitud y a tiempo, porque en la crisis de 2008 muchos no pudieron. Las operaciones sospechosas tienen un reporte aparte y secreto, que se ve en [prevención de lavado](https://aaramirez.github.io/banca/24-prevencion-de-lavado.html).

*Diagrama: **El viaje de un reporte, de la transacción al supervisor.** Se lee de arriba abajo. ① De noche, terminado el cierre, se extraen los datos del *core*. ② Se cargan en el almacén de datos. ③ El proceso de reportes los calcula con las definiciones del supervisor. ④ Valida cuadres y formato. ⑤ Envía el archivo antes de la fecha límite. ⑥ El supervisor lo acepta o lo devuelve con observaciones, y entonces se corrige y se reenvía.* ([ver el diagrama](https://aaramirez.github.io/banca/05-contabilidad-y-regulacion.html#05-diagrama-5))

> **Laboratorio interactivo: Del dato al reporte: encuentra dónde se rompe**
>
> Sigue la morosidad desde las transacciones del *core* hasta el archivo que recibe el regulador. Cada caso esconde una falla en una etapa distinta. Revisa las etapas, compara y marca dónde crees que se rompió.
>
> El indicador es la morosidad: cartera vencida ÷ cartera bruta. Abre cada etapa, compara con la anterior y marca la primera en la que el número deja de ser el del *core*.
>
> Se usa en la página: https://aaramirez.github.io/banca/05-contabilidad-y-regulacion.html#05-lab-2

## Lo que el regulador pide a la tecnología

Desde hace años los supervisores regulan no solo el dinero sino la maquinaria, porque un banco sin sistemas no puede pagar. El Comité de Basilea publicó en 2021 principios de **resiliencia operacional** (*operational resilience*): seguir prestando los servicios críticos aunque algo falle. La Unión Europea tiene **DORA** (*Digital Operational Resilience Act*, Reglamento de resiliencia operativa digital), aplicable desde el 17 de enero de 2025, con obligaciones sobre riesgo tecnológico, incidentes, pruebas y proveedores. Con nombres distintos, los supervisores de muchos países piden lo mismo:

- **Continuidad:** un plan para operar desde un sitio alterno, con objetivos de tiempo de recuperación y de pérdida de datos, y pruebas que demuestren que funciona. Banco Ejemplo se compromete a recuperar el *core* en 2 horas y a no perder ni un movimiento.
- **Proveedores críticos:** saber quiénes son (Procesadora Ejemplo para las tarjetas, Contacto Uno para la atención), con contratos que permiten auditarlos y un plan de salida.
- **Nube:** en qué país están los datos, quién puede verlos, qué pasa si el proveedor de nube cae.
- **Ciberseguridad:** controles, pruebas de intrusión y avisar al supervisor de incidentes graves en plazos cortos. Los ataques y la defensa en general están en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html).

## Protección al consumidor, secreto bancario y datos personales

Además de la solvencia, el regulador cuida al cliente. Tres obligaciones que alcanzan a cualquier área:

- **Protección al consumidor financiero:** informar el costo total antes de firmar (por sus 6 000, Patricia vio que pagaría 35 cuotas de 216,91 y una última de 217,11: 7 808,96 en total), no cobrar lo que no se pactó y atender reclamos dentro de un plazo.
- **Secreto bancario** (*bank secrecy*): el banco no puede contar a terceros los movimientos de un cliente, salvo cuando la ley lo ordena (un juez, la unidad antilavado, la autoridad tributaria, según el país).
- **Datos personales:** se piden solo los necesarios, para un fin informado, se protegen y se pueden corregir. Los principios y las leyes están en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/09-principios-de-la-proteccion-de-datos.html).

> **Un caso real.** En una entidad financiera de la región, el informe mensual de morosidad bajó de golpe un mes sin que nadie hubiera cobrado nada. La causa: un cambio en la pantalla de refinanciación reiniciaba a cero los días de atraso de los créditos reestructurados, y el proceso que armaba el reporte solo miraba esos días. La contabilidad cuadraba, el archivo pasaba la validación de formato y el número estaba mal. La conciliación entre la cartera del *core* y la cartera en el reporte, con un motivo para cada diferencia, fue la que lo encontró.

> **En la práctica.** Cuando un número del reporte no cuadre, no empieces por el archivo: camina hacia atrás hasta el primer sistema donde el número cambió. Si trabajas en tecnología, guarda por cada reporte su fecha de corte, la versión de las reglas y el conteo de registros en cada etapa. Si trabajas en una oficina o en atención, recuerda que un campo mal llenado al abrir un producto puede terminar en un reporte al supervisor.

**Lo que te llevas:** en un banco el depósito es una deuda y el crédito un activo; y cada regla del regulador termina en un dato que algún sistema tiene que producir.

### Pruébate

- **Cuando Patricia deposita 200 dólares en efectivo, ¿qué pasa en el activo y en el pasivo del banco?**
  Respuesta: Sube el efectivo (activo) en 200 y sube lo que el banco le debe (pasivo, depósitos) en 200. La ecuación sigue cuadrando.
- **¿Qué es el devengo y cuánto interés devenga por día el crédito de 6 000 al 18 %?**
  Respuesta: Reconocer el interés cuando se gana, no cuando se cobra; 6 000 × 18 % ÷ 360 = 3,00 dólares al día.
- **¿Por qué se compara el detalle del *core* con el libro mayor general?**
  Respuesta: Para detectar movimientos perdidos, duplicados o mal traducidos antes de que lleguen a un reporte.
- **¿Cuál es la eficiencia de Banco Ejemplo y qué significa?**
  Respuesta: 90 ÷ 150 = 60 %: gasta 60 centavos para generar un dólar de margen y comisiones.
- **¿Por qué un supervisor se interesa en la nube y los proveedores?**
  Respuesta: Porque si un servicio crítico depende de ellos y fallan, el banco no puede pagar ni atender.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué plan de cuentas usan los bancos en tu país y qué dígito identifica a los depósitos?
   Pista: busca «plan de cuentas» y el nombre del supervisor bancario.
2. ¿Qué otras convenciones de días existen además de 30/360, como «actual/365», y cuánto cambia el interés de un año entre ellas?
   Pista: busca «day count convention».
3. ¿Cómo funciona el seguro de depósitos y hasta qué monto cubre en tu país?
   Pista: busca «seguro de depósitos» y el nombre del país.
4. ¿En qué países exige XBRL el supervisor bancario?
   Pista: busca «XBRL adoption banking supervisor».
5. ¿Qué diferencia hay entre los estados financieros según las **NIIF** (*IFRS*, Normas Internacionales de Información Financiera) y los que pide el supervisor local?
   Pista: busca «NIIF frente a norma contable regulatoria bancos».

### Para saber más

- [Comité de Basilea: el marco de Basilea (inglés)](https://www.bis.org/basel_framework/) · norma
- [BCBS 239: principios para agregar datos de riesgo (inglés)](https://www.bis.org/publ/bcbs239.htm) · norma
- [Comité de Basilea: principios de resiliencia operacional (inglés)](https://www.bis.org/bcbs/publ/d516.htm) · norma
- [Autoridad europea de seguros y pensiones (EIOPA): DORA, resiliencia operativa digital en la Unión Europea (inglés)](https://www.eiopa.europa.eu/digital-operational-resilience-act-dora_en) · norma
- [XBRL: una introducción (inglés)](https://www.xbrl.org/the-standard/what/an-introduction-to-xbrl/) · lectura
- [Python: el módulo decimal](https://docs.python.org/es/3/library/decimal.html) · referencia
