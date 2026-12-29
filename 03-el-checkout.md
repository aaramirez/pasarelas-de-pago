---
titulo: "El checkout: la página donde se gana o se pierde la venta"
curso: "Pasarelas de pago"
posicion: "Capítulo 03 de 11"
url: https://aaramirez.github.io/pasarelas-de-pago/03-el-checkout.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El checkout: la página donde se gana o se pierde la venta

*Lunes 13 de septiembre de 2027. Leandro arma la página de pago de Barro y Telar. Puede hacerla de varias formas, y cada una cambia lo que ve el cliente y lo que toca la tienda.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/pasarelas-de-pago/03-el-checkout.html.

Lunes 13 de septiembre de 2027. **Leandro Ugueto** se sienta con **Jacinta Albornoz** frente a la computadora. La tienda ya tiene catálogo, carrito y alta como subcomercio de Pasarela Ejemplo. Falta la última pantalla: el **checkout** (la pantalla o las pantallas de pago), donde el cliente escribe su tarjeta y toca «Pagar».

Jacinta quiere que se vea como el resto de la tienda, «con mis colores, sin saltos raros». Leandro le advierte que esa decisión también define cuánto trabajo de seguridad le toca a ella. Las dos cosas están atadas.

## La analogía de la caja del supermercado: si la fila es larga, el cliente deja el carrito

> **Imagínalo así.** En un supermercado, si la caja pide nombre, dirección, teléfono y fecha de nacimiento antes de cobrar, y la fila se alarga, mucha gente deja el carrito. En una tienda en línea pasa lo mismo, pero nadie ve la fila: solo se ve un carrito abandonado.

La **conversión** (*conversion rate*) es la proporción de personas que, habiendo empezado a pagar, terminan. Cada campo, cada paso y cada error que no se entiende la baja. Y la seguridad suele tirar en la otra dirección: pedir más datos y comprobaciones. Un buen *checkout* consigue las dos cosas: pide poco y protege mucho.

La segunda pregunta es qué sistemas ven el número de la tarjeta. Antes de leer las opciones, predícelo.

> **Laboratorio interactivo: Arma el *checkout***
>
> Elige una forma de pedir la tarjeta, marca qué partes de la tienda reciben o pueden leer lo que se escribe en el formulario legítimo y pulsa «Comprobar». Luego mete un script malicioso en la página y mira qué puede hacer con cada opción.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/03-el-checkout.html#03-lab-1

## Página alojada y redirección: la tienda nunca toca la tarjeta

Con la **página alojada** (*hosted payment page*), la tienda crea el cobro y **redirige** al cliente a una página que sirve la pasarela, en su propio dominio. El cliente paga allí y vuelve a la tienda. La tienda no recibe la tarjeta en ningún momento.

*Diagrama: **La redirección.** La tienda pide un cobro, recibe una dirección y manda al cliente a ella. La tarjeta solo viaja entre el navegador y la pasarela. La vuelta a la tienda es para mostrar algo al cliente; el pago se confirma con el aviso de la pasarela.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/03-el-checkout.html#03-diagrama-1))

