# Cómo funciona un banco

> Un banco por dentro, con foco en la tecnología y contado para cualquier área: el core bancario y la integración, los canales electrónicos (app, banca para empresas, voz, mensajería, agentes y USSD), las tarjetas y el mensaje ISO 8583, los cajeros, los puntos de venta y las pasarelas de pago, las transferencias locales e internacionales, las redes bancarias y de remesas, la criptografía y los estándares de seguridad, la detección de fraude y la prevención de lavado.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/banca/

---

# Tabla de contenido

*Los 24 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/temario.html.

## Parte 1 · El mapa y el negocio

Qué hace un banco, qué sistemas lo sostienen de punta a punta y lo esencial de captar, prestar, contabilizar y cumplir, para entender qué tiene que hacer la tecnología.

### 01. Qué hace un banco: tomar prestado corto y prestar largo

El negocio en un capítulo: captar depósitos, prestarlos, cobrar la diferencia, mover los pagos de todos y sobrevivir al día en que todos piden su dinero.

- La analogía del almacén de dinero que presta lo que guarda
- Intermediación y transformación de plazos: depósitos a la vista, créditos a veinte años y el riesgo que eso crea
- Cómo gana un banco: margen financiero, comisiones por pagos y tarjetas, y otros ingresos
- El balance de un banco: los depósitos son su deuda y los créditos su activo
- Cómo el crédito crea dinero, y el papel del banco central
- Tipos de banco: universal, comercial, digital, cooperativas, microfinanzas y las fintech que hacen una sola parte
- La corrida bancaria: de los cuentos a la de un banco regional de Estados Unidos en 2023, que corrió por la app

**Laboratorios**

- Tu primer banco: recibe depósitos, presta, cobra intereses y comisiones; luego mueve las tasas y mira qué pasa con la ganancia
- Corrida bancaria: mueve el porcentaje de clientes que retira su dinero y la velocidad del retiro (oficina o app), y mira en qué hora el banco ya no puede pagar

**Lo que te llevas:** Un banco vive del margen y de los pagos que mueve, y muere por falta de liquidez antes que por falta de ganancia.

### 02. El banco por dentro: áreas y mapa de sistemas

Quién hace qué en un banco y la arquitectura tecnológica de punta a punta: de la app y el cajero al core, las tarjetas, los pagos, el fraude y la contabilidad.

- Las áreas de negocio y de soporte: personas, empresas, tesorería, medios de pago, operaciones, tecnología, riesgo y cumplimiento
- Oficina de frente, de medio y de fondo (*front*, *middle* y *back office*)
- El mapa de sistemas en capas: canales, integración, *core*, tarjetas, pagos, fraude, cumplimiento, contabilidad y datos
- Lo que se construye, lo que se compra y lo que se contrata a un procesador
- Las conexiones hacia afuera: redes de tarjetas, cámara de compensación, banco central, SWIFT y remesadoras
- En línea y en lote: lo que pasa en milisegundos y lo que espera a la noche
- Las tres líneas de defensa: el negocio, riesgo y cumplimiento, y la auditoría interna
- La clienta del curso y el viaje de su dinero por los sistemas

**Laboratorios**

- Mapa de sistemas: haz clic en cada sistema y mira quién lo usa, qué datos recibe y a quién se los entrega; luego apaga uno y mira qué operaciones dejan de funcionar
- Ocho operaciones de la clienta: elige una (pagar en un POS, retirar en un cajero, recibir una remesa…) y mira qué sistemas recorre y en qué orden

**Lo que te llevas:** Ninguna operación vive en un solo sistema: entenderla es saber por qué capas pasa y quién responde en cada una.

### 03. Clientes y cuentas: conocer al cliente, abrir la cuenta y captar

Antes de recibir un peso el banco tiene que saber quién es el cliente; después le abre una cuenta y le paga por su dinero.

- Conozca a su cliente (KYC, *Know Your Customer*): por qué la ley lo exige y qué datos pide
- La apertura digital: foto del documento, reconocimiento facial, prueba de vida y validación contra fuentes oficiales
- Debida diligencia simplificada, normal y reforzada, y las personas expuestas políticamente (PEP)
- El maestro de clientes: una sola ficha por persona en todos los sistemas
- Cuenta corriente, de ahorro y depósito a plazo: qué ofrece cada una y cuánto le cuesta al banco
- El encaje legal y el seguro de depósitos en una sección
- Del alta a la tarjeta: lo que se crea en el *core*, en tarjetas, en la app y en fraude cuando nace una cuenta

**Laboratorios**

- Apertura digital: recorre los pasos como clienta y luego, como analista, mira qué validaciones corrieron en cada uno y cuál habría frenado a un impostor
- Nivel de debida diligencia: cambia país, actividad, monto esperado y si es PEP, y mira qué nivel le toca y qué documentos pide

**Prácticas**

- En una hoja de cálculo, calcula lo que gana un depósito a plazo a 30, 90 y 360 días con la tasa publicada por un banco de tu país. Qué observar: cuánto cambia la ganancia con el plazo y con la capitalización (la fórmula está en Finanzas)

**Lo que te llevas:** Conocer al cliente al entrar y mantener su ficha viva es la base del crédito, del fraude y de la prevención de lavado.

### 04. El crédito de punta a punta: de la solicitud a la cobranza

Pedir, evaluar, aprobar, desembolsar, cobrar y recuperar: el proceso completo, los productos y los sistemas que lo sostienen.

