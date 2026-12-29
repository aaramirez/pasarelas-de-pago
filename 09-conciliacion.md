---
titulo: "Conciliación: lo que vendí, lo que me autorizaron y lo que me llegó"
curso: "Pasarelas de pago"
posicion: "Capítulo 09 de 11"
url: https://aaramirez.github.io/pasarelas-de-pago/09-conciliacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Conciliación: lo que vendí, lo que me autorizaron y lo que me llegó

*Lunes 3 de enero de 2028. Jacinta vendió 18 540,00 en diciembre y a la cuenta del negocio llegaron, por las ventas de ese mes, 16 268,89. Con Rebeca Salom, su contadora, va a seguir cada peso hasta que no quede ninguno sin explicar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/pasarelas-de-pago/09-conciliacion.html.

Lunes 3 de enero de 2028. **Jacinta Albornoz** abre su laptop con **Rebeca Salom**, la contadora independiente que lleva los libros de **Barro y Telar**. Diciembre fue el mejor mes: **412 pedidos por 18 540,00**. Pero por las ventas de diciembre, Pasarela Ejemplo depositó **16 268,89** en la cuenta `11-0061229-7` de Banco Ejemplo. «Me faltan más de dos mil», dice Jacinta. Rebeca no se asusta: «No te faltan. Todavía no sabemos dónde están, y eso es distinto».

Conciliar es responder esa pregunta. No es desconfiar de la pasarela ni del banco: es comprobar que las tres historias que se cuentan sobre la misma venta coinciden y, donde no, saber por qué.

## La analogía de la libreta del almacén que se compara con el extracto del banco

> **Imagínalo así.** Un almacenero anota en una libreta todo lo que vende. A fin de mes compara esa libreta con el extracto del banco. Los números nunca salen iguales a la primera: el banco cobra comisiones, un cliente devolvió un paquete, un cheque se depositó el último día y todavía no entró. El almacenero no rompe la libreta: va línea por línea y anota al lado por qué cada diferencia es como es. Cuando ya no queda nada sin explicar, el mes está cuadrado.

