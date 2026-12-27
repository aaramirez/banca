---
titulo: "Clientes y cuentas: conocer al cliente, abrir la cuenta y captar"
curso: "Cómo funciona un banco"
posicion: "Capítulo 03 de 24"
url: https://aaramirez.github.io/banca/03-clientes-y-cuentas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Clientes y cuentas: conocer al cliente, abrir la cuenta y captar

*Antes de aceptar un dólar de Patricia, el banco tiene que saber que es ella. Este capítulo sigue su alta desde el celular: la foto del documento, el rostro, las listas, la ficha única y las cuentas que puede abrir, con lo que cada una le cuesta al banco.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/03-clientes-y-cuentas.html.

Lunes 4 de enero de 2027. Patricia abre la app de Banco Ejemplo en su celular y toca **Abrir cuenta**. Escribe su nombre y número de documento, fotografía el documento por los dos lados, se toma una selfie, gira la cabeza cuando la pantalla se lo pide y acepta los términos. Unos minutos después tiene la cuenta de ahorro `21-0045871-3` y una tarjeta de débito terminada en 2208.

Parece un trámite. Detrás hubo una decisión seria: aceptar a un desconocido como dueño de una cuenta por la que circulará dinero. **Ramona Iturbe**, oficial de cumplimiento del banco, lo dice así: «La cuenta es la puerta de entrada. Todo lo que se hace después confía en lo que se comprobó al abrirla».

## Conozca a su cliente

**Conozca a su cliente** (**KYC**, *Know Your Customer*) es el conjunto de comprobaciones que un banco hace para saber quién es su cliente, a qué se dedica y qué movimientos son normales en él. No es desconfianza: es una exigencia legal en casi todo el mundo.

> **Imagínalo así.** Cuando alguien alquila un apartamento, el dueño pide el documento, una constancia de trabajo y alguna referencia. No es que piense que todos son estafadores: quiere saber con quién trata antes de entregar las llaves. Un banco hace lo mismo, con una razón más: por sus cuentas puede pasar dinero de un delito.