- La originación: el cliente pide en la app, el banco ofrece un preaprobado o un comercio vende a crédito
- Evaluar: capacidad de pago, buró de crédito, garantías y la calificación automática (*scoring*), que está a fondo en Gestión de riesgos
- El motor de decisión: lo que aprueba el sistema, el analista y el comité
- Los productos: consumo, hipotecario, comercial, microcrédito y la tarjeta como crédito rotativo
- La tabla de amortización: cuota, capital e intereses (el cálculo está en Finanzas)
- Cobranza por tramos de mora: preventiva, temprana, tardía y judicial, con marcador automático, mensajes y promesas de pago
- Provisiones, castigo y recuperación en una línea cada uno (NIIF 9 y la pérdida esperada están en Gestión de riesgos)

**Laboratorios**

- Embudo de crédito: mueve el puntaje mínimo de aprobación y mira cuántas solicitudes se aprueban, cuántas se pierden y cuántas terminarían en mora
- Tabla de amortización: mueve monto, tasa y plazo, y mira la cuota y la parte de capital e intereses de cada mes
- Matriz de rodamiento: mueve la tasa de pago en cada tramo y mira cómo pasa la cartera de «al día» a «castigada» en doce meses

**Prácticas**

- Arma en una hoja de cálculo la tabla de amortización de un crédito de consumo con la función `PAGO` y compárala con un simulador público de crédito. Qué observar: si coinciden la cuota y el costo total, y qué cargos agrega el simulador

**Lo que te llevas:** Un crédito se decide en un proceso con etapas, dueños, límites escritos y un motor que los aplica igual a todos.

### 05. Contabilidad y regulación: los números del banco y quién los mira

Partida doble con reglas propias, intereses que se devengan cada día, y un regulador que convierte cada regla en un proceso, un dato y un reporte.

- Partida doble en un minuto y el plan de cuentas regulado (los estados financieros en general están en Finanzas)
- El devengo: los intereses se ganan cada día aunque se cobren cada mes
- Del movimiento al asiento: el motor contable que traduce cada operación del *core*, de tarjetas y de pagos
- Indicadores que mira todo el mundo: rentabilidad, eficiencia, morosidad y cobertura
- Por qué se regula a los bancos: el dinero de todos y el riesgo sistémico; capital, liquidez y Basilea en una línea (a fondo en Gestión de riesgos)
- Reportes regulatorios: qué se envía, cada cuánto y de qué sistemas salen los datos
- Lo que el regulador pide a la tecnología: continuidad, proveedores críticos, nube y ciberseguridad
- Protección al consumidor, secreto bancario y datos personales (a fondo en Protección de datos)

**Laboratorios**

- Asientos de un día: deposita, presta, devenga, cobra una comisión de tarjeta y recibe una remesa, y mira cada asiento y cómo cambia el balance
- Del dato al reporte: sigue un indicador regulatorio desde la transacción en el *core* hasta el archivo que recibe el regulador, y encuentra dónde se rompe

**Lo que te llevas:** En un banco el depósito es una deuda y el crédito un activo; y cada regla del regulador termina en un dato que algún sistema tiene que producir.

## Parte 2 · El core y la integración

El libro mayor que no puede fallar, la capa que lo conecta con todo y las APIs que lo abren a terceros.

### 06. El *core* bancario a fondo: el libro mayor que no puede fallar

El sistema que lleva el saldo de cada cuenta y de cada crédito, calcula intereses todos los días, cierra cada noche y no se puede caer.

- Qué hace el *core*: clientes, cuentas, productos, saldos, movimientos y el libro mayor (*ledger*)
- Saldo contable, saldo disponible y retenciones: por qué no son lo mismo
- Parametrización de productos: lanzar una cuenta o un crédito nuevo sin programar
- El cierre del día (*end of day*) y los procesos por lotes (*batch*): intereses, cuotas, comisiones, la fecha contable que avanza y la ventana en la que el banco sigue atendiendo
- *Mainframe* y COBOL: por qué tantos *core* siguen ahí y por qué funcionan
- Alta disponibilidad: réplicas, sitio alterno, tiempo de recuperación (RTO) y pérdida de datos tolerable (RPO)
- Modernizar: *core* nuevo, por módulos, el patrón de la higuera estranguladora (*strangler fig*) y las migraciones famosas que salieron mal
- *Core* en la nube y banca como servicio (BaaS): el *core* que se alquila a otros
- El *core* bancario a fondo está en Core bancario

**Laboratorios**

- Cierre del día: avanza la fecha contable y mira qué procesos corren, en qué orden y con qué dependencias; luego haz fallar uno a mitad de la noche y decide si reanudas o reviertes
- Producto parametrizable: crea una cuenta de ahorro nueva cambiando tasa, comisiones, saldo mínimo y límites, y mira cómo se comporta un mes
- Saldo disponible: la clienta paga con tarjeta, le retienen un monto en un hotel y le llega una transferencia; mira cómo se mueven el saldo contable y el disponible

**Lo que te llevas:** El *core* es la fuente de verdad del saldo: todo lo demás lo consulta y nada lo contradice.

### 07. Integración: *middleware*, bus de servicios, APIs y mensajería

Cómo se hablan el core, los canales, tarjetas, pagos y fraude sin que cada uno tenga que conocer a todos los demás.

