---
titulo: "3-D Secure: probar que quien paga es el dueño"
curso: "Pasarelas de pago"
posicion: "Capítulo 08 de 11"
url: https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# 3-D Secure: probar que quien paga es el dueño

*Domingo, 02:14. Un programa empieza a probar mil tarjetas robadas con pagos de 1,00 en Barro y Telar. Para frenarlo, y para vender con tranquilidad al resto, hay que saber preguntarle al banco quién está al otro lado.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html.

Domingo 12 de diciembre de 2027, 02:14. Nadie mira la tienda. Barro y Telar tiene entre sus productos una «donación» de **1,00** para el taller. Un **robot** (*bot*, un programa que actúa como si fuera un cliente) la encontró y empieza a comprarla una y otra vez, cada vez con una tarjeta distinta. No quiere donar: quiere saber **qué tarjetas robadas todavía sirven**. A las 02:31, después de 41 pagos aprobados, las reglas de Pasarela Ejemplo lo cortan.

**Casilda Ochoa**, gerenta de riesgo y afiliación de Pasarela Ejemplo, lo explica el lunes a Jacinta: «La defensa más fuerte es preguntarle al banco de la tarjeta si conoce a quien está pagando. Se llama 3-D Secure». Este capítulo abre ese protocolo con una compra normal, la primera venta de la tienda, y al final vuelve al ataque.

## La analogía del portero que llama al dueño del apartamento antes de dejar pasar

> **Imagínalo así.** Llega un visitante a un edificio. El portero reconoce a la vecina del tercero y la deja pasar sin más. A un desconocido, llama al apartamento: «¿Lo esperas?». Si la dueña dice que sí, entra; si dice que no, no. Y si el dueño del apartamento no contesta, el portero decide qué hacer y asume las consecuencias.

El portero es la tienda con su pasarela; el dueño del apartamento es el **emisor** (*issuer*), el banco que entregó la tarjeta. **3-D Secure** (**3DS**) es el protocolo con el que el comercio le pregunta al emisor, antes de cobrar, si quien compra es el titular. Lo publica **EMVCo** (la organización de las redes que mantiene las especificaciones EMV) y cada red lo ofrece con su nombre comercial.

Un poco de historia, verificable en los anuncios de EMVCo:

| Versión | Publicada | Qué trajo |
|---|---|---|
| 3-D Secure 1 | antes de 2016 | una página del banco con contraseña, casi siempre olvidada; las grandes redes la apagaron en octubre de 2022 |
| EMV 3DS 2.0 | octubre de 2016 | datos del dispositivo, pensada también para aplicaciones móviles |
| EMV 3DS 2.1.0 | 31 de octubre de 2017 | las redes dejaron de admitirla en septiembre de 2024 |
| EMV 3DS 2.2.0 | 14 de diciembre de 2018 | exenciones de la norma europea, autenticación iniciada por el comercio y desacoplada |
| EMV 3DS 2.3.1 | 29 de septiembre de 2022 | más datos, verificación fuera de banda y confirmación segura de pago |

