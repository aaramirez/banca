---
titulo: "Prevención de lavado y sanciones: la tecnología del cumplimiento"
curso: "Cómo funciona un banco"
posicion: "Capítulo 24 de 24"
url: https://aaramirez.github.io/banca/24-prevencion-de-lavado.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Prevención de lavado y sanciones: la tecnología del cumplimiento

*La remesa de Agustín y el pago de Patricia a una universidad de Barcelona se revisan antes de salir o de llegar. Este capítulo explica cómo se intenta lavar dinero por un banco, qué sistemas lo vigilan, cómo se filtra cada pago contra las listas de sanciones y qué se hace cuando algo no cuadra.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/24-prevencion-de-lavado.html.

Agustín Rojas, que vive en Madrid, le manda **300 euros** al mes a su hermana Patricia por Envíos Puente. Ella, por su lado, paga **1 200 euros** a la Universidad del Mediterráneo por **SWIFT** (*Society for Worldwide Interbank Financial Telecommunication*, la red con que los bancos se mandan mensajes entre países). Para ellos son dos gestos simples. Para el banco son dos pagos que, antes de moverse, se comparan contra listas de personas y entidades sancionadas, se anotan y se miran contra lo que se espera de cada cuenta.

Quien dirige esa vigilancia en Banco Ejemplo es **Ramona Iturbe**, oficial de cumplimiento. Su trabajo empieza antes, con conocer al cliente ([capítulo 3](https://aaramirez.github.io/banca/03-clientes-y-cuentas.html)), y sigue todos los días que la cuenta está abierta.

## Las tres etapas: colocación, estratificación e integración

> **Imagínalo así.** Alguien con la camisa manchada no la muestra: la mete a la lavadora, la pasa por varios programas y la saca como nueva. El dinero de un delito tiene el mismo problema: no se puede gastar mientras huela a lo que fue.

El **lavado de activos** (*money laundering*) es dar apariencia legal a dinero que viene de un delito: narcotráfico, corrupción, estafa, fraude, contrabando. Se describe en tres etapas:

1. **Colocación** (*placement*): meter el efectivo al sistema financiero, por depósitos, casas de cambio o negocios que manejan mucho efectivo.
2. **Estratificación** (*layering*): moverlo muchas veces, entre cuentas, empresas y países, para que no se pueda seguir el rastro.
3. **Integración** (*integration*): sacarlo con apariencia legítima, comprando inmuebles, vehículos o inversiones.

El **financiamiento del terrorismo** (*terrorist financing*) funciona al revés: puede partir de dinero limpio y busca un destino prohibido.

*Diagrama: **Las tres etapas y dónde mira el banco.** De izquierda a derecha: el efectivo entra, se mueve entre cuentas y países y vuelve a salir como una compra legal. Debajo de cada etapa, el control que la puede ver: el conocimiento del cliente y los límites de efectivo, el monitoreo de movimientos y el filtrado de pagos, y la verificación del origen de los fondos.* ([ver el diagrama](https://aaramirez.github.io/banca/24-prevencion-de-lavado.html#24-diagrama-1))

## Las señales típicas: depósitos fraccionados, movimientos que no cuadran con el perfil, triangulaciones y cuentas mula

> **Imagínalo así.** Un tendero sabe cuánto vende su local. Si un cliente que compra pan todos los días un martes pide pagar mil panes en billetes chicos, el tendero no necesita saber de delitos para notar que algo no encaja.

Cada banco describe las **señales de alerta** (*red flags*) propias de sus productos. Las más comunes:

- **Fraccionamiento** (*structuring* o *smurfing*): partir un monto en varios depósitos por debajo de un umbral para no activar un reporte.
- **Movimientos que no cuadran con el perfil** (*profile mismatch*): una cuenta de sueldo que recibe de pronto pagos de muchas personas.
- **Triangulaciones** (*circular transfers* o *round-tripping*): el dinero pasa por varias empresas y vuelve cerca de donde salió, sin un negocio que lo explique.
- **Cuentas mula** (*money mule accounts*): cuentas que reciben y reenvían de inmediato. Las mismas que en el [fraude](https://aaramirez.github.io/banca/23-deteccion-de-fraude.html).
- **Personas expuestas políticamente** (**PEP**, *politically exposed persons*) con fondos sin origen claro, o vínculos con países de alto riesgo.

Una señal no es un delito. Es una razón para preguntar.

*Diagrama: **Cuatro dibujos del mismo problema.** Cada panel es un patrón de movimientos: muchos depósitos chicos de efectivo que suman un monto grande; una cuenta de sueldo que se llena de pagos ajenos; un circuito que devuelve el dinero a su punto de partida; y una mula que recibe y vacía en minutos.* ([ver el diagrama](https://aaramirez.github.io/banca/24-prevencion-de-lavado.html#24-diagrama-2))

> **Laboratorio interactivo: Fraccionamiento: mira un mes de depósitos de diez clientes y descubre quién parte su dinero para no llegar al umbral**
>
> El umbral de reporte de efectivo del país ficticio es de 10 000 dólares por operación. Toca a un cliente para ver sus depósitos y su perfil, elige a quién investigar y después prueba un escenario automático.
>
> Se usa en la página: https://aaramirez.github.io/banca/24-prevencion-de-lavado.html#24-lab-1

## Monitoreo transaccional: escenarios, umbrales, perfiles y alertas, y la diferencia con el motor de fraude

> **Imagínalo así.** El motor de fraude es un vigilante en la puerta: decide ahora si dejas pasar. El monitoreo de lavado es un contador que revisa el libro de la semana: busca patrones que solo se ven cuando pasa el tiempo.

El **monitoreo transaccional** (*transaction monitoring*) aplica **escenarios** (*scenarios*) a los movimientos de todos los clientes, normalmente en lotes, cada noche o cada semana. Un escenario dice qué patrón se busca y con qué **umbrales** (*thresholds*): «depósitos en efectivo que suman más de X en Y días», «entradas de más de N personas distintas y salida del 90 % en 48 horas». Cada cliente tiene un **perfil esperado** (*expected behavior*): lo que declaró al abrir la cuenta y lo que hacen clientes parecidos. Cuando algo se sale, se genera una **alerta** (*alert*).

|  | Motor de fraude | Monitoreo de lavado |
|---|---|---|
| Quién es la clienta | La víctima que hay que proteger | La posible cómplice que hay que vigilar |
| Cuándo decide | En milisegundos, antes de aprobar | Después, por lotes, en horas o días |
| Qué hace | Aprueba, reta o rechaza | Genera una alerta para investigar |
| Qué ve | Un evento en su contexto | Patrones de semanas o meses |
| Error caro | Molestar a la honesta | Dejar pasar y no poder explicarlo |

Los bancos usan plataformas de mercado (NICE Actimize, SAS, Oracle, entre otras, como ejemplos) conectadas al *core* y a los canales. Su mayor problema son las **alertas sin fondo**: con umbrales demasiado bajos, los analistas revisan cientos de casos normales y los serios se pierden entre ellos. Por eso los umbrales se calibran con datos y se revisan.

*Diagrama: **Del movimiento a la alerta.** Los sistemas del banco entregan los movimientos y el perfil de cada cliente al motor de monitoreo, que aplica los escenarios en lote. De las alertas salen casos; unas pocas terminan en un reporte. Arriba, separado, el motor de fraude que responde al instante.* ([ver el diagrama](https://aaramirez.github.io/banca/24-prevencion-de-lavado.html#24-diagrama-3))

## Filtrado de listas en pagos y transferencias: revisar antes de pagar, coincidencias aproximadas y homónimos

> **Imagínalo así.** El portero con una lista de vetados no puede dejar pasar primero y revisar después. Y si en la lista dice «J. Pérez», no puede expulsar a todos los que se llaman así: tiene que mirar más datos.

Una **sanción** (*sanction*) es una prohibición legal de operar con una persona, una empresa, un barco o un país. Las publican organismos como las Naciones Unidas, la Unión Europea o la **OFAC** (*Office of Foreign Assets Control*, oficina de control de activos extranjeros de EE. UU.), cuya lista principal se llama **SDN** (*Specially Designated Nationals*, nacionales especialmente designados). Pagar a un sancionado puede costar muy caro, incluso sin saberlo, y alcanza a las entidades que sean propiedad, en un 50 % o más en conjunto, de sancionados, aunque no figuren en la lista.

El **filtrado** (*screening*) ocurre **antes** de enviar o acreditar el pago: se comparan ordenante, beneficiario, bancos y texto libre contra las listas. El problema es que los nombres no coinciden letra por letra: tildes, transliteraciones, orden de apellidos, errores de tecleo. Por eso se usa **coincidencia aproximada** (*fuzzy matching*) con métodos como **Jaro-Winkler** (cuánto se parecen dos textos) o **Soundex** (cómo suenan), que la herramienta pública de la OFAC combina. El resultado es un puntaje: si pasa un mínimo, el pago se detiene para revisión.

Ahí aparece el **homónimo** (*namesake*): una persona con el mismo nombre que no es la sancionada. Para descartarlo se miran la fecha y lugar de nacimiento, la nacionalidad, la dirección, el documento. Cuantos más datos estructurados traiga el mensaje, más fácil (una de las razones de la migración a ISO 20022, en el [capítulo 19](https://aaramirez.github.io/banca/19-transferencias-internacionales.html)).

*Diagrama: **El pago de Patricia pasa por el filtro antes de salir.** La orden de 1 200 euros llega al filtro, que compara cada nombre con las listas. Sin coincidencias, sigue a la red SWIFT. Con una coincidencia, se detiene: un analista mira los datos; si es un homónimo, la libera y lo anota; si es la persona de la lista, la bloquea, no la paga y reporta según la ley.* ([ver el diagrama](https://aaramirez.github.io/banca/24-prevencion-de-lavado.html#24-diagrama-4))

> **Laboratorio interactivo: Filtro de sanciones: ajusta la tolerancia de la coincidencia y mira qué se detiene, qué molesta y qué se escapa**
>
> La lista y los pagos son inventados. Antes de correr el filtro, apuesta: ¿subir la exigencia de coincidencia al máximo da menos problemas o más riesgo? Ajusta el puntaje mínimo y activa la comparación con la fecha de nacimiento y el país.
>
> Se usa en la página: https://aaramirez.github.io/banca/24-prevencion-de-lavado.html#24-lab-2

### Práctica (en el navegador): Busca un nombre común en la lista de la OFAC

La [búsqueda de listas de sanciones de la OFAC](https://sanctionssearch.ofac.treas.gov/) es pública y gratuita. Solo consultas la lista, no envías datos de nadie de tu banco ni de tus conocidos.

1. En el campo «Name» escribe un nombre muy común, por ejemplo `Mohamed Ali` o `Juan Garcia`, y deja el puntaje mínimo (*Minimum Name Score*) en 100. Pulsa «Search» y anota cuántas filas salen.
2. Baja el puntaje a 90, luego a 80, y busca de nuevo cada vez.
3. Elige una fila y mira qué otros datos trae: nacimiento, país, direcciones, alias.

**Qué observar:** con 100 solo salen coincidencias exactas; al bajarlo la lista crece con nombres parecidos. El nombre solo no decide: la fecha de nacimiento, el país y los alias sirven para separar al homónimo de la persona de la lista. La propia OFAC no recomienda un puntaje fijo: cada institución lo fija según su riesgo.

## El caso y el reporte: investigar, documentar y enviar el reporte de operación sospechosa (ROS)

Una alerta no es un reporte. El analista abre un **caso** (*case*), junta los movimientos, la ficha del cliente, documentos que justifiquen el origen del dinero, búsquedas en listas y medios, y escribe una conclusión. Si la explicación no alcanza, Ramona decide enviar un **ROS** (reporte de operación sospechosa; en inglés **STR**, *suspicious transaction report*, o **SAR**, *suspicious activity report*, reporte de actividad sospechosa) a la **unidad de inteligencia financiera** (**UIF**, *Financial Intelligence Unit*) del país. El banco no necesita probar el delito: basta una sospecha fundada.

Dos reglas importan para todos los empleados:

- Está prohibido avisar al cliente que se lo reportó (*tipping-off*). Gabriel, al teléfono, nunca puede decir «su cuenta está bajo investigación».
- Hay plazos y hay que conservar los registros por años.

*Diagrama: **Del caso al reporte.** La alerta pasa por el analista, que reúne datos y decide: cerrar con su motivo o escalar. Ramona revisa lo escalado y envía el ROS a la UIF. Todo queda escrito, incluso lo que se cerró, porque al banco se le pregunta por qué no reportó.* ([ver el diagrama](https://aaramirez.github.io/banca/24-prevencion-de-lavado.html#24-diagrama-5))

## La regla de viaje (travel rule): los datos del ordenante y del beneficiario que acompañan al pago

Para que el banco receptor pueda filtrar y detectar, el pago debe viajar con la identidad de quien envía y de quien recibe. Es la **regla de viaje** (*travel rule*), recomendación 16 del **GAFI** (**FATF**, *Financial Action Task Force*, Grupo de Acción Financiera Internacional). En las transferencias internacionales de 1 000 dólares o euros o más, el estándar pide nombre, cuenta y datos de identificación del ordenante (y el nombre y la cuenta del beneficiario). Cada país la traduce a su ley, y algunos la exigen desde montos menores. Por debajo de ese monto, los países pueden pedir menos: nombres y cuentas.

En junio de 2025 el GAFI revisó la recomendación, para que los datos sean más completos y la cadena de pago más clara; los países tienen hasta finales de 2030 para aplicar el cambio. En un mensaje **pacs.008** (*payments clearing and settlement*, el mensaje de ISO 20022 para transferencias de clientes entre bancos) estos datos van en campos propios; en los formatos viejos podían quedar truncados en una línea de texto. La misma idea alcanza a los proveedores de criptoactivos.

*Diagrama: **Los datos viajan pegados al dinero.** El banco del que paga, los intermediarios y el banco del que cobra reciben los mismos datos del ordenante y del beneficiario. Si un eslabón los pierde o los borra, el siguiente no puede filtrar; por eso los intermediarios están obligados a conservarlos.* ([ver el diagrama](https://aaramirez.github.io/banca/24-prevencion-de-lavado.html#24-diagrama-6))

## El GAFI como referencia internacional y lo que le pasa a un banco que falla: multas y corresponsales que cortan

El GAFI es un organismo entre gobiernos, creado en 1989, que fija las **40 recomendaciones** contra el lavado y el financiamiento del terrorismo y evalúa cómo las aplica cada país. En América Latina, el **GAFILAT** es su grupo regional. Un país con deficiencias puede quedar en la «lista gris» (monitoreo intensificado): sus transferencias con el exterior se revisan más, tardan más y cuestan más.

A un banco que falla le pasan tres cosas:

- **Multas y límites.** En octubre de 2024, un banco grande de Norteamérica se declaró culpable en Estados Unidos por fallas graves de su programa contra el lavado: las autoridades le impusieron alrededor de 3 000 millones de dólares en multas, entre ellas 1 300 millones de la unidad de inteligencia financiera (**FinCEN**, *Financial Crimes Enforcement Network*, red de control de delitos financieros), con un monitor independiente, y le pusieron un tope al tamaño de su negocio en ese país.
- **Corresponsales que cortan.** Si un banco extranjero cree que Banco Ejemplo controla mal, puede cerrar la cuenta corresponsal; sin ella, no hay euros ni dólares para sus clientes. Este fenómeno se llama **reducción de riesgo** (*de-risking*).
- **Daño a las personas.** Directores y oficiales pueden responder ante la ley.

> **Un caso real.** El corte de relaciones de corresponsalía golpea sobre todo a países chicos y a las remesadoras: un operador puede perder su banco de un día para otro y con él la forma de mover el dinero de familias como la de Patricia.

> **En la práctica.** El cumplimiento es un sistema de datos antes que de documentos. Fichas de cliente completas y vigentes, movimientos con contraparte, listas que se actualizan a diario, casos con historial y registros que nadie puede borrar. Buena parte de las fallas graves son de datos: una fuente de movimientos que nunca se conectó al monitoreo.

La prevención de lavado a fondo, con perfiles de riesgo, escenarios, afinamiento, filtrado y el oficial de cumplimiento, está en [Prevención de lavado y sanciones](https://aaramirez.github.io/prevencion-de-lavado/temario.html).

**Lo que te llevas:** conocer al cliente, vigilar su comportamiento, filtrar cada pago y reportar lo que no cuadra: el banco es la primera línea contra el lavado.

### Pruébate

- **¿Cuáles son las tres etapas del lavado?**
  Respuesta: Colocación (meter el dinero), estratificación (moverlo hasta borrar el rastro) e integración (sacarlo con apariencia legal).
- **¿Por qué tres depósitos de 9 500 dólares pueden ser una señal aunque cada uno esté bajo el umbral de 10 000?**
  Respuesta: Porque juntos superan el umbral y parecen partidos a propósito: es fraccionamiento.
- **¿En qué se diferencia el monitoreo de lavado del motor de fraude?**
  Respuesta: El fraude decide al instante para proteger al cliente; el monitoreo revisa patrones después para detectar a quien usa el banco para lavar, y genera alertas.
- **¿Por qué un homónimo no se descarta mirando solo el nombre?**
  Respuesta: Porque el nombre es idéntico o muy parecido; hacen falta fecha de nacimiento, país, documento o dirección.
- **Un cliente llama y pregunta si lo están reportando. ¿Qué se le contesta?**
  Respuesta: Nunca se le dice: avisar está prohibido. Se atiende la consulta por el canal normal y se informa a cumplimiento.
- **¿Qué le puede pasar a un banco cuyo corresponsal desconfía de sus controles?**
  Respuesta: Que le cierre la cuenta corresponsal y no pueda pagar ni cobrar en esa moneda.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la unidad de inteligencia financiera de tu país y qué reportes recibe además del ROS?
   Pista: busca «UIF» o el nombre del organismo en tu país.
2. ¿Qué diferencia hay entre una lista gris y una lista negra del GAFI?
   Pista: busca «jurisdictions under increased monitoring FATF».
3. ¿Qué es un beneficiario final (*beneficial owner*) y por qué una empresa puede esconderlo?
   Pista: busca «registro de beneficiarios finales».
4. ¿Cómo se filtran nombres escritos en otro alfabeto y qué problemas trae la transliteración?
   Pista: busca «name screening transliteration Arabic Cyrillic».
5. ¿Qué aporta el aprendizaje automático para priorizar alertas y qué exige el regulador para aceptarlo?
   Pista: busca «AML machine learning alert triage explainability».

### Para saber más

- [Las 40 recomendaciones del GAFI en español (GAFILAT, actualización de diciembre de 2024)](https://www.sat.gob.mx/minisitio/ActividadesVulnerables/documentos/EstandaresInternacionales_sobreLAyFT.pdf) · norma
- [GAFILAT: grupo regional de América Latina](https://biblioteca.gafilat.org/) · biblioteca
- [OFAC: cómo calcula su buscador las coincidencias (inglés)](https://ofac.treasury.gov/faqs/249) · referencia
- [OFAC: listas SDN legibles (inglés)](https://ofac.treasury.gov/specially-designated-nationals-and-blocked-persons-list-sdn-human-readable-lists) · referencia
- [FinCEN: sanción récord a un banco por fallas contra el lavado (inglés)](https://www.fincen.gov/news/news-releases/fincen-assesses-record-13-billion-penalty-against-td-bank) · caso
