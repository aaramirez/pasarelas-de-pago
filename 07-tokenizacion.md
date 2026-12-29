---
titulo: "Tokenización: el número que no sirve si te lo roban"
curso: "Pasarelas de pago"
posicion: "Capítulo 07 de 11"
url: https://aaramirez.github.io/pasarelas-de-pago/07-tokenizacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Tokenización: el número que no sirve si te lo roban

*Jueves 2 de diciembre. Los noticieros hablan de una tienda en línea robada y Jacinta pregunta qué guarda la suya. La respuesta es una lista de números que, fuera de su sitio, no sirven para nada.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/pasarelas-de-pago/07-tokenizacion.html.

Jueves 2 de diciembre de 2027. Los noticieros cuentan que a una tienda en línea le robaron la base de datos con las tarjetas de sus clientes. **Jacinta Albornoz** lee la nota dos veces y le escribe a **Leandro Ugueto**: «Si nos pasa a nosotros, ¿qué se llevan?». Barro y Telar acaba de entrar en la temporada de navidad y guarda la tarjeta de quien pagó con la opción «recordarla» y la de las clientas suscritas a la «Caja del mes».

Leandro abre la base de datos de la tienda y se la muestra. En la fila de Patricia hay un texto raro, la marca, los cuatro últimos dígitos y la fecha de vencimiento. **No está el número de su tarjeta.** Este capítulo explica qué es ese texto raro, qué otros números sustitutos existen y por qué un ladrón que se los lleva se queda casi con las manos vacías.

## La analogía de la ficha del guardarropa: sirve para recuperar el abrigo, no para abrir la casa

> **Imagínalo así.** En el guardarropa de un teatro entregas tu abrigo y te dan una ficha con el número 58. Con ella recuperas tu abrigo ahí, esa noche. Si alguien la encuentra en la calle, no puede abrir tu casa ni sacar abrigos de otro teatro: la ficha no tiene tus llaves ni tu dirección. Solo significa algo para quien guarda la lista que une el 58 con tu abrigo.

La **tokenización** (*tokenization*) hace lo mismo con la tarjeta. Cambia el **PAN** (*Primary Account Number*, número principal de la cuenta, los 16 dígitos) por un **token** (*token*, ficha), un valor sustituto. Quien guarda la lista que une el token con el número real se llama **bóveda** (*token vault*). Un token bien hecho cumple tres cosas:

- no se puede calcular el PAN a partir de él (no es un cifrado del número que se «abre» con una clave);
- sirve solo en un contexto concreto: un comercio, una tienda en línea, un teléfono;
- se puede desactivar sin cambiar la tarjeta.

La diferencia con **cifrar** (*encryption*) es importante: un dato cifrado se puede recuperar con la clave, y si el ladrón se lleva también la clave, recupera el número. Un token no tiene clave que robar: la correspondencia está en otra parte.

Hay tres clases de token que Patricia usa sin darse cuenta:

| Token | Quién lo crea | Qué tiene Patricia | Sirve en |
|---|---|---|---|
| **De la pasarela** | Pasarela Ejemplo, en su bóveda | `tok_pe_7QM2XA9K4D` (ficticio) | Barro y Telar, a través de esa pasarela |
| **De la red** | la red de tarjetas, como proveedora de tokens | `4555 0198 2264 3715` | compras en internet de este comercio |
| **Del dispositivo** | la red, al cargar la tarjeta en la billetera | `4555 0199 4071 6633` | el teléfono de Patricia |