- El problema: veinte sistemas que se hablan entre todos son cientos de conexiones
- El *middleware* como central telefónica: traducir formatos y enrutar mensajes
- El bus de servicios empresarial (ESB) y la arquitectura orientada a servicios (SOA)
- APIs REST y microservicios: el banco por piezas pequeñas
- Mensajería y colas: síncrono frente a asíncrono, eventos y lo que pasa cuando el destino no contesta
- Formatos que conviven: ISO 8583, ISO 20022, XML, JSON y archivos planos de lote
- Idempotencia, tiempos de espera y reversos: que un pago no se haga dos veces ni se pierda
- Observabilidad: seguir una transacción por todos los sistemas con un solo identificador
- Las APIs y los canales a fondo están en Banca digital y omnicanal

**Laboratorios**

- Punto a punto o bus: agrega sistemas uno por uno y mira cómo crecen las conexiones en cada modelo
- La transferencia que se repite: manda un pago, corta la respuesta y reintenta con y sin clave de idempotencia; mira cuántas veces se debita la cuenta

**Lo que te llevas:** Los sistemas no se llaman entre todos: se conectan por una capa que traduce, enruta y garantiza que cada mensaje llegue una sola vez.

### 08. *Open banking*: el banco que abre sus puertas por APIs

Con el permiso del cliente, otros pueden leer sus cuentas o iniciar pagos: la pasarela de APIs, el consentimiento y quién responde si algo sale mal.

- La idea: los datos del cliente son del cliente; PSD2 en Europa y Open Finance en Brasil como referencias públicas
- Leer cuentas e iniciar pagos: los dos servicios clásicos, y la banca como plataforma para fintech y aliados
- La pasarela de APIs (*API gateway*): autenticación de terceros, límites de uso, versiones y registro de cada llamada
- El consentimiento: qué permite el cliente, a quién, por cuánto tiempo y cómo lo revoca
- OAuth 2.0 y OpenID Connect en palabras simples: el permiso sin entregar la clave
- Certificados de los terceros, directorio de participantes y TLS mutuo
- Riesgos: APIs expuestas, fraude por terceros y quién responde
- *Open banking* y las APIs a fondo están en Banca digital y omnicanal

**Laboratorios**

- Flujo de consentimiento: conecta la cuenta de la clienta a una app de finanzas personales, sigue el baile de OAuth paso a paso, elige qué compartir y luego revoca el permiso
- Mapa de participantes: arrastra bancos, fintech, agregadores y el regulador, y mira quién puede pedir qué dato y con qué certificado

**Prácticas**

- Abre en un visor de OpenAPI la especificación pública de las APIs de Open Finance Brasil y busca el recurso de consentimientos. Qué observar: qué datos se piden, qué permisos existen y cómo se expresa la fecha de vencimiento

**Lo que te llevas:** El dato se comparte solo por una API controlada y con consentimiento explícito, revocable y registrado.

## Parte 3 · Los canales electrónicos

Las puertas por donde el cliente llega al banco sin pasar por la oficina: app, web, empresas, voz, mensajería, agentes y la red de datos móviles más sencilla.

### 09. Banca en línea y app: la sucursal en el bolsillo

Cómo está hecha la banca por internet y por celular, cómo prueba el banco que quien entra es la clienta y cómo le avisa de cada movimiento.

- Del mostrador al celular: la historia de los canales y lo que cuesta atender una operación en cada uno
- La arquitectura: la app y la web, la capa de canales y el *backend* para el *frontend* (BFF) sobre los servicios del banco
- Autenticación fuerte: algo que sabes, algo que tienes y algo que eres; claves de un solo uso, aprobación por notificación y llaves de acceso (*passkeys*)
- Biometría del celular: huella y rostro, y por qué el banco nunca recibe tu cara
- Sesiones, tokens y el dispositivo de confianza: por qué la app pide el rostro solo a veces
- El enrolamiento del celular: vincular el dispositivo, cambiar de teléfono y el robo de SIM (*SIM swap*)
- Notificaciones: push, SMS y correo; cuáles son de seguridad, cuáles transaccionales y cuáles de venta
- Disponibilidad y versiones: el banco que no puede cerrar los domingos, ventanas de mantenimiento y apps viejas que siguen en la calle
- La banca en línea y la app a fondo están en Banca digital y omnicanal

**Laboratorios**

- Autenticación: pide un saldo, una transferencia a un tercero nuevo y un cambio de clave, desde un celular conocido y desde uno nuevo, y mira qué factor exige cada caso
- Una pantalla, cinco llamadas: abre el inicio de la app y mira qué servicios consulta el BFF, en qué orden, y qué ve la clienta si uno no contesta
- Cambio de teléfono: la clienta estrena celular; recorre el reenrolamiento y luego intenta lo mismo como un estafador que duplicó su SIM

**Lo que te llevas:** La misma identidad en todos los canales y más pruebas cuanto más riesgosa es la operación: la seguridad se ajusta al riesgo, no a la pantalla.

### 10. Banca para empresas: *cash management* y pagos masivos

La empresa no paga de a una: nóminas, proveedores y cobranzas por archivo o por conexión directa, con varias firmas y sin errores.

- Qué necesita una tesorería: ver el saldo de todas sus cuentas, pagar, cobrar y conciliar (*cash management*)
- Usuarios, perfiles y límites: quién carga, quién aprueba y hasta cuánto
- Firmas múltiples y esquemas de aprobación: «A y B», «dos de tres» y por monto
- Carga de archivos de nómina y pagos masivos: formatos, validaciones, rechazos parciales y el archivo de respuesta
- Conexión host a host: el ERP de la empresa habla directo con el banco por SFTP, APIs o SWIFT para empresas
- Cobranza para empresas: recaudo, domiciliación, referencias y el archivo de conciliación
- Estados de cuenta electrónicos y los mensajes camt.053 de ISO 20022
- Fraude en empresas: el correo falso del proveedor que cambió de cuenta (*business email compromise*)