[Cómo funciona un banco, cap. 16](https://aaramirez.github.io/banca/16-pasarelas-de-pago.html) resume las piezas y los estados; aquí se ven los mensajes, los datos y las decisiones por dentro.

## Los tres dominios: comercio y adquirente, red, y emisor

El «3-D» son **tres dominios** (*three domains*): tres territorios con responsable y reglas propios, que se hablan solo por mensajes definidos.

*Diagrama: **Quién vive en cada dominio.** El comercio y su pasarela (dominio del adquirente), el directorio de la red (dominio de interoperabilidad) y el emisor con su titular (dominio del emisor). Ninguno necesita ver los sistemas del otro: solo intercambian mensajes.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html#08-diagrama-1))

Esta separación importa por una razón práctica: la tienda no decide si la clienta es quien dice ser y el emisor no ve las páginas de la tienda. Cada uno responde por lo suyo, y eso permite decir quién paga cuando algo falla.

## Las piezas: servidor 3DS, servidor de directorio y servidor de control de acceso (ACS) del emisor

| Pieza | En inglés | Quién la opera | Qué hace |
|---|---|---|---|
| **Servidor 3DS** | *3DS Server* | la pasarela o el comercio | arma la petición, la envía y entrega el resultado a la tienda |
| **Servidor de directorio** | *Directory Server*, DS | la red de tarjetas | sabe qué emisor y qué ACS atienden cada rango de números |
| **Servidor de control de acceso** | *Access Control Server*, ACS | el emisor o su procesador | puntúa el riesgo, decide y, si hace falta, muestra el desafío |

En el caso, Procesadora Ejemplo opera el ACS de Banco Ejemplo, y el servidor 3DS es de Pasarela Ejemplo. El servidor 3DS pregunta de antemano al directorio qué rangos participan y qué versión admiten, con mensajes de **preparación** (**PReq** y **PRes**, *Preparation Request* y *Response*), para no preguntar en cada compra.

## Sin fricción y con desafío: los datos del dispositivo y la decisión del emisor

El mensaje central es la **AReq** (*Authentication Request*, petición de autenticación). La idea de 3DS 2 es enviar mucho contexto para que el emisor decida sin molestar. Un primer paso es el **método 3DS** (*3DS Method*): antes de la AReq, el ACS carga una página en un marco oculto que lee datos del equipo.

Parte de lo que viaja en la AReq de la primera venta, la de Patricia el 1 de octubre (formato simplificado, identificadores ficticios):

```
{
  "messageType": "AReq",  "messageVersion": "2.2.0",
  "threeDSServerTransID": "8f3c2a10-5b7e-4d91-a6c4-2e9d0b17c5a8",
  "deviceChannel": "02",                        (02 = navegador)
  "purchaseAmount": "4200", "purchaseCurrency": "840", "purchaseExponent": "2",
  "purchaseDate": "20271002014000",             (UTC: 21:40 local del día 1)
  "merchantName": "Barro y Telar", "mcc": "5970",
  "browserLanguage": "es", "browserScreenWidth": "393", "browserScreenHeight": "852",
  "browserColorDepth": "24", "browserTZ": "240",
  "browserUserAgent": "Mozilla/5.0 (…)", "browserIP": "203.0.113.45",
  "shipIndicator": "01"                         (envío a la dirección del titular)
}
```

El **MCC** (*Merchant Category Code*, código de categoría del comercio) 5970 es el de las tiendas de arte y artesanías. La respuesta es la **ARes** (*Authentication Response*, respuesta de autenticación), con el campo `transStatus`:

| `transStatus` | Significa | Qué pasa |
|---|---|---|
| `Y` | autenticado | se autoriza |
| `N` | no autenticado | no se autoriza |
| `U` | no se pudo (por ejemplo, el ACS no responde) | decide el comercio: la pasarela puede pedir la autorización sin autenticar |
| `A` | intento: hubo prueba de que se intentó, sin participación del emisor | se puede autorizar |
| `C` | se requiere desafío | se abre la ventana del ACS |
| `D` | desafío por un canal aparte (**desacoplado**, *decoupled*), desde la versión 2.2 | se espera el resultado |
| `R` | rechazado por el emisor | no autorizar ni reintentar |
| `I` | solo informativo: el emisor acepta la preferencia pedida por el comercio, desde la 2.2 | se sigue sin desafío |

*Diagrama: **Sin fricción.** El emisor contesta `Y` de inmediato con un código de prueba. La titular no escribe nada: solo ve una rueda girando un instante. ① corre oculto, ③ y ④ son la misma pregunta que atraviesa la red, y ⑦ va por el camino normal de la autorización.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html#08-diagrama-2))

Mientras dura esta consulta, el cobro aparece en la **API** (*Application Programming Interface*, interfaz de programación) de Pasarela Ejemplo como `requiere_autenticacion` ([cap. 4](https://aaramirez.github.io/pasarelas-de-pago/04-la-api-de-pagos.html)), aunque después resulte sin fricción. Si el ACS no responde (`U`), la pasarela puede pedir la autorización sin autenticar: la venta sigue, pero el fraude queda del lado del comercio.

Cuando hay éxito, la ARes trae dos pruebas que viajan en la autorización:

- el **valor de autenticación** (*authentication value*), 28 caracteres que ligan la prueba a esa compra; Visa lo llama **CAVV** (*Cardholder Authentication Verification Value*, valor de verificación de la autenticación del titular) y Mastercard, AAV (*Accountholder Authentication Value*);
- el **ECI** (*Electronic Commerce Indicator*, indicador de comercio electrónico), dos dígitos que resumen el resultado: en Visa `05` autenticado, `06` intento y `07` sin autenticar; en Mastercard `02`, `01` y `00`.

La primera venta: Patricia ya era clienta conocida del ACS de su banco y el monto es bajo, así que la respuesta fue `Y` con ECI `05`. El cobro `PE-9C2D10` se autorizó con la prueba adjunta (autorización `615093`). El 15-10, al guardar la tarjeta para la suscripción, el mismo banco sí pidió el desafío ([cap. 5](https://aaramirez.github.io/pasarelas-de-pago/05-pagos-recurrentes.html)).

La tienda también puede **opinar**. En la AReq va un indicador de preferencia (`threeDSRequestorChallengeInd`): sin preferencia, sin desafío, pido desafío o el desafío es obligatorio. El emisor la escucha, pero **decide él**.

Juega a ser el emisor: cambia el equipo, la dirección o la hora y mira cuándo deja pasar y cuándo pregunta.

> **Laboratorio interactivo: El flujo 3DS**
>
> Configura la compra y el dispositivo, predice si habrá desafío y sigue cada mensaje entre servidor 3DS, directorio y ACS. Cuando haya desafío, decides también qué hace quien está al otro lado.
>
> Predice qué decidirá el emisor antes de avanzar.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html#08-lab-1

### Práctica (en la terminal): Un ACS de juguete

En la carpeta `pasarelas-de-pago` del [cap. 1](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html), con el entorno activado:

```
# Windows (PowerShell)
cd $HOME\pasarelas-de-pago
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/pasarelas-de-pago
source .venv/bin/activate
```

Guarda como `acs08.py`. Las reglas y los pesos son inventados; un emisor real usa modelos mucho más ricos, con historial de la tarjeta y del equipo.

```
# Un ACS de juguete: puntúa el riesgo y contesta un estado de 3-D Secure.

def puntaje(compra):
    p = 0
    if compra["monto"] >= 640:
        p += 30
    elif compra["monto"] >= 185:
        p += 15
    p += 35 * compra["equipo_nuevo"]
    p += 20 * compra["direccion_nueva"]
    p += 25 * compra["hora_o_pais_raro"]
    p += 15 * compra["cuenta_nueva"]
    return p

def decidir(compra, emisor="responde"):
    if emisor == "no participa":
        return "A", "06", "intento: la tienda puede autorizar"
    if emisor == "no responde":
        return "U", "07", "no se pudo: decide el comercio"
    p = puntaje(compra)
    if p >= 90:
        return "R", "-", "rechazada: no autorizar ni reintentar"
    if p >= 30:
        return "C", "-", "desafío"
    return "Y", "05", "sin fricción"

def compra(monto, equipo=0, direccion=0, hora=0, cuenta=0):
    return {"monto": monto, "equipo_nuevo": equipo, "direccion_nueva": direccion,
            "hora_o_pais_raro": hora, "cuenta_nueva": cuenta}

casos = [("Patricia, 1-10, collar", compra(42)),
         ("Equipo nuevo, 185", compra(185, equipo=1)),
         ("Dirección nueva y cuenta de hoy", compra(42, direccion=1, cuenta=1)),
         ("Todo raro, 640", compra(640, 1, 1, 1, 1))]

for nombre, c in casos:
    estado, eci, texto = decidir(c)
    print(f"{nombre:32} puntos={puntaje(c):3}  transStatus={estado}  ECI={eci:2}  {texto}")

for emisor in ("no participa", "no responde"):
    estado, eci, texto = decidir(compra(42), emisor)
    print(f"Emisor que {emisor:21} transStatus={estado}  ECI={eci}  {texto}")
```

Ejecútalo:

```
python acs08.py
```

1. Sube el umbral del desafío de 30 a 40 (en `decidir`) y predice qué casos cambian.
2. Agrega una regla para una compra de 1,00 repetida y decide cuántos puntos vale.

**Qué observar:** salen `Y` para Patricia, `C` para el equipo nuevo y para la dirección nueva con cuenta del día, y `R` cuando todo es raro. Con el umbral en 40, la dirección nueva con cuenta del día (35 puntos) pasa a `Y`. Cambiar un umbral mueve dinero: desafiar más frena fraude y también ventas.

## El desafío: clave de un solo uso, aprobación en la app o biometría

Si la ARes dice `C`, la pasarela recibe la dirección del ACS y el navegador abre una ventana (un marco) contra él. La petición es la **CReq** (*Challenge Request*) y la respuesta final, la **CRes** (*Challenge Response*). El emisor comunica el resultado al servidor 3DS por el directorio con la **RReq** (*Results Request*), que se contesta con la **RRes** (*Results Response*).

*Diagrama: **Con desafío.** ④ y ⑨ van directo entre el teléfono y el ACS; la tienda no ve qué escribe la titular. El resultado oficial no es el que dice el navegador, sino la RReq que llega por el directorio (⑥ y ⑦).* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html#08-diagrama-3))

Lo que el emisor puede pedir:

| Prueba | Qué es | Punto débil |
|---|---|---|
| **Clave de un solo uso** (*one-time password*, **OTP**) por mensaje de texto | un código que se escribe en la ventana | se puede pedir por engaño o desviar con un cambio de SIM (*Subscriber Identity Module*, el chip de la línea del teléfono) |
| **Aprobación en la app** del banco (fuera de banda, *out-of-band*) | una notificación muestra monto y comercio y se aprueba | cansancio: aprobar sin leer |
| **Biometría** del teléfono | huella o rostro que desbloquea la aprobación | el banco no recibe tu cara; confía en el equipo |
| **Llave de acceso** (*passkey*) y confirmación segura de pago (*Secure Payment Confirmation*, desde 2.3.1) | el navegador confirma con una clave ligada al sitio | requiere equipo y emisor que la admitan |

Cómo se compara cada prueba, con sus engaños, está en [Banca digital, cap. 4](https://aaramirez.github.io/banca-digital/04-autenticacion-fuerte.html). El desafío debe mostrar **cuánto** y **a quién** se paga, para que la titular sepa qué aprueba.

Si la titular cierra la ventana, el estado no llega a `Y`: la compra se pierde. Cada desafío cuesta algunas ventas, y ahí está el equilibrio que se juega abajo.

## Exenciones y autenticación reforzada (SCA) de PSD2 como referencia pública

El país del caso no está en la Unión Europea, pero su norma es la referencia más citada. La **PSD2** (*Second Payment Services Directive*, segunda directiva de servicios de pago, Directiva (UE) 2015/2366) exige la **autenticación reforzada del cliente** (*Strong Customer Authentication*, **SCA**), es decir, dos factores de familias distintas, en los pagos electrónicos que inicia el pagador. El detalle está en el **Reglamento Delegado (UE) 2018/389**, aplicable desde el 14 de septiembre de 2019. Sus exenciones más usadas en línea:

| Exención (artículo) | Condición, resumida |
|---|---|
| Beneficiario de confianza (13) | la titular añadió al comercio a su lista, con autenticación al hacerlo |
| Pagos recurrentes (14) | serie del mismo monto y mismo beneficiario; se autentica al crearla |
| Monto bajo (16) | hasta 30 euros, mientras la suma desde la última autenticación no pase de 100 euros o no haya más de cinco seguidas |
| Pagos corporativos (17) | procesos dedicados solo a empresas, aceptados por el supervisor |
| Análisis de riesgo (18) | hasta 100, 250 o 500 euros si la tasa de fraude del proveedor no supera 0,13 %, 0,06 % o 0,01 % en tarjetas, y el análisis en tiempo real no ve señales raras |

Además, algunos pagos quedan **fuera del ámbito**: los que inicia el comercio sin la titular presente (**MIT**, *Merchant-Initiated Transaction*, operación iniciada por el comercio; [cap. 5](https://aaramirez.github.io/pasarelas-de-pago/05-pagos-recurrentes.html)) y los de correo o teléfono. Una exención la puede **pedir** el proveedor de pagos del comercio; el emisor puede no concederla y desafiar igual. Las exenciones reducen fricción y también trasladan riesgo, como se ve a continuación.

## El cambio de responsabilidad: quién paga el fraude después de autenticar

**Cambio de responsabilidad** (*liability shift*) significa que, si la compra se autenticó y luego resulta fraudulenta, la pérdida pasa del comercio al emisor. En la PSD2, por ejemplo, si el comercio o su proveedor no aceptan la autenticación reforzada, deben resarcir el daño (artículo 74). En el resto del mundo lo fijan las reglas de cada red.

*Diagrama: **El patrón habitual.** Las dos primeras filas trasladan el fraude al emisor; las tres últimas lo dejan del lado del comercio. Las reglas cambian por red, país y tipo de tarjeta.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html#08-diagrama-5))

Lo que **no** cubre: un reclamo porque el producto no llegó, llegó dañado o el cargo se duplicó. La autenticación prueba quién pagó, no que la tienda cumplió. Las disputas y sus plazos están en [Procesadores de tarjetas, cap. 12](https://aaramirez.github.io/procesadores-de-tarjetas/12-contracargos.html).

*Diagrama: **Qué hace la tienda con cada estado.** `Y` y `A` siguen a la autorización; `C` y `D` esperan la respuesta del desafío; `N` y `R` la detienen; con `U` el comercio decide y asume el riesgo.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html#08-diagrama-4))

Mueve ahora la palanca que más discuten los comercios: cuántas compras desafiar.

> **Laboratorio interactivo: Fricción contra fraude**
>
> Mil compras de 45,00. Elige qué fracción se desafía, cuántos intentos son fraudulentos y cuántos clientes abandonan; apuesta primero cuántos se pierden si desafías todo y compara quién paga cada fraude.
>
> Son 1 000 compras de 45,00. Antes de simular, apuesta: ¿cuántos clientes legítimos se pierden si desafías las 1 000?
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html#08-lab-2

## Ataques de prueba de tarjetas (*card testing*): bots, límites y cuándo exigir 3-D Secure (los motores antifraude están en Motores antifraude)

Un **ataque de prueba de tarjetas** (*card testing*) usa una tienda como banco de pruebas: el atacante tiene miles de tarjetas robadas y quiere saber cuáles viven. Prefiere montos pequeños, que pasan sin llamar la atención. OWASP, una fundación de seguridad de aplicaciones, lo cataloga como la amenaza automatizada **OAT-001** (*carding*).

La noche del 12 de diciembre en Barro y Telar:

*Diagrama: **El ataque en el reloj.** Entre las 02:14 y las 02:31 el robot hizo 460 intentos y 41 se aprobaron. Desde las 02:31 siguió con otros 540 y no pasó ninguno. Las 41 autorizaciones se anularon el lunes a las 09:00; nunca se capturaron.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html#08-diagrama-6))

Las señales que había: muchos pagos de 1,00 seguidos, una tasa de rechazo muy por encima de lo normal (41 aprobados de 460), compradores sin historia y una hora rara. Las reglas que Pasarela Ejemplo activó a las 02:31 fueron tres:

1. **Cerrar el producto** de 1,00 (desde entonces Barro y Telar no tiene productos de menos de 10,00).
2. **Limitar a 5 intentos por dispositivo por hora.**
3. **Exigir 3-D Secure** en todo pago: el robot no puede aprobar en la app de la titular.

Ninguna sola es perfecta. El límite por dispositivo se esquiva simulando más dispositivos; el producto cerrado, cambiando de producto; y algún emisor puede aprobar sin desafiar. Las defensas se suman, y por eso la documentación pública de pasarelas recomienda combinarlas con pruebas de que hay una persona (**CAPTCHA**, *Completely Automated Public Turing test to tell Computers and Humans Apart*, prueba automática para distinguir personas de programas), límites de velocidad y monitoreo. Los modelos que puntúan cada intento son otro tema: [Motores antifraude](https://aaramirez.github.io/antifraude/temario.html). La defensa de la página contra programas y scripts está en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/07-inyeccion-y-web.html).

> **Laboratorio interactivo: Ataque de prueba de tarjetas**
>
> Un robot lanza mil pagos de 1,00. Activa límites, desafíos y bloqueos, mueve el minuto en que reaccionas y el número de dispositivos del robot, predice cuántas tarjetas pasan y lanza el ataque.
>
> El robot lanza 1 000 pagos de 1,00 entre las 02:14 y las 02:51. Activa defensas, predice cuántas tarjetas robadas pasarán y lanza el ataque.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html#08-lab-3

### Práctica (en la terminal): Reconstruye el ataque y prueba defensas

Con la misma carpeta y el entorno activado del [cap. 1](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html), guarda como `ataque08.py`. Todo es simulado; no envía nada a la red.

```
# Reconstruye el ataque del 12-12-2027 y prueba defensas.
from collections import defaultdict
from datetime import datetime, timedelta

INICIO = datetime(2027, 12, 12, 2, 14)
CORTE = datetime(2027, 12, 12, 2, 31)

def generar_intentos(dispositivos=12):
    intentos = []
    for i in range(1000):
        if i < 460:                      # 460 intentos de 02:14 a 02:31
            cuando = INICIO + timedelta(seconds=i * 1020 / 460)
        else:                            # 540 intentos de 02:31 a 02:51
            cuando = CORTE + timedelta(seconds=(i - 460) * 1200 / 540)
        # una tarjeta robada viva cada ~11 pruebas: 41 en las primeras 460
        viva = (i * 41) // 460 != ((i + 1) * 41) // 460
        intentos.append({"hora": cuando, "equipo": f"disp-{i % dispositivos:02d}",
                         "monto": 1.00, "viva": viva})
    return intentos

def correr(intentos, limite=None, cerrar_producto=False, exigir_3ds=False, desde=INICIO):
    cuenta = defaultdict(int)            # (equipo, hora del reloj) -> intentos
    aprobados = frenados = 0
    for it in intentos:
        activa = it["hora"] >= desde
        if activa and cerrar_producto and it["monto"] < 10:
            frenados += 1
            continue
        if activa and limite:
            clave = (it["equipo"], it["hora"].hour)
            cuenta[clave] += 1
            if cuenta[clave] > limite:
                frenados += 1
                continue
        if activa and exigir_3ds:
            continue                     # el robot no puede resolver el desafío
        aprobados += it["viva"]
    return aprobados, frenados

intentos = generar_intentos()
antes = sum(1 for i in intentos if i["hora"] < CORTE)
print(f"Intentos: {len(intentos)}  antes de 02:31: {antes}  después: {len(intentos) - antes}")
for nombre, kw in [("Sin defensas", {}),
                   ("Lo que pasó (reglas desde 02:31)",
                    {"limite": 5, "cerrar_producto": True, "exigir_3ds": True, "desde": CORTE}),
                   ("Solo límite de 5 por equipo y hora, desde el inicio", {"limite": 5}),
                   ("Solo 3-D Secure desde el inicio", {"exigir_3ds": True})]:
    ok, frenados = correr(intentos, **kw)
    print(f"{nombre:52} aprobados={ok:3}  frenados={frenados}")
```

Antes de correrlo, predice cuántos pagos aprueba el límite de 5 por sí solo. Luego ejecútalo:

```
python ataque08.py
```

1. Compara con tu predicción.
2. Cambia `generar_intentos()` por `generar_intentos(dispositivos=200)` y compara.

**Qué observar:** sin defensas pasan 89 tarjetas; con las reglas desde las 02:31, las 41 de la historia; con solo el límite desde el inicio, 5 (12 dispositivos por 5 intentos son 60 pruebas). Con 200 dispositivos ese límite deja de servir. El 3-D Secure de la simulación es perfecto a propósito: en la realidad algún emisor podría aprobar sin desafiar.

### Práctica (en el navegador): Decide exenciones leyendo la norma

Abre el [Reglamento Delegado (UE) 2018/389](https://eur-lex.europa.eu/eli/reg_del/2018/389/oj) en EUR-Lex (público y sin registro) y busca los artículos 16 y 18 y el anexo.

Para cada caso, escribe si la exención podría aplicar y por qué:

1. Una compra de 25 euros, la cuarta desde la última autenticación, que suma 80 euros.
2. Una compra de 25 euros que suma 120 euros desde la última autenticación y es la séptima.
3. Una compra de 200 euros de un proveedor con tasa de fraude de 0,05 % en tarjetas.

**Qué observar:** el caso 1 cumple el monto y la suma; el 2 falla la condición acumulada y la de cantidad; el 3 queda por debajo del umbral de 250 euros, que exige no superar 0,06 %, así que podría aplicar si además el análisis en tiempo real no ve señales raras. En todos, el emisor puede pedir el desafío igualmente.

> **En la práctica.** Un comercio pregunta «¿por qué rechazan mis ventas?». Antes de culpar al banco, mira el `transStatus`, el ECI y el código de respuesta: un `N` o `R` de autenticación no es lo mismo que un `05` de autorización. Para pruebas usa las tarjetas del [cap. 4](https://aaramirez.github.io/pasarelas-de-pago/04-la-api-de-pagos.html): `4444 3333 2222 1111` se aprueba y `4444 3333 2222 3224` pide desafío.

> **Un caso real.** Una pasarela del mercado, como ejemplo, documenta en público cómo reconocer un ataque de prueba: un pico de pagos fallidos o bloqueados, muchas peticiones con errores y cobros de montos bajos con datos sin sentido. Su consejo es combinar defensas, porque una sola regla por dirección de red no alcanza. La lección para un comercio pequeño: un producto muy barato con pago abierto es una puerta que conviene vigilar.

**Lo que te llevas:** 3-D Secure le pregunta al emisor si conoce al cliente: autenticar traslada el fraude al emisor, desafiar de más espanta la venta.

### Pruébate

- **¿Qué tres dominios dan nombre a 3-D Secure?**
  Respuesta: El del comercio y adquirente, el de la red (interoperabilidad) y el del emisor.
- **¿Qué mensaje lleva la pregunta del comercio al emisor y cuál trae la respuesta?**
  Respuesta: AReq lleva el contexto de la compra y ARes trae el estado, con el valor de autenticación y el ECI si hubo éxito.
- **¿Qué significa `transStatus` `A`?**
  Respuesta: Que se intentó autenticar pero el emisor no participó; queda prueba del intento y la compra puede autorizarse.
- **¿Quién recibe lo que escribe la titular en el desafío?**
  Respuesta: El ACS del emisor, directamente; la tienda no lo ve.
- **¿Por qué el comercio no debe confiar solo en lo que dice el navegador tras el desafío?**
  Respuesta: El resultado oficial es la RReq que el ACS envía por el directorio.
- **¿Protege 3-D Secure contra «no recibí el producto»?**
  Respuesta: No: prueba quién pagó, no que el comercio entregó.
- **¿Por qué un atacante elige pagos de 1,00?**
  Respuesta: Para saber si la tarjeta vive sin levantar sospechas ni gastar el límite.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué algunos CAPTCHA son invisibles para las personas?
   Pista: busca «risk-based invisible captcha».
2. ¿Cómo se identifica un **dispositivo** (su huella digital) y qué límites tiene por privacidad?
   Pista: busca «browser fingerprinting privacy».
3. ¿Qué es un **cambio de SIM** (*SIM swap*) y por qué debilita las claves por mensaje de texto?
   Pista: busca «SIM swap fraud».
4. ¿Cuánto tarda el emisor en contestar la AReq y qué pasa si se cumple el plazo?
   Pista: busca los tiempos límite en la especificación EMV 3DS.
5. ¿Qué productos de 3DS aprueba EMVCo y cómo se certifica un ACS?
   Pista: mira la sección de productos aprobados de EMVCo.

### Para saber más

- [EMVCo: 3-D Secure (inglés)](https://www.emvco.com/emv-technologies/3-d-secure/) · norma
- [EMVCo: anuncio de la versión 2.3.1 (inglés, PDF)](https://emvco.com/wp-content/uploads/2022/11/EMV-3DS-2.3.1-press-release.pdf) · lectura
- [Adyen: estados y datos de 3-D Secure (inglés)](https://docs.adyen.com/online-payments/3d-secure/api-reference/) · documentación de ejemplo
- [Stripe: cómo protegerse de las pruebas de tarjetas (inglés)](https://docs.stripe.com/disputes/prevention/card-testing) · guía de ejemplo
- [OWASP: OAT-001 Carding (inglés)](https://owasp.org/www-project-automated-threats-to-web-applications/assets/oats/EN/OAT-001_Carding.html) · referencia
- [Directiva (UE) 2015/2366, PSD2](https://eur-lex.europa.eu/eli/dir/2015/2366/oj) · norma
- [Reglamento Delegado (UE) 2018/389, autenticación reforzada](https://eur-lex.europa.eu/eli/reg_del/2018/389/oj) · norma
