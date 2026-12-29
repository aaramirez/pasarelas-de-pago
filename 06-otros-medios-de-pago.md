---
titulo: "Otros medios de pago: billeteras, transferencias, QR y compra ahora, paga después"
curso: "Pasarelas de pago"
posicion: "Capítulo 06 de 11"
url: https://aaramirez.github.io/pasarelas-de-pago/06-otros-medios-de-pago.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Otros medios de pago: billeteras, transferencias, QR y compra ahora, paga después

*Lunes 8 de noviembre de 2027. Viene diciembre y Jacinta quiere que nadie abandone la compra porque no encontró cómo pagar. Agrega billeteras del teléfono, PagoAhora, efectivo en Farmacias Ejemplo y Paga Luego. Cada uno tiene su costo, su plazo y su riesgo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/pasarelas-de-pago/06-otros-medios-de-pago.html.

Lunes 8 de noviembre de 2027. Barro y Telar vendió 64 pedidos en octubre y Jacinta sabe por experiencia que en diciembre vendrá mucho más. Se sienta con la lista de medios que ofrece Pasarela Ejemplo y pregunta: «¿Los pongo todos? ¿Cuánto me cuesta cada uno? ¿Cuándo sé que de verdad me pagaron?».

Desde hoy el *checkout* muestra cinco caminos: tarjeta, billetera del teléfono, PagoAhora, efectivo con referencia y Paga Luego.

> **Imagínalo así.** Una tienda física que solo acepta billetes pierde a quien no lleva efectivo; la que acepta todo necesita una caja con varios compartimientos y alguien que cuadre cada uno. Los medios de pago en línea son esos compartimientos: cada uno llena la venta por un lado distinto y se cuenta aparte.

*Diagrama: **Cinco caminos, un solo informe.** A la izquierda, lo que elige la clienta; al centro, la red que mueve el dinero en cada caso; a la derecha, la pasarela, que los presenta a la tienda con la misma **API** (*Application Programming Interface*, interfaz de programación, la forma en que un programa le pide cosas a otro) y un solo archivo de cuadre.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/06-otros-medios-de-pago.html#06-diagrama-1))

| Medio | Comisión en Barro y Telar (venta nacional) |
|---|---|
| Tarjeta y billetera del teléfono | 3,40 % + 0,30 |
| PagoAhora | 0,90 % (0,60 % de PagoAhora y 0,30 % de la pasarela) |
| Efectivo con referencia | 1,20 por pago |
| Paga Luego | 5,00 % |

En los cuatro casos el abono a la cuenta de la tienda sigue el calendario de la pasarela: dos días hábiles después.

Antes de ver cómo funciona cada medio, prueba con lo que sabes de la tarjeta: para cada uno, decide cuándo puede despachar la tienda y si el pago se puede revertir con un **contracargo** (*chargeback*, la devolución forzada que el banco de la clienta pide a la tienda).

> **Laboratorio interactivo: Un pago, cinco caminos**
>
> La misma compra de 42,00 por cinco medios. En cada uno, decide en qué momento la tienda puede despachar y si el pago se puede revertir, y luego recorre los pasos.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/06-otros-medios-de-pago.html#06-lab-2

## Billeteras en la web y en la app: pagar con un toque

Una **billetera digital** (*digital wallet*) guarda la tarjeta en el teléfono o en el navegador y permite pagar con un toque y la huella, sin escribir nada. Apple Pay y Google Pay son ejemplos públicos. En el fondo sigue siendo un pago con tarjeta: viaja por la red de tarjetas y la tienda paga la misma tarifa. La diferencia está en lo que se envía:

- En lugar del número real va un **token del dispositivo** y un código que cambia en cada compra ([cap. 7](https://aaramirez.github.io/pasarelas-de-pago/07-tokenizacion.html)).
- La autenticación la hace el propio teléfono (huella, rostro o código), así que casi siempre hay menos pasos.
- En la web, la página pide el botón a través de una interfaz del navegador, como la **Payment Request API** (*API de solicitud de pago*) del consorcio W3C (*World Wide Web Consortium*, el que fija las normas de la web), o de la biblioteca de cada billetera; en una app, del sistema operativo.

Para Barro y Telar, la ganancia es que desaparece el formulario en el teléfono, donde escribir 16 dígitos es incómodo. La billetera en el mostrador, acercando el teléfono al terminal, es otro tema: [Puntos de venta, cap. 9](https://aaramirez.github.io/puntos-de-venta/09-billeteras-y-softpos.html).

## Transferencias y pagos inmediatos desde el *checkout*

**PagoAhora** es el sistema de pagos inmediatos del banco central del país: el dinero pasa de la cuenta del cliente a la del receptor en segundos. Desde el *checkout* hay dos formas:

- En la **computadora**, la página muestra un código **QR** (*Quick Response*, respuesta rápida) que la clienta escanea con la app de su banco.
- En el **teléfono**, la página salta a la app del banco (*app switch*), que ya trae monto y comercio, y vuelve a la tienda al terminar.

*Diagrama: **Un pago con PagoAhora.** La tienda no recibe datos de la cuenta de la clienta: solo la confirmación. El aviso `cobro.capturado` es la señal para despachar.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/06-otros-medios-de-pago.html#06-diagrama-2))

Una venta de 42,00 por PagoAhora cuesta 0,38 y le llegan 41,62. No existe «autorizar y capturar después»: el dinero ya salió, así que el cobro va directo a `capturado`. Y aunque es barato, **no tiene contracargo** como la tarjeta: si algo sale mal, la devolución la decide la tienda y es un pago nuevo en sentido contrario. La clienta gana velocidad y pierde esa protección.

Los rieles de fondo (quién liquida, el alias por celular, los límites) están en [Switch transaccional, cap. 7](https://aaramirez.github.io/switch-transaccional/07-pagos-inmediatos.html). Por ejemplo, PagoAhora limita a las personas a 5 000 de día y 1 000 entre las 20:00 y las 06:00, lo que casi nunca toca una venta de artesanías.

## Pago con QR y efectivo con referencia en un comercio cercano

El QR es una **forma de mostrar** una orden de pago, no un medio por sí mismo: detrás puede haber una transferencia inmediata, una billetera o una tarjeta. Lo que lo hace útil es que evita copiar números. El formato y los QR de comercios en el país se explican en [Switch transaccional, cap. 8](https://aaramirez.github.io/switch-transaccional/08-pagos-moviles.html).

**Efectivo con referencia** sirve a quien no tiene cuenta, desconfía de la tarjeta o cobra en billetes. La tienda entrega un número y la clienta paga en una caja: en este caso, las de **Farmacias Ejemplo**, corresponsal no bancario del país.

*Diagrama: **Pago en efectivo.** El cobro nace `creado` y sin dinero. Solo cuando Farmacias Ejemplo informa el pago pasa a `capturado`. Si nadie paga en 48 horas, queda `fallido`.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/06-otros-medios-de-pago.html#06-diagrama-3))

Tres cosas que Jacinta debe saber:

1. La venta **no está hecha** cuando la clienta elige efectivo. No se despacha hasta el aviso de pago.
2. Las piezas reservadas quedan bloqueadas 48 horas. Con pocas unidades, conviene decidir si se reservan.
3. La devolución es incómoda: no hay tarjeta a la que abonar, así que hay que pedir una cuenta o devolver en la farmacia, según el acuerdo.

El número lleva un **dígito de control** (*check digit*), calculado de los demás, para que un error de tecleo en la caja se detecte antes de cobrar.

### Práctica (en la terminal): Una referencia de efectivo con dígito de control

En la carpeta `pasarelas-de-pago` del [cap. 1](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html), activa el entorno:

```
# Windows (PowerShell)
cd $HOME\pasarelas-de-pago
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/pasarelas-de-pago
source .venv/bin/activate
```

Guarda esto como `pp06_referencia.py`:

```
# Una referencia de pago en efectivo: número con dígito de control y plazo de 48 horas.
from datetime import datetime, timedelta
import secrets

def digito(numero):
    """Dígito de control de Luhn para un número dado sin él."""
    total = 0
    for i, c in enumerate(reversed(numero)):
        n = int(c) * (2 if i % 2 == 0 else 1)
        total += n - 9 if n > 9 else n
    return str((10 - total % 10) % 10)

def crear(pedido, centavos, ahora):
    base = "77" + "".join(str(secrets.randbelow(10)) for _ in range(9))
    return {"referencia": base + digito(base), "pedido": pedido, "centavos": centavos,
            "vence": ahora + timedelta(hours=48), "estado": "creado"}

def pagar(cobro, referencia, centavos, cuando):
    if len(referencia) != 12 or digito(referencia[:-1]) != referencia[-1]:
        return "referencia mal escrita"
    if referencia != cobro["referencia"]:
        return "referencia desconocida"
    if cobro["estado"] == "capturado":
        return "ya estaba pagada: no se cobra otra vez"
    if cuando > cobro["vence"]:
        cobro["estado"] = "fallido"
        return "vencida"
    if centavos != cobro["centavos"]:
        return "el monto no coincide"
    cobro["estado"] = "capturado"
    return "pago aceptado"

inicio = datetime(2027, 11, 8, 18, 0)
cobro = crear("BT-1084", 4200, inicio)
r = cobro["referencia"]
print("Referencia:", r, " vence:", cobro["vence"].strftime("%d-%m %H:%M"))
mal = r[:5] + str((int(r[5]) + 1) % 10) + r[6:]
print("Un dígito mal   :", pagar(cobro, mal, 4200, inicio))
print("Paga menos      :", pagar(cobro, r, 4000, inicio + timedelta(hours=5)))
print("Paga a las 20 h :", pagar(cobro, r, 4200, inicio + timedelta(hours=20)))
print("Vuelve a pagar  :", pagar(cobro, r, 4200, inicio + timedelta(hours=21)))
print("Estado final    :", cobro["estado"])
otro = crear("BT-1086", 4200, inicio)
print("Paga a las 50 h :", pagar(otro, otro["referencia"], 4200, inicio + timedelta(hours=50)), "->", otro["estado"])
```

Antes de correrlo, anota qué esperas al pagar a las 50 horas. Luego ejecútalo:

```
python pp06_referencia.py
```

1. Compara con lo que anotaste.
2. Intercambia dos dígitos vecinos en la referencia (modifica la variable `mal`) y vuelve a probar.

**Qué observar:** un dígito mal escrito se rechaza sin consultar ningún cobro; pagar dos veces no duplica; vencido el plazo, el cobro queda `fallido`. El dígito de control detecta los errores de una cifra y la mayoría de los intercambios de vecinas, no todos.

## Compra ahora, paga después (BNPL): quién presta y quién asume el riesgo

**BNPL** (*Buy Now, Pay Later*, compra ahora y paga después) es un préstamo corto en el momento de la compra. En el país ficticio del curso lo ofrece **Paga Luego**: cuatro cuotas quincenales sin interés para la clienta. Para una compra de 42,00, paga 10,50 al comprar y otras tres veces cada quince días (8-11, 22-11, 6-12 y 20-12).

*Diagrama: **Quién presta y quién cobra.** Paga Luego le paga a la tienda una sola vez, con su comisión descontada, y le cobra a la clienta en cuatro partes. Si la clienta deja de pagar, la pérdida no es de la tienda.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/06-otros-medios-de-pago.html#06-diagrama-4))

La tienda paga 5,00 % (2,10 sobre 42,00) y recibe 39,90 en dos días hábiles. A cambio, Paga Luego **asume el riesgo de impago**. Es más caro que la tarjeta: se justifica si la clienta compra más o compra algo que de otro modo no compraría, y eso hay que medirlo.

Del lado de la clienta, es **crédito**, aunque no lo parezca. Hay que mostrar cuánto y cuándo, qué pasa si se atrasa y quién atiende un reclamo. Las reglas se están endureciendo: en el Reino Unido, la autoridad financiera (FCA, *Financial Conduct Authority*) regula estos créditos desde el 15 de julio de 2026, y en la Unión Europea la directiva de crédito al consumo (2023/2225) se aplica desde el 20 de noviembre de 2026. Las devoluciones también se complican: si la clienta devuelve el collar, hay que avisar a Paga Luego para que ajuste o cancele las cuotas.

## Débito directo y domiciliación

El **débito directo** (*direct debit*), o **domiciliación**, es una autorización para que un tercero retire dinero de la cuenta del cliente en fechas pactadas: típico en servicios públicos, seguros y gimnasios. No usa tarjeta, así que no hay vencimiento que rompa el cobro, pero tiene sus propias reglas de devolución. En la zona **SEPA** (*Single Euro Payments Area*, zona única de pagos en euros) de Europa, como referencia, la directiva de servicios de pago da al pagador **8 semanas** para pedir el reembolso de un débito autorizado y hasta **13 meses** para reclamar uno no autorizado. Eso es un plazo mucho más largo que la inmediatez de una transferencia, y la tienda debe planear para él.

*Diagrama: **Un débito directo, de la firma al reembolso.** ① La clienta firma el **mandato** (*mandate*, su permiso escrito). ② a ④ En la fecha pactada la tienda presenta el cobro y el dinero pasa de un banco al otro. ⑤ y ⑥ Si la clienta pide el reembolso dentro del plazo, su banco le devuelve el dinero y lo recupera del banco de la tienda.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/06-otros-medios-de-pago.html#06-diagrama-6))

Barro y Telar no lo ofrece: su suscripción va con tarjeta ([cap. 5](https://aaramirez.github.io/pasarelas-de-pago/05-pagos-recurrentes.html)), que se activa en el momento y no exige mandato bancario.

## Medios locales: por qué en cada país gana uno distinto

No hay un medio de pago universal. Gana el que la gente ya usa, que depende de cuántos tienen cuenta o tarjeta, de qué impulsó el banco central y de las costumbres. Ejemplos públicos:

| País | Medio | Qué es |
|---|---|---|
| Brasil | **Pix** (noviembre de 2020) | pago inmediato del banco central; muchos comercios cobran con QR |
| Brasil | **boleto** | comprobante que se paga en banco o comercio |
| India | **UPI** (*Unified Payments Interface*, abril de 2016) | interfaz de pagos inmediatos con alias |
| Países Bajos | **iDEAL** (2005) | pago en línea desde la banca del cliente |
| Kenia | **M-Pesa** (2007) | dinero en el teléfono, sin cuenta bancaria |
| México | **OXXO** | efectivo con referencia en tiendas |

Para vender fuera, la regla práctica es preguntar qué usa el cliente de allí antes de abrir la venta. Pasarelas como dLocal, Adyen, Checkout.com o Mercado Pago, mencionadas solo como ejemplos públicos, ofrecen conectores a medios locales; cada uno llega con su plazo, su moneda y su forma de devolver.

Elige ahora cuáles activar.

> **Laboratorio interactivo: Elige tus medios**
>
> Activa y desactiva medios en el *checkout* de Barro y Telar. Antes de calcular, apuesta cuál es el medio que más aporta. Mira conversión, costo, plazo y riesgo de reversión para mil visitantes simulados.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/06-otros-medios-de-pago.html#06-lab-1

*Diagrama: **Cuándo sabe la tienda que cobró.** La columna del medio es el momento en que puede contar con la venta; la de la derecha, qué se puede reclamar después.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/06-otros-medios-de-pago.html#06-diagrama-5))

### Práctica (en la terminal): Cuánto cuesta cada medio

En la carpeta `pasarelas-de-pago`, con el entorno activado, guarda esto como `pp06_medios.py`:

```
# Qué le cuesta a la tienda cada medio de pago y cuándo llega el dinero.
from datetime import date, timedelta
from decimal import Decimal, ROUND_HALF_UP

C = Decimal("0.01")

def redondear(x):
    return x.quantize(C, rounding=ROUND_HALF_UP)

MEDIOS = {  # nombre: (porcentaje, fijo por pago, puede haber contracargo)
    "tarjeta": ("3.40", "0.30", True),
    "billetera": ("3.40", "0.30", True),
    "PagoAhora": ("0.90", "0.00", False),
    "efectivo": ("0.00", "1.20", False),
    "Paga Luego": ("5.00", "0.00", False),
}

def dias_habiles(desde, n):
    d = desde
    while n:
        d += timedelta(days=1)
        if d.weekday() < 5:                    # sin feriados en este ejemplo
            n -= 1
    return d

def resumen(monto, fecha):
    print(f"Venta de {monto} el {fecha:%d-%m-%Y}")
    print(f"{'medio':<11}{'comisión':>9}{'neto':>8}  abono       contracargo")
    for nombre, (pct, fijo, contra) in MEDIOS.items():
        com = redondear(monto * Decimal(pct) / 100) + Decimal(fijo)
        abono = dias_habiles(fecha, 2)
        print(f"{nombre:<11}{com:>9}{monto - com:>8}  {abono:%d-%m-%Y}  {'sí' if contra else 'no'}")

resumen(Decimal("42.00"), date(2027, 11, 8))
```

```
python pp06_medios.py
```

1. Cambia la venta a `Decimal("8.00")` y compara los netos.
2. Cambia la fecha a un viernes y mira cuándo llega el dinero.

**Qué observar:** con ventas chicas, el fijo de 1,20 del efectivo pesa más que un porcentaje; con ventas grandes, pesa menos que la tarjeta. El contracargo aparece solo en tarjeta y billetera, y el día de abono salta los fines de semana (el programa no conoce los feriados).

### Práctica (en el navegador): ¿Qué sabe tu navegador de pagos?

Sin registro y solo lectura. Con la documentación de [Payment Request API](https://developer.mozilla.org/en-US/docs/Web/API/Payment_Request_API) abierta en una pestaña, abre la consola del navegador (F12) en esta misma página y escribe, una línea a la vez:

```
window.isSecureContext
typeof window.PaymentRequest
typeof window.ApplePaySession
```

1. Anota el resultado y repítelo en el navegador del teléfono o en otro navegador.
2. No pulses ningún botón de pago ni escribas tarjetas.

**Qué observar:** las billeteras exigen un **contexto seguro** (HTTPS) y no están en todos los navegadores: por eso la pasarela decide qué botón mostrar según quién visita.

> **Un caso real.** Pix, el sistema de pagos inmediatos del banco central de Brasil, se lanzó en noviembre de 2020 y en pocos años pasó a ser uno de los medios más usados del país, también en las compras en línea. Muestra que un medio nuevo gana cuando es barato para el comercio y simple para el cliente.

> **En la práctica.** Antes de activar un medio, pregunta cuánto cuesta, cuándo llega el dinero, cómo se devuelve y cómo aparece en el reporte. Si atiendes reclamos, pregunta primero con qué medio se pagó: de eso depende qué puede hacer el cliente y quién responde.

**Lo que te llevas:** Cada medio de pago trae su propio riesgo, costo y plazo: ofrecer los que usa el cliente sube la venta, pero cada uno se cuadra distinto.

### Pruébate

- **¿Cuándo puede despachar la tienda una venta en efectivo con referencia?**
  Respuesta: Cuando llega el aviso de pago (estado `capturado`), no cuando la clienta elige efectivo.
- **¿Cuánto recibe Barro y Telar de una venta de 42,00 con Paga Luego y quién pierde si no paga?**
  Respuesta: 39,90; la pérdida es de Paga Luego.
- **¿Por qué PagoAhora no tiene «anulación»?**
  Respuesta: Porque el dinero ya se movió; para devolver se ordena un pago nuevo.
- **¿Qué diferencia una billetera de una tarjeta escrita a mano?**
  Respuesta: Viaja un token del dispositivo y la autenticación la hace el teléfono.
- **¿Por qué conviene mostrar solo los medios que sirven al visitante?**
  Respuesta: Para no alargar el formulario ni ofrecer opciones que no puede usar.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **alias** en un sistema de pagos inmediatos y qué datos esconde?
   Pista: busca «alias pagos instantáneos».
2. ¿Qué es un **mandato** de débito directo y cómo se cancela?
   Pista: busca «SEPA mandate».
3. ¿Cómo calcula una entidad de BNPL si presta o no en un segundo?
   Pista: busca «scoring buy now pay later».
4. ¿Qué es un código **EMV QR** y qué campos lleva?
   Pista: busca «EMV QR code specification».
5. ¿Qué moneda y tipo de cambio aplican a una venta hecha con un medio local de otro país?
   Pista: busca «local payment methods settlement currency».

### Para saber más

- [W3C: Payment Request API (en inglés)](https://www.w3.org/TR/payment-request/) · norma
- [Google Pay API (en inglés)](https://developers.google.com/pay/api) · referencia
- [Apple Pay para desarrolladores (en inglés)](https://developer.apple.com/apple-pay/) · referencia
- [Stripe: medios de pago (en inglés)](https://docs.stripe.com/payments/payment-methods/overview) · referencia
- [FCA: regulación de compra ahora, paga después (en inglés)](https://www.fca.org.uk/firms/regulating-buy-now-pay-later) · norma
- [Directiva (UE) 2023/2225 de crédito al consumo](https://eur-lex.europa.eu/eli/dir/2023/2225/oj) · norma
- [Pix (en inglés, Wikipedia)](https://en.wikipedia.org/wiki/Pix_(payment_system)) · introducción