**Laboratorios**

- Nómina de 500 empleados: carga un archivo con errores a propósito, mira qué rechaza el banco y por qué, y aprueba el lote con dos firmas
- Esquema de firmas: arma la matriz de aprobación de una empresa por monto y por tipo de pago, y prueba diez pagos contra ella

**Prácticas**

- Abre en un editor de texto un estado de cuenta camt.053 de ejemplo publicado en iso20022.org y ubica cada movimiento con su referencia. Qué observar: qué datos permiten a la empresa conciliar sin abrir el portal del banco

**Lo que te llevas:** En banca para empresas el canal es un proceso: cargar, validar, aprobar con varias firmas y conciliar, todo con rastro.

### 11. Voz, mensajería, agentes y omnicanalidad

El banco que contesta el teléfono, escribe por WhatsApp, atiende en la bodega de la esquina y funciona en un celular sin datos, con una sola historia del cliente.

- Banca telefónica: la respuesta de voz interactiva (IVR), el menú, el reconocimiento de voz y el paso a un agente humano
- Autenticar por teléfono: preguntas, claves de un solo uso, biometría de voz y sus límites ante las voces clonadas
- Mensajería y asistentes: WhatsApp y otras apps de mensajes como canal, qué se puede hacer y qué no (construir el bot está en Chatbots empresariales)
- Corresponsales no bancarios y agentes: el banco en la farmacia o la bodega, el terminal del agente, sus límites y su liquidez
- USSD y SMS donde no hay datos: los menús de `*123#`, la banca móvil de los celulares básicos y las billeteras móviles
- Omnicanalidad: empezar en la app y terminar en la oficina sin repetir nada; la historia única del cliente y el centro de contacto
- Qué operación conviene en cada canal: costo, riesgo y alcance (el cajero automático tiene su capítulo en la parte 4)
- La omnicanalidad a fondo está en Banca digital y omnicanal, y el centro de contacto, en Cómo funciona un call center

**Laboratorios**

- Menú IVR: diseña el árbol de opciones de la banca telefónica y mira cuántos pasos tarda la clienta en bloquear una tarjeta robada; luego acórtalo
- Sesión USSD: recorre un menú `*123#` en un celular básico simulado, consulta el saldo y envía dinero, y mira qué viaja por la red del operador en cada paso
- Costo y riesgo por canal: mueve la mezcla de operaciones entre oficina, agente, app, IVR y mensajería, y mira el costo total y el fraude esperado del mes

**Lo que te llevas:** Cada operación en el canal más barato que sea seguro para ella, con la misma identidad y la misma historia del cliente en todos.

## Parte 4 · Tarjetas, cajeros y puntos de venta

Los dos segundos entre acercar la tarjeta y ver «aprobada»: quién participa, qué mensajes viajan y por qué redes.

### 12. Tarjetas y redes de tarjetas: emisor, adquirente, procesador y red

El modelo de cuatro partes, quién cobra qué y lo que pasa con una compra desde que se autoriza hasta que el comercio recibe su dinero.

- El modelo de cuatro partes: tarjetahabiente, comercio, adquirente y emisor, con la red en el medio (Visa y Mastercard como ejemplos del mercado)
- El modelo de tres partes y las redes locales de débito
- El procesador: quien opera la tecnología por cuenta del emisor o del adquirente
- Débito, crédito y prepago: de dónde sale el dinero en cada una
- El número de la tarjeta: BIN o IIN, el dígito verificador de Luhn y cómo la red sabe a quién preguntar
- Autorización, compensación y liquidación: decir que sí en línea y mover el dinero después, en lote
- Quién cobra qué: tasa de descuento, intercambio y comisión de la red
- Contracargos y disputas: cuando la clienta desconoce una compra
- La emisión y el procesamiento de tarjetas a fondo están en Procesadores de tarjetas

**Laboratorios**

- Sigue la compra: la clienta paga el supermercado; mira el mensaje ir del terminal al adquirente, a la red y al emisor, y volver con la respuesta, y luego el archivo de compensación del día siguiente
- ¿Quién se queda con qué?: mueve el monto, la tasa de descuento y el intercambio, y mira cuánto reciben el comercio, el adquirente, la red y el emisor
- Luhn y BIN: escribe un número de tarjeta, mira si el dígito verificador cuadra y a qué emisor ficticio lo enruta la red

**Lo que te llevas:** Autorizar es decir «sí» en tiempo real; cobrar y repartir el dinero pasa después, en lote, y cada parte cobra su tajada.

### 13. ISO 8583: el mensaje de la autorización

El idioma en que se hablan terminales, adquirentes, redes y emisores desde hace cuarenta años, visto campo por campo.

- La analogía del formulario con casillas numeradas: solo se envían las que se llenaron
- El tipo de mensaje (MTI): versión, clase, función y origen; 0100, 0110, 0200, 0400 y 0800
- El mapa de bits (*bitmap*): primario y secundario, y cómo dice qué campos vienen
- Los campos que importan: número de tarjeta, código de proceso, monto, fecha, número de traza (STAN), modo de entrada, código de respuesta y datos del chip
- Campos fijos y variables, y los dialectos de cada red y cada procesador
- El flujo de la autorización y el código de respuesta: aprobada, fondos insuficientes, tarjeta retenida, llame al emisor
- Reversos, avisos y mensajes de red: qué pasa cuando la respuesta no llega
- La migración de las tarjetas a ISO 20022: qué cambia y por qué va lenta
- La autorización e ISO 8583 a fondo están en Procesadores de tarjetas

