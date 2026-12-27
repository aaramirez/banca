---
titulo: "Voz, mensajería, agentes y omnicanalidad"
curso: "Cómo funciona un banco"
posicion: "Capítulo 11 de 24"
url: https://aaramirez.github.io/banca/11-voz-mensajeria-y-agentes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
