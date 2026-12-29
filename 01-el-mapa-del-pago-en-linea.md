---
titulo: "El mapa: una compra sin tarjeta presente"
curso: "Pasarelas de pago"
posicion: "Capítulo 01 de 11"
url: https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El mapa: una compra sin tarjeta presente

*Viernes, 21:40. Patricia compra un collar en una tienda de artesanías y nadie toca su tarjeta. En unos segundos se ponen de acuerdo la tienda, la pasarela, el banco de la tienda, la red de tarjetas y el banco de Patricia.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html.

Viernes 1 de octubre de 2027, 21:40. **Patricia Rojas** está en su sala, con el teléfono en la mano. En **Barro y Telar**, una tienda en línea de artesanías, encontró un collar de semillas y cerámica: **38,00** dólares, más **4,00** de envío. Total, **42,00**. Toca «Pagar», escribe los datos de su tarjeta de crédito terminada en **4417** y a los pocos segundos lee «Pago aprobado. Pedido confirmado».

Al otro lado de la ciudad, **Jacinta Albornoz**, ceramista y dueña de la tienda, ve entrar el pedido `BT-1001` en su panel. Es su **primera venta**. Junto al pedido aparece un estado, `autorizado`, y un identificador, `PE-9C2D10`. Jacinta no vio la tarjeta, no la tocó y no la va a ver. Aun así, el lunes va a despachar el collar confiando en que el dinero llegará.

¿En qué se apoya esa confianza? Este capítulo presenta a todos los que intervinieron y explica por qué cobrar así es distinto de cobrar en el mostrador.

## La analogía del pedido por teléfono: el vendedor nunca ve la tarjeta

> **Imagínalo así.** Imagina una panadería que acepta pedidos por teléfono. Un cliente llama, pide una torta y dicta los dieciséis números de su tarjeta. La panadera no puede comprobar nada: no sabe si quien llama es el dueño, si la tarjeta es robada o si mañana el cliente dirá «yo no pedí nada». Lo único que tiene es un papel con números que cualquiera pudo haber copiado.
>
> Ahora imagina que, antes de aceptar el pedido, la panadera puede hacer tres cosas: preguntar al banco del cliente si la tarjeta sirve, pedirle que confirme desde su teléfono que es él, y guardar la tarjeta de tal manera que el papel con los números nunca exista. Eso es, en esencia, lo que hace una pasarela de pagos.

El pedido por teléfono es el antepasado directo de la compra en línea. En la jerga de las tarjetas se conoce como **MOTO** (*Mail Order / Telephone Order*, pedido por correo o por teléfono), y tanto el MOTO como internet comparten la misma marca: **tarjeta no presente** (*card not present*, **CNP**). La diferencia es de escala. Un estafador con un teléfono prueba unas pocas tarjetas en una tarde; con un programa, miles en media hora (lo verás en el capítulo [8](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html)).

La analogía se rompe en un punto: por teléfono hay una persona que puede notar algo raro en la voz. Una tienda en línea no oye a nadie. Todo lo que sabe de quien compra son datos.

## La compra en línea en una sección (el panorama está en Cómo funciona un banco, cap. 16)