**Laboratorios**

- Arma el mensaje: elige el MTI, llena los campos de una compra y mira cómo se construye el mapa de bits y el mensaje en hexadecimal
- Decodifica: pega un mensaje ISO 8583 de ejemplo y mira cada campo resaltado con su nombre y su valor
- La respuesta que no llegó: corta la conexión después de la autorización y mira cómo el terminal manda el reverso y qué pasaría sin él

**Prácticas**

- Instala una biblioteca de código abierto de ISO 8583 en Python, arma una solicitud 0100 con datos de prueba y decodifícala de vuelta. Qué observar: cómo cambia el mapa de bits al quitar o agregar un campo

**Lo que te llevas:** Un mensaje de tarjeta es un formulario con casillas numeradas: quien sabe leer el MTI, el mapa de bits y el código de respuesta sabe por qué se aprobó o se rechazó una compra.

### 14. Redes de cajeros automáticos

El cajero por dentro, cómo lo maneja el banco a distancia, cómo se conecta con otros bancos y cómo se defiende de quien lo quiere vaciar.

- El cajero por dentro: computador, dispensador, casetes, lector de tarjeta, teclado cifrado (EPP), impresora y bóveda
- CEN/XFS: la capa estándar que permite que el software hable con el *hardware* de cualquier fabricante
- Cajeros «tontos» manejados desde el centro: los protocolos NDC y DDC, estados, pantallas y mensajes de transacción
- El *switch* de cajeros: recibe la solicitud, decide si es on-us o de otro banco y la enruta
- Redes interbancarias de cajeros: retirar en el cajero de otro banco y la comisión de interconexión
- Gestión del efectivo: pronóstico de demanda, carga de casetes, transporte de valores y cuadre
- Ataques físicos y lógicos: *skimming*, *shimming*, atrapadores de efectivo, *black box* y *jackpotting*, y las defensas
- Monitoreo del parque: disponibilidad, fallas, alertas y la visita del técnico
- El cajero a fondo está en Cajeros automáticos

**Laboratorios**

- Cajero simulado: inserta la tarjeta, teclea el PIN y pide un retiro, y mira cada estado NDC, la pantalla que corresponde y el mensaje que viaja al centro
- Retiro en otro banco: la clienta retira en un cajero ajeno; mira el camino por el *switch* y la red interbancaria, y quién cobra la comisión
- Carga del cajero: mueve el pronóstico de retiros y la frecuencia de carga, y mira cuántos días se queda sin efectivo y cuánto dinero queda inmovilizado

**Lo que te llevas:** El cajero es una terminal manejada desde el centro: la decisión, el dinero y las claves se controlan lejos de la máquina.

### 15. Puntos de venta: terminales y redes

El terminal del comercio, cómo lee el chip, la banda o el teléfono, cómo se administra a distancia y por qué camino llega al adquirente.

- El terminal (POS) por dentro: lector, teclado de PIN, módulo seguro y comunicaciones
- Chip, banda y sin contacto: por qué la banda se copia y el chip no
- EMV y el *kernel*: el diálogo entre la tarjeta y el terminal, verificación del tarjetahabiente (CVM) y decisión en línea o fuera de línea
- Sin contacto y billeteras del teléfono: NFC, límites sin PIN y tokens
- SoftPOS y *Tap to Phone*: el teléfono del comercio como terminal
- La gestión de terminales (TMS): carga de aplicaciones, parámetros, claves y actualizaciones a distancia
- Comunicaciones del POS: telefonía, Ethernet, wifi, datos móviles y la red privada del adquirente
- La red del adquirente, los agregadores de pago y los facilitadores para pequeños comercios
- Los puntos de venta a fondo están en Puntos de venta

**Laboratorios**

- La compra con chip: inserta, acerca o desliza la tarjeta y mira el diálogo EMV paso a paso, el método de verificación elegido y si el terminal decide en línea
- Clonar la banda: copia los datos de una banda y de un chip simulados e intenta reutilizarlos; mira por qué el criptograma del chip lo impide

**Prácticas**

- Con un decodificador TLV de EMV de código abierto, decodifica los datos de chip de una transacción de ejemplo publicada en una guía pública. Qué observar: dónde están el monto, la moneda, el contador de transacciones y el criptograma

**Lo que te llevas:** El chip firma cada compra con un número que no se repite: por eso la seguridad del POS vive en la tarjeta y en las claves, no en el aparato.

### 16. Pasarelas de pago y comercio electrónico

Comprar sin tarjeta presente: la pasarela, el procesador, la autenticación del tarjetahabiente, los tokens y la conciliación del comercio.

- Pasarela, procesador, proveedor de servicios de pago (PSP) y adquirente: quién es quién en una compra en línea
- Tarjeta no presente: por qué es más riesgosa y quién paga el fraude
- El formulario de pago: página alojada, campos incrustados y el alcance de PCI que cada uno trae
- 3-D Secure 2: autenticación sin fricción, desafío y el cambio de responsabilidad
- Tokenización: el token del comercio, el token de la red y el del teléfono
- Pagos recurrentes, tarjeta guardada y actualización automática de tarjetas vencidas
- Conciliación del comercio: lo que vendió, lo que le autorizaron y lo que le depositaron
- Otros medios en la misma pasarela: transferencias, QR, billeteras y compra ahora, paga después
- El comercio electrónico a fondo está en Pasarelas de pago