El resumen de estos tres tokens está en [Cómo funciona un banco, cap. 16](https://aaramirez.github.io/banca/16-pasarelas-de-pago.html). Aquí se abren uno por uno.

## El token de la pasarela: la bóveda que guarda el número por la tienda

Cuando Patricia escribe su tarjeta en el *checkout* de Barro y Telar, la casilla no es de la tienda: es un marco de Pasarela Ejemplo ([cap. 3](https://aaramirez.github.io/pasarelas-de-pago/03-el-checkout.html)). El número viaja del navegador a la pasarela sin pasar por el servidor de Jacinta. La pasarela lo guarda cifrado en su **bóveda** y le devuelve a la tienda un token.

*Diagrama: **La bóveda de la pasarela.** ① El número, el vencimiento y el **CVV2** (*Card Verification Value 2*, el código de seguridad de tres dígitos, que la pasarela no conserva después de autorizar) van del navegador a la bóveda sin tocar la tienda. ② La tienda recibe un token y los cuatro últimos dígitos. ③ Para cobrar de nuevo, manda el token. ④ Solo dentro de la pasarela el token se convierte otra vez en el número, que sigue el camino normal al adquirente. ⑤ y ⑥ La respuesta vuelve.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/07-tokenizacion.html#07-diagrama-1))

Lo que queda en la base de la tienda, para Patricia:

```
cliente:   Patricia Rojas
token:     tok_pe_7QM2XA9K4D
marca:     Visa            (como ejemplo de red)
ultimos4:  4417
vence:     04/32
```

Con esos cuatro últimos dígitos Jacinta puede decirle a una clienta «la que termina en 4417». El número completo no lo tiene, y por eso no lo puede perder.

## El token de la red y el proveedor de servicios de tokens (TSP): un token por comercio y un criptograma por compra

El token de la pasarela protege la base de la tienda, pero el número real sigue viajando hasta el adquirente, la red y el emisor. El **token de red** (*network token*) va más allá: la propia **red de tarjetas** emite un sustituto que viaja en lugar del PAN casi todo el recorrido.

Lo define la especificación **EMV de tokenización de pagos** (*EMV Payment Tokenisation*; **EMV** viene de *Europay, Mastercard, Visa*, las tres marcas que iniciaron la norma), publicada desde 2014 por **EMVCo** (la organización de las redes que mantiene las normas EMV). Sus papeles principales:

| Papel | En inglés | Qué hace | En el caso |
|---|---|---|---|
| **Proveedor de servicios de tokens** | *Token Service Provider*, **TSP** | genera los tokens y guarda la correspondencia con el PAN | la red de tarjetas |
| **Solicitante de tokens** | *Token Requestor* | pide tokens en nombre de un uso concreto y tiene un identificador propio | Pasarela Ejemplo, para Barro y Telar |
| **Emisor** | *issuer* | autoriza que su tarjeta se convierta en token y verifica al titular si hace falta | Banco Ejemplo |

En el mercado, Visa lo ofrece como Visa Token Service y Mastercard como Mastercard Digital Enablement Service (ejemplos públicos).

Un token de red **parece un número de tarjeta**: tiene 16 dígitos, pasa la comprobación de **Luhn** (*Luhn algorithm*, una cuenta con los dígitos que detecta errores de tecleo) y sale de un rango reservado del emisor (en Banco Ejemplo, el `45550198` es el de tokens de comercio electrónico). Así los sistemas que ya entienden tarjetas lo aceptan sin cambios. Pero trae tres límites propios:

- **Vencimiento propio**, que no tiene por qué coincidir con el de la tarjeta.
- **Controles de dominio** (*Token Domain Restriction Controls*): se define dónde vale. El de Patricia solo sirve en compras por internet de Barro y Telar. En otra tienda, o en una caja física, la red lo rechaza.
- **Criptograma** (*token cryptogram*): un dato calculado con una clave que solo tiene quien recibió el token, distinto en cada compra y ligado a sus datos. Si alguien copia el mensaje y lo repite, no sirve.

La especificación agrega el **PAR** (*Payment Account Reference*, referencia de la cuenta de pago), un identificador de 29 caracteres ligado a la cuenta que hay detrás del PAN y de sus tokens. Sirve para que el comercio reconozca que dos pagos vienen de la misma cuenta, por ejemplo para programas de puntos, sin ver el número. No permite cobrar.

### Cómo nace el token de Patricia

El 15 de octubre Patricia se suscribió a la «Caja del mes» ([cap. 5](https://aaramirez.github.io/pasarelas-de-pago/05-pagos-recurrentes.html)). En ese momento Pasarela Ejemplo pidió el token de red:

*Diagrama: **La emisión de un token de red.** El solicitante no lo crea: lo pide. La red pregunta al emisor, que puede aprobar, rechazar o pedir que la titular pruebe quién es (línea punteada). El resultado es un token con su propio vencimiento.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/07-tokenizacion.html#07-diagrama-2))

### Cómo se usa en un cobro

*Diagrama: **El token viaja en lugar del número.** El ejemplo es un cobro que inicia la clienta, por eso lleva criptograma. El proveedor de tokens revisa dos cosas antes de cambiar el token por el PAN: que el comercio y el canal estén permitidos y que el criptograma corresponda. El emisor ve el número real y decide como siempre. La respuesta vuelve con el token, así que la pasarela nunca ve el PAN de este cobro.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/07-tokenizacion.html#07-diagrama-3))

Ese paso ③ se llama **destokenización** (*detokenization*) y ocurre del lado de la red. Cada cobro lleva, además del token, el dato de seguridad que corresponde a quién lo inicia: si paga la clienta, un criptograma nuevo de un solo uso; si cobra la tienda sola (**MIT**, *Merchant-Initiated Transaction*, operación iniciada por el comercio, como la suscripción de diciembre), lo que fije cada red, junto con la referencia al primer cobro. El mensaje de autorización es el de siempre, ISO 8583 ([Cómo funciona un banco, cap. 13](https://aaramirez.github.io/banca/13-iso-8583.html)), con campos para el token y el criptograma.

Para probar qué se lleva un ladrón, roba tú mismo la base.

> **Laboratorio interactivo: Roba la base**
>
> Elige qué guarda la tienda de la tarjeta de Patricia, roba la base de datos y, antes de ver cada resultado, predice si el ladrón lo logra. Prueba también el caso en que se lleva la clave secreta de la tienda, la que permite a su programa llamar a la **API** (*Application Programming Interface*, interfaz de programación) de la pasarela.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/07-tokenizacion.html#07-lab-1

Con el laboratorio hecho, volvamos a dos detalles del token de la pasarela:

- **El token es de la pasarela, no de la tienda.** Si Barro y Telar cambia de pasarela, los tokens no le sirven a la nueva. Las pasarelas suelen ofrecer una **migración de la bóveda** (*vault migration*) entre proveedores certificados, que se pide por escrito y tarda.
- **La clave secreta vale oro.** Quien tenga la clave `pe_live_…` de la tienda puede llamar a la API y crear cobros con los tokens guardados. No obtiene el número, y el dinero cae en la cuenta de Barro y Telar, pero puede cobrar de más o devolver dinero. Si se filtra, se **rota** (*rotate*, se cambia por una nueva) de inmediato.

La pasarela, por su parte, está obligada a proteger esa bóveda como la joya del sistema: ahí sí están los números.

### Práctica (en la terminal): Construye una bóveda y un token de red de juguete

En la carpeta `pasarelas-de-pago` del [cap. 1](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html), con el entorno activado:

```
# Windows (PowerShell)
cd $HOME\pasarelas-de-pago
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/pasarelas-de-pago
source .venv/bin/activate
```

Guarda este programa como `tok07_boveda.py`. Usa solo la biblioteca estándar y números ficticios; no se conecta a nada. El criptograma simulado es un **HMAC** (*Hash-based Message Authentication Code*, código de autenticación de mensajes basado en hash: un sello que solo calcula quien tiene la clave).

```
# Bóveda de pasarela y token de red, simulados. Todos los números son ficticios.
# Simplificación: aquí todo cobro lleva criptograma; en la realidad, en los que inicia
# la tienda sola (MIT) cada red fija qué acompaña al token.
import hashlib, hmac, secrets

PAN = "4555011356984417"          # la crédito de Patricia
NUEVO_PAN = "4555011355260181"    # la que recibe tras el fraude
TOKEN_RED = "4555019822643715"    # token de red para Barro y Telar

def luhn(numero):
    suma = 0
    for i, d in enumerate(reversed(numero)):
        n = int(d)
        if i % 2:
            n = n * 2 - 9 if n > 4 else n * 2
        suma += n
    return suma % 10 == 0

boveda = {}                                 # en la pasarela: token -> número

def token_de_pasarela(pan):
    token = "tok_pe_" + secrets.token_hex(5)
    boveda[token] = pan
    return token

red = {TOKEN_RED: {"pan": PAN, "comercio": "PEJ-SUB-004127",
                   "clave": secrets.token_bytes(32), "contador": 0, "activo": True}}
usados = set()

def criptograma(token, centavos, comercio, contador):
    dato = f"{token}|{centavos}|{comercio}|{contador}".encode()
    return hmac.new(red[token]["clave"], dato, hashlib.sha256).hexdigest()[:16]

def pedir_criptograma(token, centavos, comercio):
    red[token]["contador"] += 1
    n = red[token]["contador"]
    return n, criptograma(token, centavos, comercio, n)

def autorizar(token, centavos, comercio, contador, sello):
    t = red[token]
    if not t["activo"]:
        return "rechazado: token suspendido"
    if comercio != t["comercio"]:
        return "rechazado: el token no vale en este comercio"
    if not hmac.compare_digest(sello, criptograma(token, centavos, comercio, contador)):
        return "rechazado: criptograma no corresponde"
    if (token, contador) in usados:
        return "rechazado: criptograma ya usado"
    usados.add((token, contador))
    return f"aprobado (el emisor ve el PAN ····{t['pan'][-4:]})"

print("Luhn:", luhn(PAN), luhn(NUEVO_PAN), luhn(TOKEN_RED))
tok = token_de_pasarela(PAN)
print("La tienda guarda:", tok, "····" + PAN[-4:])
n, c = pedir_criptograma(TOKEN_RED, 2400, "PEJ-SUB-004127")
print("1. Cobro legítimo:        ", autorizar(TOKEN_RED, 2400, "PEJ-SUB-004127", n, c))
print("2. El mismo, repetido:    ", autorizar(TOKEN_RED, 2400, "PEJ-SUB-004127", n, c))
print("3. Monto cambiado:        ", autorizar(TOKEN_RED, 99900, "PEJ-SUB-004127", n, c))
print("4. En otro comercio:      ", autorizar(TOKEN_RED, 2400, "OTRA-TIENDA", n, c))

print("-- El banco reemplaza la tarjeta --")
red[TOKEN_RED]["pan"] = NUEVO_PAN
n, c = pedir_criptograma(TOKEN_RED, 2400, "PEJ-SUB-004127")
print("5. Mismo token, otro PAN: ", autorizar(TOKEN_RED, 2400, "PEJ-SUB-004127", n, c))
print("La bóveda de la pasarela sigue en ····" + boveda[tok][-4:])

red[TOKEN_RED]["activo"] = False
n, c = pedir_criptograma(TOKEN_RED, 2400, "PEJ-SUB-004127")
print("6. Token suspendido:      ", autorizar(TOKEN_RED, 2400, "PEJ-SUB-004127", n, c))
```

Antes de correrlo, predice cuáles de los seis intentos aprobará el emisor. Luego ejecútalo:

```
python tok07_boveda.py
```

Después, cambia el último dígito de `TOKEN_RED` y mira qué dice Luhn.

**Qué observar:** aprueban el 1 y el 5. El 2 falla porque el criptograma ya se usó, el 3 porque el sello no corresponde al monto y el 4 porque el token no vale fuera de su comercio. Fíjate también en qué número queda en la bóveda y en la red después del reemplazo: lo usarás en el laboratorio de la tarjeta reemplazada, más abajo. Es un modelo simplificado: el juguete pone criptograma a todo cobro (en un MIT real cada red fija qué acompaña al token) y un criptograma real lo calculan normas de las redes con claves protegidas en hardware.

## El token del dispositivo: la tarjeta que se carga en la billetera del teléfono y quién la aprueba

Patricia tiene además su tarjeta en la billetera del teléfono. Al agregarla, la billetera no guarda el plástico: pide a la red un token para **ese aparato**, que [Cómo funciona un banco, cap. 16](https://aaramirez.github.io/banca/16-pasarelas-de-pago.html) llama **DPAN** (*Device Primary Account Number*, número de cuenta del dispositivo). En el caso es `4555 0199 4071 6633` ([cómo se usa en la tienda física](https://aaramirez.github.io/puntos-de-venta/09-billeteras-y-softpos.html)).

*Diagrama: **El alta en la billetera.** La billetera pide, la red pregunta al emisor y el emisor manda: puede aprobar directo, pedir una verificación (un código o la app del banco) o rechazar. Sin ese paso, a un ladrón le bastaría fotografiar una tarjeta ajena para cargarla en su teléfono.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/07-tokenizacion.html#07-diagrama-4))

El token del teléfono se diferencia de los anteriores por dónde vive: en un **elemento seguro** (*secure element*, un chip protegido) o en un entorno protegido del sistema, y cada pago lleva un código generado allí. La documentación pública de Apple, por ejemplo, explica que el número de cuenta del dispositivo se guarda en ese chip, no en sus servidores, y que ni Apple ni el teléfono envían el número real de la tarjeta al comercio.

Lo que aprueba el emisor al dar de alta pesa: si verifica mal, un estafador que consiguió los datos de una tarjeta por engaño puede cargarla en su propio teléfono. La autenticación del titular en la app del banco se ve en [Banca digital, cap. 4](https://aaramirez.github.io/banca-digital/04-autenticacion-fuerte.html).

En las compras en línea, cuando Patricia paga con la billetera en el *checkout*, la tienda recibe un token y un criptograma de una sola compra; guardarlos no permite volver a cobrar.

### Práctica (en el navegador): Lee qué queda y qué no queda en el teléfono

Abre el artículo público de Apple sobre [seguridad y privacidad de Apple Pay](https://support.apple.com/en-us/101554) (en inglés; Apple es un ejemplo del mercado, no necesitas cuenta).

1. Busca dónde se guarda el *Device Account Number*.
2. Busca qué recibe el comercio en una tienda y en una app o sitio web.
3. Busca qué se puede hacer si se pierde el aparato.

**Qué observar:** el número sustituto vive en el chip seguro del aparato y no en los servidores de Apple; el comercio recibe ese número y un código de seguridad por transacción, nunca el número real; y al perder el teléfono se puede suspender o borrar sin anular la tarjeta física.

## El ciclo de vida del token: se suspende, se renueva y sobrevive al cambio de tarjeta

Un token no es para siempre. La especificación habla de su **ciclo de vida** (*lifecycle management*): se activa, se suspende, se actualizan sus datos y se elimina. Lo puede disparar el emisor, el solicitante o la red.

Antes de ver los casos, prueba con el más común: la tarjeta cambia o desaparece y llega el siguiente cobro.

> **Laboratorio interactivo: La tarjeta reemplazada**
>
> Elige qué guardó la tienda, qué le pasa a la tarjeta y si hay actualizador de tarjetas. Predice si el siguiente cobro de 24,00 pasa antes de verlo.
>
> Predice: ¿pasa el siguiente cobro de 24,00 de la «Caja del mes»?
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/07-tokenizacion.html#07-lab-2

*Diagrama: **La vida de un token de red.** Se solicita, queda activo, se puede suspender y reactivar, y termina eliminado. La flecha que vuelve sobre «Activo» es la más útil: cuando el banco cambia la tarjeta, lo que cambia es lo que hay detrás del token, no el token.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/07-tokenizacion.html#07-diagrama-5))

Casos que le pueden pasar a Barro y Telar:

| Qué ocurre | Quién avisa | Efecto en el token |
|---|---|---|
| Patricia pierde el teléfono | ella, al banco o a la billetera | se suspende o elimina el token del dispositivo; la tarjeta sigue |
| El banco sospecha fraude | el emisor | suspende el token mientras investiga |
| Se reemplaza la tarjeta | el emisor | el token sigue; la red lo apunta al número nuevo |
| Se cierra la cuenta | el emisor | el token se elimina |
| Patricia borra su tarjeta guardada en la tienda | la tienda, a la pasarela | se borra el token de la pasarela y se pide eliminar el de red |

El 11 de enero de 2028, cuando Banco Ejemplo bloquee la 4417, y el 12, cuando le dé a Patricia la tarjeta terminada en 0181, el token `4555 0198 2264 3715` seguirá siendo el mismo y la suscripción pasará, como cuenta el [cap. 5](https://aaramirez.github.io/pasarelas-de-pago/05-pagos-recurrentes.html). En cambio, quien guardó el número, o una bóveda que no recibió aviso del cambio, se quedará con una tarjeta muerta.

Ojo: el token de dispositivo no siempre sobrevive solo; según el emisor, el teléfono puede pedir que la titular vuelva a verificar la tarjeta nueva.

## Cifrado punto a punto, en una línea (a fondo en Cómo funciona un banco, cap. 21)

En una caja física, el **cifrado punto a punto** (**P2PE**, *point-to-point encryption*) cifra los datos de la tarjeta en el terminal hasta el lugar donde se descifran; la tokenización reemplaza el dato guardado y son complementarios ([Criptografía bancaria](https://aaramirez.github.io/banca/21-criptografia-bancaria.html)).

## Lo que reduce del alcance de PCI DSS, en una línea (a fondo en el cap. 22)

**PCI DSS** (*Payment Card Industry Data Security Standard*, estándar de seguridad de datos de la industria de tarjetas) se aplica a quien guarda, procesa o transmite el PAN: un sistema que solo tiene tokens y no puede convertirlos de vuelta puede quedar fuera de buena parte del **alcance** (*scope*), pero la bóveda y la destokenización siguen dentro, y la página de pago todavía puede tener obligaciones ([Estándares de seguridad](https://aaramirez.github.io/banca/22-estandares-de-seguridad.html)).

> **En la práctica.** Si tu comercio dice «no guardamos tarjetas», pregunta qué guarda exactamente: ¿un token de la pasarela, de red, o el número «por si acaso» en un correo, una hoja de cálculo o un registro de errores? Los números completos aparecen donde nadie los busca, y ahí es donde se roban.

> **Un caso real.** Una tienda en línea de la región guardaba el número completo de las tarjetas en una columna «para que el cliente no tuviera que escribirlo» y, de paso, dejaba copias en los registros de errores del servidor. Al migrar a tokens de su pasarela descubrió que la limpieza difícil no era la tabla de clientes, sino las copias antiguas en registros y respaldos. La regla de diseño que quedó: el número nunca entra al sistema de la tienda.

**Lo que te llevas:** Un token sirve en un solo lugar para una sola cosa: si se lo roban de ahí, no sirve en ningún otro.

### Pruébate

- **¿Qué diferencia hay entre un número cifrado y un token?**
  Respuesta: El cifrado se revierte con la clave; el token no se calcula a partir del número, y la correspondencia vive en una bóveda aparte.
- **¿Qué se lleva un ladrón que roba la base de una tienda que guarda tokens de pasarela?**
  Respuesta: Tokens, marca y últimos cuatro dígitos. Fuera de esa pasarela y de ese comercio no sirven; el peligro mayor es que se lleve además la clave secreta.
- **¿Quién genera un token de red y quién lo pide?**
  Respuesta: Lo genera el proveedor de servicios de tokens (la red); lo pide un solicitante registrado, como la pasarela en nombre de la tienda, con la aprobación del emisor.
- **¿Para qué sirve el criptograma de cada compra?**
  Respuesta: Para que copiar el mensaje no permita repetirlo: el sello está ligado a esa compra y solo lo calcula quien tiene la clave del token.
- **¿Qué pasa con el token de red si el banco reemplaza la tarjeta?**
  Respuesta: El token sigue igual y la red lo apunta al número nuevo.
- **¿Por qué el emisor interviene al cargar una tarjeta en la billetera?**
  Respuesta: Para verificar que quien la carga es el titular; si no, los datos robados bastarían para usarla desde otro teléfono.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **elemento seguro** (*secure element*) y en qué se diferencia de guardar claves en la memoria normal del teléfono?
   Pista: busca «secure element smartphone».
2. ¿Cómo funciona una **bóveda** de tokens para que ni los administradores puedan leer los números?
   Pista: busca «HSM key management tokenization vault».
3. ¿Qué es un **rango de tokens** y quién reparte esos rangos?
   Pista: mira cómo se asignan los números IIN según ISO/IEC 7812.
4. ¿Qué otras cosas además de las tarjetas se tokenizan (cuentas bancarias, datos personales)?
   Pista: busca «tokenization of bank account numbers» y «data masking».
5. ¿Qué pide hoy tu pasarela para migrar tus tarjetas guardadas a otra?
   Pista: busca «vault migration» en su documentación pública.

### Para saber más

- [EMVCo: tokenización de pagos (inglés)](https://www.emvco.com/emv-technologies/payment-tokenisation/) · norma
- [EMVCo: guía de casos de uso de la tokenización de pagos (inglés, PDF)](https://www.emvco.com/wp-content/uploads/2023/03/EMVCo-Payment-Tokenisation-A-Guide-To-Use-Cases-v2.2.1.pdf) · referencia
- [PCI SSC: guía sobre tokenización y alcance de PCI DSS (inglés, PDF)](https://www.pcisecuritystandards.org/documents/Tokenization_Guidelines_Info_Supplement.pdf) · guía
- [Apple: seguridad y privacidad de Apple Pay (inglés)](https://support.apple.com/en-us/101554) · documentación de ejemplo
- [PCI SSC: cifrado punto a punto (inglés)](https://www.pcisecuritystandards.org/standards/p2pe/) · norma