El panorama completo, con las tres formas de pedir la tarjeta, los tokens, 3-D Secure y la conciliación de un comercio, está en [Cómo funciona un banco, cap. 16](https://aaramirez.github.io/banca/16-pasarelas-de-pago.html). Este curso lo abre pieza por pieza. Aquí va lo mínimo.

Una compra en línea resuelve **dos problemas** que en el mostrador resuelve el aparato:

| Problema | En el mostrador | En línea |
|---|---|---|
| ¿La tarjeta es auténtica? | el chip firma la compra con una clave que no se puede copiar | solo hay números; se compensa con **tokens** (*token*, un sustituto del número de la tarjeta que no sirve fuera de su contexto) y reglas de riesgo |
| ¿Quien paga es el dueño? | el **PIN** (*Personal Identification Number*, clave secreta), la huella del teléfono o la firma | se pregunta al banco del cliente con 3-D Secure |

La **pasarela de pagos** (*payment gateway*) es el programa, operado por una empresa, que se pone entre la tienda y el sistema bancario: pide la tarjeta, la protege, pregunta al banco y devuelve la respuesta. La de este curso se llama **Pasarela Ejemplo**, y es ficticia.

## Comercio, pasarela, adquirente, red y emisor: el recorrido de una compra

Cinco actores, cada uno con un trabajo que ningún otro hace.

| Actor | En inglés | Qué hace | En la primera venta |
|---|---|---|---|
| **Comercio** | *merchant* | vende, despacha y responde ante el cliente | Barro y Telar |
| **Pasarela** | *payment gateway* | recibe los datos del pago, los protege y los lleva a quien decide | Pasarela Ejemplo |
| **Adquirente** | *acquirer* | tiene el contrato con la red por el comercio (o por su facilitador) y recibe el dinero de las ventas | Adquirencia Ejemplo |
| **Red de tarjetas** | *card network* | conecta a todos los adquirentes con todos los emisores y fija las reglas | una red internacional |
| **Emisor** | *issuer* | entregó la tarjeta, decide si aprueba y le cobra al cliente | Banco Ejemplo, con Procesadora Ejemplo |

En Barro y Telar, que es un **subcomercio** (*sponsored merchant*, comercio dado de alta bajo el contrato de otro), Pasarela Ejemplo tiene ese contrato con Adquirencia Ejemplo y le abona a la tienda ([cap. 2](https://aaramirez.github.io/pasarelas-de-pago/02-pasarela-psp-y-agregador.html)).

Dos nombres más aparecen en los contratos. El **procesador** (*processor*) es quien mueve los mensajes y lleva los registros por cuenta de un banco; en el caso, **Procesadora Ejemplo** lo hace para Banco Ejemplo. Y el **titular** (*cardholder*) es la persona dueña de la tarjeta: Patricia.

*Diagrama: **Quién rodea a la primera venta.** Arriba, la tienda y su clienta; en el medio, la pasarela y el adquirente, del lado del comercio; abajo, la red y el emisor. A la derecha, lo que hacen el adquirente, la red y el emisor. La flecha continua va hacia el banco; la punteada vuelve.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html#01-diagrama-1))

Fíjate en que hay **dos lados**. Del lado del comercio están la tienda, la pasarela y el adquirente. Del lado del cliente están el emisor y su procesador. La red es el puente. Por eso se habla del modelo de **cuatro partes** (titular, comercio, emisor y adquirente) con la red en el centro; los detalles están en [Cómo funciona un banco, cap. 12](https://aaramirez.github.io/banca/12-tarjetas-y-redes.html).

El camino exacto de Patricia, de principio a fin, es este:

1. Su navegador carga los campos de la tarjeta, que sirve Pasarela Ejemplo y no la tienda. Patricia la escribe, el número viaja directo a la pasarela y vuelve un token; con él, la tienda crea el pedido y pide el cobro.
2. El **servidor 3DS** (*3DS Server*) de Pasarela Ejemplo pregunta al **directorio** (*Directory Server*) de la red quién atiende esa tarjeta.
3. El directorio entrega la consulta al **ACS** (*Access Control Server*, servidor de control de acceso) del emisor, que aquí opera Procesadora Ejemplo. El ACS responde que Patricia es quien dice ser, sin molestarla.
4. Pasarela Ejemplo pide la **autorización** a Adquirencia Ejemplo, que la manda por la red hasta Procesadora Ejemplo y el sistema de Banco Ejemplo, en un mensaje **ISO 8583** `0100` (el idioma de las transacciones con tarjeta, que se explica en [Cómo funciona un banco, cap. 13](https://aaramirez.github.io/banca/13-iso-8583.html)).
5. El emisor aprueba con el código `00` y la autorización `615093`, en un `0110`. La respuesta baja por el mismo camino.
6. Pasarela Ejemplo avisa a la tienda con un **webhook** (aviso que la pasarela envía al servidor del comercio) y la tienda marca el pedido como confirmado.

3-D Secure (3DS) es la consulta que hace el emisor para saber si quien compra es el dueño: el capítulo [8](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html) la abre mensaje por mensaje.

*Diagrama: **La primera venta, salto a salto.** Las columnas son los participantes y el tiempo baja. Las flechas continuas son preguntas y las punteadas, respuestas. Los números 1 a 6 son los pasos de la lista de arriba; un paso puede tener varias flechas. Todo ocurre en pocos segundos.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html#01-diagrama-2))

> **Laboratorio interactivo: Sigue la compra**
>
> La tienda vende un collar. Avanza salto por salto desde el botón «Pagar» hasta el emisor y de vuelta, mira qué datos conoce cada uno y qué muestra el panel de Jacinta en cada momento. Antes de la respuesta del banco, prueba a cambiarla por un rechazo.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html#01-lab-1

## Tarjeta no presente: por qué es más riesgosa y quién paga el fraude

En una compra con **tarjeta presente** (**CP**, *card present*), el **chip** genera un código único para esa compra (un **criptograma**, *cryptogram*) y el PIN o la huella demuestran que la persona tiene algo más que el plástico. En una compra con **tarjeta no presente** (CNP) solo viajan datos que se pueden leer y copiar:

- el **PAN** (*Primary Account Number*, número principal de la cuenta, los 16 dígitos);
- la fecha de vencimiento;
- el nombre del titular;
- el **código de seguridad** del reverso (**CVV2** o **CVC2**, *Card Verification Value*, valor de verificación), que la norma de seguridad de las tarjetas prohíbe guardar después de autorizar.

Si alguien roba esos datos, puede usarlos sin tener la tarjeta. Por eso el fraude se concentra en las compras remotas: se hace a distancia, de forma masiva y sin mostrar la cara.

*Diagrama: **Lo que prueba cada compra.** A la izquierda, la compra en el mostrador; a la derecha, en línea. Las casillas verdes son pruebas que existen; las rojas, pruebas que faltan y que la pasarela y el emisor tienen que reemplazar de otra forma.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html#01-diagrama-3))

> **Laboratorio interactivo: Mostrador o internet**
>
> Elige cómo se hizo la compra y mira qué datos viajan y qué pruebas faltan. Antes de leer la regla, apuesta quién paga si la compra era fraude.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html#01-lab-2

¿Y quién pierde el dinero? Si Patricia encuentra en su estado de cuenta una compra que no hizo, la reclama a su banco y empieza un **contracargo** (*chargeback*): el emisor le devuelve el dinero y lo pide de vuelta al lado del comercio. Las reglas de las redes deciden quién lo asume. En términos generales:

| Situación | ¿Quién suele pagar el fraude? |
|---|---|
| Compra con chip y PIN en el comercio | el emisor |
| Compra en línea sin autenticar al cliente | el comercio, a través de su adquirente |
| Compra en línea autenticada con 3-D Secure | el emisor |

La tabla es una simplificación: las reglas cambian según la red, el país y el tipo de tarjeta, y un reclamo por mercadería que no llegó no depende de la autenticación. El proceso de la disputa está en [Procesadores de tarjetas, cap. 12](https://aaramirez.github.io/procesadores-de-tarjetas/12-contracargos.html). La idea que queda: **quien no autentica, suele quedarse con la pérdida**. A una tienda pequeña eso le importa mucho: perdería el collar y el dinero.

La venta de Patricia se autenticó: el ACS respondió `Y` (autenticada) sin preguntarle nada, porque Patricia ya era clienta conocida de su banco y el monto es bajo. A eso se le llama flujo **sin fricción** (*frictionless*). Si mañana alguien desconocido usara su tarjeta, el emisor podría pedirle una prueba, el **desafío** (*challenge*).

## Autorizar, capturar y liquidar: los tres momentos que el comercio ve

Cuando Jacinta mira su panel, hay tres momentos distintos que un comercio aprende a no confundir:

1. **Autorización** (*authorization*): el emisor confirma que la tarjeta sirve y **reserva** los 42,00 del límite de Patricia. No se mueve dinero todavía.
2. **Captura** (*capture*): el comercio confirma que cobra. Barro y Telar autoriza al pagar y **captura al despachar**, que suele ser el día hábil siguiente.
3. **Liquidación** (*settlement*) y **abono**: el dinero llega a la cuenta del comercio, ya descontada la comisión.

> **Imagínalo así.** Es como reservar una mesa con tarjeta. La autorización aparta el dinero («esto es tuyo, no lo gastes en otra cosa»); la captura es el momento de pasar la cuenta; la liquidación es cuando la plata entra en la caja del restaurante.

*Diagrama: **Tres momentos en tres días distintos.** El tiempo avanza de izquierda a derecha. La autorización ocurre el viernes por la noche, la captura el lunes al despachar y el abono el miércoles. Debajo de cada punto, el estado que ve Jacinta y el dinero que se movió.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html#01-diagrama-4))

En la primera venta, los números fueron:

| Momento | Fecha y hora | Estado del cobro | Dinero |
|---|---|---|---|
| Autorización | viernes 1-10, 21:40 | `autorizado` | ninguno se mueve: hay 42,00 reservados |
| Captura | lunes 4-10, 10:05 | `capturado` | el cobro entra en el circuito de liquidación |
| Abono | miércoles 6-10, 11:00 | (el cobro sigue `capturado`) | **40,27** en la cuenta de la tienda |

La tarifa de Pasarela Ejemplo para una tarjeta nacional es **3,40 % más 0,30** por venta. Sobre 42,00, el 3,40 % es 1,428, que se redondea a 1,43; con los 0,30 fijos, la **comisión es 1,73** y el neto, **40,27**. El abono llega **D+2 hábil**: dos días hábiles después de la captura.

Si la tienda nunca capturara, la autorización **caducaría a los 7 días** y el banco liberaría el dinero. Ese plazo depende de la red y del tipo de pago; en las pasarelas del mercado suele ir de unos pocos días a una semana. Un comercio que despacha a las tres semanas necesita otra estrategia. La compensación y la liquidación entre bancos se explican en [Procesadores de tarjetas, cap. 10](https://aaramirez.github.io/procesadores-de-tarjetas/10-compensacion.html).

### Práctica (en el navegador): ¿Cuánto dura una autorización en el mundo real?

Abre la documentación pública de Stripe sobre [retener un pago para capturarlo después](https://docs.stripe.com/payments/place-a-hold-on-a-payment-method) (Stripe es un ejemplo del mercado; no necesitas cuenta).

1. Busca la tabla de compras sin tarjeta presente (*card-not-present*).
2. Anota el plazo que dan para Visa y para Mastercard, tanto si inicia el cliente como si inicia el comercio.
3. Busca qué pasa con el cobro si vence el plazo sin capturar.

**Qué observar:** los plazos cambian según la red y según quién inició el pago; la página, a diciembre de 2026, mostraba entre 5 y 7 días para la mayoría de las tarjetas en línea. Si el plazo vence sin captura, el cobro queda cancelado y los fondos se liberan. El curso usa **7 días** como regla de Pasarela Ejemplo.

> **En la práctica.** Cuando un comercio dice «me aprobaron la venta y no me pagan», pregunta en cuál de los tres momentos está. ¿El cobro está solo `autorizado` (falta capturar)? ¿Está `capturado` (falta que pase el plazo de abono)? ¿O ya se abonó y el comercio busca el monto bruto en vez del neto? Con el identificador del cobro y la fecha se responde en un minuto.

## La tienda del curso y su primera venta

Barro y Telar es una tienda en línea de cerámica del taller de Jacinta y de tejidos de tejedoras de Valle Hondo, en `barroytelar.example`. El pedido promedio es de 45,00 y el envío nacional cuesta 4,00. La integra **Leandro Ugueto**, un desarrollador independiente. Jacinta hace las preguntas de negocio: cada capítulo del curso responde una.

*Diagrama: **El recorrido del curso.** Cada fila es un capítulo y la pregunta que se hace Jacinta. Los capítulos 2 a 4 cuentan los preparativos de esta primera venta; del 5 en adelante la tienda ya vende.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html#01-diagrama-5))

Lo que Jacinta necesita saber hoy es corto: el pedido está autorizado, hay que despachar el lunes y el dinero neto, 40,27, llegará el miércoles. Lo que todavía no sabe es qué pasa si Patricia reclama, qué hace si la pasarela cae o cómo cuadrar cien pedidos. Para eso está el resto del curso.

### Práctica (en la terminal): Prepara tu carpeta y sigue una compra por dentro

Vas a crear la carpeta `pasarelas-de-pago` con un entorno virtual (*virtual environment*, una instalación de Python aislada para este proyecto), que usan las prácticas de todo el curso, y un programa que recorre los saltos de la primera venta y calcula lo que llega a la cuenta. Necesitas [Python 3](https://www.python.org/downloads/); el programa usa solo la biblioteca estándar y no envía nada por la red.

```
# Windows (PowerShell)
mkdir $HOME\pasarelas-de-pago
cd $HOME\pasarelas-de-pago
python -m venv .venv
.venv\Scripts\Activate.ps1

# macOS y Linux
mkdir -p ~/pasarelas-de-pago
cd ~/pasarelas-de-pago
python3 -m venv .venv
source .venv/bin/activate
```

Si PowerShell no deja activar el entorno, ejecuta `Set-ExecutionPolicy -Scope Process RemoteSigned` (vale solo para esa ventana) y repite la activación.

Guarda en la carpeta este programa como `cap01_recorrido.py`.

```
# Sigue una compra en línea salto a salto. Todo es simulado.
import sys
from datetime import date, timedelta
from decimal import Decimal, ROUND_HALF_UP

SALTOS = ["navegador", "servidor_3ds", "directorio", "acs", "adquirente",
          "red", "emisor", "aviso_a_la_tienda"]

def comision(monto):
    """Tarifa de Pasarela Ejemplo, tarjeta nacional: 3,40 % + 0,30."""
    pct = (monto * Decimal("0.034")).quantize(Decimal("0.01"), ROUND_HALF_UP)
    return pct + Decimal("0.30")

def dos_dias_habiles(desde):
    dia, faltan = desde, 2
    while faltan:
        dia += timedelta(days=1)
        if dia.weekday() < 5:          # lunes a viernes (sin feriados)
            faltan -= 1
    return dia

monto = Decimal(sys.argv[1]) if len(sys.argv) > 1 else Decimal("42.00")
cae = sys.argv[2] if len(sys.argv) > 2 else ""
if cae and cae not in SALTOS:
    sys.exit(f"No conozco '{cae}'. Saltos: {', '.join(SALTOS)}")

print(f"Cobro de {monto} (pedido BT-1001)")
for numero, salto in enumerate(SALTOS, 1):
    if salto == cae:
        print(f"  {numero}. {salto}: NO RESPONDE")
        if salto in ("servidor_3ds", "directorio", "acs"):
            print("     sin autenticación (estado U): se puede autorizar igual, "
                  "pero el fraude quedaría en el comercio")
            continue
        if salto == "aviso_a_la_tienda":
            print("     el banco ya aprobó, pero la tienda no se entera: "
                  "hay que consultar el estado")
        else:
            print("     la venta no se completa")
        break
    print(f"  {numero}. {salto}: ok")
else:
    c = comision(monto)
    capturado = date(2027, 10, 4)      # lunes: se despacha y se captura
    print(f"Comisión {c} · neto {monto - c}")
    print(f"Capturado el {capturado} · abono el {dos_dias_habiles(capturado)}")
```

Con el entorno activado, ejecútalo así:

```
python cap01_recorrido.py
python cap01_recorrido.py 96.00
python cap01_recorrido.py 42.00 acs
python cap01_recorrido.py 42.00 aviso_a_la_tienda
```

1. Comprueba que con 42,00 salen los números de la tabla de arriba.
2. Calcula a mano la comisión de 96,00 antes de ejecutar la segunda línea.

**Qué observar:** con 42,00 el neto es 40,27 y el abono cae el 6 de octubre. Con 96,00 la comisión es 3,56 (3,26 + 0,30) y el neto 92,44. Si no responde el ACS, la venta puede seguir sin autenticar (el capítulo [8](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html) lo explica), con el riesgo del lado de la tienda. La última línea muestra el caso incómodo: el banco aprobó, pero la tienda no se enteró; por eso existen los avisos repetidos y la consulta de estado (capítulo [4](https://aaramirez.github.io/pasarelas-de-pago/04-la-api-de-pagos.html)). El programa es una simplificación: no hay mensajes reales ni reintentos.

> **Un caso real.** Una tienda en línea de la región despachaba apenas veía «pago aprobado» en la pantalla del cliente, sin mirar el panel de su pasarela. Un comprador envió una captura de pantalla editada de esa pantalla para pedir que le mandaran el producto. Desde entonces, la tienda marca un pedido como pagado solo cuando la pasarela lo confirma a su servidor, y nunca por lo que muestra el navegador del cliente.

**Lo que te llevas:** En línea falta la tarjeta y falta el cliente: todo lo que hace una pasarela es reponer esas dos pruebas sin espantar la venta.

### Pruébate

- **¿Qué actor decide si la compra se aprueba?**
  Respuesta: El emisor de la tarjeta (aquí Banco Ejemplo, con Procesadora Ejemplo). Los demás llevan la pregunta y la respuesta.
- **¿Qué significa que una compra sea CNP?**
  Respuesta: Tarjeta no presente: internet, teléfono o correo, donde no hay chip que firme y solo viajan datos que se pueden copiar.
- **Entre autorizado y capturado, ¿cuándo se mueve dinero?**
  Respuesta: En ninguno de los dos se abona al comercio: la autorización reserva el monto y la captura confirma el cobro; el dinero llega con la liquidación y el abono.
- **En la venta de 42,00, ¿cuánto recibe Jacinta y cuándo?**
  Respuesta: 40,27 (42,00 menos 1,73 de comisión), el miércoles 6 de octubre a las 11:00.
- **¿Quién suele pagar el fraude de una compra en línea sin autenticar?**
  Respuesta: El comercio, a través de su adquirente.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se calcula el dígito de Luhn que tienen todos los números de tarjeta y qué errores de tecleo no detecta?
   Pista: busca «algoritmo de Luhn limitaciones».
2. ¿Qué distingue al número de una tarjeta de débito del de una de crédito para que una tienda lo sepa sin preguntar?
   Pista: busca «BIN» o «IIN» de tarjetas.
3. ¿Qué es un código de respuesta `05` y por qué se considera poco informativo?
   Pista: busca «do not honor» en tarjetas.
4. ¿Cuánto tiempo tiene un titular para reclamar un cargo y quién fija ese plazo?
   Pista: mira las reglas de reclamos que publica tu banco o una red de tarjetas.

### Para saber más

- [Cómo funciona un banco, cap. 16: pasarelas de pago y comercio electrónico](https://aaramirez.github.io/banca/16-pasarelas-de-pago.html) · el panorama
- [Cómo funciona un banco, cap. 12: tarjetas y redes](https://aaramirez.github.io/banca/12-tarjetas-y-redes.html) · el modelo de cuatro partes
- [Procesadores de tarjetas, cap. 7: la autorización paso a paso](https://aaramirez.github.io/procesadores-de-tarjetas/07-la-autorizacion-paso-a-paso.html) · qué decide el emisor
- [EMVCo: 3-D Secure (inglés)](https://www.emvco.com/emv-technologies/3-d-secure/) · norma
- [Stripe: retener un pago y capturarlo después (inglés)](https://docs.stripe.com/payments/place-a-hold-on-a-payment-method) · documentación de ejemplo
