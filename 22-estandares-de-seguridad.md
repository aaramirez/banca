---
titulo: "Estándares de seguridad: PCI DSS, PCI PIN, PCI PTS, SWIFT CSP e ISO 27001"
curso: "Cómo funciona un banco"
posicion: "Capítulo 22 de 24"
url: https://aaramirez.github.io/banca/22-estandares-de-seguridad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Estándares de seguridad: PCI DSS, PCI PIN, PCI PTS, SWIFT CSP e ISO 27001

*La compra de Patricia en el supermercado y su pago a una universidad de Barcelona pasan por manos que no se conocen. Cada una promete cumplir unas reglas escritas. Este capítulo dice cuáles son, quién las exige, a quién le tocan y cómo se demuestra que se cumplen.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/22-estandares-de-seguridad.html.

Sábado 6 de marzo de 2027. Patricia Rojas paga **86,40** dólares en Supermercados La Plaza. Inserta su tarjeta de débito en el terminal, marca cuatro dígitos y en dos segundos sale el comprobante. En ese tiempo, los datos de su tarjeta cruzan el terminal del comercio, la red de **Adquirencia Ejemplo**, la red de tarjetas, **Procesadora Ejemplo** y Banco Ejemplo. Meses después, cuando pague **1 200 euros** a la Universidad del Mediterráneo, la orden saldrá por **SWIFT** (*Society for Worldwide Interbank Financial Telecommunication*, sociedad para las telecomunicaciones financieras interbancarias mundiales), la red con que los bancos se mandan mensajes entre países.

Patricia no conoce a casi ninguna de esas empresas y varias tampoco se conocen entre sí. ¿Por qué confiar en que ninguna guarda su número en un archivo de texto o deja el teclado del terminal abierto? Porque cada eslabón firmó que cumple un estándar, y alguien lo revisa.

