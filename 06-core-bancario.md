---
titulo: "El core bancario a fondo: el libro mayor que no puede fallar"
curso: "Cómo funciona un banco"
posicion: "Capítulo 06 de 24"
url: https://aaramirez.github.io/banca/06-core-bancario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
