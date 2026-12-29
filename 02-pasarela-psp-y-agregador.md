---
titulo: "Pasarela, PSP, agregador y orquestador: quién es quién"
curso: "Pasarelas de pago"
posicion: "Capítulo 02 de 11"
url: https://aaramirez.github.io/pasarelas-de-pago/02-pasarela-psp-y-agregador.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Pasarela, PSP, agregador y orquestador: quién es quién

*Lunes 6 de septiembre de 2027. Jacinta quiere cobrar con tarjeta antes de octubre y encuentra cuatro clases de proveedores que dicen hacer lo mismo. La diferencia está en quién firma el contrato.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/pasarelas-de-pago/02-pasarela-psp-y-agregador.html.

Lunes 6 de septiembre de 2027. **Jacinta Albornoz** tiene el catálogo listo, las fotos de sus piezas y la cuenta del negocio en Banco Ejemplo (`11-0061229-7`). Le falta cobrar. Busca «pasarela de pagos» y aparecen ofertas que mezclan las mismas palabras: unas cobran una mensualidad, otras un porcentaje por venta, unas piden un contrato con un banco y otras dicen «empieza hoy». Ella quiere una respuesta antes de octubre.

La pregunta que ordena todo no es técnica. Es **quién firma el contrato con el adquirente**, porque de ahí salen quién asume el riesgo y por dónde llega el dinero.

## La pasarela pura: el cable entre la tienda y su adquirente

Antes de leer las definiciones, ubica los contratos de cada modelo. Si te equivocas, mejor: ahí está lo que este capítulo quiere enseñar.

> **Laboratorio interactivo: ¿Quién tiene el contrato?**
>
> Elige un modelo y arrastra (o toca) cada participante a la casilla que te parece: quién firma con el adquirente, quién responde ante la red, quién paga si el comercio desaparece con reclamos pendientes y quién le deposita a la tienda. Después pulsa «Comprobar».
>
> Toca un participante y luego una casilla, o arrástralo. Un mismo participante puede ir en varias casillas.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/02-pasarela-psp-y-agregador.html#02-lab-2

> **Imagínalo así.** Una pasarela pura es como el cable que conecta una caja registradora con el banco: lleva y trae mensajes de forma segura, pero no es dueña del dinero ni de la relación. El contrato para cobrar con tarjeta lo firma la tienda con su banco.

