---
titulo: "Qué hace un banco: tomar prestado corto y prestar largo"
curso: "Cómo funciona un banco"
posicion: "Capítulo 01 de 24"
url: https://aaramirez.github.io/banca/01-que-hace-un-banco.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Qué hace un banco: tomar prestado corto y prestar largo

*Patricia ve su sueldo en la app y asume que el dinero está guardado esperándola. No es así. Este capítulo explica en pocas páginas qué hace un banco con lo que recibe, cómo gana, cómo aparece dinero nuevo cuando presta y por qué puede morir en una tarde aunque tenga ganancias.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/01-que-hace-un-banco.html.

Viernes 29 de enero de 2027, último día hábil del mes. A Patricia Rojas, farmacéutica en una sucursal de Farmacias Ejemplo, le llega un aviso de la app de **Banco Ejemplo**: entraron **1 450** dólares. Los mira y piensa algo muy razonable: «mi dinero está en el banco». Si mañana quiere sacarlo, está ahí.

Es verdad en un sentido y falso en otro. Puede sacarlo cuando quiera, pero no hay una caja con su nombre y sus billetes dentro. El banco ya usó buena parte de ese dinero, y de los demás depósitos, para prestarlo. Este capítulo cuenta el negocio en una sola idea: un banco **toma prestado a corto plazo y presta a largo plazo**. Todo lo que viene después en el curso (sistemas, mensajes, redes, claves) existe para que esa idea funcione sin errores a toda hora.

