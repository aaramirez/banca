---
titulo: "Detección de fraude: la plataforma en tiempo real"
curso: "Cómo funciona un banco"
posicion: "Capítulo 23 de 24"
url: https://aaramirez.github.io/banca/23-deteccion-de-fraude.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