**Laboratorios**

- La compra en línea: la clienta compra en una tienda; mira la pasarela, el 3-D Secure, la red y el emisor, y prueba un caso sin fricción y uno con desafío
- Tokens: guarda la tarjeta en la tienda y mira qué número queda en cada sistema; luego roba la base de la tienda y mira qué sirve al ladrón

**Prácticas**

- Abre una cuenta de prueba (*sandbox*) en una pasarela pública y paga con sus tarjetas de prueba: una aprobada, una rechazada y una que pide 3-D Secure. Qué observar: los códigos de respuesta, el token que devuelve y el aviso (*webhook*) que llega al comercio

**Lo que te llevas:** En línea no hay chip que firme: la seguridad la ponen la autenticación del cliente, los tokens y la regla de quién paga el fraude.

## Parte 5 · Redes bancarias y transferencias

Por dónde viaja el dinero entre bancos y entre países: las redes, los switches, los rieles locales, la banca corresponsal y las remesas.

### 17. Redes bancarias y *switches*: la tubería entre bancos

El switch transaccional, cómo se conecta el banco con las redes de tarjetas, con otros bancos y con el banco central, y cómo se mantiene en pie cuando algo se cae.

- La analogía de la central de correos: recibir, clasificar y enviar cada mensaje al destino correcto
- El *switch* transaccional: enrutamiento por BIN o por banco, traducción de formatos y control de tiempos
- Interconexión: redes de tarjetas, *switch* nacional, cámara de compensación, banco central y SWIFT
- Redes privadas y enlaces: circuitos dedicados, MPLS y VPN, con doble proveedor (la red por dentro está en Redes de computadoras)
- Gestión de claves entre participantes: la clave de zona y por qué cada salto vuelve a cifrar
- Disponibilidad y contingencia: activo-activo, centros de datos alternos, procesamiento por delegación (*stand-in*) y pruebas de conmutación
- Monitoreo en tiempo real: transacciones por segundo, tasa de aprobación, tiempo de respuesta y alertas
- El *switch* a fondo está en Switch transaccional y pagos inmediatos

**Laboratorios**

- Enrutador: manda veinte transacciones con distintos BIN y bancos destino, y mira a qué red va cada una y qué hace el *switch* con las que no tienen ruta
- Se cae un enlace: corta el enlace principal o el centro de datos y mira la conmutación, el *stand-in* del emisor y las transacciones que se pierden en el camino

**Lo que te llevas:** Entre bancos todo pasa por un *switch* y por enlaces duplicados: la red bancaria se diseña para que ningún punto, al fallar, detenga los pagos.

### 18. Pagos locales: cámaras, LBTR y pagos inmediatos

Cómo viaja una transferencia dentro del país: compensación en lote, liquidación bruta en tiempo real y pagos inmediatos a toda hora con QR.

- Dentro del mismo banco y entre bancos: por qué no es lo mismo
- Compensación y liquidación: anotar quién le debe a quién y después pagar la diferencia
- La cámara de compensación automatizada (ACH): lotes, ventanas y archivos
- La liquidación bruta en tiempo real (LBTR o RTGS) del banco central: pagos grandes, uno por uno y sin vuelta atrás
- Pagos inmediatos: segundos, a toda hora, con alias (teléfono o correo) y directorio central; Pix en Brasil como ejemplo público
- El QR interoperable: el estándar de EMVCo y lo que lleva adentro
- ISO 20022 en lo local: pacs.008, pacs.002 y camt, y los datos que viajan con el pago
- Conciliación: que lo que salió, lo que llegó y lo que dice la contabilidad cuadren (la liquidación de valores contra pago está en Corretaje)
- Los pagos inmediatos a fondo están en Switch transaccional y pagos inmediatos

**Laboratorios**

- Compensación: diez bancos se pagan cien transferencias; mira cuánto se mueve pagando una por una y cuánto con compensación neta, y qué pasa si un banco no tiene fondos
- Transferencia al arrendador: la clienta paga por alias; mira la consulta al directorio, el pacs.008, la respuesta pacs.002 y el saldo de los dos bancos en el banco central
- Elige el riel: el mismo pago por cámara, por LBTR o inmediato; mira tiempo, costo, horario y riesgo

**Prácticas**

- Con Python, decodifica un código QR de pago de ejemplo con formato EMVCo (campos TLV) y arma uno nuevo con otro monto. Qué observar: dónde están el comercio, la moneda y el monto, y cómo el dígito de control (CRC) detecta un cambio

**Lo que te llevas:** Un pago es un mensaje más una liquidación; los pagos inmediatos solo cambian la velocidad, no la necesidad de que ambos coincidan.

### 19. Transferencias internacionales: corresponsales y SWIFT

Por qué pagarle a una universidad de otro país pasa por varios bancos, cuánto cuesta, cuánto tarda y qué mensajes viajan.

