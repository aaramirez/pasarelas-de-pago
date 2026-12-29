---
titulo: "Agregadores y marketplaces: cobrar por muchos vendedores"
curso: "Pasarelas de pago"
posicion: "Capítulo 10 de 11"
url: https://aaramirez.github.io/pasarelas-de-pago/10-agregadores-y-marketplaces.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Agregadores y marketplaces: cobrar por muchos vendedores

*Miércoles 1 de marzo de 2028. Barro y Telar abre sus puertas a diez talleres. Desde hoy Jacinta ya no vende solo lo suyo: en su tienda se paga dinero que es de otros, ella decide cómo se reparte y responde por ellos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/pasarelas-de-pago/10-agregadores-y-marketplaces.html.

**Miércoles 1 de marzo de 2028.** En la portada de `barroytelar.example` aparece un nombre nuevo: **Barro y Telar Mercado**. Además de la cerámica de **Jacinta Albornoz**, hay diez talleres con su propia vitrina, entre ellos Tejidos de Valle Hondo. El cliente llena un solo carrito y paga una sola vez. Detrás de ese «una sola vez» hay una pregunta que Jacinta no se había hecho nunca: **¿de quién es el dinero que acaba de entrar?**

Un **marketplace** (mercado en línea) reúne a varios vendedores en un mismo sitio. Para cobrar así hacen falta tres cosas que en una tienda simple no existen: dar de alta a cada vendedor, **dividir** cada pago y responder si uno falla. Rebeca Salom resume la parte contable en una frase: «De cada venta de un taller, lo tuyo es la comisión, no el precio».

## La analogía del mercado de pulgas con una sola caja

> **Imagínalo así.** Un mercado de pulgas instala una caja única a la salida y la encarga a una empresa de confianza. El cliente paga todo junto; la caja custodia el dinero, anota qué puesto vendió qué y entrega a cada uno su parte. El organizador del mercado no toca ese dinero, pero fija las reglas: qué comisión se queda por el lugar y cuánto se guarda «por si alguien vuelve a reclamar». Si un vendedor desaparece y aparece un reclamo, el organizador tiene que responder por su puesto y, si no puede, la caja.

La comodidad del cliente es la responsabilidad del organizador. En internet la caja es la empresa que procesa los pagos, el organizador es la plataforma y el puesto del mercado es un **subcomercio** (*sub-merchant*): un vendedor que cobra con tarjeta bajo el contrato de otro.

*Diagrama: **Una sola caja.** El cliente paga una vez en la tienda de la plataforma, y el dinero lo recibe, lo guarda y lo reparte Pasarela Ejemplo. El contrato de adquirencia no lo firma cada taller: Pasarela Ejemplo es el facilitador y Adquirencia Ejemplo responde por todos ante la red. La línea punteada muestra quién trabaja bajo quién.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/10-agregadores-y-marketplaces.html#10-diagrama-1))

## El facilitador de pagos: el contrato maestro y los subcomercios

