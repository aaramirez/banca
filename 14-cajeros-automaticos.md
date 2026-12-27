---
titulo: "Redes de cajeros automáticos"
curso: "Cómo funciona un banco"
posicion: "Capítulo 14 de 24"
url: https://aaramirez.github.io/banca/14-cajeros-automaticos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