En el comercio en línea la libreta es el sistema de pedidos, hay un intermediario en medio (la pasarela) y son miles de líneas. La palabra es **conciliación** (*reconciliation*), y lo que queda sin explicar se llama **partida** (*item*) pendiente. El [capítulo 10 de Switch transaccional](https://aaramirez.github.io/switch-transaccional/10-conciliacion-y-excepciones.html) cuenta cómo cuadra un banco su *switch*; aquí se cuadra una tienda.

## Las tres fuentes: el sistema de pedidos, el reporte de la pasarela y el estado de cuenta

Cada venta deja huella en tres lugares, y ninguno ve lo que ve el otro.

| Fuente | Quién la lleva | Qué sabe | Qué no sabe |
|---|---|---|---|
| **Sistema de pedidos** (*order system*) | La tienda | Qué se compró, cuánto y si se despachó | Qué comisión se cobró y cuándo llega el dinero |
| **Reporte de la pasarela** | Pasarela Ejemplo | Cada cobro, su estado, la comisión y el neto | Si el paquete se envió |
| **Estado de cuenta** (*bank statement*) | Banco Ejemplo | Lo que de verdad entró, con fecha | A qué venta corresponde cada peso |

*Diagrama: **Tres fuentes que deben coincidir.** De izquierda a derecha, lo que la tienda vendió, lo que la pasarela autorizó y capturó, y lo que el banco recibió. Las líneas punteadas marcan las dos referencias que unen las columnas: el número de pedido y el código de la liquidación.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/09-conciliacion.html#09-diagrama-1))

Una diferencia entre las dos primeras columnas suele ser un error o un aviso perdido. Una diferencia entre la segunda y la tercera suele ser de **fechas** o de **descuentos**. Separar los dos cruces ahorra mucho tiempo.

## El archivo de liquidación de la pasarela: ventas, comisiones, impuestos, devoluciones y retenciones

La **liquidación** (*settlement*) es el momento en que el dinero se entrega; la pasarela acompaña cada depósito con un **archivo de liquidación** (*settlement file*) que dice de qué está hecho. Es la pieza central del cuadre: una línea por movimiento, con su **bruto** (*gross*, lo que pagó el cliente), su **comisión** (*fee*) y su **neto** (*net*, lo que llega a la tienda).

Los tipos de línea que puede traer:

- **Venta** (*sale* o *charge*): suma el monto y resta la comisión.
- **Devolución** (*refund*): resta. En Pasarela Ejemplo la comisión de la venta original no se devuelve.
- **Contracargo** (*chargeback*): resta, con un cargo aparte.
- **Impuestos y retenciones** (*taxes* y *withholding*): en muchos países la pasarela descuenta un anticipo de impuestos y entrega un certificado. En el ejemplo de este curso no hay ninguno.
- **Reserva** (*reserve*): una parte retenida por riesgo. Barro y Telar no tiene reserva al inicio; en el [capítulo 10](https://aaramirez.github.io/pasarelas-de-pago/10-agregadores-y-marketplaces.html) aparece.
- **Ajustes**: correcciones de la pasarela, que siempre merecen una explicación.

Un aviso sobre el alcance: los cobros de la «Caja del mes», las suscripciones del [capítulo 5](https://aaramirez.github.io/pasarelas-de-pago/05-pagos-recurrentes.html), salen en un reporte aparte del módulo de suscripciones, con sus propias liquidaciones, y se cuadran por separado. No están en los archivos ni en las cifras de este capítulo.

*Diagrama: **Un archivo de liquidación de muestra, con números inventados.** Cada línea resta o suma; la suma de la columna «neto» es exactamente un depósito. Si el banco muestra otra cifra, hay un problema antes de mirar ningún pedido.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/09-conciliacion.html#09-diagrama-3))

Los comercios que reciben archivos grandes los piden en CSV (*comma-separated values*, valores separados por comas) o en formatos bancarios como **camt.053**, el extracto del estándar ISO 20022 (ISO, *International Organization for Standardization*, es la Organización Internacional de Normalización). Como ejemplo público, las pasarelas del mercado publican un reporte de conciliación de pagos que agrupa las líneas por depósito.

### El calendario también descuadra

El depósito llega el **D+2 hábil** (el segundo día hábil después de la captura) a las 11:00. Los días de fin de semana no cuentan. Vale igual para PagoAhora y el efectivo: Pasarela Ejemplo recibe ese dinero al momento, pero lo abona a la tienda con el mismo plazo. Lo capturado a fin de mes se paga en el mes siguiente: es **dinero en tránsito** (*in transit*), ni perdido ni recibido.

*Diagrama: **El cambio de año.** Lo capturado el miércoles 29 cae el viernes 31 y aparece en el extracto de diciembre; lo del jueves 30 y el viernes 31 cae en enero. Para cuadrar diciembre hay que mirar la fecha de captura, no la del depósito.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/09-conciliacion.html#09-diagrama-4))

El extracto de diciembre también trae, en sus primeros días, depósitos de ventas de fines de noviembre. Esos se apartan: pertenecen al cuadre anterior. El código de liquidación permite reconocerlos.

## Los contracargos que llegan descontados

Cuando un cliente desconoce una compra o reclama que no le llegó, su banco inicia un **contracargo** y la red se lo cobra al adquirente. La pasarela no manda una factura: **descuenta** el monto, más su cargo, del siguiente depósito. Quien no lee las líneas negativas del archivo se entera por la diferencia.

Lo habitual es que el contracargo corresponda a una venta de semanas antes, así que su pedido no está en el mes que se está cuadrando. Hay que buscarlo por su número en el mes anterior. El proceso de la disputa, los códigos de motivo, los plazos y la respuesta del comercio están en [Procesadores de tarjetas, cap. 12](https://aaramirez.github.io/procesadores-de-tarjetas/12-contracargos.html). Para el cuadre basta con esto: una disputa que se gana devuelve el dinero en una liquidación posterior, así que también hay que seguirla. En Pasarela Ejemplo el cargo por contracargo es de **15,00**, se gane o se pierda.

## Ventas en otra moneda y diferencias de cambio

Barro y Telar cobra en dólares. Si alguien paga desde fuera, es **su banco** quien convierte a su moneda; la tienda recibe dólares y solo paga el recargo de tarjeta extranjera (1,50 % sobre la tarifa nacional).

Cuando la tienda muestra precios en otra moneda, el problema cambia de dueño. Imagina (un ejemplo, no una venta de Barro y Telar) que la tienda cobra 50,00 euros a 1,1000 dólares por euro: anota 55,00 dólares. Si la pasarela convierte dos días después a 1,0920, llegan 54,60. Los 0,40 son una **diferencia de cambio** (*foreign exchange difference*): no es un error, pero hay que registrarla con su fecha y su tasa. Por eso el archivo trae la tasa usada.

Otra variante es la **conversión dinámica de moneda** (*Dynamic Currency Conversion*, DCC), en la que el vendedor ofrece cobrar en la moneda del cliente con su propio tipo de cambio. Suele ser más caro para el comprador.

## Automatizar el cuadre: la referencia que viaja de punta a punta

Ahora sí, a cruzar. Antes de ver el método, haz el cuadre de diciembre tú.

> **Laboratorio interactivo: Cuadra el mes**
>
> Cruza los tres archivos de diciembre por referencia, revisa cada caso que no encaje y explícalo con la evidencia que se muestra. Cuando tus explicaciones son correctas, el puente entre lo vendido y lo depositado se cierra hasta cero.
>
> Diciembre de 2027 de Barro y Telar, con los tres archivos del curso. Primero cruza por referencia; después explica cada caso que aparezca.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/09-conciliacion.html#09-lab-1

A mano, 412 pedidos son una tarde perdida. Automatizado es un minuto, **si cada eslabón lleva la referencia del anterior**. El método se llama **emparejamiento** (*matching*) y siempre es el mismo:

1. Cruzar pedidos con cobros por el número de pedido que la tienda envió al crear el cobro (en la **API**, *Application Programming Interface* o interfaz de programación, un campo de datos propios, *metadata*). Como respaldo, la tienda guarda el identificador `PE-…` que le devolvió la pasarela.
2. Cruzar cada línea del archivo con su depósito por el código `LIQ-…`.
3. Lo que no empareja por referencia se intenta por monto y fecha, que es débil: dos pedidos de 45,00 del mismo día son indistinguibles.
4. Lo que queda, lo revisa una persona.

*Diagrama: **El recorrido de la referencia.** ① La tienda manda el número de pedido; ② la pasarela devuelve el `PE-…` y la tienda lo guarda; ③ y ④ la referencia vuelve en los avisos y en el archivo; ⑤ el depósito del banco trae el `LIQ-…`; ⑥ y ⑦ Rebeca cruza extracto, archivo y pedidos. Cada flecha es un lugar donde puede perderse.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/09-conciliacion.html#09-diagrama-2))

> **Laboratorio interactivo: La referencia perdida**
>
> Quita la referencia en distintos puntos de la cadena y mira cuántas partidas dejan de cuadrar solas.
>
> El cuadre de diciembre sigue una cadena de referencias. Marca dónde se pierde y mira cuántas partidas quedan para hacer a mano.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/09-conciliacion.html#09-lab-2

Los dos laboratorios usan los mismos datos que puedes generar en tu computadora.

### Práctica (en la terminal): Genera los tres archivos de diciembre y crúzalos en una hoja de cálculo

Vas a crear los tres CSV del cuadre y abrirlos en una hoja de cálculo, sin registro en ningún servicio. En la carpeta `pasarelas-de-pago` del [cap. 1](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html), activa el entorno:

```
# Windows (PowerShell)
cd $HOME\pasarelas-de-pago
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/pasarelas-de-pago
source .venv/bin/activate
```

Guarda este programa como `pp09_datos.py`:

```
# Los tres archivos de diciembre de 2027 de Barro y Telar (datos simulados del curso).
import csv
from datetime import date, timedelta

# Días hábiles de diciembre de 2027 (no hay feriados en el ejemplo)
HABILES = [date(2027, 12, d) for d in range(1, 32) if date(2027, 12, d).weekday() < 5]

def abono(dia):
    """Segundo día hábil después de la captura (D+2)."""
    n = 0
    while n < 2:
        dia += timedelta(days=1)
        if dia.weekday() < 5:
            n += 1
    return dia

# medio: (pedidos, total en dólares enteros, precios que se repiten)
GRUPOS = {
    "tarjeta":    (250, 11250, [42, 38, 56, 30, 49, 64, 27, 45, 52, 34, 61]),
    "extranjera": (12, 690, [58, 46, 72, 54]),
    "billetera":  (58, 2610, [44, 39, 52, 33, 61, 41]),
    "pagoahora":  (52, 2236, [40, 36, 55, 29, 47]),
    "efectivo":   (22, 858, [36, 31, 49, 34, 45]),
    "pagaluego":  (18, 896, [52, 44, 60, 38]),
}

def montos(n, total, precios):
    m = [precios[i % len(precios)] for i in range(n)]
    i = 0
    while sum(m) != total:
        m[i % n] += 1 if sum(m) < total else -1
        i += 1
    return m

def comision(medio, centavos):
    """Comisión de Pasarela Ejemplo en centavos (redondeo al centavo, hacia arriba en la mitad)."""
    if medio in ("tarjeta", "billetera"):
        return (centavos * 340 + 5000) // 10000 + 30
    if medio == "extranjera":
        return (centavos * 490 + 5000) // 10000 + 30
    if medio == "pagoahora":
        return (centavos * 90 + 5000) // 10000
    if medio == "efectivo":
        return 120
    return (centavos * 500 + 5000) // 10000          # Paga Luego

def generar():
    # 1) los 412 pedidos, repartidos en el mes
    filas = []
    for medio, (n, total, precios) in GRUPOS.items():
        for j, m in enumerate(montos(n, total, precios)):
            filas.append(((j + 0.5) / n, medio, m * 100))
    filas.sort()
    pedidos = []
    numero, pendiente = 1230, None
    for i, (_, medio, c) in enumerate(filas):
        if pendiente is None and HABILES[i * len(HABILES) // len(filas)].day >= 14:
            pendiente, numero = f"BT-{numero}", numero + 1    # un número que quedó «pendiente»
        numero += 1
        pedidos.append({"pedido": f"BT-{numero - 1}", "fecha": HABILES[i * len(HABILES) // len(filas)],
                        "medio": medio, "total": c, "estado": "pagado"})

    def elegir(medio, total, dia):
        """El primer pedido de ese medio desde ese día toma ese monto, sin cambiar la suma."""
        p = next(p for p in pedidos if p["medio"] == medio and p["fecha"].day >= dia and "fijo" not in p)
        sobra = p["total"] - total
        for q in pedidos:
            if sobra == 0:
                break
            if q is not p and q["medio"] == medio and "fijo" not in q:
                paso = 100 if sobra > 0 else -100
                q["total"] += paso
                sobra -= paso
        p["total"], p["fijo"] = total, True
        return p

    sin_cobro = elegir("efectivo", 4900, 9)     # marcado «pagado» sin cobro
    devuelto = elegir("tarjeta", 8200, 16)      # se devolverán 36,00

    # 2) lo que la pasarela cobró: un cobro por pedido pagado, menos el que no se cobró,
    #    más un cobro que la tienda nunca anotó
    cobros = []
    for i, p in enumerate(pedidos):
        if p is sin_cobro:
            continue
        cobros.append({"cobro": f"PE-{0xD10000 + i * 37:06X}", "pedido": p["pedido"], "fecha": p["fecha"],
                       "medio": p["medio"], "tipo": "venta", "bruto": p["total"],
                       "comision": comision(p["medio"], p["total"])})
    cobros.append({"cobro": "PE-D14F9A", "pedido": pendiente, "fecha": date(2027, 12, 14), "medio": "tarjeta",
                   "tipo": "venta", "bruto": 6400, "comision": comision("tarjeta", 6400)})
    cobro_dev = next(c for c in cobros if c["pedido"] == devuelto["pedido"])
    cobros.append({"cobro": cobro_dev["cobro"], "pedido": devuelto["pedido"], "fecha": date(2027, 12, 17),
                   "medio": "tarjeta", "tipo": "devolucion", "bruto": -3600, "comision": 0})
    cobros.append({"cobro": "PE-C41B07", "pedido": "BT-1188", "fecha": date(2027, 12, 21), "medio": "tarjeta",
                   "tipo": "contracargo", "bruto": -7200, "comision": 1500})
    cobros.sort(key=lambda c: c["fecha"])
    for c in cobros:
        c["neto"] = c["bruto"] - c["comision"]
        c["abono"] = abono(c["fecha"])
        c["liquidacion"] = f"LIQ-{c['abono']:%Y%m%d}"
    # 3) las 41 autorizaciones del ataque del 12-12, anuladas el 13 sin captura
    anuladas = [{"cobro": f"PE-AT{n:04d}", "pedido": "", "fecha": date(2027, 12, 13), "medio": "tarjeta",
                 "tipo": "anulada", "bruto": 100, "comision": 0, "neto": 0, "abono": None,
                 "liquidacion": ""} for n in range(1, 42)]

    # 4) el extracto del banco: un depósito por liquidación, hasta el 31-12
    banco = {}
    for c in cobros:
        if c["abono"] <= date(2027, 12, 31):
            banco[c["liquidacion"]] = banco.get(c["liquidacion"], 0) + c["neto"]
    depositos = [{"fecha": date(int(k[4:8]), int(k[8:10]), int(k[10:12])), "glosa": f"PASARELA EJEMPLO {k}",
                  "monto": v} for k, v in sorted(banco.items())]
    pedidos.append({"pedido": pendiente, "fecha": date(2027, 12, 14), "medio": "tarjeta", "total": 6400,
                    "estado": "pendiente"})
    pedidos.sort(key=lambda p: p["pedido"])
    return pedidos, cobros + anuladas, depositos

def dinero(centavos):
    return f"{centavos / 100:.2f}"

def escribir(nombre, columnas, filas):
    with open(nombre, "w", newline="", encoding="utf-8") as f:
        w = csv.writer(f)
        w.writerow(columnas)
        w.writerows(filas)

if __name__ == "__main__":
    pedidos, pasarela, banco = generar()
    escribir("pedidos.csv", ["pedido", "fecha", "medio", "total", "estado"],
             [[p["pedido"], p["fecha"], p["medio"], dinero(p["total"]), p["estado"]] for p in pedidos])
    escribir("pasarela.csv", ["fecha", "cobro", "pedido", "tipo", "medio", "bruto", "comision", "neto", "liquidacion"],
             [[c["fecha"], c["cobro"], c["pedido"], c["tipo"], c["medio"], dinero(c["bruto"]),
               dinero(c["comision"]), dinero(c["neto"]), c["liquidacion"]] for c in pasarela])
    escribir("banco.csv", ["fecha", "glosa", "monto"],
             [[d["fecha"], d["glosa"], dinero(d["monto"])] for d in banco])
    pagados = [p for p in pedidos if p["estado"] == "pagado"]
    print(f"pedidos.csv: {len(pedidos)} filas; {len(pagados)} pagados por {sum(p['total'] for p in pagados) / 100:.2f}")
    print(f"pasarela.csv: {len(pasarela)} filas")
    print(f"banco.csv: {len(banco)} depositos por {sum(d['monto'] for d in banco) / 100:.2f}")
```

Ejecútalo:

```
python pp09_datos.py
```

1. Abre `pedidos.csv`, `pasarela.csv` y `banco.csv` en tu hoja de cálculo. Si tu computadora usa la coma como separador decimal, al importar indica que el decimal es el punto.
2. En una columna nueva de `pasarela`, busca cada `pedido` en `pedidos` (función de búsqueda, como `BUSCARV` o `XLOOKUP`).
3. Agrupa el neto de la pasarela por `liquidacion` y compáralo con los depósitos del banco.
4. **Opcional, pide cuenta gratuita:** si quieres ver un archivo real de una pasarela del mercado, usa el modo de prueba de una (por ejemplo, [Stripe](https://docs.stripe.com/reports)): crea una cuenta, haz tres o cuatro pagos con sus tarjetas de prueba y descarga la lista de pagos en CSV desde el panel. Nunca uses tarjetas reales. Crúzalo con una lista de pedidos inventada.

**Qué observar:** la columna que permite emparejar cada pago con su pedido es la referencia que tú enviaste; sin ella solo quedan monto y fecha. Además, cada línea trae la comisión descontada, y las líneas negativas no son errores: son devoluciones y contracargos.

## Las partidas que no cuadran y cómo se investigan

Una partida pendiente no se borra ni se «ajusta» con un número: se investiga con un orden fijo y se le deja fecha de seguimiento.

*Diagrama: **Cómo se investiga una partida.** Cada paso descarta una causa; la mayoría se resuelve en los tres primeros. Solo lo que sobrevive a los cuatro primeros va a reclamo.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/09-conciliacion.html#09-diagrama-5))

Así quedó diciembre cuando Rebeca y Jacinta terminaron. Si hiciste el primer laboratorio, compara:

| Concepto | Monto |
|---|---|
| Pedidos pagados según la tienda (412) | 18 540,00 |
| Pedido `BT-1351` marcado pagado sin cobro (efectivo) | −49,00 |
| Cobro `PE-D14F9A` sin pedido marcado (`BT-1392`) | +64,00 |
| Comisiones de 412 ventas | −693,78 |
| Devolución parcial de `BT-1429` | −36,00 |
| Contracargo de `BT-1188` (72,00) y su cargo (15,00) | −87,00 |
| En tránsito al 31-12 (35 ventas, neto) | −1 469,33 |
| **Depositado en diciembre** | **16 268,89** |

Y esto es lo que descubrieron en cada caso:

- **`BT-1351`** era un pago en efectivo en Farmacias Ejemplo. La referencia se creó el 9 y venció a las 48 horas sin que nadie pagara. Alguien lo marcó como pagado a mano tras recibir la foto de un comprobante, y salió el paquete. Jacinta escribe a la clienta y quita el botón de «marcar pagado» a mano.
- **`BT-1392`**: el cliente pagó, pero el complemento de la tienda contestó `200` al aviso **antes** de guardarlo, falló al escribir y la pasarela no reintentó. Se corrige guardando primero y respondiendo después, como explica [Backend y APIs, cap. 17](https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html), y revisando cada día los cobros sin pedido.
- **`BT-1429`**: un jarrón llegó roto y Jacinta devolvió 36,00 desde el panel de la pasarela. La tienda nunca lo supo.
- **`BT-1188`**: venta de noviembre. El cliente dice que no recibió el paquete (motivo de disputa de «no recibido», código Visa 13.1). 3-D Secure **no** protege de esto: se defiende con la guía de envío y la firma de entrega.
- **En tránsito:** las ventas del 30 y 31 caen el 3 y el 4 de enero. No hay nada que arreglar, solo anotarlo.

Los **41** cobros de 1,00 del ataque del 12 de diciembre ([cap. 8](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html)) aparecen en el reporte de transacciones como `anulada`: nunca se capturaron, así que no hay comisión ni depósito. Sirven de recordatorio: el reporte de transacciones y el archivo de liquidación no son lo mismo.

Las comisiones merecen su propio control, porque son la partida más grande. Sobre 18 555,00 cobrados en diciembre fueron **693,78**, es decir 3,74 %:

| Medio | Ventas | Cobrado | Comisión |
|---|---|---|---|
| Tarjeta nacional | 251 | 11 314,00 | 460,13 |
| Tarjeta extranjera | 12 | 690,00 | 37,41 |
| Billetera | 58 | 2 610,00 | 106,16 |
| PagoAhora | 52 | 2 236,00 | 20,08 |
| Efectivo con referencia | 21 | 809,00 | 25,20 |
| Paga Luego | 18 | 896,00 | 44,80 |

Con la tarifa de tarjeta nacional para todo, como en la comparación del [capítulo 2](https://aaramirez.github.io/pasarelas-de-pago/02-pasarela-psp-y-agregador.html), serían 754,63 redondeando venta por venta (el capítulo 2 estimó 753,96 sobre 18 540,00 y sin redondear cada una): PagoAhora y el efectivo bajan el promedio. Rebeca recalcula cada comisión con la tarifa del contrato (3,40 % + 0,30, redondeando **por transacción**) y la compara con la del archivo. Un cobro de 45,00 en tarjeta nacional deja 1,83.

### Práctica (en la terminal): Un conciliador de tres archivos en Python

Con los CSV de la práctica anterior en la misma carpeta, guarda esto como `pp09_conciliar.py`:

```
# Cruza pedidos.csv, pasarela.csv y banco.csv de diciembre y arma el puente.
import csv
from decimal import Decimal

def leer(nombre):
    with open(nombre, encoding="utf-8") as f:
        return list(csv.DictReader(f))

pedidos = leer("pedidos.csv")
pasarela = [f for f in leer("pasarela.csv") if f["tipo"] != "anulada"]   # sin captura no hay dinero
banco = leer("banco.csv")

ventas = {f["pedido"]: f for f in pasarela if f["tipo"] == "venta"}
pagados = {p["pedido"]: p for p in pedidos if p["estado"] == "pagado"}
depositos = {d["glosa"].split()[-1]: Decimal(d["monto"]) for d in banco}

def suma(filas, campo):
    return sum((Decimal(f[campo]) for f in filas), Decimal("0"))

print("1) Pedidos marcados pagados sin ningún cobro")
sin_cobro = [p for n, p in pagados.items() if n not in ventas]
for p in sin_cobro:
    print("  ", p["pedido"], p["medio"], p["total"])

print("2) Cobros sin pedido pagado en la tienda")
sin_pedido = [v for n, v in ventas.items() if n not in pagados]
for v in sin_pedido:
    print("  ", v["pedido"], v["cobro"], v["bruto"])

print("3) Devoluciones y contracargos que descuenta la pasarela")
ajustes = [f for f in pasarela if f["tipo"] in ("devolucion", "contracargo")]
for a in ajustes:
    print("  ", a["tipo"], a["pedido"], "neto", a["neto"])

print("4) Líneas que todavía no llegan al banco")
transito = [f for f in pasarela if f["liquidacion"] not in depositos]
print("  ", len(transito), "líneas por", suma(transito, "neto"))

print("5) Depósitos que no coinciden con su liquidación")
malos = 0
for liq, monto in depositos.items():
    lineas = suma([f for f in pasarela if f["liquidacion"] == liq], "neto")
    if lineas != monto:
        malos += 1
        print("  ", liq, "archivo", lineas, "banco", monto)
print("  ", "ninguno" if not malos else f"{malos} con diferencia")

comisiones = suma([f for f in pasarela if f["tipo"] == "venta"], "comision")
puente = [
    ("Pedidos pagados según la tienda", suma(pagados.values(), "total")),
    ("- pedidos pagados sin cobro", -suma(sin_cobro, "total")),
    ("+ cobros sin pedido pagado", suma(sin_pedido, "bruto")),
    ("- comisiones de las ventas", -comisiones),
    ("+ devoluciones y contracargos (neto)", suma(ajustes, "neto")),
    ("- en tránsito al 31 de diciembre", -suma(transito, "neto")),
]
print()
total = Decimal("0")
for nombre, valor in puente:
    total += valor
    print(f"{nombre:40s}{valor:12.2f}")
real = sum(depositos.values())
print(f"{'= depósito esperado':40s}{total:12.2f}")
print(f"{'depósito real del banco':40s}{real:12.2f}")
print("Diferencia sin explicar:", total - real)
```

```
python pp09_conciliar.py
```

1. Lee las cinco listas en orden y localiza cada caso en los CSV.
2. Cambia en `banco.csv` un depósito en 1,00 y vuelve a ejecutar.
3. Elimina una línea de `pasarela.csv` y mira en qué lista aparece.

**Qué observar:** la última línea dice «Diferencia sin explicar: 0.00». Al tocar un depósito, el paso 5 señala la liquidación exacta: cuadrar primero por liquidación y después por pedido acota el problema.

> **Un caso real.** Un comercio de la región cuadraba sus ventas sumando los depósitos del mes y comparándolos con la suma de pedidos, con una «tolerancia» de unos pocos puntos que atribuía a comisiones. Al cruzar por referencia encontró pedidos despachados sin cobro que la tolerancia escondía desde hacía meses. Una diferencia que entra en el margen no está explicada.

> **En la práctica.** Si trabajas en finanzas, pide el archivo por liquidación y no solo el extracto. Si atiendes comercios, pregunta qué guardan de cada cobro y quién revisa los cobros sin pedido. Si eres de producto o tecnología, la referencia del pedido debe viajar desde el primer día: añadirla después no sirve para lo que ya se vendió.

**Lo que te llevas:** Conciliar es seguir una referencia desde el pedido hasta el banco: si viaja completa, el cuadre se hace solo; si se pierde, alguien lo hace a mano.

### Pruébate

- **¿Por qué no basta con comparar el total vendido con el total depositado?**
  Respuesta: Porque las comisiones, las devoluciones, los contracargos y las fechas se mezclan, y dos errores pueden compensarse sin que se note.
- **¿Qué es dinero en tránsito?**
  Respuesta: Ventas capturadas en un periodo cuyo depósito cae en el siguiente, por el plazo D+2 hábil y los fines de semana.
- **¿Por qué el contracargo de una venta de noviembre aparece en el cuadre de diciembre?**
  Respuesta: Porque la pasarela lo descuenta de una liquidación cuando ocurre, no cuando se vendió.
- **¿Por qué monto y fecha son una referencia débil?**
  Respuesta: Porque varias ventas del mismo día tienen el mismo monto y no se sabe cuál es cuál.
- **¿Deben aparecer en el archivo de liquidación las autorizaciones anuladas?**
  Respuesta: No: nunca se capturó dinero. Sí pueden aparecer en el reporte de transacciones.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un archivo **camt.053** y en qué se parece a un extracto en PDF?
   Pista: busca «ISO 20022 camt.053 bank to customer statement».
2. ¿Qué significa que un sistema contable lleve cuentas por **devengo** (*accrual*) y no por caja?
   Pista: busca «principio de devengo».
3. ¿Qué es una **retención de impuestos** en la fuente y quién la declara?
   Pista: busca «retención en la fuente ventas con tarjeta» en tu país.
4. ¿Qué es el **redondeo bancario** y en qué se diferencia del redondeo «medio hacia arriba»?
   Pista: busca «redondeo al par más cercano».

### Para saber más

- [Stripe: reportes (en inglés)](https://docs.stripe.com/reports) · referencia
- [Stripe: conciliación de pagos a la cuenta (en inglés)](https://docs.stripe.com/reports/payout-reconciliation) · referencia
- [Adyen: reporte de detalle de liquidación (en inglés)](https://docs.adyen.com/reporting/settlement-reconciliation/transaction-level/settlement-details-report/) · referencia
- [Python: el módulo csv](https://docs.python.org/3/library/csv.html) · documentación