El **facilitador de pagos** (*payment facilitator*, también llamado agregador) firma un **contrato maestro** con un adquirente y afilia bajo él a muchos vendedores pequeños. Las redes lo registran y le exigen controles. En este caso, además, el dinero entra a Pasarela Ejemplo, que lo **salvaguarda** (lo guarda separado del suyo) y paga a cada taller. A cambio, el vendedor empieza a cobrar en días, no en semanas. El [capítulo 2](https://aaramirez.github.io/pasarelas-de-pago/02-pasarela-psp-y-agregador.html) lo comparó con la pasarela pura; [Puntos de venta, cap. 2](https://aaramirez.github.io/puntos-de-venta/02-adquirencia.html) explica la adquirencia tradicional.

En Barro y Telar Mercado hay tres niveles:

| Quién | Qué es | Responde por |
|---|---|---|
| **Pasarela Ejemplo** | Facilitador: contrato maestro con Adquirencia Ejemplo; recibe el dinero, lo salvaguarda y paga a cada taller | Todos sus subcomercios |
| **Barro y Telar** | Plataforma: capta a los vendedores y define el reparto y la reserva; no toca el dinero de ellos | Sus talleres |
| **Cada taller** | Subcomercio con su propio identificador | Sus ventas y sus envíos |

Las redes suelen fijar un tope de volumen anual por subcomercio a partir del cual este debe firmar directamente con un adquirente. La cifra cambia por red y por región, así que se consulta en las reglas vigentes.

## Afiliar subcomercios rápido sin dejar entrar a cualquiera: conocer al vendedor y su riesgo

La velocidad es la ventaja y el peligro. La técnica para no abrir la puerta a cualquiera se llama **conocer al cliente** (*Know Your Customer*, KYC) y, cuando el cliente es un negocio, **conocer al negocio** (*Know Your Business*, KYB): comprobar quién es, de dónde viene su dinero y qué vende.

**Casilda Ochoa**, gerenta de riesgo y afiliación de Pasarela Ejemplo, aprobó el *marketplace* y los diez talleres en la segunda quincena de febrero de 2028. Se le pide a cada uno identidad del responsable, cuenta bancaria a su nombre, rubro y fotos de sus productos; después se cruza contra listas de sanciones (por ejemplo la [lista de la OFAC](https://ofac.treasury.gov/sanctions-list-service), *Office of Foreign Assets Control* u Oficina de Control de Activos Extranjeros de Estados Unidos) y contra bases de comercios cerrados por riesgo (Mastercard mantiene una llamada MATCH, *Member Alert to Control High-risk Merchants* o alerta de comercios de alto riesgo). El [curso de Prevención de lavado](https://aaramirez.github.io/prevencion-de-lavado/temario.html) desarrolla el resto.

*Diagrama: **Alta de un taller.** El taller entrega datos y documentos, la plataforma los envía y Pasarela Ejemplo verifica. Hay tres respuestas posibles, no dos: aprobado, aprobado con límites (por ejemplo un tope por venta) o rechazado.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/10-agregadores-y-marketplaces.html#10-diagrama-2))

Los diez talleres de Barro y Telar Mercado, cada uno con su identificador:

| Taller | Subcomercio | Vende |
|---|---|---|
| Tejidos de Valle Hondo | `PEJ-SUB-005201` | Mantas y bolsos |
| Cestería La Quebrada | `PEJ-SUB-005202` | Canastos |
| Taller Fibra Cruda | `PEJ-SUB-005203` | Macramé |
| Cerámica El Horno Viejo | `PEJ-SUB-005204` | Vajilla |
| Cuero y Puntada | `PEJ-SUB-005205` | Cinturones y carteras |
| Madera del Cerro | `PEJ-SUB-005206` | Tablas y cucharas |
| Velas La Colmena | `PEJ-SUB-005207` | Velas de cera de abeja |
| Joyería Semilla Roja | `PEJ-SUB-005208` | Collares y aretes |
| Hilos de la Ladera | `PEJ-SUB-005209` | Bordados |
| Vidrio Aguaclara | `PEJ-SUB-005210` | Vasos soplados |

Aprobar no es el final. La plataforma sigue mirando: un taller que de repente vende diez veces más, cambia de cuenta bancaria o acumula reclamos merece una pausa antes del siguiente pago.

## Pago dividido: la comisión del marketplace y la parte de cada vendedor

El **pago dividido** (*split payment*) reparte el cobro en el mismo momento en que se hace: el cliente paga una vez y la pasarela anota cuánto es de cada quién. La comisión de la plataforma es del **15 %** de cada venta. La tarifa de la pasarela (3,40 % + 0,30) sale de la parte de la plataforma: el taller sabe desde el primer día lo que recibe.

*Diagrama: **Una venta de 45,00.** ① El cliente paga; ② la plataforma pide el cobro con el reparto; ③ la pasarela anota 6,75 para la plataforma y 38,25 para el taller; ④ aparta el 10 % del taller como reserva; ⑤ paga al taller el martes; ⑥ la comisión de la plataforma queda, menos la tarifa; ⑦ a los 60 días libera la reserva.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/10-agregadores-y-marketplaces.html#10-diagrama-3))

| Concepto | Monto |
|---|---|
| Venta | 45,00 |
| Comisión de la plataforma (15 %) | 6,75 |
| Tarifa de la pasarela (sale de la comisión) | 1,83 |
| Le queda a la plataforma | 4,92 |
| Parte del taller | 38,25 |
| Reserva (10 % de la parte del taller) | 3,83 |
| Pago del martes al taller | 34,42 |

Cuando un carrito mezcla productos de dos talleres, el reparto se hace por línea, y el envío también se asigna: a quien despacha. Lo que conviene escribir en el contrato antes de la primera venta es quién paga la tarifa en una devolución, cuál es el reparto si se devuelve un solo producto y qué pasa con la comisión.

> **Laboratorio interactivo: La tienda se vuelve marketplace**
>
> Mueve el precio y el día de una venta para ver cómo se reparte y cuándo llega cada parte. Después suma los talleres y mira la semana completa.
>
> Primero una venta: mira cómo se reparte y cuándo llega el dinero. Después suma talleres y mira la semana del 6 al 10 de marzo de 2028 (cifras simuladas).
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/10-agregadores-y-marketplaces.html#10-lab-1

## Pagos a vendedores: plazos, retenciones y reservas para contracargos

El dinero no sale en cuanto entra. Pasarela Ejemplo paga a cada taller **los martes** lo capturado de lunes a viernes de la semana anterior, según las reglas que fijó Barro y Telar: para entonces los fondos del viernes ya llegaron (D+2, el segundo día hábil). Pagar con menos frecuencia da tiempo para detectar problemas; pagar más seguido gusta a los talleres.

Además, Pasarela Ejemplo **aparta una reserva** (*reserve*), la que definió la plataforma: el 10 % de la parte del taller durante 60 días. Es dinero del taller, guardado para cubrir devoluciones y contracargos que llegan tarde. Se llama **reserva rotativa** (*rolling reserve*) porque cada semana entra una parte nueva y sale la que cumplió su plazo.

*Diagrama: **El recorrido del dinero de una venta.** Captura el miércoles 8 de marzo, fondos el viernes, pago al taller el martes 14 y, 60 días después de la captura, la reserva: el plazo se cumple el domingo 7 de mayo y se paga el martes 9.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/10-agregadores-y-marketplaces.html#10-diagrama-4))

¿Y si un taller desaparece? La escena que ningún contrato quiere llegó con **Madera del Cerro** en mayo de 2028: desde el lunes 15 dejó de contestar (el último pago que recibió fue el del martes 9) y empezaron a llegar reclamos de pedidos cobrados y nunca enviados. Barro y Telar pidió frenar el pago del martes 16 y las reservas que faltaban por liberar, y Pasarela Ejemplo los retuvo. Los reclamos de mayo se convirtieron en **11 contracargos** que llegaron en junio y julio. La pregunta es quién pone la diferencia.

> **Laboratorio interactivo: La reserva**
>
> Mueve el porcentaje retenido y los días de retención y mira cuánto cubre el taller y cuánto pone la plataforma, y lo que cuesta esa protección a todos los demás.
>
> Madera del Cerro deja de responder el lunes 15 de mayo de 2028. La plataforma pide frenar el pago del martes 16 y las reservas pendientes, y Pasarela Ejemplo los retiene. En junio y julio llegan 11 contracargos por pedidos que nunca envió: **825,00** (660,00 de ventas y 165,00 de cargos).
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/10-agregadores-y-marketplaces.html#10-lab-2

*Diagrama: **La pérdida sube por la cadena.** La red cobra al adquirente; el adquirente, al facilitador; el facilitador, a la plataforma. Cada nivel responde por el de abajo, y por eso cada nivel tiene reservas y controles sobre el siguiente.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/10-agregadores-y-marketplaces.html#10-diagrama-5))

Con la regla de Barro y Telar (10 % y 60 días), el taller tenía 602,65 entre reserva y pago retenido, y los contracargos sumaron 825,00: **la plataforma puso 222,35**. Un porcentaje más alto o un plazo más largo reducen ese hueco, pero cada punto de reserva es dinero que los talleres cumplidores ya ganaron y no pueden usar. No hay un número correcto: depende de cuánto tarda el vendedor en entregar y de cuánto tardan los reclamos.

### Práctica (en la terminal): Reparte una semana de ventas y arma el calendario

En la carpeta `pasarelas-de-pago` del [cap. 1](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html), activa el entorno:

```
# Windows (PowerShell)
cd $HOME\pasarelas-de-pago
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/pasarelas-de-pago
source .venv/bin/activate
```

Guarda este programa como `pp10_reparto.py`:

```
# Pago dividido, reserva y calendario de un marketplace (cifras simuladas).
from datetime import date, timedelta
from decimal import Decimal, ROUND_HALF_UP

COMISION, RESERVA, DIAS = Decimal("0.15"), Decimal("0.10"), 60

def centavos(x):
    return x.quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)

def siguiente_martes(dia):
    """Martes de la semana siguiente a la captura."""
    return dia + timedelta(days=7 - dia.weekday() + 1)

ventas = [("Tejidos de Valle Hondo", date(2028, 3, 8), Decimal("45.00")),
          ("Cerámica El Horno Viejo", date(2028, 3, 8), Decimal("96.00")),
          ("Madera del Cerro", date(2028, 3, 9), Decimal("60.00")),
          ("Tejidos de Valle Hondo", date(2028, 3, 10), Decimal("30.00"))]

pagos, reservas, plataforma = {}, [], Decimal("0")
for taller, dia, precio in ventas:
    comision = centavos(precio * COMISION)
    parte = precio - comision
    reserva = centavos(parte * RESERVA)
    tarifa = centavos(precio * Decimal("0.034") + Decimal("0.30"))
    plataforma += comision - tarifa
    martes = siguiente_martes(dia)
    pagos[(martes, taller)] = pagos.get((martes, taller), Decimal("0")) + parte - reserva
    reservas.append((dia + timedelta(days=DIAS), taller, reserva))
    print(f"{taller:26s}{precio:>8}  plataforma {comision:>6}  taller {parte:>6}  reserva {reserva}")

print("\nPagos de los martes")
for (martes, taller), monto in sorted(pagos.items()):
    print(f"  {martes}  {taller:26s}{monto:>8}")
print("Reservas que cumplen el plazo (se pagan el martes siguiente)")
for dia, taller, monto in sorted(reservas):
    print(f"  {dia}  {taller:26s}{monto:>8}")
print("Margen de la plataforma:", plataforma)
```

```
python pp10_reparto.py
```

1. Cambia `COMISION` a `0.10` y mira cuánto queda después de la tarifa.
2. Agrega una venta de 10,00 y compara la comisión con la tarifa de la pasarela.
3. Cambia `DIAS` a `120` y mira cómo se corre el calendario.

**Qué observar:** los cuatro repartos suman exactamente cada venta. Con ventas muy chicas, la parte fija de 0,30 se come buena parte de la comisión, y por eso las plataformas fijan un mínimo por pedido o una comisión fija.

## La regulación: dinero de terceros, dinero electrónico y las licencias en cada país

Cuando una empresa recibe dinero que es de otro y lo entrega después, ya no vende solo: **maneja fondos ajenos**. Los reguladores de muchos países lo tratan como actividad de pagos y piden licencia, capital y que ese dinero se guarde **separado** del propio (*safeguarding*, salvaguarda), para que no se pierda si la empresa quiebra.

Dos referencias públicas de Europa sirven para entender la idea:

- La **PSD2** (*Second Payment Services Directive*, segunda directiva de servicios de pago: Directiva (UE) 2015/2366) regula los servicios de pago. Deja fuera a ciertos agentes comerciales que negocian una compra por cuenta de **una sola** de las partes, así que una plataforma que actúa por comprador y vendedor a la vez no queda cubierta por esa excepción.
- La **EMD2** (*Second Electronic Money Directive*, segunda directiva de dinero electrónico: Directiva 2009/110/CE) define el **dinero electrónico** (*e-money*): un saldo guardado que representa dinero y puede usarse para pagar a otros. Un *marketplace* que deja saldo a sus vendedores para gastarlo dentro puede caer en esta figura, salvo que encaje en la excepción de **red limitada** (*limited network*: un saldo que solo sirve dentro de un círculo acotado de comercios o de productos).

En otros países las reglas y los nombres cambian (en Estados Unidos, por ejemplo, hay licencias de transmisión de dinero por estado). La regla práctica es la misma: **antes de construir un saldo o un reparto propio, pregunta a un abogado del país**. Muchas plataformas evitan la licencia dejando que el facilitador reciba, guarde y pague el dinero. Así está armado el caso del curso: Pasarela Ejemplo recibe el dinero, lo salvaguarda y paga a cada taller; Barro y Telar define el reparto y la reserva y puede pedir que se frene el pago de un taller, pero no toca el dinero de otros. El tratamiento de datos de los vendedores es tema de [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html).

### Práctica (en el navegador): Cómo lo documenta una pasarela pública

Lee, como ejemplo del mercado, cómo describe [Stripe Connect](https://docs.stripe.com/connect/separate-charges-and-transfers) los cobros separados de las transferencias y cómo presenta [Adyen for Platforms](https://docs.adyen.com/platforms/) su oferta. No hace falta registrarse.

1. Busca qué entidad figura ante el cliente en el estado de cuenta.
2. Busca quién asume los contracargos en cada modo.
3. Anota cómo llaman a la retención de saldo y al calendario de pagos.

**Qué observar:** los nombres cambian, pero siempre están las mismas piezas: un cobro, un reparto, un saldo por vendedor, un calendario de pagos y una regla sobre quién responde.

> **Un caso real.** Una plataforma de la región permitía a cualquier vendedor cobrar el día de la venta. Un grupo abrió varias cuentas, publicó productos que no existían, cobró y retiró el dinero antes de que llegara el primer reclamo. La plataforma tuvo que devolver los cargos de su bolsillo. Cambió tres cosas: verificación antes del primer pago, plazo de espera para vendedores nuevos y alertas cuando el volumen se dispara.

> **En la práctica.** Si atiendes a vendedores, explica la reserva **antes** de la primera venta, con un ejemplo en números: es la fuente de más reclamos de «me falta plata». Si trabajas en finanzas, lleva un saldo por vendedor separado del dinero propio. Si eres de riesgo, mira primero los vendedores que cambiaron de ritmo, no los que venden más.

**Lo que te llevas:** Un agregador vende acceso rápido a los pagos y a cambio responde por cada vendedor: su negocio es tan bueno como su control de riesgo.

### Pruébate

- **¿Cuál es la diferencia entre el facilitador y la plataforma en este caso?**
  Respuesta: Pasarela Ejemplo es el facilitador, con el contrato maestro; Pasarela Ejemplo recibe, guarda y paga el dinero. Barro y Telar es la plataforma que capta a los talleres, define el reparto y la reserva, y responde por ellos.
- **En una venta de 45,00, ¿cuánto recibe el taller el martes?**
  Respuesta: 34,42: la parte del 85 % (38,25) menos 3,83 de reserva.
- **¿Para qué sirve la reserva rotativa?**
  Respuesta: Para cubrir devoluciones y contracargos que llegan después de haber pagado al vendedor.
- **¿Quién paga si el taller desaparece y la reserva no alcanza?**
  Respuesta: Primero la plataforma; si no puede, el facilitador, y por último el adquirente ante la red.
- **¿Por qué no basta con aprobar a un vendedor una vez?**
  Respuesta: Porque el riesgo cambia: un salto de volumen o un cambio de cuenta merece revisión antes de pagar.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Quién puede inscribir o sacar a un comercio de **MATCH**?
   Pista: busca «MATCH terminated merchant file».
2. ¿Qué es un **beneficiario final** (*ultimate beneficial owner*) y por qué se pide al afiliar un negocio?
   Pista: busca «FATF beneficial ownership».
3. ¿En qué tipos de cuenta se salvaguarda el dinero?
   Pista: busca «safeguarding de fondos PSD2 artículo 10».
4. ¿Cómo se emiten las facturas e impuestos cuando vende un *marketplace*?
   Pista: busca «marketplace facilitator sales tax».

### Para saber más

- [Stripe Connect (en inglés)](https://docs.stripe.com/connect) · documentación
- [Adyen: marketplaces (en inglés)](https://docs.adyen.com/marketplaces/) · documentación
- [Directiva (UE) 2015/2366 (PSD2)](https://eur-lex.europa.eu/eli/dir/2015/2366/oj) · norma
- [Directiva 2009/110/CE, dinero electrónico](https://eur-lex.europa.eu/eli/dir/2009/110/oj) · norma