- La banca corresponsal: ningún banco tiene cuenta en todos los demás
- Cuentas nostro y vostro: «nuestra cuenta en su banco» y «su cuenta en nuestro banco»
- SWIFT: la red de mensajería, el BIC y el IBAN (SWIFT mueve mensajes, no dinero)
- Los mensajes: MT103 y MT202 COV, y sus equivalentes MX (pacs.008 y pacs.009)
- La migración a ISO 20022: datos estructurados, direcciones completas y qué ganan cumplimiento y conciliación
- SWIFT gpi: rastrear el pago como un paquete y saber quién cobró cuánto
- El cambio de divisas: la tasa, el margen y quién la aplica (las divisas como instrumento están en Inversiones)
- Por qué tarda y cuánto cuesta: horarios, controles de sanciones, comisiones OUR, SHA y BEN, y el reclamo de la plata que no llegó

**Laboratorios**

- La cadena de corresponsales: arma la ruta del pago de la clienta a la universidad, elige OUR, SHA o BEN y mira cuánto descuenta cada banco y cuánto llega
- Del MT103 al pacs.008: mira el mismo pago en los dos formatos, campo contra campo, y descubre qué datos se perdían en el viejo

**Prácticas**

- Descarga de iso20022.org el esquema público de pacs.008 y valida contra él un mensaje de ejemplo con `xmllint` o Python; luego rómpelo a propósito. Qué observar: qué campos son obligatorios y qué error da el validador
- Valida en una hoja de cálculo o en Python los dígitos de control de un IBAN de ejemplo publicado. Qué observar: cómo un solo dígito cambiado hace fallar la cuenta antes de enviar el pago

**Lo que te llevas:** Un pago internacional es una cadena de cuentas entre bancos y de mensajes entre ellos: cada eslabón agrega tiempo, costo y un control.

### 20. Redes de remesas: el dinero que manda la familia

Cómo llega la remesa del hermano de la clienta: operadores, corredores, agentes, formas de pago, costos y cumplimiento.

- Por qué importan: para muchos países de la región, las remesas pesan más que la inversión extranjera
- Los operadores de transferencia de dinero (MTO) y sus redes: agentes de envío y agentes de pago
- El corredor: un par de países con su demanda, sus competidores y sus precios
- Cómo se mueve el dinero de verdad: prefondeo, liquidación neta entre operador y pagador, y cambio de divisas
- Pago en efectivo, a cuenta y a billetera: lo que cambia para el que recibe
- El costo: comisión más margen cambiario, y la meta del 3 % de los Objetivos de Desarrollo Sostenible de la ONU
- Cumplimiento: KYC del que envía y del que recibe, límites, listas y fraccionamiento
- Remesas con criptoactivos y monedas estables: la promesa, los riesgos de volatilidad, custodia, fraude y lavado

**Laboratorios**

- La remesa del hermano: elige operador, forma de pago y moneda, y mira cuánto paga él, cuánto recibe la clienta y en cuánto tiempo
- Compara corredores: mueve monto, comisión y margen cambiario de cinco operadores ficticios y mira cuál está debajo del 3 %

**Prácticas**

- Busca en la base pública Remittance Prices Worldwide del Banco Mundial el corredor desde un país emisor hacia el tuyo para 200 dólares. Qué observar: cuánto del costo es comisión y cuánto margen cambiario, y qué tipo de operador es más barato

**Lo que te llevas:** El precio real de una remesa es la comisión más el margen cambiario: comparar solo la comisión engaña.

## Parte 6 · Seguridad, fraude y cumplimiento

Cómo se protegen las claves y el dinero, qué estándares hay que cumplir y cómo se atrapa al que engaña o lava.

### 21. Criptografía aplicada a la banca: HSM, PIN y claves

Dónde vive cada clave, cómo viaja el PIN sin que nadie lo vea y cómo el chip demuestra que es auténtico (la matemática está en Criptografía).

- La analogía de la caja fuerte con dos llaves: control dual y conocimiento dividido
- El módulo de seguridad de *hardware* (HSM): donde las claves nacen, viven y nunca salen en claro
- El bloque de PIN: formatos ISO 0 y 4, cifrado en el teclado y traducido en cada salto
- La jerarquía de claves: clave maestra, claves de zona, de terminal y de trabajo
- DUKPT: una clave distinta para cada transacción del terminal
- Bloques de clave TR-31: la clave viaja con su uso escrito y sellado
- Criptogramas EMV ARQC y ARPC: la tarjeta prueba que es ella y el emisor le contesta
- Tokenización y cifrado punto a punto (P2PE): que el número de la tarjeta no exista donde no hace falta

**Laboratorios**

- Bloque de PIN: escribe un PIN y un número de tarjeta, arma el bloque ISO 0, cífralo con una clave de prueba y míralo cambiar de clave en cada salto hasta el emisor
- DUKPT: haz diez compras en un terminal y mira cómo cambia la clave en cada una; luego roba una clave y mira qué otras transacciones puede abrir
- Ceremonia de claves: tres custodios cargan sus componentes en un HSM simulado; quita uno y mira por qué no se puede

**Prácticas**

- Con Python y una biblioteca de criptografía de código abierto, arma un bloque de PIN ISO formato 0 con un PIN y una tarjeta de prueba y cífralo con una clave de prueba. Qué observar: que el mismo PIN con otra tarjeta da otro bloque, y por qué eso importa

**Lo que te llevas:** Las claves se guardan en *hardware*, se reparten entre personas y se usan solo para lo que dicen: el PIN nunca anda en claro.

### 22. Estándares de seguridad: PCI DSS, PCI PIN, PCI PTS, SWIFT CSP e ISO 27001

Qué exige cada estándar, a quién se le aplica y cómo se demuestra que se cumple.