*Diagrama: **Cinco estándares sobre la cadena del dinero.** Arriba, el camino de la compra de Patricia: tarjeta, terminal, adquirente, red, procesador y banco; abajo a la derecha, el banco conectado a SWIFT. Cada franja de color dice qué tramo cubre cada estándar. PCI DSS abarca a todo el que toca datos de tarjeta; PCI PIN, a quien maneja el PIN y sus claves; PCI PTS, a los aparatos que lo reciben; SWIFT CSP, a la conexión con SWIFT; ISO 27001 envuelve a la organización entera.* ([ver el diagrama](https://aaramirez.github.io/banca/22-estandares-de-seguridad.html#22-diagrama-1))

## Por qué la industria se regula a sí misma: el PCI SSC, las redes de tarjetas y SWIFT

> **Imagínalo así.** En un edificio de apartamentos, la ley dice poco sobre cómo cuidar la puerta de entrada. Son los propietarios quienes acuerdan un reglamento: quién tiene llave, a qué hora se cierra, qué pasa si alguien la deja abierta. Nadie es policía, pero quien no cumple se queda sin llave.

Las redes de tarjetas tienen un problema que ninguna ley nacional resuelve: un número robado en un comercio de un país se usa en otro el mismo día. Por eso cinco de ellas (American Express, Discover, JCB, Mastercard y Visa) crearon en 2006 el **PCI SSC** (*Payment Card Industry Security Standards Council*, consejo de estándares de seguridad de la industria de tarjetas de pago). UnionPay se sumó como miembro en 2020.

El reparto de papeles confunde a mucha gente:

- El **PCI SSC escribe** los estándares, publica los cuestionarios, certifica aparatos y acredita a los auditores.
- Las **redes de tarjetas obligan**: ponen el cumplimiento en sus reglas, fijan niveles y plazos y pueden cobrar penalidades.
- El **adquirente exige y recoge las pruebas** de sus comercios, porque responde por ellos ante la red.

Es, en el fondo, un **contrato en cadena** (*contractual compliance*): la red se lo exige al banco, el banco al procesador y al comercio, y el comercio a sus proveedores. Algunos países además incorporan partes de estas normas en la regulación, y el supervisor bancario suele preguntarlas en sus inspecciones.

SWIFT hace algo parecido con sus usuarios. Es una cooperativa de bancos que opera la red de mensajes, y en 2016 lanzó un programa de seguridad para todos los que se conectan; desde 2017 les exige declarar que lo cumplen.

## PCI DSS: los doce requisitos para quien guarda, procesa o transmite datos de tarjeta, y la versión 4.0

El **PCI DSS** (*PCI Data Security Standard*, estándar de seguridad de datos de la industria de tarjetas) aplica a toda entidad que **guarda, procesa o transmite** datos de tarjeta, y también a las que pueden afectar la seguridad de esos datos aunque no los toquen.

Hay dos clases de dato. Los **datos del titular** (*cardholder data*) son el número de la tarjeta, llamado **PAN** (*Primary Account Number*, número principal de cuenta), el nombre, la fecha de vencimiento y el código de servicio. Los **datos sensibles de autenticación** (*sensitive authentication data*) son la banda o su equivalente en el chip, el código de verificación impreso y el PIN. Estos últimos **no se guardan nunca después de autorizar**, ni cifrados (salvo casos muy acotados de emisores).

El estándar se organiza en doce requisitos, agrupados en seis objetivos:

*Diagrama: **Los doce requisitos de PCI DSS.** Seis objetivos: cuatro tienen dos requisitos, el de acceso tiene tres y el de las reglas escritas, uno. Se leen de izquierda a derecha y de arriba abajo: primero la red y los equipos, luego el dato, después el software, el acceso, la vigilancia y, por último, las reglas escritas de la organización.* ([ver el diagrama](https://aaramirez.github.io/banca/22-estandares-de-seguridad.html#22-diagrama-2))

Cada requisito se abre en muchos controles concretos. Para Patricia se traduce así: su PAN debe aparecer enmascarado en el comprobante y en las pantallas (como máximo, el inicio que identifica al banco y los cuatro últimos dígitos), cifrado al viajar por redes públicas, ilegible si se guarda, y quien lo vea en claro debe tener un motivo de trabajo, un usuario propio y un segundo factor.

**La versión 4.0.** Se publicó en marzo de 2022 y reemplazó a la 3.2.1, retirada en marzo de 2024. La vigente es la **4.0.1**, de junio de 2024, que corrige y aclara sin agregar requisitos. Los que la 4.0 marcó como «recomendados hasta una fecha futura» **son obligatorios desde el 31 de marzo de 2025**. Los cambios que más se sienten:

| Cambio de la versión 4 | En la práctica |
|---|---|
| Autenticación de varios factores para todo acceso al entorno de datos de tarjeta | No basta con la clave, ni siquiera dentro de la oficina |
| Contraseñas de al menos 12 caracteres (con excepciones) | Se acaban las de 7 |
| Inventario y control de los *scripts* de la página de pago (6.4.3) | Contra el código malicioso que copia tarjetas en el navegador |
| Detección de cambios en la página de pago (11.6.1) | Avisar si alguien altera lo que el cliente ve |
| Análisis de riesgo dirigido (*targeted risk analysis*) | La empresa justifica con qué frecuencia hace ciertas tareas |
| Enfoque personalizado (*customized approach*) | Cumplir el objetivo de otra forma, si se demuestra con pruebas |

> **Un caso real.** Una tienda en línea puede tener su base de datos impecable y perder tarjetas de todos modos: basta un fragmento de JavaScript de un tercero en la página de pago que copie lo que el cliente escribe. A este ataque se le llama *web skimming*, y es la razón de los requisitos 6.4.3 y 11.6.1.

## El alcance: reducirlo con tokenización, segmentación de red y pasarelas alojadas

> **Imagínalo así.** Es más fácil cuidar una joya en una caja fuerte que cuidarla si cada habitación de la casa tiene una copia. Antes de poner alarmas en toda la casa, pregunta cuántas habitaciones necesitan la joya.

El **alcance** (*scope*) es el conjunto de personas, procesos y sistemas a los que se les aplica PCI DSS. El núcleo es el **entorno de datos de tarjeta** (**CDE**, *Cardholder Data Environment*), y se le suman los sistemas conectados a él y los que pueden afectar su seguridad.

> **Laboratorio interactivo: Reduce el alcance: activa la tokenización, la segmentación y la página de pago alojada, y mira qué sistemas salen de PCI DSS**
>
> Son tres cambios posibles: guardar un sustituto en lugar del número de la tarjeta, separar la red en zonas y dejar que una pasarela entregue el formulario de pago. Antes de tocar, apuesta: ¿qué palanca sacará más sistemas del alcance si se activa sola? La lectura cuenta los sistemas y explica por qué cada uno sigue dentro.
>
> Un comercio que vende en locales y en línea. Rojo: dentro del alcance. Verde: fuera. Toca un sistema para leer por qué.
>
> Se usa en la página: https://aaramirez.github.io/banca/22-estandares-de-seguridad.html#22-lab-2

En una red plana, donde todo se ve con todo, el alcance es la empresa entera: la impresora de recepción incluida.

Tres palancas lo achican:

1. **Tokenización** (*tokenization*): se reemplaza el PAN por un **token**, un número que no sirve fuera del sistema que lo creó. El área de reportes trabaja con tokens y deja de tocar tarjetas. Los sistemas que solo ven tokens pueden salir del alcance, pero el que los convierte de vuelta se queda dentro.
2. **Segmentación de red** (*network segmentation*): cortafuegos y redes separadas que impiden que el resto de la empresa hable con el CDE. No es obligatoria, pero sin ella todo entra, y hay que probar que funciona.
3. **Pagos alojados** (*hosted payment page*): el formulario de la tarjeta lo entrega una pasarela certificada, como Pasarela Ejemplo, y los datos nunca pasan por los servidores del comercio. Para las tiendas físicas, el equivalente es el **cifrado punto a punto** (**P2PE**, *point-to-point encryption*) certificado: el PAN sale cifrado del terminal y el comercio no puede leerlo.

*Diagrama: **El mismo comercio, antes y después.** A la izquierda, red plana con el número de la tarjeta copiado en tienda, base de pedidos, reportes y soporte: todo queda dentro de la línea punteada del alcance. A la derecha, con página de pago alojada, tokens y segmentación, el PAN vive en la pasarela y dentro queda casi nada.* ([ver el diagrama](https://aaramirez.github.io/banca/22-estandares-de-seguridad.html#22-diagrama-3))

Reducir el alcance no elimina la responsabilidad. El comercio con página alojada sigue teniendo que proteger el sitio que carga o redirige a esa página, y vigilar que su proveedor siga certificado.

## Niveles de comercio y de proveedor: autoevaluación (SAQ) o auditor externo (QSA)

No a todos se les pide la misma prueba. Las redes clasifican por volumen anual de transacciones. En Visa, como ejemplo:

| Nivel de comercio | Transacciones al año | Cómo demuestra que cumple |
|---|---|---|
| 1 | más de 6 millones | Informe de un auditor acreditado (ROC) |
| 2 | de 1 a 6 millones | Cuestionario de autoevaluación y escaneos |
| 3 | de 20 000 a 1 millón en línea | Cuestionario y escaneos |
| 4 | menos de 20 000 en línea, o hasta 1 millón en otros canales | Lo que pida su adquirente |

En los proveedores de servicios, como pasarelas y procesadores, el corte de Visa es de 300 000 transacciones al año: por encima, auditoría externa. Cada red tiene su propia tabla, y el adquirente puede pedir más.

- El **QSA** (*Qualified Security Assessor*, evaluador de seguridad calificado) es un auditor acreditado por el PCI SSC.
- El **ROC** (*Report on Compliance*, informe de cumplimiento) es su informe detallado, requisito por requisito.
- El **SAQ** (*Self-Assessment Questionnaire*, cuestionario de autoevaluación) lo llena la propia entidad.
- El **AOC** (*Attestation of Compliance*, constancia de cumplimiento) es la hoja firmada que se entrega.
- El **ASV** (*Approved Scanning Vendor*, proveedor de escaneo aprobado) revisa desde internet, al menos cada trimestre, los equipos expuestos.

Hay un SAQ para cada forma de cobrar, con muy distinta cantidad de preguntas. Elegirlo bien es la mitad del trabajo:

| SAQ | Para quién (resumido) |
|---|---|
| A | Tienda en línea o por teléfono que terceriza todo el manejo de la tarjeta |
| A-EP | Tienda en línea que no recibe la tarjeta, pero cuyo sitio afecta la seguridad del pago |
| B / B-IP | Terminales independientes, por línea telefónica (B) o por IP y aprobados PTS (B-IP) |
| C-VT / C | Terminal virtual en una computadora aislada, o sistema de cobro conectado a internet |
| P2PE / SPoC | Solución de cifrado punto a punto, o de teclado de PIN en un teléfono (**SPoC**, *Software-based PIN Entry on COTS*, ingreso del PIN por software en un equipo comercial), ambas certificadas |
| D | Todos los demás comercios, y los proveedores de servicios |

*Diagrama: **Qué cuestionario toca.** Se baja por preguntas. Un proveedor de servicios va al D. Un comercio que guarda el número de la tarjeta, también. Si no lo guarda, depende del canal: en línea, A o A-EP según quién entrega la página de pago; en tienda física, P2PE, B, B-IP o C según el aparato y la conexión. Las condiciones completas están en cada cuestionario.* ([ver el diagrama](https://aaramirez.github.io/banca/22-estandares-de-seguridad.html#22-diagrama-4))

### Práctica (en el navegador): Elige el cuestionario de tres comercios

En la biblioteca de documentos del PCI SSC están los SAQ de la versión 4.0.1. Vas a elegir uno para tres comercios ficticios: el supermercado con terminales independientes por IP, Hogar Ejemplo con la página de pago alojada en la pasarela, y una agencia de viajes que guarda los números de tarjeta de sus clientes en una planilla.

1. Entra a [la biblioteca de documentos](https://www.pcisecuritystandards.org/document_library/), filtra por «SAQ» y descarga el documento «SAQ Instructions and Guidelines» y los cuestionarios A, B-IP y D (el sitio puede pedirte que aceptes su licencia).
2. Lee en las condiciones de elegibilidad de cada uno y asigna uno a cada comercio.
3. Cuenta, en cada cuestionario, cuántos requisitos trae la tabla de respuestas (una forma rápida: cuenta las filas numeradas de las secciones 1 a 12).

**Qué observar:** cuánto crece el cuestionario según cómo cobra cada uno, del A, que es corto, al D, que recorre el estándar completo. La agencia de viajes no puede usar un cuestionario corto porque guarda el número: borrar esa planilla y pedir tokens a la pasarela le ahorraría casi todo el trabajo.

## PCI PIN y PCI PTS: cómo se protege el PIN y qué debe cumplir el aparato que lo recibe

El PIN es el secreto más corto y más valioso: cuatro a seis dígitos que abren un cajero. Lo cuidan dos estándares distintos.

**PCI PIN** (*PCI PIN Security Requirements*) es para las organizaciones que **procesan el PIN**: adquirentes, procesadores, redes y bancos con cajeros. Dice cómo se generan, se cargan, se reparten y se destruyen las claves que lo cifran, qué equipos se usan para manejarlas, y que el PIN nunca aparezca en claro fuera de un **HSM** (*Hardware Security Module*, módulo de seguridad de *hardware*) o de un aparato aprobado. Lo verifican evaluadores de PIN acreditados. El cómo, con el bloque de PIN, las claves por transacción (**DUKPT**, *Derived Unique Key Per Transaction*, clave única derivada por transacción) y los bloques de clave **TR-31** (*Technical Report 31*, informe técnico 31, el formato en que una clave viaja con su uso escrito y sellado), está en el capítulo [Criptografía aplicada a la banca](https://aaramirez.github.io/banca/21-criptografia-bancaria.html).

**PCI PTS** (*PIN Transaction Security*, seguridad de las transacciones con PIN) es para los **aparatos**: el terminal del comercio, el teclado cifrado del cajero y los HSM. El fabricante manda su equipo a un laboratorio, que intenta abrirlo, espiarlo y modificarlo. Si resiste, entra en la lista pública de aprobados. La versión 7.0 de la parte de terminales (**POI**, *point of interaction*, punto de interacción) se publicó en mayo de 2025. Cada aprobación tiene fecha de vencimiento: un banco o un adquirente necesita saber cuándo caducan los terminales que tiene en la calle.

*Diagrama: **El PIN de Patricia en sus dos protecciones.** El terminal, aprobado PTS, cifra el PIN al momento de teclearlo y lo manda hacia el adquirente y, por la red de tarjetas, hasta Procesadora Ejemplo, que lo verifica. En cada salto, un HSM descifra con la clave que comparte con el anterior y vuelve a cifrar con la del siguiente, sin mostrarlo nunca. PCI PTS cubre los aparatos; PCI PIN cubre la forma de operarlos y las claves; PCI DSS, además, prohíbe guardar el bloque de PIN después de autorizar.* ([ver el diagrama](https://aaramirez.github.io/banca/22-estandares-de-seguridad.html#22-diagrama-5))

## SWIFT CSP: los controles obligatorios para conectarse a SWIFT y por qué nacieron tras un robo famoso de 2016

En febrero de 2016, atacantes que habían entrado a los sistemas del banco central de Bangladés enviaron por SWIFT **35 órdenes de pago** por cerca de **951 millones de dólares** desde su cuenta en el Banco de la Reserva Federal de Nueva York. Cinco se ejecutaron, por 101 millones: 81 millones fueron a cuentas en Filipinas, de los que se recuperó solo una parte, y 20 millones a Sri Lanka, que se recuperaron. Lo llamativo es que **la red de SWIFT no fue vulnerada**: los mensajes llegaron desde la computadora legítima del cliente, con sus credenciales. El problema estaba en la casa del usuario.

La respuesta fue el **SWIFT CSP** (*Customer Security Programme*, programa de seguridad del cliente), con su marco de controles, el **CSCF** (*Customer Security Controls Framework*, marco de controles de seguridad del cliente). Son unos treinta controles (32 en la versión 2026), la mayoría obligatorios; cuáles lo son cambia de una versión a otra. Se ordenan en tres objetivos:

- **Asegura tu entorno:** separar la zona de SWIFT del resto de la red, parchear, reforzar los equipos, proteger el flujo de datos con la oficina de fondo.
- **Conoce y limita el acceso:** claves fuertes, varios factores, mínimos privilegios, separar funciones.
- **Detecta y responde:** registrar lo que pasa, buscar anomalías en las órdenes, tener un plan de respuesta y compartir información de incidentes.

Cada año, cada institución publica en una plataforma de SWIFT (**KYC-SA**, *Know Your Customer Security Attestation*) su **declaración de cumplimiento** (*attestation*), respaldada por una evaluación independiente. Sus contrapartes pueden pedir verla: si el banco corresponsal de Banco Ejemplo no le cree, puede limitar la relación.

*Diagrama: **Cómo se armó el robo y dónde actúan los controles.** De izquierda a derecha: los atacantes entran a la red del banco, observan durante semanas cómo se hacen los pagos, toman las credenciales y envían las órdenes en un fin de semana, escondiendo los rastros. Debajo de cada paso, el objetivo del CSP que hoy lo frenaría o lo detectaría: aislar la zona, pedir varios factores y vigilar lo que no cuadra.* ([ver el diagrama](https://aaramirez.github.io/banca/22-estandares-de-seguridad.html#22-diagrama-6))

> **Laboratorio interactivo: Repaso, ¿a quién le aplica?: arrastra cada actor a los estándares que le tocan y comprueba tu respuesta**
>
> Toca un actor para elegirlo y luego toca los estándares que le corresponden (o arrástralo encima). ISO 27001 es voluntario y no se califica. Cuando termines, pulsa «Comprobar» para ver el nivel de cada actor y el porqué.
>
> Se usa en la página: https://aaramirez.github.io/banca/22-estandares-de-seguridad.html#22-lab-1

## ISO 27001 como sistema de gestión de la seguridad, y cómo convive con los demás

**ISO/IEC 27001** es una norma internacional distinta a las anteriores. No habla de tarjetas ni de mensajes: pide un **SGSI** (**ISMS**, *Information Security Management System*, sistema de gestión de la seguridad de la información). Eso significa que la organización identifica sus riesgos, decide qué controles aplica, pone responsables, mide, audita y mejora, una y otra vez. La versión vigente es de 2022 y su anexo ofrece **93 controles** en cuatro grupos (organizativos, de personas, físicos y tecnológicos). Un organismo acreditado puede certificarlo, con auditorías de seguimiento cada año y recertificación cada tres.

|  | PCI DSS | SWIFT CSP | ISO 27001 |
|---|---|---|---|
| Qué protege | Datos de tarjeta | La conexión a SWIFT | La información que la organización decida |
| Quién lo exige | Redes y adquirente | SWIFT | Nadie por sí solo: el regulador, un contrato o la propia empresa |
| Cómo es | Lista concreta de requisitos | Controles con objetivos | Sistema de gestión basado en riesgo |
| Prueba | SAQ o ROC | Declaración anual evaluada | Certificado |

Conviven bien. Muchos bancos usan el SGSI como paraguas y «cuelgan» de él PCI y SWIFT: un solo inventario de activos, un solo registro de riesgos y un solo plan de auditoría. Lo que un certificado ISO **no** hace es dar por cumplido PCI DSS: sus requisitos son más específicos.

Cómo se atacan y se defienden los sistemas en general (vulnerabilidades, modelo de amenazas, pruebas) es tema de [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html).

> **En la práctica.** El trabajo real se parece más a llevar un inventario que a comprar un producto: saber dónde hay números de tarjeta, quién los ve, qué sistemas están dentro del alcance y cuándo vence cada certificado y cada terminal. Las herramientas de descubrimiento de datos, la gestión de accesos y los registros centralizados (**SIEM**, *Security Information and Event Management*, gestión de la información y los eventos de seguridad) hacen ese inventario continuo. Cumplir un día al año y relajarse el resto es la forma clásica de fallar.

**Lo que te llevas:** cada estándar protege una parte de la cadena; la mejor forma de cumplir es tener menos datos sensibles que proteger.

### Pruébate

- **¿Quién escribe PCI DSS y quién obliga a cumplirlo?**
  Respuesta: El PCI SSC lo escribe; las redes de tarjetas lo exigen en sus reglas y el adquirente recoge las pruebas de sus comercios.
- **Banco Ejemplo quiere guardar el código de verificación impreso para que Patricia no lo teclee otra vez. ¿Puede?**
  Respuesta: No. Es un dato sensible de autenticación: no se guarda después de autorizar.
- **¿Qué tres palancas reducen el alcance de PCI DSS?**
  Respuesta: La tokenización, la segmentación de red y la página de pago alojada (en la tienda física, el cifrado punto a punto certificado).
- **¿Qué diferencia hay entre PCI PIN y PCI PTS?**
  Respuesta: PCI PIN es para las organizaciones que procesan el PIN y sus claves; PCI PTS certifica los aparatos que lo reciben o lo protegen.
- **¿Por qué el robo de 2016 llevó a controles para los usuarios y no solo para la red de SWIFT?**
  Respuesta: Porque las órdenes salieron desde los equipos legítimos del banco víctima, con sus credenciales: el punto débil estaba del lado del usuario.
- **¿Un certificado ISO 27001 da por cumplido PCI DSS?**
  Respuesta: No. Son complementarios: ISO gestiona el riesgo en general y PCI DSS exige requisitos concretos sobre datos de tarjeta.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el intercambio de claves con un *Key Injection Facility* y por qué los terminales se cargan en un lugar controlado?
   Pista: busca «key injection facility PCI PIN».
2. ¿Qué es el «3DS Core Security Standard» y en qué se parece a PCI DSS?
   Pista: busca en la biblioteca del PCI SSC.
3. ¿Qué es un reporte SOC 2 de un proveedor de nube y en qué se diferencia de una constancia PCI (AOC)?
   Pista: busca «SOC 2 vs PCI DSS AOC».
4. ¿Qué norma de ciberseguridad exige el supervisor bancario de tu país y cómo se relaciona con ISO 27001?
5. ¿Qué es un «control compensatorio» en PCI DSS y por qué no puede usarse como atajo?
   Pista: busca «PCI DSS compensating controls».

### Para saber más

- [PCI SSC: el estándar PCI DSS (inglés)](https://www.pcisecuritystandards.org/standards/pci-dss/) · norma
- [PCI SSC: PIN Security (inglés)](https://www.pcisecuritystandards.org/standards/pin-security/) · norma
- [PCI SSC: nueva versión 7.0 de PTS POI (inglés)](https://blog.pcisecuritystandards.org/just-published-pts-poi-v7-0) · lectura
- [PCI SSC: cambios del cuestionario SAQ A (inglés)](https://blog.pcisecuritystandards.org/important-updates-announced-for-merchants-validating-to-self-assessment-questionnaire-a) · lectura
- [El robo al banco central de Bangladés (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Bangladesh_Bank_robbery) · caso
- [SWIFT CSCF 2026: qué cambia en la evaluación (inglés)](https://www.usd.de/en/swift-cscfv2026-assessment-changes/) · lectura
- [ISO/IEC 27001 (Wikipedia)](https://es.wikipedia.org/wiki/ISO/IEC_27001) · introducción
