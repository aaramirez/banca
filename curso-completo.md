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

---

# El banco por dentro: áreas y mapa de sistemas

*Patricia toca un botón y algo pasa en una docena de sistemas que ella nunca verá. Fidel Ledezma, arquitecto de Banco Ejemplo, dibuja el mapa: quién hace qué en el banco, qué capas tiene la tecnología y por dónde viaja cada uno de sus movimientos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/02-el-banco-por-dentro.html.

Sábado 6 de marzo de 2027. En la caja de Supermercados La Plaza, Patricia inserta su tarjeta de débito, marca el PIN y en un par de segundos el terminal dice **aprobado**: **86,40** dólares. Para ella fue un gesto. Para Banco Ejemplo, ese gesto pasó por un terminal, un adquirente, una red de tarjetas, el sistema de tarjetas, el motor de fraude y el sistema que lleva su saldo, y dejó una anotación que la contabilidad verá esa noche.

**Fidel Ledezma**, arquitecto de sistemas del banco, lo resume así cuando alguien nuevo entra al equipo: «Ninguna operación vive en un solo sistema. Si no sabes por qué capas pasa, no sabes a quién llamar cuando falla». Este capítulo es su mapa. Los siguientes lo recorren sistema por sistema.

## Las áreas de negocio y de soporte

> **Imagínalo así.** Un banco se parece a un aeropuerto. Unas personas atienden al pasajero (mostrador, puerta de embarque), otras mueven aviones y equipajes, y otras cuidan la seguridad y las reglas sin las que nada despegaría. Todas trabajan sobre los mismos vuelos, con distintas pantallas.

Las áreas de **negocio** son las que tratan con clientes o mueven dinero para ganarlo:

| Área | Qué hace |
|---|---|
| Banca de personas | Cuentas, ahorro, créditos de consumo e hipotecas, tarjetas |
| Banca de empresas | Cuentas, cobros, pagos masivos como la nómina, crédito comercial |
| Tesorería | Administra el efectivo del banco, invierte, compra y vende divisas (en Banco Ejemplo, Nieves Landaeta) |
| Medios de pago | Tarjetas, cajeros, puntos de venta, transferencias |

Las áreas de **soporte** hacen posible las otras: **operaciones** (ejecuta, concilia y corrige lo que las máquinas no resuelven solas), **tecnología** (sistemas, redes y seguridad), **riesgo** (cuánto puede perder el banco y de qué; en Banco Ejemplo, Fausto Arismendi), **cumplimiento** (que se respeten las leyes; Ramona Iturbe), finanzas y contabilidad, personas, legal y auditoría interna.

## Oficina de frente, de medio y de fondo

En los bancos se habla mucho de tres «oficinas», que no son lugares sino distancias al cliente:

- **Oficina de frente** (**front office**): vende y atiende. La cajera de la oficina, el ejecutivo comercial, el agente del centro de contacto, la app.
- **Oficina de medio** (**middle office**): valida y controla antes o después de decidir. Analistas de crédito, riesgo, cumplimiento.
- **Oficina de fondo** (**back office**): hace que lo prometido ocurra de verdad. Operaciones, conciliaciones, contabilidad, liquidación de pagos.

*Diagrama: **El mismo crédito visto desde las tres oficinas.** Patricia pide un crédito en la app (frente); el motor de decisión y, si hace falta, un analista revisan capacidad de pago y listas (medio); operaciones desembolsa, el **core** (*core banking system*, el sistema central que lleva las cuentas y los saldos) anota la deuda y la contabilidad registra el asiento (fondo). Las flechas de vuelta son lo que Patricia ve: la respuesta y el dinero en su cuenta.* ([ver el diagrama](https://aaramirez.github.io/banca/02-el-banco-por-dentro.html#02-diagrama-1))

## El mapa de sistemas en capas

Fidel dibuja el banco como un edificio de capas. Cada capa solo debería hablar con la de arriba y la de abajo, para que cambiar una no obligue a reescribir las demás.

*Diagrama: **El mapa de Banco Ejemplo.** Arriba, los **canales** por donde entran las órdenes. Debajo, la **integración**, que las traduce y reparte. En el medio, el **core** y los sistemas que deciden: tarjetas, pagos, fraude y cumplimiento. Abajo, **contabilidad y datos**, donde todo termina registrado. A la derecha, lo que está fuera del banco: redes de tarjetas, cámara, banco central, SWIFT y remesadoras.* ([ver el diagrama](https://aaramirez.github.io/banca/02-el-banco-por-dentro.html#02-diagrama-2))

- **Canales** (*channels*): la app y la banca por internet, la banca para empresas, las oficinas (40), los cajeros propios (220), el centro de contacto **Contacto Uno** y los mensajes. La app tiene unos 480 000 usuarios activos.
- **Integración** (*middleware*): la central que conecta canales con sistemas. Traduce formatos, enruta mensajes y cuida que un pago no se haga dos veces. Vive en [Integración](https://aaramirez.github.io/banca/07-integracion.html).
- **Core bancario**: el libro mayor. Sabe quién es cada cliente, cuánto tiene cada cuenta y cuánto debe cada crédito. El de Banco Ejemplo se compró a un proveedor en 2006 y corre en servidores propios, con un **sitio alterno** para continuar si el principal cae. Vive en [El core bancario](https://aaramirez.github.io/banca/06-core-bancario.html).
- **Sistema de tarjetas** (*card management system*): emite las tarjetas, guarda sus límites y aprueba o rechaza cada compra. En Banco Ejemplo lo opera **Procesadora Ejemplo**.
- **Sistema de pagos**: conecta con las transferencias locales, la cámara de compensación, el pago inmediato y SWIFT.
- **Antifraude** (*fraud engine*): puntúa cada operación en tiempo real; tiene **50 milisegundos** dentro de una autorización.
- **Cumplimiento**: identifica clientes, revisa listas de sanciones y vigila patrones de lavado.
- **Originación de crédito** (*loan origination*): recibe solicitudes y aplica las reglas de decisión.
- **Contabilidad** (*general ledger*, libro mayor contable): convierte cada operación en un asiento.
- **Datos** (*data warehouse*, almacén de datos): junta la historia de todo para reportes, riesgo y analítica.

Aquí hay una idea que ahorra muchas discusiones: el saldo de una cuenta tiene **un solo dueño**, el core. Los demás sistemas lo consultan. El límite de la tarjeta de crédito, en cambio, lo lleva el sistema de tarjetas, y el core recibe los movimientos después. Si dos sistemas guardaran el mismo número, tarde o temprano no coincidirían.

> **Laboratorio interactivo: El mapa de sistemas**
>
> Toca cada sistema para ver quién lo usa, qué recibe y a quién le entrega. Luego pulsa «Apagar este sistema» y mira qué operaciones de Patricia dejan de funcionar y cuáles siguen a medias.
>
> Simulado y simplificado: supone que cada operación necesita cada sistema de su ruta.
>
> Se usa en la página: https://aaramirez.github.io/banca/02-el-banco-por-dentro.html#02-lab-1

## Lo que se construye, lo que se compra y lo que se contrata

Casi ningún banco escribe todo su software. Hay tres opciones, y la respuesta de Banco Ejemplo cambia según el sistema:

| Opción | Qué significa | Ejemplo en Banco Ejemplo | Ventaja y costo |
|---|---|---|---|
| Construir (*build*) | Lo escribe el equipo propio | Partes de la app y de la integración | Se adapta a la medida, pero hay que mantenerlo |
| Comprar (*buy*) | Se licencia a un proveedor y se instala | El core | Rápido y probado, pero con dependencia del proveedor |
| Contratar el servicio (*outsourcing*) | Otra empresa lo opera | Las tarjetas con Procesadora Ejemplo; la atención con Contacto Uno | Menos inversión, pero la responsabilidad ante el regulador sigue siendo del banco |

La última fila es la clave. El banco puede contratar el trabajo, pero **no puede contratar la responsabilidad**: si el procesador falla, quien responde ante el cliente y ante el supervisor es el banco. Por eso hay contratos con niveles de servicio, auditorías y planes de salida. En el mercado hay plataformas de core, de fraude y de procesamiento de tarjetas de muchos proveedores; el curso no recomienda ninguna.

## Las conexiones hacia afuera

Un banco solo no sirve: el dinero tiene que poder salir y entrar.

- **Redes de tarjetas**: Visa y Mastercard como ejemplos del mercado. Conectan comercios de cualquier país con el banco que emitió la tarjeta.
- **Red Enlace**: la red interbancaria y **switch** (conmutador de mensajes) nacional de cajeros y débito del país del curso.
- **Cámara de compensación** (**ACH**, *Automated Clearing House*): procesa lotes de transferencias, como pagos de sueldos hacia otros bancos, y salda el neto.
- **LBTR** (liquidación bruta en tiempo real; en inglés **RTGS**, *Real-Time Gross Settlement*): el sistema del banco central para pagos grandes, uno por uno y de forma definitiva.
- **PagoAhora**: el sistema de pagos inmediatos del banco central, a toda hora, con alias por número de celular.
- **SWIFT** (*Society for Worldwide Interbank Financial Telecommunication*): la red de mensajes entre bancos del mundo. No mueve el dinero, lleva las instrucciones. Banco Ejemplo se identifica con su código **BIC** (*Business Identifier Code*) `BCEJZZ2X`, ficticio.
- **Remesadoras**, como **Envíos Puente**: cobran en un país y entregan en otro.

*Diagrama: **El banco y sus puertas al mundo.** Banco Ejemplo en el centro. A cada lado, sus conexiones: redes de tarjetas, Red Enlace, la cámara, el LBTR y PagoAhora, SWIFT y las remesadoras. Banco Austral es otro banco de la región: se llega a él por cualquiera de estas vías según el tipo de pago.* ([ver el diagrama](https://aaramirez.github.io/banca/02-el-banco-por-dentro.html#02-diagrama-3))

Cada conexión tiene su idioma. Las tarjetas suelen hablar **ISO 8583** y los pagos modernos **ISO 20022**, dos estándares que el curso desarrolla más adelante en [El mensaje ISO 8583](https://aaramirez.github.io/banca/13-iso-8583.html) y [Transferencias internacionales](https://aaramirez.github.io/banca/19-transferencias-internacionales.html).

## En línea y en lote

Algunas cosas pasan **en línea** (*online*): el cliente espera la respuesta, así que tiene que llegar en segundos o menos. Otras pasan **en lote** (*batch*): se juntan y se procesan en bloque, casi siempre de noche.

| En línea (milisegundos a segundos) | En lote (horas) |
|---|---|
| Aprobar la compra del supermercado | Calcular los intereses del día |
| Retirar en un cajero | Cobrar comisiones y cuotas |
| Puntuar el fraude en 50 ms | Enviar los extractos |
| Pagar el arriendo por PagoAhora | Conciliar con redes y cámara |

La noche tiene nombre: **cierre del día** (*end of day*). En Banco Ejemplo corre de **23:30 a 03:30**. Mientras corre, el banco sigue atendiendo; por ejemplo, el sistema de tarjetas puede aprobar compras con un saldo de respaldo que recibió antes, con límites, y ponerse al día después. El [capítulo del core](https://aaramirez.github.io/banca/06-core-bancario.html) lo cuenta por dentro.

*Diagrama: **Un día en línea y en lote.** Las 24 horas en una línea. De día llegan operaciones en línea a toda hora, con un pico de 350 transacciones de tarjeta por segundo un viernes de quincena a las 19:00. De 23:30 a 03:30 corre el cierre: intereses, comisiones, cuotas, extractos, conciliaciones y el cambio de fecha contable.* ([ver el diagrama](https://aaramirez.github.io/banca/02-el-banco-por-dentro.html#02-diagrama-4))

Para la tecnología hay dos consecuencias. El banco necesita que la respuesta en línea sea rápida y que no se pierda ninguna operación aunque caiga un servidor: el **RPO** (*Recovery Point Objective*, cuántos datos se pueden perder) de Banco Ejemplo es **0**, con réplica síncrona, y su **RTO** (*Recovery Time Objective*, cuánto puede tardar en volver) es **2 horas**.

## Las tres líneas de defensa

Los bancos separan quién hace, quién vigila y quién comprueba. El **modelo de las tres líneas** del Instituto de Auditores Internos, actualizado en 2020, lo describe así:

1. **Primera línea: el negocio y la operación.** Son los dueños del riesgo: quien abre una cuenta comprueba la identidad; quien escribe el código protege los datos.
2. **Segunda línea: riesgo y cumplimiento.** Fijan las reglas y los límites, vigilan y desafían a la primera.
3. **Tercera línea: auditoría interna.** Independiente, revisa que las dos anteriores funcionen y lo informa al directorio.

Antes se hablaba de las tres líneas «de defensa». La actualización de 2020 quitó esas dos palabras: ahora es el modelo de las tres líneas (*Three Lines Model*), porque su función no es solo defender, sino también ayudar a crear valor.

*Diagrama: **Tres líneas, tres preguntas.** Cada columna muestra quién está, qué pregunta se hace y un ejemplo en una cuenta nueva: la primera pregunta «¿lo estoy haciendo bien?», la segunda «¿las reglas y límites alcanzan?» y la tercera «¿de verdad funciona lo que dicen?». Por encima de todas, el directorio; por fuera, el supervisor y los auditores externos.* ([ver el diagrama](https://aaramirez.github.io/banca/02-el-banco-por-dentro.html#02-diagrama-5))

## La clienta del curso y el viaje de su dinero

Patricia Rojas tiene 34 años y es farmacéutica en una sucursal de Farmacias Ejemplo. Abre su cuenta de ahorro desde la app, recibe su sueldo de **1 450** dólares por la nómina que carga su empresa en la banca para empresas y con eso vive su mes.

En los recorridos aparecen dos nombres nuevos: **3-D Secure** (*Three-Domain Secure*, seguro de tres dominios), la comprobación adicional con la que el emisor de la tarjeta confirma que quien compra en línea es el titular, e **IBAN** (*International Bank Account Number*, número internacional de cuenta bancaria), la forma estándar de escribir una cuenta para pagos entre países.

> **Laboratorio interactivo: Ocho operaciones de Patricia**
>
> Elige una operación y avanza paso a paso: se encienden los sistemas en el orden en que intervienen. Antes de avanzar, intenta adivinar el siguiente.
>
> Se usa en la página: https://aaramirez.github.io/banca/02-el-banco-por-dentro.html#02-lab-2

Cada movimiento de Patricia es el hilo de un capítulo. Esta tabla resume por dónde pasa y dónde se cuenta a fondo:

| Lo que hace | Por dónde pasa | Capítulo |
|---|---|---|
| Abre su cuenta desde el celular (4-1-2027) | App, integración, identidad, cumplimiento, maestro de clientes, core, tarjetas, fraude | [3](https://aaramirez.github.io/banca/03-clientes-y-cuentas.html) |
| Recibe el sueldo por nómina | Banca para empresas, integración, fraude, core, contabilidad | [10](https://aaramirez.github.io/banca/10-banca-para-empresas.html) |
| Paga 86,40 en el supermercado | Terminal, adquirente, red internacional de tarjetas, tarjetas, fraude, core | [12](https://aaramirez.github.io/banca/12-tarjetas-y-redes.html), [15](https://aaramirez.github.io/banca/15-puntos-de-venta.html) |
| Retira 100 en un cajero de Banco Austral | Cajero, Red Enlace, tarjetas, fraude, core | [14](https://aaramirez.github.io/banca/14-cajeros-automaticos.html) |
| Compra 129,90 en Hogar Ejemplo | Pasarela Ejemplo con 3-D Secure, adquirente, red de tarjetas, tarjetas, fraude | [16](https://aaramirez.github.io/banca/16-pasarelas-de-pago.html) |
| Recibe 300 euros de su hermano Agustín | Envíos Puente, integración, cumplimiento, core, app | [20](https://aaramirez.github.io/banca/20-remesas.html) |
| Paga 650 de arriendo a Rosendo Cornejo | App, integración, fraude, core, pagos, PagoAhora, Banco Austral | [18](https://aaramirez.github.io/banca/18-pagos-locales.html) |
| Paga 1 200 euros a la Universidad del Mediterráneo | App, integración, cumplimiento, fraude, core, pagos, SWIFT y bancos corresponsales | [19](https://aaramirez.github.io/banca/19-transferencias-internacionales.html) |
| Le roban la cartera (18-4-2027) | Centro de contacto, tarjetas, fraude | [11](https://aaramirez.github.io/banca/11-voz-mensajeria-y-agentes.html) |

### Práctica (en la terminal): Escribe tu propio mapa como datos

Un mapa de sistemas sirve más si se puede preguntar. Con este programa pequeño (solo Python, sin bibliotecas) describes qué sistemas usa cada operación y preguntas qué se cae si apagas uno.

1. Guarda como `mapa.py`:

```
RUTAS = {
    "pagar en el supermercado": ["terminal", "adquirente", "red_internacional", "tarjetas", "fraude", "core"],
    "retirar en cajero de otro banco": ["cajero", "red_enlace", "tarjetas", "fraude", "core"],
    "recibir una remesa": ["remesadora", "integracion", "cumplimiento", "core"],
    "pagar el arriendo": ["app", "integracion", "fraude", "core", "pagos", "pagoahora", "banco_austral"],
    "pagar la universidad": ["app", "integracion", "cumplimiento", "fraude", "core", "pagos", "swift"],
}

def caidas(sistema):
    return [op for op, pasos in RUTAS.items() if sistema in pasos]

for s in ["core", "integracion", "cumplimiento"]:
    print(f"Si se apaga {s}: {caidas(s)}")
```

2. Ejecútalo:

```
# Windows
python mapa.py

# macOS y Linux
python3 mapa.py
```

3. Agrega una operación de tu área y busca el sistema que aparece en más rutas.

**Qué observar:** al apagar `core` caen las cinco operaciones, y al apagar `integracion` caen tres. Los sistemas compartidos son los que exigen más redundancia y los que más se vigilan.

> **Un caso real.** En un banco de la región, el equipo de operaciones recibía reclamos de «el débito no funciona» un sábado. Todos los tableros de cada sistema estaban en verde. El problema estaba entre dos de ellos: la integración respondía, pero con una demora que hacía vencer el tiempo de espera del sistema de tarjetas. La solución no fue un sistema nuevo, sino un identificador de operación que se sigue de punta a punta y un tablero por **viaje del cliente**, no por máquina.

> **En la práctica.** Elige algo que tu área haga todos los días y escribe las capas por las que pasa: qué canal lo origina, quién lo traduce, qué sistema guarda la verdad y qué registro queda. Si no puedes nombrar quién responde en cada capa, ya encontraste una pregunta para tu equipo.

**Lo que te llevas:** ninguna operación vive en un solo sistema: entenderla es saber por qué capas pasa y quién responde en cada una.

### Pruébate

- **¿Qué diferencia hay entre front, middle y back office?**
  Respuesta: El frente atiende y vende, el medio valida y controla, y el fondo ejecuta, concilia y registra.
- **¿Qué sistema tiene la verdad del saldo de la cuenta de ahorro?**
  Respuesta: El core bancario; los demás lo consultan.
- **¿Qué responsabilidad no se puede contratar a un proveedor?**
  Respuesta: La responsabilidad ante el cliente y el supervisor: sigue siendo del banco.
- **¿Cuál es la diferencia entre una operación en línea y una en lote?**
  Respuesta: En la primera el cliente espera la respuesta en segundos; la segunda se junta y se procesa en bloque, muchas veces de noche.
- **¿Qué significa un RPO de 0?**
  Respuesta: Que no se acepta perder ningún dato confirmado: cada operación se replica en el momento.
- **¿Quién forma la tercera línea de defensa y qué hace?**
  Respuesta: La auditoría interna: revisa de forma independiente que el negocio y el control funcionen, y lo informa al directorio.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se arma un BIC, letra por letra?
   Pista: busca «ISO 9362».
2. ¿Qué es la arquitectura orientada a dominios de un banco que propone BIAN?
   Pista: busca «BIAN service landscape».
3. ¿Por qué algunos sistemas responden en menos de un segundo y otros tardan minutos en confirmar?
   Pista: compara una consulta con una escritura que se replica.
4. ¿Qué es una réplica síncrona y por qué se limita a sitios cercanos?
   Pista: busca «latencia réplica síncrona».
5. ¿Qué norma de tu país regula a los proveedores críticos de un banco?
   Pista: busca «tercerización» en el supervisor bancario.

### Para saber más

- [Instituto de Auditores Internos: el modelo de las tres líneas (inglés)](https://www.theiia.org/en/content/position-papers/2020/the-iias-three-lines-model-an-update-of-the-three-lines-of-defense/) · documento
- [BIAN: red de arquitectura de la industria bancaria (inglés)](https://bian.org/) · referencia
- [Comité de Basilea: principios de resiliencia operativa (inglés)](https://www.bis.org/bcbs/publ/d516.htm) · norma sobre seguir operando cuando algo falla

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

---

# El core bancario a fondo: el libro mayor que no puede fallar

*Es la noche del sueldo. Patricia mira su saldo mientras el banco cierra el día. Este capítulo abre el sistema que guarda ese saldo: cómo lo calcula, cómo cierra cada noche, cómo se protege y cómo se cambia sin que el banco deje de atender.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/06-core-bancario.html.

Miércoles 31 de marzo de 2027, último día hábil del mes, 23:50. Farmacias Ejemplo pagó la nómina y los 1 450 dólares de Patricia ya están en su cuenta. Ella abre la app antes de dormir y ve su saldo. En ese mismo momento, en el centro de datos de Banco Ejemplo, el sistema que lo guarda está en plena **corrida de cierre**: calcula intereses de cientos de miles de cuentas, cobra cuotas, cambia la fecha contable y prepara los reportes. Y aun así le muestra un saldo.

Fidel Ledezma, el arquitecto de sistemas del banco, lo explica así: «Si te preguntan cuánto tienes, hay un solo sistema que puede contestar. Todo lo demás le pregunta a él».

> **Imagínalo así.** El *core* es como el registro civil de la plata. La app, el cajero y la oficina son ventanillas: pueden mostrar un dato o pedir un cambio, pero el libro oficial está en un solo lugar. Si las ventanillas anotaran cada una en su propio cuaderno, a la noche habría cuatro saldos distintos y nadie sabría cuál vale.

## Qué hace el core

El **core bancario** (*core banking system*) es el sistema central del banco. Guarda y gobierna cinco cosas:

- **Clientes:** quién es cada persona o empresa (el maestro de clientes del [capítulo 3](https://aaramirez.github.io/banca/03-clientes-y-cuentas.html)).
- **Cuentas:** cada contrato con un saldo, como la de ahorro de Patricia, `21-0045871-3`, o su crédito de consumo.
- **Productos:** las reglas de cada tipo de cuenta o crédito (tasa, comisiones, límites).
- **Saldos y movimientos:** cada entrada y salida, con su fecha, hora y referencia.
- **El libro mayor** (*ledger*): el registro donde los movimientos se anotan en partida doble y del que sale el saldo. En muchos diseños no se borra ni se corrige: un error se compensa con otro movimiento, para que quede la historia.

*Diagrama: **El *core* en el centro.** Arriba, quienes lo consultan y le piden cambios: app, cajeros, oficina, tarjetas y pagos. En medio, sus módulos: clientes, cuentas, productos y saldos, apoyados en el libro mayor. Abajo, a quién le entrega información: contabilidad general, datos y reportes. Los canales nunca guardan el saldo oficial; se lo preguntan.* ([ver el diagrama](https://aaramirez.github.io/banca/06-core-bancario.html#06-diagrama-1))

## Saldo contable, saldo disponible y retenciones

El **saldo contable** (*ledger balance*) es lo que ya está anotado en el libro. El **saldo disponible** (*available balance*) es lo que de verdad puedes gastar ahora. La diferencia son las **retenciones** (*holds*): montos apartados porque ya se comprometieron pero todavía no se cobraron.

Cuando Patricia pagó el supermercado el sábado 6 de marzo, el banco respondió «aprobado» y apartó los 86,40: el disponible bajó al instante. El cargo definitivo llega después, cuando el comercio presenta la operación para cobrarla (**compensación**, *clearing*), y ahí baja el saldo contable. Un hotel o una gasolinera suelen retener más de lo que terminan cobrando, y por unos días la clienta ve que «le falta plata» sin que nadie se la haya quitado. Una transferencia recibida, en cambio, sube los dos saldos casi a la vez.

*Diagrama: **Dos saldos que se separan y se vuelven a juntar.** La línea de arriba es el saldo contable y la de abajo el disponible. La retención del hotel baja solo el disponible; cuando el hotel cobra, baja el contable y se libera lo que sobró. La transferencia sube los dos.* ([ver el diagrama](https://aaramirez.github.io/banca/06-core-bancario.html#06-diagrama-2))

> **Laboratorio interactivo: Saldo disponible: paga, reserva un hotel y recibe plata**
>
> Ejecuta las operaciones en el orden que quieras y mira cómo se mueven el saldo contable y el disponible. Intenta gastar más de lo disponible.
>
> Se usa en la página: https://aaramirez.github.io/banca/06-core-bancario.html#06-lab-3

## Parametrización: productos nuevos sin programar

Lanzar una cuenta «para jóvenes» no debería requerir escribir código. Los *core* modernos (y muchos antiguos) tienen un **motor de productos** (*product factory*): un producto es una ficha de parámetros, como la tasa, la comisión mensual, el saldo mínimo, cuántos retiros son gratis, el límite diario y la fecha de inicio. El sistema lee la ficha y se comporta según ella. Eso se llama **parametrización** (*configuration*).

El cuidado que exige es el de cualquier cambio en producción: cada cambio de parámetro afecta a miles de cuentas de un golpe. Por eso se prueba en un ambiente de pruebas, lo aprueban dos personas y se guarda con fecha de vigencia, para saber qué regla regía en cada día.

*Diagrama: **Una ficha, muchas cuentas.** Los parámetros de la izquierda definen el producto. Cada cuenta abierta con ese producto los hereda. Cambiar la comisión en la ficha cambia el cobro de todas, desde la fecha de vigencia.* ([ver el diagrama](https://aaramirez.github.io/banca/06-core-bancario.html#06-diagrama-3))

> **Laboratorio interactivo: Producto parametrizable: tu propia cuenta de ahorro**
>
> Cambia tasa, comisiones, saldo mínimo y límites, y mira cómo se comporta un mes de movimientos: cuánto gana el cliente, cuánto se le cobra y qué retiros quedan rechazados.
>
> Un mes de ejemplo: empieza con 1 500; el día 1 paga 650 de arriendo, el 6 gasta 86,40, el 10, 15 y 22 retira 100 en cajero, el 18 retira 400 y el 30 recibe 1 450 de sueldo. Cada retiro pasado de los gratis cuesta 1.
>
> Se usa en la página: https://aaramirez.github.io/banca/06-core-bancario.html#06-lab-2

## El cierre del día y los procesos por lotes

El banco atiende a toda hora, pero su contabilidad necesita cortar: hay un día que termina y otro que empieza. El **cierre del día** (*end of day*, EOD) es el conjunto de procesos **por lotes** (*batch*), que trabajan miles de registros de una vez, en orden: aplicar lo pendiente, calcular el interés de cada cuenta y crédito, cobrar cuotas y comisiones, actualizar la mora, mandar los asientos al libro mayor general, extraer datos y abrir el día siguiente.

La **fecha contable** (*posting date* o *accounting date*) es distinta de la del reloj. Un movimiento a las 23:45 puede caer en la fecha contable del día que sigue, porque el corte ya pasó. En Banco Ejemplo el cierre va **de 23:30 a 03:30**. Durante esa **ventana** (*batch window*) el banco sigue atendiendo: responde consultas con la información que tiene y registra las operaciones nuevas en una cola que se aplica al terminar, o usa una copia de saldos que se actualiza. Las tarjetas suelen tener además un modo de respaldo (**autorización por delegación**, *stand-in*) para decidir cuando el *core* no puede.

*Diagrama: **La noche del *core*.** Los pasos corren de izquierda a derecha en la ventana de 23:30 a 03:30. Las flechas son dependencias: no se puede cobrar cuotas sin haber aplicado antes los movimientos, ni mandar asientos sin haber calculado los intereses. Si un paso se detiene, todo lo que depende de él espera.* ([ver el diagrama](https://aaramirez.github.io/banca/06-core-bancario.html#06-diagrama-4))

> **Laboratorio interactivo: Cierre del día: avanza la noche y resuelve la falla**
>
> Avanza paso a paso el cierre de 23:30. Para simplificar, este simulador corre los pasos uno detrás de otro y suma sus tiempos, aunque el devengo, las cuotas y las comisiones podrían ir en paralelo y acortar la noche. Si activas la falla, tendrás que decidir cómo seguir antes de que se acabe la ventana: un **punto de control** (*checkpoint*) es una marca de hasta dónde llegó un paso.
>
> Se usa en la página: https://aaramirez.github.io/banca/06-core-bancario.html#06-lab-1

El cierre se vigila como una línea de producción. Cada paso guarda puntos de control: si falla a la mitad, se reanuda desde el último, sin repetir lo que ya se hizo. Sin eso, volver a correr un cobro podría cobrar dos veces.

### Práctica (en la terminal): Un cierre de día en miniatura con Python

Vas a simular dos cuentas, sus retenciones y el devengo de interés de la noche. Solo necesitas Python 3. Guarda este programa como `cierre.py`:

```
from decimal import Decimal as D, ROUND_HALF_UP

cuentas = {"patricia": {"contable": D("1540.00"), "retenido": D("150.00")},
           "tienda": {"contable": D("9800.00"), "retenido": D("0.00")}}
tasa_anual = D("0.02")

for nombre, c in cuentas.items():
    disponible = c["contable"] - c["retenido"]
    interes = (c["contable"] * tasa_anual / D("360")).quantize(D("0.01"), ROUND_HALF_UP)
    c["contable"] += interes
    print(f"{nombre:9} disponible antes {disponible:>8}  interés {interes:>5}  contable {c['contable']:>8}")
```

Ejecútalo:

```
# Windows
python cierre.py

# macOS y Linux
python3 cierre.py
```

1. Comprueba el interés de una cuenta a mano: saldo × 2 % ÷ 360.
2. Cambia `ROUND_HALF_UP` por `ROUND_DOWN` (impórtalo también) y compara.
3. Ejecuta el cierre dos veces dentro del programa (repite el bucle).

**Qué observar:** el interés se calcula sobre el saldo contable, no sobre el disponible (en tu banco puede ser distinto: es una regla del producto). Redondear para abajo cambia centavos que, por millones de cuentas, suman. Y repetir el bucle paga interés dos veces: por eso el cierre real marca cada cuenta como ya procesada en esa fecha contable.

## Mainframe y COBOL: por qué siguen ahí

Muchos *core* corren en **mainframes** (computadoras grandes, hechas para procesar enormes cantidades de transacciones sin detenerse) y están escritos en **COBOL** (*COmmon Business-Oriented Language*), un lenguaje de 1959 pensado para el negocio, con aritmética decimal exacta. No están ahí por nostalgia: funcionan, procesan el cierre a tiempo y contienen décadas de reglas que el banco aprendió a golpes. El problema es que quedan menos personas que lo conozcan, el cambio es lento y conectarlo con la nube o con la app pide capas intermedias (el [capítulo de integración](https://aaramirez.github.io/banca/07-integracion.html)).

Banco Ejemplo no es el caso más antiguo: compró su *core* a un proveedor en **2006** y lo corre en servidores propios con un sitio alterno. Tiene más de veinte años y ya se habla de cambiarlo.

## Alta disponibilidad: réplicas, sitio alterno, RTO y RPO

La **alta disponibilidad** (*high availability*) es el conjunto de medidas para que el sistema siga funcionando aunque algo falle. La pieza central es la **réplica** (*replication*): una copia de los datos en otra máquina, y para los desastres, en otra ciudad (**sitio alterno** o de recuperación, *disaster recovery site*).

Dos números miden qué tan bueno es el plan:

- **RTO** (*Recovery Time Objective*, tiempo de recuperación objetivo): cuánto puede estar caído el servicio.
- **RPO** (*Recovery Point Objective*, punto de recuperación objetivo): cuánta información se tolera perder, medida en tiempo.

Banco Ejemplo se fija **RTO 2 horas** y **RPO 0**: no se pierde ningún movimiento. Para lograr RPO 0 usa **réplica síncrona** (*synchronous replication*): el *core* no contesta «hecho» hasta que la copia también lo guardó. Es seguro pero cuesta: cada operación espera el viaje de ida y vuelta, así que los dos sitios no pueden estar demasiado lejos. La réplica **asíncrona** no espera, es más rápida y admite distancias largas, pero en una caída se pueden perder los últimos segundos.

*Diagrama: **Principal y alterno.** Con réplica síncrona, el principal escribe, envía la copia y solo confirma cuando el alterno responde. Si el principal cae, el alterno toma su lugar: RPO 0 (nada se perdió) y el RTO es lo que tarde el cambio.* ([ver el diagrama](https://aaramirez.github.io/banca/06-core-bancario.html#06-diagrama-5))

Un plan que no se prueba no existe: los bancos hacen ejercicios de conmutación (*failover*) al sitio alterno y el supervisor pide las evidencias ([capítulo 5](https://aaramirez.github.io/banca/05-contabilidad-y-regulacion.html)).

## Modernizar sin apagar el banco

Cambiar el *core* es como cambiar los motores de un avión en vuelo. Hay tres caminos:

- **Reemplazo total** (*big bang*): se apaga el viejo un fin de semana y se enciende el nuevo. Rápido en teoría, muy riesgoso.
- **Por módulos:** primero los créditos, después las cuentas, con un periodo en que conviven dos sistemas.
- **La higuera estranguladora** (*strangler fig*): se construye lo nuevo alrededor del viejo y, función por función, las peticiones se desvían hacia lo nuevo, hasta que al viejo no le queda nada que hacer. El nombre viene de una planta que crece sobre un árbol y termina reemplazándolo; lo popularizó Martin Fowler para el software.

*Diagrama: **Higuera estranguladora en tres fotos.** Una capa de enrutamiento recibe todas las peticiones. Al principio las manda al *core* viejo; luego desvía algunas funciones al nuevo (en color); al final el viejo se apaga. Si algo va mal, la ruta vuelve atrás sin apagar el banco.* ([ver el diagrama](https://aaramirez.github.io/banca/06-core-bancario.html#06-diagrama-6))

Las migraciones pueden salir mal aunque los datos pasen bien. En abril de 2018, el banco británico TSB movió a sus clientes a una plataforma nueva: según los dos reguladores, la **FCA** (*Financial Conduct Authority*, autoridad de conducta financiera) y la **PRA** (*Prudential Regulation Authority*, autoridad de regulación prudencial), los datos se migraron con éxito, pero la plataforma falló enseguida y afectó la banca en oficinas, por teléfono, en línea y en la app; volver a la normalidad tardó hasta diciembre de ese año. En diciembre de 2022 los reguladores lo multaron con 48,65 millones de libras por fallas de gestión del riesgo operacional y de gobierno, incluida la gestión de su proveedor de tecnología. La lección no es «no cambiar», sino probar con carga real, decidir de antemano cuándo volver atrás y no mezclar el riesgo de todo en una sola noche.

## Core en la nube y banca como servicio

Un *core* puede correr en la nube pública en vez de en los servidores del banco. Hay productos del mercado que se venden así, como **Mambu** o **Thought Machine**, junto a los clásicos como Temenos, Oracle FLEXCUBE o Infosys Finacle, y uno de código abierto, **Apache Fineract**. La nube da capacidad que crece según la demanda, pero trae preguntas de datos, proveedor y salida (el capítulo 5).

La **banca como servicio** (*Banking as a Service*, BaaS) es alquilar las funciones de un banco: una empresa que no es banco ofrece cuentas o tarjetas a sus clientes a través de las **APIs** (*Application Programming Interfaces*, puertas para que un programa pida cosas a otro) de un banco que sí lo es, con su *core* detrás. El banco sigue siendo responsable ante el regulador, y por eso debe conocer al cliente y vigilar lo que la otra empresa hace en su nombre.

El *core* a fondo (su modelo de datos, el libro mayor, el motor de productos, el cierre y las migraciones con todo detalle) está en el curso [Core bancario](https://aaramirez.github.io/core-bancario/temario.html).

> **Un caso real.** Un banco de la región tardaba más de la cuenta en cerrar la noche del sueldo y algunas mañanas los saldos aparecían desactualizados en la app. No era la máquina: un paso de comisiones recorría todas las cuentas una por una, incluidas las cerradas. Reordenar dependencias, correr en paralelo lo que no dependía de nada y guardar puntos de control redujo la ventana y dejó margen para una falla sin amanecer en problemas.

> **En la práctica.** Cuando un cliente diga «la app me muestra un saldo distinto», pregunta cuál de los dos mira (disponible o contable), si hay retenciones pendientes y a qué hora hizo la operación (puede ser la fecha contable siguiente). Si diseñas algo que mueve dinero, define quién es la fuente de verdad del saldo y no guardes una copia tuya.

**Lo que te llevas:** el *core* es la fuente de verdad del saldo: todo lo demás lo consulta y nada lo contradice.

### Pruébate

- **¿Por qué el saldo disponible de Patricia puede ser menor que el contable?**
  Respuesta: Porque hay retenciones: montos ya comprometidos (una autorización con tarjeta, un hotel) que aún no se han cobrado.
- **¿Qué es la fecha contable y por qué un movimiento de las 23:45 puede tener la del día siguiente?**
  Respuesta: Es la fecha con la que el banco lo registra en su contabilidad; si el corte ya pasó, entra en el día siguiente.
- **¿Para qué sirven los puntos de control del cierre?**
  Respuesta: Para reanudar un proceso que falló desde donde iba, sin repetir lo ya hecho ni cobrar dos veces.
- **¿Qué significan RTO 2 horas y RPO 0?**
  Respuesta: El servicio puede estar caído hasta 2 horas y no se puede perder ningún movimiento.
- **¿En qué consiste la higuera estranguladora?**
  Respuesta: En reemplazar el sistema viejo función por función, desviando las peticiones al nuevo hasta que el viejo queda sin trabajo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una transacción ACID y por qué un *core* la necesita?
   Pista: busca «propiedades ACID base de datos».
2. ¿Cuánto tarda la luz en recorrer 100 kilómetros de fibra y por qué eso limita la réplica síncrona?
   Pista: busca «latencia por kilómetro en fibra óptica».
3. ¿Qué es el COBOL de «punto fijo» y en qué se diferencia de la coma flotante?
   Pista: busca «decimal fixed point vs floating point money».
4. ¿Qué es un *ledger* inmutable y en qué se parece a un registro de eventos?
   Pista: busca «event sourcing ledger».
5. ¿Cómo se llaman los ambientes de desarrollo, pruebas y producción, y por qué se separan?
   Pista: busca «ambientes de despliegue de software».

### Para saber más

- [Martin Fowler: la higuera estranguladora (inglés)](https://martinfowler.com/bliki/StranglerFigApplication.html) · lectura
- [FCA: la multa a TSB por la migración (inglés)](https://www.fca.org.uk/news/press-releases/tsb-fined-48m-operational-resilience-failings) · caso
- [IBM: qué es COBOL (inglés)](https://www.ibm.com/think/topics/cobol) · lectura
- [Apache Fineract: un core de código abierto (inglés)](https://fineract.apache.org/) · herramienta
- [BIAN: la red de arquitectura para la industria bancaria (inglés)](https://bian.org/) · referencia

---

# Integración: middleware, bus de servicios, APIs y mensajería

*Patricia paga el arriendo desde la app, se le corta la señal y toca «reintentar». Que ese dinero salga una sola vez depende de la capa que conecta a todos los sistemas del banco: traduce, enruta, hace fila cuando alguien no contesta y recuerda lo que ya hizo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/07-integracion.html.

Jueves 1 de abril de 2027, 7:40. Patricia Rojas va en el autobús y, como cada mes, le paga el arriendo a Rosendo Cornejo: 650 dólares por **PagoAhora**, el sistema de pagos inmediatos del banco central, con el número de celular de él como alias. Toca «Enviar», el autobús entra en un túnel y la app se queda girando. Al salir aparece un mensaje: «No pudimos confirmar el pago». ¿Lo mando otra vez?, se pregunta. Si el banco ya lo había debitado, un segundo toque podría costarle otros 650.

Fidel Ledezma, arquitecto de sistemas de Banco Ejemplo, dice que esa duda es el problema central de su trabajo. Entre el dedo de Patricia y la cuenta de Rosendo hay una docena de sistemas que hablan idiomas distintos, fallan cada tanto y no se enteran solos de lo que hicieron los demás. Este capítulo trata de la capa que los une.

## El problema: veinte sistemas que se hablan entre todos son cientos de conexiones

> **Imagínalo así.** Imagina una oficina donde, para pedir algo, cada persona tiene que ir en persona a hablar con cada una de las otras, en el idioma de cada una. Con 3 personas se puede. Con 20, nadie hace otra cosa que caminar. Y si una se cambia de escritorio, los otros 19 tienen que aprender el camino nuevo.

Un banco como Banco Ejemplo tiene, en una cuenta rápida, el **core** (el sistema que guarda los saldos), la app, la banca para empresas, el centro de llamadas, los cajeros, el procesador de tarjetas, los pagos inmediatos, la cámara de compensación, el enlace con el **LBTR** (liquidación bruta en tiempo real; en inglés **RTGS**, *Real-Time Gross Settlement*, el sistema del banco central que liquida los pagos grandes uno por uno), la plataforma de fraude, el sistema de cumplimiento, el motor contable, el de créditos, el de notificaciones y varios más. La forma más natural de conectarlos es **punto a punto** (*point-to-point*, de un sistema directo a otro): la app aprende a llamar al core, el cajero también, el fraude lee del procesador de tarjetas, y así.

El número de conexiones crece mucho más rápido que el número de sistemas: entre 5 puede haber hasta 10 parejas y entre 10, hasta 45. En un banco real no se conectan todos con todos, pero cada conexión que existe es un contrato propio: un formato, una manera de autenticarse, un tiempo de espera, un equipo que la mantiene. Cambiar un campo en el core obliga a revisar todas las que llegan a él.

*Diagrama: **Punto a punto contra una capa en el medio.** A la izquierda, ocho sistemas unidos entre sí por líneas: una maraña de 28 conexiones. A la derecha, los mismos ocho, cada uno con una sola línea hacia una capa de integración en el centro: 8 conexiones. Agregar el noveno sistema cuesta 8 líneas nuevas a la izquierda y 1 a la derecha.* ([ver el diagrama](https://aaramirez.github.io/banca/07-integracion.html#07-diagrama-1))

Antes de seguir, pruébalo con números.

> **Laboratorio interactivo: Punto a punto o bus**
>
> Agrega sistemas uno por uno y mira cuántas conexiones hay en cada modelo. Antes de llegar a 20, apuesta: ¿cuántas tendrá el modelo punto a punto? Luego cambia un formato en el core y mira cuántas conexiones hay que tocar en cada caso.
>
> Se usa en la página: https://aaramirez.github.io/banca/07-integracion.html#07-lab-1

La cuenta, ahora que apostaste: entre *n* sistemas hay como máximo *n × (n − 1) ÷ 2* parejas, así que con 20 son 190. Con una capa en el medio son 20: una por sistema.

## El *middleware* como central telefónica: traducir formatos y enrutar mensajes

El **middleware** (*middleware*, software de en medio) es la capa que se pone entre los sistemas para que no se llamen directamente. Como una central telefónica: tú marcas un número, la central sabe dónde suena y conecta, y ni tú ni el otro necesitan un cable propio. El *middleware* hace además algo que una central no hace: **traduce**.

Cuando Patricia paga en el supermercado, el terminal habla **ISO 8583** (la norma de los mensajes de tarjeta, capítulo [ISO 8583](https://aaramirez.github.io/banca/13-iso-8583.html)), un formulario de casillas numeradas, y el mensaje llega al banco a través del adquirente, la red de tarjetas (Visa como ejemplo del mercado) y Procesadora Ejemplo. El core de Banco Ejemplo, comprado en 2006, espera su propio formato de registro, y la plataforma de fraude recibe **JSON** (*JavaScript Object Notation*, notación de objetos de JavaScript, texto con nombres y valores). Ninguno aprende el idioma de los otros: el *middleware* convierte a un formato interno común, el **modelo canónico** (*canonical data model*), y desde ahí convierte al que pide cada destino.

Sus cuatro trabajos habituales son:

- **Traducir** (*transformation*): cambiar el formato y a veces el contenido, por ejemplo convertir `000000008640` del campo de monto en `86.40` con su moneda.
- **Enrutar** (*routing*): decidir a quién va cada mensaje según su contenido: un débito propio va al core, un cajero de otro banco va a Red Enlace.
- **Orquestar** (*orchestration*): encadenar pasos en orden (validar, consultar fraude, debitar, avisar) y deshacer lo hecho si uno falla.
- **Proteger**: autenticar, limitar el volumen, registrar y reintentar de forma ordenada.

El peligro de esta capa es el opuesto al anterior: si acumula las reglas del negocio, se vuelve un sistema enorme que solo dos personas entienden y por el que todo debe pasar. La regla de Fidel es que el *middleware* **traduce y entrega**; las decisiones de negocio (cuánto puede sacar un cliente, si una compra es sospechosa) viven en el sistema que es dueño de ese dato.

*Diagrama: **Un mensaje, tres idiomas.** Se lee de arriba abajo. ① a ③: la compra de Patricia viaja en ISO 8583 del adquirente a la red de tarjetas, a Procesadora Ejemplo y a la capa de integración, que la convierte a su modelo canónico. ④ y ⑤: pregunta por el riesgo a la plataforma de fraude en JSON. ⑥ y ⑦: pide al core, en el formato de registro que este espera, **retener** los 86,40 (no es todavía un débito: capítulo [El core bancario](https://aaramirez.github.io/banca/06-core-bancario.html)). ⑧: la respuesta recorre el camino al revés.* ([ver el diagrama](https://aaramirez.github.io/banca/07-integracion.html#07-diagrama-2))

## El bus de servicios empresarial (ESB) y la arquitectura orientada a servicios (SOA)

Con los años, la industria le puso nombre a una forma ordenada de armar esa capa. La **arquitectura orientada a servicios** (**SOA**, *Service-Oriented Architecture*) propone que cada capacidad del banco se ofrezca como un **servicio** (*service*) con un contrato claro y reutilizable: «consultar saldo», «bloquear tarjeta», «verificar cliente». El canal no sabe ni le importa en qué sistema vive; solo conoce el contrato.

El **bus de servicios empresarial** (**ESB**, *Enterprise Service Bus*) es el producto que suele sostener esa idea: una tubería común a la que se conectan todos, que hace traducción, enrutamiento, seguridad y registro. Hay ESB comerciales y de código abierto, y muchos bancos los usan desde los años dos mil como capa delante del core. Su gran virtud es que un core viejo puede seguir hablando su idioma mientras el resto del banco habla el suyo; en una migración de core (capítulo [El core bancario](https://aaramirez.github.io/banca/06-core-bancario.html)) esa fachada permite cambiar lo de atrás sin que los canales se enteren.

Su defecto es el ya dicho: un bus muy cargado se vuelve el cuello de botella de todos los cambios. Por eso hoy muchos bancos conservan el bus para los sistemas antiguos y construyen lo nuevo con APIs y eventos.

## APIs REST y microservicios: el banco por piezas pequeñas

Una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) es el menú de un sistema: la lista de cosas que se le pueden pedir, cómo pedirlas y qué contesta. Una **API REST** (*Representational State Transfer*, transferencia de estado representacional) usa los mismos verbos de la web: `GET` para leer, `POST` para crear, sobre direcciones como `/cuentas/21-0045871-3/saldo`, con respuestas en JSON.

Un **microservicio** (*microservice*) es un programa pequeño que hace una sola cosa del negocio, con su propio código, su propia base de datos y su propio ritmo de cambios: el de límites de transferencia, el de alias de PagoAhora, el de notificaciones. El equipo que lo cuida puede publicar una versión nueva sin pedir permiso al resto. A cambio hay más piezas, más red entre ellas y más lugares donde algo falla, así que el catálogo, las versiones y la observación (más abajo) dejan de ser opcionales.

La **pasarela de APIs** (*API gateway*) es la puerta de entrada de esas piezas; la veremos a fondo en [Open banking](https://aaramirez.github.io/banca/08-open-banking.html), donde la usan terceros.

| Estilo | Cómo se conectan | Sirve para | Cuidado |
|---|---|---|---|
| Punto a punto | Cada uno llama al otro | Dos o tres sistemas | Crece sin control |
| ESB / SOA | Todos a un bus común | Envolver sistemas antiguos | El bus se vuelve cuello de botella |
| APIs y microservicios | Contratos pequeños detrás de una pasarela | Lo nuevo y los canales | Muchas piezas que vigilar |
| Eventos | Se publica lo que pasó y quien quiera escucha | Avisos, fraude, datos | El orden y los duplicados |

## Mensajería y colas: síncrono frente a asíncrono, eventos y lo que pasa cuando el destino no contesta

Hay dos formas de pedir algo. En la **síncrona** (*synchronous*) el que pide espera la respuesta, como en una llamada telefónica: autorizar una compra es así, porque Patricia está frente a la caja. En la **asíncrona** (*asynchronous*) se deja el mensaje y se sigue, como un correo: mandar la notificación del pago puede esperar unos segundos.

Para lo asíncrono se usan **colas** (*message queues*), por donde pasan los mensajes en orden hasta que alguien los recoge, y **flujos de eventos** (*event streams*), donde un sistema publica «se hizo un pago» y varios interesados lo leen: notificaciones, fraude, contabilidad, el almacén de datos. Los intermediarios más conocidos del mercado son RabbitMQ, Apache Kafka y los de mensajería de las grandes nubes.

La cola resuelve un problema grande: si el sistema de notificaciones está caído, los avisos se guardan y salen cuando vuelve, sin que el pago se detenga. Pero crea otro: los mensajes pueden **llegar dos veces** (el que recoge confirma tarde y la cola reenvía) o en otro orden. La garantía habitual es «al menos una vez» (*at-least-once delivery*), no «exactamente una». La consecuencia práctica es que el receptor tiene que poder procesar el mismo mensaje dos veces sin efecto doble. Volvemos a eso en la siguiente sección.

Cuando un mensaje falla varias veces se aparta a una **cola de mensajes muertos** (*dead-letter queue*) para que una persona lo mire; si no se vigila, es el lugar donde se pierde el dinero de los clientes en silencio. Y cuando un destino no contesta, el que llama debe tener un **tiempo de espera** (*timeout*) y un **cortacircuito** (*circuit breaker*): tras varios fallos seguidos deja de insistir un rato, para no hundir más a quien ya está mal.

*Diagrama: **Síncrono y asíncrono en el mismo pago.** Arriba, lo síncrono: la app pide el pago, la integración consulta al fraude y debita en el core, y Patricia recibe «listo» en segundos. Abajo, lo asíncrono: un evento «pago realizado» entra en la cola y de ahí lo leen las notificaciones, la contabilidad y el almacén de datos, cada uno a su ritmo, aunque uno esté caído.* ([ver el diagrama](https://aaramirez.github.io/banca/07-integracion.html#07-diagrama-3))

## Formatos que conviven: ISO 8583, ISO 20022, XML, JSON y archivos planos de lote

Un banco no tiene un solo idioma. Los más comunes son:

- **ISO 8583**: mensajes binarios o de texto compactos, con un mapa de bits que dice qué campos vienen. Es el de las tarjetas y los cajeros.
- **ISO 20022**: la norma de mensajes financieros basada sobre todo en **XML** (*Extensible Markup Language*, lenguaje de marcado extensible), rica y muy estructurada. Es la de los pagos entre bancos; `pacs.008` es una transferencia de cliente y `camt.053` un estado de cuenta (capítulo [Transferencias internacionales](https://aaramirez.github.io/banca/19-transferencias-internacionales.html)).
- **JSON**: el de las APIs modernas y los eventos.
- **Archivos planos de lote** (*batch files*): texto con posiciones fijas o separadores, con un encabezado y un total, que viajan de noche. Las nóminas y la compensación todavía usan muchos.

El mismo pago se ve distinto en cada uno. Este es el de Patricia en tres formas simplificadas e ilustrativas:

```
JSON (API)        {"monto":"650.00","moneda":"USD","destino":{"alias":"cel-de-Rosendo"}}
ISO 20022 (XML)   <IntrBkSttlmAmt Ccy="USD">650.00</IntrBkSttlmAmt>
Lote (ancho fijo) D0210045871 3000000065000USD PAGO ARRIENDO ABRIL
```

La trampa de la traducción son las pérdidas silenciosas: un campo que admite 140 caracteres en uno y 30 en otro, una fecha en otra zona horaria, un monto sin decimales. Por eso cada conversión tiene pruebas con casos raros (acentos, nombres largos, montos con centavos) y el modelo canónico guarda todos los datos aunque un destino no los use.

## Idempotencia, tiempos de espera y reversos: que un pago no se haga dos veces ni se pierda

Aquí se resuelve la duda del autobús. Cuando una respuesta no llega, hay tres explicaciones posibles y desde fuera son idénticas: la petición no llegó, llegó y todavía se está procesando, o se procesó y lo que se perdió fue la respuesta. Reintentar a ciegas puede salir muy caro.

> **Laboratorio interactivo: La transferencia que se repite**
>
> Manda el pago de 650, corta la respuesta y vuelve a intentarlo. Hazlo con la protección apagada y encendida (una **clave de idempotencia**, *idempotency key*, es un identificador único del intento de pago; se explica abajo), y también cuando lo que se pierde es la petición. Antes de cada reintento, apuesta cuántas veces quedará debitada la cuenta.
>
> Se usa en la página: https://aaramirez.github.io/banca/07-integracion.html#07-lab-2

La solución es la **idempotencia** (*idempotency*): que repetir la misma petición tenga el mismo efecto que hacerla una vez. La app genera una clave de idempotencia, ese identificador único del intento de pago, y la manda junto con la petición. El servidor guarda, para cada clave, el resultado. Si la misma clave vuelve, **no ejecuta otra vez**: devuelve lo que ya contestó. Lo importante es que la clave nace cuando Patricia decide pagar y viaja igual en cada reintento; si la app inventa una nueva en cada toque, no sirve de nada. Muchas pasarelas de pago publican esta regla y el grupo HTTPAPI del **IETF** (*Internet Engineering Task Force*, el grupo que publica las normas de Internet) tiene un borrador que normaliza el encabezado `Idempotency-Key`.

*Diagrama: **El pago que se repite.** La app manda el pago con la clave `K-91F4`. El banco debita y responde, pero la respuesta se pierde en el túnel. La app reintenta con la misma clave. El banco la reconoce, no debita de nuevo y devuelve el mismo resultado. Sin la clave, el segundo mensaje parecería un pago nuevo y saldrían otros 650.* ([ver el diagrama](https://aaramirez.github.io/banca/07-integracion.html#07-diagrama-4))

Cuando el destino es otro banco o una red, hace falta además una forma de salir de la duda:

- **Consultar el estado** (*status inquiry*): preguntar «¿qué pasó con la operación X?» antes de repetirla. PagoAhora, como otros sistemas de pago inmediato, permite consultar por identificador.
- **Reversar** (*reversal*): deshacer lo autorizado cuando no llegó confirmación. Es lo que hace un terminal de tarjetas (ver [ISO 8583](https://aaramirez.github.io/banca/13-iso-8583.html)).
- **Conciliar** (*reconciliation*): comparar al final del día lo que cada parte cree que pasó y arreglar las diferencias. Es la red de seguridad de todo lo anterior.

Y un estado que casi todos olvidan: **pendiente**. Si el banco no sabe si el pago salió, lo honesto es decir «lo estamos confirmando» y no «falló». Un «falló» falso es la forma más segura de que el cliente pague dos veces.

### Práctica (en la terminal): Un servidor de pagos idempotente en unas 20 líneas

Vas a simular el pago de Patricia con Python (sin instalar nada más). Guarda este programa como `pago.py`.

```
import uuid

saldo = 2500.00
vistos = {}

def pagar(clave, monto):
    global saldo
    if clave and clave in vistos:
        return "repetida: " + vistos[clave]
    saldo -= monto
    resultado = "pagado, saldo %.2f" % saldo
    if clave:
        vistos[clave] = resultado
    return resultado

clave = str(uuid.uuid4())
print("1. envio      :", pagar(clave, 650))
print("2. reintento  :", pagar(clave, 650))
print("3. sin clave  :", pagar(None, 650))
print("4. sin clave  :", pagar(None, 650))
print("saldo final   : %.2f" % saldo)
```

```
# Windows
python pago.py

# macOS y Linux
python3 pago.py
```

1. Ejecútalo y cuenta cuántas veces bajó el saldo.
2. Cambia el programa para que la app genere una clave nueva en cada llamada (usa `str(uuid.uuid4())` dentro de la llamada) y vuelve a ejecutar.

**Qué observar:** con la misma clave, el segundo envío no toca el saldo y devuelve «repetida»; sin clave, cada llamada descuenta otros 650. Con una clave nueva por intento el resultado es igual de malo que sin clave: la clave identifica la decisión de pagar, no el mensaje.

## Observabilidad: seguir una transacción por todos los sistemas con un solo identificador

Cuando Patricia reclame, alguien tendrá que responder en qué sistema se quedó su pago. Con doce sistemas y millones de operaciones, buscar «un pago de 650 el 1 de abril» en doce registros es imposible. La solución es que cada operación lleve un **identificador de correlación** (*correlation ID* o *trace ID*) desde el primer sistema hasta el último, y que cada uno lo escriba en sus registros.

La **observabilidad** (*observability*) es la capacidad de entender qué pasa dentro de un sistema mirando lo que emite: **registros** (*logs*, lo que ocurrió), **métricas** (*metrics*, cuántas veces y cuánto tardó) y **trazas** (*traces*, el recorrido de una operación). El estándar **W3C Trace Context** define un encabezado `traceparent` para pasar el identificador entre servicios (**W3C**, *World Wide Web Consortium*, es el consorcio que publica las normas de la web), y **OpenTelemetry** es el conjunto de herramientas abiertas más usado para generar y enviar esos datos. En los pagos entre bancos, ISO 20022 lleva identificadores propios (por ejemplo, el **UETR**, *Unique End-to-end Transaction Reference*, que usa Swift) que cumplen el mismo papel fuera del banco.

*Diagrama: **Una traza del pago del arriendo.** Cada barra es un sistema y su largo, lo que tardó (milisegundos simulados), sobre una misma línea de tiempo. Todas comparten el identificador `4bf92f35…`. La barra de PagoAhora, y después la del core, dicen de un vistazo dónde se fue el tiempo, sin buscar en doce registros.* ([ver el diagrama](https://aaramirez.github.io/banca/07-integracion.html#07-diagrama-5))

Un identificador único también sirve para la conciliación y la auditoría. Y conviene una advertencia: los registros no deben guardar números de tarjeta, claves ni datos personales completos (capítulos [Estándares de seguridad](https://aaramirez.github.io/banca/22-estandares-de-seguridad.html) y el curso [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html)).

Este capítulo cuenta cómo se conectan los sistemas por dentro. El detalle de las APIs y de cómo los canales las consumen está en [Banca digital y omnicanal](https://aaramirez.github.io/banca-digital/temario.html), y el recorrido de los mensajes entre bancos y redes en [Switch transaccional](https://aaramirez.github.io/switch-transaccional/temario.html).

> **Un caso real.** En un banco de la región, un pago a un tercero tardaba más de lo que la app esperaba: el canal marcaba «error» a los 10 segundos, pero el core terminaba de debitar a los 14. Los clientes repetían y aparecían dobles cobros que se arreglaban a mano al día siguiente. La corrección fue triple: una clave de idempotencia generada en el canal, el estado «en proceso» en lugar de «error» cuando no hay respuesta, y una consulta de estado antes de permitir otro intento. Con el tiempo, los reclamos por duplicados dejaron de ser un tema frecuente, sin cambiar el core.

> **En la práctica.** Si escribes un requisito para un proceso que manda dinero o crea algo (un pago, una tarjeta, un desembolso), agrega estas preguntas: ¿qué pasa si no llega la respuesta?, ¿con qué identificador se reconoce un reintento?, ¿quién concilia y cuándo? Si nadie puede contestarlas, el problema aparecerá en producción.

**Lo que te llevas:** los sistemas no se llaman entre todos: se conectan por una capa que traduce, enruta y garantiza que cada mensaje produzca su efecto una sola vez.

### Pruébate

- **¿Cuántas parejas posibles hay entre 20 sistemas conectados punto a punto?**
  Respuesta: 190: 20 × 19 ÷ 2.
- **¿Qué tres trabajos hace el *middleware* además de conectar?**
  Respuesta: Traducir formatos, enrutar según el contenido y orquestar pasos (además de proteger y registrar).
- **¿Cuándo conviene una llamada síncrona y cuándo un mensaje en cola?**
  Respuesta: Síncrona cuando alguien espera la respuesta para seguir, como autorizar una compra; en cola cuando puede hacerse después, como una notificación o el asiento en el almacén de datos.
- **¿Por qué un reintento puede cobrar dos veces y cómo se evita?**
  Respuesta: Porque no se sabe si lo que se perdió fue la petición o la respuesta. Se evita con una clave de idempotencia que nace con la decisión de pagar y viaja en cada reintento.
- **¿Qué debe mostrar la app si no sabe si el pago salió?**
  Respuesta: Que está en proceso o pendiente de confirmación, no que falló, y permitir consultar el estado.
- **¿Para qué sirve un identificador de correlación?**
  Respuesta: Para seguir una misma operación por todos los sistemas, diagnosticar y conciliar.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el patrón *outbox* y qué problema de doble escritura resuelve?
   Pista: busca «transactional outbox pattern».
2. ¿Por qué garantizar «exactamente una vez» es tan difícil en una red?
   Pista: busca «two generals problem».
3. ¿Qué es el patrón *saga* y en qué se diferencia de una transacción de base de datos?
   Pista: busca «saga pattern compensating transaction».
4. ¿Qué formato de archivo usa la compensación de tu país para los pagos por lote?
   Pista: busca la documentación de la cámara de compensación de tu banco central.
5. ¿Qué es un catálogo de APIs y quién lo mantiene al día?
   Pista: busca «OpenAPI catalog governance».

### Para saber más

- [Enterprise Integration Patterns, el libro de referencia de patrones de mensajería (inglés)](https://www.enterpriseintegrationpatterns.com/) · referencia
- [Microservices, de James Lewis y Martin Fowler (inglés)](https://martinfowler.com/articles/microservices.html) · lectura
- [El encabezado Idempotency-Key, borrador del IETF (inglés)](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/) · norma
- [W3C Trace Context (inglés)](https://www.w3.org/TR/trace-context/) · norma
- [OpenTelemetry: qué es una traza (inglés)](https://opentelemetry.io/docs/concepts/signals/traces/) · referencia

---

# Open banking: el banco que abre sus puertas por APIs

*Patricia quiere ver en una sola app cuánto gasta, aunque sus cuentas estén en el banco. En lugar de darle su clave a esa app, le da un permiso: qué puede leer, por cuánto tiempo, y que puede quitarle cuando quiera.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/08-open-banking.html.

Sábado, 10:15. Patricia instala **Bolsillo Claro**, una app de finanzas personales que promete juntar sus gastos en un gráfico. En la primera pantalla la app pregunta: «¿Con qué banco quieres conectar?». Ella elige Banco Ejemplo. Lo que no pasa es lo que ella teme: Bolsillo Claro nunca le pide la clave de su banco. En cambio, la manda a la app de Banco Ejemplo, donde ella se identifica como siempre, lee una lista de permisos y aprieta «Autorizar».

Esa es la promesa de este capítulo: **compartir datos sin compartir la llave**.

## La idea: los datos del cliente son del cliente

> **Imagínalo así.** Imagina que vas a pedirle a un contador que revise tus extractos. La mala forma es darle tu carné, tu tarjeta y la clave. La buena es firmar una autorización: «este contador puede ver los movimientos de mi cuenta de ahorro durante seis meses», y el banco le entrega solo eso. Si cambias de opinión, rompes la autorización.

El **open banking** (banca abierta) es el conjunto de reglas y **APIs** (*Application Programming Interfaces*, interfaces de programación de aplicaciones, la lista de cosas que un programa puede pedirle a otro) con que un banco deja que **terceros** (*third parties*), con el permiso del cliente, lean sus datos o inicien pagos. La idea de fondo es que los datos financieros pertenecen a la persona, no a la institución que los custodia, y que ella puede llevarlos a donde quiera. El paso siguiente se llama **open finance** (finanzas abiertas): lo mismo para seguros, inversiones, créditos y pensiones.

Antes de las APIs, muchas apps de finanzas pedían la clave del banco y entraban a la banca por internet como si fueran el cliente, copiando lo que veían. Se llama **lectura de pantalla** (*screen scraping*). Funciona, pero la app puede hacer todo lo que hace el cliente, no hay forma de limitarla, y el banco no distingue entre ella y la persona. Las APIs con consentimiento vienen a reemplazar eso.

Dos referencias públicas marcan el camino:

- **PSD2** (*Payment Services Directive 2*, segunda directiva de servicios de pago de la **UE** (Unión Europea), Directiva (UE) 2015/2366): obliga a los bancos a dar acceso a las cuentas a terceros autorizados, con consentimiento del cliente y **autenticación reforzada** (**SCA**, *Strong Customer Authentication*, dos factores distintos). Se aplica desde enero de 2018, y sus reglas técnicas de autenticación desde septiembre de 2019. En 2023 la Comisión Europea propuso reemplazarla con una **PSD3** (tercera directiva de servicios de pago) y un **PSR** (*Payment Services Regulation*, reglamento de servicios de pago). A fines de 2026, el Parlamento Europeo había aprobado la PSD3 en segunda lectura (15 de diciembre), pendiente del Consejo, y el PSR estaba firmado (16 de diciembre), pendiente de publicación en el Diario Oficial de la UE: revisa su estado antes de citarlos.
- **Open Finance Brasil**: el ecosistema que regula el Banco Central de Brasil. Empezó en 2021 como Open Banking y después se amplió a otros productos financieros. Publica sus APIs y su especificación para que cualquiera las lea.

Cada país decide si es obligatorio, voluntario o una mezcla, y quién puede participar.

*Diagrama: **Quién es quién.** El cliente (Patricia) autoriza. El tercero (Bolsillo Claro) pide. Entre ambos y el banco está la pasarela de APIs, la única puerta. Detrás, los sistemas que ya conoces: core, tarjetas y pagos. Arriba, el regulador y el directorio dicen quién puede participar.* ([ver el diagrama](https://aaramirez.github.io/banca/08-open-banking.html#08-diagrama-1))

## Leer cuentas e iniciar pagos: los dos servicios clásicos

PSD2 ordenó dos oficios que hoy se usan en muchos países:

- **Proveedor de información de cuentas** (**AISP**, *Account Information Service Provider*): **lee**. Junta saldos y movimientos de varios bancos en una pantalla, arma presupuestos o, con permiso, evalúa la capacidad de pago para un crédito.
- **Proveedor de iniciación de pagos** (**PISP**, *Payment Initiation Service Provider*): **ordena un pago** desde la cuenta del cliente. No toca el dinero: le pide al banco que lo mueva. Es el que usa un comercio que ofrece «paga desde tu banco» sin tarjeta.

El banco que guarda las cuentas se llama en PSD2 **proveedor de servicios de pago gestor de cuentas** (**ASPSP**, *Account Servicing Payment Service Provider*); en Brasil, institución **transmisora** de datos (quien pide es la **receptora**).

Para el banco, las mismas APIs abren un negocio: la **banca como plataforma** (*banking as a platform*). En lugar de ofrecer todo en su app, deja que **fintech** (empresas de tecnología financiera) y aliados armen productos encima: una tienda que ofrece cuotas, una app de nómina que adelanta sueldo, un **ERP** (*Enterprise Resource Planning*, el sistema de gestión de la empresa) que concilia solo. Banco Ejemplo cobra, gana clientes o cumple la ley, según el caso.

## La pasarela de APIs (*API gateway*)

Un banco no le abre el core a internet. Pone delante una **pasarela de APIs** (*API gateway*), el único punto donde llegan las llamadas de afuera. Hace, para cada una:

1. **Autenticar** al tercero con su certificado (la sección de abajo).
2. **Comprobar el permiso**: que el **token** (el pase de acceso) esté vigente, que corresponda a ese cliente y que incluya lo que pide.
3. **Limitar el uso** (*rate limiting*): no más de tantas llamadas por minuto, para que un tercero con un error no tumbe el servicio.
4. **Manejar versiones** (*versioning*): la versión 2 de «cuentas» convive con la 3 mientras los terceros se actualizan.
5. **Registrar cada llamada**: quién, qué, cuándo, con qué consentimiento. Es la prueba ante un reclamo.
6. **Pasar la petición** a los sistemas internos por la capa de integración ([capítulo anterior](https://aaramirez.github.io/banca/07-integracion.html)) y devolver la respuesta, filtrada a lo permitido.

Las pasarelas del mercado (Apigee, Kong, la de Amazon Web Services, Azure API Management, entre otras) traen estas funciones; la diferencia está en las reglas que cada banco configura.

*Diagrama: **Lo que revisa la pasarela.** La llamada de Bolsillo Claro pasa por cinco controles en fila antes de llegar al core. Si uno falla, la pasarela responde con un código de error de **HTTP** (*HyperText Transfer Protocol*, el protocolo de la web) y la petición no entra: certificado no válido (rechazo en la conexión), token vencido o revocado (401), permiso que no incluye lo pedido (403) o demasiadas llamadas (429).* ([ver el diagrama](https://aaramirez.github.io/banca/08-open-banking.html#08-diagrama-2))

## El consentimiento: qué, a quién, por cuánto tiempo y cómo se revoca

El **consentimiento** (*consent*) es el corazón del sistema. No es un «acepto» al final de un texto largo: es un registro con datos que la máquina puede leer:

- **A quién**: el tercero, identificado.
- **Qué**: una lista de **permisos** concretos, por ejemplo «ver cuentas» y «ver saldos», pero no «iniciar pagos».
- **De qué**: cuáles cuentas.
- **Hasta cuándo**: una fecha de vencimiento, o la indicación de que no tiene una.
- **En qué estado está**.

En la especificación de Open Finance Brasil el consentimiento nace en `AWAITING_AUTHORISATION` (esperando autorización), pasa a `AUTHORISED` solo después de que el cliente se autentica y confirma en su banco, y pasa a `REJECTED` si se rechaza, se revoca, vence o el cliente no confirma a tiempo (la especificación vigente da 60 minutos). Los permisos tienen nombres como `ACCOUNTS_READ`, `ACCOUNTS_BALANCES_READ` o `CREDIT_CARDS_ACCOUNTS_READ`, y el vencimiento es una fecha y hora en **UTC** (*Coordinated Universal Time*, tiempo universal coordinado), en el campo `expirationDateTime`; si el plazo es indefinido, el campo no se envía.

El cliente debe poder ver sus consentimientos vigentes y revocarlos tanto en la app del tercero como en la de su banco. Al revocarlo, **los tokens dejan de servir**: la siguiente llamada se rechaza, aunque el tercero haya guardado una copia de los datos anteriores (para eso están las reglas de protección de datos y los contratos).

*Diagrama: **La vida de un consentimiento.** Nace pendiente de autorización. Si Patricia confirma en su banco, queda autorizado. De ahí pasa a `REJECTED`, y el motivo dice por qué: ella lo revoca, vence la fecha (`CONSENT_MAX_DATE_REACHED`) o el banco lo corta por seguridad (`INTERNAL_SECURITY_REASON`). Si no confirma a tiempo, también termina en `REJECTED`.* ([ver el diagrama](https://aaramirez.github.io/banca/08-open-banking.html#08-diagrama-3))

## OAuth 2.0 y OpenID Connect: el permiso sin entregar la clave

**OAuth 2.0** (**RFC** 6749, *Request for Comments*, así se llaman las normas de Internet) es el estándar para **delegar acceso**: una app recibe un pase limitado sin conocer la clave. **OpenID Connect** (**OIDC**) es una capa encima que además dice **quién** se autenticó, con un **token de identidad** (*ID token*).

El flujo recomendado, con **código de autorización** (*authorization code*) y **PKCE** (*Proof Key for Code Exchange*, prueba de clave para el canje del código, [RFC 7636](https://www.rfc-editor.org/rfc/rfc7636)), es este baile:

1. Bolsillo Claro crea un secreto de un solo uso y calcula su huella (*code challenge*).
2. Manda el navegador de Patricia al banco con la huella y los permisos pedidos.
3. **Patricia se autentica en el banco**, no en la app, y elige qué compartir.
4. El banco la devuelve a la app con un **código** de corta vida.
5. La app canjea el código por los tokens, presentando el secreto original: quien robe el código no puede canjearlo sin ese secreto.
6. Recibe un **token de acceso** (*access token*, de corta duración) y, si el consentimiento lo permite, un **token de renovación** (*refresh token*).
7. Con el token de acceso llama a las APIs.

La app nunca ve la clave de Patricia. El banco sí ve quién pide, qué pide y cuándo.

*Diagrama: **El baile de OAuth con PKCE.** Los tres participantes son Patricia, Bolsillo Claro y Banco Ejemplo (servidor de autorización y APIs). Las flechas numeradas siguen los siete pasos de la lista: la clave solo viaja entre Patricia y su banco.* ([ver el diagrama](https://aaramirez.github.io/banca/08-open-banking.html#08-diagrama-4))

En el mundo financiero se usa un perfil más estricto de OAuth llamado **FAPI** (*Financial-grade API*, hoy FAPI 2.0, de la OpenID Foundation), que exige entre otras cosas tokens atados al que los pidió y peticiones de autorización enviadas por canal seguro. El **[RFC 9700](https://www.rfc-editor.org/rfc/rfc9700)** recoge las buenas prácticas actuales de seguridad de OAuth.

Recorre el flujo tú mismo, incluida la revocación.

> **Laboratorio interactivo: Flujo de consentimiento**
>
> Conecta la cuenta de Patricia con Bolsillo Claro: elige qué permisos compartir y por cuánto tiempo, avanza paso a paso por el baile de OAuth, pide datos y después revoca. Antes de cada petición, apuesta si el banco la va a aceptar.
>
> Se usa en la página: https://aaramirez.github.io/banca/08-open-banking.html#08-lab-1

## Certificados de los terceros, directorio de participantes y TLS mutuo

El cliente prueba quién es con su clave y su celular. ¿Y la app? Con **certificados digitales** (*digital certificates*): archivos firmados por una autoridad de confianza que dicen «esta clave pública pertenece a esta empresa» (qué es una firma está en [Firmas digitales](https://aaramirez.github.io/criptografia/09-firmas-digitales.html)).

La conexión con la pasarela usa **TLS mutuo** (**mTLS**, *mutual Transport Layer Security*): en una web normal solo el servidor muestra certificado; aquí **los dos** lo muestran y se verifican antes de enviar un solo dato. Además, los tokens pueden quedar atados al certificado del tercero ([RFC 8705](https://www.rfc-editor.org/rfc/rfc8705)), así un token robado no sirve sin la clave privada correspondiente. El funcionamiento de TLS está en [TLS 1.3](https://aaramirez.github.io/criptografia/10-tls-13.html).

El **directorio de participantes** (*participant directory*) es la lista oficial de quién está autorizado, con qué papeles y con qué certificados. En Brasil existe uno central; en Europa los terceros usan certificados cualificados bajo el reglamento **eIDAS** (*electronic IDentification, Authentication and trust Services*, identificación electrónica, autenticación y servicios de confianza) y los bancos consultan los registros de las autoridades nacionales. Si una empresa pierde su autorización, sale del directorio y sus llamadas empiezan a rechazarse.

*Diagrama: **Dos identidades, dos pruebas.** El tercero demuestra quién es con su certificado (mTLS, verificado contra el directorio); el cliente demuestra quién es en el banco con sus factores. Solo cuando las dos pruebas y el consentimiento coinciden se entrega el dato.* ([ver el diagrama](https://aaramirez.github.io/banca/08-open-banking.html#08-diagrama-5))

> **Laboratorio interactivo: Mapa de participantes**
>
> Arrastra (o toca) a un participante sobre Banco Ejemplo, elige qué dato quiere pedir y si tiene un certificado válido, y mira si la pasarela lo deja pasar, con qué certificado y por qué.
>
> Se usa en la página: https://aaramirez.github.io/banca/08-open-banking.html#08-lab-2

## Riesgos: APIs expuestas, fraude por terceros y quién responde

Abrir puertas trae riesgos nuevos, y todos tienen un control conocido:

| Riesgo | Cómo se presenta | Control habitual |
|---|---|---|
| Permiso de más (*broken object level authorization*) | Un token pide la cuenta de otro cliente cambiando un número | Verificar en cada llamada que el recurso es de quien consintió |
| Token robado | Se filtra en un registro o en el celular | Vida corta, atado al certificado, revocable |
| Tercero falso | Una app que imita a una conocida | Directorio, mTLS, revisión de marcas y alertas |
| Engaño al cliente | Le piden autorizar algo que no entiende | Pantalla clara en el banco, con nombre y permisos |
| Saturación | Un tercero pide miles de veces | Límites de uso y cortes |

La organización **OWASP** (*Open Worldwide Application Security Project*, proyecto abierto mundial de seguridad de aplicaciones) publica una lista de los diez riesgos principales de las APIs, con la autorización a nivel de objeto en primer lugar.

¿**Quién responde** si algo sale mal? Depende de la ley de cada país. En la lógica de PSD2, ante una operación no autorizada el banco que guarda la cuenta devuelve primero el dinero al cliente y después reclama al tercero si la falla fue de este. La regla práctica para el diseño: cada llamada deja rastro suficiente (quién, con qué consentimiento, a qué hora) para saber de quién fue el error.

### Práctica (en el navegador): Lee el consentimiento de Open Finance Brasil

Vas a abrir la especificación pública de la API de consentimientos en el visor de OpenAPI, sin registro. Entra a [editor.swagger.io](https://editor.swagger.io/) (cierra el anuncio y el aviso de cookies si aparecen), abre el menú *File*, elige *Import URL* y pega esta dirección (es la versión 3.3.1; si hay una más nueva, está en el repositorio público `OpenBanking-Brasil/openapi`).

```
https://raw.githubusercontent.com/OpenBanking-Brasil/openapi/main/swagger-apis/consents/3.3.1.yml
```

1. En el panel de la derecha, busca las operaciones de `/consents`. ¿Cuál crea, cuál consulta y cuál borra?
2. Abre `POST /consents` y mira la lista de `permissions`. Ubica los de cuentas y los de tarjetas de crédito.
3. Busca `expirationDateTime` y lee su descripción.

**Qué observar:** la creación pide una lista de permisos y, si hay plazo, una fecha y hora en UTC (formato `AAAA-MM-DDThh:mm:ssZ`); sin plazo, el campo no se envía. El texto de la especificación (en portugués) explica que un consentimiento nuevo queda `AWAITING_AUTHORISATION` y que solo pasa a `AUTHORISED` cuando el cliente confirma en su banco.

Este capítulo cuenta la idea y sus piezas. El diseño de las APIs, los portales para desarrolladores y la experiencia de los canales abiertos están en [Banca digital y omnicanal](https://aaramirez.github.io/banca-digital/temario.html).

> **En la práctica.** Cuando un área quiera compartir un dato con una empresa aliada, no preguntes solo «¿se puede conectar?». Pregunta: ¿qué permiso dio el cliente, por cuánto tiempo, dónde lo revoca y cómo se prueba después quién pidió qué? Si la respuesta es «nos comparten un usuario y una clave», no es banca abierta.

**Lo que te llevas:** el dato se comparte solo por una API controlada y con consentimiento explícito, revocable y registrado.

### Pruébate

- **¿Qué diferencia hay entre la lectura de pantalla y una API con consentimiento?**
  Respuesta: En la lectura de pantalla la app usa la clave del cliente y puede hacer todo lo que él; con la API recibe un permiso limitado, sin la clave, revocable y registrado.
- **¿Qué hace un AISP y qué hace un PISP?**
  Respuesta: El AISP lee datos de cuentas; el PISP inicia un pago desde la cuenta del cliente sin tener el dinero en ningún momento.
- **¿Qué datos describen un consentimiento?**
  Respuesta: A quién se autoriza, qué permisos, sobre qué cuentas, hasta cuándo y en qué estado está.
- **¿Para qué sirve PKCE?**
  Respuesta: Para que un código de autorización robado no sirva: hay que presentar el secreto original al canjearlo.
- **¿Qué agrega el TLS mutuo al TLS normal?**
  Respuesta: Que el tercero también presenta un certificado, no solo el servidor.
- **Patricia revoca el permiso. ¿Qué pasa con la siguiente llamada de la app?**
  Respuesta: Se rechaza: el token deja de servir. Los datos que la app ya copió siguen sujetos a las reglas de protección de datos.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Cuando la pasarela responde 429 (demasiadas llamadas), ¿cómo sabe el tercero cuándo puede volver a intentar?
   Pista: busca los encabezados HTTP que acompañan al código 429.
2. ¿Tiene tu país una norma de banca o finanzas abiertas, y es obligatoria o voluntaria?
   Pista: busca en el sitio del regulador bancario «finanzas abiertas».
3. ¿Qué exige el reglamento eIDAS para que un certificado sea «cualificado»?
   Pista: busca «qualified certificate eIDAS PSD2».
4. ¿Qué es el riesgo de «confused deputy» y cómo se relaciona con los permisos delegados?
   Pista: busca «confused deputy problem OAuth».

### Para saber más

- [RFC 6749: el marco de autorización OAuth 2.0 (inglés)](https://www.rfc-editor.org/rfc/rfc6749) · norma
- [RFC 7636: PKCE (inglés)](https://www.rfc-editor.org/rfc/rfc7636) · norma
- [RFC 9700: buenas prácticas de seguridad para OAuth 2.0 (inglés)](https://www.rfc-editor.org/rfc/rfc9700) · norma
- [OpenID Connect Core 1.0 (inglés)](https://openid.net/specs/openid-connect-core-1_0.html) · norma
- [FAPI 2.0 Security Profile (inglés)](https://openid.net/specs/fapi-security-profile-2_0-final.html) · norma
- [OWASP API Security Top 10, edición 2023 (inglés)](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) · referencia
- [Open Finance Brasil: repositorio de APIs (portugués)](https://github.com/OpenBanking-Brasil/openapi) · referencia

---

# Banca en línea y app: la sucursal en el bolsillo

*Patricia estrena celular un sábado. Para ella son dos minutos; para el banco es el momento más peligroso: alguien que se hace pasar por ella querría exactamente lo mismo. Así está hecha la app y así decide cuánto pedirte para creer que eres tú.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/09-banca-en-linea-y-app.html.

Sábado 15 de mayo de 2027. Patricia saca de la caja un teléfono nuevo, instala la app de Banco Ejemplo e intenta entrar. Antes podía hacerlo con una mirada. Ahora la app le pide su documento, una foto, una prueba de que no es una foto de otra persona, una aprobación desde el teléfono viejo y, al terminar, le avisa que durante unas horas algunas operaciones tendrán un tope. Le parece exagerado. No sabe que, pocas semanas antes, el domingo del robo, a las 23:05 alguien llamó al banco haciéndose pasar por ella para cambiar el celular registrado en su cuenta, y la aprobación en la app lo frenó.

La app es la sucursal que Patricia lleva en el bolsillo. Este capítulo la abre por dentro.

## Del mostrador al celular: los canales y lo que cuesta cada operación

> **Imagínalo así.** El banco es como un restaurante que empezó atendiendo solo en el salón. Luego puso ventanilla para llevar, después teléfono y al final una app de pedidos. La cocina es la misma; lo que cambia es cuánta gente hace falta para atender cada pedido y cuánto puede equivocarse cada uno.

Durante siglos el canal fue la oficina. El **cajero automático** (**ATM**, *Automated Teller Machine*) sacó el efectivo del mostrador desde finales de los años sesenta; después llegaron la banca por teléfono y, desde los noventa, la **banca por internet** (*online banking*); con los teléfonos inteligentes, la **banca móvil** (*mobile banking*). Ningún canal reemplazó del todo al anterior: conviven, y el cliente salta de uno a otro.

La razón de empujar lo digital es el costo por operación. Cada banco calcula el suyo; estos son **valores simulados de Banco Ejemplo**, solo para ver el orden de magnitud.

| Canal | Costo por consulta o pago simple (simulado) | Qué la hace cara |
|---|---|---|
| Oficina | 4,00 | Personas, local y fila |
| Centro de llamadas, con agente | 2,00 | Minutos de agente |
| Cajero automático | 0,60 | Equipo, efectivo y traslado de valores |
| Menú de voz (**IVR**, *Interactive Voice Response*) | 0,30 | Plataforma telefónica |
| App o banca por internet | 0,05 | Servidores, ya pagados casi todos |

Banco Ejemplo tiene 800 mil clientes, 40 oficinas, 220 cajeros y 480 mil usuarios activos de la app (60 %). El ahorro no es automático: si la app falla, las filas vuelven a la oficina y las llamadas al centro de contacto.

*Diagrama: **Cinco canales, del más caro al más barato.** Las barras muestran el costo simulado por operación en Banco Ejemplo. La escala va de la oficina a la app: una operación en la oficina cuesta lo mismo que ochenta en la app.* ([ver el diagrama](https://aaramirez.github.io/banca/09-banca-en-linea-y-app.html#09-diagrama-1))

## La arquitectura: la app, la capa de canales y el *backend* para el *frontend*

La app y la web son la parte visible, el **frontend** (lo que corre en tu aparato). Todo lo que importa ocurre atrás, en el **backend** (los servidores del banco). Entre ambos está la **capa de canales** (*channel layer*), que sabe de sesiones, dispositivos y límites, y los servicios del banco que ya conoces: el **core** (*core banking system*, el sistema central que lleva las cuentas y los saldos), tarjetas, pagos y fraude.

Si la app llamara directo a cada sistema, tendría que conocer veinte contratos, hacer veinte idas y vueltas sobre una red móvil lenta y actualizarse cada vez que cambia uno. Para eso se usa el **BFF** (*Backend for Frontend*, *backend* para el *frontend*): un servidor intermedio hecho **a la medida de cada canal**. La app le pide «dame la pantalla de inicio» y el BFF llama a cinco servicios, junta lo que necesita y devuelve una sola respuesta, con el formato justo para el celular. La web puede tener su BFF propio, con más datos.

La pantalla de inicio de la app de Patricia junta:

1. **Perfil** (saludo y preferencias).
2. **Cuentas y saldos** (core).
3. **Tarjetas** (Procesadora Ejemplo).
4. **Movimientos recientes** (core y tarjetas).
5. **Ofertas y avisos** (comercial y notificaciones).

*Diagrama: **De la app a los sistemas.** La app del celular y la web hablan con su propio BFF. Detrás, la capa de canales maneja sesión, dispositivo y límites, y los servicios del banco (perfil, cuentas, tarjetas, pagos, fraude) hablan con el core y el procesador. Los canales nunca hablan directo con el core.* ([ver el diagrama](https://aaramirez.github.io/banca/09-banca-en-linea-y-app.html#09-diagrama-2))

> **Laboratorio interactivo: Una pantalla, cinco llamadas**
>
> Abre el inicio de la app y mira qué servicios consulta el BFF, en qué orden y cuánto tarda cada uno. Luego apaga un servicio y apuesta, antes de abrir, qué verá Patricia.
>
> Se usa en la página: https://aaramirez.github.io/banca/09-banca-en-linea-y-app.html#09-lab-2

No todas valen lo mismo. Si fallan las ofertas, se muestra la pantalla sin ellas; si falla el saldo, hay que decirlo con claridad y nunca mostrar un número viejo como si fuera actual. Eso se llama **degradación controlada** (*graceful degradation*). El BFF además pone **tiempos de espera**: cada llamada tiene un máximo y no puede colgar la pantalla entera.

## Autenticación fuerte: algo que sabes, que tienes y que eres

**Autenticar** (*authentication*) es comprobar que quien pide es quien dice ser. Los factores se agrupan en tres familias:

- **Algo que sabes** (*knowledge*): la clave o el **PIN** (*Personal Identification Number*, número de identificación personal).
- **Algo que tienes** (*possession*): el celular registrado, una tarjeta, una llave física.
- **Algo que eres** (*inherence*): la huella, el rostro.

La **autenticación fuerte** o **de dos factores** (**MFA**, *Multi-Factor Authentication*) exige dos de familias distintas. Dos claves son dos cosas que sabes: no cuentan como dos factores.

| Método | Cómo funciona | Punto débil |
|---|---|---|
| Clave de un solo uso por **SMS** (*Short Message Service*, mensaje de texto) | El banco manda un código al número | Se puede redirigir el número o engañar para que lo dicten |
| Clave de un solo uso generada (**OTP**, *One-Time Password*, **TOTP**, *Time-based One-Time Password*, en la variante por tiempo) | El celular calcula un código que cambia cada 30 segundos | Se puede pedir por engaño (*phishing*) |
| Aprobación por notificación (*push approval*) | La app pregunta «¿eres tú?» con los datos de la operación | Cansancio de tocar «sí» si se envían muchas |
| **Llaves de acceso** (*passkeys*) | Un par de claves guardado en el aparato firma un desafío del banco | Recuperar el acceso si se pierden los aparatos |

Las llaves de acceso usan el estándar **WebAuthn**, del **W3C** (*World Wide Web Consortium*, el organismo que estandariza la web), que forma parte de **FIDO2** (*Fast IDentity Online*, identidad rápida en línea), de la **FIDO Alliance**: WebAuthn más **CTAP** (*Client to Authenticator Protocol*, protocolo entre el navegador y el autenticador). El banco guarda solo la clave **pública**; la privada no sale del aparato (o de la nube de llaves del usuario, cifrada). Además la llave está atada al sitio web que la creó, así que una página falsa no puede usarla: por eso resiste el *phishing*. El **NIST** (*National Institute of Standards and Technology*, instituto de normas de Estados Unidos) clasifica el envío de códigos por la red telefónica como un autenticador **restringido** en su guía **SP** 800-63B-4 (*Special Publication*, publicación especial): se puede usar, pero avisando los riesgos y ofreciendo otra opción.

> **Laboratorio interactivo: Qué factor pide cada caso**
>
> Pide un saldo, una transferencia a un tercero nuevo y un cambio de clave, desde un celular conocido y desde uno nuevo. Antes de cada pedido, apuesta qué factores te va a exigir.
>
> Se usa en la página: https://aaramirez.github.io/banca/09-banca-en-linea-y-app.html#09-lab-1

Lo que casi todos los bancos hacen es **ajustar la prueba al riesgo** (*risk-based* o *step-up authentication*): ver el saldo pide poco; transferir a una persona nueva pide más; cambiar la clave o el celular pide lo máximo. También pesa el contexto: un aparato desconocido, un país nuevo, una hora rara.

*Diagrama: **La prueba sube con el riesgo.** Tres escalones: consultar (basta desbloquear la app en un celular conocido), mover dinero a alguien nuevo (biometría más aprobación de la operación), cambiar la clave o el celular (dos factores más revisión de identidad y espera). La altura del escalón es lo que se le pide a Patricia.* ([ver el diagrama](https://aaramirez.github.io/banca/09-banca-en-linea-y-app.html#09-diagrama-3))

### Práctica (en la terminal): Genera un código de un solo uso como lo hace tu celular

Con Python y solo su biblioteca estándar vas a calcular un código **TOTP** (**RFC** 6238; un **RFC**, *Request for Comments*, es un documento de norma de Internet) y compararlo con el ejemplo oficial. Guarda este programa como `totp.py`.

```
import hmac, struct, hashlib, time

def totp(secreto, t, digitos=8, paso=30):
    contador = struct.pack(">Q", t // paso)
    mac = hmac.new(secreto, contador, hashlib.sha1).digest()
    i = mac[-1] & 0x0F
    numero = struct.unpack(">I", mac[i:i + 4])[0] & 0x7FFFFFFF
    return str(numero % 10 ** digitos).zfill(digitos)

clave = b"12345678901234567890"
print("prueba del RFC :", totp(clave, 59))
print("ahora          :", totp(clave, int(time.time()), 6))
```

```
# Windows
python totp.py

# macOS y Linux
python3 totp.py
```

1. Ejecútalo: la primera línea debe coincidir con el vector del anexo B del [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238) para el segundo 59 (`94287082`).
2. Ejecútalo varias veces en un minuto y mira cuándo cambia el segundo código.

**Qué observar:** el secreto no viaja en cada uso: cada lado calcula el código por separado, con ese secreto y la hora, y el banco compara el que escribes. Cambia cada 30 segundos, y eso es lo que limita el daño si alguien lo ve. El secreto de este ejemplo es público: nunca uses uno de verdad en un archivo de prueba.

## Biometría del celular: por qué el banco nunca recibe tu cara

Cuando Patricia «entra con el rostro», su foto no viaja al banco. El celular compara lo que ve la cámara con una **plantilla** (*biometric template*) guardada en una zona protegida de su procesador (en los iPhone, el *Secure Enclave*; en Android, un entorno de ejecución seguro). Si coincide, el celular **desbloquea una clave** que sí sirve para firmar, y lo que llega al banco es la firma, no la cara. Apple documenta que esos datos no salen del aparato ni van en los respaldos.

*Diagrama: **El rostro abre la llave; la llave firma.** El banco manda un desafío. El celular compara el rostro contra la plantilla local, desbloquea la clave privada, firma el desafío y devuelve la firma. El banco la comprueba con la clave pública que guardó al enrolar. En ningún mensaje hay una imagen de la cara.* ([ver el diagrama](https://aaramirez.github.io/banca/09-banca-en-linea-y-app.html#09-diagrama-4))

Dos cosas que conviene distinguir. La biometría del celular confirma que quien sostiene el aparato es alguien enrolado **en ese aparato**, no que sea la persona que abrió la cuenta: si Patricia deja que su hermano registre su huella, él podría abrir su app, salvo que la app invalide la clave al añadirse una huella. Por eso, al enrolar un celular, el banco verifica la identidad de otra manera: con una **prueba de vida** (*liveness detection*), que detecta que hay una persona real presente y no una foto ni un video, y con la **verificación facial** (*face matching*), que compara esa cara con la foto del documento, con sus propias reglas de datos (capítulo [Clientes y cuentas](https://aaramirez.github.io/banca/03-clientes-y-cuentas.html)). Y la biometría no se puede cambiar como una clave si se filtra, por eso la que usa el celular no se centraliza.

## Sesiones, tokens y el dispositivo de confianza

Si la app pidiera el rostro en cada pantalla, nadie la usaría. Al identificarte, el banco crea una **sesión** (*session*) y la representa con un **token** (un pase firmado) de vida corta. Con él se hacen las consultas. Cuando vence, se renueva en silencio con otro token de vida más larga, guardado cifrado en el celular, siempre que el aparato sea el mismo.

El **dispositivo de confianza** (*trusted device*) es un celular que el banco ya conoce: tiene registrada la clave que se creó al enrolarlo y algunas señales de su estado (si está manipulado, por ejemplo). Desde él, las consultas piden poco; desde uno nuevo, casi todo. La app pide el rostro «a veces» por eso: cuando la sesión venció, cuando lleva un rato sin uso, o cuando la operación lo merece.

Las sesiones también se cierran solas por inactividad y se pueden cerrar todas desde otro aparato. Los ataques a sesiones están en [Autenticación y sesiones](https://aaramirez.github.io/seguridad-informatica/08-autenticacion-y-sesiones.html).

## El enrolamiento del celular y el robo de SIM

**Enrolar** (*device enrollment* o *binding*) es vincular un celular concreto a Patricia: la app crea un par de claves dentro del aparato y el banco guarda la pública junto con su ficha. A partir de ahí el número de teléfono es un dato de contacto, no la prueba de identidad.

Esa distinción es la defensa contra el **robo de SIM** (*SIM swap*): el estafador convence o soborna a alguien de la operadora para pasar el número de la víctima a una tarjeta **SIM** (*Subscriber Identity Module*, el chip que identifica la línea en el teléfono) suya (por eso el mismo riesgo aparece en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/07-segundo-factor-y-llaves-de-acceso.html)). Desde ese momento recibe sus llamadas y SMS.

> **Laboratorio interactivo: Cambio de teléfono**
>
> Recorre el reenrolamiento de Patricia y después intenta lo mismo como un estafador que duplicó su SIM. Cambia qué controles tiene el banco y mira cuándo el estafador entra.
>
> Se usa en la página: https://aaramirez.github.io/banca/09-banca-en-linea-y-app.html#09-lab-3

Si el banco confiara en el SMS para cambiar de teléfono, ahí se acaba todo. Con enrolamiento fuerte, el SMS no alcanza: hace falta además una prueba de identidad y, mejor, la aprobación del aparato anterior.

El reenrolamiento honesto de Patricia combina señales:

1. Documento y prueba de vida, comparados con los del alta.
2. Aprobación desde el celular viejo, si lo tiene.
3. Consulta a la operadora si el número cambió de SIM hace poco, donde esa consulta existe.
4. Una **espera** antes de permitir operaciones grandes o cambiar más datos.
5. Un aviso al aparato y correo anteriores: «se registró un teléfono nuevo, si no fuiste tú, avísanos».

Es lo que pasó la noche del robo: a las 23:05, quien encontró la cartera llamó al centro de contacto haciéndose pasar por Patricia para cambiar el celular registrado, y el cambio exigía aprobarlo en la app de su teléfono, que ella todavía tenía. La historia de esa llamada, con el agente Gabriel, está en [Seguridad, cumplimiento y continuidad](https://aaramirez.github.io/call-center/13-seguridad-cumplimiento-y-continuidad.html), de Cómo funciona un call center.

*Diagrama: **Cambiar de celular, con y sin trampa.** Arriba, Patricia: documento, prueba de vida y aprobación desde el teléfono anterior; el nuevo queda enrolado y empieza con un tope. Abajo, el estafador con el SIM duplicado: recibe el SMS, pero su cara no coincide con la del documento ni tiene el teléfono anterior, así que se rechaza y Patricia recibe un aviso.* ([ver el diagrama](https://aaramirez.github.io/banca/09-banca-en-linea-y-app.html#09-diagrama-5))

### Práctica (en el navegador): Crea una llave de acceso de prueba, sin usar tu huella

En Chrome o Edge puedes crear una llave de acceso de prueba con un autenticador virtual, sin registro y sin usar tu huella.

1. Abre [webauthn.io](https://webauthn.io/) y las herramientas de desarrollador (F12).
2. En el menú de las herramientas elige *More tools* (Más herramientas) y *WebAuthn*. Activa *Enable virtual authenticator environment* y agrega un autenticador (protocolo `ctap2`, transporte `internal`).
3. Escribe un nombre inventado en la página y pulsa *Register*; luego *Authenticate*.
4. Mira la tabla de credenciales del panel *WebAuthn* después de cada paso.

**Qué observar:** al registrar aparece una credencial atada al sitio `webauthn.io`, con su identificador y su contador de firmas, que sube al autenticar. El sitio recibió la clave pública; la privada quedó en el autenticador. Al terminar, desactiva el entorno virtual: la credencial desaparece.

## Notificaciones: de seguridad, transaccionales y de venta

El banco avisa por tres canales: **notificación push** (*push notification*, que llega a la app a través de los servicios de Apple (**APNs**, *Apple Push Notification service*) o de Google (**FCM**, *Firebase Cloud Messaging*)), **SMS** y **correo**. Los avisos son de tres tipos, y mezclarlos es un error:

| Tipo | Ejemplo | Regla de diseño |
|---|---|---|
| **De seguridad** | «Nuevo celular registrado», «intento de ingreso» | No se pueden apagar y llegan por más de un canal |
| **Transaccional** | «Compra de 86,40 en Supermercados La Plaza» | Al instante, con monto, comercio y hora |
| **De venta** | «Tienes un crédito preaprobado» | Con permiso y fácil de apagar |

Una notificación no es la prueba de nada: se puede imitar. El mensaje de seguridad nunca pide claves ni trae enlaces a formularios; invita a abrir la app. Patricia sabe que su banco nunca le pedirá la clave por SMS, y eso vale más que cualquier filtro. Que el aviso llegue tarde o no llegue no puede detener el pago: sale por una cola, como vimos en [Integración](https://aaramirez.github.io/banca/07-integracion.html).

## Disponibilidad y versiones: el banco que no puede cerrar los domingos

La app no tiene horario. Sin embargo, Banco Ejemplo cierra el día en su core de 23:30 a 03:30 (capítulo [El core bancario](https://aaramirez.github.io/banca/06-core-bancario.html)). Para que la app siga, los bancos separan lo que necesita el core de lo que puede atenderse con copias o con la capa de canales: se consulta un saldo «al corte», se autorizan compras contra una posición temporal y los asientos se registran después.

Las **ventanas de mantenimiento** (*maintenance windows*) se avisan antes, a horas de poco uso, y se prefieren los **despliegues progresivos** (*rolling* o *canary releases*): se actualiza una parte de los servidores, se mira que todo siga bien y se sigue con el resto. Si la disponibilidad fuera de 99,9 %, se pierden unos 44 minutos al mes; con 99,99 %, algo más de 4.

El otro problema es el de las **versiones viejas**: el celular de alguien todavía tiene la app de hace dos años. El BFF tiene que seguir entendiéndola, pero no para siempre: se define una versión mínima, y cuando una es insegura se **obliga a actualizar** (*forced update*). Por eso los cambios de las **API** (*Application Programming Interface*, la puerta de un programa para otros programas) agregan campos en vez de quitarlos, y las funciones nuevas se encienden con **interruptores** (*feature flags*) desde el servidor, sin publicar una app nueva.

De aquí te llevas cómo está armado el canal y cómo se prueba la identidad. El diseño de experiencias, el recorrido digital completo y la omnicanalidad de fondo están en [Banca digital y omnicanal](https://aaramirez.github.io/banca-digital/temario.html).

> **Un caso real.** Un banco de la región permitía reenrolar un celular con un código enviado por SMS al número registrado. Aparecieron casos en que el número había pasado a otra SIM pocos días antes. La respuesta fue exigir documento y prueba de vida para todo celular nuevo, avisar al correo anterior y bloquear durante un día las transferencias a destinatarios nuevos. Subieron las llamadas al centro de contacto las primeras semanas, así que el guion y las ayudas en pantalla se reescribieron antes de medir el resultado.

> **En la práctica.** Cuando pidas un cambio en la app, di para cada operación nueva qué riesgo tiene y qué pasa desde un celular desconocido. Y cuando diseñes un aviso, decide primero de qué tipo es: si es de seguridad, no puede depender de que el cliente lo tenga activado ni llevar un enlace.

**Lo que te llevas:** la misma identidad en todos los canales y más pruebas cuanto más riesgosa es la operación: la seguridad se ajusta al riesgo, no a la pantalla.

### Pruébate

- **¿Qué son las tres familias de factores? Da un ejemplo de cada una.**
  Respuesta: Algo que sabes (la clave), algo que tienes (el celular registrado) y algo que eres (la huella).
- **¿Por qué dos claves no son autenticación de dos factores?**
  Respuesta: Porque las dos son algo que sabes: quien obtiene una por engaño puede obtener la otra igual. Los factores deben ser de familias distintas.
- **¿Qué ventaja tiene un BFF para la app?**
  Respuesta: Junta las llamadas a varios servicios en una respuesta hecha para ese canal, aplica tiempos de espera y deja mostrar la pantalla aunque falle algo secundario.
- **¿Qué recibe el banco cuando entras con el rostro?**
  Respuesta: Una firma hecha con una clave del celular que se desbloqueó; no la imagen ni la plantilla del rostro.
- **¿Por qué duplicar la SIM no debería alcanzar para quedarse con la cuenta?**
  Respuesta: Porque el número no es la prueba de identidad: un celular nuevo exige documento y prueba de vida, aprobación desde el anterior y una espera, además del aviso.
- **¿Qué aviso no se debe poder apagar?**
  Respuesta: El de seguridad, como un celular nuevo registrado o un ingreso sospechoso.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre una llave de acceso sincronizada en la nube y una guardada en una llave física?
   Pista: busca «synced passkeys vs device-bound passkeys».
2. ¿Qué es la biometría de comportamiento y qué datos usa?
   Pista: mira el capítulo de biometría de comportamiento del curso de aprendizaje automático.
3. ¿Cómo sabe una app que el celular está «rooteado» o manipulado?
   Pista: busca «Play Integrity API» y «App Attest».
4. ¿Qué es el certificado fijado (*certificate pinning*) y qué riesgo tiene?
   Pista: busca «certificate pinning mobile apps».

### Para saber más

- [NIST SP 800-63B-4: autenticación y autenticadores (inglés)](https://pages.nist.gov/800-63-4/sp800-63b.html) · norma
- [Web Authentication, nivel 3, del W3C (inglés)](https://www.w3.org/TR/webauthn-3/) · norma
- [RFC 6238: contraseñas de un solo uso basadas en el tiempo (inglés)](https://www.rfc-editor.org/rfc/rfc6238) · norma
- [Seguridad de la biometría en Apple Platform Security (inglés)](https://support.apple.com/guide/security/sec067eb0c9e/web) · referencia
- [Autenticación biométrica en Android (inglés)](https://developer.android.com/identity/sign-in/biometric-auth) · referencia
- [El patrón Backends for Frontends (inglés)](https://learn.microsoft.com/en-us/azure/architecture/patterns/backends-for-frontends) · lectura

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

---

# Voz, mensajería, agentes y omnicanalidad

*Domingo, 22:40: a Patricia le roban la cartera. No abre la app, llama. Este capítulo recorre los canales que no son una pantalla con datos: la banca por teléfono, WhatsApp, el corresponsal de la farmacia y los menús de un celular sin internet, y cómo todos pueden contar la misma historia.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/11-voz-mensajeria-y-agentes.html.

Domingo 18 de abril de 2027, 22:40. Patricia Rojas sale de un restaurante y nota que no tiene la cartera. Dentro iba su tarjeta de crédito terminada en **4417**. No abre la app ni busca una oficina, que además está cerrada: marca el **0800-555-0200** de Banco Ejemplo. En segundos la contesta un menú, después una persona llamada **Gabriel**, y la tarjeta queda bloqueada antes de que nadie pueda usarla por internet a las 22:42.

La llamada entera, con sus segundos, sus sistemas y su centro de contacto, está contada en [La llamada de punta a punta](https://aaramirez.github.io/call-center/02-la-llamada-de-punta-a-punta.html) del curso de call center. Aquí la miramos desde el banco: qué canales existen además de la app, qué se puede hacer en cada uno y cuánto confiar en quien está del otro lado.

*Diagrama: **El bloqueo de Patricia, visto desde el banco.** Cuatro participantes: Patricia, el IVR de Banco Ejemplo, Gabriel y el sistema de tarjetas (el que sabe qué tarjeta está activa). ① Llama y el IVR reconoce su número. ② Le pide el documento. ③ Le ofrece bloquear la tarjeta 4417 o hablar con un asesor; elige el asesor. ④ Gabriel recibe la ficha con la identidad ya validada. ⑤ Ordena el bloqueo al sistema de tarjetas. ⑥ A las 22:42 un intento de compra por internet llega al mismo sistema y se rechaza.* ([ver el diagrama](https://aaramirez.github.io/banca/11-voz-mensajeria-y-agentes.html#11-diagrama-1))

## Banca telefónica: el menú de voz, el reconocimiento de voz y el paso a una persona

La **banca telefónica** (*phone banking*) es el canal más antiguo de los que funcionan a distancia, y sigue vivo porque no pide nada al cliente salvo un teléfono. Su primera cara es el **IVR** (*Interactive Voice Response*, respuesta de voz interactiva): el sistema que contesta, habla y entiende lo que se teclea o se dice. Cómo está hecho, cómo se diseña el árbol y cómo se mide está en el capítulo [IVR](https://aaramirez.github.io/call-center/04-ivr.html) del curso de call center.

Para el banco, el IVR hace tres cosas:

1. **Identificar.** El número que llama y el documento que se teclea dicen quién dice ser.
2. **Resolver lo simple.** Saldo, últimos movimientos, bloqueo de una tarjeta.
3. **Entregar lo demás a una persona**, con lo que ya averiguó, para que el agente no pregunte de nuevo.

Se puede contestar con **tonos** (*DTMF*, *Dual-Tone Multi-Frequency*, cada tecla es la suma de dos tonos) o con **reconocimiento de voz** (*speech recognition*): «diga bloquear tarjeta». El reconocimiento ayuda a quien tiene las manos ocupadas, pero falla con ruido, y la voz sirve también para suplantar, como verás abajo.

Para un robo, la regla de diseño es clara: **la opción urgente no puede estar escondida**. Si bloquear una tarjeta está tres niveles abajo del menú «consultas», cada segundo de la cliente es un segundo de quien se llevó la cartera.

> **Imagínalo así.** El menú de voz es el mostrador de la farmacia cuando hay fila. Si quien necesita algo urgente tiene que esperar a que se atiendan diez consultas sobre horarios, algo está mal en la fila: conviene una ventanilla aparte para las urgencias.

> **Laboratorio interactivo: Diseña el árbol y cronometra el robo**
>
> Ordena las opciones del menú, decide qué averigua el sistema antes de preguntar y simula la llamada de Patricia. Antes de simular, apuesta cuántos pasos tarda en quedar bloqueada la tarjeta. Luego acórtalo.
>
> Menú principal (la tecla es la posición). Ordénalo con las flechas. «Tarjetas» abre un submenú: 1 activar, 2 límites, 3 bloquear por robo.
>
> Se usa en la página: https://aaramirez.github.io/banca/11-voz-mensajeria-y-agentes.html#11-lab-1

## Autenticar por teléfono: preguntas, códigos, biometría de voz y voces clonadas

**Identificar** es saber quién dice ser el que llama; **autenticar** (*authenticate*) es comprobarlo. Por teléfono no se puede mirar el rostro ni el documento, así que se juntan **factores**:

| Factor | Ejemplo por teléfono | Punto débil |
|---|---|---|
| Algo que sabes | clave del teléfono, pregunta sobre un movimiento reciente | el ladrón con la cartera sabe el documento y la fecha de nacimiento |
| Algo que tienes | código de un solo uso (*one-time password*, OTP) al celular o aprobación en la app | si le duplicaron la **SIM** (*Subscriber Identity Module*, el chip de la línea), el **SMS** (*Short Message Service*, mensaje de texto) llega al ladrón |
| Algo que eres | **biometría de voz** (*voice biometrics*): comparar con una huella de voz guardada | una voz clonada puede engañar |

La **voz clonada** (*voice cloning*) es una imitación hecha con inteligencia artificial a partir de pocos segundos de audio. El informe del **IC3** (*Internet Crime Complaint Center*, centro de denuncias de delitos por Internet) del **FBI** (*Federal Bureau of Investigation*, la policía federal de Estados Unidos) citado en el capítulo anterior ya menciona su uso para pedir transferencias. Los proveedores añaden **detección de vida** (*liveness detection*) para descubrir voces sintéticas, pero es una carrera: ningún banco debería dar una operación de alto riesgo solo porque la voz suena bien.

Por eso la regla es **autenticación proporcional al riesgo**: bloquear una tarjeta pide poco, porque protege al cliente aunque la pida otro; cambiar el celular registrado pide mucho. El domingo, a las 23:05, alguien llama haciéndose pasar por Patricia para cambiar el celular: el flujo exige aprobar en la app, que está en el teléfono de ella, y ahí se queda. El detalle está en [Seguridad, cumplimiento y continuidad](https://aaramirez.github.io/call-center/13-seguridad-cumplimiento-y-continuidad.html).

## Mensajería y asistentes: WhatsApp como canal

El lunes, Patricia escribe al banco por **WhatsApp** para preguntar por la tarjeta nueva. Una app de mensajes es un canal cómodo: el número de teléfono ya está verificado por la plataforma, la conversación queda escrita y se puede contestar cuando haya tiempo.

Qué conviene y qué no:

| Se puede | No conviene o no se puede |
|---|---|
| avisar de movimientos y envíos, con plantillas aprobadas | pedir el número completo de la tarjeta, de la cuenta o del documento: la política de WhatsApp Business lo prohíbe |
| preguntar horarios, estado de un pedido, oficinas | aprobar pagos de alto monto solo con el chat |
| consultar saldo tras verificar al cliente | dar consejos o condiciones que el banco no puede sostener |

El **asistente** automático (*chatbot*) atiende la primera parte y, cuando no puede, pasa la conversación a una persona con el resumen. Construirlo es tema de [Chatbots empresariales](https://aaramirez.github.io/chatbots-empresariales/temario.html), y cómo reparte un centro de contacto los mensajes junto a las llamadas está en [Omnicanalidad](https://aaramirez.github.io/call-center/10-omnicanalidad.html).

Para el banco hay además un riesgo que no es del canal sino de la imagen: **la suplantación**. Alguien escribe desde un número que parece del banco y pide el código recién recibido. La regla para el cliente es la misma en todos los canales: el banco nunca te pide que le leas un código.

## Corresponsales no bancarios: el banco en la farmacia o la bodega

Patricia trabaja en una sucursal de **Farmacias Ejemplo**, y esa sucursal es, además de farmacia, un **corresponsal no bancario** (*banking agent* o *correspondent*): un comercio que, por contrato con el banco, recibe depósitos, entrega efectivo y cobra servicios. El cliente no entra a una oficina: entra a la farmacia.

El comercio usa un **terminal del agente** (*agent terminal*), que puede ser un punto de venta, una tableta o una app, conectado al banco. La operación se ve como dos movimientos espejo:

- **Depósito** (*cash-in*): el cliente entrega billetes y el banco le abona. El mismo monto se **debita** de la cuenta del comercio: el comercio se quedó con el efectivo y «compra» ese dinero electrónico.
- **Retiro** (*cash-out*): el comercio entrega billetes de su caja y el banco le **abona** a su cuenta; al cliente se le debita.

*Diagrama: **Depósito y retiro en un corresponsal.** Dos filas. En el depósito, el cliente entrega 100 en billetes a la farmacia, el terminal avisa al banco, el banco abona 100 al cliente y debita 100 de la cuenta del corresponsal. En el retiro ocurre lo contrario: el cliente recibe 100 en billetes, el banco debita su cuenta y abona 100 a la farmacia. En las dos, el efectivo de la caja y el saldo del corresponsal se mueven en direcciones opuestas.* ([ver el diagrama](https://aaramirez.github.io/banca/11-voz-mensajeria-y-agentes.html#11-diagrama-2))

De aquí salen los dos límites que manejan el canal:

- **Cupo** o **saldo del corresponsal** (*float*): con cuánto dinero electrónico puede recibir depósitos. Si se le agota, no puede aceptar más, aunque la caja esté llena.
- **Efectivo en caja:** cuánto puede entregar. Si se le agota, no puede pagar retiros aunque su cuenta esté llena.

A esto se suman límites por operación y por día, comisiones para el comercio, seguro y monitoreo de fraude: un corresponsal que hace decenas de depósitos justo por debajo del umbral de reporte merece una mirada de [prevención de lavado](https://aaramirez.github.io/banca/24-prevencion-de-lavado.html). Para mucha gente en zonas sin oficina, este es **el banco**.

### Práctica (en el navegador): La liquidez de un corresponsal en una hoja de cálculo

En una hoja de cálculo en línea, calcula cuándo se queda sin cupo la farmacia un sábado. Empieza con un cupo (saldo en el banco) de 600 y una caja con 500 en billetes. Las operaciones del día, en orden: depósito 300, depósito 250, retiro 100, depósito 200, retiro 400, depósito 150, retiro 200.

1. Crea las columnas A a E: operación, monto, cupo, caja y aceptada. En la fila 2 pon el cupo inicial (600) y la caja inicial (500); las operaciones van desde la fila 3.
2. En la celda E3 escribe `=SI(A3="depósito";C2>=B3;D2>=B3)`: un depósito necesita cupo y un retiro, billetes.
3. En C3 escribe `=SI(E3;SI(A3="depósito";C2-B3;C2+B3);C2)` y en D3, `=SI(E3;SI(A3="depósito";D2+B3;D2-B3);D2)`. Cópialas hacia abajo.
4. Cambia el orden de las operaciones y vuelve a mirar.

**Qué observar:** con el orden dado, el depósito de 200 se rechaza porque el cupo solo llega a 150, aunque en la caja hay 950 en billetes. El mismo conjunto de operaciones puede pasar entero o fallar según el orden. Por eso el banco ofrece recargar el cupo desde la cuenta del comercio durante el día.

## USSD y SMS donde no hay datos: los menús de `*123#`

No todos tienen un teléfono con internet. El **USSD** (*Unstructured Supplementary Service Data*, datos suplementarios no estructurados) es la función de la red móvil que permite marcar `*123#` y conversar con un menú de texto, incluso en el celular más sencillo. No es un SMS: es una **sesión** que se abre, se responde y se cierra en el momento; si tardas demasiado, el operador la corta. Cada pantalla admite como máximo 182 caracteres.

El SMS es distinto: se guarda y se reenvía, sirve para avisos y códigos, y no es un diálogo en vivo.

*Diagrama: **Una consulta de saldo por USSD.** Cuatro participantes: el celular, la red del operador, la pasarela USSD y el banco. ① El cliente marca `*123#`. ② La red abre una sesión y la pasarela pide el menú al banco. ③ El menú vuelve a la pantalla. ④ El cliente elige «1. Saldo» y teclea su **PIN** (*Personal Identification Number*, número de identificación personal). ⑤ El banco comprueba el PIN y contesta el saldo. ⑥ La sesión se cierra. Todo ocurre por la señalización de la red móvil, no por internet.* ([ver el diagrama](https://aaramirez.github.io/banca/11-voz-mensajeria-y-agentes.html#11-diagrama-3))

Sobre USSD se construyeron muchas **billeteras móviles** (*mobile money*): el número del teléfono es la cuenta y una red de agentes convierte billetes en saldo. La asociación de operadores **GSMA** contó **2 300 millones** de cuentas registradas de dinero móvil en 2025, sobre todo en África subsahariana y Asia.

> **Laboratorio interactivo: Un menú `*123#` en un celular básico**
>
> Marca el código, consulta el saldo o envía dinero y mira qué viaja por la red del operador en cada paso. Antes de enviar tu PIN, apuesta quién lo puede leer en el camino.
>
> Cliente con un celular básico. PIN de prueba: 1234. Saldo de ejemplo: 240,00.
>
> Se usa en la página: https://aaramirez.github.io/banca/11-voz-mensajeria-y-agentes.html#11-lab-2

Sus límites: la seguridad depende de la red móvil y del PIN; el texto no viaja cifrado de extremo a extremo entre el celular y el banco; y quien duplica la SIM puede quedarse con la línea. Por eso se combinan PIN, montos límite y monitoreo. Los operadores y sus redes están en [Cómo funciona un telco](https://aaramirez.github.io/telco/).

## Omnicanalidad: empezar en un canal y terminar en otro sin repetir nada

**Multicanal** (*multichannel*) es estar en muchos canales; **omnicanal** (*omnichannel*) es que todos sean puertas a **una misma historia del cliente**. El lunes de Patricia lo muestra: a las 8:15 escribe por WhatsApp y pide que la tarjeta nueva llegue a su oficina; a las 12:30 confirma por el chat web; a las 18:00 llama para pagar una factura, y Gabriel ve todo lo anterior y le ofrece activar una tarjeta virtual en la app. Si cada canal fuera un mundo aparte, contaría la historia tres veces.

Para que funcione hacen falta, del lado del banco:

- un **identificador único del cliente** (el del maestro de clientes, ver [Clientes y cuentas](https://aaramirez.github.io/banca/03-clientes-y-cuentas.html));
- un **caso** con número, estado y compromisos que todos los canales lean y escriban;
- una bandeja para el agente con la historia completa y un sistema que reparta los contactos.

*Diagrama: **Todos los canales, una sola historia.** A la izquierda, las puertas: oficina, corresponsal, app, teléfono, mensajería y USSD. A la derecha, los mismos servicios del banco: identidad, casos y cuentas. En el medio, la capa de canales. Lo que el cliente hace en una puerta queda disponible en las demás.* ([ver el diagrama](https://aaramirez.github.io/banca/11-voz-mensajeria-y-agentes.html#11-diagrama-4))

## Qué operación conviene en cada canal: costo, riesgo y alcance

No todos los canales sirven para todo. Se decide con tres preguntas: **cuánto cuesta** atender la operación allí, **cuánto se puede confiar** en que sea el cliente y **quién tiene acceso**. Un canal barato pero poco seguro no sirve para una operación riesgosa, y uno seguro pero lejano no sirve para quien no llega.

| Operación | Canal que suele convenir | Por qué |
|---|---|---|
| Ver saldo | app, IVR, USSD | bajo riesgo, muy frecuente |
| Bloquear tarjeta | app e IVR con opción de agente | urgente; protege al cliente |
| Depositar efectivo | corresponsal, cajero, oficina | hay billetes de por medio |
| Cambiar el celular registrado | oficina o app con biometría | alto riesgo, el teléfono no basta |
| Reclamar un cargo | chat o llamada con caso | conversación y registro |

El [cajero automático](https://aaramirez.github.io/banca/14-cajeros-automaticos.html) tiene su capítulo en la parte 4.

*Diagrama: **Cinco canales en tres ejes.** Cada fila es un canal y las columnas son costo por operación, confianza en la identidad y alcance, con una barra relativa de 1 a 5. Valores ilustrativos del curso, no de un banco real: la oficina cuesta más y confía más; el IVR es barato pero con identidad más débil; el USSD llega a celulares sin datos.* ([ver el diagrama](https://aaramirez.github.io/banca/11-voz-mensajeria-y-agentes.html#11-diagrama-5))

> **Laboratorio interactivo: Mezcla de canales: costo y fraude esperado**
>
> Reparte las operaciones de un mes entre cinco canales y mira cuánto cuesta y cuánto fraude se espera. Antes de mover, apuesta qué pasa con el costo y con el fraude si pasas clientes de la oficina a la app. Los valores son de ejemplo.
>
> 100 000 operaciones en un mes. Los pesos se ajustan a 100 % automáticamente.
>
> Costos por operación de oficina (4,00), app (0,05) e IVR (0,30) como en el capítulo 9; los de corresponsal (1,00) y mensajería (0,60) son supuestos, igual que las tasas y pérdidas de fraude. Cada banco mide los suyos.
>
> Se usa en la página: https://aaramirez.github.io/banca/11-voz-mensajeria-y-agentes.html#11-lab-3

> **Un caso real.** Un banco de la región abrió los corresponsales para descongestionar sus oficinas y midió solo cuántas operaciones salían de ellas. En las primeras semanas, varios comercios dejaron de aceptar depósitos a media tarde porque se les agotaba el cupo, y los clientes volvían a las oficinas. La solución no fue comprar más terminales: fue un aviso automático de cupo bajo y una recarga programada desde la cuenta del comercio antes de la hora punta.

> **En la práctica.** Antes de lanzar una operación en un canal nuevo, pregúntate quién la pide, con qué factor se comprueba su identidad, qué pasa si la línea se corta a la mitad (¿se repite el pago?) y dónde queda registrada para que el siguiente canal la vea. Lo último es lo que se suele olvidar.

**Lo que te llevas:** cada operación en el canal más barato que sea seguro para ella, con la misma identidad y la misma historia del cliente en todos.

La omnicanalidad a fondo está en [Banca digital y omnicanal](https://aaramirez.github.io/banca-digital/temario.html), y el centro de contacto, en [Cómo funciona un call center](https://aaramirez.github.io/call-center/temario.html): de este capítulo te llevas qué puede hacer cada canal y cuánto confiar en él; allá encontrarás cómo se diseñan y se operan.

### Pruébate

- **¿Por qué bloquear una tarjeta por teléfono pide menos pruebas que cambiar el celular registrado?**
  Respuesta: Bloquear protege al cliente aunque lo pida un impostor, que no gana dinero con eso. Cambiar el celular le daría al impostor el control de la confirmación de identidad.
- **¿Qué pasa en la cuenta de un corresponsal cuando recibe un depósito en efectivo?**
  Respuesta: Se debita el monto de su cuenta (baja su cupo) y sube el efectivo en su caja; al cliente se le abona.
- **¿En qué se diferencia USSD de SMS?**
  Respuesta: USSD es una sesión en vivo, de ida y vuelta, que se abre y se cierra; SMS es un mensaje que se guarda y se reenvía.
- **¿Por qué la biometría de voz no basta para una operación de alto riesgo?**
  Respuesta: Porque una voz clonada con inteligencia artificial puede imitar a la persona; se combina con otro factor, como aprobar en la app.
- **¿Qué tres cosas necesita un banco para que el cliente no repita su historia al cambiar de canal?**
  Respuesta: Un identificador único del cliente, un caso común con su estado y compromisos, y una bandeja del agente con la historia completa.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es STIR/SHAKEN y qué parte del problema del número falso resuelve?
   Pista: busca «STIR SHAKEN caller ID».
2. ¿Cómo funciona SIM Toolkit y en qué se diferencia de un menú USSD?
   Pista: busca «SIM application toolkit mobile banking».
3. ¿Qué límites pone tu país a las operaciones de un corresponsal no bancario?
   Pista: busca la norma del supervisor sobre corresponsales o agentes bancarios.
4. ¿Qué pasa en las redes 4G y 5G con USSD, que nació para la telefonía de circuitos?
   Pista: busca «USSD over IMS».

### Para saber más

- [3GPP TS 22.090: USSD, requisitos del servicio (inglés)](https://www.3gpp.org/dynareport/22090.htm) · norma
- [Política de mensajería para empresas de WhatsApp (inglés)](https://business.whatsapp.com/policy) · referencia
- [Dinero móvil en 2025, nota de prensa de la GSMA (inglés)](https://www.gsma.com/newsroom/press-release/mobile-money-accounted-for-2-trillion-in-transactions-in-2025-doubling-since-2021-as-active-accounts-continue-to-grow/) · lectura
- [La llamada de punta a punta, de Cómo funciona un call center](https://aaramirez.github.io/call-center/02-la-llamada-de-punta-a-punta.html) · lectura
- [Omnicanalidad: chat, correo, WhatsApp y la misma historia](https://aaramirez.github.io/call-center/10-omnicanalidad.html) · lectura

---

# Tarjetas y redes de tarjetas: emisor, adquirente, procesador y red

*Patricia paga 86,40 en el supermercado y en un par de segundos el terminal dice «aprobada». En ese instante nadie movió dinero: solo hubo una promesa. Este capítulo presenta a quienes participan, cómo la red sabe a quién preguntar, quién cobra cada centavo y qué pasa cuando la clienta desconoce una compra.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/12-tarjetas-y-redes.html.

Sábado 6 de marzo de 2027. Patricia hace la compra de la semana en **Supermercados La Plaza**: 86,40 dólares. Introduce su tarjeta de débito, la `4555 0110 5862 2208`, teclea el **PIN** (*Personal Identification Number*, número de identificación personal) y, antes de que el cajero termine de guardar las bolsas, la pantalla dice **Aprobada**. El dinero no salió todavía de su banco hacia el supermercado. Lo que ocurrió es que una cadena de sistemas se preguntó, en menos de dos segundos, si podía confiar en esa compra, y apartó el monto de su saldo.

*Diagrama: **El modelo de cuatro partes en la compra de Patricia.** Abajo, las dos personas: la tarjetahabiente (Patricia) y el comercio (Supermercados La Plaza). Arriba, sus bancos: a la izquierda el emisor, Banco Ejemplo, con su procesador, Procesadora Ejemplo; a la derecha el adquirente, Adquirencia Ejemplo. En medio, la red de la tarjeta (Visa como ejemplo del mercado). Las flechas continuas son el mensaje de la autorización, que va del comercio al emisor y vuelve; las punteadas son el dinero, que viaja días después.* ([ver el diagrama](https://aaramirez.github.io/banca/12-tarjetas-y-redes.html#12-diagrama-1))

## El modelo de cuatro partes: tarjetahabiente, comercio, adquirente y emisor

Para pagar con tarjeta hacen falta cuatro participantes y alguien que los conecte:

| Participante | Qué hace | En la compra de Patricia |
|---|---|---|
| **Tarjetahabiente** (*cardholder*) | tiene la tarjeta y ordena el pago | Patricia |
| **Comercio** (*merchant*) | vende y recibe el pago | Supermercados La Plaza |
| **Emisor** (*issuer*) | el banco que dio la tarjeta; decide si aprueba | Banco Ejemplo |
| **Adquirente** (*acquirer*) | la entidad que da servicio al comercio y le paga | Adquirencia Ejemplo |
| **Red** (*card network* o *scheme*) | pone las reglas y conecta emisores con adquirentes | Visa, como ejemplo; Mastercard es otra |

Los dos bancos no se conocen necesariamente, y el comercio no sabe nada del emisor. La red resuelve eso: cada uno se conecta a ella una sola vez, sigue sus reglas y puede hacer negocios con millones de otros. No presta el dinero ni es dueña de la cuenta: define el formato de los mensajes, los plazos, las disputas y cuánto se cobra.

> **Imagínalo así.** La red es como el correo internacional. No necesitas un acuerdo con cada país para mandar una carta: entregas la tuya al correo local, que sigue reglas comunes, y la recibe el correo del destino. Cada uno cobra su parte del servicio.

## El modelo de tres partes y las redes locales de débito

En el **modelo de tres partes** (*three-party*), una misma empresa hace de red, de emisor y de adquirente: emite la tarjeta, firma con el comercio y cobra todo. American Express es el ejemplo público clásico, aunque hoy también trabaja con bancos asociados. Como hay un solo actor, no necesita un *intercambio* entre bancos.

Muchos países tienen además una **red local de débito** (*domestic debit network*): un ***switch*** (conmutador: el sistema que recibe cada pago y lo envía al banco que corresponde) nacional que mueve los pagos con débito entre bancos sin salir del país, con sus propias reglas y comisiones. En el mundo de este curso esa pieza es **Red Enlace**, la red interbancaria y de cajeros. Una tarjeta puede llevar el logo de una red local y el de una internacional, y el adquirente o el comercio elegir por cuál enrutar según las reglas del país. Para el curso, la compra de Patricia va por la red internacional.

*Diagrama: **Tres formas de conectar a las partes.** Cuatro partes: emisor y adquirente son entidades distintas que se hablan por una red. Tres partes: una sola empresa emite y adquiere. Red local de débito: emisor y adquirente se hablan por un switch nacional. En las tres, el comercio y la clienta ven lo mismo: acercan la tarjeta y reciben una respuesta.* ([ver el diagrama](https://aaramirez.github.io/banca/12-tarjetas-y-redes.html#12-diagrama-2))

## El procesador: quien opera la tecnología por cuenta del otro

Operar tarjetas exige sistemas que funcionen día y noche, certificados por las redes y protegidos según normas estrictas. Por eso muchos bancos contratan un **procesador** (*processor*): una empresa que opera la tecnología **por cuenta** del emisor o del adquirente. Banco Ejemplo usa **Procesadora Ejemplo**: es ella la que recibe el mensaje de la red, verifica el PIN y el chip, aplica límites y consulta el motor de fraude, antes de preguntarle al **core** (*core banking system*, el sistema central que lleva las cuentas) del banco si hay saldo.

Contratar no traspasa la responsabilidad: ante el regulador y ante Patricia sigue respondiendo Banco Ejemplo. El procesador del lado adquirente hace lo propio con los terminales y el comercio. Cómo se procesa por dentro está en [Procesadores de tarjetas](https://aaramirez.github.io/procesadores-de-tarjetas/temario.html).

## Débito, crédito y prepago: de dónde sale el dinero

La tarjeta puede parecer igual; lo que cambia es el dinero que hay detrás.

| Tipo | De dónde sale | Cuándo | Ejemplo |
|---|---|---|---|
| **Débito** (*debit*) | de tu cuenta | se aparta al autorizar y se carga al compensar | la compra de 86,40 |
| **Crédito** (*credit*) | de un préstamo del banco, hasta un límite | se paga después, con o sin intereses | la tarjeta 4417, límite 3 000 |
| **Prepago** (*prepaid*) | de un saldo que se cargó antes | se descuenta del saldo cargado | una tarjeta de regalo o de viaje |

Patricia tiene dos tarjetas: la de débito y la de crédito (terminada en **4417**, límite 3 000, emitida en febrero de 2027). La segunda es un préstamo rotativo: el producto y su cobro están en [El crédito de punta a punta](https://aaramirez.github.io/banca/04-el-credito-de-punta-a-punta.html).

## El número de la tarjeta: BIN o IIN, Luhn y cómo la red sabe a quién preguntar

El número impreso o guardado en el chip se llama **PAN** (*Primary Account Number*, número principal de cuenta). No es arbitrario:

- Los primeros dígitos son el **BIN** (*Bank Identification Number*, número de identificación del banco), que hoy se llama formalmente **IIN** (*Issuer Identification Number*, número de identificación del emisor, norma ISO/IEC 7812). Dicen quién emitió la tarjeta. La revisión de 2017 lo alargó de seis a ocho dígitos, y Visa y Mastercard adoptaron los ocho dígitos a partir de abril de 2022; muchas tarjetas siguen con seis.
- Los dígitos del medio identifican la cuenta dentro del emisor.
- El último es el **dígito verificador** (*check digit*), que se calcula con el **algoritmo de Luhn**.

El BIN de ejemplo de Banco Ejemplo es **455501** (ficticio). Cuando el adquirente recibe la tarjeta, mira el BIN en una tabla, sabe qué red corresponde y la red sabe qué emisor. El primer dígito ya da una pista: las tarjetas Visa empiezan con 4 y muchas Mastercard con 5.

**Luhn** detecta errores de tecleo, no fraudes. Se hace así, de derecha a izquierda: se deja el último dígito tal cual, se **duplica** el siguiente (si pasa de 9, se le restan 9), y así alternando; se suma todo y la suma debe terminar en 0.

*Diagrama: **El número de Patricia, por partes.** El BIN 455501, la cuenta en el medio y el dígito verificador 8 al final. Debajo, el cálculo de Luhn: los dígitos, cuáles se duplican (en las posiciones alternas contando desde la derecha) y la suma, que termina en cero. Un número de ejemplo, ficticio.* ([ver el diagrama](https://aaramirez.github.io/banca/12-tarjetas-y-redes.html#12-diagrama-3))

> **Laboratorio interactivo: Luhn y BIN: ¿a quién pregunta la red?**
>
> Escribe un número de tarjeta (usa los de ejemplo, nunca una tarjeta real), adivina si el dígito verificador cuadra y luego verifica. El laboratorio tiene una pequeña tabla de BIN ficticios.
>
> Usa los ejemplos o inventa dígitos. **Nunca escribas una tarjeta real.**
>
> Se usa en la página: https://aaramirez.github.io/banca/12-tarjetas-y-redes.html#12-lab-3

### Práctica (en la terminal): Calcula el dígito verificador de Luhn en Python

Con Python 3, sin librerías. Guarda este código como `luhn.py` en una carpeta vacía y ejecútalo.

```
def luhn_ok(pan):
    suma = 0
    for i, c in enumerate(reversed(pan)):
        d = int(c)
        if i % 2 == 1:
            d *= 2
            if d > 9:
                d -= 9
        suma += d
    return suma % 10 == 0

for pan in ["4555011058622208", "4555011356984417", "4555011356984418", "4555011356984471"]:
    print(pan, "ok" if luhn_ok(pan) else "NO")
```

```
# Windows
py luhn.py

# macOS y Linux
python3 luhn.py
```

**Qué observar:** las dos tarjetas de Patricia pasan; la tercera, con un solo dígito cambiado, falla, y la cuarta, con dos dígitos intercambiados, también. Luhn detecta todos los errores de un solo dígito y casi todos los intercambios de vecinos (no detecta el de `09` por `90`). Pasar Luhn no significa que la tarjeta exista ni que tenga fondos.

## Autorización, compensación y liquidación: decir que sí en línea y mover el dinero después

Una compra con tarjeta tiene tres tiempos distintos:

1. **Autorización** (*authorization*): en línea, en segundos. El emisor responde si aprueba y **aparta** el monto del saldo disponible.
2. **Compensación** (*clearing*): después, en lote. El adquirente envía a la red el detalle de las ventas confirmadas; la red se lo reparte a cada emisor y calcula lo que cada uno debe.
3. **Liquidación** (*settlement*): se mueve el dinero. Los emisores pagan a la red el neto, la red paga a los adquirentes y el adquirente abona al comercio, descontando su comisión, según su contrato (por ejemplo al día siguiente).

*Diagrama: **Autorizar hoy, cobrar después.** Cinco participantes: terminal, adquirente, red, procesador y core. El sábado, en segundos, ① a ④ la solicitud va hasta el emisor, se comprueba la tarjeta, el fraude y el saldo, y ⑤ vuelve «aprobada». El core aparta 86,40. Al cierre del día, ⑥ el comercio envía su lote y el adquirente lo manda a la red. El día hábil siguiente, ⑦ la red calcula el neto y ⑧ el dinero se mueve. Entonces el apartado de Patricia se convierte en cargo definitivo.* ([ver el diagrama](https://aaramirez.github.io/banca/12-tarjetas-y-redes.html#12-diagrama-4))

El mensaje que viaja se llama **ISO 8583**, y sus campos se ven uno por uno en [ISO 8583](https://aaramirez.github.io/banca/13-iso-8583.html). En el código de respuesta, `00` es aprobada y `51`, fondos insuficientes. El motor de fraude del banco tiene **50 milisegundos** para opinar dentro de la autorización (ver [Detección de fraude](https://aaramirez.github.io/banca/23-deteccion-de-fraude.html)). En el viernes de quincena a las 19:00, Banco Ejemplo y su procesador llegan a unas 350 transacciones por segundo.

Si el terminal no recibe la respuesta, manda un **reverso** (*reversal*) para que el banco no deje apartado un dinero que la compra no usó. El mensaje de autorización y el apartado no son el cargo: el cargo final llega en la compensación, y puede diferir (un hotel o una estación de gasolina apartan un monto estimado y luego cobran el real).

> **Laboratorio interactivo: Sigue la compra del supermercado**
>
> Avanza la compra paso a paso: terminal, adquirente, red, emisor, respuesta y, el día siguiente, el archivo de compensación. Cambia la situación (saldo insuficiente, sospecha de fraude) y adivina en qué paso se corta antes de avanzar.
>
> Saldos y tiempos de ejemplo. Antes de avanzar, di en qué paso crees que se cortará.
>
> Se usa en la página: https://aaramirez.github.io/banca/12-tarjetas-y-redes.html#12-lab-1

## Quién cobra qué: tasa de descuento, intercambio y comisión de la red

El comercio no recibe los 86,40 completos. Paga una **tasa de descuento** (*merchant discount rate*, MDR) a su adquirente, y esa comisión se reparte:

- **Intercambio** (*interchange fee*): va del adquirente al **emisor**. Lo fija la red o la ley. Paga el riesgo, la emisión y los beneficios del tarjetahabiente. Es la parte más grande en muchos mercados.
- **Comisión de la red** (*scheme fee*): lo que cobra la red por usarla.
- **Margen del adquirente:** lo que le queda.

*Diagrama: **El reparto de 86,40, con valores de ejemplo.** El comercio entrega la compra y paga una tasa de descuento del 1,50 % (1,30); recibe 85,10. De esos 1,30, el intercambio (0,80 %, 0,69) va al emisor, la comisión de red (0,15 %, 0,13) a la red y el resto (0,48) se queda con el adquirente. Los porcentajes son inventados: cada contrato y cada país tienen los suyos.* ([ver el diagrama](https://aaramirez.github.io/banca/12-tarjetas-y-redes.html#12-diagrama-5))

Muchos países ponen topes al intercambio. La Unión Europea, por ejemplo, lo limitó en 2015 a 0,2 % en débito y 0,3 % en crédito para tarjetas de consumo (Reglamento (UE) 2015/751), y en Estados Unidos hay un tope para los emisores grandes de débito (*Regulation II*). En países sin tope, el comercio pequeño suele pagar más y negocia con menos fuerza.

> **Laboratorio interactivo: ¿Quién se queda con qué?**
>
> Mueve el monto, la tasa de descuento y el intercambio. Antes de mover, apuesta: si el intercambio baja, ¿quién gana? Luego mira cuánto reciben el comercio, el adquirente, la red y el emisor.
>
> Modelo simplificado: la red cobra al adquirente; en la práctica también cobra al emisor y hay cargos fijos.
>
> Se usa en la página: https://aaramirez.github.io/banca/12-tarjetas-y-redes.html#12-lab-2

## Contracargos y disputas: cuando la clienta desconoce una compra

Si Patricia ve en su estado una compra que no hizo, o un cargo repetido, **disputa** (*dispute*). El emisor investiga y, si la queja tiene fundamento, inicia un **contracargo** (*chargeback*): devuelve el dinero tomándolo del adquirente, que a su vez lo cobra al comercio. El comercio puede responder con pruebas (la **representación**, *representment*), y si no hay acuerdo, decide la red (**arbitraje**, *arbitration*).

Los plazos y los códigos de motivo los pone cada red y suelen contarse en meses desde la compra; conviene reclamar apenas se ve el cargo. Hay motivos típicos: fraude (no reconozco la compra), error de procesamiento (cargo duplicado o por otro monto) y disputas del consumidor (no llegó lo que compré).

*Diagrama: **El camino de un contracargo.** ① Patricia desconoce la compra y avisa a su banco. ② El emisor la investiga y abre el contracargo. ③ La red lo entrega al adquirente. ④ El adquirente pide pruebas al comercio. ⑤ Si el comercio prueba la compra, devuelve el caso con la representación; si no, pierde el dinero. ⑥ Si siguen en desacuerdo, la red arbitra.* ([ver el diagrama](https://aaramirez.github.io/banca/12-tarjetas-y-redes.html#12-diagrama-6))

En el comercio en línea, donde no hay chip ni PIN, quien paga el fraude depende mucho de si hubo autenticación del tarjetahabiente; ese «cambio de responsabilidad» se ve en [Pasarelas de pago](https://aaramirez.github.io/banca/16-pasarelas-de-pago.html).

La emisión y el procesamiento de tarjetas a fondo están en [Procesadores de tarjetas](https://aaramirez.github.io/procesadores-de-tarjetas/temario.html): de aquí te llevas quién es quién, el número y el reparto; allá encontrarás cómo se emite una tarjeta y cómo funciona por dentro el sistema que autoriza.

> **Un caso real.** Un comercio de la región vio crecer los contracargos por «cargo duplicado» después de actualizar sus terminales. La causa no era fraude: cuando la respuesta del banco tardaba, el cajero repetía la venta y el primer intento, que también había sido aprobado, no se reversaba. Bastó con que el terminal mandara el reverso automático antes de permitir un nuevo intento.

> **En la práctica.** Si tu área negocia con un adquirente, pide el desglose de la comisión en tres partes (intercambio, red y margen) y el plazo de abono. Si atiendes reclamos, distingue un apartado que aún no se cobró de un cargo definitivo: muchos «me cobraron dos veces» son un apartado y un cargo del mismo pago, y se resuelven solos al compensar.

**Lo que te llevas:** autorizar es decir «sí» en tiempo real; cobrar y repartir el dinero pasa después, en lote, y cada parte cobra su tajada.

### Pruébate

- **¿Cuáles son las cuatro partes y quién es cada una en la compra de Patricia?**
  Respuesta: Tarjetahabiente (Patricia), comercio (Supermercados La Plaza), emisor (Banco Ejemplo) y adquirente (Adquirencia Ejemplo); la red las conecta.
- **¿Qué pasa con el saldo entre la autorización y la compensación?**
  Respuesta: El monto queda apartado y baja el saldo disponible, pero el cargo definitivo llega con la compensación.
- **¿Qué comprueba el algoritmo de Luhn y qué no?**
  Respuesta: Que no haya un error de tecleo en el número; no comprueba que la tarjeta exista, que tenga fondos ni que sea de quien la usa.
- **¿Quién recibe el intercambio y quién lo paga?**
  Respuesta: Lo paga el adquirente (con cargo a la tasa de descuento del comercio) y lo recibe el emisor.
- **¿Qué es un contracargo?**
  Respuesta: La devolución forzada de un pago que el emisor inicia cuando el tarjetahabiente lo disputa con fundamento; el adquirente la cobra al comercio, que puede responder con pruebas.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un código de categoría de comercio (MCC) y para qué lo usan la red, el emisor y el adquirente?
   Pista: busca «merchant category code ISO 18245».
2. ¿Qué es la conversión dinámica de moneda (DCC) en un terminal y por qué conviene rechazarla muchas veces?
   Pista: busca «dynamic currency conversion».
3. Después de la preautorización de un hotel, ¿cuánto tarda en liberarse lo que no se cobró?
   Pista: busca «preauthorization hold release card».
4. ¿Qué dice la regulación de algún país o región sobre quién elige la red en una tarjeta de marca compartida (*co-badged*)?
   Pista: busca «co-badged card choice of brand regulation».

### Para saber más

- [Reglamento (UE) 2015/751 sobre las comisiones de intercambio, texto conservado en el Reino Unido (inglés)](https://www.legislation.gov.uk/eur/2015/751) · norma
- [Regulation II: comisiones de débito en Estados Unidos (Reserva Federal, inglés)](https://www.federalreserve.gov/paymentsystems/regii-about.htm) · referencia
- [El paso a BIN de ocho dígitos (Deloitte, inglés)](https://www.deloitte.com/us/en/services/consulting/articles/8-digit-bin-expansion.html) · lectura
- [Algoritmo de Luhn (Wikipedia)](https://es.wikipedia.org/wiki/Algoritmo_de_Luhn) · lectura
- [Cómo disputar un cargo en una tarjeta de crédito (CFPB, inglés)](https://www.consumerfinance.gov/ask-cfpb/how-do-i-dispute-a-charge-on-my-credit-card-bill-en-61/) · lectura

---

# ISO 8583: el mensaje de la autorización

*Patricia inserta su tarjeta en el terminal del supermercado y en dos segundos sale «aprobado». Entre una cosa y la otra viaja un mensaje de un par de cientos de caracteres. Este capítulo lo abre casilla por casilla: qué dice, cómo se sabe qué casillas vienen y qué pasa cuando la respuesta no llega.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/13-iso-8583.html.

Sábado 6 de marzo de 2027, 11:24. En la caja de Supermercados La Plaza, la cajera teclea el total: **86,40** dólares. Patricia Rojas inserta su tarjeta de débito, marca el **PIN** (*Personal Identification Number*, número de identificación personal: la clave secreta de la tarjeta) y mira la pantalla. Pasan menos de dos segundos y aparece «Aprobada». Para ella no pasó nada más.

Por detrás, el terminal de **Adquirencia Ejemplo** armó un mensaje, lo mandó al adquirente, este lo pasó a la **red de tarjetas** (Visa, como ejemplo del mercado; los papeles de cada uno están en [Tarjetas y redes](https://aaramirez.github.io/banca/12-tarjetas-y-redes.html)), que lo entregó a **Procesadora Ejemplo**, la empresa que procesa las tarjetas de Banco Ejemplo. El banco revisó el PIN, el saldo y el riesgo, y la respuesta volvió por el mismo camino. Todos esos sistemas, hechos por empresas distintas en años distintos, se entendieron porque hablan el mismo idioma: **ISO 8583**, la norma internacional de la **ISO** (*International Organization for Standardization*, Organización Internacional de Normalización) para los mensajes que nacen de una tarjeta de pago.

*Diagrama: **La compra de 86,40, de punta a punta.** Participantes de izquierda a derecha: el terminal del supermercado, Adquirencia Ejemplo, la red de tarjetas, Procesadora Ejemplo y Banco Ejemplo (el antifraude y el *core*, su sistema central de cuentas). El tiempo corre hacia abajo. Las flechas sólidas son la solicitud, `0100`, que va saltando de sistema en sistema; las punteadas, la respuesta `0110`, que deshace el camino. Cada salto puede cambiar la forma del mensaje sin cambiar lo que dice.* ([ver el diagrama](https://aaramirez.github.io/banca/13-iso-8583.html#13-diagrama-1))

## La analogía del formulario con casillas numeradas: solo se envían las que se llenaron

Piensa en un formulario de aduana con 128 casillas numeradas. La casilla 2 es siempre el número de la tarjeta, la 4 siempre el monto y la 39 siempre el resultado. Nadie necesita leer el título de cada casilla: basta con saber el número. Y como casi nunca se llenan las 128, el formulario no viaja entero. Primero va una hoja con una marca por cada casilla llena, y después, en orden, solo el contenido de esas casillas.

> **Imagínalo así.** Es como pedir en una cafetería con una comanda de casillas: el mesero no escribe «bebida: café» sino que marca la casilla 3 y la 7. La cocina ya sabe qué significa cada número. La comanda es corta, no hay lugar para interpretaciones y cualquier cocinero nuevo la entiende si tiene la lista.

Un mensaje ISO 8583 tiene exactamente tres partes:

1. El **tipo de mensaje** o **MTI** (*Message Type Indicator*, indicador del tipo de mensaje): cuatro dígitos que dicen qué se está pidiendo o contestando.
2. El **mapa de bits** (*bitmap*): la hoja de marcas, que dice qué casillas vienen.
3. Los **campos** o **elementos de datos** (*data elements*): el contenido de las casillas, en orden numérico.

*Diagrama: **Las tres partes del mensaje de Patricia.** Una sola tira de izquierda a derecha: el MTI `0100` (solicitud de autorización), el mapa de bits `723C440108E09200` (que marca 18 campos) y después los campos, uno detrás del otro, sin separadores: el 2 con la tarjeta, el 3 con el código de proceso, el 4 con el monto y así hasta el 55, con los datos del chip. Debajo, cada campo lleva su número.* ([ver el diagrama](https://aaramirez.github.io/banca/13-iso-8583.html#13-diagrama-2))

No hay comas, ni etiquetas, ni llaves como en **JSON** (*JavaScript Object Notation*, el formato de texto de las **API** web, *Application Programming Interface*, interfaz de programación de aplicaciones: la puerta de un programa para otros programas). El que recibe sabe dónde termina cada campo porque la norma, y el manual de cada red, dicen cuánto mide. Eso hace el mensaje muy corto, y también muy poco indulgente: un carácter de más desplaza todo lo que viene después.

## El tipo de mensaje (MTI): versión, clase, función y origen; 0100, 0110, 0200, 0400 y 0800

El MTI son cuatro dígitos y cada uno responde una pregunta.

| Posición | Pregunta | Valores que más se ven |
|---|---|---|
| 1.º: **versión** (*version*) | ¿Qué edición de la norma? | `0` = 1987, `1` = 1993, `2` = 2003 |
| 2.º: **clase** (*message class*) | ¿De qué se trata? | `1` autorización, `2` financiero, `4` reverso o contracargo, `8` administración de red |
| 3.º: **función** (*message function*) | ¿Pregunta o contesta? | `0` solicitud, `1` respuesta, `2` aviso, `3` respuesta al aviso |
| 4.º: **origen** (*message origin*) | ¿Quién lo mandó primero? | `0` adquirente, `1` adquirente repitiendo, `2` emisor |

Con esa tabla se leen casi todos los que circulan:

| MTI | Nombre | Para qué |
|---|---|---|
| `0100` / `0110` | Solicitud y respuesta de **autorización** (*authorization*) | ¿Puedo cobrar 86,40? Sí o no. El dinero se aparta, todavía no se mueve |
| `0200` / `0210` | Solicitud y respuesta **financiera** (*financial*) | Pregunta y cobra en un solo mensaje: común en cajeros y en muchas redes de débito |
| `0400` / `0410` | **Reverso** (*reversal*) | Deshacer una operación anterior |
| `0800` / `0810` | **Administración de red** (*network management*) | Saludar, probar el enlace, cambiar claves |

La diferencia entre `0100` y `0200` es de negocio. Con el esquema de **dos mensajes** (*dual message*), la compra primero se autoriza (`0100`) y el cobro real llega horas o días después, cuando el comercio presenta sus operaciones para la **compensación** (*clearing*). Con el de **un solo mensaje** (*single message*), el `0200` autoriza y contabiliza de una vez. En este curso, la compra de Patricia viaja como `0100`: el banco aparta los 86,40 el sábado y el cargo definitivo llega con la compensación.

*Diagrama: **Cómo se lee un MTI.** Los cuatro dígitos de `0100` en cuatro cajas, cada una con su pregunta y su lista de valores. Abajo, el par pregunta y respuesta: `0100` sale del adquirente y vuelve como `0110`; el tercer dígito pasa de 0 a 1.* ([ver el diagrama](https://aaramirez.github.io/banca/13-iso-8583.html#13-diagrama-3))

El cuarto dígito casi nunca se mira hasta que hay un problema: un `0101` es «la misma solicitud, repetida por el adquirente», y le sirve al emisor para no cobrar dos veces.

## El mapa de bits (*bitmap*): primario y secundario, y cómo dice qué campos vienen

Un **bit** es una casilla que solo puede estar en 0 o en 1. El mapa de bits es una fila de 64 de esas casillas, y la casilla número *n* responde una pregunta: ¿viene el campo *n*? Sesenta y cuatro bits son 8 bytes, que suelen escribirse como 16 caracteres **hexadecimales** (base 16, con los dígitos 0 a 9 y las letras A a F), cada uno de 4 bits.

El mapa de la compra de Patricia es `723C440108E09200`. El primer carácter, `7`, en binario es `0111`: el bit 1 está apagado y los bits 2, 3 y 4 están encendidos, es decir, vienen los campos 2, 3 y 4. El segundo, `2`, es `0010`: de los bits 5 a 8 solo está el 7, la fecha y hora de transmisión. Y así, hasta completar los 64.

*Diagrama: **El mapa de bits de la compra.** Una rejilla de 64 casillas, numeradas de izquierda a derecha y de arriba hacia abajo. Las 18 casillas encendidas son los campos que viajan: 2, 3, 4, 7, 11, 12, 13, 14, 18, 22, 32, 37, 41, 42, 43, 49, 52 y 55. La casilla 1, apagada, anuncia que no hay un segundo mapa. A la derecha, el mismo mapa en 16 caracteres hexadecimales, uno por cada fila de cuatro.* ([ver el diagrama](https://aaramirez.github.io/banca/13-iso-8583.html#13-diagrama-4))

¿Y los campos del 65 al 128? Para eso está el **mapa secundario** (*secondary bitmap*). Si el **bit 1** del mapa primario está en 1, a continuación vienen otros 8 bytes que describen los campos 65 a 128. Los mensajes de compra casi nunca lo necesitan; los de red y los reversos, sí. Una prueba de enlace (`0800`) lleva el campo 70, así que su mapa primario empieza con `8` (bit 1 encendido) y trae el secundario:

```
0800 8220000000000000 0400000000000000 0306150000 000001 301
     primario         secundario       campo 7    campo 11  campo 70
```

El mapa primario marca los bits 1, 7 y 11; el secundario, con `04` en su primer byte, marca el sexto bit, que es el 64 + 6 = campo 70. El `301` de ese campo quiere decir «¿estás ahí?», la **prueba de eco** (*echo test*).

Ahora ármalo tú. En el laboratorio puedes quitar y poner campos, cambiar sus valores y ver cómo se enciende el mapa y cómo crece el mensaje.

> **Laboratorio interactivo: Arma el mensaje**
>
> Elige el tipo de mensaje, activa o apaga campos y edita sus valores. La rejilla muestra el mapa de bits y abajo aparece el mensaje completo, en texto y en hexadecimal. Predice antes de tocar: ¿qué carácter del mapa cambia si apagas el campo 14?, ¿y si apagas el 49?
>
> Se usa en la página: https://aaramirez.github.io/banca/13-iso-8583.html#13-lab-1

### Práctica (en la terminal): Arma y decodifica un 0100 con Python

Usa la biblioteca de código abierto **pyiso8583** para construir la compra de datos de prueba, volverla a leer y ver cómo cambia el mapa de bits. No se conecta a ninguna red.

Primero crea un entorno virtual e instala la biblioteca:

```
# Windows (PowerShell)
py -m venv iso
.\iso\Scripts\Activate.ps1
python -m pip install pyiso8583

# macOS y Linux
python3 -m venv iso
source iso/bin/activate
python -m pip install pyiso8583
```

Guarda esto como `mensaje.py` y ejecútalo con `python mensaje.py`:

```
import iso8583
from iso8583.specs import default_ascii as spec

compra = {"t": "0100", "2": "4555011058622208", "3": "001000",
          "4": "000000008640", "7": "0306152407", "11": "000731",
          "22": "051", "41": "LPZ00342", "42": "LAPLAZA00000017",
          "49": "840"}

def mostrar(titulo, datos):
    crudo, _ = iso8583.encode(dict(datos), spec)
    leido, _ = iso8583.decode(crudo, spec)
    print(titulo)
    print("  mensaje:", crudo.decode())
    print("  mapa primario:", leido["p"], " secundario:", leido.get("1", "no hay"))
    print("  monto leido:", int(leido["4"]) / 100)

mostrar("Compra", compra)
sin_modo = dict(compra); del sin_modo["22"]
mostrar("Sin el campo 22", sin_modo)
con_70 = dict(compra); con_70["70"] = "301"
mostrar("Con el campo 70", con_70)
```

1. Anota el mapa de bits de cada caso.
2. Agrega `"14": "3101"` a la compra y repite: ¿qué carácter del mapa cambia?

**Qué observar:** el mapa de la compra es `7220040000C08000`. Sin el campo 22 solo cambia el sexto carácter (de `4` a `0`) y el mensaje pierde tres caracteres. Con el campo 70, el primer carácter pasa de `7` a `F` porque se enciende el bit 1: aparece un mapa secundario (`0400000000000000`) y el mensaje crece 16 caracteres más los tres del campo. Con el campo 14 cambia el cuarto carácter, de `0` a `4`. Los campos no llevan etiquetas: su posición sale de sumar las longitudes de los anteriores.

## Los campos que importan: número de tarjeta, código de proceso, monto, fecha, número de traza (STAN), modo de entrada, código de respuesta y datos del chip

La norma define un catálogo de campos; una red usa unas decenas. Estos son los que aparecen en la compra de Patricia y en su respuesta:

| Campo | Nombre | Valor en el ejemplo | Cómo se lee |
|---|---|---|---|
| 2 | **PAN** (*Primary Account Number*, número principal de la cuenta, o sea la tarjeta) | `4555011058622208` | Su débito. Dato sensible: se cifra o se enmascara en registros |
| 3 | **Código de proceso** (*processing code*) | `001000` | Compra (`00`) desde cuenta de ahorro (`10`) hacia ninguna otra (`00`) |
| 4 | **Monto** (*transaction amount*) | `000000008640` | 86,40. Sin punto: los decimales los dice la moneda del campo 49 |
| 7 | **Fecha y hora de transmisión** (*transmission date and time*) | `0306152407` | 6 de marzo, 15:24:07 en hora **GMT** (*Greenwich Mean Time*, la hora de referencia mundial) |
| 11 | **STAN** (*System Trace Audit Number*, número de traza para auditoría) | `000731` | El número con que el terminal o el adquirente identifica esta operación |
| 12 y 13 | **Hora y fecha locales** | `112407` y `0306` | 11:24:07 en el comercio |
| 14 | **Vencimiento** | `3101` | Enero de 2031 (formato año-mes) |
| 18 | **MCC** (*Merchant Category Code*, código de categoría del comercio) | `5411` | Supermercado |
| 22 | **Modo de entrada** (*POS entry mode*; **POS**, *Point of Sale*, punto de venta) | `051` | `05`: se leyó el chip; `1`: el terminal puede pedir PIN |
| 32 | **Identificador del adquirente** | `990001` | El código ficticio de Adquirencia Ejemplo |
| 37 | **RRN** (*Retrieval Reference Number*, número de referencia de recuperación) | `706515000731` | La referencia que se usa para buscar la operación después |
| 41 y 42 | **Terminal y comercio** | `LPZ00342` y `LAPLAZA00000017` | La caja y el local |
| 43 | **Nombre y ciudad del comercio** | `SUPERMERCADOS LA PLAZA … CENTRO … ZZ` | Lo que verá el cliente en su estado de cuenta |
| 49 | **Moneda** (*currency code*) | `840` | Dólar de Estados Unidos, según la norma ISO 4217 |
| 52 | **Bloque de PIN** (*PIN block*) | `8C41D7A20F93B65E` | El PIN, cifrado. Nunca viaja en claro |
| 55 | **Datos del chip** (*ICC data*, datos de la tarjeta de circuito integrado) | 81 bytes | El criptograma y los datos que lo respaldan |
| 39 | **Código de respuesta** (*response code*), solo en la respuesta | `00` | Aprobada |

El campo 55 es un mensaje dentro del mensaje. Sus datos usan el formato **TLV** (*Tag-Length-Value*, etiqueta, longitud, valor): una etiqueta dice qué dato es, un byte dice cuánto mide y después viene el valor. Así, `9F02 06 000000008640` es el monto, y `9F26 08 3A9F1C7B52D0E864` es el **criptograma** (*cryptogram*), la firma que el chip calcula para esta compra y que el banco verifica. Cómo funciona esa firma es tema del capítulo [Puntos de venta](https://aaramirez.github.io/banca/15-puntos-de-venta.html).

El bloque de PIN del campo 52 sale cifrado del teclado y se vuelve a cifrar en cada salto, con claves distintas entre cada par de sistemas. El capítulo [Criptografía bancaria](https://aaramirez.github.io/banca/21-criptografia-bancaria.html) muestra cómo.

> **Laboratorio interactivo: Decodifica**
>
> Carga un mensaje de ejemplo (la compra, la respuesta aprobada, un rechazo, el reverso o la prueba de eco) o pega el tuyo. Cada campo aparece resaltado con su nombre, su valor y su posición en el texto. Antes de pulsar «Mostrar campos», mira el texto e intenta adivinar dónde termina el número de la tarjeta y dónde empieza el monto.
>
> Se usa en la página: https://aaramirez.github.io/banca/13-iso-8583.html#13-lab-2

## Campos fijos y variables, y los dialectos de cada red y cada procesador

Casi todos los campos tienen **longitud fija** (*fixed length*): el campo 4 mide siempre 12 dígitos, y si el monto es pequeño se rellena con ceros a la izquierda. Otros tienen **longitud variable** (*variable length*) y llevan delante cuántos caracteres miden. Se escriben así:

- **LLVAR**: dos dígitos de longitud y después el dato. El campo 2 empieza con `16` porque la tarjeta tiene 16 dígitos.
- **LLLVAR**: tres dígitos de longitud. El campo 55 empieza con `162` porque en este mensaje de texto los 81 bytes del chip se escriben como 162 caracteres hexadecimales.

Aquí aparece el problema de la vida real: la norma deja mucho abierto. La codificación puede ser texto **ASCII** (*American Standard Code for Information Interchange*, código estándar de caracteres), **EBCDIC** (*Extended Binary Coded Decimal Interchange Code*, el de los grandes computadores) o **BCD** (*Binary-Coded Decimal*, dos dígitos en un byte). El mapa de bits puede viajar como 8 bytes crudos o como 16 caracteres. Las longitudes pueden contar bytes o caracteres. Y cada red usa a su manera los campos reservados para uso privado (los 48, 62, 63, entre otros).

Cada red publica su **especificación** (*interface specification*), el «dialecto»: qué campos son obligatorios en cada mensaje, con qué formato y qué significan los privados. Por eso conectar un banco a una red nueva toma meses de **certificación** (*certification*), en la que se prueban cientos de casos. Y por eso el **switch** (el sistema que enruta y traduce los mensajes) guarda una tabla de formatos por cada conexión. Ese trabajo está en el capítulo [Redes bancarias y switches](https://aaramirez.github.io/banca/17-redes-bancarias-y-switches.html).

## El flujo de la autorización y el código de respuesta: aprobada, fondos insuficientes, tarjeta retenida, llame al emisor

La solicitud `0100` va del terminal al adquirente, de ahí a la red, de la red al procesador del emisor y de ahí al sistema que decide. Allí se revisan, en este orden aproximado: el criptograma del chip y el PIN, que la tarjeta no esté bloqueada ni vencida, el saldo disponible y los límites diarios, y el puntaje de fraude, que en Banco Ejemplo tiene 50 milisegundos (ver [Detección de fraude](https://aaramirez.github.io/banca/23-deteccion-de-fraude.html)).

La respuesta `0110` repite los datos que identifican la operación (tarjeta, monto, STAN, RRN) y agrega el **código de autorización** (*authorization code*, campo 38), el código de respuesta (campo 39) y, a veces, datos para el chip en el campo 55. En el ejemplo, el banco contesta `00` con la autorización `639021`, que queda impresa en el comprobante de Patricia.

El código de respuesta son dos caracteres. Algunos de los más usados:

| Código | Qué dice | Qué suele hacer el terminal |
|---|---|---|
| `00` | Aprobada | Imprimir el comprobante |
| `01` | Llame al emisor (*refer to card issuer*) | Mostrar el aviso; el comercio llama |
| `04` | Retener la tarjeta (*pick up card*) | Retener la tarjeta si se puede |
| `05` | No autorizar (*do not honor*) | Rechazar sin decir por qué |
| `14` | Número de tarjeta inválido | Rechazar |
| `41` / `43` | Tarjeta perdida / robada | Rechazar y retener si se puede |
| `51` | Fondos insuficientes | Rechazar; Patricia puede pagar con otro medio |
| `54` | Tarjeta vencida | Rechazar |
| `55` | PIN incorrecto | Pedir el PIN otra vez |
| `57` / `61` | Operación no permitida / supera el límite | Rechazar |
| `91` | Emisor o red fuera de servicio | Rechazar o aprobar por delegación |
| `96` | Falla del sistema | Rechazar y reintentar más tarde |

Al domingo del robo de la cartera, el 18 de abril, se le puede poner número: a las 22:42 alguien intenta una compra por internet con la tarjeta de crédito que Patricia acaba de bloquear, y el banco la rechaza con un código de la familia «no usar esta tarjeta». Qué código exacto se devuelve lo decide el emisor según su política, porque dar demasiados detalles también informa al ladrón.

Cuando el emisor no contesta, la red puede **decidir por delegación** (*stand-in processing*): aprobar o rechazar con reglas simples acordadas con el banco y avisarle después. El capítulo [Redes bancarias y switches](https://aaramirez.github.io/banca/17-redes-bancarias-y-switches.html) lo desarrolla.

## Reversos, avisos y mensajes de red: qué pasa cuando la respuesta no llega

Ahora el caso incómodo. El banco aprueba, pero la respuesta se pierde: se cae un enlace o tarda demasiado. El banco ya apartó los 86,40 y el terminal no sabe nada. Si no hiciera nada, Patricia vería el dinero retenido y el supermercado no le entregaría la compra. Peor: si pasara la tarjeta otra vez, quedaría retenido dos veces.

La solución es una regla: **si no sé qué pasó, lo deshago**. El terminal, o el adquirente, espera un tiempo límite (*timeout*), y si no llega la respuesta manda un **reverso** (*reversal*), `0400`, que identifica la operación original en el campo 90 (**datos originales**, *original data elements*): su MTI, su STAN, su fecha y hora, y su adquirente. El emisor busca la operación, la anula, libera los fondos y contesta `0410`. Si no la encuentra, porque la solicitud nunca llegó, igual contesta que está bien: no hay nada que deshacer.

*Diagrama: **La respuesta que no llegó.** El emisor aprueba y aparta los 86,40, pero la respuesta `0110` se pierde a mitad de camino. Pasado el tiempo de espera, el adquirente manda `0400` con los datos de la operación original; el emisor libera la retención y contesta `0410`. Abajo, lo que habría pasado sin reverso: el dinero queda retenido hasta que alguien lo note.* ([ver el diagrama](https://aaramirez.github.io/banca/13-iso-8583.html#13-diagrama-5))

Los reversos son obstinados: si el `0410` tampoco llega, se repiten hasta que alguien confirme, a veces durante horas, con un MTI de repetición. Esto se llama **almacenar y reenviar** (*store and forward*).

Además de los reversos hay otros dos mensajes que conviene conocer:

- Los **avisos** (*advices*, función `2`): informan de algo que ya ocurrió y no piden permiso. Por ejemplo, una compra aprobada sin conexión, o una decidida por delegación: «esto ya pasó, anótenlo».
- Los **mensajes de red** (*network management*, `0800`): el saludo inicial (*sign-on*, campo 70 = `001`), la despedida (`002`), la prueba de eco (`301`) y el cambio de claves. Es el latido del enlace: si el eco no vuelve, la red da el camino por caído y busca otro.

> **Laboratorio interactivo: La respuesta que no llegó**
>
> Elige dónde se corta la comunicación y si el terminal manda el reverso. Sigue los mensajes paso a paso y mira qué pasa con los 86,40 retenidos en la cuenta de Patricia y con lo que entrega el supermercado.
>
> Se usa en la página: https://aaramirez.github.io/banca/13-iso-8583.html#13-lab-3

## La migración de las tarjetas a ISO 20022: qué cambia y por qué va lenta

**ISO 20022** es la norma moderna de mensajería financiera: mensajes en **XML** (*Extensible Markup Language*, lenguaje de marcado extensible) u otros formatos, con nombres de campo legibles y datos estructurados. Ya es la base de las transferencias entre bancos (ver [Transferencias internacionales](https://aaramirez.github.io/banca/19-transferencias-internacionales.html)) y define también mensajes de tarjeta: la familia **cain** (de adquirente a emisor), con su par de autorización `cain.001` y `cain.002`. El consorcio **nexo** publica protocolos de aceptación de tarjetas basados en ella.

¿Qué cambiaría? En vez del campo 4 con doce dígitos habría un elemento llamado, más o menos, monto de la transacción, con su moneda al lado; los campos privados de cada red tendrían nombre y estructura; se podrían llevar datos que hoy no caben (dirección del comercio completa, detalles del autenticador, información de fraude).

*Diagrama: **El mismo dato en dos idiomas.** A la izquierda, ISO 8583: la casilla 4 con `000000008640` y la 49 con `840`, que hay que conocer de memoria. A la derecha, un esquema ilustrativo de cómo se vería en XML, con nombres que se leen solos. El de la derecha es más largo y por eso cuesta más transmitir y procesar.* ([ver el diagrama](https://aaramirez.github.io/banca/13-iso-8583.html#13-diagrama-6))

Entonces, ¿por qué las tarjetas siguen en ISO 8583? Porque la cadena es larguísima: millones de terminales, miles de adquirentes y emisores y las redes tienen que cambiar a la vez o convivir traduciendo. El mensaje viejo es compacto y rápido, y funciona. A diferencia de las transferencias internacionales, donde hubo una fecha común (noviembre de 2025 para los pagos entre instituciones en **SWIFT**, *Society for Worldwide Interbank Financial Telecommunication*, la sociedad que opera la red de mensajes entre bancos), las redes de tarjetas no han publicado una fecha general para dejar ISO 8583. Lo que se ve es convivencia: redes y proveedores que traducen entre los dos formatos en sus fronteras, y proyectos nuevos que nacen en ISO 20022.

Sigue más allá en [Procesadores de tarjetas](https://aaramirez.github.io/procesadores-de-tarjetas/temario.html): aquí aprendiste a leer un mensaje; allá está cómo el procesador del emisor lo recibe, lo decide en milisegundos, administra las tarjetas y liquida con las redes.

> **Un caso real.** En muchos bancos de la región, una parte de los reclamos por «me cobraron dos veces» no es un cobro doble: es una retención sin liberar después de una respuesta perdida, que aparece en el saldo disponible hasta que llega el reverso o vence la autorización (los plazos los fija cada red y suelen contarse en días). La diferencia entre «retenido» y «cobrado» es exactamente la diferencia entre un `0100` y lo que llega en la compensación.

> **En la práctica.** Si atiendes a clientes, pide el dato que identifica la operación: el código de autorización o la referencia del comprobante. Si trabajas en sistemas u operaciones, los primeros tres datos de cualquier incidente son el MTI, el código de respuesta (campo 39) y el STAN; con ellos se busca la operación en cada eslabón de la cadena. Y si compartes un registro para pedir ayuda, enmascara el campo 2 (los primeros 6 y los últimos 4 dígitos como mucho) y no incluyas nunca los campos 35 (banda), 52 (PIN) ni el 55 completo.

**Lo que te llevas:** un mensaje de tarjeta se lee por posiciones: el MTI dice qué se pide, el mapa de bits qué campos vienen y el reverso deshace lo que no se confirmó.

### Pruébate

- **¿Qué tres partes tiene un mensaje ISO 8583?**
  Respuesta: El tipo de mensaje (MTI), el mapa de bits y los campos o elementos de datos.
- **¿Qué significa el MTI `0410`?**
  Respuesta: Versión 1987, clase reverso, función respuesta y origen adquirente: es la contestación a un reverso `0400`.
- **Si el primer carácter del mapa de bits es `F`, ¿qué sabes del mensaje?**
  Respuesta: Que el bit 1 está encendido (F es `1111`): hay un mapa secundario para los campos 65 a 128, y además vienen los campos 2, 3 y 4.
- **¿Cómo se escribe 1 250,00 dólares en el campo 4?**
  Respuesta: `000000125000`, doce dígitos sin punto; la moneda la da el campo 49, `840`.
- **¿Para qué sirve el reverso y qué campo apunta a la operación original?**
  Respuesta: Para deshacer algo que no se confirmó, por ejemplo cuando la respuesta se pierde; el campo 90 lleva los datos originales.
- **¿Qué diferencia hay entre autorizar con `0100` y cobrar con `0200`?**
  Respuesta: Con `0100` se aparta el dinero y el cargo llega después en la compensación; `0200` autoriza y contabiliza en un solo mensaje.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cuántos dígitos puede tener como máximo un número de tarjeta y qué calcula el último?
   Pista: busca «PAN ISO/IEC 7812 Luhn».
2. ¿Qué es el código de categoría de comercio (MCC) y quién lo asigna?
   Pista: busca la norma ISO 18245.
3. ¿Quién mantiene la lista de códigos de moneda y cómo entra en ella una moneda nueva?
   Pista: busca «ISO 4217 maintenance agency».
4. ¿Qué es la «pista 2» de la banda, que viaja en el campo 35, y qué datos lleva?
   Pista: busca «ISO/IEC 7813 track 2».
5. ¿Qué formato tiene el archivo de compensación que una red de tarjetas intercambia con sus miembros?
   Pista: busca «Visa BASE II» o «Mastercard IPM clearing file».

### Para saber más

- [pyiso8583: la biblioteca de Python de la práctica, con documentación y ejemplos (inglés)](https://pyiso8583.readthedocs.io/en/latest/) · referencia
- [pyiso8583 en GitHub (inglés)](https://github.com/knovichikhin/pyiso8583) · código
- [nexo standards: protocolos de aceptación basados en ISO 20022 (inglés)](https://www.nexo-standards.org/standards) · norma
- [Capítulo Redes bancarias y switches de este curso](https://aaramirez.github.io/banca/17-redes-bancarias-y-switches.html) · lectura

---

# Redes de cajeros automáticos

*Patricia retira 100 dólares en un cajero que no es de su banco y el aparato le entrega billetes que él mismo no decidió darle. Este capítulo abre el cajero, sigue la solicitud hasta su banco y de vuelta, y mira cómo se le mantiene con efectivo y a salvo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/14-cajeros-automaticos.html.

Viernes 30 de abril de 2027, 19:00. Acaban de abonarle el sueldo a Patricia Rojas y necesita efectivo. Está frente a un cajero de **Banco Austral**, que no es su banco. Inserta su tarjeta de débito, marca el **PIN** (*Personal Identification Number*, número de identificación personal: su clave secreta), elige «retiro» y pide **100** dólares. La pantalla avisa que el dueño del cajero cobrará **2,50** por el servicio. Ella acepta. Salen los billetes, sale la tarjeta y sale un comprobante.

El cajero no sabe quién es Patricia, ni cuánto tiene, ni si la tarjeta es robada. Tampoco decidió entregar el dinero: **lo decidió Banco Ejemplo**, a kilómetros de ahí, en menos de dos segundos. Lo que hizo la máquina fue mostrar pantallas, recoger datos, mandarlos y obedecer la respuesta.

## El cajero por dentro: computador, dispensador, casetes, lector de tarjeta, teclado cifrado (EPP), impresora y bóveda

Un **cajero automático** (**ATM**, *Automated Teller Machine*, máquina cajera automática) es un computador corriente, muchas veces con Windows, al que se le conectan periféricos muy especializados, casi todos dentro de una caja de acero.

> **Imagínalo así.** Piensa en una máquina expendedora con un guardia dentro. La pantalla y los botones son la ventanilla; el guardia no toma decisiones propias: llama a la central, repite lo que le digan y entrega solo lo que le autoricen.

*Diagrama: **El cajero por dentro.** Arriba, lo que toca el cliente: la pantalla, el teclado, el lector de tarjeta, la impresora de comprobantes y la boca por donde salen los billetes. En el medio, el computador que coordina todo. Abajo, detrás de acero, la bóveda con el dispensador y los casetes de billetes. La parte de arriba se abre con una llave sencilla; la bóveda exige la de seguridad.* ([ver el diagrama](https://aaramirez.github.io/banca/14-cajeros-automaticos.html#14-diagrama-1))

- **Computador**: corre el sistema operativo y la aplicación del cajero. Es una computadora, con su disco, su red y sus puertos, y hay que protegerla como tal.
- **Lector de tarjeta**: lee la banda y el chip. Algunos la tragan entera (motorizado); otros piden meterla y sacarla (de inserción). Los más nuevos también leen por proximidad.
- **Teclado cifrado** o **EPP** (*Encrypting PIN Pad*, teclado cifrador del PIN): un módulo blindado que convierte el PIN en un bloque cifrado **dentro del propio teclado**. Si alguien intenta abrirlo, borra sus claves. El computador del cajero nunca ve el PIN en claro.
- **Dispensador y casetes**: los **casetes** son cajones, uno por denominación, que un mecanismo vacía billete a billete. Hay además un depósito de rechazo (*reject bin*) para los billetes dudosos o que no se entregaron. Muchos cajeros reciben depósitos y reciclan los billetes.
- **Impresora** y, a veces, lector de código **QR** (*Quick Response*, respuesta rápida: el cuadrado de puntos que lee una cámara) o cámara.
- **Bóveda** (*safe*): la caja fuerte donde viven el dispensador y el efectivo, con sensores de puerta, vibración y temperatura.

## CEN/XFS: la capa estándar que permite que el software hable con el *hardware* de cualquier fabricante

Si cada fabricante hablara con su impresora y su dispensador a su manera, el banco tendría que escribir una aplicación distinta por marca. Para evitarlo está **CEN/XFS** (*eXtensions for Financial Services*, extensiones para servicios financieros), una especificación del **CEN** (*Comité Européen de Normalisation*, Comité Europeo de Normalización), publicada como acuerdos de taller, los **CWA** (*CEN Workshop Agreement*); la generación 3.x es el CWA 16926.

La idea es la de los controladores de una impresora de oficina. La aplicación pide «dispensa dos billetes del casete 1» a un **gestor XFS** (*XFS Manager*) y este pasa la orden al **proveedor de servicios** (*service provider*), el programa del fabricante que sabe mover sus motores.

*Diagrama: **Las capas de XFS.** De arriba abajo: la aplicación del banco, el gestor XFS, los proveedores de servicios de cada fabricante y los aparatos físicos. La aplicación habla el mismo lenguaje con cualquier marca; solo cambia la capa de abajo.* ([ver el diagrama](https://aaramirez.github.io/banca/14-cajeros-automaticos.html#14-diagrama-2))

La generación nueva, **XFS4IoT** (CWA 17852), cambia la forma de hablar: los aparatos se ofrecen como servicios a los que se llega con mensajes sobre **WebSocket** (un canal de comunicación permanente sobre la web), sin atarse a Windows.

XFS también explica un riesgo. Es la capa que ordena «entrega billetes», así que un programa malicioso que logre hablarle puede saltarse al banco por completo. Volvemos a eso más abajo.

## Cajeros «tontos» manejados desde el centro: los protocolos NDC y DDC, estados, pantallas y mensajes de transacción

Muchísimos cajeros del mundo funcionan como terminales «tontas»: su aplicación no sabe cuánto es un retiro ni qué pregunta hacer. Un sistema central les descarga, por la red, las **pantallas** y las **tablas de estados** que definen la conversación. Así, para cambiar el menú o añadir una campaña, no hace falta visitar ninguna máquina.

Los dos protocolos clásicos son **NDC** (*NCR Direct Connect*, conexión directa de NCR) y **DDC** (*Diebold Direct Connect*, el equivalente de Diebold). Hoy otros fabricantes y bancos hablan uno de los dos por compatibilidad.

Un **estado** (*state*) es un paso con un tipo, identificado por una letra. En cada uno la máquina muestra una pantalla, espera una acción del cliente y salta al siguiente estado según lo que haga. Los tipos clásicos incluyen:

- **A, lectura de tarjeta** (*card read*): lee las pistas y guarda los datos en una memoria temporal.
- **B, ingreso de PIN** (*PIN entry*): el PIN entra por el EPP y sale cifrado.
- **E, selección de opción** (**FDK**, *Function Display Keys*: las teclas de función junto a la pantalla): retiro, consulta, depósito.
- **F, ingreso de monto** (*amount entry*).
- **I, solicitud de transacción** (*transaction request*): manda el mensaje al centro y espera la respuesta.
- **J, cierre** (*close*): devuelve la tarjeta e imprime.

*Diagrama: **Los estados de un retiro.** Una columna de estados con su letra, de la lectura de la tarjeta al cierre. En el estado I el cajero envía la solicitud al centro y queda esperando. La respuesta trae qué hacer: aprobado, con las instrucciones de cuántos billetes de cada casete, o rechazado, con la pantalla que mostrar.* ([ver el diagrama](https://aaramirez.github.io/banca/14-cajeros-automaticos.html#14-diagrama-3))

La respuesta del centro, la **orden de respuesta** (*transaction reply command*), no es solo un «sí»: dice qué pantalla mostrar, cuántos billetes sacar de cada casete, qué imprimir y si devolver o retener la tarjeta. Si el cajero no logra dispensar (un billete atascado), informa al centro, que reversa la operación. También envía **mensajes no solicitados** (*unsolicited status*): «casete 2 casi vacío», «impresora sin papel», «puerta de la bóveda abierta».

Entre el centro y el banco, el retiro suele convertirse en un mensaje ISO 8583 (ver [ISO 8583](https://aaramirez.github.io/banca/13-iso-8583.html)): el cajero habla NDC, y el **switch** que lo atiende traduce.

Pruébalo. El laboratorio imita un cajero manejado desde el centro, con sus estados, sus pantallas y los mensajes que salen (simplificados a fines didácticos).

> **Laboratorio interactivo: Cajero simulado**
>
> Es un cajero del propio Banco Ejemplo (un retiro on-us). Inserta la tarjeta, teclea un PIN de cuatro dígitos, elige retiro y monto. A la derecha verás el estado en que está el cajero, el mensaje que sale hacia el centro y la orden que vuelve. Prueba con un PIN equivocado, con un monto mayor que el saldo y con un atasco de billetes.
>
> Se usa en la página: https://aaramirez.github.io/banca/14-cajeros-automaticos.html#14-lab-1

## El *switch* de cajeros: recibe la solicitud, decide si es on-us o de otro banco y la enruta

El **switch de cajeros** (*ATM switch*) es el programa que recibe las solicitudes de todos los cajeros de un banco. Mira los primeros dígitos de la tarjeta, el **BIN** (*Bank Identification Number*, número de identificación del banco), en una tabla y decide:

- **on-us** (de la casa): la tarjeta es de ese mismo banco. La solicitud no sale a la red interbancaria: va a quien procesa sus tarjetas (en Banco Ejemplo, **Procesadora Ejemplo**), pasa por el control de fraude y llega al *core*, el sistema central donde están las cuentas.
- **not-on-us** (de otro): la tarjeta es de otro banco. La manda a la red interbancaria, que la entrega al emisor.

> **Laboratorio interactivo: Retiro en otro banco**
>
> Elige en qué cajero retira Patricia 100 y cuánto le paga su banco al dueño del cajero por atenderla (la tarifa de intercambio, un valor supuesto). Antes de pulsar «Seguir el camino», decide: ¿por cuántos sistemas pasa la solicitud en cada caso? Al final verás quién cobra la comisión y cuánto sale de su cuenta.
>
> Se usa en la página: https://aaramirez.github.io/banca/14-cajeros-automaticos.html#14-lab-2

El cajero de Banco Austral atiende a Patricia así: su switch ve el BIN `455501`, sabe que no es suyo y lo manda a **Red Enlace**, que sabe que ese BIN es de Banco Ejemplo y entrega la solicitud a **Procesadora Ejemplo**, la empresa que procesa sus tarjetas. Allí se comprueban el PIN y los límites diarios; después la operación pasa por el control de fraude y llega al *core* de Banco Ejemplo, que comprueba el saldo. La respuesta vuelve por el mismo camino.

Si la tarjeta fuera de Banco Austral, el viaje terminaría en el primer paso. El switch tiene además que hacer lo que cualquier switch: cronometrar la respuesta, mandar el reverso si no llega y llevar el registro. Cómo se enruta en general está en [Redes bancarias y switches](https://aaramirez.github.io/banca/17-redes-bancarias-y-switches.html).

## Redes interbancarias de cajeros: retirar en el cajero de otro banco y la comisión de interconexión

Una **red interbancaria de cajeros** (*interbank ATM network*) permite que la tarjeta de un banco funcione en el cajero de otro. Sin ella, cada banco tendría que ponerle cajeros a sus clientes en cada esquina. En el curso esa red es Red Enlace. En el mundo real hay redes locales y redes internacionales, como Plus (de Visa) o Cirrus (de Mastercard), que cumplen la misma función entre países.

Hay dos cobros que no hay que confundir:

- La **comisión de interconexión** o **tarifa de intercambio** (*interchange fee*): el banco emisor le paga al dueño del cajero por usar su máquina y su efectivo. El cliente no la ve.
- El **recargo** del dueño (*surcharge*): lo que el dueño del cajero le cobra al cliente. En el caso, **2,50**, que Patricia aceptó en la pantalla. La cuenta queda con 102,50 menos: 100 en efectivo y 2,50 de comisión.

Además, su propio banco podría cobrarle una comisión por retirar fuera de su red, o no. Eso lo fija cada banco, y en muchos países está regulado y debe mostrarse antes de aceptar.

*Diagrama: **Retirar en el cajero de otro banco.** El camino va del cajero de Banco Austral a su switch, a Red Enlace, a Procesadora Ejemplo y a Banco Ejemplo (control de fraude y *core*), y la respuesta vuelve. Debajo, el dinero: Patricia paga 2,50 al dueño del cajero y el emisor paga una tarifa de intercambio a Banco Austral. El efectivo sale de los casetes de Austral; Banco Ejemplo debita 102,50 a Patricia y después le paga 102,50 a Banco Austral, más el intercambio.* ([ver el diagrama](https://aaramirez.github.io/banca/14-cajeros-automaticos.html#14-diagrama-4))

## Gestión del efectivo: pronóstico de demanda, carga de casetes, transporte de valores y cuadre

El cajero es, además de un computador, un almacén de billetes. Y el efectivo parado cuesta: cada dólar en un casete es un dólar que el banco no presta ni invierte. El dilema es tan viejo como los inventarios:

- **Poco efectivo**: el cajero se queda sin billetes (*cash-out*), los clientes se van y se gasta una visita urgente.
- **Mucho efectivo**: dinero inmovilizado, más riesgo en caso de robo y costo de financiarlo.

Los bancos hacen un **pronóstico de demanda** (*cash forecasting*): cuánto se retirará mañana y la próxima semana en cada máquina, según el día de la semana, las quincenas, los feriados, los eventos de la zona y el historial. Con él programan las cargas, que hace una empresa de **transporte de valores** (*cash-in-transit*, CIT): llega, abre la bóveda, cambia casetes completos y se lleva los retirados.

Después viene el **cuadre** (*balancing* o *reconciliation*): lo cargado, menos lo dispensado según el registro, debe ser lo que queda en los casetes, incluyendo el de rechazo. Si no cuadra, hay un faltante o sobrante que investigar: un error de carga, un billete doble, un fraude.

*Diagrama: **El ciclo del efectivo.** Pronóstico, pedido al banco central o a la bóveda, carga por el transporte de valores, retiros durante varios días, retiro de casetes, conteo y cuadre. Lo que sobra vuelve a la bóveda y alimenta el siguiente pronóstico.* ([ver el diagrama](https://aaramirez.github.io/banca/14-cajeros-automaticos.html#14-diagrama-5))

> **Laboratorio interactivo: Carga del cajero**
>
> Ajusta el pronóstico de retiros diarios, cada cuántos días se carga y cuánto margen se deja. Mira 90 días: cuántos se queda sin efectivo, cuánto dinero queda inmovilizado en promedio y cuánto cuestan las visitas. Antes de moverlo, apuesta: ¿qué baja más los días sin efectivo, cargar más seguido o dejar más margen?
>
> Se usa en la página: https://aaramirez.github.io/banca/14-cajeros-automaticos.html#14-lab-3

### Práctica (en la terminal): Pronostica los retiros de un cajero

Con Python (sin instalar nada más) vas a comparar dos pronósticos sobre ocho semanas de retiros simulados: el promedio general y el promedio de cada día de la semana. Guarda esto como `pronostico.py`:

```
import random
random.seed(7)
dias = ["lun", "mar", "mié", "jue", "vie", "sáb", "dom"]
peso = [0.9, 0.8, 0.85, 0.95, 1.5, 1.3, 0.7]
demanda = [9000 * peso[d % 7] * random.uniform(0.9, 1.1) for d in range(56)]
pasado, prueba = demanda[:49], demanda[49:]
general = sum(pasado) / len(pasado)
print("día    real  promedio  por día")
err1 = err2 = 0
for d, real in enumerate(prueba):
    por_dia = sum(pasado[d::7]) / 7
    err1 += abs(real - general)
    err2 += abs(real - por_dia)
    print(f"{dias[d]:4} {real:7.0f} {general:9.0f} {por_dia:8.0f}")
print(f"error medio: general {err1/7:.0f}, por día {err2/7:.0f}")
```

Ejecútalo:

```
# Windows (PowerShell)
py pronostico.py

# macOS y Linux
python3 pronostico.py
```

1. Mira cuánto se equivoca cada pronóstico en viernes y sábado.
2. Cambia el peso del viernes a `2.0` y vuelve a correrlo.

**Qué observar:** el pronóstico que distingue el día de la semana se equivoca bastante menos, sobre todo en los días de más retiro, y esa diferencia crece cuando los días se parecen menos entre sí. En un cajero real se agregan quincenas, feriados y el historial de cada máquina; la idea de fondo es la misma.

## Ataques físicos y lógicos: *skimming*, *shimming*, atrapadores de efectivo, *black box* y *jackpotting*, y las defensas

Un cajero tiene dinero dentro y datos de tarjetas delante, así que lo atacan por los dos lados. Las defensas se entienden mejor si se sabe qué persigue cada ataque.

| Ataque | Qué hace el ladrón | Qué busca | Defensas |
|---|---|---|---|
| ***Skimming*** (copiado de banda) | Coloca sobre el lector un aparato que copia la banda, y una cámara o teclado falso para el PIN | Datos para fabricar una tarjeta de banda | Detectores de cuerpos extraños, chip **EMV** (el estándar de tarjetas con chip, de *Europay, Mastercard y Visa*), cubrir el teclado |
| ***Shimming*** (lectura del chip con una lámina) | Mete una lámina finísima en la ranura que escucha al chip | Datos que puedan usarse donde no se verifique bien | Criptograma distinto por compra, verificación de valores específicos del chip |
| ***Cash trapping*** (atrapador de efectivo) | Tapa la boca de los billetes para que se queden atascados | El dinero de la víctima, que se va creyendo que falló | Sensores en la boca, cámaras, avisar al banco sin irse |
| ***Black box*** (caja negra) | Desconecta el dispensador y lo conecta a su propio aparato que le ordena pagar | El efectivo | Comunicación cifrada y autenticada entre el computador y el dispensador, bóveda y tapa sólidas |
| ***Jackpotting*** (hacer que escupa billetes) | Mete un programa en el computador del cajero que manda órdenes por XFS, sin tarjeta ni banco | El efectivo | Disco cifrado, lista de programas permitidos, puertos USB bloqueados, llaves únicas, alertas |

El *jackpotting* no es teoría. El FBI publicó en febrero de 2026 una alerta según la cual, de unos 1 900 incidentes reportados en Estados Unidos desde 2020, más de 700 ocurrieron solo en 2025, con pérdidas de más de 20 millones de dólares. El programa que más se menciona, Ploutus, aprovecha justamente XFS para dar órdenes sin pasar por la autorización del banco, y los atacantes suelen entrar abriendo la parte frontal del cajero con llaves genéricas fáciles de conseguir.

*Diagrama: **Dónde golpea cada ataque.** Un cajero dividido en sus zonas. En la ranura, *skimming* y *shimming*; en la boca de los billetes, el atrapador; en el computador, el *jackpotting*; en el cable entre el computador y el dispensador, la caja negra. Junto a cada uno, la defensa principal.* ([ver el diagrama](https://aaramirez.github.io/banca/14-cajeros-automaticos.html#14-diagrama-6))

El chip hace casi inútil fabricar una tarjeta a partir de lo copiado, siempre que el emisor verifique bien (se ve en [Puntos de venta](https://aaramirez.github.io/banca/15-puntos-de-venta.html)). Para el ladrón quedan los datos para comprar en línea y la banda, que sigue presente en muchas tarjetas. Las redes preparan su retiro: Mastercard anunció en 2021 un plan gradual para que en 2033 ninguna de sus tarjetas la lleve.

## Monitoreo del parque: disponibilidad, fallas, alertas y la visita del técnico

Banco Ejemplo tiene **220 cajeros propios**. Nadie puede pasar revisándolos: un sistema de **monitoreo** (*monitoring*) los observa todo el tiempo a partir de los mensajes de estado. El tablero muestra, para cada uno, si está en línea, el nivel de cada casete, el papel de la impresora, los errores del lector y la hora de la última transacción.

La medida central es la **disponibilidad** (*availability*): la proporción del tiempo en que el cajero puede entregar dinero. Un cajero encendido pero sin billetes de 20 no está disponible. Cuando algo se rompe, el sistema abre un **incidente** con prioridad según el daño (un atasco a las 19:00 de un viernes de quincena no es igual que a las 03:00 de un martes) y, si no se resuelve a distancia, reinicio incluido, manda un **técnico** (*field service*) o al transporte de valores. Un buen monitoreo también ve patrones: muchas retenciones de tarjeta en el mismo cajero, o actividad de la puerta fuera de horario, huelen a ataque.

El cajero tiene mucho más: integración con la red, software, certificación, economía del parque. Sigue en [Cajeros automáticos](https://aaramirez.github.io/cajeros-automaticos/temario.html): aquí te llevas quién decide y por qué; allá está cómo se diseña y opera una red entera.

> **Un caso real.** En 2025 los incidentes de *jackpotting* en Estados Unidos se dispararon, y la alerta del FBI describe cosas muy prosaicas: llaves genéricas, discos duros retirados y vueltos a poner, memorias USB. La lección para cualquier operador de cajeros: la seguridad de la máquina empieza por quién puede abrir la tapa y por saber enseguida que alguien la abrió, no solo por el cifrado.

> **En la práctica.** Si atiendes clientes, ante un «el cajero no me dio la plata pero me la descontaron», pide el lugar, la hora y el comprobante: con eso se busca en el registro del cajero y en el cuadre, y la mayoría de las veces el sistema ya lo sabe. Si trabajas en operaciones, la pregunta útil antes de comprar más efectivo es cuántos de tus *cash-outs* se habrían evitado pronosticando mejor cada día.

**Lo que te llevas:** el cajero no decide nada: pregunta al emisor y obedece; el trabajo del banco es responderle, tenerlo con efectivo y saber enseguida si alguien lo abre.

### Pruébate

- **¿Quién decide si el cajero entrega el dinero?**
  Respuesta: El banco emisor de la tarjeta, después de validar PIN, saldo, límites y riesgo; el cajero solo pide y obedece.
- **¿Para qué sirve XFS?**
  Respuesta: Para que la aplicación hable con el hardware de cualquier fabricante a través de una interfaz común: gestor y proveedores de servicios.
- **¿Qué significa que un retiro sea on-us?**
  Respuesta: Que la tarjeta es del mismo banco que opera el cajero, así que la solicitud no sale a la red interbancaria.
- **¿Cuánto sale de la cuenta de Patricia y a quién va cada parte?**
  Respuesta: 102,50: 100 en efectivo de los casetes de Banco Austral y 2,50 de recargo que cobra el dueño del cajero.
- **¿Qué diferencia hay entre *skimming* y *jackpotting*?**
  Respuesta: El primero roba datos de tarjetas; el segundo ataca la máquina para que entregue billetes sin tarjeta ni autorización.
- **¿Qué se compara en el cuadre de un cajero?**
  Respuesta: Lo cargado menos lo dispensado según el registro contra lo que queda en los casetes, incluido el de rechazo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué certificación exige PCI a los teclados de PIN de cajeros y terminales?
   Pista: busca «PCI PTS POI» en pcisecuritystandards.org.
2. ¿Cuántos cajeros por cada 100 000 adultos hay en tu país?
   Pista: busca el indicador del Banco Mundial «ATMs per 100,000 adults».
3. ¿Qué es un cajero reciclador y por qué reduce las visitas del transporte de valores?
   Pista: busca «cash recycling ATM».
4. ¿Cómo protege la caja fuerte contra explosiones y qué son las tintas que manchan billetes?
   Pista: busca «intelligent banknote neutralisation system».
5. ¿Cómo viaja el PIN cifrado desde el EPP hasta el banco?
   Pista: lee el capítulo de criptografía bancaria de este curso.

### Para saber más

- [Alerta del FBI sobre jackpotting, febrero de 2026 (PDF, inglés)](https://www.ic3.gov/CSA/2026/260219.pdf) · lectura
- [CEN: la especificación XFS 3.x (inglés)](https://www.cencenelec.eu/areas-of-work/xfs_cwa16926_351_release) · norma
- [CEN: XFS4IoT, la generación nueva (inglés)](https://www.cencenelec.eu/areas-of-work/xfs_cwa17852_release2021-1/) · norma
- [European Association for Secure Transactions, sobre delitos contra cajeros (inglés)](https://www.association-secure-transactions.eu/) · lectura
- [PCI SSC: seguridad de dispositivos de ingreso de PIN (inglés)](https://www.pcisecuritystandards.org/standards/pts-poi/) · norma

---

# Puntos de venta: terminales y redes

*En la caja del supermercado, Patricia mete su tarjeta en un aparato del tamaño de un teléfono. Este capítulo abre ese aparato, escucha lo que se dicen el chip y el terminal, explica por qué la banda se puede copiar y el chip no, y sigue el camino hasta el adquirente.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/15-puntos-de-venta.html.

Sábado 6 de marzo de 2027, 11:24, caja de Supermercados La Plaza. La cajera teclea **86,40** y el terminal de **Adquirencia Ejemplo** pide la tarjeta. Patricia Rojas la inserta por la ranura de abajo, marca su **PIN** (*Personal Identification Number*, número de identificación personal: su clave secreta) mientras cubre el teclado con la otra mano y espera. En la pantalla pasa «Leyendo tarjeta», «Ingrese PIN», «Conectando» y «Aprobada».

En esos dos segundos el terminal y el chip de la tarjeta mantuvieron una conversación de una decena de preguntas y respuestas, y el chip firmó la compra con un número que no se repetirá nunca. El mensaje que salió hacia el banco es el del capítulo [ISO 8583](https://aaramirez.github.io/banca/13-iso-8583.html).

## El terminal (POS) por dentro: lector, teclado de PIN, módulo seguro y comunicaciones

Un **POS** (*Point of Sale*, punto de venta) es la caja donde se cierra una venta; en el habla común, también el aparato que cobra con tarjeta, el **terminal de pago** (*payment terminal*). Por fuera parece un teléfono grueso; por dentro es un computador pequeño con mucha desconfianza.

> **Imagínalo así.** Es un notario de bolsillo: recoge la firma de la tarjeta, comprueba que quien la usa es quien dice y manda el acta al banco. Si alguien intenta abrirlo para mirar, destruye sus sellos antes de entregar nada.

*Diagrama: **El terminal por dentro.** Arriba, lo que toca el cliente: la antena sin contacto, la pantalla y el teclado de PIN. En el centro, el procesador con las aplicaciones y el módulo seguro, que guarda las claves. Abajo, el lector de chip y de banda y los radios de comunicación. El recinto seguro, de línea gruesa, se autodestruye si alguien lo abre.* ([ver el diagrama](https://aaramirez.github.io/banca/15-puntos-de-venta.html#15-diagrama-1))

- **Lectores**: el de **chip** (ranura), el de **banda** (la pista magnética que se desliza) y la **antena sin contacto** (*contactless*).
- **Teclado de PIN** (*PIN pad*): físico o en la pantalla. El PIN se cifra apenas se teclea.
- **Módulo seguro**: un circuito protegido que guarda las claves y hace el cifrado. Es el pariente pequeño del **HSM** (*Hardware Security Module*, módulo de seguridad de hardware) del banco, que se ve en [Criptografía bancaria](https://aaramirez.github.io/banca/21-criptografia-bancaria.html).
- **Comunicaciones**: cable, wifi o datos móviles (abajo).

Estos aparatos se certifican con **PCI PTS POI** (*PIN Transaction Security, Point of Interaction*, seguridad del punto de interacción), del consejo de seguridad de la industria de tarjetas, el **PCI SSC** (*Payment Card Industry Security Standards Council*). Exige, entre otras cosas, que el aparato borre sus claves si alguien lo manipula. Los estándares se ven en [Estándares de seguridad](https://aaramirez.github.io/banca/22-estandares-de-seguridad.html).

## Chip, banda y sin contacto: por qué la banda se copia y el chip no

La **banda magnética** (*magnetic stripe*) es una cinta con datos grabados: número, vencimiento, nombre y un código de verificación. Siempre los mismos. Quien lee la cinta una vez tiene todo y puede grabarlo en otra tarjeta. Es como escribir la contraseña en un papel y mostrarlo cada vez que se paga.

El **chip** es un computador diminuto con una clave secreta que **nunca sale** de él. En cada compra recibe datos nuevos (monto, fecha, un número al azar del terminal y su propio contador) y calcula con su clave un **criptograma** (*cryptogram*), una especie de sello que solo él puede producir para esa combinación. El banco, que conoce la clave, lo recalcula y compara.

*Diagrama: **Qué entrega cada tarjeta.** Arriba, la banda entrega los mismos datos en cada compra: copiarlos basta. Abajo, el chip entrega un sello distinto cada vez, calculado con una clave que no sale de la tarjeta: copiar un sello no sirve para la compra siguiente.* ([ver el diagrama](https://aaramirez.github.io/banca/15-puntos-de-venta.html#15-diagrama-2))

Los emisores refuerzan la diferencia con un detalle: el código de verificación que va en la banda no es el mismo que el que se guarda en el chip (este último se llama **iCVV**, *integrated circuit Card Verification Value*, valor de verificación del chip). Así, los datos que viajan por el chip no sirven para fabricar una banda que el banco acepte. Además, la banda lleva un **código de servicio** (*service code*) que anuncia si la tarjeta tiene chip: un terminal que lo lee y ve que sí pide insertarla en vez de deslizarla.

No todo es perfecto. Si el chip no se puede leer, muchos terminales permiten el **repliegue** (*fallback*) a la banda, y los ladrones intentan forzarlo. Los emisores lo vigilan comparando el modo de entrada del mensaje (campo 22) con lo que la tarjeta declara.

## EMV y el *kernel*: el diálogo entre la tarjeta y el terminal, verificación del tarjetahabiente (CVM) y decisión en línea o fuera de línea

**EMV** (de *Europay, Mastercard y Visa*, sus creadores) es el conjunto de especificaciones, hoy de la organización **EMVCo**, para que cualquier tarjeta con chip funcione en cualquier terminal. Dentro del terminal, la parte que ejecuta ese diálogo se llama **kernel** (núcleo): el programa certificado que sigue las reglas paso a paso. En sin contacto ha habido un kernel distinto por red de tarjetas, y en 2022 EMVCo publicó uno común, el **kernel 8** (*Book C-8*), para que todos puedan usarlo.

El diálogo de una compra con chip, resumido:

1. **Selección de la aplicación**: el terminal pregunta qué aplicaciones lleva la tarjeta (débito, crédito) y elige una, identificada por su **AID** (*Application Identifier*, identificador de la aplicación).
2. **Lectura de datos**: lee número, vencimiento y las capacidades de la tarjeta.
3. **Autenticación fuera de línea** (*offline data authentication*): con criptografía de clave pública comprueba que la tarjeta no es una copia burda.
4. **Verificación del tarjetahabiente** (**CVM**, *Cardholder Verification Method*, método de verificación): ¿es la persona?
5. **Gestión de riesgo del terminal**: mira montos y reglas para decidir si hay que preguntar al banco.
6. **Criptograma**: el chip decide y firma. Pide aprobar sin conexión, rechazar, o **ir en línea**.
7. **Respuesta del emisor**: si fue en línea, el banco contesta y puede devolver su propia firma para que el chip verifique que habló con el banco de verdad.

*Diagrama: **El diálogo EMV.** Tres participantes: la tarjeta, el terminal y el emisor. Los pasos numerados bajan en el tiempo: elegir aplicación, leer datos, comprobar la tarjeta, verificar a la persona, pedir el criptograma (ARQC), autorizar en línea y confirmar con el criptograma final.* ([ver el diagrama](https://aaramirez.github.io/banca/15-puntos-de-venta.html#15-diagrama-3))

Las siglas del criptograma dicen qué decidió el chip:

| Sigla | Nombre | Significa |
|---|---|---|
| **ARQC** | *Authorisation Request Cryptogram* | «Pregúntale al banco» |
| **ARPC** | *Authorisation Response Cryptogram* | La firma que devuelve el banco |
| **TC** | *Transaction Certificate* | Aprobada: el comprobante definitivo |
| **AAC** | *Application Authentication Cryptogram* | Rechazada |

Los métodos de verificación más usados son **PIN en línea** (se cifra y viaja al banco), **PIN fuera de línea** (lo verifica el propio chip), **firma** (cada vez menos) y **sin verificación** en montos pequeños. Con el teléfono, la verificación la hace el propio teléfono (huella o cara): se llama **CDCVM** (*Consumer Device CVM*). En la compra de Patricia se usó **PIN en línea**, y por eso su mensaje lleva el bloque de PIN en el campo 52.

La decisión **en línea o fuera de línea** importa. En línea, el banco ve cada compra en el momento. Fuera de línea (transporte, aviones), el chip y el terminal deciden solos con límites acumulados, y la compra se informa después; el riesgo lo asumen las reglas de la red. En los mercados de débito con buena conexión, casi todo va en línea.

> **Laboratorio interactivo: La compra con chip**
>
> Elige cómo se presenta la tarjeta (insertar, acercar o deslizar), el monto y el límite sin PIN del ejemplo. Avanza paso a paso y mira qué método de verificación se elige y si el terminal consulta al banco. Antes de cambiar el monto, apuesta: ¿pedirá PIN al acercar la tarjeta?
>
> Se usa en la página: https://aaramirez.github.io/banca/15-puntos-de-venta.html#15-lab-1

El sello de la compra de Patricia viaja en el campo 55 como datos **TLV** (*Tag-Length-Value*, etiqueta, longitud, valor). Los principales:

| Etiqueta | Dato | Valor |
|---|---|---|
| `9F02` | Monto | `000000008640` |
| `5F2A` | Moneda | `0840` (dólar) |
| `9A` | Fecha | `270306` |
| `9F36` | **ATC** (*Application Transaction Counter*, contador de compras de la tarjeta) | `0119`, es decir la 281.ª |
| `9F37` | Número impredecible del terminal | `7B2E91C4` |
| `9F27` | Tipo de criptograma | `80`: es un ARQC |
| `9F26` | El criptograma | `3A9F1C7B52D0E864` (ficticio) |

El ATC solo sube. Si llega un sello con un contador que ya se usó, el banco sabe que alguien está repitiendo una compra.

Ahora intenta engañar al banco: copia los datos de una compra con banda y de una con chip.

> **Laboratorio interactivo: Clonar la banda**
>
> Copia los datos de una compra hecha con banda y de una hecha con chip (datos simulados) e intenta usarlos en una compra nueva. Antes de pulsar, decide qué va a aceptar el banco.
>
> Se usa en la página: https://aaramirez.github.io/banca/15-puntos-de-venta.html#15-lab-2

### Práctica (en la terminal): Decodifica los datos de chip de una compra publicada

Vas a leer los datos de chip de una transacción de ejemplo que un usuario compartió en el foro de **jPOS** (una biblioteca de código abierto para mensajes de pago), con la biblioteca de código abierto **ber-tlv**. Son datos de ejemplo, sin número de tarjeta. Crea un entorno virtual e instala la biblioteca:

```
# Windows (PowerShell)
py -m venv emv
.\emv\Scripts\Activate.ps1
python -m pip install ber-tlv

# macOS y Linux
python3 -m venv emv
source emv/bin/activate
python -m pip install ber-tlv
```

Dos de los datos traen siglas nuevas: **TVR** (*Terminal Verification Results*, resultados de las verificaciones que hizo el terminal) y **AIP** (*Application Interchange Profile*, las capacidades que declara la tarjeta). Guarda esto como `chip.py` y ejecútalo con `python chip.py`:

```
from ber_tlv.tlv import Tlv

datos = ("9F26085C2B1447476C64A7" "9F270180" "9F1012" "0110A080002A0000C32700000000000000FF"
         "9F370456B7BFA0" "9F36021080" "95050080248800" "9A03220704" "9C0100"
         "9F0206000000002000" "5F2A020566" "82023800")
nombres = {0x9F26: "criptograma", 0x9F27: "tipo de criptograma", 0x9F10: "datos del emisor",
           0x9F37: "número impredecible", 0x9F36: "contador (ATC)", 0x95: "verificaciones (TVR)",
           0x9A: "fecha", 0x9C: "tipo de operación", 0x9F02: "monto", 0x5F2A: "moneda",
           0x82: "capacidades (AIP)"}

for etiqueta, valor in Tlv.parse(bytes.fromhex(datos)):
    print(f"{etiqueta:>4X}  {len(valor):2} bytes  {valor.hex().upper():36} {nombres[etiqueta]}")
```

1. Anota el monto, la moneda, el contador y el criptograma.
2. Cambia un carácter del monto y vuelve a correrlo. ¿Algo detecta el cambio?

**Qué observar:** el monto `000000002000` son 20,00; la moneda `0566` es el naira de Nigeria (ISO 4217); el contador `1080` en hexadecimal es la compra número 4 224 de la tarjeta; y el criptograma son 8 bytes. El decodificador no detecta nada al cambiar el monto: solo el emisor, que recalcula el criptograma con la clave del chip, podría descubrirlo.

## Sin contacto y billeteras del teléfono: NFC, límites sin PIN y tokens

Acercar la tarjeta usa **NFC** (*Near Field Communication*, comunicación de campo cercano), un radio que funciona a pocos centímetros. El chip es el mismo y sigue firmando cada compra; lo que cambia es el canal. Para agilizar, muchos países fijan un **límite sin PIN** (*contactless limit*): por debajo no se pide verificación; por encima, PIN o el teléfono. El valor lo define cada país y red, y además el emisor lleva la cuenta de compras sin PIN seguidas para pedirlo de vez en cuando.

Las **billeteras** del teléfono (Apple Pay, Google Wallet) agregan una capa: la tarjeta real no se guarda en el teléfono. Se guarda un **token**, un número sustituto que solo sirve desde ese aparato, y claves que generan un criptograma por compra. La red traduce el token al número real en el camino al banco. Si te roban el teléfono, el banco anula el token sin reemplazar el plástico.

*Diagrama: **El pago con el teléfono.** El teléfono presenta un token al terminal; el mensaje pasa por el adquirente y llega a la red, que consulta su bóveda de tokens, lo cambia por el número de la tarjeta y lo manda al emisor. El terminal y el comercio nunca ven el número real.* ([ver el diagrama](https://aaramirez.github.io/banca/15-puntos-de-venta.html#15-diagrama-4))

El comercio electrónico usa la misma idea con otros tokens: se ve en [Pasarelas de pago](https://aaramirez.github.io/banca/16-pasarelas-de-pago.html).

## SoftPOS y *Tap to Phone*: el teléfono del comercio como terminal

Si el terminal es un computador con antena NFC, un teléfono también puede serlo. Con **SoftPOS** o **Tap to Phone**, el comerciante instala una aplicación y cobra acercando la tarjeta a su propio teléfono. Apple lo anunció para el iPhone en febrero de 2022 (*Tap to Pay on iPhone*), y hay equivalentes en Android.

El problema es que un teléfono de uso general no es un aparato blindado. El PCI SSC publicó en noviembre de 2022 el estándar **MPoC** (*Mobile Payments on COTS*, pagos móviles en equipos comerciales de uso general), que combina dos anteriores: el de ingresar el PIN en la pantalla y el de cobrar sin contacto. Se apoya en la seguridad del software, en comprobaciones del teléfono desde un servidor y en las reglas de la red; un teléfono alterado debe quedar bloqueado.

Sirve sobre todo para quien no justifica un terminal: un vendedor ambulante, un técnico a domicilio o la segunda caja en temporada alta.

## La gestión de terminales (TMS): carga de aplicaciones, parámetros, claves y actualizaciones a distancia

Un adquirente puede tener decenas de miles de terminales. Los administra un **TMS** (*Terminal Management System*, sistema de gestión de terminales), que, a distancia:

- carga y actualiza **aplicaciones** y *kernels*;
- cambia **parámetros**: límites, tablas de **BIN** (*Bank Identification Number*, los primeros dígitos de la tarjeta, que identifican al emisor), redes aceptadas, textos de pantalla, horario de cierre;
- instala **claves**, con protocolos que evitan que viajen en claro (ver [Criptografía bancaria](https://aaramirez.github.io/banca/21-criptografia-bancaria.html));
- junta **estado**: batería, señal, versión, errores, y avisa cuando uno deja de reportarse.

*Diagrama: **La gestión a distancia.** A la izquierda, el TMS del adquirente; en el centro, la red; a la derecha, los terminales. Flechas de bajada: aplicaciones, parámetros y claves. Flechas de subida: inventario, estado y alertas.* ([ver el diagrama](https://aaramirez.github.io/banca/15-puntos-de-venta.html#15-diagrama-5))

Un detalle práctico: una actualización de parámetros mal hecha puede dejar a miles de comercios sin cobrar a la vez. Por eso se despliega por grupos, con vuelta atrás.

## Comunicaciones del POS: telefonía, Ethernet, wifi, datos móviles y la red privada del adquirente

El terminal necesita un camino hasta el adquirente, y la elección depende del local:

| Medio | Cuándo | A cuidar |
|---|---|---|
| **Línea telefónica** (marcado, *dial-up*) | equipos antiguos o zonas sin otra cosa | lento: conecta en cada venta; en retirada |
| **Ethernet** (cable de red) | cajas fijas de supermercados | separar la red de pagos del resto |
| **Wifi** | restaurantes y tiendas | contraseña, red aparte para pagos |
| **Datos móviles** (4G/5G con **SIM** propia, *Subscriber Identity Module*, la tarjeta que identifica la línea móvil) | terminales portátiles, ferias, taxis | cobertura y plan de datos |
| **Red privada del adquirente** (**APN** privado, *Access Point Name*, nombre del punto de acceso a la red de datos; enlaces dedicados) | cadenas grandes | costo y redundancia |

En todos los casos, los datos van cifrados desde el terminal (el estándar **TLS**, *Transport Layer Security*, seguridad de la capa de transporte, y a menudo cifrado de punta a punta propio de pagos), de modo que la red del comercio solo transporta un sobre cerrado. Muchos terminales tienen dos caminos y pasan al segundo si el primero cae. La red por dentro está en [Redes de computadoras](https://aaramirez.github.io/redes-de-computadoras/temario.html).

## La red del adquirente, los agregadores de pago y los facilitadores para pequeños comercios

El terminal no habla con los bancos: habla con su **adquirente** (*acquirer*), el que tiene el contrato con el comercio. El adquirente agrupa a todos sus terminales, enruta cada venta a la red que corresponde (como las de [Tarjetas y redes](https://aaramirez.github.io/banca/12-tarjetas-y-redes.html)), responde por el comercio ante las redes y le deposita el dinero menos la comisión.

Para un puesto pequeño, firmar directo con un adquirente puede ser demasiado papeleo. De ahí los **agregadores de pago** y **facilitadores** (*payment facilitators*, o *PayFac*): ellos tienen el contrato con el adquirente y dan de alta a cientos de miles de comercios pequeños bajo su paraguas, a menudo en minutos y con un lector barato. El precio de esa comodidad es que responden por ellos y, por tanto, los vigilan y pueden retener fondos.

*Diagrama: **Dos caminos hasta las redes.** Arriba, el supermercado firma directo con Adquirencia Ejemplo, con su red privada. Abajo, muchos comercios pequeños entran por un facilitador, que tiene un solo contrato con el adquirente. Los dos terminan en la red de tarjetas y en el emisor.* ([ver el diagrama](https://aaramirez.github.io/banca/15-puntos-de-venta.html#15-diagrama-6))

Sigue más allá en [Puntos de venta](https://aaramirez.github.io/puntos-de-venta/temario.html): aquí te llevas qué pasa entre la tarjeta y el adquirente; allá está el terminal a fondo, su certificación y la operación de un parque completo.

> **Un caso real.** Un comercio de la región descubrió que un empleado había reemplazado un terminal de la barra por uno casi idéntico, para capturar tarjetas. Lo delató el inventario: el número de serie del equipo conectado no coincidía con el registrado en el TMS. Desde entonces revisa los sellos y los números de serie al abrir cada turno.

> **En la práctica.** Si eres comerciante o atiendes a uno: no dejes un terminal sin vigilancia, revisa que no tenga piezas añadidas, no permitas que un «técnico» no anunciado se lo lleve y pide siempre que el cliente marque su PIN sin que lo veas. Si un chip no lee, desconfía antes de deslizar.

**Lo que te llevas:** el chip firma cada compra con una clave que no sale de la tarjeta; el terminal dialoga con él, cifra lo que viaja y entrega la venta a su adquirente.

### Pruébate

- **¿Por qué la banda magnética se puede copiar y el chip no?**
  Respuesta: La banda entrega los mismos datos cada vez; el chip calcula con una clave que no sale de la tarjeta un sello distinto para cada compra.
- **¿Qué es el CVM y cuáles son los más comunes?**
  Respuesta: El método para verificar a la persona: PIN en línea, PIN fuera de línea, firma, sin verificación y el del teléfono (CDCVM).
- **¿Qué quiere decir un criptograma de tipo ARQC?**
  Respuesta: Que el chip pide que el terminal consulte al emisor en línea.
- **¿Para qué sirve el contador de transacciones (ATC)?**
  Respuesta: Sube en cada compra; un valor repetido delata que alguien está reutilizando datos.
- **¿Qué se guarda en la billetera del teléfono en lugar de la tarjeta?**
  Respuesta: Un token, un número sustituto ligado a ese aparato, con claves para generar criptogramas.
- **¿Qué hace un facilitador de pagos?**
  Respuesta: Tiene el contrato con el adquirente y da de alta a muchos comercios pequeños bajo su propio nombre, asumiendo parte del riesgo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué pasa en la caja si la tabla de BIN del terminal está desactualizada y llega una tarjeta de un rango nuevo?
   Pista: busca «BIN table update payment terminal».
2. ¿Cuál es hoy el límite de compra sin PIN en tu país y después de cuántas compras seguidas te vuelve a pedir el PIN tu emisor?
   Pista: mira el sitio de tu banco o de la red de tarjetas.
3. ¿Qué es la autenticación dinámica de datos (DDA y CDA) frente a la estática?
   Pista: busca «EMV SDA DDA CDA».
4. ¿Cómo se protegen las claves de un terminal con DUKPT?
   Pista: busca «DUKPT ANSI X9.24» o lee el capítulo de criptografía bancaria.
5. ¿Qué es la emulación de tarjeta por servidor (HCE) en Android?
   Pista: busca «Android host-based card emulation».

### Para saber más

- [EMVCo: la tecnología del chip de contacto (inglés)](https://www.emvco.com/emv-technologies/emv-contact-chip/) · norma
- [EMVCo: publicación del kernel 8 sin contacto (inglés)](https://www.emvco.com/news/emvco-publishes-emv-contactless-kernel-specification/) · lectura
- [PCI SSC: pagos en teléfonos comerciales, MPoC (inglés)](https://www.pcisecuritystandards.org/standards/mobile-payments-on-cots/) · norma
- [Apple: Tap to Pay on iPhone (inglés)](https://www.apple.com/newsroom/2022/02/apple-unveils-contactless-payments-via-tap-to-pay-on-iphone/) · lectura
- [El foro de jPOS con los datos de chip de la práctica (inglés)](https://groups.google.com/g/jpos-users/c/Zl1vDxzgT28) · lectura
- [ber-tlv: el decodificador de la práctica (inglés)](https://github.com/toumilov/python-ber-tlv) · código

---

# Pasarelas de pago y comercio electrónico

*Patricia compra una licuadora en una tienda en línea y nadie ve su tarjeta. Este capítulo sigue ese pago de 129,90: quién recibe el número, cómo comprueba su banco que es ella, qué queda guardado en la tienda y cómo sabe el comercio que de verdad le pagaron.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/16-pasarelas-de-pago.html.

Miércoles 10 de marzo de 2027, 20:15. Patricia Rojas está en el sofá con el teléfono. En **Hogar Ejemplo**, una tienda en línea, encontró una licuadora por **129,90** dólares. Toca «Pagar», escribe los datos de su tarjeta de crédito terminada en **4417**, el banco le pide que apruebe en la app y en pocos segundos aparece «Pago aprobado. Pedido confirmado». El cobro quedó registrado en la pasarela con el identificador `PE-7F3A21`.

En el supermercado, el sábado anterior, Patricia metió la tarjeta en un aparato, marcó su **PIN** (*Personal Identification Number*, número de identificación personal: su clave secreta) y el chip firmó la compra. Aquí no hay aparato, ni chip, ni PIN. La tienda no la ve, y quien escribe los datos podría ser cualquiera que los haya copiado. Todo lo que este capítulo cuenta nace de ese hueco: cómo llega el dinero y cómo se sabe que la compra la hizo quien dice haberla hecho.

*Diagrama: **El pago de la licuadora, de punta a punta.** Participantes de izquierda a derecha: Patricia en su teléfono, la tienda Hogar Ejemplo, **Pasarela Ejemplo**, el adquirente **Adquirencia Ejemplo**, la red de tarjetas (Visa, como ejemplo del mercado) y el emisor, que es Banco Ejemplo con su procesador. El tiempo corre hacia abajo. ① Patricia compra la licuadora en la tienda; ② escribe la tarjeta en el formulario de la pasarela; ③ la pasarela la autentica con su banco (3-D Secure); ④ pide la autorización al adquirente, que la manda a la red y esta al emisor (mensaje `0100`); ⑤ el emisor decide y contesta (`0110`) por la red y el adquirente hasta la pasarela; ⑥ la pasarela avisa a la tienda, que confirma el pedido. El dinero todavía no se movió: eso llega con la liquidación.* ([ver el diagrama](https://aaramirez.github.io/banca/16-pasarelas-de-pago.html#16-diagrama-1))

## Pasarela, procesador, proveedor de servicios de pago (PSP) y adquirente: quién es quién en una compra en línea

> **Imagínalo así.** Imagina un restaurante que no quiere manejar efectivo. Contrata a alguien que recibe el pago en la mesa (la pasarela), a una oficina que hace las gestiones y lleva las cuentas (el procesador) y a un banco que responde por el restaurante ante las redes y le deposita el dinero (el adquirente). El restaurante solo cocina.

Cuatro palabras aparecen mezcladas en los contratos y conviene separarlas:

- La **pasarela de pagos** (*payment gateway*) es la puerta de entrada técnica: recibe los datos de pago de la tienda, los protege, los envía a quien debe autorizarlos y devuelve la respuesta. En este capítulo es Pasarela Ejemplo.
- El **procesador** (*processor*) es quien mueve los mensajes y lleva los registros de las transacciones por cuenta de un banco: hay procesadores del lado del comercio y del lado del emisor. En el caso, Procesadora Ejemplo procesa las tarjetas de Banco Ejemplo.
- El **adquirente** (*acquirer*) es la entidad que tiene el contrato con el comercio, responde ante las redes por lo que ese comercio hace y le deposita el dinero. Aquí es Adquirencia Ejemplo.
- El **proveedor de servicios de pago**, o **PSP** (*payment service provider*), es una empresa que junta varias de esas funciones en un solo contrato. Un tipo de PSP, el **facilitador de pagos** (*payment facilitator*), agrupa a muchos comercios pequeños bajo su propia afiliación con el adquirente, para que una tienda nueva venda el mismo día.

En el mercado las fronteras se borran: una misma empresa puede ser pasarela, procesador y PSP. Lo que no cambia es la pregunta que hay que hacerle a cada proveedor: **¿quién responde ante la red si algo sale mal y en qué cuenta se deposita el dinero?**

Del otro lado está el **emisor** (*issuer*), el banco que entregó la tarjeta, y la **red de tarjetas** (*card network*), que conecta adquirentes y emisores. El capítulo [Tarjetas y redes](https://aaramirez.github.io/banca/12-tarjetas-y-redes.html) explica esos papeles, y el capítulo [ISO 8583](https://aaramirez.github.io/banca/13-iso-8583.html) el mensaje con que se pide la autorización: la compra en línea termina hablando el mismo idioma que la de la tienda física.

## Tarjeta no presente: por qué es más riesgosa y quién paga el fraude

Una compra con **tarjeta presente** (*card present*, CP) deja una prueba fuerte: el chip genera un código único para esa compra y el PIN demuestra que quien la usa lo conoce. En una compra con **tarjeta no presente** (*card not present*, CNP), que incluye internet, teléfono y correo, solo viajan datos que se pueden copiar: número, fecha de vencimiento y el **código de seguridad**, los tres dígitos del reverso (**CVV2**, *Card Verification Value 2*, o **CVC2**, *Card Validation Code 2*: valor de verificación de la tarjeta). Quien roba una base de datos o engaña a alguien con una página falsa tiene todo lo que hace falta.

De ahí que las compras remotas sean el blanco preferido del fraude: se hacen a distancia, a gran escala y sin mostrar la cara.

¿Y quién pierde el dinero? Si Patricia ve en su estado de cuenta una compra que no hizo, la reclama al emisor y empieza un **contracargo** (*chargeback*): el emisor le devuelve el dinero y pide que se lo devuelvan del otro lado. Las reglas de las redes deciden quién lo asume, y en línea la respuesta suele ser dura para el comercio:

| Situación | ¿Quién suele pagar el fraude? |
|---|---|
| Compra con chip y PIN en el comercio | El emisor |
| Compra en línea sin autenticación del cliente | El comercio, a través del adquirente |
| Compra en línea autenticada con 3-D Secure | El emisor |

La tabla es una simplificación: las reglas cambian por red, país y tipo de tarjeta, y hay reclamos (mercadería que no llegó, cobro duplicado) que no dependen de la autenticación. La idea que queda es esta: **quien no autentica, se queda con la pérdida**. Por eso el comercio en línea tiene un interés económico en preguntar «¿eres tú?».

## El formulario de pago: página alojada, campos incrustados y el alcance de PCI que cada uno trae

La norma **PCI DSS** (*Payment Card Industry Data Security Standard*, estándar de seguridad de datos de la industria de tarjetas de pago), que mantiene el consejo **PCI SSC** (*PCI Security Standards Council*), se aplica a todo sistema que guarde, procese o transmita datos de tarjeta. Esos sistemas forman su **alcance** (*scope*): más sistemas dentro, más controles y más auditoría. La forma de poner el formulario de pago decide cuánto cae dentro.

*Diagrama: **Tres formas de pedir la tarjeta.** Tres columnas. En la **página alojada** la tienda manda al cliente a una página de la pasarela y la tarjeta nunca toca la tienda. En los **campos incrustados** la página es de la tienda, pero cada casilla de la tarjeta vive en un marco (*iframe*) servido por la pasarela. En el **formulario propio** la tienda recibe los datos y los reenvía. La barra de abajo de cada columna muestra cuánto del sistema de la tienda entra al alcance de PCI: poco, algo más y todo.* ([ver el diagrama](https://aaramirez.github.io/banca/16-pasarelas-de-pago.html#16-diagrama-2))

- **Página alojada** (*hosted payment page*). El cliente sale de la tienda hacia una página de la pasarela, paga y vuelve. La tienda nunca ve el número. Es la forma más simple y la que menos control del diseño da.
- **Campos incrustados** (*hosted fields* o *iframe*). La tienda diseña la página, pero las casillas de la tarjeta se cargan desde la pasarela en un marco aislado. El navegador impide que el código de la tienda lea lo que se escribe dentro.
- **Formulario propio con envío directo** (*direct post*) o **API** (*Application Programming Interface*, interfaz de programación de aplicaciones). La página de la tienda construye el formulario. Aunque los datos vayan directo a la pasarela desde el navegador, quien controle la página puede robarlos; y si pasan por el servidor de la tienda, todo ese servidor entra en el alcance.

PCI DSS permite a muchos comercios validarse con un **cuestionario de autoevaluación** (*Self-Assessment Questionnaire*, SAQ). El **SAQ A** es para quien delega por completo los datos a un proveedor certificado (página alojada o marco); el **SAQ A-EP**, para quien no toca los datos pero cuya página puede afectar la seguridad del pago; el **SAQ D**, para quien los maneja.

Hay un detalle reciente que importa para quien tiene una tienda. PCI DSS 4.0.1 obliga desde el 31 de marzo de 2025 a controlar los **scripts** (programas) que corren en la página de pago, porque un atacante que logra inyectar uno puede copiar la tarjeta mientras el cliente la escribe (se conoce como *e-skimming*). En enero de 2025 el PCI SSC quitó dos de esos requisitos del SAQ A y, a cambio, añadió una condición para usarlo: el comercio debe confirmar que su sitio no es susceptible a ataques de scripts que puedan afectar el sistema de pago. Traducido: poner un marco de la pasarela no exime a la tienda de cuidar su página. La defensa contra inyecciones en páginas web se ve en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/07-inyeccion-y-web.html) y los estándares de tarjetas, en el capítulo [Estándares de seguridad](https://aaramirez.github.io/banca/22-estandares-de-seguridad.html).

## 3-D Secure 2: autenticación sin fricción, desafío y el cambio de responsabilidad

**3-D Secure** (3DS) es el protocolo con el que el emisor comprueba, antes de autorizar, que quien compra es el titular. Lo publica **EMVCo** (la organización de las redes que mantiene las especificaciones **EMV**, de *Europay, Mastercard y Visa*, para tarjetas y pagos) y las redes lo ofrecen con nombres comerciales propios. «3-D» viene de tres dominios: el del comercio y el adquirente, el de la red y el del emisor.

> **Imagínalo así.** Un portero de un edificio deja pasar sin preguntar al vecino que reconoce y pide identificación al desconocido. 3-D Secure 2 hace lo mismo: mira pistas sobre quién llega y solo molesta cuando hay dudas.

La versión 2 cambia la experiencia. La primera versión sacaba al cliente a una página con una contraseña casi siempre olvidada. La segunda envía al emisor muchos datos del contexto (dispositivo, navegador, dirección de entrega, historial del cliente en la tienda) y deja que el emisor decida:

- **Sin fricción** (*frictionless*): el emisor autentica sin preguntar nada. El cliente solo ve una breve rueda girando.
- **Desafío** (*challenge*): el emisor pide una prueba, como aprobar en la app del banco, un código o huella.

Las piezas y los mensajes tienen nombre propio:

| Pieza | Quién la opera | Qué hace |
|---|---|---|
| Servidor 3DS (*3DS Server*) | La pasarela o el comercio | Arma y envía la petición |
| Servidor de directorio (*Directory Server*, DS) | La red de tarjetas | Sabe qué emisor tiene cada número y le pasa la petición |
| Servidor de control de acceso (*Access Control Server*, ACS) | El emisor (o su procesador) | Decide y, si hace falta, muestra el desafío |

*Diagrama: **Autenticación 3-D Secure 2.** Participantes: el teléfono de Patricia, el servidor 3DS de Pasarela Ejemplo, el directorio de la red y el ACS de Banco Ejemplo, operado por Procesadora Ejemplo. ① El servidor 3DS envía la petición de autenticación (**AReq**, *Authentication Request*) con los datos del contexto; ② el directorio la reenvía al ACS; ③ el ACS responde (**ARes**, *Authentication Response*, respuesta de autenticación) con un estado: `Y` autenticado sin fricción o `C` pide desafío. Si es `C`, ④ el teléfono abre el desafío (**CReq**, *Challenge Request*, petición de desafío) directo contra el ACS, Patricia aprueba en su app y el ACS le contesta (**CRes**, *Challenge Response*, respuesta del desafío); ⑤ el ACS confirma por el directorio el resultado (**RReq**, *Results Request*, mensaje de resultado). ⑥ La pasarela guarda la prueba criptográfica y pide la autorización con ella.* ([ver el diagrama](https://aaramirez.github.io/banca/16-pasarelas-de-pago.html#16-diagrama-3))

El estado que devuelve el emisor tiene varios valores posibles: `Y` (autenticado), `C` (requiere desafío), `N` (no autenticado), `R` (rechazado, no insistir), `A` (intento: se probó pero el emisor no participa) y `U` (no se pudo, por un fallo). Cuando hay éxito, el emisor entrega un **valor de autenticación** (*authentication value*, en Visa llamado **CAVV**, *Cardholder Authentication Verification Value*, valor de verificación de la autenticación del titular), un código ligado a esa compra, y un **indicador de comercio electrónico** (*Electronic Commerce Indicator*, ECI) que resume el resultado. Ambos viajan dentro del mensaje de autorización.

Ahí está el **cambio de responsabilidad** (*liability shift*): si la compra va autenticada y luego resulta fraudulenta, la pérdida pasa del comercio al emisor. No cubre reclamos por producto no recibido ni es automática en todos los casos (por ejemplo, con ciertas exenciones que el comercio pide). Y algunas normas vuelven obligatoria la autenticación: en Europa, la **autenticación reforzada del cliente** (*Strong Customer Authentication*, SCA) de la **PSD2** (*Second Payment Services Directive*, segunda directiva de servicios de pago de la Unión Europea) pide dos factores en muchas compras en línea, con excepciones, por ejemplo montos bajos o riesgo bajo.

Prueba los dos caminos, el que pasa sin preguntas y el que pide un desafío.

> **Laboratorio interactivo: La compra en línea**
>
> Elige las condiciones de la compra, apuesta si el banco pedirá un desafío y luego avanza mensaje por mensaje entre la tienda, la pasarela, el 3-D Secure, la red y el emisor. Cambia el monto, el dispositivo y el saldo para ver un caso sin fricción, uno con desafío y algunos rechazos.
>
> Antes de avanzar: ¿el banco de Patricia pedirá un desafío?
>
> Se usa en la página: https://aaramirez.github.io/banca/16-pasarelas-de-pago.html#16-lab-1

La tarjeta de Patricia es nueva (se emitió en febrero), es su primera compra en Hogar Ejemplo y la entrega va a una dirección que la tienda no había visto. El ACS de Banco Ejemplo responde con `C`, Patricia recibe un aviso en la app, aprueba con su huella y la compra sigue.

## Tokenización: el token del comercio, el token de la red y el del teléfono

Una tienda que quiere que Patricia no tenga que volver a escribir su tarjeta tiene que recordar algo. Guardar el número es guardar el botín. La **tokenización** (*tokenization*) reemplaza el número real, el **PAN** (*Primary Account Number*, número principal de la cuenta, los 16 dígitos), por un valor que no sirve fuera de su contexto.

> **Imagínalo así.** En un guardarropa entregas tu abrigo y recibes una ficha con un número. La ficha solo sirve en ese guardarropa: si la pierdes en la calle, nadie puede usarla para sacar abrigos de otro lugar.

Hay tres tokens distintos y se confunden con facilidad:

| Token | Quién lo crea | Dónde sirve | Qué protege |
|---|---|---|---|
| **Del comercio** (*merchant* o *gateway token*) | La pasarela, en su bóveda | Solo para ese comercio en esa pasarela | La base de datos de la tienda |
| **De red** (*network token*) | La red de tarjetas, como proveedor de tokens (*Token Service Provider*) | Para el comercio que lo pidió: en cada compra que hace el cliente va con un criptograma nuevo; en los cobros que inicia el comercio, con el dato que fije cada red | La tarjeta en todo el camino; sigue funcionando si se reemplaza la tarjeta física |
| **Del teléfono** (billetera) | La red, al agregar la tarjeta a la billetera del teléfono | Solo desde ese dispositivo | La tarjeta guardada en el teléfono |

El token de red y el del teléfono siguen la especificación **EMV de tokenización de pagos** (*EMV Payment Tokenisation*): parecen un número de tarjeta (pasan el algoritmo de Luhn, la comprobación de dígito que usan las tarjetas), pero son otro número, con límites propios. En la billetera, se llama a veces **DPAN** (*Device PAN*).

*Diagrama: **Qué número queda en cada sistema.** Filas: la tienda, la pasarela, la red y el emisor. Con el número guardado tal cual, todos ven el número real. Con token del comercio, la tienda solo guarda `tok_…` y la pasarela mantiene la correspondencia en su bóveda. Con token de red, la tienda y la pasarela guardan un número sustituto, la red sabe a cuál PAN corresponde y el emisor recibe el PAN real más el criptograma que lo acompaña. Con el token del teléfono pasa lo mismo, salvo que el sustituto está ligado a ese aparato.* ([ver el diagrama](https://aaramirez.github.io/banca/16-pasarelas-de-pago.html#16-diagrama-4))

> **Laboratorio interactivo: Tokens**
>
> Elige qué guarda la tienda, deja que Patricia guarde su tarjeta y luego «roba» la base de datos de la tienda. Mira qué número quedó en cada sistema y qué puede hacer el ladrón con lo que se llevó.
>
> Antes de robar: ¿qué crees que podrá hacer el ladrón con lo que se lleve?
>
> Se usa en la página: https://aaramirez.github.io/banca/16-pasarelas-de-pago.html#16-lab-2

## Pagos recurrentes, tarjeta guardada y actualización automática de tarjetas vencidas

Suscripciones de música, el seguro mensual, la membresía del gimnasio: cobros que ocurren sin que el cliente esté. Las redes distinguen quién dispara el cobro:

- **Iniciado por el cliente** (*cardholder-initiated transaction*, CIT): Patricia está ahí, aprieta «Pagar» y puede autenticarse. Así empieza casi toda suscripción: el primer cobro se autentica y la tienda pide permiso para guardar la tarjeta.
- **Iniciado por el comercio** (*merchant-initiated transaction*, MIT): la tienda cobra más tarde según lo acordado, sin el cliente. Se envía referencia al primer cobro autorizado, para que el emisor sepa que no es una compra sorpresa.

Las tarjetas vencen o se reemplazan, y el cobro recurrente se cae. Para evitarlo, las redes ofrecen servicios de **actualización de cuentas** (*account updater*), como Visa Account Updater o Mastercard Automatic Billing Updater: el emisor informa el número o la fecha nuevos y los comercios inscritos los reciben. Con tokens de red el efecto es todavía más directo: el token sigue siendo el mismo y la red lo apunta a la tarjeta nueva.

Para el cliente es cómodo y a veces desconcierta: tras el robo de la cartera, Patricia recibirá una tarjeta nueva, y algunos cobros automáticos seguirán llegando a ella. Para el banco y la tienda la regla es pedir consentimiento claro y dar una forma fácil de cancelar.

Un cobro recurrente debe además sobrevivir a fallas: si la tienda no recibe respuesta, ¿reintenta o no? La respuesta técnica es la **idempotencia** (*idempotency*): la tienda envía con cada cobro una clave única, y si repite la petición con la misma clave, la pasarela devuelve el resultado anterior en vez de cobrar dos veces.

## Conciliación del comercio: lo que vendió, lo que le autorizaron y lo que le depositaron

Para el comercio, «aprobado» no significa «en mi cuenta». Hay tres momentos:

1. **Autorización**: el emisor reserva el monto del límite de Patricia. No se mueve dinero.
2. **Captura** (*capture*): la tienda confirma que cobra (a veces al despachar) y la transacción entra a liquidación.
3. **Liquidación** (*settlement*) y **depósito**: el adquirente paga al comercio, menos las comisiones, uno o varios días después (**D+1**, **D+2**, día siguiente o dos días después).

**Conciliar** (*reconciliation*) es comprobar que las tres cuentas cuadran. Un día de Hogar Ejemplo, con cifras simuladas:

| Concepto | Monto (USD) |
|---|---|
| Pedidos registrados por la tienda | 12 450,00 |
| Autorizados y capturados (uno de 129,90 fue rechazado) | 12 320,10 |
| Reembolsos | −89,00 |
| Comisión del adquirente y la pasarela (2,5 % de 12 320,10) | −308,00 |
| Depósito esperado en D+2 | 11 923,10 |

*Diagrama: **Tres columnas que deben cuadrar.** A la izquierda, lo que dice la tienda; en el centro, lo que dice la pasarela; a la derecha, lo que dice el banco en el estado de cuenta. Cada flecha une la misma transacción por su identificador. Las que no encuentran pareja son las excepciones: un pedido sin cobro, un cobro sin pedido, un depósito que no llega.* ([ver el diagrama](https://aaramirez.github.io/banca/16-pasarelas-de-pago.html#16-diagrama-5))

Las excepciones típicas: el cliente cerró el navegador antes de volver a la tienda, pero el cobro sí se hizo; el aviso de la pasarela se perdió; hay un contracargo que se descontó de un depósito; el monto difiere por comisiones. Por eso la tienda no debe confiar en lo que le muestra el navegador del cliente. La fuente es el **webhook** (aviso que la pasarela envía a un servidor del comercio cuando algo cambia) y, detrás, los **archivos de liquidación** (*settlement files*) del adquirente.

Un webhook puede llegar tarde, repetido o en desorden. La tienda lo trata como idempotente (procesa cada evento una sola vez, por su identificador) y verifica su **firma** (*signature*), para que nadie pueda avisarle de un pago que no existe.

### Práctica (en el navegador): Paga en una pasarela de prueba y mira qué le llega al comercio

Usa el modo de prueba de Stripe, una pasarela pública, como ejemplo del mercado. **Pide registro**: necesitas crear una cuenta gratuita (no pide datos bancarios para el modo de prueba); si prefieres no registrarte, haz la práctica siguiente, que no usa ninguna cuenta. **Nunca uses una tarjeta real**: el modo de prueba solo acepta los números publicados en su documentación. Abre también [webhook.site](https://webhook.site), que te da una dirección desechable que muestra lo que recibe; úsala solo con datos de prueba.

1. En webhook.site copia tu URL única.
2. En tu panel de Stripe, en modo de prueba, crea un destino de eventos (*webhook*) con esa URL y elige los eventos `payment_intent.succeeded`, `payment_intent.payment_failed` y `charge.succeeded`.
3. Crea un **enlace de pago** (*payment link*) con un producto de 129,90 USD y ábrelo.
4. Paga con `4242 4242 4242 4242` (aprobada), fecha futura y cualquier CVC.
5. Repite con `4000 0000 0000 0002` (rechazada) y con `4000 0000 0000 9995` (sin fondos).
6. Paga con `4000 0000 0000 3220` (pide 3-D Secure): en la ventana de desafío de prueba, acéptalo una vez y falla otra.
7. En el panel abre cada pago y busca el estado, el código de rechazo (*decline code*) y el identificador de la forma de pago (`pm_…`). En webhook.site mira los eventos que llegaron.

**Qué observar:** el comercio nunca ve el número completo, solo un identificador (el token), la marca y los últimos cuatro dígitos; el rechazo llega con un código (`generic_decline`, `insufficient_funds`); el 3-D Secure aparece como una ventana aparte antes del resultado; y el webhook llega al «comercio» aunque cierres la pestaña, por eso es la fuente para marcar un pedido como pagado.

### Práctica (en la terminal): La misma prueba sin cuenta: una pasarela simulada en Python

Si no quieres registrarte en ningún servicio, este programa hace de pasarela y de tienda a la vez en tu computadora, solo con la biblioteca estándar. Entrega un **token**, rechaza con códigos, firma el aviso con **HMAC** (*Hash-based Message Authentication Code*, código de autenticación de mensajes basado en hash: un sello que solo puede calcular quien conoce el secreto) y no cobra dos veces la misma petición. Las tarjetas son los números de prueba de arriba: no escribas uno real. Guarda esto como `pasarela.py`:

```
import hashlib, hmac, json, secrets

SECRETO = secrets.token_bytes(32)          # lo comparten la pasarela y la tienda
TARJETAS = {"4242424242424242": None,
            "4000000000000002": "generic_decline",
            "4000000000009995": "insufficient_funds"}
cobros = {}                                 # clave de idempotencia -> resultado
tokens = {}                                 # token -> número (solo en la pasarela)
pedidos_pagados = set()

def tokenizar(numero):
    token = "tok_" + secrets.token_hex(6)
    tokens[token] = numero
    return token

def firmar(cuerpo):
    return hmac.new(SECRETO, cuerpo, hashlib.sha256).hexdigest()

def cobrar(token, centavos, pedido, clave):
    if clave in cobros:
        print("  (clave repetida: se devuelve el resultado anterior)")
        return cobros[clave]
    motivo = TARJETAS.get(tokens[token], "invalid_number")
    evento = {"id": "evt_" + secrets.token_hex(4), "pedido": pedido,
              "centavos": centavos, "ultimos4": tokens[token][-4:],
              "estado": "rechazado" if motivo else "aprobado", "codigo": motivo}
    cuerpo = json.dumps(evento).encode()
    cobros[clave] = (evento, cuerpo, firmar(cuerpo))
    return cobros[clave]

def tienda_recibe(cuerpo, firma):
    if not hmac.compare_digest(firmar(cuerpo), firma):
        print("  tienda: firma inválida, se ignora el aviso")
        return
    evento = json.loads(cuerpo)
    if evento["estado"] == "aprobado":
        pedidos_pagados.add(evento["pedido"])
    print("  tienda:", evento["pedido"], evento["estado"], evento["codigo"] or "")

for numero, pedido in zip(TARJETAS, ["A-1", "A-2", "A-3"]):
    token = tokenizar(numero)
    evento, cuerpo, firma = cobrar(token, 12990, pedido, "clave-" + pedido)
    print(pedido, token, "****" + evento["ultimos4"])
    tienda_recibe(cuerpo, firma)

print("Reintento del pedido A-1")
tienda_recibe(*cobrar(tokenizar("4242424242424242"), 12990, "A-1", "clave-A-1")[1:])

print("Aviso falsificado para A-2")
evento, cuerpo, firma = cobros["clave-A-2"]
tienda_recibe(cuerpo.replace(b"rechazado", b"aprobado"), firma)

print("Cobros creados:", len(cobros), " pedidos pagados:", sorted(pedidos_pagados))
```

Ejecútalo:

```
# Windows (PowerShell)
py pasarela.py

# macOS y Linux
python3 pasarela.py
```

1. Mira qué ve la tienda de cada tarjeta: el token y los últimos cuatro dígitos.
2. Cambia `"clave-A-1"` en el reintento por `"clave-nueva"` y vuelve a correrlo. ¿Cuántos cobros quedan?

**Qué observar:** salen tres pedidos (uno aprobado y dos rechazados, con `generic_decline` e `insufficient_funds`); el reintento con la misma clave no crea otro cobro, y por eso quedan 3; el aviso alterado se ignora porque la firma ya no coincide, así que solo A-1 queda pagado. Con la clave nueva aparecen 4 cobros: la misma compra se habría cobrado dos veces.

## Otros medios en la misma pasarela: transferencias, QR, billeteras y compra ahora, paga después

La página de pago de una tienda suele ofrecer más que la tarjeta. La pasarela conecta cada **medio de pago** (*payment method*) con su propia red:

- **Transferencia inmediata o desde la cuenta**: el cliente paga de su banco a la tienda, sin tarjeta. En el curso, por PagoAhora, el sistema de pagos inmediatos del banco central; lo ves en [Pagos locales](https://aaramirez.github.io/banca/18-pagos-locales.html).
- **QR** (*Quick Response*, respuesta rápida): la tienda muestra un código que el cliente escanea con la app de su banco.
- **Billeteras** (*wallets*): una app o el teléfono guarda la tarjeta con un token o mantiene un saldo propio.
- **Compra ahora, paga después** (*Buy Now, Pay Later*, BNPL): un proveedor paga a la tienda y el cliente le devuelve en cuotas. Es crédito, aunque parezca un medio de pago: hay que evaluar al cliente y avisarle el costo si no paga a tiempo.

Cada medio tiene su propio tiempo de confirmación, costo, forma de reembolso y riesgo de fraude. Una transferencia inmediata no tiene contracargo como las tarjetas, así que el comercio cobra con más certeza y el cliente tiene menos protección si algo sale mal. La pasarela esconde esas diferencias detrás de una sola **API** y un solo informe de conciliación.

El comercio electrónico a fondo (integración de una pasarela, facilitadores de pago, ruteo entre adquirentes, fraude del comercio y contracargos) está en [Pasarelas de pago](https://aaramirez.github.io/pasarelas-de-pago/temario.html). Aquí te llevas el mapa: quién recibe la tarjeta, cómo se autentica, qué queda guardado y cómo se cuadra el dinero.

> **Un caso real.** Una tienda en línea de la región marcaba los pedidos como pagados cuando el navegador del cliente volvía a la página de «gracias». Durante una campaña, miles de personas pagaron desde el teléfono y cerraron la pestaña antes de volver: se les cobró y sus pedidos quedaron «pendientes». Además, alguien descubrió que abrir la dirección de la página de «gracias» marcaba como pagado un pedido sin cobro. La corrección fue la de siempre: marcar como pagado solo cuando llega el aviso firmado de la pasarela, y conciliar cada noche contra los archivos del adquirente.

> **En la práctica.** Si atiendes reclamos en un banco, pide siempre el identificador del cobro, la fecha y los últimos cuatro dígitos; nunca el número completo ni el CVC. Si trabajas con comercios, pregunta cómo marcan un pedido como pagado y quién concilia cada día. Si eres de tecnología, revisa qué scripts corren en la página de pago.

**Lo que te llevas:** en línea no hay chip que firme: la seguridad la ponen la autenticación del cliente, los tokens y la regla de quién paga el fraude.

### Pruébate

- **¿Quién deposita el dinero al comercio: la pasarela, el adquirente o la red?**
  Respuesta: El adquirente (o el PSP que actúa en su lugar), que tiene el contrato con el comercio. La pasarela solo lleva los datos y la red conecta adquirentes con emisores.
- **¿Por qué un campo de tarjeta en un marco de la pasarela reduce el alcance de PCI pero no lo elimina?**
  Respuesta: Porque los datos no pasan por el sistema de la tienda, pero su página sigue pudiendo cargar un script malicioso que los copie, por eso hay requisitos sobre la integridad de la página.
- **En 3-D Secure 2, ¿qué diferencia hay entre sin fricción y desafío?**
  Respuesta: Sin fricción, el emisor autentica con los datos del contexto sin preguntar; con desafío, pide una prueba al cliente, como aprobar en la app.
- **¿Qué pasa con el fraude si la compra va autenticada?**
  Respuesta: La responsabilidad pasa en general del comercio al emisor (cambio de responsabilidad), aunque no cubre reclamos como mercadería no recibida.
- **¿Por qué un token de red sigue sirviendo si al cliente le reemplazan la tarjeta?**
  Respuesta: Porque el comercio guarda el token, no el número real, y la red actualiza la correspondencia con la tarjeta nueva.
- **¿Por qué la tienda no debe marcar el pedido como pagado porque el navegador volvió a la página de gracias?**
  Respuesta: Porque el navegador se puede cerrar o manipular; la confirmación confiable es el aviso firmado de la pasarela y la conciliación.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se calcula paso a paso el dígito de Luhn y qué errores de tecleo no detecta?
   Pista: busca «algoritmo de Luhn limitaciones».
2. ¿Qué es un código de categoría de comercio (MCC) y por qué cambia la comisión?
   Pista: busca «ISO 18245 merchant category code».
3. ¿Qué plazos fijan las redes para que un cliente reclame un contracargo?
   Pista: mira las reglas de reclamos que publica tu red de tarjetas.
4. ¿Qué hace en una página de pago una **CSP** (*Content Security Policy*, política de seguridad del contenido)?
   Pista: busca «CSP script-src payment page».
5. ¿Qué exenciones de la autenticación reforzada hay además del monto bajo y el riesgo bajo, y quién puede pedir cada una?
   Pista: busca «SCA exemptions trusted beneficiaries corporate payments».

### Para saber más

- [EMVCo: 3-D Secure (inglés)](https://www.emvco.com/emv-technologies/3-d-secure/) · norma
- [EMVCo: tokenización de pagos (inglés)](https://www.emvco.com/emv-technologies/payment-tokenisation/) · norma
- [PCI SSC: cambios al SAQ A de enero de 2025 (inglés)](https://blog.pcisecuritystandards.org/important-updates-announced-for-merchants-validating-to-self-assessment-questionnaire-a) · lectura
- [Stripe: tarjetas y escenarios de prueba (inglés)](https://docs.stripe.com/testing) · referencia
- [Stripe: cómo recibir webhooks (inglés)](https://docs.stripe.com/webhooks) · referencia

---

# Redes bancarias y switches: la tubería entre bancos

*Viernes de quincena a las 19:00 y 350 transacciones de tarjeta por segundo. Este capítulo mira la tubería que las lleva: el switch que decide a dónde va cada mensaje, los enlaces duplicados, las claves de cada salto y qué pasa cuando algo se corta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/17-redes-bancarias-y-switches.html.

Viernes 30 de abril de 2027, 19:00. Es día de cobro: a Patricia Rojas le acaban de abonar su sueldo y, como a miles de personas, se le ocurre sacar efectivo. Mete su tarjeta de débito en un cajero de **Banco Austral** y pide 100 dólares. El cajero no es de su banco: no sabe quién es ella ni cuánto tiene. Tiene que preguntárselo a Banco Ejemplo, y la pregunta tiene que llegar, con su respuesta, en un par de segundos.

A esa hora Banco Ejemplo y sus redes llevan el **pico**: 350 transacciones de tarjeta por segundo. Ninguna puede perderse ni cobrarse dos veces. **Fidel Ledezma**, el arquitecto de sistemas del banco, lo resume así: «Nadie nota la tubería hasta que se tapa». Este capítulo es la tubería.

## La analogía de la central de correos: recibir, clasificar y enviar cada mensaje al destino correcto

> **Imagínalo así.** Una oficina central de correos no escribe las cartas ni las lee. Las recibe de muchos remitentes, mira el código postal, las clasifica y las manda por el camino que les toca. Si un camión se avería, usa otro. Si una dirección no existe, la devuelve con una nota. Un **switch transaccional** hace exactamente eso con mensajes de dinero.

El **switch transaccional** (*transaction switch*) es el sistema que recibe mensajes de pago de muchos orígenes (cajeros, terminales, app, pasarelas, redes, otros bancos), decide a dónde va cada uno, lo adapta al idioma del destino y vigila que la respuesta vuelva a tiempo. No guarda el dinero: eso es trabajo del *core* (el capítulo [Core bancario](https://aaramirez.github.io/banca/06-core-bancario.html)) y del sistema de tarjetas.

Cuidado con la palabra: en redes de computadoras, un *switch* es el aparato que reparte tramas dentro de una oficina (ver [Redes de computadoras](https://aaramirez.github.io/redes-de-computadoras/03-enlace-y-ethernet.html)). El switch transaccional es un programa que corre en servidores, muchas capas más arriba.

*Diagrama: **La central de correos de los pagos.** En el centro, el *switch* de Banco Ejemplo. A la izquierda, los orígenes: cajeros propios, terminales, la app y la pasarela. A la derecha, los destinos: la red internacional de tarjetas, **Red Enlace** (la red interbancaria y de cajeros del país), la cámara de compensación y el banco central, y el mundo por **SWIFT** (*Society for Worldwide Interbank Financial Telecommunication*, la red de mensajería entre bancos). Debajo, el *core*, el sistema de tarjetas y el motor de fraude a los que el switch consulta. El retiro de Patricia entra por el cajero de Banco Austral, llega por Red Enlace y termina en el sistema de tarjetas y el *core* de Banco Ejemplo.* ([ver el diagrama](https://aaramirez.github.io/banca/17-redes-bancarias-y-switches.html#17-diagrama-1))

El retiro de Patricia recorre este camino: el cajero de Banco Austral pide al switch de Austral; este ve que la tarjeta no es suya y la manda a Red Enlace; Red Enlace la entrega a Banco Ejemplo; el switch de Banco Ejemplo la pasa a Procesadora Ejemplo, que procesa sus tarjetas; se consulta el motor de fraude y el saldo en el *core*; y la respuesta vuelve por donde vino. En un día normal todo ocurre en menos de dos segundos.

## El *switch* transaccional: enrutamiento por BIN o por banco, traducción de formatos y control de tiempos

El switch hace tres trabajos.

### Enrutar

Las tarjetas empiezan con un **BIN** (*Bank Identification Number*, número de identificación del banco; la norma hoy lo llama IIN, *Issuer Identification Number*): los primeros dígitos, que dicen qué banco las emitió. El BIN ficticio de Banco Ejemplo es `455501`. El switch consulta una **tabla de enrutamiento** (*routing table*): para cada prefijo, qué ruta usar, con una ruta de respaldo. En una transferencia, en vez del BIN se enruta por el código del banco destino.

Si la tabla no tiene ese prefijo, el switch no lo descarta en silencio: contesta con un rechazo, que en **ISO 8583** (la norma de la Organización Internacional de Normalización para los mensajes de tarjetas) suele ser el código de respuesta `92` (no se encontró la ruta hacia la institución). Si el destino está caído, responde `91` (emisor o switch fuera de servicio). El origen recibe siempre una respuesta.

### Traducir

No todos hablan igual. El cajero usa un formato propio, la red de tarjetas ISO 8583 con sus propias variantes, el *core* puede pedir un mensaje **XML** (*Extensible Markup Language*, lenguaje de marcado extensible) o una llamada a una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) y los pagos entre bancos usan **ISO 20022**, el estándar de mensajes financieros en XML. El switch convierte de uno a otro, campo por campo, con tablas de mapeo. Un error aquí suele ser sutil: un monto que se interpreta con otro número de decimales o un campo que se trunca. El mensaje de autorización se ve en el capítulo [ISO 8583](https://aaramirez.github.io/banca/13-iso-8583.html).

### Controlar los tiempos

Cada petición lleva un reloj. Si el destino no contesta antes del límite, el switch decide qué hacer. Ojo: **no contestar no es lo mismo que rechazar**. Puede que el emisor haya aprobado y solo se perdiera la respuesta. Para que el dinero no quede descontado sin entregar, el switch envía un **reverso** (*reversal*, mensajes `0400` y `0420`), que anula la operación, y lo repite hasta que el otro lado confirma.

*Diagrama: **Cuando la respuesta no llega.** Participantes: el cajero, el switch y el emisor. ① El switch envía la solicitud financiera `0200` y arranca el reloj. ② El emisor aprueba, descuenta y contesta, pero la respuesta se pierde en la red. ③ Se cumple el límite de tiempo: el switch contesta al cajero que no se pudo (y el cajero no entrega el billete). ④ El switch envía el reverso `0400` al emisor, que devuelve el monto. ⑤ Si no hay acuse del reverso, lo reintenta. Lo que llega tarde (la respuesta original) se registra y se descarta.* ([ver el diagrama](https://aaramirez.github.io/banca/17-redes-bancarias-y-switches.html#17-diagrama-2))

El cajero usa mensajes `0200`/`0210` cuando la autorización y el cargo van en un solo paso, y `0100`/`0110` cuando solo reserva; el capítulo [ISO 8583](https://aaramirez.github.io/banca/13-iso-8583.html) lo explica. Los mensajes de gestión de la conexión, como el saludo y la comprobación de que el otro lado sigue vivo (`0800`/`0810`), los manda el propio switch cada cierto tiempo.

Ahora prueba tu propio switch.

> **Laboratorio interactivo: Enrutador**
>
> Manda veinte transacciones con distintos BIN y bancos destino. Antes de enviar cada una, elige a qué red crees que va. Quita rutas de la tabla y mira qué respuesta recibe el origen cuando el switch no tiene por dónde mandarla.
>
> Rutas cargadas en el switch de Banco Ejemplo (desmarca para quitarlas):
>
> ¿A dónde crees que la mandará?
>
> Se usa en la página: https://aaramirez.github.io/banca/17-redes-bancarias-y-switches.html#17-lab-1

## Interconexión: redes de tarjetas, *switch* nacional, cámara de compensación, banco central y SWIFT

Un banco se conecta con varios mundos distintos, cada uno con su contrato, su formato y su horario:

| Destino | Para qué | Cómo suele hablar |
|---|---|---|
| Redes de tarjetas (Visa, Mastercard) | Autorizar y liquidar compras y retiros con tarjeta | ISO 8583, en línea, a toda hora |
| *Switch* nacional (**Red Enlace**, en el caso) | Cajeros y débito entre bancos del país | ISO 8583 o su variante |
| **Cámara de compensación** (*Automated Clearing House*, ACH) | Lotes de transferencias y débitos | Archivos, en ventanas |
| Banco central: **LBTR** (liquidación bruta en tiempo real; en inglés, RTGS, *Real-Time Gross Settlement*) y pagos inmediatos (**PagoAhora**) | Liquidar entre bancos; pagos al instante | ISO 20022 u otros formatos definidos por el banco central |
| **SWIFT** | Mensajes a bancos de otros países | Mensajes MT (*Message Type*, el formato antiguo de SWIFT) y MX (los nuevos, en ISO 20022) sobre una red propia |

Los mensajes que llevan **información** (una autorización, una orden) y los que **liquidan** el dinero no siempre viajan juntos: en tarjetas, la autorización es inmediata y la liquidación ocurre después. La cámara, el LBTR y los pagos inmediatos se ven en [Pagos locales](https://aaramirez.github.io/banca/18-pagos-locales.html), y SWIFT en [Transferencias internacionales](https://aaramirez.github.io/banca/19-transferencias-internacionales.html).

Muchos bancos no se conectan a todo directamente: un **procesador** (Procesadora Ejemplo, para las tarjetas) o una **agencia de servicios** (*service bureau*) mantiene las conexiones por ellos. Se gana rapidez para arrancar y se pierde control: el contrato debe decir cuánto tiempo pueden estar caídos y qué datos ven.

## Redes privadas y enlaces: circuitos dedicados, MPLS y VPN, con doble proveedor

El dinero no viaja por «el internet normal», al menos no sin protección. Las conexiones usuales son:

- **Circuito dedicado** (*leased line*): una línea alquilada solo para ese banco, de ancho fijo y predecible, y cara.
- **MPLS** (*Multiprotocol Label Switching*, conmutación de etiquetas multiprotocolo): el proveedor de telecomunicaciones crea una red privada virtual dentro de su propia red, con prioridades para el tráfico de pagos.
- **VPN** (*Virtual Private Network*, red privada virtual): un túnel cifrado sobre internet. Es más barata y suele usarse como respaldo, o para conectar oficinas y comercios pequeños.

La regla que se repite es **doble proveedor y doble camino**: dos enlaces de dos empresas distintas, que además no compartan la misma zanja. Si los dos cables pasan por la misma calle, una excavadora los corta juntos. La red por dentro (enrutamiento, etiquetas, túneles) está en [Redes de computadoras](https://aaramirez.github.io/redes-de-computadoras/05-enrutamiento-intradominio.html), y cómo cambia de camino cuando algo falla, en su capítulo de [BGP](https://aaramirez.github.io/redes-de-computadoras/06-bgp.html) (*Border Gateway Protocol*, protocolo de pasarela de frontera, el que elige las rutas entre redes).

Aunque el enlace sea privado, los mensajes se cifran igual, casi siempre con **TLS** (*Transport Layer Security*, seguridad de la capa de transporte), que protege el trayecto entre dos sistemas; puedes ver cómo funciona en [TLS 1.3](https://aaramirez.github.io/criptografia/10-tls-13.html).

## Gestión de claves entre participantes: la clave de zona y por qué cada salto vuelve a cifrar

TLS protege el tubo, no los datos que se ven dentro de cada sistema. Para el **PIN** (*Personal Identification Number*, número de identificación personal) la regla es más estricta: nunca debe aparecer en claro fuera de un **HSM** (*Hardware Security Module*, módulo de seguridad de hardware), una caja blindada que guarda claves y hace las operaciones con ellas.

Cada enlace tiene su propia clave. El cajero con su banco usa una **clave de terminal** (*terminal key*); entre instituciones (Austral y Red Enlace, Red Enlace y Ejemplo), una **clave de zona** (*zone key*). Cuando el PIN cifrado llega a un intermediario, su HSM lo descifra con la clave del enlace de entrada y lo vuelve a cifrar con la de la siguiente. Se llama **traducción de PIN** (*PIN translation*) y sucede dentro del HSM, sin que el PIN quede visible.

*Diagrama: **Cada salto vuelve a cifrar.** De izquierda a derecha: el cajero de Banco Austral, el switch de Austral, Red Enlace y Banco Ejemplo. El PIN sale cifrado con la clave del primer tramo (candado A), cada HSM intermedio lo traduce a la clave del siguiente (candado B, candado C) y solo el HSM del emisor lo usa para verificarlo. La A es la clave de terminal del cajero; la B y la C son claves de zona entre instituciones. Ninguna sirve para otro tramo.* ([ver el diagrama](https://aaramirez.github.io/banca/17-redes-bancarias-y-switches.html#17-diagrama-3))

¿Por qué no una sola clave para todos? Porque si un participante fuera comprometido, expondría a toda la red; con claves por enlace el daño queda en un tramo. Las claves de zona se cambian cada cierto tiempo y se distribuyen protegidas por otra clave maestra de zona, a menudo entregada en partes a varias personas. El formato de los bloques de PIN, las claves derivadas y los HSM se ven en el capítulo [Criptografía bancaria](https://aaramirez.github.io/banca/21-criptografia-bancaria.html).

## Disponibilidad y contingencia: activo-activo, centros de datos alternos, procesamiento por delegación (*stand-in*) y pruebas de conmutación

El banco no puede prometer que nada fallará. Promete que un fallo no detiene los pagos. Para eso hay tres capas:

1. **Redundancia** de cada pieza: dos switches, dos HSM, dos enlaces, dos proveedores.
2. **Centros de datos alternos**. En **activo-pasivo** uno trabaja y el otro espera; al fallar, hay que encender y conmutar. En **activo-activo** los dos atienden tráfico a la vez y, si uno cae, el otro absorbe todo: se conmuta en segundos, pero es más difícil de diseñar porque dos sitios escriben al mismo tiempo. Banco Ejemplo tiene su *core* con un sitio alterno, **RTO** (*Recovery Time Objective*, tiempo objetivo de recuperación) de 2 horas y **RPO** (*Recovery Point Objective*, cuántos datos se aceptan perder) de 0, con réplica síncrona.
3. **Procesamiento por delegación** (*stand-in processing*). Cuando el emisor no contesta, la red (o su procesador) decide por él con reglas pactadas: aprueba montos pequeños hasta un límite y rechaza el resto. Después envía avisos (*advices*) para que el emisor anote lo que se aprobó en su nombre. Reduce los rechazos a costa de un riesgo: aprobar sin saber el saldo real.

*Diagrama: **Sin puntos únicos de fallo.** Dos centros de datos de Banco Ejemplo, A y B, cada uno con switch y HSM, unidos por réplica. Cada uno tiene dos enlaces de dos proveedores hacia Red Enlace y la red de tarjetas. A la derecha, la red con el procesamiento por delegación, que entra cuando ninguno de los dos caminos hacia el banco contesta.* ([ver el diagrama](https://aaramirez.github.io/banca/17-redes-bancarias-y-switches.html#17-diagrama-4))

Una contingencia que nunca se probó es un deseo. Por eso se hacen **pruebas de conmutación** (*failover tests*) planificadas: se apaga a propósito un enlace o un centro, en horas de bajo tráfico, y se mide cuánto tardó el cambio y qué se perdió.

Durante una conmutación hay transacciones «en vuelo», ya enviadas pero sin respuesta. Con 350 por segundo y respuestas de 0,8 segundos, hay unas 280 al mismo tiempo (lo dice la **ley de Little**: tasa por tiempo de respuesta). Las que se quedan sin respuesta necesitan reverso o consulta. Prueba qué pasa.

> **Laboratorio interactivo: Se cae un enlace**
>
> Corta el enlace principal o el centro de datos a las 19:00 de un viernes de cobro. Cambia el tiempo de conmutación, el respaldo y el límite de *stand-in* y mira cuántas transacciones se aprueban, se rechazan, las decide la red o se pierden en el camino.
>
> Modelo simplificado: 350 transacciones por segundo, respuesta de 0,8 s (al cortar un enlace, solo la mitad del tráfico en vuelo pasaba por él), ventana de 2 minutos desde el corte y 60 % de las compras menores que 50 dólares.
>
> Se usa en la página: https://aaramirez.github.io/banca/17-redes-bancarias-y-switches.html#17-lab-2

## Monitoreo en tiempo real: transacciones por segundo, tasa de aprobación, tiempo de respuesta y alertas

El centro de operaciones mira un tablero con pocas cifras y muchas veces por minuto:

- **TPS** (*transactions per second*, transacciones por segundo): cuánto entra. Una caída brusca es mala señal: a veces un canal entero se cortó.
- **Tasa de aprobación** (*approval rate*): de cada cien peticiones, cuántas se aprueban. Se mira por destino y por código de rechazo: si sube el `91`, un emisor está caído; si sube el `51` (fondos insuficientes), es quincena.
- **Tiempo de respuesta** (*response time*): no solo el promedio, sino el **percentil 95** o **99**: el tiempo por debajo del cual está el 95 % o el 99 % de las peticiones. Un promedio bueno esconde una cola de clientes esperando.
- **Alertas** (*alerts*): reglas como «aprobación de este destino bajo 80 % durante 5 minutos» que avisan antes de que llamen los clientes.

Las alertas demasiado sensibles se ignoran; las demasiado laxas llegan tarde. Se comparan con el comportamiento normal de ese día y hora, porque las 3:00 y las 19:00 de quincena no se parecen.

### Práctica (en la terminal): Construye un switch de juguete

Un script de Python enruta transacciones por BIN y mide la tasa de aprobación y el percentil 95 del tiempo de respuesta. Usa solo la biblioteca estándar y datos inventados. Crea la carpeta y el entorno virtual:

```
# Windows (PowerShell)
mkdir switch-juguete
cd switch-juguete
python -m venv .venv
.\.venv\Scripts\Activate.ps1
notepad switch.py

# macOS y Linux
mkdir switch-juguete
cd switch-juguete
python3 -m venv .venv
source .venv/bin/activate
nano switch.py
```

Pega este programa en `switch.py`:

```
import random

RUTAS = {"455501": "Banco Ejemplo", "990201": "Red Enlace",
         "411111": "Red internacional"}
LIMITE = 2.0  # segundos

random.seed(7)
tiempos, aprobadas, tarde, total = [], 0, 0, 0
for n in range(1000):
    bin_ = random.choice(["455501"] * 5 + ["990201"] * 3 + ["411111", "123456"])
    total += 1
    ruta = RUTAS.get(bin_)
    if ruta is None:
        codigo, t = "92", 0.01          # sin ruta
    else:
        t = random.lognormvariate(-0.7, 0.6)
        if t > LIMITE:
            codigo, t = "68", LIMITE    # se pasó de tiempo: habrá reverso
        else:
            codigo = "00" if random.random() < 0.93 else "51"
    aprobadas += codigo == "00"
    tarde += codigo == "68"
    tiempos.append(t)
    if n < 5:
        print(n + 1, bin_, ruta or "-", codigo, f"{t:.2f} s")

tiempos.sort()
print("tasa de aprobación:", f"{100 * aprobadas / total:.1f} %")
print("respuestas tardías (68):", tarde)
print("promedio:", f"{sum(tiempos) / total:.2f} s")
print("percentil 95:", f"{tiempos[int(0.95 * total) - 1]:.2f} s")
```

Ejecútalo:

```
# Windows (PowerShell)
python switch.py

# macOS y Linux
python3 switch.py
```

1. Anota la tasa de aprobación, el promedio y el percentil 95.
2. Baja `LIMITE` a `0.8` y vuelve a ejecutar.
3. Borra la línea de `455501` de `RUTAS` y ejecuta otra vez.

**Qué observar:** el percentil 95 es mucho mayor que el promedio (hay una cola lenta); con un límite corto baja la aprobación y aparecen los `68` (respuesta recibida tarde: el sistema real enviaría un reverso); sin la ruta del propio banco, más de la mitad de las transacciones contesta `92`.

El *switch* transaccional a fondo (tablas de enrutamiento grandes, mensajería, liquidación entre participantes y pagos inmediatos) está en [Switch transaccional y pagos inmediatos](https://aaramirez.github.io/switch-transaccional/temario.html). Aquí te llevas qué hace, con quién se conecta y cómo se mantiene en pie.

> **Un caso real.** En una red de la región, un banco cambió la configuración de sus rutas un viernes por la tarde y una regla mandó las transacciones de un grupo de tarjetas a un destino que no existía. La tasa de aprobación general bajó poco, porque esas tarjetas eran pocas, y la alerta global no se disparó: se enteraron por las llamadas de los clientes. Desde entonces miran la aprobación **por BIN y por destino**, y ningún cambio de rutas entra sin prueba ni plan de marcha atrás.

> **En la práctica.** Cuando un cliente diga «me cobraron y no salió el billete», recuerda que la respuesta pudo perderse: pide fecha, hora, cajero y monto, y sabrás que hay un reverso que revisar. Si trabajas en operaciones o tecnología, pregunta por el punto único de fallo que todavía existe y cuándo se probó la última conmutación.

**Lo que te llevas:** entre bancos todo pasa por un *switch* y por enlaces duplicados: la red bancaria se diseña para que ningún punto, al fallar, detenga los pagos.

### Pruébate

- **¿Qué tres trabajos hace un switch transaccional?**
  Respuesta: Enrutar cada mensaje al destino, traducirlo al formato de ese destino y controlar los tiempos (incluidos los reversos).
- **¿Cómo sabe el switch a dónde mandar una transacción de tarjeta?**
  Respuesta: Por el BIN, los primeros dígitos, consultando su tabla de enrutamiento; en transferencias, por el código del banco destino.
- **Si no llega respuesta a tiempo, ¿por qué se envía un reverso?**
  Respuesta: Porque el emisor pudo haber aprobado y descontado el dinero; el reverso anula la operación para que no quede cobrada sin entregar.
- **¿Por qué cada salto vuelve a cifrar el PIN con otra clave?**
  Respuesta: Para que la pérdida de una clave exponga solo un enlace; el HSM de cada intermediario traduce el PIN sin mostrarlo.
- **¿Qué gana y qué arriesga un banco con el procesamiento por delegación?**
  Respuesta: Gana que se sigan aprobando compras pequeñas cuando él está caído; arriesga aprobar sin saber el saldo real.
- **¿Por qué mirar el percentil 95 y no solo el promedio?**
  Respuesta: Porque un promedio bueno puede esconder a muchos clientes que esperan demasiado.
- **Con 350 transacciones por segundo y respuestas de 0,8 segundos, ¿cuántas hay en vuelo y qué ley lo dice?**
  Respuesta: Unas 280: la ley de Little, tasa por tiempo de respuesta.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo resuelve un sistema activo-activo dos cambios del mismo saldo hechos a la vez en dos sitios?
   Pista: busca «multi-master replication conflicts».
2. ¿Por qué algunos equipos miran el percentil 99,9 y no se quedan en el 99?
   Pista: busca «tail latency».
3. ¿Qué es un HSM de pagos y qué certificaciones se le piden?
   Pista: busca «FIPS 140-3» y «PCI PTS HSM».
4. ¿Qué es un acuerdo de nivel de servicio y qué significa un 99,99 % de disponibilidad en minutos al año?
   Pista: busca «SLA nueves disponibilidad».
5. ¿Cómo mide tu banco central la disponibilidad del sistema de pagos del país?
   Pista: busca su informe de sistemas de pago.

### Para saber más

- [BPI: Principios para las infraestructuras del mercado financiero (CPMI-IOSCO, inglés)](https://www.bis.org/cpmi/publ/d101.htm) · norma
- [RFC 4364: redes privadas virtuales sobre MPLS (inglés)](https://www.rfc-editor.org/info/rfc4364/) · norma
- [Redes de computadoras: enrutamiento intradominio](https://aaramirez.github.io/redes-de-computadoras/05-enrutamiento-intradominio.html) · lectura
- [Criptografía: TLS 1.3](https://aaramirez.github.io/criptografia/10-tls-13.html) · lectura
- [EMVCo: tokenización de pagos (inglés)](https://www.emvco.com/emv-technologies/payment-tokenisation/) · referencia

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

---

# Redes de remesas: el dinero que manda la familia

*Agustín, el hermano de Patricia, trabaja en Madrid y le manda 300 euros al mes. Este capítulo sigue ese envío: quién recibe los euros, cómo aparecen dólares del otro lado, cuánto cuesta de verdad y qué se controla en el camino.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/20-remesas.html.

Es la primera semana del mes. En Madrid, Agustín Rojas abre en el celular la aplicación de **Envíos Puente**, escribe `300`, elige a su hermana y confirma. En unos minutos, Patricia ve en la app de Banco Ejemplo un abono en su cuenta de ahorro `21-0045871-3`: «Remesa recibida de Envíos Puente». No hubo un viaje de billetes ni, casi seguro, un mensaje por **SWIFT** (*Society for Worldwide Interbank Financial Telecommunication*, la red de mensajería entre bancos) por esos 300 euros. Lo que pasó es distinto de la transferencia a la universidad del [capítulo anterior](https://aaramirez.github.io/banca/19-transferencias-internacionales.html), y por eso cuesta menos.

Una **remesa** (*remittance*) es dinero que una persona que trabaja en un país le manda a su familia en otro. Son montos chicos, frecuentes y muy sensibles al costo: unos pocos dólares de más son una compra del supermercado.

## Por qué importan: para muchos países de la región, las remesas pesan más que la inversión extranjera

La **inversión extranjera directa** (**IED**, *foreign direct investment*, FDI) es la plata que empresas de otros países ponen en un país para abrir o comprar negocios. Los gobiernos la celebran. En varios países de América Latina, sin embargo, lo que mandan las familias desde fuera es varias veces más grande. Estos son datos públicos del Banco Mundial para 2024, como porcentaje del **PIB** (producto interno bruto, *gross domestic product*, GDP: el valor de todo lo que produce un país en un año):

| País | Remesas recibidas (% del PIB) | Inversión extranjera directa (% del PIB) |
|---|---|---|
| Nicaragua | 26,6 | 6,9 |
| Honduras | 25,7 | 1,8 |
| El Salvador | 24,3 | 3,0 |
| Guatemala | 19,1 | 1,7 |
| Colombia | 2,8 | 3,3 |
| Perú | 1,7 | 2,3 |

La tabla tiene una lección de lectura: **no en toda la región** pesan más las remesas. En Colombia y Perú la inversión sigue siendo mayor. Para Centroamérica, en cambio, las remesas son uno de los sostenes de la economía, y por eso los bancos centrales las siguen mes a mes.

*Diagrama: **Remesas frente a inversión extranjera, 2024.** Barras de porcentaje del PIB para cuatro países de Centroamérica y dos de Sudamérica. Fuente: indicadores del Banco Mundial (remesas recibidas e inversión extranjera directa, entradas netas).* ([ver el diagrama](https://aaramirez.github.io/banca/20-remesas.html#20-diagrama-1))

## Los operadores de transferencia de dinero (MTO) y sus redes: agentes de envío y agentes de pago

Quien organiza el viaje de una remesa suele ser un **operador de transferencia de dinero** (**MTO**, *money transfer operator*): una empresa autorizada para recibir dinero en un país y entregarlo en otro. Hay MTO con miles de puntos físicos y otros que son solo una aplicación. Envíos Puente es el operador ficticio de este curso.

Un MTO no tiene oficinas en todas partes. Trabaja con dos tipos de **agentes**:

- el **agente de envío** (*send agent*) recibe el dinero del remitente: un locutorio, una tienda, una farmacia o la propia aplicación;
- el **agente de pago** o **pagador** (*payout agent*, *paying partner*) entrega el dinero al destinatario: un banco, una cadena de tiendas, una billetera móvil.

En el país de Patricia, Envíos Puente paga a cuenta a través de Banco Ejemplo, donde mantiene una cuenta, y en efectivo en las sucursales de Farmacias Ejemplo, que ya funcionan como **corresponsal no bancario** (un comercio que presta servicios de banco) y que ya conoces del [capítulo de canales](https://aaramirez.github.io/banca/11-voz-mensajeria-y-agentes.html).

*Diagrama: **La red de Envíos Puente.** A la izquierda, el país de envío: Agustín paga con la aplicación o en un agente. En el centro, los sistemas del operador, que validan, convierten y asignan el pagador. A la derecha, el país de destino: la cuenta de Patricia en Banco Ejemplo, el efectivo en una sucursal de Farmacias Ejemplo o una billetera.* ([ver el diagrama](https://aaramirez.github.io/banca/20-remesas.html#20-diagrama-2))

## El corredor: un par de países con su demanda, sus competidores y sus precios

No existe un precio de «mandar dinero al extranjero». Existe el precio de un **corredor** (*corridor*): un país de origen y otro de destino, como España y el país de Patricia. En cada corredor cambian cuánta gente envía, qué operadores compiten, qué formas de pago hay y qué tan estable es la moneda. Un corredor con mucho volumen y muchos competidores suele ser barato; uno chico, con uno o dos operadores, caro. El Banco Mundial publica los precios por corredor en su base **Remittance Prices Worldwide** (precios mundiales de las remesas), que usarás en la práctica.

## Cómo se mueve el dinero de verdad: prefondeo, liquidación neta entre operador y pagador, y cambio de divisas

Aquí está el truco que hace que la remesa llegue en minutos: **los dólares ya estaban en el país de destino antes de que Agustín enviara los euros**.

> **Imagínalo así.** Es como un quiosco que vende recargas telefónicas. La operadora no manda dinero cada vez que alguien compra: el quiosco le adelantó un saldo, va descontando cada recarga y, cuando se acaba, vuelve a cargar. La recarga es instantánea porque el dinero ya estaba depositado.

A ese adelanto se le llama **prefondeo** (*prefunding*). Envíos Puente mantiene en Banco Ejemplo una cuenta en dólares con un saldo calculado para uno o dos días de pagos. Cuando llega la orden de Agustín:

1. Envíos Puente cobra 300 euros (más su comisión) en España y los guarda en su cuenta de allá.
2. Manda a Banco Ejemplo, por una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones: la puerta por la que un sistema le pide algo a otro) o por un archivo, la orden: «paga a Patricia Rojas tantos dólares».
3. Banco Ejemplo revisa la orden, **descuenta de la cuenta prefondeada** y abona a Patricia. Si la cuenta de Envíos Puente es del mismo banco, ni siquiera sale de sus libros.
4. Al final del día, Envíos Puente y sus pagadores hacen **liquidación neta** (*net settlement*): suman todo lo pagado (y, si el pagador también recibe envíos, restan lo recibido) y transfieren una sola diferencia. Con ella se **repone** el prefondeo.

*Diagrama: **La remesa de Agustín, mensaje por mensaje.** Participantes: Agustín, Envíos Puente, Banco Ejemplo y Patricia. ① Agustín envía 300 euros y paga 3 de comisión; ② el operador lo identifica, filtra listas y calcula los dólares; ③ manda la orden por API; ④ el banco la revisa y descuenta la cuenta prefondeada; ⑤ abona a Patricia; ⑥ confirma al operador, que ⑦ avisa a Agustín. ⑧ Al cierre del día, una sola transferencia por el neto repone la cuenta.* ([ver el diagrama](https://aaramirez.github.io/banca/20-remesas.html#20-diagrama-6))

El cambio de euros a dólares ocurre en algún punto: normalmente lo hace Envíos Puente, que compra dólares en grandes cantidades a una tasa cercana a la media y aplica al cliente una tasa un poco peor. Ahí está una parte de su ganancia.

*Diagrama: **Prefondeo y liquidación neta.** La cuenta prefondeada de Envíos Puente en el banco pagador baja con cada remesa del día. Al cierre, una sola transferencia internacional por el neto la repone. Los montos son de ejemplo.* ([ver el diagrama](https://aaramirez.github.io/banca/20-remesas.html#20-diagrama-3))

El riesgo del operador es claro: si el prefondeo se acaba un viernes, el pago no sale hasta que entre la reposición, y esa transferencia puede tardar días. Por eso el operador vigila el saldo y pronostica los días fuertes, como los de quincena y los anteriores a las fiestas. El riesgo del pagador es el inverso: pagar sin fondos suficientes.

## Pago en efectivo, a cuenta y a billetera: lo que cambia para el que recibe

La forma de cobro cambia la experiencia y el costo:

| Forma | Lo que necesita el destinatario | A favor | En contra |
|---|---|---|---|
| **A cuenta** (*account deposit*) | Cuenta bancaria | Llega sola, queda registro | No sirve sin cuenta |
| **En efectivo** (*cash pickup*) | Documento y código de retiro | Sirve sin banco | Hay que viajar, hacer fila y puede faltar efectivo en el punto |
| **A billetera móvil** (*mobile wallet*) | Celular y billetera | Rápido, se gasta o se retira | Depende de que la billetera se use en la zona |

Patricia la recibe en su cuenta. Si prefiriera efectivo, Agustín le mandaría un código y ella iría a una sucursal de Farmacias Ejemplo, donde el vendedor le pediría el documento, compararía el nombre y le entregaría los billetes. Fíjate que en ese caso **la sucursal necesita efectivo**: es la misma logística que verás en los [cajeros](https://aaramirez.github.io/banca/14-cajeros-automaticos.html).

## El costo: comisión más margen cambiario, y la meta del 3 % de los Objetivos de Desarrollo Sostenible de la ONU

El precio de una remesa tiene dos partes:

- la **comisión** (*fee*): un cargo visible, fijo o por tramos;
- el **margen cambiario** (*FX margin*): la diferencia entre la tasa media y la tasa que te aplican, que no aparece como cargo.

Sumadas, expresadas como porcentaje del monto enviado, forman el costo total. Agustín paga 303 euros (300 más 3 de comisión). Si la tasa media fuera 1,1000 dólares por euro y Envíos Puente le aplica 1,0835 (1,5 % peor), Patricia recibe **325,05 dólares**. A la tasa media habrían sido 330,00: los 4,95 de diferencia son el margen, unos 4,50 euros. El costo total es 3 + 4,50 = 7,50 euros, el **2,5 %** de los 300. Los datos son simulados.

Los Objetivos de Desarrollo Sostenible (**ODS**, *Sustainable Development Goals*) de la ONU incluyen la meta **10.c**: para 2030, reducir a menos del **3 %** el costo de las remesas de los migrantes y eliminar los corredores que cuesten más del 5 %. La base del Banco Mundial mostraba, en el tercer trimestre de 2025, un promedio mundial por encima del 6 %, según el seguimiento del Banco Mundial, para enviar 200 dólares: más del doble de la meta. Envíos chicos sufren más, porque una comisión fija de 5 dólares es el 2,5 % de 200 pero el 10 % de 50.

*Diagrama: **Las dos capas del precio.** La barra muestra los euros que paga Agustín: la parte que llega a Patricia, el margen cambiario y la comisión. La comisión se ve en la pantalla; el margen se descubre comparando la tasa aplicada con la tasa media.* ([ver el diagrama](https://aaramirez.github.io/banca/20-remesas.html#20-diagrama-4))

> **Laboratorio interactivo: La remesa del hermano**
>
> Elige cómo envía Agustín, cómo y en qué moneda recibe Patricia y cuánto manda. Mira cuánto paga él, cuánto recibe ella, en cuánto tiempo y qué parte del monto se quedó en el camino.
>
> Se usa en la página: https://aaramirez.github.io/banca/20-remesas.html#20-lab-1

> **Laboratorio interactivo: Compara corredores**
>
> Cinco operadores ficticios del mismo corredor. Mueve el monto, la comisión y el margen de cada uno y mira cuáles quedan debajo de la meta del 3 %. Activa la casilla «mostrar solo comisión» para ver lo que anuncia la publicidad.
>
> Se usa en la página: https://aaramirez.github.io/banca/20-remesas.html#20-lab-2

### Práctica (en el navegador): Busca tu corredor en Remittance Prices Worldwide

Vas a consultar la base pública del Banco Mundial para ver los precios reales de enviar dinero a tu país. No necesitas registro.

1. Entra a [remittanceprices.worldbank.org](https://remittanceprices.worldbank.org/).
2. Busca la sección de corredores, elige un país emisor (por ejemplo, España o Estados Unidos) y como destino el tuyo (o el más cercano que aparezca).
3. Elige el monto de **200 dólares** (o su equivalente) y mira la lista de servicios.
4. Anota de tres operadores la comisión, el margen cambiario, el costo total y la velocidad. Fíjate si son banco, operador o aplicación.

**Qué observar:** cuánto del costo es comisión y cuánto margen cambiario, qué tipo de operador es más barato y si algún corredor cumple la meta del 3 %. Compara dos corredores: el de mayor volumen suele tener más competencia y menor precio.

## Cumplimiento: KYC del que envía y del que recibe, límites, listas y fraccionamiento

Mover dinero por fuera de una cuenta bancaria tradicional atrae a quienes quieren esconder su origen. Por eso las remesas se vigilan como parte de la [prevención de lavado](https://aaramirez.github.io/banca/24-prevencion-de-lavado.html):

- **KYC** (*Know Your Customer*, conozca a su cliente) del remitente: documento, dirección y, según el monto, el origen del dinero.
- **Identificación del destinatario** al pagar, sobre todo en efectivo.
- **Límites** por envío, por mes y por persona.
- **Filtrado contra listas** de sanciones de remitente y destinatario.
- **Detección del fraccionamiento** (*structuring*, *smurfing*): partir un envío grande en varios pequeños para quedar por debajo de un umbral que exigiría más datos. El operador suma los envíos de la misma persona, del mismo destinatario o del mismo dispositivo para detectarlo.
- **Regla de viaje** (*travel rule*): los datos del ordenante y del beneficiario viajan con el dinero. El estándar internacional lo fija el **GAFI** (Grupo de Acción Financiera, *Financial Action Task Force*, FATF), que también pide que los operadores de remesas estén registrados o autorizados y que respondan por sus agentes.

También hay un riesgo del otro lado: estafas que piden mandar una remesa a un desconocido, o que usan a alguien como **mula** para recibir y reenviar dinero. Lo que el pagador puede hacer es comparar cada envío con el historial del cliente y preguntar cuando no cuadra.

*Diagrama: **Los controles de una remesa, en orden.** Antes de cobrar: identificar al remitente, filtrar listas y sumar los envíos anteriores. Antes de pagar: filtrar de nuevo y comprobar que quien cobra es quien dice ser. Una alerta en cualquier punto detiene el envío para que alguien lo revise.* ([ver el diagrama](https://aaramirez.github.io/banca/20-remesas.html#20-diagrama-5))

## Remesas con criptoactivos y monedas estables: la promesa, los riesgos de volatilidad, custodia, fraude y lavado

Un **criptoactivo** (*crypto-asset*) es un activo digital que se registra en una **cadena de bloques** (*blockchain*), un libro contable compartido entre muchas computadoras. Una **moneda estable** (*stablecoin*) es un criptoactivo que promete valer siempre lo mismo que una moneda, por ejemplo un dólar, respaldado (cuando la promesa es seria) por reservas en efectivo y deuda de corto plazo.

La **promesa**: transferir a toda hora, en minutos, con una comisión de red baja y sin corresponsales. La trampa está en los extremos. Agustín tiene que **comprar** la moneda estable con euros y Patricia tiene que **venderla** por dólares, y en esas dos puertas hay comisiones y márgenes. Si el destino no tiene un buen servicio de cambio, el ahorro de la red se esfuma.

Los **riesgos**:

- **Volatilidad**: un criptoactivo sin respaldo puede caer mucho en horas. Una moneda estable también puede perder su paridad: en marzo de 2023, cuando quebró un banco regional de Estados Unidos donde su emisor guardaba 3 300 millones de dólares de reservas, la moneda estable USDC, que emite una empresa privada y promete valer un dólar, llegó a cotizar cerca de 0,88 dólares, antes de recuperarse. En mayo de 2022 otra, TerraUSD, que se sostenía con un algoritmo y no con reservas, colapsó.
- **Custodia**: quien tiene la clave privada controla el dinero. Si se pierde o la roban, no hay un banco que la reponga; si la guarda una plataforma, el riesgo es el de esa plataforma.
- **Fraude**: las transferencias son prácticamente irreversibles, lo que las hace atractivas para las estafas.
- **Lavado**: las direcciones no tienen nombre. Por eso el GAFI exige que los **proveedores de servicios de activos virtuales** (**VASP**, *virtual asset service providers*) cumplan las mismas obligaciones, incluida la regla de viaje, y varios países han dictado leyes propias para las monedas estables.

La pregunta útil para un operador o un banco no es si la tecnología es nueva, sino **quién responde** si algo falla y cuánto le cuesta al que recibe, con las dos puertas incluidas.

> **Un caso real.** Varios operadores de remesas del mundo han recibido multas importantes por controles de prevención de lavado insuficientes en sus agentes: agentes que aceptaban envíos fraccionados, documentos dudosos o montos que no cuadraban con el cliente. La lección, que se repite en los casos públicos, es que el operador responde por lo que hacen sus agentes, y que sumar los envíos de una misma persona en toda la red es más eficaz que revisar cada punto por separado.

> **En la práctica.** Si atiendes a clientes que reciben remesas, no compares solo la comisión: calcula cuánto recibirá la persona con cada opción. Si trabajas en operaciones de un banco pagador, revisa la conciliación diaria con el operador (lo pagado contra lo liquidado) y vigila el saldo prefondeado antes de los fines de semana largos.

**Lo que te llevas:** el precio real de una remesa es la comisión más el margen cambiario: comparar solo la comisión engaña.

### Pruébate

- **¿Qué es el prefondeo y por qué hace que una remesa llegue en minutos?**
  Respuesta: Es el saldo que el operador deja por adelantado donde va a pagar. El dinero ya está en el destino; la orden solo lo descuenta y lo abona.
- **¿Qué es la liquidación neta entre operador y pagador?**
  Respuesta: Sumar lo pagado (y restar lo recibido, si hay) en un período y transferir una sola diferencia, en lugar de una por remesa.
- **Un operador anuncia «comisión cero». ¿Cómo sabes si es barato?**
  Respuesta: Compara la tasa que aplica con la tasa media: el costo está en el margen cambiario. Calcula cuánto recibe la persona.
- **¿Qué dice la meta 10.c de la ONU?**
  Respuesta: Reducir para 2030 el costo de las remesas a menos del 3 % y eliminar corredores con costos superiores al 5 %.
- **¿Qué es fraccionar un envío y cómo se detecta?**
  Respuesta: Partirlo en varios pequeños para quedar debajo de un umbral; se detecta sumando los envíos por persona, destinatario o dispositivo.
- **¿Por qué una moneda estable puede no ser estable?**
  Respuesta: Porque su valor depende de las reservas y de que la gente confíe en que se canjean; si esas reservas se ven en riesgo, el precio se despega.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cuánto pesan las remesas en el PIB de tu país y cómo cambiaron en los últimos cinco años?
   Pista: indicadores del Banco Mundial, «personal remittances received».
2. ¿Qué autoridad autoriza a los operadores de remesas en tu país y qué exige a sus agentes?
   Pista: busca en el supervisor financiero «transferencia de dinero».
3. ¿Qué es una billetera móvil como las de África oriental y qué hizo distinta la experiencia de M-Pesa?
   Pista: busca «M-Pesa history».
4. ¿Qué impuestos o retenciones se aplican a las remesas en el país emisor o receptor?
   Pista: busca «remittance tax» con el nombre del país.
5. ¿Cómo comprueba una app que el dispositivo que envía es el mismo de siempre?
   Pista: busca «device fingerprinting».

### Para saber más

- [ONU: Objetivo 10, meta 10.c sobre el costo de las remesas (en inglés)](https://sdgs.un.org/goals/goal10) · norma
- [Banco Mundial: datos de remesas como % del PIB (Honduras, en JSON)](https://api.worldbank.org/v2/country/HND/indicator/BX.TRF.PWKR.DT.GD.ZS?format=json) · datos
- [Banco Mundial: migración y remesas (en inglés)](https://www.worldbank.org/en/topic/migration) · referencia
- [FSB: recomendaciones sobre monedas estables globales (en inglés)](https://www.fsb.org/2023/07/high-level-recommendations-for-the-regulation-supervision-and-oversight-of-global-stablecoin-arrangements-final-report/) · norma
- [Reserva Federal: la quiebra de un banco y las monedas estables (en inglés)](https://www.federalreserve.gov/econres/notes/feds-notes/in-the-shadow-of-bank-run-lessons-from-the-silicon-valley-bank-failure-and-its-impact-on-stablecoins-20251217.html) · lectura

---

# Criptografía aplicada a la banca: HSM, PIN y claves

*Cuando Patricia teclea su PIN en el supermercado, ese número viaja por tres empresas sin que ninguna lo vea. Este capítulo muestra dónde vive cada clave, cómo viaja el PIN y cómo la tarjeta demuestra que es auténtica.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/21-criptografia-bancaria.html.

Sábado 6 de marzo de 2027. Patricia paga **86,40** dólares en Supermercados La Plaza con su tarjeta de débito `4555 0110 5862 2208`. Inserta la tarjeta, el aparato pide el **PIN** (*Personal Identification Number*, número de identificación personal), la clave corta de la tarjeta; ella teclea cuatro dígitos tapando con la mano y en dos segundos la caja dice «aprobado». En esos dos segundos su PIN pasó por el terminal, por **Adquirencia Ejemplo** (el adquirente del comercio), por la **red internacional de tarjetas** (Visa, como ejemplo del mercado) y por **Procesadora Ejemplo**, que procesa las tarjetas de Banco Ejemplo. Ninguna de las personas que trabajan en esas empresas pudo leerlo. Este capítulo explica cómo.

Lo que sigue usa la criptografía como caja de herramientas: cifrar, descifrar y sellar con una clave secreta. Por qué eso es seguro y cómo funcionan los algoritmos por dentro está en el curso [Criptografía](https://aaramirez.github.io/criptografia/temario.html); en particular, los [cifrados de bloque](https://aaramirez.github.io/criptografia/03-cifrados-de-bloque.html) (como **AES**, *Advanced Encryption Standard*, estándar de cifrado avanzado, y el antiguo **DES**, *Data Encryption Standard*) y los [códigos de autenticación](https://aaramirez.github.io/criptografia/05-hash-y-mac.html).

## La analogía de la caja fuerte con dos llaves: control dual y conocimiento dividido

> **Imagínalo así.** La bóveda de un banco no la abre una sola persona. Hay dos llaves, dos personas, y ninguna puede sola: para que alguien robe, tienen que ponerse de acuerdo dos. Y si la combinación está escrita en dos mitades guardadas por personas distintas, tampoco basta con que una sola la recuerde.

En el mundo de las claves eso tiene dos nombres:

- **Control dual** (*dual control*): para una acción sensible, como cargar una clave en un equipo, se necesitan al menos dos personas que se vigilan entre sí.
- **Conocimiento dividido** (*split knowledge*): el secreto se parte en **componentes**, cada uno en manos de una persona, de modo que ninguna puede saber la clave completa.

El truco para dividir una clave es una operación sencilla: el **XOR** (o exclusivo, *exclusive or*), que compara dos bits y da 1 si son distintos. Si la clave es el XOR de tres componentes al azar, con dos de ellos no se sabe absolutamente nada de la clave: cualquier valor del tercero daría una clave distinta, y todos son igual de posibles.

*Diagrama: **Control dual y conocimiento dividido.** Tres custodios, cada uno con su componente en un sobre sellado. Los tres lo cargan uno por uno en el módulo de seguridad, que los combina por dentro. Nadie ve el resultado: solo aparece un código corto de verificación.* ([ver el diagrama](https://aaramirez.github.io/banca/21-criptografia-bancaria.html#21-diagrama-1))

A esa reunión se la llama **ceremonia de claves** (*key ceremony*): con un guion, testigos, custodios identificados y un acta. Los componentes se guardan en sobres numerados, en cajas fuertes distintas. Para comprobar que la clave quedó bien sin revelarla se usa un **valor de verificación de clave** (**KCV**, *Key Check Value*): los primeros dígitos de lo que resulta al cifrar ceros con esa clave. Dos partes que tienen la misma clave obtienen el mismo KCV.

## El módulo de seguridad de *hardware* (HSM): donde las claves nacen, viven y nunca salen en claro

Las claves no se guardan en un servidor común: un administrador podría copiarlas. Se guardan en un **HSM** (*Hardware Security Module*, módulo de seguridad de *hardware*): un aparato dedicado, resistente a la manipulación, que hace las operaciones criptográficas **por dentro**. El sistema le pide «verifica este PIN» o «traduce este bloque», y recibe una respuesta, no las claves.

Un HSM de pagos tiene reglas propias:

- Las claves **nunca salen en claro**. Fuera del aparato solo existen cifradas bajo una clave superior.
- Si alguien abre la caja, cambia la temperatura o intenta perforarla, borra las claves (**respuesta a la manipulación**, *tamper response*).
- Sus órdenes están limitadas: un HSM de pagos no tiene un comando «muéstrame el PIN».
- Se certifica contra normas como **FIPS 140-3** (*Federal Information Processing Standard*, norma federal de procesamiento de la información de Estados Unidos) o los requisitos **PCI PTS HSM** (*PIN Transaction Security*, seguridad de las transacciones con PIN, del Consejo de Normas de Seguridad de la industria de tarjetas, **PCI SSC**).

Los HSM de pagos del mercado, como los de Thales o Utimaco, son solo ejemplos. Banco Ejemplo y Procesadora Ejemplo tienen varios, en el sitio principal y en el alterno, porque si el único HSM falla no se puede aprobar ninguna compra.

## El bloque de PIN: formatos ISO 0 y 4, cifrado en el teclado y traducido en cada salto

El PIN no viaja solo. Se envuelve en un **bloque de PIN** (*PIN block*), de formato fijo definido por la norma **ISO 9564**. El **formato 0** (el más usado) se arma así, con los datos de la tarjeta de débito de Patricia y un PIN de prueba `1234`:

1. **Campo del PIN**: un 0 (el formato), la longitud del PIN (4), el PIN y relleno con letras F hasta 16 posiciones: `041234FFFFFFFFFF`.
2. **Campo de la tarjeta**: cuatro ceros y los **12 dígitos del final del número de tarjeta, sin contar el último** (el de control): `0000501105862220`.
3. Se combinan los dos con XOR: `041264EEFA79DDDF`.

El resultado es el bloque en claro, que **solo existe dentro de un aparato seguro**. El teclado lo cifra al instante; lo que sale del terminal es un código sin sentido.

*Diagrama: **Cómo se arma el bloque de PIN ISO formato 0.** El campo del PIN y el campo de la tarjeta, ambos de 16 dígitos hexadecimales, se combinan con XOR. Incluir el número de la tarjeta hace que el mismo PIN dé un bloque distinto en cada tarjeta.* ([ver el diagrama](https://aaramirez.github.io/banca/21-criptografia-bancaria.html#21-diagrama-2))

¿Para qué mezclar el número de la tarjeta? Sin él, todas las personas con PIN `1234` darían el mismo bloque cifrado, y quien comparara capturas sabría quién lo comparte. Con el número, el mismo PIN en la tarjeta de crédito terminada en 4417 da `041264EECA967BBE`.

El **formato 4** es la versión moderna, hecha para **AES**, que trabaja con bloques de 16 bytes. El campo del PIN lleva un 4, la longitud, el PIN, relleno con letras A y **16 dígitos al azar**; y se cifra en dos pasos con el campo de la tarjeta mezclado en medio. Así, el mismo PIN en la misma tarjeta da un resultado distinto cada vez. El PCI SSC publica un documento sobre cómo implementarlo; en 2021 suspendió las fechas con las que iba a exigirlo, así que la transición es gradual. El algoritmo más antiguo, **TDEA** o **3DES** (DES aplicado tres veces), sigue presente en muchos terminales, pero el NIST (*National Institute of Standards and Technology*, instituto de normas de Estados Unidos) dejó de permitirlo para cifrar datos nuevos después de 2023.

### Traducido en cada salto

Las empresas de la cadena no comparten todas la misma clave: cada **par** vecino tiene la suya. El bloque viaja cifrado con la clave del primer tramo; en la siguiente estación, su HSM lo **descifra por dentro y lo vuelve a cifrar con la clave del siguiente tramo**. Eso es **traducción de PIN** (*PIN translation*). El bloque en claro existe solo dentro del HSM.

*Diagrama: **El PIN de la compra, salto por salto.** El terminal cifra con su clave; en cada estación un HSM traduce a la clave del siguiente tramo; al final, el HSM del procesador descifra y verifica, sin mostrar nada.* ([ver el diagrama](https://aaramirez.github.io/banca/21-criptografia-bancaria.html#21-diagrama-3))

Al final del camino, el HSM de Procesadora Ejemplo **verifica** el PIN contra un valor de referencia que se calculó cuando se emitió la tarjeta (no se guarda el PIN) y contesta solo sí o no.

> **Laboratorio interactivo: El PIN viaja: arma el bloque y síguelo hasta el emisor**
>
> Escribe un PIN de prueba y un número de tarjeta, mira cómo se arma el bloque ISO 0 y avanza de salto en salto. Las claves son de prueba, obvias a propósito. No escribas nunca un PIN ni una tarjeta reales.
>
> Se usa en la página: https://aaramirez.github.io/banca/21-criptografia-bancaria.html#21-lab-1

### Práctica (en la terminal): Arma y cifra un bloque de PIN formato 0 con Python

Vas a construir el bloque de PIN de una tarjeta de prueba y cifrarlo con una clave de prueba usando la biblioteca de código abierto `cryptography`. Usa solo estos datos ficticios.

```
# Windows (PowerShell)
python -m venv venv
venv\Scripts\python -m pip install cryptography

# macOS y Linux
python3 -m venv venv
venv/bin/python -m pip install cryptography
```

Crea `pin.py`:

```
from cryptography.hazmat.decrepit.ciphers.algorithms import TripleDES
from cryptography.hazmat.primitives.ciphers import Cipher, modes

CLAVE = bytes.fromhex("0123456789ABCDEFFEDCBA9876543210")  # clave de prueba

def bloque(pin, tarjeta):
    campo_pin = ("0" + format(len(pin), "X") + pin).ljust(16, "F")
    campo_tarjeta = "0000" + tarjeta[:-1][-12:]
    a, b = bytes.fromhex(campo_pin), bytes.fromhex(campo_tarjeta)
    return bytes(x ^ y for x, y in zip(a, b))

def cifrar(datos):
    c = Cipher(TripleDES(CLAVE + CLAVE[:8]), modes.ECB()).encryptor()
    return c.update(datos).hex().upper()

for tarjeta in ["4555011058622208", "4555011356984417"]:
    b = bloque("1234", tarjeta)
    print(tarjeta, "claro", b.hex().upper(), "cifrado", cifrar(b))
```

```
# Windows (PowerShell)
venv\Scripts\python pin.py

# macOS y Linux
venv/bin/python pin.py
```

**Qué observar:** el PIN es el mismo (`1234`) y la clave también, pero cada tarjeta da un bloque en claro y un cifrado distintos. Por eso quien robe una base de bloques cifrados no puede adivinar quiénes comparten PIN. Cambia el PIN por `4321` y compara. El modo usado aquí (cifrar un solo bloque de 8 bytes) es el que usan estos formatos; no lo uses para cifrar datos largos. Las claves escritas en el código son solo para la práctica: en un sistema real viven en un HSM.

## La jerarquía de claves: clave maestra, claves de zona, de terminal y de trabajo

Un banco maneja miles de claves. Si cada una fuera secreto aparte, sería inmanejable, así que se organizan en **jerarquía**: unas protegen a otras.

| Clave | Sigla habitual | Para qué sirve |
|---|---|---|
| Clave maestra local | **LMK** (*Local Master Key*) | Vive solo en el HSM; cifra todas las demás que se guardan fuera de él |
| Clave maestra de zona | **ZMK** (*Zone Master Key*) | Protege el intercambio de claves entre dos organizaciones; se carga por componentes en una ceremonia |
| Clave de PIN de zona | **ZPK** (*Zone PIN Key*) | Cifra los bloques de PIN entre dos estaciones |
| Clave maestra de terminal | **TMK** (*Terminal Master Key*) | Protege las claves que se envían a un terminal o cajero |
| Clave de derivación base | **BDK** (*Base Derivation Key*) | De ella salen las claves de los terminales con DUKPT |
| Claves maestras del emisor | **IMK** (*Issuer Master Keys*) | De ellas salen las claves de cada tarjeta con chip |

Las de zona de PIN y las de cada sesión son **claves de trabajo** (*working keys*): las que cifran los datos del día.

*Diagrama: **La jerarquía.** Arriba, la clave maestra que solo existe dentro del HSM. Abajo, las claves que protege: las de zona para hablar con otros, las de terminal y de derivación, y las del emisor para las tarjetas. Cada una tiene un solo uso.* ([ver el diagrama](https://aaramirez.github.io/banca/21-criptografia-bancaria.html#21-diagrama-4))

Dos reglas que no se negocian: **una clave, un propósito** (la que cifra PIN no cifra datos ni firma) y las claves **rotan** (se cambian) según un calendario o cuando hay sospecha. Cuando Banco Ejemplo se conecta con un tercero, ambos acuerdan una ZMK en una ceremonia: eso pasó, por ejemplo, cuando la red internacional y Procesadora Ejemplo abrieron su canal.

> **Laboratorio interactivo: La ceremonia de claves**
>
> Tres custodios cargan sus componentes de prueba en un HSM simulado. Carga uno por uno, comprueba el valor de verificación y luego quita a un custodio.
>
> Se usa en la página: https://aaramirez.github.io/banca/21-criptografia-bancaria.html#21-lab-3

## DUKPT: una clave distinta para cada transacción del terminal

Si el terminal del supermercado cifrara todos los PIN con la misma clave, robarla abriría todas las compras pasadas y futuras. **DUKPT** (*Derived Unique Key Per Transaction*, clave única derivada por transacción), de la norma **ANSI X9.24** (*American National Standards Institute*, instituto de normas de Estados Unidos), lo evita:

- En una ceremonia segura, a cada terminal se le inyecta una **clave inicial** (**IPEK**, *Initial PIN Encryption Key*) derivada de la **BDK** y de un número propio del terminal. La BDK nunca llega al terminal.
- El terminal calcula a partir de ella una clave nueva por cada operación y destruye las que ya usó.
- Junto al bloque cifrado envía el **KSN** (*Key Serial Number*, número de serie de la clave): dice qué terminal es y qué número de operación lleva.
- El HSM del adquirente, que tiene la BDK, repite la derivación a partir del KSN y llega a la misma clave.

*Diagrama: **Cómo nace cada clave.** De la clave de derivación base y el identificador del terminal sale la clave inicial; de ella, una clave por operación según el contador. El HSM del adquirente repite el camino con el KSN que viaja en cada mensaje.* ([ver el diagrama](https://aaramirez.github.io/banca/21-criptografia-bancaria.html#21-diagrama-5))

Hay una versión para TDEA y otra para AES (ANSI X9.24-3). Con la versión clásica un terminal alcanza para más de un millón de operaciones; cuando se acaban, se le inyecta una clave nueva.

> **Laboratorio interactivo: DUKPT: una clave por compra, y qué pasa si roban una**
>
> Haz compras en el terminal y mira cómo cambian el KSN, la clave y el bloque cifrado. Después elige qué le robarías al sistema y prueba qué operaciones puede abrir el ladrón.
>
> Se usa en la página: https://aaramirez.github.io/banca/21-criptografia-bancaria.html#21-lab-2

## Bloques de clave TR-31: la clave viaja con su uso escrito y sellado

Cifrar una clave no basta. Si una clave de PIN cifrada se hace pasar por una clave para datos, un sistema descuidado podría usarla para descifrar lo que no debe. La solución es el **bloque de clave** (*key block*), conocido por el informe técnico **TR-31** y hoy normalizado como **ANSI X9.143**: la clave cifrada viaja con una **cabecera en texto legible** que dice para qué sirve, y todo (cabecera y clave) queda **sellado** con un código de autenticación. Cambiar una letra de la cabecera rompe el sello.

Una cabecera de ejemplo para una clave de PIN AES de 128 bits es `D0112P0AE00E0000`:

| Posiciones | Valor | Significado |
|---|---|---|
| 1 | `D` | Versión del bloque: protegido con AES |
| 2 a 5 | `0112` | Longitud total: 112 caracteres |
| 6 y 7 | `P0` | Uso: cifrado de PIN |
| 8 | `A` | Algoritmo: AES |
| 9 | `E` | Modo: solo cifrar |
| 10 y 11 | `00` | Versión de la clave |
| 12 | `E` | Exportabilidad: puede exportarse bajo otra clave |
| 13 y 14 | `00` | Sin bloques opcionales |
| 15 y 16 | `00` | Reservado |

Después de la cabecera van 64 caracteres de clave cifrada (con su longitud y relleno) y 32 del sello. El PCI SSC fijó la obligación de usar bloques de clave por fases: conexiones internas desde junio de 2019, conexiones con las redes desde enero de 2023 y comercios, terminales y cajeros desde enero de 2025.

## Criptogramas EMV ARQC y ARPC: la tarjeta prueba que es ella y el emisor le contesta

El chip de la tarjeta **EMV** (por las empresas que crearon la norma: Europay, Mastercard y Visa) tiene una clave propia, derivada de la clave maestra del emisor. Nadie puede copiarla desde fuera. En cada compra, el chip la usa para calcular un **criptograma**: un código que solo se puede obtener con esa clave y esos datos.

1. El terminal le entrega al chip los datos de la compra: importe, moneda, país, fecha, un número al azar y los resultados de sus propios controles.
2. El chip suma su **contador de transacciones** (**ATC**, *Application Transaction Counter*) y calcula el **ARQC** (*Authorisation Request Cryptogram*, criptograma de petición de autorización).
3. El ARQC viaja en el mensaje de autorización (el campo 55 de [ISO 8583](https://aaramirez.github.io/banca/13-iso-8583.html), etiqueta 9F26).
4. El HSM del emisor (o de su procesador) calcula el mismo código y lo compara. Si coincide, la tarjeta es auténtica y los datos no fueron alterados.
5. El emisor contesta con el **ARPC** (*Authorisation Response Cryptogram*, criptograma de respuesta), calculado a partir del ARQC y de su código de respuesta. El chip lo comprueba y sabe que habla con su emisor de verdad.

*Diagrama: **El diálogo del criptograma.** La tarjeta firma la compra con el ARQC, el emisor la verifica y devuelve el ARPC. El importe va dentro: si alguien lo cambia en el camino, el código deja de coincidir.* ([ver el diagrama](https://aaramirez.github.io/banca/21-criptografia-bancaria.html#21-diagrama-6))

Como el contador sube en cada compra, repetir un mensaje viejo no sirve: el emisor lo nota. Por eso clonar la banda magnética de una tarjeta era fácil y falsificar su chip no lo es. El flujo de la compra en el terminal se sigue en [Puntos de venta](https://aaramirez.github.io/banca/15-puntos-de-venta.html).

## Tokenización y cifrado punto a punto (P2PE): que el número de la tarjeta no exista donde no hace falta

La mejor forma de proteger un número de tarjeta (**PAN**, *Primary Account Number*, número principal de cuenta) es no tenerlo. Hay dos caminos, que se complementan:

- **Tokenización** (*tokenisation*): se cambia el PAN por un número sustituto, el **token**, que solo tiene valor en un contexto concreto (un comercio, un teléfono, un tipo de operación). Cuando Patricia guarda la 4417 en la billetera del teléfono, el aparato recibe un token, no su número. Si lo roban, no sirve en otro lado. **EMVCo** (la organización que mantiene las normas EMV) publica el marco técnico de la tokenización de pagos.
- **Cifrado punto a punto** (**P2PE**, *Point-to-Point Encryption*): el terminal cifra los datos de la tarjeta apenas los lee y solo un HSM en el otro extremo los puede abrir. Entre medio, la caja, el servidor del comercio y la red solo ven ruido. El PCI SSC tiene una norma para certificar soluciones P2PE.

Ambas reducen el **alcance** de las auditorías, como verás en [Estándares de seguridad](https://aaramirez.github.io/banca/22-estandares-de-seguridad.html): un sistema que nunca ve el PAN tiene menos que demostrar.

> **Un caso real.** Un adquirente de la región revisó su plataforma y encontró una clave de PIN de zona con el mismo valor en el ambiente de pruebas y en el de producción, porque alguien la copió «para que todo funcionara». No hubo robo, pero el hallazgo obligó a rotar claves con todas las redes conectadas. La lección: las claves de prueba deben ser obvias y distintas de las reales, y nadie debe poder ver el valor de una clave de producción.

> **En la práctica.** Si trabajas en atención, nunca pidas el PIN a un cliente, ni él debe decírtelo: ningún sistema legítimo lo necesita. Si trabajas en tecnología, pregunta de cada integración dónde se cifra, dónde se descifra, quién custodia la clave y qué hace si falla el HSM. Si trabajas en riesgo, pide el acta de las ceremonias y el calendario de rotación.

**Lo que te llevas:** las claves se guardan en *hardware*, se reparten entre personas y se usan solo para lo que dicen: el PIN nunca anda en claro.

### Pruébate

- **¿Qué diferencia hay entre control dual y conocimiento dividido?**
  Respuesta: El control dual exige que actúen al menos dos personas; el conocimiento dividido reparte el secreto en partes para que ninguna lo conozca entero.
- **¿Por qué el bloque de PIN formato 0 usa el número de la tarjeta?**
  Respuesta: Para que el mismo PIN dé bloques distintos en tarjetas distintas y no se pueda saber quién comparte PIN.
- **¿Qué es la traducción de PIN?**
  Respuesta: Descifrar el bloque con la clave de un tramo y volver a cifrarlo con la del siguiente, dentro del HSM, sin que salga en claro.
- **Si roban la clave de una transacción cifrada con DUKPT, ¿qué pueden abrir?**
  Respuesta: No abre las operaciones anteriores ni las de otros terminales. En la versión clásica, de algunas claves cuelgan las de ciertas compras posteriores del mismo terminal, así que se trata como un incidente.
- **¿Qué aporta un bloque de clave TR-31?**
  Respuesta: Que la clave viaja con su uso escrito y sellado, así no puede usarse para otra cosa sin que se note.
- **¿Para qué sirve el ARQC?**
  Respuesta: Para que el emisor compruebe que la tarjeta es auténtica y que los datos de la compra no cambiaron.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué significan los niveles de FIPS 140-3 y qué cambia entre ellos?
   Pista: busca «FIPS 140-3 security levels».
2. ¿Qué es un HSM en la nube y en qué se diferencia de uno propio para custodiar claves de pagos?
   Pista: busca «cloud HSM payment».
3. ¿Qué es la computación cuántica y por qué preocupa a quien guarda claves por muchos años?
   Pista: busca «post-quantum cryptography NIST».
4. ¿Cómo se protege el PIN en un pago sin contacto con el teléfono?
   Pista: busca «CDCVM mobile wallet».
5. ¿Qué es un ataque de canal lateral y por qué un terminal de pagos debe resistirlo?
   Pista: busca «side-channel attack smartcard».

### Para saber más

- [PCI SSC: cómo implementar bloques de PIN ISO formato 4 (en inglés)](https://listings.pcisecuritystandards.org/documents/Implementing_ISO_Format_4_PIN_Blocks_Information_Supplement.pdf) · norma
- [PCI SSC: fechas de los bloques de clave (en inglés)](https://www.pcisecuritystandards.org/wp-content/uploads/2020/07/Key-Block-Implementation-Revision-Bulletin-FINAL.pdf) · norma
- [NIST SP 800-131A Rev. 2: transición de algoritmos y claves (en inglés)](https://csrc.nist.gov/pubs/sp/800/131/a/r2/final) · norma
- [NIST SP 800-57: gestión de claves (en inglés)](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) · referencia
- [NIST FIPS 140-3: requisitos para módulos criptográficos (en inglés)](https://csrc.nist.gov/pubs/fips/140-3/final) · norma
- [EMVCo: tokenización de pagos (en inglés)](https://www.emvco.com/emv-technologies/payment-tokenisation/) · referencia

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

---

# Detección de fraude: la plataforma en tiempo real

*El banco tiene 50 milisegundos para decidir si una compra es de Patricia o de quien le robó la cartera. Este capítulo abre la plataforma que decide: qué fraudes existen, cómo se puntúa un evento, qué cuesta equivocarse hacia cada lado y qué pasa cuando quien autoriza el pago es la propia víctima.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/banca/23-deteccion-de-fraude.html.

Domingo 18 de abril de 2027. A las 22:40 Patricia Rojas llama a Contacto Uno, habla con Gabriel y bloquea su tarjeta terminada en **4417**. Dos minutos después alguien intenta comprar por internet con ella y recibe un rechazo, porque la tarjeta ya no sirve. Fue suerte de tiempos: Patricia llamó rápido.

Imagina que no se hubiera dado cuenta hasta la mañana siguiente. A las 22:42 el banco habría tenido que decidir **solo**, sin que nadie le avisara, si esa compra era de ella. Tenía su historia: paga el supermercado los sábados, compra en línea de vez en cuando en tiendas conocidas, casi siempre desde su teléfono. Esta compra llegaba desde un equipo nunca visto, a una tienda nueva, de noche. Eso es lo que mira una **plataforma antifraude** (*fraud detection platform*), y lo hace en menos tiempo del que dura un parpadeo.

En Banco Ejemplo, quien cuida los modelos de esa plataforma es **Aurora Salcedo**, científica de datos del equipo antifraude.

## Los tipos: tarjeta presente y no presente, robo de cuenta, ingeniería social, fraude en la solicitud y fraude interno

> **Imagínalo así.** Un portero de edificio no tiene un solo ladrón en la cabeza. Está el que usa una llave copiada, el que se hace pasar por repartidor, el que convence a un vecino para que le abra y el que trabaja en el edificio. Cada uno se detecta de otra manera, así que el portero que solo mira llaves deja pasar a tres.

- **Tarjeta presente** (*card present*): tarjeta robada o clonada usada en un terminal o un cajero. El chip hizo muy difícil copiarla, pero una tarjeta robada con su PIN sigue sirviendo.
- **Tarjeta no presente** (*card not present*, **CNP**): compras en línea o por teléfono con datos robados. Aquí no hay chip que firme. Antes del robo grande suelen venir las **pruebas de tarjeta** (*card testing*): decenas de compras mínimas para saber cuáles funcionan.
- **Robo de cuenta** (**ATO**, *account takeover*): el ladrón entra a la app o a la banca por internet con la clave robada, cambia el teléfono o el correo y vacía la cuenta. Es lo que intentó quien encontró la cartera de Patricia al llamar a las 23:05 para cambiar el celular.
- **Ingeniería social** (*social engineering*): el ladrón no rompe nada, convence a la persona para que entregue la clave o envíe el dinero ella misma.
- **Fraude en la solicitud** (*application fraud*): se abre una cuenta o se pide un crédito con una identidad falsa, robada o **sintética** (mezcla de datos reales e inventados).
- **Fraude interno** (*internal fraud*): un empleado o un comercio cómplice usa su acceso.

*Diagrama: **Seis fraudes, seis puertas.** Cada recuadro muestra por dónde entra el fraude, quién lo autoriza y qué señal suele delatarlo. Lee primero la columna del que autoriza: cuando es la propia clienta, las defensas de identidad (contraseña, rostro, dispositivo) no sirven, porque todo es correcto.* ([ver el diagrama](https://aaramirez.github.io/banca/23-deteccion-de-fraude.html#23-diagrama-1))

## La plataforma: recibir el evento, enriquecerlo, puntuarlo y decidir dentro del tiempo de la autorización

> **Imagínalo así.** En el control de un aeropuerto, cada maleta pasa por el escáner en segundos. El equipo no tiene tiempo de abrir un expediente: mira la imagen, la compara con lo que ya sabe y decide pasar, revisar o retener. La investigación a fondo ocurre después, en otra sala.

La plataforma no vive aparte: está **dentro del camino de la autorización** de la tarjeta, y también en el de las transferencias, los inicios de sesión y los cambios de datos. Cada operación es un **evento** (*event*). El recorrido es siempre el mismo:

1. **Recibir** el evento: monto, comercio, país, canal, dispositivo, hora.
2. **Enriquecer** (*enrichment*): agregar lo que el mensaje no trae. Cuántas compras hizo en la última hora, si ese dispositivo ya se conocía, a qué distancia está del último pago presencial, si el beneficiario está marcado. Esto sale de almacenes rápidos en memoria llamados **almacén de variables** (*feature store*).
3. **Puntuar** (*scoring*): reglas y modelos producen un número de riesgo, por ejemplo de 0 a 1 000.
4. **Decidir**: **aprobar**, **retar** (pedir una confirmación en la app o **3-D Secure**, *Three-Domain Secure*, un paso extra de verificación del comprador en las compras en línea), **rechazar** o **mandar a revisión** a un analista.
5. **Registrar** todo, para investigar y aprender.

En Banco Ejemplo, todo eso debe caber en **50 milisegundos** dentro de la autorización, incluso en el pico de un viernes de quincena a las 19:00, con **350 transacciones de tarjeta por segundo**. Si el motor no contesta a tiempo, hay que tener decidido qué hacer: aprobar bajo un límite, o aplicar una regla de respaldo mínima. No contestar no es una opción.

*Diagrama: **Los 50 milisegundos de una decisión.** La compra llega al procesador y al banco; el banco le pregunta a la plataforma antifraude y espera. Dentro de la plataforma, el enriquecimiento consulta el historial, las reglas y el modelo puntúan, y vuelve una decisión. El reparto del tiempo es orientativo. Debajo, lo que pasa después y sin prisa: la alerta al analista y el aprendizaje.* ([ver el diagrama](https://aaramirez.github.io/banca/23-deteccion-de-fraude.html#23-diagrama-2))

En el mercado hay plataformas para esto, como FICO Falcon, Feedzai, NICE Actimize o SAS Fraud Management, y muchas redes de tarjetas ofrecen su propia puntuación al emisor. Son ejemplos; lo que todas comparten es la estructura de arriba.

## Reglas y modelos: de «más de tres compras en una hora» a la puntuación de riesgo

> **Imagínalo así.** Una regla es el cartel de la puerta: «No se entra con casco». Un modelo es el portero con veinte años en el oficio, que nota algo raro aunque no sepa decir exactamente qué. El cartel es claro y se cambia en un minuto; el portero ve combinaciones que nadie escribiría en un cartel.

Una **regla** (*rule*) es una condición escrita: «más de tres compras en una hora», «país distinto al habitual y monto mayor de 500», «dispositivo nuevo y transferencia a un beneficiario nuevo». Se entienden, se auditan y se cambian en minutos. Su defecto: el defraudador las aprende y las bordea, y con cientos de ellas nadie sabe cuál sobra.

Un **modelo** (*model*) es un programa que aprende de millones de operaciones pasadas etiquetadas como fraude o legítimas y devuelve una **puntuación**: qué tan parecido es este evento a los fraudes conocidos. Combina decenas de señales a la vez. Necesita datos buenos, se degrada cuando el fraude cambia y hay que explicar sus decisiones. Cómo funcionan por dentro está en [Aprendizaje automático](https://aaramirez.github.io/aprendizaje-estadistico/temario.html), con dos casos de Banco Ejemplo: [los grafos contra las mulas](https://aaramirez.github.io/aprendizaje-estadistico/13-grafos-contra-el-fraude.html) y [la biometría conductual](https://aaramirez.github.io/aprendizaje-estadistico/14-biometria-conductual-y-dispositivo.html).

En la práctica se usan juntos: el modelo puntúa y las reglas actúan sobre la puntuación y sobre hechos duros («la tarjeta está bloqueada», «el comercio está en lista negra»).

*Diagrama: **Reglas, modelo y decisión.** A la izquierda, el evento con sus señales; arriba, las reglas, cada una con su respuesta clara; abajo, el modelo, que devuelve una puntuación. A la derecha, la decisión combina ambos y aplica los umbrales: hasta un punto se aprueba, en la zona gris se reta y arriba se rechaza.* ([ver el diagrama](https://aaramirez.github.io/banca/23-deteccion-de-fraude.html#23-diagrama-3))

> **Laboratorio interactivo: Motor de reglas: escribe tres reglas sobre un flujo simulado y mide qué atrapan y a quién molestan**
>
> Antes de aplicar, apuesta qué regla atrapará más fraude y cuál molestará a más clientes honestos. Arma hasta tres reglas; si una sola se cumple, la operación se marca. El flujo tiene 2 000 operaciones simuladas.
>
> Se usa en la página: https://aaramirez.github.io/banca/23-deteccion-de-fraude.html#23-lab-1

### Práctica (en la terminal): Prueba dos reglas sobre un conjunto público de fraude

Vas a descargar un conjunto de datos público con 284 807 transacciones de tarjetas de septiembre de 2013, con 492 fraudes marcados, publicado por un grupo de investigación de la Universidad Libre de Bruselas (la copia que usarás está en el sitio de TensorFlow; pesa unos 150 MB). Sus columnas V1 a V28 son señales transformadas para no revelar datos personales. Necesitas Python.

1. Crea un entorno virtual e instala pandas.

```
# Windows (PowerShell)
python -m venv fraude
fraude\Scripts\activate
pip install pandas
curl.exe -L -o creditcard.csv https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv

# macOS y Linux
python3 -m venv fraude
source fraude/bin/activate
pip install pandas
curl -L -o creditcard.csv https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv
```

2. Guarda esto como `reglas.py` y ejecútalo con `python reglas.py`.

```
import pandas as pd

t = pd.read_csv("creditcard.csv")
fraudes = t["Class"].sum()
print(f"{len(t):,} transacciones, {fraudes} fraudes ({fraudes / len(t):.3%})")

def medir(nombre, marca):
    atrapados = int((marca & (t["Class"] == 1)).sum())
    honestas = int((marca & (t["Class"] == 0)).sum())
    razon = honestas / atrapados if atrapados else float("inf")
    print(f"{nombre:28} atrapa {atrapados:3} ({atrapados / fraudes:5.1%})  "
          f"marca {honestas:6} honestas  {razon:6.1f} por fraude")

medir("R1: monto mayor de 500", t["Amount"] > 500)
medir("R2: V14 menor de -5", t["V14"] < -5)
medir("R1 o R2", (t["Amount"] > 500) | (t["V14"] < -5))
medir("R1 y R2", (t["Amount"] > 500) & (t["V14"] < -5))
```

3. Cambia los umbrales (200, 1 000, -3, -8) y agrega una regla tuya.

**Qué observar:** la regla del monto, la más intuitiva, atrapa 35 de 492 fraudes y marca más de 9 000 operaciones honestas, unas 260 por cada fraude. La regla sobre V14 atrapa 324 y marca 217. Juntarlas con «o» suma poco fraude y muchísima molestia; con «y», casi no molesta pero casi no atrapa. Los fraudes de tarjeta no son siempre grandes, y una señal aprendida de los datos vale más que una intuición.

## Huella del dispositivo, geolocalización y biometría conductual

> **Imagínalo así.** Reconoces a un amigo que llega de noche por cómo camina antes de verle la cara. El paso, el ruido de las llaves y la hora a la que suele llegar pesan juntos más que cualquiera por separado.

La **huella del dispositivo** (*device fingerprint*) reúne rasgos del equipo: modelo, sistema, idioma, red, si está en una máquina virtual o bajo control remoto. La **geolocalización** (*geolocation*) dice desde dónde parece venir, por la dirección de red o el permiso del teléfono. La prueba del **viaje imposible** (*impossible travel*) compara dos operaciones: si pagó en persona en una ciudad y diez minutos después otra ocurre a miles de kilómetros, algo no cuadra. La **biometría conductual** (*behavioral biometrics*) mide cómo escribe, toca y mueve el teléfono la persona, y la compara con su propio historial.

Ninguna señal basta sola. El lunes 19 de abril, Patricia entra a la banca por internet desde la computadora de su trabajo. Su forma de teclear coincide, pero el equipo y la red son nuevos: el sistema no la bloquea, le pide aprobar en la app de su teléfono, y entra. Esa es la idea: la señal rara sube la exigencia, no la cierra.

*Diagrama: **Lo que el banco sabe de la sesión.** Las señales del dispositivo, de la ubicación y del comportamiento llegan por separado y se comparan con el historial de Patricia. Con pocas rarezas, pasa; con una o dos, se le pide una prueba más; con muchas y graves, se corta. Los casos de ejemplo son los de la noche del 18 y la mañana del 19 de abril.* ([ver el diagrama](https://aaramirez.github.io/banca/23-deteccion-de-fraude.html#23-diagrama-4))

El dato sensible se cuida: estas señales son datos personales y el banco debe decir para qué las usa. Cómo se toman y se protegen está en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html).

> **Laboratorio interactivo: Umbral de puntuación: mueve el corte, mira fraude detenido y clientes molestos, y agrega la huella del dispositivo**
>
> Las puntuaciones son simuladas: cada barra es un grupo de operaciones con la misma puntuación. Todo lo que quede a la derecha del corte se bloquea. Busca el corte con menor pérdida total y después activa la huella del dispositivo.
>
> Se usa en la página: https://aaramirez.github.io/banca/23-deteccion-de-fraude.html#23-lab-2

## Fraude en transferencias inmediatas: la víctima que autoriza el pago, las cuentas mula y el tiempo para frenar

> **Imagínalo así.** Con un billete falso o una tarjeta robada, alguien se salta la puerta. En la estafa del falso empleado, el ladrón convence a la dueña de la casa para que ella misma le entregue las llaves. La puerta, la alarma y la cerradura funcionaron perfectamente.

Con la tarjeta, el dinero tarda días en liquidarse y existen los **contracargos** (*chargeback*, la devolución de una compra que el banco de la clienta le reclama al del comercio). Con un **pago inmediato** como los de PagoAhora, el dinero llega en segundos y es difícil traerlo de vuelta. Por eso los estafadores empujan a sus víctimas a transferir. Se llama **fraude de pago autorizado** (**APP**, *authorised push payment fraud*): la clienta pulsa «enviar», desde su teléfono, con su rostro, y todo es «correcto».

El dinero llega a una **cuenta mula** (*money mule account*), abierta por alguien que presta su nombre o engañado, y desde ahí salta a otra, a otra y sale en efectivo o a otro país. La cadena suele moverse en minutos. Aurora estudia esas redes como grafos: cuentas, teléfonos y dispositivos que comparten nodos.

¿Dónde frenar? Antes de que el dinero salga:

- **Verificar el nombre del beneficiario** (*confirmation of payee*): «el alias es de R. M. Torres, no del nombre que escribiste». En la zona euro es obligatorio en las transferencias desde octubre de 2025.
- **Fricción dirigida**: una pantalla que pregunta «¿alguien te está pidiendo hacer esto ahora?», un tiempo de espera, una llamada del banco.
- **Retener** la primera transferencia grande a un beneficiario nuevo unas horas.
- **Avisar al banco receptor** para que congele la cuenta mula.

Y después, cuando ya salió. En el Reino Unido, desde el 7 de octubre de 2024 los bancos deben reembolsar a muchas víctimas de estos fraudes, hasta 85 000 libras por reclamo, y el costo se reparte a medias entre el banco que envía y el que recibe. En Brasil, **Pix** (el sistema de pagos inmediatos de su banco central) tiene el **MED** (*Mecanismo Especial de Devolução*, mecanismo especial de devolución), y desde febrero de 2026 su segunda versión permite seguir el dinero por varias cuentas para bloquearlo.

*Diagrama: **La estafa del falso empleado, de la llamada al efectivo.** La víctima recibe la llamada, envía el dinero ella misma y este pasa por dos cuentas mula en minutos. Las marcas señalan dónde puede actuar el banco que envía, el que recibe y la víctima misma; cuanto más a la derecha, menos se recupera.* ([ver el diagrama](https://aaramirez.github.io/banca/23-deteccion-de-fraude.html#23-diagrama-5))

> **Laboratorio interactivo: La estafa del falso empleado: en cada paso decide qué hace la plataforma y mira qué queda de la plata**
>
> Un caso simulado: alguien llama a una clienta haciéndose pasar por el banco. Tú manejas la plataforma. En cada paso ves lo que ella ve y lo que ve el sistema, y eliges cómo actuar. Recuerda que molestar tiene costo.
>
> Se usa en la página: https://aaramirez.github.io/banca/23-deteccion-de-fraude.html#23-lab-3

## Consorcios y listas compartidas entre bancos y redes

Un fraude que hoy golpea a Banco Ejemplo suele haber golpeado ayer a otro banco. Por eso se comparten señales en **consorcios** (*consortia*): listas de cuentas mula, dispositivos usados en fraude, identidades sintéticas detectadas. En el Reino Unido, **Cifas** mantiene una base nacional de fraudes que comparten sus miembros. Las redes de tarjetas también ven muchos bancos a la vez y puntúan con esa vista.

Compartir tiene límites: protección de datos, secreto bancario y el riesgo de dejar fuera del sistema a alguien marcado por error. Una lista necesita fecha, motivo, plazo de caducidad y forma de reclamar.

## Falsos positivos: el costo de bloquear a una clienta honesta en el supermercado

> **Imagínalo así.** Un detector de humo que suena cada vez que haces tostadas termina desconectado. El problema no es que detecte: es que nadie le cree.

Un **falso positivo** (*false positive*) es una operación honesta tratada como fraude. Para Patricia: pasa la tarjeta en La Plaza, la caja dice «rechazada», hay fila detrás. Ese momento tiene costos reales: la compra que el banco deja de ganar, la llamada a Contacto Uno, la confianza perdida, la tarjeta que termina guardada en un cajón.

Por eso el equipo no mide solo «fraude detenido». Mide también la **razón de falsos positivos** (cuántas operaciones honestas se marcan por cada fraude), la tasa de rechazo sobre el total y cuántos clientes marcados reclaman. El umbral es una decisión de negocio, no solo técnica: cuánto fraude vale la pena aceptar para molestar menos. Las opciones intermedias ayudan: **retar** en vez de rechazar (una notificación que Patricia aprueba en la app) convierte un «no» en un «confírmame».

## Del caso al aprendizaje: investigación, reembolso, etiquetas y reglas nuevas

Lo que la plataforma manda a revisión llega a una **cola de casos** (*case management*). El analista mira el historial, llama al cliente si hace falta y cierra cada caso como fraude, legítimo o dudoso. Si hubo dinero perdido, se abre el reembolso y, en tarjeta, el contracargo.

Ese cierre es valioso: es la **etiqueta** (*label*) que alimenta al modelo siguiente. Sin etiquetas buenas, el modelo aprende mal. Y las etiquetas llegan tarde: un fraude con tarjeta puede aparecer semanas después, cuando el cliente mira su estado de cuenta.

*Diagrama: **El ciclo que no se detiene.** Los eventos pasan por la plataforma; una parte termina en un caso; el caso produce una etiqueta; las etiquetas entrenan el modelo nuevo y sugieren reglas; antes de activarlos se prueban en sombra, puntuando sin decidir. Después el fraude cambia de táctica y el ciclo vuelve a empezar.* ([ver el diagrama](https://aaramirez.github.io/banca/23-deteccion-de-fraude.html#23-diagrama-6))

> **Un caso real.** Al activar un modelo nuevo, muchos equipos lo corren primero **en modo sombra** (*shadow mode*): puntúa las operaciones reales sin decidir nada, y se compara con lo que decidió el sistema viejo. Así nadie descubre el error del modelo en la caja del supermercado.

> **En la práctica.** La arquitectura real tiene una vía rápida (autorización, menos de 50 ms) y una vía lenta (análisis de redes, casos, reentrenamiento, en minutos u horas). Las dos comparten las mismas variables, y mucha de la ingeniería difícil está en que lo que el modelo usó para aprender sea **exactamente** lo que ve en vivo.

El motor antifraude a fondo, con sus reglas, perfiles, modelos, decisión y el trabajo de los analistas, está en [Motores antifraude](https://aaramirez.github.io/antifraude/temario.html).

**Lo que te llevas:** cada regla de fraude se mide por lo que detiene y por lo que molesta, y se decide dentro de los milisegundos que dura la autorización.

### Pruébate

- **¿Por qué el intento de compra de las 22:42 no dependió del motor antifraude?**
  Respuesta: Porque la tarjeta ya estaba bloqueada: la regla dura la rechaza antes de puntuar. El motor habría tenido que decidir solo si Patricia no hubiera llamado.
- **¿Qué tres cosas hace la plataforma entre recibir el evento y contestar?**
  Respuesta: Enriquecerlo con historial y contexto, puntuarlo con reglas y modelos, y decidir (aprobar, retar, rechazar o revisar).
- **¿Por qué la biometría y el dispositivo no bastan contra la estafa del falso empleado?**
  Respuesta: Porque quien actúa es la propia clienta, desde su teléfono y con su rostro: todo es correcto salvo la intención.
- **Una regla atrapa 90 fraudes y marca 9 000 operaciones honestas. ¿Es buena?**
  Respuesta: Depende del costo, pero son 100 honestas por cada fraude: casi siempre es demasiada molestia; conviene retar o combinarla con otra señal.
- **¿Para qué sirve el modo sombra?**
  Respuesta: Para medir un modelo o regla nueva con operaciones reales sin que sus errores afecten a nadie.
- **¿Por qué las etiquetas llegan con retraso y qué consecuencia tiene?**
  Respuesta: Porque muchos fraudes se descubren semanas después; el modelo aprende de datos viejos y hay que vigilar que el fraude no haya cambiado.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el «SIM swap» y qué señal podría delatarlo al banco antes de una transferencia?
   Pista: busca «SIM swap API operadora bancos».
2. ¿Qué mide la curva de precisión y exhaustividad y por qué se usa más que la exactitud cuando hay pocos fraudes?
   Pista: busca «precision recall imbalanced data».
3. ¿Qué es un troyano bancario de acceso remoto en el teléfono y cómo cambia lo que ve el banco?
   Pista: busca «Android banking trojan remote access overlay».
4. ¿Qué reembolso garantiza en tu país la norma del supervisor para un fraude de transferencia?
5. ¿Qué es la autenticación basada en riesgo y cómo se relaciona con 3-D Secure?
   Pista: busca «risk based authentication 3DS frictionless».

### Para saber más

- [Reino Unido: protección y reembolso ante fraudes de pago autorizado (inglés)](https://www.psr.org.uk/information-for-consumers/app-fraud-reimbursement-protections) · regulador
- [Brasil: nuevas reglas de seguridad de Pix (portugués)](https://agenciabrasil.ebc.com.br/economia/noticia/2026-02/novas-regras-de-seguranca-do-pix-entram-em-vigor-veja-mudancas) · noticia oficial
- [Cifas: la base compartida de fraude del Reino Unido (inglés)](https://www.cifas.org.uk/) · consorcio
- [TensorFlow: clasificar datos desbalanceados con el conjunto de tarjetas (inglés)](https://www.tensorflow.org/tutorials/structured_data/imbalanced_data) · tutorial
- [Aprendizaje automático: grafos contra el fraude](https://aaramirez.github.io/aprendizaje-estadistico/13-grafos-contra-el-fraude.html) · capítulo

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