La **pasarela de pagos** pura (*payment gateway*) recibe los datos de pago de la tienda, los protege, los envía al **adquirente** (*acquirer*, el banco o la entidad que tiene el contrato con el comercio) y devuelve la respuesta. No toca el dinero. La tienda firma dos contratos: uno con la pasarela, por el servicio técnico, y otro con su adquirente, que le asigna un **número de afiliación** (**MID**, *Merchant Identification Number*, identificador de comercio) y le cobra la **tasa de descuento** (lo que el adquirente retiene de cada venta; su composición está en [Puntos de venta, cap. 2](https://aaramirez.github.io/puntos-de-venta/02-adquirencia.html)).

*Diagrama: **La pasarela pura en una venta.** La pasarela lleva los mensajes; el adquirente tiene el contrato con la tienda y le deposita el dinero. Mira que la flecha del abono no pasa por la pasarela.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/02-pasarela-psp-y-agregador.html#02-diagrama-1))

En el curso, así trabajan **Hogar Ejemplo** y la panadería de Clotilde Mejías, que en enero de 2028 abrirá su tienda en línea con Pasarela Ejemplo sobre el contrato que ya tiene con Adquirencia Ejemplo. La tarifa de pasarela pura de Pasarela Ejemplo es **25,00 al mes más 0,10 por transacción**, y aparte va la tasa del adquirente.

## El proveedor de servicios de pago (PSP): pasarela, adquirencia y liquidación en un solo contrato

> **Imagínalo así.** En vez de contratar por separado la luz, el agua y el gas, alquilas un local «con servicios incluidos». Pagas un solo recibo y no te enteras de cómo se arma por dentro.

El **proveedor de servicios de pago**, o **PSP** (*payment service provider*), junta en un contrato varias funciones: la pasarela, el vínculo con un adquirente (o él mismo actúa como adquirente), la **liquidación** (el movimiento del dinero) y los reportes. La tienda recibe un solo abono, un solo informe y una sola tarifa, por lo general un porcentaje más un monto fijo por venta.

*Diagrama: **Un solo contrato.** Arriba, los dos contratos que la tienda tendría con una pasarela pura. Abajo, el PSP que los agrupa: la tienda firma una vez y el PSP se encarga del adquirente.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/02-pasarela-psp-y-agregador.html#02-diagrama-2))

Cuando el PSP hace que la tienda no necesite contrato propio con el adquirente, actúa como **facilitador** (o agregador), que es el siguiente modelo. Algunos PSP grandes ofrecen a comercios grandes una cuenta propia con adquirencia incluida; la forma concreta depende del contrato, así que conviene leerlo.

## El agregador o facilitador de pagos: el comercio que vende bajo el contrato de otro

> **Imagínalo así.** En una feria de artesanos hay una sola caja. El organizador tiene el permiso ante la ciudad y cada puesto vende bajo ese permiso. Si un puesto estafa a alguien, quien responde ante la ciudad es el organizador.

El **facilitador de pagos** (*payment facilitator*, el término de las reglas de las redes), también llamado **agregador**, firma **un contrato maestro** con un adquirente y da de alta bajo él a muchos comercios pequeños, los **subcomercios** (*submerchants* o *sponsored merchants*, comercios patrocinados). La tienda no necesita su propio contrato con el adquirente, por eso puede empezar en pocos días.

A cambio, el facilitador responde por cada subcomercio ante su adquirente, así que revisa quién entra, vigila lo que vende y puede retener dinero. El adquirente sigue respondiendo ante la red por todo. Las redes exigen, además, que un subcomercio que crece mucho firme un contrato directo con un adquirente; el umbral lo fija cada red y cada región.

*Diagrama: **Un contrato maestro y muchos subcomercios.** La red trata con el adquirente; el adquirente, con el facilitador; y el facilitador, con cada tienda. Las líneas son responsabilidad, de arriba hacia abajo.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/02-pasarela-psp-y-agregador.html#02-diagrama-3))

Este es el modelo que Jacinta elige: Pasarela Ejemplo actúa como **facilitador** (PSP) y Barro y Telar queda como subcomercio bajo su contrato maestro con Adquirencia Ejemplo. Para el alta, Pasarela Ejemplo le pide:

- el registro del negocio;
- un documento de identidad de Jacinta;
- la cuenta bancaria donde quiere cobrar;
- un sitio con las políticas de envío y devolución visibles.

El objetivo de esos papeles es **conocer al cliente y al negocio** (en inglés, *KYC*, *Know Your Customer*, y *KYB*, *Know Your Business*): quién vende, qué vende y si el nombre no aparece en listas de comercios dados de baja por fraude (las redes mantienen registros así). Jacinta declara un volumen de **3 000,00 al mes**.

El **miércoles 8 de septiembre**, **Casilda Ochoa**, gerenta de riesgo y afiliación de Pasarela Ejemplo, aprueba el alta. Barro y Telar recibe el identificador de subcomercio **`PEJ-SUB-004127`** y el **MCC** (*Merchant Category Code*, código de categoría del comercio) **5970**, que corresponde a tiendas de materiales de arte y manualidades. No se le retiene una reserva al inicio, pero durante los primeros 90 días cada pedido tiene un **límite de 1 000,00**.

*Diagrama: **El alta de un subcomercio.** La tienda entrega documentos, el facilitador los revisa y decide: aprueba, pide más o rechaza. La aprobación queda registrada con un identificador y con los límites iniciales.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/02-pasarela-psp-y-agregador.html#02-diagrama-4))

La tarifa de Barro y Telar como subcomercio es **3,40 % más 0,30** por venta con tarjeta nacional, **1,50 % adicional** con tarjeta extranjera, sin mensualidad, con abono a la cuenta en **D+2 hábil** (dos días hábiles después de la captura) a las 11:00. Qué puede hacer un ***marketplace*** (mercado en línea donde venden varios vendedores bajo una plataforma) que cobra por otros está en el capítulo [10](https://aaramirez.github.io/pasarelas-de-pago/10-agregadores-y-marketplaces.html).

*Diagrama: **El dinero con facilitador.** Las flechas continuas son mensajes de la venta y las punteadas, dinero. El adquirente no le abona a la tienda: le entrega el dinero a Pasarela Ejemplo, que descuenta su comisión y abona a Barro y Telar en D+2 hábil. Compáralo con la figura de la pasarela pura.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/02-pasarela-psp-y-agregador.html#02-diagrama-6))

## El orquestador: una capa encima de varias pasarelas y adquirentes

> **Imagínalo así.** Un despachador de taxis no tiene taxis propios. Recibe tu pedido y lo manda al que esté libre, más cerca o más barato. Si uno se avería, llama a otro.

El **orquestador de pagos** (*payment orchestrator*) es una capa de software que se conecta con **varias** pasarelas, adquirentes y medios de pago y decide por cuál mandar cada cobro, según el país, el monto, el costo o la tasa de aprobación. La tienda integra una sola vez. El orquestador normalmente **no es adquirente ni tiene el dinero**: cada proveedor que está detrás sigue con su contrato con la tienda. Spreedly y Primer son ejemplos públicos de este tipo de producto.

*Diagrama: **Una conexión, varios caminos.** El orquestador recibe el cobro y elige entre dos adquirentes y un medio local. Si el primero falla, puede probar con el segundo. El enrutamiento a fondo está en el capítulo [11](https://aaramirez.github.io/pasarelas-de-pago/11-orquestacion-y-aprobacion.html).* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/02-pasarela-psp-y-agregador.html#02-diagrama-5))

A Barro y Telar no le hace falta todavía: tiene una sola pasarela y un solo país. Empieza a tener sentido cuando hay varios países, varios adquirentes o un volumen que justifique el costo.

## Ejemplos públicos del mercado y lo que ofrece cada modelo

Estas empresas aparecen solo como ejemplos públicos, sin recomendarlas. Muchas ofrecen más de un modelo, así que lee qué contrato firmas, no cómo se presentan. En la tabla, **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) es la puerta por la que un programa usa el servicio, y el ***checkout*** es la página de pago.

| Ejemplo | Cómo suele presentarse | Qué mirar |
|---|---|---|
| [Stripe](https://docs.stripe.com/payments/checkout) | PSP con página de pago, campos incrustados y API; producto aparte para *marketplaces* | países donde opera y tipo de cuenta |
| [Adyen](https://docs.adyen.com/online-payments/) | PSP y adquirente en varios países, orientado a empresas medianas y grandes | requisitos mínimos de volumen y contrato |
| Mercado Pago | agregador en América Latina, con enlaces de pago y *checkout* | plazo de abono y reglas de retención |
| PayPal y Braintree | billetera y pasarela | qué parte es billetera y qué parte pasarela |
| dLocal | pagos locales para vender a países emergentes | qué medios locales cubre en cada país |
| Spreedly, Primer | orquestadores | con qué pasarelas y adquirentes se conectan |

Y así queda el modelo, resumido:

|  | Pasarela pura | PSP o facilitador | Orquestador |
|---|---|---|---|
| Contrato con el adquirente | la tienda | el PSP (la tienda es subcomercio) | la tienda, con cada uno |
| Quién deposita el dinero | el adquirente | el PSP | cada adquirente |
| Tiempo de alta habitual | semanas | días | semanas |
| Lo que cambia la tienda | un proveedor técnico | todo en un paquete | una sola integración para varios |

## Cómo elige un comercio: costo, plazos de pago, países, medios de pago y riesgo

Jacinta compara tres cosas y deja dos para después.

**Costo.** Con pasarela pura debería firmar además con un adquirente. Adquirencia Ejemplo le cotiza, en este ejemplo, **3,00 %** por una tienda en línea nueva (es más alta que la de la panadería, 2,70 % con crédito en el mostrador, porque en línea no hay tarjeta presente). Pide además unas tres semanas de alta. La cuenta a 3 000,00 al mes, con pedidos de 45,00 (unos 67 pedidos) y todas las tarjetas nacionales:

| Modelo | Cuenta del mes | Costo |
|---|---|---|
| Facilitador | 3,40 % de 3 015,00 = 102,51; más 67 × 0,30 = 20,10 | **122,61** |
| Pasarela pura | 25,00; más 67 × 0,10 = 6,70; más 3,00 % de 3 015,00 = 90,45 | **122,15** |

A ese volumen cuestan casi lo mismo. El facilitador, además, la deja vender en dos días, sin mensualidad. Si la tienda llega a 412 pedidos por 18 540,00 en un mes, la pasarela pura costaría **622,40** y el facilitador **753,96**: 131,56 menos al mes. Por eso la decisión se revisa cuando el volumen cambia.

**Plazo de pago.** El facilitador abona en D+2 hábil; el adquirente de la panadería, al día hábil siguiente (T+1). Con ventas de 3 000,00 al mes, un día de diferencia es poco; con 300 000,00, es flujo de caja que importa.

**Países y medios.** Barro y Telar vende en un país. El facilitador trae billeteras, PagoAhora, efectivo con referencia y «compra ahora, paga después» sin más contratos (capítulo [6](https://aaramirez.github.io/pasarelas-de-pago/06-otros-medios-de-pago.html)).

**Riesgo.** Con el facilitador, él responde ante el adquirente y puede frenar la cuenta o retener dinero si ve algo raro. Con contrato propio, el riesgo y la negociación son de la tienda.

> **Laboratorio interactivo: ¿Qué modelo le sirve?**
>
> Mueve el tamaño de la tienda, el pedido promedio, el porcentaje de tarjetas extranjeras, los países y los medios de pago que necesita. Mira cuánto costaría cada modelo al mes y cuál cumple lo que pides. Los precios de la pasarela pura y del orquestador son de ejemplo.
>
> Supuestos. Pasarela pura: 25,00 al mes, 0,10 por transacción y 3,00 % de tasa del adquirente (1,00 % adicional si la tarjeta es extranjera). Facilitador: la tarifa de Pasarela Ejemplo, 3,40 % + 0,30 (1,50 % adicional extranjera). Orquestador (precios de ejemplo): 300,00 al mes, dos conexiones de 25,00, 0,10 por transacción y 2,50 % (0,50 % adicional extranjera).
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/02-pasarela-psp-y-agregador.html#02-lab-1

### Práctica (en la terminal): Encuentra el punto donde conviene cambiar de modelo

En la carpeta `pasarelas-de-pago` del [cap. 1](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html), activa el entorno:

```
# Windows (PowerShell)
cd $HOME\pasarelas-de-pago
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/pasarelas-de-pago
source .venv/bin/activate
```

Guarda este programa como `cap02_modelos.py`. Los precios son de ejemplo.

```
# Costo mensual de dos modelos para una tienda en línea (en dólares).
import sys
from decimal import Decimal as D, ROUND_HALF_UP

def c(x):
    return x.quantize(D("0.01"), ROUND_HALF_UP)

def facilitador(n, ventas, extr):
    return c(ventas * D("0.034") + n * D("0.30") + extr * D("0.015"))

def pasarela_pura(n, ventas, extr, tasa=D("0.030")):
    return c(D("25") + n * D("0.10") + ventas * tasa + extr * D("0.010"))

ticket = D(sys.argv[1]) if len(sys.argv) > 1 else D("45")
extranjeras = D(sys.argv[2]) / 100 if len(sys.argv) > 2 else D("0")

print("pedidos  ventas     facilitador  pasarela pura  conviene")
for n in [20, 40, 64, 67, 100, 151, 412, 900]:
    v = ticket * n
    ext = v * extranjeras
    f, p = facilitador(n, v, ext), pasarela_pura(n, v, ext)
    mejor = "facilitador" if f <= p else "pasarela pura"
    print(f"{n:>7}  {v:>9}  {f:>11}  {p:>13}  {mejor}")
```

```
python cap02_modelos.py
python cap02_modelos.py 90
python cap02_modelos.py 45 30
```

1. Busca en la primera tabla la fila donde cambia la respuesta.
2. Compara el resultado con un pedido promedio de 90,00: ¿cambia a la misma cantidad de pedidos o antes?

**Qué observar:** con un pedido promedio de 45,00 la pasarela pura empieza a ser más barata a partir de unos 66 pedidos; con 90,00, antes, porque pesa más el porcentaje y menos la mensualidad. Con 30 % de ventas extranjeras el punto se mueve otra vez. El programa no cuenta el tiempo de alta, ni la diferencia de plazo de abono, ni el trabajo de conciliar dos reportes.

### Práctica (en el navegador): Lee lo que te cobrarían de verdad y busca tu categoría

Usa páginas públicas sin cuenta.

1. Abre la [página de precios de Stripe](https://stripe.com/pricing), solo como ejemplo, y apunta cuántos componentes distintos tiene la tarifa: porcentaje, monto fijo, recargo internacional, cargos por devolución o disputa.
2. Abre la [lista de categorías de comercio](https://docs.stripe.com/issuing/categories) y busca `5970`.
3. Busca la categoría de un negocio que conozcas y anota su código.

**Qué observar:** la tarifa casi nunca es un solo número, y la versión de la página depende del país desde el que la abras. El 5970 aparece como tiendas de materiales de arte y manualidades; el código de categoría puede cambiar la tasa que pagas y las reglas que te aplican.

> **En la práctica.** Cuando ayudes a un comercio a elegir, pregunta en este orden: ¿cuánto vende y en cuántos pedidos?, ¿en qué países?, ¿qué medios de pago piden sus clientes?, ¿cuándo necesita el dinero?, ¿qué pasa si le congelan la cuenta? La tecnología se elige después: la contestación a la última pregunta suele pesar más que medio punto de comisión.

> **Un caso real.** Un comercio pequeño de la región vendía boletos de una rifa con un agregador y, de un día para otro, tuvo un pico de ventas muy por encima de lo declarado. El agregador retuvo los fondos mientras pedía comprobantes. El negocio no había avisado y tampoco había leído la cláusula de retención. La solución fue comunicar la campaña antes, entregar la documentación y revisar el límite.

**Lo que te llevas:** Antes de elegir tecnología se elige modelo: quién firma con el adquirente decide quién asume el riesgo y quién le paga al comercio.

### Pruébate

- **¿Quién firma con el adquirente en el modelo de facilitador?**
  Respuesta: El facilitador firma un contrato maestro; cada tienda es subcomercio bajo ese contrato.
- **¿Qué hace una pasarela pura con el dinero?**
  Respuesta: Nada: solo lleva los mensajes. El dinero va del adquirente a la cuenta del comercio.
- **¿Qué pide Pasarela Ejemplo para afiliar a Barro y Telar?**
  Respuesta: Registro del negocio, identidad de la dueña, cuenta bancaria y un sitio con políticas de envío y devolución visibles.
- **¿Para qué sirve un orquestador?**
  Respuesta: Para conectar una sola vez y enrutar cada cobro entre varias pasarelas o adquirentes; no tiene el dinero.
- **¿Por qué el facilitador puede retener fondos o rechazar un alta?**
  Respuesta: Porque responde ante su adquirente por lo que hace cada subcomercio: el riesgo es suyo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué distingue un MCC de alto riesgo y por qué algunas categorías no se aceptan?
   Pista: busca «high-risk MCC».
2. ¿Cuánto tiempo permanece un comercio en MATCH, la lista de comercios dados de baja que mantiene Mastercard, y cómo puede salir?
   Pista: busca «Mastercard MATCH terminated merchant».
3. ¿Qué es un *merchant of record* y en qué se diferencia de un facilitador?
   Pista: busca «merchant of record vs payment facilitator».
4. ¿Qué licencias pide la regulación de tu país a quien mueve dinero de terceros?
   Pista: mira el sitio del regulador bancario o del banco central.

### Para saber más

- [Puntos de venta, cap. 2: adquirencia y tasa de descuento](https://aaramirez.github.io/puntos-de-venta/02-adquirencia.html) · cómo se arma la tasa
- [Stripe: Connect, la solución para marketplaces (inglés)](https://docs.stripe.com/connect) · documentación de ejemplo
- [Adyen: pagos en línea (inglés)](https://docs.adyen.com/online-payments/) · documentación de ejemplo
- [Lista de categorías de comercio (MCC), inglés](https://docs.stripe.com/issuing/categories) · referencia
- [Registro de proveedores de servicios de Visa (inglés)](https://www.visa.com/splisting/) · consulta pública