- Por qué la industria se regula a sí misma: el PCI SSC, las redes de tarjetas y SWIFT
- PCI DSS: los doce requisitos para quien guarda, procesa o transmite datos de tarjeta, y la versión 4.0
- El alcance: reducirlo con tokenización, segmentación de red y pasarelas alojadas
- Niveles de comercio y de proveedor: autoevaluación (SAQ) o auditor externo (QSA)
- PCI PIN y PCI PTS: cómo se protege el PIN y qué debe cumplir el aparato que lo recibe
- SWIFT CSP: los controles obligatorios para conectarse a SWIFT y por qué nacieron tras un robo famoso de 2016
- ISO 27001 como sistema de gestión de la seguridad, y cómo convive con los demás (los ataques y la defensa en general están en Seguridad informática)

**Laboratorios**

- ¿A quién le aplica?: arrastra comercios, procesadores, el banco y un proveedor de nube, y mira qué estándar le toca a cada uno y con qué nivel
- Reduce el alcance: mueve la tokenización, la segmentación y la página de pago alojada, y mira cuántos sistemas quedan dentro del alcance de PCI DSS

**Prácticas**

- Descarga de la web del PCI SSC los cuestionarios públicos de autoevaluación (SAQ) y decide cuál le toca a tres comercios: uno con POS, una tienda en línea con página alojada y uno que guarda tarjetas. Qué observar: cuánto cambia el número de requisitos según cómo cobra cada uno

**Lo que te llevas:** Cada estándar protege una parte de la cadena; la mejor forma de cumplir es tener menos datos sensibles que proteger.

### 23. Detección de fraude: la plataforma en tiempo real

Cómo decide el banco en milisegundos si una operación es de la clienta o de un ladrón, y el equilibrio entre frenarlo y molestarla a ella.

- Los tipos: tarjeta presente y no presente, robo de cuenta, ingeniería social, fraude en la solicitud y fraude interno
- La plataforma: recibir el evento, enriquecerlo, puntuarlo y decidir dentro del tiempo de la autorización
- Reglas y modelos: de «más de tres compras en una hora» a la puntuación de riesgo (los modelos por dentro están en Datos e IA)
- Huella del dispositivo, geolocalización y biometría conductual: cómo escribe, toca y se mueve la clienta
- Fraude en transferencias inmediatas: la víctima que autoriza el pago, las cuentas mula y el tiempo para frenar
- Consorcios y listas compartidas entre bancos y redes
- Falsos positivos: el costo de bloquear a una clienta honesta en el supermercado
- Del caso al aprendizaje: investigación, reembolso, etiquetas y reglas nuevas
- El motor antifraude a fondo está en Motores antifraude

**Laboratorios**

- Motor de reglas: escribe tres reglas con sus umbrales sobre un flujo de transacciones simulado y mira qué fraudes atrapan, cuáles se escapan y a cuántos clientes honestos frenan
- Umbral de puntuación: mueve el puntaje de bloqueo y mira fraudes detenidos, clientes molestos y pérdida total; luego agrega la huella del dispositivo y mira cómo cambia la curva
- La estafa del falso empleado: sigue una transferencia inmediata que la clienta hace engañada y decide en qué punto la plataforma podía detenerla

**Prácticas**

- Con Python o una hoja de cálculo, abre un conjunto de datos público de transacciones con fraude etiquetado y prueba dos reglas simples. Qué observar: cuántos fraudes atrapa cada regla y cuántas transacciones honestas marca por cada fraude

**Lo que te llevas:** Cada regla de fraude se mide por lo que detiene y por lo que molesta, y se decide dentro de los milisegundos que dura la autorización.

### 24. Prevención de lavado y sanciones: la tecnología del cumplimiento

Cómo se intenta lavar dinero a través de un banco, qué sistemas lo vigilan y cómo se filtra cada pago contra las listas de sanciones antes de salir.

- Las tres etapas: colocación, estratificación e integración
- Las señales típicas: depósitos fraccionados, movimientos que no cuadran con el perfil, triangulaciones y cuentas mula
- Monitoreo transaccional: escenarios, umbrales, perfiles y alertas, y la diferencia con el motor de fraude
- Filtrado de listas en pagos y transferencias: revisar antes de pagar, coincidencias aproximadas y homónimos
- El caso y el reporte: investigar, documentar y enviar el reporte de operación sospechosa (ROS)
- La regla de viaje (*travel rule*): los datos del ordenante y del beneficiario que acompañan al pago
- El GAFI (Grupo de Acción Financiera) como referencia internacional y lo que le pasa a un banco que falla: multas y corresponsales que cortan
- La prevención de lavado a fondo está en Prevención de lavado y sanciones

**Laboratorios**

- Fraccionamiento: mira los depósitos de diez clientes durante un mes y encuentra a quien parte sus depósitos para no llegar al umbral
- Filtro de sanciones: ajusta la tolerancia de la coincidencia aproximada y mira cuántos pagos se detienen, cuántos homónimos molestan y cuál sancionado se escapa

**Prácticas**

- Busca en la lista pública de sanciones de la OFAC un nombre común y mira cuántas coincidencias aparecen; repite moviendo el puntaje mínimo de coincidencia. Qué observar: por qué filtrar listas exige más que comparar nombres y qué datos ayudan a descartar homónimos

**Lo que te llevas:** Conocer al cliente, vigilar su comportamiento, filtrar cada pago y reportar lo que no cuadra: el banco es la primera línea contra el lavado.