*Diagrama: **El banco en el medio.** A la izquierda, quienes tienen dinero y lo depositan, como Patricia. A la derecha, quienes lo necesitan y piden crédito: familias, comercios, empresas. En el medio, Banco Ejemplo paga un interés por lo que recibe y cobra uno más alto por lo que presta. La diferencia es su margen. Debajo, los pagos que pasan por el banco: cada uno puede dejar una comisión.* ([ver el diagrama](https://aaramirez.github.io/banca/01-que-hace-un-banco.html#01-diagrama-1))

## La analogía del almacén de dinero que presta lo que guarda

> **Imagínalo así.** Imagina un depósito de sacos de arroz. Cien familias dejan sus sacos y reciben un vale que dice «puedes retirarlo cuando quieras». El dueño del depósito nota que casi nunca vienen todas a la vez: en un día normal retiran dos o tres. Entonces presta buena parte de los sacos a un panadero que promete devolver más de los que se llevó, en un año. Todos ganan: las familias tienen un lugar seguro, el panadero tiene arroz y el dueño se queda la diferencia. El problema aparece el día en que las cien familias llegan juntas con su vale.

Un banco es ese depósito, con tres diferencias que importan.

La primera: en el banco no se guarda «tu» billete. Cuando depositas, el dinero pasa a ser del banco y tú recibes a cambio una **deuda del banco contigo**. Es un préstamo que le haces, aunque no lo sientas así. Por eso lo llaman **captar** depósitos.

La segunda: el banco no presta solo lo que recibió. Cuando presta, crea un depósito nuevo en la cuenta del que pide (lo vemos más abajo).

La tercera: como prestar el dinero de otros es peligroso, el banco no decide solo cuánto puede prestar. Un **supervisor** le exige tener capital propio, liquidez a mano y controles. Lo veremos en [Contabilidad y regulación](https://aaramirez.github.io/banca/05-contabilidad-y-regulacion.html).

## Intermediación y transformación de plazos

A este trabajo de juntar a quien ahorra con quien pide se lo llama **intermediación financiera** (*financial intermediation*). El banco hace algo que dos personas solas harían mal: Patricia no sabe a quién prestarle su sueldo, ni puede juzgar si le devolverán, ni quiere quedarse sin él durante tres años. El banco junta miles de depósitos pequeños, evalúa a cada deudor y reparte el riesgo entre muchos.

La parte delicada es el tiempo. Los depósitos **a la vista** (*demand deposits*), los que se pueden retirar en cualquier momento, como la cuenta de ahorro de Patricia, son deudas que vencen «hoy». Los créditos vencen en meses o en veinte años. Convertir lo uno en lo otro se llama **transformación de plazos** (*maturity transformation*).

*Diagrama: **El reloj de cada lado.** Arriba, lo que el banco debe: depósitos que se pueden retirar hoy (900 millones de dólares a la vista) y depósitos a plazo que vencen en meses (700). Abajo, lo que el banco tiene para cobrar: créditos que vuelven de a poco, desde un consumo a 36 meses hasta una hipoteca a veinte años. La brecha entre las dos líneas es el riesgo que el banco administra todos los días.* ([ver el diagrama](https://aaramirez.github.io/banca/01-que-hace-un-banco.html#01-diagrama-2))

Ese cruce crea dos riesgos:

- **Riesgo de liquidez** (*liquidity risk*): no tener efectivo cuando lo piden, aunque el dinero exista en forma de créditos.
- **Riesgo de tasa de interés** (*interest rate risk*): si las tasas suben, los depósitos se encarecen pronto, pero un crédito firmado a tasa fija hace años sigue cobrando lo mismo.

Hay además un tercero, el más conocido: el **riesgo de crédito** (*credit risk*), que el deudor no pague. Para eso el banco aparta **provisiones** (*provisions*), dinero reservado contra las pérdidas que espera.

## Cómo gana un banco

Las ganancias de un banco vienen de tres sitios:

1. **Margen financiero** (*net interest income*): lo que cobra por los créditos e inversiones menos lo que paga por depósitos y otras deudas. Es el motor principal.
2. **Comisiones** (*fees*): por los pagos y las tarjetas, los giros al exterior, las transferencias, el mantenimiento de ciertas cuentas, los seguros que vende.
3. **Otros ingresos** (*other income*): la compra y venta de divisas e inversiones, por ejemplo.

Contra eso van los **gastos operativos** (*operating expenses*): sueldos, oficinas, sistemas, proveedores; las provisiones, y los impuestos.

Estos son los resultados simulados de Banco Ejemplo en un año, en millones de dólares:

| Concepto | Millones | De dónde sale |
|---|---|---|
| Margen financiero | 110 | Intereses cobrados menos intereses pagados |
| Comisiones netas | 40 | Tarjetas, transferencias, cuentas, seguros |
| Gastos operativos | −90 | Personas, oficinas, sistemas, proveedores |
| Provisiones | −25 | Créditos que se espera no cobrar |
| Utilidad antes de impuestos | 35 |  |
| Impuestos | −10,5 | 30 % en este ejemplo |
| **Utilidad neta** | **24,5** |  |

*Diagrama: **Del ingreso a la ganancia.** Barras en cascada: se empieza con el margen de 110, se suman las comisiones de 40, se restan los gastos de 90 y las provisiones de 25 y queda la utilidad antes de impuestos, 35. Con los impuestos queda la utilidad neta, 24,5. Fíjate en que gastos y provisiones se comen casi todo: una mala temporada de créditos basta para borrar la ganancia.* ([ver el diagrama](https://aaramirez.github.io/banca/01-que-hace-un-banco.html#01-diagrama-3))

Dos cocientes resumen el desempeño. La **eficiencia** (*cost-to-income ratio*) es cuánto gasta el banco por cada dólar que ingresa: 90 ÷ (110 + 40) = **60 %** (cuanto más bajo, mejor). La **rentabilidad sobre el patrimonio** (**ROE**, *Return on Equity*) es la utilidad neta entre el capital de los dueños: 24,5 ÷ 200 = **12,3 %**.

Fíjate en un detalle de tecnología: las comisiones salen en gran parte de **los pagos**. Cada compra con tarjeta, cada retiro en otro banco y cada giro son un mensaje entre sistemas y una fracción de dinero. Buena parte de este curso trata de esos mensajes.

## El balance de un banco: los depósitos son deuda y los créditos, activo

Un **balance** (*balance sheet*) es una foto de lo que un negocio tiene (**activos**, *assets*) y de lo que debe (**pasivos**, *liabilities*). La diferencia es el **patrimonio** (*equity*), lo que es de los dueños. Siempre cuadra: activos = pasivos + patrimonio.

En un banco hay una vuelta que confunde la primera vez: **tu depósito está en el pasivo** (el banco te lo debe) y **tu crédito está en el activo** (le debes tú al banco).

*Diagrama: **El balance simplificado de Banco Ejemplo (simulado, millones de dólares).** A la izquierda lo que tiene: efectivo y encaje 200, inversiones 400, créditos netos 1 300 y otros 100, en total 2 000. A la derecha, con quién está en deuda: depósitos 1 600 (900 a la vista y 700 a plazo), otros pasivos 200 y el patrimonio de los dueños, 200. Los créditos, el bloque grande, se financian casi enteros con depósitos.* ([ver el diagrama](https://aaramirez.github.io/banca/01-que-hace-un-banco.html#01-diagrama-4))

Mira las proporciones: por cada dólar de dueños hay nueve de otros. Por eso un banco es frágil ante las pérdidas. Si los créditos que no se pagan suman 200 millones, el patrimonio desaparece. El **capital** es el colchón, y el regulador lo mide contra el riesgo de los activos: en el ejemplo, el banco tiene 180 millones de capital de primera calidad (**CET1**, *Common Equity Tier 1*, capital ordinario de nivel 1) contra 1 350 de **activos ponderados por riesgo** (**RWA**, *risk-weighted assets*), un 13,3 %. Qué significa y por qué importa está en [Gestión de riesgos](https://aaramirez.github.io/gestion-de-riesgos/temario.html).

El **encaje** (*reserve requirement*) es la parte de los depósitos que el banco central exige guardar y no prestar. Lo tratamos en [Clientes y cuentas](https://aaramirez.github.io/banca/03-clientes-y-cuentas.html).

> **Laboratorio interactivo: Tu primer banco**
>
> Mueve cuánto recibe en depósitos, cuánto presta el banco y a qué tasas. Mira el margen, la utilidad y lo que queda para invertir. Prueba después subir las tasas del mercado: algunas se mueven rápido y otras no.
>
> Simulado. Cuando las tasas del mercado cambian, lo que se paga a plazo se mueve casi igual, lo que se paga a la vista solo un 30 %, los créditos un 40 % (muchos tienen tasa fija) y las inversiones un 10 %. De los depósitos recibidos, 9 de cada 16 dólares son a la vista y 7 a plazo (900 y 700 en Banco Ejemplo); otros pasivos 200 al 6 %, inversiones al 5 %, gastos operativos 90 e impuestos del 30 %.
>
> Se usa en la página: https://aaramirez.github.io/banca/01-que-hace-un-banco.html#01-lab-1

### Práctica (en el navegador): Arma tu propio balance en una hoja de cálculo

Vas a copiar el balance y los resultados de Banco Ejemplo en una hoja de cálculo (Google Sheets, Excel en línea o LibreOffice Calc) y a comprobar los cocientes. No necesitas datos reales.

1. En A1:A4 escribe los activos (efectivo y encaje, inversiones, créditos netos, otros) y en B1:B4 sus valores: 200, 400, 1300, 100. En B5 pon `=SUMA(B1:B4)` (en inglés, `=SUM(B1:B4)`).
2. En D1:D3 escribe depósitos, otros pasivos y patrimonio, con 1600, 200 y 200 en E1:E3, y en E4 la suma.
3. Calcula el ROE con `=24,5/E3`, la eficiencia con `=90/(110+40)` y el patrimonio sobre activos con `=E3/B5`, con formato de porcentaje (usa punto decimal si tu hoja está en inglés).
4. Ahora supón que se pierden 100 millones en créditos: resta 100 de B3 y de E3, y vuelve a mirar el patrimonio sobre activos. La celda del ROE ya no sirve, porque sigue usando la utilidad de antes de la pérdida.

**Qué observar:** el balance sigue cuadrando porque la pérdida reduce a la vez los créditos y el patrimonio. El patrimonio sobre activos cae de 10 % a 5,3 % (100 ÷ 1 900). Una pérdida del 7,7 % de los créditos (100 de 1 300) borra la mitad del capital: así se ve la fragilidad de la que habla el texto.

## Cómo el crédito crea dinero, y el papel del banco central

En marzo, Patricia pide un crédito de consumo de **6 000** dólares a 36 meses. Cuando se aprueba, el banco no saca billetes de la bóveda: **anota 6 000 en su cuenta**. En el mismo instante nacen dos cosas: un activo (Patricia le debe 6 000 al banco) y un pasivo (el banco le debe 6 000 a Patricia en su depósito). Antes del préstamo esos 6 000 no existían como dinero en ninguna cuenta.

*Diagrama: **Un crédito crea un depósito.** ① Patricia pide 6 000. ② El banco anota a la vez el crédito (activo) y el depósito en su cuenta (pasivo). ③ Patricia paga con ese saldo y el dinero pasa a la cuenta de quien cobra, en este banco o en otro. ④ Si va a otro banco, los dos saldan la diferencia con dinero del banco central, que es el único que los bancos no pueden crear. ⑤ Cuando Patricia paga las cuotas, el dinero creado se va destruyendo.* ([ver el diagrama](https://aaramirez.github.io/banca/01-que-hace-un-banco.html#01-diagrama-5))

Esto no significa que el banco pueda prestar sin límite. Lo frenan cuatro cosas: que haya alguien que quiera y pueda pagar, que el préstamo sea rentable, el **capital** que exige el regulador y la **liquidez**, porque el dinero que sale hacia otros bancos se paga con reservas reales. El Banco de Inglaterra lo explicó con claridad en 2014 en un artículo sobre cómo se crea el dinero (está en «Para saber más»).

El **banco central** (*central bank*) es el banco de los bancos. Hace cuatro cosas que interesan aquí:

- Fija la **tasa de referencia** (*policy rate*), que mueve las demás tasas.
- Lleva las cuentas de los bancos y opera los sistemas por donde se saldan los pagos grandes.
- Presta de emergencia a un banco solvente que se quedó sin efectivo: es el **prestamista de última instancia** (*lender of last resort*).
- En muchos países fija el encaje y también supervisa (en otros, lo hace un organismo aparte).

El cálculo de las tasas y del valor del dinero en el tiempo está en [Finanzas](https://aaramirez.github.io/finanzas/temario.html).

## Tipos de banco

«Banco» abarca negocios muy distintos. La diferencia suele estar en a quién atienden y cuántas de las funciones hacen.

| Tipo | A quién atiende | Ejemplo de lo que hace |
|---|---|---|
| Universal | Personas y empresas, con casi todo | Cuentas, crédito, tarjetas, divisas, inversiones |
| Comercial | Empresas y comercios | Capital de trabajo, cobros, pagos, comercio exterior |
| Digital | Personas y pymes, sin oficinas | Todo desde la app; a veces con licencia de banco |
| Cooperativa | Sus propios socios | Ahorro y crédito, con los socios como dueños |
| Microfinanzas | Microempresas e ingresos bajos | Créditos pequeños, a veces con visitas en terreno |
| **Fintech** (*financial technology*, empresas de tecnología financiera) | Un nicho | Una sola parte: pagos, préstamos, remesas o carteras |

Muchas fintech no tienen licencia para captar depósitos. Se conectan con un banco que sí la tiene y le «alquilan» la cuenta a través de sus sistemas. Ese modelo, la **banca como servicio** (**BaaS**, *Banking as a Service*), vuelve en [El core bancario](https://aaramirez.github.io/banca/06-core-bancario.html), y el acceso de terceros por interfaces de programación, en [Open banking](https://aaramirez.github.io/banca/08-open-banking.html).

Banco Ejemplo es un banco universal mediano: unos **800 mil clientes**, oficinas en tres ciudades, app y banca por internet.

## La corrida bancaria

Una **corrida bancaria** (*bank run*) ocurre cuando muchos depositantes quieren su dinero al mismo tiempo porque temen que se acabe. No hace falta que el banco vaya mal: basta con que la gente crea que otros van a retirar. Quien llega primero cobra; quien llega tarde, quizá no. Ese razonamiento hace que la corrida sea, a veces, una profecía que se cumple sola. Los economistas Douglas Diamond y Philip Dybvig lo formalizaron en 1983, y en 2022 recibieron el premio Nobel de Economía, junto con Ben Bernanke, por su trabajo sobre los bancos y las crisis.

Las corridas están en los cuentos. En la película *¡Qué bello es vivir!* (1946), la gente hace fila ante la cooperativa de ahorro de George Bailey y él les explica que su dinero está en las casas de sus vecinos. En *Mary Poppins* (1964), una disputa por dos peniques desata una corrida contra el banco de la familia. En 2007 se vieron filas reales ante las oficinas de Northern Rock, en el Reino Unido.

La de **Silicon Valley Bank** (SVB), en marzo de 2023, fue distinta porque corrió por la pantalla. Lo que cuenta el informe de la Reserva Federal (abril de 2023):

- El banco había crecido mucho con depósitos de empresas de tecnología y los había invertido en bonos a largo plazo. Al subir las tasas, esos bonos perdieron valor.
- A fines de 2022, cerca del 94 % de sus depósitos no estaban cubiertos por el seguro de depósitos, así que sus clientes tenían mucho que perder.
- El 8 de marzo anunció una reorganización de su balance y la noticia se propagó entre clientes muy conectados entre sí, con ayuda de las redes sociales.
- El 9 de marzo salieron más de **40 000 millones** de dólares en un solo día y la dirección esperaba que al día siguiente salieran más de 100 000 millones.
- El 10 de marzo las autoridades cerraron el banco. Tenía unos 209 000 millones en activos.

*Diagrama: **Tres días de marzo de 2023.** Una línea de tiempo con lo que informa la Reserva Federal: el 8, el anuncio de la reorganización; el 9, más de 40 000 millones retirados; el 10, el cierre. Debajo se compara con la corrida de filas en la puerta: con la app, la gente no tiene que esperar a que abran la oficina ni viajar hasta ella.* ([ver el diagrama](https://aaramirez.github.io/banca/01-que-hace-un-banco.html#01-diagrama-6))

La lección para quien trabaja en tecnología es directa. Los canales que hacen cómodo mover dinero (app, banca para empresas, pagos inmediatos a toda hora) también aceleran la salida. El banco necesita ver los retiros **en vivo**, tener activos que pueda vender deprisa y un plan para pedir prestado al banco central. Los bancos miden cuánto aguantarían con indicadores de liquidez como el **LCR** (*Liquidity Coverage Ratio*, cobertura de liquidez), que se estudia en [Gestión de riesgos](https://aaramirez.github.io/gestion-de-riesgos/temario.html). En Banco Ejemplo, Fausto Arismendi (director de riesgos) pregunta por los límites y Nieves Landaeta (tesorería) tiene a mano el efectivo y las inversiones que se pueden vender.

> **Laboratorio interactivo: Corrida bancaria**
>
> Elige qué parte de los clientes quiere retirar, por qué canal y a qué velocidad se esparce el pánico. Inicia la corrida y mira en qué hora el banco ya no puede pagar. Luego cambia una sola cosa a la vez.
>
> Modelo simulado y simple. Depósitos 1 600 M; efectivo 200 M. Las inversiones (400 M) se venden con prisa: entran 360 M a las 6 horas. Las oficinas pagan 10 M por hora, de 9 a 16; la app, 80 M por hora a toda hora. La corrida empieza el día 1 a las 9:00.
>
> Se usa en la página: https://aaramirez.github.io/banca/01-que-hace-un-banco.html#01-lab-2

> **Un caso real.** Un banco de la región notó que sus alertas de liquidez se revisaban con el cierre del día anterior. Cuando un rumor empezó a circular un viernes por la tarde, los retiros por la app ya sumaban una cifra alta antes de que alguien la viera. Desde entonces, la tesorería tiene un tablero con las salidas por canal actualizado cada pocos minutos, con umbrales que avisan a quien decide, y ensaya una vez al año qué activos vendería primero y en cuánto tiempo.

> **En la práctica.** Si trabajas en un banco, ubica tu tarea en este negocio. ¿Captas (abres cuentas, atiendes ahorristas), prestas (originas, evalúas, cobras), mueves pagos (tarjetas, transferencias) o sostienes todo eso (sistemas, riesgo, cumplimiento, finanzas)? Cuando veas una falla, pregunta también qué pasa con la confianza: un banco caído un viernes de quincena no solo pierde comisiones.

**Lo que te llevas:** un banco vive del margen y de los pagos que mueve, y muere por falta de liquidez antes que por falta de ganancia. Y esta idea explica por qué su tecnología no puede parar: cuando alguien quiere su dinero, la respuesta tiene que ser ahora.

### Pruébate

- **¿Por qué el depósito de Patricia está en el pasivo del banco?**
  Respuesta: Porque el banco se lo debe. El dinero pasó a ser del banco y ella tiene una deuda a su favor que puede cobrar cuando quiera.
- **¿Qué es la transformación de plazos y qué riesgos crea?**
  Respuesta: Captar a corto plazo (depósitos retirables hoy) y prestar a largo plazo. Crea riesgo de liquidez y riesgo de tasa de interés, además del riesgo de crédito.
- **¿De dónde salen el margen financiero y las comisiones?**
  Respuesta: El margen es la diferencia entre los intereses que cobra y los que paga; las comisiones vienen de servicios como tarjetas, pagos, transferencias y giros.
- **¿Qué le pasa al balance cuando el banco aprueba un crédito de 6 000 y lo acredita en la cuenta del cliente?**
  Respuesta: Suben a la vez el activo (crédito por cobrar) y el pasivo (depósito) en 6 000.
- **¿Por qué un banco con ganancias puede quebrar?**
  Respuesta: Porque puede quedarse sin efectivo para atender los retiros antes de convertir sus créditos e inversiones en dinero.
- **¿Qué cambió con la corrida de SVB en 2023?**
  Respuesta: La velocidad: clientes muy conectados movieron enormes sumas en un día desde sus pantallas, sin hacer fila en una oficina.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un punto básico y por qué las tasas se mueven en «25 puntos básicos»?
   Pista: busca «basis point».
2. ¿Qué diferencia hay entre una tasa nominal y una efectiva anual?
   Pista: mira el curso de Matemática financiera.
3. ¿Cuánto cubre el seguro de depósitos de tu país y a qué instituciones?
   Pista: busca el fondo de garantía de depósitos y el supervisor bancario de tu país.
4. ¿Por qué un bono pierde valor cuando suben las tasas?
   Pista: busca «precio y tasa de interés de un bono».
5. ¿Qué hizo el gobierno de Estados Unidos con los depósitos de SVB el fin de semana siguiente?
   Pista: busca el comunicado conjunto del 12 de marzo de 2023.

### Para saber más

- [Reserva Federal: revisión de la supervisión y regulación de Silicon Valley Bank (inglés)](https://www.federalreserve.gov/publications/review-of-the-federal-reserves-supervision-and-regulation-of-silicon-valley-bank.htm) · informe oficial
- [Banco de Inglaterra: la creación de dinero en la economía moderna (inglés)](https://www.bankofengland.co.uk/quarterly-bulletin/2014/q1/money-creation-in-the-modern-economy) · artículo
- [Premio Nobel de Economía 2022: bancos y crisis financieras (inglés)](https://www.nobelprize.org/prizes/economic-sciences/2022/popular-information/) · divulgación
- [Comité de Basilea: la cobertura de liquidez, LCR (inglés)](https://www.bis.org/publ/bcbs238.htm) · norma