Ventajas: es la opción más rápida de montar y la que menos carga a la tienda con normas de seguridad. Desventajas: el cliente cambia de dirección y de diseño, y si la página de la pasarela se ve distinta, algunos desconfían. Además, **la vuelta al sitio no prueba nada**: el cliente puede cerrar la pestaña antes de volver o abrir la dirección de «gracias» a mano. El pedido se marca pagado con el aviso firmado (capítulo [4](https://aaramirez.github.io/pasarelas-de-pago/04-la-api-de-pagos.html)).

## Campos incrustados (*iframes*) y SDK móvil: el diseño de la tienda con los datos en la pasarela

Un **iframe** (*inline frame*, marco incrustado) es una ventana dentro de una página que carga otra página, de otro dominio. Con **campos incrustados** (*hosted fields*), la tienda dibuja su página, pero las casillas del número, el vencimiento y el código viven en un marco servido por la pasarela.

> **Imagínalo así.** Es una ventanilla en el mostrador de la tienda que en realidad pertenece al banco: el cliente la ve como parte del local, pero el dependiente no puede meter la mano.

El navegador protege el marco con la **política del mismo origen** (*same-origin policy*): el código de una página no puede leer lo que hay dentro de un marco de otro dominio. Cuando el cliente termina, el marco le entrega a la tienda un **token** (un sustituto del número, que en el capítulo [7](https://aaramirez.github.io/pasarelas-de-pago/07-tokenizacion.html) se explica a fondo), no la tarjeta.

*Diagrama: **Campos incrustados.** La página es de la tienda, el marco es de la pasarela. La tarjeta va del marco a la pasarela y lo único que vuelve a la tienda es un token.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/03-el-checkout.html#03-diagrama-2))

Pero el marco no lo resuelve todo. Un atacante que consiga meter un **script** (programa que corre en la página) en el sitio de la tienda no puede leer el marco, pero sí puede **taparlo con un formulario falso** idéntico y copiar lo que el cliente escriba (*e-skimming*, robo de datos en la página). La forma de reducir ese riesgo es controlar qué scripts corren, con una **política de seguridad de contenido** (**CSP**, *Content Security Policy*): una cabecera que le dice al navegador desde qué dominios puede cargar programas y marcos.

| Directiva de la CSP | Qué permite | Para qué sirve aquí |
|---|---|---|
| `script-src` | de qué sitios se cargan programas | que solo corran los de la tienda y los aprobados |
| `connect-src` | a dónde pueden enviar datos los programas de la página (por ejemplo con `fetch`) | que un programa ajeno no mande la tarjeta a otro servidor (`form-action` no lo frena) |
| `frame-src` | qué marcos puede abrir la página | que el marco de pago solo venga de la pasarela |
| `form-action` | a dónde puede enviarse un formulario | que un formulario falso no envíe a otro sitio |
| `frame-ancestors` | quién puede meter esta página en un marco (la pone la pasarela) | que nadie más incruste los campos |

La inyección de programas en páginas web se trata en [Seguridad informática, cap. 7](https://aaramirez.github.io/seguridad-informatica/07-inyeccion-y-web.html).

En el teléfono hay una opción paralela: el **SDK móvil** (*Software Development Kit*, paquete de desarrollo), una biblioteca de la pasarela que la app de la tienda incluye y que dibuja las casillas y manda la tarjeta, de modo que el código de la app no necesita tocarla (no hay un aislamiento como el del marco: una app maliciosa o mal hecha podría capturarla). Barro y Telar no tiene app: en el teléfono usa **la misma página web** con los mismos campos incrustados.

## API directa: control total y alcance completo

Con la **API directa**, la tienda construye todo el formulario, recibe el número y lo manda desde su servidor a la pasarela por la **API** (*Application Programming Interface*, interfaz de programación de aplicaciones). El diseño es libre y no hay marcos.

*Diagrama: **API directa.** La tarjeta pasa por el navegador y por el servidor de la tienda antes de llegar a la pasarela. Cada punto que la toca (servidor, registros, copias de respaldo) tiene que cumplir las normas completas.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/03-el-checkout.html#03-diagrama-3))

El problema es lo que toca el número: el servidor, la memoria, los **registros** (*logs*, las anotaciones que el programa escribe) si alguien imprime el pedido entero, las copias de respaldo y cualquier programa que corra en la página. Hay una variante intermedia, el **envío directo** (*direct post*): el formulario es de la tienda, pero el navegador envía los datos a la pasarela sin pasar por el servidor. Alivia al servidor, pero quien controle la página puede copiar la tarjeta. Para una tienda como Barro y Telar, la API directa sería un costo sin beneficio.

## El alcance de PCI de cada opción, en una línea (los cuestionarios están en Cómo funciona un banco, cap. 22)

**PCI DSS** (*Payment Card Industry Data Security Standard*, estándar de seguridad de datos de la industria de tarjetas) se aplica a todo lo que guarde, procese o transmita datos de tarjeta; muchos comercios se validan con un **SAQ** (*Self-Assessment Questionnaire*, cuestionario de autoevaluación). En una línea por opción:

| Opción | SAQ habitual | Qué toca la tienda |
|---|---|---|
| Página alojada con redirección | SAQ A | nada de la tarjeta |
| Campos incrustados (*iframe*) | SAQ A, si la tienda confirma que su sitio no es susceptible a ataques de scripts | la página que envuelve el marco |
| Envío directo desde el navegador | SAQ A-EP | la página que construye el formulario |
| API directa por el servidor | SAQ D | servidor, registros y redes |

El cambio más reciente: PCI DSS 4.0.1 exige desde el 31 de marzo de 2025 inventariar y autorizar los scripts de las páginas de pago y detectar cambios en ellas (requisitos 6.4.3 y 11.6.1). En enero de 2025 el consejo que mantiene la norma quitó esos requisitos del SAQ A y añadió, a cambio, un criterio de elegibilidad: el comercio debe confirmar que su sitio no es susceptible a ataques de scripts. Según la [aclaración del consejo](https://blog.pcisecuritystandards.org/faq-clarifies-new-saq-a-eligibility-criteria-for-e-commerce-merchants), ese criterio se aplica a las páginas con un marco incrustado y no a las que redirigen. El comercio puede cumplirlo con controles como los de esos requisitos o pidiendo confirmación a su proveedor. **Quien confirma qué cuestionario corresponde es el adquirente** (o el facilitador); el detalle está en [Cómo funciona un banco, cap. 22](https://aaramirez.github.io/banca/22-estandares-de-seguridad.html).

Leandro elige **campos incrustados**: Jacinta conserva su diseño, la tarjeta no pasa por su tienda y el cuestionario es el SAQ A, a cambio de cuidar sus scripts.

*Diagrama: **Cuánto de la tienda queda dentro del alcance.** Cada fila muestra qué partes del sistema de la tienda tocan los datos de tarjeta o pueden afectar su seguridad. Más verde es menos trabajo.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/03-el-checkout.html#03-diagrama-4))

## Diseño que convierte: campos, mensajes de error, autocompletado y pagar con un toque

Lo que ayuda a que el cliente termine no es un secreto:

- **Pedir solo lo necesario.** Para cobrar con tarjeta hacen falta número, vencimiento, código y, a veces, nombre. El resto, fuera o marcado como opcional.
- **No obligar a crear una cuenta.** Se puede ofrecer después de pagar.
- **Mostrar el total con el envío desde el principio.** El costo sorpresa al final es un clásico motivo de abandono.
- **Autocompletado** (*autocomplete*). El navegador rellena la tarjeta si el formulario declara qué es cada campo con los valores del estándar HTML: `cc-name`, `cc-number`, `cc-exp` y `cc-csc`. Además `inputmode="numeric"` abre el teclado de números en el teléfono.
- **Mensajes de error claros**, junto al campo: «El vencimiento es 04/32, no 13/32» sirve; «Error 400» no.
- **Pagar con un toque:** una billetera o una tarjeta ya guardada quita casi todos los campos. Hay además una interfaz del navegador para esto, la **Payment Request API**. Las billeteras se tratan en el capítulo [6](https://aaramirez.github.io/pasarelas-de-pago/06-otros-medios-de-pago.html).

*Diagrama: **Dos versiones de la misma pantalla.** A la izquierda, una con campos de más, cuenta obligatoria y error confuso; a la derecha, la de Barro y Telar, con lo mínimo y el total visible.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/03-el-checkout.html#03-diagrama-5))

> **Laboratorio interactivo: El carrito abandonado**
>
> Agrega y quita campos, pasos y mensajes de error, y mira cuántos de 1 000 clientes simulados terminan de pagar. ¿Puedes pasar de 700 sin ofrecer pago con un toque? El modelo es inventado: sirve para comparar, no para predecir tu tienda.
>
> Modelo inventado: cada obstáculo quita una proporción de los clientes que quedan (envío sorpresa 15 %, cuenta obligatoria 12 %, cada campo de más 1,5 %, cada pantalla extra 3 %, redirección 4 %). Uno de cada cinco se equivoca al escribir (uno de cada diez con autocompletado; la mitad de eso con un toque) y abandona el 50 % con error confuso o el 15 % con error claro. Con un toque, los campos de más pesan la mitad. Uno de cada cuatro se va por otras razones.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/03-el-checkout.html#03-lab-2

### Práctica (en la terminal): Levanta una tienda y una pasarela en tu computadora y mira qué ve cada una

Este programa crea una tienda en el puerto 8000 y una «pasarela» en el 8001, que para el navegador es **otro origen**. Solo acepta la tarjeta de prueba `4444 3333 2222 1111`, que es ficticia: **nunca escribas una real**. En la carpeta `pasarelas-de-pago` del [cap. 1](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html), activa el entorno:

```
# Windows (PowerShell)
cd $HOME\pasarelas-de-pago
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/pasarelas-de-pago
source .venv/bin/activate
```

Guarda este programa como `cap03_checkout.py`.

```
# Tienda (puerto 8000) y pasarela (puerto 8001) simuladas. Solo en tu computadora.
import secrets
import threading
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import parse_qs, urlsplit

TIENDA = "http://127.0.0.1:8000"
PASARELA = "http://127.0.0.1:8001"
PRUEBA = "4444333322221111"            # único número que se acepta
CSP = ("default-src 'self'; script-src 'self' 'unsafe-inline'; "
       f"style-src 'unsafe-inline'; frame-src {PASARELA}; "
       f"form-action 'self' {PASARELA}")

CAMPOS = """<form method="post" action="{accion}">
Número <input name="numero" autocomplete="cc-number" inputmode="numeric" value="{prueba}"><br>
Vence <input name="vence" autocomplete="cc-exp" value="04/32" size="5">
CVC <input name="cvc" autocomplete="cc-csc" value="123" size="3"><br>
<input type="hidden" name="volver" value="{volver}">
<button>Pagar 42,00</button></form>"""

INCRUSTADA = """<h1>Barro y Telar: campos incrustados</h1>
<iframe id="pp" src="{p}/campos" width="420" height="180"></iframe>
<p><button onclick="leer()">La tienda intenta leer el número</button></p>
<pre id="log"></pre>
<script src="{p}/otro.js"></script>
<script>
const log = t => document.getElementById('log').textContent += t + "\\n";
function leer() {{
  try {{ log(document.getElementById('pp').contentWindow.document.body.innerHTML); }}
  catch (e) {{ log('El navegador lo impide: ' + e.name); }}
}}
window.addEventListener('message', m => {{
  if (m.origin === '{p}') log('La pasarela envió solo este token: ' + m.data);
}});
</script>"""

class Base(BaseHTTPRequestHandler):
    def responder(self, cuerpo, estado=200, extra=None):
        datos = ("<!doctype html><meta charset='utf-8'><title>prueba</title>"
                 + cuerpo).encode()
        self.send_response(estado)
        self.send_header("Content-Type", "text/html; charset=utf-8")
        for k, v in (extra or {}).items():
            self.send_header(k, v)
        self.send_header("Content-Length", str(len(datos)))
        self.end_headers()
        self.wfile.write(datos)

    def formulario(self):
        n = int(self.headers.get("Content-Length", 0))
        return {k: v[0] for k, v in parse_qs(self.rfile.read(n).decode()).items()}

    def log_message(self, formato, *args):
        print(f"  [{self.server.server_port}] {formato % args}")

class Tienda(Base):
    def do_GET(self):
        ruta = urlsplit(self.path).path
        csp = {"Content-Security-Policy": CSP}
        if ruta == "/":
            self.responder(
                "<h1>Barro y Telar</h1><p>Collar: 42,00 con envío</p><ul>"
                f"<li><a href='{PASARELA}/pagina'>Página alojada</a>"
                "<li><a href='/incrustado'>Campos incrustados</a>"
                "<li><a href='/directa'>API directa</a></ul>", extra=csp)
        elif ruta == "/incrustado":
            self.responder(INCRUSTADA.format(p=PASARELA), extra=csp)
        elif ruta == "/directa":
            self.responder("<h1>API directa</h1>" + CAMPOS.format(
                accion="/cobrar", prueba=PRUEBA, volver=""), extra=csp)
        elif ruta == "/gracias":
            self.responder("<h1>Gracias</h1><p>Pero el pedido se confirma con el "
                           "aviso de la pasarela, no con esta página.</p>", extra=csp)
        else:
            self.responder("No existe", 404)

    def do_POST(self):
        f = self.formulario()
        if f.get("numero", "").replace(" ", "") != PRUEBA:
            return self.responder("Usa solo la tarjeta de prueba.", 400)
        print(f"  !! EL SERVIDOR DE LA TIENDA recibió el número completo: {f['numero']}")
        self.responder("<h1>API directa</h1><p>Tu servidor vio el número completo: "
                       "mira la terminal.</p>")

class Pasarela(Base):
    def do_GET(self):
        ruta = urlsplit(self.path).path
        if ruta == "/pagina":
            self.responder("<h1>Pasarela Ejemplo (simulada)</h1>" + CAMPOS.format(
                accion="/pagar", prueba=PRUEBA, volver=TIENDA + "/gracias"))
        elif ruta == "/campos":
            self.responder(CAMPOS.format(accion="/pagar", prueba=PRUEBA, volver=""),
                           extra={"Content-Security-Policy":
                                  f"frame-ancestors {TIENDA}"})
        elif ruta == "/otro.js":
            self.responder("alert('script de otro sitio')")
        else:
            self.responder("No existe", 404)

    def do_POST(self):
        f = self.formulario()
        if f.get("numero", "").replace(" ", "") != PRUEBA:
            return self.responder("Usa solo la tarjeta de prueba.", 400)
        token = "tok_" + secrets.token_hex(6)
        print(f"  pasarela: número ····{PRUEBA[-4:]} guardado, devuelvo {token}")
        if f.get("volver"):
            return self.responder("", 303, {"Location": f["volver"]})
        self.responder("<p>Listo.</p><script>parent.postMessage('" + token
                       + "', '" + TIENDA + "')</script>")

if __name__ == "__main__":
    for puerto, clase in ((8000, Tienda), (8001, Pasarela)):
        servidor = ThreadingHTTPServer(("127.0.0.1", puerto), clase)
        threading.Thread(target=servidor.serve_forever, daemon=True).start()
    print(f"Tienda en {TIENDA}  ·  Ctrl+C para detener")
    try:
        threading.Event().wait()
    except KeyboardInterrupt:
        print("Detenido")
```

Ejecútalo y abre `http://127.0.0.1:8000` en el navegador:

```
python cap03_checkout.py
```

1. Abre **Página alojada**, mira la barra de direcciones (cambia al puerto 8001) y pulsa «Pagar». Vuelves a la tienda.
2. Abre **Campos incrustados**, pulsa «La tienda intenta leer el número» y después paga dentro del marco.
3. Abre **API directa**, paga y mira la terminal.
4. Detén el programa con `Ctrl+C`.

**Qué observar:** en la redirección el número nunca llega a la tienda. En el marco, el navegador impide leerlo (`SecurityError`) y la tienda solo recibe un token. En la API directa la terminal imprime el número completo: eso es lo que pone a ese servidor bajo las normas completas. El programa es de juguete: sin cifrado (**HTTPS**, *HTTP Secure*, la versión cifrada del protocolo de la web), no lo pongas en internet.

### Práctica (en el navegador): Mira con las herramientas del navegador lo que la página carga

Con el programa anterior corriendo, abre las herramientas de desarrollo con `F12`.

1. En la pestaña **Red** (*Network*), recarga **Campos incrustados** y haz clic en la primera petición. Busca la cabecera `Content-Security-Policy`.
2. En la pestaña **Consola** (*Console*), busca el mensaje que dice que un script fue bloqueado.
3. En la pestaña **Elementos** (*Elements*), despliega el `iframe` y comprueba de qué dirección viene.

**Qué observar:** la página intenta cargar un script desde la «pasarela» que la política no permite, y el navegador lo bloquea con un aviso en la consola. Es la defensa que reduce el riesgo de un script ajeno; no sustituye revisar qué scripts autorizas.

## Enlaces de pago y cobros por redes sociales: vender sin tienda

Jacinta también vende por mensajes en redes sociales. Para eso no necesita *checkout* propio: genera en el panel de la pasarela un **enlace de pago** (*payment link*), una dirección que abre una página alojada con el monto y el producto ya puestos, y lo manda por mensaje o lo convierte en un código **QR** (*Quick Response*, el cuadrado que se lee con la cámara del teléfono).

*Diagrama: **Vender sin tienda.** La vendedora crea el enlace, lo envía, el cliente paga en la página de la pasarela y el aviso llega a la vendedora. El enlace no necesita ni sitio web ni código.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/03-el-checkout.html#03-diagrama-6))

Ojo con dos cosas. La primera: un enlace de pago lo puede copiar cualquiera; ponle vencimiento y un solo uso cuando puedas. La segunda: los estafadores mandan enlaces que imitan a las pasarelas, así que conviene que el cliente reconozca el dominio. Y el fraude y los reclamos siguen existiendo: una venta por mensaje es, otra vez, una venta sin tarjeta presente.

> **En la práctica.** Si un comercio pregunta qué opción elegir, pregúntale quién va a mantener la página y cuántas veces cambia. Quien no tiene a nadie que cuide el código suele estar mejor con una página alojada o un enlace; quien quiere su diseño y puede revisar sus scripts, con campos incrustados. Y pide revisar la página de pago cuando agreguen un píxel de publicidad o un chat: cada script nuevo cuenta.

> **Un caso real.** En una tienda de la región, el equipo de publicidad agregó un programa de analítica en todas las páginas, incluida la de pago, sin avisar a nadie. No pasó nada grave, pero la revisión de seguridad lo encontró porque el equipo llevaba un inventario de scripts. Desde entonces, la página de pago tiene su propia política con una lista corta de dominios autorizados.

**Lo que te llevas:** El mejor *checkout* es el que pide menos y toca menos: menos campos para el cliente y menos datos de tarjeta para la tienda.

### Pruébate

- **¿Por qué un campo dentro de un marco de la pasarela no puede ser leído por el código de la tienda?**
  Respuesta: Por la política del mismo origen del navegador: el marco viene de otro dominio.
- **¿Basta con usar un *iframe* para estar libre de todo riesgo de robo de tarjetas?**
  Respuesta: No: un script malicioso en la página puede tapar el marco con un formulario falso; por eso hay que controlar los scripts.
- **¿Qué SAQ suele corresponder a una API directa que pasa por el servidor de la tienda?**
  Respuesta: SAQ D, porque el servidor procesa y transmite datos de tarjeta.
- **¿Por qué la página de «gracias» no sirve para marcar un pedido como pagado?**
  Respuesta: El cliente puede no volver o abrirla a mano; el pago se confirma con el aviso firmado de la pasarela.
- **¿Para qué sirve declarar `cc-number` en un campo?**
  Respuesta: Para que el navegador reconozca el campo y ofrezca autocompletarlo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la integridad de subrecursos (SRI) y cómo ayuda con scripts de terceros?
   Pista: busca «Subresource Integrity».
2. ¿Qué problema resuelve el atributo `sandbox` de un `iframe`?
   Pista: mira la documentación de MDN sobre `iframe`.
3. ¿Cómo deben diseñarse los formularios para lectores de pantalla?
   Pista: busca «WCAG formularios etiquetas».
4. ¿Qué controla la cabecera `Permissions-Policy` sobre las funciones de pago de un marco?
   Pista: busca «Permissions-Policy payment».
5. ¿Qué datos del navegador reúne la pasarela para 3-D Secure?
   Pista: busca «EMV 3DS browser data» (el capítulo 8 lo retoma).

### Para saber más

- [PCI SSC: aclaración sobre el SAQ A y las tiendas en línea (inglés)](https://blog.pcisecuritystandards.org/faq-clarifies-new-saq-a-eligibility-criteria-for-e-commerce-merchants) · lectura
- [MDN: política del mismo origen (inglés)](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy) · referencia
- [MDN: política de seguridad de contenido (inglés)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP) · guía
- [web.dev: buenas prácticas de formularios de pago (inglés)](https://web.dev/articles/payment-and-address-form-best-practices) · guía
- [W3C: Payment Request API (inglés)](https://www.w3.org/TR/payment-request/) · norma
- [WHATWG: valores de autocompletar (inglés)](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html) · norma
