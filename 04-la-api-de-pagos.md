---
titulo: "La API de pagos: autorizar, capturar, devolver y avisar"
curso: "Pasarelas de pago"
posicion: "Capítulo 04 de 11"
url: https://aaramirez.github.io/pasarelas-de-pago/04-la-api-de-pagos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La API de pagos: autorizar, capturar, devolver y avisar

*Martes 28 de septiembre de 2027. Faltan tres días para la primera venta de Barro y Telar y Leandro Ugueto quiere estar seguro de una cosa: que cuando alguien toque «Pagar» dos veces, solo se le cobre una. Para eso hay que saber cómo conversa la tienda con la pasarela: qué estados tiene un pago, qué pasa cuando la respuesta se pierde y cómo se entera la tienda de lo que ocurrió después.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/pasarelas-de-pago/04-la-api-de-pagos.html.

Martes 28 de septiembre de 2027. Jacinta Albornoz ya tiene su cuenta de subcomercio en Pasarela Ejemplo y los campos de tarjeta aparecen en la página de pago de [Barro y Telar](https://aaramirez.github.io/pasarelas-de-pago/03-el-checkout.html). Falta lo que no se ve: el programa de la tienda tiene que pedirle a la pasarela que cobre, saber cómo terminó, devolver dinero cuando haga falta y enterarse de lo que pase aunque nadie pregunte. Leandro, el desarrollador que la integra, lo resuelve con una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones): un conjunto de peticiones que un programa le hace a otro por internet, con reglas fijas sobre qué se manda y qué se contesta.

Jacinta pregunta lo que de verdad le importa: «Si la señora se impacienta y toca dos veces, ¿le cobro dos veces?». La respuesta es que no, pero solo si Leandro hace una cosa bien. Este capítulo la explica junto con todo lo que rodea a un cobro.

> **Imagínalo así.** Piensa en el mostrador de una panadería que entrega números. Cada pedido tiene un estado claro: recibido, en el horno, listo, entregado, cancelado. El mozo no adivina en qué va un pan: mira el número. Y si el cliente pide dos veces «el número 37», no se hornea dos veces el pan. La API de pagos es ese mostrador: el número es el identificador del cobro y el estado es la respuesta a «¿en qué va?».

## Los estados de un pago: creado, autorizado, capturado, anulado, devuelto, fallido

Un cobro en Pasarela Ejemplo no es un «sí» o un «no». Es un objeto con identificador (`PE-4B1A01`, por ejemplo) que cambia de **estado** (*status*) a lo largo de su vida. Las órdenes que la tienda puede dar dependen del estado en que esté.

*Diagrama: **La vida de un cobro.** Cada caja es un estado y cada flecha, lo que lo hace cambiar. En un pago de la clienta con tarjeta, el cobro va de `creado` a `requiere_autenticacion` (aunque el 3-D Secure sea sin fricción y ella no vea nada), y de ahí a `autorizado` y `capturado`. Un cobro que lanza la tienda sola ([cap. 5](https://aaramirez.github.io/pasarelas-de-pago/05-pagos-recurrentes.html)) pasa de `creado` a `autorizado` sin autenticación. De ahí se sale con devoluciones. La salida lateral `anulado` solo existe mientras no se capture, y `fallido` es el final de un cobro que no se aprobó.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/04-la-api-de-pagos.html#04-diagrama-1))

| Estado | Qué significa | Qué puede pedir la tienda |
|---|---|---|
| `creado` | la petición existe, todavía no hay respuesta del banco (o se espera un pago en efectivo) | esperar el aviso |
| `requiere_autenticacion` | el cobro está pasando por 3-D Secure, con o sin desafío | esperar o mostrar el desafío ([cap. 8](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html)) |
| `autorizado` | el banco reservó el monto en la tarjeta; el dinero no se movió | capturar o anular |
| `capturado` | la tienda confirmó el cobro y entra a la liquidación | devolver (todo o parte) |
| `devuelto_parcial` | se devolvió una parte | devolver el resto |
| `devuelto` | se devolvió todo | nada |
| `anulado` | se soltó la reserva sin cobrar (o caducó) | nada |
| `fallido` | rechazado o no se pudo completar | crear un cobro nuevo |

Lo que viaja por la API son objetos sencillos, escritos en **JSON** (*JavaScript Object Notation*, texto con pares de nombre y valor). Un pedido de cobro de Barro y Telar en el entorno de pruebas se ve así (las cifras van en **centavos enteros** para que nunca se pierda un decimal):

```
POST https://pasarela.ejemplo.com/v1/cobros
Authorization: Bearer pe_test_sk_…
Idempotency-Key: bt-1001-7c1e
Content-Type: application/json

{"pedido": "BT-1001", "monto": 4200, "moneda": "USD",
 "captura": "manual", "token": "tok_pe_9Kq2…"}
```

Y la respuesta:

```
HTTP/1.1 201 Created

{"id": "PE-4B1A01", "pedido": "BT-1001", "monto": 4200, "moneda": "USD",
 "estado": "autorizado", "capturado": 0, "devuelto": 0,
 "autorizacion": "204417", "tarjeta": {"marca": "visa", "ultimos4": "1111"},
 "caduca": "2027-10-05T16:10:00-04:00"}
```

Tres detalles de ese intercambio:

- **El número de tarjeta no aparece.** La casilla de la tarjeta vive en un marco de la pasarela ([cap. 3](https://aaramirez.github.io/pasarelas-de-pago/03-el-checkout.html)), así que lo que la tienda manda es un **token** (`tok_…`), un sustituto que solo sirve para este comercio.
- **Hay dos claves de acceso.** La **clave publicable** (*publishable key*, `pe_test_pk_…`) va en la página y solo permite crear tokens; la **clave secreta** (*secret key*, `pe_test_sk_…`) vive únicamente en el servidor de la tienda y puede cobrar y devolver. Si la secreta se publica en un repositorio o en el código de la app, hay que revocarla el mismo día.
- **Los errores tienen forma fija.** Un fallo de la petición (no un rechazo del banco) responde con un código **HTTP** (*HyperText Transfer Protocol*, el protocolo de la web) de la familia 4xx o 5xx y un cuerpo como `{"error": {"codigo": "estado-invalido", "mensaje": "…"}, "traceId": "…"}`. El `traceId` es lo que se le dicta al soporte para que encuentre esa petición exacta ([Backend y APIs, cap. 14](https://aaramirez.github.io/backend/14-lineamientos.html)).

Ojo con la diferencia: un **rechazo** (el banco dijo que no) no es un error de la API. La petición salió bien y creó un cobro con `estado: "fallido"` y `"rechazo": "51"`, fondos insuficientes. Confundirlos es un fallo común: el programa reintenta como si fuera una avería y solo consigue otro rechazo.

Cuando Jacinta quiera listar los cobros del mes, la API no le devuelve miles de golpe: entrega **páginas** (*pagination*). `GET /v1/cobros?limite=20&despues=PE-4B1A20` trae los veinte siguientes al último que ya se vio.

## Autorizar y capturar juntos o por separado: la tienda que cobra al despachar

Autorizar es reservar; **capturar** (*capture*) es confirmar que se cobra. Barro y Telar no quiere cobrar lo que todavía no empaquetó, así que pide `"captura": "manual"`: el banco reserva los 42,00 y, al despachar, la tienda ordena la captura. Si vendiera un archivo descargable, pediría `"captura": "automatica"` y todo ocurriría en un solo paso.

*Diagrama: **Cobrar al despachar.** Los números siguen el orden. Los pasos ① a ⑤ ocurren mientras la clienta está en la página; los pasos ⑥ a ⑧, cuando la tienda entrega el paquete al mensajero.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/04-la-api-de-pagos.html#04-diagrama-2))

|  | Juntos (`automatica`) | Por separado (`manual`) |
|---|---|---|
| Cuándo se cobra | en el acto | al despachar |
| Si no hay mercadería | hay que devolver (tarda y puede tener costo) | se anula sin mover dinero |
| Riesgo | la tienda cobra antes de entregar | la autorización **caduca** |
| Útil para | contenido digital, servicios inmediatos | productos físicos, reservas |

La reserva no es eterna. En Pasarela Ejemplo una autorización sin capturar **caduca a los 7 días** y el cobro pasa a `anulado`. Cada red y cada país fijan plazos propios, así que conviene mirar el contrato. También se puede capturar menos de lo autorizado (llegó una pieza de dos), y el resto de la reserva se libera. Capturar más de lo autorizado no se permite.

El motivo de fondo es el de [Banca, cap. 16](https://aaramirez.github.io/banca/16-pasarelas-de-pago.html): «aprobado» no es «en mi cuenta». Autorizar, capturar y liquidar son tres momentos distintos.

## Anulación y devolución: total, parcial y cuánto tarda en verla el cliente

Hay dos maneras de deshacer un cobro, y la diferencia está en si ya se capturó.

- **Anulación** (*void* o *cancel*): antes de capturar. La reserva se suelta y el dinero nunca se movió. La clienta ve desaparecer el movimiento pendiente, en general en pocos días según su banco.
- **Devolución** (*refund*): después de capturar. Se genera un movimiento nuevo en sentido contrario. Puede ser **total** o **parcial**, y puede haber varias parciales mientras la suma no supere lo cobrado.

*Diagrama: **Antes y después de capturar.** A la izquierda, la anulación: la venta no llega a existir. A la derecha, la devolución: la venta existió y el dinero vuelve, con un plazo que depende del banco del cliente.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/04-la-api-de-pagos.html#04-diagrama-5))

Con la API de Barro y Telar, devolver el envío de 4,00 de un pedido de 42,00 es:

```
POST https://pasarela.ejemplo.com/v1/cobros/PE-4B1A01/devoluciones
Authorization: Bearer pe_test_sk_…
Idempotency-Key: bt-1001-dev-1

{"monto": 400}
```

El cobro queda en `devuelto_parcial` con `"devuelto": 400`. Si después se devuelven los 38,00 restantes, queda en `devuelto`.

¿Cuánto tarda la clienta en verlo? La pasarela envía la orden enseguida, pero el crédito lo publica su banco. Stripe, como ejemplo del mercado, indica en su documentación que una devolución a tarjeta se ve aproximadamente **5 a 10 días hábiles** después, y que una devolución hecha muy pronto puede aparecer como si el cargo nunca hubiera existido. También advierte que las comisiones del cobro original no se devuelven: cada pasarela fija lo suyo, y en la conciliación del [cap. 9](https://aaramirez.github.io/pasarelas-de-pago/09-conciliacion.html) se ve cómo aparece.

Devolver no es lo mismo que un **contracargo** (*chargeback*): la devolución la decide la tienda; el contracargo lo inicia el cliente a través de su banco, con plazos y pruebas propios ([Procesadores de tarjetas, cap. 12](https://aaramirez.github.io/procesadores-de-tarjetas/12-contracargos.html)). Una devolución a tiempo suele evitar un contracargo.

Antes de seguir, prueba las órdenes en una consola.

> **Laboratorio interactivo: Consola de la API**
>
> Crea un cobro, autorízalo, captúralo y devuélvelo por partes. Antes de pedir cada orden, piensa si la pasarela la aceptará en el estado actual. Mira el estado, la petición, la respuesta y los avisos que llegan a la tienda. Con las tarjetas que no piden desafío, el paso por `requiere_autenticacion` solo se ve en los avisos.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/04-la-api-de-pagos.html#04-lab-1

## Idempotencia: el clic doble que no debe cobrar dos veces

Este es el problema de Jacinta. La tienda envía el cobro y la respuesta no llega: ¿se cobró o no? Puede haberse perdido la petición (no pasó nada) o la respuesta (ya pasó todo). Desde el lado de la tienda se ven igual: un tiempo de espera agotado. Y la clienta, que ve la rueda girando, vuelve a tocar «Pagar».

En el ensayo del martes, a las 16:10, Leandro toca «Pagar» dos veces en la página de prueba. La tienda puede mandar con cada petición una **clave**, una etiqueta que la acompaña. Antes de leer cómo se resuelve, apuesta.

> **Laboratorio interactivo: El clic doble**
>
> Elige cómo genera la tienda la clave, dónde se corta la conexión y si el segundo envío cambia el monto. Apuesta cuántos cobros quedarán y después ejecuta. Mira cuántas veces se cobra de verdad.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/04-la-api-de-pagos.html#04-lab-2

La solución es la **idempotencia** (*idempotency*): que repetir la misma petición tenga el mismo efecto que hacerla una vez. Para una lectura es natural, pero crear un cobro no lo es: cada `POST` podría crear uno nuevo. La **RFC** (*Request for Comments*, documento con el que se publican las normas de internet) 9110, la norma de HTTP, dice justamente que `POST` no es idempotente. La salida es que la tienda genere, **una sola vez por intención de pago**, una **clave de idempotencia** y la mande en la cabecera `Idempotency-Key`. El grupo HTTPAPI del **IETF** (*Internet Engineering Task Force*, la organización que publica las normas de internet) tiene un borrador sobre esa cabecera, todavía no es una norma.

*Diagrama: **La misma petición dos veces.** Es el ensayo de Leandro, con la clave `bt-1001-7c1e`: la tienda manda el cobro, la respuesta se pierde (cruz naranja) y repite con la **misma** clave y el **mismo** cuerpo. La pasarela reconoce la clave y contesta lo que ya contestó, sin volver a ir al banco.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/04-la-api-de-pagos.html#04-diagrama-3))

Lo que Pasarela Ejemplo hace con cada clave:

- **Primera vez:** ejecuta el cobro y guarda la clave, una huella de la petición y la respuesta. Recuerda las claves durante **24 horas**.
- **Misma clave, misma petición:** devuelve la respuesta guardada. No cobra de nuevo.
- **Misma clave, otro cuerpo:** responde `422` con `clave-reutilizada`, porque seguramente es un error del programa.
- **Misma clave mientras la primera sigue en curso:** responde `409` con `peticion-en-curso`; la tienda espera un momento y pregunta otra vez.

La regla para Leandro tiene dos partes. La clave sale de la **intención**, no del intento: se crea cuando la clienta empieza a pagar el pedido y se conserva en todos los reintentos. Y cada operación que mueve dinero lleva la suya: el cobro, la captura, la devolución. El cómo se guarda del lado del servidor es el tema de [Backend y APIs, cap. 16](https://aaramirez.github.io/backend/16-idempotencia.html).

Nota que la tienda tampoco debe confiar en el botón: deshabilitarlo mientras carga ayuda, pero no protege de una recarga, de un corte de red ni de un reintento automático. La clave sí.

### Práctica (en la terminal): La mini pasarela: estados e idempotencia

Sin cuentas ni internet: una pasarela en memoria con las mismas reglas que acabas de leer. En la carpeta `pasarelas-de-pago` del [cap. 1](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html), activa el entorno:

```
# Windows (PowerShell)
cd $HOME\pasarelas-de-pago
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/pasarelas-de-pago
source .venv/bin/activate
```

Guarda esto como `pp04_cobros.py`:

```
# Una pasarela en miniatura: estados de un cobro e idempotencia (en memoria).
import json, hashlib

ESTADOS = {"autorizado": {"capturar": "capturado", "anular": "anulado"},
           "capturado": {"devolver": "devuelto"},
           "devuelto_parcial": {"devolver": "devuelto"}}
RECHAZOS = {"tok_ok": None, "tok_sin_fondos": "51", "tok_no_aprobar": "05", "tok_vencida": "54"}
cobros, claves = {}, {}

def crear(pedido, centavos, token, clave):
    huella = hashlib.sha256(json.dumps([pedido, centavos, token]).encode()).hexdigest()
    if clave in claves:
        anterior, respuesta = claves[clave]
        if anterior != huella:
            return 422, {"error": {"codigo": "clave-reutilizada"}}
        return 201, respuesta
    codigo = RECHAZOS[token]
    cobro = {"id": f"PE-4B1A{len(cobros) + 1:02d}", "pedido": pedido, "monto": centavos,
             "estado": "fallido" if codigo else "autorizado", "devuelto": 0}
    if codigo:
        cobro["rechazo"] = codigo
    cobros[cobro["id"]] = cobro
    claves[clave] = (huella, dict(cobro))
    return 201, dict(cobro)

def actuar(ident, accion, centavos=None):
    cobro = cobros[ident]
    nuevo = ESTADOS.get(cobro["estado"], {}).get(accion)
    if nuevo is None:
        return 409, {"error": {"codigo": "estado-invalido",
                               "mensaje": f"no se puede {accion} un cobro {cobro['estado']}"}}
    if accion == "devolver":
        resto = cobro["monto"] - cobro["devuelto"]
        centavos = resto if centavos is None else centavos
        if not 0 < centavos <= resto:
            return 422, {"error": {"codigo": "monto-excede", "mensaje": f"quedan {resto} centavos"}}
        cobro["devuelto"] += centavos
        if cobro["devuelto"] < cobro["monto"]:
            nuevo = "devuelto_parcial"
    cobro["estado"] = nuevo
    return 200, dict(cobro)

def mostrar(titulo, respuesta):
    codigo, cuerpo = respuesta
    print(f"{titulo}\n   {codigo} {json.dumps(cuerpo, ensure_ascii=False)}")
    return cuerpo

c = mostrar("1. Cobro de prueba", crear("BT-1001", 4200, "tok_ok", "bt-1001-7c1e"))
mostrar("2. Clic doble (misma clave)", crear("BT-1001", 4200, "tok_ok", "bt-1001-7c1e"))
mostrar("3. Misma clave, otro monto", crear("BT-1001", 4300, "tok_ok", "bt-1001-7c1e"))
mostrar("4. Sin fondos", crear("BT-1002", 4200, "tok_sin_fondos", "bt-1002-aa01"))
mostrar("5. Devolver sin capturar", actuar(c["id"], "devolver", 400))
mostrar("6. Capturar al despachar", actuar(c["id"], "capturar"))
mostrar("7. Devolver el envío", actuar(c["id"], "devolver", 400))
mostrar("8. Devolver de más", actuar(c["id"], "devolver", 4000))
mostrar("9. Devolver el resto", actuar(c["id"], "devolver"))
print("Cobros creados:", len(cobros))
```

```
python pp04_cobros.py
```

1. Antes de correrlo, anota qué código esperas en los pasos 3, 5 y 8.
2. Agrega un paso que anule el cobro `PE-4B1A01` después de capturarlo.

**Qué observar:** el clic doble (paso 2) devuelve el mismo cobro y el contador queda en 2, no en 3; cambiar el monto con la misma clave da `422`; devolver antes de capturar da `409`; y el rechazo del paso 4 no es un error: es un cobro `fallido` con su código.

## Avisos (*webhooks*): la pasarela le cuenta a la tienda lo que pasó, aunque nadie pregunte

La respuesta a la petición no lo cuenta todo. La clienta puede cerrar la pestaña antes de que la página vuelva, el banco puede tardar, un pago en efectivo se completa horas después y un contracargo llega semanas más tarde. Por eso la pasarela llama a la tienda cuando algo cambia: es un **webhook** (aviso que un sistema envía a una dirección del otro cuando ocurre un evento). Barro y Telar registra `https://barroytelar.example/avisos/pasarela`.

Un aviso lleva el tipo de evento, el identificador del cobro y su propio identificador (`evt_…`), y una cabecera `PE-Firma`:

```
POST /avisos/pasarela HTTP/1.1
Host: barroytelar.example
PE-Firma: t=1822164000,v1=c9519e887b4bb42990a583ec2071ebea6fd9b5a9fa54d0ac18e5cee679841aef

{"id":"evt_7a21","tipo":"cobro.autorizado","cobro":"PE-4B1A01","monto":4200}
```

`t` es la hora del envío en segundos desde 1970 (esta marca corresponde a las 16:40 del 28-9-2027) y `v1` es la firma **HMAC-SHA256** (*Hash-based Message Authentication Code*, código de autenticación de mensajes con una función de resumen): un sello que solo puede calcular quien conoce el secreto compartido. Se calcula sobre `t`, un punto y los bytes exactos del cuerpo. (El ejemplo usa el secreto ficticio `secreto-de-ejemplo-no-usar`, el mismo de la práctica.)

*Diagrama: **Reintentos y recepción.** Arriba, los momentos en que la pasarela envía el mismo aviso si no recibe una respuesta 2xx, contados desde el primer envío. Abajo, los cuatro pasos de la tienda, en orden.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/04-la-api-de-pagos.html#04-diagrama-4))

La tienda hace cuatro cosas, en este orden:

1. **Verificar la firma** sobre los bytes crudos del cuerpo y comprobar que la marca de tiempo sea reciente (cinco minutos). Sin esto, cualquiera podría inventarse un «pagado».
2. **Mirar si ya procesó ese `evt_`.** Los avisos pueden llegar repetidos y en desorden.
3. **Anotarlo y responder `200` rápido.** El trabajo pesado (correo, factura, inventario) va después.
4. **Actuar según el estado actual del cobro,** no solo según el evento que llegó: ante la duda, `GET /v1/cobros/PE-4B1A01`.

Si la tienda no confirma, Pasarela Ejemplo reintenta a 1, 5 y 30 minutos y a 2, 6 y 24 horas (6 reintentos). Si todos fallan, marca el aviso como **fallido** y aparece en el panel. Los detalles de la técnica están en [Backend y APIs, cap. 17](https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html).

### Práctica (en la terminal): Un receptor de avisos que no se deja engañar

Este programa levanta una «tienda» en tu computadora (solo en `127.0.0.1`), le manda avisos firmados y prueba los casos difíciles. Usa solo la biblioteca estándar de Python. En la carpeta `pasarelas-de-pago` del [cap. 1](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html), activa el entorno:

```
# Windows (PowerShell)
cd $HOME\pasarelas-de-pago
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/pasarelas-de-pago
source .venv/bin/activate
```

Guarda esto como `pp04_avisos.py`:

```
# Recibe avisos en localhost, comprueba la firma PE-Firma y descarta repetidos.
import hashlib, hmac, json, threading, time, urllib.error, urllib.request
from http.server import BaseHTTPRequestHandler, HTTPServer

SECRETO = b"secreto-de-ejemplo-no-usar"
vistos, intentos = set(), {}

def firmar(marca, cuerpo):
    return hmac.new(SECRETO, f"{marca}.".encode() + cuerpo, hashlib.sha256).hexdigest()

class Tienda(BaseHTTPRequestHandler):
    def do_POST(self):
        cuerpo = self.rfile.read(int(self.headers["Content-Length"]))
        partes = dict(p.split("=", 1) for p in self.headers["PE-Firma"].split(","))
        vigente = abs(time.time() - int(partes["t"])) <= 300
        if not (vigente and hmac.compare_digest(firmar(partes["t"], cuerpo), partes["v1"])):
            return self.responder(400, "firma o marca de tiempo inválida")
        aviso = json.loads(cuerpo)
        intentos[aviso["id"]] = intentos.get(aviso["id"], 0) + 1
        if aviso["id"] == "evt_002" and intentos["evt_002"] == 1:
            return self.responder(503, "la base de datos no responde")
        if aviso["id"] in vistos:
            return self.responder(200, "repetido, ya estaba anotado")
        vistos.add(aviso["id"])
        self.responder(200, f"anotado: {aviso['tipo']} {aviso['cobro']}")

    def responder(self, codigo, texto):
        self.send_response(codigo)
        self.end_headers()
        self.wfile.write(texto.encode())

    def log_message(self, *args):
        pass

def enviar(aviso, puerto, marca=None, alterar=False):
    cuerpo = json.dumps(aviso).encode()
    marca = int(marca or time.time())
    firma = firmar(marca, cuerpo)
    if alterar:
        cuerpo = cuerpo.replace(b"4200", b"4201")
    peticion = urllib.request.Request(f"http://127.0.0.1:{puerto}/avisos/pasarela", data=cuerpo,
                                      headers={"PE-Firma": f"t={marca},v1={firma}"})
    try:
        with urllib.request.urlopen(peticion) as r:
            return r.status, r.read().decode()
    except urllib.error.HTTPError as e:
        return e.code, e.read().decode()

servidor = HTTPServer(("127.0.0.1", 0), Tienda)
puerto = servidor.server_port
threading.Thread(target=servidor.serve_forever, daemon=True).start()

uno = {"id": "evt_001", "tipo": "cobro.autorizado", "cobro": "PE-4B1A01", "monto": 4200}
dos = {"id": "evt_002", "tipo": "cobro.capturado", "cobro": "PE-4B1A01", "monto": 4200}
print("auténtico      ", enviar(uno, puerto))
print("repetido       ", enviar(uno, puerto))
print("alterado       ", enviar(uno, puerto, alterar=True))
print("hora vieja     ", enviar(uno, puerto, marca=time.time() - 3600))
for espera in (0, 1, 2):                 # reintentos con esperas cortas
    time.sleep(espera)
    codigo, texto = enviar(dos, puerto)
    print(f"intento tras {espera} s", (codigo, texto))
    if codigo < 300:
        break
servidor.shutdown()
```

```
python pp04_avisos.py
```

1. Cambia el `3600` de «hora vieja» por `60` y vuelve a correrlo.
2. Comenta las dos líneas que descartan el aviso repetido (`if aviso["id"] in vistos:` y la que sigue) y mira qué pasa.

**Qué observar:** el aviso alterado y el antiguo reciben `400`; el repetido recibe `200` pero no se anota de nuevo; el `evt_002` recibe `503` la primera vez y entra en el reintento. Con 60 segundos, el aviso «viejo» pasa: la ventana de tiempo protege solo de repeticiones antiguas, y para las recientes hace falta la lista de eventos ya vistos.

## Entornos de prueba y tarjetas de prueba

Ninguna tienda prueba con dinero real. La pasarela ofrece un **entorno de pruebas** (*sandbox* o *test mode*): la misma API, con claves `pe_test_…`, sin bancos verdaderos. Al pasar a producción se usan las claves `pe_live_…` y nada más cambia en el código. Cada entorno tiene sus propios pedidos, cobros y avisos, así que el `BT-1001` de prueba no es el `BT-1001` que la clienta comprará el viernes.

Las pasarelas publican **tarjetas de prueba** que provocan resultados a voluntad. Las de Pasarela Ejemplo son ficticias, cumplen la comprobación de Luhn (una cuenta con los dígitos que detecta errores de tecleo) y sirven solo en pruebas, con cualquier vencimiento futuro y cualquier código de seguridad:

| Tarjeta de prueba | Resultado |
|---|---|
| `4444 3333 2222 1111` | aprobada |
| `4444 3333 2222 0519` | rechazada `51`, fondos insuficientes |
| `4444 3333 2222 0055` | rechazada `05`, no aprobar |
| `4444 3333 2222 0543` | rechazada `54`, tarjeta vencida |
| `4444 3333 2222 3224` | pide 3-D Secure con desafío |

Esa tarde Leandro las recorre una por una, comprueba que un rechazo no deje un pedido «pagado», prueba una devolución parcial, hace el clic doble y solo entonces cambia a las claves de producción. El paso a producción tiene su lista corta: claves secretas solo en el servidor, dirección de avisos con HTTPS y secreto distinto, y un pago real de poco monto que se devuelve.

### Práctica (en el navegador): (Opcional) Lo mismo en el entorno de pruebas de una pasarela real

Stripe es un ejemplo del mercado. **Pide crear una cuenta gratuita**; si no quieres registrarte, haz la práctica anterior, que prueba las mismas ideas. Nunca escribas una tarjeta real: el modo de prueba acepta las de su [documentación](https://docs.stripe.com/testing).

1. Entra en el panel en modo de prueba y abre [webhook.site](https://webhook.site) en otra pestaña para obtener una dirección desechable.
2. En el panel, agrega esa dirección como destino de eventos (*webhook*) y elige `payment_intent.succeeded`, `payment_intent.payment_failed`, `charge.succeeded` y `charge.refunded`.
3. Crea un **enlace de pago** (*payment link*) con un producto de 42,00 USD y ábrelo.
4. Paga con `4242 4242 4242 4242` (aprobada), fecha futura y cualquier CVC; después abre el enlace otra vez y prueba con `4000 0000 0000 0002` (rechazada).
5. Sobre el pago aprobado, emite una devolución parcial desde el panel.
6. Vuelve a webhook.site y abre cada aviso recibido.

**Qué observar:** los nombres de los estados que devuelve la API, cuántos avisos llegan por cada acción y la cabecera de firma que trae cada uno. Compáralos con `PE-Firma`: la idea es la misma, el nombre cambia.

## Detrás de la API, en una línea: ISO 8583 hacia el adquirente

Debajo de `POST /v1/cobros`, la pasarela habla con Adquirencia Ejemplo en **ISO 8583**, el formato de mensajes de las transacciones con tarjeta: un pedido `0100` y una respuesta `0110`. La API es la cara amable de esa conversación; el detalle de los campos está en [Procesadores de tarjetas, cap. 6](https://aaramirez.github.io/procesadores-de-tarjetas/06-iso-8583-a-fondo.html).

> **Un caso real.** El grupo de trabajo HTTPAPI del IETF describe la cabecera `Idempotency-Key` en un borrador que recomienda responder `422` cuando una clave se reutiliza con otro contenido y `409` cuando la primera petición todavía está en curso. Varias pasarelas ya aceptaban claves así antes del borrador: es un caso en que la práctica fue delante de la norma.

> **En la práctica.** Si atiendes a comercios, pide siempre el identificador del cobro y el `traceId`, nunca el número de la tarjeta. Si un comercio dice «me cobraron dos veces», pregunta si su programa manda una clave de idempotencia y si reutiliza la misma al reintentar. Si es de tecnología, revisa que la clave secreta no esté en la página ni en la app.

**Lo que te llevas:** Un pago en línea es una máquina de estados: la tienda no adivina, consulta el estado y escucha los avisos.

### Pruébate

- **¿Qué diferencia hay entre anular y devolver?**
  Respuesta: Se anula antes de capturar y el dinero nunca se mueve; se devuelve después de capturar, con un movimiento en sentido contrario.
- **Un cobro responde `201` con `estado: "fallido"` y `rechazo: "51"`. ¿Es un error de la API?**
  Respuesta: No. La petición funcionó; el banco rechazó por fondos insuficientes.
- **La respuesta del cobro se pierde. ¿Qué hace la tienda?**
  Respuesta: Repite la petición con la misma clave de idempotencia, o consulta el estado. No crea una clave nueva.
- **¿Por qué la tienda verifica la firma sobre los bytes crudos?**
  Respuesta: Porque si reconvierte el JSON puede cambiar un espacio u orden y la firma ya no coincide; además sin firma cualquiera puede enviar un aviso falso.
- **¿Qué pasa con una autorización de Pasarela Ejemplo que no se captura?**
  Respuesta: Caduca a los 7 días y el cobro queda anulado.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **UUID** y por qué se usa como clave de idempotencia?
   Pista: busca «UUID versión 4 [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562)».
2. ¿Por qué algunas tiendas aceptan avisos solo desde ciertas direcciones IP, además de comprobar la firma, y qué riesgo tiene confiar solo en eso?
   Pista: busca «webhook IP allowlist».
3. ¿Qué es **TLS** y por qué las direcciones de avisos deben ser `https`?
   Pista: busca «transport layer security».
4. ¿Qué pasa con los avisos si el reloj del servidor de la tienda está atrasado, y cómo se mantiene sincronizado?
   Pista: busca «NTP sincronización de reloj».
5. ¿Cómo se guarda un secreto en un servidor sin escribirlo en el código?
   Pista: busca «variables de entorno gestor de secretos».

### Para saber más

- [RFC 9110: semántica de HTTP (en inglés)](https://www.rfc-editor.org/rfc/rfc9110) · norma
- [IETF: la cabecera Idempotency-Key, borrador (en inglés)](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/) · borrador
- [RFC 2104: HMAC (en inglés)](https://www.rfc-editor.org/rfc/rfc2104) · norma
- [Stripe: peticiones idempotentes (en inglés)](https://docs.stripe.com/api/idempotent_requests) · referencia
- [Stripe: anular y devolver (en inglés)](https://docs.stripe.com/refunds) · referencia
- [Stripe: recibir webhooks (en inglés)](https://docs.stripe.com/webhooks) · referencia