¿Por qué la ley lo exige? Porque el dinero del narcotráfico, la corrupción, el fraude y el terrorismo necesita cuentas para moverse. Las recomendaciones del **GAFI** (**Grupo de Acción Financiera Internacional**, en inglés *FATF, Financial Action Task Force*), que los países adoptan en sus leyes, piden a los bancos identificar al cliente y verificarlo con fuentes confiables, saber quién es el **beneficiario final** (*beneficial owner*) cuando el cliente es una empresa, entender para qué quiere la cuenta y vigilar la relación mientras dure. Esto se llama **debida diligencia del cliente** (**CDD**, *Customer Due Diligence*). El programa completo de prevención está en [Prevención de lavado](https://aaramirez.github.io/banca/24-prevencion-de-lavado.html).

Para una persona, los datos habituales son:

| Dato | Para qué sirve |
|---|---|
| Nombre, documento, fecha de nacimiento, nacionalidad | Identificar sin confundir con otro |
| Dirección, teléfono, correo | Ubicar y avisar, y detectar cambios sospechosos |
| Ocupación y empleador | Saber qué ingresos son normales |
| Monto y tipo de movimientos esperados | Comparar después con lo que pasa de verdad |
| Si es persona expuesta políticamente | Aplicar controles reforzados |

## La apertura digital

La **apertura digital** (*digital onboarding*) hace en minutos lo que antes pedía ir a la oficina. El problema es el mismo de siempre, sin una persona que mire a la cara: ¿quién está al otro lado? Banco Ejemplo encadena comprobaciones, cada una pensada contra un engaño distinto:

1. **Datos básicos**: formato correcto y que la persona no exista ya como cliente.
2. **Foto del documento**: lectura automática de los campos (**OCR**, *Optical Character Recognition*, reconocimiento óptico de caracteres) y revisión de elementos de seguridad y alteraciones.
3. **Reconocimiento facial** (*face matching*): compara la selfie con la foto del documento.
4. **Prueba de vida** (*liveness detection*): comprueba que hay una persona delante y no una foto, un video o una máscara. La norma que mide esta defensa es ISO/IEC 30107-3, sobre detección de ataques de presentación.
5. **Fuentes oficiales**: verifica con el registro civil o la autoridad que el documento existe, está vigente y es de esa persona.
6. **Listas**: sanciones, personas expuestas políticamente y listas internas.
7. **Dispositivo y teléfono**: si el celular ya se usó en fraudes o si el número cambió de tarjeta **SIM** (*Subscriber Identity Module*, módulo de identidad del suscriptor, el chip que identifica la línea) hace poco.

*Diagrama: **La apertura de Patricia, paso a paso.** Patricia y su celular a la izquierda; la app y el servicio de identidad en el medio; el registro oficial, cumplimiento y el core a la derecha. ① sube documento y selfie; ② el servicio de identidad lee y compara; ③ pide prueba de vida; ④ consulta al registro oficial; ⑤ cumplimiento revisa listas y asigna un nivel; ⑥ el core crea la cuenta y la app le muestra el número. Cualquier paso puede detener el proceso o mandarlo a una persona para revisarlo.* ([ver el diagrama](https://aaramirez.github.io/banca/03-clientes-y-cuentas.html#03-diagrama-1))

Cuando una comprobación no es clara, la apertura no se rechaza sin más: pasa a un **analista** que la revisa a mano. Un buen diseño equilibra dos errores. Si se aprueba a un impostor, el daño es grande; si se rechaza a un cliente real, se pierde y se molesta. La Guía de identidad digital del **NIST** (el instituto de normas de Estados Unidos) SP 800-63A describe niveles de verificación y sirve como referencia pública de qué exigir según el riesgo.

> **Laboratorio interactivo: Apertura digital**
>
> Primero recorre los pasos como Patricia. Luego cambia a «Analista», elige un intento de impostor, apuesta por el paso que lo frenará y mira qué pasó. Alguno de ellos quizá no lo frene ningún paso.
>
> Se usa en la página: https://aaramirez.github.io/banca/03-clientes-y-cuentas.html#03-lab-1

Banco Ejemplo usa además un proveedor de validación de identidad, como muchos bancos. Se contrata el servicio, pero la responsabilidad de aceptar o rechazar es del banco.

## Debida diligencia y personas expuestas políticamente

No todos los clientes exigen el mismo esfuerzo. El enfoque **basado en riesgo** (*risk-based approach*) gradúa los controles:

- **Simplificada**: riesgo bajo, por ejemplo una cuenta con límites pequeños de saldo y de movimientos. Menos documentos y revisiones más espaciadas.
- **Normal**: la de la mayoría, como la cuenta de Patricia.
- **Reforzada** (**EDD**, *Enhanced Due Diligence*): riesgo alto. Pide el origen de los fondos, aprobación de un superior y seguimiento más estrecho.

Una **persona expuesta políticamente** (**PEP**, *Politically Exposed Person*) es quien ocupa o ha ocupado un cargo público importante: ministros, jueces de alto nivel, altos mandos militares, directivos de empresas estatales, entre otros. Sus familiares cercanos y socios también cuentan. No significa que sea culpable de nada: el riesgo de corrupción es mayor y el control, más fuerte. La Recomendación 12 del GAFI pide, **siempre** para las PEP extranjeras, aprobación de la alta dirección, establecer el origen de su patrimonio y de sus fondos y vigilancia continua reforzada. Para las PEP nacionales y las de organismos internacionales, esas medidas se exigen cuando la relación es de mayor riesgo. Un país o un banco puede ser más estricto.

*Diagrama: **Tres niveles, una escalera.** De abajo arriba, la diligencia simplificada, la normal y la reforzada, con lo que pide cada una. A la derecha, ejemplos de lo que sube un cliente de escalón: país de alto riesgo, mucho efectivo, montos que no cuadran con su ocupación o ser PEP. Bajar de escalón solo con un motivo escrito.* ([ver el diagrama](https://aaramirez.github.io/banca/03-clientes-y-cuentas.html#03-diagrama-2))

Qué países son de alto riesgo no lo decide cada banco a su gusto: se parte de las listas que publica el GAFI, de las sanciones como la de la Oficina de Control de Activos Extranjeros de Estados Unidos (**OFAC**, *Office of Foreign Assets Control*) y de la norma local.

> **Laboratorio interactivo: ¿Qué diligencia le toca?**
>
> Cambia país, actividad, monto mensual esperado y la condición de PEP. Mira qué nivel le asigna el banco, por qué y qué documentos pide. Las reglas son de ejemplo, no las de ninguna ley.
>
> Reglas del banco del ejemplo, más estrictas que el mínimo del GAFI: PEP, familiar de PEP o país de alto riesgo llevan a reforzada; actividades de mucho efectivo o de cambio con más de 5 000 al mes, o cualquier movimiento sobre 20 000, también. Simplificada solo si todo es de bajo riesgo y el movimiento no pasa de 800 al mes.
>
> Se usa en la página: https://aaramirez.github.io/banca/03-clientes-y-cuentas.html#03-lab-2

### Práctica (en el navegador): Busca un nombre en una lista de sanciones

Vas a usar el buscador público de la OFAC, sin registro. No busques a personas de tu entorno: usa un nombre inventado.

1. Abre [sanctionssearch.ofac.treas.gov](https://sanctionssearch.ofac.treas.gov/).
2. En **Name** escribe `Juan Perez` y en **Minimum Name Score** deja 100. Pulsa *Search*.
3. Baja el puntaje mínimo a 80 y vuelve a buscar.

**Qué observar:** al bajar el puntaje aparecen más coincidencias aproximadas. Un banco revisa así miles de nombres cada día y la mayoría de las alertas son falsas (otra persona con nombre parecido): por eso se comparan además fecha de nacimiento, país y documento.

## El maestro de clientes

Patricia es una sola persona, pero el banco tiene muchos sistemas: cuentas, tarjetas, crédito, app, centro de contacto, fraude. Si cada uno guarda su propia «Patricia», uno tendrá la dirección vieja y otro escribirá su nombre distinto. El **maestro de clientes** (**CIF**, *Customer Information File*, archivo de información del cliente; en general, **gestión de datos maestros**, *master data management*) es la ficha única: un solo número de cliente y los demás sistemas cuelgan de él.

*Diagrama: **Sin ficha única y con ella.** A la izquierda, cuatro sistemas con cuatro versiones de la misma persona, que no coinciden. A la derecha, una ficha maestra con un número de cliente, y cada sistema la consulta. Un cambio de celular se hace en un solo lugar.* ([ver el diagrama](https://aaramirez.github.io/banca/03-clientes-y-cuentas.html#03-diagrama-3))

Con la ficha única, cuando Patricia cambie de teléfono, el centro de contacto, la app y el fraude verán el mismo dato. Y el banco puede responder preguntas que sin ella no salen: cuánto tiene en total con el banco, cuánto debe y qué riesgo suma. El cambio de teléfono, además, es un dato sensible: quien lo controle recibirá los avisos, así que se protege con verificación adicional. La ficha viva alimenta el fraude y la prevención de lavado.

## Cuentas: de ahorro, corriente y a plazo

Con la cuenta abierta, el banco **capta**: recibe dinero por el que a veces paga interés.

| Producto | Qué ofrece | Cuándo se puede retirar | Lo que cuesta al banco |
|---|---|---|---|
| **Cuenta de ahorro** (*savings account*) | Guardar y ganar algo de interés, con tarjeta de débito | Cuando quiera | Interés bajo, más el costo de operar |
| **Cuenta corriente** (*current* o *checking account*) | Pagar mucho: cheques, débitos, a veces sobregiro | Cuando quiera | Poco o nada de interés, pero muchas operaciones |
| **Depósito a plazo** (*time deposit*, *certificate of deposit*) | Mayor tasa por dejar el dinero un tiempo | Al vencimiento (antes, con castigo) | Más caro, pero estable |

Para el banco, la diferencia central es la **estabilidad**. En el ejemplo, los depósitos a la vista de Banco Ejemplo (900 millones) pagan alrededor del 1 % y los de plazo (700 millones), 5,5 %: los primeros son más baratos pero pueden salir mañana; los segundos cuestan más pero quedan. Los 1 450 de sueldo de Patricia, a 1 % anual y sin moverlos, le darían 14,50 dólares al año.

*Diagrama: **Barato y volátil, caro y estable.** Cada producto se ubica según su costo para el banco (vertical) y cuánto tarda en poder irse el dinero (horizontal). El ahorro y la corriente quedan abajo a la izquierda; el depósito a plazo sube y se va a la derecha. Un banco busca una mezcla que no dependa de un solo cuadrante.* ([ver el diagrama](https://aaramirez.github.io/banca/03-clientes-y-cuentas.html#03-diagrama-4))

### Práctica (en el navegador): Cuánto gana un depósito a plazo

En una hoja de cálculo calcula lo que gana un depósito a plazo a 30, 90 y 360 días. Busca en la web de un banco de tu país la tasa anual publicada para depósitos a plazo; si no la encuentras, usa 6 %.

1. En A1:A3 pon las etiquetas monto, tasa anual y base de días, y en B1:B3 los valores 1000, la tasa (por ejemplo 6 %) y 360.
2. En A5:A7 escribe los plazos: 30, 90 y 360.
3. En B5 calcula el interés **simple** con `=$B$1*$B$2*A5/$B$3` y cópialo hacia abajo.
4. En C5 calcula el interés **capitalizado cada mes** con `=$B$1*((1+$B$2/12)^(A5/30)-1)` y cópialo.

**Qué observar:** con 6 %, el simple da 5,00, 15,00 y 60,00 dólares, y el capitalizado cada mes 5,00, 15,08 y 61,68. El plazo cambia mucho la ganancia; la capitalización, poco al principio y más cuanto más largo el plazo. Los bancos también descuentan impuestos o publican una tasa efectiva: la fórmula está en [Finanzas](https://aaramirez.github.io/finanzas/temario.html).

## El encaje y el seguro de depósitos

El banco no presta todo lo que capta. Una parte, el **encaje legal** (*reserve requirement*), debe quedar guardada, normalmente en el banco central. La fija cada autoridad y algunos países usan 0: la Reserva Federal de Estados Unidos la redujo a cero en marzo de 2020. Un encaje del 10 %, a modo de ejemplo, sobre los 1 600 millones de depósitos de Banco Ejemplo serían 160 millones sin prestar.

El **seguro de depósitos** (*deposit insurance*) es un fondo que devuelve el dinero a los ahorristas si el banco quiebra, hasta un tope. En Estados Unidos, el tope es de 250 000 dólares por depositante y banco para cada categoría de propiedad; en otros países es distinto. Existe para que la gente no corra a retirar apenas oye un rumor, el problema que vimos en el [capítulo 1](https://aaramirez.github.io/banca/01-que-hace-un-banco.html). La Asociación Internacional de Aseguradores de Depósitos (IADI) reúne a estos fondos.

## Del alta a la tarjeta

Cuando el banco dice «sí», no crea una cosa sino varias, en sistemas distintos. Si alguno falla, el cliente queda a medias: con cuenta y sin tarjeta, o con tarjeta que la app no muestra. Por eso la integración debe asegurar que el alta se complete o se repita sin duplicar (lo vemos en [Integración](https://aaramirez.github.io/banca/07-integracion.html)).

| Dónde | Qué nace para Patricia |
|---|---|
| Maestro de clientes | Su ficha única y su nivel de diligencia |
| Core | La cuenta de ahorro `21-0045871-3`, con saldo cero |
| Tarjetas (Procesadora Ejemplo) | La tarjeta de débito terminada en 2208, ligada a la cuenta, con sus límites diarios |
| App | Su usuario, el celular registrado y la forma de entrar |
| Antifraude | Un perfil inicial: dispositivo, ubicación habitual |
| Cumplimiento | El perfil esperado y la fecha de próxima revisión |

*Diagrama: **Una alta, varios sistemas.** La decisión de abrir sale de cumplimiento y la integración la reparte: primero la ficha maestra, después la cuenta en el core, luego la tarjeta en el sistema de tarjetas, el usuario en la app y el perfil en antifraude. Solo cuando todo está, la app muestra la bienvenida.* ([ver el diagrama](https://aaramirez.github.io/banca/03-clientes-y-cuentas.html#03-diagrama-5))

La primera vez que Patricia usa su tarjeta, debe **activarla**, y el banco vuelve a comprobar que es ella. Más adelante, el 29 de enero, el sueldo de Farmacias Ejemplo llegará a esta cuenta.

> **Un caso real.** Un banco de la región abrió la apertura digital con muchos controles pensados para frenar impostores. Las aperturas reales se caían en la foto del documento: poca luz, reflejos, cámaras modestas. Antes de bajar el umbral, el equipo cambió las instrucciones de la pantalla, avisó del reflejo antes de sacar la foto y envió los casos dudosos a una persona. Subieron las aperturas completadas sin aflojar la comprobación.

> **En la práctica.** Si atiendes clientes, preguntas como «¿de dónde viene ese dinero?» tienen una razón escrita: es parte de conocer al cliente. Explica el porqué con respeto, no comentes alertas con el cliente (hacerlo puede ser delito) y, si algo no cuadra, avisa a cumplimiento por el canal que tu banco tenga para eso. La protección de los datos que recogiste está en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html).

**Lo que te llevas:** conocer al cliente al entrar y mantener su ficha viva es la base del crédito, del fraude y de la prevención de lavado.

### Pruébate

- **¿Qué significa KYC y qué tres cosas busca saber el banco?**
  Respuesta: Conozca a su cliente: quién es, a qué se dedica y qué movimientos son normales en él.
- **¿Qué comprueba la prueba de vida y contra qué defiende?**
  Respuesta: Que hay una persona presente y no una foto, un video o una máscara; defiende contra ataques de presentación.
- **¿Ser PEP significa que la persona es sospechosa?**
  Respuesta: No. Significa que su cargo trae un riesgo mayor de corrupción y por eso puede exigir controles reforzados.
- **¿Para qué sirve una ficha maestra?**
  Respuesta: Para que todos los sistemas tengan los mismos datos de una persona y el banco vea su relación completa.
- **¿Por qué un depósito a plazo le cuesta más al banco que una cuenta de ahorro?**
  Respuesta: Paga más interés a cambio de que el dinero no se pueda retirar antes del vencimiento, así que es más estable.
- **¿Qué es el seguro de depósitos y para qué existe?**
  Respuesta: Un fondo que devuelve el dinero hasta un tope si el banco quiebra; evita que un rumor provoque retiros masivos.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la zona MRZ de un pasaporte y qué norma la define?
   Pista: busca «ICAO 9303».
2. ¿Qué es un video falso generado con inteligencia artificial y cómo afecta a la prueba de vida?
   Pista: busca «inyección de video deepfake liveness».
3. ¿Cómo se identifica al beneficiario final de una empresa en tu país?
   Pista: busca el registro de beneficiarios finales.
4. ¿Cuánto tiempo debe guardar un banco los documentos de sus clientes en tu país?
   Pista: busca la norma de prevención de lavado sobre conservación de registros.
5. ¿Qué es un número de cuenta interbancario y por qué algunos países usan IBAN?
   Pista: busca «ISO 13616».

### Para saber más

- [NIST SP 800-63A: verificación e inscripción de identidad (inglés)](https://pages.nist.gov/800-63-4/sp800-63a.html) · norma
- [Comité de Basilea: gestión del riesgo de lavado y financiamiento del terrorismo (inglés)](https://www.bis.org/bcbs/publ/d505.htm) · guía
- [Buscador de la lista de sanciones de la OFAC (inglés)](https://sanctionssearch.ofac.treas.gov/) · herramienta
- [Asociación Internacional de Aseguradores de Depósitos, IADI (inglés)](https://www.iadi.org/) · referencia
- [Reserva Federal: el requisito de reservas (inglés)](https://www.federalreserve.gov/monetarypolicy/reservereq.htm) · referencia
