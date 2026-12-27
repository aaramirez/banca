---
titulo: "Criptografía aplicada a la banca: HSM, PIN y claves"
curso: "Cómo funciona un banco"
posicion: "Capítulo 21 de 24"
url: https://aaramirez.github.io/banca/21-criptografia-bancaria.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
